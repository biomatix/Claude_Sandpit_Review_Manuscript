# Claude_SandPit_Review_Manuscript

A Claude Code harness for reviewing draft scientific manuscripts. Each manuscript is handled as a job (`jobs/<slug>/`); the harness fans out three critic subagents in parallel against the draft and assembles a peer-review-style audit of its **structure, substance, and writing**. Numbers, figures, and tables in the manuscript are treated as fixed inputs — the harness does not run analyses, edit the draft, or produce a revised version. Reference and citation auditing is out of scope — that is the separate Reference_Check harness, run on the same `jobs/<slug>/` folder.

## Documentation

- [MANUAL.md](MANUAL.md) — operating manual: how the harness is structured, how to run a review end to end, how the skills and critic agents fit together.
- [.claude/CLAUDE.md](.claude/CLAUDE.md) — project rules read by Claude Code at session start: writing standards, per-manuscript isolation, memory scopes, safety hooks.

## Repository scope

This repository tracks the harness only — skills, agents, hooks, slash commands, project rules, and the manual. Per-job work under `jobs/<slug>/` (drafts, audits, the consolidated review) is deliberately excluded by `.gitignore` and kept on the local working machine.
