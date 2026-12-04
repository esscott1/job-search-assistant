# Design

## Context

See proposal.md for the reasons. Constraints that shape how the change is made:

- `test_eval_fixtures.py` runs in the `skill-tests` CI job, which installs only `pytest` and `python-docx`. PyYAML isn't available there.
- The eval runner accepts a case with or without `case.yaml`. Three cases already use it, only for `context` settings.
- The maintainer works on Windows. Git on Windows checks symlinks out as small text files unless `core.symlinks` is on. `openspec init` puts its skills in `.agents/skills/` and symlinks each one from `.claude/skills/`.
- The repo is public, and everything in it stays generic (CLAUDE.md).

## Goals / Non-Goals

**Goals:**
- Every job-search-assistant case says, in one short paragraph, what a good run looks like.
- CI catches a new case that's added without its `case.yaml`.
- OpenSpec works from a fresh clone on Windows, macOS and Linux.

**Non-Goals:**
- Making `expected_outcome` a grader. The graders stay the source of truth for scoring; `expected_outcome` describes them in words.
- Changing the ai-governance cases or renaming grader files.

## Decisions

- **Write each `expected_outcome` by hand from the case's graders, rather than generating it with a script.**
  - A script could only join the grader bodies together, which is the long read this change is meant to replace.
  - Each outcome is 2 to 5 sentences: what the run does, what it must not do, and any condition that makes the case special (a relocation mismatch, a page limit).
- **Check `case.yaml` with the standard library in the fixture test, rather than adding PyYAML.**
  - The checks need only top-level keys: `schema_version`, `name`, and the `expected_outcome: |` block with indented text under it.
  - Line-based matching covers that, and keeps CI's dependencies unchanged.
  - Alternative: add `pyyaml` to the `skill-tests` job. Rejected, because a real parser buys little for four keys.
- **Commit OpenSpec's Claude skills as plain folders under `.claude/skills/`, rather than as symlinks into `.agents/skills/`.**
  - Symlinks would break on a default Windows checkout.
  - Only Claude Code is configured, so the `.agents/` copy has no other reader and is left out.
  - Alternative: commit both and require `core.symlinks`. Rejected, because it adds a setup step for every Windows contributor.
- **Put project rules in `openspec/config.yaml`'s `context`.**
  - Public repo, keep everything generic, no prices or costs, synthetic data only, versions below 1.0.0, and PRs merged by the maintainer.
  - OpenSpec then applies them to every future proposal without restating CLAUDE.md in each one.
- **Record the trial in the roadmap as a decision, not a milestone.** It changes how work is planned, not what the repo builds. CLAUDE.md asks for decisions to be recorded in `docs/roadmap.md` and its picture in the same PR.

## Risks / Trade-offs

- [An `expected_outcome` drifts from its graders when a grader changes later] → The evals README tells authors to update both together. A test can't check meaning, so this relies on review.
- [`openspec update` or a later `openspec init` brings back the symlinks and `.agents/`] → CLAUDE.md's new line says how OpenSpec's skills are kept; `git status` shows the change before commit.
- [The line-based check accepts a malformed `case.yaml` that the runner then rejects] → The check also matches the exact quoted `"1.1"` and a `|` block. A local eval run of one case confirms the runner still loads the files.
- [The trial adds files and process for one maintainer] → The roadmap records it as a trial; keep or drop it after a few changes.

## Migration Plan

Nothing is deployed, and installed copies of the plugin behave the same: `plugin.json` lists only skill folders, so `evals/` isn't loaded as part of the plugin. To roll back, revert the PR.
