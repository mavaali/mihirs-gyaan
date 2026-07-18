# Example: de-blending a single sentence

The tightest, most common failure this skill catches: one sentence that fuses a verified fact with a guess, so the reader inherits the confidence of the strong half across the whole thing. This is step 4 of the discipline in isolation.

## The pattern

A blended sentence has this shape: `[verified clause] and [unverified clause]` — joined by "and," a comma, or a semicolon, with a single confident tone carrying both.

The reader can't see the seam. They trust the whole sentence at the level of its strongest clause.

## Worked cases

### Case 1 — config diagnosis

- **Blended:** "Your config sets `retries: 3` and each retry backs off exponentially, so a failing call takes about 7 seconds."
- **Seam:** `retries: 3` you read from the file `[DATA]`. Exponential backoff and the 7-second total you're *assuming from the library's usual behavior* `[TRAINING]`/`[HYPOTHESIS]`.
- **De-blended:** "Your config sets `retries: 3` `[DATA]`. If this library backs off exponentially — which I'm assuming, not verifying `[TRAINING]` — a failing call would take roughly 7 seconds `[HYPOTHESIS]`. Check the backoff setting to confirm."

### Case 2 — API description

- **Blended:** "The endpoint returns paginated JSON with a `next_cursor` field for the following page."
- **Seam:** "returns JSON" you saw in a response this session `[DATA]`. "paginated ... `next_cursor`" you did *not* see — you're pattern-matching from typical API design `[HYPOTHESIS]`.
- **De-blended:** "The response I got back was JSON `[DATA]`. I'd expect cursor-based pagination given the shape `[HYPOTHESIS]`, but I haven't seen a `next_cursor` field — don't build paging on that until we confirm it."

### Case 3 — historical/factual

- **Blended:** "The library was rewritten in Rust in 2021, which is why your benchmark shows the speedup."
- **Seam:** the benchmark speedup is `[DATA]` (you ran it). The "rewritten in Rust in 2021" is `[TRAINING]`. The *causal link* between them is `[HYPOTHESIS]` — a third failure hiding in the "which is why."
- **De-blended:** "Your benchmark shows the speedup `[DATA]`. I recall the library moved to Rust around 2021 `[TRAINING]`, but attributing *your* speedup to that specifically is a guess `[HYPOTHESIS]` — the gain could be your config, caching, or warm-up."

## The rule of thumb

If a sentence contains both something you *checked this session* and something you *didn't*, it must either split into two sentences or carry both labels inline. The "and" that joins a fact to a guess is the single most common place confident-but-wrong answers are born.
