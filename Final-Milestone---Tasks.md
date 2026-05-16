# Final Roadmap & Checklist (Due May 14, 2026)

> **Guiding principle — Culture First.** Every item below ships the platform's cultural identity alongside functional completion. Team labels follow the current split: `[Backend]`, `[Web]`, `[Mobile]`, `[DevOps]`, `[Content]`. Items may carry multiple team labels; the owning team distributes internally.
> 

## Milestone 4: Social, Interaction & Personalization

### Q&A and Comments

- [ ]  **Comment/Question schema & API:** Create the Comment table (ID, RecipeID, AuthorID, ParentCommentID, Body, Type) with POST/GET endpoints that enforce the recipe's Q&A-enabled flag (3.4.1). `[Backend]`
- [ ]  **Comment UI (web):** Build the Q&A panel on the recipe detail page with post/reply/threaded display (3.4.1). `[Web]`
- [ ]  **Comment UI (mobile):** Build the mobile Q&A screen mirroring the web layout (3.4.1). `[Mobile]`
- [ ]  **Creator notification on new question:** Push + in-app notification to the recipe author when a new question is posted (3.4.2). `[Backend, Web, Mobile]`
- [ ]  **Reply notification to asker:** Push + in-app notification when a user's question receives a reply (3.4.3). `[Backend, Web, Mobile]`
- [ ]  **Helpful / upvote backend:** Vote model + aggregation endpoint; one vote per user per reply (3.4.4). `[Backend]`
- [ ]  **Helpful / upvote UI:** Vote buttons with optimistic updates on web and mobile (3.4.4). `[Web, Mobile]`

### Messaging

- [ ]  **Messaging data model & API:** 1–1 thread model with read state, paging, and last-message index (3.4.5). `[Backend]`
- [ ]  **Contact-author button & message screen (web):** Entry point on the recipe page and the conversation screen (3.4.5). `[Web]`
- [ ]  **Contact-author button & message screen (mobile):** Equivalent mobile flow with push notifications on new message (3.4.5). `[Mobile]`
- [ ]  **Contactability toggle:** User setting + server-side enforcement that respects the author's preference (3.4.6). `[Backend, Web, Mobile]`

### Personalization & Cultural Entry Points

- [ ]  **Cultural onboarding schema:** Extend the user profile with cultural interests, regional ties, religious preferences, and event interests (D.5.1). `[Backend]`
- [ ]  **Cultural onboarding UI (web + mobile):** Multi-step onboarding flow collecting the above preferences during registration (D.5.1). `[Web, Mobile]`
- [ ]  **Preference-driven personalization:** Feed, Explore, map discovery, and recommendations consume the onboarding profile (D.5.2). `[Backend, Web, Mobile]`
- [ ]  **Rich filter API:** Search/discovery endpoints accept positive/negative filters across culture, event, diet, and ingredient axes (D.6). `[Backend]`
- [ ]  **Rich filter UI (web + mobile):** Chip-based include/exclude filter panel combinable with existing region filter (D.6). `[Web, Mobile]`
- [ ]  **Daily cultural content backend:** Service that assembles daily facts, quizzes, and calendar/holiday-themed items personalized to the profile (D.7). `[Backend, Content]`
- [ ]  **Daily cultural content UI:** Home-feed module rendering the daily content on web and mobile (D.7). `[Web, Mobile]`
- [ ]  **Profile navigation from cards:** Post and story cards link to the author's profile across web and mobile (D.9). `[Web, Mobile]`

---

## Milestone 5: Advanced Recipe Features & Cultural Discovery

### Ingredient Substitution

- [ ]  **Ingredient hierarchy model:** Data model capturing flavor, texture, and chemical property relationships (3.6.9). `[Backend]`
- [ ]  **Substitution seed data:** Culturally grounded seed set for the hierarchy (3.6.9). `[Content, Backend]`
- [ ]  **Substitution suggestion API:** Endpoint that returns categorized alternatives for a given ingredient (3.6.10, 3.6.11). `[Backend]`
- [ ]  **Substitution UI (web):** "Substitute" flow on the recipe page with labeled match types (e.g., Flavor Match, Texture Match) (3.6.10, 3.6.11). `[Web]`
- [ ]  **Substitution UI (mobile):** Equivalent mobile flow (3.6.10, 3.6.11). `[Mobile]`
- [ ]  **Available-ingredient check-off (web + mobile):** Users can mark which ingredients they already have to isolate what needs substitution (3.6.15). `[Web, Mobile]`
- [ ]  **Dynamic shopping list:** Shopping list updates live as substitutions and check-offs change (3.6.16). `[Backend, Web, Mobile]`

### Unit Conversion

- [ ]  **Conversion engine:** Core engine covering metric / imperial / cup / pinch / spoon and informal units (3.6.5, 3.6.12). `[Backend]`
- [ ]  **Ingredient-specific density table:** Per-ingredient weight/volume mapping (e.g., flour vs. lentils per cup) (3.6.13). `[Backend, Content]`
- [ ]  **Generic `/convert` API:** Public conversion endpoint consumed by web and mobile (3.6.4). `[Backend]`
- [ ]  **Unit toggle UI (web):** Toggle between original and converted measurements on the recipe page (3.6.14). `[Web]`
- [ ]  **Unit toggle UI (mobile):** Same toggle on mobile (3.6.14). `[Mobile]`

### Cultural Discovery

- [ ]  **Story-centric data model:** Stories become the primary unit; recipes are linked supporting elements (D.1.1). `[Backend]`
- [ ]  **Story-centric feed & detail (web + mobile):** Home feed and detail pages lead with stories; recipe detail links to its story and story detail links to its recipes (D.1.1, D.1.2). `[Web, Mobile]`
- [ ]  **Map discovery backend:** Region-tagged content index powering the map view (D.2.1). `[Backend]`
- [ ]  **Map discovery UI (web):** Map-based discovery screen organized by geographic and cultural regions (D.2.1). `[Web]`
- [ ]  **Map discovery UI (mobile):** Equivalent mobile map screen (D.2.1). `[Mobile]`
- [ ]  **Region-adaptive theming:** Visual theme adapts as the user focuses on a region (D.2.2). `[Web, Mobile]`
- [ ]  **Region-specific surfacing:** Map interactions surface region-specific stories and recipes (D.2.3). `[Backend, Web, Mobile]`
- [ ]  **Event-based Explore backend:** Life-event taxonomy (wedding, funeral, graduation, religious holiday, …) and tagging (D.3.1). `[Backend, Content]`
- [ ]  **Event-based Explore UI (web + mobile):** Explore section organized around life events (D.3.1). `[Web, Mobile]`
- [ ]  **Event + cultural context combination:** Event categories combinable with religion/region filters in Explore and search (D.3.2). `[Backend, Web, Mobile]`
- [ ]  **Domain-aware search:** Search backend combines region + event + dietary context so queries like "Balkan wedding dishes" return culturally aligned results (D.4). `[Backend]`
- [ ]  **Realistic mock data seed:** Replace demo-era mock content with culturally grounded seed stories, recipes, and ingredients (D.8.1). `[Content, Backend]`
- [ ]  **Cultural tag moderation:** User-submitted event / region / tradition tags routed through moderator review, aligned with 4.4.2 (D.8.2). `[Backend, Web]`

---

## Milestone 6: Non-Functional Requirements, Polish & Release

### Accessibility

- [ ]  **Typography & contrast audit:** Readable font sizes and WCAG-level contrast across web and mobile (4.1.1). `[Web, Mobile]`
- [ ]  **Keyboard navigation:** Tab order, visible focus ring, and keyboard shortcuts for major interactions (4.1.2). `[Web]`
- [ ]  **Elderly-friendly recipe edit flow:** Large touch targets, plain-language prompts, minimal steps (4.1.3). `[Web, Mobile]`

### Performance

- [ ]  **Search latency (≤ 2 s):** Benchmark and index tuning for search under normal load (4.2.1). `[Backend, DevOps]`
- [ ]  **Dropdown latency (≤ 1 s):** Caching / preloading for ingredient and unit dropdowns (4.2.2). `[Backend, Web, Mobile]`
- [ ]  **Save/update latency (≤ 2 s):** Measure and optimize recipe save/update paths (4.2.3). `[Backend]`

### Data Integrity & Security

- [ ]  **Unique IDs:** ID generation strategy and collision tests for recipes and stories (4.3.1). `[Backend]`
- [ ]  **Recipe↔story referential integrity:** Foreign keys + cascade behavior covered by tests (4.3.2). `[Backend]`
- [ ]  **Server-side edit enforcement audit:** All edit endpoints enforce ownership independent of UI (4.4.1). `[Backend]`
- [ ]  **Moderation queue for user submissions:** Admin UI + workflow for user-submitted ingredients, units, and cultural tags (4.4.2). `[Backend, Web, Content]`
- [ ]  **Auto-save draft & restore:** In-progress edits are auto-saved and offered for restoration on return (4.4.3). `[Backend, Web, Mobile]`

### Release Artifacts

- [ ]  **Signed APK build:** Reproducible signed APK in CI, ready for manual install (D.10.1). `[DevOps, Mobile]`
- [ ]  **Production web deploy:** Production build deployed to the public domain (D.10.1). `[DevOps, Web]`
- [ ]  **`docker-compose.prod.yml`:** Validated, documented production compose file for the backend (D.10.1). `[DevOps, Backend]`
- [ ]  **Release notes & setup docs:** Release notes plus setup/install docs at the repository root (D.10.2). `[DevOps, Content]`

---

## Milestone 7: Testing & Documentation

### Backend / Frontend / Mobile Test Coverage

- [x]  **Backend test gap analysis + new unit tests:** Audit existing app coverage and close gaps. `[Backend]`
- [x]  **Full backend API contract verification:** Contract assertions for every public endpoint. `[Backend]`
- [x]  **Frontend unit-test coverage for all pages and components:** Jest + RTL for every page and reusable widget. `[Web]`
- [x]  **Mobile Jest + React Native Testing Library setup:** Test infrastructure scaffolding. `[Mobile]`
- [x]  **Mobile unit tests across services, utils, components, and a screen:** Broad unit-test sweep. `[Mobile]`
- [x]  **Cross-platform E2E verification:** Full API contract + cross-platform happy-path tests. `[Backend, Web, Mobile]`

### CI / Documentation

- [x]  **Coverage reporting in CI pipeline:** HTML coverage artifact attached to Actions Summary. `[DevOps]`
- [x]  **Automated test runs on every PR:** CI gating job. `[DevOps]`
- [x]  **Test & coverage strategy wiki page:** Document the strategy and results. `[Content, Web, Backend, Mobile]`
- [x]  **Test results report & coverage wiki page:** Publish results. `[Content]`

### Cross-cutting M7 fixes

- [x]  **Moderation 404 fix.** `[Backend]`
- [x]  **Recipe substitute panel crash fix.** `[Web]`
- [x]  **Thread read-status fix.** `[Backend, Web]`
- [x]  **Draft save/publish fix.** `[Backend, Web, Mobile]`
- [x]  **Server-side logout (token blacklist).** `[Backend]`

---

## Milestone 8: Heritage Feature Suite

### Heritage Core

- [x]  **Heritage Group model + API + admin:** Heritage taxonomy backend. `[Backend]`
- [x]  **Heritage badge, Heritage page (web), Heritage screen (mobile).** `[Web, Mobile]`
- [x]  **Heritage Map with region-centric pins, top-region centering, bottom sheet (web + mobile).** `[Web, Mobile]`
- [x]  **HeritageJourneyStep model & API; journey section on heritage pages (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **CulturalFact model & API; "Did You Know?" cards (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **`heritage_status` + EndangeredNote model; amber badge & listing screen/page.** `[Backend, Web, Mobile]`
- [x]  **RecipeCulturalContext model & API; "Beyond the Recipe" fields (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **IngredientRoute model & API; animated polyline map overlay (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **CulturalEvent model & API; cultural calendar screen with lunar-to-Gregorian resolution.** `[Backend, Web, Mobile]`

### Ratings & Map

- [x]  **Rating model & API (1–5 stars); rating UI on recipe detail and cards (web + mobile); rating notification.** `[Backend, Web, Mobile]`
- [x]  **Zoom-to-region: recipe coordinates, region bbox, convenience endpoint, per-recipe pins, unlocated-recipe bar.** `[Backend, Web, Mobile]`
- [x]  **Story lat/lng on model; story pins on region map (web + mobile).** `[Backend, Web, Mobile]`

### Quality

- [x]  **M8 mobile bug hunt (50 bugs found and filed).** `[Mobile, Backend, Web]`
- [x]  **Heritage integration & compatibility testing.** `[Backend, Web, Mobile]`
- [x]  **Heritage demo seed data — groups, journey steps, facts, events, cultural facts catalogue.** `[Content, Backend]`

---

## Milestone 9: Cultural Passport & Polish

### Cultural Passport

- [x]  **CulturalPassport model; GET `/api/users/:username/passport/`; passport cover with calendar-based themes.** `[Backend, Web, Mobile]`
- [x]  **Stamp model; passport action endpoints; "I Tried This" / "Add to My Passport" / "Save to Passport" buttons.** `[Backend, Web, Mobile]`
- [x]  **Quest model; progress tracking; quest list with progress bars and rewards (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **Passport timeline event log; chronological event feed UI (web + mobile).** `[Backend, Web, Mobile]`
- [x]  **Embedded world map showing user's culinary journey (web + mobile).** `[Web, Mobile]`
- [x]  **Cultures tab with culture detail panel (web + mobile).** `[Web, Mobile]`
- [x]  **Passport level and points computation; stats bar and level badge.** `[Backend, Web, Mobile]`

### Public Profile & UX

- [x]  **Public user profile endpoint; `/users/:username` with own vs visitor mode; stamp collection tab.** `[Backend, Web, Mobile]`
- [x]  **Floating cultural prompt balloon with region story modal.** `[Web]`
- [x]  **Animated cultural highlights cards.** `[Web]`
- [x]  **Clickable filter chip panels replacing dropdowns (`aria-pressed` toggle pills).** `[Web]`

### Final Polish

- [x]  **Cross-platform consistency pass.** `[Web, Mobile]`
- [x]  **UX polish — home page redesign, calendar single-month layout, recipe-steps editor.** `[Web, Mobile]`
- [x]  **Last-round testing on signed APK + production web.** `[Mobile, DevOps]`
- [x]  **Mobile Google Maps API key declared in `app.json` (standalone-APK fix).** `[Mobile, DevOps]`

---

## Cross-Cutting: Tech Debt & Fixes (Apr 17 – Apr 24, front-loaded)

- [ ]  **Login flow reliability:** Reproduce demo failures, fix root cause, add regression tests. `[Backend, Web, Mobile]`
- [ ]  **Session / timeout / state management refactor:** Unified auth state across web and mobile. `[Backend, Web, Mobile]`
- [ ]  **Authentication race conditions:** Eliminate race conditions observed during the demo. `[Backend, Web, Mobile]`
- [ ]  **MVP build tag + artifact preservation:** Tag the MVP release commit and archive the build artifact. `[DevOps]`
- [ ]  **On-device APK manual test suite:** Documented pre-release manual test run on real devices. `[Mobile, DevOps]`

---

## Integration, QA & Demo (Week 4: May 8 – 14)

- [ ]  **End-to-end integration test scenarios:** Scripted E2E flows covering M4–M6 happy paths. `[Backend, Web, Mobile]`
- [ ]  **Bug bash + critical fixes:** Team-wide bug bash with triaged fix list. `[Backend, Web, Mobile, DevOps]`
- [ ]  **Final demo flow & rehearsal:** Demo script, slide support, and rehearsal run. `[Content, Web, Mobile]`
- [ ]  **Final Milestone Report:** Final report wiki page summarizing delivery, gaps, and metrics. `[Content]`

---

## Sprint Cadence

| Week | Dates | Primary focus |
|------|-------|---------------|
| 1 | Apr 17 – 23 | Tech debt closure, Cultural Onboarding v2, Q&A foundation, realistic mock data |
| 2 | Apr 24 – 30 | M4 close-out (Q&A + Messaging), Substitution + Unit Conversion, Map Discovery v1 |
| 3 | May 1 – 7 | Event-Based Explore, Domain-Aware Search, Rich Filtering, NFR polish, Daily Cultural Content |
| 4 | May 8 – 14 | APK testing, release build, docker-compose, integration tests, final demo rehearsal |


## Key Deliverable Dates

- [ ]  **Apr 24** — Cultural Onboarding v2 live, Q&A foundation merged, refreshed mock data seeded
- [ ]  **Apr 30** — Milestone 4 closed (Social, Interaction & Personalization)
- [ ]  **May 7** — Milestones 5 & 6 feature complete; cultural discovery surfaces live
- [ ]  **May 12** — Release build ready: signed APK + `docker-compose.prod.yml` + release notes
- [ ]  **May 14** — Final demo