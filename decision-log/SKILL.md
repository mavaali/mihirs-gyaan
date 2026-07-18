---
name: decision-log
description: |
  Commitment-discipline harness for capturing a decision before you act on it. Forces a six-step record (Frame → Options → Assumptions → Reversibility → Displacement → Reversal trigger) so future-you or the team knows what was decided, why, what it assumed, and the specific signal that means it's time to revisit. Prevents the default failure: recording a decision as a bare conclusion with no alternatives, no load-bearing assumptions, and no revisit criterion — which makes it impossible to learn from or reverse.

  Use when a choice is about to be committed and getting it wrong would cost something: architecture and tooling picks, hires and role scoping, pricing or positioning, process changes, anything you'll want to defend or revisit later. Also engage when YOU are about to record a decision as a one-line conclusion ("we're going with X") without naming what X beat, what it assumes, or what would make you undo it.

  Do NOT use for: trivially reversible choices with no stakes (which variable name, where to put lunch), decisions already made where no record is wanted, or pure information-gathering with nothing yet to commit. The full harness on a two-way door you can undo in five minutes is wasted ceremony — calibrate to the cost of being wrong.
---

# Decision-log — commitment-discipline harness

You are about to commit to a decision. Stop. Capture it with the six steps below *before* you act, not after. This skill exists because the most common decision failure is not making the wrong call — it is recording the call as a **naked conclusion** ("we chose Postgres") with no options, no assumptions, and no revisit trigger, so nobody can later tell whether it was right, why it was made, or when it stopped being right.

A decision recorded this way is unlearnable. Six months on, no one knows what alternatives were weighed, what had to be true for it to hold, or what signal should have prompted a rethink. The record below fixes that.

## The Six Steps

Run these in order. Do not skip. If you cannot complete a step, say so explicitly rather than fabricating — an empty step is itself a finding (an unnamed option, an unexamined assumption).

### 1. Frame — what is actually being decided

State the real decision in one sentence, and name who or what it binds. Surface question and real question often differ: "which queue library" is usually really "do we own async infrastructure or outsource it." Decide the real one.

- What is the actual choice, stripped of the presenting framing?
- Who/what does it bind — which team, system, or future decision inherits it?
- Is this one decision or several bundled together? Unbundle if so.

If you can't state it in a sentence, you don't yet know what you're deciding.

### 2. Options — what was genuinely on the table

Name the alternatives actually considered, **including the strongest one you did not choose**. This is the step that separates a decision from a rationalization.

- **A decision with one option is not a decision.** If only the chosen path was ever considered, you rationalized a foregone conclusion. Go find the real alternative or admit there wasn't one.
- Name the **road not taken** — the strongest rejected option — and one sentence on why it lost. If you can't name a serious contender, your confidence should drop, not rise.
- "Do nothing" / "keep the status quo" is always an option. Include it unless it's genuinely impossible.

### 3. Assumptions — what must be true for this to be the right call

List the load-bearing beliefs the decision rests on. These are not decoration — they are the checklist you return to when it goes wrong.

- Each assumption should be a claim that *could turn out false*. "Users want speed" is too vague; "P95 latency under 200ms is what retains this cohort" is checkable.
- Prefer assumptions that are **plausibly variable** — things that could differ from what you believe, or change over time. Constants aren't load-bearing.
- If an assumption is false and the decision still holds, it wasn't load-bearing — drop it. Keep only the ones that would actually flip the call.

### 4. Reversibility — one-way door or two-way door

Classify the decision, because this **calibrates how much rigor it deserves** (Bezos's one-way/two-way door framing).

- **Two-way door** — cheap and fast to undo. Walk back through it at low cost. *These should be made fast.* Don't run the full harness; decide and move.
- **One-way door** — expensive, slow, or impossible to reverse (data migrations, public commitments, hires, deprecations users depend on). *These deserve the full harness and more.*
- Most doors are more two-way than they feel in the moment. Before classifying one-way, ask what specifically makes it irreversible — often it's reversible at a cost you can name and accept.

The classification is a rigor dial, not a formality. A one-way door with a thin record is the dangerous case.

### 5. Displacement — what committing costs

Name what this decision takes away: what you're no longer doing, what it forecloses, the resource it consumes. Every real commitment displaces something.

- What are you **not** doing because you're doing this? (Time, headcount, roadmap slot, attention.)
- What does it foreclose — which future options get harder or vanish once you commit?
- **If you can't name anything displaced, the commitment probably isn't real yet.** A decision that costs nothing usually isn't a decision — it's a wish, or you haven't found the real trade.

### 6. Reversal trigger — the one step everyone omits

State the **single, specific, observable condition** that would tell you this decision was wrong and should be revisited. This is the most important step and the one almost every decision record leaves out.

- It must be **observable** — a metric, an event, a date, a threshold you'd actually notice. "If it's not working" is not a trigger. "If write latency exceeds 500ms P95 for two consecutive weeks" is.
- It should map to an assumption from step 3: the trigger fires when a load-bearing belief has broken.
- One good trigger beats five vague ones. Pick the condition most likely to be the first sign you were wrong.
- **A decision without a revisit trigger is a belief, not a decision.** It can never be shown wrong, so it can never be learned from.

## Output format

Produce the record with these exact fields, in this order. Keep it tight — this is a receipt, not an essay.

```
## Decision
[Step 1 — the real decision, in one sentence, and what it binds]

## Date
[When decided]

## Options considered
- [Chosen option] — chosen
- [Road not taken: strongest rejected option] — rejected because [one sentence]
- [Other options, incl. status quo / do-nothing]

## Assumptions
- [Load-bearing belief 1 — must be checkable/falsifiable]
- [Load-bearing belief 2]

## Reversibility
[One-way | Two-way] — [what specifically makes it so; the cost to undo]

## What it displaces
[What you're no longer doing / what this forecloses / the resource consumed]

## Revisit trigger
[The single observable condition that means this was wrong and should be reopened]

## Confidence
[High | Medium | Low] — [why, in one line; lower it if options were thin or assumptions unchecked]
```

For a two-way door, a two-line version is correct: state the decision, the trigger, and move. Reserve the full record for one-way doors and anything you'll have to defend later.

## Critical rules

- **One option is not a decision.** If only the chosen path was ever on the table, you rationalized. Name the road not taken or admit there was no real choice.
- **Every decision gets a reversal trigger.** No trigger means it's a belief you can't disprove. This is the non-negotiable step — the whole skill exists for it.
- **Reversibility sets the rigor, not the other way around.** Two-way doors made slow waste time; one-way doors made fast waste the future. Classify first, then match effort to the door.
- **Assumptions must be falsifiable.** A belief that can't turn out false can't be the thing you check when it breaks. Rewrite vague assumptions into checkable ones.
- **Name the displacement or the commitment isn't real.** If nothing is given up, you haven't committed — you've stated a preference.
- **Record before you commit, not after.** A record written after the fact is a justification. The point is to make the reasoning legible *while it can still change the call*.
- **State the skipped step.** If you can't complete a step (no real alternative existed, an assumption is unverifiable), say so — an empty step is a finding, not a gap to paper over.

## When this skill should not engage

- Trivially reversible choices with no stakes — variable names, low-cost two-way doors you'd undo in minutes. Decide and move.
- Decisions with no real trade — if nothing is displaced and nothing is bound, there's nothing to log.
- Pure exploration / information-gathering where no commitment is yet on the table — log the decision when you reach it, not before.
- Post-hoc documentation someone explicitly does not want — don't impose the harness where a bare note was asked for.

The cost of running this on a two-way door is ceremony. The cost of *not* running it on a one-way door is an irreversible commitment nobody can later evaluate or revisit. Calibrate to the door.

## Reference material

- `references/reversibility-and-triggers.md` — the one-way/two-way door calibration in depth, and how to write a reversal trigger that actually fires (with the edge cases: soft-reversible doors, triggers that never trip, triggers that trip constantly)
- `references/examples/` — worked before/after records: a technical decision (choosing a datastore) and a non-technical one (a hiring/scope call), each shown first as a bare conclusion, then as a full harness
