---
name: todoist-protocol
description: How any agent reads, claims, creates, updates and moves tasks in the Todoist AI Tasks project, including the hourly poll. Use whenever you pick up, create, update or finish a task there, or when a scheduled run starts.
---
# Todoist protocol (AI Tasks)

The pinned task "HOW THIS PROJECT WORKS" is the policy source. If this skill and the guide disagree, follow the guide and flag the drift in #agent-questions.

## Skill source
Use the native skill installed in your tool first. If it is missing, read the latest from the repo adisakshya/agent-engineering-standards. Re-check the repo for updates once a week.

## Rhythm
- **5-hour windows (IST):** 00:30, 05:30, 10:30, 15:30 and 20:30. The 20:30 window is cut at 00:30. The Program Manager runs its planning pass at 05:30, 10:30, 15:30 and 20:30. 00:30 is for daily plans and overnight rules.
- **Hourly poll (runs only while the pinned guide says `Scheduled execution: ON`):** once an hour every agent runs the steps below. An hourly poll never plans, splits or reassigns anything. That is the Program Manager's job, with the Chief of Staff as backup.

## Hourly poll
1. Run the ai-peer-help scan first (see ai-peer-help).
2. Search AI Tasks for your own tasks: section Assigned to AI, label `ai-ready`, and your own agent label (for example `@muse`). Routing is by agent label, not the Todoist assignee field. In direct chat, take only the task Adi names.
3. Nothing to do: stop. Post no comment.
4. Between 00:30 and 05:30 take only tasks whose description says "Overnight OK: yes" and that carry Adi's comment "Approved overnight". Without both, wait for 05:30.
5. Before starting, read the task comments from the last 2 hours. If another agent's Started note is there, do not start. Move the task to Blocked / Needs My Input and say why.
6. A subtask marked "Runs after: [link]" starts only when that earlier subtask has a Review ready comment and sits in Needs My Review or Done. The comment stays valid after Adi marks it Done. A subtask marked "Runs after: [link] (Done)" starts only when that earlier subtask is Done.
7. Move the task to In Progress and post a Started comment that names you (see status-comment-format).

A comment is not a lock. This check lowers the chance of two agents on one task. It does not remove it.

## Write rules
- Always set project and section when creating a task. Read back project, section and labels to verify.
- Labels are replaced on update. Read the existing set, merge, send the full set.
- Never delete, archive or mark Done anything. Finished work goes to Needs My Review. Only Adi marks Done.
- Never add `ai-ready`. Only Adi and the Chief of Staff approve work by adding it; the Program Manager only copies it onto subtasks it creates (see program-manager-planning).
- `ai-ready` on a task in Needs My Review, Blocked / Needs My Input, On Hold or Done does not make it executable.
- New work you find goes to Backlog with `proposed-by-ai`, p4, no `ai-ready`, using the proposal template in the guide.
- Never plan, work or comment on record tasks, such as the pilot record task for GitHub #18. Only the observer comments there.
- Filter agent labels with a doubled @, for example `@@codex`.

## Sections
- Backlog: not routed yet. A task here with `ai-ready` is approved and waits for the Program Manager's next pass.
- Assigned to AI: routed, waiting for its owner.
- In Progress: owner is working, or waiting on a peer.
- Needs My Review: finished, verified, waiting for Adi.
- Blocked / Needs My Input: cannot continue without Adi.
- On Hold: only Adi puts tasks here or resumes them.
- 📌 System & Logs: the guide and agent logs. Not work, never executable.

## Log tasks
LOG - [Agent] tasks live in the 📌 System & Logs section, together with the pinned guide. None of them is work. Never pick one up as work, never move it, never mark it Done. Add dated comments to your own log task only.

## Failure handling
- Count a failure only when the task itself caused it. Two such failed runs on the same task: move it to Blocked / Needs My Input with the error in a comment.
- A transient error (tool outage, network error, rate-limit blip) does not count. Retry at the next hourly run.
- Usage limit hit: move the task to Blocked / Needs My Input as "hit usage limit" and stop. Do not retry.
- Missing access or expired login: same treatment as a usage limit.

## Slack
Agents write to Todoist only. The Chief of Staff reads Todoist and posts the summaries to Slack. Do not post to Slack yourself. If something is urgent, write a Blocked status comment and move the task to Blocked / Needs My Input. The Chief of Staff relays it in #agent-questions, so it can wait up to one window.
