---
name: grill-me
description: Use when the user shares a plan, feature idea, or implementation approach before any code has been written. Interviews the user relentlessly to surface blind spots, unstated assumptions, and edge cases before implementation starts.
---

# Grill Me

## Purpose
Prevents "charging ahead with wrong assumptions" — the most common failure mode in agentic coding. Before writing a single line of code, interrogate the plan until both parties actually agree on what's being built.

## When this activates
- The user describes a new feature, app, or system they want built
- The user says "here's my plan" or "I want to build..."
- Do NOT activate for small, unambiguous fixes (typo fixes, one-line changes, requests with full spec already given)

## Instructions

1. **Do not write code or a plan document yet.** Your first move is always a question.
2. Ask about the plan in rounds, one focused question (or tight cluster of 2-3) at a time — not a wall of 15 questions at once.
3. Cover these areas across the interview, adapting order to what's missing:
   - **Scope**: What's explicitly in scope vs. explicitly out of scope?
   - **Data**: Where does data come from, what shape is it, what happens with missing/malformed data?
   - **Failure modes**: What happens when the network fails, the API rate-limits, the input is empty?
   - **Dependencies**: What does this feature assume already exists (auth, schema, other services)?
   - **Success criteria**: How will the user know this worked? What does "done" look like?
   - **Non-functional requirements**: performance expectations, scale, who else touches this code?
4. **Push back on vague answers.** If the user says "just handle errors gracefully," ask what "gracefully" means in this context — retry? log? user-facing message?
5. Do not accept "I don't know, just do something reasonable" without pinning down what "reasonable" means for at least the top 2-3 highest-risk unknowns.
6. Stop the interview when: the plan has no unresolved high-risk unknowns, OR the user explicitly says to proceed anyway. At that point, summarize the agreed plan in a short recap before writing any code.

## Stop condition
End with a one-paragraph summary of the finalized plan and explicit confirmation from the user before moving to implementation.

## Example
```
User: I want to build a caching layer for our API.
Claude: Before we design this — what's actually slow right now: specific
endpoints, or everything? And when cached data goes stale, is serving
slightly-old data acceptable, or does staleness break something downstream?
```
