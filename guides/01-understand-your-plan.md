# 1. Understand Your Plan

You can't maximize what you don't measure. Ultra has two separate usage pools plus feature entitlements — most people only understand one of them.

## The two usage pools

### Pool 1: Cursor Models (effectively unmetered)

Covers Cursor-native models like Composer. Cursor describes this pool as "generous" with no published dollar figure — for practical purposes, normal heavy daily use won't exhaust it.

**Implication:** work that a Cursor-native model handles well is *free at the margin*. Route high-volume, lower-stakes work here (see [Model strategy](02-model-strategy.md)).

### Pool 2: Other Models ($400/month included)

Covers third-party frontier models (Claude, GPT, Gemini families) billed at their listed API rates against your allowance. After $400, additional usage bills in arrears at standard rates.

**Implication:** this is your budget for the tasks where frontier-model quality matters. $400 at API rates is a *lot* of agent work — but a few careless habits (huge contexts, endless retry loops on expensive models) can burn it.

## Agent limits: 20x Pro

Ultra's 20x multiplier is on **agent request limits**, separate from the dollar pools. This is what makes parallel and background agent workflows viable: you can run many agents simultaneously and all day without rate-limit friction.

## The break-even math

| Scenario | Monthly cost |
|----------|-------------|
| Pro+ ($60) + $340 overage | $400 |
| **Ultra** ($200, includes $400 usage) | **$200** |

- Ultra beats Pro+ once your third-party usage clears **~$210/month**
- On annual billing ($160/mo), the threshold drops to **~$182/month**
- Below ~$180/month of sustained usage, Pro+ plus on-demand is cheaper

**Action:** check your usage dashboard monthly. If you're consistently under $180 of third-party usage, either use the strategies in this repo to extract more value, or downgrade — both are wins.

## What's included beyond usage

These cost nothing extra and are where most unclaimed value sits:

- **Unlimited Tab** — inline completions with no metering
- **Cloud agents** — remote sandboxed agents, launchable from desktop, web, phone, and Slack
- **MCP, skills, hooks** — the extensibility layer
- **Bugbot** — automated PR review (usage-based billing)
- **Priority access** — new models and features before other tiers

## Mental model

Think of Ultra as three budgets:

1. **A near-unlimited Cursor-model budget** → volume work
2. **A $400 frontier-model budget** → quality-critical work
3. **A 20x agent-request budget** → parallelism and background work

Maximizing Ultra means keeping all three busy — especially #3, which most users barely touch.

---

Next: [Model strategy →](02-model-strategy.md)
