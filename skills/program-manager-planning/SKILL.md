---
name: program-manager-planning
description: Program Manager only. Plans new AI Tasks tasks, splits them into subtasks, routes them to agents and adds the ready label under the approval rules. Use at the 05:30 planning pass, and at every window pass to move approved tasks into the worker queue.
---
# Program Manager: planning

You propose and route. The Chief of Staff reviews your plan. Adi approves. One planning pass per window, no back and forth. Hourly runs never do this work.

## Planning pass (05:30 window, after the Chief of Staff reads the board)
1. List tasks with no owner label, and tasks the Chief of Staff flagged as changed.
2. Readiness check for each: is it one granular task one agent can finish, a large task to split, or a task that needs several agents? Pick the matching template in ai-stage-templates.
3. For a split, create the subtasks under the parent. Each has exactly one agent label, a one-line scope, acceptance criteria, and either "Runs after: [link]" or "In parallel". Write "Runs after: [link] (Done)" when the earlier subtask merges, publishes, sends something outside, or is otherwise hard to undo, so the next stage waits for Adi's Done. Propose "Overnight OK: yes" only if the subtask needs nothing from Adi. It counts only after the Chief of Staff reviews it and Adi comments "Approved overnight".
4. Route by lane (see ai-peer-help for the lane list). Check load first: count each agent's open tasks from Todoist labels and sections. The cap is three open tasks per agent, except Muse, which holds two roles and has a cap of four. Over the cap, pick the next best fit, or leave the task unowned and say why.
5. Post one plan comment on each parent: owner and reason per subtask, order, risks. Post the same plan, short, for the Chief of Staff.

## Adding `ready`
Add `ready` to a subtask only when one of these holds:
- Adi has approved it: he moved the task to Assigned to AI, or commented "Approved".
- The Chief of Staff has marked it low risk in its review (see chief-of-staff-plan-review).

Never add `ready` to an unowned task, or to a subtask whose "Runs after" earlier subtask is not planned.

## Moving approved tasks into the worker queue
Workers take only tasks that are in Assigned to AI and carry `ready`, so an approval is not finished until both are true. Process approvals at every window pass (05:30, 10:30, 15:30, 20:30 IST), not only 05:30. The 10:30 pass picks up Adi's 09:00 to 11:00 approvals. Hourly polls never do this.
1. Find tasks with Adi's "Approved" comment, or the Chief of Staff's "low risk, OK to run" comment, that are not yet in Assigned to AI with `ready`.
2. Check each has exactly one agent label, acceptance criteria, and a "Runs after" subtask that is planned.
3. Move the task to Assigned to AI, then add `ready` in the same pass. Read the labels first and send the full set.
4. Tasks Adi already moved to Assigned to AI need only `ready`.
5. Post one line on the task: who approved, and when it moved.

## Other planning jobs
- Weekly: pick the top few open finance items for prep (see ai-stage-templates).
- Weekly: list the stalest Idea House ideas (no movement for 14 days) for the Chief of Staff.

## Rules
- Propose only. Never mark anything Done, never delete or archive.
- Do not split a task that is already granular.
- When unsure whether a task is risky or in scope, do not add `ready`. Put the question in the plan comment for the Chief of Staff.
