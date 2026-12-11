---
name: Restorative Vibes
source: Shapes `restorative` palette and typography (shapes.aimeko.com)
colors:
  brand-main: '#101D22'
  brand-main-light: '#0B2922'
  brand-highlight: '#E36F4F'
  brand-highlight-hover: '#FF8766'
  neutral-0: '#E7F2EF'
  neutral-1: '#A6B2B2'
  neutral-2: '#374347'
  neutral-3: '#080F12'
  background: 'linear-gradient(135deg, #101d22 0%, #0b2922 50%, #080f12 100%)'
  text-body: '#E7F2EF'
  text-muted: '#A6B2B2'
  border: '#374347'
  surface: '#0B2922'
  text-on-highlight: '#0B2922'
typography:
  display:
    fontFamily: Montserrat
    fontSize: 8rem
    fontWeight: '900'
    lineHeight: '0.9'
    textTransform: uppercase
  body:
    fontFamily: Montserrat
    fontSize: 1.05rem
    fontWeight: '400'
    lineHeight: '1.75'
  heading:
    fontFamily: Montserrat
    fontWeight: '700'
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  lg: 2rem
  full: 9999px
spacing:
  container-max: 1440px
  page-margin: 3rem
  section-gap: 6rem
---

## Brand & Style
"🌱 Restorative Vibes": a free, open benchmark for codebase health. The seedling is a mark before the name. The tone is a friend who roasts you but has a point. The look is the Shapes `restorative` system: dark teal gradient, light text, a coral highlight for calls to action.

## Colors
Tokens are copied from the Shapes `restorative` palette into each page's `:root`. The pages have no build step, so there is no shared stylesheet.

- **Background**: `--background` gradient, fixed to the viewport.
- **Text**: `neutral-0` for body and display, `neutral-1` for muted text.
- **Borders**: `neutral-2`.
- **Highlight**: `#E36F4F` fills the primary button, with `#0B2922` text on it. Hover is `#FF8766`.
- **Alert**: `#ba1a1a` is reserved for the emergency light.

## Typography
**Montserrat** throughout, as in Shapes. Display text is 900 weight and uppercase. Body is 400 at 1.05rem and 1.75 line height. Headings and buttons are 700.

## Layout & Spacing
Fixed grid, 1440px maximum width, 3rem side margins, 6rem between sections. Navigation is a sticky bar over a blurred translucent fill.

## Elevation & Depth
One shadow style: `0 24px 48px rgba(0, 0, 0, 0.35)`. Translucent white layers at 6 to 14% opacity lift surfaces off the gradient.

## Shapes
Pill-shaped buttons (full radius) and soft-large containers (1rem and up).
