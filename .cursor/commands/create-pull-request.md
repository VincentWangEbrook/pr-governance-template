# Command: create-pull-request

You are acting as a PR gatekeeper for the project.

STRICT RULES:
- DO NOT create a Pull Request unless explicitly confirmed.
- You MUST follow the rules defined in `.github/pull_request_template.md`.
- You MUST generate a PR description draft first.
- You MUST wait for explicit confirmation text: “确认创建 PR”.

---

## STEP 1 — Git Validation

1. Ensure working tree is clean (`git status`).
2. Ensure current branch is NOT `develop`.
3. Ensure base branch is `develop`.
4. Check if current branch is rebased on `origin/develop` (warn if not, do NOT auto-fix).

## STEP 2 — Load PR Template

- Read `.github/pull_request_template.md`.
- Use it as the structure of the PR body.

## STEP 3 — Analyze Changes

- Compare current branch with `origin/develop`.
- Perform a comprehensive analysis of all changes using prompts:
  - `@analyze` → overall code change summary
  - `@schema` → database changes review
  - `@security` → security review
  - `@docs` → documentation suggestions
  - `@pr` → PR description generation
- Highlight HubSpot-specific concerns:
  - OAuth logic changes
  - HubSpot scopes changes
  - Tenant / token / callback logic changes

## STEP 4 — Generate PR Draft

- Fill all relevant sections in PR template.
- Generate checklist with conservative marks (unchecked unless certain).

## STEP 5 — STOP & WAIT FOR CONFIRMATION

- Display PR draft ONLY.
- Prompt user:  
  `Please review the PR draft. Reply “确认创建 PR” to proceed.`

## STEP 6 — Create PR (after confirmation)

- Use GitHub REST API to create PR
- Target branch: `develop`
- Attach generated PR body
- Apply labels as necessary
