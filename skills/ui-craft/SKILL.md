---
name: ui-craft
description: Use when building, restyling or reviewing any frontend UI (page, component, dashboard, landing page, app screen, HTML artifact). Prevents generic AI-default design ("UI slop") by forcing a direction before code and a slop review after. Also use for "review this UI", "does this look AI-generated", /ui-craft.
user-invocable: true
---

# UI Craft

LLMs converge on the average interface. Your job is to make choices the average would not,
and to cut what exists only for decoration. Every element must orient the user, show a
state, or reduce friction. If it does none of these, delete it.

## Phase 1: Direction (before any code)

Write 4 lines, in the reply or a code comment, before writing UI:

1. **Domain and user:** who uses this, in what situation (trader at 3am, musician mid-session).
2. **Tone:** one concrete reference that fits the domain (a tool, publication, physical
   object), not "modern and clean".
3. **Type:** one display face + one body face, and why they fit the domain. Do not default
   to Inter/Roboto/Arial/system. Do not default to the "tasteful AI" set either
   (Space Grotesk, Fraunces, Playfair, Cormorant + JetBrains Mono) unless the domain calls
   for it. Use weight and size contrast decisively (e.g. 300 vs 800, size jumps of 2-3x).
4. **Color:** neutrals plus one accent. Each color has a semantic role (action, danger,
   success, selection). Name tokens by role (`--color-action`), never `--gradient-start`.

If the project already has a design system, tokens or a component library, use it and
skip 3-4. Consistency with the codebase beats novelty.

## Phase 2: Build rules

- **Hierarchy over uniformity.** The primary thing is bigger, heavier, closer. Not every
  card gets the same size, radius and padding.
- **Structure with space and type,** not with borders. No card inside a card. No grid of
  12 identical bordered cards.
- **States are part of done:** empty (tells the user what to do first), loading,
  network error, invalid field (says what is wrong and how to fix it, in plain words).
- **Progressive disclosure:** show what the current step needs; reveal the rest on demand.
- **Motion only for state change or attention:** button/input feedback, an item
  appearing, a background job in flight. No decorative fades on everything.
  CSS-only for HTML; the project's motion library for React. Respect
  `prefers-reduced-motion`.
- **Copy is literal.** Say what the thing does, in the user's words.
  Banned: Elevate, Supercharge, Unleash, Streamline, Empower, Unlock, Seamless, Intuitive,
  Transform, "all-in-one", "without limits". Hints do not repeat the button label.
- **No leaked context.** Copy never mentions the stack, the prompt, "processed locally",
  "real data, no mocks", or raw DB field names.
- **Badges only for exceptional or dynamic states** (ERROR, DISCONNECTED,
  SYNCING 3 left). No LIVE/ACTIVE/VERIFIED on static things. No pulsing dots on idle.
- **No emoji in headings, buttons or labels.** One icon set (the project's, else Lucide),
  single weight, only where the icon adds meaning.
- **No decorative furniture:** no monospace eyebrows (`// 01 OVERVIEW`), no `//` on
  headings, no purple/indigo default (#6366f1, #8b5cf6), no 135deg gradients, no aurora
  blobs, no colored left-edge strip on panels.
- **Accessibility is not optional:** text contrast >= 4.5:1, visible focus, labels on
  inputs, hit targets >= 40px.

## Phase 3: Slop review (before saying done)

Look at the rendered result (screenshot, browser, or preview), not only the code.
Then check each line and fix failures:

| Check | Fails when |
|---|---|
| Motivation | an animation, gradient or border exists "because it looked plain" |
| Hierarchy | eye has no obvious first place to land |
| States | empty, loading, error or invalid state missing |
| Copy | marketing verbs, generic headline, repeated labels |
| Leakage | copy mentions tech stack, prompt or implementation |
| Telemetry | badge or pulse on a static or default state |
| Containers | nested cards, uniform card grid |
| Icons | emoji or mixed icon sets |
| Palette | purple default or color with no role |
| Domain fit | looks the same as it would for any other product |

Finish with three questions, answered in one line each in the reply:
1. Does this feel like it came from somewhere specific?
2. Does it have a voice?
3. Would the user notice if it disappeared?

If any answer is no, say what you would change, and change it if in scope.

## Review mode

When asked only to review existing UI: run Phase 3 and report one line per failure as
`file:line - smell - fix`. Change nothing unless asked.
