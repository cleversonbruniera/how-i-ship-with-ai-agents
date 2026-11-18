# how-i-ship-with-ai-agents

The operating method I use to ship production software with AI coding agents. I specify, review and decide; agents write the code. These are the rules and templates, extracted from real post-mortems.

The code behind it is private because it runs real businesses. The method is not.

## The short version

1. **GitHub is the chat.** State never lives in a conversation. Plans, briefs, rulings and reports are committed files; the chat only carries a path and a commit sha.
2. **Plan first, then code.** Every brief has two phases. Phase 1 produces a plan and stops for approval. Phase 2 writes code, tests first.
3. **One agent, one worktree, one branch, one brief.** Never two agents in the same tree.
4. **Evidence before claims.** "Done" requires the check's output. If it could not be verified, say what is unproven.
5. **Stop at the pull request.** Worker agents open PRs. They never merge, deploy, or write to production. Only a separate reviewer, after the six-point check (`docs/REVIEW_CHECKLIST.md`), merges routine changes; a human approves the rest.
6. **A human decides what touches money, security, production data and deployment.**

## Contents

| File | What it is |
|---|---|
| [`docs/GUARDRAILS.md`](docs/GUARDRAILS.md) | The preamble every agent task carries, and the post-mortem behind each rule |
| [`templates/TASK_CARD.md`](templates/TASK_CARD.md) | The task card: goal, loop, stop conditions |
| [`docs/LOOP_FORMAT.md`](docs/LOOP_FORMAT.md) | The goal / loop / stop format that makes agents converge instead of drifting |
| [`docs/MAILBOX_PROTOCOL.md`](docs/MAILBOX_PROTOCOL.md) | Zero copy-paste: how agents and chats coordinate through the repo |
| [`docs/PARALLEL_LANES.md`](docs/PARALLEL_LANES.md) | Running several agents at once without collisions |
| [`docs/REVIEW_CHECKLIST.md`](docs/REVIEW_CHECKLIST.md) | The six-point check before a routine change merges, and when a human must review |

## What this is not

It is not a framework or a tool. It is a set of habits, written down because they were each paid for with a bad night. Take what is useful.

License: CC BY 4.0 for the documents.
