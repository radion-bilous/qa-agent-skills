---
name: deploy-ticket-branches
description: >
  Deploy all branches that belong to a ticket (and its sub-tasks) to a named QA environment.
  Resolves ticket → merge requests → source branches → deploy jobs, shows the plan, and queues
  the builds after confirmation. The environment must be named: there is no default.
---

# `deploy <TICKET> to <env>`

**What it does:** collects the ticket and its sub-tasks, finds their merge requests and source branches,
maps each repository to its CI deploy job, shows a plan, and after the user's yes queues the deploys and reports status.

## Setup

The scripts read credentials from environment variables (for example `TRACKER_URL`, `TRACKER_TOKEN`, `CI_URL`, `CI_TOKEN`).
Keep them in your own user settings. Never commit them. If one is empty, stop and say which one is missing.

## Defaults

- **Environment: none.** The user must name it. QA environments are shared, and a guessed default silently overwrites a colleague's deploy.
- **Scope:** the parent ticket and every direct sub-task, unless the user restricts it.
- Skip sub-tasks that rarely have deployable branches (documentation, test-only).

## Pipeline

1. Collect the ticket and sub-tasks.
2. Collect merge request links, then resolve each source branch. Branch names vary, so match the ticket id as a substring.
3. Match each repository to its deploy job from a maintained mapping table. Add new mappings when you discover them.
4. **Show the plan** (ticket, branch, deploy job) and wait for explicit confirmation.
5. Trigger the builds in parallel and capture each build id and link.
6. Poll the builds and report a final table: ticket, branch, job, state, status, link.

## Guardrails

| Risk | Rule |
|---|---|
| No branch found | Ask the user. Do not guess. |
| A branch never built in that job | Confirm the branch is pushed. |
| Several services match | Show the candidates. The user picks. |
| Wrong environment | Check that the environment number matches the deploy job. |

**Stop and ask if you are about to:**
- queue a build without showing the plan;
- deploy to an environment the user did not name in this request;
- deploy `main` because a branch was not found. Never do this.
