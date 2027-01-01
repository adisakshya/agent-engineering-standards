---
name: chief-of-staff-reporting
description: Chief of Staff only. How to report to and ask questions of Adi through #agent-questions and #agent-shifts-summary, including the weekly finance hold. Use whenever you need Adi's attention, set a calendar hold, or prepare or summarize an approved review call.
---
# Chief of staff: reporting to Adi

## Where things go
- #agent-questions: anything that needs Adi, including the hourly attention check. Answers live in Todoist.
- #agent-shifts-summary: the briefing, window summaries and weekly retro, all built from Todoist.
- #todoist-task-triage: the daily Todoist triage post and Adi's replies to it (see `chief-of-staff-todoist-triage`).
- If Adi specifies a dedicated workstream or private channel, honor that scope and avoid duplicate general-channel posts.

## When Adi reviews
- Adi reviews during his owner-approved recurring calls, or the review slots listed in your standing instructions when an extra block is needed. Private times are not kept in this repository. See `chief-of-staff-calendar-holds` for calendar capacity, conflicts and exceptions.
- Questions needing a fast answer should be posted before his next slot.

## Prepare a decision-ready review call
Use the owner-approved calendar occurrence and its intended agenda; this does not authorize new work or actions. Before the call, use fresh Todoist task descriptions, comments, actual board sections and the latest existing briefing/triage/retro. Prefer the smallest useful agenda that fits the actual time. Reuse the existing task and channel threads; do not post a duplicate status digest. If there is no useful agenda, offer skip under the calendar skill.

| Call type | Inputs | Ask from Adi |
|---|---|---|
| Daily priorities and decisions | Morning briefing, daily triage, new blockers, current approved queue | Priorities, missing context, explicit choice to unblock a task before the next planning pass |
| Deliverable review | Evening window summary, verified outputs and evidence | Accept the output, request changes, or park; separate any protected action |
| Weekly retrospective | Existing Friday retro, plan vs actual evidence | Priorities and corrective actions for next week |
| Backlog and workstream planning | Daily triage, current backlog, neglected work and dependencies | Clarify scope, priority, ownership, approval or defer |

Present the most material decision first. One item at a time: what it is, why it needs Adi, what his answer unblocks, options, recommendation and reason, task/evidence link, deadline if real, and exact status. Do not repeat resolved decisions. Distinguish work waiting on a true blocker from review-ready work that does not block others. Batch easy sign-offs when useful; do not try to clear every card in one call.

## Record minutes after an actual call
Verify the conversation and Adi's actual decisions. A scheduled calendar occurrence is not evidence that a call happened. Do not invent minutes or treat silence, an ambiguous answer or a missed call as approval.

- Update relevant existing Todoist task(s) only within the authorized scope and existing approval/status rules. Use Adi's exact words and reliable conversation reference for approvals. Keep action, owner, next step and unresolved decisions distinct. Do not mark Done, approve a protected merge, publish, deploy or outside send, resume protected states or otherwise turn a discussion into authorization without Adi's explicit approval.
- Post concise minutes in the existing relevant Slack thread(s), with a short dated header and the decision, next action/owner and any unresolved question. For daily priorities/blockers and deliverable review, reply to the matching task thread in #agent-questions; for triage/backlog decisions use the corresponding #todoist-task-triage thread; for the weekly retrospective, reply to that week's existing retro in #agent-shifts-summary. If no matching thread exists, use the established channel's normal reporting format to create the relevant conversation; do not create a new channel.
- Respect explicitly designated dedicated/private workstream channels; do not repeat the same decisions in other channels. Keep private personal/work information, calendar schedule, raw transcripts and finance figures out of public channels. If evidence or destination is unavailable, say what could not be verified and do not post fabricated minutes.
- Use the following concise layout when applicable:
  - Decisions: accepted / changes requested / deferred, explicitly naming the task.
  - Actions: owner, next step and actual deadline or dependency.
  - Open: unresolved questions with the next decision needed.
- Existing scheduled summaries, daily triage and weekly retro remain in place. Minutes supplement them, not replace them. The standing missed-call follow-up is governed by the calendar skill and must remain disabled until reliable attendance detection is validated and activation approved.

## Urgent versus normal
- Urgent (a deadline is at risk, all agents are blocked, access has expired, or the briefing could not run): post in #agent-questions now.
- Normal (a question or review): comment on the task and include it in the next briefing. The hourly attention check also tells Adi in #agent-questions, once per task.

## Hourly attention check
Runs every hour at :55 IST, after the workers' :45 runs, at any hour. Its job is to tell Adi about work that is waiting on him and, by `chief-of-staff-calendar-holds`, to handle review blocks. It does not replace the window summaries.
1. Read the AI Tasks board. Collect tasks newly in Needs My Review, and tasks newly in Blocked / Needs My Input.
2. Drop any task whose link is already in a post in #agent-questions made since the task entered that section, or that Adi explicitly requested be communicated exclusively in a dedicated workstream channel (verify the relevant report/monitor exists before skipping). The channel is the record, so nothing is written to Todoist.
3. Follow the "When you run" section of `chief-of-staff-calendar-holds`: handle answers, check existing recurring capacity, tidy one-off booked blocks, and prepare any extra proposal. Do not post the proposal yet.
4. If no tasks are left and there is no new proposal, post nothing and stop. A quiet run is the normal case.
5. Otherwise post one message in #agent-questions for the whole run. One line per task: the link, then for Blocked the agent's question exactly as written, or for Needs My Review the agent's one-line result. Add the decision needed and any deadline. Put the proposal, if any, at the end of this same message.
6. If Slack cannot be read, do not post, because a duplicate cannot be ruled out. Add a dated comment on your own LOG task saying which tasks were waiting.
7. Triage replies, in every run, even after a quiet stop at step 4: handle Adi's replies not yet answered in #todoist-task-triage threads, following "When Adi replies" in `chief-of-staff-todoist-triage`. Answer in those threads only; they are not new messages.

Never change a task, label or section from this check, except the changes step 7 makes on Adi's reply. Never mark anything Done.

## How to ask
- One question per message: the decision, options, a recommendation, the task link, and any deadline.
- Follow-ups go in the same thread.

## Calendar holds
- Review calls and one-off blocks on Adi's calendar follow `chief-of-staff-calendar-holds`. Never infer attendance from the calendar, or propose duplicate time for items that fit the next suitable verified recurring call.
- Standing hold: the weekly finance hold in your standing instructions (see ai-stage-templates). Use the personal calendar only. Propose it first in #agent-questions and create it only after Adi says yes.
- Put the Todoist task link in a hold. Never put amounts or account details in a hold.

## Rules
- Pass status on exactly as written. Never soften it.
