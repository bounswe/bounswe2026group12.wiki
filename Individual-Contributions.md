# 5. Individual Contributions

> Final Milestone, bounswe2026group12. All contributions listed below were made since the previous milestone cut-off (M5/M6 due date, **2026-05-07**) and are present in the `final-milestone` tag of 2026-05-12. Member subsections are **sorted alphabetically by surname.** Each member's lists are kept to the **Top 3 per category** strict limit defined in the deliverables spec.
>
> Inactive members (no merges in the window) are still listed with a single line acknowledging the lack of activity, per the format guide.

---

## Akdağ, Ahmet (Backend / DevOps)

### Responsibilities

Backend feature lead and DevOps owner. Responsible for the API surface, database models, server-side ranking & latency budgets, deployment pipeline (Docker Compose, CI, signed APK build, healthchecks), and the canonical-seed system.

### Main Contributions

- Designed and shipped the **Cultural Passport backend** end to end: data model (`Stamp`, `Quest`, `Level`, `Timeline` events), signal handlers that derive stamps from user actions, public read endpoint and authenticated action endpoints, level-aware theme resolver ([#647](https://github.com/bounswe/bounswe2026group12/pull/647), [#686](https://github.com/bounswe/bounswe2026group12/pull/686)).
- Built the **Heritage backend stack**: Heritage groups + journey steps + facts, the `is_heritage` / `heritage_notes` fields on `Recipe`, the endangered-heritage tag system, the zoom-to-region and region-recipes endpoints ([#630](https://github.com/bounswe/bounswe2026group12/pull/630), [#635](https://github.com/bounswe/bounswe2026group12/pull/635), [#683](https://github.com/bounswe/bounswe2026group12/pull/683), [#685](https://github.com/bounswe/bounswe2026group12/pull/685), [#742](https://github.com/bounswe/bounswe2026group12/pull/742)).
- Tightened the **server-side contract**: latency budgets for dropdown / search / save ([#480](https://github.com/bounswe/bounswe2026group12/pull/480), [#481](https://github.com/bounswe/bounswe2026group12/pull/481), [#482](https://github.com/bounswe/bounswe2026group12/pull/482)), recipe ↔ story referential integrity ([#484](https://github.com/bounswe/bounswe2026group12/pull/484)), pagination tiebreaker for stable ordering ([#785](https://github.com/bounswe/bounswe2026group12/pull/785)), JWT session lifecycle ([#744](https://github.com/bounswe/bounswe2026group12/pull/744)).
- Hardened **DevOps**: production-grade Docker Compose with healthchecks ([#485](https://github.com/bounswe/bounswe2026group12/pull/485)), deploy-time seeding split into a separate workflow ([#836](https://github.com/bounswe/bounswe2026group12/pull/836), [#846](https://github.com/bounswe/bounswe2026group12/pull/846)), signed APK pipeline + on-device manual test suite ([#791](https://github.com/bounswe/bounswe2026group12/pull/791), [#794](https://github.com/bounswe/bounswe2026group12/pull/794)), CI gating + parallelised tests + HTML coverage artifact ([#477](https://github.com/bounswe/bounswe2026group12/pull/477), [#771](https://github.com/bounswe/bounswe2026group12/pull/771), [#792](https://github.com/bounswe/bounswe2026group12/pull/792)).

### Significant Issues

**Code-related (Top 3)**
- [#851](https://github.com/bounswe/bounswe2026group12/issues/851) — Paginated list endpoints only returned the first page (visible symptom: `/recipes` showed 10 of 84). Diagnosed the client-side `page_size` gap + cursor-walk requirement and authored the fix path.
- [#770](https://github.com/bounswe/bounswe2026group12/issues/770) — `created_at` ties produced duplicate rows across pages; root-caused to DRF default `OrderingFilter` not being stable under ties.
- [#841](https://github.com/bounswe/bounswe2026group12/issues/841) — `seed_canonical` failing on production due to missing country-level `Region` rows; lifted re-seed into the bring-up workflow.

**Non-code-related (Top 3)**
- [#845](https://github.com/bounswe/bounswe2026group12/issues/845) — Separated seeding from container start so production deploys never block on data work.
- [#840](https://github.com/bounswe/bounswe2026group12/issues/840) — Diagnosed and fixed the web container's permanently-unhealthy state under the prod nginx config.
- [#534](https://github.com/bounswe/bounswe2026group12/issues/534) — CI HTML coverage reporting + Actions Summary artifact, mobile job included.

### Pull Requests

Authored and merged 60 PRs in this window. Headline list (reverse-chronological):

- [#890](https://github.com/bounswe/bounswe2026group12/pull/890) seed recipe ratings · [#846](https://github.com/bounswe/bounswe2026group12/pull/846) seed-workflow split · [#836](https://github.com/bounswe/bounswe2026group12/pull/836) seed-on-start + web healthcheck · [#785](https://github.com/bounswe/bounswe2026group12/pull/785) pagination tiebreaker · [#771](https://github.com/bounswe/bounswe2026group12/pull/771) backend CI speedup · [#753](https://github.com/bounswe/bounswe2026group12/pull/753) E2E scenarios · [#751](https://github.com/bounswe/bounswe2026group12/pull/751) login reliability · [#746](https://github.com/bounswe/bounswe2026group12/pull/746) contract suite · [#744](https://github.com/bounswe/bounswe2026group12/pull/744) JWT contract · [#741](https://github.com/bounswe/bounswe2026group12/pull/741) heritage API tests · [#686](https://github.com/bounswe/bounswe2026group12/pull/686) passport models · [#647](https://github.com/bounswe/bounswe2026group12/pull/647) cultural passport · [#485](https://github.com/bounswe/bounswe2026group12/pull/485) prod compose · [#477](https://github.com/bounswe/bounswe2026group12/pull/477) CI workflow gating.

### Conflict Resolution

Resolved merge conflicts on `app/backend/apps/recipes/migrations/` twice in the window (notable: migration-0014 conflicts at [#468](https://github.com/bounswe/bounswe2026group12/pull/468)). Approach: kept the operationally-applied migration head, regenerated downstream migrations, then re-ran `seed_canonical` on a clean DB to confirm. Same approach applied for `apps/stories/serializers.py` conflicts during the story-centric refactor.

### AI Transparency & Documentation

Used **Claude Code / Cursor** for: scaffolding the passport signal handlers (boilerplate prompt: "Django signal that creates a Stamp row when a TimelineEvent of kind=tried is saved, idempotent on stamp.user+stamp.region"), generating the latency-budget regression tests, and writing the prod compose healthcheck blocks. All output was reviewed and rewritten in places — particularly the signal handlers, where the AI's first pass over-attached signals. Final-milestone prompt log: see team-wide `docs/ai-usage/`.

### Individual Testing Efforts

- Backend integration / contract / E2E suites: [#741](https://github.com/bounswe/bounswe2026group12/pull/741), [#744](https://github.com/bounswe/bounswe2026group12/pull/744), [#746](https://github.com/bounswe/bounswe2026group12/pull/746), [#753](https://github.com/bounswe/bounswe2026group12/pull/753).
- Coverage tooling: [#479](https://github.com/bounswe/bounswe2026group12/pull/479), [#534](https://github.com/bounswe/bounswe2026group12/pull/534), [#792](https://github.com/bounswe/bounswe2026group12/pull/792).
- Latency-budget regression tests: [#480](https://github.com/bounswe/bounswe2026group12/pull/480), [#481](https://github.com/bounswe/bounswe2026group12/pull/481), [#482](https://github.com/bounswe/bounswe2026group12/pull/482).
- APK manual test matrix: [#794](https://github.com/bounswe/bounswe2026group12/pull/794).

### Additional Information

Authored the M5/M6 sub-issue decomposition that became the de facto project plan for the final two milestones — see the [#345 family](https://github.com/bounswe/bounswe2026group12/issues/345), [#352](https://github.com/bounswe/bounswe2026group12/issues/352) ff., [#381](https://github.com/bounswe/bounswe2026group12/issues/381) ff., and the [Passport breakdowns #588–#605](https://github.com/bounswe/bounswe2026group12/issues/588). Cut and tagged the `v1.0-mvp` and `final-milestone` releases.

---

## Altunbulak, Ufuk (Backend QA / Notetaker)

### Responsibilities

Backend Q&A subgroup; demo notetaker.

### Main Contributions (this milestone)

No merged PRs and no GitHub-authored issues in the final-milestone window. Contributed via PR reviews, demo support, and meeting notes. _Member should expand this subsection with offline contributions._

### Significant Issues

_None authored in this milestone window._

### Pull Requests

_None merged in this milestone window._

### Conflict Resolution

_No conflicts to record this milestone._

### AI Transparency & Documentation

_Member to fill in based on personal use._

### Individual Testing Efforts

PR-review contributions; please link any QA checklists or manual test passes in this section.

### Additional Information

Listed on the demo plan as Q&A — backend and notetaker.

---

## Apan, Uygar (Backend)

### Responsibilities

Backend feature shipping (after Ahmet) and seed-data ownership. Built the bulk of the realistic seed catalogue the demo runs on.

### Main Contributions

- **Backend feedback endpoint** for the new home-page Feedback Bar — `POST /api/feedback/` with `ScopedRateThrottle` (anon 5/hr/IP, auth 30/hr/user), `Feedback` model, `user_agent`/`path` server-side metadata, Django-admin registration ([#893](https://github.com/bounswe/bounswe2026group12/pull/893)).
- **User profile enrichments**: `User.avatar` (image upload) + `User.display_name` with multipart upload, exposed on `/api/users/me/` and `/api/users/<username>/profile/` ([#866](https://github.com/bounswe/bounswe2026group12/pull/866)).
- **Search + recipe shape**: added `meal_type` to `Recipe`, wired `meal_type` + `story_type` through unified search, populated realistic `meal_type` values in `seed_canonical` ([#856](https://github.com/bounswe/bounswe2026group12/pull/856), [#858](https://github.com/bounswe/bounswe2026group12/pull/858)).
- **Realistic seed catalogues** for every demo surface: cultural calendar seed ([#822](https://github.com/bounswe/bounswe2026group12/pull/822)), passport quests + highlights ([#848](https://github.com/bounswe/bounswe2026group12/pull/848)), story coordinates ([#766](https://github.com/bounswe/bounswe2026group12/pull/766)), story_type + revived heritage statuses ([#797](https://github.com/bounswe/bounswe2026group12/pull/797)).
- Earlier in the project: Heritage backend complete implementation ([#718](https://github.com/bounswe/bounswe2026group12/pull/718), +1.4k LOC), `?author=` filter on recipes/stories ([#658](https://github.com/bounswe/bounswe2026group12/pull/658)), auto-save draft model + endpoints + cleanup signals ([#547](https://github.com/bounswe/bounswe2026group12/pull/547)), bookmark API ([#740](https://github.com/bounswe/bounswe2026group12/pull/740)), public IDs for recipes & stories ([#483](https://github.com/bounswe/bounswe2026group12/pull/483)).

### Significant Issues

**Code-related (Top 3)**
- [#883](https://github.com/bounswe/bounswe2026group12/issues/883) — Onboarding choices misaligned with the canonical seed; coordinated the backend fixture change with the web + mobile onboarding screens.
- [#880](https://github.com/bounswe/bounswe2026group12/issues/880) — Recipe ratings missing from the seed fixture; added a realistic distribution so the demo's Top-rated rail wasn't empty.
- [#855](https://github.com/bounswe/bounswe2026group12/issues/855) — `meal_type` filter relied on values that weren't in the seed; populated and validated against the search API.

**Non-code-related (Top 3)**
- [#869](https://github.com/bounswe/bounswe2026group12/issues/869) — Realistic user image + display-name seed for the demo profile cards.
- [#847](https://github.com/bounswe/bounswe2026group12/issues/847) — Realistic Passport gamification seed data — quests, stamps, points balance.
- [#786](https://github.com/bounswe/bounswe2026group12/issues/786) — Tag coverage audit across the seed catalogue.

### Pull Requests

20 PRs merged in this window. Headline:

- [#893](https://github.com/bounswe/bounswe2026group12/pull/893) feedback endpoint · [#866](https://github.com/bounswe/bounswe2026group12/pull/866) avatar + display_name · [#858](https://github.com/bounswe/bounswe2026group12/pull/858), [#856](https://github.com/bounswe/bounswe2026group12/pull/856) meal_type/story_type · [#848](https://github.com/bounswe/bounswe2026group12/pull/848) passport seed · [#822](https://github.com/bounswe/bounswe2026group12/pull/822) calendar seed · [#797](https://github.com/bounswe/bounswe2026group12/pull/797) story_type / heritage seed · [#766](https://github.com/bounswe/bounswe2026group12/pull/766) story coords · [#740](https://github.com/bounswe/bounswe2026group12/pull/740) bookmark API · [#718](https://github.com/bounswe/bounswe2026group12/pull/718) heritage backend · [#658](https://github.com/bounswe/bounswe2026group12/pull/658) ?author= filter · [#547](https://github.com/bounswe/bounswe2026group12/pull/547) auto-save draft · [#475](https://github.com/bounswe/bounswe2026group12/pull/475) realistic mock data · [#459](https://github.com/bounswe/bounswe2026group12/pull/459) event-based explore backend · [#458](https://github.com/bounswe/bounswe2026group12/pull/458) story-centric refactor · [#457](https://github.com/bounswe/bounswe2026group12/pull/457) map discovery backend.

### Conflict Resolution

Resolved the long-running story-centric refactor conflicts in [#458](https://github.com/bounswe/bounswe2026group12/pull/458) by taking the new shape on the writer path and adding a one-time fixture migration; rebased on top of Ahmet's parallel API changes without losing serializer fields.

### AI Transparency & Documentation

Used **Claude / Cursor** primarily for seed-data generation prompts (e.g. "produce 30 realistic meal_type assignments for the 84-recipe canonical fixture, weighted toward soup/main/dessert in a 4:3:1 ratio"), and for boilerplate around the feedback throttle + admin registration. All output reviewed; the AI's first pass on the feedback `ScopedRateThrottle` configuration missed the `auth` scope wiring and was hand-corrected.

### Individual Testing Efforts

- Tests added inside the same feature PRs (Heritage [#718](https://github.com/bounswe/bounswe2026group12/pull/718), Feedback [#893](https://github.com/bounswe/bounswe2026group12/pull/893), Bookmark [#740](https://github.com/bounswe/bounswe2026group12/pull/740), Avatar [#866](https://github.com/bounswe/bounswe2026group12/pull/866)).
- Smoke verification of seed catalogues against the live search endpoint after each seed PR.

### Additional Information

Owns the canonical seed (`seed_canonical` command); has agreed to maintain it through any future maintenance cycle.

---

## Durak, Ahmet Ayberk (Backend QA / Notetaker)

### Responsibilities

Backend QA reviewer, recipe-rating subsystem author, demo notetaker.

### Main Contributions

- **Recipe star rating backend** — `RecipeRating` model, `POST/DELETE /api/recipes/<id>/rate/`, summary fields on the recipe response, owner-cannot-rate-own enforcement ([#748](https://github.com/bounswe/bounswe2026group12/pull/748)).
- **Notification on recipe rating** — backend signal that fires an in-app + push notification to the recipe author when their recipe is rated ([#750](https://github.com/bounswe/bounswe2026group12/pull/750)).

### Significant Issues

**Code-related (Top 3)**
- _None authored as issues by Ayberk in this window; PR-side work tracked under the parent issues_ [#734](https://github.com/bounswe/bounswe2026group12/issues/734) _and_ [#737](https://github.com/bounswe/bounswe2026group12/issues/737) _opened by Çağan._

**Non-code-related (Top 3)**
- Demo notes (offline; coordinated with Ufuk).

### Pull Requests

- [#750](https://github.com/bounswe/bounswe2026group12/pull/750) Feat/backend/notification on recipe rating · [#748](https://github.com/bounswe/bounswe2026group12/pull/748) Feat/backend/recipe star rating model api.

### Conflict Resolution

No notable conflicts in this window.

### AI Transparency & Documentation

_Member to fill in based on personal use._

### Individual Testing Efforts

- Backend tests inside [#748](https://github.com/bounswe/bounswe2026group12/pull/748) and [#750](https://github.com/bounswe/bounswe2026group12/pull/750) for rating, deletion, summary fields, and notification side effects.

### Additional Information

Q&A — backend during the live demo.

---

## İslam, Mustafa Çağan (Mobile — heaviest)

### Responsibilities

Mobile feature lead for the final two milestones and primary cross-platform issue planner. Owns React Native screens, navigation, the mobile cultural-passport stack, mobile testing infrastructure, and a large share of the feature-parity tickets between web, mobile, and backend.

### Main Contributions

- Built the **entire mobile Cultural Passport stack** from scaffolding to integration: passport scaffold ([#781](https://github.com/bounswe/bounswe2026group12/pull/781)), `PassportCover` theme resolver ([#782](https://github.com/bounswe/bounswe2026group12/pull/782)), "I Tried This / Add to Passport / Save to Passport" action buttons ([#783](https://github.com/bounswe/bounswe2026group12/pull/783)), culture grid + detail screen ([#784](https://github.com/bounswe/bounswe2026group12/pull/784)), categorised stamp collection with rarity colours ([#787](https://github.com/bounswe/bounswe2026group12/pull/787), [#838](https://github.com/bounswe/bounswe2026group12/pull/838)), engagement-coloured world map ([#788](https://github.com/bounswe/bounswe2026group12/pull/788)), paginated `JourneyTimeline` ([#789](https://github.com/bounswe/bounswe2026group12/pull/789)), `QuestList` with progress bars + event countdowns ([#790](https://github.com/bounswe/bounswe2026group12/pull/790)), integration into `UserProfileScreen` ([#837](https://github.com/bounswe/bounswe2026group12/pull/837)).
- **Mobile test infrastructure** from zero: initial Jest + React Native Testing Library setup ([#726](https://github.com/bounswe/bounswe2026group12/pull/726)), follow-up review + `TESTING.md` ([#802](https://github.com/bounswe/bounswe2026group12/pull/802)), unit-test sweep across services / utils / components / one screen ([#756](https://github.com/bounswe/bounswe2026group12/pull/756)).
- **Cross-platform features on mobile**: star rating UI + notification icon ([#759](https://github.com/bounswe/bounswe2026group12/pull/759)), bookmark + Saved tab ([#755](https://github.com/bounswe/bounswe2026group12/pull/755)), recipe-steps render + edit ([#815](https://github.com/bounswe/bounswe2026group12/pull/815)), EditProfileScreen with avatar + bio + prefs link ([#804](https://github.com/bounswe/bounswe2026group12/pull/804)), notifications scaffolding ([#776](https://github.com/bounswe/bounswe2026group12/pull/776)), JWT refresh on `token_not_valid` 401 ([#778](https://github.com/bounswe/bounswe2026group12/pull/778)), region-centric heritage map ([#761](https://github.com/bounswe/bounswe2026group12/pull/761)), ingredient migration routes overlay ([#747](https://github.com/bounswe/bounswe2026group12/pull/747)), did-you-know cards ([#665](https://github.com/bounswe/bounswe2026group12/pull/665)), seasonal calendar with lunar resolution ([#671](https://github.com/bounswe/bounswe2026group12/pull/671)), heritage badge + screen + map ([#666](https://github.com/bounswe/bounswe2026group12/pull/666)).
- **Mobile UX polish + bug-bash**: tappable timeline pills ([#839](https://github.com/bounswe/bounswe2026group12/pull/839)), contactability toggle revert fix ([#867](https://github.com/bounswe/bounswe2026group12/pull/867)), Search regions pill visibility ([#830](https://github.com/bounswe/bounswe2026group12/pull/830)), notifications bell visible on Android ([#829](https://github.com/bounswe/bounswe2026group12/pull/829)), camera animation polish on Map Discovery ([#828](https://github.com/bounswe/bounswe2026group12/pull/828)), can-not-rate-own caption ([#827](https://github.com/bounswe/bounswe2026group12/pull/827)), partial-failure recovery on create/edit ([#715](https://github.com/bounswe/bounswe2026group12/pull/715)), validation parity on edit ([#714](https://github.com/bounswe/bounswe2026group12/pull/714)), auth-gate on create screens ([#713](https://github.com/bounswe/bounswe2026group12/pull/713)), HomeScreen focus refresh + pagination ([#712](https://github.com/bounswe/bounswe2026group12/pull/712)), debounced search ([#711](https://github.com/bounswe/bounswe2026group12/pull/711)).

### Significant Issues

**Code-related (Top 3)**
- [#831](https://github.com/bounswe/bounswe2026group12/issues/831) / [#832](https://github.com/bounswe/bounswe2026group12/issues/832) / [#833](https://github.com/bounswe/bounswe2026group12/issues/833) — Passport integration into UserProfileScreen across stamps, timeline, and the cultural-passport surface; drove the three-PR delivery sequence.
- [#737](https://github.com/bounswe/bounswe2026group12/issues/737) / [#736](https://github.com/bounswe/bounswe2026group12/issues/736) / [#735](https://github.com/bounswe/bounswe2026group12/issues/735) — Star rating end-to-end across backend, web, mobile + notifications; coordinated the three-PR delivery across two subteams.
- [#770](https://github.com/bounswe/bounswe2026group12/issues/770) — Identified the pagination duplicate-row symptom on the mobile feed; escalated to the backend tiebreaker fix.

**Non-code-related (Top 3)**
- [#540](https://github.com/bounswe/bounswe2026group12/issues/540) — Web Full-App Walkthrough bug-bash audit (24 sub-issues authored from one walkthrough).
- [#724](https://github.com/bounswe/bounswe2026group12/issues/724) — Mobile testing-infra follow-up + `TESTING.md` doc.
- [#810](https://github.com/bounswe/bounswe2026group12/issues/810) / [#811](https://github.com/bounswe/bounswe2026group12/issues/811) — Avatar + display_name cross-platform planning issues that scoped the work for both web and mobile.

### Pull Requests

80 PRs merged in this window. Headline list (reverse-chronological):

- [#896](https://github.com/bounswe/bounswe2026group12/pull/896) color polish · [#892](https://github.com/bounswe/bounswe2026group12/pull/892) timeline pill titles · [#884](https://github.com/bounswe/bounswe2026group12/pull/884) profile tab redesign · [#867](https://github.com/bounswe/bounswe2026group12/pull/867) contactability fix · [#839](https://github.com/bounswe/bounswe2026group12/pull/839) tappable timeline · [#838](https://github.com/bounswe/bounswe2026group12/pull/838) stamps refactor · [#837](https://github.com/bounswe/bounswe2026group12/pull/837) passport into profile · [#815](https://github.com/bounswe/bounswe2026group12/pull/815) recipe steps mobile · [#804](https://github.com/bounswe/bounswe2026group12/pull/804) edit profile · [#803](https://github.com/bounswe/bounswe2026group12/pull/803) passport wire-up · [#790](https://github.com/bounswe/bounswe2026group12/pull/790) quests · [#789](https://github.com/bounswe/bounswe2026group12/pull/789) timeline · [#788](https://github.com/bounswe/bounswe2026group12/pull/788) world map · [#787](https://github.com/bounswe/bounswe2026group12/pull/787) stamps · [#784](https://github.com/bounswe/bounswe2026group12/pull/784) cultures grid · [#783](https://github.com/bounswe/bounswe2026group12/pull/783) passport action buttons · [#782](https://github.com/bounswe/bounswe2026group12/pull/782) passport cover · [#781](https://github.com/bounswe/bounswe2026group12/pull/781) passport scaffold · [#779](https://github.com/bounswe/bounswe2026group12/pull/779) map discovery UX · [#778](https://github.com/bounswe/bounswe2026group12/pull/778) JWT refresh · [#776](https://github.com/bounswe/bounswe2026group12/pull/776) notifications scaffold · [#759](https://github.com/bounswe/bounswe2026group12/pull/759) star rating UI · [#756](https://github.com/bounswe/bounswe2026group12/pull/756) tests · [#755](https://github.com/bounswe/bounswe2026group12/pull/755) bookmark · [#754](https://github.com/bounswe/bounswe2026group12/pull/754) story pins · [#747](https://github.com/bounswe/bounswe2026group12/pull/747) ingredient routes · [#726](https://github.com/bounswe/bounswe2026group12/pull/726) Jest setup · [#723](https://github.com/bounswe/bounswe2026group12/pull/723) zoom-into-region · [#720](https://github.com/bounswe/bounswe2026group12/pull/720) endangered heritage · [#671](https://github.com/bounswe/bounswe2026group12/pull/671) seasonal calendar · [#666](https://github.com/bounswe/bounswe2026group12/pull/666) heritage screen + map · [#665](https://github.com/bounswe/bounswe2026group12/pull/665) did-you-know.

### Conflict Resolution

Resolved repeated conflicts on `app/mobile/src/screens/UserProfileScreen.tsx` across [#777](https://github.com/bounswe/bounswe2026group12/pull/777), [#837](https://github.com/bounswe/bounswe2026group12/pull/837), and [#884](https://github.com/bounswe/bounswe2026group12/pull/884) by keeping the screen as a thin composition shell and pushing logic into the new passport child components. Same pattern applied on `RecipeDetailScreen` to absorb the rating + bookmark + heritage badges without bloating the screen file.

### AI Transparency & Documentation

Used **Claude / Cursor** for: React Native component scaffolding (passport widgets in particular), test boilerplate around the Jest + RTL setup, and parsing the Android-only emoji-rendering bug ([#823](https://github.com/bounswe/bounswe2026group12/issues/823)). Hand-corrected the `JourneyTimeline` paginated service to use cursor pagination after the AI's first pass returned page-number pagination only.

### Individual Testing Efforts

- Mobile Jest setup + `TESTING.md`: [#726](https://github.com/bounswe/bounswe2026group12/pull/726), [#802](https://github.com/bounswe/bounswe2026group12/pull/802).
- Mobile unit-test sweep: [#756](https://github.com/bounswe/bounswe2026group12/pull/756).
- Tests embedded in every feature PR — see the mobile `__tests__` dirs added in [#783](https://github.com/bounswe/bounswe2026group12/pull/783), [#789](https://github.com/bounswe/bounswe2026group12/pull/789), [#790](https://github.com/bounswe/bounswe2026group12/pull/790), [#804](https://github.com/bounswe/bounswe2026group12/pull/804), [#815](https://github.com/bounswe/bounswe2026group12/pull/815).

### Additional Information

Authored ~145 GitHub issues across the final two milestones — these issues were used by the rest of the team as the working plan for cross-platform feature parity. Drove the Avatar + Display Name end-to-end ([#807](https://github.com/bounswe/bounswe2026group12/issues/807), [#810](https://github.com/bounswe/bounswe2026group12/issues/810), [#811](https://github.com/bounswe/bounswe2026group12/issues/811)) by coordinating backend + web + mobile sub-issues.

---

## Ocak, Mustafa (Mobile)

### Responsibilities

Mobile presenter and end-cycle polish owner on the mobile passport screen. Demo presenter for the mobile flow on May 14.

### Main Contributions

- **Passport mobile polish** (#860) — selection card, stamps layout, timeline embed work to bring the passport screen to demo-readiness ([#865](https://github.com/bounswe/bounswe2026group12/pull/865)).
- **Home search bar + story-recipe pill** polish — keeps the mobile home consistent with the web list-page search forms ([#881](https://github.com/bounswe/bounswe2026group12/pull/881)).
- **Onboarding alignment** to the canonical seed values produced by Uygar so mobile and backend agree on the option list ([#895](https://github.com/bounswe/bounswe2026group12/pull/895)).

### Significant Issues

**Code-related (Top 3)**
- [#860](https://github.com/bounswe/bounswe2026group12/issues/860) — Mobile cultural-passport polish on UserProfileScreen (scroll, types, web parity).

**Non-code-related (Top 3)**
- [#844](https://github.com/bounswe/bounswe2026group12/issues/844) — Copy physical shareholder-meeting notes onto the wiki.
- [#452](https://github.com/bounswe/bounswe2026group12/issues/452) — Define a sprint process for finishing before the final-milestone deadline.

### Pull Requests

- [#895](https://github.com/bounswe/bounswe2026group12/pull/895) onboarding align · [#881](https://github.com/bounswe/bounswe2026group12/pull/881) home search + story-recipe pill · [#865](https://github.com/bounswe/bounswe2026group12/pull/865) passport polish.

### Conflict Resolution

No notable conflicts; the three PRs landed in sequence on clean rebases.

### AI Transparency & Documentation

Used Cursor for documentation related issues (for speed purposes) and in large code reviews.

### Individual Testing Efforts

Verified passport polish end-to-end on a physical device using the manual matrix from [#794](https://github.com/bounswe/bounswe2026group12/pull/794). Verified onboarding alignment by walking through the new-account flow against the seeded option list.

### Additional Information

Presented the mobile side of the final demo, including the live Sarah-replies-on-mobile beat. Also opened the sprint-process and meeting-notes issues that anchored the team's last-week cadence.

---

## Özkaya, Eren Can (Web Frontend — heaviest)

### Responsibilities

Web frontend lead. Owned the React app from routing to design tokens through to the final demo's web flow. Demo web presenter.

### Main Contributions

- **Home page redesign** — region map ([`RegionContentMap`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/app/frontend/src/components/RegionContentMap.jsx) with hover popover + click-through), This Week's Recipes + This Week's Stories rails, Feedback Bar, closing brand banner ([#885](https://github.com/bounswe/bounswe2026group12/pull/885)).
- **Cultural Calendar polish** — single-month layout when the filter is engaged, smooth-scroll to detail panel, top legend (replacing the per-card lunar subline), themed detail panel by event kind ([#887](https://github.com/bounswe/bounswe2026group12/pull/887)). Lunar resolution extended to snake_case slugs and the global region catalogue ([#861](https://github.com/bounswe/bounswe2026group12/pull/861)).
- **Group B (rating + bookmark + profile dashboard + rating notifications)** end-to-end on web — `StarRating` reusable component, `rateRecipe` / `unrateRecipe` / `toggleBookmark` services with optimistic update + rollback, ProfilePage dashboard (My recipes / My stories / Saved) via `Promise.allSettled`, rating-aware NotificationTray with type-aware icon ([#843](https://github.com/bounswe/bounswe2026group12/pull/843)).
- **Group C (map story pins, lunar resolution, profile editing)** — `MapPage` rewritten to plot distinct recipe vs. story pins from `/api/recipes/?region=` + `/api/stories/?region=`, lunar resolution wired through, new `/profile/edit` page with PATCH `/api/users/me/` and AuthContext refresh ([#850](https://github.com/bounswe/bounswe2026group12/pull/850)).
- **Cultural batch (#897)** — onboarding aligned to seed, Endangered Heritage tag UI, Cultural Story fields, Ingredient Routes page.
- **Passport tabs aligned to backend contract** + a real world map for the Map tab ([#834](https://github.com/bounswe/bounswe2026group12/pull/834)).
- **Recipe-steps editor** on web ([#813](https://github.com/bounswe/bounswe2026group12/pull/813)).
- **Search refinements**: collapsible chip groups + story-type filter ([#853](https://github.com/bounswe/bounswe2026group12/pull/853)); single-toggle filter pills with `aria-pressed` ([#894](https://github.com/bounswe/bounswe2026group12/pull/894)); compact list-page search forms ([#891](https://github.com/bounswe/bounswe2026group12/pull/891)); paginated list endpoints (`page_size=100` + cursor walk for messages) ([#852](https://github.com/bounswe/bounswe2026group12/pull/852)).
- **Earlier in the project**: M8 mega-PR with Heritage / Journey / Did-You-Know / Calendar ([#717](https://github.com/bounswe/bounswe2026group12/pull/717)); M7 mega-PR with drafts, check-off, mark-read, contract fixes ([#646](https://github.com/bounswe/bounswe2026group12/pull/646)); M6 walkthrough — fixed all 9 critical bugs ([#639](https://github.com/bounswe/bounswe2026group12/pull/639)); dropdown cache + auto-save drafts + rollback runbook ([#496](https://github.com/bounswe/bounswe2026group12/pull/496)); homepage culture discovery redesign ([#555](https://github.com/bounswe/bounswe2026group12/pull/555)).

### Significant Issues

**Code-related (Top 3)**
- [#886](https://github.com/bounswe/bounswe2026group12/issues/886) — Cultural Calendar UX polish (month filter, smooth scroll, lunar legend, themed detail).
- [#876](https://github.com/bounswe/bounswe2026group12/issues/876) — Web home page redesign (region map, weekly rails, feedback bar, closing banner).
- [#645](https://github.com/bounswe/bounswe2026group12/issues/645) — Web contract micro-cleanups (region_name, dead branches, error surfacing, PATCH-first) — drove a coordinated cleanup across services.

**Non-code-related (Top 3)**
- [#877](https://github.com/bounswe/bounswe2026group12/issues/877) — Opened the backend feedback-endpoint spec (acceptance criteria + throttle policy + model sketch) that drove Uygar's PR #893.
- [#553](https://github.com/bounswe/bounswe2026group12/issues/553) — Homepage Culture Discovery Redesign spec that produced PR #555 and later the M9 home redesign.
- [#369](https://github.com/bounswe/bounswe2026group12/issues/369) — Release notes & setup docs ownership (M6).

### Pull Requests

25 PRs merged in this window. Headline list (reverse-chronological):

- [#897](https://github.com/bounswe/bounswe2026group12/pull/897) cultural batch · [#894](https://github.com/bounswe/bounswe2026group12/pull/894) toggle pills · [#891](https://github.com/bounswe/bounswe2026group12/pull/891) list-page search · [#889](https://github.com/bounswe/bounswe2026group12/pull/889) region map country lookup · [#887](https://github.com/bounswe/bounswe2026group12/pull/887) calendar polish · [#885](https://github.com/bounswe/bounswe2026group12/pull/885) home redesign · [#868](https://github.com/bounswe/bounswe2026group12/pull/868) prompt scroll + highlight fallback · [#862](https://github.com/bounswe/bounswe2026group12/pull/862) highlight routing · [#861](https://github.com/bounswe/bounswe2026group12/pull/861) lunar resolution · [#853](https://github.com/bounswe/bounswe2026group12/pull/853) chip groups + story type · [#852](https://github.com/bounswe/bounswe2026group12/pull/852) paginated lists · [#850](https://github.com/bounswe/bounswe2026group12/pull/850) map / lunar / profile edit · [#843](https://github.com/bounswe/bounswe2026group12/pull/843) rating + bookmark + dashboard · [#834](https://github.com/bounswe/bounswe2026group12/pull/834) passport contract · [#813](https://github.com/bounswe/bounswe2026group12/pull/813) recipe steps · [#774](https://github.com/bounswe/bounswe2026group12/pull/774) food grid background · [#717](https://github.com/bounswe/bounswe2026group12/pull/717) M8 mega · [#646](https://github.com/bounswe/bounswe2026group12/pull/646) M7 mega · [#639](https://github.com/bounswe/bounswe2026group12/pull/639) M6 walkthrough fixes · [#496](https://github.com/bounswe/bounswe2026group12/pull/496) dropdown cache + drafts.

### Conflict Resolution

Resolved test-file conflicts on `recipeService.test.js` and `storyService.test.js` after PR #850 (Group C: region-filter services) landed on top of [#852](https://github.com/bounswe/bounswe2026group12/pull/852) (paginated fetch) — kept the region tests, updated assertions to include `page_size: 100` next to `region`, removed duplicate `#851` describes. Approach is the canonical "keep both intents, fold into one assertion shape" pattern.

### AI Transparency & Documentation

Used **Claude Code (this CLI)** as the primary AI tool across the final two milestones. Concrete uses, all reviewed and revised:

- Code scaffolding for new components: `StarRating`, `RegionContentMap`, `HomeRegionMapSection`, `HomeWeeklySection`, `HomeRail`, `FeedbackBar`, `HomeClosingBanner`, `CulturalHighlightPage`, `ProfileEditPage`. All shipped with hand-rewritten props, accessibility attributes, and test files.
- Test scaffolding for the same components, then edited to match the project's `userEvent` v13 + Jest + RTL conventions (e.g. the AI's first pass used `userEvent.setup()` from v14; rewritten to v13 direct calls).
- Three issue specs were drafted with the AI's help and then hand-edited: [#876](https://github.com/bounswe/bounswe2026group12/issues/876), [#886](https://github.com/bounswe/bounswe2026group12/issues/886), [#877](https://github.com/bounswe/bounswe2026group12/issues/877).
- Plan files under `docs/superpowers/plans/` are draft TDD plans I authored with AI help; **none of those plan files are part of the shipped product**.

Prompt log: the full session for the final-milestone window is available on request; representative prompts can be found in plan files at [`docs/superpowers/plans/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/docs/superpowers/plans).

### Individual Testing Efforts

- Web test additions inside every feature PR — net new tests at release: 794 across 92 suites. Recent representative test counts:
  - [#887](https://github.com/bounswe/bounswe2026group12/pull/887) calendar polish: +8 tests (single-month layout, scrollIntoView, legend, themed tints)
  - [#885](https://github.com/bounswe/bounswe2026group12/pull/885) home redesign: +30 tests (RegionContentMap, HomeRegionMapSection, HomeRail, HomeWeeklySection, FeedbackBar, HomeClosingBanner, HomePage wiring)
  - [#894](https://github.com/bounswe/bounswe2026group12/pull/894) toggle pills: +2 tests (`aria-pressed` toggle on/off)
  - [#852](https://github.com/bounswe/bounswe2026group12/pull/852) paginated fetch: +9 tests (page_size assertions + messages cursor walk)
  - [#850](https://github.com/bounswe/bounswe2026group12/pull/850) Group C: +30 tests
  - [#843](https://github.com/bounswe/bounswe2026group12/pull/843) Group B: +28 tests (StarRating + RecipeDetail rating + bookmark + ProfilePage dashboard + NotificationTray rating)
- PR review of every web PR by other contributors (Dağlar, Çağan) in this window.

### Additional Information

Web Q&A during the live demo. Prepared the demo plan (`docs/final-milestone/demo-plan.md`).

---

## Şimşek, Emirhan (Backend / Mock Data, Timekeeper)
## Emirhan Şimşek (Backend)

**1. Responsibilities**

Backend Developer and Wiki Manager. Responsible for implementing and seeding backend data models, fixing authentication and API reliability issues, maintaining the team's GitHub Wiki (home page, sidebar, meeting notes, lab reports), reviewing and merging teammates' pull requests, and ensuring overall backend quality through code review and manual testing.

---

**2. Main Contributions**

- Enriched mock content for recipes and stories: added a `steps` JSONField (26 recipes, 5–7 steps each), expanded 16 story narratives to 300–500 words, seeded 31 recipe + 18 story comments with threaded replies, and created `StoryComment`/`StoryVote` models with API endpoints ([#677](https://github.com/bounswe/bounswe2026group12/pull/677)).
- Fixed a critical auth token refresh race condition by implementing `select_for_update()` inside `transaction.atomic()` on `POST /api/auth/refresh/`, with 7 regression tests written ([#424](https://github.com/bounswe/bounswe2026group12/pull/424), [#394](https://github.com/bounswe/bounswe2026group12/issues/394)).
- Seeded canonical messaging mock data for inbox and thread testing ([#821](https://github.com/bounswe/bounswe2026group12/issues/821)).
- Reviewed and merged multiple backend PRs including avatar image upload ([#866](https://github.com/bounswe/bounswe2026group12/pull/866)), meal type seeding ([#858](https://github.com/bounswe/bounswe2026group12/pull/858)), story lat/lng ([#749](https://github.com/bounswe/bounswe2026group12/pull/749)), recipe star rating ([#748](https://github.com/bounswe/bounswe2026group12/pull/748)), and notification on recipe rating ([#750](https://github.com/bounswe/bounswe2026group12/pull/750)).
- Reviewed the live web application, identified missing fixtures and data gaps, and recommended and applied corrective seeding.
- Managed and continuously updated the GitHub Wiki: created the home page, organized the sidebar, and kept meeting notes and lab reports up to date so teammates and external reviewers could navigate the project easily.

---

**3. Significant Issues (Top 3 per category)**

**Code-Related:**

- [#821](https://github.com/bounswe/bounswe2026group12/issues/821) — Messaging: add richer mock chat data for inbox and thread testing. Seeded canonical conversation threads with multiple users and realistic message content to enable end-to-end messaging tests.
- [#530](https://github.com/bounswe/bounswe2026group12/issues/530) — Backend Unit Test Coverage: Gap Analysis & New Tests. Identified under-tested endpoints and wrote additional unit tests to close coverage gaps before the final release.
- [#503](https://github.com/bounswe/bounswe2026group12/issues/503) — Backend `POST /api/convert/` returning 401 despite `AllowAny` permission. Investigated and resolved a middleware ordering bug that caused unauthenticated requests to be rejected incorrectly.

**Non-Code-Related:**

- [#536](https://github.com/bounswe/bounswe2026group12/issues/536) — Test Results Report & Coverage Wiki Page: documented the full test execution summary and coverage results on the wiki for the final milestone submission.
- [#325](https://github.com/bounswe/bounswe2026group12/issues/325) — Meeting Notes and Wiki Page Creation: recorded and published meeting notes from the team's Google Meet session, maintaining the wiki sidebar and navigation.
- [#173](https://github.com/bounswe/bounswe2026group12/issues/173) — MVP Demo Preparation & Rehearsal: coordinated demo scenarios and participated in pre-demo rehearsal to ensure the presentation flowed smoothly.

---

**4. Pull Requests**

- [#677](https://github.com/bounswe/bounswe2026group12/pull/677) — `feat(backend): enrich mock content with steps, full narratives, and comments` — **Merged.** Added `steps` field to Recipe model, expanded story narratives, seeded `StoryComment` and `StoryVote` models with API endpoints.
- [#424](https://github.com/bounswe/bounswe2026group12/pull/424) — `fix(backend): add serialized token refresh to eliminate auth race conditions` — **Merged.** Resolved concurrent token refresh double-blacklist bug using database-level locking.
- [#854](https://github.com/bounswe/bounswe2026group12/pull/854) — `feat(backend): seed canonical messaging threads (#821)` — Closed after review (superseded by messaging mock data committed via a teammate's PR).
- [#129](https://github.com/bounswe/bounswe2026group12/pull/129) — `feat: add Emirhan button (button 3) with Istanbul weather API page` — **Merged** (stub app phase). First personal backend contribution to the repository, integrating the Open-Meteo API.

---

**5. AI Transparency & Documentation**

**Tool summary:**

1. **Claude (Anthropic):** Used for drafting wiki page content, reviewing API designs, and brainstorming mock data schemas. Assisted in structuring meeting notes and formatting reports.
2. **GitHub Copilot:** Used for autocomplete assistance during backend development and test writing.

**Prompts:** [Link to prompts stored in the GitHub Wiki]

---

**6. Individual Testing Efforts**

1. `test_token_refresh_race_condition` — [#424](https://github.com/bounswe/bounswe2026group12/pull/424): Seven regression tests for the serialized token refresh endpoint ensuring concurrent requests do not cause double-blacklist errors.
2. `test(backend): align seed messaging test users with canonical fixture` — Commit [`a7e902c`](https://github.com/bounswe/bounswe2026group12/commit/a7e902c): Aligned seeded test users with canonical fixture expectations so messaging integration tests pass reliably.

---

**7. Additional Information**

- **Wiki Management:** Created and maintained the GitHub Wiki home page, all section pages, and the sidebar from the beginning of the project through the final milestone. This ensured that both teammates and external evaluators could navigate the project's documentation without prior context.
- **First Backend PR:** Authored and merged the first backend pull request in the repository ([#129](https://github.com/bounswe/bounswe2026group12/pull/129)), establishing the initial project structure.
- **Event-Based Theme Concept:** Proposed the event-based theming concept during interface design (e.g., Easter, Ramadan seasonal themes). This idea evolved into the Daily Cultural Highlights section visible on the main page of the final product.
- **Final Presentation — Live Demo Preparation:** Personally prepared and cooked the food recipe shown live during the final presentation demo, making the demo tangible and memorable. This was a deliberate creative decision to reinforce the app's real-world value to the audience.
- **Continuous PR Review & Availability:** Consistently reviewed and merged teammates' pull requests throughout the milestone, remaining reachable at all hours so that no PR was blocked waiting for approval. Acted as an always-available integration point for the backend team.


## Tekşen, Dağlar Eren (Web Frontend / Driver)

### Responsibilities

Web frontend co-author and live-demo driver. Owned the public profile route, header + user menu, Cultural Passport web tabs, the My Account preferences page, and the floating chat tray.

### Main Contributions

- **SiteHeader user-menu rework + new `Avatar` component** (#882) — replaces the old auth-link bar with a single drop-down user menu and a shared avatar primitive used across header, profile and inbox.
- **Explore page rework** — region rails, "Featured" rail at the top, real images, skeletons ([#864](https://github.com/bounswe/bounswe2026group12/pull/864), +714 LOC).
- **Inline action buttons + save-as-draft fix on recipe + story forms** — aligned the form footers between create and edit and fixed the validation bypass for "Save as Draft" ([#859](https://github.com/bounswe/bounswe2026group12/pull/859)).
- **Region-centric pins + top-region recentering + region panel** on the Map page ([#793](https://github.com/bounswe/bounswe2026group12/pull/793)).
- **Cultural Passport web tabs MVP** — Cover, StatsBar, Stamps, Cultures, Map, Timeline, Quests (#765, +1.5k LOC) and the "I Tried This / Add to Passport / Save to Passport" action buttons (#764).
- **Floating chat tray** — X.com-style docked tab on every page with inline messaging (#719); **My Account page** to view + edit onboarding preferences (#729); **public profile route** at `/users/:username` with own vs. visitor mode (#673).
- **Final-week bug fixes**: timer leaks + keyboard re-register + notification cascade (#816); error handling + mock guards + region endpoint (#812); MapPage + RecipeDetailPage 4-bug bundle (#801); auth race + linked_recipe integer crash (#799); null-username + video validation + submitting guard + orphan recipe (#798).
- **M5/M6 work shipped before the window**: contrast audit ([#440](https://github.com/bounswe/bounswe2026group12/pull/440)), keyboard navigation ([#441](https://github.com/bounswe/bounswe2026group12/pull/441)), elderly-friendly recipe edit ([#442](https://github.com/bounswe/bounswe2026group12/pull/442)), cultural tag moderation queue ([#438](https://github.com/bounswe/bounswe2026group12/pull/438)), ingredient check-off + substitution + shopping list ([#437](https://github.com/bounswe/bounswe2026group12/pull/437)), event-based explore ([#435](https://github.com/bounswe/bounswe2026group12/pull/435)), map discovery ([#432](https://github.com/bounswe/bounswe2026group12/pull/432)), unit toggle ([#431](https://github.com/bounswe/bounswe2026group12/pull/431)).

### Significant Issues

**Code-related (Top 3)**
- [#879](https://github.com/bounswe/bounswe2026group12/issues/879) — SiteHeader rework + avatar component + Edit Preferences entry.
- [#863](https://github.com/bounswe/bounswe2026group12/issues/863) — Explore page rails empty / placeholders — group by region, real images, skeletons.
- [#857](https://github.com/bounswe/bounswe2026group12/issues/857) — Inline form action buttons on recipe + story forms.

**Non-code-related (Top 3)**
- [#728](https://github.com/bounswe/bounswe2026group12/issues/728) — My Account page spec.
- [#716](https://github.com/bounswe/bounswe2026group12/issues/716) — Floating chat tray spec.
- [#878](https://github.com/bounswe/bounswe2026group12/issues/878) — Profile picture backend field spec (paired with Çağan's avatar work).

### Pull Requests

24 PRs merged in this window. Headline list (reverse-chronological):

- [#882](https://github.com/bounswe/bounswe2026group12/pull/882) header + avatar · [#864](https://github.com/bounswe/bounswe2026group12/pull/864) Explore rework · [#859](https://github.com/bounswe/bounswe2026group12/pull/859) inline form buttons · [#816](https://github.com/bounswe/bounswe2026group12/pull/816) timer leaks · [#812](https://github.com/bounswe/bounswe2026group12/pull/812) error handling + mock guards · [#801](https://github.com/bounswe/bounswe2026group12/pull/801) MapPage + RecipeDetailPage · [#799](https://github.com/bounswe/bounswe2026group12/pull/799) auth race + linked_recipe · [#798](https://github.com/bounswe/bounswe2026group12/pull/798) null-username + video + submit guard · [#793](https://github.com/bounswe/bounswe2026group12/pull/793) region-centric pins · [#765](https://github.com/bounswe/bounswe2026group12/pull/765) passport web tabs · [#764](https://github.com/bounswe/bounswe2026group12/pull/764) "I Tried This" buttons · [#729](https://github.com/bounswe/bounswe2026group12/pull/729) My Account · [#719](https://github.com/bounswe/bounswe2026group12/pull/719) floating chat tray · [#673](https://github.com/bounswe/bounswe2026group12/pull/673) public profile · [#571](https://github.com/bounswe/bounswe2026group12/pull/571) auth links into menu · [#564](https://github.com/bounswe/bounswe2026group12/pull/564) auth-page background.

### Conflict Resolution

Resolved review-driven test-file conflicts on `recipeService.test.js`, `storyService.test.js`, `mapService.js`, `SearchPage.jsx`, `mapService.test.js` during the [#812](https://github.com/bounswe/bounswe2026group12/pull/812) → final-merge sequence: kept the region tests from `main`, updated assertions to assert `geo_only: true` consistently with the search service, and dropped duplicate `#699`-era describes. After the three-round REQUEST_CHANGES → re-review cycle on #812, the branch landed clean.

### AI Transparency & Documentation

Used **Claude / Cursor** for: scaffolding the floating chat tray docking + portal logic, the keyboard navigation hook, and the WCAG contrast audit spreadsheet. The first AI pass on the contrast audit double-counted tokens; results were sanity-checked by hand before committing.

### Individual Testing Efforts

- Web tests inside every feature PR — particularly:
  - [#812](https://github.com/bounswe/bounswe2026group12/pull/812) added AuthContext + IngredientRow + RecipeCommentsSection + searchService + mapService + notificationService + storyService tests.
  - [#765](https://github.com/bounswe/bounswe2026group12/pull/765) added tests for every Passport web tab.
- PR-review companionship of Eren's web PRs (multiple round-trips per PR).

### Additional Information

Driver during the live demo (kept the keyboard, moved between screens on cue). Resolved the #812 three-round review cycle (the only PR that needed a multi-round CHANGES_REQUESTED → re-review on the eve of release).

---

> **End of section 5.** For the per-feature contribution map see `04-progress-teamwork.md` §4.1; for project-level summary see `03-project-review.md`.
