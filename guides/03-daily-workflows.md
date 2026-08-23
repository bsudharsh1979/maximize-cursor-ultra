# 3. Daily Workflows

Ultra's value scales with how much you delegate. These are the workflow habits that turn one developer into a director of parallel agents.

## Plan Mode: the highest-ROI habit

Press `Shift+Tab` in the agent input. The agent researches your codebase, asks clarifying questions, and produces a reviewable plan **before** writing code.

**Why this matters more on Ultra:** a bad plan executed by an expensive model wastes real pool dollars. A good plan executed by a cheap model usually beats a vague prompt on a frontier model.

- Use for: features, refactors, anything touching 3+ files
- Skip for: one-liners, renames, obvious fixes
- Save plans to `.cursor/plans/` — they become docs and context for future agents
- If the result is wrong, **revert and refine the plan** rather than patching with 10 follow-ups

## Prompting that saves money and time

Specific prompts converge in 1 attempt; vague prompts converge in 5. On metered models that's a 5x cost difference for the same output.

Include:
- **The goal**: what "done" looks like
- **Verification**: "run the tests and iterate until green"
- **Patterns to follow**: "match the structure in `components/Button.tsx`"
- **Boundaries**: "don't modify the API contract"

> Weak: "add tests for auth"
> Strong: "Write tests for `auth.ts` covering the logout edge case. Follow patterns in `__tests__/`. No mocks. Run the suite and iterate until green."

## Context management

- **Fresh chat per task.** Long conversations accumulate noise, degrade output, and bill more per message.
- **Let the agent search.** Tag files you know matter; don't pre-load directories.
- **`@Chats`** to reference earlier conversations without re-pasting them.
- **`@Branch`** to orient the agent: "review the changes on this branch."

## Parallel agents: Ultra's signature move

With 20x agent limits, running one agent at a time is underusing the plan.

### Worktrees (local parallelism)
Select the worktree option from the agent dropdown. Each agent gets an isolated git worktree — they edit, build, and test without colliding. Click **Apply** to merge the winner back.

Use for: 2–3 independent tasks at once, or the same task attempted differently.

### Multi-model (quality parallelism)
Select multiple models in the dropdown, submit one prompt, compare results side-by-side. Cursor suggests which is best. Reserve for hard problems (see [Model strategy](02-model-strategy.md)).

### Cloud agents (background parallelism)
The biggest lever — covered fully in [Cloud agents](04-cloud-agents.md).

## A concrete daily rhythm

**Morning (10 min):**
- Review PRs from overnight cloud agents
- Queue 2–3 cloud agents on backlog items (tests, docs, small bugs)

**Deep work blocks:**
- Plan Mode → approve → local agent implements
- While it runs, review a cloud agent PR or work a second task in a worktree

**Before stopping:**
- Queue cloud agents on anything you'd otherwise write on a todo list
- Tomorrow starts with finished PRs instead of a cold start

## Tab is still free money

Unlimited Tab completions cost nothing on Ultra. Agent for features, Tab for line-by-line flow. Don't invoke a full agent for what Tab finishes in a keystroke.

---

Next: [Cloud agents →](04-cloud-agents.md)
