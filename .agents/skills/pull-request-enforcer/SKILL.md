---
name: pull-request-enforcer
description: Validates that pull requests meet best practices. Ensures PRs target develop/dev branch, have meaningful descriptions (at least one sentence), and use sensible feature branch names following type/description conventions.
---

# Pull Request Enforcer

This skill validates that pull requests (PRs) meet best practices and project standards before they are created.

## Purpose

The Pull Request Enforcer ensures that all pull requests conform to the following requirements:

1. **Target Branch**: PRs must be created against `develop`, `dev`, or `development` branches (not `main` or `master`)
2. **Description Quality**: PRs must have meaningful descriptions with at least one complete sentence
3. **Branch Naming**: Feature branches must follow a sensible naming convention with proper prefixes

## Validation Rules

### Base Branch Validation
- Checks if the target branch is one of the approved development branches
- **Acceptable**: develop, dev, development
- **Not acceptable**: main, master, production, staging, main

### Branch Name Validation
- Ensures branch follows the `type/description` pattern (e.g., `feature/user-auth`, `fix/login-bug`)
- Uses lowercase letters, numbers, and hyphens only
- Requires a recognized type prefix
- **Allowed prefixes**:
  - `feature/` — New features
  - `fix/` — Bug fixes
  - `docs/` — Documentation updates
  - `refactor/` — Code refactoring
  - `chore/` — Maintenance tasks
  - `test/` — Test additions or improvements

### Description Validation
- Checks for non-empty description
- Verifies at least one complete sentence (ends with `.`, `!`, or `?`)
- Warns if description is very brief (< 20 characters)

## Examples

### ✅ Valid PR Examples

**Example 1 — Feature PR:**
- Base Branch: `develop`
- Source Branch: `feature/user-authentication`
- Description: "Add OAuth2 authentication flow to support social login providers. Implements token refresh mechanism."
- **Result**: ✅ VALID

**Example 2 — Bug Fix PR:**
- Base Branch: `dev`
- Source Branch: `fix/auth-token-timeout`
- Description: "Fix authentication timeout issue where tokens expire too quickly. Added refresh token mechanism."
- **Result**: ✅ VALID

### ❌ Invalid PR Examples

**Example 1 — Wrong base branch:**
- Base Branch: `main` ❌
- Source Branch: `feature/user-auth`
- Description: "Add authentication feature."
- **Issue**: Target should be develop, not main

**Example 2 — Poor branch naming:**
- Base Branch: `develop`
- Source Branch: `quick-fix` ❌
- Description: "Fix bug."
- **Issue**: Branch name should follow `type/description` format

**Example 3 — Insufficient description:**
- Base Branch: `develop`
- Source Branch: `feature/dark-mode`
- Description: "Fix bug" ❌
- **Issue**: Description must be at least one complete sentence

## Branch Naming Convention

Use the format: `type/description`

**Valid Examples:**
- `feature/dark-mode-toggle`
- `feature/user-authentication`
- `fix/null-pointer-exception`
- `fix/auth-token-timeout`
- `docs/setup-instructions`
- `docs/api-guide`
- `refactor/api-client`
- `refactor/database-layer`
- `chore/update-dependencies`
- `chore/ci-pipeline`
- `test/api-endpoints`
- `test/authentication-flow`

**Invalid Examples:**
- `main-branch-update` ❌ (no type prefix)
- `quick-fix` ❌ (no type prefix)
- `my-changes` ❌ (no type prefix)
- `WIP` ❌ (no context)
- `feature/` ❌ (empty description)

## Response Format

The validation tool returns:
- **Status**: `✅ VALID` or `❌ INVALID`
- **Message**: Summary of validation result
- **Details**: List of passing checks (when valid)
- **Errors**: List of issues preventing PR acceptance (when invalid)
- **Warnings**: Optional suggestions for improvement

## Integration

Use this skill before creating a pull request to ensure it meets all project standards. The skill validates:
1. That you're targeting the right development branch (develop/dev/development)
2. That your branch name follows sensible conventions with proper prefixes
3. That your PR has a meaningful, complete description

This helps maintain code quality, consistency, and clear git history across the project.
