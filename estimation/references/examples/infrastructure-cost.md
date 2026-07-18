# Example: "What will it cost to store and serve our app's images for a year?"

A worked example on infrastructure cost/capacity — where a units error or a collapsed-to-point estimate quietly hides a 10x mistake.

## Setup

An engineer asks: "We're launching an app where users upload photos. Roughly what's the annual cloud bill for storing and serving those images?" They need a magnitude to decide whether this is a rounding error or a real cost line.

## Before (point-number-from-the-air — weak)

> "Cloud storage is cheap — figure about $500 a month, so $6,000 a year."

A single number with no decomposition. It silently assumes a user count, an upload rate, a file size, and a serving multiplier — none stated, any of which could be off by 10x. And it conflates *storage* cost with *egress* (serving) cost, which are priced completely differently and often dominated by egress. Untestable.

### Quantity
Total annual cloud cost (USD/year) for image storage **plus** bandwidth to serve them, at end of year one. Pinned: recurring run-rate at the end of the first year, storage + egress only (ignore compute/CDN tiering as second-order for this pass).

### Decomposition

Two cost lines, summed — they have different price units, so keep them separate:

```
Storage cost/yr = (users) × (photos/user/year) × (MB/photo) × (storage $/GB/month) × 12
Egress cost/yr  = (users) × (photos/user/year) × (MB/photo) × (views/photo/year) × (egress $/GB)
Total = Storage cost/yr + Egress cost/yr
```

Units check (storage): users × (photos) × (MB/photo) → MB; ÷1000 → GB; × ($/GB/month) × (12 months) → USD/year. Cancels. (Egress): GB × ($/GB) → USD, per year. Cancels.

### Per-factor estimates

| Factor | Low | High | Basis |
|--------|-----|------|-------|
| Users (end of year 1) | 10,000 | 100,000 | Guess (pre-launch, wide) |
| Photos/user/year | 50 | 500 | Guess (usage pattern unknown) |
| MB/photo (after compression) | 1 MB | 4 MB | Analogy (typical mobile photo) |
| Storage price ($/GB/month) | $0.02 | $0.03 | Anchor (published cloud pricing) |
| Views/photo/year | 5 | 50 | Guess (how social is the app?) |
| Egress price ($/GB) | $0.05 | $0.10 | Anchor (published cloud pricing) |

### Combined estimate

Total stored data: 10K–100K users × 50–500 photos × 1–4 MB = **0.5 TB – 200 TB** (that 400x span is a warning — see dominant uncertainty).

- **Storage/yr:** low = 500 GB × $0.02 × 12 = **$120**; high = 200,000 GB × $0.03 × 12 = **$72,000**
- **Egress/yr:** low = 500 GB × 5 views × $0.05 = **$125**; high = 200,000 GB × 50 views × $0.10 = **$1,000,000**
- **Total:** low ≈ **$245/yr**, high ≈ **$1.07M/yr**, central = geometric mean ≈ sqrt(245 × 1,070,000) ≈ **$16K/yr**

### Sanity check

- **Smell test:** central ~$16K/year is a real cost line but not scary — consistent with "a mid-scale photo app." The $1M high end is dominated entirely by egress at max users and max virality; that's a "we went viral and served petabytes" scenario, credible only if the app blows up.
- **Units cancel:** confirmed for both lines above — the ÷1000 MB→GB step is exactly the kind of conversion that, if dropped, would have inflated the answer 1000x.
- **Egress vs storage:** at the high end egress is ~14x storage. This confirms the "before" answer's core error — it costed storage and ignored serving, which is where the money actually is for a photo app.

### Dominant uncertainty
**Egress** — specifically `users × views/photo/year`, both guesses, compounding to dominate the total. The answer is far more sensitive to how *viral* the app is (views) than to how much data is *stored*. Load-bearing assumption: that serving is uncached direct egress; a CDN with caching could cut the egress term substantially and is the biggest lever on the bill.

### What would tighten it
The single cheapest check: pin **users** and **views/photo** from the first month of real traffic, then multiply out. Those two guesses drive the entire spread; one month of production data replaces both with anchors and collapses the range from ~4000x to maybe 3x. Until then, budget for the ~$16K central but architect assuming egress — not storage — is the cost that scales.

## Why this matters

The "$6,000/year" answer would have set a budget that ignored the one cost that actually scales with success — bandwidth. The decomposition reveals that storage is a rounding error and egress is the whole game, redirecting the real engineering decision (add a CDN, cache aggressively) that the point number never surfaced.
