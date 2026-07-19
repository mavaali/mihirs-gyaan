# Concept-page template — annotated

The bare template lives in `SKILL.md`'s Output format block. This file annotates it and drills into the two hardest parts: writing a **good one-line definition** and writing a **good tension**. Those are the two places a compiled page usually fails — either the definition hedges into meaninglessness, or the tensions get smoothed away.

## The annotated template

```markdown
# [Concept name]                       ← the concept's name, as it would be titled in the vault

> One-line definition.                 ← blockquote. The core. One sentence, no hedging. See below.

## [Sub-theme 1]                       ← a cluster from step 4. Body is COMPILED PROSE, not quotes.
Synthesized understanding of this      ← paraphrase and fuse the claims; do not paste excerpts.
cluster's claims. Tags inline [S1,S4]. ← every load-bearing sentence carries its source id(s).
Quote "only exact wording that         ← verbatim quotes are rare and load-bearing only.
carries load" [S1].

## [Sub-theme 2]
...

## Tensions                            ← MANDATORY section. Never omit, even if it's one bullet.
- **[name]** — [S2] holds X; [S5]      ← name the disagreement, attribute both sides, don't resolve.
  holds not-X. [Kind]. Not resolved.

## Open questions / gaps               ← what's unresolved, contested, or thin.
- [question no source answers]
- [claim only [S3] supports]           ← under-sourced clusters get flagged here.

## Sources                             ← the [Sn] backbone from step 2.
- [S1] path / title / origin
- [S2] ...

## Related                             ← [[wikilinks]]. Flag targets that don't exist yet.
- [[adjacent-concept]]
- [[stub-concept]] (not yet written)
```

### Field notes

- **Title** is the concept, not the filename gymnastics. `# Spaced repetition`, not `# spaced_repetition_notes_final`.
- **Definition blockquote** uses `>` so it renders as a callout-ish lead in Obsidian and stays visually distinct from the body.
- **Source tags** go inline in the prose (`[S4]`), not in footnotes. The reader should trace any sentence to its origin without scrolling.
- **Tensions** and **Open questions** are separate on purpose. A tension is a *disagreement between sources*. An open question is an *absence* — something no source resolves. Don't merge them.
- **Related** links are graph edges. Use `[[double brackets]]` even in plain-markdown vaults; it degrades gracefully to text and lights up in Obsidian/Logseq.

## Writing a good one-line definition

The definition is the highest-leverage sentence on the page. If it hedges, the whole page reads as mush. Rules:

- **No hedging.** "X is roughly a kind of approach that some people use to sort of..." is not a definition. If you cannot commit to one sentence, your step-1 boundary is still fuzzy — go back.
- **Genus + differentia.** State the category, then what distinguishes it. "Spaced repetition is a *review-scheduling method* (genus) *that expands intervals between reviews as recall succeeds* (differentia)." This is the sentence pattern that actually defines.
- **Boundary-aware.** The definition should implicitly exclude the adjacent-but-out concepts from step 1. If your definition also describes a neighbor, it is too broad.
- **Source-neutral where possible.** The definition is *your* compiled synthesis, not a quote from `[S1]`. If sources define it differently, that difference is a **definitional tension** — the one-liner takes the common core, and the divergence goes in Tensions.

Bad → Good:
- Bad: "Encapsulation is an important OOP concept about hiding things." *(hedged, no differentia)*
- Good: "Encapsulation is *bundling data with the methods that operate on it and restricting outside access to that data's internal representation*." *(genus + differentia, commits)*

## Writing a good tension

A tension is the crown jewel. A bad tension either (a) isn't actually a disagreement, or (b) resolves itself in the writing. Both defeat the purpose. Rules:

- **Attribute both sides.** `[S2]` says one thing, `[S5]` says another. A tension with only one source cited is not a tension — it is an open question. Move it.
- **State it as a live disagreement, not a resolved one.** "Some say X but actually Y" is a resolution, not a tension. Write "`[S2]` holds X; `[S5]` holds Y; unresolved here" and stop. The reader resolves it, or the future does.
- **Classify the kind** (see the SKILL table): direct contradiction, definitional, scope/conditions, or provenance mismatch. The kind tells the reader *what sort* of disagreement it is — a real conflict vs. two truths under different conditions.
- **For provenance mismatches, borrow `claim-labeling`.** When one side is a measured result and the other is a guess, label them: "`[S2]` measured this `[DATA]`; `[S5]` asserts the opposite but offers no support `[HYPOTHESIS]`." Now the reader sees the tension is *asymmetric* — not two equal claims, but a finding against a speculation. This is the highest-value tension to surface because it is the one most likely to get smoothed into false balance.
- **For causal disagreements, borrow `causal`.** "`[S2]` says A causes B; `[S5]` says B causes A" — spell out each side's mechanism (per the `causal` skill) rather than averaging. Often both are downstream of an unnamed third factor, and writing the mechanisms exposes it.
- **Do not manufacture tensions.** If the sources genuinely agree, the Tensions section can be a single line: "No material disagreements among sources." Forcing a fake tension is as bad as hiding a real one.

Bad → Good:
- Bad: "Sources have slightly different takes on caching." *(vague, unattributed, no kind)*
- Good: "**Cache invalidation cost** — `[S2]` reports write-through caching adds negligible overhead (measured, `[DATA]`); `[S4]` claims it doubles write latency but cites no benchmark (`[HYPOTHESIS]`). Provenance mismatch — a measurement against an unsupported claim. Unresolved."

## The one-line reduction

If you remember nothing else about the output: **the definition commits in one sentence, the body compiles instead of quoting, and every disagreement is named and attributed rather than averaged away.**
