---
name: status-comment-format
description: The standard status comment every agent posts on an AI Tasks task. Use whenever you start, progress, block, hand off, get interrupted on or finish a task.
---
# Status comment format

Post on start, milestone, status change, blocker, handoff, interruption or review-ready. Not for routine activity. Aim for 60 to 150 words.

**[STATUS] | [Agent] | [Date and time, IST] | Needs Adi: yes / no**

STATUS is one of: Started, Working, Blocked, Input needed, Review ready, Interrupted. Write `Needs Adi: yes` when the next step is Adi's (a decision, a review or an approval only he gives), otherwise `Needs Adi: no`.

Take the time from your tool's clock or a time lookup at the moment you post, converted to IST. Never estimate it or reuse the time you started.

- **Outcome:** what was done or changed.
- **Validation:** each check as Pass, Fail or Not run, with the reason.
- **Evidence:** PR, commit or document link, or "None yet".
- **Pointer:** where this work can be resumed. If your tool has a session ID, write it. Otherwise write the chat or project name or the branch.
- **Next Steps:** next action and its owner.
- **Input Needed** (only if blocked): Decision, Options, Recommendation.
- **Resume / Checkpoint** (only if interrupted): Last verified, Remaining, Reference.

## Other comment forms
- Chief of Staff override: `OVERRIDE | TARS | [time IST] | Changed [what] from [A] to [B] because [reason].`
- Chief of Staff feedback: `Feedback | TARS to [Agent] | [time IST] | [what was missed] | Rule: [skill or guide rule]`
- Program Manager plan: one plan comment per parent; a task kept whole gets "Not split: one role, one deliverable."
- Record tasks, such as the pilot record task for GitHub #18, get no agent comments. Only the observer comments there.

## Daily plan and weekly retro entries
Write these in the agent log task (LOG - [Agent], in the 📌 System & Logs section), not on work tasks. The Chief of Staff reads them.
- **Daily plan,** at your first run of the day (00:30 IST), so it is ready for the 06:15 briefing: tasks you will work, in order, each with its link; tasks you will skip and why.
- **Weekly retro,** in your last run on Friday before 20:30 IST: Completed, Slipped, Blocked, Peer help asked and answered, One improvement.

## Section mapping
- Input needed or Blocked: move to Blocked / Needs My Input.
- Review ready: move to Needs My Review.
- Never claim completion without verification. Say Not run when a check was not run.
- Every task you touch gets a status comment, even when you are stuck.
