---
name: pr-workflow
description: Use when the user asks to package finished work into a pull request, or wants to manage parallel work across git worktrees/branches. Standardizes branch naming, commit organization, and PR descriptions.
disable-model-invocation: true
---

# Git Worktrees & PR Workflow

## Purpose
Wraps up terminal work cleanly instead of leaving messy, unreviewable diffs. Manual-invoke only (`/pr-workflow`) since it touches git state — you don't want this triggering automatically mid-task.

## When to invoke
- `/pr-workflow` when a chunk of work is ready to become a PR
- When you want to work on multiple branches in parallel without stashing/switching

## Instructions

### Git worktrees (parallel work)
1. Use `git worktree add ../<branch-name> <branch-name>` to check out a branch into its own directory instead of switching in place.
2. Keep worktree directory names matching branch names for clarity.
3. Clean up with `git worktree remove` once the branch is merged or abandoned.

### Preparing a PR
4. **Review the full diff** against the original task/spec before packaging anything — flag any unrelated or unrequested changes for the user to confirm.
5. **Organize commits** logically (squash noisy WIP commits; keep commits atomic and each one buildable/testable in isolation) unless the user's convention is to preserve full history.
6. **Branch naming**: `<type>/<short-description>` (e.g., `feat/user-auth`, `fix/null-pointer-checkout`) — match the user's existing convention if one is visible in recent branches.
7. **Commit message format**: short imperative summary line (≤50 chars), blank line, then body explaining *why* if not obvious from the diff.
8. **PR description** should include: what changed, why, how it was tested, and any follow-up work intentionally left out of scope.

## What NOT to do
- Don't force-push over a branch others may be using without confirming
- Don't open the PR without running lint/tests first (compose with `validate-and-test`)

## Stop condition
Branch pushed, PR description drafted (or PR opened if the user has `gh` CLI configured and asked for it directly), summary given to the user for final review before merge.
