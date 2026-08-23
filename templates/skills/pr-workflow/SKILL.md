---
name: pr-workflow
description: Commit current changes, push, and open a well-described pull request. Use when the user asks to open a PR, ship changes, or says /pr.
---

# PR Workflow

Create a pull request for the current changes.

## Steps

1. Review staged and unstaged changes with `git diff` and `git status`
2. If on the default branch, create a feature branch named after the change (kebab-case)
3. Write a clear commit message: one-line summary, then a short body explaining *why* if non-obvious
4. Commit and push with `git push -u origin <branch>`
5. Open a PR with `gh pr create`:
   - Title: imperative mood, under 70 chars
   - Body: what changed, why, and how it was tested
   - Link any related issue with `Fixes #<number>`
6. Return the PR URL

## Rules

- Never force-push
- Never commit files matching `.env*`, credentials, or secrets
- If tests exist, run them before committing; do not open a PR with failing tests
