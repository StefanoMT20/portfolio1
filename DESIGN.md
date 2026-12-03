---
name: Piero Meza · Portafolio
description: Corporate one-page site for an enterprise management systems specialist.
colors:
  ink: "#13233b"
  blue: "#1f4e8c"
  blue-dark: "#183e70"
  steel: "#9fb4d9"
  muted: "#5b6678"
  soft: "#f4f6f9"
  line: "#dfe5ee"
  success-bg: "#e8f3ec"
  success-text: "#1d6b3f"
typography:
  display:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "clamp(2.3rem, 4.6vw, 3.6rem)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "clamp(1.75rem, 3vw, 2.25rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.15
  body:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "0.8rem"
    fontWeight: 600
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "4px"
  lg: "6px"
spacing:
  gutter: "24px"
  section: "96px"
  section-mobile: "72px"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "#ffffff"
    rounded: "{rounded.md}"
    padding: "12px 22px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.blue-dark}"
  button-secondary:
    backgroundColor: "#ffffff"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "12px 22px"
    height: "48px"
  status-chip:
    backgroundColor: "{colors.success-bg}"
    textColor: "{colors.success-text}"
    rounded: "{rounded.sm}"
    padding: "2px 10px"
---

# Design System: Piero Meza · Portafolio

## Overview

**Creative North Star: "El Informe Ejecutivo"**

The site reads like a well-made executive report: white paper, navy ink, one corporate blue, real screenshots as evidence. Seriousness comes from restraint, generous whitespace and precise alignment, not from decoration. The work (systems in production) is the only thing allowed to be visually rich.

**Key Characteristics:**
- White and soft-gray surfaces, navy bands for emphasis (credentials, contact).
- One accent blue for actions and field labels.
- Real product screenshots in a neutral browser frame as the main imagery.
- Inter throughout; hierarchy by size and weight only.

## Colors

Navy and blue on white; color is reserved for actions and evidence.

### Primary
- **Corporate Blue** (blue): primary buttons, field labels (Necesidad, Solución), service top rules, the key figure.

### Neutral
- **Navy Ink** (ink): text, credentials band, contact block, step markers.
- **Steel** (steel): text and details on navy, list markers.
- **Muted Gray** (muted): secondary text.
- **Soft Gray** (soft) and **Line** (line): alternating section bands and hairline dividers.
- **Success** (success-bg, success-text): the "En producción" chip only.

### Named Rules
**The One Accent Rule.** Blue is the only accent. No second brand color, no gradients beyond the hero's soft-to-white fade.

## Typography

**Font:** Inter (system-ui fallback), weights 400–700.

### Hierarchy
- **Display** (700, clamp 2.3–3.6rem): hero headline only.
- **Headline** (700, clamp 1.75–2.25rem): section titles.
- **Title** (600–700, 1.1–1.5rem): project, service and step names.
- **Body** (400, 1–1.15rem, 1.6): max ~52–70ch.
- **Label** (600, 0.8rem, uppercase, 0.06em): field names inside project descriptions only.

### Named Rules
**The Plain Voice Rule.** No handwriting, no display costumes, no all-caps headlines.

## Layout

1160px container, 24px gutter (18px under 640px). Sections at 96px vertical padding (72px on mobile), alternating white and soft-gray bands. Hero: copy and screenshot side by side, stacked under 960px. Projects alternate text/image sides. Services and steps: four columns, two under 960px, one under 640px. On mobile the nav keeps only the Contacto button.

## Elevation & Depth

Flat surfaces with hairline borders. The only real shadow is on screenshots (`0 1px 2px rgba(19,35,59,.06), 0 20px 48px rgba(19,35,59,.12)`), so the work is what stands out.

## Shapes

Nearly square: 3px chips, 4px buttons, 6px panels and screenshots. Circles only for step markers and status dots.

## Components

### Buttons
- **Primary:** corporate blue, white text, 48px tall; hover darkens; press scales to 0.97.
- **Secondary:** white with a hairline border that turns steel on hover.
- **On navy:** white button with ink text.

### Project case
- Title, client line with optional "En producción" chip, then Necesidad / Solución / Módulos as labeled fields, beside a framed screenshot or a single real figure.

### Hero system map (signature)
- Navy field, a glowing core ("Su operación") with module chips on a ring; data pulses travel the links, one module highlights at a time and its description shows below. Hover or tap pins a module; the map tilts slightly toward the pointer.

### Mechanism visualizations (signature)
- Each project shows how it works, never a box per feature: a navy panel (same world as the hero) that steps through the real mechanism while on screen: the work order's six states with logistics and indicators lighting up when they are touched, records passing a dry-run gate into client folders, a check-in reaching the live zone panel.
- Connectors are dashed lines with an arrowhead and a verb ("descuenta al ejecutar", "valida", "migra"). Illustrative data is always labeled "Ejemplo ilustrativo" or "Datos de ejemplo".

### Logo strip
- One row at the foot of the hero, all marks white at 72% opacity, full on hover. Files with a white background use invert plus screen blending.

### LinkedIn card
- Full-width white panel under the recommendations: LinkedIn mark, one line of context, "Ver perfil →". Links to linkedin.com/in/pieromt.

### Process steps
- Numbered navy circles joined by a hairline, title and one sentence each.

## Do's and Don'ts

### Do:
- **Do** explain each system by animating its mechanism; no product screenshots on the page.
- **Do** keep copy sober, short and factual.

### Don't:
- **Don't** use background patterns, grids or textures.
- **Don't** add decorative objects, illustrations or handwriting.
- **Don't** show invented figures or an unconfirmed production status.
- **Don't** put a small label above a heading.
