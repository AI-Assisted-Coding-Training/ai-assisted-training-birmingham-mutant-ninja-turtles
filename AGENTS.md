# Planning Poker — Agent Guide

Instructions for AI agents working in this repository. Read this before making changes.

## Project at a glance

**Planning Poker** is a web app for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate. It is being built by the *Birmingham Mutant Ninja Turtles* team during the Kainos AI-assisted coding workshop.

| | |
|---|---|
| Frontend | This repository: a static site on GitHub Pages |
| Backend | Separate, already-running Node.js WebSocket service: `wss://planning-poker-backend-ymq7.onrender.com/ws` (contract: [docs/api-contract.md](docs/api-contract.md)) |
| Live site | https://ai-assisted-coding-training.github.io/ai-assisted-training-birmingham-mutant-ninja-turtles/ |
| Scope | GitHub Issues and GitHub Project #11 (`AI-Assisted-Coding-Training`) are the source of truth for features and acceptance criteria |

### Current status

- `docs/index.html` is a **landing page only**, with a Ninja Turtle theme. The real multiplayer app has not been built yet; the call-to-action box says "App coming soon".
- The landing page's "Estimation Dojo" is a **local simulation** with bot turtles. It does not connect to the backend.
- The backlog is currently empty. Create Epics and Stories with the Backlog Assistant before building app features.

## Architecture rules (mandatory)

- Build the entire application as a single HTML file containing all HTML, CSS and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers or preprocessors. Use plain HTML, CSS and vanilla JavaScript only.
- No `npm` dependencies or build step. Everything under `docs/` is published exactly as it is.

## Repository layout

| Path | Contents |
|---|---|
| `docs/index.html` | Landing page (single file: HTML + `<style>` + `<script>`) |
| `docs/api-contract.md` | Backend WebSocket and HTTP contract |
| `.github/workflows/pages.yml` | Deploys `docs/` to GitHub Pages on every push to `main` |
| `.agents/skills/` | Agent skills (see below) |
| `.backlog/config.json` | Backlog Assistant config (project name, org, project number). Everything else in `.backlog/` is gitignored |
| `transcripts/{in,out,archive}/` | Transcript processing folders. Contents are gitignored; only `.gitkeep` is tracked |
| `README.md` | Human-facing overview |

## Landing page conventions (`docs/index.html`)

- **Theme**: dark "cyber dojo" with neon accents. Colours, fonts and radius are CSS custom properties in `:root` (`--bg`, `--cyan`, `--violet`, `--pink`, `--green`, `--grad`, `--font-display`, `--font-body`). Reuse them instead of hard-coding new colours.
- **Fonts**: Orbitron (display) and Space Grotesk (body) load from Google Fonts. System fonts are the fallback.
- **Turtles**: original SVG drawings made by `turtleSVG(maskColour)`. The parody squad (Fibonardo, Refactorello, Sprintphael, Backlogangelo) is defined once in the `squad` array, which drives both the Squad cards and the Dojo seats. Do not add official TMNT names or artwork, because they are trademarked.
- **Reusable classes and hooks**:
  - `.glass`: frosted panel style.
  - `.reveal`: fades in on scroll through the IntersectionObserver.
  - `data-count`: animated number counter.
  - `data-turtle="#colour"`: renders a turtle into the element.
- **Accessibility**:
  - Respect `prefers-reduced-motion`. New animations must be covered by the existing media query, or be checked against `reduceMotion` in JS.
  - Set `aria-hidden="true"` on decorative elements.
  - Use `aria-live` regions for dynamic messages.
  - Keep controls as real `<button>` and `<a>` elements.
- **Easter egg**: typing `cowabunga` triggers `showToast()` and `pizzaRain()`.

## Building the real app (when backlog stories exist)

Follow [docs/api-contract.md](docs/api-contract.md). Key points:

- Connect to `wss://…/ws?room=<id>&name=<name>[&deck=<deck>]`. The frontend generates the room ID, which must match `^[a-z0-9]{4,32}(-[a-z0-9]{4,32})*$`. Names must be 1–32 characters.
- Server sends `welcome` (your `userId`), then full `state` snapshots. Replace the client state on each snapshot; never merge. `votes` is `null` until revealed.
- Client sends `vote` (`value` must be a **string**), `reveal` and `reset`. The last two are host-only, so use `state.hostId`, which can change at runtime.
- No reconnect/resume: a reconnect is a brand-new user. Handle close code `1001 "server_shutdown"` by reconnecting after a delay.
- Treat server `error` messages as the source of truth. Hiding controls in the UI is not a security boundary.
- The Render backend may be asleep. The first connection can be slow, and `GET /health` wakes it.

## Testing and verification

There is no test suite, linter or build. To verify a change:

1. Open `docs/index.html` directly in a browser (a `file://` URL works).
2. Check the browser console for errors.
3. Exercise the changed interactions and check both mobile and desktop widths.
4. Check that the page still works with reduced motion enabled.

## Git, PRs and deployment

- Only a `main` branch exists, and it is not protected. Every push to `main` deploys to Pages; check the "Deploy to GitHub Pages" Actions run afterwards.
- Branch names: use `type/description` (`feature/`, `fix/`, `docs/`, `refactor/`, `chore/`, `test/`).
- **Known conflict**: the PR Enforcer skill requires PRs to target `develop`/`dev`/`development`, but no such branch exists and Pages deploys only from `main`. Until the team creates `develop`, PRs go to `main` (as PR #1 did). Ask the user before pushing directly to `main`.
- PR descriptions need at least one complete sentence.

## Available skills (`.agents/skills/`)

| Skill | Use for | Notes |
|---|---|---|
| **backlog-assistant** | Creating, refining and breaking down Epics and Stories (INVEST); syncing with GitHub Issues and Project #11 via `gh` | Never writes code. Interviews first, drafts tickets in `.backlog/`, and requires the user to type `approve` before **any** GitHub write. Needs `gh` authenticated with `project` scope |
| **grilling** | Stress-testing a plan, design or decision | Asks the whole "frontier" of open questions each round; looks up facts itself and asks only for decisions |
| **process-transcripts** | Turning `.vtt`/`.docx`/`.txt` in `transcripts/in/` into summaries in `transcripts/out/`, then archiving the originals | Optimises for signal density and never invents content. Output is gitignored |
| **implement-story** | Implementing one refined Story end to end: read the Issue, resolve doubts, plan, build, verify every AC, then open a PR | Two `approve` gates: before coding (plan in `.backlog/plans/`) and before push/PR. Uses **grilling** style for questions and **pull-request-enforcer** for check-in. Never merges or pushes to `main` |
| **pull-request-enforcer** | Checking a PR before creating it: base branch, branch name, description | A checklist skill with no executable tool. See the known conflict above |

Typical flow: **process-transcripts** → **grilling** (optional) → **backlog-assistant** → **implement-story** (uses **pull-request-enforcer**) → merge to `main` → Pages deploys.
