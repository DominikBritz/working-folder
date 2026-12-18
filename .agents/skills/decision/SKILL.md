---
name: decision
description: Log a new decision with a concrete prediction and review date, or grade an overdue decision as called it / missed it / overtaken. Triggers on "decision", "log a decision", "review decisions", "called it".
---

# Decision

Turn a commitment into a testable prediction — or grade past predictions when
their review date arrives. Read `AGENTS.md` first if it isn't in context.

## Logging a new decision

1. **Test if it's really a decision.** If the user says "I'm going to try X to
   see if Y", push back: that's an **experiment** (belongs in
   `areas/<area>/experiments.md` with a hypothesis and `Read on`), not a
   decision.
2. **Require four fields before writing:**
   - **Decision:** what we're committing to.
   - **Why:** the reasoning — **including what we're giving up**. If there's no
     trade-off, push back until it's explicit.
   - **Expect:** what should be true if this was right — concrete enough to be
     proved wrong. Include a falsification condition if possible.
   - **Review on:** a specific `YYYY-MM-DD` date.
3. **Append** the entry to `decisions.md` (never edit past entries; if this
   reverses an earlier call, link back to it at the top of the new entry).
4. **Update state** if the decision changes `goals.md`, `me.md`, or an area's
   `direction.md`, noting the change inline.
5. **Append** `## [YYYY-MM-DD] decision | <Title>` to `log.md`.

## Reviewing due decisions

Find entries whose `Review on` date has passed and whose `Outcome` is still
blank:

```bash
grep -n "Review on:" decisions.md
```

For each due entry:
1. Read the original **Expect** aloud and compare it against what actually
   happened.
2. Fill in **Outcome** in place (the one permitted edit to a past entry) with a
   clear verdict: **called it**, **missed it**, or **overtaken** (if reality
   replaced the call before the review date) plus one sentence on what it
   taught.
3. Move any lasting lesson into the relevant area's `direction.md` ("What works"
   or "What's dead").
4. Log the review in `log.md`.
