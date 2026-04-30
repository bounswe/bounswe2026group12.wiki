# Milestone 4-5-6 Planning Meeting

**Date:** 2026-04-30

### Participants
* [x] Ahmet Akdağ
* [x] Ufuk Altunbulak
* [x] Ahmet Ayberk Durak
* [x] Emirhan Şimşek
* [x] Uygar Apan (`roboticrustacean`)
* [x] Eren Can Özkaya
* [x] Mustafa Ocak
* [x] Mustafa Çağan İslam
* [x] Dağlar Tekşen

---

### Agenda
1. **Milestone 4 — sprint kickoff:** lock the M4 backlog and start implementation immediately.
2. **Milestone 5 — requirements review & issue planning:** advanced recipe features and cultural discovery.
3. **Milestone 6 — requirements review & issue planning:** non-functional requirements, polish and release.
4. **Cultural & heritage emphasis:** make sure the project's identity is reflected in issue titles, descriptions and acceptance criteria — not just in the SRS.
5. **Working model for the final sprint:** sub-group split for parallel speed; how we handle bugs surfaced during issue-opening.

---

### Notes

* **M4 — planned and started today.**
    * The full team re-walked the M4 requirement cluster (3.4.1–3.4.6 and the draft cultural / personalization items D.5–D.7, D.9) and locked the M4 backlog.
    * Issues are filed in `new-issues.md` under the M4 prefix and assigned per sub-group.
    * Implementation started immediately after the meeting — M4 is treated as a running sprint, not a future plan.

* **M5 — reviewed and planned.**
    * Requirements 3.6.4, 3.6.5, 3.6.9–3.6.16 plus draft items D.1–D.4, D.8 walked through by the relevant sub-groups.
    * Scope locked across substitution, conversion engine, story-centric data model, map discovery, event-based Explore and cultural seed data.
    * Issues opened under the M5 prefix.

* **M6 — reviewed and planned.**
    * Non-functional requirements 4.1.1–4.4.3 and draft item D.10 walked through.
    * Scope locked across accessibility, performance budgets, referential integrity, server-side enforcement, moderation queue, and release artefacts (signed APK, prod compose, deploy).
    * Issues opened under the M6 prefix.

* **Cultural & heritage emphasis — explicit decision.**
    * Cross-generational, cross-cultural identity is the project's differentiator; it cannot live only in the SRS.
    * Every issue we open from now on must carry the cultural / heritage framing in its description and acceptance criteria where it applies — not as flavour text but as a check the reviewer can fail on.
    * Concretely: substitution suggestions, ingredient density values, regional theming, event-based Explore, daily cultural content and cultural-tag moderation must cite cultural sources or domain reviewers in the issue body. Uncited cultural values are blocked at PR review.
    * Search, filter and onboarding issues must surface culture / region / event dimensions as first-class controls, not buried under "advanced filters".

* **Working model — sub-group split for speed.**
    * Backend, Frontend and DevOps work in parallel on their own slices.
    * Each sub-group owns review, planning and implementation for the issues that fall in its scope.
    * Cross-group dependencies (notification infra → Q&A / messaging push, filter API → filter UI, ingredient hierarchy → substitution UI, etc.) are called out in the issue body so the dependent side can plan around them.
    * Daily async check-ins; full-team sync at the end of each sprint week.

* **Bugs surfaced while opening issues.**
    * While walking through the requirements and writing the new issues, we will inevitably find regressions and gaps in the MVP. Decision: do not absorb them into the feature issue.
    * Open a separate **bug** issue, attach it to the milestone the surrounding work belongs to (M4 / M5 / M6 / TD), label it `bug`, and continue with the planning flow without breaking rhythm.
    * The MVP-demo regressions already discovered (login flow reliability, session/timeout refactor, auth race conditions) are tracked under the `#TD-` prefix and are being cleared before the M4 feature work lands.

---

### Action Items & Assignees

* [x] **Task:** Lock the M4 backlog in `new-issues.md` and start the M4 sprint. | **Assignee:** Whole team
* [ ] **Task:** Backend sub-group — refine all M5 / M6 backend issues (data models, APIs, server-side enforcement, performance, moderation, referential integrity). | **Assignee:** Backend sub-group
* [ ] **Task:** Frontend sub-group — refine all M5 / M6 UI issues (substitution UI, unit toggle, story-centric feed, accessibility, elderly-friendly edit flow). | **Assignee:** Frontend sub-group
* [ ] **Task:** DevOps sub-group — refine all M6 release & infra issues (signed APK, prod compose, deploy pipeline, latency budgets). | **Assignee:** DevOps sub-group
* [ ] **Task:** Add cultural / heritage acceptance criteria to every issue where it applies; block PR review on uncited cultural values. | **Assignee:** Issue authors, enforced by reviewers
* [ ] **Task:** File any bug surfaced during issue-opening as a separate `bug` issue attached to the relevant milestone. | **Assignee:** Whoever finds the bug
* [ ] **Task:** End-of-week sub-group sync to flag at-risk items (notification infra, rich filter API, cultural seed accuracy, domain-aware search). | **Assignee:** Sub-group leads
