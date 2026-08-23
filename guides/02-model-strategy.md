# 2. Model Strategy

Your $400 Other Models pool goes furthest when each task runs on the cheapest model that does it well. Model quality differences are real but task-dependent — pay for frontier quality only where it changes the outcome.

## Route by task type

| Task | Model tier | Rationale |
|------|-----------|-----------|
| Boilerplate, renames, mechanical edits | Cursor models (Composer) | Fast, effectively free on Ultra |
| Standard features in familiar stacks | Cursor models or mid-tier frontier | Quality difference rarely matters |
| Complex refactors across many files | Frontier (Claude/GPT thinking tiers) | Planning quality compounds |
| Architecture decisions, tricky debugging | Frontier, thinking/high-effort variants | This is what the $400 is for |
| Test generation, docs | Cursor models | High volume, verifiable output |
| Code review passes | Frontier | Catching subtle bugs pays for itself |

## Practical rules

### 1. Default cheap, escalate deliberately
Start tasks on a Cursor model. Escalate to a frontier model when you see the agent struggling — wrong approach, repeated failures, shallow analysis. Escalating a stuck task costs less than starting everything on the most expensive model.

### 2. Use multi-model runs on hard problems only
Ultra makes it affordable to run the same prompt across 2–3 models in parallel and pick the best result. This is genuinely powerful for hard problems — and pure waste for routine ones. Reserve it for:
- Architecture-level changes
- Bugs that resisted one model's attempts
- Code you'll live with for years

### 3. Big context ≠ better results
Long conversations and huge attached files bill more and often *degrade* output. Frontier-model tokens on 50 irrelevant files is the fastest way to drain the pool. Let the agent search for context instead of pre-loading everything.

### 4. Thinking variants: pay for depth when depth helps
High-effort/thinking model variants cost more per request. Use them for planning and debugging; skip them for execution of an already-approved plan.

## A sensible weekly split

For a heavy user putting the full $400 to work:

- **~60% frontier models** on planning, complex implementation, review
- **~40% (effectively free) Cursor models** on execution volume, tests, docs, mechanical changes

If your dashboard shows expensive models doing mechanical work, tighten the routing.

## Anti-patterns that drain the pool

- Retrying a failing approach 10 times on an expensive model (revert and re-plan instead)
- Attaching entire directories "for context"
- One endless conversation instead of fresh, focused chats
- Multi-model fan-out on trivial tasks
- Using a thinking model to run `npm test` in a loop

---

Next: [Daily workflows →](03-daily-workflows.md)
