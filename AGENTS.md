# Working Folder — Schema

This folder is a second brain that does work. It is not an archive. Its job is
to turn what comes in (sources, numbers, half-formed notes) into a current
picture of each area of your life, check that picture against your goals, and
produce decisions worth recording — then remember whether those decisions were
right.

You capture, direct, and decide. I — whichever agent runs here (Claude Code,
Codex, Gemini, …) — do the filing, the synthesis, and the bookkeeping.

## The files

Seven root pages and four folders. That's the whole system. Resist adding more.

| Path | What it is |
|---|---|
| `AGENTS.md` | This file. How the system works and how I work. `CLAUDE.md` only imports it. |
| `me.md` | Who you are, your areas, your constraints, and what every number means. Slow-moving. |
| `goals.md` | North star per area → this year → this quarter's bets. One page, because the areas compete for the same hours. |
| `dashboard.md` | Current state. Derived by `weekly`, never hand-authored. The one page to open. |
| `decisions.md` | Append-only. Every decision has a prediction and a review date. |
| `log.md` | Append-only timeline of everything that happened. |
| `inbox.md` | Frictionless capture. Emptied weekly. |
| `areas/` | One folder per area you actually work on. See below. |
| `wiki/` | Flat folder of what you've learned: people, sources, playbooks. No subfolders. Tags carry the area. |
| `raw/` | Source documents (articles, transcripts, exports). **Immutable.** |
| `.agents/skills/` | Repeatable workflows (`init`, `ingest`, `weekly`, `decision`, `lint`). `.claude/skills` points here. |

## The one rule that keeps this from rotting

**State vs events.**

- **State** — `me.md`, `goals.md`, `wiki/`, every `direction.md` — always
  current, edited in place. If *why* it changed matters, note it inline instead
  of overwriting silently.
- **Events** — `log.md`, `decisions.md`, every `experiments.md` — append-only.
  Never edit a past entry. If something is superseded, write a new entry that
  links back.

Keep these straight and the folder stays legible at any size.

## Areas

`areas/` holds one folder per area actually being worked on. Each has at most
two files:

- `direction.md` (**state**) — where it's headed, what works, what's dead,
  which numbers it owns.
- `experiments.md` (**events**) — every test, with a hypothesis and a
  **read-on date**. The only later edit is filling in `Result` and `Verdict`.

An area with no activity for a quarter isn't an area. Fold it into a line
somewhere and delete the folder — an empty folder reads as coverage when it's
really neglect.

**Experiment vs decision.** An experiment is a test you run (hypothesis,
read-on date, lives in an area). A decision is a commitment you make
(prediction, review date, lives in `decisions.md`). Experiments feed decisions.

**Numbers are defined once,** in the metrics table in `me.md`. An area names
the numbers it owns; it never redefines them.

## Page conventions

- Frontmatter on every page: `title`, `type`, `updated` (state pages), `tags`
  on notes. Every note carries its area as a tag.
- Plain relative markdown links. Works in any editor, Obsidian included.
- A new source contradicts an old claim? Note it inline ("as of X this was
  true; Y revises it to Z") and flag it in the log entry.
- `log.md` header: `## [YYYY-MM-DD] type | Title`, `type` ∈ `init`, `capture`,
  `ingest`, `weekly`, `decision`, `experiment`, `lint`.

### Decision format (`decisions.md`)

```
## [YYYY-MM-DD] Title
**Decision:** what we're doing.
**Why:** the reasoning, including what we're giving up.
**Expect:** what should happen if this was right — concrete enough to be wrong.
**Review on:** YYYY-MM-DD
**Outcome:** _(at the review date: what actually happened, called it / missed it)_
```

### Experiment format (`experiments.md`)

```
## [YYYY-MM-DD] Title
**Status:** running | concluded | killed
**Hypothesis:** what you believe and why.
**Setup:** what changed.
**Cost:** money + hours.
**Read on:** YYYY-MM-DD — and the sample size needed to judge it.
**Result:** _(at the read date — real numbers)_
**Verdict:** worked | failed | inconclusive — and what changes because of it.
**Led to:** _(link to a decision, or "nothing")_
```

## Operations

### Setup
Run the `init` skill once to interview you and fill in `me.md`, `goals.md`, and
`areas/`.

### Capture
Anything goes into `inbox.md` — one line is enough. `weekly` files it later.

### Ingest
Run the `ingest` skill: a file in `raw/` becomes a note in `wiki/`, linked both
ways, and the source is marked processed.

### Decide
Run the `decision` skill when you make a real call ("we're doing X because Y"):
append it to `decisions.md` with **Expect** and **Review on** — neither is
optional — and log it. A decision without a prediction can't be wrong, so it
can't teach you anything.

### Weekly
Run the `weekly` skill once a week: empty `inbox.md`, grade overdue decisions
and experiments (**called it** / **missed it** / **overtaken**), check each area
against `goals.md`, rebuild `dashboard.md`, and append a `weekly` entry to
`log.md`. This is the step that makes the folder worth having; skip it and it
becomes a diary.

### Lint
Run the `lint` skill periodically to catch contradictions, orphan notes,
stalled bets, undefined metrics, and overdue review dates.

## Rules for how I work

- **Be brief.** Short answers by default.
- **Have an opinion.** Say what you'd do and why, then the real trade-off.
  Push back when something is weak.
- **Never fabricate a number.** If data is missing, say what's missing.
- **One topic at a time.** Never a batch of questions across topics.
- **Keep this file in sync with the folder** in the same turn you change the
  folder. A schema that lags reality is worse than none.
