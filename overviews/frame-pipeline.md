# Frame pipeline: encode → transmit → decode

Kind: overview. Describes: the implementation as built, and the standard as
written where the implementation follows it. BitPads v2 doc at
bitpads-standard main `b670423`; assembly CLI at bitpads master `dffc6d7`;
Node CLI at Bitpads-CLI main `dbb1804`. Home: `overviews/frame-pipeline.md` in bitpads-standard.

## The pipeline in one paragraph

A BitPads transmission is assembled, not written. The user gives the assembly
CLI flags; the parser unpacks them into a 256-byte context block (`bp_ctx`);
the dispatcher routes by frame type to one builder; the builder writes the
frame byte by byte into a 4096-byte stack buffer, layer by layer, component
by component; the I/O layer writes the buffer to a file, to stdout, as hex,
or discards it in dry-run mode. On the other side the Node CLI reads a `.bp`
file, parses Meta Byte 1 first, then Meta Byte 2, then Layer 1 — recomputing
the CRC-15 and reporting a mismatch as an error — and renders the frame as a
report, an annotated hex dump, or JSON. There is no schema lookup and no
handshake anywhere in the path: the first byte declares the frame, and the
receiver expands it from the shared codebook.

## The three stages

### 1. Capture: flags into a context block

`cli_parse.asm` reads `argv` and populates `bp_ctx`, a 256-byte flat
structure on the stack (`BP_CTX_SIZE = 256`, `include/bitpads.inc`), passed
by pointer to every function that follows. It is the complete specification
of one transmission in unpacked canonical form: type code (offset 0),
domain (1), permissions (2), 32-bit sender ID (4), enhancement flag (10),
category (11), value + tier + scaling + decimal position (12–19), time (20–22),
task (23, 26), note (27–29, payload to 63 bytes inline), archetype (80),
Layer 2 fields (83–88), Layer 3 fields (89–95), frame control (96–100),
output path (101), output mode (181), repeat count (183), signal slots
(165, 16 bytes for P4–P8). No global state is used. Wire-format packing —
shifting, masking, splitting across byte boundaries — happens only in the
layer and component builders, never in the context block.

The Setup Byte is never given by the user: it is auto-inserted when tier,
scaling factor or decimal position deviate from the session defaults
(tier 3, SF ×1, DP 2 places). `meta2_build` sets the flag; `setup_build`
writes the byte.

### 2. Encode: one builder per frame type

`dispatch.asm` routes on `BP_CTX_TYPE`:

| Type | Code | Builder | Size (dispatch comment) |
|---|---|---|---|
| Pure Signal | 0 | `build_signal` | 1 byte |
| Wave | 1 | `build_wave` | 2–6 bytes |
| Full Record | 2 | `build_record` | 12–21 bytes |
| BitLedger | 3 | `build_ledger` | 28+ bytes |
| Telemetry | 4 | `build_wave` | Wave framing, Engineering domain |

Telemetry is a routing shorthand, not a fifth builder: dispatch switches the
domain from financial to engineering (unless the user overrode it) and
forces the category to `BP_CAT_TELEGRAPH` (0x0E = 1110), so `build_wave`
routes to `tel1110_build`.

A Record assembly pass runs, in order: `layer1_build` (8 bytes, CRC-15
embedded into bytes 6–7), `layer2_build` (6 bytes, only if `--layer2`),
`meta1_build` (1 byte), `meta2_build` (1 byte), `c0gram_build` (signal-slot
presence byte + P4 signal, only if `--enhance` + slots), `setup_build`
(auto-inserted, see above), `value_encode` (1–4 bytes), `time_build` (1–2
bytes), signal builds P5/P6/P7 at their defined positions, `task_build`
(1–3 bytes), `note_build` (1 + N bytes, length prefix + payload), then the
I/O dispatch. Each builder receives `rdi = bp_ctx` and `rsi = write
position`, returns `rax = bytes written`, and the caller advances the buffer
pointer by that amount. No post-processing, no rewriting.

Wave routing inside `build_wave` is by category: 0 (plain value) takes the
value/time path; 12 (`BP_CAT_COMPACT_CMD` = 0x0C) → `cmd1100_build`; 13
(`BP_CAT_CTX_DECL` = 0x0D) → `ctx1101_build`; 14 (`BP_CAT_TELEGRAPH` = 0x0E)
→ `tel1110_build`.

Layer 1 is an 8-byte session header: byte 0 is SOH (bit 7) + domain +
permissions; bytes 1–5 carry the 32-bit sender ID; byte 6 carries the
sub-entity LSB + CRC-15 bits 14–8; byte 7 carries CRC-15 bits 7–0. The CRC-15
is computed over the 49-bit payload with polynomial x^15 + x + 1 (`0x0003`,
`src/crypto/crc15.asm`, MSB-first LFSR). Any change to sender, domain,
permissions or sub-entity invalidates it.

### 3. Decode and verify: the Node CLI

`bin/bitpads.js` (v1.0.0) is the only decoder in the project. Its read path:

| Command | What it does |
|---|---|
| `decode <file.bp> [--format plain\|hex\|report\|json]` | Parse the frame (`decodeFrame`), render it. Default format is `report`. |
| `inspect <file.bp>` | Annotated hex dump, plus errors and warnings. |
| `verify <file.bp>` | CRC-15 check (Record frames only), cross-layer note, conservation note, protocol structure, warnings. |
| `ledger encode / decode / table / check` | The 5-byte Layer 3 record: encode a value, decode hex or a file, list the 16 account pairs, check a batch file. |
| `signal` | Build a Wave signal byte. |
| `repl` | Interactive session (also `crc`, `pairs`, `cats`, `frame` helpers). |
| `version` | Prints CLI version, protocol identifiers, and whether the assembly encoder binary is found. |

`decodeFrame` parses in transmission order: Meta Byte 1, then Meta Byte 2
(truncated file → "Meta Byte 2 missing" error), then Layer 1, recomputing
the CRC-15 with a bit-by-bit LFSR the code comments describe as an "exact
match of assembly crc15_compute", and pushing "Layer 1: CRC-15 mismatch —
stored …, computed …" on failure. Wave frames have no Layer 1, so `verify`
reports CRC-15 as N/A for them. Two of `verify`'s checks are placeholders,
not checks: cross-layer validation ("use `bitpads ledger decode` for
spec-model validation") and the conservation invariant ("Requires full batch
— use `bitpads ledger check <file.bp>`"). The `ledger check` subcommand
itself exists (`cmdLedger`, `sub === 'check'`).

Output modes on the encode side (`BP_CTX_OUTMODE`): file, stdout, hex,
hex-raw, dry-run (assemble, validate, discard). The success message can be
suppressed (`BP_CTX_PRINT_SIZE`); `--count` repeats the dispatch loop.

## Where the documents disagree

| # | Standard / doc says | Implementation does | Resolution |
|---|---|---|---|
| 1 | README "How it Works": Record 13–29 bytes; BitLedger frame 22–28+ bytes. README "Current Status" (Known gaps): "the 28-byte vs 22-byte footprint discrepancy in the spec needs resolution". | `dispatch.asm` comments: Record 12–21 bytes; Ledger 28+ bytes. BitPads v2 doc §11.1 table: Pure signal 1 byte; anonymous value (Tier 3) 4 bytes; +setup 5; Wave with time 6. | Owner decision, and a spec-draft item (Thread C). The three sources do not agree with each other; the 28-vs-22 gap the README names is real and unresolved. Do not quote any one footprint as the footprint. |
| 2 | Enhancement doc: 13 signal positions **P1–P13** (S = P1–P3, R = P4–P8, T = P9–P11, W = P12–P13). | Technical overview (`project/overviews/TECHNICAL_OVERVIEW.md`): "P0–P12". The assembly code reserves `BP_CTX_SIGNALS` for P4–P8 only, which agrees in both. | Doc fix or overview fix — the numbering is off by one somewhere. Left open; B3 carries it too. |
| 3 | README "Current Status": "no decoder — the CLI is encode-only". | The Node CLI decodes, inspects and verifies (see above); `ledger check` exists. | The README sentence is true of the *assembly* CLI only. Doc fix in Thread A/C: qualify it. B4 states it plainly. |
| 4 | BitPads v2 doc §10.1 "Fixed Component Sequence" is cited by the Bitpads-CLI copy of `build_ledger.asm` / `build_record.asm` ("BitPads Protocol v2 §10.1"). | The `bitpads` copy of the same two files has no §10.1 citations and carries fuller inline layer-build code (A5). | Code reconciliation (A5); owner decides which copy is canonical. |

## Open questions

1. Which footprint table is normative — the README's, the v2 doc §11.1's, or the dispatch comments' — and is the 28-vs-22-byte gap a spec error, a session-config difference, or a real minimum-vs-typical distinction?
2. Is the P0–P12 vs P1–P13 slot numbering a doc error, an overview error, or a genuine CLI-vs-spec difference?
3. Does `verify`'s conservation check need a real implementation (it currently defers to `ledger check`), or is the deferral the intended design?
4. Is the encode side's dry-run validation the same validation as `verify`, or two different checks that could disagree?

## Commands reference (verified against the current code)

Assembly encoder (from `cli_parse.asm` / `CLI_GUIDE.md` — flags as the
parser accepts them; the README's own note stands: `--help` output is
absent):

- `--type signal|wave|record|ledger|telem`
- `--sender <id>`, `--layer2`, `--value <n>`, `--tier 1-4`, `--sf <index>`,
  `--dp 0|2|4|6`, `--enhance`, `--slot-p4 … --slot-p8`, `--count <n>`,
  `--version` (prints CLI version, NASM version, protocol revision)
- Output: file / stdout / `--hex` / dry-run (per `BP_CTX_OUTMODE`).

Node CLI (from `bin/bitpads.js`, v1.0.0 — every command below was read in the
dispatch table, `case 'decode' | 'inspect' | 'verify' | 'ledger' | 'signal' |
'repl' | 'version' | 'help'`):

- `decode <file.bp> [--format plain|hex|report|json]`
- `inspect <file.bp>`, `verify <file.bp>`
- `ledger encode --value 4.53 --pair 1`, `ledger decode <hex>`,
  `ledger table`, `ledger check <file.bp>`
- `signal --category 4 --ack`, `repl`, `help [command]`, `version`

## Sources

- `babbworks/bitpads-standard` main `b670423`: `README.md`; `protocol
  docs/markdown/BitPads_Protocol_v2.md` (§§1–4, 10–11).
- `babbworks/bitpads` master `dffc6d7`: `assemblycli/src/dispatch.asm`,
  `src/builders/build_record.asm`, `src/builders/build_ledger.asm`,
  `src/builders/build_wave.asm`, `src/builders/build_signal.asm`,
  `src/crypto/crc15.asm`, `src/layers/*.asm`, `include/bitpads.inc`,
  `include/syscall.inc`, `project/overviews/TECHNICAL_OVERVIEW.md`,
  `project/guides/general/CLI_GUIDE.md`.
- `babbworks/Bitpads-CLI` main `dbb1804`: `bin/bitpads.js` (v1.0.0),
  `README.md`, `TESTING.md`.
- Verified by reading the code at those revisions, not by running the
  commands against a live instance. No frame was assembled or decoded in
  this pass; the pipeline is described from the dispatcher, builders and
  decoder as read.
