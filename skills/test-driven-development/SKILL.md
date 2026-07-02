---
name: test-driven-development
description: Use before writing any implementation code for a new feature, function, or bugfix. Enforces the Iron Law - a failing test must exist and be confirmed to fail before implementation code is written.
---

# Test-Driven Development

## The Iron Law
**No implementation code is written until a test exists for it AND that test has been run and confirmed to fail for the expected reason.**

This is not a suggestion — do not implement first and "add tests after" even if it feels faster. Tests written after the fact tend to validate what the code does rather than what it should do.

## When this activates
- Before implementing any new function, feature, endpoint, or bugfix
- Especially important for bug fixes: write a test that reproduces the bug *first*, confirm it fails, then fix

## Instructions

1. **Understand the requirement.** What is the function/feature/fix supposed to do? What are the edge cases (empty input, null, boundary values, error states)?
2. **Write the test(s) first.** Cover the happy path plus at least one edge case. Use the project's existing test framework and conventions (check for existing test files to match style).
3. **Run the test and confirm it fails.** It must fail *for the reason you expect* (e.g., "function not defined" or "assertion mismatch") — not because of a typo or unrelated setup error. If it fails for the wrong reason, fix the test first.
4. **Write the minimum implementation** needed to make the test pass. Resist adding unrequested functionality.
5. **Run the test again and confirm it passes.**
6. **Refactor if needed**, then re-run tests to confirm they still pass.

## Bug fixes specifically
For bug fixes, step 1-2 means: write a test that reproduces the reported bug. Confirm it fails against the current (buggy) code. Only then fix the bug and confirm the test now passes. This proves the fix actually addresses the reported issue, not just "looks right."

## What NOT to do
- Do not write implementation and tests in the same pass "to save time"
- Do not skip confirming the test fails first — an untested test can pass for the wrong reason
- Do not weaken a test to make it pass instead of fixing the implementation

## Stop condition
Report which tests were written, confirm they failed before implementation and pass after, before considering the task complete.
