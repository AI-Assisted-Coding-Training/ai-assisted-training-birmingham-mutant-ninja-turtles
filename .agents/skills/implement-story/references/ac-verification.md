# Acceptance Criteria Verification

The repository has no test suite, linter or build. Verify ACs by exercising the real page.

## 1. Prepare

- If the Story uses the backend, wake it first with `GET https://planning-poker-backend-ymq7.onrender.com/health` and wait for a `200`. The first request can take up to a minute.
- Open the page from the feature branch:
  - Preferred: serve `docs/` locally (e.g. `python -m http.server 8000 --directory docs`) and open `http://localhost:8000/`. Stop the server when you are done.
  - Fallback: open `docs/index.html` directly with a `file://` URL.

## 2. Verify each AC

Choose the strongest method available, in this order:

1. **Browser automation.** Use the available browser tools (for example open page, click, type, read page, screenshot or Playwright code). Script the user journey the AC describes and assert the observable outcome.
2. **Multi-user ACs** (voting, reveal, host changes): open two or more pages or browser contexts in the **same room ID** with different names, and check each user's view.
3. **Manual check by the user.** Use this only if automation is not possible. Give exact numbered steps and the expected result, then ask the user to confirm. Record their answer as the evidence.

Test the edge cases from the ticket's `Testing Notes` and the plan's verification column. Inspection by reading code alone is **not** sufficient evidence for a user-facing AC.

## 3. Standard checks (always)

| Check | How |
|---|---|
| Console errors | Read the browser console after the journey. Any error fails the check |
| Mobile width | 375 × 812 viewport. No horizontal scroll, controls usable |
| Desktop width | 1280 × 800 viewport |
| Reduced motion | Emulate `prefers-reduced-motion: reduce`. New animations are disabled or reduced |
| Accessibility basics | New controls are real `<button>`/`<a>` elements; dynamic messages use `aria-live`; decorative items have `aria-hidden="true"` |

## 4. Report

Show this report in chat and reuse it in the PR body:

```markdown
## AC verification — #<N>

| AC | Result | Evidence |
|---|---|---|
| AC01: <text> | ✅ Pass | Joined room `abcd` as Ana, clicked "5", card highlighted |
| AC02: <text> | ❌ Fail | Reveal button visible to non-host |
| AC03: <text> | ⚠️ Not verified | Backend returned 503 for 5 minutes |

| Standard check | Result |
|---|---|
| Console errors | ✅ None |
| Mobile 375px | ✅ |
| Desktop 1280px | ✅ |
| Reduced motion | ✅ |
```

Results: `✅ Pass`, `❌ Fail` or `⚠️ Not verified`. Every row needs concrete evidence: what was done and what was observed.
