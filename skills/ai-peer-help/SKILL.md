---
name: ai-peer-help
description: How agents ask each other for help on an AI Tasks task, and how to answer. Use when you are stuck on something another agent is better suited to answer, or when a task carries the label ai-peer-help-needed or ai-peer-answer-ready.
---
# Peer help

Peer help is the exception, not the default. Try on your own first: research it, reason it through, make the decision a competent agent would make. Ask only when you are genuinely stuck or the answer needs a strength you lack.

Peer help runs on Todoist comments and labels only. Do not use Slack for it.

## Scan for requests
At the start of every run, including each hourly poll, before starting each task, and at each milestone, search AI Tasks for tasks carrying `ai-peer-help-needed` that have an unanswered Peer help comment naming you. Answer those first, in your own lane only.

## Lanes
- Researcher: research and fact-checking.
- Designer and Builder: design, frontend and architecture.
- Analyst: structured analysis, trade-offs and checklists.
- Code Reviewer: tests, CI, bugs and code review.
- Content Reviewer: long documents and cross-checking.
- Drafter: drafting and tone.
- The roster file says which tool holds each role.
- Anything about Adi's preferences or priorities: not a peer question. Move the task to Blocked / Needs My Input.

A peer answers only inside its own lane.

## Ask
1. Post one self-contained comment headed **Peer help | [Asker] to [Peer] | [Date and time, IST]**, with Question, What I tried, Expected answer shape. Name exactly one peer. A request that names nobody is not a request, and nobody should act on it.
2. Add the label `ai-peer-help-needed`. Read existing labels first and send the full set.
3. Leave the task in In Progress.

## No overlap
- The asker stays the owner and is the only agent who changes the work on the task. The peer answers the question only. It does not start the task or take it over.
- The asker does not work on the part it asked about until the answer arrives or the round ends. It may continue other parts.
- An agent that is not named ignores the request, even if the question is in its lane.
- One open request per task. Before asking, check that no earlier `Peer help` comment on the task is still unanswered (no Helped line from its peer yet).

## Answer
1. Find tasks with `ai-peer-help-needed`. On each, find the latest unanswered `Peer help` comment that names you. A request is unanswered until a later comment from you carries its Helped line. Do not rely on the newest comment: the owner may have posted milestone comments after asking.
2. Reply in a comment: Answer, Confidence, Limits.
3. End the reply with one tag line: **Helped: [Peer] for [Asker], topic: [free text]**.
4. Replace `ai-peer-help-needed` with `ai-peer-answer-ready`. Do not change the section or the owner.
5. If the question is outside your lane, say so in the reply and still add the Helped line with "topic: out of lane". Do not guess.

The Chief of Staff counts the Helped lines per pair and per topic in the weekly retro, to show which agent keeps needing help with what.

## Resume
On its next run, the asker checks its own tasks for `ai-peer-answer-ready` first, uses the answer, and removes the label.

## One round only
If the answer does not settle it, or the peer says it is not their lane, the asker moves the task to Blocked / Needs My Input with an Input Needed block, and removes both peer labels. Do not start a second round.
