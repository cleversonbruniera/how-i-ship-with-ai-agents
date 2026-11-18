# Parallel lanes

Parallel agents are a throughput multiplier only if they cannot collide.

- **1 terminal = 1 lane = 1 worktree = 1 branch = 1 brief.**
- Each branch is cut from a **pinned, reported commit sha**, not "latest".
- Every plan carries a **file-ownership matrix**. Disjoint files run in parallel. Any shared file becomes a serial track; whoever lands second rebases and re-verifies the neighbor's invariants.
- **Push after every commit.** Nothing counts as done until it is pushed.
- **Stop at the PR.** Pull requests merge serially, one at a time, with the page reloaded between merges (mergeability is computed lazily; each merge invalidates its siblings).
- Read-only audits run in a detached worktree at a pinned sha.
- Search before you cut a lane: an existing branch or PR may already cover the scope.
