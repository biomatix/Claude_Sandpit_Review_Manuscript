---
name: review-draft
description: Use when the user asks for a thorough peer-review-style audit of an existing draft scientific manuscript without running any new computational analyses. Treats all numbers, figures, tables, and analysis results in the draft as fixed inputs. Fans out to the three critic subagents (critic-structure, critic-substance, critic-writing) in parallel. Produces a single review document; does NOT edit the draft and does NOT produce a revised version. Reference and citation auditing is out of scope — run the separate Reference_Check harness for that. Trigger phrases include "review my draft", "audit this manuscript", "give it a thorough review", "go over this".
---

# review-draft

A skill for producing a thorough peer-review-style audit of an existing draft
scientific manuscript, **without running any computational analyses**. Fans
out to the three critic subagents in `.claude/agents/` (`critic-structure`,
`critic-substance`, `critic-writing`), runs them in parallel, and assembles
their audit blocks into a single review document.

This harness reviews **structure, substance, and writing**. Reference and
citation auditing — does every in-text citation appear in the reference list
and vice versa, does every reference exist with correct metadata, does each
cited source actually support its assertion — is **out of scope**. It is owned
by the separate **Reference_Check** harness, which runs independently on the
same `jobs/<slug>/` folder.

## What this skill does and does not do

**Does:**

- Read the draft as supplied.
- Spawn the three critic subagents in parallel against the draft.
- Assemble the three audit blocks into a single review document at
  `jobs/<slug>/outputs/review.md` (or another path if the user specifies one).

**Does not:**

- Run any code (R, Python, or otherwise).
- Compute new statistics, generate new figures, or re-analyse the data.
- Edit the draft itself.
- Produce a revised version of the draft.
- Audit references or citations in any way (existence, metadata, formatting,
  in-text ↔ list matching, or claim support). That is the Reference_Check
  harness's job.

If the user asks for any of the above (e.g. "review and rewrite", "check the
references"), point them to the relevant skill or harness (`clear-writing` for
applied rewrites; the Reference_Check harness for citations) and stop.

---

## Step 0 — Intake

Gather these from the request, the job folder and `manuscript-review`.
Do not ask the user for anything that can be found or defaulted; ask only
if the draft itself cannot be located.

1. **Path to the draft.** Markdown, plain text, LaTeX, Word, or PDF. If
   only a binary `.docx` or `.pdf` exists, `manuscript-review` Step 2
   extracts `manuscript.txt`; pass that to the critics.
2. **Job slug.** Required so the critics can locate
   `jobs/<slug>/manuscript_meta.yaml` (for target journal and title) and
   write the review next to the draft. Derive it from the draft path
   (`jobs/<slug>/...`) or `.claude/active_job`.
3. **Topic profile path.** The path to `jobs/<slug>/topic_profile.md`
   as written by the `topic-profile` skill (normally Step 3 of
   `manuscript-review`). Any status except `SKIPPED` is usable — `AUTO`,
   `USER-EDITED`, and legacy `GENERATED` / `USER-APPROVED`. The profile is
   consumed by `critic-substance` (heavy use) and `critic-structure`
   (article type, reporting standards, expected figures and tables). If
   the profile is absent or `SKIPPED`, pass `none`; the critics fall back
   to general scientific judgment and say so in their summaries.
4. **Article type.** Take it from profile §1. For a research article,
   `critic-structure` runs its IMRaD checks. For any other type
   (perspective, policy forum, review, thesis chapter, report), tell
   `critic-structure` in its prompt to skip the IMRaD section-presence
   check and audit against the template in profile §7. Do not ask the
   user.
4a. **Framing.** If profile §1 says the user is an author, tell all three
   critics the output is an internal pre-submission review: findings are
   suggested revisions for the author team, with no accept/reject
   judgment.
5. **Scope toggles** — whether to skip any of the three critic passes. Default
   is all three.
6. **Output filename.** Default is `jobs/<slug>/outputs/review.md`. The
   user may override.

---

## The three critic passes (parallel)

Spawn the three critic subagents in a single message via parallel Agent calls.
Each runs against the draft, returns its audit as markdown, and you (the
orchestrator) write each audit to `jobs/<slug>/outputs/`. The critics
never edit the draft.

| Subagent | Audit file | Purpose | Topic profile? |
|---|---|---|---|
| `critic-structure` | `structure_audit.md` | Section presence (IMRaD for research articles; the profile's §7 template otherwise); objective–result–conclusion traceability; internal consistency between Abstract and body; broken cross-references. | yes — reads §1 (article type), §7 (reporting standards / template) and §8 (expected figures/tables) |
| `critic-substance` | `substance_audit.md` | Methods appropriateness for the system, parameter choices, assumption respect, calibration of interpretation, traceability from results to conclusions, internal consistency. | yes — heavy consumer; the profile is the substance critic's primary scrutiny set |
| `critic-writing` | `writing_audit.md` | `clear-writing` prose audit. Capped at 15 concrete prose rewrites. | no — topic-agnostic |

Each subagent's prompt should include: the draft path, the job slug, and the
path to `manuscript_meta.yaml` if it exists.

For `critic-substance` and `critic-structure`, the prompt also includes
the path to `jobs/<slug>/topic_profile.md` (or `none` if the user
chose to skip it). The critics read the profile and use it as their
primary scrutiny set; absent a profile, they fall back to general
scientific judgment and note in their summary that the audit was run
without a topic profile.

A pass that fails (e.g. a subagent returns a tool error) should produce a
partial audit in its file with the failure recorded; do not abort the whole
run on a single failure.

---

## Step 6 — Assemble the review document

After all three critic subagents return, concatenate their audits into a
single review at `jobs/<slug>/outputs/review.md`:

```markdown
# Review: <draft filename>

<If the user is an author: "Internal pre-submission review (co-author)">
Date: <YYYY-MM-DD>
Job slug: <slug>
Reviewer: review-draft skill (orchestrating three critic subagents)

## Summary

<3–6 bullet points naming the most consequential issues across all three
passes, ordered by severity. This is what the user reads first. List
blocking issues separately from non-blocking observations.>

## 1. Structure (IMRaD; objective→result→conclusion traceability)

<contents of structure_audit.md>

## 2. Substance (methodology, interpretation, conclusion support)

<contents of substance_audit.md>

## 3. Writing (prose)

<contents of writing_audit.md>

---

## Appendix — What the critics were told to scrutinise

<contents of topic_profile.md (omit the YAML front matter), or "No topic
profile was used." It was generated from the title, abstract and Methods
only, without user approval; read it to judge what the review did and did
not check. Ask for a regenerated profile and a re-run if it missed
something.>

---

_Reference and citation auditing is not covered by this review. Run the
Reference_Check harness on `jobs/<slug>/` for that pass._
```

Save the document and report the path to the user. The three per-critic audit
files remain alongside the consolidated review for traceability. Do not edit
the draft itself.

---

## Working-directory layout

All audit files and the consolidated review go to
`jobs/<slug>/outputs/`. The draft itself is read from wherever the user
supplied it; if the draft is in `jobs/<slug>/` (the typical case), the
review lands beside it.

The skill writes only the three `*_audit.md` files plus the consolidated
review. No other intermediates. It never writes outside the active job's
folder.

---

## Common pitfalls

- **Treating recommendations as actionable when they require re-analysis.** If
  `critic-substance` surfaces "the regression should have included random
  effects for site", that is information for the author, not a fix this
  skill can apply. The substance audit must mark such items "requires
  re-analysis (out of scope for this review)" so the author can route them
  separately.
- **Letting `critic-writing` swamp the review.** The 15-rewrite cap is
  enforced inside the subagent's system prompt; if it returns more, the
  orchestrator trims to 15 before consolidation.
- **Drifting into reference checking.** If the user asks about missing
  citations, wrong DOIs, or reference formatting, do not attempt it here —
  point them to the Reference_Check harness.
- **Missing slug.** Without a slug the review cannot be saved to the right
  folder. Use `.claude/active_job`; ask only if there is no pin and the
  draft is not under `jobs/<slug>/`.
- **Treating a non-IMRaD draft as if it were one.** A policy forum, grant
  proposal or consulting report has no IMRaD structure, and
  `critic-structure` would report it as broken. Use the article type and
  template from the profile (Step 0, item 4); do not ask the user.
