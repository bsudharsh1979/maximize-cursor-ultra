# 6. Quality and Review

Speed without review creates debt faster than you can pay it. Ultra includes an entire review stack — using it is what makes high agent throughput sustainable.

## The review ladder

| Stage | Tool | Catches |
|-------|------|---------|
| During generation | Watch the diff view | Wrong direction, early |
| After generation | **Review → Find Issues** | Line-level problems in the proposed edits |
| Before commit | Source Control → **Agent Review** | Issues across all local changes vs main |
| On the PR | **Bugbot** | Subtle bugs, missed edge cases, at PR time |
| Always | Your eyes | AI code that looks right but isn't |

Enable Bugbot on your active repos — it's included with usage-based billing and reviews every PR, including ones your cloud agents open. Agents reviewing agents actually works: the review pass has fresh context and no attachment to the implementation.

## Test-driven development with agents

Agents perform dramatically better with a verifiable target. The TDD loop:

1. Ask for tests from expected input/output pairs — say explicitly it's TDD, **no implementation yet**
2. Have it run the tests and confirm they fail
3. Commit the tests
4. Ask for an implementation that passes — **without modifying tests** — iterating until green
5. Commit

This converts "looks plausible" into "provably correct", and it's the pattern that makes unattended cloud agents trustworthy.

## Verifiable goals in general

Give every agent a machine-checkable definition of done:

- Typed language + strict compiler settings
- Linter configured and documented in rules
- Test command in `.cursor/rules/` so agents run it unprompted

An agent that can check its work fixes its own mistakes for free. One that can't ships them to you for review.

## Debug Mode for stubborn bugs

When normal chat loops on a bug, switch to Debug Mode. Instead of guess-and-check, it:

1. Generates multiple hypotheses
2. Instruments your code with logging
3. Has you reproduce the bug while it collects runtime data
4. Fixes based on evidence, not vibes

Best for: race conditions, performance issues, memory leaks, "it used to work" regressions. Provide detailed repro steps — instrumentation quality follows.

## Architecture diagrams before big changes

For significant changes, ask for a Mermaid diagram first: "Diagram the data flow for our auth system including OAuth, sessions, and token refresh." Structural problems surface in the diagram before they cost implementation time.

## When output is wrong: revert, don't patch

The costliest quality anti-pattern is fixing a bad generation through 10 follow-up prompts. Each follow-up bills tokens and compounds confusion. Instead:

1. Revert the changes
2. Refine the plan with what you learned
3. Run again

Faster, cheaper, cleaner output.

---

Next: [Usage monitoring →](07-usage-monitoring.md)
