# Design vision — PROPOSAL, not adopted, not a description

Kind: proposal. Describes: **nothing built and nothing decided.** This is a
draft vision for the owner to direct, correct, or reject. It is drawn only
from what the standard itself already says about where it is reaching —
bitpads-standard README.md ("The Vision", "Design Heritage", "The Guiding
Principle", "Why This Matters") at main `b670423` — and it adds no new
claims about the implementation. Home: `DESIGN.md` in bitpads-standard. Proposal for the owner to adopt, correct, or reject — staged, not adopted. It is also the missing w20 reading-list source for the Start
page: the Start page cannot cite a vision until one exists.

## What the standard already says (the only permitted sources)

- **The Vision (README, 165 words):** "every meaningful exchange of value
  between entities is a conservation law. Money conserved. Mass conserved.
  Energy conserved. Data conserved." The goal as written is "a single
  protocol that works without modification from a deep-space telemetry link
  to a high-frequency industrial controller to an IoT sensor reporting
  resource consumption — and that carries financial transactions on the same
  wire format as physical flows, because they are the same mathematics."
- **Design Heritage (167 words):** the first principles are drawn from the
  oldest communication systems — Sumerian accounting tokens, cuneiform clay
  tablets, tally sticks — "a compact mark that carries expanded meaning at
  the receiver's end because both parties share a codebook. The mark itself
  is minimal. The meaning is rich."
- **The Guiding Principle (176 words):** the protocol "did not set out to be
  universal. It became universal because the conservation invariant is
  universal."
- **Why This Matters:** efficiency that compounds, error detection that goes
  deeper than the application layer, and a protocol that "thinks in
  conservation laws".

## The proposal, in the owner's words where possible

BitPads is reaching toward **one wire format for every conserved thing**.
Not one format per domain with a translation layer between them, and not a
general-purpose binary format with accounting bolted on — one format, because
the invariant is one thing. The design reaches in three directions at once,
and the tension between them is the design:

1. **Downward, toward the smallest possible mark.** One byte must be enough
   to say "alive". The heartbeat is the design's proof: if the simplest
   meaningful exchange cannot be said in a byte, the format has failed at
   its own first principle. Everything else attaches only when needed, at
   exact cost.
2. **Outward, toward every domain that conserves.** Money, mass, energy,
   data, power obligations, mission telemetry — the same 40-bit record, the
   same batch-must-sum-to-zero rule. The Universal Domain doc is the written
   form of this reach; the vision is that no new domain needs a new format,
   only a new archetype code.
3. **Backward, toward the oldest codebooks.** Sumerian tokens and tally
   sticks are not decoration in the doc; they are the claim that this is how
   humans have always recorded value — a minimal mark, a shared codebook, a
   receiver who knows how to expand it. The protocol's modernity is that it
   makes the codebook explicit and the expansion mechanical.

What the vision does **not** claim: that BitPads is finished, that it is
deployed anywhere at scale, or that any of the three reaches is proven. The
README's own "Known gaps" (no test vectors, no decoder in the assembly CLI,
the 28-vs-22-byte discrepancy) are the honest distance between the vision
and the implementation, and this proposal does not close them by assertion.

## What only the owner can decide (the questions this proposal asks)

1. Is "one wire format for every conserved thing" the right statement of
   where BitPads is reaching — or is the reach narrower (financial +
   physical telemetry) or wider (any structured information, conserved or
   not)?
2. The README's vision is civilisational in tone ("civilisational record").
   Should the Design page keep that tone, or state the vision in plainer
   engineering terms?
3. Does the vision include the C0 Enhancement Grammar's telegraph emulation
   and binary pictography as part of the reach (a protocol that can speak to
   a 1960s teleprinter), or is that a module, not part of the vision?
4. The BitPads-for-GIS thread (ten-phase plan, Mars-grade profile) extends
   the same conservation idea to land data. Does the vision name GIS/land
   as a domain the protocol reaches toward, or is that a separate
   application of the same idea?
5. Is there a version of this vision that BitLedger shares, or does
   BitLedger need its own — "double-entry at the wire level" as a vision in
   its own right?

## Sources

- `babbworks/bitpads-standard` main `b670423`: `README.md` (§§ "The Vision",
  "Design Heritage", "The Guiding Principle", "Why This Matters",
  "Current Status" / "Known gaps").
- Nothing else was used. No implementation claim appears in this proposal.
  Where it paraphrases the README, it says so; where it asks a question, the
  question is the content.
