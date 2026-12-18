---
name: weekly
description: Run the weekly review loop — empty inbox.md, review overdue decisions and experiments, check each area against goals.md, rebuild dashboard.md, and append a weekly entry to log.md. Triggers on "weekly", "weekly review", "run the weekly loop".
---

# Weekly

The loop that keeps the working folder alive. Read `AGENTS.md` first if it isn't
in context. Work **one block at a time** — don't dump ten questions across four
areas in one message.

## Steps

1. **Empty `inbox.md`.** Read every line and propose where each item belongs:
   `wiki/`, an area's `direction.md`, a `decision`, an `experiment`, or drop it.
   Wait for a nod, file them, and leave `inbox.md` empty.
2. **Check overdue dates.**
   - `decisions.md`: any entry whose `Review on` date has passed and whose
     `Outcome` is still blank. Walk through each with the user, fill in
     **called it**, **missed it**, or **overtaken**, and move the lesson into
     the relevant area's `direction.md`.
   - `areas/*/experiments.md`: any running experiment past its `Read on` date.
     Fill in `Result` and `Verdict`, update `direction.md` ("What works" /
     "What's dead"), and ask if it earns a decision.
3. **Walk the areas.** For each folder in `areas/`:
   - Compare current numbers against the thresholds in `me.md` (Good / Watch /
     Bad). Never fabricate a missing number — mark it missing.
   - Check open questions and next steps in `direction.md`.
   - Flag any area with no activity in a month; if it's been quiet for a full
     quarter, propose folding it into a note and deleting the folder.
4. **Check `goals.md`.** Rate each quarterly bet (`on track` | `at risk` |
   `stalled`) based on what actually moved this week, not intentions.
5. **Check `raw/`.** Report how many sources don't have `ingested: true` yet.
6. **Rebuild `dashboard.md`.** Overwrite it cleanly with current bets, area
   summaries with verdicts, what needs attention, and recent log highlights.
7. **Append to `log.md`.** Add `## [YYYY-MM-DD] weekly | <Short summary>` covering
   what moved, what didn't, and what's next.

## Don't

- Don't carry forward old numbers as if they were fresh — mark stale data stale.
- Don't edit past entries in `log.md`, `decisions.md`, or `experiments.md`
  (except filling in `Outcome`, `Result`, and `Verdict` at review time).
- Don't ask a giant batch of questions across areas; go block by block.

## After

End with two things:
- The one thing most at risk right now.
- Whether anything from this review calls for a `decision` or an `experiment` —
  name which one it is.
