---
name: Neo-Andean Noir
colors:
  surface: '#141218'
  surface-dim: '#141218'
  surface-bright: '#3b383e'
  surface-container-lowest: '#0f0d13'
  surface-container-low: '#1d1b20'
  surface-container: '#211f24'
  surface-container-high: '#2b292f'
  surface-container-highest: '#36343a'
  on-surface: '#e6e0e9'
  on-surface-variant: '#cbc4d2'
  inverse-surface: '#e6e0e9'
  inverse-on-surface: '#322f35'
  outline: '#948e9c'
  outline-variant: '#494551'
  surface-tint: '#cfbcff'
  primary: '#cfbcff'
  on-primary: '#381e72'
  primary-container: '#6750a4'
  on-primary-container: '#e0d2ff'
  inverse-primary: '#6750a4'
  secondary: '#cdc0e9'
  on-secondary: '#342b4b'
  secondary-container: '#4d4465'
  on-secondary-container: '#bfb2da'
  tertiary: '#e7c365'
  on-tertiary: '#3e2e00'
  tertiary-container: '#c9a74d'
  on-tertiary-container: '#503d00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#cfbcff'
  on-primary-fixed: '#22005d'
  on-primary-fixed-variant: '#4f378a'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#cdc0e9'
  on-secondary-fixed: '#1f1635'
  on-secondary-fixed-variant: '#4b4263'
  tertiary-fixed: '#ffdf93'
  tertiary-fixed-dim: '#e7c365'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#594400'
  background: '#141218'
  on-background: '#e6e0e9'
  surface-variant: '#36343a'
typography:
  display-xl:
    fontFamily: notoSerif
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: notoSerif
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  headline-md:
    fontFamily: notoSerif
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.15em
spacing:
  unit: 8px
  gutter: 24px
  margin-page: 64px
  section-gap: 128px
  container-max: 1440px
---

## Brand & Style

The design system is rooted in a "Neo-Andean Noir" aesthetic—a fusion of ancestral majesty and futuristic luxury. It targets high-net-worth travelers seeking exclusive, transformative experiences. The visual language balances the stark, cinematic void of deep space with the vibrant, textile-inspired colors of the Andes.

The style is **High-Contrast Minimalist**. It utilizes heavy black space to allow imagery and metallic accents to pop with museum-grade precision. Layouts are spacious and architectural, evoking the precision of Incan stonework through modern digital grids.

## Colors

The palette is anchored by a solid **Deep Black (#000000)** background to establish an immediate sense of prestige and focus. 

- **Metallic Gold (#D4AF37):** Reserved for primary calls to action, premium borders, and signature iconography. It represents the "Oro" of the sun.
- **Vibrant Fuchsia (#FF00FF):** Used sparingly for interactive highlights and energy, drawing inspiration from traditional Andean textiles.
- **Emerald Green (#50C878):** Used for experiential highlights, eco-luxury indicators, and secondary success states.
- **Surface Tones:** Dark neutrals are used only for subtle container separation, ensuring the UI never feels "gray" but remains truly black.

## Typography

The typography strategy pairs the timeless authority of a serif with the functional clarity of a modern sans-serif.

- **Headlines:** Use **Noto Serif** (refined alternative to Playfair) for all editorial titles. Large-scale displays should use generous letter spacing for a curated, gallery-like feel.
- **Body & Interface:** **Inter** provides a neutral, corporate balance to the expressive headlines. 
- **Hierarchy:** Use all-caps labels for navigation and category tags to reinforce the minimalist, architectural structure.

## Layout & Spacing

The design system utilizes a **Fixed Grid** model for desktop to maintain a controlled, cinematic composition.

- **Grid:** 12-column layout with wide 24px gutters.
- **Rhythm:** An 8px base unit drives all padding and margin decisions. 
- **White Space:** Use aggressive vertical spacing (Section Gaps) to separate narratives, ensuring the "luxury of space" is felt throughout the user journey. 
- **Imagery:** Photos should often break the grid or bleed to the edges to create a sense of scale.

## Elevation & Depth

In a solid black environment, traditional shadows are ineffective. Depth is instead achieved through **Tonal Layering** and **Luminosity**:

- **Layers:** Secondary surfaces use a slightly lighter `#0A0A0A` or `#121212` with a 1px Gold or Fuchsia stroke at 20% opacity.
- **Overlays:** Imagery must feature a 40-60% black gradient overlay at the bottom to ensure white typography remains legible and integrated into the dark theme.
- **Glassmorphism:** Use backdrop blurs (20px+) only for floating navigation bars or modal overlays to maintain a sense of lightness despite the dark palette.

## Shapes

The design system adopts a **Sharp (0)** roundedness profile. Right angles and straight lines communicate precision, structural integrity, and architectural permanence. 

- **Buttons & Inputs:** Hard 0px corners.
- **Image Containers:** Strictly rectangular.
- **Exceptions:** None. The visual language avoids curves to differentiate from softer, consumer-grade travel apps.

## Components

- **Primary Buttons:** Solid Metallic Gold (#D4AF37) with black text. On hover, the button expands slightly (scale 1.02) with a faint gold outer glow.
- **Ghost Buttons:** White or Fuchsia 1px border with transparent background. High-speed transition to solid fill on hover.
- **Luxury Cards:** Solid black background with a 1px border (#FFFFFF at 10% opacity). A gold top-border (2px) is used to denote "Featured" or "Ultra-Private" tours.
- **Image Hover:** Images should subtly zoom (1.05x) within their frames on hover, with the dark overlay decreasing in opacity by 10%.
- **Inputs:** Underline-only style (1px white/gold) to maintain the minimalist corporate feel.
- **Additional Elements:** 
    - **Vertical Rules:** Thin 1px gold vertical lines used to separate text columns, mimicking Incan architectural verticality.
    - **Custom Cursor:** A small fuchsia dot that expands into a gold ring when hovering over interactive elements.