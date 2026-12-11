# Application Architecture, Tech Stack & Page Hierarchy

## 1. Approved Tech Stack
- **Backend (`backend/`):**
  - Laravel (PHP 8.3+) + Laravel Sanctum (SPA/API authentication)
  - Database: SQLite for local development / MySQL or PostgreSQL for production
  - Translatable Model Attributes: JSON columns (`{"ar": "...", "en": "...", "tr": "..."}`)
  - Backend Testing: Pest PHP (`pestphp/pest`)
- **Frontend (`frontend/`):**
  - React + TypeScript + Vite
  - Routing: React Router (`react-router`)
  - Styling: Tailwind CSS
  - Localization: `i18next` + `react-i18next` (`ar.json`, `en.json`, `tr.json`)
  - Server State & HTTP: `@tanstack/react-query` + `axios`
  - Icons: `lucide-react`
  - Frontend Testing: Vitest + React Testing Library + Playwright

## 2. Repository Directory Structure
```text
structural-engineering-web/
├── .github/
│   └── copilot-instructions.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── THEME.md
│   └── PLAN.md
├── backend/                          # Laravel API
│   ├── app/
│   │   ├── Http/Controllers/Api/
│   │   ├── Http/Requests/
│   │   ├── Http/Resources/
│   │   └── Models/
│   ├── database/migrations/
│   └── tests/Feature/                # Pest API & validation tests
└── frontend/                         # React + TypeScript + Vite
    ├── e2e/                          # Playwright E2E specs
    └── src/
        ├── locales/
        │   ├── ar.json               # Default locale (RTL)
        │   ├── en.json               # English (LTR)
        │   └── tr.json               # Turkish (LTR)
        ├── lib/
        │   ├── api.ts                # Configured Axios instance
        │   └── i18n.ts               # i18next configuration
        ├── context/
        │   └── AuthContext.tsx       # Sanctum auth state & guard helpers
        ├── layouts/                  # Persistent wrappers (Zero page logic)
        │   ├── RootLayout.tsx        # Sets lang & dir (rtl/ltr), QueryClient, Toasts
        │   ├── PublicLayout.tsx      # Public header (AR/EN/TR switcher) + footer
        │   ├── AuthLayout.tsx        # Minimal centered card wrapper for login
        │   └── AppLayout.tsx         # Protected admin sidebar + topbar + <Outlet/>
        ├── components/
        │   ├── ui/                   # Atomic primitives (Button, Input, Card, Badge, Modal)
        │   └── shared/               # Navbar, Footer, LanguageSwitcher, ProjectCard
        ├── pages/                    # Thin route views (No navbars/footers inside)
        │   ├── public/
        │   │   ├── HomePage.tsx
        │   │   ├── ServicesPage.tsx
        │   │   ├── ProjectsPage.tsx
        │   │   ├── ProjectDetailPage.tsx
        │   │   ├── AboutPage.tsx
        │   │   └── ContactPage.tsx
        │   ├── auth/
        │   │   └── LoginPage.tsx
        │   ├── dashboard/
        │   │   ├── OverviewPage.tsx
        │   │   ├── ProjectsManagerPage.tsx
        │   │   └── InquiriesPage.tsx
        │   └── dev/
        │       └── ThemePage.tsx     # Live UI & RTL/LTR kitchen sink
        └── __tests__/                # Vitest + React Testing Library tests
```

## 3. Layout Nesting & Route Hierarchy

1. **`RootLayout`**: Wraps all routes. Synchronizes `document.documentElement.lang` and `dir` (`ar` -> `rtl`, `en`/`tr` -> `ltr`), provides React Query, AuthContext, and Toast notifications.
2. **`PublicLayout`** (inside `RootLayout`): Renders persistent localized top navigation bar, `AR | EN | TR` switcher, `<Outlet/>`, and footer.
* `/` -> `pages/public/HomePage.tsx`
* `/services` -> `pages/public/ServicesPage.tsx`
* `/projects` -> `pages/public/ProjectsPage.tsx`
* `/projects/:slug` -> `pages/public/ProjectDetailPage.tsx`
* `/about` -> `pages/public/AboutPage.tsx`
* `/contact` -> `pages/public/ContactPage.tsx`


3. **`AuthLayout`** (inside `RootLayout`): Minimal centered card layout with language switcher.
* `/login` -> `pages/auth/LoginPage.tsx`


4. **`AppLayout`** (inside `RootLayout`, Protected Route): Renders admin sidebar, topbar, `<Outlet/>`.
* `/app/dashboard` -> `pages/dashboard/OverviewPage.tsx`
* `/app/projects` -> `pages/dashboard/ProjectsManagerPage.tsx`
* `/app/inquiries` -> `pages/dashboard/InquiriesPage.tsx`


5. **Development Route** (inside `RootLayout`, disabled in production):
* `/dev/theme` -> `pages/dev/ThemePage.tsx`