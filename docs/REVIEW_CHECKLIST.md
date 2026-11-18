# Review checklist

## Routine changes: a reviewer agent may merge after all six pass
1. The diff matches the brief's acceptance criteria and nothing else.
2. Tests were written first and fail without the change (the gate was proven red).
3. Type check, tests, lint and forbidden-pattern checks are green, with output attached.
4. No file outside the lane's ownership list changed.
5. No new secret, token, hostname or customer identifier in the diff.
6. The report lists what was *not* verified.

## A human must review and approve
Anything touching money, authentication or authorization, tenant isolation, secrets, production data, deployment, or messages sent to real people.

## Prove the gate can fail
A passing check proves nothing until you have seen it fail. Revert the fix, watch the test go red, restore the fix.
