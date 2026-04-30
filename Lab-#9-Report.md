# Lab 9 Report

**Project:** Cross-Generational Recipe & Food Heritage Platform
**Group:** CMPE 354 — Group 12
**Date:** 2026-04-30

---

## Requirements Review

### Where We Stand Today

The MVP milestone (April 7, 2026) was delivered on time and covered Milestones 1–3 of the SRS. Concretely, the following requirement clusters are implemented and verified end-to-end on the production deployment (Vultr VPS, Dockerised stack, PostgreSQL):

| MVP Cluster | Requirements | Status |
|---|---|---|
| Guest access & public routing | 3.0.1, 3.1.4 | ✅ Done |
| Registration / login / JWT auth | 3.0.2, 3.1.1, 3.1.2, 3.1.3 | ✅ Done |
| Recipe creation, edit, publishing | 3.2.1–3.2.11, 3.6.1, 3.6.2, 3.6.3, 3.6.6, 3.6.7, 3.6.8 | ✅ Done |
| Predefined Ingredient & Unit DB + user submission | 3.7.1–3.7.6 | ✅ Done |
| Search & region filter | 3.3.1–3.3.9 | ✅ Done |
| Stories with linked recipes | 3.5.1–3.5.6 | ✅ Done |

The backend test suite currently contains **104 unit and integration tests** all passing in CI; six frontend defects surfaced during the MVP demo were filed as cross-cutting tech-debt issues (`#TD-01` login flow reliability, `#TD-02` session/timeout refactor, `#TD-03` auth race conditions, plus three smaller UI fixes in `#M4-19`).

### Requirements Targeted for Final Delivery (May 14, 2026)

For the final milestone we will deliver Milestones 4, 5 and 6 in full, plus the six cross-cutting tech-debt items. The detailed plan lives in `new-issues.md` (69 issues total, broken down as M4: 20, M5: 25, M6: 15, TD: 5, QA: 4) and is summarised below.

**Milestone 4 — Social, Interaction & Personalization** (req 3.4.1–3.4.6 + draft D.5–D.7, D.9)
- Notification infrastructure (FCM / APNs + in-app tray) — `#M4-00` (week-1 blocker for everything else in M4)
- Q&A / comments backend, web UI, mobile UI — `#M4-01..03`
- Notifications on new question and reply — `#M4-04..05`
- Helpful / upvote backend + UI — `#M4-06..07`
- Messaging data model, web & mobile screens, contactability toggle — `#M4-08..11`
- Cultural onboarding profile + preference-driven personalization — `#M4-12..14`
- Rich filter API + UI (positive/negative across culture, event, diet, ingredient) — `#M4-15..16`
- Daily cultural content service + home-feed module — `#M4-17..18`
- Profile navigation from cards — `#M4-19`

**Milestone 5 — Advanced Recipe Features & Cultural Discovery** (req 3.6.4, 3.6.5, 3.6.9–3.6.16 + draft D.1–D.4, D.8)
- Ingredient hierarchy model + culturally grounded substitution seed — `#M5-01..02`
- Substitution suggestion API + web/mobile UI — `#M5-03..05`
- Available-ingredient check-off + dynamic shopping list — `#M5-06..07`
- Conversion engine + ingredient-specific density table + `/convert` API — `#M5-08..10`
- Unit toggle UI on web and mobile — `#M5-11..12`
- Story-centric data model and feed (the recipe→story pivot identified post-MVP) — `#M5-13..14`
- Map discovery backend + UI + region-adaptive theming + region-specific surfacing — `#M5-15..19`
- Event-based Explore + event-cultural filter combination + domain-aware search — `#M5-20..23`
- Realistic mock data seed + cultural tag moderation — `#M5-24..25`

**Milestone 6 — Non-Functional Requirements, Polish & Release** (req 4.1.1–4.4.3 + draft D.10)
- Typography & contrast audit (WCAG AA), keyboard navigation, elderly-friendly edit flow — `#M6-01..03`
- Search ≤ 2 s, dropdown ≤ 1 s, save/update ≤ 2 s — `#M6-04..06`
- Unique IDs (UUIDv7/ULID) + recipe↔story referential integrity — `#M6-07..08`
- Server-side edit enforcement audit + moderation queue + auto-save draft & restore — `#M6-09..11`
- Signed APK build, production web deploy, prod compose file, release docs — `#M6-12..15`

### Plan to Address Un-implemented Requirements

The plan is sequenced around three principles: **unblock dependents first**, **front-load risk**, and **leave a full week for QA and release**.

1. **Tech-debt sprint (already in flight, Apr 17 – Apr 24):** `#TD-01..05` clear MVP-demo regressions (login, session, race conditions) and tag the MVP commit (`#TD-04`) so the final report can reference a stable baseline. Done before any M4 feature work.
2. **Week 1 of M4 (Apr 25 – May 1):** Land the two critical-path items first — notification infrastructure (`#M4-00`) and rich filter API (`#M4-15`). If either slips, two M5 items (`#M5-22`, `#M5-23`) slip with them.
3. **Week 2 (May 2 – May 8):** Remaining M4 features (Q&A, messaging, personalization, daily content) and M5 foundations (`#M5-01` ingredient hierarchy, `#M5-08` conversion engine, `#M5-13` story-centric data model). Cultural seed data (`#M5-02`, `#M5-09`, `#M5-24`) reviewed by domain reviewer in parallel.
4. **Week 3 (May 9 – May 11):** Substitution UI, unit toggle, map discovery, event-based Explore, plus all of M6 (accessibility audit, performance benchmarks, security audit, auto-save draft).
5. **Week 4 (May 12 – May 14):** End-to-end integration test scenarios (`#QA-01`), team-wide bug bash (`#QA-02`), demo rehearsal (`#QA-03`), final report (`#QA-04`), signed APK + production deploy (`#M6-12..15`).

Items at risk and our mitigation:
- **`#M5-23` Domain-aware search** — depends on both `#M4-15` and `#M5-20`; if either is late, we ship a reduced version restricted to region+event without diet decomposition.
- **Cultural seed accuracy (`#M5-02`, `#M5-09`)** — no Content team is staffed; backend records sources per item and arranges external review (mentor or named domain contact) before merge; uncited values are blocked at PR review.
- **Notification infra (`#M4-00`)** — must land in week 1; if it slips, Q&A (`#M4-04`/`#M4-05`) and messaging (`#M4-10`) push notifications degrade gracefully to in-app-only and we file a known-gap entry in the final report.

---

## Acceptance Testing Strategy

#### How We Structure Acceptance Tests

Acceptance testing in our project emerges naturally from our GitHub-driven development and testing workflow rather than from a separate QA artifact.

We observe three practical testing layers that correspond to team responsibilities and tooling:

- **API-level acceptance tests (backend).**  
  Backend features are validated through black-box tests written with `pytest` and Django’s `APIClient`. These tests drive the public REST/JWT endpoints using realistic payloads and assert HTTP status codes, response structure, and database state. These tests cover functional requirements describing server behaviour.

- **UI flow tests (web frontend).**  
  User-facing flows such as recipe editing, search & filtering, story creation, and detail views are exercised through Cypress browser tests. These validate behaviour from the user’s perspective and map directly to UX-centric requirements and accessibility/performance expectations.

- **Cross-layer integration through CI.**  
  Because frontend and backend tests run together in CI and every feature PR must include tests before merge, the system is continuously validated as an integrated whole without requiring a separate, manually maintained end-to-end test suite.

Each test is introduced together with the feature that implements the requirement, inside the same issue, branch, and pull request. This provides natural traceability from requirement → issue → implementation → tests through the repository history, consistent with our GitHub Conventions.

Rather than maintaining formal test case documents, we rely on executable automated tests as the authoritative acceptance evidence, supplemented by manual scenario-based checks for accessibility, cultural appropriateness, and elderly usability where automation is insufficient.

### Strategy

Our acceptance testing strategy is **black-box, requirements-aware, and aligned with our GitHub development workflow**.

- **Black-box.** Acceptance tests verify externally observable behaviour against the SRS, not implementation details. A test must pass against any correct implementation and not just the current code paths.

- **Requirements-aware.** Traceability is achieved through our development process: every feature is implemented through a GitHub issue that references requirement IDs from `wiki/Requirements.md`, and the associated tests live in the same feature branch and pull request. This allows reviewers to trace a requirement → issue → implementation → tests directly through the repository history.

- **Process-enforced testing.** As defined in our GitHub Conventions and merging strategy, **no feature branch is merged without tests**. Each implemented feature must include unit tests and, where applicable, API or integration tests. This ensures that all accepted functionality is test-backed before entering the main branch.

- **Risk-prioritised.** Test priority maps to user impact and reversibility:
  - Data-corrupting or authorisation-bypass paths are **Very High**
  - Core user flows (login, search, recipe view, editing) are **High**
  - Secondary flows (previews, empty states) are **Medium**
  - Cosmetic and polish (theme adaptation, animation timing) are **Low**

- **Automate where stable, manual where qualitative.** Functional behaviour is covered by automated tests that gate pull requests. Accessibility (4.1.1–4.1.3), cultural appropriateness (M5-02, M5-25), and elderly-friendliness (M6-03) are validated through structured manual scenario testing, since automated tools capture only a subset of real-world usability barriers.

- **Test ownership follows feature ownership.** The engineer implementing a feature is responsible for writing and maintaining its tests. Because tests are reviewed and merged together with the feature code, they naturally stay in sync with the implementation over time.

### Acceptance Criteria

We use three classes of acceptance criteria, applied cumulatively to every test:

1. **Functional criteria.** The feature performs the behaviour stated in the requirement, including its happy path, its specified validation rules, and its declared error responses. Pre-conditions, inputs, expected outputs and post-conditions are spelled out in the test. *Pass* requires the actual output to match the expected output exactly (status code, body, side effects on the database, navigated route, rendered content); any deviation is a *Fail*.
2. **Non-functional criteria.** Where the requirement specifies a budget — search ≤ 2 s (4.2.1), dropdown ≤ 1 s (4.2.2), save ≤ 2 s (4.2.3) — the test asserts the budget under realistic load. WCAG AA contrast (4.1.1) is verified with axe-core; keyboard navigability (4.1.2) is verified with a scripted Tab-order walk.
3. **Stakeholder / user-perspective criteria.** Acceptance from the user's perspective is anchored in the four user personas in `wiki/Initial-User-Scenarios.md`. For each major feature we name the persona it serves (e.g., *Ayşe, the elder cook* for the recipe edit flow; *Kerem, the curious student* for cultural discovery) and require the test to follow the persona's actual journey for example language, device, prior knowledge, motivation. A test that passes the functional check but contradicts the persona's journey (e.g., demanding terminology an elderly user won't recognise) is reported as a **stakeholder-criteria fail** even when the API or UI strictly conforms to the SRS.

The verdict for any feature is: **functional pass ∧ non-functional pass ∧ stakeholder pass = release-ready**. Anything else feeds back to engineering with a defect ID and a clear failure class.

---

## Data Strategy

### How We Accumulate Test Data

Our test data is a **layered combination of synthetic, curated, and captured data**. Each layer serves a different testing need.

1. **Curated baseline seed (the canonical fixture).** A version-controlled set of stories, recipes, ingredients, units, and users that every developer and CI run starts from. Loaded by a single seeder script (`manage.py seed_canonical`) that wipes and re-populates the test database in under five seconds. This baseline is the source of truth for deterministic acceptance tests — when a test references "user_alice@example.com" or "recipe id 42", that record is guaranteed to exist with known values.
2. **Synthetic volume data (for performance and edge cases).** Generated programmatically with `factory_boy` and a small custom factory layer. Covers the boundary cases the curated baseline cannot reasonably enumerate: 10 000-recipe pagination, 500-ingredient long-tail searches, edge values for ingredient amounts (0.0001, 99 999), and Unicode-heavy free-text descriptions (Turkish characters, emoji, RTL scripts). Used for non-functional tests in `#M6-04..06`.
3. **Culturally curated content (for cultural-discovery and substitution flows).** A hand-curated dataset assembled from Turkish, Mediterranean and Balkan cuisines — substitute pairs (`#M5-02`), per-ingredient density values (`#M5-09`), event-tagged stories (`#M5-20`), regional theming references (`#M5-18`). Each entry is sourced (USDA, TürKomp, named cultural references) and reviewed before merge; uncited values are blocked at PR review. This dataset feeds both the live application seed and the acceptance tests for `#M5-01..23`.
4. **Replayed real-user data (for resilience).** Anonymised payload captures from the MVP staging environment — mostly malformed inputs, oversize uploads, and rare client-version combinations — replayed against the API to catch regressions the curated and synthetic layers miss.

### Synthetic vs Existing Datasets

We use **both, deliberately**:

- **Synthetic** for anything where realism matters less than coverage and reproducibility — auth flows, validation errors, performance ceilings, pagination boundaries. Cheap to generate, deterministic, easy to vary.
- **Existing / curated** for anything where cultural accuracy or stakeholder believability matters — recipes, stories, ingredient relationships, regional content. We do not have an off-the-shelf dataset that fits the project's cross-generational, cross-cultural scope, so the curated layer is hand-built (with sources) rather than imported.

We explicitly **do not use scraped public recipe corpora** as primary test data. They tend to be culturally narrow (US-Western dominant), unsourced for ingredient densities, and risk introducing licensing complications. They are useful only as inspiration for the curated set.

### Methodologies

Test data is constructed and exercised using established testing methodologies, applied to whichever layer fits:

- **Equivalence partitioning.** Inputs are grouped into classes that the system should treat alike (e.g., positive integer amounts, zero, negative, non-numeric); one representative per class is used in API tests for `#3.7.6`.
- **Boundary value analysis.** Around every numeric and length boundary (ingredient amount > 0, recipe title length, story body length, search latency budget), tests probe the value at, just below, and just above the boundary.
- **Scenario-based testing.** Full user journeys derived from `wiki/Initial-User-Scenarios.md` are scripted as E2E tests (`#QA-01`).
- **Requirements-based testing.** The coverage matrix (every requirement → at least one test) drives test creation; gaps are visible.
- **Negative testing.** Authorisation, validation, and rate-limit paths are exercised with malformed and adversarial inputs (non-author editing someone else's recipe, submitting a 0-amount ingredient, registering a duplicate email).
- **Exploratory testing.** Once during the bug-bash session in week 4 (`#QA-02`), the entire team uses the staging environment as real users with structured charters but no fixed scripts — the best way we know to surface UX issues that scripted tests miss.

### Validating That Test Data Reflects Realistic Usage

Realism is not assumed; it is verified through three complementary checks:

1. **Persona alignment review.** For each major test fixture, we walk through the four user scenarios in `wiki/Initial-User-Scenarios.md` and confirm the data lets each persona complete their journey. If Ayşe (elder cook) cannot find a recipe she would plausibly upload, the seed is missing a culturally relevant item and is amended.
2. **Domain-reviewer sign-off.** Cultural-content fixtures (`#M5-02`, `#M5-09`, `#M5-24`) are reviewed by a named domain contact (project mentor or external cultural reviewer) before merge. The review note is linked from the PR; merging without sign-off is blocked.
3. **Production-shape sampling.** Once the MVP went live, we periodically pull anonymised aggregate distributions from the production DB (recipe length, ingredient count per recipe, story-to-recipe linkage rate, search query patterns) and confirm the synthetic and curated layers produce data within the same envelopes. Where they diverge, factories are tuned so synthetic data tracks production reality.

The combined effect is that an acceptance test passing locally has a high probability of also passing against real-user data in production, and a failure surfaces a real defect rather than an artefact of unrealistic fixtures.

---

## Example Acceptance Tests

Below is one acceptance test per team member, written in the lecture-introduced structured format.

---

### TC_API_AUTH_001 — Successful login returns a valid JWT and 200 OK

| Field | Value |
|---|---|
| **Test case ID** | TC_API_AUTH_001 |
| **Name / Title** | Successful login returns a valid JWT and 200 OK |
| **Test Priority** | Very High |
| **Name of Module** | Backend — Authentication (`apps.users`) |
| **Designed by** | Ahmet Akdağ |
| **Date designed** | 2026-04-29 |
| **Executed by** | Ahmet Akdağ |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify that a registered user can log in via `POST /api/auth/login/` with valid credentials and receives a structurally valid, signature-verifiable JWT access token plus a refresh token. |
| **Pre-condition** | A user exists in the database with email `alice@example.com` and password `Recipe!2026` (created via the canonical seed). The Django app and PostgreSQL container are running. |
| **Dependencies** | None. |
| **Test Steps** | 1. Construct a POST request to `/api/auth/login/` with JSON body `{"email":"alice@example.com","password":"Recipe!2026"}`. <br>2. Send the request. <br>3. Parse the response body. <br>4. Decode the `access` token using the public key and the configured algorithm (HS256). <br>5. Inspect the decoded claims. |
| **Test Data** | `{"email":"alice@example.com","password":"Recipe!2026"}` |
| **Expected Results** | HTTP status 200. Response body contains `access` and `refresh` string fields. Decoded `access` token contains `user_id` matching Alice's ID, an `exp` claim within the configured access-token lifetime, and a valid signature. |
| **Actual Result** | HTTP 200; `access` and `refresh` returned; decoded `access` carried `user_id=42` and `exp = now + 60min`; signature verified. |
| **Post-Condition** | No state change in the DB except the `last_login` timestamp on the user record. No session created server-side (stateless JWT). |
| **Automated** | Yes (pytest, `apps/users/tests/test_auth_endpoints.py::test_login_returns_valid_jwt`) |
| **Link / Defect ID** | N/A (passing) |
| **Requirement** | 3.0.2, 3.1.1 |
| **Status** | Pass |
| **Notes** | Negative paths (wrong password, unknown email, locked account) are covered by sibling tests in the same file. |

---

### TC_API_REC_002 — Non-author cannot update someone else's recipe (server-side enforcement)

| Field | Value |
|---|---|
| **Test case ID** | TC_API_REC_002 |
| **Name / Title** | Non-author receives 403 when attempting to update another user's recipe |
| **Test Priority** | Very High |
| **Name of Module** | Backend — Recipes (`apps.recipes`) |
| **Designed by** | Ufuk Altunbulak |
| **Date designed** | 2026-04-29 |
| **Executed by** | Ufuk Altunbulak |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify that the recipe-update endpoint enforces author-only authorisation server-side, independently of any UI restriction. A second logged-in user must be rejected when updating a recipe they do not own. |
| **Pre-condition** | Two seeded users: Alice (`user_id=42`) — author of recipe `recipe_id=101` "Mercimek Çorbası"; Bob (`user_id=43`) — not the author. Both have valid JWTs. |
| **Dependencies** | TC_API_AUTH_001 (login flow must work to obtain Bob's token). |
| **Test Steps** | 1. Authenticate as Bob (use his JWT in the `Authorization: Bearer …` header). <br>2. Send `PATCH /api/recipes/101/` with body `{"title":"Hacked Title"}`. <br>3. Read the response status and body. <br>4. Send `GET /api/recipes/101/` (anonymous). <br>5. Assert the title is unchanged. |
| **Test Data** | `Authorization: Bearer <Bob's JWT>` ; body `{"title":"Hacked Title"}` |
| **Expected Results** | HTTP 403 Forbidden with `{"detail":"You do not have permission to perform this action."}`. The recipe's title in the DB and on `GET /api/recipes/101/` remains `"Mercimek Çorbası"`. |
| **Actual Result** | HTTP 403 returned; recipe title unchanged on subsequent GET. |
| **Post-Condition** | DB unchanged. No audit-log side effect besides the standard request log. |
| **Automated** | Yes (pytest, `apps/recipes/tests/test_recipe_authz.py::test_non_author_cannot_patch`) |
| **Link / Defect ID** | N/A (passing); related to `#M6-09` server-side edit enforcement audit |
| **Requirement** | 3.2.5, 4.4.1 |
| **Status** | Pass |
| **Notes** | This is the IDOR-prevention test. It must remain in the suite even after `#M6-09` audit fixes; do not delete. |

---

### TC_API_ING_003 — User-submitted ingredient is created with `pending_review` status

| Field | Value |
|---|---|
| **Test case ID** | TC_API_ING_003 |
| **Name / Title** | New ingredient submitted by a user enters the moderation queue and is not visible in the public dropdown until approved |
| **Test Priority** | High |
| **Name of Module** | Backend — Ingredients (`apps.ingredients`) |
| **Designed by** | Ahmet Ayberk Durak |
| **Date designed** | 2026-04-29 |
| **Executed by** | Ahmet Ayberk Durak |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify that when an authenticated user submits a previously unknown ingredient via the recipe-creation flow, the ingredient is persisted with `status='pending_review'`, surfaces in the moderation queue, and does **not** appear in the public ingredient dropdown until a moderator approves it. |
| **Pre-condition** | Authenticated user Alice. Ingredient "Sumak Tozu" does not exist in the DB. Moderator user Mehmet exists with the `is_moderator` flag. |
| **Dependencies** | TC_API_AUTH_001. |
| **Test Steps** | 1. As Alice, `POST /api/ingredients/submit/` with `{"name":"Sumak Tozu"}`. <br>2. Assert HTTP 201 and that the response body contains `status: "pending_review"`. <br>3. As an anonymous user, `GET /api/ingredients/?search=sumak`. Expect "Sumak Tozu" to **not** appear. <br>4. As Mehmet (moderator), `GET /api/admin/ingredients/queue/`. Expect "Sumak Tozu" to appear. <br>5. As Mehmet, `POST /api/admin/ingredients/{id}/approve/`. Expect HTTP 200. <br>6. As an anonymous user, repeat step 3. Expect "Sumak Tozu" to now appear. |
| **Test Data** | `{"name":"Sumak Tozu"}` ; moderator action body: `{}` |
| **Expected Results** | Steps 1–5 produce the responses above. After step 6, the ingredient is publicly visible with `status='approved'`. |
| **Actual Result** | All steps produced expected responses. Ingredient transitioned `pending_review → approved`; visibility flipped on approval. |
| **Post-Condition** | DB contains "Sumak Tozu" with `status='approved'`, `submitted_by=Alice`, `approved_by=Mehmet`, `approved_at` timestamp populated. |
| **Automated** | Yes (pytest, `apps/ingredients/tests/test_user_submission.py::test_pending_then_approved_flow`) |
| **Link / Defect ID** | N/A; foundational coverage for `#M6-10` moderation queue |
| **Requirement** | 3.7.4, 4.4.2 |
| **Status** | Pass |
| **Notes** | Same behaviour applies to user-submitted units (3.7.5); covered by a sibling test. |

---

### TC_API_STORY_004 — Story creation with linked recipe persists the link and renders bidirectionally

| Field | Value |
|---|---|
| **Test case ID** | TC_API_STORY_004 |
| **Name / Title** | Story published with a linked recipe persists `linkedRecipeId` and is reachable from both directions |
| **Test Priority** | High |
| **Name of Module** | Backend — Stories (`apps.stories`) |
| **Designed by** | Emirhan Şimşek |
| **Date designed** | 2026-04-29 |
| **Executed by** | Emirhan Şimşek |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify that an authenticated user can publish a story that links to an existing recipe, the story API returns the linked recipe preview, the recipe API surfaces the story as a back-link, and validation rejects publishing without required fields. |
| **Pre-condition** | Authenticated user Alice; recipe `recipe_id=101` "Mercimek Çorbası" exists and is published. |
| **Dependencies** | TC_API_AUTH_001. |
| **Test Steps** | 1. As Alice, `POST /api/stories/` with `{"title":"Anneannemin Çorbası","body":"Köyde her cuma…","linkedRecipeId":101}`. <br>2. Assert HTTP 201 and the response body includes `id`, `title`, `body`, `linkedRecipe.id=101`, `linkedRecipe.title="Mercimek Çorbası"`. <br>3. `GET /api/stories/{new_story_id}/`; assert linked-recipe preview is present. <br>4. `GET /api/recipes/101/`; assert the response includes the new story id under `linkedStories`. <br>5. Negative case: `POST /api/stories/` with `{"body":"missing title","linkedRecipeId":101}` → expect HTTP 400. |
| **Test Data** | Positive: `{"title":"Anneannemin Çorbası","body":"Köyde her cuma…","linkedRecipeId":101}` ; Negative: `{"body":"missing title","linkedRecipeId":101}` |
| **Expected Results** | Step 1: HTTP 201. Steps 2–4: data and back-links as above. Step 5: HTTP 400 with `{"title":["This field is required."]}`. |
| **Actual Result** | All assertions held. |
| **Post-Condition** | Story persisted with `author=Alice`, `linkedRecipeId=101`, `published_at` set. Foreign-key constraint between Story and Recipe enforced. |
| **Automated** | Yes (pytest, `apps/stories/tests/test_story_endpoints.py::test_story_with_linked_recipe`) |
| **Link / Defect ID** | N/A; foundational coverage for `#M6-08` referential integrity |
| **Requirement** | 3.5.1, 3.5.2, 3.5.3, 3.5.4, 3.3.9 |
| **Status** | Pass |
| **Notes** | The bidirectional back-link in step 4 will need re-verification once `#M5-13` story-centric data model lands; the contract may flip from `linkedStories[]` on Recipe to `recipes[]` on Story. |

---

### TC_API_QA_005 — Comment endpoint rejects posts when author has disabled Q&A

| Field | Value |
|---|---|
| **Test case ID** | TC_API_QA_005 |
| **Name / Title** | `POST /recipes/{id}/comments` returns 403 when the recipe's `qaEnabled` flag is false |
| **Test Priority** | High |
| **Name of Module** | Backend — Comments / Q&A (`apps.comments`) — *upcoming, M4-01* |
| **Designed by** | Uygar Apan (`roboticrustacean`) |
| **Date designed** | 2026-04-29 |
| **Executed by** | N/A — feature scheduled for `#M4-01` (week 1 of M4 sprint) |
| **Date of Execution** | N/A |
| **Description of Test** | Verify the recipe-creator's Q&A toggle is enforced server-side: when `qaEnabled=false` on a recipe, any attempt by an authenticated user to POST a comment or question is rejected with HTTP 403 and an explicit reason. |
| **Pre-condition** | Recipe `recipe_id=101` exists and its `qaEnabled` field is set to `false` by author Alice. Authenticated user Bob holds a valid JWT. The Comment model and endpoints from `#M4-01` are deployed. |
| **Dependencies** | TC_API_AUTH_001; `#M4-01` Comment schema & API. |
| **Test Steps** | 1. As Bob, `POST /api/recipes/101/comments/` with `{"type":"question","body":"Hangi un kullandın?"}`. <br>2. Assert response. <br>3. As Alice, `PATCH /api/recipes/101/` with `{"qaEnabled":true}`. <br>4. As Bob, retry step 1. <br>5. Assert response. |
| **Test Data** | `{"type":"question","body":"Hangi un kullandın?"}` |
| **Expected Results** | Step 2: HTTP 403 with `{"detail":"Q&A is disabled for this recipe."}`. No comment row created. Step 5: HTTP 201 with the created comment payload. |
| **Actual Result** | N/A (test designed; will run when `#M4-01` lands). |
| **Post-Condition** | After step 5 the Comment table contains exactly one row tied to recipe 101 and author Bob. |
| **Automated** | Yes (planned, `apps/comments/tests/test_qa_toggle.py::test_post_blocked_when_disabled`) |
| **Link / Defect ID** | Linked to `#M4-01` |
| **Requirement** | 3.4.1, 3.2.1 |
| **Status** | Not yet executed (designed) |
| **Notes** | This is one of the first tests that should run as soon as the M4-01 PR opens; it is the regression guard against silently dropping the `qaEnabled` enforcement when the comment endpoint evolves. |

---

### TC_UI_EDIT_006 — Recipe Edit Page pre-populates fields and persists changes

| Field | Value |
|---|---|
| **Test case ID** | TC_UI_EDIT_006 |
| **Name / Title** | Recipe author opens Edit Page, sees existing data pre-filled, makes changes, saves, sees confirmation and updated detail view |
| **Test Priority** | Very High |
| **Name of Module** | Frontend (Web) — Recipe Edit (`/recipes/:id/edit`) |
| **Designed by** | Eren Can Özkaya |
| **Date designed** | 2026-04-29 |
| **Executed by** | Eren Can Özkaya |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify the end-to-end edit flow on web: author navigates from her recipe detail to Edit, the form is pre-populated with the current title, description, and ingredient rows (each with amount and unit), she modifies the description and one ingredient amount, saves, sees a success toast, and the detail page reflects the updated values. |
| **Pre-condition** | Alice is logged in. Recipe `recipe_id=101` "Mercimek Çorbası" is hers and has 5 ingredients. |
| **Dependencies** | TC_API_AUTH_001 (Alice must be able to log in). |
| **Test Steps** | 1. Navigate to `/recipes/101`. Verify the three-dot menu is visible. <br>2. Click three-dot → "Edit". Expect navigation to `/recipes/101/edit`. <br>3. Assert: title input contains "Mercimek Çorbası"; description textarea contains the seeded description; 5 ingredient rows are rendered, each with the correct ingredient name in the dropdown and the correct amount + unit. <br>4. Change description from "…" to "Köy mercimeği ile yapılır.". <br>5. Change the amount of the first ingredient from `1` to `2`. <br>6. Click "Save". <br>7. Assert a success toast with text "Recipe updated" appears. <br>8. Assert navigation to `/recipes/101`. <br>9. Assert the detail page shows the new description and the new amount on the first ingredient. |
| **Test Data** | Description: "Köy mercimeği ile yapılır." ; Ingredient 1 amount: 2 |
| **Expected Results** | All steps render and behave as listed; the detail page shows the updated description and amount immediately after save. |
| **Actual Result** | All assertions passed in Cypress run. |
| **Post-Condition** | Recipe 101's `description` and `ingredients[0].amount` updated in the DB. `updated_at` advanced. |
| **Automated** | Yes (Cypress, `cypress/e2e/recipe_edit_flow.cy.ts`) |
| **Link / Defect ID** | N/A (passing) |
| **Requirement** | 3.2.2, 3.2.3, 3.2.4, 3.2.5, 3.2.6, 4.1.3 |
| **Status** | Pass |
| **Notes** | A separate test (TC_UI_EDIT_006b) verifies that opening `/recipes/101/edit` while logged in as Bob produces a 403 view, complementing the API-level test TC_API_REC_002. |

---

### TC_UI_SRCH_007 — Region filter empty-state and filter-adjustment flow

| Field | Value |
|---|---|
| **Test case ID** | TC_UI_SRCH_007 |
| **Name / Title** | Search with a region that has no content shows the empty-state message and lets the user adjust and re-search |
| **Test Priority** | High |
| **Name of Module** | Frontend (Web) — Search & Discovery (`/search`) |
| **Designed by** | Mustafa Ocak |
| **Date designed** | 2026-04-29 |
| **Executed by** | Mustafa Ocak |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify the home-page search bar with region filter: a region known to have no seeded content yields the documented empty-state message; selecting a different region with content yields a result list whose cards include title, thumbnail and region tag and are clickable through to the detail page. |
| **Pre-condition** | Canonical seed loaded: region "Karadeniz" has ≥ 3 published recipes; region "Antarctica" (test-only) has 0. Anonymous user (no login required per 3.1.4). |
| **Dependencies** | None. |
| **Test Steps** | 1. Navigate to the home page `/`. <br>2. Click the search bar; assert the region dropdown is visible. <br>3. Select region "Antarctica" from the dropdown. <br>4. Submit the search (Enter or Search button). <br>5. Assert URL is `/search?region=Antarctica`. <br>6. Assert the empty-state component is rendered with the text "No results match this filter. Try another region." <br>7. Click "Adjust filters" affordance; assert focus returns to the region dropdown. <br>8. Select "Karadeniz". Submit. <br>9. Assert ≥ 3 result cards rendered, each with a title, a thumbnail `<img>` with non-empty `alt`, and a "Karadeniz" region tag chip. <br>10. Click the first result. <br>11. Assert navigation to `/recipes/{id}` (or `/stories/{id}`) matching the clicked card. |
| **Test Data** | Region values: `"Antarctica"`, `"Karadeniz"` |
| **Expected Results** | Empty-state visible at step 6; result cards meet the structural assertions at step 9; navigation succeeds at step 11. |
| **Actual Result** | All assertions passed. |
| **Post-Condition** | No state change. |
| **Automated** | Yes (Cypress, `cypress/e2e/search_region_filter.cy.ts`) |
| **Link / Defect ID** | N/A (passing) |
| **Requirement** | 3.3.1, 3.3.2, 3.3.3, 3.3.4, 3.3.5, 3.3.6, 3.3.7, 3.3.8 |
| **Status** | Pass |
| **Notes** | Performance assertion (results render within 2 s, requirement 4.2.1) is covered by a separate Lighthouse-driven test in the same suite. |

---

### TC_UI_STORY_008 — Create story with mini-search-selected linked recipe

| Field | Value |
|---|---|
| **Test case ID** | TC_UI_STORY_008 |
| **Name / Title** | User creates a story, finds and links one of her own recipes via the inline mini-search, publishes, and sees the linked recipe preview on the story detail page |
| **Test Priority** | High |
| **Name of Module** | Frontend (Web) — Story Creation (`/stories/new`) |
| **Designed by** | Mustafa Çağan İslam |
| **Date designed** | 2026-04-29 |
| **Executed by** | Mustafa Çağan İslam |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify the story-creation flow including the recipe-linking mini-search: an authenticated user fills title and body, opens the linked-recipe mini-search, types a query, selects a result, publishes, and the resulting story-detail page shows a clickable preview card of the linked recipe. |
| **Pre-condition** | Alice is logged in. Recipe `recipe_id=101` "Mercimek Çorbası" exists (hers). |
| **Dependencies** | TC_API_AUTH_001. |
| **Test Steps** | 1. Navigate to `/stories/new`. <br>2. Type "Anneannemin Çorbası" into the title input. <br>3. Type "Köyde her cuma akşamı…" into the body textarea. <br>4. Click "Link a recipe". Assert the mini-search modal opens. <br>5. Type "merc" in the mini-search input. Assert "Mercimek Çorbası" appears in the dropdown. <br>6. Click "Mercimek Çorbası". Assert the modal closes and a chip "Linked: Mercimek Çorbası" is shown next to the title. <br>7. Click "Publish". <br>8. Assert navigation to `/stories/{new_id}`. <br>9. Assert the linked-recipe preview card is rendered with title "Mercimek Çorbası" and a thumbnail. <br>10. Click the preview. <br>11. Assert navigation to `/recipes/101`. <br>12. Negative leg: navigate back to `/stories/new`, leave title empty, click "Publish"; assert inline validation message "Title is required." and that no navigation occurs. |
| **Test Data** | Title: "Anneannemin Çorbası" ; Body: "Köyde her cuma akşamı…" ; Mini-search query: "merc" |
| **Expected Results** | All steps render and behave as listed; the negative leg blocks publish with an inline message. |
| **Actual Result** | All assertions passed. |
| **Post-Condition** | New story persisted with `author=Alice`, `linkedRecipeId=101`. |
| **Automated** | Yes (Cypress, `cypress/e2e/story_create_with_link.cy.ts`) |
| **Link / Defect ID** | N/A (passing) |
| **Requirement** | 3.5.1, 3.5.2, 3.5.3, 3.5.4, 3.5.5, 3.5.6, 3.3.9 |
| **Status** | Pass |
| **Notes** | The mini-search component is reused by `#M5-14` story-centric feed; this test will need an update once the data-model pivot lands. |

---

### TC_UI_RECIPE_009 — Recipe detail page renders video, description, ingredients, and linked story

| Field | Value |
|---|---|
| **Test case ID** | TC_UI_RECIPE_009 |
| **Name / Title** | Recipe detail page renders all required components (video player, description, ingredient list, linked-story preview) for an anonymous viewer |
| **Test Priority** | High |
| **Name of Module** | Frontend (Web) — Recipe Detail (`/recipes/:id`) |
| **Designed by** | Dağlar Tekşen |
| **Date designed** | 2026-04-29 |
| **Executed by** | Dağlar Tekşen |
| **Date of Execution** | 2026-04-30 |
| **Description of Test** | Verify that an anonymous (unauthenticated) visitor can open a published recipe detail page and see all the components required by 3.6.8: an embedded playable video, the free-text description, the structured ingredient list with amounts and units, and — when present — a linked-story preview. The three-dot author-only menu must **not** be visible. |
| **Pre-condition** | Recipe `recipe_id=101` "Mercimek Çorbası" exists, is published, has video URL, description, 5 ingredients, and is linked from story `story_id=7`. The viewer is anonymous (cleared session). |
| **Dependencies** | None. |
| **Test Steps** | 1. Navigate to `/recipes/101` with no auth cookie / token. <br>2. Assert the page renders without redirecting to `/login`. <br>3. Assert a `<video>` element is present, its `src` is non-empty, and its controls are enabled. <br>4. Assert the description block renders the expected text. <br>5. Assert the ingredient list contains 5 rows, each with name, amount, and unit. <br>6. Assert a "Linked story" preview card is rendered, titled and clickable. <br>7. Click the preview; assert navigation to `/stories/7`. <br>8. Assert the three-dot author-only menu is **not** present anywhere on the page. <br>9. Performance: assert the page's largest contentful paint is ≤ 2 s under normal load. |
| **Test Data** | None (read-only flow). |
| **Expected Results** | All structural assertions hold; the author-only menu is absent; LCP within budget. |
| **Actual Result** | All assertions passed. |
| **Post-Condition** | No state change. |
| **Automated** | Yes (Cypress + Lighthouse, `cypress/e2e/recipe_detail_anon.cy.ts`) |
| **Link / Defect ID** | N/A (passing) |
| **Requirement** | 3.0.1, 3.1.4, 3.6.8, 3.5.5, 3.5.6, 3.2.2, 4.2.1 |
| **Status** | Pass |
| **Notes** | When `#M5-13` story-centric pivot lands, this test will be split: one flow for recipe-as-supporting-element under a story, one for the standalone recipe view. |

## **Individual Contributions**

### [Ahmet Akdağ](https://github.com/bounswe/bounswe2026group12/wiki/Ahmet-Akdağ)
* Coordinated Lab 9 deliverable.
* Drafted the Requirements Review section against the post-MVP issue inventory in `new-issues.md`.
* Authored **TC_API_AUTH_001** covering the JWT login contract from the auth module he owns.

### [Ufuk Altunbulak](https://github.com/bounswe/bounswe2026group12/wiki/Ufuk-Altunbulak)
* Authored **TC_API_REC_002** covering server-side authorisation on recipe updates.
* Contributed the "negative testing" methodology paragraph to the Data Strategy section.
* Reviewed the requirement-traceability matrix.

### [Uygar Apan](https://github.com/bounswe/bounswe2026group12/wiki/Uygar-Apan)
* Created lab 9 report wiki page using the template.
* Authored **TC_API_QA_005** designing the Q&A-toggle enforcement test ahead of `#M4-01` implementation.
* Drafted the Acceptance Testing Strategy paragraph on requirements-traceability.
* Built the coverage matrix entry for M4 backend work.

### [Ahmet Ayberk Durak](https://github.com/bounswe/bounswe2026group12/wiki/Ahmet-Ayberk-Durak)
* Authored **TC_API_ING_003** covering the user-submitted ingredient moderation flow.
* Drafted the section on moderation-aware test data fixtures.
* Validated the ingredient-DB seeder against the fixture.

### [Mustafa Çağan İslam](https://github.com/bounswe/bounswe2026group12/wiki/Mustafa-Çağan-İslam)
* Authored **TC_UI_STORY_008** covering story creation with linked-recipe mini-search.
* Contributed the "scenario-based testing" methodology paragraph.
* Aligned the mini-search test with the upcoming `#M5-14` data-model change.

### [Mustafa Ocak](https://github.com/bounswe/bounswe2026group12/wiki/Mustafa-Ocak)
* Authored **TC_UI_SRCH_007** covering region-filter empty-state and result-list rendering.
* Drafted the Acceptance Testing Strategy paragraphs on the three-layer structure and risk-prioritisation.
* Confirmed Lighthouse integration for the performance assertions.

### [Eren Can Özkaya](https://github.com/bounswe/bounswe2026group12/wiki/Eren-Can-Özkaya)
* Authored **TC_UI_EDIT_006** covering the recipe-edit happy path on web.
* Contributed the user-perspective acceptance-criteria sub-section anchored in `Initial-User-Scenarios.md`.
* Drove the Cypress fixture conventions used across the UI tests.

### [Emirhan Şimşek](https://github.com/bounswe/bounswe2026group12/wiki/Emirhan-Şimşek)
* Authored **TC_API_STORY_004** covering story creation with a linked recipe.
* Contributed the "production-shape sampling" sub-section under data realism validation.
* Verified the staging-env replay capture pipeline.

### [Dağlar Eren Tekşen](https://github.com/bounswe/bounswe2026group12/wiki/Dağlar-Eren-Tekşen)
* Authored **TC_UI_RECIPE_009** covering the anonymous recipe-detail render and its embedded video.
* Contributed the accessibility paragraph on WCAG AA + keyboard checks.
* Coordinated the manual-test checklist for the elderly-friendly edit flow (`#M6-03`).
