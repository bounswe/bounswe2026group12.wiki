# AI Usage — Final Milestone Window

**Companion page:** [Individual Contributions](https://github.com/bounswe/bounswe2026group12/wiki/Individual-Contributions)

## Team norms (agreed practice)

| Practice | Detail |
|----------|--------|
| Allowed uses | Scaffolding, tests, boilerplate, seed JSON, issue specs, DevOps snippets, debugging explanations |
| Required | Human review, run tests locally or in CI, fix wrong assumptions (especially auth, signals, pagination) |
| Not allowed | Merging unreviewed output; putting secrets/API keys in prompts |

---

## Akdağ, Ahmet — Backend / DevOps

**Tools:** Claude Code, Cursor  
**Primary PR themes:** Cultural Passport backend, heritage API, latency budgets, CI, prod compose

### Prompts

**Session A — Passport signals (PR #647, #686)**

> We're on Django 5.2 + DRF. When a `TimelineEvent` is saved with `kind="tried"`, create a `Stamp` for that user and region if one doesn't already exist. Use a `post_save` signal, keep it idempotent on `(user, region)`. Show me the signal + a minimal test.

*Follow-up after first pass:*

> The signal is firing on every TimelineEvent save, not just `tried`. Restrict the receiver and add a guard so we don't double-create stamps on update.

**Session B — Latency regression tests (PR #480–#482)**

> Write Django `APITestCase` tests that fail if `GET /api/recipes/` search takes more than 2 seconds or ingredient dropdown `GET /api/ingredients/` takes more than 1 second on a warm test DB. Use `django.test.utils.override_settings` if needed. Don't mock the DB away completely—I want a real request path.

**Session C — Prod compose healthchecks (PR #485, #836)**

> Add Docker Compose healthchecks for `backend` and `web` in our prod overlay. Backend should hit `/api/health/` or similar; web should check nginx can reach backend. Use intervals that won't flap on a 2GB VPS.

**Session D — E2E / contract scaffolding (PR #746, #753, #744)**

> Generate a contract test module that hits our public JWT auth endpoints: register, login, refresh, logout with blacklist. Assert status codes and that refresh returns a new access token. Match our existing `APITestCase` style in `apps/users/tests.py`.

**Session E — CI backend test speedup (commit `1b56a2e`)**

> Our Django test suite (823 tests) keeps hitting the CI 8-minute timeout. Switch to a fast password hasher under tests, use `manage.py test --parallel auto`, and make `coverage` parallel-aware so we don't lose coverage data. Bump the job timeout slightly as a safety margin. Co-authored with Claude Opus 4.7 — local run dropped from ~2m51s to ~8s.

---

## Altunbulak, Ufuk — Backend QA / Notetaker

**Wiki disclosure:** *not filled*  

---

## Apan, Uygar — Backend

**Wiki disclosure:** Filled  
**Tools:** Claude, Cursor  
**Primary PR themes:** `seed_canonical`, feedback API, avatar, search fields

### Prompts

**Session A — Seed meal_type distribution (PR #856, #858)**

> I have ~84 recipes in `seed_canonical.json`. Assign each a `meal_type` from `breakfast|soup|main|dessert|snack` with a rough 4:3:1 ratio for soup:main:dessert, rest split. Output as JSON patch lines I can paste into the fixture—no made-up recipe titles.

**Session B — Feedback endpoint boilerplate (PR #893)**

> Django REST: `POST /api/feedback/` with fields `message` (required), optional `rating`. Use `ScopedRateThrottle`: 5/hour anonymous per IP, 30/hour authenticated per user. Register model in admin. Match our existing `apps/` layout.

*Follow-up:*

> Throttle isn't applying the authenticated scope—only anon. Fix `get_cache_key` / scope names for JWT users.

**Session C — Avatar upload serializer (PR #866)**

> Extend `User` with optional `ImageField` avatar and `display_name` CharField. Serializer on `PATCH /api/users/me/` must accept multipart. Return absolute URL in profile response like we do for recipe images.

---

## Durak, Ahmet Ayberk — Backend QA

**Wiki disclosure:** *not filled*  

---

## İslam, Mustafa Çağan — Mobile

**Wiki disclosure:** Filled  
**Tools:** Claude, Cursor  
**Primary PR themes:** Cultural Passport mobile stack, Jest setup, JWT refresh

### Prompts

**Session A — Passport scaffold (PR #781–#790)**

> React Native Expo: scaffold a `CulturalPassportScreen` with tabs Cover, Stamps, Cultures, Map, Timeline, Quests. Use our existing theme tokens from `theme/colors`. No API calls yet—static layout only.

**Session B — Journey timeline pagination (PR #789)**

> Wire `JourneyTimeline` to `GET /api/users/me/passport/timeline/` with **cursor** pagination, not page numbers. FlatList `onEndReached`, show loading footer. Service function in `passportService.js`.

*Follow-up:*

> You gave me offset/page pagination. Our backend uses cursor `?cursor=`—rewrite the service and tests.

**Session C — Jest + RTL setup (PR #726, #802)**

> Add Jest config for Expo SDK 54 project under `app/mobile`. React Native Testing Library, mock `expo-router` navigation, one sample test for a button component. Match our eslint if possible.

**Session D — Android emoji bug (#823)**

> On Android, category labels with emoji render as boxes in React Native Text. What are common fixes for Expo SDK 54—fontFamily, strip emoji, or use unicode variant? We're on Hermes.

---

## Ocak, Mustafa — Mobile / Communicator

**Wiki disclosure:** Filled  
**Primary PRs:** #865 passport polish, #881 home search, #895 onboarding align

### Representative prompts

**For PR Reviews**

> See PR X, review what has changed and whether there are any problems or merge conflicts.

**For Documentation**

> Draft a short markdown file for ...specific issue... Bullet format for GitHub wiki.

---

## Özkaya, Eren Can — Web frontend

**Wiki disclosure:** Filled (most detailed)  
**Tools:** Claude Code (CLI), Cursor  
**Primary PR themes:** Home redesign, calendar polish, StarRating, paginated fetch

### Representative prompts

**Session A — StarRating component (PR #843)**

> React 19 CRA component `StarRating`: 5 clickable stars, keyboard accessible, `aria-label` per star, controlled `value` + `onChange`. Optimistic UI optional—keep it dumb first. Include Jest + RTL test file using userEvent **v13** (no `.setup()`).

**Session B — Region map section (PR #885)**

> Build `RegionContentMap` with react-leaflet: hover popover with recipe+story counts, click navigates to `/search?region=<slug>`. Props: `regions` array from API. Use our CSS variables from `global.css`.

**Session C — Home page issue spec (#876)**

> Write a GitHub issue body for home page redesign: region map, weekly recipe/story rails, feedback bar, acceptance criteria checklist. Tone like our other M9 issues, reference genipe design tokens.

**Session D — Paginated recipe list (PR #852)**

> Update `recipeService.fetchRecipes` to pass `page_size=100` and walk pages until empty for admin views. Add tests asserting the param is sent. Messages service should use cursor from thread API.

**Session E — Calendar single-month mode (PR #887)**

> When user picks one month on Cultural Calendar, hide the 12-month grid and show only that month with smooth scroll to detail panel. Tests: filtered state renders one month, legend still visible.

---

## Şimşek, Emirhan — Backend

**Wiki disclosure:** *not filled*  

---

## Tekşen, Dağlar Eren — Web frontend

**Wiki disclosure:** Filled  
**Tools:** Claude, Cursor  
**Primary PR themes:** Passport web tabs, floating chat tray, Explore rework, a11y

### Representative prompts

**Session A — Floating chat tray (PR #719)**

> React: X-style floating message tray docked bottom-right on every page, expands to thread view, uses portal so z-index works above leaflet map. Respect our `AuthContext` for current user. Start with layout + open/close only.

**Session B — Passport tabs MVP (PR #765)**

> Scaffold web tabs for Cultural Passport: Cover, Stats, Stamps, Cultures, Map, Timeline, Quests—fetch from `/api/users/:username/passport/`. Loading and error states. CSS module per existing pages pattern.

**Session C — Keyboard navigation audit (PR #441 area / M6)**

> Audit our recipe edit form for WCAG keyboard flow: tab order, focus ring visible, Escape closes modals. List gaps as markdown checklist against 4.1.2.

**Session D — Contrast spreadsheet (M6)**

> Given these CSS variables from genipe `global.css`, estimate contrast ratios for text on `--color-surface` and `--color-surface-dark`. Flag anything below WCAG AA for body text.

*Follow-up (from wiki):* first pass double-counted some tokens; ratios recomputed manually.

**Session E — Explore rails empty state (PR #864)**

> Explore page should group stories by region in horizontal rails with skeleton loaders. When API returns empty array for a region, show a small empty state—not a crash. Hook into existing `exploreService`.