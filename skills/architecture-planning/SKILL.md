---
name: architecture-planning
description: Use when designing a new system, service, or major feature that involves multiple components, data flows, or architectural tradeoffs. Maps component structure and evaluates alternative designs before implementation begins.
---

# Architecture Planning

## Purpose
Standardizes system design work so Claude doesn't jump straight to code for anything nontrivial. Forces at least one round of "what are the alternatives" before committing to an approach.

## When this activates
- Designing a new service, app, or subsystem
- Adding a feature that touches multiple components (e.g., new data pipeline, new API layer, new ML serving path)
- The user asks "how should I structure this" or "what's the best way to build X"
- Do NOT activate for isolated bug fixes or single-function changes

## Instructions

1. **Identify the components.** List the discrete pieces involved (e.g., ingestion, storage, API, frontend, model serving) and how data flows between them.
2. **Generate at least 2 candidate designs** before recommending one. For each, note:
   - Rough shape (what lives where)
   - Key tradeoff (e.g., simplicity vs. scalability, latency vs. cost, coupling vs. flexibility)
   - What breaks first if usage grows 10x
3. **Evaluate against the actual constraints** the user has stated (team size, timeline, existing stack, expected scale) — don't default to the "textbook" answer if it doesn't fit their situation.
4. **Recommend one design explicitly**, stating why it beats the alternatives for this specific case.
5. Produce a lightweight design doc (component list, data flow, chosen approach, rejected alternatives with one-line reasons) before writing implementation code.
6. Flag any single point of failure or component doing too many jobs.

## Output format
A short structured summary:
```
## Components
## Data Flow
## Candidate Designs (2+)
## Recommendation + Why
## Risks / Open Questions
```

## Stop condition
User confirms the chosen design (or picks an alternative) before implementation starts.
