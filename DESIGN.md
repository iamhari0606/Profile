---
name: Nocturnal Precision
colors:
  surface: '#041329'
  surface-dim: '#041329'
  surface-bright: '#2c3951'
  surface-container-lowest: '#010e24'
  surface-container-low: '#0d1c32'
  surface-container: '#112036'
  surface-container-high: '#1c2a41'
  surface-container-highest: '#27354c'
  on-surface: '#d6e3ff'
  on-surface-variant: '#e9bcb6'
  inverse-surface: '#d6e3ff'
  inverse-on-surface: '#233148'
  outline: '#af8782'
  outline-variant: '#5f3f3a'
  surface-tint: '#ffb4aa'
  primary: '#ffb4aa'
  on-primary: '#690003'
  primary-container: '#e50010'
  on-primary-container: '#fff6f4'
  inverse-primary: '#c0000b'
  secondary: '#41e4c0'
  on-secondary: '#00382d'
  secondary-container: '#00c7a5'
  on-secondary-container: '#004d3f'
  tertiary: '#b6c6ed'
  on-tertiary: '#20304f'
  tertiary-container: '#627294'
  on-tertiary-container: '#f8f7ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad5'
  primary-fixed-dim: '#ffb4aa'
  on-primary-fixed: '#410001'
  on-primary-fixed-variant: '#930006'
  secondary-fixed: '#5ffbd6'
  secondary-fixed-dim: '#38debb'
  on-secondary-fixed: '#002019'
  on-secondary-fixed-variant: '#005142'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#b6c6ed'
  on-tertiary-fixed: '#091b39'
  on-tertiary-fixed-variant: '#374767'
  background: '#041329'
  on-background: '#d6e3ff'
  surface-variant: '#27354c'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  title-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1440px
---

## Brand & Style
The brand personality is authoritative, sophisticated, and technologically advanced. It is designed for high-stakes environments where precision and clarity are paramount. The target audience includes executive leadership, data analysts, and luxury enthusiasts who value a "command center" aesthetic.

The design style is a hybrid of **Minimalism** and **Glassmorphism**, set against a deep, nocturnal atmosphere. By replacing harsh blacks with a deep navy foundation, the interface gains a sense of infinite depth and intellectual calm. The crimson red accents provide a sharp, high-contrast focal point that signals importance and action without overwhelming the user.

## Colors
The palette is anchored by a deep navy blue (`#0a192f`), providing a more nuanced and "premium" dark mode than pure black. 

- **Primary Crimson (#e50010):** Reserved for critical actions, alerts, and primary brand markers. It should be used sparingly to maintain its impact.
- **Surface Strategy:** Layers are built using progressively lighter shades of navy. The background is the darkest, while containers that "sit closer" to the user use lighter, desaturated navy tones.
- **Typography Colors:** Use a pale silver-blue (`#ccd6f6`) for primary text to reduce eye strain and a muted slate (`#8892b0`) for secondary information.

## Typography
This design system utilizes a high-contrast typographic pairing to bridge the gap between classic editorial elegance and modern technical utility.

- **Headlines:** Bodoni Moda brings a luxury, high-fashion authority to the layout. Use it for large display text and section headings.
- **Body:** Inter provides maximum legibility for data-dense areas and long-form descriptions.
- **Labels:** JetBrains Mono is used for metadata, status indicators, and technical readouts to reinforce the "precision" narrative.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain an editorial, structured feel, while transitioning to a fluid model on smaller devices.

- **Grid:** A 12-column grid is used for desktop (1440px max width).
- **Rhythm:** All spacing (padding, margins, gaps) must be multiples of the 4px base unit. 
- **Responsive Behavior:** On mobile, margins shrink to 16px. Elements that span 4 columns on desktop should stack vertically or reflow into 2 columns depending on content density.

## Elevation & Depth
Depth is communicated through **Tonal Layers** and **Subtle Glassmorphism** rather than traditional drop shadows.

- **Stacking:** Higher elevation is represented by lighter navy surface colors.
- **Glass Effects:** Floating panels (like modals or navigation bars) should use a semi-transparent background (`surface-container` at 80% opacity) with a `20px` backdrop blur.
- **Borders:** Use low-contrast outlines (`#233554`) to define boundaries between sections without creating visual noise. Only use a Crimson border for active states or critical focus.

## Shapes
The shape language is **Soft** but disciplined. 

- **Corners:** Use a `0.25rem` (4px) radius for standard components like buttons and input fields. This maintains a precise, architectural feel.
- **Containers:** Larger cards and modals may use `0.5rem` (8px) to provide a subtle distinction from smaller UI elements.
- **Strictness:** Avoid pill-shapes or high-radius circles except for strictly circular icons or avatars.

## Components
- **Buttons:** Primary buttons are solid Crimson (`#e50010`) with white text. Secondary buttons use an outline style with the primary crimson color.
- **Inputs:** Use the `surface-dim` color for the field background with a subtle `outline` border. The label should use `label-sm` in the muted slate color.
- **Cards:** Cards should not have shadows. Instead, use a slightly lighter navy than the background (`surface-container`) and a 1px border.
- **Chips:** Used for status. High-priority chips use a Crimson background; neutral/technical chips use the monospaced font with a dark navy background.
- **Lists:** Separated by thin `233554` lines. Hover states should use a subtle highlight of `surface-container-high`.
- **Data Visualizations:** Use Crimson for the primary data series, and the secondary teal/mint (`#64ffda`) for comparison metrics to ensure clear differentiation against the navy background.