# Exercises — from running it to owning it

Six steps, in order, each slightly harder than the last. Same contract as the
[start-here exercises](../start-here/exercises.md): every one is **self-verifiable** (a
concrete thing you can point at — no "you should feel more confident") and **reversible**
(worst case, you delete a Markdown file). Check them off as you go.

Exercises 1–4 assume you've built the sous-chef by following the
[workshop](./README.md) — or that you're using the [answer key](./sous-chef/SKILL.md) directly.

---

### ⬜ 1. Run the finished agent

Run [`sous-chef/SKILL.md`](./sous-chef/SKILL.md) (yours or the answer key) in a chat box or
CLI agent, with no preferences file, and ask it to plan the week.

- **You'll know it worked when:** it asked you **at most three** questions, stated at least
  one assumption out loud, and showed the plan *before* the grocery list. If it asked five
  questions or led with the list, it isn't following the skill — say "follow the SKILL.md
  procedure exactly" and re-run.

---

### ⬜ 2. Break it on purpose

Agents fail at contradictions, so hand it one. Put an impossible pair in your preferences'
**hard rules** — `vegetarian`, *and* "every dinner must include something the kid will eat, and
right now she'll only touch chicken." Ask for a plan.

- **You'll know it worked when:** the agent **surfaces the conflict and asks** (or resolves it
  with an explicit, stated assumption) instead of silently picking a side. If it silently
  dropped one rule, add an instruction that forces conflicts to the surface — then re-run and
  watch it catch the same trap.

---

### ⬜ 3. Add a constraint end-to-end

Pick a rule the skill doesn't have — a weekly grocery budget, "one dish must be a new cuisine,"
"Sunday must produce Monday's lunch." Wire it through **all three places** a rule lives: the
preferences file (the value), the procedure (the behavior), and the self-check (the test).

- **You'll know it worked when:** the plan visibly obeys the rule, **and** the self-check line
  now reads one higher (the answer key ships five checks, so yours should read "6/6 passed").
  If you only changed the procedure, you got obedience without a test — that's the lesson.

---

### ⬜ 4. Prove the memory

Fake two weeks of history: paste (or write) a meal log with four entries — one `loved`, one
`never again` — then ask for next week's plan.

- **You'll know it worked when:** the `never again` dish is absent, nothing from the log's
  last 14 days repeats, the plan *mentions* it's steering by your verdicts, and after you
  accept, the log has new rows appended **with the old rows untouched**.

---

### ⬜ 5. Swap the domain

The capstone from the workshop's [remix table](./README.md#part-5--make-it-yours). Copy your
`sous-chef/SKILL.md`, pick a domain (workout coach, plant care, lunchbox packer — or your
own), and port it: new nouns, same skeleton. Write the `preferences.example.md` template
for it too.

- **You'll know it worked when:** you can point at all four layers in the new file — the job,
  the config it reads, the memory it appends to, and a self-check with at least three
  domain-specific checks — and a full run passes its own self-check. Config with real
  personal data stays local; only the `*.example.md` template is shareable.

---

### ⬜ 6. Someone else runs yours

The real test of authorship. Hand your new agent to a friend — the `SKILL.md` plus the blank
template, **no verbal instructions** — and have them fill in their own preferences and run it.

- **You'll know it worked when:** they get a useful, self-checked result *without asking you
  anything*. Every question they do ask is a bug in your skill — fix the file, not the friend,
  and hand it to a second person.

---

Finished all six? You've built an agent, hardened it, ported it, and shipped it to a user.
That's the entire authoring loop. If the domain agent is broadly useful, consider
[contributing it back](../../CONTRIBUTING.md).
