# 4. Cloud Agents

Cloud agents are the single biggest multiplier in an Ultra subscription — and the most underused. They run in remote sandboxes, work autonomously, and open PRs while you do something else. Your 20x agent limits exist precisely so you can run several at once.

## Where to launch from

| Surface | Best for |
|---------|----------|
| **cursor.com/agents** | Managing multiple runs, reviewing diffs |
| **Cursor editor** | Handing off a task mid-session |
| **Mobile app** | Queueing work from anywhere; push notifications on completion |
| **Slack (`@Cursor`)** | "Fix what this thread describes" — zero context switching |

## What to delegate

Cloud agents excel at well-scoped tasks with verifiable outcomes:

- Bug fixes that surfaced while you worked on something else
- Test generation for existing code
- Refactors of recent changes
- Documentation updates
- Dependency upgrades with test verification
- Small features with clear specs

Keep local: exploratory work, tight design iteration, anything needing local-only secrets or hardware.

## The lifecycle

1. Describe the task + success criteria ("tests must pass", "open a PR")
2. Agent clones the repo, creates a branch, works autonomously
3. It opens a PR when done
4. You get notified (Slack, email, web, mobile push)
5. Review, request changes via follow-up messages, merge

**Follow-ups, not restarts:** send follow-up messages to a running/finished agent to steer it. It keeps full context of what it already did.

## Environment setup: do this once, benefit forever

A configured environment is the difference between agents that boot in seconds and agents that spend 10 minutes installing dependencies (or fail).

In your repo's environment settings (or `.cursor/environment.json`):

- **Install script** — dependency installation that runs on boot
- **Secrets** — added via Cursor Dashboard → Cloud Agents → Secrets; injected as env vars
- **Snapshots/builds** — prebuilt environments so agents skip setup entirely

If your cloud agents keep failing on missing deps or credentials, fix the environment once instead of re-explaining in every prompt.

## Give agents verifiable goals

Cloud agents iterate unsupervised, so they need machine-checkable success signals:

- A test suite they can run
- Typecheck/lint commands documented in `.cursor/rules/` or `AGENTS.md`
- Explicit instructions: "iterate until `npm test` passes"

An agent with tests to run will fix its own mistakes. An agent without them will confidently open a broken PR.

## Scaling patterns

### The backlog burner
Every Friday, queue one cloud agent per small backlog item. Monday morning is PR review instead of grinding.

### The overnight batch
Before signing off, launch agents on independent tasks. Each works in its own sandbox on its own branch — no conflicts.

### Slack-driven fixes
Teammate reports a bug in Slack → `@Cursor` on the thread → agent reads the context, fixes it, opens a PR linked back to the thread.

### Best-of-N on hard problems
Launch the same hard task to 2–3 cloud agents (optionally different models). Merge the best PR, close the rest. Ultra's limits make this affordable.

## Cost awareness

Cloud agents bill model usage like local ones. The same rules apply: scoped tasks, cheap models for mechanical work, frontier models where quality matters. A vague prompt to a cloud agent wastes more than a vague local prompt — nobody's watching to stop it early. Write the success criteria carefully.

---

Next: [Rules, skills, and commands →](05-rules-skills-commands.md)
