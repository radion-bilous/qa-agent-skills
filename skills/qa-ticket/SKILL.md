---
name: qa-ticket
description: >
  Verify a ticket end-to-end on a QA environment: read its acceptance criteria, deploy its
  branches, confirm the change is live, check each criterion in the browser, run the regression
  it touches, and keep a checklist in the QA sub-task. Use when a request names a ticket
  together with an environment or a verification verb ("verify <TICKET> on <env>").
---

# `/qa-ticket <TICKET> <env>` — ticket verification orchestrator

**What it does:** writes the checklist as an unticked plan into the QA sub-task, deploys the
ticket's branches, confirms the build is live, walks the checklist in the browser, runs the
regression for the touched area, and ticks the same checklist with the results.

## Prerequisites

Check them before phase 1 and name what is missing instead of failing halfway:
tracker tools, CI tools, the `deploy-ticket-branches` skill, a browser automation tool.

## Non-negotiable rules

1. **Three gates, always:** the deploy plan, the verification results, the tracker update.
   A hint in the request may *propose* skipping phases. The user confirms it. A hint never approves a gate.
2. **No default environment.** If the request names none and no run file exists, ask.
   A guessed environment deploys over a colleague's build.
3. **The checklist lives in one place:** the QA sub-task description, as one marked block.
   Phase 1 writes the unticked plan. The last phase replaces the block in place.
4. **`prod` is refused** for deploy and for any test that touches the API or admin tools.
5. **The run file is a cache, not environment truth.** A resumed run always repeats the liveness check.
6. **Read one phase reference at a time**, when that phase starts.
7. **A documentation mismatch is never a defect.** If live behaviour contradicts a wiki article,
   mark the row `doc-mismatch`. It does not fail the criterion and does not count in the summary.

## Phases

| Phase | Gate |
|---|---|
| 1 Intake: read ticket, build checklist, write the unticked plan to the QA sub-task | none |
| 2 Deploy: delegate to `deploy-ticket-branches` | **CONFIRM** (its plan table) |
| 3 Wait and preflight | none |
| 4 Verify each acceptance criterion | **REVIEW** |
| 5 Regression for the touched area | **CONFIRM** |
| 6 Tick the checklist locally | none |
| 7 Update the QA sub-task | **CONFIRM** |

### Phase 3 — Wait and preflight

- **3a. Finished and green.** Poll until the build has finished, then require success. Queued or running is not deployed.
- **3b. The change is live.** A green build is not proof: a deploy can succeed while the cluster still runs the old version.
  Probe something specific to this ticket, such as a new label or field. Say which probe you used.
  List recent builds of the same job. If someone deployed over you, say so.
- **3c. Known-broken areas.** Show warnings from a dated list of environment problems *before* verification starts.
  Ask the user to confirm the list is still current.
- **3d. Error-tracker baseline.** Record the start time. Only errors raised after it are attributed to the ticket.

### Phase 4 — Verify

Walk the checklist one criterion at a time. Do not batch: a wrong assumption on criterion 1 usually invalidates criterion 2.
A criterion passes only when all its items hold.

## Resume

If a run file exists and phases are not `pending`, show the table and ask where to resume.
When the user names a different environment than the run file, reset deploy, verify and results.
No result from one environment transfers to another.
