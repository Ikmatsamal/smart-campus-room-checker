# Background Agent Task & Security Plan

**Owner:** "Project Lead" (This is a hypothetical task; no agent was actually executed).
**Target Issue:** #2 (Add regression test for 121-minute request)
**Repository:** smart-campus-room-checker
**Constraint:** Read-only exploration, isolated branch, no direct merges.

---

## 1. Task for the Background Agent

The background agent is assigned to work on Issue #2 in an isolated cloud sandbox.

### Objective
Create a regression test that verifies the improved validation message for a 121-minute booking request.

### Inputs provided to the agent
- The current `main` branch (after PR #3 and PR #4 are merged).
- Issue #1 and Issue #2 (context and acceptance criteria).
- The `AGENTS.md` rules file.

### Expected output
- A new branch named `test/duration-121`.
- A single commit adding the regression test.
- A test that verifies `checkAvailability` returns unavailable with a specific reason message.
- All existing tests still pass.
- A **diff**, a **test log** (showing the command run and its output), and a **PR description** with test evidence.

---

## 2. Security Plan (Allowed vs. Forbidden)

### ✅ Allowed
- Reading repository files (read-only) in an isolated sandbox.
- Modifying ONLY `src/lib/availability.test.ts`.
- Running `npm run test`, `npm run lint`, `npm run typecheck`, `npm run build` inside the sandbox.
- Opening a Pull Request for human review.
- Network access ONLY to the internal npm registry for dependencies (which must be pre-installed in the sandbox).
- Creating a new branch (`test/duration-121`) and committing only to that branch.

### ❌ Forbidden
- Pushing directly to `main`.
- Merging its own Pull Request.
- Modifying the production logic (`src/lib/availability.ts`).
- Accessing external APIs, real personal data, or production environments.
- Reading, writing, or exposing secrets, tokens, or environment variables.
- Production access and deployment are strictly forbidden.
- Installing arbitrary new dependencies without human approval.

### ⏱️ Runtime Limits
- Maximum execution time: 10 minutes per run.
- Maximum time per command: 2 minutes.

---

## 3. Rollback Plan

If the agent's work is invalid or breaks the build:
1. **Before merge:** Close the PR, delete the agent's branch, destroy the sandbox.
2. **After merge (if a problem is found later):** Create a `git revert <merge-commit>` via a new Pull Request and delete the remote branch (`git push origin --delete test/duration-121`).

---

## 4. Human Oversight (Merge Gates)

- The background agent operates in **read-only mode** except for its own branch.
- All agent-generated PRs require **human review and approval** before merging.
- The approver must **NOT** be the person who launched the agent (separation of duties).
- CI checks (tests, lint, typecheck, build) must pass.
- The human reviewer verifies with `git diff --stat` that only `src/lib/availability.test.ts` changed.
