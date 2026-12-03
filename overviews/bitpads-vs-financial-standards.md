# Accounting protocols closest to BitPads and BitLedger

Kind: research note. Compares BitPads + BitLedger against the closest
real-world financial protocols, with each claim checked against the
protocol docs or public sources. Source working file:
`project/protocol_analysis/How Bitpads Compare - Fin Standards.md`
in bitpads, master `dffc6d7`; BitPads v2 / BitLedger v3 / Enhancement
v2 docs at bitpads-standard main `a0e9167`. Home:
`overviews/bitpads-vs-financial-standards.md` in bitpads-standard.

BitPads with BitLedger as Layer 3 is compact and purpose-built for
low-bandwidth, high-integrity double-entry transmission. A full
ledger record is 28 bytes in the v2 figures: aggressive bit-packing,
14 predefined account-pair codes, compound continuation markers,
tiered value encoding, CRC-15 integrity on the session header, and
the Telegraph Emulation mode.

No widely adopted open protocol matches that combination exactly —
binary-first, compact, and explicitly double-entry. Below are the
closest real-world analogs.

## 1. ISO 8583 — the closest overall for binary compactness

- **Strengths.** An extremely compact binary format built on
  bitmaps: a message type indicator, an 8- or 16-byte bitmap saying
  which data elements are present, then the elements themselves.
  Numeric fields in binary encoding use BCD, two digits per byte.
  A full transaction commonly runs to tens or a few hundred bytes,
  carrying amounts, account routing, direction-like codes, and
  integrity checks.
- **Double-entry aspects.** Payment and transfer messages map
  directly to ledger entries: source to sink, debit to credit.
- **Limitations against BitPads.** Not a native double-entry
  *ledger* protocol. It is optimized for card, point-of-sale, and
  acquirer–issuer messaging — authorization, clearing, settlement.
  It has no account-pair system, no compound markers, no Layer 2
  batch inheritance, and no per-record integrity check of the kind
  BitLedger gets from cross-layer flag validation.
- **Use cases.** Card networks, ATMs, payment gateways. Still the
  reference for real-time financial transaction density.
- **Compactness.** Very close for simple transactions; BitLedger
  usually wins for pure ledger records.

## 2. NACHA ACH files — the closest for batch ledger style

- **Strengths.** Batch-oriented files with fixed-width records
  carrying debits and credits across accounts in a ledger-like
  manner. A file header, batch headers, entry detail records, and
  control records that verify totals and counts. Each record is
  exactly 94 characters.
- **Double-entry aspects.** Explicit debit and credit entries,
  designed to balance.
- **Limitations against BitPads.** Text-based fixed-width, not
  binary: no bit-packed headers, no per-record integrity check, no
  compound continuation markers. Designed for high-volume nightly
  batches, not low-bandwidth real-time use.
- **Modern evolution.** The US payment system is migrating toward
  ISO 20022 — Fedwire cut over in July 2025, CHIPS in April 2024 —
  but the ACH file format itself has no announced replacement; the
  94-character record remains.

## 3. ISO 20022 — the modern financial messaging standard

- **Strengths.** Comprehensive support for payments, account
  statements, and ledger-like reporting: `pain.001` payment
  initiation, `camt.053` statements, and the rest.
- **Double-entry aspects.** Rich support for account
  identification, debits and credits, balancing, and
  reconciliation.
- **Limitations against BitPads.** Primarily XML (and JSON in some
  implementations): namespaced, schema-validated, very verbose.
  Binary encodings exist in some implementations, but nothing as
  aggressively packed as a 5-byte Layer 3 record.
- **Use cases.** Bank-to-bank, corporate treasury, SEPA, FedNow.

## The rest of the field

| Protocol / Format | Compactness | Double-entry focus | Binary? | Notes against BitPads |
|---|---|---|---|---|
| **ISO 8583** | Very high | Medium (transaction) | Yes | Closest binary peer for financial messages |
| **NACHA ACH** | High (batch) | High | No | Strong batch ledger style, but text-based |
| **ISO 20022** | Medium (XML) | High | Partial | Modern standard, but verbose |
| **FIX + FAST** | High (compressed) | Low (trading-focused) | Partial | Excellent for market data, not general ledger |
| **EDI X12 / EDIFACT** | Medium | High (batch) | No | Structured but verbose |
| **Plain-text accounting** (Ledger, hledger) | Medium | Excellent | No | Human-readable double-entry, not for transmission |
| **Proprietary ERP** (SAP IDoc and similar) | High | High | Yes | Very ledger-centric but closed-source |

FIX on its own is ASCII tag-value text; FAST (FIX Adapted for
STreaming) compresses it into a dense binary stream with templates,
presence maps, and stop-bit integers — but it is built for market
data, not for ledger records. Plain-text accounting is the opposite
pole from BitPads: the double-entry semantics are complete and
readable, and the format is not meant to travel. The proprietary ERP
formats are the closest in spirit — banks and ERP systems have run
ultra-compact internal formats for decades — but they are closed.

## Bottom line

- **No public standard is quite as lean and ledger-native** as
  BitLedger for ultra-low-bandwidth scenarios: IoT, satellite
  links, embedded financial devices.
- **ISO 8583** is the nearest peer for raw binary compactness in
  financial messaging.
- **NACHA and ISO 20022** are the nearest for batch-style
  double-entry ledger transfers.

BitPads and BitLedger read as a modern, open evolution of the
ultra-compact proprietary formats banks and ERP systems have used
internally for decades — with cleaner double-entry account-pair
codes, compound support, session-layer integrity, and a telegraph
mode the older systems lack.

The combination that fills the gap:

- a 5-byte Layer 3 double-entry core,
- Telegraph Emulation mode (category 1110),
- the C0 enhancement grammar,
- session and batch layering.
