We set up an automated system to keep our AI coding assistant skills in sync with SDK changes. Here's how it works:

**The problem:** We have 15 SDK skills that teach AI agents (Claude Code, Cursor, Copilot) how to integrate Sentry. When SDK repos ship changes — new config options, deprecated APIs, new framework integrations — our skills go stale silently.

**The solution: a three-part system**

**1. Weekly Skill Drift Detector** ([workflow](https://github.com/getsentry/sentry-for-ai/blob/main/.github/workflows/skill-drift-check.md))

A GitHub Agentic Workflow that runs every Monday. It scans all 10 SDK repos for merged PRs from the past week, compares them against our skill files, and creates issues when it finds gaps. Issues are labeled `[skill-drift]`, assigned to Copilot, and cc the owning SDK team (e.g., `@team-javascript-sdks`, `@team-mobile`).

**2. Skill Updater Agent** ([agent profile](https://github.com/getsentry/sentry-for-ai/blob/main/.github/agents/skill-updater.agent.md))

A Copilot custom agent that picks up drift issues. It reads the PR diffs, researches current docs, makes targeted updates to the affected skill files, and opens a PR for the SDK team to review. It follows our [quality checklist](https://github.com/getsentry/sentry-for-ai/blob/main/skills/sentry-sdk-skill-creator/references/quality-checklist.md) and verifies APIs against the SDK source.

**3. Skill Creator Agent** ([agent profile](https://github.com/getsentry/sentry-for-ai/blob/main/.github/agents/skill-creator.agent.md))

A Copilot custom agent for building brand new SDK skills from scratch. Tell it which SDK you want (e.g., "Create a Sentry skill for Elixir") and it: studies existing skills for patterns, researches all the docs pages, clones the SDK repo to verify every API against source code, writes the full skill bundle, and opens a PR. Use this when we add support for a new platform.

**The automated loop**

```
Monday morning
  → Drift detector scans SDK repos for merged PRs
    → Creates issues assigned to Copilot, cc's SDK team
      → Skill updater agent researches + updates skills
        → Opens PR for team review
```

SDK teams don't need to do anything proactively — you'll get notified when a change you shipped affects a skill, and a fix PR will already be in progress.

**Links**
- [sentry-for-ai repo](https://github.com/getsentry/sentry-for-ai)
- [AGENTS.md](https://github.com/getsentry/sentry-for-ai/blob/main/AGENTS.md) — full project docs
- [Skill creator guide](https://github.com/getsentry/sentry-for-ai/blob/main/skills/sentry-sdk-skill-creator/SKILL.md) — how skills are authored
