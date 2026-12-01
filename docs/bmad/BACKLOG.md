# 🛠️ Development Backlog & Roadmap
## Personal Site 25 - Implementation Plan

**Version:** 1.17  
**Status:** Active Development  
**Last Updated:** 2026-11-30  
**Owner:** Dylan Tettarasar

---

## 1. Backlog Overview

### Purpose
The backlog is a prioritized list of work items organized by:
- **Epics:** Large features or initiatives
- **User Stories:** Customer-facing features
- **Tasks:** Technical implementation work
- **Bugs:** Issues found in production/development

### Status Definitions
- 🔴 **Not Started:** Item not yet begun
- 🟡 **In Progress:** Currently being worked on
- 🟣 **Ready for Production:** Completed and tested on dev/test branch, ready for deployment
- 🟢 **Done:** Validated as functional in production
- 🔵 **Blocked:** Waiting on dependency or external factor

**Workflow Rule:** Move an item to **Done** only after production validation. Use **Ready for Production** as the pre-deployment checkpoint.

---

## 2. Current Sprint (Sprint 25.1)
**Duration:** Feb 28 - Mar 14, 2026  
**Goal:** Stabilize core features and prepare for contact form launch

### 2.1 Active Sprint Items

#### US-01 — Implement Contact Form (🔴 Not Started)
**Priority:** Low  
**Points:** 13  
**Sprint Goal:** Allow visitors to send messages

**Current Codebase State:** Only a placeholder `pages/contact.vue` exists (`<sections-hero-small>` + `<other-teasing>` "Coming Soon"), and it is currently ignored in `nuxt.config.ts` with the `/contact` link commented out in `nav-bar.vue`. No `POST /api/contact` route or `ContactMessage` Mongoose model exists yet.

**Tasks:**
- [ ] 🔴 Backend: Create POST /api/contact endpoint (3pts)
  - Input validation and sanitization
  - Rate limiting implementation
  - Email notification to admin
  - Response storage to MongoDB (`ContactMessage` model)
  - Error handling and logging

- [ ] 🔴 Frontend: Build contact form component (5pts)
  - Replace `<other-teasing>` placeholder in `pages/contact.vue` and re-enable route/navbar link
  - Form fields: name, email, subject, message
  - Client-side validation
  - Loading state and error messaging
  - Success confirmation
  - Responsive layout

- [ ] 🔴 Testing: Unit & integration tests (3pts)
  - Backend route tests
  - Component rendering tests
  - Form submission tests
  - Validation tests

- [ ] 🔴 Documentation: API docs for contact endpoint (2pts)

**Acceptance Criteria:**
- [ ] Form validates all inputs on client and server
- [ ] Messages persisted to MongoDB
- [ ] Rate limiting prevents spam (5/hour per IP)
- [ ] Admin receives email notification
- [ ] User receives confirmation email
- [ ] 100% test coverage for validation logic
- [ ] Page loads in < 2s on 4G

**Dependencies:**
- EmailService integration (planned)

---

#### US-02 — Database Connection Optimization (🔴 Not Started)
**Priority:** Low  
**Points:** 8  
**Sprint Goal:** Reduce database query time and connection overhead

**Context / Current State:** In `server/database/database.ts`, Mongoose currently initializes with an `isConnected` singleton guard, `serverSelectionTimeoutMS: 30000`, `NODE_ENV !== 'production'` debug guard, and `SIGINT`/`SIGTERM` shutdown hooks. Explicit `maxPoolSize`, connection monitoring, indexes, and HTTP caching headers are not yet implemented. Because editorial entities still live in `site-content.ts` (only `TestMessage` exists in MongoDB; `Experience`, `Project`, and `ContactMessage` collections are planned/optional), DB index and query tasks remain deferred until Phase 2 / US-01.

**Tasks:**
- [ ] 🔴 Add database indexes on commonly queried fields (2pts) *(blocked by Phase 2 MongoDB migration & US-01)*
  - Index on `Experience.companyName`
  - Index on `Project.category`
  - Compound index on `ContactMessage.status + createdAt`

- [ ] 🔴 Configure Mongoose connection pooling (2pts)
  - Set `maxPoolSize = 10` in `server/database/database.ts` (`mongoose.connect` currently only sets `serverSelectionTimeoutMS: 30000`)
  - Enable connection event monitoring (`connected`, `disconnected`, `error`)

- [ ] 🔴 Query optimization audit (2pts) *(depends on MongoDB collections from Phase 2)*
  - Review all API queries
  - Remove N+1 queries
  - Select only needed fields

- [ ] 🔴 Caching layer implementation (2pts)
  - HTTP `Cache-Control` headers on Nitro API endpoints (applicable immediately)
  - Add Redis for session caching (future)

**Acceptance Criteria:**
- [ ] Database queries complete in < 100ms
- [ ] No N+1 query patterns
- [ ] Connection pool maintained at 5-10 active connections
- [ ] Test coverage for all query optimizations

---

#### US-03 — Data Migration: Skills, Education & Projects (🟢 Done)
**Priority:** High  
**Points:** 11  
**Sprint Goal:** Migrate hardcoded skills, education and projects data to centralized site-content.ts
**Completed:** 2026-03-01

**Context:** Skills, education and projects were hardcoded in component state. All have been moved to site-content.ts (Phase 1 of data consolidation). Future phases will migrate to MongoDB + admin dashboard.

**Completed Tasks:**
- [x] 🟢 Migrate skills from skill-section.vue to site-content.ts (3pts)
  - Created getSkills() function in site-content.ts
  - Created GET /api/skills endpoint
  - Created skillsStore (Composition API)
  - Updated skill-section.vue to consume from store
  - Added AI tools (GitHub Copilot, Claude Code) and Vitest to skills

- [x] 🟢 Migrate education from edu-section.vue to site-content.ts (3pts)
  - Created getEducations() function in site-content.ts
  - Created GET /api/educations endpoint
  - Created educationsStore (Composition API)
  - Updated edu-section.vue to consume from store

- [x] 🟢 Migrate projects from project-section.vue to site-content.ts (3pts)
  - Created getProjects() function in site-content.ts
  - Created GET /api/projects endpoint
  - Created projectsStore (Composition API)
  - Updated project-section.vue to consume from store

- [x] 🟢 Testing & validation (2pts)
  - All skills, certifications and projects display correctly
  - All API endpoints return properly formatted responses
  - No console errors or warnings
  - Responsive rendering unaffected

**Notes:**
- This completes **Phase 1 (Consolidation)** for business data (see MODEL.md)
- All 6 core business/config data stores (`configStore`, `heroStore`, `experienceStore`, `skillsStore`, `educationsStore`, `projectsStore`) use the Composition API pattern; 4 intro/language stores (`introStore`, `resumeIntroStore`, `resumePrintProfileStore`, `languageContentStore`) remain on Options API and are tracked in `US-25`
- Phase 2 (MongoDB) will come later
- Admin dashboard comes after Phase 2

---

#### US-04 — Bilingual Content Delivery with i18n (🟢 Done)
**Priority:** High  
**Points:** 20  
**Sprint Goal:** Deliver FR/EN content end-to-end across UI labels, API payloads, and store-driven SSR rendering
**Completed:** 2026-06-27

**Context:** The site now supports French and English content from a single codebase using Nuxt i18n + locale-aware data retrieval. This includes localization of static labels, API-driven content, and locale caching in Pinia stores.

**Completed Tasks:**
- [x] 🟢 Integrated Nuxt i18n module in app configuration (locales: fr/en, `no_prefix` strategy, browser language detection)
- [x] 🟢 Added language switcher in navigation (desktop + mobile)
- [x] 🟢 Centralized translated UI labels in `constants/ui-labels.ts`
- [x] 🟢 Updated `site-content.ts` to serve localized content (`getHeroData`, `getIntroText`, `getResumeIntroText`, `getLanguageContent`, `getExperiences`, `getSkills`, `getEducations`, `getProjects`)
- [x] 🟢 Updated API routes to accept `locale` query parameter and pass locale to content provider layer
- [x] 🟢 Updated Pinia stores to cache by locale (`dataByLocale`) and fetch per selected language
- [x] 🟢 Updated key page/section components to re-fetch on locale change with `useAsyncData(..., { watch: [locale] })`
- [x] 🟢 SSR consistency pass: removed `result ?? true` fallback pattern and normalized store fetch contracts (`data | null`) to avoid hidden SSR failures

**Acceptance Criteria:**
- [x] Visitors see FR or EN content based on browser detection and manual language switch
- [x] Locale switch updates labels and server-provided content consistently
- [x] API responses vary by locale for content endpoints
- [x] Stores preserve per-locale cache and avoid redundant fetches
- [x] SSR path uses explicit async returns and no duplicated client fetch warning

**Notes:**
- Current routing strategy is `no_prefix` (single URL per page)
- International SEO enhancements (prefixed URLs, hreflang) are tracked separately as a future optimization

---


#### US-05 — Content Repositioning: Product Owner Profile (🟡 In Progress)
**Priority:** Low *(core repositioning complete; optional project-description enrichment remaining)*  
**Points:** 8  
**Sprint Goal:** Reposition profile narrative towards "Product Owner / Chef de Projet (Web, CRM & Plateformes Digitales)" target role

**Context:** Based on career analysis, target role is Product Owner / Technical Product Owner / Chef de Projet Digital. Core narrative, experiences, and skills have been reframed in `site-content.ts` to highlight:
- Product strategy & backlog management experience (7 years)
- Technical depth (Docker, APIs, DevOps, full-stack)
- Project management & cross-functional communication
- Business-to-technical translation skills

**Tasks:**
- [x] 🟢 Update intro bio paragraph & hero positioning (2pts) — *Done 2026-03-01 (refined later in i18n/print)*
  - Updated `getHeroData` in `site-content.ts` (`hero-big.vue` consumes `heroStore`): `"Product Owner / Chef de Projet · Web, CRM & Plateformes Digitales"` (EN: `"Product Owner / Project Manager · Web, CRM & Digital Platforms"`)
  - Updated `getIntroText(locale)` in `site-content.ts` with PO/Chef de Projet positioning
  - Updated `getResumeIntroText(locale)` and `getResumePrintProfileText(locale)` with strategic narrative

- [x] 🟢 Refactor experience descriptions (3pts) — *Verified in `site-content.ts`*
  - Reframed DII/POLITICO role title to `"Product Owner Web & CRM"` (EN: `"Web & CRM Product Owner"`)
  - Highlighted WordPress Multisite governance, Figma, Salesforce 3-month migration, Jira User Stories, UAT, and collaboration across GitHub PRs / LWC
  - Added concrete client references (Uber, KPMG, Le Figaro, L'Agefi, Politico) and metrics (`> 1,000 unique visits/day`)
  - Framed `Projets personnels (2025-2026)` with product scoping, PRD, Figma, and architecture/DevOps outcomes

- [x] 🟢 Update skills section ordering (1pt) — *Verified in `site-content.ts`*
  - Moved `"Gestion de Projet"` / `"Project Management"` to tier #1 (`Jira`, `Confluence`, `Agile / Kanban & Scrum`, `Spécifications fonctionnelles`, `Gestion des parties prenantes`)
  - Placed `"CRM & Plateformes Business"` in tier #2 (`Salesforce`, `WordPress`, `Google Analytics`)
  - Kept `"Backend & Bases de données"` label intact alongside `"Web & Digital"` and `"Outils & Workflow"`

- [ ] 🔴 Enhance project descriptions — combine technical depth & PO angle (2pts) *(Non-urgent / Optional)*
  - Preserve existing technical architecture depth in `getProjects(locale)` (useful credibility signal for recruiters)
  - Enrich descriptions alongside technical bullets to also highlight product decisions, problem framing, and business impact / ROI (plenty of room on `/portfolio` without replacing technical details)

**Acceptance Criteria:**
- [x] Intro & hero clearly position as Product Owner / Chef de Projet
- [x] Experience descriptions emphasize PO/strategy alongside technical execution
- [ ] Project section combines existing technical depth with product thinking & business impact *(non-urgent optional enrichment)*
- [x] All content naturally flows from digital/web execution → PO progression
- [x] Recruiter reading profile sees Product Owner / Technical PO profile fit

**Keywords to incorporate:**
- Technical Product Owner, Product Engineer, Technical Product Manager
- Product roadmap, backlog management, feature prioritization
- Cross-functional leadership, developer collaboration
- Technical architecture understanding, DevOps mindset
- Business strategy + technical execution

**Notes:**
- This repositioning appeals to roles like Davidson Technical PO job posting
- Salary target: 55k€-65k€ for Technical PO Senior role
- Protects against AI-driven obsolescence (POs less replaceable than coders)
- See competitive opportunity analysis in BACKLOG intro

---


#### US-06 — Mobile Optimization (🔴 Not Started)
**Priority:** Medium  
**Points:** 13  
**Sprint Goal:** Ensure perfect responsive experience on all devices

**Tasks:**
- [ ] 🔴 Responsive CSS audit (3pts)
  - Test on mobile (320px), tablet (768px), desktop (1920px)
  - Fix layout issues
  - Optimize touch targets (min 44x44px)

- [ ] 🔴 Image responsive implementation (3pts)
  - Add srcset for different screen sizes
  - Lazy load images
  - WebP with fallback

- [ ] 🔴 Mobile navigation improvements (3pts)
  - Audit & polish existing mobile drawer menu (already implemented in `nav-bar.vue` with `isMenuOpen` / slide transition)
  - Touch-friendly scrolling
  - Fix font sizing for mobile

- [ ] 🔴 Performance testing (4pts)
  - Lighthouse score on mobile
  - Core Web Vitals optimization
  - Test on slow 4G connection

**Acceptance Criteria:**
- [ ] Lighthouse score > 90 on mobile
- [ ] No layout shifts (CLS < 0.1)
- [ ] Navigation works perfectly on all sizes
- [ ] Touch targets all > 44x44px
- [ ] < 2s load time on 4G

**Blocked By:** None

---

#### US-07 — Migrate Identity & Profile Content to site-content.ts (🟢 Done)
**Priority:** Medium  
**Points:** 5  
**Sprint Goal:** Centralize remaining hardcoded identity content from components to server-side data

**Context:** Moved out of Sprint 25.2 (unrelated to Print CV; immutable ID `US-07` preserved). All hero, global config, and resume intro identity/profile content is now centralized in `site-content.ts` and served via Nitro API endpoints and Pinia stores.

**Completed Tasks:**
- [x] 🟢 Migrate `hero-big.vue` & global identity content to `site-content.ts` (3pts)
  - Implemented `getHeroData(locale)` in `site-content.ts` (`img`, `imgAlt`, `title`, `subtitle`, `specialty`, `links`) -> `GET /api/hero` -> `heroStore` (Composition API)
  - Implemented `getGlobalConfig()` in `site-content.ts` (`ownerName`, `phone`, `venue`, `website`, `availability`, `transport`) -> `GET /api/config` -> `configStore` (Composition API)
  - Updated `hero-big.vue`, `nav-bar.vue`, and `print-version/header.vue` to consume stores with zero hardcoded identity data

- [x] 🟢 Migrate `resume.vue` intro paragraph to `site-content.ts` (2pts)
  - Implemented `getResumeIntroText(locale)` in `site-content.ts` -> `GET /api/resume-intro-text` -> `resumeIntroStore`
  - Updated `components/resume/intro-section.vue` (used by `pages/resume.vue`) to consume `resumeIntroStore`

**Acceptance Criteria:**
- [x] Hero identity data (`title`, `subtitle`, `specialty`, `links`, `img`) no longer hardcoded in `hero-big.vue`
- [x] Global owner identity/contact data served from `configStore` (`/api/config`)
- [x] Resume intro paragraph fetched from server via `resumeIntroStore` (`/api/resume-intro-text`)
- [x] Consistent with existing `site-content.ts` -> API -> store -> component pattern (with FR/EN locale support)

**Notes:**
- Initially drafted with names `getProfileIdentity()` / `GET /api/profile`; implemented as `getHeroData(locale)` (`/api/hero`) + `getGlobalConfig()` (`/api/config`) and `getResumeIntroText(locale)` (`/api/resume-intro-text`).

---

### 2.2 Sprint 25.2 - Resume Print (A4)
**Duration:** TBD (proposed: 1 week)  
**Goal:** Add a printable CV experience directly in the Nuxt app, with an A4-ready layout for job applications and a simple user flow from Resume page to browser print/download.
**Status:** 🟡 In Progress

**Description (Draft):**
This sprint introduces a new print-focused CV version inside the personal website. The objective is to avoid external design tools for final CV export by generating a clean A4 document directly from site content. The feature should remain easy to maintain, reuse existing data sources, and provide a smooth candidate workflow: open print version -> print to PDF/download from browser. The visual direction should stay aligned with the site's existing brand language (color palette, iconography, visual hierarchy), while adapting choices to print constraints (readability, available fonts, ink-friendly contrast). The target format is a single-page A4 CV; content must be shaped to fit that constraint rather than spilling onto a second page.

The print layout should include a short profile summary placed above the experience section, inspired by the current resume intro but optimized for the CV print format. This summary uses a dedicated shorter print-only provider (`getResumePrintProfileText`).

**Technical Note:**
- **CSS Paged Media:** The implementation relies on CSS Paged Media rules (`@media print`, `@page`, `page-break-*`, `break-inside`) rather than an external PDF engine. The main product tradeoff is overflow management: unlike desktop publishing software, HTML/CSS print layouts will not automatically stop content from flowing past the page boundary. To keep the result controlled, the CV model supports print-specific content shaping (for example `getResumePrintProfileText`, `jobMissionsShort`, and section/item `displayOnPrint` flags).
- **Data Architecture:** The print feature follows the same proven flow used by existing sections: `site-content.ts` -> API route -> Pinia store -> page/component consumption. No print-specific hardcoded data is introduced directly in UI components.
- **Shared Header Stores vs Dedicated Print Stores:** Because header identity and contact details are shared across both the main site and the print CV, no dedicated `printHeaderStore` was created; `ResumePrintVersionHeader` directly consumes `configStore` (`/api/config` -> `getGlobalConfig()`) and `heroStore` (`/api/hero` -> `getHeroData(locale)`). By contrast, sections requiring print-specific filtering or summaries (`experience`, `education`, `skills`, `languages`, `profile`) expose dedicated Pinia print getters (`getPrint*`).
- **Vector Icons in PDF Export:** Using `@nuxt/icon` in the print view caused icons to render pixelated in browser-generated PDFs. Print section headers and header contact items therefore use dedicated inline SVG components (`components/resume/print-version/icons/*.vue`) to preserve crisp vector rendering in both print and PDF export.

**Print Header Scope & Implemented Mapping:**
- Header identity reuses existing shared data providers:
  - `getGlobalConfig()` (`configStore`) for `ownerName`, `phone`, `venue`, `website`, `availability`, and `transport`
  - `getHeroData(locale)` (`heroStore`) for `subtitle`, `specialty`, `links.email`, `links.linkedin`, and `links.github`
- Given current public CV strategy, these fields are treated as intentionally public for the print route.

**Initial Header Payload Draft (FR — later unified into `getGlobalConfig()` + `getHeroData('fr')`):**
```ts
{
  ownerName: "Dylan Tettarasar",
  title: "Chef de Projet Digital & Product Owner Technique",
  email: "dtettarasar@gmail.com",
  linkedin: "https://www.linkedin.com/in/dylan-tettarasar-a89a0865/",
  github: "https://github.com/dtettarasar",
  phone: "+33 X XX XX XX XX",
  residence: "Yvelines (IDF)",
  availability: "Disponible immediatement | Metros/RER : Paris & IDF",
  portfolio: {
    label: "Portfolio",
    url: "https://dylan-tettarasar.dev"
  }
}
```

#### US-08 — Create Print-Dedicated Route
**Status:** 🟣 Ready for Production  
**Priority:** High  
**Points:** 3

**User Story:**
As a candidate, I want a dedicated print CV route so that I can open a version specifically optimized for A4 output.

**Tasks:**
- [x] Create a new page route (draft: `/resume-print-version`)
- [x] Add page metadata/title for print context
- [x] Keep route isolated from main responsive CV layout
- [x] Ensure print route does not render global site layout chrome (navbar/footer hidden for print page context)

**Acceptance Criteria:**
- [x] Route is accessible directly by URL
- [x] Route renders without breaking existing resume page
- [x] Page title clearly indicates print CV view
- [x] Global site navbar/footer are not displayed on the print route UI

---

#### US-09 — Build A4 Print Layout System
**Status:** 🟣 Ready for Production  
**Priority:** High  
**Points:** 8

**User Story:**
As a recruiter/candidate, I want a clean A4 layout with proper print rules so that the CV is professional on paper/PDF.

**Tasks:**
- [x] Define print CSS (`@page`, margins, print-safe typography)
- [x] Build A4 container and section spacing rules
- [x] Add page-break controls for major sections
- [x] Remove non-print UI artifacts (navigation effects, animations, shadows if needed)
- [x] Align print visual style with existing site branding (colors, spacing rhythm, section headers)
- [x] Replace `@nuxt/icon` on print route with dedicated inline SVG icon components (`components/resume/print-version/icons/*.vue`) to avoid pixelated PDF icon output and preserve vector crispness *(usage rules / visual QA tracked in US-13)*
- [x] Add CSS Paged Media guardrails (`break-inside: avoid`, section overflow rules)
- [x] Prevent mobile responsive breakpoints from applying in print (keep intended two-column A4 grid)
- [x] Force print grid for header/body layout so PDF keeps left/right column structure
- [x] Enable print color preservation (`print-color-adjust`) for accents and skill pills

**Acceptance Criteria:**
- [x] Output fits A4 format without clipped content *(final cross-browser/PDF validation moved to User Story 6)*
- [x] Content remains readable in print and PDF *(final cross-browser/PDF validation moved to User Story 6)*
- [x] Major sections do not break awkwardly across pages *(final cross-browser/PDF validation moved to User Story 6)*
- [x] Final print page is visually consistent with site identity without reducing print legibility *(final cross-browser/PDF validation moved to User Story 6)*
- [x] Overflow strategy is explicitly controlled by data shaping rules, not left to browser defaults
- [x] PDF output preserves same structural layout as on-screen preview (header split + two-column body) *(final cross-browser/PDF validation moved to User Story 6)*
- [x] Skills pills retain intended visual style in generated PDF *(final cross-browser/PDF validation moved to User Story 6)*

---

#### US-10 — Reuse Existing Resume Data in Print Page
**Status:** 🟣 Ready for Production  
**Priority:** High  
**Points:** 5

**User Story:**
As a maintainer, I want the print CV to reuse existing content sources so that updates stay synchronized with the main site.

**Section-by-section delivery strategy (incremental):**

| Sub-Story | Scope | Delivery focus |
|-----------|-------|----------------|
| US3.1 | Header | End-to-end dataflow (`site-content.ts` -> API -> store getter -> component) + print layout alignment |
| US3.2 | Profile | Summary data projection + compact print typography |
| US3.3 | Experience | `displayOnPrint`, `jobMissionsShort`, and one-page density rules |
| US3.4 | Education | Unified Education rendering (degrees + certifications) |
| US3.5 | Skills | Category/item visibility + pills visual behavior in print |
| US3.6 | Languages | Name/level rendering, optional icon based on space budget |

Each sub-story should follow the same cycle:
- Data contract update
- API/store getter integration
- Component rendering
- Visual adjustment for A4 print
- Targeted tests (store + component)

**Tasks:**
- [x] Reuse current stores/APIs for intro, experience, skills, education, languages
- [x] Ensure locale compatibility (FR/EN behavior aligned with current i18n strategy)
- [x] Define print-safe subset/order of resume content
- [x] Confirm no dedicated Projects section in print CV; project depth is delegated to Portfolio/GitHub links in header
- [x] Confirm unified Education section (degrees + Harvard/freeCodeCamp certifications in the same block)
- [x] Introduce a print-specific content shape (example: `cvShort`, `displayOnPrint`, shorter bullet sets)
- [x] Define experience print payload with `companyName`, `companyVenue`, `jobTitle`, `period`, `jobMissionsShort`, and `displayOnPrint`; keep `companyLogoSrc` digital-only
- [x] Position recent projects & training block (`Projets personnels` — `"Formation & Montée en compétences"` / `"Training & Skill Development"`, Aug 2025 – Jan 2026) as a full experience entry *(initially drafted as `R&D Lab / Side Projects`)*
- [x] Add editorial calibration pass for `Projets personnels` wording so it reads as serious professional experience (Otis AI, Harvard CS50P, Nuxt/Docker/Caddy portfolio)
- [x] Define a short print profile summary above experience via dedicated `getResumePrintProfileText(locale)` -> `/api/resume-print-profile` -> `resumePrintProfileStore.getPrintProfileText(locale)`
- [x] Define print header payload by reusing shared providers `getGlobalConfig()` (`ownerName`, `phone`, `venue`, `website`, `availability`, `transport`) + `getHeroData(locale)` (`subtitle`, `specialty`, `links`)
- [x] Connect print header directly to `configStore` (`/api/config`) + `heroStore` (`/api/hero`) with zero component hardcoding *(no separate `printHeaderStore` needed since identity/contact data is shared with the rest of the site)*
- [x] Define education print payload with only `issuer` (school/institution), `title` (diploma/certification), and `year`
- [x] Define languages print payload with `name` and `level` (`PrintLanguageItem` drops `img` for compact text-only layout)
- [x] Define skills print payload with sectioned categories and skill items, reusing existing resume skill structure
- [x] Add `displayOnPrint` at both skill-category and individual skill-item level to allow one-page content selection
- [x] Add a print-focused projection/getter strategy in store layer to return only fields needed by CV print sections
- [x] Update store interfaces/types to include print-oriented fields where needed (`PrintExperienceItem`, `PrintEducationItem`, `PrintSkillSection`, `PrintLanguageItem`)
- [x] Add dedicated Pinia getters for CV print projections (`getPrintExperiences`, `getPrintEducations`, `getPrintSkills`, `getPrintLanguages`, `getPrintProfileText`); header consumes shared `configStore` + `heroStore` directly *(optional aggregated header getter / orchestrator tracked in US-13)*
- [x] Ensure print components consume getters directly, with no filtering/mapping logic in template markup
- [x] Define design direction for print skills: grouped subsections, pill-style skill items (`#1e293b` dark background, white text), kept text-only for compact density and to avoid `@nuxt/icon` PDF pixelation
- [x] Fallback to text-only rendering for languages (`name` + `level`) to preserve one-page density

**Acceptance Criteria:**
- [x] Print page displays the same up-to-date content as current data layer
- [x] No duplicate hardcoded data introduced for print version
- [x] Locale-specific content is respected
- [x] Print page has a controlled content density so A4 overflow remains predictable *(final cross-browser/PDF validation moved to US-13)*
- [x] Print CV excludes a dedicated Projects section while still providing project depth through portfolio links
- [x] Experience blocks on print use a shorter mission list (`jobMissionsShort`) and remain within the single-page budget
- [x] Company logos are excluded from the print version (`getPrintExperiences` strips `companyLogoSrc`) to preserve space for content
- [x] A short profile summary appears above the experience section and remains concise enough to fit the one-page layout
- [x] Header includes identity/contact fields required for applications (name, subtitle/specialty, email, LinkedIn, GitHub, phone, venue, availability, transport, website)
- [x] Header reuses shared `site-content.ts` -> `/api/config` & `/api/hero` -> `configStore` & `heroStore` -> component pipeline without a redundant print-specific header store
- [x] Education section uses only institution, diploma title, and graduation year
- [x] Education remains a unified section including degrees and certifications (no split Certifications block for print)
- [x] `Projets personnels` (`Formation & Montée en compétences`) is presented with calibrated wording and concrete missions to support role credibility
- [x] Languages section uses existing localized data with language name and proficiency level in text-only rows
- [x] Skills section uses grouped subsections with selective visibility at category and item level to preserve one-page readability
- [x] Skill pills remain visually aligned with site branding (`#1e293b` / white text, text-only pills) *(final visual QA moved to US-13)*
- [x] Print page consumes store-level projected models (no direct field filtering inside template markup)
- [x] Print filtering rules are implemented in API/store/model layer, not in page/component templates
- [x] Store interface contracts cover print-specific data needs without breaking existing non-print views

---

#### US-11 — Add Entry Point from Main Resume Page
**Status:** 🟣 Ready for Production  
**Priority:** Medium  
**Points:** 3

**User Story:**
As a user, I want a visible action on the resume page so that I can quickly open the print CV version.

**Tasks:**
- [x] Add CTA button/link on main resume page
- [x] Ensure accessibility label and clear microcopy
- [x] Open print page in expected context (same tab or new tab decision documented)

**Acceptance Criteria:**
- [x] CTA is visible and understandable on desktop/mobile
- [x] Navigation to print route works reliably
- [x] UX wording communicates print/download intent

---

#### US-12 — Trigger Browser Print/Download Flow
**Status:** 🟣 Ready for Production  
**Priority:** High  
**Points:** 5

**User Story:**
As a candidate, I want to trigger browser print from the print page so that I can save my CV as PDF for applications.

**Tasks:**
- [x] Add print action (button + `window.print()` flow)
- [x] Hide print controls in printed result
- [x] Validate behavior with browser native “Save as PDF” *(moved to User Story 6 post-deployment follow-up)*
- [x] Ensure print action works with current route branding (print view remains clean and application-ready)
- [x] Document browser setting requirement for final export (`Headers and footers` disabled) *(moved to User Story 6 post-deployment follow-up)*

**Acceptance Criteria:**
- [x] User can print/save as PDF in one clear flow *(native Save as PDF validation moved to User Story 6)*
- [x] Print controls are not visible in final printed output *(final print snapshot validation moved to User Story 6)*
- [x] No blocking UI issues during print action
- [x] Export guide notes that browser-generated header/footer metadata must be disabled in print dialog settings *(documentation follow-up moved to User Story 6)*

---

#### US-13 — Print QA & Cross-Browser Validation (Post-Deployment Follow-up)
**Status:** 🟡 In Progress  
**Priority:** Medium  
**Points:** 5

**User Story:**
As a product owner, I want validated print quality across major browsers so that the generated CV is reliable for real-world applications.

**Scope Note:**
This story centralizes non-blocking hardening/validation items moved from `US-09`, `US-10`, `US-12`, and `US-14`. These items are planned for a dedicated follow-up branch after production validation.

**Moved Here from Other Stories (non-blocking for current deployment):**
- [x] Replaced `@nuxt/icon` in print view with dedicated inline SVG components (`components/resume/print-version/icons/*.vue`) to prevent pixelated icons in PDF exports *(resolved during implementation; cross-browser PDF sharpness & contrast QA still pending below — from US-09)*
- [x] Print header API/store pipeline connected without component hardcoding *(from US-10 — implemented directly via shared `configStore` (`/api/config`) + `heroStore` (`/api/hero`); no separate `printHeaderStore` needed since header identity/contact data is shared with the main site)*
- [x] Dedicated Pinia getters implemented for print-filtered sections (`experienceStore.getPrintExperiences`, `educationsStore.getPrintEducations`, `skillsStore.getPrintSkills`, `languageContentStore.getPrintLanguages`, `resumePrintProfileStore.getPrintProfileText`) *(from US-10 — only an optional aggregated header/orchestrator getter remains unbuilt because header shares `configStore` + `heroStore`)*
- [ ] Validate behavior with browser native “Save as PDF” *(from US-12)*
- [ ] Document browser setting requirement for final export (`Headers and footers` disabled) *(from US-12)*
- [ ] Convert static CSS blocks in `pages/resume-print-version.vue` (and `components/resume/print-version/*.vue`) into Tailwind utility classes where relevant *(from US-14)*
- [ ] Keep only print-critical custom CSS (`@page`, print overrides, `break-inside`, print-color-adjust) in scoped style blocks *(from US-14)*
- [ ] Validate final output parity between on-screen rendering and PDF print rendering after refactor *(from US-14)*
- [ ] Tailwind-first styling is applied for general layout/spacing/typography *(from US-14 acceptance criteria)*
- [ ] Print layout behavior remains stable after refactor (A4, two-column grid, pills rendering, color preservation) *(from US-14 acceptance criteria)*
- [ ] No regression on current print route UX (CTA, print button, and print media behavior) *(from US-14 acceptance criteria)*

**Tasks:**
- [ ] QA pass on Chrome + Firefox (desktop)
- [ ] Validate A4 rendering, margins, page breaks, and text hierarchy
- [ ] Regression check on existing resume page
- [ ] Document known limitations and fallback recommendations
- [ ] Validate print color contrast and inline SVG icon rendering sharpness (screen vs paper/PDF)
- [ ] Add unit tests for print-oriented store getters/projections (header, experience, education, skills, languages)
  - [ ] Optional: add aggregated header projection / `resumePrintStore` tests if a dedicated header getter is introduced (currently `header.vue` composes shared `configStore` + `heroStore`)
  - [x] Experience getter enforces `displayOnPrint` and prefers `jobMissionsShort` for print
  - [x] Education getter returns only issuer/title/year for print projection
  - [x] Skills getter filters categories/items by `displayOnPrint`
  - [x] Languages getter returns name/level (`PrintLanguageItem`, text-only)
- [ ] Add tests for print filtering rules (`displayOnPrint`, `jobMissionsShort`, one-page-oriented subset selection)
  - [x] Hidden entries (`displayOnPrint: false`) never reach print component props
  - [ ] Print-projected arrays preserve expected ordering for CV readability
- [ ] Add component tests for print sections rendering (header, experience, education, skills, languages) with projected store data
  - [ ] Sections render correctly from getter output without template-level filtering
  - [ ] Skills pill rendering remains stable with and without icons
- [ ] Add locale coverage tests (FR/EN) for print data mapping and section content
- [ ] Add interaction tests for print user flow
  - [x] Resume page CTA opens print route reliably
  - [x] Print button triggers `window.print()`
  - [ ] Print controls are excluded from print media snapshot/DOM checks
- [ ] Add non-regression tests to ensure existing digital resume route behavior remains unchanged

**Test Files Planning Matrix (Print CV):**

| Scope | File Path | Status | Test Work to Add / Update |
|------|-----------|--------|-----------------------------|
| Store tests (skills) | `tests/unit/frontend/skillsStore.spec.ts` | Updated | Add getter/projection assertions for print payload (`displayOnPrint` at category/item level, ordering, icon optionality). |
| Store tests (education) | `tests/unit/frontend/educationsStore.spec.ts` | Updated | Add print projection checks for unified Education block (`issuer`, `title`, `year`) and regression checks for existing behavior. |
| UI CTA tests | `tests/unit/frontend/resume-page.spec.ts` | Created | Added assertions for CV print CTA semantics, route target, and new-tab behavior. |
| Store tests (experience) | `tests/unit/frontend/experienceStore.spec.ts` | Created | Validate print getter behavior (`displayOnPrint`, `jobMissionsShort` priority, one-page-oriented ordering). |
| Store tests (languages) | `tests/unit/frontend/languageContentStore.spec.ts` | Created | Validate language projection for print (`name`, `level`) and locale behavior. |
| Store tests (print orchestration) | `tests/unit/frontend/resumePrintStore.spec.ts` | Create | Validate aggregated getters for header/experience/education/skills/languages and no template-level filtering assumptions. |
| Component tests (print page) | `tests/unit/frontend/resume-print-page.spec.ts` | Created (partial) | Added toolbar rendering and print-button trigger tests; section rendering assertions can be extended later. |
| Component tests (skills print) | `tests/unit/frontend/resume-print-skills.spec.ts` | Create | Validate pills rendering with and without icons, category visibility, and compact layout assumptions. |
| Integration flow tests | `tests/integration/resume-print-flow.spec.ts` | Create | Validate end-to-end flow: CTA opens print route, print action triggers `window.print()`, print controls hidden in print mode. |

**Acceptance Criteria:**
- [ ] Print output passes visual QA checklist on target browsers
- [ ] No regression introduced on current resume route
- [ ] Known print constraints documented for future iterations
- [ ] Brand coherence preserved (colors/icons/typography) with print-safe adjustments documented
- [ ] Automated test suite validates print store projections and section rendering behavior
- [x] Print filtering logic is covered by tests and does not rely on template-level conditions
- [ ] FR/EN print rendering paths pass tests with expected localized content
- [x] CTA-to-print navigation and print action trigger are covered by automated interaction tests
- [ ] Stores and print components have dedicated test coverage for all print-specific data contracts


commentaire : Ce sera à moi de mettre à jour cette partie
### Sprint 25.2 Validation Checklist (E2E)
Use this checklist to validate the print CV end to end before moving any story from 🟣 Ready for Production to 🟢 Done.

#### Route and Layout
- [ ] Open `/resume-print-version` directly in the browser
- [ ] Confirm the page renders without the main site navbar/footer
- [ ] Confirm the page title identifies the print CV view
- [ ] Confirm the A4 sheet layout is centered and visually stable on desktop
- [ ] Confirm print preview keeps the intended 2-column structure

#### Data and Content Flow
- [ ] Confirm profile text is loaded from the store/API and switches with locale
- [ ] Confirm experience entries render from store data and use `jobMissionsShort` in print
- [ ] Confirm `displayOnPrint: false` entries never appear in the print CV
- [ ] Confirm education renders as a unified block with issuer, title, and year only
- [ ] Confirm skills render as grouped sections with print-safe visible items only
- [ ] Confirm language rows render with name and level only

#### Print Action
- [ ] Click the print button and verify `window.print()` opens the browser print dialog
- [ ] Save as PDF from the print dialog and confirm the output stays legible
- [ ] Confirm print controls are hidden in the final printed/PDF output
- [ ] Confirm browser header/footer metadata can be disabled without breaking layout

#### Quality Checks
- [ ] Verify FR and EN both render correctly
- [ ] Verify no console errors appear while opening the print page
- [ ] Verify the page stays within the one-page budget
- [ ] Verify visual balance after the latest content adjustments
- [ ] Verify the final result is acceptable for advisor review and deployment

---

#### US-14 — Optimize Print Page Structure (Tailwind + Components)
**Status:** 🟣 Ready for Production  
**Priority:** Medium  
**Points:** 5

**User Story:**
As a maintainer, I want the print CV page to be refactored from prototype-style CSS to reusable component architecture and Tailwind utilities so that the codebase stays consistent, lighter, and easier to evolve.

**Tasks:**
- [x] Convert static CSS blocks in `pages/resume-print-version.vue` into Tailwind utility classes where relevant *(deferred to US-13 post-deployment follow-up)*
- [x] Keep only print-critical custom CSS (`@page`, print overrides, `break-inside`, print-color-adjust) in scoped style blocks *(deferred to US-13 post-deployment follow-up)*
- [x] Define and implement reusable print components (`components/resume/print-version/`):
  - [x] `ResumePrintVersionHeader` (`header.vue`)
  - [x] `ResumePrintVersionProfileSection` (`profile-section.vue`)
  - [x] `ResumePrintVersionExperienceSection` (`experience-section.vue`)
  - [x] `ResumePrintVersionEducationSection` (`education-section.vue` — placed in `side-column` under Languages, with `main-column` placement commented in page template for quick layout comparison)
  - [x] `ResumePrintVersionSkillsSection` (`skills-section.vue`)
  - [x] `ResumePrintVersionLanguageSection` (`language-section.vue`)
- [x] Create a reusable `ResumePrintVersionSectionTitle` (`section-title.vue`) component for title row pattern (`title + rule`) with optional inline SVG icon support
- [x] Implement dedicated vector inline SVG icon components under `components/resume/print-version/icons/` (replacing `@nuxt/icon` to avoid PDF icon pixelation)
- [x] Extract repeatable entry markup (`experience-content.vue`, `education-content.vue`) into dedicated subcomponents
- [x] Validate final output parity between on-screen rendering and PDF print rendering after refactor *(deferred to US-13 post-deployment follow-up)*

**Acceptance Criteria:**
- [x] `resume-print-version.vue` is simplified and orchestrates section components rather than owning all markup/CSS
- [x] Tailwind-first styling is applied for general layout/spacing/typography *(deferred to US-13 post-deployment follow-up)*
- [x] Print layout behavior remains stable after refactor (A4, two-column grid, pills rendering, color preservation) *(deferred to US-13 post-deployment follow-up)*
- [x] Section title pattern is reusable and supports optional icons
- [x] No regression on current print route UX (CTA, print button, and print media behavior) *(deferred to US-13 post-deployment follow-up)*

---

### 2.3 Sprint Metrics
| Metric | Target | Actual |
|--------|--------|--------|
| Velocity | 20 pts | 28 pts (carry-over) |
| Bug Resolution Rate | 100% | TBD |
| Test Coverage | 80%+ | ~70% |
| Deployment Success | 100% | TBD |

---

## 3. Prioritized Backlog (Not Scheduled)

### Overview: Prioritization Strategy

**Current Priority Order (Q1-Q3 2026):**


commentaire : J'ai passé le contact form en low
1. ~~**Data Migration (Q1 - CRITICAL):** Move skills & education to site-content.ts~~ ✅ **DONE** (2026-03-01) — Skills, educations & projects migrated + stores + APIs
2. **Content Repositioning (Q1 - CRITICAL):** Rebrand as Technical Product Owner — 🟡 IN PROGRESS (intro done, experience descriptions pending)
3. **Contact Form (Q1 - LOW-PRIORITY):** Complete API + UI
4. **Mobile Optimization (Q1-Q2 - HIGH):** Ensure responsive perfection
5. **MongoDB Migration (Q2 - MEDIUM):** Move data to persistence layer
6. **Analytics & Monitoring (Q2 - MEDIUM):** Plausible, Sentry integration
7. **Blog Platform (Q2-Q3 - LOW):** Nice-to-have for content marketing
8. **Admin Dashboard (Q2-Q3 - LOW-PRIORITY):** Depends on MongoDB completion
9. **Advanced Features (Q4+ - FUTURE):** Dark mode, international SEO enhancements, E-commerce

**Why This Order?**
- Data consolidation must come first (unblocks everything downstream)
- Content repositioning is critical for job applications (career goal)
- Contact form completes MVP functionality
- Admin dashboard is deferred because current hardcoded approach is intentional and manageable
- Rushing admin UI before data is clean wastes effort on rework

commentaire : pour le moment c'est ok pour cet epic
### Epic 1: Admin Dashboard (Planned Q2-Q3 2026)
**Status:** 🔴 Not Started  
**Complexity:** High  
**Estimated Points:** 80

⚠️ **IMPORTANT NOTE:** This epic is NOT a priority for the immediate future. The current approach is:
1. **Phase 1 (Q1):** Consolidate data in site-content.ts (data-driven, no admin needed yet)
2. **Phase 2 (Q2-Q3):** Move to MongoDB + API endpoints
3. **Phase 3 (Q2-Q3):** Build admin dashboard UI

**Rationale:** Admin dashboard is complex and not needed until data moves to MongoDB. Earlier phases ensure data is clean and well-structured before building admin interfaces.

#### US-15 — Admin Authentication
**Status:** 🔴 Not Started  
**Points:** 21

- [ ] Implement JWT token generation
- [ ] Add login page with user/password
- [ ] Add password reset flow
- [ ] Secure route guards
- [ ] Session timeout logic

**Acceptance Criteria:**
- [ ] Login works with valid credentials
- [ ] Invalid credentials show error
- [ ] Sessions expire after 30 minutes
- [ ] Password meets security requirements (12+ chars, special chars)

---

#### US-16 — Profile Management UI
**Status:** 🔴 Not Started  
**Points:** 20

- [ ] Create admin panel layout
- [ ] Build form for editing profile/intro
- [ ] Build form for managing languages
- [ ] Build form for managing contact info
- [ ] Add image upload functionality

**Acceptance Criteria:**
- [ ] All profile fields editable
- [ ] Images upload to server
- [ ] Changes persist to MongoDB
- [ ] Validation shows errors
- [ ] Success messages on save

---

#### US-17 — Experience Management UI
**Status:** 🔴 Not Started  
**Points:** 18

- [ ] Build experience list view
- [ ] Create experience add/edit form
- [ ] Implement drag-to-sort ordering
- [ ] Delete experience with confirmation
- [ ] Bulk import from CSV

**Acceptance Criteria:**
- [ ] CRUD operations work for experiences
- [ ] Drag-to-sort re-orders items
- [ ] Deleted items removed from database
- [ ] CSV import validates data
- [ ] Changes visible immediately on site

---

#### US-18 — Project Management UI
**Status:** 🔴 Not Started  
**Points:** 21

- [ ] Build project list view with filters
- [ ] Create project add/edit form
- [ ] Multiple image upload for gallery
- [ ] Link management (demo, GitHub, etc.)
- [ ] Publish/unpublish toggle

**Acceptance Criteria:**
- [ ] All project fields editable
- [ ] Multiple images uploadable
- [ ] Unpublished projects don't appear on site
- [ ] Project ordering customizable
- [ ] Tech stack tags editable

---

### Epic 2: Blog & Content Management (Planned Q3 2026)
**Status:** 🔴 Not Started  
**Complexity:** Medium  
**Estimated Points:** 55

#### US-19 — Markdown Blog Editor
**Status:** 🔴 Not Started  
**Points:** 25

- [ ] Implement markdown parser
- [ ] Build markdown editor UI with preview
- [ ] Add code syntax highlighting
- [ ] Support image embedding
- [ ] Auto-save drafts

**Acceptance Criteria:**
- [ ] Markdown renders correctly
- [ ] Code blocks syntax highlighted
- [ ] Preview updates in real-time
- [ ] Drafts saved every 30 seconds
- [ ] Can publish/unpublish posts

---

#### US-20 — Blog Listing & Reading
**Status:** 🔴 Not Started  
**Points:** 15

- [ ] Create blog index page
- [ ] Individual blog post pages
- [ ] Categories and tags filtering
- [ ] Search functionality
- [ ] Related posts suggestions

**Acceptance Criteria:**
- [ ] All posts display with metadata
- [ ] Search finds posts by title/content
- [ ] Categories filter correctly
- [ ] Related posts relevant
- [ ] Page SEO optimized

---

#### US-21 — Comments & Discussion
**Status:** 🔴 Not Started  
**Points:** 15

- [ ] Comments system on blog posts
- [ ] Comment moderation queue
- [ ] Nested reply threads
- [ ] Email notifications for replies
- [ ] Admin delete comments

**Acceptance Criteria:**
- [ ] Comments save to database
- [ ] Moderation queue functional
- [ ] Spam filtering active
- [ ] Notifications sent to email
- [ ] Deleted comments removed

---

### Epic 3: Analytics & SEO (Planned Q2 2026)
**Status:** 🔴 Not Started  
**Complexity:** Medium  
**Estimated Points:** 34

#### US-22 — Visitor Analytics
**Status:** 🔴 Not Started  
**Points:** 15

- [ ] Integrate Plausible Analytics
- [ ] Track page views and sessions
- [ ] Monitor referral sources
- [ ] Track goal conversions (contact form)
- [ ] Dashboard visualization

**Acceptance Criteria:**
- [ ] Analytics data collected
- [ ] Dashboard shows key metrics
- [ ] Historical data preserved
- [ ] Privacy: No personal data tracked
- [ ] GDPR compliant

---

#### US-23 — Search Engine Optimization
**Status:** 🔴 Not Started  
**Points:** 10

- [ ] Add meta tags for all pages
- [ ] Implement structured data (JSON-LD)
- [ ] Add sitemap.xml generation
- [ ] Add robots.txt
- [ ] Optimize image alt text
- [ ] Improve Core Web Vitals

**Acceptance Criteria:**
- [ ] All pages have meta descriptions
- [ ] Lighthouse SEO score > 95
- [ ] Sitemap includes all pages
- [ ] Structured data validated
- [ ] robots.txt up-to-date

---

#### US-24 — Performance Monitoring
**Status:** 🔴 Not Started  
**Points:** 9

- [ ] Integrate Sentry for error tracking
- [ ] Set up uptime monitoring
- [ ] Create performance dashboards
- [ ] Alert configuration
- [ ] Weekly performance reports

**Acceptance Criteria:**
- [ ] Errors tracked in Sentry
- [ ] Uptime monitored 24/7
- [ ] Alerts on critical issues
- [ ] Performance baseline established
- [ ] Weekly reports generated

---

### Epic 5: Code Quality & Architecture (Planned Q1-Q2 2026)

commentaire : le point concernant l'Epic 4 est à analyser car j'ignore pourquoi on a pas mentionné d'Epic 4, je pense qu'il n'a pas existé ou il y a eu un une erreur de nommage des epics
> [!NOTE]
> Epic 4 is intentionally absent from this backlog. It may be introduced in a future planning cycle if a new theme of work emerges. Epic numbering should not be renumbered retroactively — IDs are immutable.
**Status:** 🟡 In Progress  
**Complexity:** Medium  
**Estimated Points:** 55

⚠️ **IMPORTANT NOTE:** This epic focuses on improving code quality, architecture patterns, and maintainability. These improvements enable cleaner future development, better team collaboration, and reduced technical debt.

commentaire : à vérifier dans la codebase, mais du coup il doit y avoir encore des éléments utilisant la options api (je pense notamment à ce qu'on a mis dans le US-03 au sujet des stores)
#### US-25 — Refactor Stores to Composition API (🔴 Not Started)
**Priority:** Medium  
**Points:** 13  
**Sprint Goal:** Migrate existing state management from Options API to modern Composition API pattern

**Context:** Current stores (`introStore`, `resumeIntroStore`, `resumePrintProfileStore`, `languageContentStore`) still use Options API pattern. All other stores (`configStore`, `heroStore`, `experienceStore`, `skillsStore`, `educationsStore`, `projectsStore`) have been migrated to Composition API. For consistency, code quality, and future-proofing, the remaining 4 stores should be migrated to Composition API.

**Why This Matters:**
- **Modern Standards:** Composition API is Vue 3 + Nuxt 3 recommended pattern
- **TypeScript:** Better type inference, less `as` casting needed
- **Testability:** Pure functions easier to unit test
- **Reusability:** Logic extractible into composables
- **Maintainability:** Scales better than Options API (most critical > 500 loc)
- **Future-Proof:** Aligns with Vue 4 direction
- **Code Consistency:** All stores follow same pattern

**Tasks:**

- [ ] 🔴 Refactor experienceStore to Composition API (4pts)
  - ⚠️ Already uses Composition API — verify completeness: check for any remaining Options API patterns, getters quality, and caching implementation; update if needed

- [ ] 🔴 Refactor introStore to Composition API (3pts)
  - Same conversion process as remaining stores
  - Ensure intro text arrays loaded once and reused
  - Add proper TypeScript interfaces for intro data
  - Maintain API compatibility with current components

- [ ] 🔴 Refactor resumeIntroStore to Composition API (2pts)
  - Same conversion process
  - Ensure locale-aware caching is preserved

- [ ] 🔴 Refactor resumePrintProfileStore to Composition API (2pts)
  - Same conversion process
  - Ensure print-specific store getters are maintained

- [ ] 🔴 Refactor languageContentStore to Composition API (3pts)
  - Same conversion process
  - Add getters for language filtering (e.g., `getLanguageByName()`)
  - Implement caching pattern
  - Type safety for language objects

- [ ] 🔴 Testing & Validation (3pts)
  - ⚠️ **Write unit tests for each refactored store during refactoring (TDD approach)**
  - Follow same pattern as skillsStore/educationsStore/projectsStore tests
  - Unit tests for each store's actions/getters
  - Component integration tests (ensure components still work)
  - No console errors or warnings in browser
  - Verify caching behavior (no unnecessary re-fetches)
  - Performance benchmarks (before/after bundle size)

**Acceptance Criteria:**
- [ ] All 4 remaining stores (introStore, resumeIntroStore, resumePrintProfileStore, languageContentStore) refactored to Composition API
- [ ] Store structure matches skillsStore/educationsStore pattern
- [ ] Zero breaking changes to component API (components don't need updates)
- [ ] TypeScript types inferred correctly (minimal type assertions)
- [ ] All getters functional and tested
- [ ] Caching implemented consistently across all stores
- [ ] Unit tests cover all actions/getters
- [ ] Component integration tests pass
- [ ] Bundle size improved or neutral
- [ ] Developer experience improved (cleaner code, easier to extend)

**Code Pattern Reference:**
```typescript
// AFTER: Composition API pattern
export const useExperienceStore = defineStore('experience', () => {
  // State
  const data = ref<Experience[]>([])
  const loading = ref(false)
  const error = ref<string | null>(null)

  // Actions
  async function fetchData() { ... }

  // Getters
  function getExperienceByCompany(name: string) { ... }

  return { data, loading, error, fetchData, getExperienceByCompany }
})
```

**Notes:**
- This is **NOT urgent** for MVP but important for code quality
- No changes required to components (backward compatible API)
- Enables future extraction of logic into composables
- Reduces technical debt score
- Demonstrates modern Vue/Nuxt expertise

**Depends On:** None (can be done in-parallel with other work)

**Blocked By:** None

---

#### US-26 — Tests for New Stores & Components (🟡 In Progress)
**Priority:** High  
**Points:** 21  
**Sprint Goal:** Ensure reliability and prevent regressions on newly created stores, API endpoints, and refactored components

**Context:** Three new Composition API stores (`skillsStore`, `educationsStore`, `projectsStore`) and their associated API endpoints (`/api/skills`, `/api/educations`, `/api/projects`) were created during Phase 1 data consolidation. The consuming components (`skill-section.vue`, `edu-section.vue`, `project-section.vue`) were also refactored to use these stores. Currently, none of these have test coverage.

**Why This Matters:**
- These stores are the backbone of content rendering — a regression breaks the entire site
- API endpoints need validation of response format (components depend on exact structure)
- Store caching logic and error handling must be verified
- Components consuming stores via `useAsyncData` need integration tests
- Current test coverage is ~70%, target is 80%+

**Tasks:**

- [x] 🟢 Unit tests: skillsStore (3pts) — **DONE Mar 2** (23 tests passing)
  - ✅ Test `fetchData()` calls API and populates `data`
  - ✅ Test caching: second call doesn't re-fetch
  - ✅ Test `getSkillByLabel()` returns correct skill
  - ✅ Test `getSkillCount()` returns total across all sections
  - ✅ Test `getSectionByTitle()` returns correct section
  - ✅ Test error state when API fails (3 variants: message, statusMessage, fallback)
  - ✅ Test loading state transitions

- [x] 🟢 Unit tests: educationsStore (3pts) — **DONE Mar 2** (31 tests passing)
  - ✅ Test `fetchData()` calls API and populates `data`
  - ✅ Test caching behavior
  - ✅ Test `getEducationByTitle()` returns correct education (partial, case-insensitive)
  - ✅ Test `getEducationsByYear()` filters correctly
  - ✅ Test `getEducationsByIssuer()` filters correctly (partial, case-insensitive)
  - ✅ Test `getEducationCount()` returns correct count
  - ✅ Test `hasCredential()` returns boolean based on certificationLink
  - ✅ Test error/loading states (3 variants + reset)

- [x] 🟢 Unit tests: projectsStore (3pts) — **DONE Mar 2** (22 tests passing)
  - ✅ Test `fetchData()` calls API and populates `data`
  - ✅ Test caching behavior
  - ✅ Test `getProjectByTitle()` returns correct project (with/without video)
  - ✅ Test `getProjectCount()` returns correct count
  - ✅ Test `getProjectsByStackIcon()` filters by tech stack
  - ✅ Test error/loading states (3 variants + reset)

- [ ] 🔴 Unit tests: API endpoints (4pts)
  - Test GET /api/skills returns array of skill sections directly
  - Test GET /api/educations returns array of education items directly
  - Test GET /api/projects returns array of project items directly
  - Verify data structure matches TypeScript interfaces (no envelope wrapper)
  - Test error responses (simulate site-content.ts failure)
  - Test locale query parameter behavior (FR/EN)

- [ ] 🔴 Integration tests: skill-section.vue (3pts)
  - Test component renders all skill sections from store
  - Test each section displays title and icon
  - Test skill items render with correct labels
  - Test loading state display
  - Test error state fallback
  - Mock store data for deterministic tests

- [ ] 🔴 Integration tests: edu-section.vue (3pts)
  - Test component renders all education items from store
  - Test certification links render when present
  - Test courseDetails render when present
  - Test items without certificationLink render correctly
  - Mock store data for deterministic tests

- [ ] 🔴 Integration tests: project-section.vue (2pts)
  - Test component renders all projects from store
  - Test project cards display title, description, stack icons, links
  - Test video link renders when present
  - Mock store data for deterministic tests

**Acceptance Criteria:**
- [ ] All 3 new stores have unit tests covering actions, getters, and error states
- [ ] All 3 API endpoints have unit tests validating response format
- [ ] All 3 refactored components have integration tests
- [ ] Caching logic verified: no duplicate API calls
- [ ] Error handling verified: stores handle API failures gracefully
- [ ] Tests follow existing patterns (Vitest + `@nuxt/test-utils`)
- [ ] All tests pass in CI (`vitest run`)
- [ ] Test coverage reaches 80%+ target

**Test Pattern Reference:**
```typescript
// Store unit test pattern
import { setActivePinia, createPinia } from 'pinia'
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { useSkillsStore } from '~/stores/skillsStore'

describe('skillsStore', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('fetches and caches data', async () => {
    const store = useSkillsStore()
    vi.stubGlobal('$fetch', vi.fn().mockResolvedValue({ data: mockSkills }))
    await store.fetchData()
    expect(store.data).toHaveLength(6)
    // Second call should not re-fetch
    await store.fetchData()
    expect($fetch).toHaveBeenCalledTimes(1)
  })
})
```

```typescript
// Component integration test pattern
import { mountSuspended } from '@nuxt/test-utils/runtime'
import SkillSection from '~/components/resume/skill-section.vue'

describe('SkillSection', () => {
  it('renders skill sections from store', async () => {
    const wrapper = await mountSuspended(SkillSection)
    expect(wrapper.findAll('[data-testid="skill-section"]')).toHaveLength(6)
  })
})
```

**Notes:**
- Priority is HIGH because these stores serve critical content
- Existing tests use `mountSuspended` from `@nuxt/test-utils/runtime` (see hero-small.spec.ts)
- Follow same directory structure: `tests/unit/frontend/` for stores & components, `tests/unit/backend/` for API endpoints
- Can be parallelized: store tests and component tests are independent

**Depends On:** None (stores and components already implemented)

---

### Epic 6: Advanced Features (Q4 2026+)
**Status:** 🔴 Not Started  
**Complexity:** High  
**Estimated Points:** 89

#### US-27 — Dark Mode Theme
**Status:** 🔴 Not Started  
**Points:** 8

- [ ] Add theme toggle component
- [ ] Implement dark CSS variables
- [ ] Persist theme preference
- [ ] System preference detection
- [ ] Smooth transition animation

**Acceptance Criteria:**
- [ ] Dark mode visually appealing
- [ ] Toggle saves preference
- [ ] Respects system settings
- [ ] No FOUC (flash of unstyled content)

---

#### US-28 — International SEO Enhancements
**Status:** 🔴 Not Started  
**Points:** 8

- [ ] Evaluate `no_prefix` vs prefixed locale routing (`/fr`, `/en`) strategy
- [ ] Add `hreflang` tags per localized page metadata
- [ ] Add canonical URL rules per locale page version
- [ ] Validate multilingual indexing in Search Console

**Acceptance Criteria:**
- [ ] SEO metadata clearly declares language variants
- [ ] Search engines index FR/EN pages without duplicate content penalty
- [ ] Routing strategy documented and validated in production

---

#### US-29 — Resume Download (PDF Export)
**Status:** 🔴 Not Started  
**Points:** 12

- [ ] Implement PDF generation
- [ ] Create printable resume template
- [ ] Download button on resume page
- [ ] Print-to-PDF styling
- [ ] A4 page sizing

**Acceptance Criteria:**
- [ ] PDF downloads successfully
- [ ] PDF formatting matches screen
- [ ] All content included
- [ ] File size < 500KB
- [ ] Metadata added (author, title)

---

#### US-30 — Email Newsletter
**Status:** 🔴 Not Started  
**Points:** 18

- [ ] Subscriber signup form
- [ ] Email campaign management
- [ ] Newsletter template builder
- [ ] Drip campaign automation
- [ ] Unsubscribe link (GDPR)

**Acceptance Criteria:**
- [ ] Signup works
- [ ] Subscribers stored securely
- [ ] Campaigns send successfully
- [ ] GDPR compliant
- [ ] Unsubscribe function

---

#### US-31 — Portfolio Commenting System
**Status:** 🔴 Not Started  
**Points:** 16

- [ ] Add comments to projects
- [ ] Threaded replies to comments
- [ ] Admin comment moderation
- [ ] Email notifications
- [ ] Social proof display

**Acceptance Criteria:**
- [ ] Comments save to database
- [ ] Replies nest properly
- [ ] Moderation queue works
- [ ] Notifications sent
- [ ] Comments visible on project

---

#### US-32 — E-Commerce Integration (Product Sale)
**Status:** 🔴 Not Started  
**Points:** 15

- [ ] Integrate Stripe payment
- [ ] Product listing for digital goods
- [ ] Shopping cart
- [ ] Secure checkout
- [ ] Order management admin panel

**Acceptance Criteria:**
- [ ] Products displayable with price
- [ ] Cart functional
- [ ] Checkout secure (HTTPS)
- [ ] Payments processed
- [ ] Order confirmation email sent

---

---

## 4. Bug Backlog

### Severity Levels
- 🔴 **Critical:** App unusable, security risk
- 🟠 **High:** Major functionality broken
- 🟡 **Medium:** Feature impaired, workaround exists
- 🟢 **Low:** Minor UI issue, cosmetic

### Reported Bugs

#### Bug #1: MongoDB Connection Timeout on Startup
**Severity:** 🔴 Critical  
**Status:** 🟢 Done  
**Points:** 5

**Description:** Application fails to start if MongoDB takes > 5 seconds to initialize.

**Reproduction Steps:**
1. Stop MongoDB container
2. Start application
3. Application crashes

**Root Cause:** Connection timeout set too low (default 5s)  
**Fix:** Increased serverSelectionTimeoutMS to 30s

**Acceptance Criteria:**
- [ ] App waits for MongoDB
- [ ] Clear console message when connecting
- [ ] Retries connection periodically

---

commentaire : je ne sais pas pourquoi ce bug est mentionné vu que on a pas encore développé le formulaire de contact. on supprime ça
#### Bug #2: Contact Form Not Sending Emails
**Severity:** 🟠 High  
**Status:** 🟡 In Progress  
**Points:** 8

**Description:** Contact form submission stores message but doesn't send notification email.

**Reproduction Steps:**
1. Fill contact form
2. Click submit
3. Check email inbox
4. No email received

**Root Cause:** Email service not configured  
**Workaround:** Check MongoDB for messages manually

**Next Steps:**
- [ ] Integrate SendGrid or Mailgun API
- [ ] Add SMTP configuration to .env
- [ ] Test email delivery
- [ ] Add retry logic for failed sends

---

commentaire : je vais vérifier ça, mais non a pas ou plus ce bug
#### Bug #3: Images Not Loading on Mobile
**Severity:** 🟠 High  
**Status:** 🟡 In Progress  
**Points:** 5

**Description:** Static images (logos, thumbnails) don't load on mobile 4G.

**Reproduction Steps:**
1. Access site on mobile
2. Throttle network to 4G
3. Portfolio images not visible

**Root Cause:** Images not optimized; no lazy loading  
**Workaround:** Access on desktop or WiFi

**Next Steps:**
- [ ] Implement lazy loading
- [ ] Add responsive images (srcset)
- [ ] Optimize image sizes
- [ ] Test on slow connection

---

commentaire : on a jamais fait le lighthouse score donc pour le moment c'est à supprimer
#### Bug #4: Lighthouse Score Lower on Mobile
**Severity:** 🟡 Medium  
**Status:** 🔴 Not Started  
**Points:** 5

**Description:** Mobile Lighthouse score is 78 instead of target 90.

**Issues:**
- [ ] CLS (layout shift) on hero section
- [ ] LCP slow on 4G
- [ ] Unused JavaScript

**Solution:**
- [ ] Fix layout shifts (preload skeleton)
- [ ] Code split critical path
- [ ] Remove unused jQuery/libs

---

commentaire : à vérfifier s'il y a un souci, mais côté utilisateur / navigateur, je ne vois pas de souci de rendu. 
#### Bug #5: Experience Section HTML Not Rendering
**Severity:** 🟡 Medium  
**Status:** 🟢 Done  
**Points:** 3

**Description:** HTML in experience missions shows as text, not rendered.

**Root Cause:** Vue Security: v-html needs explicit binding  
**Fix:** Changed to v-html binding in template

---

---

## 5. Technical Debt

### Current Tech Debt Items

| Item | Severity | Points | Notes |
|------|----------|--------|-------|
| ComponentTests Missing | Medium | 8 | Add test coverage for all components — **stores & data components prioritized (see Epic 5)** |
| Database Query N+1 | High | 13 | Audit and fix inefficient queries |
| Type Safety | Medium | 5 | Add stricter TypeScript checks |
| API Error Handling | High | 8 | Standardize error responses |
| Documentation Outdated | Low | 3 | Update setup guide |
| Dependency Audit | Low | 5 | Update vulnerable packages |
| CSS Code Duplication | Low | 3 | Refactor repeated Tailwind classes |
| Environment Config | Medium | 5 | Move secrets to proper secret manager |

**Total Tech Debt:** 50 points (1 sprint)

**Recommendation:** Allocate 20% of sprint capacity to tech debt (4 points/sprint)

---

## 6. Roadmap Timeline

### Q1 2026 (Jan - Mar) - DATA CONSOLIDATION & CAREER POSITIONING
- ✅ Core pages (Home, Resume, Portfolio)
- ✅ Database integration
- 🟡 Contact form (in-progress)
- ✅ **Data migration: Skills, Education & Projects to site-content.ts** (DONE - Mar 1)
- 🟡 **Content repositioning: Product Owner narrative** (IN PROGRESS - intro done)
- ✅ **Tests: New store unit tests** (DONE - Mar 2, 76 tests: skills 23 + educations 31 + projects 22)
- 📋 **Tests: API endpoints & component integration** (Mar 5-10)
- 📋 Mobile optimization
- 📋 Performance optimization

**Target Launch Date:** March 31, 2026  
**Estimated Completion:** 85%

**Why This Order:**
- Data migration unblocks downstream work (APIs, MongoDB, admin)
- Content repositioning directly supports job applications + profile credibility
- Both complete before end of Q1 for recruiter impact

---

### Q2 2026 (Apr - Jun) - MONGODB MIGRATION & MONITORING
- 📋 MongoDB migration (move data from site-content.ts to persistence)
- 📋 API endpoints for all data models
- 📋 Analytics & Monitoring (Sentry, Plausible)
- 📋 SEO optimization
- 📋 Admin Dashboard foundation (NOT full UI yet)

**Target Completion:** 90%

**Rationale:** Admin dashboard begins but is not fully built until Q3 when data layer is stable.

---

### Q3 2026 (Jul - Sep) - ADMIN & FEATURES
- 📋 Admin Dashboard UI (auth, CRUD interfaces)
- 📋 Blog platform (if time permits)
- 📋 Advanced features (newsletter, comments)
- 📋 E-commerce integration
- 📋 Performance tier-2 optimization
- 📋 Security audit & hardening

**Target Completion:** 100%

---

### Q4 2026+ (Oct - Dec & Beyond)
- 📋 AI-powered recommendations
- 📋 Mobile app (React Native)
- 📋 Real-time notifications
- 📋 Marketplace for portfolio themes
- 📋 Community features

---

## 7. Dependencies & Blockers

### External Dependencies
| Dependency | Status | Impact |
|------------|--------|--------|
| EmailService (SendGrid) | ⏳ Pending | Contact form |
| Image Hosting (CDN) | ⏳ Pending | Portfolio performance |
| SSL Cert (Let's Encrypt) | ✅ Ready | HTTPS/Security |
| Domain Registration | ✅ Ready | Public availability |
| Server Hosting | ✅ Ready | Deployment |

### Internal Blockers
| Blocker | Resolution | Timeline |
|---------|-----------|----------|
| Contact form email config | Integrate SendGrid API | Week of Mar 3 |
| Mobile optimization approval | Design review required | Week of Mar 3 |
| Admin dashboard design | UX mockups needed | Week of Mar 10 |

---

## 8. Sprint Planning Template

### [Sprint NN] - [Dates]
**Sprint Goal:** [What we're trying to accomplish]

**Planned Velocity:** [X] points

**Stories:**
1. [Story 1] - [X] pts
2. [Story 2] - [Y] pts

**Risks:**
- [Potential risk]

**Success Metrics:**
- Velocity target met
- Bug resolution rate > 90%
- Test coverage maintained > 80%

---

## 9. Change Log

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-02-28 | Initial backlog creation | Dylan Tettarasar |
| 1.1 | 2026-06-27 | Added completed i18n story, SSR consistency notes, and updated future roadmap item | Dylan Tettarasar |
| 1.2 | 2026-06-30 | Added draft Sprint 25.2 (Resume Print A4) with 6 structured user stories | Dylan Tettarasar |
| 1.3 | 2026-06-30 | Added print header scope (fields + example payload) and explicit technical data-flow note for resume-print | Dylan Tettarasar |
| 1.4 | 2026-06-30 | Confirmed print content strategy: no dedicated Projects section, unified Education block, and editorial positioning guidance for R&D Lab experience | Dylan Tettarasar |
| 1.5 | 2026-06-30 | Added explicit automated test scope for CV print stores/getters/components, locale coverage, and non-regression checks | Dylan Tettarasar |
| 1.6 | 2026-07-01 | Expanded test story with detailed store/component cases and explicit CTA + print-trigger interaction coverage | Dylan Tettarasar |
| 1.7 | 2026-07-01 | Added detailed test files planning matrix listing existing specs to update and new print-focused specs to create | Dylan Tettarasar |
| 1.8 | 2026-07-01 | Documented first working print prototype constraints (layout isolation, print grid preservation, color-adjust behavior, and browser header/footer export setting) | Dylan Tettarasar |
| 1.9 | 2026-07-01 | Added incremental section-based sub-stories for Resume Print dataflow and design delivery (header -> languages) | Dylan Tettarasar |
| 1.10 | 2026-07-01 | Added optimization user story for Tailwind conversion and componentization of Resume Print sections/title pattern | Dylan Tettarasar |
| 1.11 | 2026-07-06 | Added intermediate status "Ready for Production" and clarified that "Done" requires production validation | Dylan Tettarasar |
| 1.12 | 2026-07-06 | Status governance pass: kept already deployed work in Done and reserved Ready for Production for pre-deployment items | Dylan Tettarasar |
| 1.13 | 2026-07-06 | Sprint 25.2 review on resume-print branch: updated User Story statuses and checked implemented tasks for print route/layout/data flow | Dylan Tettarasar |
| 1.14 | 2026-07-06 | Added Sprint 25.2 end-to-end validation checklist for print CV user stories | Dylan Tettarasar |
| 1.15 | 2026-07-08 | Added print-related tests (experience/languages stores + resume/resume-print page), and updated Sprint 25.2 statuses before PR/deployment | Dylan Tettarasar |
| 1.16 | 2026-07-08 | Sprint 25.2 governance pass: moved non-blocking print hardening items to User Story 6 post-deployment follow-up and set US2/US3/US5/US7 to Ready for Production | Dylan Tettarasar |
| 1.17 | 2026-11-30 | Assigned immutable global IDs US-01 to US-32 to all stories; fixed duplicate section 2.2 (renamed Sprint Metrics to 2.3); fixed corrupted emoji characters; corrected US-25 store list (4 remaining Options API stores); corrected API test format (no envelope wrapper); added Epic 4 absence note | Dylan Tettarasar |

---

## 10. Related Documents
- [PRD.md](PRD.md) - Product requirements
- [ARCHITECTURE.md](ARCHITECTURE.md) - Technical architecture
- [Main README](../../README.md) - Setup guide
- Jira/GitHub Issues (to be linked)

---

*This backlog is a living document. Update regularly as priorities change.*  
*Last Sprint Review: 2026-06-27*  
*Next Sprint Planning: 2026-06-30 (drafted Sprint 25.2)*