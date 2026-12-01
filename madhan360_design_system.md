---
name: "MADHAN360 Executive Portfolio Design System"
description: "An authoritative, international executive personal brand system pairing deep navy, charcoal, crisp white, muted gold accents, and subtle blue highlights."
---

## Overview

The MADHAN360 design system embodies executive leadership, enterprise rigour, and international credibility. Built for C-suite decision-makers, global recruiters, and enterprise technology organisations, it balances authoritative presence with understated editorial clarity.

- **Brand Personality:** Authoritative, composed, strategic, and trustworthy.
- **Target Audience:** CEOs, CIOs, CTOs, executive search consultants, international recruiters, and enterprise transformation leaders across India, the GCC, New Zealand, and global markets.
- **Design Style:** **Corporate Editorial Minimalism** — structured 12-column grids, generous negative space, crisp typographic hierarchy, and restrained tonal layering with muted gold reserved strictly for high-value executive accents.

## Colors

The palette is anchored in **Deep Navy** (`#0F1F3D`) for executive authority and **Charcoal** (`#1E2430`) for crisp readability, set against pristine white and cool alabaster surfaces. **Muted Gold** (`#B8934B` / `#785916`) is used sparingly for credentials, milestones, and active indicators, while **Subtle Blue** (`#2D5F9F`) supports interactive links, technical diagrams, and analytical highlights.

- **Primary:** Deep navy (`#00071B` / `#0F1F3D`) establishes institutional trust and anchors navigation, primary actions, and executive hero bands.
- **Secondary:** Muted gold (`#785916` in light text contexts, `#B8934B` as a decorative accent) signals seniority and 26+ years of leadership distinction.
- **Tertiary:** Subtle enterprise blue (`#2D5F9F`) highlights interactive controls, technical architecture flows, and data analytics cues.
- **Surfaces:** Pure white (`#FFFFFF`) and cool alabaster (`#F9F9FF`, `#F1F3FF`) maintain high-key editorial clarity.

```yaml
colors:
  navy-deep: "#0F1F3D"
  charcoal-ink: "#1E2430"
  gold-accent: "#B8934B"
  blue-highlight: "#2D5F9F"
  light:
    primary: "#00071B"
    on-primary: "#FFFFFF"
    primary-container: "#0F1F3D"
    on-primary-container: "#7887AB"
    secondary: "#785916"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFD485"
    on-secondary-container: "#795A17"
    tertiary: "#000819"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#002043"
    on-tertiary-container: "#5B89CC"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#161C27"
    surface: "#F9F9FF"
    surface-dim: "#D4DAEA"
    surface-bright: "#F9F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F3FF"
    surface-container: "#E8EEFE"
    surface-container-high: "#E3E8F9"
    surface-container-highest: "#DDE2F3"
    on-surface: "#161C27"
    surface-variant: "#E1E2EB"
    on-surface-variant: "#45474E"
    outline: "#75777E"
    outline-variant: "#C5C6CE"
    inverse-surface: "#2A303D"
    inverse-on-surface: "#ECF0FF"
    inverse-primary: "#B7C6ED"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#B7C6ED"
    on-primary: "#21304F"
    primary-container: "#0F1F3D"
    on-primary-container: "#7887AB"
    secondary: "#EAC174"
    on-secondary: "#412D00"
    secondary-container: "#604400"
    on-secondary-container: "#DBB367"
    tertiary: "#A7C8FF"
    on-tertiary: "#003060"
    tertiary-container: "#002043"
    on-tertiary-container: "#5B89CC"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0D131F"
    on-background: "#DDE2F3"
    surface: "#0D131F"
    surface-dim: "#0D131F"
    surface-bright: "#333946"
    surface-container-lowest: "#080E19"
    surface-container-low: "#161C27"
    surface-container: "#1A202B"
    surface-container-high: "#242A36"
    surface-container-highest: "#2F3541"
    on-surface: "#DDE2F3"
    surface-variant: "#45474E"
    on-surface-variant: "#C5C6CE"
    outline: "#8F9098"
    outline-variant: "#45474E"
    inverse-surface: "#DDE2F3"
    inverse-on-surface: "#2A303D"
    inverse-primary: "#505E80"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A disciplined modern sans-serif pairing balances executive gravitas with effortless long-form readability. **Schibsted Grotesk** delivers geometric precision and strong presence for executive headlines, while **Commissioner** provides clean, humanist legibility for career narratives and case studies. **Spline Sans Mono** is reserved for dates, KPI figures, and system identifiers.

```yaml
typography:
  display-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1.0px
  display-lg-mobile:
    fontFamily: "Schibsted Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Schibsted Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.75px
  display-md-mobile:
    fontFamily: "Schibsted Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Schibsted Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Schibsted Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Schibsted Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.25px
```

## Layout & Spacing

The desktop experience uses a **Fixed-Max-Width 12-Column Grid** (`1200px` container) with generous `24px`–`32px` gutters and `64px`–`80px` vertical section rhythm so executive content scans within 30 seconds. Tablet (`768px`) collapses 3- and 4-column grids to 2 columns, and mobile (`390px`) stacks into a single-column fluid grid with `16px`–`20px` page margins. A strict `8px` base scale (with `4px` micro-steps) governs all internal component padding and page-level gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-md: 48px
  section-lg: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** and **hairline structural borders** rather than heavy drop shadows. Elevated cards sit on `surface-container-lowest` (`#FFFFFF`) over `surface` (`#F9F9FF`) or `surface-container-low` (`#F1F3FF`), framed by subtle `1px` `outline-variant` (`#C5C6CE`) borders. Deep navy (`navy-deep`) sections provide high-contrast anchor bands for the hero, executive summary highlights, and footer without requiring blurred overlays or heavy shadows.

## Shapes

Corner radii are crisp and architectural, communicating enterprise precision rather than playful softness. Cards and panels use `8px` (`DEFAULT`) or `12px` (`md`), buttons use `6px` (`sm`/`DEFAULT`), and metadata pills or status badges use `4px` (`sm`) or `9999px` (`full`) sparingly.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is composed, deliberate, and understated. Interactive hover states on navigation links, buttons, and case-study cards resolve within `150ms` using `ease-out` on color and subtle `transform` only. Tab switches and timeline expansions settle smoothly at `250ms`. Nothing loops, bounces, or animates purely for decoration, and `prefers-reduced-motion` is respected across all views.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Measured, executive, factual, and outcome-oriented. Avoids hype, buzzwords ("seamlessly", "reimagine", "elevate"), and unverified claims. Every metric and credential is strictly grounded in verified career history.
- **Capitalisation:** Sentence case for body copy and descriptions; title case for executive role titles, navigation items, and case study headings.
- **Terminology:** Consistent enterprise terminology across all pages: "Enterprise ERP", "Aviation MRO", "Programme Delivery", "Supply Chain & WMS", "Power BI & Analytics", and "AI-enabled Transformation".
- **Button and action labels:** Action-oriented verb phrases naming the outcome (`Download Executive CV`, `Explore Case Studies`, `Request Executive Briefing`, `Send Enquiry`).
- **Numbers and dates:** Tabular numerals (`tabular-nums`) for all career years (`26+`), team sizes (`35`, `40+`), customer counts (`10+`), and timeline periods (`April 2015 – August 2026`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
