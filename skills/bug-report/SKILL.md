---
name: bug-report
description: >
  Turn a failed autotest into a bug report. Re-runs the test to confirm the failure reproduces,
  rules out test-side causes, collects evidence, checks for duplicates, drafts the report, and
  creates it after approval. Use when a request pairs a failing test with a bug or ticket verb.
---

# `/bug-report "<test name>"` — failed test → bug

**What it does:** re-runs the test, decides whether the failure is a product defect or a test-side problem,
assembles the evidence, drafts the report, and creates it only after the user approves the draft.
It refuses to file anything it could not reproduce.

## Non-negotiable rules

1. **One approval gate: the draft.** Nothing is created, attached or edited in the tracker before approval.
2. **A failure is not a bug until it reproduces.** A pass on re-run ends the skill with a "flaky" verdict and no ticket.
3. **Rule out test-side causes first.** A stale locator, a changed page object, a missing fixture and bad environment data
   all look identical to a product defect in the report.
4. **Everything written to the tracker is in one language (English).** Translate UI labels. Chat stays in the user's language.
5. **Never invent steps.** Reproduction steps come from what the test actually does. Read the test and its page objects.
6. **Ask for the environment** when the request does not name it. A bug filed against the wrong environment is noise.

## Phases

**0. Resolve the target.** No input: re-run the last failed tests. A name: run by title (escape regex characters).
A spec path, with or without a line. A CI build id: read its failed tests, then re-run them locally.

**1. Reproduce.** Run with tracing on, so a trace exists even if the local config drifted. Collect, per failing test:
title, `file:line`, error message and top of the stack (the *failure signature*), screenshot, video and trace paths.

| Re-run result | Verdict |
|---|---|
| passed | flaky: report it, file nothing, offer three more runs |
| failed with the same signature | reproducible: continue |
| failed with a different signature | timing, not a defect: say so |

**2. Rule out test-side causes.** Mandatory. Report each as *ruled out* or *the cause*.
1. Did the test change? Check recent history of the test and its page objects.
2. Did the markup change under a stable test? Reproduce by hand and read the DOM.
3. Is the element really absent, or only late or hidden? Cross-check the page snapshot with the screenshot.
4. Is it environment or data? Check whether the test passes on another environment.

**3. Assemble evidence.** Screenshot, test-account credentials when the flow registers a customer,
environment and exact URL, and numbered reproduction steps.

**4. Check duplicates.** Search by component and symptom, not by test name. Ask before filing a second bug.

**5. Draft.** Title `[<Area>] <what is broken>`. Body: Summary, Steps to reproduce, Actual result, Expected result,
and a collapsed block with test name, spec, environment and error. Several failures with one root cause become one bug.
Present the draft and stop. This is the gate.

**6. Create.** After approval: create the bug, attach the screenshot, then re-read the ticket to confirm the fields applied.
If the attachment is rejected, say so plainly and give the path. Never drop evidence silently.
