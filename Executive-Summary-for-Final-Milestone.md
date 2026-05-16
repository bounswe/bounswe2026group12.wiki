# 3. Project Review — Executive Summary

> Final Milestone, bounswe2026group12 · Cross-Generational Recipe & Food Heritage Platform ("Genipe")
> Release: `1.0.0` · Tag: `final-milestone` · Web + Mobile + Backend

## 3.1 Project Status

The project is **on track and delivered.** All three application surfaces (Django REST backend, React 19 web client, React Native mobile client) are deployed, tested, and reachable in their production configurations from a single `docker compose up` run.

One environment-specific issue surfaced late in the cycle: the mobile map screen relied on a Google Maps API key that Expo Go bundles automatically during development, but standalone APK builds require the key to be declared explicitly in `app.json`. Since the web frontend uses Leaflet + OpenStreetMap (no key needed) and the mobile development environment worked out of the box in Expo Go, this gap only surfaced during final APK testing. The fix was a single configuration entry in `app.json` plus an `expo prebuild` + `./gradlew assembleRelease` rebuild — no code logic changed. This lesson is reflected in §3.6 retrospective item 7 ("test on production builds earlier").

Headline numbers since the previous milestone (M5/M6 cut-off, **2026-05-07**) up to the `final-milestone` tag:

| Metric | Value |
|---|---|
| Merged PRs into `main` | **223** |
| Closed issues | **276** |
| New backend tests | end-to-end + contract + heritage + passport suites (PRs #741, #744, #746, #753, plus latency budgets in #480–#482) |
| New frontend tests | 794 web tests across 92 suites (Jest); 202 mobile tests across 31 suites (Jest + RTL, #726, #756) |
| Active contributors in window | 8 (out of 10 enrolled — Kutay and Ufuk had no merges) |
| Deployed services | Backend API, Web SPA, signed mobile APK |

## 3.2 Status of Deliverables

| # | Deliverable | Status | Notes |
|---|---|---|---|
| 1 | Meeting notes | ✅ Submitted | Linked on wiki; physical → wiki copy completed via issue #844 |
| 2 | Finalized project documentation (SRS, UML) | ✅ Submitted | Class + Use Case + Sequence diagrams updated; SRS reflects all final-release endpoints |
| 3 | Project review (this document) | ✅ Submitted | |
| 4 | Progress based on teamwork | ✅ Submitted | See `04-progress-teamwork.md` |
| 5 | Individual contributions | ✅ Submitted | See `05-individual-contributions.md` |
| 6 | Final release of the software | ✅ Released **2026-05-12** | Tag `final-milestone`; release name `1.0.0` |

## 3.3 Final Release Notes — `1.0.0`

**Release URL:** Web app at the URL listed in the wiki Release Description. Mobile `.apk` attached to the GitHub release.

### What's new since M5/M6

**Cultural Passport (gamification stack — biggest single addition)**
- World-map progress view, stamps grouped by category and rarity, journey timeline of every cooked/saved/shared item, quests with progress bars and event-driven countdowns, level + points + theme.
- Backend model + signals + level-aware theme resolver (#647, #686, PRs #781–#790, #803).
- "I Tried This / Add to Passport / Save to Passport" buttons wire into every recipe + story detail page on both web (#764) and mobile (#783).

**Heritage**
- Heritage groups, journey steps, facts and the dedicated Heritage Page + Heritage Map on web (#717) and mobile (#666, #720, #761).
- Endangered Heritage tags with amber badges + sourced notes (#685).
- Ingredient Migration Routes (backend command, mobile overlay) (#727, #747).
- "Beyond the Recipe" cultural-context model + nested API (#684).

**Seasonal & Cultural Calendar**
- 12-month grid with month / region filters, lunar resolution (Ramadan, Eid al-Fitr, Eid al-Adha, Mevlid, Ashura, Diwali, Chuseok, Carnaval, Chinese New Year, Homowo, Maslenitsa — both kebab and snake-case slugs), legend swatch, themed detail panel, single-month layout when filtered, smooth-scroll to detail (PRs #671, #850, #861, #887).

**Home page redesign**
- Region map (counts on hover, click → region-filtered search), This Week's Recipes + This Week's Stories rails, Feedback Bar (#893 backend), closing brand banner (#885).
- Today's Picks rail, search shortcut, animated cultural background (#774).

**Discover by Map**
- Region content panel with located vs. unlocated lists, recipe + story pins coloured distinctly (#850), region-centric heritage map (#761), bottom sheet on mobile (#490).

**Recipes + Stories**
- Star rating end-to-end with notifications (#736–#739, #748, #750).
- Bookmark + Saved tab (#707–#710, #740, #755).
- Recipe steps editor on web (#805, #813) and mobile (#806, #815).
- Drafts persisted server-side with auto-save and cleanup signals (#547).
- Q&A panel with helpful-save, replies and threading.
- Ingredient substitution sheet + check-off + shopping list (#370–#373, #437, #455, #570).
- Unit conversion via `/api/convert/` (#374–#376, #408, #466).

**Profile & Onboarding**
- Editable profile (display name, bio, region, language) on web (#660) and mobile (#661, #804).
- Onboarding aligned with canonical seed (#883, #895, #897).
- Avatar + display name end-to-end (#807, #810, #811, #866).
- Public user profile route `/users/:username` + own vs. visitor mode (#673).

**Cultural Highlights & Did You Know**
- Daily / personalized highlight cards on home page (#553, #555, #862, #868).
- Did You Know story cards on recipe detail (#518, #665).
- Cultural fact catalogue seed (#745).

**Messaging**
- Threads with unread counts, cursor-paginated history (#851/#852), "mark all read", floating chat tray on every web page (#716, #719), JWT refresh + graceful logout on mobile (#405, #778).

**Search**
- Domain-aware query parsing (#465), single-toggle filter pills (#894), collapsible chip groups (#853), story_type + meal_type wired through unified search (#856), compact search forms on `/recipes` and `/stories` (#891), personalization-driven ranking (#345, #463, #454).

**Cross-cutting infra**
- CI gating on PRs (#469, #477), HTML coverage artifact (#534), signed APK pipeline (#365), prod healthchecks + deploy-time seeding (#368, #835), rollback runbook (#367).
- Server-side latency budgets enforced (dropdown ≤1 s, search ≤2 s, save ≤2 s) — #355, #356, #357.
- Production DB seeded automatically on backend start (#835).

### Known bugs / deferred items

- Web *Ingredient Routes* page exists but no nav link points to it (intentional; mobile is the canonical surface).
- Real `POST /api/feedback/` endpoint shipped in #893 — frontend stub flipped to live in the same release.
- A handful of legacy author-handle inconsistencies in commit history (e.g. `roboticrustacean` vs. "Uygar Apan") do not affect functionality.

## 3.4 Process Changes Made During the Project

Three changes adopted between M5/M6 and the final release, each with measurable impact:

1. **Sub-issue planning per milestone.** From M5 onwards, every milestone goal was decomposed into single-area sub-issues (`M5-01`, `M5-02`, …) so backend / web / mobile work could proceed in parallel. The 50+ M5/M6 tickets opened by Ahmet Akdağ (#345 family, #381 family) are the visible footprint of this change. Result: PR throughput in the final two weeks averaged ~14 PRs/day vs. ~4/day before.
2. **CI gating + coverage artifact on every PR (#469, #477, #534).** Replaced manual "did you run tests?" review comments with hard gates. Backend test job time was cut by ~30% with parallel `manage.py test --parallel` (#771). Coverage HTML attached as an Actions artifact and surfaced in the PR summary.
3. **Bug-bash cycles between feature milestones.** Two dedicated walkthrough rounds (#639 web, #540 web, mobile-side #691–#705) caught and fixed >25 latent defects (null-username crashes, race conditions on auth refresh, orphan recipes on partial failure, JWT refresh edge cases). These dedicated rounds replaced the previous pattern of "patch as found during demo prep" and meant the final demo ran with no UI crashes.

Net impact on development process: the sub-issue cadence + the bug-bash rounds made the last week predictable enough that we cut the official tag (`final-milestone`, 2026-05-12) two full days before the release deadline.

## 3.5 Final Demo Reflections — Lessons Learned

The final demo (recorded 2026-05-14) followed the dual-flow plan in the wiki: a 3-minute feature tour led by the web presenter, then a 5-minute single-scenario story ("Mert's first day" → onboarding → recipe → message → mobile reply → I tried → passport stamp → heritage map). Lessons:

- **Live registration during the demo paid off.** Onboarding was the single feature whose value is hardest to convey from a screenshot, and seeing the personalized feed appear immediately after a live signup got the strongest reaction from the panel.
- **Heritage Map was the single most surprising moment.** The arrow from Istanbul through Athens to Stockholm (Ottoman → Swedish dolma → kåldolmar) landed exactly because the page connects three separate stamps + four recipes + a user-authored story under one tradition.
- **Mobile → web sync via push notification is one of the few cross-platform interactions in the demo, and it was the most fragile.** Tested it three times before the run; if the push had dropped we had a screenshot fallback ready.
- **Cultural narration > feature recitation.** Earlier rehearsals leaned heavily on "and here is the X feature." Re-anchoring around Mert and Sarah as actual people changed the audience's read of the platform from "social cooking app" to "cultural sharing tool" — which was the project's framing all along.

## 3.6 What We Would Do Differently from the Start

Six honest answers:

1. **Pick a frontend framework with first-class typing earlier.** We shipped on CRA + plain JS. Several mid-cycle bugs (null username crashes, the `linked_recipe` integer coercion bug, region-name vs. region-id confusion) would have been compile-time errors in TypeScript. The retrofit cost outweighed the velocity advantage by M5.
2. **Lock the data model before building the search & moderation surfaces.** The story-centric refactor (#379, #458) re-shaped story responses mid-cycle and forced parallel rewrites on web (#646) and mobile (#454, #648). A documented serializer contract in the SRS up-front would have saved ~2 weeks of churn.
3. **Open an OpenAPI / Swagger schema endpoint from day one.** The repo never ended up with `drf-spectacular`, so every cross-surface contract dispute was settled by reading `serializers.py`. Wiring `drf-spectacular` is a one-day task and would have removed a class of "the API returns X" vs. "the client expects Y" disputes that absorbed real review time.
4. **Standardize commit author identity earlier.** A single contributor showed up under four different author handles (`Daglar1500`, `laternis`, `Dağlar Eren Tekşen`, etc.), making contribution accounting harder than it needed to be. A team-level `.mailmap` + a brief at the kick-off would have saved this report's author cross-checking work.
5. **Treat seed data as a first-class deliverable, not a chore.** The largest cluster of mid-cycle bugs traced back to seed drift: missing regions on prod (#841), missing rating fixtures (#880), missing ingredient routes (#727), missing cultural facts (#745), missing passport seeds (#848). A weekly seed audit and a dedicated owner from week one would have cut emergency seed PRs by half.
6. **Pre-record a 30-second sales pitch as the very first artifact.** The demo plan crystallized many product decisions (which features to lead with, what story to tell). If we had drafted the pitch in M4 it would have shaped feature prioritisation upstream — instead, several heritage-discovery features felt under-explained in the final UI until the demo rehearsal exposed the gap.

7. **Test on production builds earlier.** Development happened almost exclusively in Expo Go (mobile) and local Docker (backend + web), where certain environment differences are abstracted away — most notably the bundled Google Maps API key that Expo Go injects but a standalone APK does not. The map crash on the signed APK was only caught in final APK testing the week of the release. A monthly "run the latest signed APK end-to-end on a clean device" cadence — and the equivalent for the production web container against the real nginx config — would have surfaced this and the `web` healthcheck regression (#840) days earlier instead of the eve of release.

---

_Cross-references_

- Progress and contributions: `04-progress-teamwork.md` · `05-individual-contributions.md`
- Final SRS, UML: see wiki section 2 (Finalized Project Documentation)
- Release artefact: GitHub Release `1.0.0` (tag `final-milestone`)
