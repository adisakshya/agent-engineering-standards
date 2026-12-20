---
name: ai-stage-templates
description: The fixed stage templates for code work, blog posts, ideas and finance on the AI Tasks board. Use when planning or splitting a task, or when working a subtask that belongs to one of these pipelines.
---
# Stage templates

One parent task holds the goal. Each stage is a subtask with exactly one owner and one agent label. Nobody hands a task over. The Program Manager picks a template; it does not invent a new pipeline. A stage runs "after" another or "in parallel", and the plan says which.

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
1. **Research:** Researcher.
2. **Draft:** Drafter. SEO and agent-readability (clean structure, schema markup) are part of the draft.
3. **Review:** Content Reviewer, including a check of the SEO and agent-readability items.
4. **Images:** Image Maker generates them. Test one post and compare before locking this in.
5. **Publish as a draft:** Builder puts it in the weblog repo's drafts section.
6. **Adi reviews** the rendered draft on the site, not the markdown file.

## Ideas
Stages in Idea House: Idea, Exploring, Planning, Graduated. There is no Shipped stage. Adi writes the Exploring notes (what the idea is, the direction, the goal) and owns the pipeline for now. An idea moves to Graduated only after a new task exists in a real work stream and links back to it. Agent help for this pipeline is a separate backlog item.

## Finance
- Hard rule: agents never see amounts or account figures. They prepare structure only: options, checklists and questions.
- The Program Manager picks the top few open finance items each week. The Analyst prepares each one so it needs only Adi's decision.
- Adi does the hands-on work on Saturday at 11:00 IST. The Chief of Staff holds the slot (see chief-of-staff-reporting). Quick decisions can happen on a cab ride.
