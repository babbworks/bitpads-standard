# Consolidated BitPads specification — DRAFT (Thread C)

Kind: spec draft. Status: **draft, unversioned, not adopted, not released.**
Version number, status, and whether it supersedes anything are the owner's
decisions — they are left as TBD below, deliberately. Describes: the standard
as written in the five protocol docs at bitpads-standard main `b670423`,
reconciled against the v0.1.0 release (Apr 25 2026) and the site Start pages.
Home: `spec/` in bitpads-standard, with a version register
(`spec/versions/index.json`, Stream pattern) once the owner sets the version.

## §0. How this draft was assembled

Base text, section by section, from:

| # | Document | Version asserted | Words | Role in this draft |
|---|---|---|---|---|
| D1 | BitPads Protocol | v2.0 | 5,484 | The meta layer: Meta bytes, Layers 1–2, frame spectrum, component order. |
| D2 | BitPads Enhancement Sub-Protocol | v2.0 | 14,918 | C0 grammar, signal slots, nesting, compact commands, telegraph. |
| D3 | BitLedger Protocol | v3.0 | 7,838 | The 40-bit record: Layers 1–3, CRC-15, value encoding, account pairs. |
| D4 | BitLedger Universal Domain | v1.0 | 6,118 | The record generalised to any conserved quantity. |
| D5 | BitLedger Compound Mode | design note (no version) | 2,423 | The 1111 continuation marker, tradeoffs, recommendation. Not normative. |

Plus the bitpads-standard README (278 lines) as the front matter and the
status record, and the overviews B1 (pipeline), B2 (BitLedger core), B3
(Enhancement), B4 (two CLIs), B6 (constrained channels) as non-normative
companions — **cited, not absorbed**. Where an overview disagrees with a
doc, the disagreement is listed in §5 below, not resolved by rewriting the
doc.

Method: every section below names its base document and section. Every
change against the previous published versions is listed as a delta in §4 —
never silently merged. Anything the base docs do not settle is carried as an
open item in §6, not filled in by invention.

## §1. The frame (base: D1 §§1–4, 10–11; B1)

1.1 Every transmission begins with Meta Byte 1, which declares frame mode,
content flags and enhancement state before the receiver processes a payload
byte. (D1 §1, §2; README "How it Works".)
1.2 Four frame types exist on one spectrum: Pure Signal (1 byte), Wave
(anonymous value), Full Record (identity + value + optional time, task,
note), BitLedger frame (complete double-entry record). (D1 §1.2; README.)
1.3 Layer 1 (8 bytes) carries sender identity, domain, permissions and a
CRC-15 over the 49-bit payload, polynomial x^15 + x + 1. Layer 2 (6 bytes)
carries currency, scaling and precision defaults inherited by the batch.
Layer 3 is the 5-byte BitLedger record. (D1 §§3–4; D3 §§2–4; B1.)
1.4 Component order in Record mode is fixed (D1 §10.1): Layer 1, Layer 2
(if present), Meta 1, Meta 2, signal-slot presence + P4 (if enhanced),
Setup (auto-inserted), value, time, signals P5–P7, task, note.
1.5 Footprints: **unresolved** — see delta D-01 in §4 and open item O-01
in §6. This draft does not assert a footprint table.

## §2. The BitLedger record (base: D3; B2)

2.1 A complete double-entry transaction encodes in 40 bits (5 bytes): value
block (bits 1–32), flags (bits 26–32, incl. bit 31 Debit/Credit), account
pair + direction + completeness + extension (bits 33–40). (D3 §§3–5.)
2.2 Account pairs: 14 valid codes (0000–1101); 1110 = correction/netting
(inference suspended); 1111 = compound continuation marker. (D3 §6.1, §7.)
2.3 Value: Max Real Value = 33,554,431 × SF / 10^D; every integer multiple
of the precision step is exactly reachable within a band. (D3 §10.1.)
2.4 Conservation: the batch must sum to zero; mismatches are protocol
errors detectable by cross-layer flag redundancy without a checksum, in
addition to the Layer 1 CRC-15. **Whether a non-balancing frame cannot be
constructed at all, or can be constructed and is detected, is unresolved**
— see delta D-05 and open item O-02. This draft states detection, which is
what D3 §1.1 says, and flags the site's stronger wording.
2.5 Compound mode: first record complete with Completeness bit 39 = 1
(Partial); continuation records set pair 1111; the Layer 2 Record Separator
is the implicit group identity. (D3 §7.) The Compound Mode design note
(D5) is cited as a note, not as normative text.

## §3. The Universal Domain (base: D4; B2)

3.1 The same 40-bit record carries any conserved quantity: 16 flow
archetypes (§3.1), quantity-type codes (Layer 2 bits 36–41 in Engineering
Mode, §4.1), scaling/decimal position in physical units (§4.2).
3.2 The conservation invariant applies with a tolerance in physical systems
(§6.3); error detection is three-layer (§8.1).
3.3 Worked cases (spacecraft propellant, inter-satellite power debt,
compound engine firing, IoT sensor accounting) are examples, not additional
normative rules.

## §4. Enhancement (base: D2; B3)

4.1 The Enhancement Sub-Protocol is an optional module: three new categories
(1100 compact command, 1101 context declaration, 1110 telegraph), the C0
Enhancement Grammar with signal slots P1–P13 (S = P1–P3, R = P4–P8,
T = P9–P11, W = P12–P13), nesting with a formally specified parser stack,
and microservice levels 0–5. (D2 §§2–15; B3.)
4.2 Slot numbering is P1–P13 per D2. The technical overview's "P0–P12" is
recorded as a disagreement (delta D-04), not adopted.
4.3 Signal-slot content bytes are declared but, per the README's own Known
gaps, not yet written by the encoder. This draft does not claim otherwise.

## §5. Deltas — every change vs the previous versions, listed

| # | Change | Against | Basis |
|---|---|---|---|
| D-01 | Footprint table **withheld** (no normative footprints asserted). | v0.1.0 release, D1 §11.1, README, dispatch comments — all four disagree (Record 13–29 vs 12–21; Ledger 22–28+ vs 28+). | B1 disagreement 1; README Known gaps (28-vs-22). Resolving it is owner work, not drafting work. |
| D-02 | "Companion to BitPads Protocol v1.0" (D2 header) corrected to v2.0. | D2 as written. | D1 is v2.0; D2's own changelog is a v2 document. A one-line correction, listed here rather than silently fixed. |
| D-03 | README "no decoder — the CLI is encode-only" qualified to the assembly CLI. | README "Current Status". | B4 disagreement 1: the Node CLI decodes/inspects/verifies. |
| D-04 | Signal slots numbered P1–P13 (D2), not P0–P12 (technical overview). | Technical overview (`bitpads/project/overviews/`). | D2 §6.5 + glossary; `table_of_commands.md` ("all 13 signal positions"). The overview is the outlier. |
| D-05 | Conservation stated as **detection** (D3 §1.1), with the site's "cannot be constructed" wording flagged, not adopted. | Site Start page (products/bitledger). | B2 disagreement 2. Prevention vs detection is a claim difference. |
| D-06 | README Document Index paths corrected (`docs/…` → `protocol docs/markdown/…`). | README as published. | A1: the old paths do not exist in the repo. |
| D-07 | `ledger table` described as 16 codes, 14 valid pairs (not "all 16 account pairs"). | Bitpads-CLI README command table. | B2 disagreement 1; D3 §6.1; Node code's own output. |
| D-08 | Transport mechanisms (FEC, store-and-forward, idempotent records, hash chains) **not** claimed as specified. | Site Start page "Built for hostile channels" (§06). | B6: none of the four has normative text in D1–D5, the README or the Website. What is specified is detection + NACK-and-retransmit. This draft does not repeat the site's promise. |
| D-09 | "Protocol Change Log (Appendix D of the Enhancement Sub-Protocol)" — **not verified**. The Enhancement doc as converted to `.md` was checked for an Appendix D; see open item O-05. | README citation. | Awaiting a check against the `.docx` original (the `.md` conversion may have dropped appendices). |
| D-10 | Version history stated as: v0.1.0 release (Apr 25 2026) → D1 v2.0, D2 v2.0, D3 v3.0, D4 v1.0 as the current documents, with no formal supersession recorded between them. | Catalogue status "version history under reconciliation". | INVENTORY.md spec gap. Formal supersession is an owner decision (§7). |

## §6. Open items carried forward (not smoothed over)

- O-01 Footprints: which table is normative, and is 28-vs-22 a spec error, a
  session-config difference, or minimum-vs-typical?
- O-02 Prevention vs detection for conservation (D-05).
- O-03 Compound group identity: is the implicit Layer 2 Record Separator
  sufficient for a receiver joining mid-batch?
- O-04 The Compound Mode note's recommendation: adopted or left as a note?
- O-05 The Protocol Change Log (Appendix D): does it exist in the `.docx`
  original, and should it become the version register's changelog?
- O-06 `--help` wiring (one-flag code fix) and `verify`'s deferred checks
  (B4).
- O-07 The Linux port's true status: the backlog says never linked or run;
  the debugging notes show it running with a live trace defect (B7).
- O-08 Transport mechanisms (D-08): future spec work, or should the site
  drop the four promises?
- O-09 Signal-slot content bytes: declared but not written (README Known
  gaps). Test vectors: none exist (README Known gaps). Both stay open.

## §7. Decisions reserved for the owner

1. **Version number** of this consolidated spec (a new consolidated version?
   v2.1? something else?).
2. **Status** (Draft, as now, or under consideration).
3. **Supersedes:** does it supersede the v2/v3 docs, the v0.1.0 release, both,
   or neither (in which case it is a consolidation, not a new version)?
4. **Where the version register lives:** `spec/versions/index.json` in
   bitpads-standard (Stream pattern), or elsewhere.
5. **BitLedger's half:** does this consolidated spec cover BitLedger, or does
   BitLedger get its own versioned spec (and if so, from bitledger-standard
   once it holds content, or from here)?

## Sources

- `babbworks/bitpads-standard` main `b670423`: README.md; the five protocol
  docs (D1–D5).
- `babbworks/bitpads` master `dffc6d7`: assembly CLI (B1/B4 verification).
- `babbworks/Bitpads-CLI` main `dbb1804`: Node CLI (B1/B4 verification).
- Enrichment pieces A1–A7, B1, B2, B4, B5, B6, B7 (cited, not absorbed).
- Verified by reading the documents and code at those revisions. This draft
  asserts nothing that is not in D1–D5, the README, or a cited overview;
  everything it changes is listed in §5.
