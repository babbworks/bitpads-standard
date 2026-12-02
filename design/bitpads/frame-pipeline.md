---
---
A BitPads transmission is assembled, not written. The sender gives flags to an encoder; the encoder unpacks them into a context block, routes by frame type to one builder, and writes the frame byte by byte into a buffer. On the other side a decoder reads the file, parses the meta bytes first, then the session header, recomputing the CRC-15 and reporting a mismatch as an error. There is no schema lookup and no handshake anywhere in the path: the first byte declares the frame, and the receiver expands it from the shared codebook.
{: .plain}

### Capture: flags into a context block

The assembly encoder reads its arguments and populates `bp_ctx`, a 256-byte flat structure on the stack, passed by pointer to every function that follows. It is the complete specification of one transmission in unpacked canonical form: type code, domain, permissions, 32-bit sender ID, enhancement flag, category, value with tier and scaling and decimal position, time, task, note, archetype, Layer 2 fields, Layer 3 fields, frame control, output path and mode, repeat count, and signal slots. No global state is used. Wire-format packing — shifting, masking, splitting across byte boundaries — happens only in the layer and component builders, never in the context block. The separation is the design: the context block says what the transmission is; the builders say how it is laid out on the wire.

The Setup Byte is never given by the user: it is auto-inserted when tier, scaling factor or decimal position deviate from the session defaults. The encoder decides what the wire needs; the user decides what the transmission means.

### Encode: one builder per frame type

The dispatcher routes on frame type: Pure Signal (1 byte), Wave (2–6 bytes), Full Record (12–21 bytes), BitLedger (28+ bytes), and Telemetry, which is a routing shorthand rather than a fifth builder — dispatch switches the domain to engineering and forces the category to Telegraph Emulation, so the Wave builder handles it. A Record assembly pass runs in a fixed order: Layer 1 (8 bytes, CRC-15 embedded into bytes 6–7), Layer 2 (6 bytes, only if requested), the two meta bytes, the signal-slot presence byte with its first signal (only if enhancement is on and slots are set), the auto-inserted Setup Byte, value, time, further signals at their defined positions, task, note, then I/O. Each builder receives the context block and a write position, returns the bytes written, and the caller advances the buffer pointer by that amount. No post-processing, no rewriting.

Layer 1 is an 8-byte session header: byte 0 is the start-of-heading bit plus domain and permissions; bytes 1–5 carry the 32-bit sender ID; byte 6 carries the sub-entity least significant bit plus the high bits of the CRC-15; byte 7 carries the low bits. The CRC-15 is computed over the 49-bit payload with polynomial x^15 + x + 1. Any change to sender, domain, permissions or sub-entity invalidates it.

### Decode and verify: the Node decoder

The Node CLI is the only decoder in the project. Its read path parses in transmission order: Meta Byte 1, then Meta Byte 2 — a truncated file produces a "Meta Byte 2 missing" error — then Layer 1, recomputing the CRC-15 with a bit-by-bit shift register the code comments describe as an exact match of the assembly computation, and pushing a "Layer 1: CRC-15 mismatch" error on failure. Wave frames have no Layer 1, so verification reports CRC-15 as not applicable for them.

Two of the verifier's checks are placeholders, not checks, and the documents say so. Cross-layer validation defers to the ledger decoder, and the conservation check defers to the ledger batch check, with the note that it "requires full batch." The batch check itself exists as a subcommand. The deferral may be the intended design — conservation is a property of a batch, and a single-frame verifier cannot judge it — or it may be unfinished work. The pipeline section records the deferral; it does not decide which.

### Where the sources disagree

Three disagreements bear directly on the pipeline, and none is resolved here. First, the footprints: the README says a Record is 13–29 bytes and a BitLedger frame 22–28+ bytes; the dispatch comments say Record 12–21 bytes and Ledger 28+ bytes; the v2 doc §11.1 gives a third table. The 28-vs-22-byte gap the README names as a known gap is real and unresolved, and no one footprint should be quoted as the footprint. Second, the slot numbering: the Enhancement doc counts 13 signal positions P1–P13, while the technical overview counts P0–P12 — the numbering is off by one somewhere. Third, the README's "no decoder — the CLI is encode-only" is true of the assembly CLI and false of the project: the Node CLI decodes, inspects and verifies.

### Open questions

#### Which footprint table is normative?

The README's, the v2 doc §11.1's, or the dispatch comments'? And is the 28-vs-22-byte gap a spec error, a session-config difference, or a real minimum-vs-typical distinction? Only measuring assembled frames settles it, and no frame was assembled or decoded in the work behind this index.
{: data-state="open" data-from="frame-pipeline"}

#### Is the P0–P12 vs P1–P13 numbering a doc error, an overview error, or a genuine CLI-vs-spec difference?

The assembly code reserves signal storage for P4–P8 only, which agrees in both numberings. The disagreement is in the naming, not in the storage — but naming is what a receiver implements against.
{: data-state="open" data-from="frame-pipeline"}

#### Does the verifier's conservation check need a real implementation, or is the deferral the intended design?

If conservation is a batch property, a single-frame verifier cannot judge it, and deferring to the batch check is correct. If the verifier is meant to judge what it can of a single frame, the deferral is a gap. The distinction is a design decision, not a bug report.
{: data-state="open" data-from="frame-pipeline"}
