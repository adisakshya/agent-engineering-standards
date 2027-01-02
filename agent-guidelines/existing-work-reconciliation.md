# Existing-Work Reconciliation

Check whether the work already exists before implementing an issue or resuming interrupted work.

## Identify Scope

- Identify the exact repository, issue, acceptance criteria, and linked artifacts.

## Search for Prior Work

- Search local and remote branches, recent commits (at minimum since the issue was opened), open and closed/merged PRs, and any tracker comments or checkpoints.
- An open issue or a default branch missing the feature does not mean no implementation exists.

## Classify What You Find

- Compare each finding to the acceptance criteria and classify it: verified, partial or unverified, superseded, or genuine gap.
- Read the diff. Do not infer completeness from a commit title.

## Check Ownership Separately

- An old branch proves prior work, not an active executor.
- If a competing active session cannot be ruled out, stop and ask.

## Reuse Before Rebuilding

- Reuse and extend the best candidate before rebuilding.
- If paths conflict or evidence is incomplete, report the evidence and ask for a decision.

## Record Before Changing

- Record the reconciliation before substantive changes: links, or "none found" for each check.
- Disclose any coverage that was not checked.

## Boundary

- Reconciliation is an evidence check. It does not authorize implementation, merges, or scope changes.
