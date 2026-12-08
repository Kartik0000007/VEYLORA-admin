# VEYLORA Admin — Design System

## Light Luxury Editorial Theme

**Status:** Applied across all 8 admin screens (dashboard, categories, products, aesthetics, collections, settings, index/login)

### Color Palette

| Variable | Hex | Description |
|---|---|---|
| `--bg` | `#F6F3ED` | Main background — warm off-white, paper-like |
| `--card` | `#FFFFFF` | Cards and surfaces — crisp white |
| `--sidebar` | `#EEEAE2` | Sidebar — light warm gray |
| `--primary-text` | `#242424` | Primary text — deep charcoal for readability |
| `--secondary-text` | `#77736B` | Secondary text — muted charcoal |
| `--border` | `#E5DFD4` | Borders — soft light gray |
| `--accent` | `#B89252` | Champagne gold accent — used for highlights, buttons, active states |
| `--success` | `#38A169` | Success state — refined green |
| `--error` | `#D14345` | Error state — refined red |

### Typography

- **Font family:** `Plus Jakarta Sans`, sans-serif (all UI text, headings, labels)
- **Mono font:** `Source Code Pro`, monospace (code displays, pricing, ASINs, tags)
- **Heading hierarchy:** Plus Jakarta Sans with `font-weight: 700` for H1, `font-weight: 600` for H2/H3
- **Size scale:** 11px (labels/captions) → 28px (main headings), with `letter-spacing: -0.3px` to tighten tracking

### Spacing and Layout

- **Sidebar:** 260px fixed width on desktop; collapses to hidden on mobile `< 768px`
- **Header:** 64px tall, fixed atop sidebar
- **Main content:** Margin-left 260px on desktop; full-width on mobile
- **Grid gutters:** 16px horizontal, 12px vertical
- **Card padding:** 24px standard, 16px compact
- **Button padding:** 6px horizontal × 12px vertical (small action buttons)

### Components

#### Buttons

- **Primary:** Background `var(--accent)`, text `var(--primary-text)`, 6px border-radius, 150ms ease-out hover transition
- **Hover:** Background fades to `#CFA54A` (dimmer gold)
- **Disabled:** Opacity 0.5, cursor not-allowed

#### Cards

- Background: `var(--card)`
- Border: 1px solid `var(--border)`
- Border-radius: 8px
- Hover: Border-color transitions to `var(--accent)`

#### Status Tags / Pills

- Background: `rgba(184, 146, 82, 0.15)` with 1px solid `var(--accent)` border
- Text: `var(--accent)`, uppercase, 10px font-size, 0.05em letter-spacing
- Border-radius: 4px

#### Tables

- `border-collapse: collapse`
- `th`: 10px font-size, uppercase, `letter-spacing: 0.3em`, `color: var(--secondary-text)`, 1px `var(--border)` bottom border
- `td`: 12px padding, even-row `var(--card)` background, hover `#F0EFEE`
- Product-image cells: 40px × 40px with 6px border-radius

#### Empty States

- SVG icon: 48px × 48px, centered
- Text: `var(--secondary-text)`, 16px margin-top
- Background: `var(--card)`, 1px `var(--border)` border, 8px radius

#### Focus Indicators

- `outline: 2px solid var(--accent)`, `outline-offset: 2px`
- Applied to all focusable elements (`:focus-visible`)

### Motion and Interaction

- **Standard transition:** 150ms ease-out
- **Drawer/modal transition:** 200ms cubic-bezier
- **Reduced motion support:** `@media (prefers-reduced-motion: reduce)` disables all animations
- **Hover/focus:** All interactive elements respond with color or border changes, no Gestalt-less decoration

### Dark Mode Fallback

If the admin is ever viewed in a true dark environment, the `:root` variables can be overridden:

```css
:root {
  --bg: #F6F3ED;
  --card: #FFFFFF;
  --sidebar: #EEEAE2;
  --primary-text: #242424;
  --secondary-text: #77736B;
  --border: #E5DFD4;
  --accent: #B89252;
}
```

### File Reference

All 8 admin HTML files use this design system:

| File | Screens |
|---|---|
| `frontend/dashboard.html` | Dashboard overview |
| `frontend/categories.html` | Category management |
| `frontend/products.html` | Product CRUD |
| `frontend/aesthetics.html` | Aesthetic moods |
| `frontend/collections.html` | Collection CRUD |
| `frontend/settings.html` | Site config + password |
| `frontend/index.html` | Login page |
| `frontend/login.html` | Login form |

### Design Principles

1. **Readability first:** Strong contrast between text and background; no low-contrast grays
2. **Luxury feel:** Champagne gold accent sparingly used; high-quality spacing and rhythm
3. **No visual noise:** Minimal decorative elements; every color and border has a purpose
4. **Inclusive:** Focus-visible indicators, reduced-motion support, semantic HTML structure
5. **Consistent:** Identical `:root` variables, component patterns, and spacing across every screen