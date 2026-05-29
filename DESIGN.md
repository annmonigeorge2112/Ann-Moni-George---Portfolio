---
name: Astra Manuscript
colors:
  surface: '#10141a'
  surface-dim: '#10141a'
  surface-bright: '#353940'
  surface-container-lowest: '#0a0e14'
  surface-container-low: '#181c22'
  surface-container: '#1c2026'
  surface-container-high: '#262a31'
  surface-container-highest: '#31353c'
  on-surface: '#dfe2eb'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#dfe2eb'
  inverse-on-surface: '#2d3137'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#fff5de'
  on-tertiary: '#3b2f00'
  tertiary-container: '#fed639'
  on-tertiary-container: '#715d00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffe179'
  tertiary-fixed-dim: '#eac324'
  on-tertiary-fixed: '#231b00'
  on-tertiary-fixed-variant: '#554500'
  background: '#10141a'
  on-background: '#dfe2eb'
  surface-variant: '#31353c'
typography:
  display-cursive:
    fontFamily: Dancing Script
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  technical-data:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.6'
    letterSpacing: 0.05em
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Space Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.15em
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1440px
---

## Brand & Style
This design system embodies the "Elite Engineer’s Personal Journal"—a fusion of high-precision aerospace instrumentation and the intimate, scholarly touch of hand-annotated blueprints. The aesthetic is "Space Electronic," blending the cold, technical rigor of mission control with the warm, human element of classical luxury.

The style is **Glassmorphic-Industrial**. It utilizes deep, translucent layers to simulate sophisticated HUD overlays, punctuated by sharp, glowing accents that suggest live electrical currents. It prioritizes high-contrast legibility for data, softened by the elegance of editorial-grade cursive for atmospheric headings. The emotional response is one of exclusive authority, intellectual curiosity, and futuristic nostalgia.

## Colors
The palette is rooted in the infinite depth of space. The foundation is **Midnight Navy** and **Charcoal**, providing a low-luminance base that allows interactive elements to "emit light." 

**Cyan (Primary)** acts as the "Active Electronic" state, used for data visualizations, primary actions, and system status indicators. **Gold (Secondary)** represents the "Human Element"—handwritten notes, premium accents, and critical warnings. All accent colors should be applied with a "glow" logic: a vivid core with a soft, additive outer-glow (drop-shadow or bloom) to simulate illuminated hardware displays.

## Typography
The typographic system creates a tension between the organic and the mechanical. 

1.  **The Journal Layer:** Use a cursive font (fallback: *Dancing Script* or *Great Vibes*) for primary display headings and occasional "marginalia" notes. This should always be in Gold to signify the engineer's personal touch.
2.  **The Mission Layer:** Use *Epilogue* for structural headlines to provide a bold, geometric anchor.
3.  **The Data Layer:** Use *JetBrains Mono* for all body text and data readouts. Its high x-height and clear character distinction reinforce the "technical instrument" feel.
4.  **The Interface Layer:** *Space Mono* is reserved for labels, metadata, and status tags, always set in uppercase with wide tracking.

## Layout & Spacing
The layout follows a **Rigid Technical Grid**. Use a 12-column system for desktop with a heavy emphasis on "Inner Framing"—components should feel like they are housed within a cockpit or a laboratory terminal.

- **Asymmetry:** Occasionally break the grid with handwritten notes (the cursive layer) that sit at a slight 2-degree rotation, overlapping the rigid grid lines to simulate a physical journal.
- **Micro-spacing:** Use a strict 4px base unit. Data-heavy sections should use "Compressed" spacing (8px-12px) to mimic flight instrumentation, while editorial sections use "Expansive" spacing (64px+) to suggest luxury.

## Elevation & Depth
Depth is achieved through **Optical Translucency** rather than traditional shadows.
- **Base:** The canvas is solid midnight navy.
- **Level 1 (Panels):** Surfaces use a 60% opacity charcoal with a 20px backdrop blur. Borders are 1px solid at 10% white.
- **Level 2 (Active/Floating):** Surfaces use a 1px "Inner Glow" border in Cyan or Gold (30% opacity). 
- **The "Physics" Shadow:** Instead of black shadows, use "Bloom." Floating elements cast a soft, colored blur of their own accent color onto the surface below, simulating an LED light source.

## Shapes
The shape language is **Strictly Angular**. 
- Use **0px border radius** for almost all containers to maintain a high-precision, military-grade aesthetic.
- **Chamfered Corners:** For primary buttons and cards, use a 45-degree clipped corner (8px) instead of a radius.
- **Connector Lines:** Use thin (1px) vertical and horizontal lines to "wire" components together, visually mapping the relationship between data points.

## Components
- **Buttons:** Sharp corners. Default state is a ghost button with a 1px cyan border. Hover state triggers a "Power On" effect: the background fills with a faint cyan tint, and the border-glow intensifies using a CSS pulse animation.
- **Inputs:** Underlined only (monospaced type), mimicking a fill-in-the-blank logbook. Active focus should trigger a vertical "scanning" line animation across the input field.
- **Cards/Modules:** Must feature a "Serial Number" label in the top-right corner using the `label-caps` style. Borders should be "incomplete"—segments of the border missing at the corners to look like technical schematics.
- **Chips/Status:** Use hexagonal or diamond-shaped pips. "Active" statuses must have a CSS "flicker" effect to simulate a vacuum tube or old monitor.
- **The "Annotation" Component:** A special component for handwritten tooltips. It uses the cursive font in Gold, connected to its anchor point by a thin, hand-drawn-style SVG line.