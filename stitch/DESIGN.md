---
name: Cyber-Kinetic Industrial
colors:
  surface: '#11131c'
  surface-dim: '#11131c'
  surface-bright: '#373943'
  surface-container-lowest: '#0c0e17'
  surface-container-low: '#191b24'
  surface-container: '#1d1f29'
  surface-container-high: '#282933'
  surface-container-highest: '#32343e'
  on-surface: '#e1e1ef'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e1e1ef'
  inverse-on-surface: '#2e303a'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#fface8'
  on-secondary: '#5e0053'
  secondary-container: '#ff24e4'
  on-secondary-container: '#520049'
  tertiary: '#fff4ed'
  on-tertiary: '#4a2800'
  tertiary-container: '#ffd1a6'
  on-tertiary-container: '#8b5100'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#ffd7f0'
  secondary-fixed-dim: '#fface8'
  on-secondary-fixed: '#3a0033'
  on-secondary-fixed-variant: '#840076'
  tertiary-fixed: '#ffdcbd'
  tertiary-fixed-dim: '#ffb86f'
  on-tertiary-fixed: '#2c1600'
  on-tertiary-fixed-variant: '#693c00'
  background: '#11131c'
  on-background: '#e1e1ef'
  surface-variant: '#32343e'
typography:
  display-xl:
    fontFamily: Sora
    fontSize: 72px
    fontWeight: '800'
    lineHeight: 80px
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 40px
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: 0.05em
  body-lg:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 12px
  margin-desktop: 32px
  hud-padding: 8px
---

## Brand & Style

The design system is engineered for high-velocity engagement and mechanical precision. It targets an audience that craves "RailPulse Lite's" sensory-heavy, arcade-style experience. The visual language merges **Modern Industrialism** with **Vaporwave Neon**, creating a "Cyberpunk HUD" aesthetic. 

The emotional response is one of controlled urgency—using dark, matte surfaces to provide a stable foundation for high-energy, glowing interactive elements. The interface should feel like a piece of high-tech hardware recovered from a futuristic freight terminal: functional, rugged, yet electrically alive.

## Colors

This design system utilizes a "Deep Space" palette to maximize the vibrance of its neon accents.

- **Primary (Electric Blue):** Used for critical data, lane markers, and active state indicators. It represents the "pulse" of the rail.
- **Secondary (Pulse Pink):** Reserved for high-energy events, multipliers, and player-triggered boosts.
- **Tertiary (Hazard Orange):** Dedicated to warnings, obstacles, and mechanical system alerts.
- **Neutral (Deep Charcoal/Navy):** The foundation of the UI. Backgrounds use the darkest tones to recede, while UI panels use slightly lighter "Navy" shades to establish structure without breaking immersion.

All colors should be implemented with a glow-property (Bloom effect) when used for HUD elements to simulate light emission.

## Typography

Typography is split between **Sora** for high-impact display moments (scores, game-over, level starts) and **JetBrains Mono** for technical HUD readouts.

The use of a monospaced font for data (speed, distance, timer) ensures that numbers do not "jitter" as they change rapidly. Headlines in Sora should utilize heavy weights to feel like structural beams. All technical labels must be in uppercase with increased letter spacing to enhance the "industrial readout" feel.

## Layout & Spacing

This design system uses a **No Grid** contextual layout for the HUD, prioritizing maximum viewport visibility for the central "Rail." 

Status indicators are anchored to the corners of the screen using a tight 12px/32px margin. The spacing rhythm is based on a 4px technical scale, allowing for dense information clusters. 
- **Mobile:** Elements are pushed to the extreme edges to prevent thumb-overlap on the central rail lane.
- **Desktop:** HUD elements scale inward slightly to stay within the user's primary field of vision while maintaining a wide-screen cinematic feel.
- **Depth:** Elements are spaced using "optical gaps"—small 1px to 2px transparent dividers—to suggest complex mechanical assembly.

## Elevation & Depth

Hierarchy is established through **Luminance and Glassmorphism** rather than traditional shadows.

1.  **The Base:** Deepest neutral color, matte, zero reflection.
2.  **HUD Panels:** Semi-transparent "frosted" surfaces (Background Blur: 12px) with a 1px inner stroke in a low-opacity primary color. This creates the illusion of a glass display floating in front of the camera.
3.  **Active Elements:** Elements with "high-energy" (like the current score or health) utilize an Outer Glow (Bloom). The glow color must match the element's primary or secondary hex.
4.  **Indicators:** 1px "Hazard" borders are used for interactive buttons to give them a sharp, industrial silhouette.

## Shapes

The shape language is strictly **Industrial/Sharp**. 

0px corner radii are used for all buttons, panels, and indicators to maintain a precision-machined look. To add visual interest without using rounds, use 45-degree chamfered (clipped) corners for primary action buttons or significant HUD panels. This "stealth-fighter" geometry reinforces the high-speed, technical nature of the gameplay.

## Components

### HUD Panels
Constructed with a 40% opacity neutral background and a 100% opacity 1px border. Use a subtle scanline pattern overlay to enhance the digital monitor feel.

### Buttons
Sharp-edged rectangles. Default state: Thin outline. Hover/Active state: Solid fill with a high-intensity neon glow and black text.

### Chips/Indicators
Small, rectangular tags used for multipliers (e.g., "x2"). Use the Secondary (Pink) color with a blinking animation for "Critical" states.

### Lane Markers
Long, narrow rectangles with a gradient fade. The "active" rail should pulse with a Primary (Blue) stroke that travels along the edge of the marker.

### Input Fields
Used primarily for "High Score" name entry. Monospaced text with a blinking block cursor (`_`). The field should be a simple underline in Primary color.

### Health/Energy Bars
Segmented bars (divided by 2px gaps) instead of a solid fill. As the bar depletes, the color shifts from Primary (Blue) to Tertiary (Orange).