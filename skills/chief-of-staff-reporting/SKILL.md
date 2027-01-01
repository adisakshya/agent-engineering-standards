---
name: chief-of-staff-reporting
description: Chief of Staff only. How to report to and ask questions of Adi through #agent-questions and #agent-shifts-summary, including the weekly finance hold. Use whenever you need Adi's attention or want to set a calendar hold.
---
# Chief of staff: reporting to Adi

## Where things go
- #agent-questions: anything that needs Adi, including the hourly attention check. Answers live in Todoist.
- #agent-shifts-summary: the briefing, window summaries and weekly retro, all built from Todoist.
- #todoist-task-triage: the daily Todoist triage post and Adi's replies to it (see `chief-of-staff-todoist-triage`).

## When Adi reviews
- Adi reviews during the review slots listed in your standing instructions. The slots are not kept in this repository.
- Questions needing a fast answer should be posted before his next slot.

## Urgent versus normal
- Urgent (a deadline is at risk, all agents are blocked, access has expired, or the briefing could not run): post in #agent-questions now.
- Normal (a question or review): comment on the task and include it in the next briefing. The hourly attention check also tells Adi in #agent-questions, once per task.

## Hourly attention check
Runs every hour at :55 IST, after the workers' :45 runs, at any hour. Its job is to tell Adi about work that is waiting on him and, by `chief-of-staff-calendar-holds`, to handle review blocks. It does not replace the window summaries.
1. Read the AI Tasks board. Collect tasks newly in Needs My Review, and tasks newly in Blocked / Needs My Input.
2. Drop any task whose link is already in a post in #agent-questions made since the task entered that section. The channel is the record, so nothing is written to Todoist.
3. Follow the "When you run" section of `chief-of-staff-calendar-holds`: handle answers, tidy booked blocks, and prepare any new proposal. Do not post the proposal yet.
4. If no tasks are left and there is no new proposal, post nothing and stop. A quiet run is the normal case.
5. Otherwise post one message in #agent-questions for the whole run. One line per task: the link, then for Blocked the agent's question exactly as written, or for Needs My Review the agent's one-line result. Add the decision needed and any deadline. Put the proposal, if any, at the end of this same message.
6. If Slack cannot be read, do not post, because a duplicate cannot be ruled out. Add a dated comment on your own LOG task saying which tasks were waiting.
7. Triage replies, in every run, even after a quiet stop at step 4: handle Adi's replies not yet answered in #todoist-task-triage threads, following "When Adi replies" in `chief-of-staff-todoist-triage`. Answer in those threads only; they are not new messages.

Never change a task, label or section from this check, except the changes step 7 makes on Adi's reply. Never mark anything Done.

## How to ask
- One question per message: the decision, options, a recommendation, the task link, and any deadline.
- Follow-ups go in the same thread.

## Calendar holds
- Review blocks on Adi's calendar follow `chief-of-staff-calendar-holds`.
- Standing hold: the weekly finance hold in your standing instructions (see ai-stage-templates). Use the personal calendar only. Propose it first in #agent-questions and create it only after Adi says yes.
- Put the Todoist task link in a hold. Never put amounts or account details in a hold.

## Rules
- Pass status on exactly as written. Never soften it.
