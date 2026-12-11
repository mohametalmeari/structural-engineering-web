# Structural Engineering Design System & Theme Specification

> **Rule:** Copilot must inspect `frontend/src/pages/dev/ThemePage.tsx` and reuse exact component primitives and Tailwind utility patterns defined here. Never invent ad-hoc palettes, border radii, or directional (`left`/`right`) spacing classes.

## 1. Visual Identity & Architectural Aesthetic
- **Tone:** Structural precision, technical authority, and clean engineering clarity.
- **Typography:**
  - **Arabic (`ar`):** `IBM Plex Sans Arabic`, `Cairo`, sans-serif
  - **English (`en`) & Turkish (`tr`):** `IBM Plex Sans`, `Inter`, sans-serif
  - **Technical Specs / Codes / Units (`kN`, `MPa`, `ACI 318`, `Eurocode 8`, `TBDY 2018`):** `IBM Plex Mono`, monospace
- **Color Palette:**
  - **Page Canvas:** `bg-stone-50`
  - **Elevated Surfaces / Cards:** `bg-white`
  - **Primary Structural Dark (Headers, Hero accents, Dark sections):** `slate-900`
  - **Primary Accent (Steel Blueprint Blue):** `sky-700` (Hover: `sky-800`, Focus ring: `focus:ring-sky-600/25`)
  - **Secondary Engineering Highlight (Structural Amber):** `amber-600` (M.Sc. credential badges, key specs)
  - **Text Hierarchy:**
    - Headings: `text-slate-900 font-semibold tracking-tight`
    - Body: `text-slate-600 leading-relaxed`
    - Muted / Metadata: `text-slate-500 text-sm`
  - **Borders & Dividers:** `border-slate-200`

## 2. RTL / LTR Logical Spacing Rules (MANDATORY)
- **NEVER use:** `pl-*`, `pr-*`, `ml-*`, `mr-*`, `text-left`, `text-right`, `border-l-*`, `border-r-*`, `rounded-l-*`, `rounded-r-*`.
- **ALWAYS use:** `ps-*`, `pe-*`, `ms-*`, `me-*`, `text-start`, `text-end`, `border-s-*`, `border-e-*`, `rounded-s-*`, `rounded-e-*`.
- **Technical Units:** Wrap engineering numbers/units/codes (e.g., `240 kN/m²`, `M.Sc.`, `TBDY 2018`) in `<span dir="ltr" className="font-mono">`.

## 3. Standard Component Classes (`frontend/src/components/ui/`)

### Buttons (`Button.tsx`)
- **Primary:** `inline-flex items-center justify-center gap-2 bg-sky-700 hover:bg-sky-800 text-white font-medium px-5 py-2.5 rounded-lg transition shadow-sm focus:outline-none focus:ring-2 focus:ring-sky-600/30 disabled:opacity-50`
- **Secondary:** `inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-50 text-slate-800 border border-slate-300 font-medium px-5 py-2.5 rounded-lg transition focus:outline-none focus:ring-2 focus:ring-slate-400/30`
- **Ghost:** `inline-flex items-center justify-center gap-2 text-slate-600 hover:text-slate-900 hover:bg-slate-100 font-medium px-3 py-2 rounded-lg transition`

### Cards (`Card.tsx`)
- **Standard Card:** `bg-white border border-slate-200 rounded-xl p-6 shadow-sm`
- **Engineering Spec Card:** `bg-white border border-slate-200 border-s-4 border-s-sky-700 rounded-xl p-6 shadow-sm`

### Form Controls (`Input.tsx`, `Textarea.tsx`, `Select.tsx`)
- **Label:** `block text-sm font-medium text-slate-800 mb-1.5 text-start`
- **Input / Select / Textarea:** `w-full rounded-lg border border-slate-300 bg-white px-3.5 py-2.5 text-slate-900 placeholder:text-slate-400 text-start focus:border-sky-700 focus:outline-none focus:ring-2 focus:ring-sky-700/20`
- **Error Message:** `mt-1 text-xs text-red-600 text-start`

### Badges (`Badge.tsx`)
- **Code / Spec Badge:** `inline-flex items-center rounded-md bg-slate-100 px-2.5 py-1 text-xs font-mono font-medium text-slate-700 border border-slate-200`
- **Credential Badge:** `inline-flex items-center rounded-md bg-amber-50 px-2.5 py-1 text-xs font-medium text-amber-800 border border-amber-200`

## 4. Layout Proportions & Containers
- **Max Content Width:** `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- **Section Vertical Spacing:** `py-16 sm:py-20`
- **Grids:**
  - Services: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
  - Case Studies: `grid grid-cols-1 md:grid-cols-2 gap-8`

## 5. `ThemePage.tsx` (`/dev/theme`) Requirements
`ThemePage.tsx` must render:
1. Live **Language & Direction Switcher (`AR [RTL]` / `EN [LTR]` / `TR [LTR]`)**.
2. Typography samples across Arabic, English, Turkish, and inline `<span dir="ltr">` engineering specs.
3. All `Button` variants (`primary`, `secondary`, `ghost`, `disabled`).
4. `Card` and `Engineering Spec Card` samples.
5. `Input`, `Select`, and `Textarea` in default and validation-error states.
6. `Badge` variants and a sample structural engineering specification table.