---
name: webapp-testing
description: Use when testing a web application's UI end-to-end, verifying a page renders correctly, or checking that a user flow (login, form submission, navigation) works. Automates headless browser testing with Playwright and captures screenshots.
---

# Webapp Testing

## Purpose
Automates end-to-end UI verification instead of relying on the user to manually click through the app and report back. Produces visual proof (screenshots) alongside pass/fail results.

## When this activates
- After implementing or changing a UI feature, to verify it actually works in-browser
- The user asks to test a page, flow, or interaction
- Debugging a UI bug that's hard to diagnose from code alone

## Instructions

1. **Confirm the app is running.** Check for a dev server; start one if needed and note the local URL.
2. **Use Playwright (headless) via terminal/script** to drive the browser:
   - Navigate to the target page/route
   - Perform the interaction sequence (click, fill, submit, wait for navigation/state change)
   - Assert on the expected outcome (element visible, text present, URL changed, no console errors)
3. **Capture a screenshot** at key checkpoints (initial state, after interaction, final state) — save to a predictable path so the user can review visually.
4. **Check the browser console** for errors/warnings during the flow, not just visual correctness.
5. **Report results as a log**: step taken → expected outcome → actual outcome → pass/fail, with screenshot references.

## Example flow
```
1. Navigate to /login
2. Fill email + password fields
3. Click submit
4. Assert redirect to /dashboard
5. Assert "Welcome" text visible
6. Screenshot: dashboard-after-login.png
```

## What NOT to do
- Don't claim a flow "works" without actually running it through the browser — reading the code is not equivalent to testing it
- Don't skip error/console-log checks even if the visual result looks correct

## Stop condition
A full log of steps with pass/fail status and screenshots attached, covering the requested flow end-to-end.
