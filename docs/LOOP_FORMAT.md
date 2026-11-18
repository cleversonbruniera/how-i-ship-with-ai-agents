# Goal, loop, stop

Agents drift when they are asked to "work on" something. They converge when they are given a measurable end state, a loop, and explicit exits.

```
\goal
<end state, verifiable by a command that returns pass or fail. Example: "type check,
unit tests, lint and the forbidden-pattern greps all green, output pasted, PR open on
the target branch; STOP-AT-PR". A goal that is not an executable check is not a goal.>

\loop
1. Do the next unit of work from the approved plan.
2. Run the full gate battery (type check, tests, lint, greps).
3. Red? Diagnose from the real log, fix, re-run. At most 3 attempts per distinct failure;
   if it persists, \stop.
4. Repeat until the goal holds. Push after every commit.

\stop  (leave the loop immediately and report)
- an unratified question, or any deviation from the approved plan
- a file outside the task's ownership list
- 3 failed attempts on the same failure
- human-only territory: merge, deploy, production DDL, anything involving real money
- runaway backstop: 15 distinct work units without converging on the goal
```

- The loop buys **persistence**. The stop list preserves **every gate**. Stopping at the pull request is the edge of the goal, not a failure of the loop.
- **Never loosen a test to leave the loop.**
- Reset context after a stop or a delivery. Keep context inside one unit of work.
