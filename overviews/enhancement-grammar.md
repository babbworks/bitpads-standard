# Enhancement grammar

**Kind:** overview. **Describes:** the standard as written — the Enhancement
Sub-Protocol v2.0 document in `babbworks/bitpads-standard` (main `b670423`),
and the five Bitpads-Website enhancement pages (main `a79a95f`). **Proposed
home:** `bitpads-standard` `overviews/enhancement-grammar.md`.

This overview condenses a 14,918-word specification (2,743 lines, §§1–17 plus
Appendices A–D) and five Website pages (~28,900 words) into one page. It does
not replace them — each section ends by naming the doc section that carries
the detail. Where the documents disagree, the disagreement is named in §11,
not smoothed over.

**What it is not.** This overview describes the standard, not the
implementation. The assembly CLI does contain enhancement modules
(`src/enhancement/`: `c0gram`, `cmd1100`, `ctx1101`, `signals`, `tel1110` —
see §10), but nothing here was verified against a running encoder or decoder,
and no claim in this overview is a claim about what the code does. The one
place the standard and the implementation were compared is noted in §11,
row 15.

## 1. What the Enhancement Sub-Protocol is

The Enhancement Sub-Protocol is an optional module that attaches to any
BitPads transmission to provide "industrial-strength signalling, dynamic
context management, legacy-compatible telegraph emulation, compact command
sequencing, and nested transmission structures" (§1). It adds three new
BitPads categories (1100, 1101, 1110), the C0 Enhancement Grammar with its
signal slot architecture, and a nesting framework with a formally specified
parser stack. "None of these additions are required for standard BitPads
transmissions. Each attaches as a microservice — present only when needed,
costing nothing when absent" (§1).

Its governing principle, stated in §1, is the microservice principle from
the main BitPads specification: "system bytes carry invariant load-bearing
logic; everything else is a module."

**Version skew, stated up front.** The document's title page and §1 call it
"Companion to BitPads Protocol v1.0 | BitLedger Protocol v3.0 | Universal
Domain v1.0", and §2 is a preamble reproducing the v1 architecture ("For
full derivation and rationale see BitPads Protocol v1.0", §2). The BitPads
protocol document is v2.0. The Enhancement document's own additions (Meta
byte 2 bit 8, the Signal Slot Presence byte, categories 1100/1101/1110) are
v2-era features. The document is therefore internally version-split: a v1
preamble carrying v2 additions. Several disagreements in §11 trace to this.
The v2 document, for its part, cites this document as the authority for the
Signal Slot Presence byte, the Layer 1 bit 12 reassignment, and the nesting
code (BitPads v2 §§3.3, 4.1, 4.3).

## 2. Lineage: the five-bit atom

§3 traces the grammar to a 155-year lineage. The claim is that the 3 upper
bits of an 8-bit byte were never systematically used for transmission
signalling, and BitPads reclaims them:

| Year | Standard | Bits | Five-bit role | Upper bits |
|---|---|---|---|---|
| 1870 | Baudot telegraph | 5 | 32 signals | N/A — 5-bit only |
| 1899 | Murray code | 5 | 32 controls, shift states | N/A |
| 1963 | ASCII | 7 | C0 controls 0–31 (lower 5 bits) | Bits 6–7: group identifiers |
| 1986 | ISO 6429 / C1 | 8 | C0 preserved, C1 at 128–159 | Bit 8: Latin-1 / C1 |
| 1991 | Unicode / UTF-8 | 8+ | C0 at U+0000–U+001F, C1 at U+0080–U+009F | Multi-byte above 127 |
| 2025 | BitPads | 8 | C0 code identity in lower 5 bits | Upper 3 bits reclaimed as flag matrix |

§3.2 states the design philosophy as the Sumerian Principle: minimal marks
whose meaning expands through shared context — the signal slot architecture
is the codebook, the enhancement grammar the notation. The same principle
reappears in binary pictography (§9 below): four bits per symbol, sixteen
concepts per codebook.

## 3. The C0 block: which controls are in

§4 assesses all 32 Unicode C0 controls (U+0000–U+001F) against three
criteria: a natural transmission role independent of text formatting; the
ability to carry meaningful flag combinations; safety on declared
enhancement channels. Three outcome tiers: Unconditional, Conditional
(useful but requires non-text channel typing), Excluded (text formatting
only, no transmission role).

The §4.2 assessment table gives these verdicts:

| Verdict | Count | Codes |
|---|---|---|
| CORE | 23 | SOH, STX, ETX, EOT, ENQ, ACK, BEL, DLE, DC1, DC2, DC3, DC4, NAK, SYN, ETB, CAN, EM, SUB, ESC, FS, GS, RS, US |
| INCLUDE | 5 | NUL, BS, CR, SO, SI |
| CONDITIONAL | 4 | HT, LF, VT, FF |

That is **28 unconditional + 4 conditional = 32** — every C0 code usable
given correct channel typing. But §4.4 states the final set as "29
unconditional controls (10 Core + 6 Include + 13 Strong Candidates) and 4
conditional controls", and the §17 glossary repeats "29 unconditional plus 4
conditional". 29 + 4 = 33, which exceeds the 32 codes that exist, and the
10 + 6 + 13 breakdown matches no grouping in the §4.2 table (which has 23
CORE and 5 INCLUDE). The byte-value tables in §5.4 and Appendix A both list
28 codes — the same 28 as the §4.2 table. The "29" figure is therefore
wrong on the document's own evidence, and the Website pages repeat it
("29 unconditional + 4 conditional = 33 total"; "232 distinct typed
events" = 29 × 8). See §11, row 3.

§4.3: the four conditional controls (HT, LF, VT, FF) are excluded from any
channel that may carry text content — their byte values occur frequently in
UTF-8 text and would generate phantom protocol events. Non-text channel
declaration (Category 1101 Context Declaration with encoding type set to
binary) is required before they are active.

§7 then gives every control in the agreed set a full per-code specification
(role, compatible slot positions, all eight flag combinations). Slot codes:
S = Session (P1–P3), R = Record (P4–P8), T = Stream (P9–P11),
W = Wave (P12–P13). Note the section numbering jumps from §7 to §7.2 —
there is no §7.1. §7.6 covers SO/SI as a lightweight codebook toggle pair;
§7.7 covers NUL/BS/CR; §7.8 covers the four conditional controls.

## 4. The grammar: the five-plus-three split

§5 defines the mechanism. At a signal slot position, a byte splits into
two fields (§5.1):

| Bits (doc numbering, MSB-first) | Field | Meaning |
|---|---|---|
| Bit 1 | Flag A — Priority | 0 = normal queue order; 1 = elevated, processed before lower-priority pending items |
| Bit 2 | Flag B — Acknowledge Request | 0 = no confirmation; 1 = receiver must confirm receipt and action, sender buffers until ACK |
| Bit 3 | Flag C — Continuation | 0 = standalone signal; 1 = sequence open, more enhanced C0 bytes follow at the same slot |
| Bits 4–8 | C0 code identity | 5 bits, values 0–31 |

**Plain form (§5.1, §9.5).** When flags are 000, the byte value is 0–31 —
the plain C0 byte, legacy compatible, no escape mechanism needed. Plain BEL
= `000 00111` = 0x07; plain EOT = 0x04; plain ACK = 0x06. A legacy receiver
that knows nothing about enhancement reads bytes 0–31 as standard C0
controls, which is exactly what the 000 form produces.

**Enhanced forms.** With any flag set the byte value is necessarily above
31: Priority BEL = `100 00111` = 0x87; ACK-req BEL = `010 00111` = 0x47;
Continuation BEL = `001 00111` = 0x27; all-flags BEL = `111 00111` = 0xE7.
§5.4 tabulates all eight byte values for each of the 28 unconditional codes;
Appendix A repeats the table with the ASCII/Latin-1 meaning of each enhanced
value noted for collision awareness.

**The eight flag combinations (§5.3):**

| Bits 1–3 | Name | Meaning | Typical use |
|---|---|---|---|
| 000 | Plain | No flags. Legacy compatible. | Simple boundary markers |
| 001 | Continuation only | Sequence open, no urgency, no ACK | Opening a parameter sequence |
| 010 | ACK only | Confirm receipt, standalone | Reliable delivery without urgency |
| 011 | ACK + Continuation | Sequence open, confirm when complete | Fragmented reliable delivery |
| 100 | Priority only | Urgent, no confirmation, standalone | Fire-and-forget urgent signal |
| 101 | Priority + Continuation | Urgent sequence open, no confirmation | Priority parameter sequence |
| 110 | Priority + ACK | Urgent, confirm, standalone | Important alerts requiring confirmation |
| 111 | All flags | Urgent, confirm, sequence open | Emergency with detail following |

**Channel safety (§5.5).** Enhanced bytes (32–255) coincide with ASCII
printable characters, Latin-1 characters, and UTF-8 byte sequences. On a
text channel they would be misread as content. The signal slot architecture
removes the problem structurally: "A signal slot position is a declared
position in the transmission sequence where the decoder expects an enhanced
C0 byte and nothing else. Text content never arrives at a signal slot
position. … The slot position IS the declaration."

**Bit-numbering hazard.** The document numbers bits MSB-first (Bit 1 =
Priority = 0x80). The Website pages number them LSB-first (Bit 8 =
Priority). The bytes are identical; the labels are reversed. A reader
comparing the two will misread every example. See §11, row 13.

## 5. Signal slots P1–P13

§6: signal slots are declared positions where enhanced C0 bytes appear. The
decoder knows slot positions in advance from the Signal Slot Presence byte
and the active category. "The slot position itself is the declaration — no
byte-level type field is needed."

**Slot type taxonomy (§6.1):** A — System Slots (Meta bytes, Layer 1/2;
never enhanced C0); B — Signal Slots (P1–P13; five-plus-three split applies
unconditionally); C — Content Slots (value blocks, note content, stream
data; enhancement NEVER applied); D — Control Slots (control records,
extension bytes; own structures, not signal slots).

**The thirteen positions (§§6.2–6.5, Appendix B):**

| Slot | Layer | Position | Appropriate codes (doc) |
|---|---|---|---|
| P1 | Session | After SOH bit, before Layer 1 remainder | ENQ (handshake), SYN (routine open), BEL (emergency open), SOH+Continuation (sub-session) |
| P2 | Session | After Layer 1, before Layer 2 | ETB (batch boundary), STX+Priority (priority batch), DC2+Continuation (parameters) |
| P3 | Session | After last record, before session close | EOT (end), EOT+ACK (confirmed close), EOT+Continuation (session suspends, will resume) |
| P4 | Record | Before Value block | STX (content begins), BEL (alert), DC2+Continuation (parameters follow) |
| P5 | Record | After Value, before Time | US (separator), RS (boundary), ACK (value received) |
| P6 | Record | After Time, before Task | RS (boundary), DC1 (resume), SYN (sync point) |
| P7 | Record | After Task, before Note | STX (note begins), DLE (mode shift for note encoding) |
| P8 | Record | After final component (post-record) | ETX (record complete), EOT (session end), ETB+Continuation (more records) |
| P9 | Stream | After Meta byte 1, before stream content | STX (stream open), SOH+Continuation (sub-stream), BEL+Priority (urgent stream) |
| P10 | Stream | Before each stream unit (when declared) | SYN (per-unit heartbeat), RS (boundary), CAN (cancel previous unit), BEL+Priority (urgent unit) |
| P11 | Stream | After last stream byte | ETX+ACK (stream complete, confirm), EOT (ends), ETB+Continuation (more blocks) |
| P12 | Wave | After Meta byte 1, before Wave content | STX (content begins), BEL+Priority (urgent), SYN (pre-announce) |
| P13 | Wave | After Wave content | ETX (complete), ETX+ACK (confirm), EOT+Continuation (more Waves follow) |

**Presence declaration (§6.6).** The Signal Slot Presence byte appears when
Meta byte 2 bit 8 = 1 (revised from Reserved; §2.3). It declares which of
the five record-layer slots (P4–P8) are active in this record. Bits 1–5 =
P4–P8 presence; bits 6–8 = reserved, transmit as 1. Session slots (P1–P3)
are declared by the session enhancement flag in Layer 1; stream slots by the
stream type and Stream-Open Control byte. The byte sits at position 3 in the
Record component sequence (§2.6), after Meta byte 2 and before Layer 1.

**Sequences and continuation chaining (§6.7).** Flag C turns any slot into a
variable-length sequence: the decoder reads enhanced C0 bytes at the same
position until C = 0. Rules: (1) all bytes in a sequence share the same C0
code identity, unless the code is ESC (27), which may introduce a new code;
(2) maximum sequence length per slot is policy-configured, default 8;
(3) if exceeded, the receiver sends NAK+Priority and the sender must close
the sequence with C = 0 immediately; (4) on timeout with C = 1, the receiver
sends NAK and resets the slot; (5) if any byte has B = 1, the receiver sends
ACK after each such byte before reading the next. A sequence is repetition
at one position, not structural nesting — it does not push the parser stack.

## 6. The three new categories: 1100, 1101, 1110

§1 introduces the three categories; §2.2 (Role B) and §16 list them in the
final category table. All three are Wave-mode categories (Meta byte 1 bit 1
= 0, bit 4 = 1, bits 5–8 = the code) and none requires Layer 1.

### 6.1 Category 1100 — Compact Command Mode (§11)

Fills the gap between a single Wave command (one Task short form, category
0011) and a full Record (Layer 1 and all component overhead). A queue of
discrete typed commands, each 1–3 bytes.

Wire format (§11.1): `[Meta byte 1: 0xx11100] [P9 stream-open slot,
optional] [1-byte length prefix, optional] [command bytes] [P11 stream-close
slot]`. Close triggers: length prefix exhausted, EOT plain byte (0x04) at
any position, or a new Meta byte.

Command byte: bits 1–3 = command class (8 classes), bits 4–8 = command code
(32 per class). 256 base commands; class 111 (Extended) adds 256 per domain
profile via a following 8-bit code byte.

| Class (bits 1–3) | Name | Key codes (bits 4–8) |
|---|---|---|
| 000 | System Control | 00001 NOP/Ping, 00010 Reset, 00011 Sync, 00100 Checkpoint save, 00101 Checkpoint restore, 00110 Mode shift, 00111 Status request; 11100–11111 = FS/GS/RS/US separator advances |
| 001 | Execute | 00001 Start, 00010 Stop, 00011 Pause, 00100 Resume, 00101 Abort, 00110 Complete, 00111 Retry, 01000 Fire/Actuate, 01001 Release, 01010 Lock, 01011 Unlock, 01100 Open, 01101 Close, 01110 Toggle, 01111 Cycle |
| 010 | Query | 00001 Status, 00010 Health, 00011 Position, 00100 Velocity, 00101 Temperature, 00110 Pressure, 00111 Power, 01000 Fuel, 01001 Battery, 01010 Signal, 01011 Error count, 01100 Queue depth, 01101 Uptime, 01110 Version, 01111 Identity |
| 011 | Configure | 00001 Set value, 00010 Set threshold, 00011 Set mode, 00100 Set rate, 00101 Set address, 00110 Set codebook, 00111 Set archetype, 01000 Enable, 01001 Disable, 01010 Set SF, 01011 Set D, 01100 Set timeout, 01101 Set priority, 01110 Set encoding, 01111 Set domain |
| 100 | Schedule | 00001 At time, 00010 After duration, 00011 At interval, 00100 On trigger, 00101 On threshold, 00110 On sequence complete, 00111 On error, 01000 Cancel schedule, 01001 Defer, 01010 Expedite, 01011 Set deadline |
| 101 | Delegate | 00001 To node, 00010 Broadcast, 00011 Multicast, 00100 Return to originator, 00101 Proxy, 00110 Relay, 00111 Escalate |
| 110 | Conditional | 00001 If value GT, 00010 If value LT, 00011 If value EQ, 00100 If state equals, 00101 If error present, 00110 If connected, 00111 If timeout, 01000 If sequence complete |
| 111 | Extended | Next byte = 8-bit command code |

Signal slots in this mode (§11.3): P9 declared by the category; P10
(before each command) declared by a flag in the Stream-Open Control byte;
P11 always present as the final signal. BEL+Priority in P9 pre-announces an
urgent sequence; CAN in P10 voids the previous command; ETB+Continuation in
P11 announces more command batches follow.

### 6.2 Category 1101 — Context Declaration (§12)

Dynamic context management: declare, update, or switch interpretation
context before a stream opens, mid-stream, or at session level.

**Standalone Wave usage (§12.1).** Meta byte 1 `0x01 1101`, followed by a
Context Declaration Block (1–4 bytes), then the stream or transmission the
context applies to. Block byte 1 packs two nibbles:

| Bits | Field | Values |
|---|---|---|
| 1–4 | Context type | 0001 Activate enhancement grammar; 0010 Deactivate; 0011 Declare codebook index; 0100 Declare archetype; 0101 Declare encoding type; 0110 Declare binary mode window; 0111 Update session parameter; 1000 Declare compound event context; 1001 Pre-declare stream structure; 1010 Suspend error checking; 1011 Resume error checking; 1100–1110 Profile-defined; 1111 Extended (next byte = 8-bit code) |
| 5–8 | Context scope | 0001 Next byte only; 0010 Next N bytes (N in following byte); 0011 Next stream unit; 0100 Until next context declaration; 0101 Until stream close; 0110 Until session close; 0111 Until explicitly deactivated; 1000–1110 N stream units; 1111 Session level (requires Layer 1 ACK) |

**In-stream context opcodes (§12.2).** Within an active enhancement stream,
enhancement field 111 + an opcode byte performs a context operation. The
stream pauses for 2 bytes, context updates, stream resumes. Sixteen opcodes
are defined (0x01–0x0F plus 0xEF): activate/deactivate the grammar, switch
to/return from binary mode, open/close a temporary UTF-8 window, codebook
index update, archetype update, decimal position update, scaling factor
update, suspend/resume stream integrity checking, insert annotation block,
mark compound event boundary; 0x10–0xEE are profile-defined; 0xEF is a session-level
parameter update requiring Layer 1 ACK. (The doc labels the 0x10–0xEE row
"15 slots", which does not match the size of that range — see §11, row 18.) §12.3 restates the scope rule:
single-byte scope is the minimum, session-level scope the maximum, requiring
Layer 1 re-confirmation via ACK.

### 6.3 Category 1110 — Telegraph Emulation Mode (§13)

The full expression of the grammar: every byte in the stream carries legacy
C0 semantics in its lower 5 bits and BitPads flag semantics in its upper 3
bits (§13). Activation: Meta byte 1 `0xx11110`, then a Stream-Open Control
byte, optional length, stream bytes; exit on length exhausted, EOT, or a
new Meta byte (§13.1).

**Stream-Open Control byte (§13.1):** bits 1–4 active archetype (0000–1111,
Universal Domain table); bits 5–6 codebook declaration (00 Universal
archetype codebook, 01 session-declared, 10 shift offset from session
baseline / cipher, 11 extended codebook in next byte); bit 7 cipher shift
active (0 = archetype literal, 1 = offset from session baseline); bit 8
archetype update permitted (0 = persists for the stream, 1 = may update
mid-stream via field 110 bytes).

**C0 separator mapping (§13.2).** In this mode the separator controls map to
Layer 2 separator equivalents, so one byte replaces a Layer 2 retransmission
for separator advances: FS (0x1C) = file separator increment; GS (0x1D) =
group; RS (0x1E) = record; US (0x1F) = sub-record field boundary; EOT
(0x04) = stream close / batch end; ENQ (0x05) = ACK request; ACK (0x06) =
acknowledgement; SOH (0x01) = sub-stream or sub-session open. Enhanced forms
carry the same meaning plus flags (e.g. 0xDC = FS + Priority).

**Rolling codebook (§13.3).** Enhancement field 110 in a stream byte updates
the active codebook; the lower 5 bits carry the new codebook index. Sender
and receiver compute the same shift sequence from a session key established
at Layer 1. "This is semantic obscuration — a natural emergent property of
the flexible codebook system. It is not a cryptographic guarantee and must
not be relied upon as the sole security mechanism for sensitive data."

**Legacy compatibility (§13.4).** A legacy teleprinter sees bytes 0–31 as
standard C0 controls and bytes 32–255 as printable ASCII, Latin-1, or
undefined characters. Structural signals are sent in plain form whenever
correct legacy behaviour is wanted; enhanced forms produce "neutral or
innocuous legacy output … that does not crash the legacy receiver."

**Binary pictography — where it actually lives.** The Enhancement document
does not define binary pictography (nibble streams, 16-entry codebooks).
That material is in the BitPads v2 document (§8.2.1, §9): Note encoding type
10 = binary pictography, 4 bits per symbol, codebook 0001 (spacecraft
status: 0x35 0x60 = Burn complete / Power nominal / Comms nominal /
Nominal), with mid-Note codebook shifts via SO/SI in the P7 slot "when the
Session Enhancement Flag is active", citing Enhancement §7.6. Enhancement
§7.6 does define SO/SI as a lightweight codebook toggle pair, and §13.3
defines the rolling codebook — those are the Enhancement document's
contributions. The Website's Telegraph Emulation II page expands the
pictography material well beyond either document (65,536-codebook extended
index, 16-bit declaration, cipher-XOR description); see §11, row 11.

## 7. Nesting and the parser stack

§8 defines six nesting scenarios, two of which require a parser stack:

| # | Scenario | Stack push? | Outer pauses? | Trigger |
|---|---|---|---|---|
| 1 | Record in Stream | YES | YES | Enhancement field 101 (component escalation) in any stream signal slot |
| 2 | Sub-session in Session | YES | YES | SOH + Continuation in P1 slot |
| 3 | Compound in Stream (escalated record) | Already in | Partial | 1111 continuation marker in a BitLedger record delivered via escalation |
| 4 | Signal Sequence | NO | No (same position) | Continuation flag C = 1 in any signal slot |
| 5 | Fragmented + Signal | Partial (bit 3 only) | No | Meta bit 3 = 1 simultaneously with C = 1 |
| 6 | Context Update in Stream | NO | Brief | Enhancement field 111 + opcode byte in any active stream |

**ParserStateFrame (§8.2).** A complete snapshot of parser context at
nesting entry: outer mode/category/slot/component flags; signal-sequence
state (open, code, count); stream state (bytes remaining, codebook,
archetype, cipher); session/batch context (scaling factor, decimal position,
optimal split, currency); enhancement and continuation state; resume byte
offset. Approximately 20 bytes on a 32-bit embedded device. Stack memory
formula: `hardware_max = floor(available_stack_bytes / 20)` — 64 bytes → 3,
256 bytes → 12, 1 KB → 51. The `ParserStack` class (§8.2) exposes
push/pop/peek, `depth`, `at_limit`, and warns (EM signal, Priority if depth
≥ max − 1) at `warn_at_depth`.

**Operative limit (§8.4):** `effective_depth = min(hardware_max, policy_max,
negotiated_max)`, where `negotiated_max = min(sender_declared,
receiver_declared)`.

**Per-type defaults (§§8.4, 8.6):**

| Nesting type | Default max |
|---|---|
| Record in Stream (component escalation) | 2 per stream |
| Sub-session in Session | 1 (usually) |
| Compound in escalated record | 4 compound chain |
| Signal sequence (C flag) | 8 per slot |
| Context update in stream | 30 opcodes |

**NestingPolicy (§8.6, defaults):** `max_depth = 3`,
`overflow_policy = 'reject'` ('reject' | 'flatten' | 'error'),
`timeout_enabled = False`, `timeout_units = 30`, per-type limits as above,
`warn_at_depth = 2`. Stored as session profile JSON. On overflow with
policy 'reject', push fails and the caller raises `ProtocolError('Nesting
limit exceeded')`; with 'flatten', the implementation emits NAK+Continuation
and treats the inner structure as the same level (§8.3, Appendix C).

**Depth declaration and negotiation (§§8.5, 8.7).** §8.5 says the device
declares nesting capability in Layer 1, with "Layer 1 bits 9 and 12" forming
a 2-bit code: 00 = depth 1 (flat), 01 = depth 2, 10 = depth 4, 11 =
extended, with a Nesting Declaration Extension byte following Layer 1
(bits 1–4 max depth 0–15, bit 5 overflow policy, bit 6 timeout active,
bits 7–8 timeout scale). **This conflicts with the BitPads v2 document**,
which puts the nesting level code in the Session Configuration Extension
byte bits 1–2 (§4.3) — see §11, row 4. Depth negotiation (§8.7) happens at
session open in the P1 slot: the receiver sends DC2 + ACK with a parameter
byte carrying its maximum; both sides take the minimum; if the agreed depth
is 0, the receiver emits EM + Priority ("Nesting not permitted. Flat
sessions only.").

**Context preservation (§8.8).** On push, sender ID, domain, permissions,
session enhancement, scaling factor, decimal position, currency, and
optimal split carry over into the inner structure; stream counter,
codebook, archetype, cipher, compound-open, and records-received reset;
signal-sequence state is saved in the frame. On pop, everything is restored
from the frame except `records_received`, which is not restored (the outer
count is kept). Appendix C adds a nesting-type compatibility matrix
(Record-in-Stream: yes in Stream/Session/Command, no in Record except
compound; Sub-session: yes in Stream/Session, no in Record/Command).

**Conflict resolution (§9).** The five conflicts considered are all resolved
structurally, by position: enhanced C0 vs control records (§9.1), vs
extension bytes (§9.2), ESC in a signal slot vs extended category in Meta
(§9.3), SOH as bootstrap vs SOH as signal code (§9.4 — in IDLE state 0x01
always means session open; in a slot position it means SOH with flags), and
the Plain Form Rule (§9.5). One conflict the document does *not* address:
the upper 3 bits serve both as the P/A/C flag matrix (§5) and as
"enhancement fields" 101/110/111 (§§8, 12, 13) — see §11, row 10.

## 8. The microservice: attachment points and levels 0–5

§10 frames the grammar as a microservice with five attachment points:

| Scope | Attachment point | Activation | Per-transmission overhead |
|---|---|---|---|
| Session | Layer 1 session flag | 1 bit in Layer 1 session defaults | Zero after session open |
| Batch | Layer 2 flag | 1 bit in Layer 2 reserved space | Zero per record in batch |
| Category | Implicit in category | Categories 1100/1101/1110 activate automatically | Zero beyond the category declaration |
| Record | Signal Slot Presence byte | Meta byte 2 bit 8 = 1, then 1-byte presence declaration | 1 byte when any slot active |
| Inline Wave | Meta byte + enhanced bytes | Category 1110 Wave with enhanced C0 bytes | 1 Meta byte + N signal bytes |

Note: §10.2 never names *which* Layer 1 bit is the session flag. The
BitPads v2 document names it: Layer 1 bit 12 (§4.1), with Opposing
Convention displaced to the Session Configuration Extension byte. See §11,
row 5.

**Industrial Strength Spectrum (§10.3):**

| Level | Name | Activation | Cost | Reliability layer added |
|---|---|---|---|---|
| 0 | No Enhancement | Standard BitPads | Zero | Standard protocol validation only |
| 1 | Inline Signals | Category 1110 Wave for pure control | 1 Meta + N signal bytes | Priority, ACK, Continuation on C0 signals |
| 2 | Record Signals | Signal Slot Presence byte in Record mode | 1 byte when slots active | Component boundary signalling, confirmed delivery per record |
| 3 | Batch Enhancement | Layer 2 batch flag | 1 bit | All records in batch can use signals; zero per-record overhead |
| 4 | Session Enhancement | Layer 1 session flag | 1 bit | All control positions in session can use signals; zero per-batch |
| 5 | Full Telegraph Emulation | Category 1110 + session flag | Session flag + stream overhead | Complete Murray-Baudot lineage; all 32 codes active; legacy compatible |

**Interface (§10.4, four operations):** `activate(scope)` →
`EnhancementContext` (scope: SESSION | BATCH | STREAM | RECORD | INLINE;
raises `NestingLimitError`); `signal(c0_code, flags, parameter=0)` → 1–2
byte sequence (raises `InvalidC0Code`, `FlagCombinationError`);
`decode(byte, context)` → `C0Signal | None` (raises `InvalidC0Code`);
`deactivate(context)` (scope-specific teardown).

**Integration examples (§10.5).** Level 1: 2-byte priority alert with ACK
(Meta `0 0 0 1 1110`, then BEL+Priority+ACK `110 00111` = 0xC7). Level 2:
P4 + P8 slots active — presence byte `1000 0100`, P4 STX+Priority 0x82,
P8 ETX+ACK 0x43 — extra cost 3 bytes. Level 4: Layer 1 session flag set,
slots always open, per-record overhead 0 bytes.

## 9. Costs and break-even

**Per-element costs (§15.1):**

| Element | Bits | Bytes | Frequency |
|---|---|---|---|
| Session enhancement flag (Layer 1) | 1 | <1 | Once per session |
| Nesting Declaration Extension byte | 8 | 1 | Once per session (when depth > 4 declared) |
| Signal Slot Presence byte (Meta2 bit8 = 1) | 8 | 1 | Once per record with any slot active |
| Individual signal slot — plain C0 (000) | 8 | 1 | Per slot declared present |
| Individual signal slot — enhanced (001–111) | 8 | 1 | Per slot declared present |
| Signal sequence continuation byte | 8 | 1 | Per additional signal in a C = 1 sequence |
| Stream-Open Control byte (categories 1001/1110) | 8 | 1 | Once per stream |
| Context Declaration Block | 8–32 | 1–4 | Per context change |
| In-stream context opcode (field 111 + opcode) | 16 | 2 | Per in-stream context operation |

**Overhead at each level (§15.2):** Level 0 — 0 everywhere. Level 1 —
1 Meta byte per session, 1 byte per signal. Level 2 — 1 byte (presence) per
record, 1 byte per slot. Level 3 — 1 bit (Layer 2) per session. Level 4 —
1 bit (Layer 1) per session. Level 5 — 1 bit + 1 stream control byte per
session.

**Break-even (§15.3).** Session-level activation (Level 4, 1 bit) versus
record-level (Level 2, 1 byte per record) breaks even at **8 records** —
after 8 records the session flag is cheaper. Batch-level (Level 3, 1 bit per
batch) versus record-level also breaks even at **8 records per batch**. "For
any session with more than 8 records, session-level activation is the
optimal choice. For mixed sessions where only occasional records need
enhancement, record-level keeps overhead proportional to actual use."
The Website nesting page adds a fuller break-even table (application-layer
status byte at 1 byte/record vs enhancement at session scope), which is
consistent with §15.3's 8-record rule.

## 10. Worked examples, in brief

§14 gives five fully annotated examples; the byte counts are the point.

1. **Two-byte priority alert with ACK (§14.1).** Meta `0x1E` (category
   1110), BEL+Priority+ACK `0xC7`, ACK response `0x31`. Total: 2 bytes sent
   + 1 byte ACK = 3 bytes.
2. **Session open with P1 and P2 slots (§14.2).** Layer 1 with session
   flag, P1 ENQ+ACK `0x45`, P2 STX+Priority `0x82`, then Layer 2. Total
   overhead: 2 signal bytes across session setup.
3. **Record with component boundary signals (§14.3).** Meta1 `0x88`,
   Meta2 `0x01` (bit 8 = 1), presence byte `0xCF` (P4+P5+P8), Layer 1,
   P4 STX+Priority `0x82`, 3-byte value ($1,247.50), P5 US+ACK `0x5F`,
   P8 ETX+Priority+ACK `0xC3`. Total signal overhead: 3 bytes + 1 presence
   byte = 4 bytes. (The example first writes the presence byte as `0xC4`,
   then corrects itself to `0xCF` in the text — the corrected value checks
   out; see §11, row 8.)
4. **Telegraph emulation with rolling codebook (§14.4).** Spacecraft
   status stream: Meta `0x1E`, stream-open `0x03`, length 6, BEL nominal,
   BEL+Continuation (burn complete), field-110 codebook shift to index 1,
   DC3 priority fault, ENQ task trigger, abort, EOT. **Two byte values in
   this example do not match their annotations** (see §11, row 8).
5. **Nested sequence: record within stream (§14.5).** 31 bytes total: 1110
   stream open, SYN/BEL heartbeats, BEL+Priority+Continuation `0xA7` at a
   P10 slot triggers component escalation (stack 0 → 1), inner Record
   (Meta1 `0x9F`, Meta2 `0x55`, presence `0x37` for P6+P7, value 450 kg,
   time T+23s, P6 RS sequence, P7 ETX+ACK, P8 ETX+Priority+ACK), pop
   (stack 1 → 0), four SYN heartbeats, EOT. (The presence byte is first
   written as `0x30`, then corrected to `0x37` in the text — the corrected
   value checks out.)

Appendix D is the Protocol Change Log: items 1–30 from BitLedger v3.0,
31–36 from Universal Domain v1.0, 37–58 from this sub-protocol — including
item 37 (Meta byte 2 bit 8 repurposed from Reserved to Signal Slot Presence
flag), 39 (13 slot positions P1–P13), 40 (five-plus-three split), 43–45
(categories 1100/1101/1110), 46–47 (ParserStateFrame/ParserStack), 48 (six
nesting scenarios), 50 (depth negotiation via DC2 in P1), 52 (Layer 1 bits
9+12 nesting code), 56 (in-stream context opcodes), 57 (Levels 0–5), 58
(five attachment points).

## 11. Where the documents disagree

| # | Disagreement | Resolution |
|---|---|---|
| 1 | The Enhancement doc's title page and §1 call it "Companion to BitPads Protocol v1.0" (8 mentions of "v1.0", 4 of "BitPads Protocol v1.0"); §2 reproduces the v1 architecture. The BitPads protocol document is v2.0, and the Enhancement doc's own additions are v2-era | Doc fix — re-issue as companion to v2.0, or owner decision on which version it describes |
| 2 | The §2 preamble is v1: §2.4 Layer 1 bit 12 = Opposing Convention; §2.6 position 5 = BitLedger Context Control byte. The v2 doc (§§4.1, 4.3, 4.4) reassigns bit 12 to the Session Enhancement Flag, moves Opposing Convention to the Session Configuration Extension byte bit 3, and removes the BL Context Control byte. The Website telegraph page sides with v2 ("Layer 1 bit 12 = 1" is the session flag) | Doc fix in Enhancement §2 — update the preamble to v2 |
| 3 | The agreed-set count. §4.4 (and the §17 glossary) say "29 unconditional (10 Core + 6 Include + 13 Strong Candidates) and 4 conditional". The §4.2 table gives 23 CORE + 5 INCLUDE = 28 unconditional; §5.4 and Appendix A both list 28 codes; 29 + 4 = 33 exceeds the 32 codes that exist. The Website repeats it ("29 unconditional + 4 conditional = 33 total") and builds "232 distinct typed events" (29 × 8) on it; the tables imply 28 × 8 = 224 | Doc fix — settle the count at 28 per the tables, and correct the Website's 33 / 232 |
| 4 | Where the nesting level code lives. Enhancement §8.5: "Layer 1 bits 9 and 12" form the 2-bit code (00/01/10/11). The v2 doc §4.3 puts the nesting level code in the Session Configuration Extension byte, bits 1–2, and cites Enhancement §8.5 for the extension byte. The Website nesting page repeats §8.5. Separately, Layer 1 bits 9 and 12 already mean Split Order Default and Opposing Convention in v1 (§2.4), and Split Order / Session Enhancement Flag in v2 — so §8.5 reuses two bits that already have meanings in both versions | Doc fix / owner decision — one home for the nesting code |
| 5 | The session enhancement flag bit is never named in the Enhancement doc: §10.2 says only "1 bit in Layer 1 session defaults". The v2 doc names it (Layer 1 bit 12, §4.1); the Website telegraph page also names bit 12 | Doc fix — cite v2 §4.1 in §10.2 |
| 6 | Signal-slot numbering — three schemes. (a) The doc (§6, Appendix B): P1 session-open, P2 after-L1, P3 session-close, P4 pre-value, P5 post-value, P6 post-time, P7 post-task, P8 post-record, P9 stream-open, P10 per-unit, P11 stream-close, P12 wave-pre, P13 wave-post; SSP byte covers P4–P8 only. (b) The Website grammar page: P3 batch-before-L2, P4 batch-after-L2, P5 record-before-body, P6 record-after-body, P7 wave-before-content, P8 wave-after-content, P9 stream-open, P10 stream-close, P11 record-between-components, P12 batch-close, P13 session-close; its SSP byte covers P1–P8 with P1 = MSB, and it says the presence byte costs "1 byte per session" where the doc says per record. (c) The Website telegraph page: P9–P10 batch open/close, P11 stream-open, P12–P13 wave/inline. The implementation's technical overview adds a fourth scheme, P0–P12 (B1 manifest) | Owner decision — one numbering; the doc's is the candidate canonical, the Website pages need re-derivation |
| 7 | C0 verdicts differ between the doc and the Website grammar page. Doc §4.2: BEL CORE; HT/LF/VT/FF CONDITIONAL; SO/SI INCLUDE; ESC CORE; DLE, DC1–DC4, SYN, ETB, CAN, EM, SUB, FS, GS, RS, US CORE. Website: BEL INCLUDE; HT/LF/VT/FF INCLUDE; SO/SI CONDITIONAL; ESC CONDITIONAL; DLE, DC1–DC4, SYN, ETB, CAN, EM, SUB, FS, GS, RS, US INCLUDE. The Website's per-code "Use" notes also cite its own (different) slot numbers, e.g. STX "at P7 (before Wave content) or P5 (before record body)" | Website fix — re-derive the table from §4.2 / §7; or doc fix if the Website's verdicts are the intended ones |
| 8 | Worked-example byte errors. §14.4: B5 `0x2A` is annotated "BEL+Continuation" but `0x2A` = `001 01010` = LF+Continuation; BEL+Continuation is `0x27`. B7 `0x33` is annotated "Priority, code DC3 (`100 10011`)" but `0x33` = `001 10011` = DC3+Continuation; DC3+Priority is `0x93`. §14.2: "Bits2-4=001 (v1, financial)" — bits 3–4 = 01 is Engineering per §2.4, not Financial (00). §14.3 and §14.5 both write a presence byte, then correct it in the text (`0xC4` → `0xCF`; `0x30` → `0x37`); the corrected values check out, the struck values should be removed | Doc fix — correct the four byte values / labels and delete the struck presence bytes |
| 9 | Context Declaration wire format — incompatible. Doc §12.1 packs type (4 bits) + scope (4 bits) into ONE byte, with types including activate/deactivate enhancement, binary mode window, suspend/resume error checking, pre-declare stream structure, and scopes including "next N bytes", "until next declaration", "N stream units". The Website commands page uses TWO bytes (type byte 0x01–0xFF + scope byte 0x00–0x04, scopes inline/record/batch/category/session) and different types (domain declaration, currency/QTC override, nesting level, signal slot map override) that the doc does not have | Owner decision — these are two different wire formats, not a presentation difference |
| 10 | The upper 3 bits do double duty and the doc never reconciles it. §5 defines bits 1–3 as the P/A/C flag matrix. §§8/12/13 use the same 3 bits as "enhancement fields": 101 = component escalation, 110 = codebook shift, 111 = in-stream opcode. A `110` byte is simultaneously "Priority+ACK" and "shift codebook"; a `101` byte is simultaneously "Priority+Continuation" and "escalate". §9 (conflict resolution) does not cover this | Owner decision / doc fix — state which reading governs in which position |
| 11 | Component-escalation trigger scope. §8.1 says enhancement field 101 "in any stream signal slot" triggers escalation. §8.2's pseudocode requires code BEL (`0b00111`) AND field 101. The Website telegraph page says "flags=101 at a declared signal slot" (any code) | Doc fix — any code, or BEL only |
| 12 | Compound toggle. The Website commands page claims v2 "removed the per-batch compound control byte from Layer 2 in favour of a session-level compound flag" and defines a Category 1101 compound toggle (type 0x01, 4 bytes per toggle, vs 1 byte per batch in v1). The Enhancement doc §2.5 Layer 2 still carries Compound Prefix bits 46–47, and §12 has no compound-toggle type | Doc fix / owner decision — check against the BitLedger v3 compound rules before either text is treated as authoritative |
| 13 | Bit-numbering convention. The doc numbers bits MSB-first (Bit 1 = Priority = 0x80); the Website numbers LSB-first (Bit 8 = Priority). Same bytes, reversed labels | Doc fix — pick one convention and state it in §5.1 |
| 14 | Website-only material. The Telegraph Emulation II page's 65,536-codebook extended index (16-bit declaration) and its cipher-XOR description of codebook shifting appear in neither the Enhancement doc nor the BitPads v2 doc (which defines pictography in §8.2.1/§9 in shorter form, and whose cipher shift, §13.1 bit 7, applies to the archetype code, not the codebook index). The page also states the codebook overhead as "16 entries × 8 bits = 128 bits", an assumption stated nowhere in either doc | Owner decision — fold into the Enhancement doc, or cite v2 and drop the extensions |
| 15 | Standard vs implementation (light check only). The assembly CLI implements signal slots: `signals.asm` builds the SSP byte and emits slot bytes, and it is called from `build_ledger.asm`, `build_record.asm`, and `build_wave.asm` (Bitpads-CLI main `dbb1804`). That sits uneasily with the bitpads-standard README's "signal slot content bytes are declared but not yet written" — but that README line was not a B3 source and was not traced here | Open — see §12, question 6; needs a B4-style verify pass, not a verdict here |
| 16 | Website example errors (commands page). Sequence 1, Phase 2: byte `0x01` is labelled "Class 000 Execute, code 00001 = Start" — class 000 is System Control (Execute is 001), code 00001 in class 000 is NOP/Ping; Start is class 001 code 00001. Example 3's heading says "System Control, class 000" but its byte `0x87` is class 100 (Schedule) code 00111 (On error). The Query response reuses code 00111 (Status request) as the reply — the doc defines no response code | Website fix |
| 17 | Website example error (telegraph page). The embedded-record example opens the inner Record with `0x01` SOH as "Meta byte 1 (Record mode)" — `0x01` has bit 1 = 0 (Wave) and is the Layer 1 bootstrap per §2.7; a Record-mode Meta byte 1 needs bit 1 = 1 (the doc's own Example 5 uses `0x9F`) | Website fix |
| 18 | Small items. ISO 6429 year: doc §3.1 says 1986, Website grammar page says 1976 (neither verified here against the standard's actual first edition). §7 has no §7.1. §12.2 labels the 0x10–0xEE profile-defined range "15 slots", which does not match the range's size. The Website nesting page adds two claims the doc does not make: batch-scope nesting "resets at each batch boundary" and scope levels "nest inside each other in strict containment order" | Doc/website fix; verify the ISO year |

## 12. Open questions

1. **The agreed-set count.** Is it 28 unconditional (per the §4.2 table, §5.4, and Appendix A) or 29 (per §4.4 and the glossary)? The answer changes the "232 distinct typed events" claim to 224.
2. **One slot numbering, or several?** Which of the doc's P1–P13, the Website grammar page's P1–P13, the Website telegraph page's P9–P13, and the implementation's P0–P12 is canonical — and do the Website pages get re-derived, or does the doc?
3. **Which context-declaration wire format?** The doc's one-byte type+scope nibbles, or the Website's two-byte type + scope? They cannot both be the wire format.
4. **Where does the nesting level code live?** Layer 1 bits 9+12 (Enhancement §8.5), or the Session Configuration Extension byte bits 1–2 (BitPads v2 §4.3)? And what happens to the bits' other meanings either way?
5. **Which reading governs the upper 3 bits?** In a 1110 stream, is `110` a Priority+ACK signal or a codebook shift — or both, with position deciding? The doc needs one sentence saying so.
6. **Does the implementation match the standard on signal slots?** The assembly CLI has `signals.asm` wired into all three builders, against the README's "signal slot content bytes are declared but not yet written". Which statement is current, and does the Node CLI (`bin/bitpads.js`) decode categories 1100/1101/1110 at all? Neither was traced in this piece.
7. **Is binary pictography part of this sub-protocol?** The v2 doc defines it and cites Enhancement §7.6; the Enhancement doc itself never defines nibble streams. Should the synthesized spec (Thread C) fold pictography into the Enhancement section, or keep it in the BitPads v2 section with a cross-reference?
8. **The compound toggle.** Is the Website's 4-byte Category 1101 compound toggle the intended v2 mechanism, or does the Layer 2 Compound Prefix (§2.5) still govern? The BitLedger v3 compound rules are the arbiter and were not consulted here.
9. **The "232 events" claim.** If the count settles at 28, does the Website's headline number become 224, and does the "29 agreed controls" language go from every enhancement page at once?

## 13. Commands

There are no commands in this overview. The Enhancement Sub-Protocol is a
wire format, not a CLI surface: no command in `bin/bitpads.js` or the
assembly CLI was verified as part of this piece. The implementation's
enhancement modules (`c0gram`, `cmd1100`, `ctx1101`, `signals`, `tel1110`
in `assemblycli/src/enhancement/`) are named in §11 row 15 / §12 question 6
only as a scope note for a later verify pass.

---

*Sources: `babbworks/bitpads-standard` main `b670423` —
`protocol docs/markdown/BitPads_Enhancement_Subprotocol_v2.md` (2,743 lines,
14,918 words, §§1–17, Appendices A–D); `babbworks/Bitpads-Website` main
`a79a95f` — `enhancement-grammar.html`, `enhancement-commands.html`,
`enhancement-nesting.html`, `enhancement-telegraph-1.html`,
`enhancement-telegraph-2.html`. Cross-checked (not sourced) against
`babbworks/bitpads-standard` main `b670423` —
`protocol docs/markdown/BitPads_Protocol_v2.md` §§3.3, 4.1, 4.3, 8.2.1, 9,
10.1, and `babbworks/Bitpads-CLI` main `dbb1804` —
`assemblycli/src/enhancement/*.asm` and its callers in
`assemblycli/src/builders/*.asm`. Verified by reading the documents at
`b670423` / `a79a95f`, not by running the commands against a live instance.
No frame was assembled or decoded live.*
