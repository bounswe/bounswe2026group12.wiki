## About Me
<img src="https://github.com/user-attachments/assets/ad167be3-47cf-4c3f-9086-c28091a795e1" width="200" />

## Introduction
Hi, I'm **Emirhan Şimşek**. I'm currently pursuing a double major in Computer Engineering and Industrial Engineering at **Boğaziçi University**. 

I'm excited to contribute to this project, learn new technologies, and collaborate with this team to build something impactful.

---

## Skills
* **Languages:** Java, C++, Python
* **Technologies:** SQL, Solidity, Git
* **Interests:** Backend Development, Game Dev, AI

---

### Contact
* **Email:** emirhan.simsek@std.bogazici.edu.tr
* **GitHub:** https://github.com/Emirhan777
* **LinkedIn:** https://www.linkedin.com/in/emirhan-%C5%9Fim%C5%9Fek-717a93166/




Personal Contributions:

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

