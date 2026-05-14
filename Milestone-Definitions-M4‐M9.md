## Project Summary

CulturalRecipes is a full-stack, cross-platform application that allows users to share, discover, and preserve culturally significant recipes and food stories. The platform features region-based map discovery, cultural heritage journeys, ingredient migration routes, a seasonal and ritual calendar, and a gamified Cultural Passport system. Developed across six milestones (M4–M9) with progressive depth.

**Final Numbers:** 345 merged PRs · 529+ closed issues · 351 code reviews · 3 platforms (backend, web, mobile)

---

## Milestone Roadmap

### Milestone 4 — Core Social Features
**Focus:** Laying the interactive foundation on top of the MVP  
**Issues:** 32 closed

| Area | Features Delivered |
|------|--------------------|
| **Comments & Q&A** | Comment/question schema, Q&A UI on web and mobile, reply threading |
| **Messaging** | Data model & API, contact-author button and message screen (web + mobile), contactability toggle |
| **Notifications** | Notification infrastructure, creator notification on new question, reply notification to asker |
| **Onboarding** | Cultural onboarding schema (dietary, heritage, region preferences), onboarding UI (web + mobile) |
| **Personalization** | Preference-driven personalization, profile navigation from cards |
| **Engagement** | Helpful/upvote backend + UI, daily cultural content backend + UI |
| **Filtering** | Rich filter API, rich filter UI (web + mobile) |

---

### Milestone 5 — Domain-Specific Depth
**Focus:** Features that make the platform uniquely about *cultural* food  
**Issues:** 30 closed

| Area | Features Delivered |
|------|--------------------|
| **Stories** | Story-centric data model, story feed and detail screens (web + mobile) |
| **Map Discovery** | Map backend, map UI on web and mobile, region-specific surfacing |
| **Unit Conversion** | Conversion engine, density tables, generic `/convert` API, unit toggle UI (web + mobile) |
| **Substitution** | Ingredient hierarchy model, substitution seed data, suggestion API, substitution UI (web + mobile) |
| **Shopping List** | Dynamic shopping list, available-ingredient check-off (web + mobile) |
| **Explore** | Event-based explore backend, explore UI (web + mobile), event + cultural context combination |
| **Theming** | Region-adaptive theming with per-region accent palettes |
| **Search & Moderation** | Domain-aware search, cultural tag moderation, realistic mock data seed |

---

### Milestone 6 — Quality, Bug Hunting & Deployment
**Focus:** Full-app bug hunting, accessibility, performance, and production deployment  
**Issues:** 85 closed

| Area | Work Done |
|------|-----------|
| **Bug Hunting** | Full walkthrough on web and mobile, filed and fixed 60+ bugs across all platforms |
| **Web Fixes** | Auth race conditions, 401/refresh-token handling, messaging endpoint fixes, crash fixes (Map, RecipeDetail, StoryEdit, Navbar, Moderation), null guards, pagination, form submit guards |
| **Mobile Fixes** | Palette regression sweep, invisible UI, duplicate submission guards, edit data loss, pagination crashes, httpClient edge cases, keystroke debounce, error feedback gaps |
| **Backend Fixes** | Ingredient check-off persistence, convert API auth, edit enforcement audit, referential integrity, region coordinates seed |
| **Accessibility** | Typography & contrast audit, keyboard navigation, elderly-friendly recipe edit flow |
| **Performance** | Search latency ≤ 2s, dropdown latency ≤ 1s, save/update latency ≤ 2s, unique IDs |
| **Deployment** | Docker Compose production config, signed APK build (EAS), production web deploy, release notes & setup docs |
| **Profile & UX** | Profile editing (backend + web + mobile), bookmark/favorites model + API + UI, saved recipes tab |

---

### Milestone 7 — Testing & Documentation
**Focus:** Comprehensive test coverage across all platforms, CI integration  
**Issues:** 17 closed

| Area | Work Done |
|------|-----------|
| **Backend Tests** | Gap analysis & new unit tests, full API contract verification |
| **Frontend Tests** | Complete missing unit test coverage for all pages and components |
| **Mobile Tests** | Jest + React Native Testing Library infrastructure setup, screen/service/component/utility tests |
| **Integration** | Full API contract + cross-platform E2E verification |
| **CI/CD** | Coverage reporting in CI pipeline, automated test runs on every PR |
| **Documentation** | Test & coverage strategy wiki, test results report & coverage wiki page |
| **Additional Fixes** | Moderation 404 fix, recipe substitute panel crash, thread read status, draft save/publish, server-side logout |

---

### Milestone 8 — Heritage Feature Suite
**Focus:** Deep cultural heritage features — the project's unique differentiator  
**Issues:** 50 closed

| Area | Features Delivered |
|------|--------------------|
| **Heritage Groups** | Heritage Group model, API, admin; Heritage badge, Heritage page (web), Heritage screen (mobile) |
| **Heritage Map** | Heritage map with region-centric pins, top-region centering, bottom sheet content (web + mobile) |
| **Heritage Journey** | HeritageJourneyStep model & API, journey section on heritage pages (web + mobile) |
| **Cultural Facts** | CulturalFact model & API, "Did You Know?" cards (web + mobile) |
| **Endangered Heritage** | heritage_status & EndangeredNote model, amber badge & listing screen/page (web + mobile) |
| **Beyond the Recipe** | RecipeCulturalContext model & API, cultural story fields (web + mobile) |
| **Migration Routes** | IngredientRoute model & API, animated polyline map overlay (web + mobile) |
| **Cultural Calendar** | CulturalEvent model & API, calendar screen (web + mobile), lunar-to-Gregorian resolution |
| **Star Ratings** | Rating model & API (1–5 stars), rating UI on recipe detail and cards (web + mobile), rating notification |
| **Zoom-to-Region** | Recipe coordinates, region bbox, convenience endpoint, per-recipe pins, unlocated-recipe bar |
| **Story Map Pins** | Story lat/lng on model, story pins on region map (web + mobile) |
| **Bug Hunting** | M8 mobile bug hunt (50 bugs found and filed), heritage integration & compatibility testing |
| **Seed Data** | Heritage demo seed data — groups, journey steps, facts, events, cultural facts catalogue |

---

### Milestone 9 — Cultural Passport & Polish
**Focus:** Gamified passport system, final polish, extra features, last bug sweep  
**Issues:** 27 closed

| Area | Features Delivered |
|------|--------------------|
| **Cultural Passport** | CulturalPassport model, GET `/api/users/:username/passport/`, passport cover with calendar-based themes |
| **Stamps & Actions** | Stamp model, passport action endpoints, "I Tried This" / "Add to My Passport" / "Save to Passport" buttons |
| **Quests & Progress** | Quest model, progress tracking, quest list with progress bars and rewards (web + mobile) |
| **Timeline** | Passport timeline event log, chronological event feed UI (web + mobile) |
| **Passport Map** | Embedded world map showing user's culinary journey (web + mobile) |
| **Cultures Tab** | Culture detail screens with culture detail panel (web + mobile) |
| **Levels & Points** | Passport level and points computation, stats bar and level badge |
| **Public Profile** | Public user profile endpoint, `/users/:username` with own vs visitor mode, stamp collection tab |
| **Web UX** | Floating cultural prompt balloon with region story modal, animated cultural highlights cards, clickable filter chip panels replacing dropdowns |
| **Final Polish** | Cross-platform consistency pass, UX polish, last-round testing |

---

## Milestone Flow Summary

```
M4 ──── Core social features (comments, messaging, notifications, onboarding)
  │
M5 ──── Domain depth (stories, map, conversion, substitution, shopping list)
  │
M6 ──── Bug hunting + quality (60+ bugs, accessibility, performance, deployment)
  │
M7 ──── Testing & documentation (full coverage, CI, wiki)
  │
M8 ──── Heritage feature suite (heritage, calendar, migration routes, ratings)
  │      + second bug hunt (50 bugs)
  │
M9 ──── Cultural Passport + polish (gamification, public profiles, final sweep)
```

All milestones delivered on time.