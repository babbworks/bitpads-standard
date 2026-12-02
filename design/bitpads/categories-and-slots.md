---
---
The Enhancement grammar gives BitPads a compact control language: 32 control codes, of which 28 are agreed unconditionally and 4 conditionally, and 13 signal positions in which a frame can carry a signal. The grammar is optional — a plain transmission costs nothing extra — and it attaches as a module, present only when needed. Its disagreements are the sharpest in the standard: the agreed-set count is wrong in the document that states it, and one category has two incompatible wire formats.
{: .plain}

### The five-bit atom and the C0 block

The Enhancement Sub-Protocol's lineage is the five-bit atom: control codes inherited from the telegraph and ASCII C0 tradition, re-read as a compact grammar for signalling. The C0 block holds 32 codes. The doc's §4.2 table lists 28 unconditional codes and 4 conditional codes — 28 + 4 = 32, every C0 code usable given correct channel typing. But §4.4 states the final set as "29 unconditional plus 4 conditional," and the §17 glossary repeats "29 unconditional plus 4 conditional." 29 + 4 = 33, which exceeds the 32 codes that exist. The §4.2 table is internally consistent at 28; the §4.4 and glossary figures are the error. The correct count is 28, and the "29" is a doc fix, not a design question — but it is a doc fix the new spec must actually make, because the worked examples downstream use the count.

The lineage matters because it explains the shape. A five-bit code space is small enough to ride inside a frame at almost no cost, and old enough that its codes carry meanings — acknowledgement, retransmission, cancellation — that every terminal already understood. The grammar does not invent control; it reuses control, and its novelty is in the typing: each code's meaning depends on the channel type it is used on.

### Signal slots P1–P13

The grammar defines 13 signal positions, in four groups: S, P1–P3; R, P4–P8; T, P9–P11; W, P12–P13. The assembly encoder reserves storage for P4–P8 only, which is the R group, and the signal-slot presence byte plus the first signal are built only when enhancement is on and slots are set. The other groups exist in the doc and in the grammar; whether the implementation carries them is a separate question, and the two-CLIs overview records that the guide's claim that slot data was "to be added" is stale — the flags exist and are parsed.

The slot numbering itself is disputed: the Enhancement doc counts P1–P13, while the technical overview counts P0–P12. The numbering is off by one somewhere. The storage agrees in both — P4–P8 in the context block — so the disagreement is in the naming, and naming is what a receiver implements against. The new spec must pick one numbering and say so.

### The three new categories

The Enhancement Sub-Protocol introduces three new BitPads categories: 1100 Compact Command Mode, 1101 Context Declaration, and 1110 Telegraph Emulation Mode. None is required for a standard transmission. Each attaches as a microservice — present only when needed, costing nothing when absent. Compact Command carries short commands in a Wave frame. Context Declaration lets a sender state the context a receiver should interpret the following records against. Telegraph Emulation is the one specified low-bandwidth mode: a stream category in BitPads v2 §9 and §2.3, whose full grammar lives in Enhancement §13, and whose stated intent in the README's Vision is "legacy-compatible telegraph emulation that a 1960s teleprinter can receive correctly."

### The disagreement that matters

Category 1101 has two incompatible wire formats: the Enhancement doc's and the Website's. They cannot both be implemented. The doc is canonical — the Website is the diverged copy — but the Website's format is the one a reader of bitpads.org would implement, so the divergence is live, not historical. This is the single most load-bearing disagreement in the Enhancement material: a category with two wire formats is two categories sharing a number. The new spec must state one format and mark the other as superseded, or state that the category is split.

### Open questions

#### 28 or 29?

The §4.2 table says 28 unconditional codes; §4.4 and the glossary say 29. The table is consistent and the text is not. Is there any reading under which 29 is correct — for instance, a code counted twice across channel types — or is it simply an error to correct?
{: data-state="open" data-from="categories-and-slots"}

#### Which 1101 wire format is normative?

The doc's or the Website's? And if the doc's, does the Website page get corrected, or does the category keep a documented divergence until the Website is re-synced?
{: data-state="open" data-from="categories-and-slots"}

#### P1–P13 or P0–P12?

Which numbering does the new spec adopt, and does the technical overview get corrected to match, or does the doc?
{: data-state="open" data-from="categories-and-slots"}
