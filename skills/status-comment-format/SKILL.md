---
name: status-comment-format
description: The standard status comment every agent posts on an AI Tasks task. Use whenever you start, progress, block, hand off, get interrupted on or finish a task.
---
# Status comment format

Post on start, milestone, status change, blocker, handoff, interruption or review-ready. Not for routine activity. Aim for 60 to 150 words.

**[STATUS] | [Agent] | [Date and time, IST]**

STATUS is one of: Started, Working, Blocked, Input needed, Review ready, Interrupted.

- **Outcome:** what was done or changed.
- **Validation:** each check as Pass, Fail or Not run, with the reason.
- **Evidence:** PR, commit or document link, or "None yet".
- **Pointer:** where this work can be resumed. If your tool has a session ID, write it. Otherwise write the chat or project name or the branch.
- **Next Steps:** next action and its owner.
- **Input Needed** (only if blocked): Decision, Options, Recommendation.
- **Resume / Checkpoint** (only if interrupted): Last verified, Remaining, Reference.

## Daily plan and weekly retro entries
Write these in the agent log task (LOG - [Agent], in the 📌 System & Logs section), not on work tasks. The Chief of Staff reads them.
- **Daily plan,** at your first run of the day (00:30 IST), so it is ready for the 05:30 briefing: tasks you will work, in order, each with its link; tasks you will skip and why.
- **Weekly retro,** in your last run on Friday before 20:30 IST: Completed, Slipped, Blocked, Peer help asked and answered, One improvement.

## Section mapping
- Input needed or Blocked: move to Blocked / Needs My Input.
- Review ready: move to Needs My Review.
- Never claim completion without verification. Say Not run when a check was not run.
- Every task you touch gets a status comment, even when you are stuck.
