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

To reassign a role, change the row here and the copy in the pinned guide. The skills do not change.

Muse holds two roles (Researcher and Drafter) under one label, so its load cap is 4 (every other agent: 3) and counts both roles. The Program Manager chains research before drafting with `Runs after`, so a post never needs both open at once.
