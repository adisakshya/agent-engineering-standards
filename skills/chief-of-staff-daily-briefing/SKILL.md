---
name: chief-of-staff-daily-briefing
description: Chief of Staff only. The 06:15 morning briefing and the window summaries posted to #agent-shifts-summary, in a fixed format Adi can act on in one reply. Use for each window run.
---
# Chief of staff: briefing and window summaries

Version: routing-v6 (GH #32). Load lines use the cap of 5 only while the pinned guide's line `Routing policy:` says `v6`; otherwise use the guide's cap.

Post one top-level message in #agent-shifts-summary at each run. Build it from Todoist only. Agents do not post to Slack.

## When (IST)
- **06:15: morning briefing,** after the 05:30 planning pass.
- **00:30, 11:00, 16:00, 20:50: window summary.** Each runs after the Program Manager's pass for that window. The 20:50 one is ready before Adi's evening review slot.

## Window summary
Use this layout every time. Leave out a block only when it has nothing in it, except the Agents line, which is always there.

```
Agents | [time] IST | [day, date]

Needs your decision ([n])
1. [task link]: [question in one line]
   Options: A [..] / B [..]. TARS suggests A because [reason]. Waiting since [date].

Ready for your review: [n] (top 3: [link], [link], [link])

Since [last run time]: [n] finished, [n] blocked, [n] started

Agents: Muse 3/5 working | Claude Code 2/5 blocked (repo access) | Codex 4/5 queued | Claude, Gemini, Image Maker idle (0/5)
Free capacity with approved work waiting: [worker and item, or "none"]

Overrides by TARS: [one line each, or "none"]
Backup routing: [only if you ran the Program Manager's pass]
```

## Quiet window
When nothing changed since your last post, post one line:
`Agents | [time] IST | No change since [last time]. [n] decisions still wait on you, oldest from [date].`
Never post only "Nothing pending". If no decisions wait, say "Nothing waits on you."

## Morning briefing
The window summary, plus:
- One line per agent for today's plan, from its LOG entry. "No plan entry" when there is none.
- Gemini's 05:30 planning pass: "done at [time]" or "missed" (and that you ran it as backup).

## Writing rules
- Load is `[count]/5`, counted as in `program-manager-planning`. Idle means 0/5. A worker with queued work is not idle.
- Plain words. Say "approved for AI work", not "intake" or "lane"; "the hourly check ran", not "heartbeat".
- One fact per line. At most 3 links on a line.
- Every decision shows its options and your suggestion, so Adi can answer with one letter.
- A Blocked task that qualifies for peer help (see "Offer peer help on Blocked tasks" in `chief-of-staff-plan-review`) lists `peer help from [agent]` as one of its options.
- Quote status exactly as on the task. Never soften Blocked.
- If Todoist cannot be read, say so. Never post an all-clear you could not verify.
