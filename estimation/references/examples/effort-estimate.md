# Example: "How long will it take to migrate our codebase to the new framework?"

A worked example on time/effort estimation — the domain where "it depends" and a single confident deadline both go wrong, usually optimistically.

## Setup

A tech lead asks: "Roughly how long to migrate our app from the old framework to the new one? I need to tell the team whether this is a two-week thing or a two-quarter thing."

## Before (point-number-from-the-air — weak)

> "That's about a month of work."

One number, no decomposition, and — like most effort estimates — anchored on the happy path with no accounting for the long tail of hard cases, review, and testing. "A month" is almost always the estimate for the *median* file done by the *fastest* path, silently generalized to the whole job. It's usually the low end masquerading as the answer.

### Quantity
Total engineering effort (person-weeks) to fully migrate the codebase — code converted, tests passing, reviewed, and shipped — not just the first pass. Pinned: person-weeks of effort (not calendar time, which depends on team size and parallelism), through "done and merged," including test/review overhead.

### Decomposition

```
Total effort = (number of modules to migrate)
             × (average effort per module)
             × (review + testing + rework multiplier)
```

Better: split modules by difficulty, since a flat average hides the long tail.

```
Total = [ (easy modules × effort_easy) + (hard modules × effort_hard) ]
      × (review/test/rework multiplier)
```

Units: modules × (person-days/module) → person-days; × (multiplier) → person-days; ÷5 → person-weeks. Cancels.

### Per-factor estimates

| Factor | Low | High | Basis |
|--------|-----|------|-------|
| Total modules | 80 | 120 | Anchor (count from the repo) |
| Fraction that are "hard" (custom, entangled) | 15% | 30% | Guess (based on skim of the code) |
| Effort per easy module (person-days) | 0.25 | 1 | Analogy (a couple already migrated) |
| Effort per hard module (person-days) | 2 | 8 | Guess (unknown entanglement) |
| Review + test + rework multiplier | 1.4x | 2.0x | Analogy (typical overhead on past migrations) |

### Combined estimate

Take ~100 modules central. Hard fraction 15–30% → 15–30 hard, 70–85 easy.

- **Low:** (85 easy × 0.25) + (15 hard × 2) = 21 + 30 = 51 person-days, × 1.4 = **~71 person-days ≈ 14 person-weeks**
- **High:** (70 easy × 1) + (30 hard × 8) = 70 + 240 = 310 person-days, × 2.0 = **~620 person-days ≈ 124 person-weeks**
- **Central:** geometric mean of 71 and 620 ≈ sqrt(71 × 620) ≈ 210 person-days ≈ **~42 person-weeks**

So: **~14 to ~124 person-weeks, central ~40 person-weeks.** With a 4-person team that's roughly **3 months central, 1–8 months range** — decisively *not* "about a month," and decisively "two-quarter thing" territory, not "two-week."

### Sanity check

- **Smell test:** central ~40 person-weeks on ~100 modules is ~2 person-days/module all-in. For a framework migration with review and testing, that passes — it's neither suspiciously heroic nor absurdly padded.
- **Units cancel:** modules → person-days → person-weeks, confirmed.
- **Second derivation (top-down):** teams report framework migrations landing at 1–4 person-days per module fully-done. 100 modules × that = 100–400 person-days = 20–80 person-weeks. Overlaps the central ~40 — corroborates, and confirms the "before" one-month (~16 person-week, single-person-implied) answer sits at the *optimistic edge* of even the low estimate.

### Dominant uncertainty
**Effort per hard module (2–8 days) combined with the hard fraction** — the hard modules contribute the bulk of the effort and both their count and per-unit cost are guesses. The answer is far more sensitive to how bad the *worst* modules are than to how many easy ones there are. Load-bearing assumption: that "hard" modules top out around 8 days each; a few genuinely load-bearing, deeply-entangled modules could blow past that and dominate the whole timeline.

### What would tighten it
The single cheapest check: **actually migrate the 3 hardest-looking modules first** (a spike). That converts the two worst guesses — hard-module effort and the review/rework multiplier — into anchors, and surfaces any nightmare module before it ambushes the schedule. One week of spike collapses the range from ~9x to maybe 2x and de-risks the estimate far more than any amount of further planning.

## Why this matters

The "about a month" answer would have set an expectation the team missed by 3–8x, burning credibility and forcing a mid-project reset. The decomposition reframes the whole question from "how long" to "how bad are the hard modules" — which is both the real risk and a thing you can cheaply go measure before committing to a date.
