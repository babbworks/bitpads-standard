# BitLedger core: the 40-bit record and conservation

Kind: overview. Describes: the standard as written — BitLedger Protocol v3.0
and Universal Domain v1.0 at bitpads-standard main `b670423` — and the
implementation where it touches the record (assembly `layer3_build`, Node
`ledger` commands at Bitpads-CLI main `dbb1804`). Home: `overviews/bitledger-core.md` in bitpads-standard. This is BitLedger's
central overview; it is also the BitLedger thread's core piece (see
`a-integration/bitledger/index.md`).

## The record in one paragraph

A complete double-entry transaction encodes in 40 bits — 5 bytes. The record
carries a value, an account pair, a direction, and completeness flags, and
nothing else: no account names, no timestamps, no currency (those live in
the session and batch headers it rides under). The books balance because the
format will not let them do otherwise: every batch of records must sum to
zero, cross-layer flag redundancy makes a mismatched record a protocol
error detectable without a checksum, and the same 40-bit shape that carries
a financial transaction carries propellant mass, power obligations, or any
other conserved quantity — the Universal Domain generalisation. One hundred
transactions cost 4,112 bits (514 bytes: one 64-bit session header, one
48-bit batch header, 100 × 40-bit records), against the spec's own
comparison figure of 50,000–200,000 bytes for JSON. The reduction is
structural, not compressive: nothing is decompressed at the receiver.

## The three layers (plus control)

| Layer | Name | Size | Frequency | Purpose |
|---|---|---|---|---|
| 1 | Session Initialisation | 64 bits / 8 bytes | Once per session | Identity, permissions, session defaults, CRC-15 |
| 2 | Set B Batch Header | 48 bits / 6 bytes | Once per batch | Denomination, precision, currency, separators, rounding balance |
| 3 | Set A + BitLedger | 40 bits / 5 bytes | Once per transaction | Value, flags, accounting classification |
| C | Control Record | 8 bits / 1 byte | On demand | Band change, ACK, batch close, parameter update |

Layer 3 itself splits: bits 1–32 are the value block (Set A), bits 26–32 are
flags — including bit 31, Debit/Credit (0 = credit side, 1 = debit side),
resolved against the account pair — and bits 33–40 carry the account pair
code, direction, completeness and extension (see below). The record is
framed by the BitPads layers around it (B1): in a BitLedger frame the
5-byte record follows Meta bytes 1–2, Layer 1 and Layer 2.

## Design principles (v3 §1.1, in the doc's own terms)

- **Every bit carries meaning.** No field is zero-padded or structurally
  unused. Reserved bits transmit as 1, to prevent zeroed trailing bytes.
- **Accounting integrity at encoding.** Double-entry rules are enforced by
  cross-layer flag redundancy. Mismatches are protocol errors detectable
  without a separate checksum.
- **Defaults cost nothing.** The most common transaction — single unit, exact
  value, standard account pair — uses 40 bits with no extension bytes.
- **Complexity scales with need.** Extension bytes, control records and
  compound markers appear only when the transaction requires them.
- **8-bit block discipline.** All layers are exact multiples of 8 bits.
- **Self-framing session open.** An SOH leading 1-bit triggers the protocol
  with no preamble or sync sequence.
- **Error detection layered.** CRC-15 at Layer 1 protects session identity;
  cross-layer flag validation protects every record; invalid bit states
  provide a third detection layer.

## Value encoding

The value block encodes an amount as an integer multiple of a precision
step, with scaling and decimal position inherited from Layer 2:

- Max Real Value = 33,554,431 × SF / 10^D
- Precision Step = SF / 10^D; Min Non-Zero = the same step.
- Every integer multiple of the step from zero to the maximum is exactly
  reachable; no gaps within a band (v3 §10.1, the Master Formula).

Worked decode examples in the doc (§4.4) run from $4.53 exact to
$1,847,293,651.37 "arbitrary billion-scale, exact via compound". Rounding
is sign-magnitude encoded (bits 26–27, the two-bit rounding signal, §5.1),
with a rounding-balance field in Layer 2 (§3.4) and a conflict-resolution
rule where bits 27 and 32 disagree (§5.2). The encoder's decision algorithm
is §5.4; the verification grids are §10.2–§10.6 (maximum value, precision
step, diagonal symmetry — "the design invariant" — and an absolute ceiling).

## Account pairs and direction

Bits 33–36 carry a 4-bit account-pair code: **14 valid pairs**
(0000–1101). Code 1110 means correction or netting, with inference
suspended; code 1111 is the compound continuation marker — the record
continues a preceding compound group (§7). The full pair table, with
"Direction In Primary" and "Direction Out Primary" per pair, is v3 §6.1.
The debit/credit side is bit 31, resolved with the pair (§5, bit 31 note).

Compound mode: some accounting events need more than one record (a sale
with simultaneous inventory reduction is an income entry plus a COGS
entry). The first record is complete and self-sufficient, with its
Completeness bit (39) set to 1 (Partial) to signal that a continuation
follows; the next record sets its pair to 1111, declaring linkage to the
immediately preceding record. The current Record Separator value in Layer 2
is the implicit identity of the compound group (§7, §7.3 worked example:
sale with COGS recognition). The Compound Mode design note (2,423 words)
argues the tradeoffs and names a "genuine problem case" — it is a design
note, not normative text.

## The Universal Domain generalisation

The Universal Domain doc (v1.0) takes the same 40-bit record and re-reads
it for any conserved quantity. Its core moves:

- **16 flow archetypes** (§3.1), from 0000 Source→Sink (fuel tank to
  thruster, battery to payload) to hierarchical allocation (mission control
  allocating a power budget to a rover subsystem) and beyond.
- **Quantity Type codes** (§4.1, Layer 2 bits 36–41 in Engineering Mode),
  with scaling and decimal position reinterpreted in physical units (§4.2)
  and "gapless coverage confirmed" (§4.3).
- **Engineering-mode reinterpretation** of Layers 1–2 (§5), the conservation
  invariant restated for physical systems with a tolerance (§6), and worked
  examples: spacecraft propellant burn, inter-satellite power debt, a
  compound engine-firing event with ECLSS thermal impact, and an IoT edge
  sensor data-packet accounting case (§7).
- **Transport compatibility** (§8) and the engineering-mode journal-entry
  labels (§10.4) — the point where the record meets a human-readable ledger.

The claim the doc makes, in its own words, is that the conservation
invariant is the same mathematics in every domain, and the record encodes
the invariant rather than asking the application to enforce it.

## Where the documents disagree

| # | Standard / doc says | Implementation or other doc says | Resolution |
|---|---|---|---|
| 1 | Bitpads-CLI README command table: `ledger table` = "All 16 account pairs". | BitLedger v3 §6.1 + §7: **14 valid pairs** (0000–1101); 1110 = correction/netting, 1111 = compound continuation. The Node code itself says "14 valid standard pairs" (`bin/bitpads.js`, `ledger table` output). | Doc fix (README table wording): the table lists 16 codes, 14 of them valid pairs. The README description is wrong; the code and the spec agree. |
| 2 | Site Start page (products/bitledger): "A BitLedger frame that does not balance cannot be constructed." | v3 §1.1: mismatches are "protocol errors detectable without a separate checksum" — detection, not prevention. The README's "conservation enforced at encoding time" sits between the two. | Owner decision / spec-draft wording (Thread C): prevention vs detection is a real claim difference, not a paraphrase difference. |
| 3 | README: "BitLedger v3" and site: v3.0. | Apr 25 2026 release post: "BitLedger v01". | Version reconciliation (Thread C). The v01 post predates the v3 doc; whether v3 supersedes v01 formally is undecided. |

## Open questions

1. Prevention or detection: can a non-balancing frame be constructed at all, or only detected after construction? (See disagreement 2.)
2. The 14-pair table is financial. Does the Universal Domain need its own pair/archetype table, or do the 16 flow archetypes replace pairs in engineering mode?
3. Compound groups are identified implicitly by the Layer 2 Record Separator. Is that sufficient for a receiver that joins a session mid-batch, or does a compound group need an explicit identity?
4. The Compound Mode note names a "genuine problem case" and a recommendation. Does the spec adopt the recommendation, or does it stay a note?

## Sources

- `babbworks/bitpads-standard` main `b670423`: `protocol docs/markdown/
  BitLedger_Protocol_v3.md` (§§1–7, 10, 12–13); `protocol docs/markdown/
  BitLedger_Universal_Domain.md` (§§3–8, 10); `protocol docs/markdown/
  BitLedger_CompoundMode_DesignNote.md`; `README.md` ("The Numbers",
  "How it Works").
- `babbworks/Bitpads-CLI` main `dbb1804`: `bin/bitpads.js` (`ledger table`
  output, `ledger decode`, `ledger check`); `README.md` (command table).
- `babbworks/bitpads` master `dffc6d7`: `assemblycli/src/layers/layer3.asm`,
  `src/builders/build_ledger.asm` (the record as built; see B1).
- Verified by reading the documents and the code at those revisions, not by
  running the commands against a live instance. No record was encoded or
  decoded in this pass.
