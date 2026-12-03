# Topic-profile library

This directory holds **curated, field-general topic profiles** that the
`topic-profile` skill consults when generating a per-job profile
for a new review. Each file is one field's vetted scrutiny baseline —
the methods commonly seen, the assumptions to scrutinise, the parameter
conventions, the common pitfalls, the applicable reporting standards,
and the canonical figures and tables a competent reviewer would expect.

## How the library is used

When a review begins, `manuscript-review` calls `topic-profile`. At its
Step 4, `topic-profile` classifies the manuscript into a field
(e.g. `population-genetics`, `qpcr-biomed`, `deep-learning`,
`climate-attribution`, `systematic-review`, `ecology`) and looks here
for a matching `<topic>.md`. If one exists, it is the **starting point**
for the per-job profile — the model adds manuscript-specific
items (Methods declared in §2, per-manuscript notes in §11) on top of
the curated baseline rather than generating from scratch.

If no matching entry exists, `topic-profile` generates the profile from
scratch and the user reviews it.

## How the library grows

After a per-job profile has been approved by the user, the
`/promote-profile <topic>` command copies the approved profile into
`.claude/topics/<topic>.md`, stripping manuscript-specific content
(the slug, the §2 declared-methods list, the §11 per-manuscript notes)
and keeping the field-general scrutiny set.

`/promote-profile` refuses to overwrite an existing entry — once a
library entry exists, the user must edit it directly to update it. This
prevents an unreviewed auto-generated profile from clobbering a
hand-curated one.

## File format

Each entry follows the schema documented in
`.claude/skills/topic-profile/SKILL.md` (Profile schema section), with
two differences from the per-job form:

- `slug:` is `n/a`.
- `library-baseline:` is `n/a` (this *is* the baseline).
- §2 (Methods declared in the manuscript) is empty with the placeholder
  `_(populated per manuscript by topic-profile)_`.
- §11 (Notes for the human reviewer) is dropped.

All other sections (§1, §3, §4, §5, §6, §7, §8, §9, §10) are present
and field-general.

## Naming

Entry filenames are short kebab-case identifiers in the style
`<broad-field>` or `<broad-field>-<sub-area>`:

- `population-genetics.md`
- `population-genetics-landscape.md`
- `qpcr-biomed.md`
- `deep-learning.md`
- `deep-learning-medical-imaging.md`
- `climate-attribution.md`
- `systematic-review.md`
- `ecology-community.md`

`topic-profile` matches by the `topic:` field in
`jobs/<slug>/manuscript_meta.yaml` (if set) or by its own
classification at Step 3 (if not). Either path arrives at the same
filename.

## Starting state

The library is empty in the proforma. It grows organically as you
review manuscripts and promote approved profiles. The first review in
each new field produces the first library entry for that field.
