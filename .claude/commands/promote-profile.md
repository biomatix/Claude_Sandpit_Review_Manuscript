---
description: Promote an approved per-manuscript topic profile into the project library at .claude/topics/<topic>.md, so future manuscripts in the same field can start from a vetted baseline rather than a fresh generation. Strips manuscript-specific content (the slug, the per-method declarations from §2, the per-manuscript notes in §11) and keeps the field-general scrutiny set.
argument-hint: <topic-name>
---

You are promoting the approved topic profile for the active job into the project library at `.claude/topics/$1.md`.

The library is the curated baseline that the `topic-profile` skill consults at Step 4 when generating a new profile. Promoting an approved profile means a future manuscript classified into the same field will start from this profile rather than a fresh generation, which both improves the floor of the auto-generated profile and lets curated edits accumulate over time.

## Steps

1. **Resolve the active job.** Read `.claude/active_job`. If the pin is empty or missing, stop and tell the user. They need an active job whose profile they want to promote.

2. **Validate the topic name.** `$1` must match `[a-z0-9_-]+` and be non-empty. Reject anything else and tell the user what to fix.

3. **Refuse if the library entry already exists.** If `.claude/topics/$1.md` already exists, stop and tell the user. Do not silently overwrite — a curated library entry may have been hand-edited beyond what an auto-generated profile would produce. If the user wants to update an existing entry, they should edit it directly.

4. **Load and validate the source profile.** Read `jobs/<slug>/topic_profile.md` where `<slug>` is the active-job slug. Confirm:
   - The file exists.
   - The frontmatter `status:` field is not `SKIPPED`. The user running this command is the endorsement that the profile is fit for the library.

5. **Strip manuscript-specific content.** Promote a generalised version of the profile, not a verbatim copy. Specifically:
   - Replace the `slug:` and `library-baseline:` frontmatter fields with `n/a`, and add `promoted-by:` (the user's name) and `promoted-on:` (the date).
   - Replace the title `# Topic profile — <slug>` with `# Topic profile — <topic-name>`.
   - **Drop §2 entirely** ("Methods declared in the manuscript"). That section is per-manuscript by definition; the library cannot pre-declare what a future manuscript will use. Replace with an empty `## 2. Methods declared in the manuscript` section containing `_(populated per manuscript by topic-profile)_`.
   - **Drop §11** ("Notes for the human reviewer"). Per-manuscript caveats do not generalise.
   - Keep §1 (topic identification — but rewrite "Sub-area" to be field-general where the source had a manuscript-specific value), §3, §4, §5, §6, §7, §8, §9, §10. These are the field-general scrutiny set.

6. **Write the library entry.** Use the Write tool to create `.claude/topics/$1.md`. The command itself is the confirmation; do not ask again.

7. **Report.** Tell the user the entry path, what was stripped, and that the next time `topic-profile` classifies a manuscript into the `$1` topic it will start from this baseline.

## Rules

- Refuse `SKIPPED` profiles.
- Do not modify the source `jobs/<slug>/topic_profile.md`. The promotion is a copy operation that strips per-manuscript content; the source profile is left intact for the audit record.
- If a library entry for `$1` already exists, do not overwrite. Tell the user to edit it directly if they want to update curated content.
- Do not touch the per-manuscript profile or its status. Promotion does not "consume" the profile.
