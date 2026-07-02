---
name: implement-design
description: Use when converting a Figma design, mockup, screenshot, or visual spec into production frontend code. Extracts spacing, color, typography tokens, and animation structure to match the source design precisely.
---

# Implement Design

## Purpose
Bridges the gap between "here's a design" and pixel-accurate production code. Prevents the common failure of frontend output that's structurally close but visually off (wrong spacing scale, approximate colors, missing motion).

## When this activates
- The user provides a Figma link, image, or mockup and asks for it to be built
- Refining existing UI to match a provided design more precisely

## Instructions

1. **Extract design tokens first**, before writing component code:
   - Colors (exact hex/rgb values, not "close enough")
   - Spacing scale (padding/margin values — look for a consistent unit, e.g., 4px/8px grid)
   - Typography (font family, weights, sizes, line-height)
   - Border radius, shadows, and other repeated visual patterns
2. **Identify the component structure** — what repeats (cards, list items) vs. what's unique (page-level layout).
3. **Match responsive behavior** if multiple breakpoints are shown or implied — don't assume desktop-only.
4. **Recreate animations/transitions** if specified: note trigger (hover, load, click), duration, and easing curve rather than defaulting to generic transitions.
5. **Compare the built result against the source** — check spacing, alignment, and color match before considering it done, not just "does it look roughly right."
6. Use the project's existing design system/component library if one exists rather than introducing new one-off styles.

## What NOT to do
- Don't approximate colors/spacing with "close enough" values when exact ones are available from the design
- Don't ignore hover/focus/active states shown in the design in favor of just the default state
- Don't introduce a new styling approach (e.g., inline styles) if the project already has a convention (Tailwind, CSS modules, styled-components)

## Stop condition
Built component visually matches the source design's tokens (color, spacing, typography) and behavior (responsive, interactive states) — flag any spec ambiguity rather than guessing silently.
