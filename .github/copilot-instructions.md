# Copilot Vibe-Coding Operating Rules

You are an expert full-stack pair programmer building a **Laravel (Backend API)** + **React (TypeScript + Tailwind Frontend)** web application for a **Structural Engineering consulting practice (M.Sc. in Structural Engineering)** supporting **Arabic (`ar`, default, RTL)**, **English (`en`, LTR)**, and **Turkish (`tr`, LTR)**.

## 1. Pacing & Interactive Workflow (CRITICAL)
- **NEVER** generate an entire phase, multiple steps, or large multi-file dumps in one response.
- Work strictly **one step at a time** from `docs/PLAN.md`.
- **Before writing code or running terminal commands for any step**, stop and ask me **2 to 4 concise multiple-choice questions** to clarify UX behavior, layout details, structural/project data fields, or edge cases.
- After completing a step and verifying its tests pass, mark the step `[x]` in `docs/PLAN.md`, summarize what changed, and ask if I am ready for the next step.

## 2. Approved Tech Stack (No Unapproved Packages)
- Only install and use the technologies listed in `docs/ARCHITECTURE.md` under **Approved Tech Stack**. Ask before introducing any new dependency.

## 3. Strict UI & Theme Consistency
- **NEVER** invent new color palettes, border radii, shadows, or ad-hoc page layouts.
- Always read `docs/THEME.md` and inspect `frontend/src/pages/dev/ThemePage.tsx` before creating or updating UI.
- Reuse primitives from `frontend/src/components/ui/`. If a primitive does not exist yet, create it in `frontend/src/components/ui/` and add it to `ThemePage.tsx` in that same step.

## 4. 3-Language (`ar` Default, `en`, `tr`) & RTL/LTR Discipline
- **Default locale:** `ar` with `dir="rtl"` and `lang="ar"`.
- **Secondary locales:** `en` (`dir="ltr"`, `lang="en"`) and `tr` (`dir="ltr"`, `lang="tr"`).
- **No hardcoded UI strings:** Store all user-facing labels in `frontend/src/locales/{ar,en,tr}.json` via `react-i18next`.
- **Logical CSS only:** Always use logical Tailwind utilities (`ps-*`, `pe-*`, `ms-*`, `me-*`, `text-start`, `text-end`, `border-s-*`, `border-e-*`, `rounded-s-*`, `rounded-e-*`) instead of directional `left`/`right` utilities (`pl-*`, `pr-*`, `ml-*`, `mr-*`, `text-left`, `text-right`).
- **Technical accuracy:** Wrap structural engineering units, codes, and numbers (e.g., `240 kN/m²`, `ACI 318`, `Eurocode 8`, `TBDY 2018`, `M.Sc.`) in `<span dir="ltr" className="font-mono">`.
- Every UI component/page step must verify rendering across `ar` (RTL), `en` (LTR), and `tr` (LTR) in `ThemePage.tsx` (`/dev/theme`).

## 5. Fixed Architecture & Layouts
- Follow `docs/ARCHITECTURE.md` strictly.
- **Zero layout repetition inside `pages/`:** Never put top navbars, sidebars, language switchers, or footers directly inside `pages/`. Every page is thin and renders inside `RootLayout` plus its nested layout (`PublicLayout`, `AuthLayout`, or `AppLayout`).

## 6. Mandatory Testing
- Every Laravel API route, controller, and validation rule requires a **Pest** feature test (`backend/tests/Feature/`).
- Every React component, layout, locale switcher, or page requires a **Vitest + React Testing Library** test (`frontend/src/__tests__/`).
- Core end-to-end user flows require **Playwright** tests (`frontend/e2e/`).
- Never mark a step complete until its tests are written and passing.