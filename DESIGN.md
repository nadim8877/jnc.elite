---
name: Kinetic Ether
colors:
  surface: '#111417'
  surface-dim: '#111417'
  surface-bright: '#37393d'
  surface-container-lowest: '#0c0e12'
  surface-container-low: '#191c1f'
  surface-container: '#1d2023'
  surface-container-high: '#282a2e'
  surface-container-highest: '#323539'
  on-surface: '#e1e2e7'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e1e2e7'
  inverse-on-surface: '#2e3134'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dce6'
  primary: '#e3fdff'
  on-primary: '#00373a'
  primary-container: '#00f3ff'
  on-primary-container: '#006b71'
  inverse-primary: '#00696f'
  secondary: '#dfb7ff'
  on-secondary: '#4b007e'
  secondary-container: '#9d05ff'
  on-secondary-container: '#f7e6ff'
  tertiary: '#eeffce'
  on-tertiary: '#223600'
  tertiary-container: '#a4f200'
  on-tertiary-container: '#466b00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6ff6ff'
  primary-fixed-dim: '#00dce6'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f53'
  secondary-fixed: '#f1daff'
  secondary-fixed-dim: '#dfb7ff'
  on-secondary-fixed: '#2d004f'
  on-secondary-fixed-variant: '#6b00b0'
  tertiary-fixed: '#a9f900'
  tertiary-fixed-dim: '#94db00'
  on-tertiary-fixed: '#121f00'
  on-tertiary-fixed-variant: '#334f00'
  background: '#111417'
  on-background: '#e1e2e7'
  surface-variant: '#323539'
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: 0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.15em
spacing:
  grid-columns: '12'
  gutter: 24px
  margin: 40px
  unit: 8px
  container-max: 1440px
---

## Brand & Style

The design system is engineered to evoke the high-stakes atmosphere of elite global e-football. The brand personality is aggressive yet sophisticated, positioned at the intersection of professional sports broadcasting and futuristic simulation. It targets a competitive audience that values technical mastery and digital-first experiences.

The visual style is a hybrid of **Glassmorphism** and **High-Contrast/Bold** aesthetics. It utilizes deep, multi-layered backgrounds to create an infinite "digital stadium" feel. Interface elements appear as holographic projections, using light as a structural component rather than just decoration. High-energy transitions and energy-pulse motifs ensure the UI feels alive and responsive to the competitive momentum.

## Colors

The palette is anchored in a dark-mode-only environment to maximize the "glow" effect of functional elements.
- **Base Surfaces:** Use "Deep Obsidian" for the primary background. "Midnight Blue" is used for secondary containers to provide a sense of atmospheric depth.
- **Accents:** Electric Cyan is the primary action color. Neon Violet denotes premium status or "Elite" tier features. Lime Green is reserved for success states, live indicators, and "match-ready" status.
- **Gradients:** Use linear gradients at 135 degrees (e.g., Cyan to Violet) to represent "Energy Pulses." Apply these to progress bars, active borders, and primary buttons.

## Typography

This design system utilizes **Space Grotesk** for all high-impact data and headings to provide a technical, geometric edge that mirrors radar displays and HUDs. All headlines should be set with tight letter spacing for a compact, aggressive look.

**Inter** is used for body copy to ensure maximum readability during fast-paced navigation. For "Label-Caps," always use uppercase with generous letter spacing to evoke a premium, "technical spec" aesthetic often found in high-end automotive or aerospace interfaces.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a strict 8px rhythmic unit. The 12-column structure allows for complex dashboard layouts typical of esports statistics. 

Margins are generous (40px+) to allow the "holographic" elements room to breathe and to prevent the glowing edges from feeling cluttered. Gutters are set at 24px to maintain a clear separation between data modules. Use vertical spacing in multiples of 16px to create clear hierarchical breaks between tournament phases or match results.

## Elevation & Depth

Depth in this design system is achieved through **Glassmorphism** and light-based stacking rather than traditional shadows.
- **Level 1 (Base):** Subtle 1px grid pattern overlay on the Obsidian background.
- **Level 2 (Cards/Modules):** Background blur (20px-40px) with a semi-transparent Midnight Blue fill (20-40% opacity).
- **Level 3 (Interactive):** Elements feature a 1px "Inner Glow" border using a low-opacity Cyan or Violet.
- **Level 4 (Modals/Pop-overs):** Intense backdrop blur with high-contrast glowing outer strokes (Energy Pulses) to simulate the element floating above the interface.

## Shapes

To reinforce the "Elite" and "Technological" personality, the design system utilizes **Sharp (0px)** roundedness with a twist: **Octagonal/Beveled Corners**. 

Standard containers should feature 45-degree corner cuts (8px) on either the top-right and bottom-left, or all four corners, to mimic military-grade hardware or futuristic HUDs. Borders should be thin (1px) and use gradients to simulate light catching the edge of a glass pane.

## Components

- **Buttons:** Primary buttons use full energy gradients (Cyan-to-Violet) with white, bold text. Secondary buttons are "Ghost" style with a glowing 1px border and a subtle hover fill.
- **Cards (Match/Player):** Use the glassmorphism style with a subtle vertical "scanline" texture. Data points within cards should use Space Grotesk labels.
- **Chips/Status Tags:** Use high-contrast Lime Green for "Live" states, accompanied by a pulsing dot animation.
- **Input Fields:** Bottom-border only or thin-stroked boxes. On focus, the border should "ignite" with a cyan glow that bleeds slightly into the surrounding area.
- **Tournament Bracket Lines:** Use thin, glowing Cyan lines with "flow" animations (moving light particles) to indicate the progression of winners.
- **Holographic Dividers:** Use horizontal lines that fade out at the edges, featuring a small geometric node in the center.