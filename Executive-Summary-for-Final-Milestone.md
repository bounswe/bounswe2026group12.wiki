# Project Review — Executive Summary

## 1. Project Status

Genipe has been fully delivered as a cross-platform application (backend API, responsive web frontend, and native Android mobile app). All planned requirements and milestones (M4–M9) have been completed on schedule. The platform is containerized via Docker Compose, the web frontend is deployed, and a signed APK is available for mobile. One environment-specific issue was identified late: the mobile map screen relied on a Google Maps API key that Expo Go bundles automatically during development, but standalone APK builds require the key to be declared explicitly in `app.json`. Since the web frontend uses Leaflet + OpenStreetMap (no key needed) and the mobile development environment worked out of the box, this gap only surfaced during final APK testing. The fix was a single configuration entry in `app.json` and a rebuild — no code logic changed.

## 2. Deliverable Status

| Deliverable | Status |
|-------------|--------|
| Backend API (Django + DRF + PostgreSQL) | ✅ Complete — All endpoints functional, seed data loaded |
| Web Frontend (React 19 + Nginx) | ✅ Complete — All pages implemented, deployed |
| Mobile App (React Native + Expo) | ✅ Complete — All screens implemented, APK built |
| Docker Compose (production) | ✅ Complete — One-command setup with `.env.example` |
| Authentication & Authorization | ✅ Complete — JWT with silent refresh, graceful logout |
| Cultural Heritage Suite (M8) | ✅ Complete — Heritage groups, journeys, facts, calendar, migration routes, endangered tags |
| Cultural Passport (M9) | ✅ Complete — Stamps, quests, timeline, passport map, levels, public profiles |
| Testing & CI | ✅ Complete — Backend, frontend, mobile test suites with CI coverage |
| Documentation | ✅ Complete — Wiki pages, SRS, UML diagrams, API docs |

## 3. Final Release Notes — v1.0.0

**Genipe v1.0.0** brings the full vision of a cultural recipe-sharing platform to life. Key highlights:

- **Cultural Passport & User Profiles** — Every user has a personal Cultural Passport that tracks their culinary journey. Earn stamps by trying recipes and saving stories, complete quests to level up, and view your journey on an embedded world map. Visit other users' public profiles to see their passport, stamps, and cultural interests.

- **Map-Based Discovery with Heritage & Cultural Routes** — Explore recipes and stories on an interactive world map. Heritage groups connect shared culinary traditions across regions, and animated ingredient migration routes reveal how foods traveled across cultures throughout history. Each heritage group has a dedicated page with journey steps, cultural facts, and endangered heritage tags.

- **Event-Based Discovery & Cultural Calendar** — Discover culturally significant food events tied to seasonal and ritual calendars. The calendar resolves lunar dates to the current Gregorian year and highlights regional celebrations, harvest festivals, and food traditions throughout the year.

Additional features in this release: real-time messaging between users, recipe Q&A with notifications, ingredient substitution suggestions, unit conversion engine, star ratings, rich filtering, region-adaptive theming, content moderation, and a dynamic shopping list with ingredient check-off.

## 4. Milestone Changes & Their Impact

The original plan covered M4–M7 (core features → domain depth → quality → testing). The most significant change was the addition of **M8 and M9** as extra milestones that were not part of the initial roadmap.

| Change | What Happened | Impact |
|--------|--------------|--------|
| **Heritage feature suite added (M8)** | After the MVP, the team identified that cultural heritage preservation was the project's strongest differentiator. M8 was created to build Heritage Groups, Heritage Journeys, Cultural Facts, Endangered Heritage Tags, Ingredient Migration Routes, and the Cultural Calendar. | Shifted the project's identity from a recipe-sharing app toward a **culture-sharing** platform. This became the most feature-rich milestone (50 issues). |
| **Cultural Passport added (M9)** | Gamification through a passport system was conceived after M8 to increase user engagement and give the heritage features a progression layer. | Added stamps, quests, levels, timeline, passport map, and public profiles. Gave the platform a sticky, game-like loop. |
| **Focus pivot: recipe sharing → culture sharing** | After the MVP established basic recipe CRUD, the team consciously decided to invest heavily in cultural context rather than expanding recipe features. | The platform's unique value proposition became heritage and cultural routes rather than competing with generic recipe apps. |
| **Bug hunting phases embedded in M6 and M8** | Full-app walkthroughs were added at M6 (60+ bugs) and M8 (50 bugs) as formal bug-hunting phases. | Caught and fixed 110+ bugs before the final release, significantly improving stability. |

## 5. Final Demo Reflections

The final demo went very well. Two user flows were demonstrated — an American user discovering Turkish cuisine and a Turkish user exploring Black Sea culinary heritage — showcasing the full platform across web and mobile.

**What went well:**
- All planned flows executed without crashes or critical errors
- The heritage and cultural features created a compelling narrative during the demo
- Cross-platform parity (web and mobile side-by-side) made a strong impression

**What could have been better:**
- The seed database could have been richer — more recipes, stories, and heritage data would have made the demo feel more alive and realistic
- Personalization could have been demonstrated more strongly — showing how the onboarding preferences actually change what a user sees on the home screen and map

## 6. What We Would Do Differently

1. **More balanced workload distribution** — Contribution analysis shows the top 3–4 members carried the majority of the work while some members contributed minimally. With better early planning and accountability, the workload could have been distributed more evenly across all 10 members.

2. **Testing on production builds earlier** — Development mostly happened in Expo Go and local Docker, where certain environment differences (e.g., bundled API keys, network policies) are abstracted away. Building and testing standalone APKs earlier in the cycle would have surfaced configuration-level issues sooner instead of in the final sprint.

3. **Earlier API contract alignment** — The backend, web, and mobile teams sometimes worked in parallel without a locked API contract, leading to integration friction when response shapes or field names didn't match. Defining and versioning the API contract before implementation would have reduced rework.
