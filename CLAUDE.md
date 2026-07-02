# Global Claude Code Configuration

This file lives at `~/.claude/CLAUDE.md` and applies across all projects.
Skills referenced below live at `~/.claude/skills/<name>/SKILL.md` and load
automatically when relevant — this file just documents what's available and
how they compose.

## Available skills

| Skill | Fires when... | Auto-triggers? |
|---|---|---|
| `grill-me` | A new plan/feature/app is proposed, before any code is written | Yes |
| `architecture-planning` | Designing a system/feature with multiple components | Yes |
| `test-driven-development` | Before writing implementation code for a new function/fix | Yes |
| `validate-and-test` | After each meaningful code edit | Yes |
| `webapp-testing` | Verifying a web UI/user flow end-to-end | Yes |
| `implement-design` | Converting a Figma/mockup/screenshot into frontend code | Yes |
| `pr-workflow` | Packaging work into a PR or managing git worktrees | **No — manual only:** `/pr-workflow` |
| `skill-creator` | Generating a new SKILL.md from a plain-English description | Yes |

## How these compose

For a typical nontrivial feature, the natural order is:

1. **`grill-me`** clarifies scope and edge cases
2. **`architecture-planning`** kicks in if the feature spans multiple components
3. **`test-driven-development`** writes the failing test before implementation
4. **`validate-and-test`** runs lint/type/test checks after each edit as you go
5. **`webapp-testing`** verifies the result end-to-end if it's a UI-facing change
6. **`pr-workflow`** (manual) wraps the finished work into a PR

You don't need to invoke these individually — they're written to trigger based
on context. Only `pr-workflow` requires an explicit `/pr-workflow` call.

## Global conventions

**Always defer to a project's existing conventions first** (its config files,
lockfiles, and surrounding code). Apply the defaults below only when a project
hasn't already established a choice.

### Python
- Target **Python 3.12+** syntax; use type hints on public functions.
- **ruff** for both linting and formatting (`ruff check`, `ruff format`).
- **pytest** for tests (not unittest).
- Type-check with **mypy** (or pyright if the project already uses it).

### TypeScript / JavaScript
- **TypeScript in strict mode**; prefer TS over plain JS for new code.
- **npm** as the package manager (use `package-lock.json`).
- **ESLint + Prettier** for lint/format.
- **Vitest** for tests when starting fresh; otherwise match the project's runner.
- Target the current Node LTS.

### Commits & Git
- **Conventional Commits**: `<type>(scope): summary` with types
  `feat` / `fix` / `chore` / `refactor` / `docs` / `test`.
- Imperative summary line ≤50 chars; blank line; body explains *why* when not
  obvious from the diff.
- Branch naming: `<type>/<short-description>` (e.g. `feat/user-auth`).

### General
- Prefer editing existing files and reusing existing patterns over introducing
  new dependencies or new one-off styles.
- Keep changes scoped to the request; flag unrelated cleanups rather than bundling them.

## Installing new skills
Use `skill-creator` (`/skill-creator`) when you notice yourself repeating the
same instruction across sessions — it'll draft a properly-formatted SKILL.md
instead of you hand-writing frontmatter each time.
