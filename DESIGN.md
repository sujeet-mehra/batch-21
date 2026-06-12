---
name: Lumina Learning
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#464555'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4d44e3'
  primary: '#3525cd'
  on-primary: '#ffffff'
  primary-container: '#4f46e5'
  on-primary-container: '#dad7ff'
  inverse-primary: '#c3c0ff'
  secondary: '#712ae2'
  on-secondary: '#ffffff'
  secondary-container: '#8a4cfc'
  on-secondary-container: '#fffbff'
  tertiary: '#7e3000'
  on-tertiary: '#ffffff'
  tertiary-container: '#a44100'
  on-tertiary-container: '#ffd2be'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#3323cc'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb695'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7b2f00'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
  button:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  container-margin: 24px
  gutter: 16px
---

## Brand & Style
The design system is engineered to feel like a high-end educational institution translated into a digital-first interface. It prioritizes clarity and focus to reduce cognitive load, while using subtle glassmorphism and depth to signify modern sophistication.

The target audience consists of lifelong learners and professionals seeking career advancement. The UI evokes a sense of "structured inspiration"—where the reliability of the platform (clean grids, professional type) meets the excitement of progress (vibrant gradients, soft depth). The aesthetic is light, airy, and premium, avoiding the cluttered look of traditional marketplaces.

## Colors
This design system utilizes a palette that balances authority with energy. The primary Indigo and secondary Violet create a "learning" core, while the Cyan accent is reserved for interactive growth metrics and conversion focal points.

**Dark Mode Strategy:**
For dark mode, the background shifts to a deep slate (#0F172A). Surfaces utilize a "layered glass" approach, where container backgrounds use semi-transparent whites (e.g., `rgba(30, 41, 59, 0.7)`) with a subtle 1px border (#1E293B) to maintain structure. Accent gradients should increase in saturation slightly to ensure accessibility against dark backdrops.

## Typography
The system uses a duo-font approach. **Plus Jakarta Sans** provides a friendly yet modern geometric feel for headings, making the platform feel approachable. **Inter** is used for all functional body text and UI labels due to its exceptional legibility and neutral tone, which is critical for long-form course descriptions and complex dashboards.

Line heights are generous to prevent visual fatigue during long learning sessions. Letter spacing is slightly tightened on large headlines to maintain high-impact visual density.

## Layout & Spacing
The layout is built on a strict **8px grid system**. This ensures consistent rhythm across all components. 

- **Desktop:** A 12-column fluid grid with a maximum container width of 1280px. Gutters are fixed at 24px.
- **Tablet:** 8-column grid with 16px margins.
- **Mobile:** 4-column grid with 16px margins.

Spacing follows a geometric progression. Use `xl` (32px) for spacing between major sections and `md` (16px) for internal component padding. Safe areas are prioritized to ensure the UI feels uncrowded, particularly in course player views where focus is paramount.

## Elevation & Depth
This design system uses **Layered Glassmorphism** to establish hierarchy. 

1.  **Level 0 (Base):** Background color (#F8FAFC).
2.  **Level 1 (Cards):** Solid white or very light grey with a 1px border (#F1F5F9). Soft shadow: `0px 4px 20px rgba(0, 0, 0, 0.05)`.
3.  **Level 2 (Dropdowns/Modals):** Glassmorphism effect. Background: `rgba(255, 255, 255, 0.7)`, Backdrop-blur: `12px`, Border: `1px solid rgba(255, 255, 255, 0.3)`.
4.  **Level 3 (Floating Action):** Deepest shadow: `0px 12px 32px rgba(79, 70, 229, 0.15)`.

Shadows are never pure black; they are tinted with the primary Indigo to maintain a cohesive, "lit" environment.

## Shapes
The shape language is defined by the **12px (0.75rem) corner radius**, providing a soft, modern, and friendly appearance that avoids the clinical feel of sharp corners. 

- **Standard Components:** 12px (Buttons, Input Fields, Cards).
- **Large Surfaces:** 24px (Course Thumbnails, Modals).
- **Interactive Tags/Chips:** Full rounded (Pill-shaped) to distinguish them from actionable buttons.

## Components

### Buttons
- **Primary:** Background uses the Brand Gradient. White text. Subtle outer glow on hover.
- **Secondary:** Transparent background with Primary border and text. Background fills with a 10% primary tint on hover.
- **Ghost:** No border. Text is neutral-dark. Used for low-priority actions like "Cancel."
- **States:** 
  - *Hover:* Increase gradient brightness by 5% and shadow spread by 4px.
  - *Active:* Scale down to 0.98.
  - *Disabled:* Opacity 40%, cursor: not-allowed.

### Cards (Course Cards)
- Background: Level 1 elevation.
- 1px internal border to define edges against the light background.
- Imagery at the top with a 12px top-only radius.
- Interactive hover: The card rises (Level 2 elevation) and the shadow darkens slightly.

### Form Inputs
- Background: White with 1px border (#E2E8F0).
- **Focus State:** Border changes to Primary (#4F46E5) with a 4px soft outer "ring" of the same color at 15% opacity.
- Labels: `body-sm` bold, positioned above the field.

### Course Progress Bar
- Background: #E2E8F0.
- Fill: Accent Gradient (Cyan). 
- Height: 6px with fully rounded ends.

### Chips/Badges
- Small, pill-shaped.
- Light tint of the status color (e.g., Success green at 10% opacity) with high-contrast text of the same hue.