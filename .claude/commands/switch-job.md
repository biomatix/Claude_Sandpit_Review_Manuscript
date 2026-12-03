---
description: Switch the active-job pin (.claude/active_job) to a different job slug, so the skills know which manuscript is under review.
argument-hint: <slug>
---

You are switching the active-job pin from whatever it is now to `$1`.

The pin is the file `.claude/active_job`. The skills read it to decide which `jobs/<slug>/` folder to work in. Typing this command is the instruction; do not ask the user to confirm it.

## Steps

1. **Check the target.** `jobs/$1/` must exist. If it does not, and the slug looks like a typo of an existing folder, point that out and stop. If no folder is close, tell the user to run `/new-job $1`.

2. **Write the pin.**

   ```powershell
   Set-Content -LiteralPath .claude/active_job -Value '$1' -NoNewline
   ```

3. **Report** in one line: previous slug → new slug.

## Rules

- Do not create `jobs/$1/`. That belongs to `/new-job`.
- Do not delete `.claude/active_job`; overwrite it.
