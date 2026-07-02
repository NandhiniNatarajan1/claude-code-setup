# Global Claude Code Setup

My personal global configuration for [Claude Code](https://claude.com/claude-code) —
a global `CLAUDE.md`, shared settings, and a set of reusable skills that live in
`~/.claude/` and apply across all projects.

> **Note:** This repo *is* my live `~/.claude/` directory. A whitelist
> `.gitignore` tracks only the shareable pieces below — credentials, sessions,
> history, and caches are never committed.

## What's here

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Global instructions + conventions loaded into every session |
| `settings.json` | Shared editor/config preferences (theme, update channel) |
| `skills/` | Reusable skills that auto-trigger based on context |

## Skills

| Skill | Fires when… | Auto-triggers? |
|---|---|---|
| `grill-me` | A new plan/feature is proposed, before any code | Yes |
| `architecture-planning` | Designing a system/feature with multiple components | Yes |
| `test-driven-development` | Before writing implementation code | Yes |
| `validate-and-test` | After each meaningful code edit | Yes |
| `webapp-testing` | Verifying a web UI/flow end-to-end | Yes |
| `implement-design` | Converting a Figma/mockup into frontend code | Yes |
| `pr-workflow` | Packaging work into a PR / managing worktrees | No — `/pr-workflow` |
| `skill-creator` | Generating a new SKILL.md ([official](https://github.com/anthropics/skills)) | Yes |

## Install on a new machine

```bash
git clone https://github.com/NandhiniNatarajan1/claude-code-setup.git ~/.claude
```

Claude Code discovers everything under `~/.claude/` automatically.

> If you already have a `~/.claude/`, clone elsewhere and copy `CLAUDE.md` +
> `skills/` in manually so you don't clobber your existing credentials.
