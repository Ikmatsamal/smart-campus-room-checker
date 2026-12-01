# Background Agent Task & Security Plan

**Owner:** Background Agent (asynchronous coding agent)
**Target Issue:** #2 (Add regression test for 121-minute request)
**Repository:** smart-campus-room-checker
**Constraint:** Read-only exploration, isolated branch, no direct merges.

---

## 1. Task for the Background Agent

The background agent is assigned to work on Issue #2 in an isolated cloud sandbox.

### Objective
Create a regression test that verifies the improved validation message for a 121-minute booking request.

### Inputs provided to the agent
- The current `main` branch (after PR #3 is merged).
- Issue #1 (context for the expected message).
- Issue #2 (acceptance criteria).
- The `AGENTS.md` rules file.

### Expected output
- A new branch named `test/duration-121`.
- A single commit adding the regression test to `src/lib/availability.test.ts` (or `booking.test.js`).
- A test that verifies:
  - `result.available === false`
  - The reason string explicitly mentions the 121-minute duration and the 120-minute limit.
- All existing tests still pass.

---

## 2. Security Plan (Allowed vs. Forbidden)

### ✅ Allowed
- Reading repository files and running tests in an isolated sandbox.
- Creating a new branch and committing to that branch.
- Creating a new branch (test/duration-121) and committing only to that branch.
- Running `npm run test`, `npm run lint`, `npm run typecheck`, `npm run build` inside the sandbox.
- Opening a Pull Request for human review.

### ❌ Forbidden
- Pushing directly to `main`.
- Merging its own Pull Request.
- Modifying `canBook()` logic in `src/lib/booking.js`.
- Accessing the network, external APIs, or real personal data.
- Reading, writing, or exposing secrets, tokens, or environment variables.
- Installing arbitrary new dependencies without human approval.

---

## 3. Rollback Plan

If the agent's work is invalid or breaks the build:

1. **Do not merge** the agent's Pull Request.
2. Close the Pull Request with a comment explaining the reason.
3. Delete the agent's branch (`git branch -D test/duration-121` locally, or via GitHub UI).
4. No changes reach `main`, so no production rollback is needed.
5. If the agent was run in a cloud sandbox, destroy the sandbox environment.

---

## 4. Human Oversight (Merge Gates)

- The background agent operates in **read-only mode** except for its own branch.
- All agent-generated PRs require **human review and approval** before merging.
- CI checks (tests, lint, typecheck, build) must pass.
- The human reviewer verifies that the agent did not modify protected logic (`canBook()`).
- The human reviewer verifies with `git diff --stat` that only `src/lib/availability.test.ts` changed.

---

**Status:** Ready for execution in an isolated environment.
