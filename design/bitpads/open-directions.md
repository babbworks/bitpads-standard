---
---
This index is a first version, not a settled record. Everything in it is open: the sections are unpublished, the version is unlabelled, and the owner has not accepted any of them. What follows is what is undecided, what would settle each undecided thing, and what work is parked rather than done.
{: .plain}

### The new spec

The consolidated spec draft (Thread C) is a skeleton, not a spec. Sections 1–4 have base text with citations; the delta list (D-01–D-10) records where the consolidated text departs from the current documents; nine open items and five owner decisions sit in §7. Version number, status, and whether the new spec supersedes anything are the owner's decisions — left as TBD deliberately. The draft also leaves open where the version register lives (the recommendation is `spec/versions/index.json` in bitpads-standard, on the Stream pattern) and what happens to BitLedger's half of the spec while the BitLedger-standard build-up is parked.

The spec's job is to settle the mismatches, not merely to gather them. A consolidated spec that restates the current documents' disagreements is a better index of the disagreements, not a resolution of them. The five decisions in §7 are the minimum the spec needs before it can be written as a spec: its version number, its status, what it supersedes, where its register lives, and what happens to BitLedger's half.

### The 28 mismatches

Twenty-eight glaring mismatches were gathered during the enrichment work, each with its sources and a resolution path, and none was resolved by flagging. The sharpest six are: the three-way footprint disagreement (README vs v2 §11.1 vs dispatch comments, including the 28-vs-22-byte gap); prevention vs detection (site vs v3 §1.1); the agreed-set count (28 in the table, 29 in §4.4 and the glossary); the slot numbering (P1–P13 vs P0–P12); category 1101's two wire formats (doc vs Website); and the transport promises (four mechanisms with no normative text). The full register is in the prep folder's MISMATCHES.md. The owner directs each mismatch later; this index carries them as open questions in the sections they belong to, so that no section reads as settled where its sources disagree.

### The unified Lab

Many of the mismatches may benefit from a unified Lab — one Lab that runs the experiments that would settle them, rather than ten separate investigations. The proposal (not built) is in the prep folder: what one Lab would run for ten of the mismatches and what would settle each. The proposal's open questions are for the owner: whether to build it, where it lives, which CLI and which copy it runs against, and what its first batch covers. The original scope of the enrichment work excluded Labs, and the Lab framework port is parked; the unified Lab proposal is a separate decision from either.

### The parked work

Two bodies of work are parked, not forgotten. The BitLedger-standard build-up is parked: BitLedger's Design and Spec keep citing documents inside bitpads-standard, its section keeps its current shape, and the catalogue's wrong `code_url` (pointing at the empty `bitledger` repo) stays wrong until the build-up is revisited. The assembly-CLI reconciliation is parked: the two copies of the encoder differ in two files, the technical overview and the guides describe the assembly CLI, and the owner has said this job is BitPads, not the assembly CLI. The parked work is recorded in the prep folder's FUTURE.md so that parking it is a decision with a record, not work silently dropped.

### Open questions

#### The five spec decisions

Version number, status, supersedes, register home, BitLedger's half. Which of these can be decided now, and which need the mismatches settled first?
{: data-state="open" data-from="open-directions"}

#### Build the unified Lab?

If so, where does it live, which CLI and copy does it run, and what is its first batch? If not, how are the ten mismatches it would have settled to be settled instead?
{: data-state="open" data-from="open-directions"}

#### Which mismatches first?

The 28 are gathered and the owner directs each. Is there an order — the spec-blocking ones first (footprints, count, numbering, 1101, transport), or the smallest fixes first (the README index paths are already fixed; the "29" count and the two worked-example bytes are one-line corrections)?
{: data-state="open" data-from="open-directions"}
