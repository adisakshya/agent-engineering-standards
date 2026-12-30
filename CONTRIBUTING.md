# Contributing

Directives for adding or changing rules in this repository. The audience is agents.

## Writing rules

- Write concise, actionable directives. No explanatory prose.
- Encode judgment as explicit steps: what to check, and when to ask versus assume. Do not use persona or trait wording such as "be thorough" or "be careful".
- Trace each rule to an observed failure. Link the issue or PR that motivated it in the PR description.
- Prefer the simpler option. Generalize only under real demand.
- Keep one source of truth per rule. The only deliberate duplicates are the blocks the README names as reproduced in the templates. Link to a rule instead of restating it.

## Public-repo hygiene

This repository is public. Never add:

- tracker, workspace, or project identifiers
- credentials or tokens
- private URLs

Before committing, search the diff for each of these. Replace anything found with a generic description.

## Changing this repository

Follow this repository's own standards:

1. Open or find an issue (`agent-guidelines/github/issues.md`).
2. Work on a branch (`agent-guidelines/github/branches.md`).
3. Commit per `agent-guidelines/github/commits.md`.
4. Open a PR with `Closes #N` (`agent-guidelines/github/pull-requests.md`).
