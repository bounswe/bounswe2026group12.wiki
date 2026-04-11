# D6. Milestone Review

## D6.1 Project Status

### Summary and Decisions

The **Cross-Generational Recipe & Food Heritage Platform (Genipe)** MVP was delivered on April 7, 2026, covering Milestones 1–3. The platform enables users to browse, create, and edit recipes and stories with region-based search and recipe-story linking. All three client surfaces (web, mobile, backend API) are functional and deployed.

**Key decisions made during MVP:**
- Adopted a monorepo structure with `app/backend`, `app/frontend`, `app/mobile`
- Backend deployed on Vultr VPS with Docker (PostgreSQL), frontend on Vercel, mobile via Expo/EAS
- Used Django REST Framework with JWT authentication for the API
- React (Vite) for web frontend, React Native (Expo) for mobile
- GitHub Actions for CI/CD (web deployment workflow)
- Domain configured at genipe.app with Nginx + SSL

### Summary of Feedback and Reflections

**Demo Feedback (from instructor):**

The application in its current state resembles a recipe-sharing platform, but the actual vision should be a much broader **cultural sharing platform**. Recipes should not be the goal themselves — they should be a vehicle for transmitting culture.

Key feedback points:
1. **Lack of cultural focus:** The entire interface, including the home page, should shift away from a recipe-search focus and prioritize cultural discovery. When users first open the app, they should encounter a cultural experience, not a food app.
2. **Thematic filtering by life events:** The platform needs a stronger filtering and discovery system based on life events (Easter, holidays, births, funerals, Oktoberfest, etc.) and cultural/religious occasions. These filters should surface not only recipes but also the stories (stories) tied to those events — so that every recipe is presented together with its cultural context.
3. **Broader target audience:** The current perception positions content creators as primarily elderly users. The platform should appeal to a wide audience on both the creator and consumer sides — people of all ages and cultural backgrounds should be able to see themselves in this space.

*Example scenarios the instructor highlighted:* Birthday cake in America (using vinegar + milk as a buttermilk substitute), halva at funerals in Turkey, Oktoberfest foods in Germany, carne asada at Latin birthday celebrations, kangaroo meat in Australia — these culture-food connections should be the platform's main theme.

**Technical reflections:**
- Integration between frontend and backend surfaced several payload format mismatches (issues #279, #282, #277) which were resolved in the final sprint before demo
- Mobile app successfully connected to production API in the last week before demo
- Demo rehearsal (#173) helped identify 6+ frontend bugs that were fixed pre-demo
- Region seeding and ingredient/unit data migrations were critical for a functional demo

**Next steps (planned changes for Milestones 4–6):**
- Redesign the home page: event/culture-based discovery flow instead of recipe listings
- Introduce a "Cultural Event" model — recipes and stories can be linked to an event
- Expand the filtering system: life events, religious occasions, seasonal celebrations
- Make stories more prominent — recipes should be presented within stories (not the other way around)
- Revise UI/UX to appeal to all age groups

## D6.2 Deliverables

| # | Deliverable | Status | Notes |
|---|------------|--------|-------|
| 1 | User Authentication (Register/Login/Logout) | Complete | JWT-based, all three clients |
| 2 | Recipe CRUD (Create/Read/Update) | Complete | With image/video upload support |
| 3 | Story CRUD (Create/Read/Update) | Complete | With recipe linking |
| 4 | Search & Filter API | Complete | Keyword + region + language filters |
| 5 | Ingredient/Unit Management | Complete | Predefined DB + custom submission |
| 6 | Web Frontend (React) | Complete | All M1-3 pages functional |
| 7 | Mobile App (React Native) | Complete | Full feature parity with web |
| 8 | Backend API | Complete | 20+ endpoints, JWT-protected |
| 9 | Deployment (genipe.app) | Complete | Vultr VPS + Vercel |
| 10 | CI/CD Pipeline | Complete | GitHub Actions for web deploy |
| 11 | Test Suite | Complete | 76 backend + 182 frontend tests |

### Reflection

All planned MVP deliverables were completed. The main technical challenge was frontend-backend integration, where differing assumptions about payload formats caused multiple bugs in the final sprint. These were systematically tracked as issues and resolved. The mobile team delivered extensive functionality independently and connected to production API shortly before demo.

However, the most significant takeaway from the demo was the instructor's feedback regarding **product direction**: the current implementation focuses too heavily on recipes as the primary content type, whereas the platform's identity should be built around **cultural heritage and traditions**, with recipes serving as one medium among others. This feedback will fundamentally reshape the UI/UX and data model priorities for Milestones 4–6, shifting from "find a recipe" to "explore a culture/event and discover its food traditions."

## D6.3 Requirements Addressed

| Req ID | Requirement | Status |
|--------|------------|--------|
| 3.0.1–3.0.2 | Guest access / public browsing | Addressed |
| 3.1.1–3.1.4 | User authentication (register, login, logout, session) | Addressed |
| 3.2.1–3.2.5 | Ingredient database & selection UI | Addressed |
| 3.2.6–3.2.11 | Recipe creation, publishing, detail view | Addressed |
| 3.3.1–3.3.9 | Search & discovery (keyword, region filter, results) | Addressed |
| 3.5.1–3.5.6 | Stories (create, link recipe, detail view, publish) | Addressed |
| 3.6.1–3.6.8 | Recipe editing (author-only, pre-populated form, persist) | Addressed |
| 3.7.1–3.7.6 | Unit database & measurement selection | Addressed |

**Not addressed (post-MVP):** Q&A/comments (3.4), notifications, messaging, ingredient substitution, unit conversion, shopping list, accessibility enhancements.

## D6.4 Testing

### D6.4.1 Test Plan & Strategy

**Backend (Django):** Integration tests using Django's `APITestCase` with a test database. Each app module (users, recipes, stories, search) has dedicated test files covering CRUD operations, validation, permissions, and edge cases.

**Frontend (React/Jest):** Unit and integration tests using Jest + React Testing Library. Tests cover components (pages, forms, navigation), service layers (API calls), and auth context. All tests mock the API layer to isolate frontend logic.

**Mobile (React Native):** Manual testing against production API. No automated test suite at MVP stage.

**Strategy:**
- Backend tests run on every PR via CI
- Frontend tests validate component rendering, user interactions, and API integration patterns
- Bug regression: each bug fix includes verification that the original issue is resolved

### D6.4.2 Test Execution Reports

- **Backend API:** 76 test methods across 4 modules (users: 27, recipes: 21, stories: 17, search: 11)
- **Web App:** 182 test cases across 24 test files
- **Mobile App:** Manual testing (no automated report)

### D6.4.3 Impact Analysis

**Coverage:**
- Backend: Authentication endpoints, recipe CRUD with permissions, story lifecycle, search with filters — all critical paths covered
- Frontend: All pages tested (auth, recipe list/detail/create/edit, story list/detail/create/edit, search, routing, 404)

**Bug Detection:**
1. Frontend-backend payload format mismatches caught during integration testing (#279, #282, #277)
2. Authorization check bugs (integer vs string author ID comparison) caught during demo rehearsal (#322)

**Readiness:**
- Core functionality is stable and deployed at genipe.app
- 1 open bug remaining (#322: story edit authorization — fix merged post-demo)
- All other tracked bugs resolved

## D6.5 Planning and Team Process

### Description

The team used a milestone-based planning approach:
- **Milestone 1 (Foundation):** Authentication, public routing, initial setup
- **Milestone 2 (Core Features):** Recipe CRUD, ingredient/unit management, media uploads
- **Milestone 3 (Discovery):** Search, stories, recipe-story linking

Work was divided into backend and frontend subgroups. Issues were created from milestone task breakdowns (#140, #142, #167) and assigned to subgroup members. A Responsibility Assignment Matrix was documented (#266).

### Evaluation

**Strengths:**
- Clear milestone decomposition with issue tracking
- Effective bug triage in final sprint (11+ bugs found and fixed in 2 days)
- Mobile app achieved near-feature-parity with web independently
- Backend API was stable; most bugs were frontend payload formatting issues

**Areas for improvement:**
- **Product vision alignment:** The platform was built with a recipe-first approach, but instructor feedback made clear that cultural events and traditions should be the primary entry point, with recipes as supporting content. This conceptual shift was not reflected in our initial milestone planning.
- Frontend-backend contract/schema alignment could have been established earlier
- Integration testing between layers should start sooner (not just before demo)
- Mobile automated testing should be added for Milestone 4+
- UI/UX needs to be redesigned around cultural discovery rather than recipe browsing

### Links

- **Repository:** https://github.com/bounswe/bounswe2026group12
- **Deployed App:** https://genipe.app
- **Wiki:** https://github.com/bounswe/bounswe2026group12/wiki

---

# D7. Individual Contributions

## Ahmet Akdağ (Backend + DevOps)

**Responsibilities:**
- Backend API development (Django REST Framework)
- DevOps: server setup, domain configuration, deployment pipelines
- Bug triage and frontend integration support

**Main Contributions:**
- Implemented core backend API: auth schema, recipe CRUD, story API, search & filter, media storage
- Set up deployment infrastructure (Vultr VPS, Nginx, SSL, genipe.app domain)
- Created GitHub Actions workflow for web app deployment
- Wrote backend API tests (auth + recipe endpoints)
- Seeded database with regions, ingredients, and units via data migrations
- Identified and tracked 11+ frontend bugs during integration testing
- Added image field to Story model (#307)

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #148](https://github.com/bounswe/bounswe2026group12/issues/148): Implemented search & filter API with keyword, region, and language support
- [Issue #156](https://github.com/bounswe/bounswe2026group12/issues/156): Built recipe creation API with nested ingredients and publish actions
- [Issue #195](https://github.com/bounswe/bounswe2026group12/issues/195): Configured domain (genipe.app) with Nginx and SSL on Vultr

Non-Code-Related:
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal
- [Issue #110](https://github.com/bounswe/bounswe2026group12/issues/110): Decided on Git conventions as a team
- [Issue #14](https://github.com/bounswe/bounswe2026group12/issues/14): Created issue template for the project

**Pull Requests:**
- [PR #268](https://github.com/bounswe/bounswe2026group12/pull/268): Backend initial setup (Django project structure, auth schema, PostgreSQL)
- [PR #269](https://github.com/bounswe/bounswe2026group12/pull/269): Media storage configuration for recipe images/videos
- [PR #271](https://github.com/bounswe/bounswe2026group12/pull/271): Recipe CRUD, edit authorization, Q&A toggle
- [PR #273](https://github.com/bounswe/bounswe2026group12/pull/273): Unit tests for auth and recipe API endpoints
- [PR #274](https://github.com/bounswe/bounswe2026group12/pull/274): Search, stories, and API tests for Milestone 3
- [PR #283](https://github.com/bounswe/bounswe2026group12/pull/283): Data migration to seed 31 world cuisine regions
- [PR #287](https://github.com/bounswe/bounswe2026group12/pull/287): GitHub Actions workflow for web app deployment
- [PR #312](https://github.com/bounswe/bounswe2026group12/pull/312): Add image field to Story model

**Tests:**
- Backend auth tests (27 test methods) — `app/backend/apps/users/tests.py`
- Backend recipe tests (21 test methods) — `app/backend/apps/recipes/tests.py`
- Backend story tests (17 test methods) — `app/backend/apps/stories/tests.py`
- Backend search tests (11 test methods) — `app/backend/apps/search/tests.py`

**Additional Information:**
- Acted as integration point between frontend and backend teams, triaging and creating bug issues for format mismatches
- Set up production database and server infrastructure that all teams deployed against

---

## Eren Can Özkaya (Frontend Web)

**Responsibilities:**
- Web frontend development (React + Vite)
- Implementing all web UI pages for Milestones 1–3
- Bug fixes for frontend-backend integration

**Main Contributions:**
- Built entire web frontend from initial setup through all three milestones
- Implemented auth flows, recipe CRUD pages, story pages, search UI
- Added multi-filter search with ingredient, meal type, and active filter chips
- Fixed multiple integration bugs (author display, image rendering, region names)
- Implemented story edit with ownership guard and recipe linking

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #194](https://github.com/bounswe/bounswe2026group12/issues/194): Created initial web frontend setup
- [Issue #152](https://github.com/bounswe/bounswe2026group12/issues/152): Built search UI with filters and results display
- [Issue #170](https://github.com/bounswe/bounswe2026group12/issues/170): Created story creation UI with recipe linking

Non-Code-Related:
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal
- [Issue #176](https://github.com/bounswe/bounswe2026group12/issues/176): Note taking and lab report wiki page
- [Issue #142](https://github.com/bounswe/bounswe2026group12/issues/142): Turned Milestone 3 tasks into issues

**Pull Requests:**
- [PR #200](https://github.com/bounswe/bounswe2026group12/pull/200): Milestone 1 — initial web setup (routing, auth pages)
- [PR #201](https://github.com/bounswe/bounswe2026group12/pull/201): Milestone 2 — core recipe features (create, detail, edit)
- [PR #228](https://github.com/bounswe/bounswe2026group12/pull/228): Milestone 3 — search UI and stories
- [PR #253](https://github.com/bounswe/bounswe2026group12/pull/253): Milestone 1-3 frontend initial UI implementation
- [PR #288](https://github.com/bounswe/bounswe2026group12/pull/288): MVP milestone 1-3 — auth persist, search filters, listing pages, story edit, uploads, 404
- [PR #304](https://github.com/bounswe/bounswe2026group12/pull/304): Fix region name display on recipe list cards
- [PR #316](https://github.com/bounswe/bounswe2026group12/pull/316): Fix recipe thumbnail upload field name
- [PR #323](https://github.com/bounswe/bounswe2026group12/pull/323): Fix story edit authorization check

**Tests:**
- 182 frontend test cases across 24 test files covering all pages and services

**Additional Information:**
- Delivered the largest volume of commits (106) across the MVP period
- Rapidly fixed post-integration bugs enabling successful demo

---

## Mustafa Ocak (Frontend Mobile + DevOps)

**Responsibilities:**
- Mobile app development (React Native + Expo)
- Mobile CI/CD setup (EAS Build)
- DevOps contributions

**Main Contributions:**
- Built entire mobile app from initialization through all MVP features
- Implemented auth flows, recipe CRUD, story CRUD, search, navigation
- Connected mobile app to production API (genipe.app)
- Set up EAS Build CI for APK generation
- Fixed multiple mobile bugs (ingredient persistence, story edit, author detection)

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #192](https://github.com/bounswe/bounswe2026group12/issues/192): Created initial mobile app setup with React Navigation
- [Issue #158](https://github.com/bounswe/bounswe2026group12/issues/158): Implemented recipe creation UI (mobile side)
- [Issue #170](https://github.com/bounswe/bounswe2026group12/issues/170): Created story creation UI (mobile side)

Non-Code-Related:
- [Issue #140](https://github.com/bounswe/bounswe2026group12/issues/140): Turned Milestone 1 tasks into issues
- [Issue #266](https://github.com/bounswe/bounswe2026group12/issues/266): Created the Responsibility Assignment Matrix
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #199](https://github.com/bounswe/bounswe2026group12/pull/199): Initialize Expo app with React Navigation
- [PR #236](https://github.com/bounswe/bounswe2026group12/pull/236): Full recipe creation form with video picker
- [PR #246](https://github.com/bounswe/bounswe2026group12/pull/246): Story creation form with validation
- [PR #255](https://github.com/bounswe/bounswe2026group12/pull/255): Bottom tabs and feed/share/profile screens
- [PR #256](https://github.com/bounswe/bounswe2026group12/pull/256): CI — build APK on main via EAS
- [PR #303](https://github.com/bounswe/bounswe2026group12/pull/303): Connect app to production API
- [PR #306](https://github.com/bounswe/bounswe2026group12/pull/306): Fix recipe ingredient persistence on edit
- [PR #314](https://github.com/bounswe/bounswe2026group12/pull/314): Support story images and search improvements

**Tests:**
- Manual testing against production API (no automated mobile test suite)

**Additional Information:**
- Highest PR count (39 merged) — delivered mobile features incrementally with small, focused PRs
- Coordinated mobile-backend integration independently

---

## Mustafa Çağan İslam (Frontend Web + DevOps)

**Responsibilities:**
- Frontend web development and bug fixing
- Backend data seeding (ingredients, units)
- Frontend-backend integration bug fixes

**Main Contributions:**
- Fixed critical frontend-backend integration bugs (payload format, search display, author name)
- Created data migration to seed approved ingredients and units
- Fixed story card thumbnail display
- Improved login/register error messages

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #279](https://github.com/bounswe/bounswe2026group12/issues/279): Fixed recipe creation 400 error — frontend payload format mismatch
- [Issue #282](https://github.com/bounswe/bounswe2026group12/issues/282): Fixed search results not rendering due to response format mismatch
- [Issue #276](https://github.com/bounswe/bounswe2026group12/issues/276): Seeded ingredients and units to fix empty dropdowns

Non-Code-Related:
- [Issue #198](https://github.com/bounswe/bounswe2026group12/issues/198): Created wiki page of the demo plan
- [Issue #176](https://github.com/bounswe/bounswe2026group12/issues/176): Note taking and lab report wiki page
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #284](https://github.com/bounswe/bounswe2026group12/pull/284): Fix recipe creation payload format
- [PR #285](https://github.com/bounswe/bounswe2026group12/pull/285): Fix search page display
- [PR #286](https://github.com/bounswe/bounswe2026group12/pull/286): Fix story author name display
- [PR #290](https://github.com/bounswe/bounswe2026group12/pull/290): Fix recipe detail/edit page field assumptions
- [PR #292](https://github.com/bounswe/bounswe2026group12/pull/292): Seed approved ingredients and units via data migration
- [PR #300](https://github.com/bounswe/bounswe2026group12/pull/300): User-friendly error messages on auth forms
- [PR #313](https://github.com/bounswe/bounswe2026group12/pull/313): Fix story list card thumbnail field

**Tests:**
- Verified bug fixes against production API

**Additional Information:**
- Key role in stabilizing the frontend-backend integration in the final sprint before demo

---

## Dağlar Tekşen (Frontend Web)

**Responsibilities:**
- Frontend web development
- Search and filter UI implementation
- Mock data layer for frontend development

**Main Contributions:**
- Implemented search filters UI with region dropdown
- Built mock data layer for frontend development without backend
- Fixed user session persistence on page refresh
- Contributed to recipe API test writing

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #152](https://github.com/bounswe/bounswe2026group12/issues/152): Created search UI (web side)
- [Issue #175](https://github.com/bounswe/bounswe2026group12/issues/175): Wrote API tests for recipe endpoints
- [Issue #194](https://github.com/bounswe/bounswe2026group12/issues/194): Created initial web frontend setup

Non-Code-Related:
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #257](https://github.com/bounswe/bounswe2026group12/pull/257): Fix — restore user from /api/users/me/ on page refresh
- [PR #258](https://github.com/bounswe/bounswe2026group12/pull/258): Region dropdown implementation
- [PR #259](https://github.com/bounswe/bounswe2026group12/pull/259): Search filters
- [PR #261](https://github.com/bounswe/bounswe2026group12/pull/261): Mock data layer for development without backend

**Tests:**
- Contributed to frontend component tests

---

## Ufuk Altunbulak (Backend)

**Responsibilities:**
- Backend API development
- Code review and backend feature support

**Main Contributions:**
- Contributed to backend API development across all milestone features
- Assigned to all core backend issues (auth, recipes, stories, search)

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #149](https://github.com/bounswe/bounswe2026group12/issues/149): Auth database schema creation
- [Issue #156](https://github.com/bounswe/bounswe2026group12/issues/156): Recipe creation API
- [Issue #169](https://github.com/bounswe/bounswe2026group12/issues/169): Story API implementation

**Pull Requests:**
- Contributed to backend PRs through code review and pair programming

---

## Ahmet Ayberk Durak (Backend)

**Responsibilities:**
- Backend API development
- Lookup APIs and custom submission endpoints

**Main Contributions:**
- Implemented approved lookup APIs for recipe forms (ingredients, units, regions)
- Built custom submission API for user-proposed ingredients/units
- Contributed to all core backend features

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #143](https://github.com/bounswe/bounswe2026group12/issues/143): Implemented lookup APIs for approved ingredients/units
- [Issue #144](https://github.com/bounswe/bounswe2026group12/issues/144): Built custom submission API
- [Issue #161](https://github.com/bounswe/bounswe2026group12/issues/161): Edit API & authorization

Non-Code-Related:
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #270](https://github.com/bounswe/bounswe2026group12/pull/270): Add approved lookup APIs for recipe forms
- [PR #272](https://github.com/bounswe/bounswe2026group12/pull/272): Custom submission API

---

## Emirhan Şimşek (Backend + DevOps)

**Responsibilities:**
- Backend API development
- DevOps support
- Test database seeding

**Main Contributions:**
- Contributed to all core backend API features
- Published backend development plan wiki page
- Participated in test database seed setup

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #178](https://github.com/bounswe/bounswe2026group12/issues/178): Set up test database seed script
- [Issue #180](https://github.com/bounswe/bounswe2026group12/issues/180): Set up first backend branch and publish plan wiki page
- [Issue #157](https://github.com/bounswe/bounswe2026group12/issues/157): Endpoint protection implementation

Non-Code-Related:
- [Issue #197](https://github.com/bounswe/bounswe2026group12/issues/197): RAM template creation
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #129](https://github.com/bounswe/bounswe2026group12/pull/129): Emirhan button with Istanbul weather API (stub app)
- Contributed to backend PRs through collaboration

---

## Uygar Apan (Backend)

**Responsibilities:**
- Backend API development
- Authentication and endpoint protection implementation
- Test infrastructure

**Main Contributions:**
- Initialized Django project structure for auth schema
- Implemented auth API endpoints (register, login, logout)
- Built endpoint protection middleware (JWT verification)
- Implemented public endpoints for unauthenticated access
- Created test database seed script
- Fixed linked recipe navigation bug

**Significant Issues (Top 3 per category):**

Code-Related:
- [Issue #149](https://github.com/bounswe/bounswe2026group12/issues/149): Created auth database schema
- [Issue #151](https://github.com/bounswe/bounswe2026group12/issues/151): Implemented auth API endpoints
- [Issue #157](https://github.com/bounswe/bounswe2026group12/issues/157): Implemented endpoint protection

Non-Code-Related:
- [Issue #142](https://github.com/bounswe/bounswe2026group12/issues/142): Turned Milestone 3 tasks into issues
- [Issue #198](https://github.com/bounswe/bounswe2026group12/issues/198): Created wiki page of the demo plan
- [Issue #173](https://github.com/bounswe/bounswe2026group12/issues/173): MVP demo preparation & rehearsal

**Pull Requests:**
- [PR #233](https://github.com/bounswe/bounswe2026group12/pull/233): Initialize Django project structure for auth schema
- [PR #235](https://github.com/bounswe/bounswe2026group12/pull/235): Implement auth API endpoints
- [PR #242](https://github.com/bounswe/bounswe2026group12/pull/242): Public endpoints implementation
- [PR #249](https://github.com/bounswe/bounswe2026group12/pull/249): Backend endpoint protection (JWT middleware)
- [PR #250](https://github.com/bounswe/bounswe2026group12/pull/250): Test database seed script

**Tests:**
 
**Additional Information:**
- Foundation work on auth and security enabled all subsequent backend features
