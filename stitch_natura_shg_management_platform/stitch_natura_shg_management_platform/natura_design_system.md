---
name: "NATURA — SHG Digital Ledger"
description: "Calm, trustworthy fintech and community-management design system for Indian Self-Help Groups."
---

## Overview

NATURA replaces paper registers for Self-Help Groups (SHGs) in India with an organized, calm, and trustworthy digital record-keeping platform. The interface is designed for clarity, dignity, and accessibility—supporting both bookkeepers on desktop and group members on mobile with generous whitespace, large readable type, Indian Rupee (`₹`) tabular formatting, and minimum 44px tap targets.

The visual direction pairs **Minimalism** with **Tactile Paper Warmth**: warm cream backgrounds, crisp white ledger cards framed by 1px sage borders, deep forest green navigation chrome, and subtle botanical leaf line-art used sparingly as a quiet emblem of community growth.

## Colors

The palette anchors on Forest Green (`#315B43`) and Deep Green (`#244333`) for trust and authority, softened by Warm Cream (`#FAF9F3`) surfaces, Soft Mint (`#E7EFE5`) highlights, and Sage Green (`#A8B99E`) secondary fills. Functional accents—Muted Gold (`#C9A24B`), Terracotta (`#C0563A`), and Soft Teal (`#5B9A8B`)—are strictly reserved for status, charts, and alerts.

- **Primary (Forest Green `#315B43`):** Primary actions, active metrics, and primary chart series.
- **Deep Green (`#244333`):** Persistent sidebar, passbook header band, and high-trust structural chrome.
- **Soft Mint (`#E7EFE5`):** Active sidebar item highlight, subtle stat icon wells, and calm callout surfaces.
- **Sage Green (`#A8B99E`):** Thin 1px card borders, secondary chart fills, and muted dividers.
- **Warm Cream (`#FAF9F3`):** Page canvas and passbook paper background.
- **Functional Accents:** Muted Gold (`#C9A24B`) for pending states; Terracotta (`#C0563A`) for overdue or destructive states; Soft Teal (`#5B9A8B`) for informational badges and secondary chart series.

```yaml
colors:
  primary: "#315B43"
  on-primary: "#FFFFFF"
  deep-green: "#244333"
  on-deep-green: "#FFFFFF"
  sage-green: "#A8B99E"
  on-sage-green: "#1B1C19"
  soft-mint: "#E7EFE5"
  on-soft-mint: "#244333"
  surface: "#FAF9F3"
  on-surface: "#292F2A"
  surface-card: "#FFFFFF"
  on-surface-card: "#292F2A"
  surface-subtle: "#F2F1EB"
  on-surface-subtle: "#414943"
  on-surface-muted: "#59605A"
  outline: "#C5D1BE"
  outline-strong: "#A8B99E"
  muted-gold: "#C9A24B"
  on-muted-gold: "#1B1C19"
  muted-gold-bg: "#F9F3E3"
  on-muted-gold-bg: "#5E4611"
  terracotta: "#C0563A"
  on-terracotta: "#FFFFFF"
  terracotta-bg: "#FBECE8"
  on-terracotta-bg: "#7A2B17"
  soft-teal: "#5B9A8B"
  on-soft-teal: "#1B1C19"
  soft-teal-bg: "#E6F2EF"
  on-soft-teal-bg: "#1D4D42"
```

## Typography

Headings use **Fraunces** in light-to-regular weights (300–500) to bring an editorial, human warmth to financial summaries and passbook titles. Body copy, form labels, and financial figures use **Inter** with `tabular-nums` so Indian Rupee columns (`₹1,25,000`) align cleanly. Identifiers and passbook reference codes use **DM Mono**.

All icons are rendered as **inline SVGs** in thin-line Lucide style (`stroke-width="1.5"`, `stroke-linecap="round"`, `stroke-linejoin="round"`). Do not load or use Material Symbols or emoji icons.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 30px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  metric-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.3px
  metric-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "DM Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a persistent 256px Deep Green (`#244333`) left sidebar paired with a fluid main canvas on Warm Cream (`#FAF9F3`), padded generously (`32px` outer padding, `24px` grid gaps). Mobile (`390px`) collapses the sidebar into a fixed bottom tab bar (`Home`, `Members`, `Savings`, `Loans`, `More`) with `16px` horizontal padding and minimum `44px` tap targets on every interactive control.

Everything aligns to a strict **8px spacing grid** (with a `4px` micro-step for tight icon-label pairs).

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
```

## Elevation & Depth

NATURA relies on **tonal surface layering and crisp 1px sage borders** (`outline`) rather than heavy drop shadows. Cards sit on `#FFFFFF` over the `#FAF9F3` Warm Cream canvas with a barely perceptible ambient shadow (`0 1px 3px rgba(36, 67, 51, 0.04)`). No glassmorphism or `backdrop-blur` is used.

## Shapes

Cards and primary containers use generous `16px`–`20px` rounded corners (`rounded-lg` / `rounded-xl`) to feel approachable and calm. Buttons, inputs, and table rows use `12px` (`rounded-md`), while status badges and sync chips use pill (`rounded-full`) geometry.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are calm and immediate. Hover and focus transitions on buttons, sidebar items, and cards resolve in `150ms` using `ease-out`, animating only `opacity`, `transform`, and color. Collapsible mobile stat cards and drawers enter smoothly over `220ms`. Respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is plain-spoken, respectful, and free of financial jargon. Labels use sentence case (`Add member`, `Record repayment`, `All synced`). Numbers always use Indian numbering format with the Rupee symbol (`₹1,25,000`, `₹42,500`) and `tabular-nums`. Sample records are clearly labeled `Demo data`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
