---
name: fix-issue
description: Fetch a GitHub issue by number, implement a fix, verify it, and open a PR. Use when the user says /fix-issue <number> or asks to fix a specific GitHub issue.
---

# Fix Issue

Resolve a GitHub issue end-to-end.

## Steps

1. Fetch the issue: `gh issue view <number> --comments`
2. Restate the problem in one sentence; identify acceptance criteria from the issue body and comments
3. Locate the relevant code (search the codebase; don't guess)
4. If the fix is non-trivial, write a failing test that reproduces the issue first
5. Implement the minimal fix — no drive-by refactoring
6. Run the test suite and typecheck; iterate until green
7. Follow the `pr-workflow` skill to open a PR
8. Include `Fixes #<number>` in the PR body so the issue auto-closes on merge

## Rules

- If the issue is ambiguous, state your interpretation in the PR description rather than blocking
- If the fix requires an API contract change, stop and flag it instead of proceeding
