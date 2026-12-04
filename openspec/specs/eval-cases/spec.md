# eval-cases Specification

## Purpose
Defines how each plugin eval case declares itself and states, in plain language, what a successful run looks like, so a reader can understand a case without reading every grader.

## Requirements

### Requirement: Every eval case has a case file
Every eval case folder under a plugin's `evals/` directory SHALL contain a `case.yaml` whose `schema_version` is the quoted string `"1.1"` and whose `name` equals the case folder's name.

#### Scenario: Case folder with a matching case file
- **WHEN** a case folder `tier2-nothing-ticked/` contains `prompt.md`, `graders/` and a `case.yaml` with `schema_version: "1.1"` and `name: tier2-nothing-ticked`
- **THEN** the repository's fixture tests pass for that case

#### Scenario: Case folder without a case file
- **WHEN** a case folder contains `prompt.md` and `graders/` but no `case.yaml`
- **THEN** the fixture tests fail and name that case

#### Scenario: Name does not match the folder
- **WHEN** a case's `case.yaml` has a `name` different from its folder name
- **THEN** the fixture tests fail and name that case

### Requirement: Every eval case states its expected outcome
Every `case.yaml` SHALL contain a non-empty `expected_outcome` block that describes in plain language what a successful run does, consistent with the case's graders and naming no real person, inbox, file ID or tracker contents.

#### Scenario: Expected outcome present
- **WHEN** a reader opens a case's `case.yaml`
- **THEN** its `expected_outcome` says what a good run does and doesn't do, without the reader opening any grader file

#### Scenario: Expected outcome missing or empty
- **WHEN** a `case.yaml` has no `expected_outcome`, or one with no text
- **THEN** the fixture tests fail and name that case

### Requirement: Existing case settings are preserved
Adding or extending a `case.yaml` SHALL keep any `context` settings the case already has (such as `add_dirs` or `scaffold_script`), so the case runs with the same inputs as before.

#### Scenario: Case with a scaffold script
- **WHEN** `expected_outcome` is added to a `case.yaml` that already declares `context.scaffold_script: scaffold.sh`
- **THEN** the file still declares `context.scaffold_script: scaffold.sh`

### Requirement: Case files don't change what is graded
Adding or extending a `case.yaml` SHALL NOT change a case's name, prompt, graders, mocks or fixtures, so eval results before and after the change remain comparable.

#### Scenario: Unchanged case inputs
- **WHEN** the change is applied
- **THEN** `git diff` against the base branch shows no change under any case's `prompt.md`, `graders/`, `mocks/`, `gstub/` or the shared `fixtures/`
