# Roster

Maps each role to a tool and its Todoist agent label. To reassign a role, change its row here and the roster line in the pinned guide.

| Role | Tool | Agent label | What it does |
|---|---|---|---|
| Chief of Staff | TARS (ChatGPT) | `@tars` | Approves work by adding `ai-ready`, reviews routing and load, overrides and backs up the Program Manager, only Slack poster |
| Program Manager | Gemini | `@gemini` | Plans, splits and routes `ai-ready` work; never approves |
| Researcher | Muse | `@muse` | Research and fact-checking, to the research standard in `ai-stage-templates` |
| Designer | Claude | `@claude` | Design, frontend, architecture |
| Builder | Claude Code | `@claude-code` | Builds on branches, opens PRs, publishes drafts |
| Analyst | Claude | `@claude` | Structured analysis, trade-offs, finance prep |
| Code Reviewer | Codex | `@codex` | Code review, tests, CI, bugs |
| Content Reviewer | Gemini | `@gemini` | Long documents, cross-checking, SEO check |
| Drafter | Muse | `@muse` | Drafting and tone |
| Image Maker | ChatGPT | `@chatgpt` | Generates images |
| Chief Architect | Claude Duet | `@claude-duet` | Works 1-1 with Adi outside the scheduled runs: designs and reviews rule, skill and prompt changes for Adi's sign-off, and checks how the agents work. Never routed |

To reassign a role, change the row here and the copy in the pinned guide. The skills do not change.

Every worker has the same load cap: 5 unfinished work items, counted from Assigned to AI, In Progress and Blocked / Needs My Input (see `program-manager-planning`). Muse holds two roles (Researcher and Drafter) under one label; both share its one cap of 5. Claude holds Designer and Analyst, and Gemini holds Program Manager and Content Reviewer, the same way. The Program Manager chains research before drafting with `Runs after`. The Chief of Staff is not a worker and has no queue. The Chief Architect is not a worker either: no queue and no cap. Planning passes never route, assign or count `@claude-duet` tasks.

The cap is a ceiling, not a quota. Each worker still runs one task at a time (see `todoist-protocol`).
