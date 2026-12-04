# Proposal

## Why

Only 3 of the job-search-assistant plugin's 34 eval cases have a `case.yaml`, and none of the 3 states what a good result looks like. The eval runner doesn't need the file: `claude plugin eval` finds a case by `case.yaml` **or** by `prompt.md` plus `graders/*.md`, so every case runs today. What's missing is a plain-language definition of success for each case. Right now a reader has to piece it together from 3 to 21 grader files, and the suite doesn't follow the case format that the skill-creator guidance uses.

This is also the repository's first change planned with OpenSpec. It's a trial of whether a written proposal and spec, agreed before any change is made, earns its keep on a small change to the skills half of the repo.

## What Changes

- Add a `case.yaml` to each of the 31 job-search-assistant eval cases that lack one: `schema_version: "1.1"`, `name` matching the folder, and an `expected_outcome` written from that case's graders.
- Add `expected_outcome` to the 3 existing `case.yaml` files and keep their `context` settings (`add_dirs`, `scaffold_script`) unchanged.
- Add a fixture test so that CI (the `skill-tests` workflow) fails when a case has no `case.yaml`, has a `name` that doesn't match its folder, has the wrong `schema_version`, or has no `expected_outcome`.
- Update the "How a case is put together" section of the evals README to list `case.yaml`.
- Adopt OpenSpec for the trial:
  - commit `openspec/`, with project context in `openspec/config.yaml` (public repo, keep everything generic, no prices or costs);
  - commit OpenSpec's Claude Code skills under `.claude/skills/`;
  - record the trial as a decision in `docs/roadmap.md` and `docs/architecture/roadmap.html`;
  - add one line to `CLAUDE.md` saying where change proposals live;
  - say in the root `README.md` that the project uses OpenSpec as its spec-driven development (SDD) framework, and where proposals and specs live.
- No skill, script, grader, prompt or plugin manifest changes, so the plugin's version stays at 0.4.4.

## Capabilities

### New Capabilities
- `eval-cases`: how each plugin eval case declares itself and its definition of success, and how the repository keeps that declaration consistent with the case folder.

### Modified Capabilities
- None. This is the repository's first OpenSpec spec, so there are no existing capabilities to modify.

## Impact

- **Files:**
  - `skills/job-search-assistant/evals/*/case.yaml` (31 new, 3 extended);
  - `skills/job-search-assistant/evals/test_eval_fixtures.py`;
  - `skills/job-search-assistant/evals/README.md`;
  - `openspec/`, `.claude/skills/openspec*`;
  - `docs/roadmap.md`, `docs/architecture/roadmap.html`, `CLAUDE.md` and `README.md`.
- **Behaviour:**
  - The runner is unchanged.
  - Case names stay the same, so earlier eval results and `BASELINE.md` still line up.
  - No eval scores should move.
- **Dependencies:** none added. The new test reads `case.yaml` with the standard library, because the `skill-tests` CI job installs only `pytest` and `python-docx`.
- **Out of scope:**
  - the ai-governance plugin's 8 cases (they already have `case.yaml`, but without `expected_outcome`);
  - renaming grader files to the numbered `NN-name.md` form;
  - the skill description and writing-style findings from the skill-creator review.
