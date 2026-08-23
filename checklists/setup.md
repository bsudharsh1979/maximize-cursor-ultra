# One-Time Setup Checklist

Roughly 90 minutes total, in order of payoff. Each item multiplies every future agent run.

## Editor and habits (15 min)

- [ ] Learn Plan Mode toggle: `Shift+Tab` in agent input
- [ ] Configure notifications/sounds so parallel agents don't require babysitting
- [ ] Bookmark cursor.com/dashboard (usage) and cursor.com/agents (cloud runs)

## Your main repository (30 min)

- [ ] Copy `templates/rules/project-rules.mdc` → `.cursor/rules/`, customize commands and paths
- [ ] Copy `templates/AGENTS.md` → repo root, fill in architecture and definition of done
- [ ] Copy `templates/skills/pr-workflow/` and `templates/skills/fix-issue/` → `.cursor/skills/`
- [ ] Commit all of it — cloud agents and teammates inherit everything

## Verification signals (20 min)

- [ ] Ensure `test`, `typecheck`, and `lint` commands work and are documented in rules
- [ ] Fix anything that blocks a clean `install → test` run from scratch (cloud agents do exactly this)

## Cloud agent environment (15 min)

- [ ] Configure the environment for your repo (install script; snapshot/build if offered)
- [ ] Add required secrets: Cursor Dashboard → Cloud Agents → Secrets
- [ ] Launch one test cloud agent on a trivial task; confirm it boots, works, and opens a PR

## Review stack (10 min)

- [ ] Enable Bugbot on your most active repo
- [ ] Install the mobile app; confirm push notifications for finished agents
- [ ] Connect Slack if your team uses it (`@Cursor` in threads)

## First real week

- [ ] Use Plan Mode on one feature-sized task
- [ ] Queue 2–3 cloud agents on backlog items before ending each day
- [ ] Try one multi-model run on a genuinely hard problem
- [ ] Add a rule the first time the agent repeats a mistake
