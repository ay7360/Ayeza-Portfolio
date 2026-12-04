---
name: "ay7360 Portfolio Design System"
description: "Modern, confident, feminine, and professional design system for ay7360's personal portfolio, pairing deep purple and hot pink accents with airy white and light lavender surfaces."
---

## Overview

This design system powers the personal portfolio of **ay7360**, a Frontend Developer & UI/UX Designer based in Rahim Yar Khan, Pakistan. The aesthetic is **Modern Editorial Minimalism**: crisp white and soft lavender surfaces create generous breathing room, while deep purple (`#6A1B9A`) and hot pink (`#E91E63`) accents convey confidence, creativity, and refined femininity.

Designed for prospective freelance clients, tech recruiters, and design collaborators, the system avoids cluttered student-project tropes in favor of structured whitespace, soft ambient shadows, and crisp typographic hierarchy.

## Colors

The palette anchors on **Deep Purple (`#6A1B9A`)** for authority and primary actions, paired with **Hot Pink (`#E91E63`)** for energetic highlights, progress indicators, and interactive accents. Surfaces step gently from pure white (`#FFFFFF`) to soft light lavender (`#FBF0FB` and `#F6EAF6`), maintaining high-contrast dark plum ink (`#1F1A21`) for effortless readability.

- **Primary:** Deep purple tones for primary buttons, active navigation states, and structural anchors.
- **Secondary:** Hot pink tones for badges, skill progress bars, and callout highlights.
- **Surfaces:** Pure white cards layered over soft lavender section backgrounds for subtle depth without heavy borders.

```yaml
colors:
  deep-purple: "#6A1B9A"
  hot-pink: "#E91E63"
  lavender-soft: "#FCECFF"
  lavender-tint: "#F4D9FF"
  light:
    primary: "#4E0078"
    on-primary: "#FFFFFF"
    primary-container: "#6A1B9A"
    on-primary-container: "#FCECFF"
    secondary: "#B80049"
    on-secondary: "#FFFFFF"
    secondary-container: "#E2165F"
    on-secondary-container: "#FFFBFF"
    tertiary: "#442B00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#623F00"
    on-tertiary-container: "#DEAC66"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFFFF"
    on-background: "#1F1A21"
    surface: "#FFF7FC"
    surface-dim: "#E1D7E2"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FBF0FB"
    surface-container: "#F6EAF6"
    surface-container-high: "#F0E5F0"
    surface-container-highest: "#EADFEA"
    on-surface: "#1F1A21"
    surface-variant: "#EDDEEF"
    on-surface-variant: "#4D4351"
    outline: "#7F7383"
    outline-variant: "#D0C2D3"
    inverse-surface: "#342E37"
    inverse-on-surface: "#F9EDF9"
    inverse-primary: "#E4B5FF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#E4B5FF"
    on-primary: "#4E0078"
    primary-container: "#6A1B9A"
    on-primary-container: "#FCECFF"
    secondary: "#FFB2BE"
    on-secondary: "#660025"
    secondary-container: "#D70357"
    on-secondary-container: "#FFECED"
    tertiary: "#F2BD76"
    on-tertiary: "#452B00"
    tertiary-container: "#623F00"
    on-tertiary-container: "#DEAC66"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#171219"
    on-background: "#EADFEA"
    surface: "#171219"
    surface-dim: "#171219"
    surface-bright: "#3D373F"
    surface-container-lowest: "#110C14"
    surface-container-low: "#1F1A21"
    surface-container: "#231E25"
    surface-container-high: "#2E2830"
    surface-container-highest: "#39333B"
    on-surface: "#EADFEA"
    surface-variant: "#4D4351"
    on-surface-variant: "#D0C2D3"
    outline: "#998D9D"
    outline-variant: "#4D4351"
    inverse-surface: "#EADFEA"
    inverse-on-surface: "#342E37"
    inverse-primary: "#843AB4"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A dual-font pairing balances expressive presence with crisp legibility. **Poppins** drives all display, headline, title, and action label roles with geometric confidence, while **Inter** handles body copy, descriptions, and form inputs with clean readability across desktop and mobile viewports.

```yaml
typography:
  display-lg:
    fontFamily: "Poppins"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Poppins"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Poppins"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Poppins"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Poppins"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

The portfolio uses a **12-Column Responsive Grid** inside a centered `1200px` max-width container on desktop, collapsing cleanly to 4 columns on mobile (`390px`) with `24px` page margins. A strict `8px` spacing scale (with a `4px` micro-step) governs all component padding and section rhythm, ensuring generous breathing room between sections (`80px` desktop, `56px` mobile).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **Tonal Layering** and **Soft Ambient Shadows**. Alternating white (`#FFFFFF`) and light lavender (`#FBF0FB`) section bands separate content naturally without heavy dividers. Interactive cards sit on pure white surfaces with a subtle lavender-tinted ambient shadow (`0 10px 30px -10px rgba(106, 27, 154, 0.08)`), lifting smoothly on hover (`0 18px 36px -12px rgba(106, 27, 154, 0.16)`) with a delicate `1px` `outline-variant` border.

## Shapes

The shape language is **Soft & Approachable**. Cards and containers use generous `16px` (`lg`) to `24px` (`xl`) corner radii, while buttons, skill bars, and technology chips use `full` pill radii (`9999px`) or `12px` (`md`) rounded corners for form inputs.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is **Crisp & Smooth**. Buttons, project cards, and navigation links respond to hover within `200ms` using `transform` (`translateY(-2px)`) and color transitions, never animating layout geometry. Skill progress bars and section reveals respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  card-lift:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Confident, warm, and professional — written like an independent freelance designer and frontend developer ready for client work, never sounding like a student assignment.
- **Capitalisation:** Title Case for navigation items, section headings, project titles, and button labels; Sentence case for descriptions and form placeholders.
- **Action labels:** Clear, outcome-focused verbs (`View My Work`, `Download CV`, `Hire Me`, `View Live Site`, `Send Message`, `Chat on WhatsApp`).
- **Metrics & percentages:** Displayed with `tabular-nums` alignment on skill progress bars.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
