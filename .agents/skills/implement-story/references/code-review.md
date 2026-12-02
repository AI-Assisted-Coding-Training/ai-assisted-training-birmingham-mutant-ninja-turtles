# Code Review with a Gemini 4 Neon Subagent

Run this after the ACs pass (Step 5) and before check-in (Step 7). The aim is a second, independent look at the change by a different model. The reviewer finds problems; the main agent fixes them.

## 1. Launch the reviewer

Call the `task` tool with:

| Parameter | Value |
|---|---|
| `agent_type` | `code-review` |
| `model` | `gemini-4-neon` |
| `mode` | `sync` |
| `name` | `review-story-<N>` |
| `description` | `Review story #<N> changes` |

The changes are still uncommitted on the feature branch at this point, so the reviewer can see them with `git diff` and `git status`. Fill in this prompt and pass it as `prompt`:

```text
Review the uncommitted changes on branch <branch> in <repo path> (compare against <base branch> with `git diff` and `git status`). Do not edit any files; report findings only.

Context:
- Story #<N>: <title>. Acceptance Criteria:
<AC list, one per line>
- Approved plan: .backlog/plans/story-<N>-<slug>.md (read it).
- Architecture rules: AGENTS.md (single HTML file, plain HTML/CSS/vanilla JS, no frameworks or build step, reuse the :root CSS variables, accessibility and prefers-reduced-motion rules).
- Backend contract: docs/api-contract.md (WebSocket messages, host rules, close codes, validation patterns).

Look for, in priority order:
1. Bugs and logic errors, including behaviour that breaks an Acceptance Criterion or the API contract
2. Security issues (for example untrusted names or server data inserted as HTML, unvalidated input in URLs)
3. Unhandled edge cases (reconnects, host changes, empty or invalid state, errors from the server)
4. Breaches of the AGENTS.md architecture, accessibility or reduced-motion rules
5. Regressions to the existing landing page

Ignore pure style preferences and anything outside the change.

Return a numbered list. For each finding give: severity (High, Medium or Low), file and line, the problem, why it matters, and a suggested fix. If there are no findings, say "No findings".
```

## 2. Triage and fix

Record each finding in a table:

| # | Severity | Finding | Decision | Action / reason |
|---|---|---|---|---|
| 1 | High | Participant name inserted with innerHTML | Fix | Switched to textContent |
| 2 | Low | Suggests a framework for state | Reject | Breaks the vanilla JS rule in AGENTS.md |
| 3 | Medium | Unclear whether a full room should retry automatically | Ask | Needs a user decision |

Rules:

- **High** findings must be fixed or explicitly accepted by the user. Never reject them silently.
- **Reject** only with a concrete reason, such as a false positive (explain what the code actually does), out of scope, or in conflict with AGENTS.md or the approved plan.
- **Ask** whenever the fix needs a product or scope decision. Use the `ask_user` tool, with a recommendation.
- The main agent makes every fix. Never ask the reviewer to edit files.

## 3. Re-run the tests

After any `Fix`, repeat Step 5 in full using [ac-verification.md](ac-verification.md). That means every AC and every standard check, with fresh evidence. Earlier results are no longer valid once the code has changed.

If fixes were more than trivial, launch the reviewer once more on the updated change. Stop after 2 review rounds in total. Any findings still open go to the user.

## 4. Report

Show this in chat and add it to the PR body under the AC verification report:

```markdown
## Code review — Gemini 4 Neon

Rounds: <1 or 2>

| # | Severity | Finding | Decision | Action / reason |
|---|---|---|---|---|
| 1 | High | … | Fixed | … |
| 2 | Low | … | Rejected | … |

AC verification was re-run after the fixes (see table above).
```

If the reviewer returned "No findings", say so in one line.
