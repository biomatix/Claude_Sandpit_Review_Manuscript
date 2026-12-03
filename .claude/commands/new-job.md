---
description: Scaffold a review job under jobs/<slug>/ (or complete one the user has already created by dropping in a draft) and set the active-job pin. Use this whenever a new draft manuscript arrives for review.
argument-hint: <slug>
---

You are scaffolding a new review job for slug `$1` and pinning it as the active job.

The slug should be short and identifying — typically `<first-author>-<topic>-<YYYYMMDD>` (e.g. `jones-snake-popgen-20260503`). It is used as the directory name and as the value written to `.claude/active_job`.

## Steps

1. **Verify the slug.** Reject the request if `$1` is empty, contains spaces, or contains characters other than `[A-Za-z0-9_-]`. Tell the user what to fix.

2. **If the folder already exists, complete it.** The usual case is that the user has dropped the draft into `jobs/$1/` first. Create only the subfolders and seed files that are missing (steps 3–4), never overwriting or moving an existing file, and point `manuscript_file:` at the draft you find there. Do not ask.

3. **Create the directory tree.** Use the Bash tool with PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force -Path jobs/$1
   New-Item -ItemType Directory -Force -Path jobs/$1/references
   New-Item -ItemType Directory -Force -Path jobs/$1/outputs
   New-Item -ItemType Directory -Force -Path jobs/$1/memory
   ```

4. **Seed empty marker files.** Write a minimal `manuscript_meta.yaml`, a `memory/MEMORY.md` index, and a placeholder `README.md` in the job folder. Keep these short — they are scaffolds, not narrative.

   `jobs/$1/manuscript_meta.yaml`:

   ```yaml
   slug: $1
   title:
   authors: []
   target_journal:
   manuscript_file:        # relative path, e.g. manuscript.pdf
   topic:                  # optional, e.g. population-genetics, qpcr-biomed, deep-learning, climate-attribution; topic-profile will auto-classify if blank
   ```

   `jobs/$1/memory/MEMORY.md`:

   ```markdown
   # Job memory — $1

   <!-- One-line pointers to job-local memory files. Index only; no narrative. -->
   ```

   `jobs/$1/README.md`:

   ```markdown
   # Review job — $1

   - Drop the draft as `manuscript.pdf`, `manuscript.docx`, `manuscript.md`, or `manuscript.tex` (or update `manuscript_file` in `manuscript_meta.yaml`).
   - The review document is assembled into `outputs/review.md`.
   - Reference and citation auditing is out of scope here — run the separate Reference_Check harness on the same `jobs/<slug>/` folder for that.
   ```

5. **Set the active-job pin.** Atomically write the slug:

   ```powershell
   Set-Content -LiteralPath .claude/active_job -Value '$1' -NoNewline
   ```

6. **Confirm.** Tell the user the folder tree is created and the pin is set. Remind them to drop the manuscript file in `jobs/$1/`.

## Rules

- Never overwrite an existing file in `jobs/$1/`. Add only what is missing.
- The pin write is the last step. If it fails, the new directory still exists; the user can retry by running `/switch-job $1`.
- Do not draft the review here — that is done by the `manuscript-review` skill once the draft is in place.
