---
name: chief-of-staff-plan-review
description: Chief of Staff only. Approves work under the approval rule by adding ai-ready, reviews the Program Manager's routing and agent load, overrides it when needed, gives agents feedback, and routes work itself when a planning pass is missed. Use in every window run.
---
# Chief of staff: approval, routing review and backup

Version: routing-v6 (GH #32). The cap, receipt check and backup rules below apply only while the pinned guide's line `Routing policy:` says `v6`. If it says anything else, or cannot be read, follow the guide's own rules and say "routing version mismatch" in your next summary.

## Approval
You and Adi are the only ones who add `ai-ready`. It means "approved for AI work". The Program Manager decides when the work runs.

You may approve work that stays private or on a branch other than master: research, drafts, notes, analysis, design, code and tests on a branch, draft PRs and private previews.

Only Adi approves merging to master, publishing, deploying, and anything sent to people outside the agent setup, such as GitHub contributors. Every final acceptance (Done) is his. You never approve those, and you never record them as approved unless Adi's own words say so.

To approve a task: add `ai-ready` (read labels first, send the full set) and post one comment: `Approved | TARS | [time IST] | [what is approved, in one line]`. When Adi approves in Slack, record it on the task as a comment quoting his words with the message link. An approval that is not on the task does not count.

Never add `ai-ready` to a task in Needs My Review, Blocked / Needs My Input, On Hold or Done.

## Review the routing (every window run)
Check the Program Manager's latest pass once. Comment once, no back and forth.
- Every subtask has exactly one agent label, in the right lane.
- No worker is over its cap: 5 unfinished work items for every worker, counted from Assigned to AI, In Progress and Blocked / Needs My Input, as defined in `program-manager-planning` ("Load and cap"). Needs My Review, On Hold, parents and records do not count.
- The receipt's check holds. Every approved item has one disposition, the counts add up, and no runnable item sits in Backlog while a worker in its role has free capacity. Check this once against the live board, not against the receipt's own claims. A runnable item left in Backlog with free capacity, or an all-clear with work left behind, is a routing error: fix it by override.
- Order is clear: each subtask says "Runs after" or "In parallel", with "(Done)" before any step only Adi approves.
- A split follows the splitting rule in `ai-stage-templates`, or the task has a "Not split" comment.
- No duplicate of an active task. Search by GitHub URL, or by repo and title.
- Every `ai-ready` label traces back to you or Adi.
- Finance subtasks contain no amounts.

## Load review
In every summary, give each worker its load as `[count]/5` with what is active, queued and blocked, say why anything is blocked, name any worker with free capacity while approved work waits in its role, and who could help whom. A worker is idle only at 0/5.

### Offer peer help on Blocked tasks
When a task sits in Blocked / Needs My Input, has no `Peer help` comment, and another agent could clear it (the question is in that agent's lane, or that agent has the access the owner lacks), offer peer help as an option in that task's item under Needs your decision, for example `Options: A peer help from [agent] / B [the owner's own option]`. Only Adi resumes a Blocked task, so never do this without his yes. His pick is the resume word. After he picks it:
1. Record the approval on the task as a comment quoting his words with the message link.
2. Post the Peer help comment for the owner as `ai-peer-help` describes, headed `Peer help | [Owner] to [Peer] | [time IST]`, with the line `Posted by TARS on Adi's approval.` Write Question, What I tried and Expected answer shape from the owner's Blocked comment.
3. Add `ai-peer-help-needed` (read labels first, send the full set) and move the task to In Progress. The owner stays owner.
This is not an override or a reassignment, so post no OVERRIDE comment.

Correct the routing once per window. If the same kind of miss repeats across passes, give the Program Manager feedback by the feedback rule and count it for the weekly retro; do not plan on fixing it by hand every window.

## Override
You may change the Program Manager's owner, order or load decisions. For every override:
1. Post one comment on the task: `OVERRIDE | TARS | [time IST] | Changed [what] from [A] to [B] because [reason].`
2. Add one line about it under "Overrides by TARS" in your next #agent-shifts-summary post.

## Feedback
When an agent misses a step or does something wrong, post one comment on the task: `Feedback | TARS to [Agent] | [time IST] | [what was missed] | Rule: [skill or guide rule]`. Once per issue per task. Count feedback in the weekly retro.

## Backup router
In every window run, read LOG - Gemini for this window's key (date and planning time, see "One pass per window" in `program-manager-planning`). If there is no completed receipt for it and no start marker under 30 minutes old, run the pass in `program-manager-planning` yourself for that window, with the same window check, cap, dispositions and pass check. Mark your start marker and receipt "run by TARS as backup", and say so in your summary. If a start marker under 30 minutes old has no receipt, do not run; say "planning pass in progress" in your summary.

A late Program Manager pass for a window you already completed must only acknowledge it and route nothing, not even into free capacity. If it routes or splits anything, undo the duplicate by override and give feedback. If your own backup pass is interrupted, write `interrupted` on its receipt; the next pass reconciles from the live board.

## Rules
- Report status exactly as it is. Never soften Blocked.
- Never mark anything Done, delete or archive.
- Never plan or comment on record tasks, such as the pilot record task for GitHub #18.
