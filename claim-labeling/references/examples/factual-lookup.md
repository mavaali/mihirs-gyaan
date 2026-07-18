# Example: a factual answer where the user will act on the numbers

When an answer is all recalled facts — versions, prices, limits, dates — the risk isn't blending provenances; it's that *recalled specifics go stale* and the user treats them as current. Labeling exposes exactly which numbers need a fresh check before anyone acts.

## Setup

User: "What are the rate limits and pricing for the Acme API? I'm sizing a project."

You have no tool access to Acme's current docs in this session. Everything you'd say is from training.

## Before (unlabeled — stale specifics presented as current)

> The Acme API rate-limits at 100 requests/second on the standard tier and 1,000/s on enterprise. Pricing is $0.002 per request, with the first 1M requests free each month. Enterprise starts at $2,000/month.

Problem: the user is *sizing a project* on these numbers. Every one is a specific, recalled figure that could have changed since training — but nothing signals that. They'll build a budget on it.

## After (labeled)

> Everything below is `[TRAINING]` — recalled, **not checked against Acme's current docs this session**. Treat the specific numbers as "roughly, as of my training," not as quotes to budget against:
>
> - Standard tier rate-limited around 100 req/s, enterprise around 1,000/s `[TRAINING]`
> - Roughly $0.002/request, with a free monthly tier in the ~1M-request range `[TRAINING]`
> - Enterprise entry point around $2,000/month `[TRAINING]`
>
> **What would confirm this:** these are exactly the figures vendors revise quietly. Before you size anything, pull Acme's current pricing and rate-limit pages — or point me at web access and I'll fetch the live numbers and re-label them `[DATA]`. My structure (tiers exist, per-request pricing, a free allotment) is more trustworthy than any specific figure `[HYPOTHESIS]`.

## Why the labels matter here

There's no blending to fix — it's all one provenance. The value is the *blanket flag*: it converts "here are the numbers" into "here is a recalled shape, verify the figures." The user now knows not to commit a budget to a training-frozen price, and knows precisely what single action (fetch current docs) upgrades the whole answer. Separating the reliable part (tier *structure*) from the unreliable part (specific *values*) is the labeling move that a plain answer skips.
