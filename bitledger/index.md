# BitLedger canonical subset — index (A6)

Kind: integration index. Describes: the standard as written, for the
BitLedger thread. Home: `bitledger/` in bitpads-standard, as an
index pointing at the documents that already live there — this file gathers
them, it does not move or copy them.

## Why this file exists

BitLedger has its own standing (own catalogue entry, own site Start page),
but its own repos hold nothing: `bitledger-standard` is a LICENSE plus a
2-line README, and `bitledger` is empty. Every substantive BitLedger
document lives inside `bitpads-standard`. Until the owner decides whether
bitledger-standard gets built up with real content (INVENTORY.md decision
10), BitLedger's Design and Spec material is this subset, with provenance.

## The subset

| Document | Location (bitpads-standard main `b670423`) | Words | What it is |
|---|---|---|---|
| BitLedger Protocol v3.0 | `protocol docs/markdown/BitLedger_Protocol_v3.md` | 7,838 | The core 40-bit double-entry record: Layer 1 session, Layer 2 batch header, Layer 3 value block + flags, CRC-15, compound continuation, worked decode examples. |
| BitLedger Universal Domain v1.0 | `protocol docs/markdown/BitLedger_Universal_Domain.md` | 6,118 | The same record generalised to any conserved quantity: 16 flow archetypes, quantity-type codes, engineering-mode reinterpretation of Layers 1–2, worked physical examples (propellant, power debt, IoT). |
| BitLedger Compound Mode (design note) | `protocol docs/markdown/BitLedger_CompoundMode_DesignNote.md` | 2,423 | The `1111` continuation marker, sub-types, the completeness bit, the four tradeoffs, the genuine problem case, and the recommendation. A design note, not a specification — see below. |
| BitPads README, BitLedger passages | `README.md` (§§ "What is it?", "How it Works", "Protocol Layers", "The Numbers") | — | The 40-bit claim in one paragraph each: the record, the layers, the numbers. |
| BitLedger on bitpads.org | `Bitpads-Website/bitledger.html`, `compound-mode.html`, `universal-domain.html` (main `a79a95f`) | — | The published HTML presentations of the same three documents. |

The `.docx` originals of all three documents sit beside the `.md` files in
`protocol docs/docx/`; the `.md` files are the usable canonical text.

## What is NOT in this subset

- The BitPads v2 doc and the Enhancement v2 doc: BitLedger's parent and its
  enhancement layer. BitLedger's Design page will link to them, not absorb
  them. (The BitPads v2 doc is the one that defines Meta bytes and Layers
  1–2, which the BitLedger record rides on.)
- The assembly encoder (`bitpads` / `Bitpads-CLI` `assemblycli/`): the
  implementation of the record, not its specification. B1 and B4 cover it.
- Anything from `bitledger-standard` or `bitledger`: there is nothing to take.

## Status labels that matter

- BitLedger Protocol **v3.0** and Universal Domain **v1.0** are the versions
  asserted by the documents themselves. The site Start page says v3.0; the
  Apr 25 2026 release post says "BitLedger v01". That gap is the version
  reconciliation in Thread C, not something this index resolves.
- The Compound Mode document is a **design note**: it argues, recommends,
  and names a "genuine problem case". It is not normative text. Any spec
  draft (Thread C) must cite it as a note, not quote it as a rule.

## Open questions

1. Does bitledger-standard get built up with these three documents (moved or
   copied), or does BitLedger's Design/Spec go on citing bitpads-standard?
2. Should the catalogue `code_url` for BitLedger be corrected from the empty
   `babbworks/bitledger` repo to `bitledger-standard` (or to
   bitpads-standard)?

## Sources

- `babbworks/bitpads-standard` main `b670423` (2026-06-10): the three
  markdown docs, the `.docx` originals, `README.md`.
- `babbworks/Bitpads-Website` main `a79a95f` (2026-05-10): the three HTML pages.
- `babbworks/bitledger-standard` main `f3b18b7` (2026-04-26) and
  `babbworks/bitledger` (empty): checked, found to hold nothing.
- Verified by reading the files at those revisions, not by running anything.
