# Fermi technique — decomposition, ranges, and pitfalls

The whole method reduces to one idea: **a hard number is a product of easier numbers, and uncertainty is a range you carry to the end.** This file expands the moves that matter and the traps that break them.

## Why decomposition works

A single unknown estimated directly inherits all your ignorance at once. Break it into independent factors and something surprising happens: the errors partly cancel. If you overshoot one factor and undershoot another, the product lands closer than either guess alone. This is why a five-factor decomposition of guesses often beats a single "expert" point estimate — the structure launders individual errors into a tighter aggregate.

The catch is *independent*. Errors only cancel when factors don't move together. Correlated factors compound errors instead of cancelling them (see pitfalls).

## Decomposition strategies

Pick the framing that bottoms out in numbers you can actually anchor.

- **Population × penetration × rate × price** — the canonical market/volume shape. "How many people could × what fraction would × how often × at what price."
- **Top-down vs bottom-up.** Top-down starts from a big known total and slices it ("of the country's population, the fraction that…"). Bottom-up starts from a single unit and scales it up ("one store does X/day, there are N stores"). Running *both* and comparing is the strongest single sanity check you have.
- **Capacity × utilization × time** — the infrastructure/throughput shape. "Machines × requests each can serve × seconds of load."
- **Work = scope × effort-per-unit ÷ parallelism** — the time/effort shape. Estimate the count of things and the per-thing cost separately; they have different error sources.
- **Physical/logical bounds.** Sometimes the fastest move is bracketing: what's the largest this could conceivably be, the smallest? A range that spans "can't exceed the total market" to "at least one paying customer" is crude but real, and it kills absurd answers.

If a factor is itself hard to estimate, decompose *it* — recursion is allowed and often the point. Stop when every leaf is an anchor, an analogy, or a bounded guess.

## Propagating ranges without heavy math

You do not need formal error propagation. Two rules cover almost everything:

1. **Products:** low = product of lows, high = product of highs. This overstates the true width (it assumes every factor is simultaneously at its extreme, which is unlikely), but overstating uncertainty is the safe direction for a back-of-envelope.
2. **Sums:** low = sum of lows, high = sum of highs. For sums, one large term dominates — don't sweat precision on terms 10x smaller than the biggest.

**Central value — use the geometric mean for products.** For a multiplied quantity, the central estimate is `sqrt(low × high)`, not `(low + high) / 2`. Reason: multiplicative uncertainty is symmetric in *ratio*, not in *absolute size*. If a factor is "somewhere between 100 and 10,000," the honest midpoint is 1,000 (one order up from low, one down from high) — the arithmetic mean of 5,050 is badly skewed toward the high end. Think in orders of magnitude and the geometric mean falls out naturally: average the exponents.

For a **sum**, the arithmetic mean is correct — add the central values of each term.

**Rule of thumb on width:** an anchored factor might carry ±20%. An analogy, a factor of ~2–3. A pure guess, a full order of magnitude (×/÷ 3 to ×/÷ 10). Let the widths be honest — a suspiciously tight final range usually means you under-widened a guess.

## Geometric vs arithmetic combination — when to use which

| Situation | Combine with | Why |
|-----------|--------------|-----|
| Factors **multiplied** together | Geometric mean for the central; multiply lows/highs for the range | Uncertainty is multiplicative; symmetric in ratio |
| Terms **added** together | Arithmetic mean; add lows/highs | Uncertainty is additive; symmetric in magnitude |
| Averaging **several independent estimates** of the same quantity | Geometric mean if they span orders of magnitude; arithmetic if they're close | Geometric resists a single wild outlier dragging the average |
| A quantity that could be **zero or negative** | Arithmetic only | Geometric mean is undefined/misleading across zero |

Default instinct: if the quantity was built by *multiplying*, reason in orders of magnitude and combine geometrically. If by *adding*, combine arithmetically.

## Common pitfalls

### Correlated factors (double-counting uncertainty)

The most damaging error. If two factors are secretly driven by the same underlying thing, treating them as independent either double-counts or cancels a real effect. Example: estimating cloud cost as "number of users × cost per user × growth multiplier" when "cost per user" already bakes in growth-driven inefficiency — you've counted growth twice. Fix: choose factors that are causally independent, or collapse the correlated pair into one factor with one range.

### Anchoring

The first number you write down contaminates every subsequent guess — they drift toward it. Two defenses: (1) estimate the range *endpoints first* ("could it be as low as X? as high as Y?") before committing to a central value, which forces width before it forces a point; (2) do the bottom-up and top-down derivations *separately* before comparing, so neither anchors the other.

### Unit errors

The silent killer. A factor in "per month" multiplied into a "per year" total, MB confused with GB, per-user vs per-account. Always write units on every factor and cancel them symbolically through the equation. If the units don't reduce to the target unit, the answer is wrong by whatever conversion you dropped — often a clean factor of 12, 1000, or 3600. Units cancelling correctly is necessary, not sufficient, but it catches the majority of order-of-magnitude blunders.

### False precision on output

Carrying 4 digits because the calculator produced them. The inputs were ranges spanning orders of magnitude; the output cannot be more precise than the inputs. Round to 1–2 significant figures and report the range. "$2,437,182/year" from guessed factors is a lie about how much you know.

### Collapsing to a point too early

Rounding each factor to a single value in step 3, then reporting one number, discards the entire uncertainty budget. Keep the range alive through the arithmetic; only present a central value *alongside* its interval, never instead of it.

### Refusing to estimate

"It depends" is a non-answer when the user needs a magnitude to make a decision. Every "it depends" can be turned into "it depends on X, Y, Z — here's the range across plausible values of each." Pin an interpretation, bound the factors, and report the range. A bounded estimate with stated assumptions is always more useful than a refusal.

## The one-line reduction

If you remember nothing else: **decompose into independent, unit-labeled factors; put an honest range on each; multiply lows for the low and highs for the high; take the geometric mean for the center; and name the one factor that would break the answer.**
