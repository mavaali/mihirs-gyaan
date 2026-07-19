# Example: compiling scattered notes on "spaced repetition"

A worked example showing the skill applied to four mock sources. The "before" shows the quote-dump failure mode; the "after" shows the seven-step discipline producing a compiled page with a deduplicated body, a surfaced tension, and a flagged gap.

## Setup

The user says: "compile my notes on spaced repetition." A search of `$VAULT_ROOT` turns up four sources that touch the concept:

- **[S1]** `literature/make-it-stick.md` — book highlights. "Retrieval practice — recalling facts from memory — is more effective for learning than re-reading. Spacing retrieval out over time strengthens memory more than massing it. The harder the retrieval (within reason), the stronger the benefit."
- **[S2]** `clippings/supermemo-algorithm.md` — web clipping. "Spaced repetition is a scheduling algorithm: after each successful recall, the interval to the next review is multiplied by an ease factor (typically ~2.5), so intervals expand geometrically. A lapse resets the interval."
- **[S3]** `fleeting/anki-notes.md` — quick capture. "Spaced repetition works by expanding the gap between reviews each time you get a card right. It's basically the same idea as retrieval practice — pulling the answer from memory each review is what makes it stick."
- **[S4]** `ideas/spacing-vs-cramming.md` — developed note. "The spacing effect is well-established for facts and vocabulary. But I've seen claims it transfers to conceptual/skill learning too, and I'm not convinced — the evidence I've read is all discrete-item recall. Open question whether interval scheduling helps for genuinely conceptual material."

## Before (quote-dump — wrong)

> **Spaced repetition**
>
> - "Retrieval practice — recalling facts from memory — is more effective for learning than re-reading. Spacing retrieval out over time strengthens memory more than massing it." — make-it-stick.md
> - "Spaced repetition is a scheduling algorithm: after each successful recall, the interval to the next review is multiplied by an ease factor (typically ~2.5)." — supermemo-algorithm.md
> - "Spaced repetition works by expanding the gap between reviews each time you get a card right." — anki-notes.md
> - "The spacing effect is well-established for facts and vocabulary." — spacing-vs-cramming.md

This is a quote-dump. It pastes four excerpts and calls it a page. It never states what the concept *is* in one line, never notices that `[S1]` and `[S3]` say the same thing, never surfaces that `[S1]/[S2]/[S3]` treat spaced repetition as established while `[S4]` flags a live doubt about its scope, and leaves the reader to do all the synthesis the skill was supposed to do.

## After (seven-step discipline — right)

**Step 1 — Scope.** Concept: spaced repetition. Provisional definition: a review-scheduling method that expands intervals between successful recalls. In: the scheduling mechanism, the underlying spacing/retrieval effects, its evidence base. Adjacent-but-out: `[[retrieval practice]]` (related mechanism, broader), `[[the spacing effect]]` (the cognitive phenomenon the method exploits), `[[interleaving]]` (a different scheduling idea).

**Step 2 — Gather.** Four sources, `[S1]`–`[S4]`, listed above.

**Step 3 — Extract claims (tagged):**
- Retrieval from memory beats re-reading `[S1]`
- Spacing retrieval beats massing it `[S1]`
- Harder retrieval → stronger benefit `[S1]`
- It's a scheduling algorithm: interval × ease factor (~2.5) after each success `[S2]`
- A lapse resets the interval `[S2]`
- Works by expanding the gap between reviews on each success `[S3]`
- It's "basically the same idea as retrieval practice" `[S3]`
- Spacing effect well-established for facts/vocabulary `[S4]`
- Transfer to conceptual/skill learning is doubted; evidence is all discrete-item recall `[S4]`

**Step 4 — Cluster & dedupe.** Two clusters emerge — *mechanism* and *evidence*. Dedupe: "expanding the gap on each success" `[S3]` and "interval × ease factor after each success" `[S2]` are the same claim at different resolutions → merge to `[S2,S3]`, keeping both tags.

**Step 5 — Surface tensions.** `[S3]` equates spaced repetition *with* retrieval practice ("basically the same idea"). `[S1]` treats them as distinct-but-related (retrieval is the act; spacing is the schedule). Definitional tension. Separately, a scope gap: `[S1]/[S2]/[S3]` present the method as broadly effective; `[S4]` restricts the strong evidence to discrete-item recall and doubts conceptual transfer — the two sides differ in grounding (established finding vs. flagged doubt), a provenance-flavored tension worth labeling per `claim-labeling`.

**Steps 6 & 7 — the compiled page:**

```markdown
# Spaced repetition

> A review-scheduling method that expands the interval before the next review each time
> an item is successfully recalled, exploiting the spacing effect to strengthen long-term memory.

## Mechanism
After each successful recall, the next review is pushed further out — concretely, the interval
is multiplied by an ease factor (~2.5 by default), so intervals grow geometrically; a failed
recall (lapse) resets the interval short [S2,S3]. The method operationalizes two findings from
memory research: retrieval from memory outperforms re-reading, and spacing those retrievals out
outperforms massing them, with more effortful (but successful) retrieval yielding more benefit [S1].

## Evidence base
The spacing effect is well-established for discrete factual material — vocabulary, facts,
paired associates [S1,S4]. Its extension to conceptual understanding and skill acquisition is
less settled (see Tensions).

## Tensions
- **Is it the same as retrieval practice?** — [S3] treats spaced repetition and retrieval
  practice as "basically the same idea"; [S1] treats them as distinct-but-linked — retrieval
  is the *act* of recall, spacing is the *schedule* those acts follow. Definitional. Unresolved
  here; the page above uses the [S1] distinction but flags [S3]'s conflation.
- **Does it transfer beyond discrete recall?** — [S1]/[S2]/[S3] present the method as broadly
  effective; [S4] restricts the strong evidence to discrete-item recall and explicitly doubts
  transfer to conceptual/skill learning. Provenance mismatch: an established finding `[DATA-ish]`
  vs. a sourced-but-unresolved doubt `[HYPOTHESIS]`. Not averaged — both stand.

## Open questions / gaps
- Whether interval scheduling helps genuinely conceptual material, not just discrete items —
  raised by [S4], answered by no source here. Under-sourced; needs a source on conceptual transfer.
- The default ease factor (~2.5) is asserted by [S2] alone — single-source, unverified.

## Sources
- [S1] literature/make-it-stick.md — book highlights
- [S2] clippings/supermemo-algorithm.md — web clipping
- [S3] fleeting/anki-notes.md — quick capture
- [S4] ideas/spacing-vs-cramming.md — developed note

## Related
- [[the spacing effect]]
- [[retrieval practice]]
- [[interleaving]] (not yet written)
```

## Why the discipline beat the dump

The quote-dump preserved four excerpts and nothing else. The seven steps produced four things the dump could not:

1. **A committed one-line definition** — genus (review-scheduling method) plus differentia (expands intervals on successful recall).
2. **Dedupe with provenance kept** — `[S2]` and `[S3]`'s mechanism claims merged to `[S2,S3]` instead of sitting as two redundant bullets.
3. **A surfaced tension instead of a smoothed one** — `[S4]`'s doubt about conceptual transfer would have been buried as just another quote; the compiled page names it as a live, attributed disagreement and labels its asymmetry rather than letting the three confident sources drown it out.
4. **A flagged gap** — the single-source ease-factor number and the unanswered transfer question are marked as thin, so the user knows exactly where the page is load-bearing versus speculative.

The dump hides its own contradictions. The compiled page makes agreement, disagreement, and absence all visible at a glance.
