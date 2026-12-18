---
name: lint
description: Health-check the working folder — find contradictions, orphan notes, stalled bets, overdue review dates, undefined metrics, and stale areas. Triggers on "lint", "health check", "check the folder".
---

# Lint

Audit the folder for rot and report what needs fixing. Read `AGENTS.md` first if
it isn't in context. Don't fix things silently — list the findings first and ask
which ones to clean up.

## Checks

1. **Overdue dates:**
   - `decisions.md` entries past `Review on` with no `Outcome`.
   - `areas/*/experiments.md` entries past `Read on` with no `Result`, or
     running with no `Read on` date at all.
2. **Contradictions and drift:**
   - Claims in `wiki/`, `goals.md`, or `areas/*/direction.md` that contradict
     each other or have been superseded by a newer decision.
   - `AGENTS.md` out of sync with the actual files and folders in the repo.
3. **Wiki hygiene:**
   - Notes in `wiki/` with no inbound links from any other file.
   - Subfolders inside `wiki/` (should be flat).
   - Unprocessed files in `raw/` without `ingested: true`.
4. **Goals and areas:**
   - Bets in `goals.md` with no matching activity in recent `log.md` entries.
   - Areas in `areas/` with no activity in a quarter (candidates to archive or
     delete).
   - Metrics mentioned in a `direction.md` that aren't defined in `me.md`.
5. **Dashboard freshness:**
   - `dashboard.md` older than the latest `weekly` entry in `log.md`.

## Report

Group findings into **Fix now** (broken rules, overdue reviews, contradictions)
and **Clean up** (orphans, stale drafts). Keep it short — one line per finding
with file path.

After fixing what the user approves, append `## [YYYY-MM-DD] lint | <Summary>`
to `log.md`.
