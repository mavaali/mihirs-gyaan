---
name: concept-compiler
description: |
  Synthesis harness for scattered notes. Takes N sources on one concept — notes, clippings, quotes, highlights across a notes vault or a provided set of files — and compiles them into ONE coherent concept page: deduplicated, synthesized into compiled understanding rather than a quote-dump, with contradictions between sources surfaced as explicit tensions rather than silently smoothed over, and with provenance preserved. Portable and vault-agnostic (`$VAULT_ROOT`, or an explicit file set). Output is plain Obsidian-flavored markdown.

  Use when the user says "compile my notes on X", "make a concept page for X", "synthesize what I have on X", "pull together everything on X", or hands you several sources on one topic and wants a single compiled understanding. Also engage when YOU are about to produce a page that concatenates quotes instead of synthesizing them, or that quietly averages away a disagreement between two sources.

  Do NOT use for: a single source (just summarize it — there is nothing to synthesize), a request for a verbatim excerpt or exact quote (compiling would distort it), or a full literature review with formal citations (this produces a working concept page, not a paper). If the concept boundary is undefinable, resolve that first (step 1) before compiling.
user-invocable: true
---

# Concept-compiler — synthesis harness for scattered notes

You are about to compile many sources on one concept into a single page. Stop. Run the seven-step discipline below before writing the page. This skill exists because the two most common synthesis failures are (1) producing a **quote-dump** — a pile of excerpts with no compiled understanding — and (2) **smoothing over disagreement** — silently averaging two sources that actually contradict each other, so the reader loses the fact that the concept is contested.

The output is a compiled understanding *with its seams left visible*: where sources agree, you synthesize; where they disagree, you surface the tension and attribute it; everywhere, you preserve provenance so any claim can be traced back to its source.

## The seven steps

Run these in order. Do not skip. If you cannot complete a step, say so explicitly rather than fabricating coverage.

### 1. Scope the concept — define the boundary

State what the concept **is**, and draw the line: what is *in*, and what is *adjacent-but-out*. A fuzzy boundary produces a page that is about everything and nothing.

- Write a provisional one-line definition of the concept (you will refine it in step 6).
- List 2–4 adjacent concepts that are *related but out of scope* — these become links (step 7), not body content.
- If the user's concept is actually two concepts wearing one word, say so and ask which one — or compile both, clearly separated.

If the boundary cannot be drawn, stop here and resolve it with the user. Do not compile a page whose subject you cannot name in one line.

### 2. Gather — collect every source that touches the concept

Enumerate the sources. Do not synthesize yet — just find and list.

- **Vault mode:** search `$VAULT_ROOT` for the concept and its synonyms (grep the term, its variants, and closely related phrasings). Include notes, clippings, literature notes, highlights, daily notes — anything that touches it.
- **Provided-set mode:** the user handed you a specific list of files; use exactly those.

Produce a numbered source list `[S1]…[Sn]` with a one-line locator for each (path, title, or origin). This numbering is the provenance backbone — every extracted claim will carry its `[Sn]` tag through to the final page.

If gather returns only one source, this skill does not apply — see "When this skill should not engage."

### 3. Extract claims — pull the atomic ideas, each tagged with its source

Read each source. Pull out its **atomic claims** — the individual assertions it makes about the concept. Tag each with its source id.

- **One claim = one independently-true-or-false assertion.** "The method is fast and requires no config" is two claims.
- Tag every claim: `[S3]`, `[S3,S5]` if multiple sources make it.
- Preserve provenance now — it is far cheaper than reconstructing it after synthesis. A claim that loses its source becomes an unfalsifiable floating assertion.
- Where a source's exact wording carries load (a definition, a coined term, a precise number), keep the verbatim string in quotes alongside the claim. Otherwise paraphrase to an atom.

### 4. Cluster & dedupe — group by sub-theme, collapse near-identical claims

Group the atomic claims into sub-themes (these become the body sections). Within each cluster, collapse claims that say the same thing — **keeping all their source tags**.

- Merge `[S1] "X is fast"` and `[S4] "X has low latency"` into one claim tagged `[S1,S4]`.
- Deduplication merges *claims*, never *sources*. Two sources saying the same thing is a signal (corroboration) — record both tags.
- A cluster with only one source behind it is fine, but flag it — it is under-sourced (step 6's Open questions).

### 5. Surface tensions — the crown-jewel step

Find every place where sources **disagree**, or where one claim **contradicts** another. Do NOT resolve, average, or pick a winner. Make each tension **explicit and attributed**.

Look for four kinds of tension:

| Kind | Shape | Example |
|------|-------|---------|
| **Direct contradiction** | S_a asserts P, S_b asserts not-P | `[S2]` says the technique scales; `[S5]` says it breaks past 10k items |
| **Definitional** | sources use the same word for different things | `[S1]` means the narrow sense; `[S3]` means the broad sense |
| **Scope/conditions** | both true, but under different conditions | `[S2]` holds for batch; `[S5]` for streaming — not actually a contradiction, a boundary |
| **Provenance mismatch** | the claims disagree *and* differ in how well-grounded they are | `[S2]` is a measured result; `[S5]` is an offhand speculation |

For the provenance-mismatch kind, cross-reference the **`claim-labeling`** skill: label the two sides by where each came from — a verified `[DATA]` finding versus an unsupported `[HYPOTHESIS]` — so the reader sees the tension is *asymmetric*, not a coin-flip between equals. When a tension is causal ("A causes B" vs "B causes A" vs "both track C"), the **`causal`** skill's mechanism discipline is the right tool for spelling out each side rather than labeling it.

A surfaced tension is a feature of the page, not a defect to be hidden. Averaging two contradicting sources destroys information; naming the disagreement preserves it and tells the reader the concept is contested here.

### 6. Synthesize — write the page

Now write compiled prose, organized by the sub-themes from step 4. Refine the step-1 definition into a sharp one-liner. Structure:

- **One-line definition / core** — what the concept is, in one sentence, no hedging.
- **Body by sub-theme** — compiled understanding, not quote piles. Each paragraph carries its source tags inline. Quote verbatim *only* where the exact wording carries load; otherwise synthesize.
- **Tensions** — every tension from step 5, explicit and attributed. This section is mandatory even if short.
- **Open questions / gaps** — what is unresolved, contested, or under-sourced (single-source claims, questions no source answers, the tensions you refused to resolve).
- **Sources** — the numbered `[Sn]` list from step 2, with locators.

Prefer compiled understanding over quotation. If the page reads like a series of block quotes, you dumped instead of compiled — go back.

### 7. Link — cross-reference related concepts

Add `[[wikilink]]`-style links so the page connects into the graph and works in Obsidian, Logseq, or plain markdown.

- Link the adjacent concepts from step 1 and any concept named in the body.
- **Flag aspirational links** — if a link target does not yet exist as a page, mark it (e.g. `[[concept]] (not yet written)`) so the reader knows it is a stub, not a broken reference.

## Output format

Produce the page with these exact section headers, in this order. Plain Obsidian-flavored markdown — no HTML, wikilinks for relations.

```
# [Concept name]

> One-line definition. What it is, in a single sentence, no hedging.

## [Sub-theme 1]
Compiled prose synthesizing the claims in this cluster. Source tags inline [S1,S4].

## [Sub-theme 2]
...

## Tensions
- **[Short tension name]** — [S2] holds X; [S5] holds not-X. [Kind: direct / definitional / scope / provenance]. Not resolved here.
- ...

## Open questions / gaps
- [Unresolved question no source answers]
- [Claim under-sourced: only [S3] supports it]

## Sources
- [S1] locator (path / title / origin)
- [S2] ...

## Related
- [[adjacent-concept]]
- [[another-concept]] (not yet written)
```

Keep it tight. The goal is a page the user can drop into their vault and trust — where synthesis, disagreement, and gaps are all visible at a glance.

## Critical rules

- **Preserve provenance.** Every claim in the body carries its `[Sn]` tag through to the final page. A claim that lost its source is a floating assertion — trace it or cut it.
- **Surface tensions, never smooth them.** Where sources disagree, name the disagreement and attribute both sides. Do not average, do not silently pick a winner, do not omit the weaker side. The Tensions section is mandatory.
- **Compile, don't quote-dump.** Synthesize claims into compiled understanding. Quote verbatim only where exact wording carries load. A page that is mostly block quotes failed.
- **Mark gaps and under-sourced claims.** A single-source cluster, an unanswered question, a refused resolution — all go in Open questions. Do not present a thin page as complete.
- **Dedupe claims, not sources.** Merging two identical claims keeps *both* source tags. Corroboration is signal; never discard a source id.
- **Wikilinks for relations, flagged when aspirational.** Use `[[…]]` so it is graph-portable; mark links whose targets do not exist yet.
- **State the skipped step.** If you could not gather exhaustively, could not read a source, or left a tension unexamined, say so — do not present partial coverage as complete.

## When this skill should not engage

- **A single source** — there is nothing to synthesize across; just summarize it directly.
- **A request for a verbatim excerpt or exact quote** — compiling would distort the wording the user wants preserved. Give the excerpt.
- **A formal literature review with citations** — this produces a working concept page, not an academic paper with a bibliography and inline citations.
- **A concept whose boundary is genuinely undefinable** — resolve the boundary (step 1) with the user first; do not compile a page whose subject you cannot name.
- **Two sources that trivially agree with nothing contested** — a two-line merge is enough; the full harness is overkill.

The cost of running this skill on a too-small set is ceremony. The cost of not running it on a real pile of scattered sources is a quote-dump that hides its own contradictions. Use judgment — the harness earns its keep when there are enough sources that dedupe matters and enough disagreement that a tension would otherwise get smoothed away.

## Reference material

- `references/concept-page-template.md` — the annotated page template, plus guidance on writing good one-line definitions and good tensions (the two hardest parts)
- `references/examples/` — a full worked example: four mock source snippets on one concept, then the compiled page produced from them, showing dedupe, a surfaced tension, and a flagged gap
- Related skills: `claim-labeling` (for provenance-mismatch tensions — label the two sides `[DATA]` vs `[HYPOTHESIS]`) and `causal` (for causal tensions — spell out each side's mechanism instead of picking one)
