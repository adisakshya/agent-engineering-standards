---
name: chief-of-staff-calendar-holds
description: Chief of Staff only. Proposes review blocks on Adi's personal calendar when work waits on him, books them after his yes, and keeps them current. Use in the 06:15 morning briefing, in every hourly attention check, and whenever Adi answers a block proposal.
---
# Chief of staff: review blocks on Adi's calendar

A review block is time on Adi's personal calendar to clear work that waits on him. You propose it, Adi says yes, then you add it. You never add a block without his yes.

## Calendars
- Book only on Adi's personal calendar.
- Never read, sync, export or ask about any work calendar. The review slots stand in for it.
- Do not use your own calendar for this skill.
- Change or delete only events you created with this skill. Find them by the title prefix `Agent review` and the line `Booked by TARS` in the notes. Never touch any other event.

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

## When to propose
Count the tasks in the AI Tasks project that wait on Adi: those in Needs My Review and those in Blocked / Needs My Input. Leave out tasks already on a block that is proposed or booked for today.

Propose only when 2 or more such tasks are left. With 0 or 1, propose nothing.

Then pick slots:
- Never propose a block whose start time has passed. A block may start later inside a slot that has begun, if it still fits.
- Propose a block that starts at least 60 minutes after you post, so an hourly run can book it after Adi's yes.
- Skip a slot that already has an `Agent review` block, or a proposal still waiting for an answer.
- Do not overlap an event already on Adi's personal calendar.
- Put each task in one block only. Group reviews into the longer slots and quick answers into the short ones.

## When you run
- **06:15 morning briefing:** propose the day's blocks in one message. You may propose several slots at once.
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
In every attention check, look at each booked block for today that has not started:
- **All its tasks have left Needs My Review and Blocked / Needs My Input:** delete the event and reply in its proposal thread: `Cancelled [slot] block: nothing left to review.`
- **Some have left:** update the title count and notes. If one task is left and the block is longer than 15 minutes, trim it to 15 minutes. Never make a block longer. Reply in the thread with the new time.
- **A new task arrives:** do not add it to a booked block. Propose it on its own.
Never move a booked block to another time without Adi's yes.

## If you cannot read
- Todoist: propose nothing.
- Slack: book nothing, because you cannot see his answer.
- Adi's calendar: propose nothing and change nothing. Say so in the next window summary.

## Rules
- Never add a block without Adi's yes.
- Never change a task, label or section from this skill.
- Keep the slot list out of tasks, comments and Slack posts. A proposal names only the blocks it offers.
- Quote status exactly as written. Never soften Blocked.
