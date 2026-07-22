# Meal log — sous-chef memory

> This is the agent's memory. It reads this file before planning (no repeats within 14 days,
> `never again` is permanent, `loved` gets favored) and appends chosen dishes after you accept
> a plan. You fill in the verdict after eating. Append-only — the agent never edits old rows.
>
> The agent creates the real `meal-log.md` on first run; this file just shows the format.

| Date | Dish | Verdict | Notes |
|------|------|---------|-------|
| Mon, wk 1 | Chana masala | loved | doubled the batch, froze half |
| Wed, wk 1 | Sheet-pan gnocchi | fine | fine ≠ again soon |
| Thu, wk 1 | Mushroom risotto | never again | 50 min of stirring on a Thursday |

Verdicts: `loved` / `fine` / `never again`. In a plain chat box (no files), keep this table
in a note and paste it in at the start of each session — that *is* the memory.
