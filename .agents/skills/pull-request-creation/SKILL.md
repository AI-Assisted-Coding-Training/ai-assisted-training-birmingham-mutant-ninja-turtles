---
name: pull-request-creation
description: Prepare and create GitHub pull requests from the current branch. Use when the user asks to open, create, or prepare a pull request.
---

# Pull Request Creation

Help the user prepare and open a clear, reviewable GitHub pull request for work in the current repository.

## Core Rules

1. **Inspect before acting.** Read the repository guidance and inspect the current branch, working tree, commits, diff, and relevant tests before preparing a PR.
2. **Preserve user work.** Never discard or overwrite user changes. Do not stage, commit, amend, rebase, or force-push unless the user explicitly asks.
3. **Be accurate.** Base the title and description on the actual changes and test results. Do not claim tests passed unless they were run successfully.
4. **Approval before external writes.** Before pushing commits or creating/updating a GitHub PR, show the target repository and base branch, the proposed title and full description, and any commits to be pushed. Ask the user to type `approve`; stop and wait. Do not perform those writes until they explicitly reply `approve`.
5. **Use the repository's existing conventions.** Check for a PR template and follow it. Do not invent issue links or mark a PR as draft/ready without user direction when that choice is unclear.

## Workflow

### 1. Preflight

- Read applicable `AGENTS.md` instructions and check for a pull request template.
- Confirm the repository and remote, current branch, and configured default branch.
- Inspect `git status`, the branch's commits relative to the base, and the complete relevant diff.
- Check for an existing PR for the current branch to avoid creating a duplicate.
- If the current branch is the default branch, the repository or base cannot be established, or there is no committed work to propose, explain the blocker and ask how the user wants to proceed.

### 2. Review and validate

- Summarize the changes from the diff and relevant commits; flag unrelated or unexpected changes before proceeding.
- Run the smallest relevant tests or checks when practical. Report failures and do not describe an unverified result as passing.
- If the working tree has uncommitted changes, explain that they are not part of the PR yet. Do not commit them without an explicit request.

### 3. Prepare the proposal

- Draft a concise, descriptive title and a body that covers the problem or context, the changes, and validation performed.
- Follow the repository's PR template, if present.
- Include issue references only when supported by the user's request or repository context.
- Ask whether the PR should be a draft if the user's intent is unclear.

### 4. Obtain approval and create

- Show the complete proposed PR title and description, target repository and base branch, and the exact commits that would be pushed.
- Ask the user to type `approve` before pushing or creating/updating the PR. Approval applies only to the actions and content shown.
- After approval, push the current branch if needed and create the PR using the repository's established tooling (prefer `gh` when available).
- Do not force-push. If a push or PR operation fails, report the error and stop rather than silently changing the plan.

### 5. Verify and report

- Confirm the PR exists and retrieve its URL, title, base/head branches, and draft status.
- Report the PR link, a short summary, and the validation results. If creation could not be verified, say so plainly.
