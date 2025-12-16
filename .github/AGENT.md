# GitHub Agent Guide — Etch-a-Sketch Automation System

This file provides instructions for GitHub bots/agents (e.g., automation scripts, GitHub Actions or triage bots) to onboard and take action efficiently in the repository.

## Purpose
- Seed issues and PRs from the sprint docs
- Keep the backlog organized and tagged by priority
- Run basic CI and PR checks, raise failing checks as comments

## Recommended Automation Tasks
1. **Backlog Seeding:** Create issues for each unchecked task in `docs/sprint-*.md` with labels: `sprint`, `area:<frontend|backend|firmware|hardware>`, `size:<S|M|L>`.
2. **PR Template & Checks:** Apply a PR template that asks for `What`, `Why`, `How to test`, `Related issues` and run the standard checks (lint, test, build).
3. **Labeling Rules:** Auto-label PRs by path (e.g., `firmware` for `/firmware/**`, `frontend` for `/web/**`).
4. **CI Runner:** Ensure GH Actions runs on PRs and main branch for lint and tests; add hardware-integration job as manual workflow_dispatch for when hardware is available.
5. **Daily Triage (optional):** Summarize stale issues and PRs, and post a weekly progress comment referencing `docs/sprint-*.md` to show ongoing sprint status.

## Example Issue Template for Automation
- Title: `sprint-1: Setup frontend skeleton (React + Vite)`
- Body: Include link to `planning/plan.md` and the `docs/sprint-1.md` task it came from, suggested labels and milestone.

## Simple Bot Workflow
- On new issue: ensure `sprint` label present if it references a sprint doc
- On PR open: run CI, post a checklist comment referencing related issues
- On merge to `main`: post a short release note (ChangeLog entry) if `docs/CHANGELOG.md` exists or create a `docs/release-notes/` entry

## Permissions & Safeguards
- Ensure automation does not auto-merge without at least one human review and passing CI
- Only trusted actors should be allowed to apply `critical` labels or to request releases

## Local/Manual Steps for Agents
- Clone the repo
- Read `planning/plan.md` and `docs/sprint-*.md`
- Seed issues via GitHub API using a task -> issue mapping

---
**Important:** Keep messages actionable and include links to `planning/plan.md` and the specific `docs/sprint-*.md` task for context. Use conservative defaults for sizes and allow human maintainers to reassign or re-estimate tasks.
