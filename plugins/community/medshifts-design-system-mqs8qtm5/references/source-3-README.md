# MedShifts Applied UI Kit (`ui_kits/app/`)

A runnable, source-backed slice of the MedShifts product — the **"Hoje"**
(Today) operations surface — assembled from the design-system tokens in
`colors_and_type.css`. Open `index.html` in a browser; it boots React via
Babel-standalone and renders the composed app shell with light/dark theming,
shift selection, filtering, and a working swap-offer composer.

## Structure

```
ui_kits/app/
├── index.html                 # runnable entry: loads React + Babel + colors_and_type.css, renders <App/>
└── components/
    ├── App.jsx                # product shell — composes every role below, owns theme + selection state
    ├── Sidebar.jsx            # primary navigation (web WebSidebar: Hoje/Calendário/Ofertas/Pacientes/Equipe/Gestão)
    ├── AssistantsList.jsx     # list/rail role — filterable list of upcoming shifts (the on-call shift rail)
    ├── MessageBubble.jsx      # message/comment role — atomic shift unit: hairline card, status stripe, mono time
    ├── ChatArea.jsx           # main workspace role — "Hoje" KPI StatCards + selected-shift detail & actions
    └── InputBar.jsx           # input/composer role — swap-offer sheet with textarea + validation
```

> Filenames follow the Claude Design role vocabulary (sidebar / list rail /
> message bubble / chat area / input bar); the **content** is product-accurate
> MedShifts shift-management UI.

## How it runs

`index.html` follows the Claude Design entry contract:

1. Loads `react@18.3.1`, `react-dom@18.3.1`, and `@babel/standalone@7.29.0`.
2. Loads the package token layer with `<link rel="stylesheet" href="../../colors_and_type.css">`.
3. Loads each component as `<script type="text/babel" src="components/*.jsx">`.
4. Each component file assigns its browser global (`window.App`, `window.Sidebar`,
   `window.AssistantsList`, `window.MessageBubble`, `window.ChatArea`,
   `window.InputBar`).
5. A final inline script does `ReactDOM.createRoot(...).render(<App/>)`.

Theme switches by toggling `data-theme="dark"` on `<html>` (handled by `App.jsx`).

## Usage workflow

- **Reuse a component:** copy the `.jsx` file and the matching `.ms-*` rules from
  `index.html`'s `<style>` block, or lift the pattern into your own framework.
- **Restyle globally:** every color, font, radius, and spacing value comes from
  `../../colors_and_type.css` custom properties — override the `:root` /
  `[data-theme="dark"]` tokens, not the components.
- **Extend:** add a new screen by following `TodayWorkspace.jsx` (uses the
  StatCard tone scale and the shift-state palette).

## Design notes

- **Border-defined, not shadowed.** Cards, rail items, and KPIs use a 1px
  hairline; the only shadow is on the floating `OfferComposer` sheet.
- **Status is fixed.** Stripes, badges, and KPI indicators read the four
  shift-state tokens (`--scheduled` teal / `--pending` amber / `--covered`
  violet / `--vacant` red). Never recolored ad hoc.
- **Mono for numerics.** Times (`07:00`), KPI values, and CRM codes use Geist
  Mono; titles use Montserrat; everything else is Sora.
- **PT-BR copy**, matching the real product surface.

## Source basis

Modeled directly on the captured product code:

- `app/tabs/_layout.tsx` → `Sidebar` nav routes.
- `components/ShiftCard.tsx` → `MessageBubble` (stripe + date block + mono time).
- `components/StatCard.tsx` → the KPI tiles in `ChatArea`.
- `components/ui/Button.tsx`, `Badge.tsx`, `Card.tsx` → `.ms-btn`, `.ms-badge`,
  `.ms-surface` shapes.
- `lib/theme/themes.ts`, `typography.ts` → all tokens via `colors_and_type.css`.

Originals are preserved under `../../source_examples/` and the intake snapshots
under `../../context/github/medshifts-design-system/`.
