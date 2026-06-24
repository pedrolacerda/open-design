---
name: medshifts-design-system
description: Source-backed design system for MedShifts, a hospital shift-management platform (Expo mobile + responsive web). Use when generating any MedShifts product artifact — screens, prototypes, dashboards, emails, or marketing — to apply the real "Clean Clinical" teal palette, Montserrat/Sora/Geist Mono type, four-state shift-status vocabulary, hairline-border components, and preserved brand assets instead of generic defaults.
user-invocable: true
---

# MedShifts Design System Skill

Apply the MedShifts visual system to any generated artifact. Everything in this
package is extracted from real product code, so trust these tokens over memory.

## What's inside

- `DESIGN.md` — canonical rules: theme, color, typography, spacing, layout,
  components, motion, voice, anti-patterns.
- `colors_and_type.css` — drop-in token layer (CSS custom properties for light +
  `[data-theme="dark"]`), `@font-face` Ionicons, Google-Fonts binding for
  Montserrat/Sora/Geist Mono, plus `.ms-*` helper classes (button, badge, input,
  surface).
- `README.md` — package guide, Product Overview, Preview Manifest, reuse workflow.
- `PROVENANCE.md` — extraction lineage.
- `preview/` — ten focused review cards (colors, typography, spacing, radius,
  shadows, components, brand assets).
- `assets/`, `build/`, `fonts/` — preserved logo/icon/splash files and the
  Ionicons font.
- `source_examples/` — original product source (Button, Card, Badge, ShiftCard,
  StatCard, EscalaTable, theme `*.ts`).
- `ui_kits/app/` — a runnable React/Babel applied interface kit.

## Source context

MedShifts is a hospital shift-management platform for administrators and on-call
doctors — a tabbed Expo app (iOS/Android) plus a responsive web shell sharing one
Tamagui v4 theme. Evidence was captured by the bounded GitHub intake
(`Read method: git-clone`) from `https://github.com/medshifts/design-system` into
`context/github/medshifts-design-system/`. Concrete tokens come from
`lib/theme/{tokens,themes,typography}.ts`; navigation from `app/tabs/_layout.tsx`.

## When to use this skill

Use it whenever the task targets MedShifts: shift/schedule screens, KPI
dashboards, swap/offer flows, team or patient surfaces, transactional emails, or
any marketing/prototype that must look like MedShifts. It is correct for both web
and native-styled mobile artifacts.

## How to use

Before generating any MedShifts artifact, read the package in this order:
`README.md` → `DESIGN.md` → `colors_and_type.css` → `preview/` → `assets/` →
`build/` → `fonts/` → `source_examples/` → `ui_kits/app/`.

1. **Read `README.md`, `DESIGN.md`, and `colors_and_type.css`** before writing
   anything. Skim `preview/` for the look, `assets/`/`build/`/`fonts/` for brand
   marks and the icon font, and `source_examples/` for component shapes.
2. **Bind tokens:** import/paste `colors_and_type.css`; theme with
   `data-theme="dark"`. Never invent hex outside the palette.
3. **Build components** from `source_examples/` and the `ui_kits/app/`
   composition (Sidebar + AssistantsList shift rail + ChatArea workspace +
   InputBar composer + MessageBubble shift unit). Reuse `assets/`, `build/`, and
   `fonts/` for real brand marks and icons.
4. **Self-check** against `DESIGN.md` §9 anti-patterns before shipping.

## Design system highlights

- **One teal accent:** `brand9 #1CBABA` (hover `#13A8A8`), identical in both
  modes. No second accent.
- **Four-state shift palette (fixed):** scheduled = teal, pending = amber,
  covered = violet, vacant = red — with matching surface/text tones.
- **Typography:** Montserrat (display), Sora (body), Geist Mono (numerics/times).
- **Surfaces:** off-white canvas `#FAFAF7` (light) / teal-black `#0B1414` (dark),
  white/`#11201F` cards, **1px hairline borders, shadows only when elevated**.
- **Radius:** 8 (badges) · 10 (buttons/cards/inputs) · full (dots/avatars).
- **Voice:** Brazilian Portuguese product copy; clinical, direct, reassuring.
- **Avoid:** drop shadows on standard cards, a second accent, recolored shift
  states, pure-black dark mode, body-font numerics, gradient washes, emoji icons.
