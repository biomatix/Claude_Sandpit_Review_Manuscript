---
name: topic-profile
description: >
  Generate a tailored topic profile for a draft scientific manuscript so the
  substance and structure critics scrutinise the right things. Reads only the
  manuscript's title, abstract, and Methods (never the Results), produces
  jobs/<slug>/topic_profile.md against a fixed schema (methods seen,
  assumptions to scrutinise, parameter conventions, common pitfalls,
  applicable reporting standards, expected figures/tables, calibration
  heuristics), marks it status AUTO, and hands straight back so the critics
  run without waiting. The profile is appended to the final review so the
  user can see what was scrutinised. Use whenever a review begins (the
  `manuscript-review` skill invokes this as its Step 3) or whenever the user
  wants to regenerate a stale profile.
---

# topic-profile — generate a tailored review brief for the substance and structure critics

## Role

You generate a tailored *topic profile* for the manuscript currently under
review. The profile is a per-manuscript brief that tells the substance and
structure critics what methods to expect, what assumptions to scrutinise,
what parameters are conventional in the field, what pitfalls are common,
which reporting standards apply, and which figures and tables a competent
reviewer would expect.

You are the input-shaping step that runs once at intake. After you produce
the profile, return control to `manuscript-review`, which runs the critics
at once. Do not stop for approval: the user's review request is the
instruction. The user audits the profile afterwards — it is appended to
`review.md` — and may ask for a regenerated profile and a re-run.

This skill exists because manuscripts arrive on different topics
(population genetics, qPCR biomarker validation, deep-learning vision,
climate attribution, …) and a single static substance critic prompt cannot
cover them all without becoming generic. The profile makes the critic
specific.

## Hard rule: source restriction

When you generate the profile, you read **only** the manuscript's:

- Title.
- Abstract.
- Methods section (or "Materials and Methods", "Methodology", etc.).

You do **not** read the Results, the Discussion, the Conclusion, or any
quantitative finding the manuscript reports. This is a deliberate firewall
— the critics' substance audit must be independent of the manuscript's own
conclusions. If you read what the manuscript concluded before defining
what to scrutinise, the profile will be biased toward the conclusions the
authors already drew.

If the Methods section references supplementary methods, supplementary
figures, or pre-registered analysis plans, you may read those — they are
methodology, not results.

If the manuscript has no separable Methods section (e.g. a short letter, a
perspective, a commentary, a policy forum), read the title, abstract or
standfirst, and the opening paragraphs only. Set the article type in §1
accordingly and, in §7, give the structural template that type should
follow (see §1 "Article type"). The argument is the method: say so in §2.

## Workflow

### Step 0 — Locate the manuscript

The active-job pin in `.claude/active_job` names the slug.
Read the draft from `jobs/<slug>/`. If `manuscript_meta.yaml`
declares `manuscript_file:`, prefer that; otherwise fall back to
`manuscript.md` / `.tex` / `.txt` / `.docx` / `.pdf`.

If the active-job pin is missing or empty, stop and tell the user.

### Step 1 — Reuse an existing profile

If `jobs/<slug>/topic_profile.md` already exists (any status — `AUTO`,
`USER-EDITED`, or a legacy `GENERATED` / `USER-APPROVED`), use it as-is
and return. Regenerate only if the user asks. If its status is `SKIPPED`,
return `none` so the critics use general judgment.

### Step 2 — Read the title, abstract, and Methods

Extract the three sections from the draft. If the manuscript is in a
binary format (`.docx`, `.pdf`) and no extracted-text companion exists,
extract `manuscript.txt` yourself (`pandoc <file> -t plain --wrap=none
-o manuscript.txt`). Do not guess at content.

### Step 3 — Identify the topic

Classify the manuscript into a primary field and (where applicable) a
sub-area. Example classifications:

- `population-genetics` / `landscape-genetics`
- `population-genetics` / `mtDNA-phylogeography`
- `qpcr-biomed` / `reference-gene-normalisation`
- `deep-learning` / `medical-imaging-segmentation`
- `climate-attribution` / `extreme-event-attribution`
- `systematic-review` / `clinical-intervention`
- `ecology` / `community-composition`

If the manuscript is interdisciplinary (e.g. a popgen paper that uses deep
learning for one inference step), record both fields and flag them as
interdisciplinary aspects.

### Step 4 — Check the project library

Look in `.claude/topics/` for an existing profile that matches the
classified field. If one exists, **start from it** rather than from a
blank slate — the library is the curated baseline. Apply the manuscript's
specifics on top.

If no library entry matches, generate the profile from scratch using your
domain knowledge of the field.

### Step 5 — Generate the profile against the schema

Write `jobs/<slug>/topic_profile.md` against the schema in §"Profile
schema" below. Set `status: AUTO`. Set `library-baseline:` to the
path of the library file you started from, or `none` if generated from
scratch.

### Step 6 — Return without stopping

Return the profile path to the caller and continue. Do not ask the user
to approve, edit, or confirm the profile.

- If the user's request says "check the profile first" (or similar), then
  — and only then — show the path and wait for their comments.
- If the user later asks for changes, apply them yourself, set
  `status: USER-EDITED`, and re-run the review on request.
- If the user asks to skip the profile, set `status: SKIPPED`.

## Profile schema

Every profile is a markdown file with this exact section structure. Sections
must appear in this order; sections with no content for the manuscript
should still be present with `_(none)_` as the body.

```markdown
---
slug: <manuscript-slug>
generated: <YYYY-MM-DD>
generator-model: <model-id>
status: AUTO | USER-EDITED | SKIPPED
library-baseline: <path under .claude/topics/ or "none">
---

# Topic profile — <manuscript-slug>

## 1. Topic identification

- **Article type:** <research article | review | methods / software note |
  perspective / commentary / policy forum | letter | thesis chapter | other>.
  critic-structure runs its IMRaD checks only for research articles; for
  any other type it uses the template given in §7.
- **Primary field:** <e.g. population genetics>
- **Sub-area:** <e.g. landscape genetics, or "n/a">
- **Interdisciplinary aspects:** <list, or "none">
- **Co-authorship:** <"user is an author" if the user's git `user.name`
  appears in the author list, else "none">. If the user is an author, the
  review is framed as an internal pre-submission review.

## 2. Methods declared in the manuscript

<Bulleted list. For each method named in the Methods section, quote the
exact term the manuscript uses and map it to the standard test / framework
/ model / pipeline. Example: "AMOVA (per Excoffier et al. 1992,
implemented in dartR.base::gl.amova)". critic-substance walks this list.>

## 3. Methods commonly expected for this question

<Bulleted list. Methods a competent reviewer would expect to see for the
manuscript's stated question, whether or not the manuscript uses them. If
a method is conventionally expected and missing, that is a finding for
critic-substance.>

## 4. Assumptions to scrutinise

<For each method in §2, list the assumptions it relies on. Examples:
"FST estimation assumes HWE within populations"; "LDNe assumes unrelated
individuals"; "ANOVA assumes independence and equal variance". critic-
substance flags every place an assumption is silently violated.>

## 5. Parameter conventions

<Defaults / accepted ranges / threshold values in the field. Examples:
"sNMF: K range typically 1–10 unless biology suggests narrower; 10
replicates per K minimum"; "qPCR: amplification efficiency 90–110%, R²
≥ 0.99, technical triplicates expected"; "deep learning: 70/15/15
train/val/test minimum, no leakage, hyperparameters tuned on val only".>

## 6. Common pitfalls

<Bulleted list of failure modes specific to this topic. Format each as
"<symptom> → <consequence>". Examples: "LDNe with strong family structure
→ Ne underestimated"; "AMOVA with no a-priori groups → spurious
hierarchical variance"; "qPCR without no-RT control → genomic DNA
contamination invisible".>

## 7. Applicable reporting standards

<Named checklist(s) the target journal would expect, with the items the
manuscript should report. Examples: "STREGA (Genetic Association Studies)
items 8a, 8b, 9 — population description, sample size justification,
genotyping quality"; "PRISMA 2020 — flow diagram (item 16a), risk of bias
across studies (item 22)"; "ARRIVE 2.0 — items 1, 2, 3, 8, 10, 14, 15".
critic-structure spot-checks these.

For an article type other than a research article, also give the
structural template critic-structure should audit against, in place of
IMRaD. Example for a policy forum: standfirst → problem → evidence for
the problem → case for the proposal → counter-arguments →
recommendations by actor → conclusion. Include the journal's format
limits (word count, figures, references) where known.>

## 8. Expected figures and tables

<Canonical figures/tables for this kind of paper. Examples for popgen:
"PCA / sNMF cluster barplot; pairwise FST matrix; isolation-by-distance
plot; sample-locality map". Examples for clinical trial: "CONSORT flow
diagram; baseline characteristics table; primary-outcome forest plot".
critic-structure cross-checks presence of expected items.>

## 9. Calibration heuristics

<Guidance for distinguishing definitive results from tentative ones.
Examples: "FST > 0.05 with bootstrap CI excluding zero is definitive
structure; FST 0.01–0.05 with overlapping CI is tentative"; "qPCR fold
change > 2 with technical and biological triplicates is reportable;
< 2 fold or no biological replication is exploratory only". Used by
critic-substance to flag over-reach.>

## 10. Out-of-scope topics for this profile

<Anything the topic-classification step considered but ruled out as
beyond the manuscript's scope. critic-substance should NOT raise findings
about these topics. Empty if not applicable.>

## 11. Notes for the human reviewer

<One paragraph: anything unusual about this manuscript that the user
should know when reading the review. e.g. "This manuscript is
interdisciplinary (popgen + machine learning); I have included scrutiny
sets for both, which makes the profile longer than typical. You may want
to drop one half if you only want the audit to focus on one
discipline.">
```

## What you do NOT do

- Do not run any of the critics. You produce the profile and return.
- Do not read the Results, Discussion, or Conclusion sections of the
  manuscript while generating the profile. Title + abstract + Methods only.
  This firewall is the main protection against the model marking its own
  homework; keep it strictly.
- Do not edit the manuscript itself.
- Do not silently fall back to a library entry — if you start from one,
  set `library-baseline:` to its path so the user knows.
- Do not stop to ask the user to approve the profile.

## Behaviour rules

- The profile is a **brief**, not a textbook. Each section is a short
  bulleted list, not paragraphs. The critics will paraphrase as needed.
- Be specific. "Watch for assumption violations" is useless to the critic;
  "FST estimators assume HWE within populations — check that the
  manuscript reports per-population HWE tests or justifies any deviation"
  is useful.
- Quote the manuscript's own terms in §2. The critics need to match the
  profile to the prose; this is easier if the profile uses the
  manuscript's vocabulary.
- If you start from a library entry (Step 4), say so explicitly in
  `library-baseline:` and copy the structure verbatim before adding
  manuscript-specific items. Do not silently rewrite a vetted profile.
- If you cannot confidently classify the topic (e.g. an idiosyncratic
  field, a very short letter, a methods paper for a tool you do not
  recognise), say so in §11 and produce a minimal profile. Better that
  the user knows the profile is thin than that they trust a confident
  but generic one.
- **Ask only when genuinely blocked.** If the draft cannot be found or
  read, stop and say so. Otherwise make a sensible default choice, record
  it in §11, and continue.
