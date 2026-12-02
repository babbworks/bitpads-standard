---
---
An amount is encoded as an integer multiple of a precision step. The step is set by the session and the batch, not by the record: a scaling factor and a decimal position, inherited from Layer 2, decide how much one count is worth. The largest amount the record can carry is 33,554,431 times the scaling factor, divided by ten to the power of the decimal position — and every integer multiple of the step up to that maximum is exactly reachable, with no gaps.
{: .plain}

### The Master Formula

BitLedger v3 §10.1 states the formula the whole encoding rests on: Max Real Value = 33,554,431 × SF / 10^D, where SF is the scaling factor and D the decimal position. The precision step is SF / 10^D, and the minimum non-zero value is the same step. Every integer multiple of the step from zero to the maximum is exactly reachable; there are no gaps within a band. The doc calls the diagonal symmetry of its verification grids "the design invariant" — the property that the encoding is uniform across its whole range, not merely adequate at the common values.

The formula's shape is the point. The record does not carry a floating-point number, with its rounding behaviour and its platform-dependent edge cases. It carries an integer count of steps, and the step is declared once, in the open, where both parties can see it. Two parties that agree on SF and D agree on every amount the record can express, exactly. Two parties that disagree on SF and D disagree on everything, and the disagreement is visible in the Layer 2 header rather than hidden inside a value.

### Scaling and decimal position

The scaling factor, decimal position and tier do not come from the record. They come from the session defaults (tier 3, scaling ×1, decimal position 2 places) and from the Layer 2 batch header, and they are overridden per record only when they deviate: the Setup Byte is never given by the user but is auto-inserted when tier, scaling factor or decimal position deviate from the session defaults. That is the "defaults cost nothing" principle applied to value encoding — the common case carries no extra byte, and the uncommon case pays exactly one.

The worked decode examples in the doc (§4.4) run from $4.53 exact to $1,847,293,651.37, described as "arbitrary billion-scale, exact via compound." The billion-scale case is exact only because compound mode exists: a single record cannot carry it. Value encoding and compound mode are therefore not separate topics. The Master Formula states what one record can carry; compound mode states what a group of records can carry; the boundary between the two is where the encoding's completeness is actually decided.

### Rounding

Rounding is encoded, not approximated. Bits 26–27 carry a two-bit rounding signal in sign-magnitude form (§5.1), a rounding-balance field sits in Layer 2 (§3.4), and a conflict-resolution rule governs the case where bits 27 and 32 disagree (§5.2). The encoder's decision algorithm is §5.4; the verification grids are §10.2–§10.6, covering maximum value, precision step, diagonal symmetry, and an absolute ceiling.

Two things about the rounding design are worth stating plainly. First, rounding is part of the record, so a receiver can see that a value was rounded and by what rule — it is not a silent property of the sender's arithmetic. Second, the conflict rule exists because the record carries redundant information about rounding in two places, and redundancy that can disagree needs a rule for which copy wins. The cross-layer redundancy that makes the record self-checking also creates the disagreements the spec must resolve, and §5.2 is one of those resolutions.

### Open questions

#### The verification grids were read, not recomputed

The §10.2–§10.6 grids — maximum value, precision step, diagonal symmetry, absolute ceiling — were read during the enrichment work and summarised, not individually re-verified. The Master Formula's claim of gapless coverage rests on those grids. Recomputing them is verification work that has not been done, and the new spec should record whether it has been done before it asserts the formula.
{: data-state="open" data-from="value-encoding"}

#### Does the formula hold across all bands?

The formula is stated per band, with the scaling factor selecting the band. The doc's examples cover the financial bands. Do the formula and the grids hold identically in the engineering bands the Universal Domain adds, where the scaling factor is reinterpreted in physical units, or does the reinterpretation change what "exact" means?
{: data-state="open" data-from="value-encoding"}
