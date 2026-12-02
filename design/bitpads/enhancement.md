---
---
The Enhancement Sub-Protocol is an optional module that attaches to any BitPads transmission to provide industrial-strength signalling, dynamic context management, legacy-compatible telegraph emulation, compact command sequencing, and nested transmission structures. It is a companion to the BitPads Protocol, the BitLedger Protocol, and the Universal Domain — and none of its additions are required for a standard transmission. Each attaches as a microservice, present only when needed, costing nothing when absent.
{: .plain}

### The governing principle

The doc states its governing principle explicitly: "system bytes carry invariant load-bearing logic; everything else is a module. The C0 Enhancement Module is a service loaded on demand, at exactly the scope level required, at exactly the cost of what it provides." That principle is the reason the grammar exists in its shape. BitPads' core record is minimal — 40 bits, four things carried — and anything beyond the minimal record must justify its bytes. The Enhancement grammar justifies its bytes by being loadable at a scope: a sender that needs only a priority signal pays for a priority signal, not for the whole grammar.

The principle also explains the doc's structure. The grammar, the slots, the three new categories, the nesting framework and the parser stack are separate mechanisms, and each is separately loadable. A transmission can carry a signal without carrying a context declaration, and can nest sequences without opening a telegraph stream. The doc's cost accounting — overhead at each level, break-even points — is the evidence for the principle, not decoration on it.

### The grammar: the five-plus-three split

The C0 grammar splits its 32 codes into the agreed set (28 unconditional, 4 conditional — see the categories section for the count dispute) and assigns each code a typed meaning depending on the channel it is used on. The "five-plus-three" split is the grammar's core move: five bits of code, three bits of typing, so that the same code can mean different things on different channels without ambiguity, because the channel type is declared and the receiver knows which typing applies. The doc tabulates all eight byte values for each of the 28 unconditional codes, so the grammar is fully specified at the byte level rather than described in prose.

### Nesting and the parser stack

The grammar provides a complete nesting framework with a formally specified parser stack. Sequences can nest inside sequences, and the parser tracks the nesting depth and the state at each level. The doc specifies the stack's behaviour — what opens a nesting level, what closes one, what happens to a signal inside a nested sequence — rather than leaving it to implementations to agree on. That formality is what makes the grammar a protocol rather than a convention: two parsers that implement the specified stack agree on the structure of any nested transmission, including the malformed ones.

### Levels 0–5 and their costs

The grammar is loaded at one of six levels, and the cost of each level is stated:

| Level | Cost |
|---|---|
| 0 | 0 everywhere — the grammar is absent |
| 1 | 1 Meta byte per session, 1 byte per signal |
| 2 | 1 byte (presence) per record, 1 byte per slot |
| 3 | 1 bit (Layer 2) per session |
| 4 | 1 bit (Layer 1) per session |
| 5 | 1 bit + 1 stream control byte per session |

The break-even analysis compares session-level activation against per-signal cost: a session that will carry many signals pays once at Level 4 and nothing per signal; a session that will carry one signal pays per signal at Level 1 and nothing per session. The doc gives integration examples at each level — a 2-byte priority alert with acknowledgement at Level 1, a slot-carrying record at Level 2, a session-flagged enhancement at Level 4 — so the levels are not abstract: each is a concrete wire shape with a concrete cost.

### The worked examples, and two wrong bytes

The doc's worked examples were recomputed during the enrichment work, and two bytes are wrong. In §14.4, `0x2A` is LF+Continuation, not BEL+Continuation (`0x27` is BEL+Continuation); and `0x33` is DC3+Continuation, not DC3+Priority (`0x93` is DC3+Priority). The errors are small — single bytes in examples — but they are in the worked examples, which are the place a reader checks their understanding. A reader who implements from the examples as written implements the wrong bytes. The corrections are stated here and carried into the mismatch register; the new spec must print the corrected bytes.

### Open questions

#### Should the levels be loadable independently, or only in order?

The doc presents levels 0–5 as a ladder, but its microservice principle suggests independent loading. Can a transmission load Level 2 slots without Level 1 signals, or does each level assume the ones below it?
{: data-state="open" data-from="enhancement"}

#### Do the corrected example bytes change any other example?

The two wrong bytes are in §14.4. Do other worked examples in the doc depend on the same byte values, or on the same misreading of the code table? The enrichment work recomputed two; the rest of §14 was summarised, not individually re-verified.
{: data-state="open" data-from="enhancement"}
