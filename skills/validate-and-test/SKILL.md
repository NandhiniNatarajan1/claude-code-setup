---
name: validate-and-test
description: Use after every meaningful code edit during iterative development, as a lightweight quality gate. Runs type checking, linting, and unit tests between iterations to catch issues immediately rather than at the end.
---

# Validate and Test

## Purpose
Cheap, fast quality gate that runs *between* iterations, not just at the end of a task. Catches type errors, lint violations, and broken tests as they're introduced, when they're a one-line fix instead of a debugging session later.

## When this activates
- After writing or editing any non-trivial chunk of code (roughly: after each function, file, or logical unit — not after every single character)
- Before telling the user a change is complete

## Instructions

1. **Detect the toolchain.** Check the project for config files to determine what's in use, e.g.:
   - Python: `pyproject.toml`, `ruff.toml`, `mypy.ini`, `pytest.ini`
   - JS/TS: `.eslintrc*`, `tsconfig.json`, `package.json` scripts
   - Don't guess — if no config is found, ask or use sane defaults for the language rather than skipping validation entirely.
2. **Run type checking** (e.g., `mypy`, `tsc --noEmit`) if the project uses typed code.
3. **Run the linter** (e.g., `ruff check`, `eslint`) and fix violations directly rather than just reporting them, unless the fix would change behavior — then flag it to the user.
4. **Run the relevant unit tests** — scoped to the affected module/file when the full suite is slow, full suite before declaring the task done.
5. If any step fails, fix and re-run before moving to the next iteration. Do not stack multiple unvalidated changes on top of each other.

## What NOT to do
- Don't silence lint errors with blanket ignores/suppressions unless the user explicitly agrees the rule doesn't apply
- Don't skip this step because "it's a small change" — small changes are exactly where an unnoticed typo slips through

## Stop condition
Report a one-line summary per iteration: "lint: clean, types: clean, tests: 12/12 passing" (or the actual failures and how they were resolved).
