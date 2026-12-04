# Tasks

## 1. OpenSpec setup

- [x] 1.1 Replace the `.claude/skills/openspec*` symlinks with plain copies of the skill folders and remove `.agents/`; verify with `find .claude/skills -type l` printing nothing and `git status` showing no `.agents/`
- [x] 1.2 Add the project rules to `context` in `openspec/config.yaml` (public repo, keep everything generic, no prices or costs, synthetic data only, versions below 1.0.0, maintainer merges); verify that `openspec instructions proposal --change add-eval-case-yaml --json` returns them in `context`
- [x] 1.3 Add one line to `CLAUDE.md` saying that change proposals live in `openspec/changes/` during the trial, and that OpenSpec's skills are kept as plain folders under `.claude/skills/`; verify by reading the diff
- [x] 1.4 Add a short section to the root `README.md` saying the project uses OpenSpec as its spec-driven development (SDD) framework: what it is, where change proposals (`openspec/changes/`) and specs (`openspec/specs/`) live, and how to start a change; verify that the section's links resolve to files in the repo

## 2. Case files

- [x] 2.1 Add `case.yaml` (`schema_version: "1.1"`, `name`, `expected_outcome`) to the 11 cases whose names start with `cleanup-` or `intake-`, each outcome written from that case's graders; verify every outcome against its graders before going on
- [x] 2.2 Do the same for the 7 cases whose names start with `profile-`, keeping `profile-convert-template`'s `context.add_dirs` unchanged; verify with `git diff` that its `context` lines are untouched
- [x] 2.3 Do the same for the 8 cases whose names start with `resume-`, keeping the `scaffold_script` setting in `resume-delivers-to-synced-folder` and `resume-history-rules`; verify likewise
- [x] 2.4 Do the same for the 8 cases whose names start with `tier2-` (5 gold cases plus 3 borderline ones); verify every outcome against its graders and its gold file
- [x] 2.5 Check that no outcome names a real person, inbox, file ID or tracker contents; verify with `grep` over the new files for `@`, `docs.google.com` and the synthetic persona's name, and read any hits

## 3. Enforcement and docs

- [x] 3.1 Add `test_every_case_has_a_case_file` to `test_eval_fixtures.py`: for every folder with a `prompt.md`, require `case.yaml` with `schema_version: "1.1"`, `name` equal to the folder name, and a non-empty `expected_outcome: |` block; verify it fails when one `case.yaml` is temporarily removed, then passes with `python -m pytest -q skills/`
- [x] 3.2 Add `case.yaml` to the evals README's "How a case is put together" tree, with one sentence saying `expected_outcome` is updated whenever a grader changes; verify by reading the rendered section
- [x] 3.3 Record the OpenSpec trial as a decision in `docs/roadmap.md` and `docs/architecture/roadmap.html`; verify that both say the same thing

## 4. Integration checks

- [x] 4.1 Run `claude plugin validate .` and `claude plugin validate ./skills/job-search-assistant`; both pass
- [x] 4.2 Confirm that nothing a case grades has changed: `git diff main --stat` lists no `prompt.md`, `graders/`, `mocks/`, `gstub/` or `fixtures/` path
- [x] 4.3 Run one case through the runner to confirm the new files load, for example `claude plugin eval skills/job-search-assistant --case 'tier2-nothing-ticked' --runs 1 --ablation none --trust-plugin --no-publish --output-dir ../eval-runs/case-yaml`; if this session can't run it, the PR says so and gives the command to run locally
- [x] 4.4 Run `openspec validate add-eval-case-yaml --strict`; it passes

## Workflow follow-up

- Open the PR from `feat/openspec-trial-eval-case-yaml`. Its description says what changed, why, what was verified and what wasn't, and that no reinstall is needed.
- After the maintainer merges, archive the change with `openspec archive add-eval-case-yaml`, which creates `openspec/specs/eval-cases/spec.md`, in a follow-up PR.
