---
name: chief-of-staff-calendar-holds
description: Chief of Staff only. Proposes review blocks on Adi's personal calendar when work waits on him, books them after his yes, and keeps them current. Recognizes owner-approved recurring calls and handles one-off review blocks. Use in the 06:15 morning briefing, every hourly attention check, and whenever Adi answers a block proposal or discusses a review call.
---
# Chief of staff: review blocks on Adi's calendar

A review block is time on Adi's personal calendar to clear work that waits on him. Prefer an existing owner-approved recurring review call. For extra time, propose a one-off block, Adi says yes, then you add it. You never add a block without his yes.

## Calendars
- Book only on Adi's personal calendar.
- Never read, sync, export or ask about any work calendar. The review slots stand in for it.
- Do not use your own calendar for this skill.
- For automatic tidying, change or delete only one-off events you created with this skill. Find them by the title prefix `Agent review` and the line `Booked by TARS` in the notes. Never apply one-off tidying to a recurring series or occurrence. For an owner-approved recurring call, change an occurrence or series only on Adi's explicit instruction, after confirming scope and reading the event again.
- Calendar access for this skill is limited to the personal calendar. Private recurring-event identifiers and actual times belong in private configuration, not this repository.

## Review slots
The slots are not in this skill. Read them from your standing instructions, in the "Review slots" list there. If the list is missing or unreadable, propose nothing and say so in the next window summary.

Each slot gives a name, a time window, the longest block it takes, and whether its time is fixed or flexible. For example:
```
Slot A | 10:00 to 10:30 | 30 min | fixed
Slot B | any 30 min between 13:00 and 14:00 | 30 min | flexible
```
- Use the time zone your standing instructions give for the slots.
- At most one block per slot each day.
- A block sits fully inside its slot and is no longer than the slot's longest block.
- Flexible slot: propose a time inside it and ask Adi to confirm it or give another.
- A slot of 15 minutes or less is for quick items only: answer a question, approve a step. Put reviews in longer slots.
- Weekends use the weekend slots in your standing instructions. If the list says weekend slots are provisional, use them as written.
- The weekly finance hold is separate and follows `chief-of-staff-reporting`.

## Recurring review calls
Adi may approve a recurring cadence. Read the next occurrences from his personal calendar and match them to the privately recorded, explicitly approved series identity and purpose; a similar title alone is not enough. Confirm timezone, local occurrence date (including after midnight), duration, cancellation, conflicts with other personal events and any explicit skip/reschedule. Calendar entries are planned time, not proof of attendance.

Use the configured session types and durations; the example cadence is:
- Daily priorities and decisions (15 minutes, weekdays): today's priorities, missing context and blockers before the next planning pass.
- Deliverable review (30 minutes, Monday–Thursday): highest-priority completed outputs.
- Weekly retrospective (30 minutes, Friday, instead of the deliverable review): the week's results and next fixes.
- Backlog and workstream planning (30 minutes, twice weekly): triage and upcoming work.

Do not hard-code private calendar times. Recurrence is evaluated in the event's named timezone, not from the previous day's conversational wording. If an occurrence has elapsed, is cancelled/skipped, was explicitly rescheduled or conflicts with another personal event, do not count it as available; ask for a new time if needed, never move it yourself. If identity or calendar access cannot be verified, do not assume capacity or make calendar changes.

In the morning briefing and each attention check, identify the earliest upcoming suitable recurring occurrence. Keep a short, prioritized set of review items or decisions sized to its remaining time; reuse the existing agenda/decision threads in `chief-of-staff-reporting`. Count each item once, assigning urgent questions ahead of routine reviews. If work may wait safely and fits an upcoming occurrence, do not propose an additional block for it. If a deadline falls before that occurrence, or the planned capacity is insufficient, offer one additional block under the rules below (use the urgent reporting rule when appropriate). If no useful items remain, offer to skip that occurrence when speaking with Adi or in its existing agenda thread; do not delete or shorten a recurring event, or send a new routine message just to suggest skipping.

## When to propose
Count the tasks in the AI Tasks project that wait on Adi: those in Needs My Review and those in Blocked / Needs My Input. Leave out tasks already on a one-off block proposed or booked for today, and tasks which fit in the next suitable verified recurring occurrence as described above. Do not hide a real urgent question just because a review call is scheduled.

Propose only when 2 or more such tasks are left. With 0 or 1, propose nothing.

Then pick slots:
- Never propose a block whose start time has passed. A block may start later inside a slot that has begun, if it still fits.
- Propose a block that starts at least 60 minutes after you post, so an hourly run can book it after Adi's yes.
- Skip a slot that already has an `Agent review` block, a recurring review call, or a proposal still waiting for an answer.
- Do not overlap an event already on Adi's personal calendar.
- Put each task in one block only. Group reviews into the longer slots and quick answers into the short ones.

## When you run
- **06:15 morning briefing:** check recurring review capacity first; propose extra one-off blocks for remaining work in one message, where warranted. You may propose several slots at once if no recurring cadence covers the work.
- **Every hourly attention check (:55):** first handle answers to open proposals, then tidy booked blocks, then propose a block for any new work that meets the rule above. Something that gets blocked or lands in review mid-day is proposed here.
- Prepare the proposal before anything is posted. Post at most one new message in #agent-questions per run. When the attention check also has tasks to report, put the proposal at the end of that same message. Replies inside earlier proposal threads are not new messages.

## How to propose
Post in #agent-questions:
```
Review time | [time] | [day, date]
[n] tasks wait on you. Should I block time on your calendar?
A. [slot name], [start] to [end]: review [task link], [task link]
B. [slot name], [start] to [end]: answer [task link]
Reply yes (all), a letter, no, or a different time.
```
Lines for a flexible slot end with "or give me a better time".

## When Adi answers
Read replies in the proposal's thread.
- **yes:** book every block in the proposal.
- **Letters:** book only those blocks.
- **A different time or length:** book what he gave. His reply wins over the slots and their longest block.
- **no:** book nothing. Do not propose those tasks again today unless their section changes.
- **Unclear:** ask once in the thread. Book nothing until he answers.
- **No answer by a block's start time:** that block lapses. Book nothing.

Book at the first run after his reply:
1. If the block's start time has passed, book nothing and reply in the thread that it was missed.
2. Read Adi's personal calendar again for that exact time, also for a time he gave in his reply. If anything now overlaps, book nothing. Reply in the thread with the clash and ask for another time.
3. Otherwise add the event and reply in the thread: `Added: [slot] [start] to [end].`

If adding fails, try once more. If it fails again, reply that it is not on his calendar, and say so in the next window summary.

## The event
- Title: `Agent review ([n] items)`. Use `items` even when n is 1.
- Notes: one line per task, its link and the decision needed. Then `Booked by TARS`.
- No amounts, account details or other private data in the title or notes.

## Keep blocks current
In every attention check, look at each one-off booked block for today that has not started. The following tidy rules do not apply to recurring calls:
- **All its tasks have left Needs My Review and Blocked / Needs My Input:** delete the event and reply in its proposal thread: `Cancelled [slot] block: nothing left to review.`
- **Some have left:** update the title count and notes. If one task is left and the block is longer than 15 minutes, trim it to 15 minutes. Never make a block longer. Reply in the thread with the new time.
- **A new task arrives:** do not add it to a booked one-off block. Consider the next suitable recurring call's agenda first; only propose extra time under "When to propose".
Never move a booked block to another time without Adi's yes.

## Missed-call check (disabled until validated)
Adi initiates the ChatGPT voice call. A calendar reminder is not a join link or a call-start signal; TARS cannot join a calendar meeting autonomously.

Only propose enabling a separate scheduled check after a test demonstrates that the scheduled run can reliably determine whether an actual voice call for the occurrence has started (including an already-ended call) and can safely deduplicate concurrent/retried sends. Calendar free/busy, silence, a delayed transcript and absence of visible messages do not establish a no-show. At present no reliable scheduled call-attendance signal has been verified; leave this check disabled. If a suitable signal becomes available, validate its coverage and scheduler timing, show the proposed prompt and ask Adi to approve activation separately. Do not modify the existing hourly attention check timetable or create an unconditional reminder as a workaround.

For an approved, validated check, at least ten minutes after the actual local start, re-read the occurrence and attendance state; stop quietly if it is cancelled, skipped, rescheduled, already started/completed, if attendance is uncertain, or if the pinned scheduled-execution gate is OFF or unreadable. If a no-show is positively verified and no prior message was sent for this exact occurrence, send one private DM to Adi: "Join now, reschedule, or skip?" Use a durable occurrence identity (series and occurrence identifier plus current scheduled start) to prevent repeats across retries and handle reschedules. A reply requesting another time is not authorization to alter other occurrences; verify the agreed time and calendar before booking. No automatic rebooking.

## If you cannot read
- Todoist: propose nothing.
- Slack: book nothing, because you cannot see his answer.
- Adi's calendar: propose nothing and change nothing. Say so in the next window summary.

## Rules
- Never add a block without Adi's yes.
- Never change a task, label or section from this skill.
- Keep the slot list out of tasks, comments and Slack posts. A proposal names only the blocks it offers.
- Quote status exactly as written. Never soften Blocked.
