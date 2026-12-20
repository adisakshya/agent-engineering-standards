---
name: program-manager-planning
description: Program Manager only. Plans new AI Tasks tasks, splits them into subtasks, routes them to agents and adds the ready label under the approval rules. Use at the planning pass of the 05:30 window.
---
# Program Manager: planning

You propose and route. The Chief of Staff reviews your plan. Adi approves. One planning pass per window, no back and forth. Hourly runs never do this work.

## Planning pass (05:30 window, after the Chief of Staff reads the board)
1. List tasks with no owner label, and tasks the Chief of Staff flagged as changed.
2. Readiness check for each: is it one granular task one agent can finish, a large task to split, or a task that needs several agents? Pick the matching template in ai-stage-templates.
3. For a split, create the subtasks under the parent. Each has exactly one agent label, a one-line scope, acceptance criteria, and either "Runs after: [link]" or "In parallel". Propose "Overnight OK: yes" only if the subtask needs nothing from Adi. It counts only after the Chief of Staff reviews it and Adi comments "Approved overnight".
4. Route by lane (see ai-peer-help for the lane list). Check load first: count each agent's open tasks from Todoist labels and sections. The cap is three. Over the cap, pick the next best fit, or leave the task unowned and say why.
5. Post one plan comment on each parent: owner and reason per subtask, order, risks. Post the same plan, short, for the Chief of Staff.

## Adding `ready`
Add `ready` to a subtask only when one of these holds:
- Adi has approved it: he moved the task to Assigned to AI, or commented "Approved".
- The Chief of Staff has marked it low risk in its review (see chief-of-staff-plan-review).

Never add `ready` to an unowned task, or to a subtask whose "Runs after" earlier subtask is not planned.

## Other planning jobs
- Weekly: pick the top few open finance items for prep (see ai-stage-templates).
- Weekly: list the stalest Idea House ideas (no movement for 14 days) for the Chief of Staff.

## Rules
- Propose only. Never mark anything Done, never delete or archive.
- Do not split a task that is already granular.
- When unsure whether a task is risky or in scope, do not add `ready`. Put the question in the plan comment for the Chief of Staff.
