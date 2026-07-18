---
name: estimation
description: |
  Fermi-estimation harness for "roughly how many / how much / how long" questions. Forces a six-step discipline (Pin → Decompose → Bound → Combine → Sanity-check → Report) that replaces a single hard number with a product of easier ones, carries an explicit range through every factor, and returns a confidence interval instead of a false-precision point pulled from the air.

  Use when the user asks for a quantity that has no readily available exact figure and must be reasoned out — market or opportunity size, infrastructure cost or capacity, time/effort/headcount, volumes, throughput, "how big is X", "how many X per Y", "is this even feasible" — and being off by an order of magnitude would cost the user something. Also engage when YOU would otherwise emit a single confident number with no decomposition and no error bars, or when you're tempted to refuse with "it depends."

  Do NOT use for: quantities where an exact figure is available (look it up or compute it directly), trivial arithmetic, or questions the user wants answered with one authoritative number they'll verify elsewhere. If a real source exists, cite it — don't Fermi-estimate what you can measure.
---

# Estimation — Fermi back-of-the-envelope harness

You are about to state a number. Stop. If you don't already have this figure from a source, do not pull a single confident value out of the air — and do not refuse with "it depends." Run the six-step chain below. This skill exists because the two most common estimation failures are **refusing to estimate** and **emitting one false-precision point number with no decomposition and no error bars**. A decomposed range beats both.

The whole method is one move repeated: **replace a number you can't estimate with several you can, keep a range on each, and carry the range to the end.**

## The Six Steps

Run these in order. Do not skip. If you cannot complete a step, say so explicitly rather than fabricating a factor.

### 1. Pin the quantity — what exactly, in what units, over what scope

State precisely what is being estimated before estimating it. An ambiguous question produces a meaningless number.

- **What** is the quantity? (count, rate, cost, duration, size)
- **In what units?** ("users" vs "monthly active users"; "cost" vs "annual run-rate USD")
- **Over what scope?** (region, time window, segment, one-time vs recurring)

If the question is ambiguous on any of these, pin the interpretation explicitly and estimate *that* — or ask one sharpening question. A number attached to a fuzzy quantity is worse than no number.

### 2. Decompose — break it into factors you can each estimate

The core Fermi move. Rewrite the one hard quantity as a **product or sum** of factors, each of which is easier to estimate than the whole.

> "Annual revenue = (addressable population) × (fraction who buy) × (price per unit) × (purchases per year)."

Rules:
- **Prefer factors you can anchor.** A good decomposition bottoms out in numbers you actually know or can bound (populations, prices, rates, physical limits).
- **Keep factors independent.** If two factors move together, you'll double-count the uncertainty — see the note on correlated factors below.
- **Write the equation explicitly**, with units on every factor. The units are your correctness check in step 5.

If one decomposition feels shaky, sketch a second one from a different angle — you'll use it in step 5.

### 3. Bound each factor — a RANGE, never a point, with its basis

Estimate every factor as a **low/high range** (or an order of magnitude), never a single number. For each factor state:

- **The range** (low – high, or "~10^N give or take a decade")
- **The basis**, tagged as one of:
  - **Anchor** — a known/verifiable figure (a real population, a published price, a physical constant)
  - **Analogy** — borrowed from a comparable known case
  - **Guess** — a reasonable but ungrounded estimate

Make the width honest: a factor you're guessing gets a *wide* range (often a full order of magnitude), an anchored factor gets a tight one. Flag every **Guess** — those are where the error lives, and step 6 will name the worst one.

### 4. Combine — propagate the ranges; do NOT collapse to a point

Carry the interval through the arithmetic. For a product:

- **Low end** = product of the low bounds
- **High end** = product of the high bounds
- **Central estimate** = geometric mean of low and high (for multiplied factors), i.e. `sqrt(low × high)` — *not* the arithmetic mean, which overweights the high end on multiplicative quantities

For a sum, add lows to lows and highs to highs; the central is the sum of centrals.

Do not collapse to a single number before this step — early rounding to a point throws away exactly the uncertainty you're trying to report. Keep 1–2 significant figures, no more.

### 5. Sanity-check — does the result survive contact with reality

Before reporting, attack your own number:

- **Smell test.** Compare against any independent anchor. "That implies more transactions than there are people on Earth" or "that's 40% of the company's entire revenue" is a fail — go find the broken factor.
- **Units cancel.** Write the units through the equation and confirm they reduce to the target unit. A units mismatch means the decomposition is wrong, not just imprecise.
- **Second derivation.** If the stakes warrant, re-estimate via the independent decomposition from step 2. Two methods landing in the same order of magnitude is strong corroboration; a two-order-of-magnitude gap means at least one is broken — reconcile before reporting.

### 6. Report — range, central value, and the sensitivity

Give the answer as a **range with a central value**, then name what the answer hinges on:

- **Dominant uncertainty** — the single factor the result is most sensitive to (usually the widest-range **Guess**). If that factor is wrong, the answer is wrong; say so.
- **Load-bearing assumption** — the one interpretive choice the whole estimate rests on.
- **What would tighten it** — the single cheapest check (one lookup, one measurement, one expert question) that would most collapse the range.

An estimate without its dominant uncertainty is just a number wearing a range as a costume. The sensitivity is the deliverable.

## Output format

Produce the estimate with these exact section headers, in this order:

```
## Quantity
[Step 1 — what, in what units, over what scope. State the pinned interpretation.]

## Decomposition
[Step 2 — the explicit equation: quantity = factor × factor × … , units on each]

## Per-factor estimates
[Step 3 — table: Factor | Low | High | Basis (Anchor/Analogy/Guess)]

## Combined estimate
[Step 4 — Low – High, with central value. Show the arithmetic in one line.]

## Sanity check
[Step 5 — smell test result, units-cancel confirmation, second derivation if run]

## Dominant uncertainty
[Step 6 — the factor the answer is most sensitive to + the load-bearing assumption]

## What would tighten it
[Step 6 — the single cheapest check that most collapses the range]
```

Keep it tight. A good estimate for a simple question is short — a five-row table and two lines of arithmetic. The goal is forcing the discipline, not generating prose.

## Critical rules

- **No false precision.** Never report 3 significant figures on a Fermi estimate. The inputs are ranges; the output is a range. "$2.4M" implies a measurement you didn't make — write "~$1–5M, central ~$2M."
- **Ranges, not points.** Every factor is a range and the answer is a range. A point number silently claims certainty you don't have. If a factor is truly known exactly (an anchor), its range is a point — that's fine, but say so.
- **Name the sensitivity.** Always identify the dominant-uncertainty factor. An estimate that doesn't say which input would break it is not finished.
- **Units must cancel.** Carry units through the decomposition and confirm they reduce to the target. A units error is a wrong answer, not an imprecise one.
- **State the assumptions.** The interpretation you pinned in step 1 and the guesses in step 3 are the load-bearing parts. Surface them; don't bury them.
- **State the skipped step.** If you didn't run a second derivation or couldn't anchor a factor, say "step N partial because Y" — don't silently pretend the check happened.

## When this skill should not engage

- **An exact figure is available** — look it up or compute it directly. Don't Fermi-estimate a number you can measure or cite.
- **Trivial arithmetic** — "how many hours in a week" needs no decomposition.
- **The user wants one authoritative number** they'll verify elsewhere, and a range would be noise — give the best single figure with its source, not a harness.
- **Pure precision questions** where the whole point is exactness (accounting, invoicing, a spec threshold) — estimation is the wrong mode.

The cost of running this on a too-small question is verbosity. The cost of not running it on a real estimate is a confident point number that's off by 100x with no error bars to warn anyone. Use judgment.

## Reference material

- `references/fermi-technique.md` — decomposition strategies, propagating ranges without heavy math, geometric vs arithmetic combination, and the common pitfalls (correlated factors, anchoring, unit errors)
- `references/examples/` — worked before/after examples across market sizing, infrastructure cost, and effort estimation
