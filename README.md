# Planning Poker

A web application for agile estimation. Team members join a shared room, vote privately on a work item, reveal the votes together and agree on an estimate.

## Overview

- **Frontend** — this repository. A static web application, deployed to GitHub Pages.
- **Backend** — an existing service, maintained separately. The frontend talks to it over WebSocket as described in the [API contract](docs/api-contract.md).
- **Scope** — features, UI and behaviour are defined in the project backlog. Epics, stories and acceptance criteria are the source of truth for what the application does.

## User journey

[Watch the narrated Planning Poker demo (25 seconds)](docs/live-round.webm). Two teammates vote privately, reveal a 6.5 average, compare their cards and start a re-vote. The landing page's **How It Works** player includes English captions.

```mermaid
flowchart LR
    A[Create room] --> B[Team joins room]
    B --> C[Vote privately]
    C --> D[Reveal votes]
    D --> E{Consensus?}
    E -- No --> F[Discuss] --> C
    E -- Yes --> G[Record estimate]
    G --> H{More stories?}
    H -- Yes --> C
    H -- No --> I[Session complete]
```

1. **Create room** — a facilitator creates a room and shares the link.
2. **Join team** — team members join the room.
3. **Vote privately** — each member picks a card for the current story; votes stay hidden.
4. **Reveal & discuss** — votes are revealed together; outliers explain their reasoning and the team re-votes if needed.
5. **Record & move on** — the agreed estimate is recorded and the next story begins.

## Prerequisites

- Latest [VS Code](https://code.visualstudio.com/)
- GitHub Copilot licence and the GitHub Copilot Chat extension installed in VS Code
- Any modern web browser

Preflight check: Copilot Chat must reply to `Hello`.

## Getting started

1. Clone the repository.
2. Open it in VS Code.
3. Open Copilot Chat and start working with the agent.

## Project structure

| Path | Contents |
|---|---|
| `docs/` | Project documentation and GitHub Pages landing page. Includes [landing page](docs/index.html) and [API contract](docs/api-contract.md) |
| `.agents/skills/` | Agent skills |
| `AGENTS.md` | Instructions for AI agents working in this repository |

## Deployment

The application is built as a static site and deployed to GitHub Pages.

The [Deploy to GitHub Pages](.github/workflows/pages.yml) workflow publishes the `docs/` folder on every push to `main`. Live site: https://ai-assisted-coding-training.github.io/ai-assisted-training-birmingham-mutant-ninja-turtles/

## How we work

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors — use plain HTML, CSS, and vanilla JavaScript only.
