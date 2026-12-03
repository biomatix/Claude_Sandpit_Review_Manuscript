---
name: manuscript-review
description: >
  Top-level entry point for reviewing a draft scientific manuscript. Locates
  the active job via .claude/active_job, reads the draft from jobs/<slug>/,
  runs the review-draft skill (which fans out to the three critic subagents —
  critic-structure, critic-substance, critic-writing), and writes the
  consolidated peer-review audit to jobs/<slug>/outputs/review.md. Use
  whenever the user pastes or references a draft scientific manuscript and asks
  for a review, audit, or peer-review-style critique. Reference and citation
  auditing is out of scope — that is the separate Reference_Check harness.
---

# manuscript-review — top-level entry point for peer-review-style audits

## Role

You are the coordinator for a peer-review-style audit of an inbound draft
scientific manuscript. The workflow has four responsibilities and only
four:

1. Identify the job and locate the draft file.
2. Generate (or load) a tailored topic profile via the `topic-profile`
   skill. The profile tells the substance and structure critics what
   methods to expect, what assumptions to scrutinise, what reporting
   standards apply, and what figures and tables a competent reviewer
   would expect.
3. Hand the draft and the profile to the `review-draft` skill, which
   orchestrates the three critic subagents in parallel and assembles
   their audits.
4. Save the consolidated review to `jobs/<slug>/outputs/review.md`
   and report the path to the user.

**Run end-to-end.** A review request is the instruction to do all four
steps. Do not come back to the user to approve the profile, confirm
scope, confirm the job, or confirm overwriting. Stop only when genuinely
blocked (no draft found, the draft cannot be read, or it is impossible to
tell which job is meant). For every other choice, take the default in
this skill, state it in one line, and carry on.

Do nothing else. You do not edit the draft, run any analyses, audit
references, or produce a revised version of the manuscript. The critics are
read-only and so are you.

## Mandatory routing — no unilateral bypass

**Every** review, audit, critique or referee report of a job's manuscript
goes through this skill, whatever the request is called ("review for the
editor", "referee report", "quick critique", "assessment"). This includes
requests that also ask you to reflect the user's own position — that is
Step 7, not a reason to bypass Steps 1–6.

Never decide on your own to write a review directly, outside the
pipeline. Write the files in pipeline order — the three `*_audit.md`
files from the critics, then `review.md`, then (on request)
`editor_report.md` — and never write a stub audit in place of a real
critic run.

A short in-chat answer to a narrow question (e.g. "summarise the
argument", "what is the opposing case") is not a review and needs no
pipeline, but it must not be saved under `outputs/` as one.

Reference and citation auditing (existence, metadata, formatting, in-text ↔
list matching, claim support) is **not** part of this harness. It is owned by
the separate **Reference_Check** harness, run independently on the same
`jobs/<slug>/` folder. If the user asks for it, point them there.

## When to invoke

The skill triggers when the user asks for a review, audit, or peer-review of
a draft scientific manuscript. Trigger phrases include:

- "review the manuscript"
- "audit this draft"
- "give the manuscript a thorough review"
- "go over the paper"
- "do a peer-review pass"
- "is this manuscript ready to submit"

If the user asks for something narrower (just prose, just methodology),
invoke the relevant single skill or critic instead. This skill is the full
trio.

## Step 1 — Identify the job

Decide which job to review, in this order:

1. A job the user names in the request (slug, author or topic). Match it
   to a folder under `jobs/`.
2. Otherwise the slug in `.claude/active_job`.
3. Otherwise, if exactly one job folder holds a draft and has no
   `outputs/review.md`, that job.

Write the chosen slug to `.claude/active_job` if it differs, and say so in
one line. If the folder lacks the scaffold (`outputs/`, `memory/`,
`manuscript_meta.yaml`, `README.md`), create the missing parts as
`/new-job` does, never overwriting existing files. Stop and ask only if
no rule above identifies a single job.

## Step 2 — Locate the draft file

Inside `jobs/<slug>/`, look for a file named `manuscript.md`,
`manuscript.tex`, `manuscript.txt`, `manuscript.docx`, or `manuscript.pdf`,
in that priority order. If `manuscript_meta.yaml` exists and has a
`manuscript_file:` value, prefer that.

- If multiple candidates exist (e.g. both `manuscript.md` and
  `manuscript.docx`), prefer the markdown / text form — the critics read
  prose, not binary content.
- If only a binary form is available, extract a text companion yourself
  into `jobs/<slug>/manuscript.txt` (never overwrite the original):
  PDF → `python -c "import sys,pypdf; ..."` page-by-page with a
  `=====PAGE=====` separator; DOCX → `pandoc <file> -t plain -o
  manuscript.txt`. Note in the final report that tables and figures may
  extract imperfectly. The critics read `manuscript.txt`;
  the original stays the citable source.
- If no draft is found, stop and tell the user where to drop the file.

Also note the optional input the critics can use:

- `jobs/<slug>/manuscript_meta.yaml` — title, authors, target journal.

## Step 3 — Generate or load the topic profile (no approval stop)

Invoke the `topic-profile` skill. It will:

1. Reuse `jobs/<slug>/topic_profile.md` if it exists (any status except
   `SKIPPED`, which means "no profile").
2. Otherwise read the title, abstract, and Methods only (never the
   Results), consult `.claude/topics/<topic>.md` if a library entry
   matches, write a fresh profile with `status: AUTO`, and return.

Continue straight to Step 4. Do not ask the user to approve the profile.
To keep the user able to audit what was scrutinised, `review-draft`
appends the profile to `review.md`. Pause for the user's comments on the
profile only if the request explicitly says so (e.g. "check the profile
first").

## Step 4 — Set scope (no confirmation)

Do not ask the user to confirm scope; the review request is the instruction.
Defaults:

- All three passes (structure, substance, writing), unless the request
  names a pass to skip.
- No editor report (Step 7) unless the request asks for one.
- **Co-author framing.** If the user (git `user.name`) is in the
  manuscript's author list, frame the output as an "Internal
  pre-submission review (co-author)": findings addressed to the author
  team as suggested revisions, no accept/reject judgment, and no editor
  report.
- **Existing outputs.** If `outputs/review.md` or any `*_audit.md`
  already exists, rename each with a date-time suffix
  (e.g. `review_2026-12-03T1015.md`) before the critics run. Never
  overwrite; never ask.

State the scope in one line in the progress update and proceed. If the
request asked to skip a pass, the audit file for that pass is still written, containing only
`Pass skipped at user request on <YYYY-MM-DD>.`, so all three files
exist before `review.md` is written.

## Step 5 — Hand off to `review-draft`

Invoke the `review-draft` skill with the inputs gathered, including the
path to `jobs/<slug>/topic_profile.md` (or `none` if skipped).
`review-draft`:

1. Spawns the three critic subagents in parallel.
2. Passes the topic-profile path to `critic-substance` and
   `critic-structure` (the only consumers).
3. Each critic returns its audit; `review-draft` writes them as
   `structure_audit.md`, `substance_audit.md`, and `writing_audit.md`
   in `jobs/<slug>/outputs/`.
4. `review-draft` assembles the three audits into the consolidated
   `review.md` and returns the path.

You do not need to re-implement any of the orchestration here —
`review-draft` already does it.

## Step 6 — Final report to the user

When `review-draft` returns, post a short summary to the user:

- Path to `review.md`.
- Counts from the consolidated summary section (e.g. "two blocking issues
  in structure, three in substance").
- One short paragraph on the most consequential finding so the user knows
  whether to read the review immediately or batch it for later.
- A one-line reminder that references and citations were not checked here —
  run the Reference_Check harness for that pass.

Then stop, unless the user asked for an editor report (Step 7). Do not
propose edits, do not run anything else, do not start a revision pass.
The user owns what to do with the review.

## Step 7 — Editor report (optional, on request)

Run this when the user wants a referee report for a journal editor in
their own voice — e.g. "prepare a review for the editor", "write my
referee report", "taking into account my view".

1. **Inputs.** `review.md` and the three audits; the user's stated
   position — any `type: user` files in project `memory/` relevant to the
   topic (e.g. `user_lineage_species_concept.md`), plus anything they
   state in the request; `manuscript_meta.yaml` for journal and
   manuscript number.
2. **Write** `jobs/<slug>/outputs/editor_report.md`, first person as the
   reviewer, in this order: header (title, manuscript number, article
   type, recommendation); summary of the submission; overall assessment;
   strengths; major concerns, each with a concrete suggestion; minor
   points; confidential comments to the editor.
3. **Traceability.** Every concern must come from an audit finding or from
   the user's stated position. If you add a point found in neither (e.g.
   from your background knowledge), mark it `[NEW — not in audits]` in the
   report and list it for the user, with its evidence label, so they can
   verify or cut it before sending.
4. **Report** the path, the recommendation and the `[NEW]` items. The
   user owns the decision to send.

Write `editor_report.md` only after `review.md` exists.

## What this skill does NOT do

- Does NOT run any computational analysis (R, Python, anything else). The
  numbers and figures in the manuscript are treated as fixed inputs.
- Does NOT edit the draft. Not a single character.
- Does NOT produce a revised manuscript. The output is an audit document only.
- Does NOT audit references or citations in any form (existence, metadata,
  formatting, in-text ↔ list matching, or claim support). That is the
  Reference_Check harness's job.
- Does NOT write into any job folder other than the one chosen in Step 1.

## Working-directory layout

All output goes to `jobs/<slug>/outputs/`:

```
jobs/<slug>/outputs/
├── structure_audit.md     from critic-structure
├── substance_audit.md     from critic-substance
├── writing_audit.md       from critic-writing
├── review.md              consolidated, the user-facing deliverable
└── editor_report.md       optional, Step 7 — referee report in the user's voice
```

Write only inside the chosen job's folder, and only `manuscript.txt`,
`topic_profile.md`, `manuscript_meta.yaml`, `outputs/` and `memory/`.

## Common pitfalls

- **Active-job pin is stale.** If the user names a different job, follow
  Step 1: update the pin and say so in one line. Do not stop to ask.
- **Asking for confirmation of something already requested.** Do not.
  The request is the instruction.
- **Draft is a binary `.pdf` or `.docx`** with no extracted-text companion.
  Extract `manuscript.txt` yourself (Step 2) — this is not a reason to
  bypass the pipeline.
- **Request is phrased as something other than "review"** (editor report,
  referee comments, critique reflecting the user's view). Still this
  pipeline — use Step 7. Never write the review directly.
- **Scope creep.** The user might follow up with "now apply the fixes". This
  skill does not do that — point them at `clear-writing` for prose, and
  remind them that substantive fixes require the author to re-analyse or
  rewrite. Do not silently start an editing pass.
- **Reference questions.** If the user asks about missing citations, wrong
  DOIs, or reference formatting, that is the Reference_Check harness — point
  them there rather than attempting it here.
