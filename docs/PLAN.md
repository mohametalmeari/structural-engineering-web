# Structural Engineering Website — Phased Execution Roadmap

## Phase 1: Foundation, Theme & 3-Language Setup (`ar` Default, `en`, `tr`)
- [ ] **Step 1.1:** Initialize `backend/` (Laravel + Sanctum + Pest) and `frontend/` (React + TypeScript + Vite + Tailwind + React Router + React Query + `react-i18next` + Vitest + Playwright) with `ar.json` (default RTL), `en.json` (LTR), and `tr.json` (LTR).
- [ ] **Step 1.2:** Build atomic UI primitives (`Button`, `Input`, `Textarea`, `Select`, `Card`, `Badge`, `Modal`) in `frontend/src/components/ui/` strictly following `docs/THEME.md` and RTL/LTR logical classes.
- [ ] **Step 1.3:** Build `ThemePage.tsx` (`/dev/theme`) showcasing all UI primitives and testing live language/direction switching (`ar`, `en`, `tr`) + Vitest tests.
- [ ] **Step 1.4:** Build `RootLayout`, `PublicLayout`, `AuthLayout`, and `AppLayout` with localized navigation, language switcher, and layout/RTL Vitest tests.

## Phase 2: Admin Authentication & Protected Workspace
- [ ] **Step 2.1:** Build Laravel Sanctum auth endpoints (`POST /api/login`, `POST /api/logout`, `GET /api/user`) + Pest feature tests.
- [ ] **Step 2.2:** Build React `AuthContext`, protected route guard, and `LoginPage.tsx` inside `AuthLayout` + Vitest tests.

## Phase 3: Structural Engineering Portfolio, Services & Inquiries
- [ ] **Step 3.1:** Create Laravel migrations, models, form requests, API resources, and controllers for `projects` (with `ar`/`en`/`tr` JSON fields, structural system, design codes, location, year) and `inquiries` (client name, email/phone, project scope, location, timeline, message) + Pest feature tests.
- [ ] **Step 3.2:** Build public pages (`HomePage`, `ServicesPage`, `ProjectsPage`, `ProjectDetailPage`, `AboutPage`) inside `PublicLayout` using React Query + Vitest tests.
- [ ] **Step 3.3:** Build `ContactPage` inquiry submission flow + protected `AppLayout` dashboard (`OverviewPage`, `ProjectsManagerPage`, `InquiriesPage`) + Playwright E2E test covering language switching, project browsing, and inquiry submission.