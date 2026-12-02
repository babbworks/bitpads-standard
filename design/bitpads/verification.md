---
---
BitPads detects errors; it does not correct them. Three layers of detection — a CRC-15 over the session header, cross-layer flag checks inside every record, and the batch conservation invariant — catch corrupted records, and the recovery loop is acknowledgement-based: reject, send a NACK, retransmit. The transport list the standard actually specifies is five protocols long, and every entry is a protocol with routing and delivery semantics, not a bare medium. Four mechanisms the site promises have no normative text behind them at all.
{: .plain}

### The three detection layers

| Layer | Mechanism | What it catches | Cost |
|---|---|---|---|
| Session | CRC-15 over Layer 1 (64 bits), polynomial x^15 + x + 1 | Bit flips in sender identity, permissions, domain declaration, session defaults | 15 bits, computed once |
| Record | Cross-layer validation: bit29 = bit37, bit30 = bit38 | Single- and double-bit errors in direction or status flags that would post a flow the wrong way | 0 bits — uses existing fields |
| Record | Invalid rounding state: bit26 = 0 and bit27 = 1 | Single-bit corruption in the rounding signal | 0 bits |
| Batch | Conservation invariant + Rounding Balance | Any flow record causing a non-zero batch balance — including phantom flows created by corruption, missing records, or duplicated records | 4 bits in Layer 2 |
| Batch | Batch close record count | Missing or duplicated records in transit | 8 bits, one control record |

The CRC-15 detection rates, as stated in BitLedger v3 §2.3 over the 49-bit session payload, are: single-bit 100%, double-bit 100%, odd-count 100%, burst up to 15 bits 100%, burst over 15 bits 99.997% (undetected probability 2^-15). Implementation cost is stated as roughly 150–200 clock cycles for a 49-bit payload. The deep-space worked case is the documents' own proof of the design: a cosmic ray flips bit 29 mid-transmission; the transport CRC passes; BitLedger's cross-layer check (bit29 ≠ bit37) fails; the record is rejected before posting; a NACK is sent; retransmission is requested; mass balance is preserved. The stated division is explicit: "Standard error correction codes at the transport layer (CCSDS, DTN) handle raw bit errors. BitLedger's conservation-invariant validation operates at the semantic layer — it catches errors that byte-level correction misses."

### The recovery loop

There is no forward error correction in the protocol. Recovery is acknowledgement-based, in both directions. At session level, the CRC-15 is computed over the 64 received Layer 1 bits; result zero means the session is accepted, non-zero means a NACK control byte, session rejected, retransmission requested. At record and batch level, 1-byte control records distinguished by a leading 0 bit carry the loop: type 011 is ACK/NACK (one bit says which, three bits carry a batch sequence reference, 0–7), and type 010 is Batch close, carrying a record-count confirmation — the mechanism that confirms delivery and exposes missing or duplicated records by count mismatch. The Enhancement grammar adds compact retransmit requests of its own (BS asks for the last unit again; NAK asks for retransmission, distinct from CAN, which discards without replacement).

### The transport list, as specified

The standard's transport list (Universal Domain §8.3) is five entries: CCSDS (records as packet payload; transport handles routing, BitLedger handles semantic integrity), DTN / Bundle Protocol (session survives link interruptions; Layer 1 CRC validates the session on reconnect), MQTT (records as message payload; broker handles delivery, BitLedger handles conservation), Raw RF (records transmitted directly; no transport overhead), and Ethernet/IP (BitLedger over UDP or TCP; the batch-close control record provides application-layer delivery confirmation). Every entry is a protocol with routing and delivery semantics. None is a bare medium.

### What is asserted but not specified

Checked by word-boundary grep across all five protocol docs, the README, and all 14 Website pages: four mechanisms the site promises have no normative text anywhere. Forward error correction for degraded radio links — nothing; all specified error handling is detection plus NACK-and-retransmit, i.e. automatic repeat request, not forward error correction. Store-and-forward for intermittent connectivity — one sentence, Website-only ("Compatible with store-and-forward over DTN if ISL is unavailable"); no custody, hop, or replay rule in any protocol doc. Idempotent records ("Resending causes no harm") — nothing; no "idempotent" text anywhere, and the nearest mechanism, the batch-close record count, detects duplicated records by count mismatch, which is detection, not safe re-application. Hash chains for ordering across latency — nothing; no hash, no chain, no per-record sequence number is specified. The site also names SMS, sub-GHz radio, QR codes and KaiOS feature phones as channels; none appears in any protocol doc or the README. The standard's transport list is the five entries above.

### Open questions

#### Are the four un-specified mechanisms intended, or should the site drop them?

Is forward error correction, store-and-forward, idempotency, and hash chaining on the roadmap for a future spec version — or are they site copy that should be removed from the Start pages and the June 12 posts?
{: data-state="open" data-from="verification"}

#### Is the batch-close count the intended idempotency story?

It detects duplicates by count mismatch. Is that sufficient — is "a duplicated record is detected and the batch is rejected" the intended semantics — or is a dedup and replay rule needed before "resending causes no harm" can be claimed?
{: data-state="open" data-from="verification"}

#### What happens to records sent during a DTN interruption?

The session "survives link interruptions" and Layer 1 CRC "validates session on reconnect," but no source says whether interrupted records are replayed, from where, or in what order. Is that the transport's job entirely, or does BitPads owe a rule?
{: data-state="open" data-from="verification"}
