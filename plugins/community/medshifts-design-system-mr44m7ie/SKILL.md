---
name: medshifts-design-system
description: Clean Clinical design system extracted from the MedShifts hospital shift-management product — teal accent, fixed four-color shift-state vocabulary, mono numerics, hairline surfaces. Use it to build MedShifts-aligned prototypes, dashboards, and app screens.
user-invocable: true
---

# MedShifts Design System

A reusable Open Design package that captures the MedShifts "Clean Clinical" visual
language as tokens, documentation, previews, preserved brand assets, real fonts, and an
applied UI kit.

## What is inside

- **Tokens** — `colors_and_type.css`: colors, typography, spacing, radius, shadows, and the
  fixed shift-state vocabulary as CSS variables, with the preserved `fonts/` bound via
  `@font-face`/`@import`.
- **Documentation** — `DESIGN.md` (canonical) and `BRAND.md` (prose guide).
- **Preview cards** — `preview/*.html` for colors, typography, spacing, radius/shadows,
  components, and brand assets.
- **Applied UI kit** — `ui_kits/app/` with modular `components/` and a runnable `index.html`.
- **Preserved assets & fonts** — `assets/`, `build/`, `fonts/`, and original `source_examples/`.

## Source Context

The system is measured from real **evidence** captured by the bounded GitHub intake from
three **repositories**: `medshifts/medshifts` (Expo/Tamagui app + `docs/DESIGN.md`),
`medshifts/medshifts-landing-page` (`app/globals.css`), and `medshifts/design-system`.
The **source** snapshots live under `context/github/`; every token traces back to them.

## When to use this skill

Use this skill when you are **building** MedShifts-aligned **artifacts**: hospital
shift-management **prototypes**, scheduling dashboards, on-call rosters, admin **interfaces**,
or mobile app screens that must match the product's clinical, high-legibility **design**.
Reach for it whenever a brief references MedShifts or an Escala/plantão workflow.

## How to use

1. Read `README.md` for the package map and `DESIGN.md` for rules and provenance.
2. Link `colors_and_type.css` into your HTML so tokens and the preserved `fonts/` apply.
3. Review `preview/` cards to confirm the visual language before building.
4. Copy or compose the applied kit at `ui_kits/app` (its `index.html` loads
   `../../colors_and_type.css`), and pull preserved brand marks from `assets/` or `build/`.
5. Preserve and extend, don't reinvent: reuse `source_examples/` and `fonts/` as-is.

## Design System Highlights

- **Colors** — one teal accent (`#1CBABA`) on a warm off-white canvas; a fixed four-color
  shift-state vocabulary (scheduled / pending / covered / vacant).
- **Typography** — Montserrat display, Sora body, Geist Mono for every numeric.
- **Spacing & radius** — a 4px spacing grid and 10px-dominant radius.
- **Shadows & layout** — restrained elevation; 1px hairlines and a 240px collapsing sidebar
  do the structural work.
- **Icons & interaction** — Ionicons; snappy press/hover states, teal focus rings, and
  reduced-motion support.

## Provenance

Formalized by Open Design from candidate 9463b173-9022-4d56-9f8a-30111f37ce6a.
