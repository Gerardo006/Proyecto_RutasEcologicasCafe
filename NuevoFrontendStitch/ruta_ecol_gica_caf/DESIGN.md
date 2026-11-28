---
name: Ruta Ecológica Café
colors:
  surface: '#f2fcf4'
  surface-dim: '#d2ddd5'
  surface-bright: '#f2fcf4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#ecf6ee'
  surface-container: '#e6f0e9'
  surface-container-high: '#e0ebe3'
  surface-container-highest: '#dbe5dd'
  on-surface: '#141e19'
  on-surface-variant: '#414944'
  inverse-surface: '#29332d'
  inverse-on-surface: '#e9f3eb'
  outline: '#717973'
  outline-variant: '#c0c8c2'
  surface-tint: '#3b6752'
  primary: '#023423'
  on-primary: '#ffffff'
  primary-container: '#1e4b38'
  on-primary-container: '#8bbaa2'
  inverse-primary: '#a1d1b8'
  secondary: '#a33d17'
  on-secondary: '#ffffff'
  secondary-container: '#fc7f54'
  on-secondary-container: '#6c1e00'
  tertiary: '#003422'
  on-tertiary: '#ffffff'
  tertiary-container: '#134c35'
  on-tertiary-container: '#84bb9e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bdedd3'
  primary-fixed-dim: '#a1d1b8'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#224f3c'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59d'
  on-secondary-fixed: '#390c00'
  on-secondary-fixed-variant: '#832700'
  tertiary-fixed: '#b6efd0'
  tertiary-fixed-dim: '#9ad3b4'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#185039'
  background: '#f2fcf4'
  on-background: '#141e19'
  surface-variant: '#dbe5dd'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
  headline-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

The design system is engineered for rural smallholders, cooperative field technicians, and agronomists coordinating agricultural biomass logistics in Loja, Ecuador. The interface blends modern clarity with grounded agricultural reliability. The visual language conveys environmental responsibility, precision routing, and operational efficiency without unnecessary ornamentation.

The core visual style is modern, spacious, and utilitarian. It leverages clean surfaces, generous tap targets, tactile contrast, and robust legibility under varied outdoor lighting conditions (such as high-glare equatorial sunlight). Interfaces rely on high-contrast foreground-to-background balance, crisp structural borders, and subtle elevation to keep data readable across rugged field tablets and mobile devices.

## Colors

The color system is rooted in the lush Andean valley flora and the raw clay soils of southern Ecuador. 

- **Primary (`#1E4B38`, `#285E46`, `#163628`):** Deep emerald and forest green anchor structural headers, active tab highlights, primary wayfinding nodes, and brand weight.
- **Secondary / Accent (`#D46138`, `#B84D28`, `#E27954`):** Warm terracotta and baked clay define primary execution buttons, route recommendations, high-priority route segments, and critical operational triggers.
- **Backgrounds & Canvas:** Clear, light off-white (`#F8F9FA`) and vegetative tinted off-whites (`#F1F4F2`, `#FFFFFF`). Heavy, dark coffee-brown surface backgrounds are strictly prohibited to maintain glare-resistant outdoor readability.
- **Surfaces:** Pure white (`#FFFFFF`) with distinct borders (`#E2E8E4`) to retain shape integrity against light canvas backgrounds.
- **Semantic Status Signals:**
  - **Optimal / Safe:** Forest Green (`#15803D`) with tint container (`#DCFCE7`).
  - **Moderate / Caution:** Andean Amber (`#D97706`) with tint container (`#FEF3C7`).
  - **Critical Risk / Disruption:** Red Clay (`#DC2626`) with tint container (`#FEE2E2`).
- **Road Condition Classifications:**
  - *Excelente (Paved/Smooth):* Emerald Green (`#15803D` / background `#E8F5E9`).
  - *Regular (Mixed/Gravel):* Warm Ocher (`#D97706` / background `#FFF8E1`).
  - *Difícil / Lastrado (Unpaved/Rough):* Terracotta Rose (`#C2410C` / background `#FBE9E7`).

## Typography

The typographic hierarchy prioritizes scanning efficiency and high-glare legibility. 

- **Display & Headlines (Plus Jakarta Sans):** The geometric, open apertures and friendly curves of Plus Jakarta Sans convey modern agricultural tech without feeling cold or generic. Headlines must remain tight, compact, and descriptive.
- **Body & Controls (Inter):** Inter provides maximum functional clarity across dense logistical metrics (tonnage, distances, transit times, fuel estimates). The tall x-height and clear distinction between numbers and uppercase letters make it resilient on vibrating field tablets or budget mobile screens.
- **Numeric & Metric Display:** Weight and volume metrics (e.g., `4.2 t pulpa`, `18.6 km`) leverage medium or semibold weights with tabular numerical alignment to allow instant comparison across route alternatives.

## Layout & Spacing

The layout structure is built around an edge-to-edge interactive GIS viewport paired with floating, high-density modular cards.

- **Breakpoints:**
  - Mobile (`< 768px`): Full-viewport map base with an expandable bottom sheet drawer housing route metrics and transport parameters. Margins are fixed at `1rem`.
  - Tablet / Desktop (`≥ 768px`): Split canvas or overlay architecture with a floating left-hand parameter panel (`width: 380px` to `420px`), floating quick-metric HUD chips at the top right, and an open map canvas.
- **Rhythm & Safe Areas:** An 8px base rhythm governs all layout spacing. All mobile interactive touch targets (buttons, waypoint pickers, toggles) must respect a minimum touch dimension of `48x48px` to ensure smooth operation when handling hardware in active farm settings.

## Elevation & Depth

Visual hierarchy uses crisp boundaries combined with subtle physical elevation. This prevents map layers from visually competing with navigational controls.

- **Level 0 (Map Canvas / Background):** Flat plane containing topological lines, satellite imagery, roads, and farm parcels.
- **Level 1 (Docked Data Cards / Table Sections):** Solid white surface `#FFFFFF` bounded by a 1px border of `#E2E8E4`.
- **Level 2 (Floating Action Panels & Sidebars):** Floating cards and panels use a clean white background (`#FFFFFF`) with a 1px perimeter line of `#E2E8E4` and a directional ambient drop shadow: `0px 4px 16px -2px rgba(22, 54, 40, 0.08)`. The shadow is tinted with the primary forest hue to anchor it organically to the screen.
- **Level 3 (Modal Overlays / Route Comparison Drawers):** `0px 12px 32px -4px rgba(22, 54, 40, 0.14)`.

## Shapes

The interface embraces a balanced curvature model:
- **Base Cards & Control Panels:** 12px to 16px corner radius (`rounded-lg`), creating an approachable, tactile card silhouette that feels distinct from standard generic geometric grids.
- **Pill Badges & Filter Chips:** Fully rounded pill capsules (`rounded-full`) for road state indicators, crop types (pulp vs. pseudostem/banana trunk), and vehicle weight classes.
- **Action Buttons & Inputs:** 10px to 12px curvature (`rounded-md` / `rounded-lg`) to balance structural definition and soft touch targets.

## Components

### Buttons & Interactive Controls
- **Primary CTA:** Solid Terracotta `#D46138`, white text, 12px border radius. Hover state darkens to `#B84D28`. Focused state provides a 3px ring of `#E27954` at 40% opacity. Used strictly for "Calcular Ruta", "Asignar Flete", or "Exportar Guía de Transporte".
- **Secondary CTA:** Forest Green `#1E4B38` fill or 1.5px outline with transparent/white background.
- **Utility Buttons:** Pure white background `#FFFFFF`, border `#D0D9D4`, icon and label `#163628`.

### Badges & Road Status Chips
- Indicators use pill geometry with an icon dot prefix:
  - *Camino Óptimo / Asfaltado:* `#DCFCE7` surface, `#15803D` text, `#16A34A` solid indicator dot.
  - *Tránsito Regular / Lastrado:* `#FEF3C7` surface, `#B45309` text, `#D97706` solid indicator dot.
  - *Vía Crítica / Fango / Derrumbe:* `#FEE2E2` surface, `#B91C1C` text, `#DC2626` solid indicator dot.

### Route Metric Stat Chips
- Compact HUD indicators positioned atop map views.
- Composed of a white container (`#FFFFFF`), subtle border (`#E2E8E4`), with a two-line layout:
  - Top line: 11px uppercase label in neutral gray (`#5A645E`).
  - Bottom line: 16px bold numerical value with metric unit (e.g., `14.2 km`, `45 min`, `-18% CO₂`).

### Form Inputs & Cargo Selection
- Explicit selector inputs for cargo types (*Pulpa de Café fresca*, *Mucílago*, *Vástago/Raquis de Plátano*).
- Stepper controls and volume sliders have high contrast, wide touch fields (`h-12`), and 1.5px default borders in `#CBD5E1`, focusing to `#1E4B38`.

### Floating Side Navigation & Panels
- Semi-translucent blur surfaces: `rgba(255, 255, 255, 0.94)` paired with `backdrop-filter: blur(12px)`.
- Eliminates standard account profiles, avatars, or session links in favor of contextual action utilities: Route History, Biomass Volume Filters, Map Layer Toggle, and Direct Dispatch Summary.