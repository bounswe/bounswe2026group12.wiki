# Final Sprint Plan — bounswe2026group12
**Date range:** May 11–12, 2026
**Final Milestone:** May 14, 2026

---

## Purpose

All six milestones are assumed fully implemented. This two-day plan covers the verification, QA, and release-readiness work required before the May 14 final presentation. The goal is to catch integration failures, edge cases, and production issues — not to build new features.

---

## Feature Inventory (Assumed Complete)

| Area | Features |
|------|----------|
| Auth | Register, login, JWT refresh, guest access, protected routes |
| Recipes | CRUD, publish/unpublish, Q&A toggle, ingredient/unit DB, custom submission, amount validation |
| Stories | CRUD, publish, linked recipe, story-recipe bidirectional links |
| Search | Full-text + region filter, rich include/exclude filters (culture, event, diet, ingredient), no-results message |
| Social | Comments & questions, creator notifications, reply notifications, helpful voting, messaging, contactability toggle |
| Personalization | Cultural onboarding wizard, personalized daily feed and home/explore ranking |
| M5 Advanced | Ingredient substitution (hierarchy, type labels, check-off), unit conversion (ingredient-specific, toggle, generic API), shopping list |
| Cultural Discovery | Story-centric home feed, story↔recipe cross-links, map-based discovery, event-based Explore, domain-aware search |
| Daily Content | Daily cultural facts/quizzes/holiday-themed cards, personalized by onboarding profile |
| Profiles | Author profile pages on web and mobile, navigation from post/story cards |
| Data Quality | Culturally grounded seed data (≥15 recipes, ≥10 stories, ≥20 cultural cards), moderated tags |
| NFR | Accessibility, performance budgets, data integrity, server-side auth enforcement, auto-save drafts, moderator review |
| Release | Signed APK, production web build, validated `docker-compose.prod.yml`, release notes at repo root |

---

## Acceptance Criteria

A feature is **verified** when:
1. It works end-to-end on both **web (Chrome)** and **mobile (device or emulator)**, or is documented as platform-specific with justification
2. The primary error case produces a clear message — no crash, no blank screen
3. The relevant backend endpoint returns the correct HTTP status for both success and rejection
4. No regressions observed in previously working areas

---

## May 11 — Core Functionality & Social Features

### Morning: Smoke Tests & Auth (do these first, everything else depends on them)

**Docker & Build:**
- [ ] `docker compose up` — all services start cleanly (db, backend, web)
- [ ] `http://localhost/api/recipes/` returns JSON (not a 502/504)
- [ ] `npm run build` on frontend — no errors
- [ ] `npx expo start` on mobile — loads on emulator/device without errors
- [ ] Run `python manage.py test` — 0 failures, 0 errors
- [ ] Run `python manage.py seed_test_db` on a clean DB — completes without errors; verify ≥15 recipes, ≥10 stories, ≥20 cultural cards exist

**Authentication:**
- [ ] Register with a new email → success, redirected to onboarding or home
- [ ] Register with a duplicate email → clear error message shown
- [ ] Login with correct credentials → tokens issued, home page loads
- [ ] Login with wrong password → error message, no token
- [ ] Access `/recipes/new` (web) or recipe create (mobile) without being logged in → redirected to login
- [ ] JWT silent refresh: stay logged in 6+ minutes, post a comment → no forced logout, action succeeds
- [ ] Logout → access token cleared; protected route redirects to login
- [ ] **Server-side enforcement:** `PATCH /api/recipes/{other_user_id}/` with a valid token for a different user → `403 Forbidden`

---

### Mid-Morning: Recipes & Stories (M2 & M3)

**Recipe CRUD:**
- [ ] Create recipe with all fields (title, description, region, ≥2 ingredients with amount + unit, photo) → publishes, detail page loads
- [ ] Submit with title empty → validation error before submission
- [ ] Set ingredient amount to `0` or `-1` → validation error
- [ ] Submit a new ingredient not in the dropdown → created with `is_approved=False`, usable in the form
- [ ] Edit recipe → form pre-populated; save → changes reflected immediately on detail page; success notification shown
- [ ] Edit button absent when logged in as a different user
- [ ] QA toggle off → Q&A panel hidden for all users on that recipe

**Auto-Save Drafts (4.4.3):**
- [ ] Start editing a recipe, type changes, navigate away without saving
- [ ] Return to edit page → "Restore unsaved changes?" prompt shown
- [ ] Accept → fields populated with the draft; decline → fields show last saved version

**Stories:**
- [ ] Create story (title + body, no linked recipe) → publishes successfully
- [ ] Create story with a linked recipe (search and select in form) → publishes
- [ ] Story detail shows linked recipe preview card with a working link to that recipe
- [ ] Recipe detail shows linked story section with a working link to that story (D.1.2)
- [ ] Edit story → pre-populated form, saves correctly; edit button absent for non-authors

---

### Late Morning: Search & Discovery (M3 + D.4, D.6)

**Basic Search:**
- [ ] Keyword search → results include matching recipes and stories
- [ ] Region filter ("Mediterranean") → results scoped to that region only
- [ ] No-results query → "No results found" message (not a blank page or error)
- [ ] Click a recipe result → navigates to recipe detail; click a story result → navigates to story detail

**Rich Include/Exclude Filters (D.6):**
- [ ] Apply `dietary=vegan` include filter → only vegan-tagged content shown
- [ ] Apply `exclude_ingredient=garlic` → garlic-containing recipes absent from results
- [ ] Combine region + event + dietary (e.g., "Balkan" + "Wedding" + "Vegan") → results satisfy all constraints simultaneously
- [ ] Remove a filter → results update correctly
- [ ] Filters work on both web and mobile

**Domain-Aware Search (D.4):**
- [ ] Entering region "Balkan" + event "Wedding" → results show Balkan region + Wedding event tag
- [ ] Entering region "Persian" + event "Ramadan" → Persian + religious holiday results appear

**Map-Based Discovery (D.2):**
- [ ] Map screen loads with region markers
- [ ] Tap/click a region → region-specific stories and recipes surface
- [ ] Visual theme adapts to the focused region
- [ ] Tapping a result navigates to its detail page

**Event-Based Explore (D.3):**
- [ ] Explore section shows event categories (Weddings, Ramadan, Graduations, etc.)
- [ ] Tapping a category shows content tagged for that event
- [ ] Combining event + cultural context (e.g., "Balkan + Wedding") filters results correctly

---

### Afternoon: Social Features & Personalization (M4 + D.5, D.7, D.9)

**Q&A & Comments:**
- [ ] Post a comment on a recipe → appears immediately
- [ ] Post a question → appears, marked as a question
- [ ] Reply to a question → reply appears nested under the question
- [ ] Mark a reply as "Helpful" → count increments
- [ ] Same user cannot mark the same reply as helpful twice (button disabled or error)
- [ ] **Recipe author** receives an in-app notification for a new question
- [ ] **Question asker** receives an in-app notification when their question is replied to
- [ ] Notification tray on web shows unread count; clicking opens the list

**Messaging:**
- [ ] "Contact Author" button visible on recipe detail when author has contactability enabled
- [ ] Sending a message → thread created, appears in Inbox
- [ ] Inbox lists all threads; clicking one opens the thread view
- [ ] Author toggles contactability **off** → button hidden/disabled for other users
- [ ] Toggle back **on** → button reappears

**Cultural Onboarding (D.5):**
- [ ] After registration, onboarding wizard appears (or user is redirected to it)
- [ ] Wizard saves cultural interests, regional ties, religious preferences, event interests
- [ ] `PATCH /api/users/onboarding/` returns `200` with updated fields

**Personalized Feed & Daily Content (D.5.2, D.7):**
- [ ] User with Balkan regional ties → daily cultural section shows Balkan-tagged cards first
- [ ] User with Ramadan preference → holiday-themed content surfaces
- [ ] Anonymous user → most recent cards shown, no personalization
- [ ] Daily cultural section visible on both web home page and mobile home screen

**Profile Pages (D.9):**
- [ ] Clicking author name on a recipe card navigates to their profile (web and mobile)
- [ ] Clicking author name on a story card navigates to their profile
- [ ] Profile page shows: username, bio, region, published recipes and stories
- [ ] Own profile looks identical whether viewed by self or by another user

---

## May 12 — Advanced Features, NFR & Release Readiness

### Morning: Advanced Recipe Features (M5)

**Ingredient Substitution (3.6.9–3.6.11, 3.6.15–3.6.16):**
- [ ] Recipe detail page has a "Substitute Ingredients" panel
- [ ] Check off available ingredients → panel highlights what needs substitution
- [ ] System suggests alternatives for unchecked ingredients, labelled by type ("Flavor Match", "Texture Match", "Chemical Match")
- [ ] Selecting a substitute → shopping list updates to include the substitute, not the original
- [ ] Shopping list reflects the final set of needed items
- [ ] Test with a known ingredient (e.g., butter) — alternatives shown with type labels
- [ ] Ingredient with no substitution data → graceful "No substitutes available" message (no crash)

**Unit Conversion (3.6.5, 3.6.12–3.6.14):**
- [ ] **Mobile:** "Original / Converted" toggle on recipe detail
- [ ] Converted values are ingredient-specific: `1 cup flour` ≠ `1 cup lentils` by weight
- [ ] Tested conversions: grams→oz, kg→lb, ml→fl oz, liters→qt, cups→ml, tablespoons→ml, teaspoons→ml
- [ ] Unknown unit: toggle has no effect, original value shown (no NaN, no crash)
- [ ] **Web:** Same toggle and behaviour on RecipeDetailPage
- [ ] **Generic API:** `GET /api/convert/?amount=250&from=grams&to=oz` returns the correct value

---

### Mid-Morning: Non-Functional Requirements (M6)

**Accessibility (4.1):**
- [ ] Run Lighthouse on: Home, Recipe Detail, Recipe Create/Edit, Story Detail, Search, Onboarding — target ≥ 70 on each
- [ ] All interactive elements reachable by Tab key; focus ring visible
- [ ] Recipe create/edit form: all labels associated with inputs; tap targets ≥ 44×44pt on mobile
- [ ] Color contrast: primary text on background, error messages, button labels — all ≥ 4.5:1
- [ ] No body text below 14px (audit `global.css` — values like `0.8125rem` ≈ 13px must be raised)
- [ ] Recipe edit flow uses plain-language prompts (elderly-user optimisation, 4.1.3)

**Performance (4.2):**
- [ ] `GET /api/search/` with 20+ results responds within **2 seconds** — measure in Chrome DevTools → Network
- [ ] `GET /api/recipes/ingredients/?search=to` (autocomplete) responds within **1 second**
- [ ] `PATCH /api/recipes/{id}/` (save) completes within **2 seconds**
- [ ] If any endpoint exceeds its budget, add `select_related` / `prefetch_related` in the view and re-test

**Data Integrity & Security (4.3–4.4):**
- [ ] Delete a recipe linked to a story → story's `linked_recipe` becomes null, no 500 error
- [ ] `is_published=False` recipe: anonymous `GET /api/recipes/{id}/` → `404`; author's own request → `200`
- [ ] `is_approved=False` ingredient: absent from `/api/recipes/ingredients/lookup/`; present in Django Admin

**Moderation Flow (D.8.2, 4.4.2):**
- [ ] Submit a new custom ingredient → backend creates it with `is_approved=False`
- [ ] Log in at `/admin/` → ingredient appears under Recipes → Ingredients
- [ ] Approve it → re-test lookup endpoint; ingredient now appears in the dropdown

---

### Afternoon: Release Artifacts & Deployment (D.10)

**Docker & Production Config:**
- [ ] `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d` runs without errors
- [ ] DB migrations run automatically on container start (check `docker-entrypoint.sh`)
- [ ] Image upload saves to the correct media volume; served at `/media/`
- [ ] `curl -I http://genipe.app` → `301 → https://genipe.app`
- [ ] SSL certificate validity: `openssl s_client -connect genipe.app:443 </dev/null 2>/dev/null | openssl x509 -noout -dates` — expiry must be after May 14; if < 7 days remaining, run `certbot renew`
- [ ] `docker compose down` then `up` again — no data loss (volumes persist)

**Mobile Build (D.10.1):**
- [ ] `eas.json` production profile points to the correct API base URL (not localhost)
- [ ] Run `eas build --platform android --profile production`
- [ ] Install the APK/AAB on a physical device or clean emulator
- [ ] Smoke test on device: login → browse feed → view recipe → view story → search → send message

**Release Notes & README (D.10.2):**
- [ ] `README.md` contains: project description, local setup (`docker compose up`), seed data command, demo credentials, production deploy command
- [ ] Release notes cover: what's in the build, known limitations, how to deploy

---

### End of Day 12: Demo Rehearsal

Run the complete scenario **once on web (Chrome desktop) and once on mobile (physical device or fresh emulator)**. Use seed accounts (`cook` / `student`, password: `testpass123`).

**Scenario — 15 steps:**

1. **Guest browse** — open home without logging in; daily cultural section visible; navigate to a recipe and a story
2. **Rich search** — search with region filter "Balkan" + dietary include "Vegan"; results match both constraints
3. **Domain-aware search** — type "Balkan wedding" in search; culturally aligned results appear
4. **Register** — create a new account; onboarding wizard appears; select Balkan cultural interests and Ramadan preferences
5. **Personalized home** — return to home; daily cultural section now surfaces Balkan/Ramadan cards first
6. **Map discovery** — open map screen; tap the Balkan region; region-specific content surfaces
7. **Explore** — open Explore; tap "Wedding" event category; combine with "Balkan" context; see filtered results
8. **Create a recipe** — add title, description, region (Balkan), ≥2 ingredients with amounts/units, photo; publish
9. **Unit conversion** — on recipe detail toggle to "Converted"; verify gram→oz values are correct
10. **Ingredient substitution** — open substitution panel; check off available ingredients; see substitute suggestions with type labels; confirm shopping list updates
11. **Create a story** — link it to the recipe just created; publish; verify recipe detail shows the story link and story detail shows the recipe preview
12. **Q&A interaction** — log in as `student`; post a question on the recipe; switch to `cook`; see notification in the tray; reply; switch back to `student`; confirm reply notification; mark reply as "Helpful"
13. **Messaging** — as `student`, click "Contact Author"; send a message; switch to `cook`; open Inbox; see the thread
14. **Profile navigation** — click `cook`'s name on a recipe card; land on the profile page showing bio, region, and published content
15. **Auto-save draft** — open recipe edit form; type changes; close the tab without saving; reopen the edit page; confirm restore prompt appears and works

**Pre-Demo Cleanup:**
- [ ] Demo DB has seed data loaded (prod or staging)
- [ ] Demo accounts (`student`, `cook`) exist and passwords verified
- [ ] All QA noise (test messages, dummy recipes) cleaned from the demo DB
- [ ] APK installed on the demo device and verified
- [ ] Browser tab pre-opened with the web app as a guest
- [ ] Fallback plan ready in case of network issues (local Docker stack)

---

## Risk Matrix

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Substitution panel empty on demo (no seed data) | Medium | High | Seed ≥10 ingredients with substitution data; verify on May 12 morning |
| Map screen crashes on emulator | Medium | High | Test on physical device; have a screen recording as fallback |
| JWT refresh fails mid-demo | Low | High | Run the 6-min session test on May 11 morning; the fix is already merged |
| APK build fails | Medium | High | Run EAS build on May 12 afternoon; leave the evening as buffer |
| SSL certificate expired on genipe.app | Low | Critical | Check expiry on May 12; renew immediately if < 7 days remaining |
| Production DB migration conflict | Low | High | Run `python manage.py showmigrations` before any prod deploy |
| Seed data feels culturally shallow | Medium | Medium | Use real dish names, authentic events, specific region references |

---

*Plan written: May 7, 2026*
