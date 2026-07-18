# Label taxonomy — edge cases and boundaries

The three labels — `[DATA]`, `[TRAINING]`, `[HYPOTHESIS]` — cover the common case cleanly. The hard part is the boundaries. This file resolves the recurring ambiguities.

## The core principle

Every label answers one question: **"What, in this session, would I point to if challenged on this claim?"**

- A tool result or message in *this conversation* → `[DATA]`
- Nothing in this session; I just know it → `[TRAINING]`
- Nothing establishes it; I derived it → `[HYPOTHESIS]`

Provenance, not confidence. Certainty never moves a label upward.

## Edge cases

### User-supplied claims

When the user asserts a fact ("we're on Postgres 14"), that's `[DATA]` — it was established in this session, by the user. But it's *user-asserted* data, not verified-by-you data. If the distinction matters (they might be wrong about their own stack), note it: `[DATA — per user]`. Don't silently elevate a user's guess into ground truth you then build a diagnosis on.

### Chained inferences

If claim B is inferred from claim A, B is at best as strong as A, and the inference itself adds a `[HYPOTHESIS]` link.

- A = `[DATA]`, inference sound → B is `[HYPOTHESIS]` (the data is real; the leap is yours).
- A = `[TRAINING]`, inference sound → B is `[HYPOTHESIS]`, and note the input was unverified too.

A chain is only as trustworthy as its weakest link *plus* the reliability of each hop. Never label a conclusion `[DATA]` because its inputs were `[DATA]` — the inference is the new, unverified thing.

### Tool output that is itself unreliable

`[DATA]` means "a tool established it this session" — not "it is true." A flaky command, a stale cache, an ambiguous grep, a web page that could be wrong: the claim is still `[DATA]` by provenance, but flag the reliability separately. "`foo` is at v2.1 `[DATA]` — though that's from a possibly-stale lockfile." Don't demote it to `[TRAINING]`; that hides where it came from. Annotate the reliability instead.

### Absence of evidence

"I searched and found no usages" is `[DATA]` (you ran the search) — but "therefore it's unused" is `[HYPOTHESIS]` (the search may not cover all call sites — reflection, dynamic dispatch, other repos). Separate the observation from the conclusion.

### Recalled facts that happen to be verifiable

If a claim is `[TRAINING]` but you *could* cheaply verify it and it's load-bearing — verify it. Don't ship a `[TRAINING]` label as an excuse for not checking something a single tool call would resolve. The label is a description of what you did, not permission to stay lazy.

### Common knowledge

Genuinely universal facts ("HTTP 404 means not found") don't need labels — labeling them is noise. The `[TRAINING]` label earns its place only when the recalled fact is *specific enough to be wrong* and *load-bearing*: version numbers, API signatures, pricing, dates, behavior details, defaults.

## Mapping onto other schemes

If a host or user already uses a confidence vocabulary, keep provenance and confidence as two separate axes:

| | High confidence | Low confidence |
|---|---|---|
| **Verified this session** | `[DATA]`, solid | `[DATA]`, but flag the flaky source |
| **From training** | `[TRAINING]`, likely right | `[TRAINING]`, and say you're unsure |
| **Inferred** | `[HYPOTHESIS]`, strong reasoning | `[HYPOTHESIS]`, speculative |

The value of keeping them separate: it exposes the dangerous quadrant — **high confidence, unverified** — which is exactly where confident-but-wrong answers live. A claim that feels certain but was never checked this session is the one most worth flagging, not least.

## The one-line reduction

If you remember nothing else: **the label is a receipt for where the claim came from, and you default to the weaker receipt when unsure.**
