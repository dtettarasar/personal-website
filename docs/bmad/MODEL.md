# 📊 Data Model & Domain Structure
## Personal Site 25 - Complete Schema Documentation

**Version:** 2.0  
**Status:** Active (Centralized Content Layer + Optional Future MongoDB Migration)  
**Last Updated:** 2026-11-30  
**Owner:** Dylan Tettarasar

---

## 1. Overview

This document defines all domain entities, TypeScript contracts, localization patterns, print projections, and the relationship between the current centralized data layer and any future MongoDB persistence.

### Architectural Rationale (`site-content.ts` vs MongoDB)
Because this application is primarily a **personal portfolio & CV site**, editorial content is intentionally centralized in a single typed TypeScript module (`nuxt-app/server/database/site-content.ts`) rather than stored in MongoDB behind an admin back-office:
- **Fast iteration & zero admin overhead:** Editing a single versioned file avoids building and maintaining CRUD endpoints, authentication, media uploads, and a back-office UI before they are needed.
- **Clean decoupled pipeline:** Content already flows through `site-content.ts` → Nitro API routes (`/api/*`) → Pinia stores (`dataByLocale` cache) → Vue components.
- **Migration-ready contracts:** The functions and return structures in `site-content.ts` (alongside the store interfaces) serve as a direct blueprint if the project later migrates editorial entities to MongoDB collections + an admin dashboard.
- **MongoDB already wired:** Mongoose (`server/database/database.ts` + `server/plugins/database.ts`) is already connected for dynamic data needs — currently validated via the `TestMessage` model, and ready for future interactive features such as `ContactMessage`.

### Current State (Codebase Reality)
- ✅ **Global Config (`getGlobalConfig`):** Centralized in `site-content.ts` → `GET /api/config` → `configStore`
- ✅ **Hero & Identity (`getHeroData`):** Centralized in `site-content.ts` → `GET /api/hero` → `heroStore` (FR/EN)
- ✅ **Intro Texts (`getIntroText`, `getResumeIntroText`):** Centralized in `site-content.ts` → `/api/intro-text`, `/api/resume-intro-text` → `introStore`, `resumeIntroStore` (FR/EN)
- ✅ **Resume Print Profile (`getResumePrintProfileText`):** Centralized in `site-content.ts` → `GET /api/resume-print-profile` → `resumePrintProfileStore` (FR/EN)
- ✅ **Languages (`getLanguageContent`):** Centralized in `site-content.ts` → `GET /api/lang-content` → `languageContentStore` (FR/EN + print projection)
- ✅ **Experiences (`getExperiences`):** Centralized in `site-content.ts` → `GET /api/experience` → `experienceStore` (FR/EN + `displayOnPrint` & `jobMissionsShort` projection)
- ✅ **Skills (`getSkills`):** Centralized in `site-content.ts` → `GET /api/skills` → `skillsStore` (FR/EN + category/item `displayOnPrint` projection)
- ✅ **Educations (`getEducations`):** Centralized in `site-content.ts` → `GET /api/educations` → `educationsStore` (FR/EN + `displayOnPrint` projection)
- ✅ **Projects (`getProjects`):** Centralized in `site-content.ts` → `GET /api/projects` → `projectsStore` (FR/EN)
- ✅ **Static UI Labels:** Centralized in `nuxt-app/constants/ui-labels.ts` (`{ fr, en }` dictionaries for navigation, home, resume, footer, accessibility)
- ✅ **MongoDB Connectivity (`TestMessage`):** Active Mongoose model in `server/database/models/test-message.ts` (used by backend unit & integration tests)
- ⏳ **Contact Messages (`ContactMessage`):** Planned MongoDB collection (`pages/contact.vue` currently ignored in `nuxt.config.ts`)

---

## 2. Core Data Entities

For each editorial entity below, **Current Contract** reflects what is implemented in `site-content.ts`, Nitro API handlers, and Pinia stores; **Future MongoDB Schema (Optional)** documents the target persistence model if a database-backed CMS/back-office is introduced later.

---

### 2.1 Global Config & Hero Identity

**Current Source:** `getGlobalConfig()` & `getHeroData(locale)` in `site-content.ts`  
**API Endpoints:** `GET /api/config`, `GET /api/hero?locale=fr|en`  
**Stores:** `useConfigStore` (`stores/configStore.ts`), `useHeroStore` (`stores/heroStore.ts`)  
**Status:** ✅ Implemented

#### Current TypeScript Contracts
```typescript
// stores/configStore.ts
export interface LocalizedConfigText {
  fr: string
  en: string
}

export interface GlobalConfig {
  ownerName: string
  phone: string
  venue: string
  website: string
  availability: LocalizedConfigText
  transport: LocalizedConfigText
}

// stores/heroStore.ts
export interface HeroData {
  img: string
  imgAlt: string
  title: string
  subtitle: string
  specialty: string
  links: {
    email: string
    linkedin: string
    github: string
  }
}
```

#### Current Data Example (`site-content.ts`)
```typescript
// getGlobalConfig()
{
  ownerName: "Dylan Tettarasar",
  phone: "+33 6 51 21 48 06",
  venue: "Rambouillet, France",
  website: "https://dylan-tettarasar.dev",
  availability: { fr: "Disponible immédiatement", en: "Available immediately" },
  transport: {
    fr: "Permis B, véhicule personnel - Métros/RER : Paris & IDF",
    en: "Driving license B, personal vehicle - Metro/RER : Paris & IDF"
  }
}

// getHeroData('fr')
{
  img: "/img/profile_pic_square.jpg",
  imgAlt: "Photo de Dylan Tettarasar",
  title: "Hello World! Je suis Dylan",
  subtitle: "Product Owner / Chef de Projet",
  specialty: "Web, CRM & Plateformes Digitales",
  links: {
    email: "mailto:dtettarasar@gmail.com",
    linkedin: "https://www.linkedin.com/in/dylan-tettarasar-a89a0865/",
    github: "https://github.com/dtettarasar"
  }
}
```

---

### 2.2 Profile / Intro Texts

**Current Sources:** `getIntroText(locale)`, `getResumeIntroText(locale)`, `getResumePrintProfileText(locale)` in `site-content.ts`  
**API Endpoints:** `GET /api/intro-text?locale=fr|en`, `GET /api/resume-intro-text?locale=fr|en`, `GET /api/resume-print-profile?locale=fr|en`  
**Stores:** `useIntroStore`, `useResumeIntroStore`, `useResumePrintProfileStore`  
**Status:** ✅ Implemented

#### Current TypeScript Contracts
```typescript
// Home intro & Resume intro
type IntroParagraphs = string[] // Localized HTML-enabled paragraphs

// Print CV profile summary
type PrintProfileSummary = string // Single concise localized summary string
```

#### Future MongoDB Schema (Optional — `profiles` collection)
```typescript
interface ProfileDocument {
  _id: ObjectId
  ownerName: string
  title: LocalizedConfigText
  specialty: LocalizedConfigText
  introText: { fr: string[]; en: string[] }
  resumeIntroText: { fr: string[]; en: string[] }
  resumePrintProfileText: LocalizedConfigText
  avatar: string
  contact: {
    email: string
    phone?: string
    venue?: string
    website?: string
    linkedin?: string
    github?: string
  }
  availability: LocalizedConfigText
  transport: LocalizedConfigText
  createdAt: Date
  updatedAt: Date
}
```

---

### 2.3 Language Entity

**Current Source:** `getLanguageContent(locale)` in `site-content.ts`  
**API Endpoint:** `GET /api/lang-content?locale=fr|en`  
**Store:** `useLanguageContentStore` (`stores/languageContentStore.ts`)  
**Status:** ✅ Implemented (digital + print projection)

#### Current TypeScript Contracts
```typescript
// Digital resume item
export interface LanguageItem {
  name: string
  level: string
  img: string
}

// Print CV projection (via getPrintLanguages(locale))
export interface PrintLanguageItem {
  name: string
  level: string
}
```

#### Current Data Example (`getLanguageContent('en')`)
```typescript
[
  { name: "French", level: "Native Language", img: "/img/language/france-croissant.png" },
  { name: "English", level: "Business Level", img: "/img/language/uk-afternoon-tea.png" }
]
```

---

### 2.4 Experience Entity

**Current Source:** `getExperiences(locale)` in `site-content.ts`  
**API Endpoint:** `GET /api/experience?locale=fr|en`  
**Store:** `useExperienceStore` (`stores/experienceStore.ts`)  
**Status:** ✅ Implemented (digital + print projection)

#### Current TypeScript Contracts
```typescript
export interface ExperienceItem {
  companyName: string
  companyVenue: string
  jobTitle: string
  period: string
  companyLogoSrc: string
  jobMissions: string[]        // Full HTML-formatted bullets for digital resume
  jobMissionsShort?: string[]  // Condensed HTML-formatted bullets for A4 print CV
  displayOnPrint: boolean      // Controls visibility on /resume-print-version
}

// Print CV projection (via getPrintExperiences(locale))
// Filters displayOnPrint === true and strips companyLogoSrc
export interface PrintExperienceItem {
  companyName: string
  companyVenue: string
  jobTitle: string
  period: string
  jobMissions: string[]
  jobMissionsShort?: string[]
  displayOnPrint: boolean
}
```

#### Current Data Example (`getExperiences('fr')`)
```typescript
{
  companyName: "DII / POLITICO",
  companyVenue: "Paris, France",
  jobTitle: "Product Owner Web & CRM",
  period: "Janvier 2018 - Décembre 2024",
  companyLogoSrc: "/img/resume/experiences/company-logo-dii.png",
  displayOnPrint: true,
  jobMissions: [
    "<strong>Gestion & Évolution du Parc CMS :</strong> Pilotage global de l’architecture <strong>WordPress Multisite</strong>..."
  ],
  jobMissionsShort: [
    "Pilotage de l'écosystème <strong>WordPress Multisite</strong> pour des conférences grands comptes (Le Figaro, L'Agefi, KPMG...)."
  ]
}
```

#### Future MongoDB Schema (Optional — `experiences` collection)
```typescript
interface ExperienceDocument {
  _id: ObjectId
  profileId: ObjectId
  companyName: string
  companyVenue: string
  companyLogoSrc: string
  displayOnPrint: boolean
  order: number
  startDate: Date
  endDate?: Date
  translations: {
    fr: { jobTitle: string; period: string; jobMissions: string[]; jobMissionsShort: string[] }
    en: { jobTitle: string; period: string; jobMissions: string[]; jobMissionsShort: string[] }
  }
  createdAt: Date
  updatedAt: Date
}
```

---

### 2.5 Skill Entity

**Current Source:** `getSkills(locale)` in `site-content.ts`  
**API Endpoint:** `GET /api/skills?locale=fr|en`  
**Store:** `useSkillsStore` (`stores/skillsStore.ts`)  
**Status:** ✅ Implemented (migrated out of `skill-section.vue`, digital + print projection)

#### Current TypeScript Contracts
```typescript
export interface SkillItem {
  icon: string                 // Nuxt Icon identifier (e.g. "mdi:jira", "mdi:vuejs")
  label: string                // Resolved for active locale
  displayOnPrint: boolean      // Item-level visibility on print CV
}

export interface SkillSection {
  title: string                // Category title resolved for active locale
  icon: string                 // Category icon
  displayOnPrint: boolean      // Category-level visibility on print CV
  items: SkillItem[]
}

// Print CV projection (via getPrintSkills(locale))
// Filters sections & items by displayOnPrint === true and drops empty sections
export interface PrintSkillItem {
  label: string
}

export interface PrintSkillSection {
  title: string
  items: PrintSkillItem[]
}
```

#### Current Categories (`site-content.ts`)
1. `Gestion de Projet` / `Project Management` (`displayOnPrint: true`) — Jira, Confluence, Agile / Kanban & Scrum, Functional Specs, Stakeholder Management
2. `CRM & Plateformes Business` / `CRM & Business Platforms` (`displayOnPrint: true`) — Salesforce, WordPress, Google Analytics, Office Suite (`displayOnPrint: false`)
3. `SEO & Performance` (`displayOnPrint: false`) — Technical SEO, Core Web Vitals, Accessibility (WCAG)
4. `Web & Digital` (`displayOnPrint: true`) — HTML5, CSS3, JavaScript, Web APIs, Tailwind CSS, Bootstrap, Vue.js, Nuxt.js
5. `Outils & Workflow` / `Tools & Workflow` (`displayOnPrint: true`) — Git, Docker, Caddy, GitHub, GitHub Copilot, Claude Code, Vitest
6. `Backend & Bases de données` / `Backend & Databases` (`displayOnPrint: true`) — Node.js, MongoDB, Python, SQL
7. `Design` / `Design Tools` (`displayOnPrint: true`) — GIMP, Krita, Figma

---

### 2.6 Education & Certification Entity

**Current Source:** `getEducations(locale)` in `site-content.ts`  
**API Endpoint:** `GET /api/educations?locale=fr|en`  
**Store:** `useEducationsStore` (`stores/educationsStore.ts`)  
**Status:** ✅ Implemented (migrated out of `edu-section.vue`, unified degrees + certifications, digital + print projection)

#### Current TypeScript Contracts
```typescript
export interface EducationItem {
  educationLogoSrc: string
  title: string
  issuer: string
  year: string
  displayOnPrint: boolean
  certificationLink?: string
  courseDetails?: string[]     // Kept optional in store type for backward compatibility
}

// Print CV projection (via getPrintEducations(locale))
// Unified Education block combining degrees and certifications
export interface PrintEducationItem {
  title: string
  issuer: string
  year: string
}
```

#### Current Data Example (`getEducations('fr')`)
```typescript
{
  educationLogoSrc: "/img/resume/educations/harvard-university-logo-0.png",
  year: "2025",
  displayOnPrint: true,
  certificationLink: "https://certificates.cs50.io/eed08f81-a764-4e60-b861-87bb616aacff.pdf?size=letter",
  title: "CS50P - Introduction à la Programmation avec Python",
  issuer: "Université Harvard"
}
```

---

### 2.7 Project / Portfolio Entity

**Current Source:** `getProjects(locale)` in `site-content.ts`  
**API Endpoint:** `GET /api/projects?locale=fr|en`  
**Store:** `useProjectsStore` (`stores/projectsStore.ts`)  
**Status:** ✅ Implemented (not included on print CV; linked via portfolio URL in print header)

#### Current TypeScript Contracts
```typescript
export interface ProjectLink {
  label: string
  url: string
  icon: string
}

export interface ProjectItem {
  title: string
  img: string
  icon: string
  stack: string[]              // Nuxt Icon identifiers
  video?: string               // Optional demo video URL
  desc: string[]               // Array of HTML-formatted paragraphs
  links: ProjectLink[]
}
```

#### Current Projects in `site-content.ts`
1. **Architecture du Portfolio Personnel / Personal Portfolio Architecture** (Nuxt 4, Vue 3, Tailwind, Vitest, Node.js, MongoDB, Docker, Caddy)
2. **Otis AI – Plateforme SaaS d'I.A. / Otis AI – AI SaaS Platform** (Vue.js, Node.js, MongoDB, Stripe, OpenAI, Vitest)
3. **AI Art Shield – Protégez votre Art / Protect Your Art** (Python, Harvard CS50P final project)
4. **Tic Tac Toe I.A. – Maîtrise Algorithmique / Algorithm Mastery** (HTML/CSS/JS, Minimax, Harvard CS50x)
5. **Plateforme de Conférence d'Affaires / Business Conference Platform** (JS Vanilla, Bootstrap, Harvard CS50x)
6. **Interface de Documentation Technique / Technical Documentation Interface** (HTML5, CSS3, JS, freeCodeCamp)

---

### 2.8 MongoDB Entities (Active & Planned)

#### `TestMessage` (Active — DB Verification & Tests)
**File:** `nuxt-app/server/database/models/test-message.ts`  
**Status:** ✅ Active (used in backend unit & integration test suites)

```typescript
const TestMessageSchema = new mongoose.Schema({
  message: { type: String, required: true },
  createdAt: { type: Date, default: Date.now }
})
```

#### `ContactMessage` (Planned — Future Contact Feature)
**Collection:** `contactMessages`  
**Purpose:** Contact form submissions tracking when `pages/contact.vue` and `POST /api/contact` are enabled  
**Status:** 📋 Planned

```typescript
interface ContactMessage {
  _id: ObjectId
  senderName: string                    // 2-100 chars
  senderEmail: string                   // RFC 5322 format
  subject: string                       // 3-200 chars
  message: string                       // 10-5000 chars
  status: "new" | "read" | "responded"
  rateLimit?: {
    senderIp: string
    timestamp: Date
  }
  response?: {
    respondedAt: Date
    respondedBy?: string
    responseMessage?: string
  }
  metadata?: {
    userAgent?: string
    referer?: string
  }
  createdAt: Date
  updatedAt: Date
}
```

---

## 3. Data Relationships & Projections

```
site-content.ts (Single Source of Truth)
 ├── getGlobalConfig()            ──► /api/config               ──► configStore               ──► NavBar, Print Header
 ├── getHeroData(locale)          ──► /api/hero                 ──► heroStore                 ──► HeroBig, Print Header
 ├── getIntroText(locale)         ──► /api/intro-text           ──► introStore                ──► HomeIntro
 ├── getResumeIntroText(locale)   ──► /api/resume-intro-text    ──► resumeIntroStore          ──► Resume Intro
 ├── getResumePrintProfileText()  ──► /api/resume-print-profile ──► resumePrintProfileStore   ──► Print Profile
 ├── getLanguageContent(locale)   ──► /api/lang-content         ──► languageContentStore      ──► Resume + getPrintLanguages()
 ├── getExperiences(locale)       ──► /api/experience           ──► experienceStore           ──► Resume + getPrintExperiences()
 ├── getSkills(locale)            ──► /api/skills               ──► skillsStore               ──► Resume + getPrintSkills()
 ├── getEducations(locale)        ──► /api/educations           ──► educationsStore           ──► Resume + getPrintEducations()
 └── getProjects(locale)          ──► /api/projects             ──► projectsStore             ──► Portfolio

constants/ui-labels.ts
 └── { fr, en } static UI dictionaries ──► NavBar, Footer, Home, Resume, Print sections

MongoDB (Mongoose)
 ├── TestMessage (active: DB connection & integration tests)
 └── ContactMessage (planned: future POST /api/contact)
```

### Print Projection Strategy (`/resume-print-version`)
Print filtering and shaping happen at the **data & store layer**, never inside Vue template markup:
- `experienceStore.getPrintExperiences(locale)`: filters `displayOnPrint === true`, strips `companyLogoSrc`, exposes `jobMissionsShort`.
- `skillsStore.getPrintSkills(locale)`: filters categories and items by `displayOnPrint === true`, omits empty categories.
- `educationsStore.getPrintEducations(locale)`: filters `displayOnPrint === true`, keeps only `{ title, issuer, year }` in a unified degrees + certifications list.
- `languageContentStore.getPrintLanguages(locale)`: maps `{ name, level }` without digital flag icons.
- `resumePrintProfileStore.getPrintProfileText(locale)`: provides a compact A4-calibrated profile summary.

---

## 4. Database Indexes (For Active & Future MongoDB Collections)

```typescript
// TestMessages / ContactMessages (when Contact API is implemented)
db.contactMessages.createIndex({ createdAt: -1 })
db.contactMessages.createIndex({ status: 1, createdAt: -1 })
db.contactMessages.createIndex({ senderEmail: 1 })

// Optional future editorial collections (if migrated from site-content.ts)
db.experiences.createIndex({ profileId: 1, order: 1 })
db.skills.createIndex({ profileId: 1, order: 1 })
db.educations.createIndex({ profileId: 1, year: -1 })
db.projects.createIndex({ profileId: 1, order: 1 })
```

---

## 5. Data Flow & Evolution Roadmap

### Phase 1: Consolidation & Bilingual API/Store Pipeline — ✅ DONE
All editorial content (previously split between components and `site-content.ts`) is centralized in `nuxt-app/server/database/site-content.ts`, exposed via 10 Nitro `GET /api/*` endpoints with `?locale=fr|en`, and consumed through Pinia `dataByLocale` caches.

| Domain | Source (`site-content.ts`) | API Route | Pinia Store | Status |
|--------|---------------------------|-----------|-------------|--------|
| Global Config | `getGlobalConfig` | `/api/config` | `configStore` (Composition) | ✅ Done |
| Hero / Identity | `getHeroData` | `/api/hero` | `heroStore` (Composition) | ✅ Done |
| Home Intro | `getIntroText` | `/api/intro-text` | `introStore` (Options) | ✅ Done |
| Resume Intro | `getResumeIntroText` | `/api/resume-intro-text` | `resumeIntroStore` (Options) | ✅ Done |
| Print Profile | `getResumePrintProfileText` | `/api/resume-print-profile` | `resumePrintProfileStore` (Options) | ✅ Done |
| Languages | `getLanguageContent` | `/api/lang-content` | `languageContentStore` (Options) | ✅ Done |
| Experiences | `getExperiences` | `/api/experience` | `experienceStore` (Composition) | ✅ Done |
| Skills | `getSkills` | `/api/skills` | `skillsStore` (Composition) | ✅ Done |
| Educations | `getEducations` | `/api/educations` | `educationsStore` (Composition) | ✅ Done |
| Projects | `getProjects` | `/api/projects` | `projectsStore` (Composition) | ✅ Done |

### Phase 2: Dynamic Features in MongoDB — 📋 Planned
Introduce real persistence where dynamic user input requires it (starting with `ContactMessage` for `/contact`).

### Phase 3: Editorial MongoDB Migration & Admin Back-Office — ⏸️ Optional / Deferred
Moving `site-content.ts` entities into MongoDB collections with a full CRUD back-office remains intentionally deferred. Because this is a personal website, maintaining typed, Git-versioned data in `site-content.ts` provides a better maintenance-to-value ratio while keeping clean API/store boundaries for a future migration if ever needed.

---

## 6. Data Validation & Sanitization

### Current Content Safeguards
- Content in `site-content.ts` is author-controlled and TypeScript-checked.
- HTML strings (`jobMissions`, `jobMissionsShort`, `introText`, `desc`) rendered via `v-html` are safe today because they are static/author-authored; if any field moves to user or database input later, server-side/client-side HTML sanitization (e.g., DOMPurify) is required (tracked in `docs/audit-performance-securite.md`).

### Future Contact Form Validation Rules
- `senderName`: Required, 2–100 chars
- `senderEmail`: Valid RFC 5322 email
- `subject`: Required, 3–200 chars
- `message`: Required, 10–5000 chars
- **Anti-Spam:** Rate limit per IP + XSS sanitization on all inputs

---

## 7. Actual API Response Examples

All current `GET` content routes return the resolved localized array or object directly (no `{ status, data }` wrapper).

### `GET /api/skills?locale=en`
```json
[
  {
    "title": "Project Management",
    "icon": "mdi:clipboard-check",
    "displayOnPrint": true,
    "items": [
      { "icon": "mdi:jira", "label": "Jira", "displayOnPrint": true },
      { "icon": "bi:kanban-fill", "label": "Agile / Kanban & Scrum", "displayOnPrint": true }
    ]
  }
]
```

### `GET /api/educations?locale=fr`
```json
[
  {
    "educationLogoSrc": "/img/resume/educations/harvard-university-logo-0.png",
    "year": "2025",
    "displayOnPrint": true,
    "certificationLink": "https://certificates.cs50.io/eed08f81-a764-4e60-b861-87bb616aacff.pdf?size=letter",
    "title": "CS50P - Introduction à la Programmation avec Python",
    "issuer": "Université Harvard"
  }
]
```

### `GET /api/config`
```json
{
  "ownerName": "Dylan Tettarasar",
  "phone": "+33 6 51 21 48 06",
  "venue": "Rambouillet, France",
  "website": "https://dylan-tettarasar.dev",
  "availability": {
    "fr": "Disponible immédiatement",
    "en": "Available immediately"
  },
  "transport": {
    "fr": "Permis B, véhicule personnel - Métros/RER : Paris & IDF",
    "en": "Driving license B, personal vehicle - Metro/RER : Paris & IDF"
  }
}
```

---

## 8. Change Log

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-02-28 | Initial data model documentation | Dylan Tettarasar |
| 2.0 | 2026-11-30 | Updated Current State to reflect full consolidation into `site-content.ts` (Skills, Educations, Projects, Config, Hero, Print projections), i18n FR/EN contracts, actual API payloads, `TestMessage`, and pragmatic rationale for deferring editorial MongoDB/back-office | Dylan Tettarasar |

---

## 9. Related Documents
- [PRD.md](PRD.md) - Product requirements
- [ARCHITECTURE.md](ARCHITECTURE.md) - Technical implementation
- [BACKLOG.md](BACKLOG.md) - Implementation roadmap
- [audit-performance-securite.md](../audit-performance-securite.md) - Security & quality audit
- Site Content: [`nuxt-app/server/database/site-content.ts`](../../nuxt-app/server/database/site-content.ts)
- UI Labels: [`nuxt-app/constants/ui-labels.ts`](../../nuxt-app/constants/ui-labels.ts)
