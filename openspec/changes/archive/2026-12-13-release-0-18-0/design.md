## Context

Apply the new cadence to this change. Keep project runners and verify the supplied facade edits as a separate release component.

## Goals / Non-Goals

Preserve RED/GREEN and exact-source evidence. Avoid repeated suites. No live installation or model benchmark claim.

## Decisions

Use named assertions for required criteria and strict aggregate summaries for regression. Keep domain adapters responsible for normalizing exclusions. Reuse only independent unaffected evidence. Keep routing overridable.

## Risks / Trade-offs

Strict skips can expose incomplete old workflows. Migrate optional cases to separate steps. Revert the release changes together if needed.

## Evidence boundary

AC7 is enforced by the acceptance owner using project records. The built-in
assertions validator checks complete, unique boolean outcomes and required IDs.
The summary validator also checks run and source. Neither establishes live
target or suite identity by itself. Domain adapters must never map a skipped
or unexecuted case to true. Keep reviewed exclusions outside the required run.
