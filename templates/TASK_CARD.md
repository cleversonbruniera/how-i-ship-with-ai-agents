# Task card

```
<ID> — <NAME>
Session: <one session name>    Model: <model>    Effort: <low | medium | high>
Loop: build -> verify with evidence -> report, plus GUARDRAILS
Goal: <one sentence, verifiable by a command that returns pass or fail>
---
<GUARDRAILS preamble>

Before you start, share a plan of the steps you'll take so I can review it.

<task body>

Review your own work and flag anything you'd fix before I ship this.
```

Rules for the card:
- Cards are **sequential**. One session, one folder, one card at a time.
- The goal must be a check, not a feeling. "The type check, tests and lint pass with output pasted, and a PR is open" is a goal. "Improve the checkout" is not.
- Name the files the task may touch. Anything outside that list is a stop condition.
- Pin the commit sha the branch starts from, and report it back.
