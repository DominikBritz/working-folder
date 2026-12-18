---
name: init
description: Set up a fresh working folder — interviews the user about their areas of life and work, constraints, metrics, and quarterly bets, then fills in me.md, goals.md, areas/, and AGENTS.md. Run this once, first. Triggers on "init", "set up my second brain", "get started", or when me.md is still template text.
---

# Init

Fill this folder in by **interviewing the user**, then writing the files that
make everything else work. Read `AGENTS.md` first if it isn't in context.

## Before you start

Check if `me.md` is still template text:

```bash
grep -q "\[Role," me.md && echo "still template" || echo "already filled"
```

If it's already filled, say so and ask whether to update what changed rather
than overwrite.

Then say in two lines: you'll ask about their areas, constraints, and this
quarter — about ten minutes — and nothing gets written until the end.

## The interview

Ask **conversationally, in rounds**, not as a questionnaire. Two or three
questions per message. React to answers — follow up when something is vague,
and push back when something is weak. That's the job, not politeness.

**Round 1 — the areas**
- Which areas should this folder cover (job, side project, business, club, private)?
- For each: what is it, what is your role, and what should this folder do for
  it — drive decisions, or just keep track?
- For a business or side project: what do you build or sell, and what stage is it at?
- For a day job: what must never be filed here (employer or client material)?

**Round 2 — reality**
- How many hours a week does each area actually get? Where do they compete?
- What does any active project cost per month, and how long is that fine?
- What is the one thing most likely to kill each active project in the next year?

Don't skip round 2. Constraints separate useful advice from generic advice, and
people under-report them.

**Round 3 — the numbers**
- For each area where results matter: which 2–4 numbers tell you if it is
  working? Where does each come from, and what value is Good / Watch / Bad?
- Challenge vanity metrics — if a number can go up while things get worse, say
  so and ask what they'd track instead.
- Areas that aren't measured don't need metrics. Don't invent any.

**Round 4 — direction**
- Where should each area be in 1–3 years? (north star per area; "none" is valid)
- What would make *this year* a success?
- What are you betting this quarter — max three **across all areas**, each with
  a number or a date? Which area carries each bet?

**Round 5 — how the work actually runs**
- What is genuinely running right now (not what you plan to start)?
- What have you already tried and stopped? Put that into "What's dead" so you
  don't re-run it in six months.
- For each active bet: what test is running right now that you don't yet know
  the answer to? Get a hypothesis and a read-on date for it.
- Anything to add to *Rules for how I work* in `AGENTS.md` (tone, language,
  always/never rules)?

Only scaffold areas where real work is happening. An empty area folder reads as
coverage when it's neglect.

## Then write

Only after the interview. Fill in, in this order:

1. **`me.md`** — every section, in their words. Real thresholds in the metrics
   table; use `TBD` rather than inventing a number.
2. **`goals.md`** — north star per area, this year, and max three quarterly bets
   with concrete success criteria, dates, status, and 2–3 next steps.
3. **`areas/<area>/`** — `direction.md` for each active area; `experiments.md`
   only where tests are actually run. Offer to delete `areas/side-project/` and
   `areas/x-experiment/` if they want a clean slate.
4. **`AGENTS.md`** — add any working rules from round 5 and keep the schema in
   sync with the folder.
5. **`log.md`** — append `## [YYYY-MM-DD] init | Working folder initialized` with
   one paragraph on what was set up.

Leave `decisions.md`, `inbox.md`, and `wiki/` alone. Run `weekly` later to build
`dashboard.md`.

## Don't

- Don't write anything before the interview is done.
- Don't invent numbers, thresholds, or goals they didn't give you.
- Don't accept a bet with no number or date.
- Don't leave template placeholder text sitting next to real content.
- Don't log a live test as a decision.

## After

Three lines, no more:
- What got set up.
- The weakest thing you heard — the vanity metric, the bet that doesn't move the
  north star, or the constraint they're ignoring. Say it plainly.
- What to do next: drop a source into `raw/` and run `ingest`, or log your first
  real call with `decision`.
