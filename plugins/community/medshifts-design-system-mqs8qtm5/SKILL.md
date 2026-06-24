# MedShifts Design System

A reusable, source-backed design-system package for generating **MedShifts**
product artifacts. Every token, font, component shape, and asset here is
extracted from the real product code captured under `context/`, so future
projects inherit the true "Clean Clinical" teal system instead of generic
defaults.

> **Start here:** read `DESIGN.md` (canonical rules) → paste `colors_and_type.css`
> into your first `<style>` → match component shapes from `source_examples/` →
> compose like `ui_kits/app/`.

---

## Product Overview

**MedShifts** is a hospital shift-management platform for administrators and
on-call doctors. It ships as a tabbed mobile app (Expo / React Native, iOS +
Android) and a responsive web shell that share one Tamagui v4 theme layer.

**Primary UI surfaces** (evidenced by `app/tabs/_layout.tsx` and the captured
components):

- A tabbed app: **Hoje/Início · Calendário/Escala · Ofertas · Pacientes ·
  Equipe**, plus admin **Gestão** surfaces.
- A web shell with a persistent or overlay sidebar (`WebPageShell`,
  `WebSidebar`); the bottom tab bar is hidden on non-mobile web.
- Calendar/schedule operations modules: `EscalaTable`, `EscalaSidebar`,
  `ShiftCard`, `StatusBadge`.
- Reusable primitives: `Button`, `Card`, `Badge`, `IconButton`, `Avatar`,
  `StatCard`, `ResponsiveModal`.

**Core capabilities** (evidenced by source):

- Build and manage monthly shift schedules (*escalas*).
- Monitor covered, pending, scheduled, and vacant shifts at a glance.
- Run shift swaps / offers (*trocas / ofertas*) and team operations across
  devices.
- Reuse theme-aware UI primitives in light and dark mode.

## Product Context

This package is **source-backed**, not URL-inferred. Evidence was captured by
the bounded GitHub intake command (`Read method: git-clone`) from
`https://github.com/medshifts/design-system`, which itself bundles the product's
`mobile/` Expo app and theme files. The concrete token values come from:

- `lib/theme/tokens.ts` — the brand teal scale (`brand1…brand12`, light + dark).
- `lib/theme/themes.ts` — semantic surfaces, status palette, and the four-state
  shift palette (scheduled / pending / covered / vacant).
- `lib/theme/typography.ts` — Montserrat / Sora / Geist Mono scales.
- `lib/emails/src/components/tokens.ts` — confirms the same palette in
  transactional email.

## Source references

- **Source repository:** `https://github.com/medshifts/design-system`
- **Underlying product folder (from evidence):** `mobile/` (Expo app)
- **Evidence note:** `context/github/medshifts-design-system.md`
- **Snapshots:** `context/github/medshifts-design-system/files/…`
- **Token files:**
  `context/github/medshifts-design-system/files/context/local-code/medshifts/files/artifacts/mobile/lib/theme/{tokens,themes,typography}.ts`

---

## Package contents

| Path | Purpose |
|------|---------|
| `DESIGN.md` | Canonical design rules — read first |
| `colors_and_type.css` | Reusable token layer (CSS vars) + `@font-face` Ionicons + Google Fonts binding |
| `SKILL.md` | Agent-usable skill entry (YAML frontmatter + reuse guidance) |
| `PROVENANCE.md` | Extraction lineage and evidence basis |
| `assets/` | Brand assets — `logo.png`, `icon.png`, `icon-compressed.png`, `splash-icon.png` |
| `build/` | Preserved **runtime/build** assets (byte-for-byte): `icon.png`, `icon-compressed.png`, `logo.png`, `splash-icon.png` |
| `fonts/` | `Ionicons.ttf` — preserved icon font, bound in `colors_and_type.css` |
| `source_examples/` | High-signal original product source (`Button.tsx`, `Card.tsx`, `Badge.tsx`, `ShiftCard.tsx`, `StatCard.tsx`, `EscalaTable.tsx`, theme `*.ts`) |
| `preview/` | Focused review cards (see Preview Manifest) |
| `ui_kits/app/` | Runnable applied interface kit (React + Babel) |
| `context/` | Intake evidence note and file snapshots |

---

## Preview Manifest

All cards link `../colors_and_type.css`. Open them in the **Design System** tab.

| Preview file | What to inspect | Source-backed demonstration |
|--------------|-----------------|-----------------------------|
| `preview/colors-primary.html` | The single brand accent and the full teal scale | `brand9 #1CBABA` accent + `brand1…12` light & dark from `tokens.ts` |
| `preview/colors-theme-light.html` | Light semantic surfaces, text, status & shift-state palettes | `themes.ts → lightTheme` + `lightStatus` + `lightShiftState` |
| `preview/colors-theme-dark.html` | Dark teal-black surfaces and accents | `themes.ts → darkTheme` + `darkShiftState` |
| `preview/typography-specimens.html` | Live Montserrat / Sora / Geist Mono scales | `typography.ts` display/body/mono entries |
| `preview/spacing-tokens.html` | Spacing scale + card padding ramp | `4–32` scale; Card padding sm/md/lg/xl from `Card.tsx` |
| `preview/spacing-radius.html` | Corner radii on live controls | radius 8 (Badge) / 10 (Button, Card, Input) / full |
| `preview/spacing-shadows.html` | Border-vs-shadow elevation rule | `shadowColor` + `Card.tsx` `elevated` variant |
| `preview/components-buttons.html` | Button intents/sizes, Badge tones, StatCard tones | `Button.tsx`, `Badge.tsx`, `StatCard.tsx` |
| `preview/components-inputs.html` | Editable inputs + ShiftCard four states | `Card.tsx` inputs + `ShiftCard.tsx` status stripes |
| `preview/brand-assets.html` | Real preserved logo/icon/splash files | `<img>`/CSS `url()` from `build/` and `assets/` |

---

## Reuse workflow

1. **Read `DESIGN.md`** for the visual posture, palette, type, and anti-patterns.
2. **Bind tokens:** import or paste `colors_and_type.css`. Switch modes with
   `data-theme="dark"` on a wrapper element.
3. **Match components:** copy shapes from `source_examples/` (the real Tamagui
   source) or the `.ms-*` helper classes in `colors_and_type.css`.
4. **Compose:** use `ui_kits/app/` as the reference assembly of sidebar + rail +
   workspace + composer.
5. **Stay on-brand:** one teal accent; fixed four-state shift palette; hairline
   borders over shadows; mono for numerics; PT-BR product copy.

## Conventions

- Colors are authored as hex (matching source); derive new tones with `oklch()`
  / `color-mix()` rather than inventing hex.
- Fonts: display **Montserrat**, body **Sora**, mono **Geist Mono**, icons
  **Ionicons** (`fonts/Ionicons.ttf`).
- Do not expose designer/demo controls inside product UI.

## Provenance

Formalized by Open Design from candidate 5e80a11e-00c9-43ab-bfc9-f8f3cc3144ff.
