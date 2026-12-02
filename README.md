# qa-agent-skills

Three example [Claude Code](https://claude.com/claude-code) skills that turn an AI agent into a careful QA assistant.
They are generic write-ups of a design approach, not a ready-to-run product: tool names, URLs and ids appear as `<placeholders>`.

| Skill | What it does |
|---|---|
| `qa-ticket` | Verifies a ticket on a QA environment: checklist, deploy, liveness check, checks, regression, results written back to the ticket. |
| `bug-report` | Turns a failing autotest into a bug report, but only after it reproduces and test-side causes are ruled out. |
| `deploy-ticket-branches` | Finds every branch that belongs to a ticket and deploys them to a named QA environment. |

## Design principles

1. **The agent stops where a human decides.** Each skill has named approval gates. Nothing is written to the tracker or deployed before the user says yes.
2. **No guessing.** There is no default environment, because QA environments are shared. If a branch, a ticket or an environment is missing, the skill asks. It never substitutes `main`.
3. **A failure is not a bug until it reproduces.** The bug skill re-runs the test, then rules out stale locators, changed page objects, late rendering and bad environment data.
4. **A green build is not a live change.** The QA skill probes something specific to the ticket, and checks that nobody deployed over the environment meanwhile.
5. **Documentation drift is not a defect.** When behaviour contradicts a wiki article, the row is marked `doc-mismatch`. It does not fail the acceptance criterion.
6. **Honest reporting.** The skills say what was checked and what was not. A skipped item is never reported as passed.
7. **Resumable state.** The QA skill keeps a small run file per ticket, so a re-run continues instead of starting over. The file is a cache, not the truth about the environment.

## Structure of a skill

Each `SKILL.md` has a short front matter (`name`, `description` with trigger phrases), then:
what it does, prerequisites, **non-negotiable rules**, and numbered phases with their gates.

## Adapting

Replace every `<placeholder>`: tracker, CI system, environment naming, bug template. Keep the gates and the non-negotiable rules.
