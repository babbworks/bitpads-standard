---
---
BitPads starts from one observation: every meaningful exchange of value between entities is a conservation law. Money conserved. Mass conserved. Energy conserved. Data conserved. The protocol encodes that invariant at the wire level, so a record that does not balance is not a valid record, not merely a record an application failed to check.
{: .plain}

### The observation

The README states the observation as the project's founding claim: the same algebraic invariant governs double-entry accounting, Kirchhoff's current law, mass balance equations, and momentum transfer. A factory floor that does not track material balance accumulates unexplained losses. A satellite constellation that does not track power obligations cannot settle debts between nodes. A supply chain that does not enforce the invariant that every unit leaving one station must arrive at another is operating on faith. The claim is not that these domains resemble each other. It is that they are governed by the same mathematics, and that a wire format can encode the mathematics rather than asking each application to enforce it separately.

The standard's own words draw the line carefully: the protocol "encodes that invariant at the wire level — not as a rule the application must enforce, but as a structural property of the encoding itself." That distinction is the whole design. A rule can be forgotten, skipped, or implemented differently by two parties. A structural property is present in every record or the record is malformed.

### What the protocol encodes

The carrier of the invariant is the 40-bit BitLedger record: a value, an account pair, a direction, and completeness flags, and nothing else. No account names, no timestamps, no currency — those live in the session and batch headers the record rides under. A batch of records must sum to zero. Cross-layer flag redundancy makes a mismatched record a protocol error detectable without a checksum. The same 40-bit shape that carries a financial transaction carries propellant mass, power obligations, or any other conserved quantity — that generalisation is the Universal Domain, treated in its own section.

Two properties of the encoding matter here. First, the invariant is checked at encoding time, before transmission, so round-trip delay does not affect correctness: the Mars Colony worked case notes that Earth latency of 7–30 minutes is "irrelevant: conservation enforced locally." Second, the reduction in size is structural, not compressive: one hundred transactions cost 4,112 bits against the spec's own comparison figure of 50,000–200,000 bytes for JSON, and nothing is decompressed at the receiver. Smallness is what makes the invariant cheap to carry over a constrained channel, and the channel section treats that claim on its own terms.

### The four layers, one insight

The README presents the project as four protocol layers, "each derived from the same insight." The layers are the BitPads wire format, the BitLedger record, the Enhancement grammar, and the Universal Domain generalisation. The claim is that the same invariant runs through all four: the wire format carries the record, the record carries the invariant, the grammar extends the record without breaking it, and the Domain re-reads the record for any conserved quantity. Whether that claim holds in each layer is a question for the layer's own section. The genesis claim is only that the layers were designed from one insight rather than assembled from four separate ones.

### What is not claimed

The genesis claim is about the invariant, not about perfection. Three limits are stated in the documents themselves and carried through this Design index rather than smoothed over. First, detection is not prevention: BitLedger v3 §1.1 says mismatches are "protocol errors detectable without a separate checksum," while the site's Start page says a frame that does not balance "cannot be constructed." Those are different claims, and the open question below asks which one the standard means. Second, the record's guarantees hold within a batch: the batch must sum to zero, and a receiver that joins a session mid-batch has no stated way to establish the balance of the part it missed. Third, the invariant says nothing about delivery: a record can be perfectly balanced and still never arrive. Transport, ordering, and replay are the subject of the verification section, where four mechanisms the site promises turn out to have no normative text behind them.

### Open questions

#### Prevention or detection?

Can a non-balancing frame be constructed at all, or only detected after construction? The site says the former; v3 §1.1 says the latter; the README's "conservation enforced at encoding time" sits between the two. This is a real claim difference, not a paraphrase difference, and the new spec must state one of them.
{: data-state="open" data-from="conservation"}

#### Does the Universal Domain need its own invariant statement?

The Domain re-reads the record for physical quantities, with the conservation invariant restated "for physical systems with a tolerance." Is a tolerance a weakening of the invariant, or is the invariant exact and the tolerance a property of measurement? The Domain doc states the tolerance; it does not answer that question.
{: data-state="open" data-from="conservation"}
