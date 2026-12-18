![working-folder — You don't need an AI bot army. You need one folder.](assets/hero.png)

# working-folder/

Everyone is building complex 24/7 bot armies (OpenBot, GrokBot, multi-agent swarms) that need servers, burn tokens while you sleep, and break every month.

**You don't need any of that.** One plain folder of markdown files on your laptop does more, takes 3 minutes to start, and works with any AI coding agent (Claude Code, Codex, Gemini).

## What you get

- **One page for your whole life & work:** open `dashboard.md` and see what is on track, what is stuck, and what needs a call.
- **Zero busywork:** dump links or 1-line notes, and let your agent file, link, and summarize them when you ask.
- **Honest feedback:** every big decision gets a prediction and a check-in date. When the date comes, your agent asks what happened and marks it **called it** or **missed it**.
- **Zero lock-in:** switch models or AI tools anytime. Your folder never changes.

## How it works

![What this folder does for you](assets/how-it-works.png)

## Start in 3 minutes

```bash
git clone https://github.com/DominikBritz/working-folder.git my-brain
cd my-brain
claude        # or: codex, gemini — anything that reads AGENTS.md
```

Then type: **`Run init.`**

Your agent asks you a few simple questions (about 10 minutes) and sets up the whole folder for your life and projects.

## What you can tell your agent

| Say this | What happens |
|---|---|
| `Run init` | Sets up your folder from a short interview |
| `Ingest this` | Turns a saved article or note in `raw/` into a clean, linked note |
| `Log a decision` | Records what you decided, what you expect, and when to check back |
| `Run weekly` | Empties your inbox, checks overdue decisions, and rebuilds your dashboard |
| `Run lint` | Finds contradictions, forgotten notes, and overdue reviews |

## Why it stays clean

![Why it doesn't turn into a mess](assets/state-vs-events.png)

<details>
<summary>What's inside the folder (7 files, 4 folders)</summary>

```
working-folder/
├─ AGENTS.md        ← the rules every AI agent reads first
├─ me.md            ← who you are, your constraints, your numbers
├─ goals.md         ← your north star and max 3 bets this quarter
├─ dashboard.md     ← your 1-page weekly status
├─ decisions.md     ← past calls, predictions, and outcomes
├─ log.md           ← timeline of what happened
├─ inbox.md         ← quick 1-line dump, emptied every week
├─ areas/           ← one folder per active area of your life
├─ wiki/            ← clean, linked notes
├─ raw/             ← original saved articles (never edited)
└─ .agents/skills/  ← init, ingest, decision, weekly, lint
```

</details>

## See it in action

- **`areas/side-project/`** — a short example showing one decision from prediction to outcome. Delete it when you start.
- **`areas/x-experiment/`** — a real 90-day experiment run in public from day 1 (2 followers), updated every week with real numbers and misses. Follow along on X: [@dominikbritz](https://x.com/dominikbritz).

## License

MIT — 100% free and open source. No paid tier, no waitlist, no servers.
