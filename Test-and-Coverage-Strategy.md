# Test Plan & Coverage

## 1. Introduction

This document outlines the test plan and coverage for the **Cross-Generational Recipe & Food Heritage Platform**. It describes our testing strategy, outlines user acceptance criteria for each milestone, and identifies the scenarios and use cases the MVP must successfully handle to be considered acceptable from a user perspective.

---

## 2. Testing Strategy

To ensure the reliability of our application, we employ the following testing methodologies:

- **Unit Testing:** We test individual, isolated components and functions — such as the Recipe Card component, the ingredient quantity validator, the search bar input, password hashing, and JWT token logic — to ensure they behave correctly and handle user interactions as expected.
- **API & Integration Testing:** We verify the communication between our frontend UI and the backend database. Tests ensure that when a user submits a "New Recipe" form, the data is correctly routed, stored in the database without data loss, and the server returns a success response. We also test endpoints that fetch the recipe feed, search results, and story data.
- **Frontend / UI Testing:** We test component rendering, user interaction flows, form validations, and conditional UI elements (e.g., the three-dot menu only appearing on the author's own recipe cards) using both component-level and end-to-end approaches.
- **Mock Data:** During the early development phases, before the backend API is fully integrated, we use JSON mock data containing sample recipe titles, image URLs, ingredients, and instructions, allowing us to test UI layouts, grid systems, and responsive design efficiently. In later phases, a seed script populates the test database before each test suite run, and frontend tests use MSW (Mock Service Worker) to intercept API calls when testing in isolation.

### Detailed Testing Breakdown

#### 2.1 Unit Testing

| Aspect | Detail |
|--------|--------|
| **Scope** | Individual functions, model validations, utility helpers, and service-layer logic |
| **Examples** | Ingredient amount validation (positive number check), required-field validators for recipes and stories, unit conversion calculations, password hashing, JWT token generation/verification |
| **Tools** | Backend: pytest (Python) or Jest (Node.js); Frontend: Jest + React Testing Library |
| **Goal** | Ensure each isolated unit behaves correctly for valid, invalid, and edge-case inputs |

#### 2.2 Integration Testing

| Aspect | Detail |
|--------|--------|
| **Scope** | Interactions between components — API endpoints with database, authentication middleware with protected routes, recipe creation flow end-to-end |
| **Examples** | Register → Login → Create Recipe → Verify recipe appears in DB and API response; Story creation with linked recipe verifying foreign key integrity; Search endpoint returning correct results after inserting test data |
| **Tools** | Backend: pytest with test DB / Supertest (Node.js); Frontend: Cypress or Playwright for E2E |
| **Goal** | Verify that connected components work together correctly and data flows through the system as expected |

#### 2.3 API Testing

| Aspect | Detail |
|--------|--------|
| **Scope** | REST API contract verification — request/response formats, status codes, authentication enforcement, error handling |
| **Examples** | `POST /register` returns 201 with valid data, 400 with missing fields; `PUT /recipes/:id` returns 403 when non-author attempts edit; `GET /search?region=Aegean` returns matching recipes; unauthenticated requests to protected endpoints return 401 |
| **Tools** | Postman collections, automated via pytest/Supertest in CI |
| **Goal** | Guarantee API contracts are stable, authentication is enforced server-side, and error responses are consistent |

#### 2.4 Frontend / UI Testing

| Aspect | Detail |
|--------|--------|
| **Scope** | Component rendering, user interaction flows, form validations, conditional UI elements |
| **Examples** | Login form shows validation errors for empty fields; Three-dot menu only renders on user's own recipe cards; Search bar displays "No results found" for empty results; Recipe edit page loads pre-populated with existing data |
| **Tools** | React Testing Library (component-level), Cypress or Playwright (E2E user flows) |
| **Goal** | Ensure the UI correctly reflects application state and provides appropriate feedback to users |

#### 2.5 Mock Data Strategy

| Aspect | Detail |
|--------|--------|
| **Scope** | Seeded test database and mock API responses for consistent, repeatable testing |
| **Data Set** | Pre-seeded users (guest, authenticated student, content creator/cook), sample recipes with ingredients and units from the predefined databases, sample stories linked to recipes, region tags, sample comments and messages |
| **Approach** | A seed script populates the test database before each test suite run. Frontend tests use MSW (Mock Service Worker) or equivalent to intercept API calls when testing in isolation. Integration and E2E tests run against the seeded test database. |
| **Goal** | Provide deterministic test data so results are reproducible across environments |

---

## 3. Test Plan Coverage & User Acceptance Criteria

Our testing coverage focuses heavily on validating that we are building "the right thing" from the user's perspective.

### General MVP Acceptance Criteria

- **Performance & Responsiveness:** The application must load the recipe feed without significant delay. The UI must be fully responsive, providing a seamless experience on both mobile and desktop devices.
- **Data Integrity:** When a user views a recipe, all provided information (title, image, ingredients list, and step-by-step instructions) must be displayed completely and accurately, exactly as submitted.
- **Usability & Navigation:** The site architecture must be intuitive. Users should be able to browse recipes, click to view details, and return to the home page without confusion or broken links.

### Milestone-Level Acceptance Criteria

#### Milestone 1: Foundation & Authentication

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-1.1 | A guest can browse the home page, view recipes/stories, and use the search bar without logging in | 3.0.1, 3.1.4 |
| UAC-1.2 | A new user can register and log in; a logged-in user can log out | 3.0.2 |
| UAC-1.3 | Guests are redirected to login/register when attempting protected actions; after auth they gain full access | 3.1.1, 3.1.2, 3.1.3 |

#### Milestone 2: Core Recipe Features

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-2.1 | An authenticated user can create a recipe with title, description, ingredients (from dropdown with amount/unit), and optional video; required fields and positive-number amounts are validated before saving | 3.6.1, 3.6.2, 3.6.6, 3.7.1, 3.7.3, 3.2.8, 3.2.11 |
| UAC-2.2 | If an ingredient or unit is not found in the dropdown, the user can submit a new one | 3.7.4, 3.7.5 |
| UAC-2.3 | A published recipe is publicly visible with video, description, and ingredients; the author can edit it via a pre-populated Edit page and changes are reflected immediately with a confirmation notification | 3.6.7, 3.6.8, 3.2.2, 3.2.4, 3.2.5, 3.2.6 |
| UAC-2.4 | The Edit/three-dot menu is only visible to the recipe author; the author can toggle Q&A on/off | 3.2.1, 3.2.2, 3.2.3 |

#### Milestone 3: Search & Stories

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-3.1 | Users can search from the home page with a region filter and see results displaying title, thumbnail, and region tag; clicking a result navigates to its detail page; "No results found" is shown when appropriate | 3.3.1–3.3.8 |
| UAC-3.2 | An authenticated user can create a story with title and body, and optionally search and link an existing recipe | 3.5.1, 3.5.2, 3.5.3, 3.3.9 |
| UAC-3.3 | A published story is publicly visible with a linked recipe preview; clicking the linked recipe navigates to the recipe detail page | 3.5.4, 3.5.5, 3.5.6 |

#### Milestone 4: Social & Interaction

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-4.1 | An authenticated user can post questions/comments on a recipe page, and upvote or mark replies as "Helpful" | 3.4.1, 3.4.4 |
| UAC-4.2 | The recipe creator and commenters receive in-app notifications for new questions and replies | 3.4.2, 3.4.3 |
| UAC-4.3 | A user can contact the recipe owner via a "Contact the Cook" button; the author can toggle contact availability | 3.4.5, 3.4.6 |

#### Milestone 5: Advanced Recipe Features

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-5.1 | The system suggests categorized alternative ingredients (e.g., "Flavor Match", "Texture Match") when a user marks an item as unavailable | 3.6.10, 3.6.11, 3.6.15 |
| UAC-5.2 | Users can toggle between original and converted (metric/imperial) units; conversions are ingredient-specific | 3.6.12, 3.6.13, 3.6.14 |
| UAC-5.3 | The shopping list updates dynamically based on selected ingredient substitutes | 3.6.16 |

#### Milestone 6: Non-Functional Requirements & Final Polish

| ID | Acceptance Criterion | Requirements |
|----|----------------------|--------------|
| UAC-6.1 | The UI meets accessibility standards: readable fonts, sufficient contrast, keyboard navigation, and elderly-friendly edit flows with large touch targets | 4.1.1, 4.1.2, 4.1.3 |
| UAC-6.2 | Search results load within ≤ 2s, dropdowns populate within ≤ 1s, and save/update operations complete within ≤ 2s | 4.2.1, 4.2.2, 4.2.3 |
| UAC-6.3 | Edit actions are enforced server-side; user-submitted ingredients/units are flagged for moderation; in-progress edits are auto-saved as drafts | 4.4.1, 4.4.2, 4.4.3 |

---

## 4. Scenarios and Use Cases

To be considered acceptable, our MVP must successfully handle the following core scenarios. Each scenario maps to specific acceptance criteria defined above.

| Scenario | Description | Must-Pass Acceptance Criteria |
|----------|-------------|-------------------------------|
| **Scenario 1** | Guest browses content, gets redirected to login when attempting to comment, then comments after auth | UAC-1.1, UAC-1.3, UAC-1.2, UAC-4.1 |
| **Scenario 2** | Student searches for a recipe, uses unit conversion, and finds ingredient substitutions | UAC-3.1, UAC-5.2, UAC-5.1, UAC-5.3 |
| **Scenario 3** | Researcher searches recipes by region filter and navigates to detail pages | UAC-3.1, UAC-3.3 |
| **Scenario 4** | Student watches a recipe, contacts the cook via messaging to ask about technique | UAC-1.1, UAC-1.2, UAC-2.3, UAC-4.3 |
| **Scenario 5** | Elderly content creator registers, uploads a recipe video, and edits it afterwards | UAC-1.2, UAC-2.1, UAC-2.3, UAC-2.4, UAC-6.1 |
| **Scenario 6** | Food enthusiast creates a story and links an existing recipe | UAC-1.3, UAC-3.2, UAC-3.3 |

---

## 5. Test Coverage Summary

The table below maps each functional requirement area to the applicable test types, ensuring full traceability.

| Requirement Area | Unit | Integration | API | UI/E2E | Mock Data |
|------------------|:----:|:-----------:|:---:|:------:|:---------:|
| **3.0 – Guest Access** | | | ✓ | ✓ | ✓ |
| **3.1 – Authentication & Profiles** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **3.2 – Recipe Management (Edit)** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **3.3 – Search & Discovery** | | ✓ | ✓ | ✓ | ✓ |
| **3.4 – Social & Interaction** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **3.5 – Stories** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **3.6 – Recipes (Creation & Advanced)** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **3.7 – Ingredient & Unit Database** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **4.1 – Accessibility** | | | | ✓ | |
| **4.2 – Performance** | | ✓ | ✓ | ✓ | ✓ |
| **4.3 – Data Integrity** | ✓ | ✓ | | | ✓ |
| **4.4 – Security & Data Governance** | ✓ | ✓ | ✓ | ✓ | ✓ |
