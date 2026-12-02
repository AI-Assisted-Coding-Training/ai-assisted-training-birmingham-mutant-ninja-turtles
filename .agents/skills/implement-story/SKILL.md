---
name: implement-story
description: Implement a backlog Story end to end. Reads a GitHub Issue, resolves open questions with the user, writes an implementation plan for approval, builds it, verifies every Acceptance Criterion against the result, has a Gemini 4 Neon subagent review the code, addresses the findings and re-runs the tests, then checks the code in through the pull-request-enforcer skill. Use whenever the user wants to implement, build, pick up, develop or work on a ticket, story or issue (e.g. "implement #7", "pick up story 12").
---

# Implement Story

Take one refined Story from the backlog to a verified pull request.

```mermaid
flowchart LR
    A[1 Read ticket] --> B[2 Resolve doubts]
    B --> C[3 Plan]
    C -->|approve| D[4 Implement]
    D --> E[5 Verify ACs]
    E -->|fail| D
    E -->|all pass| R[6 Code review by Gemini 4 Neon subagent]
    R -->|findings fixed| E
    R -->|no open findings| F[7 Check in via PR enforcer]
    F -->|approve| G[PR opened]
```

## Core Rules

1. **One Story per run.** Epics and unrefined Draft Stories are not implementable. Send the user to the **backlog-assistant** skill to break down or refine them.
2. **The ticket is the source of truth.** Never change the scope or the Acceptance Criteria (ACs) yourself. If an AC is wrong, ambiguous or impossible, say so and suggest refining the ticket with **backlog-assistant**. Never edit the GitHub Issue from this skill.
3. **Facts are your job; decisions are the user's.** Look up anything you can find in the repository, the ticket, [AGENTS.md](../../../AGENTS.md) or [docs/api-contract.md](../../../docs/api-contract.md). Ask the user only for decisions.
4. **Two hard approval gates.** Stop and wait until the user types **`approve`**:
   - **Gate 1, the plan:** before writing any code or creating a branch.
   - **Gate 2, the check-in:** before any commit push, PR creation or other GitHub write.
   Any other reply is feedback. Apply it, show the update, and ask again.
5. **Respect the architecture rules in [AGENTS.md](../../../AGENTS.md).** Single HTML file, plain HTML/CSS/vanilla JavaScript, no frameworks, no build step, no `npm` dependencies, existing CSS custom properties, accessibility rules and reduced-motion support.
6. **Never push to `main` and never merge.** Work on a feature branch and open a PR. Merging is the team's decision.
7. **Never report an AC as passed without evidence.** An AC you could not verify is `⚠️ Not verified`, not `✅ Pass`.
8. **Independent code review before check-in.** A **Gemini 4 Neon** subagent reviews the change and only reports findings. The main agent (you) fixes them, then re-runs the full AC verification. Never skip the re-run after a fix.

---

## Step 1 — Read the Ticket

1. **Preflight** (read-only, run automatically):
   - Find `.backlog/config.json` (same discovery rules as **backlog-assistant**) to get the repository and project.
   - Check `gh --version` and `gh auth status`. If either fails, give the same plain-English setup steps as **backlog-assistant** and wait.
   - Check `git status`. If there are uncommitted changes, list them and ask whether to stash, commit or stop. Never discard them.
2. **Fetch the Issue** with `gh issue view <N> --json number,title,body,url,state,labels`. Save it to `.backlog/tickets/story-<N>-<slug>.md` (gitignored).
3. **Check readiness.** Stop and explain if any of these apply:
   - The Issue is closed.
   - It is an Epic, or a Story with no `## Acceptance Criteria` section. Suggest **backlog-assistant**.
   - It lists `Blocked by #M` and `#M` is still open. Show the blocker and ask whether to continue anyway.
4. **Read the context:** [AGENTS.md](../../../AGENTS.md), the files the Story touches (usually `docs/index.html`), [docs/api-contract.md](../../../docs/api-contract.md) if the Story involves the backend, and the Story's `Technical Notes` and `Testing Notes`.
5. Show a short summary: Story title, the AC list, and what you found in the code that matters.

## Step 2 — Resolve Doubts

Follow the **grilling** skill's interview style, scoped to this Story:

- Build the list of open questions: ambiguous ACs, missing UI details (layout, wording, states), edge cases, error handling, contract gaps, and conflicts with existing code.
- Answer every factual question yourself first. Only the remaining **decisions** go to the user.
- Ask in rounds. Number each question, give your recommended answer, and word it so "yes" accepts the recommendation. Ask everything that is unblocked in one round, then wait.
- Record each decision. It goes into the plan's **Decisions** section.
- If nothing is unclear, say so in one line and go to Step 3. Do not invent questions.

## Step 3 — Plan (Gate 1)

1. Write the plan to `.backlog/plans/story-<N>-<slug>.md` using [references/plan-template.md](references/plan-template.md).
2. Show the whole plan in chat.
3. Ask the user to type **`approve`** to start implementing. **Stop and wait.**

## Step 4 — Implement

1. Create the branch from an up-to-date base: `feature/<N>-<slug>` (or `fix/…` for bug-type work). Use lowercase letters, numbers and hyphens, as required by **pull-request-enforcer**.
2. Implement the plan step by step. Keep the changes limited to what the plan covers.
3. If you need to deviate from the approved plan (a new file, different approach, scope change), **stop**. Explain why, update the plan file, and get `approve` again before continuing.
4. Update directly related documentation (for example [README.md](../../../README.md) or [AGENTS.md](../../../AGENTS.md) if the "Current status" or conventions change).

## Step 5 — Verify the Acceptance Criteria

Follow [references/ac-verification.md](references/ac-verification.md).

- Check every AC against the running page and record evidence.
- Also run the standard checks from [AGENTS.md](../../../AGENTS.md): no console errors, mobile and desktop widths, reduced motion.
- **If any AC fails:** fix it and re-verify **all** ACs (not just the failed one). After 3 unsuccessful fix attempts on the same AC, stop and ask the user how to proceed.
- **If an AC cannot be verified** (for example the backend is down): mark it `⚠️ Not verified`, explain why, and ask whether to continue to check-in.
- Show the final verification report. Continue to Step 6 only when every AC is `✅ Pass`, or the user has explicitly accepted the `⚠️` items.

## Step 6 — Code Review (Gemini 4 Neon subagent)

Follow [references/code-review.md](references/code-review.md).

1. **Launch the reviewer.** Use the `task` tool with `agent_type: "code-review"` and `model: "gemini-4-neon"`, in sync mode. Use the prompt from the reference. The reviewer is read-only: it reports findings and never edits files. If Gemini 4 Neon is not available, stop and ask the user whether to use the default reviewer model or skip the review.
2. **Triage every finding** as `Fix`, `Reject` (with a concrete reason, such as a false positive or out of the Story's scope) or `Ask` (needs a user decision). Never silently drop a finding.
3. **Address the findings yourself.** You are the only one who edits code. Keep the fixes within the approved plan. If a fix would change scope or the approach, follow the deviation rule in Step 4.
4. **Re-run the tests.** After any fix, repeat Step 5 in full: **every** AC and every standard check, not just the area that changed.
5. **Re-review if needed.** If the fixes were more than trivial, run one more review round on the updated change. Stop after **2 review rounds**. Any findings still open go to the user to decide.
6. Show the review report: each finding, its severity, your decision and what changed. Continue to Step 7 only when no `Fix` or `Ask` findings remain open and the latest AC verification is all `✅ Pass`, or the user has accepted the `⚠️` items.

## Step 7 — Check In (Gate 2)

1. **Commit** on the feature branch. The message summarises the change and ends with `Refs #<N>`.
2. **Draft the PR:**
   - Title: the Story title.
   - Body: one or more complete sentences describing the change, the latest AC verification report (after the review fixes), the code review summary from Step 6, and `Closes #<N>`.
   - Base branch: `develop`, `dev` or `development` if one exists on the remote. Otherwise use `main`, as described in the "Known conflict" note in [AGENTS.md](../../../AGENTS.md), and say so clearly.
3. **Run the pull-request-enforcer skill** against the branch name, base branch and description. Fix any `❌ INVALID` result that is in your control (branch name, description). Report the base-branch result honestly. If it fails only because no `develop` branch exists, show it as the known exception.
4. Show in plain English: branch name, base branch, PR title, PR body and the enforcer result. Ask the user to type **`approve`**. **Stop and wait.**
5. After `approve`: push the branch and create the PR with `gh pr create --base <base> --head <branch> --title "<title>" --body-file <file>`. Report the PR URL.
6. Do not merge. Remind the user that merging to `main` deploys to GitHub Pages, so they should check the "Deploy to GitHub Pages" Actions run after merging.
