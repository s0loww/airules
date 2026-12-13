---
description: "Plan local checks, integration and final acceptance once per change. Триггеры: приёмка, повтор регрессии, критерии готовности, сдача задачи."
alwaysApply: false
kind: process
---

# Acceptance by change

## Before implementation

For a non-trivial change, assign each observable outcome an ID, entry point,
fixture, independent expected result and source (approved example, specification,
accepted baseline or separate calculation). Map each to a check and mark
required vs advisory before seeing results. Resolve ambiguous business outcomes.
A quick fix needs only a proportionate local check, no new planning artifacts.

## Execution

1. Each development block runs the cheapest deterministic functional check
   for its behavior. Group related examples at one seam. Confirm RED for the
   intended reason before changing behavior. A broken fixture proves nothing.
   Run local syntax when needed. Keep regression cases for acceptance.
2. Batch compatible deliveries. Smoke the actual interaction at integration.
   Expand early only for a concrete dependency risk, unexpected side effect,
   project requirement or uncertainty that blocks the next decision.
3. At the change boundary run applicable verification-matrix.md checks,
   static analysis, full project regression and acceptance scenarios once.
   Reconcile the final diff and every spec scenario. Count an existing run
   once if it already covers the same obligation on valid inputs.
4. Collect independent failures where safe. Batch fixes by cause. Recheck
   failures and dependents. Repeat the full suite for broad or uncertain
   impact, changed shared infrastructure, or a required final revision run.
   Record what changed or which uncertainty each repeat resolves.

## Evidence and verdict

Record run ID, revision or artifact digest, target identity, build and
configuration, suite version or digest, fixture version, selected IDs,
dependencies, oracle and evidence path. Missing or uncertain identity,
lost evidence or changes to these inputs or policy invalidate affected
results. Rerun affected checks and widen when impact is unknown. Reuse
only with matching bindings and policy permission. Cite the original run
and justify independence. Never relabel a report for another source digest.
Authorize exclusions before selection with scope and reason. Only an
executed, current PASS satisfies a required ID. A setup error or an
already-green test cannot establish RED. Repair the reproduction first.
Use compact counts, failed/missing IDs and artifact links. Read raw logs on demand.

Per criterion use PASS (observed match), FAIL (observed mismatch), BLOCKED
(missing prerequisite), INDETERMINATE (unreliable proof), NOT_RUN (unexecuted)
or N/A (inapplicable with reason). A required skip remains NOT_RUN. A failed
runner can block a check without proving a product defect. Require every
applicable mandatory ID to PASS for technical acceptance. Aggregate counts
alone cannot prove membership. Keep advisory findings separate and investigate
credible risks. Record business sign-off separately when required.
