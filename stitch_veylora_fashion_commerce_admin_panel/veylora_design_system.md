---
name: "VEYLORA Admin Design System"
description: "Premium dark editorial design system for the VEYLORA India fashion discovery and Amazon.in affiliate admin platform."
---

## Overview

VEYLORA Admin is a luxury dark-editorial administration platform built for managing an India-focused fashion discovery and Amazon.in affiliate catalogue. The aesthetic balances the restraint of a couture house's internal system with the clarity and precision of a modern SaaS operations console.

Surfaces are layered in deep obsidian and charcoal tones, anchored by warm ivory typography and restrained champagne-gold accents reserved strictly for primary actions, active navigation states, and key status indicators. No bright neon hues, glassmorphism, heavy drop shadows, or decorative gradients are used.

## Colors

The palette is strictly dark-mode editorial. Warm ivory (`#F3EFE7`) and muted grey (`#96969B`) sit over stepped charcoal surfaces (`#101113` → `#141518` → `#1A1B1F` → `#202126`) separated by crisp `1px` `#303136` borders. Champagne gold (`#C8A96E`) is used sparingly for primary CTAs, active sidebar indicators, and featured badges.

- **Background & Surfaces:** Stepped neutral darks without pure `#000000` to prevent text halation.
- **Primary Accent:** Champagne gold (`#C8A96E`) paired with deep charcoal text (`#141518`) on filled buttons.
- **Semantic Status:** Muted emerald, muted amber, and refined muted red used exclusively for availability, publication, validation, and system health states.

```yaml
colors:
  background: "#101113"
  on-background: "#F3EFE7"
  sidebar: "#141518"
  on-sidebar: "#F3EFE7"
  surface: "#1A1B1F"
  on-surface: "#F3EFE7"
  surface-elevated: "#202126"
  on-surface-elevated: "#F3EFE7"
  surface-hover: "#26282E"
  on-surface-hover: "#F3EFE7"
  muted: "#96969B"
  border: "#303136"
  border-subtle: "#242529"
  primary: "#C8A96E"
  on-primary: "#141518"
  primary-hover: "#D6BA82"
  on-primary-hover: "#141518"
  primary-container: "#262016"
  on-primary-container: "#E3C285"
  success: "#2F855A"
  on-success: "#FEFEFD"
  success-container: "#15261E"
  on-success-container: "#68C194"
  warning: "#B78338"
  on-warning: "#101113"
  warning-container: "#282014"
  on-warning-container: "#E0AF67"
  error: "#A84848"
  on-error: "#F3EFE7"
  error-container: "#2A1617"
  on-error-container: "#E58A8A"
  neutral-container: "#24252A"
  on-neutral-container: "#C7C6CB"
```

## Typography

**Plus Jakarta Sans** serves as the single variable sans-serif family for both headings and interface copy, creating an authoritative, contemporary editorial voice with generous x-height and crisp tabular numerals (`tabular-nums`) for INR pricing, counts, and timestamps. **Source Code Pro** is used for slugs, Amazon ASINs, affiliate tags, and URLs.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first `1440px` application shell with a fixed `256px` left sidebar (`72px` collapsed on tablet, slide-out drawer on mobile) and a `64px` sticky top header. The main content container uses a `24px`–`32px` outer gutter and an `8px` base spacing grid (`4px` half-step for micro-alignments inside table cells and badges).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy is established primarily through stepped tonal surfaces (`#101113` canvas → `#141518` sidebar → `#1A1B1F` cards → `#202126` elevated popovers/modals) and crisp `1px solid #303136` hairline borders. Shadows are minimal and ambient (`0 8px 24px rgba(0, 0, 0, 0.4)`) for dropdowns and modals only.

## Shapes

Refined, architectural corner radii that feel tailored rather than bubbly: `6px` for inputs and buttons, `8px` for cards and tables, `12px` for modals and drawers, and `9999px` for status pills and avatars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, understated, and functional (`150ms` ease-out for hover, focus, and border highlights; `200ms` cubic-bezier for drawers and modals). No looping animations, pulsing dots, or decorative motion.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Editorial, concise, and operational. Sentence case for headings, labels, and table headers; uppercase tracked `label-sm` only for compact structural tags (`ADMIN`, `INR`, `AMAZON.IN`). Action buttons use clear verb-object phrasing (`Add Product`, `Save Changes`, `Delete Category`). Empty, loading, and error states state what happened and offer one clear recovery action. All sample prices use Indian Rupees (`₹`) with Indian numbering or clean tabular formatting.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
