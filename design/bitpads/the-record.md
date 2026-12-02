---
---
A complete double-entry transaction encodes in 40 bits — five bytes. The record carries a value, an account pair, a direction, and completeness flags, and nothing else. The books balance because the format will not let them do otherwise: every batch of records must sum to zero, and a mismatched record is a protocol error, not a data error an application might notice later.
{: .plain}

### The three layers, plus control

| Layer | Name | Size | Frequency | Purpose |
|---|---|---|---|---|
| 1 | Session Initialisation | 64 bits / 8 bytes | Once per session | Identity, permissions, session defaults, CRC-15 |
| 2 | Set B Batch Header | 48 bits / 6 bytes | Once per batch | Denomination, precision, currency, separators, rounding balance |
| 3 | Set A + BitLedger | 40 bits / 5 bytes | Once per transaction | Value, flags, accounting classification |
| C | Control Record | 8 bits / 1 byte | On demand | Band change, ACK, batch close, parameter update |

Layer 3 itself splits: bits 1–32 are the value block, bits 26–32 are flags — including bit 31, Debit/Credit, resolved against the account pair — and bits 33–40 carry the account pair code, direction, completeness and extension. The record is framed by the BitPads layers around it: in a BitLedger frame the 5-byte record follows Meta bytes 1–2, Layer 1 and Layer 2. The frame pipeline section describes that assembly; this section describes only the record itself.

### What the record carries, and what it does not

The record carries exactly four things: how much, between which two accounts, in which direction, and whether the record is complete. Everything else a ledger normally needs lives outside it. Account names live in the session. Currency, denomination and precision live in the Layer 2 batch header. Timestamps live in the BitPads frame's time component, not in the record. That separation is deliberate: the record is the conserved quantity, and the context that interprets it is stated once per session or batch rather than repeated per transaction. It is also what makes the record domain-general — the same 40 bits carry dollars, kilograms, or watt-hours, because the record never says what it is counting. The batch header does.

### Design principles

BitLedger v3 §1.1 states seven principles, in the doc's own terms. Every bit carries meaning: no field is zero-padded or structurally unused, and reserved bits transmit as 1, to prevent zeroed trailing bytes. Accounting integrity is enforced at encoding: double-entry rules are enforced by cross-layer flag redundancy, and mismatches are protocol errors detectable without a separate checksum. Defaults cost nothing: the most common transaction — single unit, exact value, standard account pair — uses 40 bits with no extension bytes. Complexity scales with need: extension bytes, control records and compound markers appear only when the transaction requires them. All layers are exact multiples of 8 bits. A session opens self-framing: an SOH leading 1-bit triggers the protocol with no preamble or sync sequence. And error detection is layered: CRC-15 at Layer 1 protects session identity, cross-layer flag validation protects every record, and invalid bit states provide a third detection layer.

The principles pull in two directions, and the doc does not hide that. "Every bit carries meaning" and "defaults cost nothing" push toward a minimal record; "complexity scales with need" pushes toward extension mechanisms that complicate the minimal record. The record's actual shape — 40 bits, with extension and compound markers — is the compromise the doc struck. Whether the compromise holds is tested by the value-encoding section (does every amount fit?) and the compound section (do multi-record events fit?).

### The cost, stated honestly

One hundred transactions cost 4,112 bits: one 64-bit session header, one 48-bit batch header, and one hundred 40-bit records. The spec's own comparison figure for the same hundred transactions in JSON is 50,000–200,000 bytes. The reduction is structural, not compressive: nothing is decompressed at the receiver, because nothing was compressed. The record is small because it carries four things and no more, and because the session and batch headers amortise the context across the batch. That is also the record's fragility: a receiver that missed the session or batch header cannot interpret the records at all. The record is self-contained as a unit of conservation, not as a unit of communication.

### Open questions

#### Is the compound group's identity sufficient?

Compound groups are identified implicitly, by the Layer 2 Record Separator value in force. A receiver that joins a session mid-batch, or that missed the record that opened a group, has no explicit group identity to attach a continuation to. Is the implicit identity sufficient, or does a compound group need an explicit identity?
{: data-state="open" data-from="the-record"}

#### Is 40 bits the floor?

The doc presents 40 bits as the complete record. The Enhancement grammar adds signal slots and control bytes around it, and compound mode adds records after it. Is there any transaction the 40-bit record cannot carry even with those mechanisms, or is the record complete by construction?
{: data-state="open" data-from="the-record"}
