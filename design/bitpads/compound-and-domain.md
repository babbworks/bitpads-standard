---
---
Some accounting events need more than one record. A sale with a simultaneous inventory reduction is an income entry plus a cost-of-goods entry, and no single 40-bit record carries both. Compound mode lets a group of records stand for one event. And the same 40-bit record that carries the event carries any conserved quantity at all — dollars, kilograms, watt-hours, land area — because the record never says what it is counting. The batch header does.
{: .plain}

### Compound mode

Compound mode is BitLedger v3 §7. The first record of a group is complete and self-sufficient, with its Completeness bit (39) set to 1 (Partial) to signal that a continuation follows. The next record sets its account-pair code to 1111, declaring linkage to the immediately preceding record. The current Record Separator value in Layer 2 is the implicit identity of the compound group. The doc's worked example is a sale with cost-of-goods recognition: the income entry first, complete on its own, then the cost entry linked to it by the 1111 marker.

The design's elegance is that a partial record is still a valid record. A receiver that understands only single records can post the first record of a group and ignore the continuation marker — it gets a correct but incomplete picture, not a corrupt one. The design's risk is the same property: a receiver that misses the continuation, or that joins the session mid-group, holds a partial event and has no way to know it is partial except the Completeness bit, which it may already have passed. The implicit identity — the separator value — is sufficient only while the receiver has seen the whole batch in order.

### The Compound Mode note

The Compound Mode design note (2,423 words) argues the tradeoffs and names a "genuine problem case." It is a design note, not normative text. The distinction matters: the note explores, the spec decides, and the note's recommendation is not the spec's decision until the spec adopts it. The note's existence is itself a signal — compound mode was the part of the design its author felt needed arguing for, not merely specifying. The new spec must either adopt the note's recommendation, reject it with reasons, or leave compound mode as specified in §7 and the note as a note. What it must not do is treat the note as if it were the spec.

### The Universal Domain

The Universal Domain doc (v1.0) takes the same 40-bit record and re-reads it for any conserved quantity. Its core moves are: 16 flow archetypes, from 0000 Source→Sink (fuel tank to thruster, battery to payload) to hierarchical allocation (mission control allocating a power budget to a rover subsystem) and beyond; Quantity Type codes in Layer 2 bits 36–41 in Engineering Mode, with scaling and decimal position reinterpreted in physical units and "gapless coverage confirmed"; an engineering-mode reinterpretation of Layers 1–2; the conservation invariant restated for physical systems with a tolerance; and worked examples — a spacecraft propellant burn, inter-satellite power debt, a compound engine-firing event with environmental-control thermal impact, and an IoT edge sensor data-packet accounting case.

The claim the doc makes, in its own words, is that the conservation invariant is the same mathematics in every domain, and the record encodes the invariant rather than asking the application to enforce it. The Domain is therefore not an extension of the record but a re-reading of it: nothing in the 40 bits changes, and everything about what the bits mean changes. That is why the Domain can claim transport compatibility with CCSDS, DTN, MQTT, raw RF and Ethernet/IP without changing the record — the record is already domain-free.

### The tolerance question

The Domain restates the conservation invariant "for physical systems with a tolerance." A financial batch must sum to exactly zero; a physical system is measured, and measurement has error. The doc states the tolerance but does not say whether it weakens the invariant or merely states the precision of the measurement. If the invariant is exact and the tolerance is a property of measurement, then the Domain's claim is as strong as the financial claim. If the tolerance is part of the invariant itself — if a physical batch may sum to a small non-zero value and still balance — then the Domain has a different invariant, and the claim that it is "the same mathematics" needs qualifying. The doc does not answer this, and the new spec should.

### Open questions

#### Is the implicit compound identity sufficient for a receiver that joins mid-batch?

The separator value identifies the group only to a receiver that has seen the batch from its start. Does a compound group need an explicit identity, or is the Completeness bit plus the separator enough?
{: data-state="open" data-from="compound-and-domain"}

#### Does the Universal Domain need its own pair table?

The 14-pair table is financial. In engineering mode, do the 16 flow archetypes replace pairs, or do pairs still classify the flow and archetypes describe it? The doc gives both tables; it does not say how they relate.
{: data-state="open" data-from="compound-and-domain"}

#### Does the spec adopt the Compound note's recommendation?

The note names a genuine problem case and a recommendation. Is the recommendation adopted into the spec, rejected with reasons, or left as a note?
{: data-state="open" data-from="compound-and-domain"}
