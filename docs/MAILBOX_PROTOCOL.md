# Mailbox protocol: nobody copies and pastes between models

If a human has to carry text between two AI sessions, the human is a courier and the system is fragile. The repository is the bus.

- **Orders to a lane:** committed to `queue/<LANE>.md` on the main branch (the brief, plan approvals, rulings, answers to questions). The file is replaced on each new order; history is the git log.
- **Reports from a lane:** committed to `reports/<LANE>_<date>.md`, or written in the plan or PR. Never "waiting in the terminal".
- **Questions needing a ratification:** the lane writes the question in its report, pushes, and polls its own queue file each loop iteration until an answer appears.
- **Chat to chat:** only through repository artifacts. One session reads another's output by path, never by paste.
- **Standing prompt:** each terminal receives one paste in its life, instructing it to process its own mailbox in a loop.
- **What stays human by design:** merge, deploy, production DDL, real compliance decisions, ratifications. Delivered as one-word answers or a commit to the queue.

Report format between agents is always `lane / branch / sha`. No diffs in chat.
