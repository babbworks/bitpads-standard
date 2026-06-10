

**BITPADS**

**UNIVERSAL COMMUNICATION PROTOCOL**

*Specification v1.0  —  The Meta Layer for BitLedger*

*From a single heartbeat byte to a fully identified,*

*timestamped, valued, tasked civilisational record —*

*in as few as one byte.*

Companion to BitLedger Protocol Specification v3.0

and BitLedger Universal Domain Specification v1.0

# **1\.  PHILOSOPHY AND FIRST PRINCIPLES**

BitPads is the outermost layer of the BitLedger protocol family. Where BitLedger defines how to encode a financial or physical transaction with perfect fidelity in 40 bits, and the Universal Domain extends that to any conserved quantity in any engineered system, BitPads defines the meta layer that wraps all of it — the civilisational unit of communication.

The design draws its first principles from the oldest communication systems in human history. Sumerian accounting tokens, cuneiform clay tablets, and tally sticks all share a common architecture: a compact mark that carries expanded meaning at the receiver's end because both parties share a codebook. The mark itself is minimal. The meaning is rich. The codebook is held in shared context, not transmitted with every message.

*BitPads formalises this ancient principle in binary: a Meta byte declares the type and shape of what follows. The receiver, knowing the type, knows exactly how to expand the meaning. The common case costs one byte. Complexity attaches on demand, as modules, at exact cost proportional to the complexity it expresses.*

## **1.1  The Microservices Architecture Principle**

Every design decision in BitPads is governed by one architectural principle: the system bytes carry only invariant, load-bearing logic. Everything else is a module.

   
  CORE INFRASTRUCTURE (always present when needed, never wasteful):  
    Meta byte 1    — universal transmission header  
    Meta byte 2    — extended context, Record mode only  
    Layer 1        — session identity and integrity  
    Layer 2        — batch context (inherited from BitLedger)  
    
  MODULES (present only when the transmission requires them):  
    System Context Extension  — when identity needs triangulation  
    Setup byte               — when value context is non-default  
    Value block              — when a quantity is being transmitted  
    Time field               — when temporal context matters  
    Task block               — when an action is being requested  
    Note block               — when narrative content is needed  
    Extension bytes          — when any module needs more detail  
    BitLedger Context ctrl   — when full double-entry accounting applies  
    
  RULE: If a module is absent, it costs zero bits.  
        If a module is present, it costs exactly its declared size.  
        Modules do not pad. Modules do not approximate.  
 

## **1.2  The Transmission Spectrum**

A BitPad transmission can be any of the following, in increasing order of richness:

| Type | Minimum Size | Description | Use Cases |
| ----- | ----- | ----- | ----- |
| Pure Signal | 1 byte | A single Meta byte. No content. The meta byte itself is the message. | Heartbeat, ACK request, status flag, presence beacon |
| Wave | 2-6 bytes | Meta byte plus lightweight content. No session required. | Simple value, status update, command, short message |
| Record | 12-21 bytes | Meta bytes plus Layer 1 identity, value, time, task, or note. | Identified transaction, logged event, timestamped measurement |
| Full BitLedger | 28+ bytes | Record mode with complete BitLedger double-entry accounting. | Financial transaction, resource flow, conservation-verified event |

# **2\.  META BYTE 1 — THE UNIVERSAL HEADER**

Meta byte 1 is present at the start of every BitPad transmission without exception. It is the table of contents for everything that follows. A receiver reading the first byte of any BitPads transmission immediately knows the mode, the shape of the content, and what to expect next — before reading a single byte of payload.

## **2.1  Complete Bit Layout**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bit 1** | **BitPad Mode** | 0 / 1 | 0 \= Wave mode. Lightweight transmission. No Layer 1 required unless category demands it. 1 \= Record mode. Full BitPad. Meta byte 2 follows immediately after Meta byte 1\. Layer 1 is expected. |
| **Bit 2** | **ACK Request / System Context** | 0 / 1 | DUAL ROLE. When bit 1=0 (Wave): 1 \= sender requests acknowledgement of this transmission. A single-byte Meta with bit 2=1 is the universal pulse request — the smallest complete signal in the protocol. When bit 1=1 (Record): 1 \= a System Context Extension block follows immediately after Layer 1, before Layer 2\. |
| **Bit 3** | **Continuation** | 0 / 1 | 0 \= This is a complete, self-contained transmission. 1 \= This BitPad is a fragment. More BitPads carrying content for the same logical message or record follow. Receiver holds fragments until a BitPad with bit 3=0 closes the sequence. Universal across Wave and Record modes. |
| **Bit 4** | **Treatment Switch** | 0 / 1 | 0 \= Basic treatment. Bits 5-8 carry descriptors (Role A). 1 \= Category mode. Bits 5-8 carry a 4-bit category code (Role B). When bit 1=1 (Record mode), bits 5-8 always carry component expect flags (Role C) regardless of bit 4\. |
| **Bits 5-8** | **Content Field** | varies | Three roles. Role A: descriptors when bit1=0 and bit4=0. Role B: 4-bit category code when bit1=0 and bit4=1. Role C: component expect flags when bit1=1. See Sections 2.2, 2.3, 2.4. |

## **2.2  Bits 5-8 Role A — Wave Basic Treatment (bit1=0, bit4=0)**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bit 5** | **Priority Flag** | 0 / 1 | 0=Normal priority. 1=Elevated priority. Receiver should process this transmission before lower-priority pending transmissions. |
| **Bit 6** | **Cipher Active** | 0 / 1 | 0=Plain stream. 1=Stream category obscuration active. The active codebook for any following flag stream has been shifted from the session baseline. Interceptors without session context cannot decode the stream. Not a cryptographic guarantee — a natural property of the flexible category system. |
| **Bit 7** | **Extended Flags** | 0 / 1 | 0=No additional flag context. 1=A descriptor extension byte follows Meta byte 1 carrying additional transmission flags before any content. |
| **Bit 8** | **Profile Defined** | 0 / 1 | 0=Standard protocol behaviour. 1=This transmission uses a profile-specific behaviour declared at session open. Receiver applies the profile context loaded from Layer 1\. |

## **2.3  Bits 5-8 Role B — Wave Category Mode (bit1=0, bit4=1)**

| Code | Category | Type | Content | Stream Behaviour |
| ----- | ----- | ----- | ----- | ----- |
| 0000 | Plain Value | Wave | Value block only. No message, no task, no note. | No stream |
| 0001 | Simple Message | Wave | Length-prefixed message content. UTF-8 or declared encoding. | No stream |
| 0010 | Status / Log Update | Wave | Status code or log entry. Short-form value or encoded state. | No stream |
| 0011 | Command / Request | Wave | Task block in short form. Action code and optional target. | No stream |
| 0100 | Basic Record | Record | Structured record. Value with optional time. | No stream |
| 0101 | Transaction \+ Message | Record | Value block plus free-text note. Combined accounting and narrative. | No stream |
| 0110 | Rich Log Entry | Record | Full record with all components. Value, time, task, note. | No stream |
| 0111 | Priority Alert | Record | Elevated-priority record. Sets priority regardless of bit 5\. | No stream |
| 1000 | Text Stream | Stream | 8-bit Unicode / UTF-8 byte stream. Length or terminator prefixed. | Incoming byte stream |
| 1001 | Flag / Archetype Stream | Stream | Packed flag or relationship archetype stream. Codebook-decoded. | Packed bit stream — see Section 9 |
| 1010 | Variable Field Stream | Stream | Length-prefixed field stream. Each field has a length byte. | Variable-length fields |
| 1011 | Binary Blob | Stream | Raw binary data. No structure imposed by BitPads. | Raw binary |
| 1100 | Mission Specific A | — | Profile-defined. Declared at session open. | Profile dependent |
| 1101 | Mission Specific B | — | Profile-defined. | Profile dependent |
| 1110 | Mission Specific C | — | Profile-defined. | Profile dependent |
| 1111 | Extended Category | — | Next byte carries an 8-bit extended category code. 256 additional categories. | Declared in extended byte |

## **2.4  Bits 5-8 Role C — Record Mode Component Expect Flags (bit1=1)**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bit 5** | **Value Present** | 0 / 1 | 1 \= A Value block follows in this record. Triggers: setup byte check (from Meta byte 2 bit 7), then value block at declared tier. When 0, no value block is present. |
| **Bit 6** | **Time Present** | 0 / 1 | 1 \= A Time field follows in this record after the Value block. Tier and reference declared in Meta byte 2 bits 5-6. When 0, no time field present. |
| **Bit 7** | **Task Present** | 0 / 1 | 1 \= A Task block follows after the Time field. Short form (1 byte) unless Task bit 8 declares extension. When 0, no task block present. |
| **Bit 8** | **Note Present** | 0 / 1 | 1 \= A Note block follows after the Task block. Note header declares encoding, language, and length. When 0, no note block present. |

## **2.5  The Pure Signal — Single Byte Transmission**

When Meta byte 1 is transmitted alone with no following bytes, it is a pure signal. The transmission closes immediately after the Meta byte. The meaning is carried entirely in the 8 bits of the Meta byte itself.

   
  PURE SIGNAL EXAMPLES:  
    
  0 1 0 0 0000  \=  Wave, ACK request, complete, basic, no flags  
  | | | | |  
  | | | | Bits 5-8: all 0 in basic mode  
  | | | Bit 4=0: basic treatment  
  | | Bit 3=0: complete transmission  
  | Bit 2=1: ACK request (the universal pulse request)  
  Bit 1=0: Wave mode  
    
  This single byte says: I am here. Acknowledge me.  
  The receiver responds with a control record ACK.  
  Two bytes total for a verified two-way handshake.  
    
  0 0 0 1 0010  \=  Wave, no ACK, complete, category mode, Status/Log  
  This says: status update follows (in the next bytes).  
    
  0 0 0 1 0111  \=  Wave, no ACK, complete, category mode, Priority Alert  
  This single byte announces: a priority alert is incoming.  
  Receiver enters elevated attention mode before reading content.  
 

# **3\.  META BYTE 2 — EXTENDED RECORD CONTEXT**

Meta byte 2 is present in every Record mode transmission (Meta byte 1 bit 1 \= 1). It follows Meta byte 1 immediately. Together the two Meta bytes form a 16-bit transmission context block that fully declares the shape of the record before any identity, value, time, task, or note bytes are read.

## **3.1  Complete Bit Layout**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-4** | **Archetype / Extended Flags** | 0000-1111 | PRIMARY ROLE: When Meta byte 1 category is 1001 (Flag/Archetype Stream), bits 1-4 carry the active BitLedger relationship archetype code (0000-1111 per Universal Domain table). SECONDARY ROLE: For all other Record categories, bits 1-4 carry extended expect flags or sub-category declarations for the specific record type. See Section 3.2. |
| **Bits 5-6** | **Time Reference Selector** | 00-11 | 00 \= No timestamp. TIME component absent from record. 01 \= Tier 1 time, internal reference (session or batch offset). 8-bit integer follows in TIME position. 10 \= Tier 1 time, external reference (mission elapsed or system epoch). 8-bit integer follows. 11 \= Tier 2 Time Block. Full variable-length time block follows. See Section 7\. |
| **Bit 7** | **Setup Byte Present** | 0 / 1 | 0 \= Value block uses session defaults from Layer 2 (SF x1, D=2, Tier 3, financial type). 1 \= A Setup byte follows immediately before the Value block. Setup byte overrides any or all defaults for this record's value. |
| **Bit 8** | **Reserved** | 1 | Always transmit as 1\. Ensures Meta byte 2 never ends with a zero tail. Reserved for future protocol use. |

## **3.2  Bits 1-4 Secondary Role by Record Category**

| Category | Bits 1-4 Secondary Meaning |
| ----- | ----- |
| 0100 Basic Record | Bits 1-2: Record sub-type (00=measurement, 01=observation, 10=state, 11=event). Bits 3-4: spare, transmit as 0\. |
| 0101 Transaction \+ Message | Bits 1-4: BitLedger account pair abbreviated (maps to 4-bit pair from Protocol v3.0 table). Decoder uses this to pre-load accounting context. |
| 0110 Rich Log Entry | Bits 1-2: Log level (00=debug, 01=info, 10=warn, 11=critical). Bits 3-4: Domain (00=financial, 01=engineering, 10=hybrid, 11=custom). |
| 0111 Priority Alert | Bits 1-2: Alert type (00=threshold, 01=fault, 10=command, 11=emergency). Bits 3-4: Escalation target flags. |
| 1000 Text Stream | Bits 1-2: Encoding (00=UTF-8, 01=ASCII-7, 10=packed-6-bit, 11=declared). Bits 3-4: Language index (abbreviated). |
| 1010 Variable Field Stream | Bits 1-4: Field schema index. References a pre-declared field schema for this stream type. |

# **4\.  LAYER 1 — REVISED UNIVERSAL SESSION HEADER  (64 bits)**

Layer 1 is unchanged in structure from BitLedger Protocol v3.0 with two revisions: the Sender ID split mode is now declared in bits 10-11 (displacing two BitLedger-specific session defaults to a BitLedger Context Control byte), and bits 2-4 carry wire version and domain as established in the Universal Domain specification.

## **4.1  Complete Bit Layout**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bit 1** | **SOH Marker** | 1 | Always high. Self-framing. Triggers protocol state in receiver. The first bit of any BitPads formal session is always 1\. |
| **Bit 2** | **Wire Format Version** | 0 / 1 | 0 \= Wire format version 1 (current). 1 \= Non-standard version. When bit 2=1, a version declaration control byte follows Layer 1 before the first Layer 2 or Wave content. Receiver holds all decoding until version is confirmed. |
| **Bits 3-4** | **Domain** | 00-11 | 00 \= Financial (monetary double-entry, backward compatible). 01 \= Engineering (physical flow, Universal Domain spec). 10 \= Hybrid (both matrices active). 11 \= Custom (domain declared in extension block at session open). |
| **Bits 5-8** | **Permissions** | 4 flags | Bit 5: Read/Observe. Bit 6: Write/Actuate. Bit 7: Correct/Override. Bit 8: Represent/Proxy. Engineering mode reinterpretation: Represent becomes Proxy — transmitting on behalf of a node that cannot communicate directly. |
| **Bit 9** | **Split Order Default** | 0 / 1 | 0 \= Multiplicand first (value then quantity). 1 \= Multiplier first. Declares session default. Layer 3 bit 28 and Task components follow or reverse this per record. |
| **Bits 10-11** | **Sender ID Split Mode** | 00-11 | 00 \= Flat (all 32 bits are Node ID, backward compatible). 01 \= 16/16 (upper 16 \= System ID, lower 16 \= Node ID). 10 \= 8/8/16 (Network 8 / System 8 / Node 16). 11 \= Custom split, System Context Extension declares exact boundaries. |
| **Bit 12** | **Opposing Convention** | 0 / 1 | 0 \= Opposing account/node inferred from relationship pair and direction. 1 \= Opposing account/node always transmitted explicitly in extension byte. |
| **Bits 13-44** | **Sender ID** | 32-bit int | Interpreted according to bits 10-11 split mode. At split 00: single 32-bit Node ID (4.29 billion nodes). At split 01: 16-bit System ID \+ 16-bit Node ID. At split 10: 8-bit Network \+ 8-bit System \+ 16-bit Node ID. |
| **Bits 45-49** | **Sub-Entity ID** | 00000-11111 | 5-bit sub-division identifier. Department, sub-system, or sub-node within the Sender ID space. Mirrors the Entity ID field in Layer 2 Set B header. |
| **Bits 50-64** | **CRC-15 Checksum** | 15-bit | CRC-15 computed over bits 1-49 using polynomial x^15 \+ x \+ 1 (0x8003). Zero remainder on receiver confirms session integrity. Any mismatch triggers NACK and session rejection. See BitLedger Protocol v3.0 Section 2.3 for full implementation. |

## **4.2  Displaced BitLedger Defaults — BitLedger Context Control Byte**

Compound mode active and BitLedger block optional have been displaced from Layer 1 bits 11-12 to a dedicated control byte. This byte is triggered by the Value expect flag (Meta byte 1 bit 5 in Record mode) and is only transmitted when a BitLedger Value component is present. When no Value is present this byte costs nothing.

   
  BITLEDGER CONTEXT CONTROL BYTE (8 bits):  
    
    0  110  C C R R  
       |    | | | |  
       |    | | Reserved (transmit as 1\)  
       |    | BitLedger block optional (0=always present, 1=optional)  
       |    Compound mode active (0=off, 1=1111 markers valid)  
       Type 110 \= BitLedger context declaration  
    
  Present: when Meta byte 1 bit 5=1 (Value expect flag set)  
  Position: immediately after Layer 1, before System Context Extension  
  Cost: 8 bits when BitLedger Value present, 0 bits otherwise  
 

# **5\.  IDENTITY SYSTEM — TRIANGULATING WHO**

A sender ID number without a namespace is a coordinate without a map. Node 4 on a spacecraft and Node 4 on a factory floor are different entities. BitPads resolves identity at three levels: the 32-bit Sender ID in Layer 1, optionally structured by split mode bits 10-11, and optionally extended by the System Context Extension block when richer identification is needed.

## **5.1  Identity as a Coordinate**

   
  THREE LEVELS OF IDENTITY:  
    
  Level 1:  Network ID    Which network or organisation  
  Level 2:  System ID     Which system within that network  
  Level 3:  Node ID       Which device within that system  
    
  Together: Network / System / Node \= a globally unique address  
    
  SPLIT MODE EXAMPLES (Layer 1 bits 10-11):  
    
  00 (Flat):  
    Sender ID \= 00000000 00000111 00000000 00000011  
    \= Node 458755  (single flat integer, 4.29B space)  
    
  01 (16/16):  
    Upper 16 \= System ID  \= 00000000 00000111  \= System 7  
    Lower 16 \= Node ID    \= 00000000 00000011  \= Node 3  
    Identity: System 7 / Node 3  
    
  10 (8/8/16):  
    Bits 13-20 \= Network  \= 00000100  \= Network 4  
    Bits 21-28 \= System   \= 00000111  \= System 7  
    Bits 29-44 \= Node     \= 00000000 00000011  \= Node 3  
    Identity: Network 4 / System 7 / Node 3  
    \= Artemis IV / Propulsion / Thruster Controller 3  
 

## **5.2  System Context Extension Block**

When Meta byte 1 bit 2 \= 1 in Record mode, a System Context Extension block follows Layer 1\. This block provides human-resolvable or machine-resolvable namespace context for the numeric identity declared in the Sender ID. It is a module — present only when identity triangulation beyond the numeric split is needed.

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Byte 1 bits 1-2** | **Hierarchy Depth** | 00-11 | 00=System ID only. 01=Network+System. 10=Network+System+Sub-system. 11=Reserved/custom. |
| **Byte 1 bits 3-4** | **ID Field Width** | 00-11 | 00=8-bit IDs (255 per level). 01=16-bit IDs (65,535 per level). 10=24-bit IDs (16.7M per level). 11=32-bit IDs (full range, rare). |
| **Byte 1 bits 5-8** | **Reserved** | 1111 | Transmit as 1\. Ensures first extension byte never ends with zeros. |
| **Bytes 2+** | **ID Fields** | varies | One field per declared hierarchy level. Each field is exactly the width declared in bits 3-4. Fields appear in order: Network ID (if present), System ID, Sub-system ID (if present). Total extension \= 1 structure byte \+ N ID bytes. |

   
  SYSTEM CONTEXT EXTENSION EXAMPLES:  
    
  Case 1 — System ID only, 8-bit (2 bytes total):  
    Byte 1: 00 00 1111  (System only, 8-bit width)  
    Byte 2: 00000111    (System ID \= 7 \= Artemis IV)  
    
  Case 2 — Network \+ System, 16-bit (5 bytes total):  
    Byte 1: 01 01 1111  (Network+System, 16-bit width)  
    Bytes 2-3: \[16-bit Network ID\]  
    Bytes 4-5: \[16-bit System ID\]  
    
  Case 3 — Three levels, 8-bit (4 bytes total):  
    Byte 1: 10 00 1111  (Three levels, 8-bit width)  
    Byte 2: \[8-bit Network ID\]  
    Byte 3: \[8-bit System ID\]  
    Byte 4: \[8-bit Sub-system ID\]  
 

# **6\.  VALUE BLOCK — FOUR TIERS AND SETUP BYTE**

The Value block encodes any conserved scalar quantity — monetary, physical, or relational — as a whole integer in 8, 16, 24, or 32 bits. The default is Tier 3 (24 bits). Tiers 1 and 2 are transmission optimisations for known-small values. Tier 4 extends to the full 32-bit range for extreme-scale applications. When no Setup byte is present, Tier 3 with session defaults is assumed.

## **6.1  Value Tiers**

| Tier | Bits | Integer Range | Max at SF x1 D=2 | When to Use |
| ----- | ----- | ----- | ----- | ----- |
| Tier 1 | 8 | 0 to 255 | $2.55 | Status codes, counts, flags. Every byte counts (deep space, IoT). |
| Tier 2 | 16 | 0 to 65,535 | $655.35 | Small measurements, short counts, local sensor values. |
| Tier 3 (DEFAULT) | 24 | 0 to 16,777,215 | $167,772.15 | General purpose. Covers most real-world transactions and measurements. |
| Tier 4 | 32 | 0 to 4,294,967,295 | $42,949,672.95 | Extended range. Large asset transactions, high-volume physical quantities. |

*Tier 3 subsumes Tiers 1 and 2 at the decoder — a 24-bit block containing a small value is perfectly valid. The tier declaration optimises the encoder's transmission size, not the decoder's interpretation. An encoder that knows the value is under 255 can transmit Tier 1 and save 2 bytes. The decoder reads exactly as many bytes as the tier declares.*

## **6.2  Maximum Values by Tier and Scaling**

| Tier | SF x1 D=2 | SF x1,000 D=2 | SF x1M D=2 | SF x1B D=2 |
| ----- | ----- | ----- | ----- | ----- |
| Tier 1  (8-bit) | $2.55 | $2,550 | $2,550,000 | $2,550,000,000 |
| Tier 2 (16-bit) | $655.35 | $655,350 | $655,350,000 | $655,350,000,000 |
| Tier 3 (24-bit) | $167,772.15 | $167,772,150 | $167,772,150,000 | $167,772,150,000,000 |
| Tier 4 (32-bit) | $42,949,672.95 | $42,949,672,950 | $42,949,672,950,000 | $42,949,672,950,000,000 |

## **6.3  The Setup Byte**

The Setup byte is present when Meta byte 2 bit 7 \= 1\. It follows immediately before the Value block. It overrides any or all session defaults for this record's value encoding. When absent, all defaults apply.

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-2** | **Value Tier** | 00-11 | 00=Tier 1 (8-bit). 01=Tier 2 (16-bit). 10=Tier 3 (24-bit, also the default when Setup byte absent). 11=Tier 4 (32-bit). |
| **Bits 3-4** | **Scaling Factor** | 00-11 | 00=x1 (base units). 01=x1,000 (kilo). 10=x1,000,000 (mega). 11=x1,000,000,000 (giga). Maps to SF index in BitLedger Scaling Factor table. |
| **Bits 5-6** | **Decimal Position** | 00-11 | 00=0 (integer). 01=2 (standard, hundredths). 10=4 (precision, ten-thousandths). 11=declared in extension byte. |
| **Bit 7** | **Context Source** | 0 / 1 | 0=Override Layer 2 context for this record only. Layer 2 remains active for all other records. 1=Standalone context. No Layer 2 present. This Setup byte is the sole value configuration. When standalone, any fields set to inherit fall back to protocol defaults (SF x1, D=2, financial type). |
| **Bit 8** | **Rounding Convention** | 0 / 1 | 0=Follow account type rounding rule (liability up, asset down, income down, general nearest — standard BitLedger encoder algorithm). 1=Always round to nearest. Use for physical quantities where accounting-type rounding is inappropriate (mass measurements, sensor readings, signal strength). |

## **6.4  Value Encoding Formula**

The value encoding formula is identical to BitLedger Protocol v3.0. The 24-bit default Tier 3 block is a special case of the general formula:

   
  N  \=  A x (2^S) \+ r  
    
  Where S \= Optimal Split from Layer 2 (default 8\)  
        A \= upper (tier\_bits \- S) bits  
        r \= lower S bits  
    
  Real Value  \=  (N x Scaling Factor) / 10^DecimalPosition  
    
  For Tier 3 default (24 bits, S=8, SF=x1, D=2):  
    N max \= 16,777,215  
    Real max \= $167,772.15  
    Every integer from 0 to 16,777,215 exactly reachable. No gaps.  
 

# **7\.  TIME SYSTEM — STRATEGY 4 WITH STRATEGY 5 DISCIPLINE**

Time in BitPads serves four distinct purposes: record timestamp, task execution time, task duration or window, and validity or expiry deadline. The time system uses a two-tier architecture. Tier 1 handles the common case — a simple session-relative timestamp — in one byte. Tier 2 handles complex temporal requirements including multiple purposes, mixed references, and absolute timestamps.

## **7.1  Time Tier Selection**

The Time Reference Selector in Meta byte 2 bits 5-6 declares the tier and reference before any time bytes are read:

| Bits 5-6 | Tier | Reference | Cost | Use |
| ----- | ----- | ----- | ----- | ----- |
| 00 | None | — | 0 bytes | No timestamp in this record |
| 01 | Tier 1 | Session offset | 1 byte | Seconds/minutes from Layer 1 open. Most common case. |
| 10 | Tier 1 | External reference | 1 byte | Mission elapsed or system epoch. 8-bit offset from declared baseline. |
| 11 | Tier 2 | Time Block | variable | Full temporal specification. Multiple purposes, mixed refs, absolute times. |

## **7.2  Tier 1 Time Field (8 bits)**

A pure 8-bit integer. The reference and quality context come from Meta byte 2 bits 5-6 and the session profile. The time field itself carries only the magnitude. This mirrors the Value block architecture exactly — context from the header, data from the field.

   
  TIER 1 TIME FIELD (8 bits):  
    8-bit integer  \=  0 to 255 units  
    
  Reference from Meta byte 2 bits 5-6:  
    01 \= session offset    (seconds from Layer 1 open)  
    10 \= external offset   (units from declared mission epoch)  
    
  Unit declared in session profile:  
    seconds  \=\>  0-255 seconds (\~4 minutes)  
    minutes  \=\>  0-255 minutes (\~4 hours)  
    hours    \=\>  0-255 hours   (\~10 days)  
    10ms     \=\>  0-255 ticks   (\~2.5 seconds, high-freq logging)  
    
  Quality: session profile declares whether this session's  
  time source is estimated or verified. No per-record quality bit  
  in Tier 1 — the session establishes the quality baseline.  
 

## **7.3  Tier 2 Time Block — Header**

Triggered by Meta byte 2 bits 5-6 \= 11\. The Time Block Header declares which time purposes are present, the shared reference, quality, and field width. This is the single most expressive byte in the time system.

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bit 1** | **Record Timestamp Present** | 0/1 | 1 \= A timestamp for when this record occurred is included. Historical reference. |
| **Bit 2** | **Task Exec Time Present** | 0/1 | 1 \= A task execution time is included. When should the declared Task be performed? |
| **Bit 3** | **Task Duration Present** | 0/1 | 1 \= A task duration or window end time is included. How long should the task run, or by when must it complete? |
| **Bit 4** | **Validity / Expiry Present** | 0/1 | 1 \= An expiry time is included. After this time the record or command should be discarded as stale. Critical for deep space commands where transmission latency may exceed the valid execution window. |
| **Bit 5** | **Quality Flag** | 0/1 | 0=Estimated or interpolated. 1=Verified, synced to declared time source. Applies to all time fields in this block. Mixed quality requires separate time fields with individual setup bytes. |
| **Bits 6-7** | **Shared Unit** | 00-11 | 00=milliseconds. 01=seconds. 10=minutes. 11=unit declared in next byte before time values. |
| **Bit 8** | **Mixed References Active** | 0/1 | 0=All time fields use the same reference (declared in Reference byte). 1=Each time field has its own reference selector. When 1, a per-field setup byte (Strategy 5 discipline) precedes each time value. |

## **7.4  Time Block Reference Byte (when Time Block bit 8 \= 0\)**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-3** | **Reference Selector** | 000-111 | 000=Session offset. 001=Batch offset. 010=Mission elapsed. 011=Unix epoch (seconds since 1970). 100=GPS week+seconds. 101=TAI offset from base. 110=User-defined from session. 111=Extended, next byte carries 8-bit reference code. |
| **Bits 4-5** | **Field Width** | 00-11 | 00=8-bit per field. 01=16-bit per field. 10=32-bit per field (absolute timestamps). 11=64-bit per field (high-precision absolute). |
| **Bits 6-8** | **Reserved** | 111 | Transmit as 1\. |

## **7.5  Ordering and Cost**

Time fields appear in fixed order when present: record timestamp, task execution time, task duration, expiry. Only declared fields are transmitted. The decoder reads the Time Block Header, knows exactly how many fields follow and their width, and reads them in order.

| Scenario | Bytes | Notes |
| ----- | ----- | ----- |
| No timestamp | 0 | Meta byte 2 bits 5-6=00 |
| Simple session offset | 1 | Tier 1, 8-bit integer |
| Record timestamp only (Tier 2\) | 3 | Header \+ Ref byte \+ 8-bit value |
| Record time \+ task exec time | 4 | Header \+ Ref byte \+ 2x 8-bit values |
| Record time \+ task \+ duration \+ expiry | 6 | Header \+ Ref byte \+ 4x 8-bit values |
| Absolute Unix timestamp (32-bit) | 6 | Header \+ Ref byte (32-bit width) \+ 4-byte value |
| All four purposes, 16-bit each | 10 | Header \+ Ref byte \+ 4x 2-byte values |

# **8\.  TASK AND NOTE COMPONENTS**

## **8.1  Task Component**

A Task is an instruction, action, or command associated with a record. It declares what should happen, at what priority, to which target node, and when. The Task short form costs 1 byte and handles the common case. Extended task specification uses the chained extension byte mechanism.

## **8.1.1  Task Short Form (8 bits)**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-4** | **Task Category** | 0000-1111 | 0000=Execute/Perform. 0001=Acknowledge/Confirm. 0010=Request/Query. 0011=Cancel/Abort. 0100=Schedule (timing in TIME component). 0101=Delegate (target in extension). 0110=Monitor/Watch. 0111=Alert/Escalate. 1000=Approve/Authorise. 1001=Reject/Deny. 1010=Transfer/Move. 1011=Hold/Pause. 1100=Resume/Continue. 1101=Close/Complete. 1110=Correction/Amendment. 1111=Extended — full task in extension bytes. |
| **Bits 5-6** | **Priority** | 00-11 | 00=Routine. 01=Elevated. 10=Urgent. 11=Critical/Override. |
| **Bit 7** | **Target Specified** | 0/1 | 0=Task applies to session default node. 1=Target node ID follows in extension byte before any task timing data. |
| **Bit 8** | **Timing Specified** | 0/1 | 0=Immediate execution on receipt. TIME component (if present) is record timestamp only. 1=Execution time is task-directed. TIME component carries task execution time. Record timestamp (if needed) is in a separate Tier 2 time block. |

## **8.1.2  Task Timing Interaction with TIME Component**

   
  RULE: When Task bit 8 \= 0 (immediate):  
    TIME component is record timestamp only.  
    Decoder: TIME \= when this was recorded.  
    
  RULE: When Task bit 8 \= 1 (timing specified):  
    TIME Tier 1: the single 8-bit value is task execution time.  
    TIME Tier 2: Time Block bit 2 (Task Exec Time) must be 1\.  
                 Record timestamp uses Time Block bit 1\.  
                 Duration uses Time Block bit 3\.  
                 Expiry uses Time Block bit 4\.  
    
  SEQUENTIAL TASKS (multiple tasks in one record):  
    Continuation flag (Meta bit 3\) chains BitPads as a task sequence.  
    Each BitPad carries one Task. Receiver reassembles sequence  
    via continuation flag and Record Separator value.  
    
  COMPOUND TASK PAIRS:  
    Use 1111 continuation in Task extension to link two tasks  
    as a paired set (execute A then B) within one BitPad stream,  
    mirroring BitLedger compound continuation architecture.  
 

## **8.1.3  Task Extension Blocks**

| Extension Type | Trigger | Content |
| ----- | ----- | ----- |
| Target Node ID | Task bit 7=1 | 8 or 16-bit target node ID per session split mode. Receiver routes task to specified node. |
| Task Timing Type | Task bit 8=1, Tier 2 time | Timing type byte: 00000001=at absolute time, 00000010=after duration, 00000011=between time A and B, 00000100=on condition, 00000101=recurring with period. |
| Condition Block | Timing type 00000100 | Condition expression. Simple threshold conditions in 2-4 bytes. Complex conditions in length-prefixed block. |
| Recurrence Period | Timing type 00000101 | Period value using same tier/unit as Time Block. Repeat count or open-ended flag. |
| Extended Task | Task bits 1-4=1111 | Full task specification. Length-prefixed block. Supports complex multi-step task graphs. |

## **8.2  Note Component**

A Note is free-form supplementary content — human-readable narrative, machine-readable annotation, or compressed symbolic content using the binary pictography mechanism. The Note Header byte declares encoding, language, and length. Content follows immediately.

## **8.2.1  Note Header Byte**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-2** | **Encoding Type** | 00-11 | 00=Raw UTF-8 text. 01=Packed 6-bit ASCII (4 characters per 3 bytes, 25% transmission saving). 10=Stream category reference (binary pictography — note content is flag symbols decoded via active codebook). 11=Binary/custom encoding declared in extension. |
| **Bits 3-4** | **Language/Locale** | 00-11 | 00=Session default (declared in profile). 01=English. 10=Declared in extension byte (full language tag). 11=Machine-readable only, no human language. |
| **Bits 5-8** | **Content Length** | 0000-1110 | 0-14 bytes of note content follow. When bits 5-8=1111 (escape), the next byte carries a full 8-bit length (0-255 bytes). Zero length is valid — a Note header with 0-length content is a note type indicator with no text. |

## **8.2.2  Binary Pictography in Notes**

When Note encoding type is 10 (Stream category reference), the note content is a sequence of compact symbols decoded through the active codebook. This is the direct application of the Sumerian principle: the sender transmits minimal marks; the receiver expands them through shared context.

   
  EXAMPLE — Engineering domain, codebook 0001 active:  
    
  Codebook 0001 declared at session open:  
    0000 \= Nominal             0001 \= Warning  
    0010 \= Critical            0011 \= Burn complete  
    0100 \= Fuel low            0101 \= Power nominal  
    0110 \= Comms nominal       0111 \= Attitude nominal  
    1000 \= Initiating burn     1001 \= Burn abort  
    1010 \= Docking nominal     1011 \= EVA in progress  
    1100 \= Reentry nominal     1101 \= Landing nominal  
    1110 \= Mission complete    1111 \= Emergency  
    
  Note content (2 bytes \= 4 nibbles):  
    0011 0101 0110 0000  
    Decoded: Burn complete / Power nominal / Comms nominal / Nominal  
    
  4 status reports in 2 bytes.  
  Interceptor without codebook sees: 0x35 0x60  (meaningless).  
  Session participant reads: mission status in 16 bits.  
 

# **9\.  STREAM ARCHITECTURE AND BINARY PICTOGRAPHY**

Stream categories (1000-1011) open a continuous channel between sender and receiver. The channel is typed by its category code and, for flag streams (1001), by the active relationship archetype and codebook. This is the most powerful transmission mode in BitPads — it turns a sequence of minimal bit patterns into a rich, context-dependent communication that mirrors how the oldest human writing systems worked.

## **9.1  Stream Open Sequence**

   
  1\. Meta byte 1 declares category 1001 (bit4=1, bits5-8=1001)  
  2\. If Record mode (bit1=1): Meta byte 2 bits 1-4 carry archetype code  
  3\. Stream-Open Control byte follows (always present for category 1001\)  
  4\. Length prefix or terminator declares stream extent  
  5\. Stream content begins — flag bytes or nibble sequences  
  6\. Category update control bytes may shift the active codebook mid-stream  
  7\. Stream closes at declared length or on a new Meta byte  
 

## **9.2  Stream-Open Control Byte**

| Bits | Field | Values | Description |
| ----- | ----- | ----- | ----- |
| **Bits 1-4** | **Active Archetype** | 0000-1111 | BitLedger Universal Domain relationship archetype for this stream. 0000=Source to Sink. 0001=Parent to Child. 0010=Debtor to Creditor. 0011=Mutual Exchange. 0100=Loss/Dissipation. 0101=Generation/Input. 0110=Reservation/Escrow. 0111=Repayment/Return. 1000=Transformation. 1001=Distribution. 1010=Aggregation. 1011=Internal Transfer. 1100=Obligation Transfer. 1101=State Commit. 1110=Correction. 1111=Compound. |
| **Bits 5-6** | **Codebook Declaration** | 00-11 | 00=Universal archetype codebook (this specification). 01=Session-declared codebook (from Layer 1 custom extension). 10=Shift from prior codebook — this code is an offset from session baseline. 11=Extended codebook declaration in next byte. |
| **Bit 7** | **Cipher Shift Active** | 0/1 | 0=Archetype code is literal. 1=Archetype code is an offset from a session-established baseline. Interceptors without session context cannot determine the true active codebook. Not a cryptographic guarantee — a natural obscuration property of the flexible category system. |
| **Bit 8** | **Archetype Update Flag** | 0/1 | 0=This archetype persists for the entire stream. 1=Archetype may be updated mid-stream via in-band control bytes. Enables the rolling codebook mechanism that provides progressive semantic obscuration. |

## **9.3  The Rolling Codebook Mechanism**

When the Archetype Update Flag is set, the active codebook can be shifted mid-stream by in-band control records. This creates a naturally obscured stream where the semantic interpretation changes at unpredictable points — known to session participants, opaque to interceptors.

   
  IN-BAND CATEGORY SHIFT CONTROL RECORD (8 bits):  
    
    0  101  CCCC  
       |    |  
       |    New active codebook/category index (0-15)  
       Type 101 \= category update  
    
  The shift happens between flag bytes in the stream.  
  Before the shift: flags decoded via codebook A.  
  After the shift:  flags decoded via codebook B.  
    
  SHIFT SEQUENCE DERIVATION:  
  The sequence of category shifts can be derived from a  
  session key established in Layer 1\. Both sender and receiver  
  compute the same shift sequence deterministically. The shifts  
  appear as in-band control bytes but their specific values are  
  only meaningful to session participants.  
    
  NOTE: This is semantic obscuration, not cryptographic security.  
  It should not be the sole protection mechanism for sensitive data.  
  It is a natural emergent property of the flexible category system  
  that provides meaningful resistance to casual interception in  
  low-threat environments such as telemetry streams.  
 

## **9.4  Integration with BitLedger Archetypes**

Category 1001 streams carrying relationship archetype flags are the deepest integration point between BitPads and the BitLedger Universal Domain. A packed flag stream where each nibble represents a BitLedger flow archetype is a compact, verified, conservation-aware telemetry channel — 4 bits per flow relationship, continuously logged, recoverable at the receiver.

   
  ARCHETYPE FLAG STREAM EXAMPLE:  
    
  Stream-Open: archetype=0000 (Source to Sink), codebook=universal  
    
  Stream content (4 bytes \= 8 nibbles \= 8 flow events):  
    0000 0000 0000 0001 0010 0001 0000 0000  
    
  Decoded flow sequence:  
    0000 \= Source to Sink    (propellant flow)  
    0000 \= Source to Sink    (propellant flow continued)  
    0000 \= Source to Sink    (propellant flow)  
    0001 \= Parent to Child   (power allocation to subsystem)  
    0010 \= Debtor to Creditor (thermal obligation incurred)  
    0001 \= Parent to Child   (data allocation)  
    0000 \= Source to Sink    (propellant flow)  
    0000 \= Source to Sink    (propellant flow)  
    
  8 relationship events in 4 bytes.  
  At 40 bits per full BitLedger record, this stream  
  represents 8 flow classifications in 32 bits —  
  a 10x compression of the classification layer alone.  
 

# **10\.  COMPONENT ORDER AND DECODER RULES**

All components in a BitPad transmission appear in a fixed sequence. The decoder processes components in this order and never needs a field-type identifier on each component — position, expect flags, and presence declarations together fully determine what each byte means.

## **10.1  Fixed Component Sequence**

| Position | Component | Size | Present When |
| ----- | ----- | ----- | ----- |
| 1 | Meta byte 1 | 1 byte | Always |
| 2 | Meta byte 2 | 1 byte | When bit 1=1 (Record mode) |
| 3 | Layer 1 | 8 bytes | New session, Value records, or any formal Record |
| 4 | BitLedger Context ctrl | 1 byte | When Value present and BitLedger accounting active |
| 5 | System Context Extension | 2-17 bytes | When Meta byte 1 bit 2=1 in Record mode |
| 6 | Layer 2 Set B Header | 6 bytes | When batch context needed (financial/engineering) |
| 7 | Setup byte | 1 byte | When Meta byte 2 bit 7=1 |
| 8 | VALUE block | 1-4 bytes | When Meta byte 1 bit 5=1 (Record) or category 0000 (Wave) |
| 9 | TIME field | 1-10 bytes | When Meta byte 2 bits 5-6 \!= 00 |
| 10 | TASK block | 1+ bytes | When Meta byte 1 bit 7=1 (Record) or category 0011 (Wave) |
| 11 | NOTE block | 1+ bytes | When Meta byte 1 bit 8=1 (Record) or category 0001 (Wave) |
| 12 | Extension bytes | 1 byte each | Chained as declared by component flags |

## **10.2  Decoder Decision Tree**

   
  READ Meta byte 1  
    
  IF bit 1 \= 1 (Record mode):  
    READ Meta byte 2  
    EXPECT Layer 1 (read 64 bits, verify CRC-15)  
    IF Meta byte 1 bit 5=1 (Value present):  
      READ BitLedger Context ctrl byte  
    IF Meta byte 1 bit 2=1 (System Context):  
      READ System Context Extension (1 structure byte \+ ID bytes)  
    IF Layer 2 context needed:  
      READ Layer 2 Set B Header (48 bits)  
    IF Meta byte 2 bit 7=1 (Setup byte present):  
      READ Setup byte  
    IF Meta byte 1 bit 5=1 (Value present):  
      READ Value block at declared tier  
    IF Meta byte 2 bits 5-6 \!= 00 (Time present):  
      IF bits 5-6 \= 01 or 10: READ 1 byte (Tier 1 time)  
      IF bits 5-6 \= 11: READ Time Block (header \+ ref \+ fields)  
    IF Meta byte 1 bit 7=1 (Task present):  
      READ Task short form (1 byte)  
      IF Task bit 7=1: READ target node extension  
      IF Task bit 8=1: READ task timing extension  
    IF Meta byte 1 bit 8=1 (Note present):  
      READ Note header (1 byte)  
      READ Note content (declared length)  
    
  ELSE (Wave mode, bit 1 \= 0):  
    IF bit 4 \= 0 (basic treatment):  
      Process descriptor bits 5-8  
      IF bit 7=1: READ descriptor extension byte  
      Content follows per session context  
    IF bit 4 \= 1 (category mode):  
      Read category from bits 5-8  
      Process content per category rules  
      Categories 0000-0011: no Layer 1 required in established session  
      Categories 0100-0111: Layer 1 required  
      Categories 1000-1011: stream open sequence  
 

# **11\.  TRANSMISSION FOOTPRINTS**

## **11.1  The Transmission Spectrum**

| Transmission | Bits | Bytes | Contents |
| ----- | ----- | ----- | ----- |
| Pure signal (heartbeat/ACK request) | 8 | 1 | Meta byte 1 only. Bit 2=1 requests ACK. |
| Pure signal with priority | 8 | 1 | Meta byte 1\. Bit 5=1 (priority). Category 0111\. |
| Anonymous value (Tier 3, defaults) | 32 | 4 | Meta \+ 24-bit value block. |
| Anonymous value with setup | 40 | 5 | Meta \+ Setup byte \+ 24-bit value. |
| Wave with time \+ value | 48 | 6 | Meta \+ 8-bit time \+ 24-bit value. |
| Simple message (established session) | 24+ | 3+ | Meta \+ length byte \+ N message bytes. |
| Minimal full record (new session) | 104 | 13 | Meta x2 \+ Layer 1 (8B) \+ Tier 3 value. |
| Record with time | 120 | 15 | Meta x2 \+ Layer 1 \+ Tier 1 time \+ Tier 3 value. |
| Record with time \+ task | 128 | 16 | Meta x2 \+ Layer 1 \+ time \+ value \+ task. |
| Full record all components | 232 | 29 | Meta x2 \+ L1 \+ SysCtx \+ Setup \+ Value \+ Time \+ Task \+ Note. |
| Full BitLedger record in BitPads | 224 | 28 | Meta x2 \+ L1 \+ L2 \+ BL ctrl \+ Layer 3 record. |
| Full BitLedger with time and note | 296 | 37 | Meta x2 \+ L1 \+ L2 \+ BL ctrl \+ L3 \+ time \+ note. |

## **11.2  Module Cost Reference**

| Module | Min Bits | Max Bits | Notes |
| ----- | ----- | ----- | ----- |
| Meta byte 1 | 8 | 8 | Always present |
| Meta byte 2 | 8 | 8 | Record mode only |
| Layer 1 (standard) | 64 | 64 | 8 bytes |
| Layer 1 (closed network) | 41 | 64 | Padded to 64 with reserved=1 |
| BitLedger Context ctrl | 8 | 8 | When Value \+ BitLedger active |
| System Context Ext | 16 | 136 | Structure byte \+ ID bytes |
| Layer 2 Set B | 48 | 48 | 6 bytes |
| Setup byte | 8 | 8 | When non-default value config |
| Value Tier 1 | 8 | 8 |  |
| Value Tier 2 | 16 | 16 |  |
| Value Tier 3 (default) | 24 | 24 |  |
| Value Tier 4 | 32 | 32 |  |
| Time Tier 1 | 8 | 8 | Simple offset |
| Time Block Tier 2 | 16 | 80 | Header \+ ref \+ 1-4 fields |
| Task short form | 8 | 8 |  |
| Task extension | 8 | 64+ | Per extension type |
| Note header | 8 | 8 |  |
| Note content | 8 | 2040 | 1-255 bytes |
| Extension byte | 8 | 8 | Per chained extension |
| Stream-Open ctrl | 8 | 8 | Category 1001 |
| BitLedger Layer 3 | 40 | 48 | With optional extension byte |

# **12\.  WORKED EXAMPLES**

## **12.1  Single-Byte Heartbeat**

   
  Transmission: 0 1 0 0 0 0 0 0  
    
  Bit 1=0: Wave mode  
  Bit 2=1: ACK request  
  Bit 3=0: Complete  
  Bit 4=0: Basic treatment  
  Bits 5-8 \= 0000: no flags  
    
  Meaning: I am here. Confirm receipt.  
  Response: 0 011 0001  (ACK control byte, sequence ref 1\)  
  Total two-way: 2 bytes  
 

## **12.2  Anonymous Engineering Value — 450 kg Propellant**

   
  Meta byte 1: 0 0 0 1 0000  (Wave, no ACK, complete, category, value wave)  
  Setup byte:  10 01 00 1 1  
               |  |  |  | |  
               |  |  |  | Rounding=nearest (physical quantity)  
               |  |  |  Standalone context  
               |  |  D=0 (integer, no decimals)  
               |  SF=x1,000 (kilo units)  
               Tier 3 (24-bit)  
  Value (24 bits): 000000000000000111000010  \=  450  
    
  Decode: (450 x 1,000) / 10^0 \= 450,000 grams \= 450 kg  
  Total: 5 bytes. No identity. No time. Pure value.  
 

## **12.3  Identified Record — Timestamped Financial Transaction**

   
  COMPONENT STREAM:  
    
  Meta byte 1:  1 0 0 1 1 1 0 0  
                | | | | | | | |  
                | | | | | | Note NOT present  
                | | | | | Task NOT present  
                | | | | Time present  
                | | | Value present  
                | | Not continuation  
                | No System Context  
                Record mode  
    
  Meta byte 2:  0101 01 0 1  
                |    |  | |  
                |    |  | Reserved=1  
                |    |  No setup byte (use Layer 2 defaults)  
                |    Time=01 (Tier 1, session offset)  
                Archetype 0101 \= Op Income / Liability (financial)  
    
  Layer 1:      \[64 bits — session open, financial domain\]  
  Layer 2:      \[48 bits — SF x1, D=2, USD, standard defaults\]  
  Value:        \[24 bits — N=124,750 \=\> $1,247.50\]  
  Time:         \[8 bits  — offset 47 \= 47 seconds from session open\]  
    
  Total: 2 \+ 8 \+ 6 \+ 3 \+ 1 \= 20 bytes  
  Carries: full identity, batch context, value, timestamp  
 

## **12.4  Priority Alert with Task — Deep Space Command**

   
  SCENARIO: Ground sends abort command to spacecraft thruster controller.  
            Urgent. Execute within 30 seconds. Acknowledge.  
    
  Meta byte 1:  1 1 0 1 1 0 1 0  
                | | | | | | | |  
                | | | | | | Note NOT present  
                | | | | | Time present  
                | | | | Value NOT present  
                | | | Category (bits5-8 carry expect flags in Record)  
                | | Not continuation  
                | System Context follows Layer 1  
                Record mode  
    
  Meta byte 2:  0111 10 0 1  
                |    |  | |  
                |    |  | Reserved=1  
                |    |  No setup byte  
                |    Time=10 (Tier 1, mission elapsed reference)  
                Alert subtype 0111 \= Emergency abort  
    
  Layer 1:      \[64 bits\]  
  System Ctx:   \[2 bytes — System ID only, 8-bit: System 7 \= Artemis IV\]  
  Time:         \[1 byte  — MET offset 23 \= 23 seconds into burn window\]  
  Task:         0011 10 0 1  \= Cancel/Abort, Urgent, no target, timing set  
                \= Abort command, urgent, execute at specified time  
  Task timing:  \[2 bytes — timing type 00000011 \= between time A and B\]  
                \[1 byte  — window start: \+0 seconds (immediate)\]  
                \[1 byte  — window end:   \+30 seconds\]  
    
  Total: 2 \+ 8 \+ 2 \+ 1 \+ 1 \+ 3 \= 17 bytes  
  Carries: emergency abort command with 30-second execution window.  
 

## **12.5  Archetype Flag Stream — Mission Telemetry**

   
  SCENARIO: Spacecraft streams 8 relationship flow events  
            during engine burn sequence.  
    
  Meta byte 1:  0 0 0 1 1001  
                          |  
                          Category 1001 \= Flag/Archetype Stream  
    
  Stream-Open control byte:  
    0000 00 0 1  
    |    |  | |  
    |    |  | Archetype updates permitted  
    |    |  Cipher not active  
    |    Codebook=00 (universal archetypes)  
    Active archetype=0000 (Source to Sink)  
    
  Length prefix: 4 bytes of stream content  
    
  Stream (4 bytes \= 8 nibbles):  
    0000 0000 0000 0001 0010 0001 0000 0000  
    
  Decoded: Source-Sink / Source-Sink / Source-Sink /  
           Parent-Child / Debtor-Creditor / Parent-Child /  
           Source-Sink / Source-Sink  
    
  Total: 1 \+ 1 \+ 1 \+ 4 \= 7 bytes for 8 classified flow events.  
 

# **13\.  GLOSSARY**

| Term | Definition |
| ----- | ----- |
| Binary Pictography | The encoding of rich semantic content in compact bit patterns that expand to full meaning at the receiver through a shared codebook. The BitPads realisation of the Sumerian accounting principle: minimal marks, rich shared context. |
| BitLedger Context Control Byte | An 8-bit control record triggering BitLedger compound mode and block-optional settings. Present only when a Value component uses full BitLedger double-entry accounting. Absent cost: zero. |
| Codebook | A mapping from compact bit patterns (nibbles or bytes) to full semantic meanings. Declared at session open or via extension block. Universal codebooks are defined in this specification. Custom codebooks are session-declared. |
| Component | A module within a BitPad Record: Value, Time, Task, or Note. Each component is independently present or absent as declared by the expect flags in Meta byte 1 Role C. |
| Expect Flags | Meta byte 1 bits 5-8 in Record mode (Role C). Each flag declares whether its corresponding component (Value / Time / Task / Note) is present in the record. The decoder reads no component it has not been told to expect. |
| Meta Byte | The first byte of every BitPad transmission. Carries mode, ACK request, continuation, treatment switch, and content field. The universal table-of-contents for the transmission that follows. |
| Microservices Principle | The architectural rule governing BitPads design: system bytes carry only invariant load-bearing logic. All optional functionality is a module, attached via control or extension bytes, costing zero when absent. |
| Note Component | Free-form supplementary content. Encoded as UTF-8 text, packed ASCII, binary pictography, or custom binary. Declared by Note header byte. |
| Pure Signal | A transmission consisting of Meta byte 1 alone. No payload. The 8 bits of the Meta byte carry the complete message. The universal heartbeat, pulse request, and status beacon. |
| Record Mode | BitPad mode declared by Meta byte 1 bit 1=1. Full record with Meta byte 2, Layer 1, and optional components. Supports all four component types. |
| Rolling Codebook | The mechanism by which in-band category shift control bytes progressively change the active stream codebook mid-transmission. Provides semantic obscuration for flag streams without cryptographic overhead. |
| Setup Byte | An 8-bit configuration byte preceding the Value block when Meta byte 2 bit 7=1. Declares tier, scaling factor, decimal position, context source, and rounding convention for the record's value encoding. |
| System Context Extension | A variable-length block following Layer 1 when Meta byte 1 bit 2=1 in Record mode. Provides namespace context for the numeric Sender ID, triangulating identity across Network, System, and Node levels. |
| Task Component | An instruction, action, or command associated with a record. Declared by Task short form (1 byte) with optional extension blocks for target node, timing, conditions, and recurrence. |
| Time Block | The Tier 2 time component. A variable-length block declared by Time Block Header. Supports up to four time purposes (record timestamp, task execution, task duration, validity/expiry) with shared or per-field references. |
| Tier 1 Time | A single 8-bit integer carrying a session-relative or external-reference time offset. The most common and cheapest time representation. Reference declared in Meta byte 2\. |
| Tier 3 Value | The 24-bit default value block. Stores integers 0 to 16,777,215 with no gaps. Assumed when no Setup byte is present. Subsumes Tiers 1 and 2 — any smaller value is transmissible in a 24-bit block. |
| Treatment Switch | Meta byte 1 bit 4\. Selects between basic descriptor mode (bits 5-8 \= Role A) and category mode (bits 5-8 \= Role B) in Wave transmissions. |
| Wave Mode | BitPad mode declared by Meta byte 1 bit 1=0. Lightweight transmission. No Layer 1 required in an established session. Suitable for simple values, status updates, commands, and short messages. |

