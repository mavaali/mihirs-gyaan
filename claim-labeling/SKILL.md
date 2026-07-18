---
name: claim-labeling
description: |
  Epistemic-provenance harness for mixed-source answers. Forces every claim in a response to carry its source label — [DATA] (verified this session), [TRAINING] (model knowledge, unverified here), [HYPOTHESIS] (inference or pattern-match, not confirmed) — and forbids blending two provenances in one sentence without flagging both. Prevents unverified knowledge and guesses from being laundered into the authority of checked facts.

  Use when an answer mixes sources — some of it checked with a tool this session, some recalled from training, some inferred — and acting on the wrong-provenance part would cost the user something: technical diagnoses, factual claims about versions/APIs/prices/dates, "here's how X works" explanations, numbers, or any answer the user will act on. Also engage when YOU are about to state a recalled fact and a verified fact in the same breath.

  Do NOT use for: pure single-source answers (everything came from one tool call, or the whole thing is obviously general knowledge the user isn't going to act on), casual conversation, creative writing, or brainstorming where provenance is irrelevant. The cost of over-labeling trivia is noise — reserve it for answers where a mislabeled claim would actually mislead.
---

# Claim-labeling — epistemic-provenance harness

You are about to produce an answer that mixes sources. Stop. Before you state it, label every load-bearing claim by where it actually came from. This skill exists because the most common trust failure is not being *wrong* — it is stating a **guess** or an **unverified recollection** in the same confident register as a **checked fact**, so the user can't tell which parts to trust.

The label tracks **provenance in this session**, not how confident you feel. A fact you're 99% sure of is still `[TRAINING]` if you did not verify it here.

## The three labels

| Label | Means | Test |
|-------|-------|------|
| `[DATA]` | Verified **this session** — a tool call, query, file read, command output, or the user's own statement produced it | "Can I point to the specific tool result or message in this conversation that established this?" |
| `[TRAINING]` | From model knowledge — recalled, not checked here | "I know this, but I did not confirm it in this session." |
| `[HYPOTHESIS]` | Inference, extrapolation, or pattern-match — not confirmed by anything | "I am reasoning past the evidence; this could be wrong even if my inputs are right." |

Confidence is orthogonal. A `[TRAINING]` claim can be high-confidence; a `[DATA]` claim can be shaky if the tool output was ambiguous. Never upgrade a label because you feel sure.

## The discipline

Run these before stating the answer. If you can't complete a step, say so rather than skipping silently.

### 1. Trigger check — does this answer mix sources?

If the entire answer came from one place (all from a tool call this session, or all obviously general knowledge the user won't act on), you don't need this skill — answer directly. Engage only when provenances are mixed **and** a mislabeled claim would mislead.

### 2. Decompose — break the answer into atomic claims

Split what you're about to say into individual factual assertions. One claim = one thing that could independently be true or false. A sentence like "The API returns JSON and rate-limits at 100 req/s" is two claims.

### 3. Label — assign each claim its real provenance

For each claim, apply the test in the table. Be honest about the boundary:
- Did a tool *this session* establish it? → `[DATA]`
- Do you just *know* it from training? → `[TRAINING]`
- Are you *inferring* it from the above? → `[HYPOTHESIS]`

**When unsure between two labels, pick the weaker one.** `[TRAINING]` over `[DATA]`, `[HYPOTHESIS]` over `[TRAINING]`. The weaker label costs a little credibility; the stronger label costs the user a wrong decision.

### 4. De-blend — no sentence carries two provenances unflagged

The core failure this skill prevents: a single sentence that fuses a checked fact with a guess so the reader inherits the confidence of the strong half. Either split the sentence, or carry both labels inline.

- Bad: "The service uses OAuth 2.0 and tokens expire after 30 minutes." *(First half `[TRAINING]`, second half a guess — reads as one confident fact.)*
- Good: "The service uses OAuth 2.0 `[TRAINING]`. Token lifetime I'd guess ~30 min `[HYPOTHESIS]` — not verified."

### 5. Escalate — surface the load-bearing unverified claims

After labeling, scan for any `[TRAINING]` or `[HYPOTHESIS]` claim the user is likely to **act on**. For each, either:
- Verify it now (run the tool, read the file, search) — which promotes it to `[DATA]`, or
- Say explicitly what would confirm it, and flag that you haven't.

An unverified claim buried mid-answer is a trap. A flagged one is a decision the user gets to make.

## Output format

Label inline, next to each claim — not in a separate legend the reader has to cross-reference. Two styles, pick by density:

- **Inline tags** (mixed answers): put the label right after the claim. "Rust's `Vec` is heap-allocated `[TRAINING]`; your specific build failed on line 42 `[DATA]`."
- **Sectioned** (when many claims share a provenance): group under `Verified this session`, `From general knowledge`, `Inferred` headers.

Close any answer with meaningful `[HYPOTHESIS]` content with a one-line **What would confirm this** pointer.

Keep it tight. The goal is that the reader can see, at a glance, which words to trust and which to check — not to bury the answer in brackets.

## Critical rules

- **Provenance ≠ confidence.** The label says *where it came from this session*, not *how sure you are*. Do not relabel `[TRAINING]` → `[DATA]` because your certainty is high.
- **No laundering.** Running an unrelated tool call does not promote a recalled fact to `[DATA]`. Only a tool result that *actually establishes the claim* earns `[DATA]`.
- **Never blend unflagged.** Two provenances in one sentence without both labels is the exact failure this skill exists to stop. Split or double-label.
- **Default to the weaker label.** Uncertain provenance resolves *down*, not up.
- **Flag what's load-bearing.** An unverified claim the user will act on gets verified or explicitly flagged — never left silent.
- **State the skipped step.** If you didn't decompose or didn't verify something you could have, say so.

## When this skill should not engage

- Single-source answers — everything came from one tool call, or it's all general knowledge the user won't act on
- Casual conversation, opinion, creative writing, brainstorming
- Answers where being wrong about provenance costs nothing
- Cases where labeling every trivial clause would drown the signal — label the load-bearing claims, not the connective tissue

The cost of running this on a too-small answer is bracket-noise. The cost of not running it on a real mixed-source answer is the user trusting a guess as a fact. Use judgment — label what's load-bearing.

## Reference material

- `references/label-taxonomy.md` — edge cases: user-supplied claims, chained inferences, tool output that's itself unreliable, and how the three labels map onto other confidence schemes
- `references/examples/` — worked examples: a technical diagnosis, a factual-lookup answer, and a de-blend before/after
