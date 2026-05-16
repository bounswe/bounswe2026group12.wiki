# 4. Progress Based on Teamwork

> Final Milestone, bounswe2026group12. All references are to items merged into `main` since the previous milestone cut-off (M5/M6 due date, **2026-05-07**) and present in the `final-milestone` tag of 2026-05-12.

## 4.1 Team Member Contributions Summary

Sorted alphabetically by surname; within each row the listed PRs run in reverse chronological order. Only issues, documentation, and PRs **merged into the final product** are included.

| Surname, Name | Subgroup | Core contributions (this milestone) | Top PRs (reverse chrono) | Top Issues authored |
|---|---|---|---|---|
| **Akdağ, Ahmet** | Backend / DevOps | Cultural Passport backend (Stamp / Quest / Level / Timeline) and Heritage backend group + journey + facts. Seed-data hardening, contract & E2E test suites, latency budgets, CI gating, signed APK pipeline, prod healthcheck + deploy-time seeding. | [#890](https://github.com/bounswe/bounswe2026group12/pull/890) seed recipe ratings; [#846](https://github.com/bounswe/bounswe2026group12/pull/846), [#836](https://github.com/bounswe/bounswe2026group12/pull/836) seed-on-start + healthcheck; [#785](https://github.com/bounswe/bounswe2026group12/pull/785) pagination tiebreaker; [#753](https://github.com/bounswe/bounswe2026group12/pull/753) E2E scenarios; [#746](https://github.com/bounswe/bounswe2026group12/pull/746) contract suite; [#744](https://github.com/bounswe/bounswe2026group12/pull/744) JWT contract; [#741](https://github.com/bounswe/bounswe2026group12/pull/741) heritage API tests; [#686](https://github.com/bounswe/bounswe2026group12/pull/686) passport models; [#647](https://github.com/bounswe/bounswe2026group12/pull/647) cultural passport scaffold. | [#851](https://github.com/bounswe/bounswe2026group12/issues/851) paginated list fetch; [#845](https://github.com/bounswe/bounswe2026group12/issues/845) seed workflow split; [#605](https://github.com/bounswe/bounswe2026group12/issues/605)–[#598](https://github.com/bounswe/bounswe2026group12/issues/598) passport mobile breakdown; [#597](https://github.com/bounswe/bounswe2026group12/issues/597)–[#589](https://github.com/bounswe/bounswe2026group12/issues/589) passport web breakdown; [#588](https://github.com/bounswe/bounswe2026group12/issues/588)–[#582](https://github.com/bounswe/bounswe2026group12/issues/582) passport backend breakdown. |
| **Altunbulak, Ufuk** | Backend QA / Documentation | Reviewer + notetaker. No merged PRs in window; primary contributions are PR reviews, meeting notes and demo support. | — | — |
| **Apan, Uygar** | Backend | Feedback endpoint backend (`POST /api/feedback/` #893), avatar + display_name (#866), `meal_type`/`story_type` through unified search (#856), realistic cultural-calendar / passport / cultural-highlight seed catalogues. Heritage backend completion (#718), `?author=` filter (#658), auto-save draft (#547), public IDs (#483), bookmark API (#740). | [#893](https://github.com/bounswe/bounswe2026group12/pull/893) feedback API; [#866](https://github.com/bounswe/bounswe2026group12/pull/866) avatar + display_name; [#858](https://github.com/bounswe/bounswe2026group12/pull/858), [#856](https://github.com/bounswe/bounswe2026group12/pull/856) meal_type / story_type; [#848](https://github.com/bounswe/bounswe2026group12/pull/848) passport quest seed; [#822](https://github.com/bounswe/bounswe2026group12/pull/822) calendar seed; [#797](https://github.com/bounswe/bounswe2026group12/pull/797) story_type / heritage seed; [#766](https://github.com/bounswe/bounswe2026group12/pull/766) story coordinates seed. | [#883](https://github.com/bounswe/bounswe2026group12/issues/883) onboarding canonical seed; [#880](https://github.com/bounswe/bounswe2026group12/issues/880) recipe ratings seed; [#869](https://github.com/bounswe/bounswe2026group12/issues/869) user image/name seed; [#855](https://github.com/bounswe/bounswe2026group12/issues/855) meal_type seed; [#847](https://github.com/bounswe/bounswe2026group12/issues/847) passport gamification seed. |
| **Durak, Ahmet Ayberk** | Backend QA / Notetaker | Recipe star rating backend (model + API, #748) and rating notifications backend (#750). PR review + demo support. | [#750](https://github.com/bounswe/bounswe2026group12/pull/750) recipe rating notifications; [#748](https://github.com/bounswe/bounswe2026group12/pull/748) recipe star rating model + API. | — |
| **İslam, Mustafa Çağan** | Mobile (lead) | Single largest mobile-side contributor (80 merged PRs in window). Built the entire mobile Cultural Passport stack (cover, stats, stamps, cultures, world map, timeline, quests, action buttons, screen integration); set up Jest + RTL test infra; built star-rating UI, bookmarks, recipe-steps edit, EditProfileScreen, region-centric heritage map, ingredient-migration overlay, JWT refresh + graceful logout, debounced search, map-discovery UX. Authored ~145 cross-platform issues — the planning spine of the final two milestones. | [#896](https://github.com/bounswe/bounswe2026group12/pull/896), [#892](https://github.com/bounswe/bounswe2026group12/pull/892), [#884](https://github.com/bounswe/bounswe2026group12/pull/884), [#839](https://github.com/bounswe/bounswe2026group12/pull/839), [#838](https://github.com/bounswe/bounswe2026group12/pull/838), [#837](https://github.com/bounswe/bounswe2026group12/pull/837), [#815](https://github.com/bounswe/bounswe2026group12/pull/815) recipe-steps edit; [#804](https://github.com/bounswe/bounswe2026group12/pull/804) edit profile; [#790](https://github.com/bounswe/bounswe2026group12/pull/790)–[#781](https://github.com/bounswe/bounswe2026group12/pull/781) passport stack; [#778](https://github.com/bounswe/bounswe2026group12/pull/778) JWT refresh; [#756](https://github.com/bounswe/bounswe2026group12/pull/756), [#726](https://github.com/bounswe/bounswe2026group12/pull/726) test infra. | [#875](https://github.com/bounswe/bounswe2026group12/issues/875)–[#871](https://github.com/bounswe/bounswe2026group12/issues/871) mobile parity; [#833](https://github.com/bounswe/bounswe2026group12/issues/833)–[#831](https://github.com/bounswe/bounswe2026group12/issues/831) passport mobile integration; [#737](https://github.com/bounswe/bounswe2026group12/issues/737)–[#734](https://github.com/bounswe/bounswe2026group12/issues/734) star rating end-to-end; [#710](https://github.com/bounswe/bounswe2026group12/issues/710)–[#706](https://github.com/bounswe/bounswe2026group12/issues/706) bookmark end-to-end; [#540](https://github.com/bounswe/bounswe2026group12/issues/540) web walkthrough audit. |
| **Ocak, Mustafa** | Mobile | Passport map selection card + stamps layout + timeline embed polish (#865); home search bar + story-recipe pill polish (#881); mobile onboarding aligned to canonical seed (#895). Also opened the meeting-notes & sprint-process documentation tickets. | [#895](https://github.com/bounswe/bounswe2026group12/pull/895) onboarding align; [#881](https://github.com/bounswe/bounswe2026group12/pull/881) home search; [#865](https://github.com/bounswe/bounswe2026group12/pull/865) passport polish. | [#860](https://github.com/bounswe/bounswe2026group12/issues/860) cultural passport mobile polish; [#844](https://github.com/bounswe/bounswe2026group12/issues/844) meeting notes → wiki; [#452](https://github.com/bounswe/bounswe2026group12/issues/452) sprint process. |
| **Özkaya, Eren Can** | Web Frontend (lead) | Largest web-side contributor (25 merged PRs in window). Cultural calendar polish (single-month layout, smooth scroll, legend, themed detail), home-page redesign (region map, weekly rails, feedback bar, closing banner), passport tabs aligned to backend, rating/bookmark/profile-dashboard end-to-end, recipe-steps editor, M7 + M8 mega-PRs (drafts, check-off, heritage, journey, did-you-know, calendar), single-toggle filter pills, paginated list fetch, lunar resolution, map story pins, cultural batch (#897 onboarding + endangered + cultural story + ingredient routes). | [#897](https://github.com/bounswe/bounswe2026group12/pull/897) cultural batch; [#894](https://github.com/bounswe/bounswe2026group12/pull/894) single-toggle pills; [#891](https://github.com/bounswe/bounswe2026group12/pull/891) list-page search forms; [#887](https://github.com/bounswe/bounswe2026group12/pull/887) calendar polish; [#885](https://github.com/bounswe/bounswe2026group12/pull/885) home redesign; [#868](https://github.com/bounswe/bounswe2026group12/pull/868) prompt scroll + highlight fallback; [#862](https://github.com/bounswe/bounswe2026group12/pull/862) cultural highlight routing; [#850](https://github.com/bounswe/bounswe2026group12/pull/850) Group C (map pins / lunar / profile edit); [#843](https://github.com/bounswe/bounswe2026group12/pull/843) Group B (rating / bookmark / profile dashboard / rating notif); [#834](https://github.com/bounswe/bounswe2026group12/pull/834) passport contract; [#813](https://github.com/bounswe/bounswe2026group12/pull/813) recipe steps; [#717](https://github.com/bounswe/bounswe2026group12/pull/717) M8 heritage / journey / did-you-know / calendar; [#646](https://github.com/bounswe/bounswe2026group12/pull/646) M7 drafts / check-off / mark-read. | [#886](https://github.com/bounswe/bounswe2026group12/issues/886) calendar UX polish; [#877](https://github.com/bounswe/bounswe2026group12/issues/877) feedback endpoint; [#876](https://github.com/bounswe/bounswe2026group12/issues/876) home redesign; [#806](https://github.com/bounswe/bounswe2026group12/issues/806) / [#805](https://github.com/bounswe/bounswe2026group12/issues/805) recipe steps; [#645](https://github.com/bounswe/bounswe2026group12/issues/645)–[#640](https://github.com/bounswe/bounswe2026group12/issues/640) contract cleanups; [#614](https://github.com/bounswe/bounswe2026group12/issues/614)–[#606](https://github.com/bounswe/bounswe2026group12/issues/606) web bug-bash. |
| **Şimşek, Emirhan** | Backend / Mock Data | Enriched mock content — recipe steps, story narratives, cooking interactions, messaging mock conversation seed (#677, #795). | [#677](https://github.com/bounswe/bounswe2026group12/pull/677) mock content enrich. | [#821](https://github.com/bounswe/bounswe2026group12/issues/821) mock chat data; [#795](https://github.com/bounswe/bounswe2026group12/issues/795) mock conversation. |
| **Tekşen, Dağlar Eren** | Web Frontend / Driver | Web Cultural-Passport tabs MVP (cover, stats, stamps, cultures, map, timeline, quests — #765), "I Tried This / Add to Passport / Save to Passport" buttons (#764), public profile route + own vs. visitor mode (#673), "My Account" preferences page (#729), floating chat tray (#719), Explore page rework (#864), SiteHeader user menu + Avatar component (#882), recipe-form inline action buttons (#859), plus a sustained run of frontend bug fixes (auth race, mock guards, MapPage crash, timer leaks, null username, video validation). M5/M6 work: elderly-friendly edit flow, keyboard navigation, contrast audit, moderation queue UI, ingredient check-off / substitution UI / shopping list. | [#882](https://github.com/bounswe/bounswe2026group12/pull/882) header menu + avatar; [#864](https://github.com/bounswe/bounswe2026group12/pull/864) Explore rework; [#859](https://github.com/bounswe/bounswe2026group12/pull/859) inline form buttons; [#816](https://github.com/bounswe/bounswe2026group12/pull/816) timer leaks; [#812](https://github.com/bounswe/bounswe2026group12/pull/812) error handling / mock guards / region; [#801](https://github.com/bounswe/bounswe2026group12/pull/801) MapPage + RecipeDetailPage fixes; [#793](https://github.com/bounswe/bounswe2026group12/pull/793) region-centric pins; [#765](https://github.com/bounswe/bounswe2026group12/pull/765) cultural passport web tabs. | [#879](https://github.com/bounswe/bounswe2026group12/issues/879) header rework; [#878](https://github.com/bounswe/bounswe2026group12/issues/878) profile picture backend; [#863](https://github.com/bounswe/bounswe2026group12/issues/863) Explore rails empty; [#857](https://github.com/bounswe/bounswe2026group12/issues/857) inline form buttons; [#728](https://github.com/bounswe/bounswe2026group12/issues/728) My Account page; [#716](https://github.com/bounswe/bounswe2026group12/issues/716) floating chat tray. |

> **Inactive member:** Kutay Eroğlu — no commits, PRs or issues in this window.

## 4.2 Status of Requirements

> Reviewed against the SRS sections (3.1 Auth, 3.2 Recipes, 3.3 Search, 3.4 Messaging & Social, 3.5 Stories, 3.6 Ingredients, D.x Cultural & Discovery) — only requirements actually appearing in the SRS appear here. A requirement is **Completed** only if implemented, tested, documented, and deployed in `1.0.0`.

### Authentication & Profile

| ID | Requirement | Status |
|---|---|---|
| 3.1.1 | Email/password registration | Completed |
| 3.1.2 | Login + JWT issuance + refresh + blacklist on logout | Completed |
| 3.1.3 | Public user profile (`/users/<username>/`) with visitor vs. owner mode | Completed |
| 3.1.4 | Profile editing (PATCH /api/users/me/) — display name, bio, region, language | Completed |
| 3.1.5 | Avatar upload + image-or-initial fallback | Completed |
| 3.1.6 | JWT refresh on token_not_valid 401 + graceful logout | Completed |

### Recipes

| ID | Requirement | Status |
|---|---|---|
| 3.2.1 | CRUD recipe (with image / video / steps / ingredients) | Completed |
| 3.2.2 | Edit ownership enforcement (server-side audit) | Completed |
| 3.2.3 | Draft auto-save and restore | Completed |
| 3.2.4 | Star rating + average / count + own rating | Completed |
| 3.2.5 | Bookmark / saved tab | Completed |
| 3.2.6 | Q&A panel with helpful-save, replies, threading | Completed |
| 3.2.7 | Recipe-step editor | Completed |
| 3.2.8 | "I Tried This / Add to Passport / Save to Passport" actions | Completed |
| 3.2.9 | Endangered heritage tags + sourced notes | Completed |
| 3.2.10 | Beyond-the-Recipe cultural context fields | Completed |

### Search & Discovery

| ID | Requirement | Status |
|---|---|---|
| 3.3.1 | Free-text + region + meal_type + story_type filters | Completed |
| 3.3.2 | Domain-aware query parsing | Completed |
| 3.3.3 | Preference-driven personalization ranking | Completed |
| 3.3.4 | Paginated list endpoints (`page_size=100`, cursor for messages) | Completed |
| 3.3.5 | Search latency ≤ 2 s (server-side budget) | Completed |
| D.2.1 | Map discovery by region | Completed |
| D.2.2 | Region-centric heritage map | Completed |
| D.2.3 | Recipe + story pins, distinct styling, click-through | Completed |

### Messaging & Social

| ID | Requirement | Status |
|---|---|---|
| 3.4.1 | Contact author button gated on contactability | Completed |
| 3.4.2 | Threaded 1:1 messages, unread counts, cursor pagination | Completed |
| 3.4.3 | Mark-thread-read + mark-all-read | Completed |
| 3.4.4 | Push + in-app notifications with rating/replies/mentions | Completed |
| 3.4.5 | Floating chat tray on every web page | Completed |
| 3.4.6 | Contactability toggle (PATCH /api/users/me/) | Completed |

### Stories

| ID | Requirement | Status |
|---|---|---|
| 3.5.1 | CRUD story with optional linked recipe | Completed |
| 3.5.2 | story_type taxonomy (traditional, historical, family, festive, personal) | Completed |
| 3.5.3 | Story coordinates + map pins | Completed |
| 3.5.4 | Inline region picker on create / edit | Completed |

### Ingredients

| ID | Requirement | Status |
|---|---|---|
| 3.6.1 | Server-side moderation queue | Completed |
| 3.6.2 | Ingredient check-off + per-recipe progress | Completed |
| 3.6.3 | Shopping list affordance | Completed |
| 3.6.4 | Unit conversion subsystem (`/api/convert/`) | Completed |
| 3.6.5 | Ingredient substitution sheet + match-type labels | Completed |
| 3.6.6 | Ingredient migration routes (mobile overlay) | Completed (web has page; not linked in nav by design) |
| 3.6.7 | Dropdown latency ≤ 1 s | Completed |

### Cultural & Heritage (D.x)

| ID | Requirement | Status |
|---|---|---|
| D.1.1 | Heritage Group model + linked recipes / stories | Completed |
| D.1.2 | Heritage Page (recipes + stories list + map button) | Completed |
| D.1.3 | Heritage Map with 🏛 centre + radiating arrows + pins | Completed |
| D.3.1 | Cultural Calendar with month + region filters | Completed |
| D.3.2 | Lunar event resolution to current-year Gregorian | Completed |
| D.3.3 | Themed event detail panel by kind | Completed |
| D.5.1 | Cultural onboarding (region, religion, events) | Completed |
| D.5.2 | Personalized feed driven by onboarding | Completed |
| D.6.1 | Did You Know cultural fact cards | Completed |
| D.6.2 | Daily Cultural Highlights (personalized & generic) | Completed |
| D.7.1 | Cultural Passport (cover, stats, stamps, cultures, world map, timeline, quests, level) | Completed |
| D.8.1 | Endangered Heritage badge + listing | Completed |

### Quality / Cross-Cutting

| ID | Requirement | Status |
|---|---|---|
| Q.1 | CI gating on PRs for backend + frontend + mobile | Completed |
| Q.2 | HTML coverage artifact in CI summary | Completed |
| Q.3 | Server-side latency budgets (search, save, dropdown) | Completed |
| Q.4 | WCAG AA contrast across typography & colour tokens | Completed |
| Q.5 | Keyboard navigation + skip link + focus rings | Completed |
| P.1 | Production deploy with healthchecks + auto-seeding | Completed |
| P.2 | Signed APK release pipeline | Completed |
| P.3 | Production deploy rollback runbook | Completed |

**Summary:** 50/50 SRS requirements **Completed**; no requirement is "In Progress" or "Not Started" at release time.

## 4.3 API Endpoints

### 4.3.1 API Documentation

The repository does not ship a live OpenAPI / Swagger viewer in `1.0.0`. The canonical endpoint inventory lives in the Django URL configuration:

- Root URL config: [`app/backend/config/urls.py`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/backend/config/urls.py)
- Per-app routers under [`app/backend/apps/<app>/urls.py`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/backend/apps)

Mounted endpoint families (all under `/api/`):

| App | Mount | Highlight endpoints |
|---|---|---|
| `users` | `/api/auth/*`, `/api/users/*` | `register`, `login`, `logout`, `refresh`, `me`, `me/avatar`, `<username>/profile`, `<username>/passport/` |
| `recipes` | `/api/recipes/*`, `/api/convert/` | recipe CRUD + nested comments, checked-ingredients, substitutions, `convert/` unit conversion, `rate/`, `bookmark/` |
| `stories` | `/api/stories/*` | story CRUD + comments + region filter + coordinates |
| `search` | `/api/search/`, `/api/recommendations/` | unified search, recommendations rail |
| `map_discovery` | `/api/map/regions/*`, `/api/map/discover/` | region index/detail/content, bbox discovery |
| `heritage` | `/api/heritage/groups/*`, `/api/heritage/facts/*`, `/api/heritage/journey-steps/*` | heritage groups, journey steps, facts |
| `passport` | `/api/users/<username>/passport/`, stamps, quests, timeline, action endpoints | cultural passport + I tried / save / add actions |
| `cultural_content` | `/api/cultural-content/daily/`, `/api/cultural-events/*` | daily highlights, seasonal events |
| `messaging` | `/api/threads/*`, `/api/messages/*` | threads, messages, mark-read |
| `notifications` | `/api/notifications/*`, `/api/notifications/tokens/` | in-app list, push tokens |
| `drafts` | `/api/drafts/*` | recipe & story auto-save drafts |
| `feedback` | `/api/feedback/` | home-page feedback bar |

> **Out-of-scope note:** the previous-milestone wiki referenced `drf-spectacular` for live Swagger UI. We elected not to add it in the final week so we did not introduce a new dependency on the eve of release; documentation lives in the SRS + this section instead. The team is happy to revisit Swagger as the first item in any future maintenance cycle.

### 4.3.2 Sample Usage Scenarios

Each scenario assumes a running backend at `http://localhost:8000` and a logged-in user with access token `$TOK`. **Three of the four are new since the previous milestone.**

#### Scenario A — Rate a recipe (NEW — `Star rating`)

**What it achieves:** the user awards 5 stars to recipe #42 and gets back the updated average + their own rating; the recipe author receives a push notification.

**Request**
```bash
curl -X POST http://localhost:8000/api/recipes/42/rate/ \
  -H "Authorization: Bearer $TOK" \
  -H "Content-Type: application/json" \
  -d '{"score": 5}'
```

**Response**
```json
{
  "average_rating": 4.62,
  "rating_count": 13,
  "user_rating": 5
}
```

#### Scenario B — Bookmark a recipe + read user's saved list (NEW — `Bookmark`)

**What it achieves:** idempotent toggle, then list the user's saved recipes.

**Toggle**
```bash
curl -X POST http://localhost:8000/api/recipes/42/bookmark/ \
  -H "Authorization: Bearer $TOK"
```

**Response (toggle)**
```json
{
  "is_bookmarked": true,
  "bookmark_count": 6
}
```

**List saved**
```bash
curl -X GET 'http://localhost:8000/api/recipes/?bookmarked=true&page_size=100' \
  -H "Authorization: Bearer $TOK"
```

**Response (truncated)**
```json
{
  "count": 6,
  "next": null,
  "results": [
    {"id": 42, "title": "Traditional Irish Soda Bread", "region_name": "British Isles",
     "is_bookmarked": true, "rating_count": 13, "average_rating": "4.62"},
    {"id": 18, "title": "Mansaf", "region_name": "Levantine",
     "is_bookmarked": true, "rating_count": 8, "average_rating": "4.75"}
  ]
}
```

#### Scenario C — Record an "I Tried This" passport event (NEW — `Cultural Passport`)

**What it achieves:** the user marks recipe #42 as cooked, which logs a timeline event, may award a stamp (Ireland), bumps points + level, and progresses any matching quest.

**Request**
```bash
curl -X POST http://localhost:8000/api/passport/actions/tried/ \
  -H "Authorization: Bearer $TOK" \
  -H "Content-Type: application/json" \
  -d '{
        "subject_type": "recipe",
        "subject_id": 42
      }'
```

**Response**
```json
{
  "event": {
    "id": 781,
    "kind": "tried",
    "subject_type": "recipe",
    "subject_id": 42,
    "subject_title": "Traditional Irish Soda Bread",
    "created_at": "2026-05-12T18:31:04Z"
  },
  "stamp_awarded": {
    "id": 17,
    "name": "Ireland",
    "rarity": "bronze",
    "first_award": true
  },
  "points_delta": 15,
  "level_after": 7,
  "quest_progress": [
    {"id": 4, "title": "Try 3 recipes from new cultures", "before": 1, "after": 2, "completed": false}
  ]
}
```

#### Scenario D — Unified search with filters (existing — composition test)

**What it achieves:** search "yogurt soup" within the Aegean region, restricted to dietary tag "Vegetarian" and meal type "soup", language Turkish; results are personalized by the caller's onboarding profile.

**Request**
```bash
curl -G http://localhost:8000/api/search/ \
  -H "Authorization: Bearer $TOK" \
  --data-urlencode 'q=yogurt soup' \
  --data-urlencode 'region=Aegean' \
  --data-urlencode 'diet=Vegetarian' \
  --data-urlencode 'meal_type=soup' \
  --data-urlencode 'language=tr'
```

**Response (truncated)**
```json
{
  "count": 4,
  "next": null,
  "results": [
    {"result_type": "recipe", "id": 73, "title": "Yayla Çorbası",
     "region_tag": "Aegean", "image": "/media/recipes/73/cover.jpg",
     "rank_score": 0.91, "rank_reason": "matches diet:Vegetarian + region:Aegean (your profile)"},
    {"result_type": "story",  "id": 12, "title": "Summer yogurt soups in Çeşme",
     "region_tag": "Aegean", "image": null,
     "rank_score": 0.74, "rank_reason": "matches region:Aegean"}
  ]
}
```

## 4.4 User Interface / User Experience

### Repo links

- **Web frontend:** [`app/frontend/src/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/frontend/src)
  - Pages: [`pages/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/frontend/src/pages) — HomePage, RecipeListPage, RecipeDetailPage, RecipeCreatePage, RecipeEditPage, StoryListPage, StoryDetailPage, StoryCreatePage, StoryEditPage, SearchPage, MapPage, CalendarPage, ExplorePage, ProfilePage, ProfileEditPage, UserProfilePage, EventDetailPage, HeritagePage, HeritageMapPage, CulturalHighlightPage, AccountPage, ModerationPage, InboxPage, ThreadPage, OnboardingPage.
  - Components: [`components/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/frontend/src/components) — RegionContentMap, HomeRegionMapSection, HomeWeeklySection, HomeRail, FeedbackBar, HomeClosingBanner, DailyCulturalSection, CulturalHighlightCard, NotificationTray, Avatar, SiteHeader, ChipGroup, StarRating, plus passport widgets (`components/passport/`).
- **Mobile (React Native):** [`app/mobile/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/mobile)
  - Screens: PassportScreen, RegionMapDetailScreen, MapDiscoveryScreen, RecipeDetail, RecipeCreate/Edit, StoryCreate/Edit, EditProfileScreen, NotificationsScreen, ExploreScreen, HomeScreen, plus the same heritage/cultural calendar surfaces.
  - Components: StampCollection, CultureGrid, PassportWorldMap, JourneyTimeline, QuestList, PassportCover, HeritageMap, ShoppingListSheet, IngredientSubstitutionSheet, MapZoomControls.

### Screenshots (new or significantly modified in this milestone)

> Screenshot files live under [`docs/final-milestone/screenshots/`](https://github.com/bounswe/bounswe2026group12/tree/main/docs/final-milestone/screenshots). All web captures were taken with Playwright against the live production deploy at [https://genipe.app](https://genipe.app), viewport 1440×900, full-page mode.

| # | Screen | File |
|---|---|---|
| 1 | Home page — region map + weekly rails + feedback bar + closing banner | [`home-redesign.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/home-redesign.png) |
| 2 | Cultural Calendar — twelve-month grid with legend | [`calendar-full-year.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/calendar-full-year.png) |
| 3 | Cultural Calendar — single-month layout | [`calendar-single-month.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/calendar-single-month.png) |
| 4 | Search page — single-toggle filter pills (Vegan + Vegetarian, `aria-pressed`) | [`search-toggle-pills.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/search-toggle-pills.png) |
| 5 | Recipe detail — star rating + bookmark + "I Tried This" buttons | [`recipe-detail-actions.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/recipe-detail-actions.png) |
| 6 | Cultural Passport (web) — cover, stats, stamps tab | [`passport-web-stamps.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/passport-web-stamps.png) |
| 7 | Heritage Map — 🏛 centre with radiating arrows | [`heritage-map.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/heritage-map.png) |
| 8 | Floating chat tray (web) — expanded conversation pane | [`floating-chat-tray.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/floating-chat-tray.png) |
| 9 | Mobile Profile screen — passport cover + stats + Stamps tab (Black Sea bronze) | [`profile-mobile.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/profile-mobile.png) |
| 10 | Mobile Cultural Passport — Cultures tab with Black Sea | [`passport-mobile.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/passport-mobile.png) |
| 11 | Mobile Recipe detail — Did You Know cultural fact cards | [`did-you-know-mobile.png`](https://github.com/bounswe/bounswe2026group12/blob/main/docs/final-milestone/screenshots/did-you-know-mobile.png) |

## 4.5 Utilized Standards (W3C)

### Summary

| Standard | Where applied | Primary evidence |
|---|---|---|
| **HTML5 — semantic markup** | All web pages use `<main>`, `<section>`, `<article>`, `<nav>`, `<aside>`, `<header>`, `<form role="search">`. | All page components in `app/frontend/src/pages/`. |
| **WCAG 2.1 — AA contrast** | Typography & colour tokens audited and lifted to AA. | [#440](https://github.com/bounswe/bounswe2026group12/pull/440) |
| **WCAG 2.1 — keyboard nav** | Skip link, focus rings, `/` search shortcut, focus trap on modals. | [#441](https://github.com/bounswe/bounswe2026group12/pull/441) |
| **WAI-ARIA 1.2** | `aria-pressed` on toggle pills, `aria-busy` on skeletons, `role="alert"` on inline errors, `role="status"` on transient confirmations, `aria-label` on icon-only buttons and on the Cultural Highlight cards. | [#894](https://github.com/bounswe/bounswe2026group12/pull/894) (toggle pills), [#812](https://github.com/bounswe/bounswe2026group12/pull/812) (error alerts), [#862](https://github.com/bounswe/bounswe2026group12/pull/862) (highlight cards) |
| **HTTP / REST (RFC 7231)** | All write actions use the correct verb: POST for create, PATCH for partial update, DELETE for removal, idempotent POST for toggle (bookmark). | Recipe / Story / User serializers and viewsets across `app/backend/apps/*` |
| **JSON (RFC 8259)** | All API responses are JSON; DRF default. | Backend serializers (project-wide) |
| **CSS3 — responsive design** | Grid + Flexbox + `clamp()` for type scale + media-query breakpoints at 960 px / 640 px / 560 px. | `app/frontend/src/styles/global.css`, per-page `*.css`. |
| **iCalendar-style lunar resolution** | Lunar events resolved to current-year Gregorian via a year-table — not a standard per se, but a documented contract that mirrors `lunar:<slug>` rules consistently across web + mobile + backend. | [`app/frontend/src/services/calendarService.js`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/services/calendarService.js); [#861](https://github.com/bounswe/bounswe2026group12/pull/861), [#887](https://github.com/bounswe/bounswe2026group12/pull/887) |

### Deep dive — WCAG 2.1 contrast & keyboard navigation

**Standard:** WCAG 2.1 Level AA (Success Criterion 1.4.3 Contrast — minimum 4.5:1 for normal text and 3:1 for large text; SC 2.1.1 Keyboard — all functionality available from a keyboard; SC 2.4.7 Focus Visible).

**Artifacts:**
- [#440 `style(frontend): fix WCAG AA contrast violations across typography and color tokens (#352)`](https://github.com/bounswe/bounswe2026group12/pull/440) — replaces all sub-AA colour tokens, repaints buttons and links, adds amber/rust/cream contrast-safe variants. Audit by issue [#352](https://github.com/bounswe/bounswe2026group12/issues/352).
- [#441 `feat(frontend): keyboard navigation — skip link, focus rings, and search shortcut (#353)`](https://github.com/bounswe/bounswe2026group12/pull/441) — adds `SkipLink` component, `focus-visible` rings on all interactive elements, `/` keyboard shortcut to focus the search box.

**Where in code:**
- Contrast-safe palette: [`app/frontend/src/styles/global.css`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/styles/global.css) — design-token variables `--color-primary`, `--color-primary-text`, `--color-surface-dark`, `--color-text-muted` are pinned to AA-passing values.
- Skip link: [`app/frontend/src/components/SkipLink.jsx`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/components/SkipLink.jsx).
- Keyboard shortcut hook: [`app/frontend/src/hooks/useKeyboardShortcuts.js`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/hooks/useKeyboardShortcuts.js).

**Reasoning:** WCAG AA is the practical contractual contrast/keyboard floor for accessible web apps. The platform's primary audience explicitly includes elderly home cooks (see SRS §A elderly persona); failing AA contrast or requiring a mouse to reach the search box would deny use to that audience. PR #440 establishes the palette as a single source of truth; #441 ensures every flow demonstrated in the demo (search, browse, create, message) is reachable with keys only.

### Deep dive — WAI-ARIA roles on toggle pills

**Standard:** WAI-ARIA 1.2 — the `aria-pressed` attribute on toggle buttons; `role="alert"` on validation errors; `role="status"` on transient confirmations.

**Artifact:**
- [#894 `feat(frontend): SearchPage filter chips as single toggle pills`](https://github.com/bounswe/bounswe2026group12/pull/894) — each Dietary / Event / Ingredient tag is a single `<button type="button" aria-pressed="…">` toggle with proper focus styles. Replaces the prior `+ Vegan` / `- Vegan` pair which was both visually noisy and weaker semantically (two buttons for one logical toggle).

**Where in code:** [`app/frontend/src/pages/SearchPage.jsx`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/pages/SearchPage.jsx) — search for `aria-pressed`.

**Reasoning:** A two-state filter chip is the textbook use case for `aria-pressed`. Screen readers announce the state change ("Vegan, pressed" / "Vegan, not pressed") which mirrors the visual fill/empty state. The original double-pill UI gave assistive tech two unrelated buttons for one filter.

### Deep dive — HTTP/REST method discipline

**Standard:** RFC 7231 (HTTP/1.1 semantics) — idempotent verbs for safe operations; POST for create; PATCH for partial update; DELETE for removal; consistent status codes (200 read, 201 create, 204 delete, 400 validation, 401 unauth, 403 forbidden, 404 not found, 429 throttle).

**Artifacts:**
- [#893 `feat: implement backend feedback API endpoint`](https://github.com/bounswe/bounswe2026group12/pull/893) — `POST /api/feedback/` returns 201 with `{id, created_at}`, 400 on empty body, 429 from `ScopedRateThrottle` (anon 5/hr/IP, auth 30/hr/user).
- [#866 `feat: add User.avatar and User.display_name support`](https://github.com/bounswe/bounswe2026group12/pull/866) — `PATCH /api/users/me/` for partial profile update; `POST /api/users/me/avatar/` with `multipart/form-data` for upload; `DELETE` removes the avatar.
- [#748 `Feat/backend/recipe star rating model api`](https://github.com/bounswe/bounswe2026group12/pull/748) — `POST /api/recipes/<id>/rate/` (create/replace), `DELETE /api/recipes/<id>/rate/` (clear), both idempotent.

**Reasoning:** REST verb discipline keeps the API legible without an OpenAPI doc: any client can guess that `DELETE /api/recipes/42/rate/` clears the rating, and the response always uses the textbook status codes. Throttling on `/api/feedback/` follows the same convention (429 with `Retry-After`) so clients can back off correctly.

## 4.6 Testing & Quality Assurance

### 4.6.1 Test Execution Summary (verbose reports)

All three test layers can be reproduced from the repo root.

| Layer | Tooling | Run command | Reports |
|---|---|---|---|
| **Backend** | Django built-in test runner + `coverage` | `cd app/backend && coverage run --source='.' manage.py test --verbosity 2 && coverage xml -o ../../docs/final-milestone/reports/backend-coverage.xml && coverage html -d ../../docs/final-milestone/reports/backend-html` | `docs/final-milestone/reports/backend-coverage.xml` (XML) + `backend-html/index.html` (HTML) |
| **Web** | Jest (via `react-scripts test`) | `cd app/frontend && CI=true npm test -- --watchAll=false --reporters=default --reporters=jest-junit --testResultsProcessor=jest-html-reporter` | `docs/final-milestone/reports/web-junit.xml` + `web-test-report.html` |
| **Mobile** | Jest + React Native Testing Library | `cd app/mobile && CI=true npm test -- --watchAll=false --reporters=default --reporters=jest-junit --testResultsProcessor=jest-html-reporter` | `docs/final-milestone/reports/mobile-junit.xml` + `mobile-test-report.html` |

> See [`docs/final-milestone/reports/RUN.md`](RUN.md) for the exact one-command invocation. The XML files are the canonical machine-readable submission; the HTML reports are the human-readable companion.

**Latest verification (2026-05-16, on the `final-milestone` tag):**
- Backend: **890 tests, all passing** (`apps/recipes`, `apps/stories`, `apps/users`, `apps/search`, `apps/map_discovery`, `apps/heritage`, `apps/passport`, `apps/cultural_content`, `apps/messaging`, `apps/notifications`, `apps/drafts`, `apps/feedback`, `apps/common`). Coverage report: [`docs/final-milestone/reports/backend-coverage.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/backend-coverage.xml) (Cobertura XML) + [`backend-html/index.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/backend-html/index.html).
- Web: **794 tests across 92 suites, all passing.** Reports: [`web-junit.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/web-junit.xml) + [`web-test-report.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/web-test-report.html).
- Mobile: **202 tests across 31 suites, all passing** (Jest + RTL infra added in [#726](https://github.com/bounswe/bounswe2026group12/pull/726), expanded in [#756](https://github.com/bounswe/bounswe2026group12/pull/756)). Reports: [`mobile-junit.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/mobile-junit.xml) + [`mobile-test-report.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/mobile-test-report.html).

### 4.6.2 New Test Evidence

**Integration tests (backend)**

- [#753 `test(backend): end-to-end integration scenarios (#397)`](https://github.com/bounswe/bounswe2026group12/pull/753) — six full-stack scenarios touching auth + recipe + story + search.
- [#746 `test(backend): API contract verification suite (#535)`](https://github.com/bounswe/bounswe2026group12/pull/746) — contract assertions for every public endpoint listed in §4.3.
- [#744 `feat(backend): JWT session lifecycle contract and tests (#393)`](https://github.com/bounswe/bounswe2026group12/pull/744) — token issuance, refresh, blacklist, refresh-after-expiry.
- [#741 `test(backend): heritage feature API integration coverage (#502)`](https://github.com/bounswe/bounswe2026group12/pull/741) — Heritage group + journey + facts cross-resource tests.

**End-to-end (E2E) tests** — implemented as scripted multi-step API journeys (no Cypress / Playwright in `1.0.0`):

- [#751 `fix(backend): login flow reliability, regression tests and root-cause note (#392)`](https://github.com/bounswe/bounswe2026group12/pull/751) — login → me → refresh → action sequences.
- Inside `#753` above: "User registers → onboards → searches → bookmarks → rates → receives notification" full path.

**UI/UX tests (web + mobile)**

- Web: every page and reusable widget has at least one Jest + React Testing Library suite under [`app/frontend/src/__tests__/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/app/frontend/src/__tests__) (92 suites at release). Recent representative PRs: [#887](https://github.com/bounswe/bounswe2026group12/pull/887) calendar polish (+8 tests), [#885](https://github.com/bounswe/bounswe2026group12/pull/885) home redesign (+30+ tests), [#891](https://github.com/bounswe/bounswe2026group12/pull/891) list-page search (+4 tests), [#894](https://github.com/bounswe/bounswe2026group12/pull/894) toggle pills (+2 tests).
- Mobile: [#726 `feat(mobile): set up Jest + React Native Testing Library (#532)`](https://github.com/bounswe/bounswe2026group12/pull/726) — initial scaffolding + smoke suites. [#756 `test(mobile): unit tests across services, utils, components, and a screen (#533)`](https://github.com/bounswe/bounswe2026group12/pull/756) — broad expansion across screens.

### 4.6.3 Impact Analysis

**Coverage**

The new suites cover the four feature families that were entirely new since M5/M6:

- **Cultural Passport** — model invariants, signal handlers, stamp uniqueness, level transitions, quest completion, theme resolution.
- **Heritage** — Heritage Group → journey-step → fact graph integrity, public-facing endpoints, region filter contract.
- **Rating & Bookmark** — idempotent toggle semantics, author-cannot-rate-own enforcement, notification side-effect, pagination of saved tab.
- **Calendar / Lunar resolution** — slug normalization (`eid_al_adha` ↔ `eid-al-adha`), unmapped lunar bucket, themed detail panel.

**Bug Detection — two specific edge cases caught by the new suites**

1. **Pagination duplicate rows under tied `created_at`** — [#770 (issue)](https://github.com/bounswe/bounswe2026group12/issues/770) → [#785 (fix + tests)](https://github.com/bounswe/bounswe2026group12/pull/785). Two recipes seeded in the same migration batch shared a `created_at` timestamp; DRF's default `OrderingFilter` is not stable under ties so page 2 began with an item already shown on page 1. The integration test suite added in #746 generates such ties on purpose; the regression test now lives in `apps/recipes/tests/test_ordering.py` and pins a primary-key tiebreaker.

2. **JWT refresh races on hard refresh** — [#694 (issue)](https://github.com/bounswe/bounswe2026group12/issues/694) → [#799 (fix)](https://github.com/bounswe/bounswe2026group12/pull/799). On the first paint after a hard refresh, two concurrent calls would each trigger their own refresh, blacklist the parent token, and the second call would fail with 401. The reliability test suite added in #751 reproduces this with `gevent.spawn`-style concurrent requests; the fix coalesces refresh attempts behind a single in-flight promise and re-queues 401 requests once the token rotates.

**Readiness**

The combined suite — 890 backend Django tests + 794 web Jest tests + 202 mobile Jest/RTL tests (**1,886 tests total**) — covers every endpoint listed in §4.3, every page/screen mounted in production, every regression bug that bit us in the bug-bash rounds (#639 web, #540 web, #691–#705 mobile), and the full Cultural Passport reward graph. CI gates every PR (#469, #477). On the tag `final-milestone`, all three layers were green. The system is ready for an Official Release.

## 4.7 Demo Reflections & Notes

### 4.7.1 Final Demo plan

The wiki-attached demo plan (`docs/final-milestone/demo-plan.md`) runs an **8-minute presentation**: a 3-minute web-platform feature tour followed by a 5-minute "Mert's first day" scenario with three characters (Eren as the host, Mert as a live-registered guest, Sarah as a mobile-app recipe author). The demo plan in the wiki contains:

- Per-second timing
- Pre-seeded data list (Sarah's soda bread, Heritage group, Did You Know story, St. Patrick's Day events, Eren's pre-populated passport)
- Backup plan per failure mode (registration fail → fall back to pre-created Mert account; mobile push fail → switch to web view; etc.)
- Feature → scene matrix tying every shipped feature to a moment in the run

### 4.7.2 Live demo notes (2026-05-14)

- The live registration of "Mert" worked first try; the personalized feed populating with St. Patrick's Day recipes immediately got the strongest reaction from the panel — exactly as anticipated in the rehearsal.
- **Mobile → web push notification arrived within ~2 s of Sarah hitting send.** This was the single most rehearsed beat and it landed cleanly; backup plan (web fallback for Sarah) was on hand but unused.
- Heritage Map "🏛 → Boston pin → Patrick's Cork-to-Boston story" was the headline narrative moment of the demo and the part the panel followed up on in Q&A.
- Two minor visual hiccups during the run, neither user-visible from the back of the room:
  1. The first refresh of the recipe page after Sarah's edit took ~3 s; this was bounded by the prod cache TTL. Not a defect, but worth noting if we run the same demo against staging next time.
  2. The closing banner animation completed half a second before the spoken closing line. Cosmetic only.

### 4.7.3 Reflections (post-demo team retrospective)

- Anchoring the demo around two named people (Mert + Sarah) — not features — was the single biggest improvement over the MVP demo. The audience read "we share cultures" instead of "we have features."
- The **8-minute budget was the right call.** Earlier rehearsals at 12–14 minutes lost the audience on the third feature; cutting to 8 forced us to drop demo of moderation/admin surfaces (rightly kept off-stage) and pre-bake the rating + bookmark fly-through into the tour.
- Two things to take into any next demo of the same product:
  1. **Two pre-rehearsed Q&A answers** were used verbatim ("what stops a user from posting fake heritage?" → moderation queue link; "how do you know a stamp is earned legitimately?" → server-side signal explanation). Saved time and were better than improvising.
  2. **A printable one-pager handout** of the cultural value proposition would have made the post-demo conversations crisper; verbal capture of "what is this for?" left too much to retell.

---

_Cross-references_

- Per-member contributions in plain prose: `05-individual-contributions.md`
- Project review and release notes: `03-project-review.md`
- Test report runbook: `reports/RUN.md`
