# M7 — Test & Coverage Report

These are the Milestone 7 test results. Every number here comes from running the actual suites against the M7 codebase, not from CI logs or estimates. The commands used:

- Backend: `coverage run --source=apps manage.py test`, then `coverage report`
- Frontend: `react-scripts test --coverage --watchAll=false`
- Mobile: `jest --coverage`

| Layer    | Test suites | Tests | Statement coverage |
|----------|-------------|-------|--------------------|
| Backend  | n/a         | 856   | **93%**            |
| Frontend | 100         | 846   | **85.45%**         |
| Mobile   | 31          | 206   | **22.24%** (read the note in section 3) |

1908 automated tests, all passing.

---

## 1. Backend coverage

Django's own test runner (`manage.py test`) with `coverage.py`, scoped to the `apps/` package.

```
Ran 856 tests in 212.760s — OK
TOTAL: 4285 statements, 307 missed, 93% covered
```

Per-app highlights:

| App                | Stmts | Cover |
|--------------------|-------|-------|
| users              | 214   | ~99%  |
| recipes            | 1100+ | ~95%  |
| recipes/serializers| 240   | 99%   |
| recipes/views      | 366   | 97%   |
| map_discovery      | 233   | ~98%  |
| messaging          | 197   | ~95%  |
| passport           | 479   | ~97%  |
| cultural_content   | 263   | ~97%  |
| heritage           | 273   | ~94%  |
| search             | 166   | ~96%  |
| stories/views      | 104   | 64%   |
| common/personalization | 127 | 94% |

The three weakest spots: `apps/stories/views.py` at 64%, `apps/notifications/signals.py` at 79%, and the `seed_test_db.py` management command at 0%. That last one is a dev-only seeding script, so no test exercises it on purpose.

---

## 2. Frontend coverage

Jest plus React Testing Library, run through `react-scripts`.

```
Test Suites: 100 passed, 100 total
Tests:       846 passed, 846 total
All files:   85.45% Stmts | 75.72% Branch | 81.25% Funcs | 89.98% Lines
```

Per-directory breakdown:

| Directory               | % Stmts | % Branch | % Funcs | % Lines |
|-------------------------|---------|----------|---------|---------|
| src                     | 100     | 100      | 100     | 100     |
| src/components          | 86.31   | 79.20    | 85.48   | 89.60   |
| src/components/passport | 96.10   | 69.60    | 93.54   | 97.14   |
| src/context             | 95.86   | 88.57    | 75.92   | 98.00   |
| src/hooks               | 96.96   | 100      | 100     | 96.00   |
| src/pages               | 85.06   | 75.82    | 76.95   | 89.02   |
| src/services            | 79.40   | 69.34    | 86.99   | 88.93   |
| src/utils               | 98.78   | 87.32    | 100     | 100     |

What drags the average down: `passportService.js` at 15.78% (a legacy service that's mostly been superseded), the recipe and story create/edit pages in the 71-88% range (big forms, lots of branches), and `moderationService.js` at 70.83%.

---

## 3. Mobile coverage

Jest plus React Native Testing Library, on the `jest-expo` preset.

```
Test Suites: 31 passed, 31 total
Tests:       206 passed, 206 total
All files:   22.24% Stmts | 19.53% Branch | 18.10% Funcs | 22.48% Lines
```

> The 22% headline number needs context. Mobile's `collectCoverageFrom` is set to `src/**/*.{ts,tsx}`, so it counts every screen, navigator and context file, including the UI-only screens we verify by hand (section 4) instead of with Jest. So 22% is the share of the *whole* mobile source tree under unit test. It is not a quality score for the parts we did test. The layers the M7 mobile effort actually targeted, the services, the utils, and the passport/timeline components, sit much higher:

| Directory                 | % Stmts | % Branch | % Funcs | % Lines |
|---------------------------|---------|----------|---------|---------|
| utils                     | 89.76   | 87.61    | 88.23   | 91.91   |
| components/passport       | 81.47   | 73.55    | 82.35   | 83.33   |
| components/ui             | 100     | 40       | 100     | 100     |
| components/cultural       | 58.33   | 70       | 50      | 66.66   |
| components/heritage       | 57.89   | 77.27    | 37.50   | 62.50   |
| services                  | 28.46   | 24.15    | 22.85   | 29.30   |
| screens                   | 8.46    | 6.55     | 7.30    | 8.99    |
| screens/tabs              | 0       | 0        | 0       | 0       |
| navigation / context      | 0       | 0        | 0       | 0       |

The screens themselves are covered by the cross-platform manual checklist in section 4.

---

## 4. Integration and cross-platform results (#535)

Issue #535 was the full integration test, and it is closed. We brought the whole stack up with Docker Compose and checked it in two parts.

Part A was the API contract. We compared the response shape of every endpoint group against the frontend and mobile service files:

| Endpoint group   | Result |
|------------------|--------|
| Auth             | ✅ contract matches web + mobile services |
| Recipes          | ✅ list/detail/create/edit/publish/comments/votes |
| Stories          | ✅ list/detail/create/edit/publish |
| Search & Explore | ✅ `/api/search/`, `/api/explore/events/` |
| Map discovery    | ✅ `/api/map-discovery/regions/`, `/region-content/` |
| Messaging        | ✅ threads, create thread, send message |
| Notifications    | ✅ list, mark-read |
| Cultural content | ✅ daily, categories |
| Lookups          | ✅ regions, ingredients, units, dietary/event tags, religions |

Part B was the cross-platform E2E flow. Same actions, run on web and on mobile:

| Scenario      | Web | Mobile |
|---------------|-----|--------|
| Auth flow (register, login, refresh, logout) | ✅ | ✅ |
| Recipe CRUD (create, publish, search, detail, edit, comment, vote) | ✅ | ✅ |
| Story CRUD (create, link recipe, publish, search, detail, edit) | ✅ | ✅ |
| Messaging (start thread, send, inbox, notification) | ✅ | ✅ |

---

## 5. Bugs found and fixed during M7

| Bug | Where | Root cause | Fix |
|-----|-------|------------|-----|
| Log out row showed the emoji as literal text (`\u{1F6AA}`) | Mobile, `ProfileTabScreen.tsx` | JSX attribute strings don't process escape sequences | Used the raw `🚪` character instead |
| Photos and media images not loading | Mobile, all media | Backend served media over `http://`; Android 9+ blocks cleartext traffic | Added reverse-proxy headers (`SECURE_PROXY_SSL_HEADER`, `USE_X_FORWARDED_HOST`) so media URLs come out as `https://` |
| "Discover by region" map crashed the app | Mobile, standalone APK | `react-native-maps` needs a Google Maps API key in the manifest. Expo Go bundles one, a standalone APK does not | Added `android.config.googleMaps.apiKey` to `app.json` and rebuilt |
| Messages sent on web not visible on mobile | Mobile vs web | Web pointed at the production backend, mobile pointed at a local Docker backend, so two different databases | Pointed the mobile build at production (`EXPO_PUBLIC_API_URL=https://genipe.app`) |
| Linked recipe/story preview showed only a placeholder letter ("R"/"S") | Mobile, `StoryDetailScreen` / `LinkedRecipePreviewCard` | The linked-recipe payload had no image, so the card fell back to an initial | Fetch the linked recipe by id, pass its image into the preview card |
| Linked recipe thumbnail stretched vertically | Mobile, `LinkedRecipePreviewCard.tsx` | Thumb style set width only, no fixed height | Fixed `96×96` thumbnail with `alignSelf: 'center'` |

---

*Milestone 7. Coverage runs: backend 856 tests at 93%, frontend 846 tests at 85.45%, mobile 206 tests at 22.24% (see the section 3 note).*
