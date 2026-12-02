# Implementation Plan Template

Save the plan as `.backlog/plans/story-<N>-<slug>.md`. It is gitignored and is only used locally for review.

Keep it short. The user should be able to read and approve it in a couple of minutes. Omit a section only if it genuinely does not apply.

```markdown
# Plan — #<N> <Story title>

Issue: <issue URL>
Branch: feature/<N>-<slug>
Base: <develop | dev | development | main (known exception)>

## Goal
One or two sentences on what will change for the user.

## Decisions
- D1: <question> → <agreed answer>
- D2: …
(or "None. The ticket was unambiguous.")

## Approach
- Where in the file the change goes (section, `<style>` rules, `<script>` functions)
- Reuse of existing hooks and variables (`.glass`, `.reveal`, `--cyan`, `squad`, …)
- Backend messages used, if any (per docs/api-contract.md)

## Steps
1. <small, ordered, checkable step>
2. …

## AC → Implementation → Verification
| AC | How it is implemented | How it will be verified |
|---|---|---|
| AC01 | … | e.g. browser: click X, expect Y visible |
| AC02 | … | … |

## Non-functional checks
- No console errors
- Mobile (375px) and desktop (1280px) layouts
- Reduced motion respected
- Accessibility: real buttons and links, `aria-live` for dynamic messages, decorative items `aria-hidden`

## Risks and assumptions
- <e.g. Render backend may be asleep. Wake it with GET /health before testing>

## Out of scope
- <anything adjacent that will NOT be done>
```

## Rules

- Every AC in the ticket appears exactly once in the AC table. Do not add, merge or reword ACs.
- Every step must respect the architecture rules in AGENTS.md (single HTML file, vanilla JS, no build).
- The verification column must describe a concrete, observable check, not "test it works".
