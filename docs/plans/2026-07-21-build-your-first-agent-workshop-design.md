# Build-your-first-agent workshop — design

**Date:** 2026-07-21
**Goal:** an exercise Mihir can run with friends: build one easy agent together, then each
person customizes it into their own. Tutorial + training exercises, added to the repo.

## Premise check

The start-here guide already ends with "write a one-screen skill" (exercise 5), but offers no
scaffolding — no worked scenario, no group format, no remix path. A guided workshop is the
missing bridge between *running* skills and *authoring* them, not a duplicate of existing
docs. It slots in as the step after the start-here path.

**Displacement:** one more docs section to maintain; start-here's capstone now points here
(one-line edits to three existing files).

## Scenario decision

Criteria: universally relatable, demo-able in minutes, no API keys or tools, works in a plain
chat box AND a CLI agent, obvious personalization axes, and — critically — **naturally
recurring**, so a memory layer is motivated rather than bolted on.

| Candidate | Verdict |
|-----------|---------|
| **Sous-chef (dinner planner)** — chosen | Everyone eats; recurring → memory is natural; grocery-list cross-check → verification is natural; preferences file → configuration is natural |
| Movie-night negotiator | Fun group demo, but one-shot — memory and verification feel forced |
| Trip packer | Seasonal, not recurring; weaker memory story (kept as a remix-table row) |
| Inbox/email triage | Needs account access — violates "no setup" |

## Shape

Four layers, each run immediately after it's written, each mapping to a repo convention:

1. **v0.1 Job + procedure** — SKILL.md frontmatter + numbered steps
2. **v0.2 Configuration** — `references/preferences.example.md` (the local-config convention)
3. **v0.3 Memory** — append-only meal log, read-first/write-last (chat-mode fallback: paste
   the log yourself — makes "memory is a file" concrete)
4. **v0.4 Verification** — self-check before presenting, tested by sabotage

Then the payoff: the skeleton (read config → read memory → do job → self-check → write
memory) is domain-free; a remix table turns it into workout coach, plant care, lunchbox
packer, etc. The exercise ladder ends with "someone else runs your agent with zero verbal
instructions."

## Files

- `docs/build-your-first-agent/README.md` — the workshop (incl. facilitator notes)
- `docs/build-your-first-agent/exercises.md` — six-step ladder, start-here house style
  ("You'll know it worked when", self-verifiable, reversible)
- `docs/build-your-first-agent/sous-chef/` — answer-key skill (SKILL.md + two
  `*.example.md` references)
- Edits: start-here README (add path step), start-here exercises capstone (link), root
  README (link the workshop)

## NOT in scope

- Host-specific setup — Track A/B already cover installs; the workshop links them
- MCP servers / tool use — first agent is pure instructions; tools are a later lesson
- Automation (cron, hooks) — same reason
- Listing `sous-chef` in the root README skills tables — it's teaching material with an
  answer key, not corpus; keeping it under `docs/` keeps the corpus honest

## What already exists

- Start-here voice and exercise format — reused verbatim as the house style
- `README.md#conventions` frontmatter schema — the workshop teaches it by use
- `*.example.md` local-config convention — becomes the configuration lesson itself
