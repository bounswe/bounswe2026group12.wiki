# Final Milestone Deliverables

> CMPE 354 Spring 2026 · Group 12 (genipe) · Final Milestone submission index.
>
> **Release tag:** [`final-milestone`](https://github.com/bounswe/bounswe2026group12/releases/tag/final-milestone) · **Release name:** `1.0.0` · **Live web app:** [https://genipe.app](https://genipe.app) · **Android APK:** attached to the release.

This page is the single submission entry-point: it lists every deliverable required by the *CMPE 354 Spring 2026 Final Milestone Deliverables* rubric and links to where each one is committed (repository or wiki).

---

## 1. Meeting notes

All weekly meeting reports, customer meetings, and the design / use-case meetings are linked from the wiki sidebar under **📅 Weekly Meetings**, and the full index is on **[[All Meeting Notes]]**. Backend-team specific notes are under **Backend Meeting #1 Report | 01.04.2026**.

## 2. Finalized Project Documentation

| Artifact | Location |
|---|---|
| **Final SRS** | [[Requirements]] · [[Initial User Scenarios]] · [[Use Case Diagram (Final)]] |
| **Class Diagrams** | [[Class Diagram]] · [[Class Diagram - Subgroup 1]] · [[Class Diagram - Subgroup 2]] · [[Class Diagram - Subgroup 3]] · [[Class Diagram - Subgroup 4]] |
| **Use Case Diagrams** | [[Use Case Diagram (Final)]] · plus initial variants in the sidebar |
| **Sequence Diagrams** | [[Sequence Diagram]] · 1–10 in the sidebar |

## 3. Project Review (Executive Summary)

→ **[[Executive Summary for Final Milestone]]**

Contains (per rubric):

1. Project status summary
2. Status of the deliverables
3. Final release notes
4. Changes to the development process and their impact
5. Final demo reflections and lessons learned
6. What we would do differently from the start

## 4. Progress Based on Teamwork

→ **[[Progress Based on Teamwork]]**

Contains (per rubric):

1. Team member contributions table — alphabetical by surname, reverse-chronological PR list per member, only items merged into the final product
2. Status of requirements — Completed / In Progress / Not Started against the final SRS
3. **API Endpoints** — endpoint inventory + four sample usage scenarios (three new — Rate, Bookmark, Passport — plus one composition test on unified search) with multi-line cURL + JSON response
4. **User Interface / User Experience** — repo links and the screenshot catalogue ([`docs/final-milestone/screenshots/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/docs/final-milestone/screenshots) — see the folder's `README.md` for the capture matrix)
5. **Utilized Standards (W3C)** — summary table + deep dives for WCAG 2.1 AA, WAI-ARIA 1.2, HTTP/REST (RFC 7231)
6. **Testing & QA** — verbose test reports (XML + HTML) for backend / web / mobile, new test evidence (integration, E2E, UI/UX), and impact analysis (coverage / bug detection / readiness)
7. Demo reflections & notes

### Test reports (machine-readable + human-readable)

Located in [`docs/final-milestone/reports/`](https://github.com/bounswe/bounswe2026group12/tree/final-milestone/docs/final-milestone/reports). Reproduction instructions: [`RUN.md`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/RUN.md).

| Layer | XML (JUnit / Cobertura) | HTML |
|---|---|---|
| Backend | [`backend-coverage.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/backend-coverage.xml) | [`backend-html/index.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/backend-html/index.html) |
| Web | [`web-junit.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/web-junit.xml) | [`web-test-report.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/web-test-report.html) |
| Mobile | [`mobile-junit.xml`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/mobile-junit.xml) | [`mobile-test-report.html`](https://github.com/bounswe/bounswe2026group12/blob/final-milestone/docs/final-milestone/reports/mobile-test-report.html) |

**Run on 2026-05-16** (against the `final-milestone` tag): 890 backend + 794 web + 202 mobile = **1,886 tests passing**.

## 5. Individual Contributions

→ **[[Individual Contributions]]**

Sorted alphabetically by surname, scoped to the current milestone window only. Per the rubric's "Format per Member" each subsection contains:

1. Responsibilities
2. Main Contributions
3. Significant Issues — Code-related (Top 3) + Non-code-related (Top 3)
4. Pull Requests
5. Conflict Resolution
6. AI Transparency & Documentation
7. Individual Testing Efforts
8. Additional Information

Also see the AI usage for final milestone window: https://github.com/bounswe/bounswe2026group12/wiki/AI-Usage-%E2%80%94-Final-Milestone-Window

## 6. Final release of the software

| Item | Value |
|---|---|
| Release name | `1.0.0` |
| Tag | [`final-milestone`](https://github.com/bounswe/bounswe2026group12/releases/tag/final-milestone) |
| Live web | [https://genipe.app](https://genipe.app) |
| APK | `app-release.apk` attached to the release |
| README (root) | [`README.md`](https://github.com/bounswe/bounswe2026group12/blob/main/README.md) |
| Local setup | [`SETUP.md`](https://github.com/bounswe/bounswe2026group12/blob/main/SETUP.md) |
| Production bring-up | [`ops/PROD.md`](https://github.com/bounswe/bounswe2026group12/blob/main/ops/PROD.md) |
| Rollback runbook | [`ops/ROLLBACK.md`](https://github.com/bounswe/bounswe2026group12/blob/main/ops/ROLLBACK.md) |
| `docker-compose.yml` | [link](https://github.com/bounswe/bounswe2026group12/blob/main/docker-compose.yml) (+ `docker-compose.prod.yml`) |
| Web `.env.example` | [link](https://github.com/bounswe/bounswe2026group12/blob/main/.env.example) |
| Mobile `.env.example` | [link](https://github.com/bounswe/bounswe2026group12/blob/main/app/mobile/.env.example) |
| Default credentials | See [`README.md` § Default credentials](https://github.com/bounswe/bounswe2026group12/blob/main/README.md#default-credentials) — `Cred User1` (admin) + `Cred User2` (regular) |
| Data seeding | See [`README.md` § Data seeding](https://github.com/bounswe/bounswe2026group12/blob/main/README.md#data-seeding) |
| Mobile network config | See [`SETUP.md` § Mobile network configuration](https://github.com/bounswe/bounswe2026group12/blob/main/SETUP.md#mobile-network-configuration-host-ip-resolution) |

---

## Supplementary

- **Final Demo Plan:** [[Final Demo Plan]]
- **Final Milestone Sprint Plan:** [[Final Milestone - Sprint Plan]]
- **Final Milestone Tasks (M4–M9 roadmap + status):** [[Final Milestone - Tasks]]
- **Milestone Definitions M4–M9:** [[Milestone Definitions M4‐M9]]
- **Test & Coverage Strategy:** [[Test and Coverage Strategy]] · [[Test-and-Coverage-Strategy-v2]]
