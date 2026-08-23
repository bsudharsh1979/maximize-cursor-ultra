# 7. Usage Monitoring

Ten minutes a week on your usage dashboard keeps the $400 pool working on the right things — and tells you whether Ultra still fits.

## What to check (cursor.com/dashboard)

1. **Total Other Models spend** — pace vs the $400 allowance
2. **Spend by model** — is an expensive model doing cheap work?
3. **Spend by conversation** — any single chat burning an outsized share?
4. **Trend vs last month** — growing into the plan or shrinking out of it?

## Reading the numbers

| Signal | Meaning | Action |
|--------|---------|--------|
| < $180/month consistently | Paying for headroom you don't use | Extract more value (delegate more) or downgrade to Pro+ |
| $200–$400, steady | Ultra is priced right for you | Optimize routing at the margins |
| Hitting $400 before month-end | Power user; overages bill at API rates | Shift volume work to Cursor models; tighten contexts |
| One conversation = 20% of spend | Runaway chat | Fresh chats per task; revert-and-replan instead of follow-up spirals |
| Expensive model, mechanical tasks | Misrouted work | Default to Cursor models, escalate deliberately |

## Waste patterns and fixes

**The infinite conversation.** Multi-day chats re-bill accumulated context on every message. Fix: new chat per task, `@Chats` for history.

**The context dump.** Attaching whole directories multiplies input tokens and degrades output. Fix: tag only files you know matter; the agent searches for the rest.

**The retry spiral.** Ten attempts at a failing approach on a frontier model. Fix: two failures → revert → refine the plan → rerun.

**The over-model.** Thinking-tier models running test loops. Fix: plan on expensive models, execute on cheap ones.

**Unattended vague cloud agents.** A cloud agent with fuzzy success criteria burns tokens with nobody watching. Fix: explicit, verifiable done-conditions in every cloud prompt.

## The quarterly plan check

Every ~3 months, ask:

1. Average monthly Other Models spend over the quarter?
2. Above $210/month → Ultra is saving you money. Keep it.
3. $180–210 → borderline; annual billing ($160/mo) tilts it to Ultra.
4. Below $180 → Pro+ ($60 + $70 included) plus occasional overage is cheaper — unless the 20x agent limits themselves are what you need (heavy parallel/background agent use can justify Ultra even at lower dollar spend).

## The real maximization metric

Dollar utilization is secondary. The primary metric is **delegated output**: PRs merged from cloud agents, tasks completed in parallel, backlog items that cleared themselves. If that number grows month over month, the subscription is compounding. Track it informally — count agent-authored PRs merged per week.

---

Back to [README](../README.md) · Start with the [setup checklist](../checklists/setup.md)
