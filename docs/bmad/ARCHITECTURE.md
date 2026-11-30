# 🏗️ Architecture Document
## Personal Site 25 - System Design & Technical Structure

**Version:** 2.0  
**Status:** Active Development  
**Last Updated:** 2026-11-30  
**Owner:** Dylan Tettarasar

---

## 1. Architecture Overview

### 1.1 High-Level Diagram

```
┌───────────────────────────────────────────────────────────────┐
│                         Internet Users                        │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │         CADDY 2.8.4         │
                    │  (Reverse Proxy + SSL/TLS)  │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │     NUXT 4 SERVER (Nitro)   │
                    │    (Full-Stack SSR App)     │
        ┌───────────┼─────────────────────────────┼───────────┐
        │           │                             │           │
    ┌───▼────┐ ┌────▼─────┐                 ┌─────▼───┐  ┌────▼──┐
    │ Pages  │ │ API      │                 │ Stores  │  │  SSR  │
    │ (Vue)  │ │ /server  │                 │ (Pinia) │  │ Engine│
    └───┬────┘ └────┬─────┘                 └─────────┘  └───────┘
        │           │
        │     ┌─────┴──────────────────────────┐
        │     │                                │
        │  ┌──▼──────────────────┐   ┌─────────▼──────────┐
        │  │  site-content.ts    │   │  MONGODB DRIVER    │
        │  │ (Editorial Content) │   │   (Mongoose ODM)   │
        │  └─────────────────────┘   └─────────┬──────────┘
        │                                      │
        │                            ┌─────────▼──────────┐
        │                            │   MONGODB 8.0.4    │
        │                            │ (TestMessage / DB) │
        │                            └────────────────────┘
        │
        └─ Isolated route: /resume-print-version (layout: false, A4 CSS Paged Media)
```

### 1.2 Architecture Pattern
- **Pattern:** Full-Stack Monolith (Nuxt 4 frontend + Nitro server API in a unified `nuxt-app/` codebase)
- **Rendering:** Server-Side Rendering (SSR) + Client-Side Hydration
- **Data Fetching:** Universal fetch (`useAsyncData` + `$fetch` with `?locale=fr|en`)
- **State Management:** Pinia stores with in-memory per-locale caching (`dataByLocale`) and print projection getters
- **Content Source:** Typed centralized module (`server/database/site-content.ts`) for editorial content + Mongoose/MongoDB wired for dynamic models (`TestMessage` active, `ContactMessage` planned)

---

## 2. Technology Stack

### Frontend Layer
| Technology | Version | Rationale |
|------------|---------|-----------|
| **Nuxt** | `^4.1.3` | Full-stack framework, SSR out-of-the-box, Nitro server routes, TypeScript support |
| **Vue** | `^3.5.22` | Reactive component framework, Composition API |
| **Tailwind CSS** | `@nuxtjs/tailwindcss ^6.14.0` | Utility-first styling, small production CSS bundle |
| **Pinia** | `^3.0.4` (`@pinia/nuxt ^0.11.3`) | Lightweight state management, SSR hydration, TypeScript support |
| **@nuxtjs/i18n** | `^10.0.6` | Browser locale detection, cookie persistence, SSR-safe FR/EN switching (`no_prefix`) |
| **Nuxt Icon** | `@nuxt/icon ^2.1.0` | Icon library integration (`css` mode configured in `app.config.ts`) |

### Backend & Data Layer
| Technology | Version | Rationale |
|------------|---------|-----------|
| **Node.js** | `20` (Docker image) | JavaScript runtime (`node:20` builder, `node:20-slim` prod runner) |
| **Nuxt Server API (Nitro)** | Built into Nuxt 4 | Co-located REST endpoints (`server/api/*.get.ts`) |
| **TypeScript** | Strict / Nuxt TS | Shared type contracts between content layer, API, and stores |
| **site-content.ts** | Internal module | Centralized, Git-versioned bilingual content provider (see [MODEL.md](MODEL.md)) |
| **MongoDB** | `8.0.4` | NoSQL database running in Docker (`mongo:8.0.4`) |
| **Mongoose** | `^8.19.3` | Schema modeling and connection management (`initDB` plugin on server startup) |

### Infrastructure
| Technology | Version | Rationale |
|------------|---------|-----------|
| **Docker** | Multi-stage `Dockerfile` | Consistent build and lightweight production image (`.output`) |
| **Docker Compose** | `docker-compose.yml` + `.dev.yml` | Base production stack + dev override (hot reload + `mongo-express`) |
| **Makefile** | Root `Makefile` | Standardized commands for dev, prod, tests, and Docker cleanup |
| **Caddy** | `2.8.4` | Reverse proxy with automatic HTTPS/TLS and HTTP → HTTPS redirection |

### Testing & Quality
| Technology | Version | Purpose |
|------------|---------|---------|
| **Vitest** | `^3.2.4` | Multi-project test runner (`backend`, `integration`, `frontend`) |
| **@nuxt/test-utils** | `^3.20.1` | Nuxt test environment & `mountSuspended` component testing |
| **@vue/test-utils** | `^2.4.6` | Vue component & store testing |
| **jsdom / happy-dom** | `^27.0.1` / `^20.0.10` | DOM simulation for frontend unit tests |
| **@vitest/coverage-v8** | `^3.2.4` | Code coverage reporting (`make test-coverage`) |

---

## 3. System Architecture

### 3.1 Layered Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  PRESENTATION LAYER                     │
│  - Pages: /, /resume, /resume-print-version, /portfolio │
│    (/contact ignored in nuxt.config.ts while WIP)       │
│  - Components: layout, sections, resume, print-version, │
│    portfolio, text, other                               │
│  - Static UI labels: constants/ui-labels.ts             │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                STATE MANAGEMENT LAYER                   │
│                    (Pinia Stores)                       │
│  Composition API: configStore, heroStore,               │
│    experienceStore, skillsStore, educationsStore,       │
│    projectsStore                                        │
│  Options API (legacy, migration tracked in BACKLOG):    │
│    introStore, resumeIntroStore,                        │
│    resumePrintProfileStore, languageContentStore        │
│  - In-memory caching via dataByLocale[locale]           │
│  - Print projections (getPrintExperiences, etc.)        │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                     API LAYER                           │
│               (Nitro Server Routes)                     │
│  - GET /api/config                                      │
│  - GET /api/hero?locale=fr|en                           │
│  - GET /api/intro-text?locale=fr|en                     │
│  - GET /api/resume-intro-text?locale=fr|en              │
│  - GET /api/resume-print-profile?locale=fr|en           │
│  - GET /api/lang-content?locale=fr|en                   │
│  - GET /api/experience?locale=fr|en                     │
│  - GET /api/skills?locale=fr|en                         │
│  - GET /api/educations?locale=fr|en                     │
│  - GET /api/projects?locale=fr|en                       │
│  - Planned: POST /api/contact                           │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│                DATA & PERSISTENCE LAYER                 │
│  1. server/database/site-content.ts                     │
│     - Single source of truth for editorial & CV data    │
│     - Locale resolution (fr/en with 'en' fallback)      │
│  2. server/database/database.ts + plugins/database.ts   │
│     - Mongoose connection (30s serverSelectionTimeout)  │
│     - Active model: TestMessage (for DB/integration     │
│       tests); planned: ContactMessage                   │
└─────────────────────────────────────────────────────────┘
```

### 3.2 API Architecture

#### Implemented Endpoints
| Endpoint | Method | Purpose | Auth | Current Caching |
|----------|--------|---------|------|-----------------|
| `/api/config` | `GET` | Global identity & contact config | None | Pinia state (`configStore.ownerName`) |
| `/api/hero?locale=fr\|en` | `GET` | Localized hero title, subtitle, links, avatar | None | Pinia `dataByLocale[locale]` |
| `/api/intro-text?locale=fr\|en` | `GET` | Localized home intro paragraphs | None | Pinia `dataByLocale[locale]` |
| `/api/resume-intro-text?locale=fr\|en` | `GET` | Localized digital resume intro paragraphs | None | Pinia `dataByLocale[locale]` |
| `/api/resume-print-profile?locale=fr\|en` | `GET` | Localized compact print CV summary | None | Pinia `dataByLocale[locale]` |
| `/api/lang-content?locale=fr\|en` | `GET` | Localized language proficiency items | None | Pinia `dataByLocale[locale]` |
| `/api/experience?locale=fr\|en` | `GET` | Localized work history + print flags | None | Pinia `dataByLocale[locale]` |
| `/api/skills?locale=fr\|en` | `GET` | Localized skill sections + print flags | None | Pinia `dataByLocale[locale]` |
| `/api/educations?locale=fr\|en` | `GET` | Localized degrees & certifications + print flags | None | Pinia `dataByLocale[locale]` |
| `/api/projects?locale=fr\|en` | `GET` | Localized portfolio projects | None | Pinia `dataByLocale[locale]` |

#### Planned Endpoints
| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/contact` | `POST` | Submit contact form (validation, rate limit, DB save, email) | Rate Limit |

#### Response Format (Current)
All implemented `GET` endpoints return the resolved localized JSON array or object directly (no `{ status, data, timestamp }` wrapper). See [MODEL.md](MODEL.md#7-actual-api-response-examples) for payload examples.

### 3.3 Data Flow

#### Server-Side Rendering (SSR) Flow
```
1. User requests a route (e.g., /resume or /resume-print-version)
2. Nitro SSR server handles request
3. @nuxtjs/i18n resolves active locale (cookie i18n_redirected / Accept-Language / manual switch)
4. Component calls useAsyncData(..., () => store.fetchData(locale.value), { watch: [locale] })
5. Store checks dataByLocale[locale]; if missing, calls Nitro API route with ?locale=fr|en
6. API handler delegates to site-content.ts and returns localized payload
7. Store caches payload in dataByLocale[locale] and returns it explicitly
8. SSR renders localized HTML and serializes Pinia payload to the client
9. Client hydrates without duplicate API calls
```

#### Client-Side Locale Switch Flow
```
1. User clicks FR | EN in nav-bar.vue or resume-print-version.vue toolbar
2. setLocale('fr' | 'en') updates reactive i18n locale
3. useAsyncData watch: [locale] triggers store.fetchData(newLocale)
4. Store returns cached dataByLocale[newLocale] immediately if already loaded,
   or fetches /api/*?locale=<newLocale> once and caches it
5. Computed properties (including print projections & ui-labels.ts) re-render UI reactively
```

### 3.4 Localization Architecture (Implemented)

- **Locales:** `fr` (`fr-FR`), `en` (`en-US`), `defaultLocale: 'en'`
- **Routing Strategy:** `no_prefix` (same URL path, content switches dynamically by runtime locale)
- **Detection:** `detectBrowserLanguage` with `useCookie: true`, `cookieKey: 'i18n_redirected'`, `redirectOn: 'root'`
- **Localized Data Contracts:**
  - `site-content.ts` providers accept `locale` and fallback to `'en'` when needed.
  - API handlers read `getQuery(event).locale` and default to `'en'`.
  - Pinia stores cache payloads per locale in `dataByLocale[locale]`.
  - Static UI copy lives in `constants/ui-labels.ts` (`{ fr, en }` structures).

#### SSR Reliability Contract
- `useAsyncData` callbacks must explicitly return the store fetch result (`return await store.fetchData(...)`).
- Store fetch methods return `data` on success or `null` on failure.
- Avoid `result ?? true` fallbacks that hide SSR fetch errors and cause hydration mismatches / duplicated client fetches.

### 3.5 Printable CV Architecture (`/resume-print-version`)

- **Layout Isolation:** `pages/resume-print-version.vue` sets `definePageMeta({ layout: false })` so the global `nav-bar.vue` and `footer.vue` are excluded.
- **Screen vs Print Controls:** Includes a `.no-print` toolbar (FR/EN switch + `Print / Save PDF` triggering `window.print()`).
- **CSS Paged Media:** Uses `@page { size: A4; margin: 8mm; }`, `@media print` grid/flex locks (preserving the 2-column A4 layout regardless of mobile breakpoints), `break-inside: avoid` / `page-break-inside: avoid`, and `print-color-adjust: exact` for dark skill pills and accents.
- **Store-Level Print Projections:** Filtering and shaping (`displayOnPrint`, `jobMissionsShort`, unified Education block, logo removal) happen in store getters (`getPrintExperiences`, `getPrintSkills`, `getPrintEducations`, `getPrintLanguages`, `getPrintProfileText`) rather than in component templates.

---

## 4. Component Architecture

### 4.1 Directory Structure

```
nuxt-app/
├── app.vue                                # Root shell (<NuxtLayout>, <NuxtPage>, <NuxtRouteAnnouncer>)
├── app.config.ts                          # Nuxt Icon CSS layer config
├── nuxt.config.ts                         # Modules, runtimeConfig, i18n, ignore: ['pages/contact.vue']
├── tailwind.config.js                     # Tailwind configuration
├── tsconfig.json                          # TypeScript config
├── vitest.config.ts                       # Vitest 3-project config (backend, integration, frontend)
├── Dockerfile                             # Multi-stage Node 20 build -> node:20-slim prod image
├── assets/css/main.css                    # Global styles
├── constants/
│   └── ui-labels.ts                       # Centralized FR/EN static UI dictionaries
├── layouts/
│   └── default.vue                        # Default layout (nav-bar + main slot + footer)
├── pages/
│   ├── index.vue                          # Home (/)
│   ├── resume.vue                         # Digital CV (/resume) + CTA to print version
│   ├── resume-print-version.vue           # Isolated A4 print CV (/resume-print-version)
│   ├── portfolio.vue                      # Portfolio showcase (/portfolio)
│   └── contact.vue                        # Contact WIP (ignored in nuxt.config.ts)
├── components/
│   ├── button-link.vue                    # Reusable CTA link button
│   ├── layout/
│   │   ├── nav-bar.vue                    # Sticky navbar + mobile drawer + FR/EN switcher
│   │   └── footer.vue                     # Copyright, Nuxt badge, icon credits
│   ├── sections/
│   │   ├── hero-big.vue                   # Full-screen home hero (consumes heroStore)
│   │   ├── hero-small.vue                 # Sub-page header banner
│   │   └── home-intro.vue                 # Home intro + CTAs (consumes introStore)
│   ├── portfolio/
│   │   ├── project-section.vue            # Portfolio list (consumes projectsStore)
│   │   └── ProjectCard.vue                # Single project card (stack icons, desc, links)
│   ├── resume/
│   │   ├── intro-section.vue              # Digital resume intro (consumes resumeIntroStore)
│   │   ├── xp-section.vue                 # Experience list (consumes experienceStore)
│   │   ├── xp-content.vue                 # Single experience entry
│   │   ├── edu-section.vue                # Education list (consumes educationsStore)
│   │   ├── edu-content.vue                # Single education/certification entry
│   │   ├── skill-section.vue              # Skills grid (consumes skillsStore)
│   │   ├── skill-content.vue              # Single skill badge
│   │   ├── LanguageContent.vue            # Language cards (consumes languageContentStore)
│   │   └── print-version/                 # Dedicated A4 print CV components
│   │       ├── header.vue                 # Identity + contact links (configStore + heroStore)
│   │       ├── profile-section.vue        # Short summary (resumePrintProfileStore)
│   │       ├── experience-section.vue     # Print experiences (experienceStore.getPrintExperiences)
│   │       ├── experience-content.vue     # Single print experience (prefers jobMissionsShort)
│   │       ├── education-section.vue      # Print education (educationsStore.getPrintEducations)
│   │       ├── education-content.vue      # Single print education row
│   │       ├── skills-section.vue         # Print skills pills (skillsStore.getPrintSkills)
│   │       ├── language-section.vue       # Print languages (languageContentStore.getPrintLanguages)
│   │       ├── section-title.vue          # Reusable print section heading + divider rule
│   │       └── icons/                     # Print-safe inline SVG icon components
│   ├── text/
│   │   ├── section-title.vue              # Section heading variants
│   │   ├── SectionTitleAlt.vue
│   │   └── section-title-lite-white.vue
│   └── other/
│       ├── teasing.vue                    # "Coming Soon" placeholder (used by contact.vue)
│       └── test-mongo-db.vue              # Legacy DB test component (commented out)
├── stores/
│   ├── configStore.ts                     # Composition API — GlobalConfig
│   ├── heroStore.ts                       # Composition API — HeroData
│   ├── experienceStore.ts                 # Composition API — ExperienceItem + getPrintExperiences
│   ├── skillsStore.ts                     # Composition API — SkillSection + getPrintSkills
│   ├── educationsStore.ts                 # Composition API — EducationItem + getPrintEducations
│   ├── projectsStore.ts                   # Composition API — ProjectItem
│   ├── introStore.ts                      # Options API — Home intro paragraphs
│   ├── resumeIntroStore.ts                # Options API — Resume intro paragraphs
│   ├── resumePrintProfileStore.ts         # Options API — Print profile text
│   └── languageContentStore.ts            # Options API — LanguageItem + getPrintLanguages
├── server/
│   ├── api/
│   │   ├── config.get.ts
│   │   ├── hero.get.ts
│   │   ├── intro-text.get.ts
│   │   ├── resume-intro-text.get.ts
│   │   ├── resume-print-profile.get.ts
│   │   ├── lang-content.get.ts
│   │   ├── experience.get.ts
│   │   ├── skills.get.ts
│   │   ├── educations.get.ts
│   │   └── projects.get.ts
│   ├── database/
│   │   ├── database.ts                    # Mongoose initDB/closeDB & production debug guard
│   │   ├── site-content.ts                # Centralized FR/EN editorial data providers
│   │   └── models/
│   │       └── test-message.ts            # TestMessage Mongoose schema
│   └── plugins/
│       └── database.ts                    # Nitro startup plugin initializing MongoDB
└── tests/
    ├── unit/backend/                      # database.connection.test.ts, test-message.test.ts
    ├── integration/backend/               # test-message.integration.test.ts
    ├── unit/frontend/                     # Store, component & page specs (10 files)
    └── utils/                             # db-handlers.ts, test-factory.ts
```

---

## 5. Data Models & Schema

All TypeScript interfaces, `site-content.ts` contracts, print projections, active Mongoose models (`TestMessage`), and optional future MongoDB schemas are documented in **[MODEL.md](MODEL.md)**.

Summary:
- **Editorial entities** (`GlobalConfig`, `HeroData`, `IntroText`, `ResumeIntroText`, `ResumePrintProfile`, `Language`, `Experience`, `Skill`, `Education`, `Project`) are defined as typed functions in `server/database/site-content.ts` and mirrored by store interfaces in `stores/`.
- **Database entities**: `TestMessage` (`server/database/models/test-message.ts`) is active for DB connectivity tests; `ContactMessage` is planned for when `/contact` is enabled.

---

## 6. Security & Quality Architecture

### 6.1 Implemented Safeguards (see [audit-performance-securite.md](../audit-performance-securite.md))
- **No Sensitive Credential Logging:** Removed `console.log` statements exposing MongoDB user, password, or full URI in `server/plugins/database.ts` and `server/database/database.ts`.
- **Production Mongoose Debug Disabled:** `mongoose.set('debug', true)` only runs when `NODE_ENV !== 'production'`.
- **Test Endpoint Removed:** Removed `GET /api/test-mongo` to prevent DB pollution/abuse; DB verification runs exclusively through Vitest suites.
- **HTTPS/TLS & Network Isolation:** Caddy enforces HTTPS/SSL in production; MongoDB is not exposed on host ports in `docker-compose.yml` (internal Docker network only); secrets live in `.env` (gitignored).
- **Docker Build Hygiene:** `nuxt-app/.dockerignore` excludes `.env`, `node_modules`, and non-build artifacts.

### 6.2 Open / Planned Security Measures
- **XSS Hardening for `v-html`:** Currently safe because HTML strings in `site-content.ts` (`introText`, `jobMissions`, `desc`) are author-controlled; sanitization (e.g., DOMPurify) must be added before accepting DB-editable or user-submitted HTML.
- **Contact Form (`POST /api/contact`):** Will require server-side input validation, sanitization, and per-IP rate limiting upon implementation.
- **Authentication (Future):** Not needed while the site is a public portfolio without an admin back-office.

---

## 7. Performance & Testing Architecture

### 7.1 Current Performance Characteristics
- **SSR + Store Caching:** Initial page payload is server-rendered; `useAsyncData` + Pinia `dataByLocale[locale]` avoid redundant fetches on hydration and when switching back to a previously loaded locale.
- **Code Splitting & Build:** Nuxt/Vite bundles per-route chunks into `.output` during the multi-stage Docker production build.
- **Planned Optimizations (tracked in [BACKLOG.md](BACKLOG.md)):** Image optimization (`srcset`, WebP, lazy loading), explicit HTTP `Cache-Control` headers on Nitro routes, and mobile Lighthouse / Core Web Vitals tuning.

### 7.2 Automated Test Architecture (`vitest.config.ts`)
Vitest runs three isolated test projects inside the dev container via `Makefile`:
- `backend` (`tests/unit/backend/` — Node environment, mocked Mongoose)
- `integration` (`tests/integration/backend/` — Node environment, real MongoDB via `tests/utils/db-handlers.ts`)
- `frontend` (`tests/unit/frontend/` — Nuxt environment with `jsdom` and `@nuxt/test-utils` `mountSuspended`)

Commands: `make test-all`, `make test-frontend`, `make test-backend`, `make test-integration`, `make test-watch`, `make test-coverage` (requires `make dev`).

---

## 8. Deployment Architecture

### 8.1 Container Topology (`docker-compose.yml` & `docker-compose.dev.yml`)

```
Production (docker-compose.yml):
  Internet ─► Caddy (:80/:443, personal-caddy) ─► nuxt-app (:3000, node .output/server/index.mjs)
                                                        │
                                                        ▼
                                                   mongodb (mongo:8.0.4, ./data/personal-db)

Development Override (docker-compose.dev.yml):
  - nuxt-app mounts ./nuxt-app:/usr/src/app and runs `npm run dev` (Hot Reload)
  - adds mongo-express on :8081 (Basic Auth from .env)
```

### 8.2 Operational Workflows (`Makefile`)
- **Local dev:** `make dev` / `make dev-down`
- **Production deploy:** `make prod-nuxt` (fast rebuild of Nuxt app only), `make prod-all` (full stack), `make down`
- **Maintenance:** `make df`, `make clean`, `make clean-cache`, `make clean-all`

### 8.3 Future Deployment Enhancements (Planned)
- CI/CD pipeline (GitHub Actions to run `vitest` and automate builds/deploys)
- Error tracking & privacy-friendly analytics (e.g., Sentry, Plausible)

---

## 9. Architecture Decision Log (ADL)

### Decision 1: Full-Stack Monolith (Nuxt 4 + Nitro)
**Chosen:** Unified Nuxt 4 codebase (`nuxt-app/`)  
**Rationale:** Eliminates separate backend repo/CORS complexity for a personal portfolio while preserving clean API boundaries.

### Decision 2: SSR with `no_prefix` i18n
**Chosen:** SSR + `@nuxtjs/i18n` (`strategy: 'no_prefix'`, `dataByLocale` store cache)  
**Rationale:** Fast first load, SEO-ready rendering, and instant FR/EN switching without duplicating URL routes (prefixed routes / `hreflang` remain an optional future SEO enhancement).

### Decision 3: Centralized `site-content.ts` Ahead of Full MongoDB CMS
**Chosen:** Typed `site-content.ts` behind `/api/*` routes and Pinia stores; Mongoose/MongoDB kept ready for dynamic models  
**Rationale:** Pragmatic maintenance for a solo personal site (no back-office overhead), while keeping API/store contracts ready for a future DB migration.

### Decision 4: Pinia Store Pattern (Transitioning to Composition API)
**Chosen:** Pinia setup stores (`defineStore('name', () => { ... })`)  
**Rationale:** Better TypeScript inference, cleaner unit testability, and consistent handling of `dataByLocale` and print projection getters. Four legacy stores (`introStore`, `resumeIntroStore`, `resumePrintProfileStore`, `languageContentStore`) remain on Options API and are tracked for refactoring in [BACKLOG.md](BACKLOG.md).

### Decision 5: CSS Paged Media for A4 Print CV
**Chosen:** Native browser print (`@page`, `@media print`, `window.print()`) on an isolated Nuxt route (`layout: false`) instead of server-side PDF generation (Puppeteer/Playwright)  
**Rationale:** Zero extra runtime dependencies or heavy Chromium containers; controlled single-page A4 density via store-level print projections (`displayOnPrint`, `jobMissionsShort`).

### Decision 6: Multi-Project Vitest Setup
**Chosen:** 3 Vitest projects (`backend`, `integration`, `frontend`) executed via `Makefile`  
**Rationale:** Separates fast mocked unit tests (Node & Nuxt `jsdom`) from real-DB MongoDB integration tests.

---

## 10. Change Log

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-02-28 | Initial architecture documentation | Dylan Tettarasar |
| 1.1 | 2026-06-27 | Added implemented i18n architecture, localized SSR/data-flow, and updated API contracts | Dylan Tettarasar |
| 2.0 | 2026-11-30 | Full alignment with Nuxt 4 codebase and MODEL.md v2.0: updated directory tree, all 10 API routes & Pinia stores, Print CV (`/resume-print-version`) architecture, actual JSON response contract, Vitest 3-project setup, implemented security audit items, Docker/Makefile topology, and ADL | Dylan Tettarasar |

---

## 11. Related Documents
- [PRD.md](PRD.md) - Product requirements
- [MODEL.md](MODEL.md) - Data models & domain contracts
- [BACKLOG.md](BACKLOG.md) - Development tasks
- [audit-performance-securite.md](../audit-performance-securite.md) - Security & quality tracking
- [Main README](../../README.md) - Setup guide
