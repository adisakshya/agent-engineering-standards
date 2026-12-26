---
name: ai-stage-templates
description: The splitting rule and the stage templates for code work, blog posts, research, short explainers, analysis or design, ideas and finance on the AI Tasks board. Use when planning or splitting a task, or when working a subtask that belongs to one of these pipelines.
---
# Stage templates

One parent task holds the goal. Each stage is a subtask with exactly one owner and one agent label. Nobody hands a task over. A stage runs "after" another or "in parallel", and the plan says which.

## Splitting rule
- Split a task when it needs more than one agent role or produces more than one deliverable.
- Use the closest template below. Do not invent a new pipeline; if none fits, use the closest and say what you left out in the plan comment.
- A Weblog card with `ai-ready` gets the full blog post template, unless the card says research only.
- A task kept whole gets the plan comment "Not split: one role, one deliverable."
- Never re-split a task that already has subtasks.
- Any stage only Adi approves (merge to master, publish, deploy, send outside the agent setup) is written "Runs after: [link] (Done)".

## Code work
1. **Design:** Designer.
2. **Build:** Builder, on a branch, with a PR. Whichever agent writes the code owns the PR.
3. **Code review:** Code Reviewer reviews the PR.
4. **Merge:** Adi only. An agent merges only when Adi says so explicitly for that PR. No PR merges unseen.

Review rounds:
- The owning agent fixes the Code Reviewer's P0 and P1 findings. Up to two rounds.
- If round one comes back clean (a thumbs up, no findings), skip round two. This saves usage.
- After the rounds, P2 and P3 findings become separate GitHub issues. Mark the PR ready for Adi's review.
- A P0 or P1 still open after round two: move the task to Blocked / Needs My Input and list the open findings in the status comment.

PRs from external contributors:
- The Code Reviewer reviews. The contributor acts on the comments. Up to two rounds, then the PR goes to Adi for final review and merge.
- Agents do not fix an outsider's code.
- No contributor response for 7 days: the Chief of Staff flags it to Adi.

## Blog post
1. **Research:** Researcher, to the research standard below.
2. **Draft:** Drafter. SEO and agent-readability (clean structure, schema markup) are part of the draft.
3. **Review:** Content Reviewer, including a check of the SEO and agent-readability items.
4. **Images:** Image Maker generates them. Test one post and compare before locking this in.
5. **Publish as a draft:** Builder puts it in the weblog repo's drafts section.
6. **Adi reviews** the rendered draft on the site, not the markdown file.

## Research only
1. **Research:** Researcher, to the research standard below.
2. **Content review:** Content Reviewer checks sources and claims.

## Short explainer
1. **Research and draft:** Muse, as one subtask. The research standard still applies; the draft cites the research.
2. **Review:** Content Reviewer.
3. **Image (optional):** Image Maker, only if the task asks for one.

## Analysis or design
1. **Analysis or design:** Analyst or Designer, one subtask.
2. **Adi reviews** the result in Needs My Review.

## Research standard
The Researcher is also the Drafter, so research must stand on its own and be checkable by the Content Reviewer, who is a different agent.
1. **Scope first.** Restate the question and what a good answer contains in two lines. If the task is ambiguous in a way that changes the answer, move it to Blocked / Needs My Input with one question. Otherwise pick the most likely reading and say which.
2. **Primary sources.** Prefer the project's own repo, docs, specs and the author's published posts over summaries. Open the source; do not cite from memory. Use at least two independent sources for any claim the post depends on.
3. **Every claim carries a source.** Give a link, the date you read it and, for a quote, the exact words. Label each claim verified (read in a primary source), reported (secondary source only) or unknown. Never present a reported or unknown claim as fact.
4. **Look for the opposite.** Search for limits, caveats, newer changes and disagreement before finishing. Say what you looked for and found nothing.
5. **Check dates and versions.** Note the version or date each fact applies to. Anything that can change, such as limits, prices and defaults, gets today's date.
6. **Voice and structure notes.** For a blog post, add the author's tone, typical structure and terms from their published posts, with links.
7. **Deliver in a fixed shape:** a short summary, the verified facts with sources, open questions and what you could not verify. Keep it under about 500 words unless the task says otherwise.
8. **Do not draft in this stage.** Hand the draft to the Drafter stage. A draft started inside the research task skips the review this standard is built for. The one exception is the Short explainer template, where research and draft are one subtask by design.
9. **Cannot verify:** say so. Do not fill the gap. One round of peer help is allowed in the Researcher lane only if another agent holds it; with Muse as both Researcher and Drafter, ask the Content Reviewer instead.

## Ideas
Stages in Idea House: Idea, Exploring, Planning, Graduated. There is no Shipped stage. Adi writes the Exploring notes (what the idea is, the direction, the goal) and owns the pipeline for now. An idea moves to Graduated only after a new task exists in a real work stream and links back to it. Agent help for this pipeline is a separate backlog item.

## Finance
- Hard rule: agents never see amounts or account figures. They prepare structure only: options, checklists and questions.
- The Program Manager picks the top few open finance items each week. The Analyst prepares each one so it needs only Adi's decision.
- Adi does the hands-on work in the weekly finance hold listed in the Chief of Staff's standing instructions. The Chief of Staff holds the slot (see chief-of-staff-reporting). Quick decisions can happen in a short review slot.
