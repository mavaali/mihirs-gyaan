# Example: "Do we hire a generalist or a specialist for this role?"

A worked example on a non-technical decision — a hiring / scope call. Same discipline as the technical one; different domain. Shown first as a bare conclusion, then as the full harness.

## Setup

A small team has budget for one hire. The presenting question is "generalist or specialist?" They interview both profiles, debate, and pick. Someone writes it down.

## Before (bare conclusion — the common failure)

> **Decision:** Hiring the specialist (deep data-infra background).
>
> Stronger on the hard part of the roadmap, team was impressed, let's move.

What's missing:
- **Wrong frame.** "Generalist vs specialist" was the surface question. The real decision — *are we betting the next year on the data-infra workstream being the bottleneck?* — is never stated.
- **No road not taken.** The generalist was a serious contender; nothing records why they lost or what we give up by not having that flexibility.
- **No assumptions.** The whole case rests on beliefs about where the roadmap goes — none written down, so none checkable if the roadmap shifts.
- **No reversibility read.** A hire is close to a one-way door. Nothing in the record treats it with the rigor a one-way door deserves.
- **No revisit trigger.** When would we know this bet was wrong? A specialist in a role that no longer needs the specialty is a slow, quiet failure with no alarm — exactly the case that needs a scheduled trigger.

## After (full harness)

```
## Decision
Hire the specialist (deep data-infra) for the single open role. The real decision:
bet that the data-infra workstream is the team's binding constraint for the next
~12 months, over staying flexible. Binds team composition and, indirectly, which
roadmap items we can staff.

## Date
2026-07-18

## Options considered
- Specialist (deep data-infra) — chosen
- Generalist (broad, ships across the stack) — rejected: more adaptable if the
  roadmap shifts, but weaker on the data-infra work we believe is the near-term
  bottleneck; we're trading option-value for depth where we think it counts
- Hold the req / hire neither yet — rejected: the infra work is already slipping;
  waiting a quarter costs more than a possibly-imperfect hire

## Assumptions
- Data-infra is the binding constraint for the next ~12 months (not, say, frontend
  velocity or go-to-market)
- The roadmap that makes infra central holds — no pivot that reprioritizes it away
- A specialist can integrate with a small generalist team without friction that
  eats the depth advantage

## Reversibility
One-way, effectively. Undoing a hire means a painful exit, lost ramp time, morale
cost, and re-running the search — months and real human cost. This is a door we
don't want to walk back through, which is why it gets the full harness.

## What it displaces
The generalist flexibility we'd have had if the roadmap shifts. Consumes the only
open headcount — no second bet this cycle. Foregoes broad-coverage capacity in
exchange for one deep spike.

## Revisit trigger
At the 4-month check-in: if the roadmap has pivoted such that data-infra is no
longer the top-two constraint, OR the specialist shows no traction on the core
infra work, reassess the role's scope and fit. (Time-based, because this failure
is slow and won't spike a metric — it just quietly stops being the right bet.)

## Confidence
Medium — the option set was genuine and the frame is honest about it being a bet
on the roadmap. Confidence is capped by the roadmap-holds assumption, which is the
least controllable input and the one the trigger watches.
```

## Why the after-version is worth it

A hire is close to a one-way door, and the before-version treats it like a two-way one — "let's move." The harness forces two things the naked conclusion skips:

- **The real frame.** Naming it as a *bet on the roadmap* (not a personality contest between two candidates) is what makes the assumptions and trigger findable. The decision was never really "generalist vs specialist" — it was "is infra the constraint?"
- **A trigger for a silent failure.** A mis-cast specialist doesn't set off an alarm; the work just underperforms and everyone adapts around it. The **time-based** trigger — a scheduled 4-month reassessment — is the right tool when no metric will spike. Without it, a wrong bet on a one-way door goes unexamined for a year.
