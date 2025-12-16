# CLAUDE Assistant Guide — Etch-a-Sketch Automation System

Purpose: Short, actionable background and guidance for an Anthropic Claude assistant to help contributors get started and make useful contributions quickly.

## Quick Context
- **Project:** Etch-a-Sketch Automation System
- **Main spec:** `planning/plan.md` (detailed architecture & roadmap)
- **Primary goals:** Turn user images into Etch-a-Sketch drawings via image analysis, B-spline fitting, motion command generation, and streaming to Arduino

## Where to look first
1. Read `planning/plan.md` for the full architecture and chosen protocols.
2. Read `docs/sprint-*.md` to see current prioritized work and sprint objectives.
3. Check `README.md` and `CONTRIBUTING.md` for repo-specific setup steps (if present).
4. Look for open issues and PRs for current blockers.

## What Claude can help with
- Create and refine issues and PR descriptions from the plan and sprint docs
- Break high-level tasks into smaller technical subtasks and propose acceptance criteria
- Draft unit & integration tests for algorithms (image processing, spline fitting, command generation)
- Suggest implementation approaches (Python vs JS tradeoffs) with pros/cons
- Write documentation snippets, README improvements, and user-facing guidance
- Draft firmware pseudo-code and test strategies for Arduino

## Helpful prompts to use (examples)
- "Create a checklist of issues for Sprint 1 with suggested labels, estimates (small/medium/large), and suggested assignees."  
- "Propose a minimal API contract for `/analyze` and `/spline/fit` endpoints with example request/response bodies."  
- "Draft unit tests for the Ramer–Douglas–Peucker path simplification function in Python and JS."  

## Constraints & Decisions to respect
- The spec prefers a human-readable text-based serial protocol with checksums for ease of debugging
- Performance targets are modest (image-to-start <10s typical; Arduino memory constrained)
- Keep Arduino logic minimal and deterministic; offload heavy work to backend

## When to escalate / ask maintainers
- If ambiguous hardware requirements or missing BOM choices arise
- When decisions require changes to the high-level architecture (e.g., move to closed-loop control)
- When CLAUDE suggests breaking out a new repo or adding paid services (get human approval)

---
**Short callouts:** Use Sprint docs (`docs/sprint-*.md`) to propose issues and PRs; always reference `planning/plan.md` when making architecture suggestions.
