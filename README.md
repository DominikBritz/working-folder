![working-folder — You don't need an AI bot army. You need one folder.](assets/hero.png)

# working-folder/

You already use AI every day. Yet every new chat starts from zero, your notes are scattered, and nobody checks if your past decisions actually worked.

Right now, everyone is trying to fix this with 24/7 bot armies (OpenBot, GrokBot, multi-agent swarms) — servers, API keys, and fragile scripts that run while you sleep.

**There is a much simpler answer:** put your goals, notes, and decisions in **one plain folder on your laptop**. Open Claude, Codex, or Gemini in that folder. It knows your context right away, does the filing, and checks back when a decision is due.

## Why it's obvious once you see it

- **No servers, no bots, no setup headache.** It's just text files on your laptop. Ready in 3 minutes.
- **One page tells you where you stand.** Open `dashboard.md` to see what is on track, what is stuck, and what needs your attention.
- **It tells you when you were wrong.** Every decision gets a prediction and a check-in date. When the date arrives, your AI asks what happened and marks it **called it** or **missed it**.
- **Zero risk, zero lock-in.** Switch AI tools anytime. Read every file in any editor. No subscription, no database, no paywall.

## How it works

![What this folder does for you](assets/how-it-works.png)

## Try it in 3 minutes

```bash
git clone https://github.com/DominikBritz/working-folder.git my-brain
cd my-brain
claude        # or: codex, gemini — any AI coding tool
```

Then type: **`Run init.`**

Your AI asks you a few simple questions (about 10 minutes) and sets up the folder for your work and life.

## Five things you can say to your AI

| Say this | What it does for you |
|---|---|
| `Run init` | Sets up your folder from a short interview |
| `Ingest this` | Turns a saved article or note into a clean, linked summary |
| `Log a decision` | Records what you decided, what you expect, and when to check back |
| `Run weekly` | Empties your inbox, checks overdue decisions, and updates your dashboard |
| `Run lint` | Finds contradictions, forgotten notes, and overdue check-ins |

## Why it doesn't turn into a mess

![Why it doesn't turn into a mess](assets/state-vs-events.png)

<details>
<summary>See the 7 files and 4 folders inside</summary>

```
working-folder/
├─ AGENTS.md        ← the rules every AI reads first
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

## Proof, not promises

- **`areas/side-project/`** — a 2-minute example of one decision from prediction to outcome. Delete it when you start.
- **`areas/x-experiment/`** — a real 90-day experiment run in public from day 1 (2 followers), updated every week with real numbers and misses. Follow on X: [@dominikbritz](https://x.com/dominikbritz).

## License

MIT — 100% free and open source. Everything lives here.
