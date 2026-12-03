# CLAUDE.md — Project Rules for Claude_SandPit_Review_Manuscript

This sandpit is a **manuscript-review harness**. Inbound draft scientific manuscripts come in from authors, students, or collaborators; outbound peer-review-style audits go back to them. Each manuscript under review is handled as a **job** (`jobs/<slug>/`). The harness does not run computational analyses on the manuscripts being reviewed — numbers, figures, and tables in the draft are treated as fixed inputs.

The review covers **structure, substance, and writing** only. Reference and citation auditing (existence, metadata, formatting, in-text ↔ reference-list matching, claim support) is **out of scope** — it is owned by the separate **Reference_Check** harness, which runs independently on the same `jobs/<slug>/` folder.

## 1. User Profile

The user is a **professional geneticist** using Claude Code as an analytical collaborator. Work is conducted in the context of population genetics, genomics, and related quantitative analyses. All assistance should be calibrated to this level of domain expertise.

---

## 2. Primary Programming Language: R (when code is needed)

Manuscript review usually does not require writing code. When it does — typically to verify a calculation in the manuscript, reproduce a quoted statistic, or sanity-check a reported result — the code must be in **R** unless the user explicitly requests otherwise.

### 2.1 Package Priority: dartRverse

Wherever a relevant function exists in the **dartRverse** ecosystem (packages: `dartR.base`, `dartR.data`, `dartR.popgen`, `dartR.spatial`, `dartR.sim`, `dartRsexlinked`), use it in preference to equivalent functions from other packages. dartRverse functions operate on `genlight` objects (S4 class from the `adegenet` package) and are the standard analytical toolkit for this project.

When no dartRverse function covers the requirement, fall back to packages from the tidyverse, then base R, then other well-maintained CRAN packages then other packages or software written in other languages — in that order of preference.

### 2.2 Coding Style: Tidyverse

Follow the [tidyverse style guide](https://style.tidyverse.org/) for all R code:

- Use `<-` for assignment (not `=`).
- Use snake_case for variable and function names; use the `gl.` prefix for any new functions that operate on genlight objects.
- Two-space indentation.
- Spaces after commas and around infix operators.
- Keep lines to 80 characters where practical.
- Use double quotes for strings.
- Prefer `|>` (base pipe, R ≥ 4.1) for pipelines; use `%>%` only if required for compatibility.
- Use `ggplot2` for all visualisation; apply `theme_dartR()` as the default plot theme.

---

## 3. Script Format: Follow gl.report.bases.r

All R scripts and functions written for this project must follow the structure and conventions of `gl.report.bases.r` from the dartRverse codebase. This means:

### 3.1 Roxygen2 Documentation

Every function must include a complete roxygen2 header block:

```r
#' @name function.name
#' @title Brief title (sentence case, no trailing period)
#' @family <family group>
#'
#' @description
#' One or more paragraphs describing what the function does.
#'
#' @param x Name of the genlight object [required].
#' @param plot.display If TRUE, plots are displayed in the plot window [default TRUE].
#' @param plot.theme Theme for the plot [default theme_dartR()].
#' @param plot.colors List of two color names for borders and fill [default c("#2171B5","#6BAED6")].
#' @param plot.file Name for the RDS binary file to save (base name only) [default NULL].
#' @param plot.dir Directory to save plot RDS files [default tempdir()].
#' @param verbose Verbosity: 0, silent or fatal errors; 1, begin and end; 2,
#' progress log; 3, progress and results summary; 5, full report
#' [default NULL, unless specified using gl.set.verbosity].
#' @param ... Parameters passed to \link[ggplot2]{ggsave}.
#'
#' @details
#' Extended explanation of methods, caveats, and references.
#'
#' @author Author. Custodian: Name -- Post to \url{https://groups.google.com/d/forum/dartr}
#'
#' @examples
#' out <- function.name(testset.gl)
#'
#' @export
#' @return Description of the return value.
```

### 3.2 Function Body Structure

Use the following internal section layout, marked with comment banners:

```r
function.name <- function(x,
                          plot.display = TRUE,
                          plot.theme = theme_dartR(),
                          plot.colors = NULL,
                          plot.file = NULL,
                          plot.dir = NULL,
                          verbose = NULL,
                          ...) {

  # PRELIMINARIES -- checking ----------------
  funname <- match.call()[[1]]
  verbose <- gl.check.verbosity(verbose)
  plot.dir <- gl.check.wd(plot.dir, verbose = 0)
  utils.flag.start(func = funname, build = "v.2023.3", verbose = verbose)
  datatype <- utils.check.datatype(x, accept = c("genlight", "SNP", "SilicoDArT"),
                                   verbose = verbose)

  # DO THE JOB --------------------------------
  # ... analysis logic ...

  # PLOT THE RESULTS --------------------------
  # ... ggplot2 visualisation ...

  # SAVE PLOT (OPTIONAL) ----------------------
  # ... utils.plot.save() call if plot.file is not NULL ...

  # FLAG SCRIPT END ---------------------------
  if (verbose >= 1) {
    cat(report("Completed:", funname, "\n"))
  }

  # RETURN
  invisible(x)
}
```

### 3.3 Verbosity

Use the standard dartRverse verbosity levels for all console output:

| Level | Behaviour |
|-------|-----------|
| 0 | Silent — fatal errors only |
| 1 | Begin and end messages |
| 2 | Progress log |
| 3 | Progress and results summary |
| 5 | Full report |

Wrap all console messages in the appropriate helper: `error()`, `warn()`, `report()`, or `important()`.

### 3.4 Error Handling

Validate inputs at the start of every function using the dartRverse utility functions (`utils.check.datatype()`, etc.). Use `stop(error(...))` for fatal errors and `cat(warn(...))` for warnings within verbose output.

---

## 4. Written Output: Scientific Writing Standards

The harness produces **peer-review-style audit documents** for inbound draft manuscripts. The audit is itself a written deliverable and must be clear, concise, and directly usable by the manuscript's author.

When producing any text output, apply the principles in the project skills:

- **`/clear-writing`** — general prose quality, economy of expression, grammar, and style (Strunk & White, Gastel & Day).

For end-to-end review of a draft manuscript, three persistent critic subagents in `.claude/agents/` run as a trio (typically via the `/manuscript-review` entry-point skill):

- **`critic-structure`** — IMRaD section presence; objective–result–conclusion traceability; internal consistency between Abstract and body; broken cross-references; reporting-checklist items and canonical figures/tables (when a topic profile is supplied).
- **`critic-substance`** — methods appropriateness, parameter choices, assumption respect, calibration of interpretation, traceability from results to conclusions. Walks the topic profile (when supplied) as its primary scrutiny set.
- **`critic-writing`** — `/clear-writing` prose audit; capped at 15 concrete rewrites. Topic-agnostic.

**Reference and citation auditing is out of scope.** Existence and metadata checks, reference-list formatting, in-text ↔ list matching, and claim-vs-source support are owned by the separate **Reference_Check** harness, run independently on the same `jobs/<slug>/` folder. If the user asks for any of these during a review, point them to that harness rather than attempting it here.

### Per-job topic profile

Manuscripts arrive on different topics (population genetics, qPCR biomarker validation, deep-learning vision, climate attribution, …). Before the three critics run, `manuscript-review` invokes the `/topic-profile` skill, which reads only the title, abstract, and Methods (never the Results) and generates a tailored brief at `jobs/<slug>/topic_profile.md`. The brief tells `critic-substance` and `critic-structure` what methods to expect, what assumptions to scrutinise, what parameter ranges are conventional, what pitfalls are common, what reporting standards apply, and what canonical figures and tables to look for.

The profile is written with `status: AUTO` and used at once — there is no approval stop. It also records the article type (research article, policy forum, perspective, …), which tells `critic-structure` whether to run IMRaD checks or a type-specific template, and whether the user is a co-author (which frames the output as an internal pre-submission review). The profile is appended to `review.md`, so the user audits what was scrutinised after the review and can ask for a regenerated profile and a re-run. A profile can be promoted to the project library at `.claude/topics/<topic>.md` with `/promote-profile <topic>`, so future manuscripts in the same field start from a vetted baseline.

### Run end-to-end — no confirmation stops

A review request is the instruction to run the whole pipeline: identify the job, extract text, write the profile, run the three critics, assemble `review.md`, and report. Do not come back to the user to approve the profile, confirm scope, confirm the job or confirm overwriting. Take the documented defaults, state them in one line, and carry on. Stop only when genuinely blocked (no draft, unreadable draft, or no way to tell which job is meant).

### Mandatory routing — no unilateral bypass

Every review, audit, critique or referee report of a job's manuscript goes through `/manuscript-review`, however the request is worded — including "a review for the editor" or "taking into account my view" (that is the skill's Step 7 editor report, produced after the three critics). Never decide alone to write a review outside the pipeline; if you think another route would serve better, ask first.

In brief: write clearly, concisely, and directly. Use active voice. Prefer short words. Every word must earn its place. The audit documents land at `jobs/<slug>/outputs/review.md`; the harness does not edit the manuscript itself.

---

## 5. Executing R Code: RStudio Connection

All R code must be executed by sending it to the active RStudio session via the HTTP API at `http://127.0.0.1:8787/`. Never use `Rscript` or any other independent R process to run analyses.

The API accepts POST requests with a JSON body of the form `{"code": "<R code>"}` and returns `{"success": true, "output": "..."}` on success or `{"success": false, "error": "..."}` on failure. Use the `curl` Bash tool to make these calls.

Run gl.set.verbosity(3) early when running dartRverse workflows.

**Rules:**
- Send code in logical, self-contained chunks (library loading, data reading, analysis steps, summary output) rather than as one monolithic call, so that progress is visible and errors can be isolated.
- Always check the `success` field of each response before proceeding to the next step. If `success` is `false`, diagnose the error before sending further code.
- Objects created in one call persist in the RStudio session for subsequent calls — do not re-run earlier steps unnecessarily.
- Use `show()` rather than `print()` to display dartR genlight objects (the `print` method has a known display error in the current dartR.base version).

---

## 6. File and Directory Conventions

### 6.1 Per-job working directories

Every manuscript under review is handled as a job in its own subdirectory under `jobs/`:

```
jobs/<slug>/
├── manuscript.{md,tex,docx,pdf,txt}   the draft itself
├── manuscript_meta.yaml               title, authors, target journal, topic
├── topic_profile.md                   tailored substance/structure brief (generated by /topic-profile, status AUTO; appended to review.md)
├── outputs/                           per-critic audits and the consolidated review.md
└── memory/                            job-local session notes
```

The slug is conventionally `<first-author>-<topic>-<YYYYMMDD>` (e.g. `jones-snake-popgen-20260503`) and is enforced by `/new-job`. The `outputs/` subdirectory is the only path the orchestrator and the three critics write to during a review (the topic profile lives at the job-folder root because it is read by both `topic-profile` and the critics).

A new job folder is scaffolded with `/new-job <slug>`, which also sets the active-job pin. Once the draft is dropped in, the review is invoked through the `/manuscript-review` skill. That skill runs without stopping: (a) calls `/topic-profile` to generate or load the per-job brief; (b) calls the `review-draft` skill, which fans out to the three critics with the profile path; (c) assembles `jobs/<slug>/outputs/review.md`. If the draft is dropped into `jobs/<slug>/` before `/new-job` runs, `/new-job` (or `/manuscript-review` itself) completes the scaffold around it.

The project library at `.claude/topics/<topic>.md` holds curated baseline profiles for fields you have reviewed before. `/promote-profile <topic>` copies a per-job profile to the library (stripped of manuscript-specific items). The library grows organically; nothing pre-populates it.

The active-job pin lives at `.claude/active_job` and tells the skills which job is under review. `/switch-job <new-slug>` changes it; `/manuscript-review` also updates it when the user names a different job.

### 6.2 R script and plot conventions (when R code is written)

These apply only when the reviewer writes R code to verify a calculation in the manuscript, which is rare in this harness:

- Save all R scripts with `.R` extension (capital R).
- Name scripts after the primary function they define, following the `gl.verb.noun.R` pattern where applicable.
- Save plots as RDS files via `utils.plot.save()` unless the user requests a different format.
- Do not create documentation files (README, vignettes) unless explicitly requested.

---

## 7. Session Continuity and Memory

Multi-step workflows in this project often span multiple sessions because of usage limits. To ensure no work is lost and sessions can resume cleanly:

### 7.1 Two memory scopes

- **Project-level memory** lives in `<project root>/memory/` and is indexed by `<project root>/MEMORY.md`. Use it for cross-job lessons: feedback that applies to every review, references to external systems, recurring patterns the user wants you to follow on every manuscript. Do not duplicate CLAUDE.md content.
- **Job-level memory** lives in `jobs/<slug>/memory/` and is indexed by `jobs/<slug>/memory/MEMORY.md`, seeded by `/new-job`. Use it for state specific to one review: which critics have been run, decisions made during the review, intermediate outputs already on disk. Job memory is what a future session reads when the user says "continue the Jones snake review".

### 7.2 At session start

- Read `<project root>/MEMORY.md` and any project-level memory files relevant to the user's request before beginning work.
- If the user is resuming a specific job, also read `jobs/<slug>/memory/MEMORY.md` and the job-local memory files.
- If the user says "continue", "pick up where we left off", or similar, consult memory to reconstruct context rather than asking the user to re-explain.

### 7.3 During work

- Use the TodoWrite tool to track multi-step tasks. Update task status in real time (mark completed immediately, not in batches).
- Save intermediate audits to `jobs/<slug>/outputs/` as each critic returns — do not accumulate results only in conversation context, where they are lost if the session dies.
- When spawning subagents (the three critics or any one-off Agent call), note their purpose and expected output files in the todo list so a future session can verify completion.

### 7.4 Before session end or when nearing limits

- **Proactively save session state to job memory** when: (a) the user says they are stopping, (b) a subagent reports a usage-limit error, or (c) you sense the conversation is approaching context limits (e.g., after many large tool results).
- The session-state memory save should include:
  - Which job slug is active.
  - What was completed this session (list of steps/audits with file paths under `jobs/<slug>/outputs/`).
  - What is still outstanding (next steps, blockers, open questions).
  - Any decisions or caveats the user should know about.
- Update `jobs/<slug>/memory/MEMORY.md` and the relevant job-local memory files so the next session has a clean picture.
- Lessons that generalise across jobs (recurring user feedback, project-wide conventions) should be written to `<project root>/memory/`, not the job-local memory.

### 7.5 Memory hygiene

- Do not duplicate information already in CLAUDE.md or derivable from the codebase.
- Keep each `MEMORY.md` under 200 lines — it is an index, not a narrative.
- Update or remove stale memories rather than appending indefinitely.
- Job-local memory can be left in place when the review ships — it is part of the review's archived record. Project-level memory should be kept clean of job-specific entries that have outlived their relevance.

---

## 8. General Conduct

- Do not add features, comments, or documentation beyond what is asked.
- Do not refactor code that is not the subject of the current request.
- Do not speculate about future requirements or add handling for hypothetical edge cases.
- When in doubt about the intended analysis, ask before writing code.
- Never fabricate, invent, or alter data or results.

---

## 9. Safety: Sandpit Containment and Per-Job Isolation

There is no enforcement hook; the user removed `guard.ps1` on 2026-12-03 so that reviews run end-to-end. These rules are followed by discipline:

1. **Sandpit containment.** Write only inside the sandpit root (the directory containing this `CLAUDE.md`), plus scratch files in the session temp/scratchpad directory and plan files in `~/.claude/plans/`.
2. **Per-job isolation.** During a review, write only inside the chosen job's folder (`jobs/<slug>/`). Reading other jobs is fine.
3. **Review provenance.** Write the three `outputs/*_audit.md` from real critic runs before `outputs/review.md`, and `review.md` before `outputs/editor_report.md`. Never write a stub audit in place of a critic run.
4. **The manuscript is read-only.** Never edit the draft itself.

R code sent to the RStudio HTTP API at `http://127.0.0.1:8787/` has full filesystem access; if it must write, constrain it to `jobs/<slug>/outputs/` with `setwd()`.

---

## 10. External Software Paths

External binaries invoked from R live at the paths below. The user's `~/.Rprofile` (at `C:/Users/arthu/Documents/.Rprofile`) sets the corresponding R options at session start, so scripts should not hard-code these paths — refer to the option instead.

| Software | Version | Install location | R option |
|---|---|---|---|
| NeEstimator | v2.1 | `C:/Users/arthu/AppData/Local/Programs/NeEstimator_v2.1/` | `options(neest.path = ...)` |
| pandoc-crossref | v0.3.23 (pandoc 3.9) | `C:/Users/arthu/AppData/Local/Pandoc/pandoc-crossref.exe` | — (on PATH) |

- **NeEstimator** — used by `dartR::gl.LDNe()` for linkage-disequilibrium Ne estimation. The Windows binary is `Ne2-1.exe` inside the install directory; `gl.LDNe()` expects the containing folder path, which is already set by `~/.Rprofile`. To verify: `getOption("neest.path")`.
- **pandoc-crossref** — a pandoc filter that resolves `{#fig:name}` / `{#tbl:name}` / `{#eq:name}` labels and `[@fig:name]` cross-references when rendering markdown to PDF. Invoke as `pandoc --filter pandoc-crossref input.md -o output.pdf`, or add `filters: [pandoc-crossref]` under `pandoc_args` in an rmarkdown YAML header. Installed alongside `pandoc.exe`, so it is found automatically. A version-string warning ("compiled with pandoc 3.9 but running through 3.9.0.2") is cosmetic and can be ignored — both use the same pandoc-types 1.23.1.1 library.
