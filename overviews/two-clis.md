# The two CLIs: assembly encoder + Node decoder

Kind: overview. Describes: the implementation as built — the assembly CLI
at bitpads master `dffc6d7` (and its second copy at Bitpads-CLI main
`dbb1804`) and the Node CLI at Bitpads-CLI main `dbb1804`. Home:
`overviews/two-clis.md` in bitpads-standard.

## The sentence this overview corrects

The README (bitpads-standard main `b670423`, "Current Status", "Known gaps")
says: "no decoder — the CLI is encode-only". That is true of the assembly
CLI and false of the project. There are two CLIs, and the second one exists
precisely to decode, inspect and verify. Everything below states which CLI
each sentence describes.

## CLI 1 — the assembly encoder (encode-only, and proud of it)

- **What:** hand-assembled x86-64 NASM, macOS Mach-O 64-bit, no C runtime,
  direct kernel syscalls (`SYS_WRITE = 0x2000004`, …), entry point `_main`.
  A Linux port exists (`linux_assembly_cli/`) — assembled to ELF64, per the
  README not yet linked or run; its sources differ from the macOS copy only
  in `fileio.asm` and `main.asm` (A5 / INVENTORY.md).
- **What it does:** builds frames. Flags in, `.bp` file (or stdout / hex /
  dry-run) out. One builder per frame type (B1). No decoding path exists in
  it: no parse of a `.bp` file, no CRC check of an incoming frame.
- **Interface:** flags only. The full flag set, as the parser accepts it
  (`cli_parse.asm`, verified by reading the flag table):

| Group | Flags |
|---|---|
| Frame | `--type signal\|wave\|record\|ledger\|telem`, `--out <file>`, `--dry-run`, `--hex`, `--hex-raw`, `--print-size`, `--count <1-255>`, `--trace` |
| Layer 1 | `--sender <hex32>`, `--domain fin\|eng\|hybrid\|custom`, `--perms <0-15>`, `--subentity <0-31>`, `--split <0-2>`, `--enhance` |
| Layer 2 | `--layer2`, `--txtype pre\|copy\|rep\|0\|1\|2`, `--bells <0-3>`, `--sep-group <0-63>`, `--sep-record <0-31>`, `--sep-file <0-7>`, `--currency <0-63>`, `--round-bal <0-15>`, `--compound-max none\|3\|7\|unlim\|0-3` |
| Layer 3 | `--acct <0-15>`, `--dir <0-3>`, `--complete`, `--compound`, `--l3-ext <hex8>` |
| Meta 1 / control | `--ack`, `--cont`, `--prio`, `--category <0-15>` |
| Meta 2 | `--archetype <0-15>`, `--time-tier <0-3>` (setup byte auto-inserted) |
| Value / time / task / note | `--value <uint32>`, `--tier <1-4>`, `--sf <0-3>`, `--dp 0\|2\|4\|6`, `--time <0-255>`, `--time-ext <0-65535>`, `--task <hex8>`, `--task-code <0-63>`, `--task-target <0-255>`, `--task-timing <0-255>`, `--note <text>` |
| Enhancement | `--slot-p4 <hex8>` … `--slot-p8 <hex8>`, `--cmd-class <0-15>`, `--cmd-params <0-3>`, `--cmd-p1 <0-255>`, `--cmd-p2 <0-255>`, `--cmd-resp`, `--cmd-chain`, `--tel-type status\|value\|command\|identity\|text\|heartbeat\|priority\|extended`, `--tel-data <0-31>` |
| Meta | `--version` (prints CLI version, NASM version used to build it, protocol revision) |

- **The `--help` gap, precisely stated.** The README says "--help output is
  absent". That is true in one sense and misleading in another. There is **no
  `--help` flag** in `cli_parse.asm` (no such literal exists in the file).
  But there **is** a complete usage message (`usage_msg`, ~20 lines listing
  every flag above), printed to stderr on parse failure. The gap is a
  missing trigger, not missing text: wire `--help` to print `usage_msg` and
  exit 0, and the gap closes.
- **Two copies.** The encoder exists twice: `bitpads/assemblycli/` and
  `Bitpads-CLI/assemblycli/`. They differ in two files
  (`build_ledger.asm`, `build_record.asm`); see A5. Which copy is canonical
  is undecided.

## CLI 2 — the Node decoder (the one the README forgets)

- **What:** `Bitpads-CLI/bin/bitpads.js`, Node, version 1.0.0
  (`const VERSION = '1.0.0'`). "BitPads protocol decoder, inspector, and
  validator. Companion to the assembly encoder in `assemblycli/`."
  (Bitpads-CLI README). Single commit, May 10 2026.
- **What it does:** reads `.bp` files and tells you what is in them. Its
  decode path is in B1; the command table, verified against the dispatch
  table in the file (`case 'decode' | 'inspect' | 'verify' | 'ledger' |
  'signal' | 'repl' | 'version' | 'help'`):

| Command | Description (as the code implements it) |
|---|---|
| `decode <file.bp> [--format plain\|hex\|report\|json]` | Parse the frame; render report (default), annotated hex, or JSON. |
| `inspect <file.bp>` | Annotated hex dump + errors + warnings. |
| `verify <file.bp>` | CRC-15 (Record only), cross-layer note, conservation note, protocol structure, warnings. Two of its checks defer to `ledger` subcommands (B1). |
| `ledger encode --value 4.53 --pair 1` | Encode a BitLedger value record. |
| `ledger decode <hex>` | Decode 5 L3 accounting bytes. |
| `ledger table` | Lists the account pairs. Output says "14 valid standard pairs". |
| `ledger check <file.bp>` | Check a batch file (conservation). Referenced by `verify`; exists as `cmdLedger` subcommand `check`. |
| `signal --category 4 --ack` | Build a Wave signal byte. |
| `repl` | Interactive session, with `crc`, `pairs`, `cats`, `frame`, `decode`, `inspect`, `encode`, `signal`, `ledger` helpers. |
| `help [command]`, `version` | `version` prints the CLI version, protocol identifiers, and whether the assembly encoder binary is found. |

- **The CRC is the same CRC.** The Node `crc15()` is a bit-by-bit LFSR
  whose comment says "exact match of assembly crc15_compute", polynomial
  `0x0003`. The decoder recomputes Layer 1's CRC-15 and reports mismatch
  as an error — so the two CLIs agree on integrity, and `verify` is a real
  second implementation of the check, not a reprint of the encoder's claim.
- **What it does not do:** it does not assemble frames (except `signal`
  and `ledger encode`, which build values, not full frames), and it does not
  replace the encoder. The pipeline is: assembly encodes, Node decodes and
  verifies. Neither CLI alone is the protocol's tooling.

## Where the documents disagree

| # | Standard / doc says | Implementation does | Resolution |
|---|---|---|---|
| 1 | README "Known gaps": "no decoder — the CLI is encode-only". | Node CLI decodes, inspects, verifies, checks batches. | Doc fix: qualify the sentence to the assembly CLI. The gap as written does not exist. |
| 2 | README "Known gaps": "--help output is absent". | A complete usage message exists in `cli_parse.asm`; it prints on parse failure. No `--help` flag triggers it. | Code fix (one flag) or doc fix (say "no --help flag; usage prints on error"). Owner decision; the text already exists. |
| 3 | CLI_GUIDE Part 2 "What Could Be Added": §1 signal-slot data (`--slot-p4 <hex8>` …), §2 task sub-fields (`--task-target`, `--task-timing`). | Both are implemented: `cli_parse.asm` parses `--slot-p4` … `--slot-p8` with `parse_u8_strict` into `BP_CTX_SIGNALS` and sets the `BP_SSP_Px` bits; `--task-target` / `--task-timing` are parsed flags too. | Doc fix: the guide's Part 2 is stale for §1 and §2. Only §3 (compound-entry helper `--compound-pair`) is genuinely unimplemented — no such flag exists in the parser. |
| 4 | Bitpads-CLI README command table: `ledger table` = "All 16 account pairs". | Spec v3 §6.1/§7 and the Node code itself: 14 valid pairs (see B2). | Doc fix (README table wording). |
| 5 | README "Current Status": "The macOS CLI is functional and produces conformant frames for all four frame types". | The Linux port "has been assembled to ELF64 but has not yet been linked or run on a Linux machine" (same paragraph). The Node CLI's `version` reports whether the assembly binary is found — i.e. the tooling expects the encoder beside it. | No disagreement; recorded because the Start page will need to say which CLI runs where. |

## Open questions

1. Which assembly copy is canonical — `bitpads` or Bitpads-CLI? (A5; owner decision.)
2. Should `--help` be wired to the existing usage text (one-flag code fix), or is the usage-on-error behaviour intended?
3. Is the Node CLI's `verify` meant to grow real cross-layer and conservation checks, or is deferring to `ledger decode` / `ledger check` the design?
4. The guide's Part 2 §3 (`--compound-pair` helper) is the only unimplemented item found. Is it wanted?
5. B7 triage found a live defect report in `bitpads/project/debugging/linux/hex dump errors.md`: trace text written into the `.bp` file (and the `.trace` file never written). Is that defect still live, and does it affect the Linux port's status? (B7; gates the Linux-port claim in §"CLI 1".)

## Commands reference

See the two tables above — every flag and command was read from the current
parser (`cli_parse.asm`) and the current dispatcher (`bin/bitpads.js`), not
from the guides. Where a guide lists a flag the parser does not have
(`--compound-pair`), it is called out in disagreement 3. Where the parser
has a flag the guide's "could be added" section lists, that is disagreement
3 as well.

## Sources

- `babbworks/bitpads` master `dffc6d7`: `assemblycli/src/cli_parse.asm`
  (flag table, usage message, slot/task handlers),
  `assemblycli/src/dispatch.asm`, `project/guides/general/CLI_GUIDE.md`
  (Part 1 + Part 2), `project/commands/table_of_commands.md`.
- `babbworks/Bitpads-CLI` main `dbb1804`: `bin/bitpads.js` (v1.0.0),
  `README.md`, `TESTING.md`.
- `babbworks/bitpads-standard` main `b670423`: `README.md` ("Current
  Status" / "Known gaps").
- Verified by reading the code at those revisions, not by running the
  commands against a live instance. No CLI was executed in this pass.
