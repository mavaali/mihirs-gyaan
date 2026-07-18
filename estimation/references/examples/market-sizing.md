# Example: "How big is the market for a paid meal-prep app in one country?"

A worked example on market/opportunity sizing — the domain most prone to a confident point number pulled from thin air.

## Setup

A founder asks: "What's the annual revenue opportunity for a subscription meal-planning app in a mid-sized developed country?" They want a number to put in a pitch deck.

## Before (point-number-from-the-air — weak)

> "The meal-planning app market is about $200 million a year in a country that size."

One number, three significant figures, no decomposition, no source, no error bars. It could be off by 10x in either direction and nobody — including the person who said it — can tell where it came from or which assumption would move it. Untestable and unfixable.

## After (six-step harness)

### Quantity
Annual subscription revenue (USD/year), addressable by *this* app, in one mid-sized developed country (~20M adults), at steady state — not a one-time total, not global. Pinned interpretation: realistic *serviceable obtainable* revenue at a few years of maturity, not the theoretical total-addressable ceiling.

### Decomposition

```
Annual revenue = (adult population)
               × (fraction who cook regularly and would pay for planning)
               × (realistic share this app captures)
               × (annual subscription price)
```

Units: people × (dimensionless) × (dimensionless) × (USD/person/year) → USD/year. Cancels to target.

### Per-factor estimates

| Factor | Low | High | Basis |
|--------|-----|------|-------|
| Adult population | 18M | 22M | Anchor (published demographics) |
| Fraction who'd pay for meal planning | 2% | 8% | Guess (analogy to other paid-productivity-app penetration) |
| Realistic capture share of that segment | 1% | 10% | Guess (competitive, many free alternatives) |
| Annual subscription price (USD) | $40 | $100 | Analogy (comparable consumer app pricing) |

### Combined estimate

- Low = 18M × 0.02 × 0.01 × $40 = **$144K/year**
- High = 22M × 0.08 × 0.10 × $100 = **$17.6M/year**
- Central = geometric mean of $144K and $17.6M = sqrt(144,000 × 17,600,000) ≈ **$1.6M/year**

Range spans two orders of magnitude — honest, because two factors are pure guesses.

### Sanity check

- **Smell test:** central ~$1.6M/year at a ~$70 blended price implies ~23,000 paying subscribers — roughly 0.1% of adults. Plausible for a niche paid app with free competition. The $17.6M high end implies ~250,000 subscribers (>1% of all adults paying for one meal app) — aggressive but not physically impossible.
- **Units cancel:** confirmed above.
- **Second derivation (bottom-up):** if a realistic early-mature app has 10,000–50,000 paying subscribers at $40–100, that's $400K–$5M/year — overlapping the central estimate and well inside the range. Two methods agree on order of magnitude (~$1M), corroborating.

### Dominant uncertainty
**Capture share (1–10%)** is the factor the answer is most sensitive to — a 10x range on its own, and it's a pure guess. The load-bearing assumption is that a paid app can hold any share against free meal-planning alternatives; if free substitutes dominate, capture collapses toward the low end and the whole opportunity is sub-$1M.

### What would tighten it
One cheap check collapses most of the range: pull the actual paying-subscriber count and price of *one* comparable app in a similar market (many publish rough figures). That pins both capture-share and price simultaneously — turning two guesses into anchors and shrinking the interval from 100x to maybe 3x.

## Why this matters

The "$200M" point number would have gone into the deck, been challenged by the first numerate investor, and cratered the founder's credibility — with no way to defend it. The decomposition delivers a defensible "~$1–2M realistic, up to ~$15M if capture beats free alternatives, and here's the one comp that would settle it." That's a fundable answer *and* a research plan.
