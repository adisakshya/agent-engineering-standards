---
name: todoist-protocol
description: How any agent reads, claims, creates, updates and moves tasks in the Todoist AI Tasks project, including the hourly poll. Use whenever you pick up, create, update or finish a task there, or when a scheduled run starts.
---
# Todoist protocol (AI Tasks)

The pinned task "HOW THIS PROJECT WORKS" is the policy source. If this skill and the guide disagree, follow the guide and flag the drift in #agent-questions.

## Skill source
Use the native skill installed in your tool first. If it is missing, read the latest from the repo adisakshya/agent-engineering-standards. Re-check the repo for updates once a week.

## Version
Version: routing-v6 (GH #32). The run loop below applies only while the pinned guide's line `Routing policy:` says `v6`. If it says anything else, or cannot be read, take at most one task per run, follow the guide's own rules, and add "routing version mismatch: guide says [value], skill says v6" to your daily plan entry.

## Rhythm
- **5-hour windows (IST):** 00:30, 05:30, 10:30, 15:30 and 20:30. The 20:30 window is cut at 00:30. The Program Manager runs its planning pass at 05:30, 10:30, 15:30 and 20:30. 00:30 is for daily plans and overnight rules.
- **Hourly poll (runs only while the pinned guide says `Scheduled execution: ON`):** once an hour every agent runs the steps below. An hourly poll never plans, splits or reassigns anything. That is the Program Manager's job, with the Chief of Staff as backup.
- **Queue:** the Program Manager may give you up to 5 unfinished tasks (Assigned to AI, In Progress and Blocked together). You still work them one at a time.

## Hourly poll
This loop is for scheduled runs only. In direct chat, take only the task Adi names: run the checks in steps 5 and 6 on it, work it (steps 8 to 10), and stop. Do not resume or start any other task in that chat, and do not go round the loop.

Note the time the run started. That is the start of your run budget (see "Run budget").

**Start of run (once):**
1. Run the ai-peer-help scan first (see ai-peer-help).
2. Look for a run of yours that may still be going. If one of your tasks is In Progress and its newest status comment is your own Started or Working note from less than 50 minutes ago, an earlier run may still be working on it. Do not start or resume anything. Stop. Post no comment. A later run checks again. A Working note that says the task waits on a peer does not count here.
3. Resume first, best first by priority. Your tasks to resume are those In Progress with an Interrupted checkpoint, with `ai-peer-answer-ready`, or with a Started or Working note older than 50 minutes and nothing after it. Each one must pass the checks in step 5 before you resume it, exactly as a new task would, including the overnight rule. One that fails stays In Progress with its checkpoint; do not work it, and look at the next. For one that passes, post a Working comment that names you and says you are resuming (so another run of yours sees it at step 2), check the real state (branch, commits, PR, document) against the checkpoint, then work it from step 9. When none is left to resume, go to step 4.

**Pick the next task (repeat from here):**
4. Search AI Tasks for your own tasks: section Assigned to AI, label `ai-ready`, and your own agent label (for example `@muse`). Routing is by agent label, not the Todoist assignee field. Take the best by priority, then due date, then age, among tasks that pass steps 5 and 6. Skip a task that fails them and look at the next one. A skipped task stays where it is.
5. **Checks for each task:**
   - Approval and scope: `ai-ready` is on it and its scope is clear (see the pinned guide, P0.2).
   - Between 00:30 and 05:30 take only tasks whose description says "Overnight OK: yes" and that carry Adi's comment "Approved overnight". This holds for every task, the second and later ones too. Without both, leave it for 05:30.
   - A subtask marked "Runs after: [link]" starts only when that earlier subtask has a Review ready comment and sits in Needs My Review or Done. The comment stays valid after Adi marks it Done. A subtask marked "Runs after: [link] (Done)" starts only when that earlier subtask is Done.
   - You have the access it needs. If you already know you do not (for example a missing-access block on the same repo earlier in this run), skip it.
   - No other active work writes to the same branch.
6. Before starting, read the task comments from the last 2 hours. If another agent's Started note is there, do not start. Move the task to Blocked / Needs My Input and say why, then go back to step 4.
7. Nothing passes: stop. If this run did nothing at all, post no comment.

**Work it:**
8. Move the task to In Progress and post a Started comment that names you (see status-comment-format).
9. Work only this task, with the skills it needs. Test and record evidence. Save checkpoints as you go.
10. Record the outcome: Review ready and move to Needs My Review, or Blocked / Input needed and move to Blocked / Needs My Input, or Interrupted with a checkpoint and leave it in In Progress. Never mark Done. If you asked for peer help, leave the task In Progress with a Working note saying it waits on the peer; it does not stop you taking other work.
11. Drop what you assumed for that task. Before the next one, read its description, comments and links fresh, and load the skills it needs. Do not carry over a branch, a file, a decision or a "this is approved" from the task you just finished.

**Go again or stop:**
12. Go back to step 3 in the same run when all of these hold: the pinned guide still says `Scheduled execution: ON`; enough run budget is left (see "Run budget"); you have not hit a usage limit or lost access to a tool every remaining task needs; and step 2 still finds no other live run of yours.
13. Otherwise stop. If you stop with work started but not finished, post an Interrupted comment with a Resume / Checkpoint block and leave the task in In Progress. Leave the rest of your queue where it is. The next run picks it up.

A comment is not a lock. These checks lower the chance of two agents, or two of your own runs, on one task. They do not remove it.

## Run budget
- Minutes count from the moment the run started.
- Start a new task only before minute 20, or later if you can finish and record it before minute 40.
- Stop working by minute 40. Use the time left before the next hourly poll to post your outcome or checkpoint and check that it saved.
- If your tool ends runs sooner or cannot keep working after one task, use its limit instead, and take one task per run if you cannot safely do more. Never run into your next scheduled poll.
- One task at a time, always. Never work two tasks at once, and never start a second session or run to work in parallel.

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
- Usage limit hit: move the task to Blocked / Needs My Input as "hit usage limit" and stop the run. Do not retry, and do not start other tasks in this run. The rest of your queue stays where it is.
- Missing access or expired login: if read-only evidence from another agent that can reach the source would let you go on, ask that agent for peer help first (see `ai-peer-help`) and leave the task In Progress. Otherwise, or once that round ends without settling it, move the task to Blocked / Needs My Input with one comment naming the access. Go on with other tasks that do not need that access. If every remaining task needs it, stop the run.
- A task in Blocked / Needs My Input waits for Adi's answer. Never retry it, in this run or a later one, until he answers.

## Slack
Agents write to Todoist only. The Chief of Staff reads Todoist and posts the summaries to Slack. Do not post to Slack yourself. If something is urgent, write a Blocked status comment and move the task to Blocked / Needs My Input. The Chief of Staff relays it in #agent-questions, so it can wait up to one window.
