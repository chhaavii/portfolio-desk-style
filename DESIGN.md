---
name: Atelier Chhavi
colors:
  surface: '#fff8f0'
  surface-dim: '#e1d9cc'
  surface-bright: '#fff8f0'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf3e5'
  surface-container: '#f5eddf'
  surface-container-high: '#efe7da'
  surface-container-highest: '#eae1d4'
  on-surface: '#1f1b13'
  on-surface-variant: '#4d4635'
  inverse-surface: '#343027'
  inverse-on-surface: '#f8f0e2'
  outline: '#7f7663'
  outline-variant: '#d0c5af'
  surface-tint: '#735c00'
  primary: '#735c00'
  on-primary: '#ffffff'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#e9c349'
  secondary: '#77574d'
  on-secondary: '#ffffff'
  secondary-container: '#fed3c7'
  on-secondary-container: '#795950'
  tertiary: '#4e6073'
  on-tertiary: '#ffffff'
  tertiary-container: '#a2b5cb'
  on-tertiary-container: '#354759'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#e7bdb1'
  on-secondary-fixed: '#2c160e'
  on-secondary-fixed-variant: '#5d4037'
  tertiary-fixed: '#d1e4fb'
  tertiary-fixed-dim: '#b5c8df'
  on-tertiary-fixed: '#091d2e'
  on-tertiary-fixed-variant: '#36485b'
  background: '#fff8f0'
  on-background: '#1f1b13'
  surface-variant: '#eae1d4'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Space Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  quote-italic:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 80px
---

## Brand & Style
The design system is built on the concept of the **"Digital Studio"**—a space that feels as physical and curated as a physical desk. It balances high-end professionalism with the whimsical, tactile nature of a creator's workspace. The goal is to evoke the feeling of a premium physical portfolio lying on a walnut desk under soft lamp lighting.

The aesthetic blends **Minimalism** with **Tactile/Skeuomorphic** elements. It utilizes organic textures, soft shadows, and smooth, physics-based transitions to create a sense of depth and permanence. It is designed for a multidisciplinary audience that values both technical precision and artistic storytelling.

## Colors
The palette is grounded in natural, warm materials. 
- **Primary (Lamp Light):** A warm gold used for highlights, active states, and interactive focal points.
- **Secondary (Walnut):** A deep, rich brown used for structural elements, borders, and depth-giving shadows.
- **Background (Cream/Charcoal):** A "Day/Night" toggle system. The Cream represents a sunlit studio, while Charcoal represents a focused late-night session.
- **Accents (Terracotta/Teal):** Used sparingly for secondary call-outs, "sticky note" highlights, and metadata labels.

## Typography
Typography is a dialogue between the artisanal and the functional.
- **Headlines:** Use *Playfair Display* for a literary, high-fashion editorial feel. It handles the "story" of each project.
- **Body:** Use *Inter* for maximum legibility of technical descriptions and project details.
- **Labels:** Use *Space Mono* (or a technical sans) for metadata, dates, and "technical specs" to reinforce the studio/workbench atmosphere.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to mimic the boundaries of a physical desk, while transitioning to a **Fluid** model on mobile. 
- **Desktop:** A centered 12-column grid with generous outer margins to let the content breathe.
- **Mobile:** A 4-column grid with tight gutters to maximize screen real estate for imagery.
- **Rhythm:** Spacing is intentional and "airy." Vertical stacks should use large increments (80px+) between major sections to emphasize a curated gallery experience.

## Elevation & Depth
Depth is created through **Ambient Shadows** and **Tonal Layers**. 
- **The Desk (Base):** The background layer (Cream or Charcoal).
- **The Paper (Level 1):** Elements like project cards or text blocks use a very slight, wide-spread shadow (blur: 20px, opacity: 5%) to appear as if resting on the surface.
- **The Tool (Level 2):** Interactive elements like buttons and chips have a sharper, more defined shadow (blur: 8px, opacity: 10%) to appear "lifted" and ready for interaction.
- **Transitions:** Use "ease-in-out-quad" for all hover states to mimic the natural momentum of moving physical objects.

## Shapes
This design system uses a **Soft** shape language. 
Corners are subtly rounded (4px to 8px) to reflect the organic nature of paper and sanded wood. Avoid harsh 90-degree angles except for structural dividers. Images should have a consistent radius to feel like printed photographs or physical prints.

## Components
- **Buttons:** Use "Walnut" (Secondary) for primary actions with "Lamp Light" (Gold) text. Buttons should have a subtle inner-glow on hover to mimic a light source.
- **Chips/Tags:** Styled as small "cork" or "paper" tabs using the Accent colors (Terracotta/Teal) with a mono-type label.
- **Project Cards:** Large, high-resolution imagery with a "paper" texture overlay at 2% opacity. Titles appear on hover using a soft blur transition.
- **Input Fields:** Minimalist underlines or soft-filled containers that change to a Gold border when focused.
- **Navigation:** A floating "dock" at the bottom of the screen, mimicking a physical tray of tools, utilizing a glassmorphism effect (frosted glass) to show the "desk" underneath.
- **The Light Switch:** A prominent toggle to switch between Light (Day) and Dark (Night) modes, featuring a custom "pull-chain" or "lamp" icon.