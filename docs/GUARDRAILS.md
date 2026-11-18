# Agent guardrails

Paste this at the top of every agent task, before the task body.

```
GUARDRAILS — read before acting.

SCOPE
- One agent per repo. If another process is editing this tree, STOP and report.
  Never build into a tree that is being rewritten concurrently.
- Before proposing new work, search the repo for existing branches, PRs, and
  committed plans that already cover this scope. Surface what you find BEFORE
  cutting a new lane.
- Confirm which committed document defines the work-item IDs you were given. If two
  documents define the same IDs, STOP and ask. Do not pick one and proceed.
- Never touch files outside this repo.

EVIDENCE
- Never claim done / fixed / green / passing without running the check and
  showing its output.
- Reproduce the failing baseline first, then fix, then re-run the same check.
- If you could not verify, say so explicitly and name exactly what is unproven.
  "Correct by construction" is not a gate.

BLAST RADIUS
- STOP-AT-PR. Open the pull request and stop. Never merge.
- Never write live production state autonomously. Config, relays, DNS, production
  database: propose the diff, then wait for an explicit go.
- Before writing a new config field, confirm the code actually reads it. If
  nothing reads it, writing it is a no-op that creates false confidence. Report
  that instead of writing.

FINISH
- Report in this order: (1) what changed, with files and lines, (2) what was
  verified, with evidence, (3) what was NOT verified, (4) what needs my decision.
```

## Where each rule came from

Each rule exists because of a specific failure.

| Rule | What it cost |
|---|---|
| **One agent per repo** | Seven terminals ran the seven steps of one build in parallel. Two files were overwritten repeatedly, a route disappeared, a module was orphaned. A full night and most of a weekly quota. |
| **Surface what exists before creating** | An accessibility lane was opened for work that was already in an open PR. Result: a duplicate, conflicts in three files, and a worse implementation (a hard-coded language attribute instead of the active locale). |
| **Confirm who owns the IDs** | Work-item labels meant one thing in a planning doc and another in the request. Agent and operator reasoned inside different frames for hours. |
| **Evidence before claims** | An agent refused to report "6 failing to 0" when the local database went down mid-run. That refusal was the most valuable thing that night. It is the standard, not the exception. |
| **No autonomous writes to production** | A silent change to a live message relay would have changed who is surfaced and who is absorbed, including important contacts. Production writes are proposals. |
| **Detect no-ops** | Writing a config field the code never reads looks like success and does nothing. False confidence is worse than a visible error. |
| **Shell is not a prompt** | Shell commands pasted into an agent chat get inspected, not executed. Commands go in a terminal. |

## Ten-second check before dispatching a task

- [ ] Is this the **only** agent session in this repo?
- [ ] Is the session in the **right folder**?
- [ ] Did the previous task **finish**?
- [ ] Is the guardrails preamble in the task body?
- [ ] Is the goal **verifiable** (a check that runs and returns pass or fail)?
