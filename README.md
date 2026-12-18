![working-folder — Your second brain should do work, not store notes](assets/hero.png)

# working-folder/

One folder of markdown. One `AGENTS.md`. Any coding agent — Claude Code, Codex, Gemini.
No agent swarm, no database, no paywall. Everything is open source under MIT.

## Start in 3 minutes

```bash
git clone https://github.com/DominikBritz/working-folder.git my-brain
cd my-brain
claude        # or: codex, gemini — anything that reads AGENTS.md
```

Then say: **`Run init.`**

Your agent interviews you in 5 short rounds and fills in `me.md`, `goals.md`, and `areas/`.

## How it works

![How the working folder runs](assets/how-it-works.png)

Five built-in skills in `.agents/skills/` (symlinked to `.claude/skills/`):

| Skill | What it does |
|---|---|
| `init` | 5-round interview to set up your areas, constraints, metrics, and bets |
| `ingest` | Turns a raw source in `raw/` into a cross-linked note in `wiki/` |
| `decision` | Logs a call with a prediction + review date, and grades it **called it** / **missed it** |
| `weekly` | Empties `inbox.md`, reviews due dates, rebuilds `dashboard.md`, logs the week |
| `lint` | Catches contradictions, orphan notes, stale areas, and overdue reviews |

## The one rule: State vs. Events

![The one rule that stops AI rot — State vs Events](assets/state-vs-events.png)

<details>
<summary>Folder structure (7 root files, 4 folders)</summary>

```
working-folder/
├─ AGENTS.md        ← every agent reads this first
├─ me.md            ← who you are, constraints, metrics
├─ goals.md         ← north star → year → max 3 quarterly bets
├─ dashboard.md     ← current state, rebuilt by weekly
├─ decisions.md     ← every call gets a prediction + review date
├─ log.md           ← append-only timeline
├─ inbox.md         ← 1-line capture, emptied weekly
├─ areas/           ← one folder per active area
├─ wiki/            ← flat, cross-linked notes
├─ raw/             ← original sources, never edited
└─ .agents/skills/  ← init, ingest, decision, weekly, lint
```

</details>

## Examples inside this repo

- **`areas/side-project/`** — one complete decision played all the way through (prediction → review → outcome). Delete once you've seen it.
- **`areas/x-experiment/`** — a real 90-day experiment run in public and updated every week, misses included. Follow on X: [@dominikbritz](https://x.com/dominikbritz).

Built on Andrej Karpathy's *LLM wiki* and Jake Van Clief's *ICM* — with the feedback loop that checks whether you were right.

## License

MIT — no paid tier, no waitlist. Everything lives here.
