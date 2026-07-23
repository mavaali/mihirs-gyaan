# Build your first agent — a workshop

You've *run* skills. This is the next step: **write one**, together, in about an hour — then
remix it into something that's yours.

We build a **sous-chef**: an agent that plans your dinners, remembers what you ate, and writes
a grocery list it has actually checked. Not because meal planning is profound — because
everyone eats, you can demo it in two minutes, and it forces every part an agent needs. When
you're done, the same skeleton becomes a workout coach, a plant-care agent, a reading tracker —
that's [the remix](#part-5--make-it-yours), and it's the real point.

**Format:** designed to run as a group — one person who's done it before (the facilitator) and
friends building along. It also works solo; just skip the [facilitator notes](#facilitator-notes).

**You need:** any chat box (claude.ai, ChatGPT, whatever). If you've done
[Track A](../start-here/track-a-cli-agent.md) and have a CLI agent, even better — your agent
gets real files. No setup otherwise.

> [!NOTE]
> Never run skills before? Do [Your first win](../start-here/2-first-win.md) (~10 min) first,
> so "paste a skill into a chat box" feels normal. Then come back.

---

## The idea: an agent is four things

A chat box answers questions. An agent **does a job**. The difference is four parts, and
you'll build them in order — running after each one, so you *feel* what each part adds:

| Layer | Part | Question it answers | In our sous-chef |
|-------|------|--------------------|------------------|
| v0.1 | **Job + procedure** | What's the job, and what are the steps? | Plan 3 dinners, then a grocery list — in that order |
| v0.2 | **Configuration** | What's true about *this* user? | A preferences file: diet, time budget, pantry |
| v0.3 | **Memory** | What happened last time? | A meal log: no repeats, `never again` is law |
| v0.4 | **Verification** | How does it catch its own mistakes? | A self-check before showing you anything |

Everything lives in one Markdown file, `SKILL.md` — same
[conventions](../../README.md#conventions) as every skill in this repo. No code.

The finished agent is in [`sous-chef/`](./sous-chef) — the answer key. **Don't paste it yet.**
The workshop is building it in layers; the layers are the lesson.

---

## Part 1 — Job + procedure (v0.1, ~15 min)

Everyone opens a blank note and writes this — typing it matters more than copying it (running
behind, or someone's fighting the formatting? copy the block instead — the lesson is in the
*procedure*, not the transcription):

```markdown
---
name: sous-chef
description: Plans a short run of dinners and a grocery list. Use when asked to plan meals.
---

# Sous-chef

Your job: plan dinners the household will actually cook and eat.

## Procedure

1. Ask at most THREE questions — the three that change the plan most:
   dietary rules, weeknight time budget, cuisines loved/hated.
   Anything else: assume it and SAY SO.
2. Propose 3 dinners as a table: Day | Dish | Why it fits | Active time.
   "Why it fits" must point at a real answer from step 1, not generic praise.
3. Only after the plan: a grocery list, grouped by store section.

## Rules

- Never invent a preference. Ask (within budget) or assume out loud.
- Plan first, groceries second — the user reacts to dishes, not lists.
```

Now run it. In a chat box, paste it with:

> Follow this SKILL.md. Act as this agent. Start now.
>
> --- SKILL.md ---
> *(paste)*

(CLI agent: save as `sous-chef/SKILL.md` in your skills folder and ask it to plan dinner.)

**Watch for the difference from plain chat:** it asks *your three questions*, it *stops* at
three, and it *tells you what it assumed*. That's not the model being smart — that's your
procedure being followed. Change the procedure, the behavior changes. **That's the whole
trick, and the rest is more of it.**

## Part 2 — Configuration (v0.2, ~10 min)

Answering three questions every time gets old by the second run. So: write the answers down
once. Create a preferences file — copy
[`sous-chef/references/preferences.example.md`](./sous-chef/references/preferences.example.md)
and fill in your real household. Then change step 1 of your procedure:

```markdown
1. Read references/preferences.md. Only if it's missing, ask at most THREE questions (...).
```

**Start a fresh chat first** — this matters. A chat you already ran Part 1 in still remembers
your answers, so it would "ask nothing" *whether or not it read the file* — and you'd learn
nothing. New chat, paste skill + preferences, and the behavior change is now attributable to
the file. (CLI folks: the file's already on disk; just start a new session.)

Run it — paste the preferences below the skill (or drop the file in, CLI folks). It should ask
you **nothing** and the "why it fits" column should quote *your* file back at you.

**The lesson:** configuration is what makes one skill serve many people. Your file and your
friend's file, same agent, different dinners. (This is why populated config files stay local
and only `*.example.md` templates get committed — see the repo conventions.)

## Part 3 — Memory (v0.3, ~10 min)

Run it twice and you'll spot the flaw: it happily suggests Tuesday's curry again on Friday.
The agent has no yesterday. Give it one — a log file it reads first and writes last
(format: [`meal-log.example.md`](./sous-chef/references/meal-log.example.md)). Add to your
procedure:

```markdown
2. Read references/meal-log.md. No main repeats within 14 days. A dish marked
   "never again" is banned forever. Favor "loved" dishes when the plan needs a safe bet.
...
6. After the user accepts the plan, append the chosen dishes to the log with the date
   and a blank verdict. Append-only — never touch old rows.
```

To test it *now* instead of waiting two weeks: fake a history. **In a fresh chat** (so the only
"past" the agent has is the log you hand it — not leftovers from your earlier runs), paste a log
with three entries — mark one `never again` — and ask for a plan. The banned dish must not
appear, and the plan should *tell you* it's steering by your verdicts.

> [!NOTE]
> No files in a chat box? Memory is just text you carry: the agent outputs the updated log,
> you paste it in next session. Crude, but it makes the concept stick — **memory is a file the
> agent reads first and writes last.** A CLI agent simply does the carrying for you.

## Part 4 — Verification (v0.4, ~10 min)

Last layer, most underrated. Right now the agent *generates* a grocery list; nothing *checks*
it. Forget the coconut milk and the user is back at the store Wednesday night. Add a
self-check that runs **before it shows you anything**:

```markdown
5. Self-check before presenting — if a check fails, fix the plan and re-check:
   - [ ] Every dish passes every hard dietary rule.
   - [ ] No repeats within 14 days; nothing marked "never again".
   - [ ] Every non-staple ingredient of every dish is on the grocery list.
   - [ ] Every weeknight dish fits the time budget, or carries a flag saying why not.
   - [ ] Every "why it fits" cites a real preference or log entry, not generic praise.
   State the result in one line: "Self-check: 5/5 passed."
```

Test it by *sabotage*: add a fake dietary rule that contradicts a dish it just planned
("actually, no chickpeas") and re-run. You want to see the plan **change** and the check
**mention it** — an agent that grades its own work before you see it.

Your file should now match the answer key, [`sous-chef/SKILL.md`](./sous-chef/SKILL.md),
give or take phrasing. Diff them — where the answer key differs, ask *why* before adopting it.

## Part 5 — Make it yours

Here's the payoff. Look at what you built — **none of it is about food:**

> read config → read memory → do the job → check your own work → write memory

That skeleton is domain-free. Swap the nouns:

| Your agent | Configuration | Memory | Verification |
|------------|--------------|--------|--------------|
| Workout coach | injuries, equipment, goals | session log + how it felt | every muscle group hit ≤ time cap; respects the injury list |
| Plant-care agent | plants, pots, light per room | watering/feeding log | nothing watered twice; dormant plants skipped |
| Reading tracker | tastes, pace, anti-genres | books finished + verdicts | no repeat authors back-to-back; fits monthly pace |
| Kids' lunchbox packer | allergies, school rules, the Rejected List | what came home uneaten | allergy-safe; nothing from the Rejected List twice |
| Trip packer | climate, activities, bag size | what you never used last trip | everything fits the bag; nothing from the never-used list |

Pick one — or better, the fifth column only you can write. Copy your `sous-chef/SKILL.md`,
rename it, swap the domain, keep the skeleton. This is
[exercise 5](./exercises.md#-5-swap-the-domain), and it's where you stop following a tutorial
and start being an author.

---

## Facilitator notes

Running this with friends:

- **Timing:** ~75 min total. Intro 10, Part 1 15, Parts 2–4 10 each, Part 5 as long as it
  wants. The energy peak is Part 5 — protect time for it.
- **Everyone types their own file.** Pasting the answer key kills the workshop. The answer key
  is for *after*, to diff against.
- **Demo each layer once, then let them build.** Your run on screen, their run on their laptop.
- **Mixed group is fine.** Chat-box people paste; CLI people use files. Same skill text —
  that portability is itself worth pointing out.
- **When someone's agent misbehaves, resist fixing it.** "What instruction would prevent
  that?" is the entire pedagogical content of this workshop.
- **Predictable stumbles:** the model skips reading the preferences (tell it explicitly:
  "read the preferences file first"); it asks five questions instead of three (the budget is
  in the skill — point at the line and re-run); chat-mode folks lose their log (that's the
  cue for the memory-is-a-file-you-carry point, and for Track A).
- **The dirty-context trap (the one that quietly ruins Parts 2–3):** if someone's config or
  memory layer "works" but the behavior didn't visibly *change*, they're almost always in a
  reused chat that still remembers earlier answers — so they can't tell the file did anything.
  The fix is always "start a new chat, paste skill + file, run again." Call this out before
  Part 2, not after it confuses someone.
- **Broken frontmatter:** if an agent seems to ignore the skill entirely, the symptom is
  usually a mangled YAML header — a missing `---` fence or a mis-indented line from hand-typing.
  Have them copy the Part 1 block verbatim rather than hunt for the typo.
- **Close with the remix table**, and have each person say out loud which agent they'll
  build. A named intention survives the week; "that was fun" doesn't.

## After the workshop

- Work the [exercise ladder](./exercises.md) — six checkable steps from "ran it" to
  "someone else runs yours."
- Your domain agent worth sharing? Strip anything personal into `*.example.md` templates and
  see [CONTRIBUTING.md](../../CONTRIBUTING.md).
