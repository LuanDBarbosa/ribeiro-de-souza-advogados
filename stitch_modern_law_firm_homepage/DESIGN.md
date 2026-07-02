---
name: Sovereign Counsel
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#46464f'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#767680'
  outline-variant: '#c6c5d0'
  surface-tint: '#535b8d'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#0d1745'
  on-primary-container: '#7881b5'
  inverse-primary: '#bbc3fc'
  secondary: '#705d00'
  on-secondary: '#ffffff'
  secondary-container: '#ffde5d'
  on-secondary-container: '#756100'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#000d5f'
  on-tertiary-container: '#6c7be3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dee0ff'
  primary-fixed-dim: '#bbc3fc'
  on-primary-fixed: '#0d1745'
  on-primary-fixed-variant: '#3b4373'
  secondary-fixed: '#ffe170'
  secondary-fixed-dim: '#e4c546'
  on-secondary-fixed: '#221b00'
  on-secondary-fixed-variant: '#554600'
  tertiary-fixed: '#dfe0ff'
  tertiary-fixed-dim: '#bbc3ff'
  on-tertiary-fixed: '#000d5f'
  on-tertiary-fixed-variant: '#2b3ba1'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  legal-blue-muted: '#176BE0'
  ink-black: '#01041A'
  parchment-white: '#FFFFFF'
typography:
  display-lg:
    fontFamily: Merriweather
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Merriweather
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Merriweather
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Merriweather
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Outfit
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  button:
    fontFamily: Outfit
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-padding: 80px
---

## Brand & Style

The design system is engineered to project authority, precision, and unwavering reliability. It targets a high-net-worth and corporate clientele who value legacy and meticulous attention to detail.

The visual style is a blend of **Corporate Modern** and **Minimalism**, utilizing expansive whitespace to signify clarity of thought and "breathing room" for complex legal matters. The aesthetic leans into professional architectural motifs—sharp lines, structured grids, and a sense of permanence. By combining a deep, authoritative navy with shimmering gold accents, the interface evokes the atmosphere of a prestigious physical law office—stately, quiet, and profoundly competent.

## Colors

This design system utilizes a high-contrast palette to establish hierarchy and prestige.

- **Primary (Midnight Navy):** Used for primary backgrounds, heavy typography, and navigation bars to establish a foundation of trust.
- **Secondary (Heritage Gold):** Reserved strictly for high-value actions, interactive states, and subtle accents that draw the eye toward key information.
- **Neutral (Slate Grays & Whites):** Provides the canvas. We use a "Parchment White" for main content areas to reduce eye strain and maintain a premium feel.
- **Tonal Usage:** Large sections of Midnight Navy should be paired with Heritage Gold or White text. Use the "Legal Blue Muted" for secondary interface elements like icons or information callouts.

## Typography

The typography strategy balances traditional legal authority with modern digital legibility.

- **Headlines:** Merriweather provides a sophisticated, serif foundation. It should be used for all major section headers and "Display" moments to convey intellectual depth.
- **Body:** Inter is the workhorse for readability. Its neutral, geometric construction ensures that long-form legal disclosures or practice area descriptions are easily digestible.
- **UI Labels:** Outfit is used for navigation, buttons, and small captions. Its slightly more modern, geometric flair adds a contemporary edge to the otherwise classic system.

**Editorial Rule:** Headlines should utilize "Sentence case" to feel more modern and approachable, while "Label Caps" are used for overlines to categorize content (e.g., "PRACTICE AREAS").

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to maintain a sense of structured containment, centered within a 1200px container.

- **Rhythm:** An 8px base unit governs all spacing. Vertical margins between sections should be generous (80px - 120px) to reinforce the high-end, minimalist aesthetic.
- **Grid:** Use a 12-column layout for desktop. Practice areas and attorney profiles should span 4 columns (3-up) or 6 columns (2-up) to maintain significant scale.
- **Mobile:** On mobile, the grid collapses to a single column with 16px side margins. Padding between content blocks is reduced to 48px to maintain momentum while scrolling.

## Elevation & Depth

To maintain a "High-End" feel, this design system avoids heavy shadows, opting instead for **Tonal Layers** and **Low-Contrast Outlines**.

- **Surfaces:** Depth is created by placing white "cards" on light-gray backgrounds (`#F8F9FA`).
- **Borders:** Use subtle, 1px borders in a muted version of the primary color or a light silver to define areas without creating visual clutter.
- **Interactions:** Only primary buttons and active "State Cards" should receive a shadow. When used, shadows should be extremely diffused (24px blur), low-opacity (10%), and slightly tinted with the Primary Blue to feel integrated rather than "floating."

## Shapes

The shape language is conservative and architectural. UI elements use **Soft (0.25rem)** corners to take the "edge" off the design while remaining predominantly rectangular and formal. 

- **Exceptions:** Form inputs and primary buttons follow the standard 4px (0.25rem) radius. Avoid pill-shapes or fully circular elements, as they contradict the serious, structured nature of a law firm. 
- **Imagery:** Architectural photography should be cropped with sharp, 90-degree corners or the same subtle 4px radius to match the UI components.

## Components

- **Buttons:** Primary buttons use the Midnight Navy background with White text and a Heritage Gold bottom-border (2px) that appears on hover. Secondary buttons use a simple Midnight Navy outline.
- **Input Fields:** Use a "Floating Label" style with a 1px bottom border. On focus, the border transitions to Heritage Gold.
- **Cards:** Used for practice areas and attorney bios. Cards should have no background (ghost cards) or a flat white background with a very subtle border. No heavy drop shadows.
- **Chips/Tags:** Used for legal categories. Use a light blue-gray tint with Navy text. Sharp corners or minimal rounding only.
- **Lists:** Use custom bullet points featuring the Heritage Gold color—either a small solid square or a minimalist chevron.
- **Navigation:** A sticky top header with a "Request Consultation" primary button in Gold to ensure the primary conversion path is always visible.