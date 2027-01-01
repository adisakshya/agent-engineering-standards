# AI Tasks operating model

Skills for a multi-agent setup where a Todoist project (AI Tasks) is the ledger and Slack is the hub. Agents hold roles, report only in Todoist, and one Chief of Staff agent posts summaries to Slack. Rules, rhythm and hard limits live in the skills under `skills/`. The role-to-tool mapping is in `skills/roster.md`.

Status: pilot. Hourly polls and scheduled runs act only while the pinned guide's `Scheduled execution:` line says ON (#15, #18). Ready-to-paste prompts are in `scheduled-prompts.md`. The skills name a real task board, labels and Slack channels; making them generic is tracked in #19.

## Which role gets which skills

| Role | Skills |
|---|---|
| Every role | `todoist-protocol`, `status-comment-format`, `ai-peer-help`, `ai-stage-templates` |
| Program Manager | the four above, plus `program-manager-planning` |
| Chief of Staff | the four above, plus `chief-of-staff-plan-review`, `chief-of-staff-daily-briefing`, `chief-of-staff-weekly-retro`, `chief-of-staff-reporting`, `chief-of-staff-calendar-holds`, `chief-of-staff-todoist-triage` |

Roles without a plan or review job (Researcher, Designer, Builder, Analyst, Code Reviewer, Content Reviewer, Drafter, Image Maker) take only the four shared skills.

## Install

1. In each tool, install the skills for its role natively, using that tool's own skill or custom-instruction mechanism. Each skill is a folder with a `SKILL.md`.
2. Add the line in `bootstrap.md` to the tool's standing instructions.
3. Do not install a skill the role does not need. A narrower set keeps each agent inside its lane.

## Update

- Change a skill in this repo by pull request. A person merges; agents do not.
- Each tool re-checks this repo on the schedule in the bootstrap line and reinstalls any skill that changed.
- A change to the roster also changes the roster line in the pinned guide in Todoist.
- A skill that changes shared policy carries a `Version:` line (for example `routing-v6`). The pinned guide's `Routing policy:` line says which version is live. A new version takes effect only after every affected tool has it installed and Adi changes that line; until then agents follow the guide.
