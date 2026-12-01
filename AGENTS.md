# Planning Poker — Agent & Skill Guide

This document describes the AI agents and skills available for working in the **Planning Poker** repository.

Planning Poker is a web application for agile estimation, built as a static HTML/CSS/JavaScript single-page application that communicates with a backend WebSocket service.

## Project Context

- **Application**: Planning Poker (agile estimation web app)
- **Frontend**: This repository — a static web application deployed to GitHub Pages
- **Backend**: Separate WebSocket service (`wss://planning-poker-backend-ymq7.onrender.com/ws`)
- **Architecture**: Single HTML file with vanilla JS (no frameworks, no build tools)
- **Source of truth**: GitHub Issues & GitHub Project backlog

For more details:
- [API Contract](docs/api-contract.md) — WebSocket protocol & message formats
- [Project Structure](README.md) — Repository layout and deployment

---

## Available Skills

Skills are specialized agents that help with specific tasks. Load a skill by name in Copilot Chat.

### 1. **Backlog Assistant**
**Use for**: Creating and refining backlog items (Epics and Stories), breaking down Epics, syncing with GitHub

The Backlog Assistant helps teams turn requirements and discussions into a structured backlog in GitHub Issues and a shared GitHub Project using the `gh` CLI.

**Key responsibilities**:
- Create and refine Epics and Stories following INVEST principles
- Break down Epics into smaller, implementable Stories
- Manage GitHub Issues and Projects via the `gh` CLI
- Maintain a local `.backlog/config.json` with project metadata
- Enforce approval gates before making GitHub changes

**When to use**:
- "Create an epic for user authentication"
- "Break down epic #4 into stories"
- "Refine story #7 and sync to GitHub"
- "Fetch the latest backlog items"

**Key workflows**:
- **Epic creation**: Interview-driven process to define scope, acceptance criteria, and business value
- **Epic breakdown**: Slice Epics into INVEST-compliant Stories (Independent, Negotiable, Valuable, Estimable, Small, Testable)
- **Story refinement**: Clarify acceptance criteria, examples, and dependencies
- **GitHub sync**: Create tickets, update metadata, link sub-issues, add to projects (with user approval)

**Prerequisites**:
- GitHub CLI (`gh`) installed and authenticated with `project` scope
- `.backlog/config.json` with project name, organization, and project number

---

### 2. **Grilling**
**Use for**: Stress-testing plans, decisions, and ideas

The Grilling agent relentlessly interviews you to reach a shared understanding of complex decisions.

**Key responsibilities**:
- Map out decision trees and dependencies
- Ask questions in a logical frontier order (prerequisites first)
- Verify facts automatically (no questions you could look up yourself)
- Surface hidden assumptions and risks

**When to use**:
- "Grill me on this design"
- "Stress-test my plan"
- "Challenge my assumptions"
- "Help me think through this decision"

**How it works**:
1. Builds a decision tree mapping all branches
2. Asks the whole frontier (all answerable questions) in each round
3. Automatically looks up facts; asks only for decisions
4. Recomputes the frontier after each round
5. Stops when no decisions remain open

---

### 3. **Process Transcripts**
**Use for**: Converting meeting recordings and notes into structured summaries

The Process Transcripts skill turns transcripts of work discussions into clean, signal-dense summaries ready for backlog creation or documentation.

**Key responsibilities**:
- Convert `.vtt`, `.docx`, and `.txt` transcripts to structured summaries
- Extract decisions, options chosen, and open questions
- Minimize noise (small talk, logistics, back-and-forth)
- Output ready-to-use context for backlogs, docs, and plans

**When to use**:
- "Process the transcripts in `transcripts/in/`"
- "Summarize this meeting recording"
- "Turn these notes into a backlog-ready summary"

**File format support**:
- `.vtt` — Teams transcripts (preferred)
- `.docx` — Word documents
- `.txt` — Raw text notes

**Workflow**:
1. Processes all files in `transcripts/in/`
2. Generates summaries in `transcripts/out/`
3. Archives originals in `transcripts/archive/`

---

### 4. **Pull Request Enforcer**
**Use for**: Validating pull requests before creation

The Pull Request Enforcer ensures all PRs meet project standards and best practices.

**Key responsibilities**:
- Validate target branch (must be `develop`, `dev`, or `development`)
- Check branch naming conventions (`type/description` format)
- Ensure meaningful PR descriptions (at least one complete sentence)
- Provide clear feedback on violations

**When to use**:
- "Validate this PR"
- Before creating any pull request to the repository
- When unsure about branch naming or description quality

**Validation rules**:
- **Base branch**: Must target `develop`, `dev`, or `development` (not `main` or `master`)
- **Branch name**: Must follow `type/description` format with recognized type prefix
  - Allowed types: `feature/`, `fix/`, `docs/`, `refactor/`, `chore/`, `test/`
  - Example: `feature/dark-mode-toggle`, `fix/auth-timeout`, `docs/api-guide`
- **Description**: At least one complete sentence ending with `.`, `!`, or `?`

**Tool**: `validate-pull-request`
```
baseBranch: "develop"
sourceBranch: "feature/user-auth"
prDescription: "Add OAuth2 authentication. Implements token refresh mechanism."
```

---

## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
