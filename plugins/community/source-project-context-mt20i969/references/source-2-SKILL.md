---
name: prunefox-design-system
description: Build on-brand PruneFox cloud/AI cost-control screens (marketing, auth, product) using the extracted forest + citrus + coral design system, tokens, components, and applied UI kit.
user-invocable: false
---

# PruneFox Design System Skill

Use this skill whenever you generate or edit a **PruneFox** surface — the public
marketing site, the customer sign-in flow, or the signed-in cost product — so the
result stays faithful to the extracted brand without re-deriving tokens.

## What's inside

- `DESIGN.md` — the authoritative visual contract (color, typography, spacing/layout, components, motion, voice, anti-patterns).
- `colors_and_type.css` + `tokens.css` — reusable color and typography tokens, radius, spacing, and the three surface scopes.
- `preview/` — focused review cards for colors, typography, spacing, radius/shadows, components, and preserved brand assets.
- `ui_kits/app/` — an applied interface kit with modular role components and a React/Babel entry that composes the real Overview.
- `assets/` — preserved brand assets: the PruneFoxMark logo, wordmark, account avatar, and monoline UI icons.

## Source context

Generated in place from the delivered Open Design project "Web Prototype." All
tokens and rules are grounded in copied source evidence — `marketing-home.html`,
`sign-in.html`, `overview.html`, `index.html`, `tokens.css`, and `HANDOFF.md` —
not invented. There was no linked GitHub repository or readable local folder for
this run, so the preserved screens are the primary evidence. See
`context/source-context.md` and `context/provenance.md`.

## When to use this skill

Use it to build new PruneFox prototypes, mockups, and applied product interfaces,
or to extend existing screens. It governs any cloud/AI cost-control design work in
this project: dashboards, marketing pages, auth flows, and data-dense panels.
Prefer it over ad-hoc styling whenever a design must read as PruneFox.

## How to use

1. Read `DESIGN.md` for the contract and anti-patterns before building.
2. Load `colors_and_type.css` then `tokens.css`, and set `data-surface="marketing|auth|product"` on a wrapper to bind the right canvas and density.
3. Open the `preview/` cards and `ui_kits/app/` to copy exact swatches, type specimens, and component shapes.
4. Reuse preserved `assets/` (logo, wordmark, avatar, icons) rather than redrawing them.
5. Keep money/%/date values on `.num` tabular figures and status as color-plus-shape.

## Design-system highlights

- **Colors:** deep forest ground, one citrus identity/focus accent, one coral "finding" signal, and a green/amber/red status trio on soft backgrounds. Indigo is retired.
- **Typography:** SF Pro Display / system sans / mono stack (production Inter); fluid display scale, tabular numerics, and the outlined `-webkit-text-stroke` headline flourish (once per surface).
- **Spacing & radius:** 4px rhythm, `--radius 10px` controls / `--radius-lg 14px` panels, 264px product sidebar, answer-before-filters scope bar.
- **Icons & assets:** monoline inline SVG only, PruneFoxMark shield with a citrus face — no emoji, no icon font.
- **Layout & interaction:** three surface scopes, 3px citrus focus ring, hover that shifts background not foreground, and `prefers-reduced-motion` support throughout.
