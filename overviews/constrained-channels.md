# Constrained channels: how BitPads travels

**Kind:** overview. **Describes:** the standard — `babbworks/bitpads-standard`
(main `b670423`, 2026-06-10): BitPads Protocol v2.0 and BitLedger Universal
Domain v1.0 — and the bitpads.org site text (`babbworks/Bitpads-Website` main
`a79a95f`, 2026-05-10). **Home:** `bitpads-standard`
`overviews/constrained-channels.md`.

This overview gathers what the documents actually say about hostile and
constrained channels. Its sharpest finding is in §4: four mechanisms the site
promises — forward error correction, store-and-forward, idempotent records,
hash chains — have **no normative text anywhere in the protocol documents**.
What the documents do specify is narrower and different: transport-agnostic
payloads, detection (not correction), and NACK-and-retransmit. The
disagreements are named in §6, not smoothed over.

## 1. The claim

BitPads' transport claim, in the README's words, is that the same wire format
works "on a satellite link, an industrial bus, or a standard IP socket without
format changes" (README "Industry Context"). The mechanism behind the claim is
not a transport layer of BitPads' own: the 40-bit BitLedger record is a
self-contained payload that "can be carried inside any transport protocol
without modification" (Universal Domain §8.3). BitPads contributes smallness
and self-checking; the transport contributes routing, delivery, and raw error
correction. That division of labour — transport handles the channel, BitLedger
handles semantic integrity — is the whole design, and every transport claim
below should be read against it.

The frame spectrum is what makes the claim plausible on a constrained link
(BitPads v2 §1.2, §11.1):

| Frame | Min size | Use |
|---|---|---|
| Pure Signal | 1 byte | Heartbeat, ACK request, status flag, presence beacon |
| Wave | 2–6 bytes | Simple value, status, command, short message |
| Record | 13 bytes (104 bits) | Identified transaction, logged event, measurement |
| Full Record, all components | 29 bytes (232 bits) | Identity + value + time + task + note |
| Full BitLedger in BitPads | 28 bytes (224 bits) | Complete double-entry record with CRC-15 |

## 2. The channels named — and where each name comes from

| Channel | Where it is named | Standing |
|---|---|---|
| Satellite link / satellite burst | README ("Industry Context"); site Start page; Jun 12 posts; Universal §8.2 (deep space) | In the standard as a deployment context, not as a transport spec |
| Standard IP socket / Ethernet / IP | README; Universal §8.3 (Ethernet/IP, UDP or TCP) | Specified as a transport (see §3) |
| Industrial bus / factory floor | README; Universal §8.3 (Ethernet/IP, industrial control) | Specified as a transport context |
| CCSDS (spacecraft telemetry) | Universal §8.3; Website engineering (Mars: 500 bytes fits a single 512-byte CCSDS packet) | Specified as a transport |
| DTN / Bundle Protocol | Universal §8.3; Website universal-domain ("Compatible with store-and-forward over DTN if ISL is unavailable") | Specified as a transport; the store-and-forward phrase is Website-only |
| MQTT (IoT edge) | Universal §8.3 | Specified as a transport |
| Raw RF (point-to-point embedded) | Universal §8.3 ("No transport overhead. Minimum 5 bytes per flow event.") | Specified as a transport |
| SMS | Site Start page; Jun 12 "What is BitPads" and "What is BitLedger" posts; Apr 25 v0.1.0 release post | **Site/posts only — appears nowhere in the five protocol docs or the README** |
| Sub-GHz radio | Site Start page; Jun 12 "What is BitPads" post | **Site/posts only** |
| QR code | Site Start page; BitLedger Start page; Jun 12 "What is BitLedger" post | **Site/posts only** |
| KaiOS / feature phones | Jun 12 "What is BitPads" post; Apr 25 v0.1.0 release post | **Posts only** |
| 1960s teleprinter / legacy telegraph | README ("The Vision"); BitPads v2 §9 category 1110 (Telegraph Emulation) | Specified as a stream category (see §3) |

The pattern: every channel named **in the standard** is a transport that
carries the record as a payload. Every channel named **only on the site** is a
bare medium (SMS, QR, sub-GHz, KaiOS) with no encoding, framing, or
delivery rule attached to it anywhere in the documents.

## 3. What is actually specified

### 3.1 Transport compatibility (Universal Domain §8.3)

| Transport | Context | BitLedger's role, as stated |
|---|---|---|
| CCSDS | Spacecraft telemetry | Records as CCSDS packet payload. Transport handles routing; BitLedger handles semantic integrity. |
| DTN / Bundle Protocol | Deep space delay-tolerant networking | Session survives link interruptions. Layer 1 CRC validates session on reconnect. |
| MQTT | IoT edge networks | Records as MQTT message payload. Broker handles delivery; BitLedger handles conservation. |
| Raw RF | Point-to-point embedded systems | Records transmitted directly. No transport overhead. |
| Ethernet / IP | Industrial control, factory floor | BitLedger over UDP or TCP. Batch close control record provides application-layer delivery confirmation. |

Note what is *not* in this table: SMS, QR, sub-GHz, KaiOS. The standard's
transport list is five entries long and every entry is a protocol with
routing and delivery semantics, not a bare medium.

### 3.2 Error detection — three layers, all detection, no correction

Universal Domain §8.1 ("Three-Layer Error Detection") and BitLedger v3 §2.3
(CRC-15 full specification):

| Layer | Mechanism | What it catches | Cost |
|---|---|---|---|
| Session | CRC-15 over Layer 1 (64 bits), polynomial G = x^15 + x + 1 = 0x8003 | Bit flips in sender identity, permissions, domain declaration, session defaults | 15 bits, computed once |
| Record | Cross-layer validation: bit29 = bit37, bit30 = bit38 | Single/double-bit errors in direction or status flags that would post a flow the wrong way | 0 bits — uses existing fields |
| Record | Invalid rounding state: bit26 = 0 and bit27 = 1 | Single-bit corruption in the rounding signal | 0 bits |
| Batch | Conservation invariant + Rounding Balance | Any flow record causing a non-zero batch balance — including phantom flows created by corruption, missing records, or duplicated records | 4 bits in Layer 2 |
| Batch | Batch close record count | Missing or duplicated records in transit. Count mismatch signals an incomplete batch before any records are posted. | 8 bits, one control record |

CRC-15 detection rates (v3 §2.3, over the 49-bit session payload):
single-bit 100%, double-bit 100%, odd-count 100%, burst ≤ 15 bits 100%,
burst > 15 bits 99.997% (undetected probability 2^-15). Implementation cost
is stated as ~150–200 clock cycles for a 49-bit payload.

The deep-space worked case (Universal §8.2) is the documents' own proof of
the design: a cosmic ray flips bit 29 mid-transmission; the transport CRC
passes (bit flip undetected at packet level); BitLedger's cross-layer check
(bit29 ≠ bit37) fails; the record is rejected before posting; a NACK is
sent; retransmission is requested; mass balance is preserved. The stated
division is explicit: "Standard error correction codes at the transport
layer (CCSDS, DTN) handle raw bit errors. BitLedger's conservation-invariant
validation operates at the semantic layer — it catches errors that byte-level
correction misses."

### 3.3 The actual recovery loop: NACK and retransmit

There is no forward error correction in the protocol. Recovery is
acknowledgement-based, in both directions:

- **Session level** (v3 §2.3): CRC-15 over the 64 received Layer 1 bits;
  result 0x0000 → session accepted; non-zero → NACK control byte, session
  rejected, retransmission requested.
- **Record/batch level** (v3 §8, Control Records): 1-byte control records,
  distinguished by a leading 0 bit. Type 011 is ACK/NACK (bit 5 = 0 ACK,
  1 NACK; bits 6–8 carry a batch sequence reference, 0–7). Type 010 is
  Batch close, carrying a record-count confirmation (0–14, or a following
  byte for larger batches) — the mechanism that confirms delivery and
  exposes missing or duplicated records by count mismatch.
- **Enhancement level**: the C0 grammar has compact retransmit requests
  (e.g. BS = "retransmit last unit"; NAK asks for retransmission, distinct
  from CAN which discards without replacement). These are in the Enhancement
  doc, outside this overview's assigned sources, and are noted here only
  because the v2 doc's category table points at them.

### 3.4 Streams and sessions over interrupted links (BitPads v2 §9)

Stream categories (1000–1011, 1100, 1110) open a continuous channel typed by
its category code. The open sequence (§9.1) is: Meta byte 1 declares the
stream category; if Record mode, Meta byte 2 bits 1–4 carry the archetype;
a Stream-Open Control byte (categories 1001, 1100, 1110); a length prefix or
terminator; stream content; category-update control bytes may shift the
codebook mid-stream; the stream closes at length or on a new Meta byte.

Two properties matter for constrained channels:

- **Session survival** (Universal §8.3, DTN row): "BitLedger session
  survives link interruptions. Layer 1 CRC validates session on reconnect."
  No procedure is given for what happens to records sent *during* the
  interruption — see §7, question 5.
- **Rolling codebook** (v2 §9.3): enhancement field 110 bytes inside an
  active enhancement stream update the active codebook; sender and receiver
  derive the shift sequence from the session key. The doc's own warning:
  "This is semantic obscuration, not cryptographic security. It must not be
  relied upon as the sole protection mechanism."

### 3.5 Telegraph emulation — the one specified low-bandwidth mode

Category 1110 (Telegraph Emulation) is a stream category in BitPads v2 §9
and §2.3. The README's Vision states the intent: "legacy-compatible
telegraph emulation that a 1960s teleprinter can receive correctly." This is
the only place in the assigned sources where a named legacy/low-bandwidth
channel gets a specified mode rather than an assertion. Its full grammar
lives in Enhancement §13, outside this overview's assigned sources.

### 3.6 Latency, as the documents treat it

Latency is addressed in exactly one worked case: the Website engineering
page's Mars Colony Supply Chain scenario — "Earth latency 7–30 min —
irrelevant: conservation enforced locally." The point being made is that
conservation is checked at encoding time, before transmission, so
round-trip delay does not affect correctness. No ordering mechanism for
high-latency delivery is specified in the assigned sources; the only
ordering-adjacent fields are the T1S/T2 time blocks (v2 §7) and the
batch-sequence reference (0–7) on ACK/NACK control records (v3 §8).

## 4. What is asserted but not specified

Checked by word-boundary grep across all five protocol docs, the README,
and all 14 Bitpads-Website pages. Each row is a claim the site makes that
has no normative text behind it.

| # | Site claim | Where the site says it | What the documents actually have |
|---|---|---|---|
| 1 | Forward error correction for degraded radio links | BitPads Start page ("Built for hostile channels", §06); "What is BitLedger" post ("The format supports forward error correction for hostile transmission environments") | **Nothing.** No "FEC" / "forward error correction" text in any protocol doc, the README, or the Website. All specified error handling is *detection* (CRC-15, cross-layer, batch conservation) plus NACK-and-retransmit — i.e. ARQ, not FEC. The Website's "burst error" figures are detection rates. |
| 2 | Store-and-forward for intermittent connectivity | BitPads Start page (§06); "What is BitLedger" post ("store-and-forward networks with unpredictable latency") | **One sentence, Website-only:** "Compatible with store-and-forward over DTN if ISL is unavailable" (universal-domain.html). No store-and-forward procedure — no custody, no hop rules, no replay rule — in any protocol doc. The nearest specified behaviour is DTN session survival (§3.4). |
| 3 | Idempotent records ("Resending causes no harm") | BitPads Start page (§06); BitLedger Start page (status row: "Idempotent — Resending causes no harm") | **Nothing.** No "idempotent" text anywhere in the docs, README, or Website. The nearest mechanism is the batch-close record count, which *detects* duplicated records by count mismatch (Universal §8.1) — detection, not safe re-application. There is no dedup key, no replay rule, and no statement that re-applying a record is harmless. |
| 4 | Hash chains for ordering across latency | BitPads Start page (§06); BitLedger Start page (status row: "Ordering — Hash chains for latency environments") | **Nothing.** No "hash chain" text anywhere in the docs, README, or Website. No hash, no chain, no per-record sequence number is specified. Ordering across latency has only the time blocks (v2 §7) and the ACK/NACK batch-sequence reference 0–7 (v3 §8). |
| 5 | SMS / sub-GHz / QR / KaiOS as channels | BitPads Start page (§01, Transport row); BitLedger Start page; Jun 12 posts; Apr 25 v0.1.0 release post ("Payloads are designed to travel as standard SMS messages and self-load on the receiver's device without a data connection") | **Nothing in the standard.** None of these four appears in any of the five protocol docs or the README. The standard's transport list (§3.1) is CCSDS, DTN, MQTT, Raw RF, Ethernet/IP. Whether an SMS encoding or a self-loading receiver exists anywhere is not stated in any assigned source. |

## 5. Size budgets on real links (worked, from the sources)

| Deployment | Wire cost, as stated | Source |
|---|---|---|
| 100 independent BitLedger records, all defaults | 509 bytes (4,072 bits) | v3 §12.2, Scenario A |
| Mars colony daily batch, 100 records × 5 bytes | 500 bytes — "Fits single 512-byte CCSDS packet to Earth" | Website engineering, Scenario 6 |
| 40-satellite LEO constellation, one orbital pass | ~200 records/pass, 1,000 bytes/pass; 3-leg compound transfer 15 bytes | Website engineering, Scenario 3 |
| Factory stamping line, 10K parts/shift | 50,000 records, 50,000 bytes (per the Website's volume table) | Website engineering, volume table |

These budgets are the honest form of the "constrained channel" claim: they
hold because the record is 5 bytes, not because any channel-specific
mechanism is specified. They do not depend on the four un-specified
mechanisms in §4.

## 6. Where the documents disagree

| # | One source says | Another says | Resolution |
|---|---|---|---|
| 1 | Site Start page (§06): FEC, store-and-forward, idempotent records, hash chains are properties of the protocol | Protocol docs: none of the four is specified (§4) | Site fix or spec addition — owner decision. The Start page currently asserts mechanisms with no normative text. |
| 2 | Site Start page (§01) and BitLedger Start page: SMS / satellite burst / sub-GHz / QR are the channels | Universal §8.3 transport table: CCSDS, DTN, MQTT, Raw RF, Ethernet/IP only | Site fix or spec addition. SMS/QR/sub-GHz/KaiOS need either a specified encoding or removal from the channel list. |
| 3 | README ("How it Works" / "Protocol Layers"): Full BitLedger minimum is 22 bytes (named components sum to 22) | BitPads v2 §1.2 and §11.1: Full BitLedger is 28 bytes (224 bits) | Known discrepancy, already in the README's and the inventory's open list. Affects every "fits in X" budget that uses the full frame. Not resolved here. |
| 4 | Website universal-domain.html: "Compatible with store-and-forward over DTN if ISL is unavailable" | Universal Domain .md §8.3 (DTN row): only "session survives link interruptions" | Website-only sentence with no .md counterpart. Either the .md should gain it or the page should not claim it. Direction: Website is the diverged copy; the .md is canonical. |
| 5 | Enhancement doc calls itself "Companion to BitPads Protocol v1.0" | BitPads doc is v2.0 | Version skew, already in the inventory. The telegraph-emulation mode (§3.5) is the one B6 mechanism that touches this skew. |
| 6 | README "Current Status": the assembly CLI is encode-only; "no decoder" is listed as a known gap | Bitpads-CLI `bin/bitpads.js` decodes, inspects and verifies | True of the assembly CLI, false of the project. For B6 it matters because a decoder is what a receiver on a constrained channel would run; the overview does not claim a decoder exists in the assembly CLI. |

## 7. Open questions

1. **Are the four un-specified mechanisms intended, or should the site drop them?** Is forward error correction, store-and-forward, idempotency, and hash chaining on the roadmap for a future spec version — or are they site copy that should be removed from the Start pages and the Jun 12 posts?
2. **SMS / KaiOS / QR: deployment targets or illustrations?** The Apr 25 v0.1.0 post says payloads "self-load on the receiver's device without a data connection". Does such a loader exist (in Workpads, elsewhere), or is this aspirational? If it exists, where is it specified?
3. **Should Universal §8.3 be the normative transport list?** If SMS, sub-GHz, and QR belong, they need entries in that table with a stated BitLedger role, like the five entries there now. If they do not belong, the Start pages should use the table's five.
4. **Is the batch-close count the intended idempotency story?** It detects duplicates by count mismatch. Is that sufficient — i.e. is "a duplicated record is detected and the batch is rejected" the intended semantics — or is a dedup/replay rule needed before "resending causes no harm" can be claimed?
5. **What happens to records sent during a DTN interruption?** The session "survives link interruptions" and Layer 1 CRC "validates session on reconnect", but no source says whether interrupted records are replayed, from where, or in what order. Is that the transport's job entirely, or does BitPads owe a rule?
6. **Is the 28-vs-22-byte discrepancy load-bearing for channel budgets?** The Mars and constellation budgets use 5-byte records, so they are unaffected; any budget using a full BitLedger frame moves by 6 bytes per frame. Should the spec settle this before the channel budgets are quoted on the site?
7. **Does Telegraph Emulation (category 1110) count as the specified low-bandwidth mode?** It is the only named legacy-channel mode in the standard. Should the Start page's channel list point at it instead of at SMS/QR, or alongside them?

---

*Sources: `babbworks/bitpads-standard` main `b670423` — `README.md`
("How it Works", "Industry Context", "The Vision", "Current Status"),
`protocol docs/markdown/BitPads_Protocol_v2.md` §1.2, §2.3, §7, §9
(Stream Architecture), §11.1, `protocol docs/markdown/BitLedger_Universal_Domain.md`
§8 (Transmission Resilience), §10; `protocol docs/markdown/BitLedger_Protocol_v3.md`
§2.3 (CRC-15), §8 (Control Records), §12.2 (efficiency scenarios);
`babbworks/Bitpads-Website` main `a79a95f` — `engineering.html`,
`overview.html`, `universal-domain.html` (store-and-forward sentence);
`babbworks/babb-home` master `355355e` — `products/bitpads/index.html`
(§01, §06), `products/bitledger/index.html`, `_posts/2026-06-12-what-is-bitpads.md`,
`_posts/2026-06-12-what-is-bitledger.md`, `_posts/2026-04-25-bitpads-v01.markdown`
(site claims only — not used as evidence for any protocol property).
Verified by reading the documents at the revisions above, not by running the
CLI or transmitting anything over a live channel. The "no text" findings in §4
are word-boundary greps across all five protocol docs, the README, and all 14
Bitpads-Website pages — a negative result, stated as such, not a claim that
the mechanisms do not exist somewhere unsearched.*
