# working-folder/

**Your second brain should do work, not store notes.**

One folder of markdown. One `AGENTS.md`. Any coding agent — Claude Code, Codex,
Gemini. No agent swarm, no framework, no database. Start on your laptop.

```
working-folder/
├─ AGENTS.md        ← every agent reads this first
├─ me.md            ← who you are, what each number means
├─ goals.md         ← north star → year → this quarter's bets
├─ dashboard.md     ← current state, rebuilt by the weekly skill
├─ decisions.md     ← every call gets a prediction + review date
├─ log.md           ← what happened, append-only
├─ inbox.md         ← dump everything here
├─ areas/           ← one folder per area of your life
├─ wiki/            ← what you've learned, flat
├─ raw/             ← sources, never edited
└─ .agents/skills/  ← init, ingest, weekly, decision, lint
```

## What makes it different

Notes apps store. This folder **works**, and it **grades itself**:

- Every decision gets a prediction and a review date. When the date comes, the
  agent asks you what happened and marks it **called it** or **missed it**.
- **State vs events:** state pages are overwritten, event logs are only
  appended. That one rule keeps an AI-maintained folder legible for years.
- Sources go into `raw/`, the agent turns them into linked notes in `wiki/`.

It stands on two ideas worth reading: Andrej Karpathy's *LLM wiki* (the model
maintains your knowledge) and Jake Van Clief's *ICM* (folders are the
workflow). The working folder adds the loop that checks whether you were right.

## Start in 3 minutes

```bash
git clone https://github.com/DominikBritz/working-folder.git my-brain
cd my-brain
claude        # or: codex, gemini — anything that reads AGENTS.md
```

Then say: *"Run `init`."* (Or *"Read AGENTS.md and help me fill in me.md and goals.md."*)

Included skills (`.agents/skills/`, symlinked for `.claude/skills/`):

- **`init`** — 5-round setup interview that fills in `me.md`, `goals.md`, and `areas/`.
- **`ingest`** — turns a source in `raw/` into a cross-linked note in `wiki/`.
- **`weekly`** — empties `inbox.md`, reviews overdue dates, rebuilds `dashboard.md`, and logs the week.
- **`decision`** — logs a decision with a prediction and review date, or grades due calls (`called it` / `missed it` / `overtaken`).
- **`lint`** — health-checks the folder for contradictions, orphan notes, stale areas, and overdue reviews.

The example area `areas/side-project/` shows one decision played all the way
through — prediction, review, outcome. Delete it once you've seen how it works.

## Live: the x-experiment

`areas/x-experiment/` is not an example. It's a real 90-day experiment, run in
this exact format and updated every week: can a folder like this one build an
audience and a brand on X? Real predictions, real numbers, including the misses.
Follow along on X: [@dominikbritz](https://x.com/dominikbritz).

## Everything is here

There is no paid kit, no waitlist, and no pro tier. Every file and skill in the
system lives in this repo under the MIT license.

## License

MIT
