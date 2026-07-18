# Reversibility and reversal triggers — calibration and boundaries

The six steps are easy to state. Two of them — **reversibility** (step 4) and the **reversal trigger** (step 6) — are where records actually go wrong. This file resolves the recurring failures in both.

## The core principle

A decision record earns its keep only if it can later be **evaluated** and **reopened**. Reversibility tells you how much rigor the decision warranted. The reversal trigger is the tripwire that reopens it. Get these two right and the rest of the record is bookkeeping.

## One-way vs two-way doors

The framing (Amazon / Bezos): decisions are doors. Some you can walk back through cheaply; some you can't.

| | Two-way door | One-way door |
|---|---|---|
| **Cost to undo** | Low — minutes, hours, a revert | High — migrations, re-hires, public walk-backs, lost trust |
| **How to decide** | Fast. Bias to action. A thin record is fine | Slow. Full harness. Get more eyes on it |
| **Failure mode** | Over-deliberating a choice you could just try | Rushing a commitment you can't take back |
| **Examples** | A feature flag, a reversible config, a trial | A data-model migration, a layoff, a deprecation users build on |

The dial runs the rigor. The whole point of classifying is to **spend deliberation where it's recoverable-only-at-cost** and to **stop spending it where you can just try and see.**

### The trap: doors feel more one-way than they are

In the moment, most decisions feel irreversible — sunk cost, social commitment, and momentum all inflate the sense of permanence. Before you stamp a decision **one-way**, ask:

- What *specifically* makes it irreversible? Name the mechanism, not the feeling.
- Is it truly irreversible, or reversible **at a cost you can name**? "We'd lose two weeks re-migrating" is a two-way door with a price tag, not a one-way door.
- Could you make it more two-way cheaply — a migration path, a feature flag, a trial period, a contract exit clause — *before* committing? Buying reversibility is often cheaper than the deliberation the one-way version demands.

Conversely, watch the reverse trap: a genuinely one-way door dressed up as reversible ("we can always switch back later") when the switch-back cost is in fact prohibitive. Sunk data, trained users, and public promises quietly weld doors shut.

### Soft-reversible: the middle case

Many real decisions are neither. They're **reversible within a window**, or **reversible but lossy**:

- **Window-bounded** — reversible now, one-way after a date or milestone (before vs. after customers depend on it). Record the window as part of the reversibility line, and set the trigger to fire *before* the window closes.
- **Lossy-reversible** — you can go back, but you don't get the spent resource back (time, goodwill, a burned relationship). Treat the loss as displacement (step 5) and the reversal as expensive-but-possible.

Don't force these into a binary. Write the actual cost and the actual window.

## Writing a reversal trigger that fires

The reversal trigger is the single most-omitted part of any decision record, and the hardest to write well. A good trigger has three properties.

### 1. Observable

You must be able to *notice* it without re-litigating the whole decision. That means a metric, an event, a threshold, or a date — something that crosses a line you can see.

- Bad: "if it's not working out" — unobservable, never trips on its own.
- Bad: "if we regret it" — regret is a feeling, not a signal.
- Good: "if onboarding time exceeds 3 days for two consecutive new hires."
- Good: "if the vendor's API deprecation forces a rewrite, or costs exceed $X/month."

### 2. Tied to a load-bearing assumption

The best trigger is the observable form of an assumption from step 3 breaking. The decision rested on that belief; the trigger fires when the belief is shown false.

- Assumption: "our write volume stays under 5k/s." → Trigger: "sustained writes above 4k/s for a week" (fire *before* the wall, not at it).
- Assumption: "this hire will grow into the lead role in 6 months." → Trigger: "no evidence of lead-track growth by the 4-month check-in."

If you can't tie the trigger to an assumption, either the assumption is missing or the trigger is arbitrary.

### 3. Actionable when it fires

A trigger that fires but changes nothing is theater. When you write it, name (or imply) what reopening looks like — revisit, escalate, run the migration you pre-planned. A trigger is a commitment to *look again*, not merely to feel bad.

## Trigger edge cases

### The trigger that never trips

If you can't imagine any realistic condition that would fire the trigger, one of two things is true: the decision is genuinely unconditional (rare — usually you just haven't found the failure mode), or you've written a trigger designed never to fire so the decision feels safe. Pressure-test: "what would the world look like if this were the wrong call?" That world *is* your trigger.

### The trigger that trips constantly

A trigger tuned so tight it fires on normal noise trains everyone to ignore it. If your latency trigger fires every deploy, it's not a reversal signal — it's an alert threshold set wrong. Reversal triggers are for *the decision was wrong*, not *today was bumpy*. Set them at the level where firing genuinely means "reopen the call."

### Multiple triggers

Prefer one. If a decision truly has several independent failure modes, list at most the two or three most likely to be the **first** sign of trouble. A page of triggers is a sign the decision is under-framed — go back and find the real load-bearing assumption.

### Time-based triggers

A date can be a legitimate trigger: "revisit at the next quarterly review regardless." Use these for decisions whose failure is slow and non-alarming (no metric will spike; it'll just quietly stop being right). A scheduled revisit beats a metric that never crosses a line.

## The one-line reduction

If you remember nothing else: **classify the door to set your rigor, and write down the one observable thing that would prove you wrong — because a decision you can't disprove is a belief, and a door you mis-classified is where the expensive mistakes live.**
