# Maximize Your Cursor Ultra Subscription

A practical playbook for getting full value out of Cursor Ultra ($200/mo) — the plan built for agent power users.

## What Ultra actually buys you

| Feature | Ultra | Why it matters |
|---------|-------|----------------|
| Agent limits | **20x Pro** | Run agents all day, in parallel, without hitting caps |
| Other Models allowance | **$400/month** | Frontier models (Claude, GPT, Gemini) at a 2x discount vs paying API rates through Pro overages |
| Cursor Models pool | Generous | Composer and Cursor-native models, effectively unmetered for normal use |
| Tab completions | Unlimited | Zero-cost inline speed |
| Cloud agents, MCP, skills, hooks | Included | The automation layer most people underuse |
| Bugbot | Usage-based | Automated PR review |
| Priority access | Included | New features and models first |

**The core math:** you pay $200 and get $400 of third-party model usage. Ultra beats Pro+ (+overages) once you clear ~$210/month of usage. If you're not consistently using $200+/month of frontier-model work, you're leaving money on the table — this repo is about fixing that by *doing more with agents*, not burning tokens for the sake of it.

## The one-sentence strategy

> Stop using Ultra like a faster autocomplete. Use it as a **team of parallel agents** you direct: plan locally, fan out to cloud agents, review with Bugbot, and let the $400 pool fund frontier models on the tasks where model quality actually matters.

## Single-page HTML guide

Prefer one page? Open [`index.html`](index.html) — the full best-practice guide as a styled, self-contained web page (also published via GitHub Pages if enabled).

## Guides

Read in order, or jump to what you need:

1. **[Understand your plan](guides/01-understand-your-plan.md)** — the two usage pools, break-even math, and how to read your usage dashboard
2. **[Model strategy](guides/02-model-strategy.md)** — which model for which task, so the $400 pool goes to work that deserves it
3. **[Daily workflows](guides/03-daily-workflows.md)** — Plan Mode, prompting, context management, parallel agents with worktrees
4. **[Cloud agents](guides/04-cloud-agents.md)** — the biggest Ultra multiplier: delegate from desktop, phone, and Slack
5. **[Rules, skills, and commands](guides/05-rules-skills-commands.md)** — make every agent smarter with zero marginal effort
6. **[Quality and review](guides/06-quality-review.md)** — Bugbot, Agent Review, Debug Mode, and TDD loops
7. **[Usage monitoring](guides/07-usage-monitoring.md)** — track spend, spot waste, and decide if Ultra still fits

## Templates (copy into your projects)

- [`templates/rules/project-rules.mdc`](templates/rules/project-rules.mdc) — starter `.cursor/rules/` file
- [`templates/AGENTS.md`](templates/AGENTS.md) — project knowledge file for agents
- [`templates/skills/pr-workflow/SKILL.md`](templates/skills/pr-workflow/SKILL.md) — commit → push → PR skill
- [`templates/skills/fix-issue/SKILL.md`](templates/skills/fix-issue/SKILL.md) — issue-to-PR skill

## Checklists

- [`checklists/setup.md`](checklists/setup.md) — one-time setup to unlock full value
- [`checklists/weekly-review.md`](checklists/weekly-review.md) — 10-minute weekly usage review

## Quick wins (do these today)

1. Turn on **Plan Mode** (`Shift+Tab`) for your next feature-sized task
2. Queue **2–3 cloud agents** on backlog items before you stop working — review PRs tomorrow
3. Add a minimal `.cursor/rules/` file to your main repo (template included here)
4. Enable **Bugbot** on your most active repository
5. Check **cursor.com/dashboard** usage — know your baseline spend
