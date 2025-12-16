# Sprint 1 — Core Infrastructure (2 weeks) ✅

**Goal:** Establish the repository, development environment, and the minimal skeletons needed to iterate quickly (web UI, backend server skeleton, Arduino firmware base, CI).  
**Duration:** 2 weeks

## Objectives
- Project scaffolding and dev environment
- Basic frontend and backend skeletons
- Basic Arduino firmware skeleton and architecture notes
- CI + tests skeleton and developer documentation

## Key Tasks
- [ ] Create repository structure and branch protection rules
- [ ] Add initial README improvements and `CONTRIBUTING.md` (developer setup)
- [ ] Implement frontend skeleton (React + TypeScript + Vite) with placeholder pages:
  - Upload page
  - B-spline editor placeholder
- [ ] Implement backend skeleton (Node.js TypeScript, Express/Fastify) with API endpoints stubbed from `planning/plan.md`
- [ ] Add placeholder Arduino firmware project (PlatformIO or Arduino sketch) with basic serial parser stub and README
- [ ] Add CI workflows (lint, unit tests, build checks)
- [ ] Add issue templates and labels for `sprint-1`

## Acceptance Criteria
- `npm run dev` (or equivalent) starts the frontend dev server
- Backend server runs and exposes stubbed endpoints listed in the spec
- Arduino example compiles in CI or locally (no hardware needed)
- Basic linting and tests pass in CI
- Documentation includes startup steps in `README.md` and `CONTRIBUTING.md`

## Deliverables
- Working repo skeleton with lint/test CI
- `planning/plan.md` referenced in top-level README
- Issue backlog seeded for Sprint 2 tasks

## Blockers / Risks
- Dependency setup differences across OS environments (document known `node`/`npm`/`python` versions)
- Hardware-specifics not needed for Sprint 1 — decouple early

---
*Notes:* Keep the first sprint minimal — focus on reproducible dev environment, continuous integration, and good documentation so later contributors can pick up work quickly. 🔧
