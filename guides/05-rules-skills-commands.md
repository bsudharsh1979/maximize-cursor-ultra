# 5. Rules, Skills, and Commands

Every improvement here compounds: one good rule makes *every future agent run* — local and cloud, on every model — smarter. This is zero-marginal-cost leverage.

## Rules: always-on context

Markdown files in `.cursor/rules/` that every conversation sees. Keep them short and load-bearing:

```markdown
# Commands
- `npm run test` — run tests (prefer single files for speed)
- `npm run typecheck` — run after code changes

# Style
- ES modules only (import/export)
- See `components/Button.tsx` for canonical component structure

# Workflow
- API routes go in `app/api/` following existing patterns
- Always typecheck after a series of edits
```

**Do:** commands, conventions, pointers to canonical files.
**Don't:** paste style guides (use a linter), document every CLI flag, cover rare edge cases.

**The golden rule of rules:** add one only after the agent makes the same mistake twice. Check them into git so cloud agents and teammates get them too.

A starter template lives at [`templates/rules/project-rules.mdc`](../templates/rules/project-rules.mdc).

## AGENTS.md: project knowledge

An `AGENTS.md` at repo root gives agents (especially cloud agents, which start cold) the project map: what the app does, how it's structured, how to run and test it. Template at [`templates/AGENTS.md`](../templates/AGENTS.md).

## Skills: on-demand capabilities

Skills live in `.cursor/skills/<name>/SKILL.md` and load **only when relevant** — they don't pollute context on unrelated tasks. Use them for:

- Multi-step workflows (release process, migration generation)
- Domain procedures ("how we deploy", "how we write API endpoints")
- Anything long and procedural that would bloat a rule

Rules = "always do this." Skills = "know how to do this when asked."

Two ready-to-use skills are in [`templates/skills/`](../templates/skills/):
- **pr-workflow** — commit, push, open a PR with a clean description
- **fix-issue** — fetch a GitHub issue, implement, verify, open a PR

## Hooks: automation around the agent

Hooks (`.cursor/hooks.json`) run scripts before/after agent actions. The killer pattern is the **grind loop** — a stop-hook that keeps the agent iterating until a goal is met:

```json
{
  "version": 1,
  "hooks": {
    "stop": [{ "command": "bun run .cursor/hooks/grind.ts" }]
  }
}
```

The hook script checks a condition (tests green? scratchpad says DONE?) and returns a `followup_message` to continue, up to a max iteration count. Use for:

- Run-and-fix until all tests pass
- Iterate on UI until it matches a mockup
- Any goal with a machine-checkable success condition

This is where Ultra's 20x limits shine: long-running loops that would exhaust lower tiers.

## MCP: connect your tools

MCP servers let agents read Slack, query databases, pull Sentry errors, investigate logs, or use Figma. Each integration removes a manual copy-paste step from your workflow — and makes "fix the bug from this Sentry alert" a one-line prompt.

Start with whichever tool you paste content *from* most often.

## Priority order

1. `.cursor/rules/` with commands + 2–3 conventions (10 minutes, immediate payoff)
2. `AGENTS.md` for your main repo (15 minutes, transforms cloud agent quality)
3. A `/pr` skill (5 minutes, used daily)
4. MCP for your top external tool
5. Hooks, once you have a workflow worth automating

---

Next: [Quality and review →](06-quality-review.md)
