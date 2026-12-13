# staged-verification Specification

## Purpose
Define when to run targeted checks and final regression, and what evidence establishes technical acceptance.

## Requirements
### Requirement: AC1 Stage checks
The plan SHALL group local checks, integration and one final acceptance with targeted retries.

#### Scenario: Stage checks
- **WHEN** a multi-block change is planned
- **THEN** the plan SHALL group local checks, integration and one final acceptance with targeted retries

### Requirement: AC2 Require proof
Technical acceptance SHALL require a current, complete, executed PASS for every applicable mandatory ID. An ID alone is insufficient. A pre-authorized exclusion with scope and reason removes an obligation before selection and never counts as PASS. Any skip inside test-summary SHALL reject that report.

#### Scenario: Required evidence decision table
- **WHEN** a required criterion is evaluated
- **THEN** the following decisions apply independently, with AC7 governing freshness

| Evidence | Eligible |
| --- | --- |
| Missing ID | No |
| ID with FAIL | No |
| Unknown, malformed or incomplete result | No |
| Never executed | No |
| Skipped without an approved exclusion | No |
| Previously passed but stale | No |
| Executed PASS with current evidence | Yes, for this criterion only |

### Requirement: AC3 Resolve model effort
The renderer SHALL use current defaults and reject unsupported effort overrides.

#### Scenario: Resolve model effort
- **WHEN** a Codex role is rendered
- **THEN** the renderer SHALL use current defaults and reject unsupported effort overrides

### Requirement: AC4 Verify 1C
Rules SHALL require matching deployment evidence and relevant business scenarios.

#### Scenario: Verify 1C
- **WHEN** a 1C change is accepted
- **THEN** rules SHALL require matching deployment evidence and relevant business scenarios

### Requirement: AC5 Validate distribution
The project SHALL validate composition, routing, workflow and target tests and record unmeasured outcomes.

#### Scenario: Validate distribution
- **WHEN** the release candidate is assembled
- **THEN** the project SHALL validate composition, routing, workflow and target tests and record unmeasured outcomes

### Requirement: AC6 Facade routing
The facade SHALL preserve default graph scope and existing colliding routes.

#### Scenario: Explicit selection
- **WHEN** the backend declares project_id and exposes a prefixed tool
- **THEN** describe forwards that scope and exposure avoids redundant prefixes when unambiguous

#### Scenario: Default graph scope
- **WHEN** graph project_id is absent
- **THEN** describe SHALL omit project_id so the backend selects its default

#### Scenario: Public route collision
- **WHEN** ssl exposes both search and ssl_search
- **THEN** ssl_search SHALL route to search and ssl_ssl_search to ssl_search

### Requirement: AC7 Evidence validity
Each reused result SHALL carry run ID, revision or artifact digest, target identity and build/configuration, suite version or digest, selected IDs, fixture version, dependencies and preserved evidence. Missing or uncertain identity SHALL block reuse.

#### Scenario: Relevant input changes
- **WHEN** source binding, target, dependencies, fixture, suite, selection, oracle or policy changes, or evidence is lost
- **THEN** invalidate affected results and rerun affected checks, widening when impact is unknown

#### Scenario: Independent unchanged scope
- **WHEN** all bound inputs match and policy permits reuse
- **THEN** cite the original run and justify independence without rewriting its source identity

### Requirement: AC8 RED cause
A behavior change under TDD SHALL demonstrate the intended mismatch before implementation.

#### Scenario: Broken setup
- **WHEN** setup fails or the test already passes
- **THEN** correct the fixture or reproduction before accepting RED

### Requirement: AC9 Independent expectation
The plan SHALL identify the source of the expected outcome independently of the implementation.

#### Scenario: Circular oracle
- **WHEN** the test copies the production formula
- **THEN** require an independently worked example, authoritative specification or accepted baseline

### Requirement: AC10 Separate acceptance decisions
Technical completion and user sign-off SHALL be recorded separately.

#### Scenario: Pending business review
- **WHEN** technical criteria pass and required user approval is outstanding
- **THEN** report technical success and pending user review without inferring approval

### Requirement: AC11 Criterion status
A criterion SHALL use PASS for observed match, FAIL for observed mismatch, BLOCKED for a missing prerequisite, INDETERMINATE for unreliable evidence, NOT_RUN for unexecuted or skipped work, and N/A for justified inapplicability.

#### Scenario: Interrupted observation
- **WHEN** a run starts but produces unreliable evidence
- **THEN** record INDETERMINATE and withhold technical acceptance for a mandatory check

### Requirement: AC12 Applicability and effect
The plan SHALL classify applicability separately from blocking effect before execution.

#### Scenario: Conditional regression
- **WHEN** a condition activates a mandatory check
- **THEN** require PASS even if exploratory checks are green, and keep advisory findings separate
