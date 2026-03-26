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

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-1.1 | A guest user can open the home page, browse recipes, and view recipe/story detail pages without logging in | 3.0.1, 3.1.4 |
| UAC-1.2 | A guest user can use the search bar and see results without authentication | 3.0.1, 3.1.4 |
| UAC-1.3 | A new user can register with email, name, and password, then log in successfully | 3.0.2 |
| UAC-1.4 | When a guest tries to create a recipe or story, they are redirected to the login/register page | 3.1.1, 3.1.2 |
| UAC-1.5 | After logging in, the user can access protected features (recipe creation, story creation) | 3.1.3 |
| UAC-1.6 | A logged-in user can log out and is returned to guest state | 3.0.2 |

#### Milestone 2: Core Recipe Features

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-2.1 | An authenticated user can create a recipe with title, description, ingredients (from dropdown), amounts, units, and optional video upload | 3.6.1, 3.6.2, 3.7.1, 3.7.3 |
| UAC-2.2 | The system rejects a recipe missing required fields (title, at least one ingredient, description) | 3.6.6, 3.2.11 |
| UAC-2.3 | Ingredient amount is validated as a positive number; invalid values are rejected | 3.2.8, 3.7.6 |
| UAC-2.4 | A user can submit a new ingredient or unit if not found in the dropdown | 3.7.4, 3.7.5 |
| UAC-2.5 | A published recipe is publicly visible on its detail page showing video, description, and ingredients | 3.6.7, 3.6.8 |
| UAC-2.6 | The three-dot menu and "Edit" action only appear on the author's own recipe cards | 3.2.2, 3.2.3 |
| UAC-2.7 | The Edit page loads pre-populated with all existing recipe data | 3.2.4 |
| UAC-2.8 | After saving edits, the public recipe detail page immediately reflects the changes and a confirmation notification is shown | 3.2.5, 3.2.6 |
| UAC-2.9 | The recipe author can toggle Q&A on/off for their recipe | 3.2.1 |

#### Milestone 3: Search & Stories

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-3.1 | The search bar is accessible from the home page | 3.3.1 |
| UAC-3.2 | A user can select a region from the filter dropdown and see matching recipes and stories | 3.3.2, 3.3.3, 3.3.4 |
| UAC-3.3 | Search results display title, thumbnail, and region tag for each result | 3.3.5 |
| UAC-3.4 | Clicking a search result navigates to the corresponding recipe or story detail page | 3.3.7 |
| UAC-3.5 | When no results match, an appropriate "No results found" message is displayed and the user can adjust the filter | 3.3.6, 3.3.8 |
| UAC-3.6 | An authenticated user can create a story with title and body text | 3.5.1, 3.5.3 |
| UAC-3.7 | During story creation, the user can search and select an existing recipe to link | 3.3.9, 3.5.2 |
| UAC-3.8 | A published story is publicly visible and displays the linked recipe preview | 3.5.4, 3.5.5 |
| UAC-3.9 | Clicking the linked recipe on a story page navigates to the recipe detail page | 3.5.6 |

#### Milestone 4: Social & Interaction

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-4.1 | An authenticated user can post a question or comment on a recipe page | 3.4.1 |
| UAC-4.2 | The recipe creator receives a notification when a new question is posted on their recipe | 3.4.2 |
| UAC-4.3 | A user receives an in-app notification when their question gets a reply | 3.4.3 |
| UAC-4.4 | A user can upvote or mark a reply as "Helpful" | 3.4.4 |
| UAC-4.5 | A user can contact the recipe owner via a dedicated "Contact the Cook" button on the recipe page | 3.4.5 |
| UAC-4.6 | A recipe author can toggle whether others can contact them through their recipes | 3.4.6 |

#### Milestone 5: Advanced Recipe Features

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-5.1 | The system suggests alternative ingredients when a user requests a substitution for an unavailable item | 3.6.10 |
| UAC-5.2 | Substitution suggestions are categorized by type (e.g., "Flavor Match", "Texture Match") | 3.6.11 |
| UAC-5.3 | A user can toggle between original and converted measurement units on the recipe page | 3.6.14 |
| UAC-5.4 | Unit conversions are ingredient-specific (e.g., a cup of flour ≠ a cup of lentils by weight) | 3.6.13 |
| UAC-5.5 | A user can check off available ingredients to isolate what needs substitution | 3.6.15 |
| UAC-5.6 | The shopping list updates dynamically based on selected ingredient substitutes | 3.6.16 |

#### Milestone 6: Non-Functional Requirements & Final Polish

| ID | Acceptance Criterion | Requirement |
|----|----------------------|-------------|
| UAC-6.1 | Font sizes are readable and color contrast meets accessibility standards | 4.1.1 |
| UAC-6.2 | Major interactions are navigable via keyboard | 4.1.2 |
| UAC-6.3 | The recipe edit flow uses large touch targets, clear labels, and minimal steps (elderly-friendly) | 4.1.3 |
| UAC-6.4 | Search results load within ≤ 2 seconds under normal load | 4.2.1 |
| UAC-6.5 | Ingredient and unit dropdowns populate within ≤ 1 second | 4.2.2 |
| UAC-6.6 | Save/update operations complete within ≤ 2 seconds | 4.2.3 |
| UAC-6.7 | Edit actions are enforced server-side (not only UI-level) | 4.4.1 |
| UAC-6.8 | User-submitted ingredients and units are flagged for moderator review before becoming active | 4.4.2 |
| UAC-6.9 | In-progress edits are preserved as draft if save fails or user navigates away, and restored on return | 4.4.3 |

---

## 4. Scenarios and Use Cases

To be considered acceptable, our MVP must successfully handle the following core scenarios. Each scenario maps to specific acceptance criteria defined above.

| Scenario | Description | Must-Pass Acceptance Criteria |
|----------|-------------|-------------------------------|
| **Scenario 1** | Guest browses content, gets redirected to login when attempting to comment, then comments after auth | UAC-1.1, UAC-1.2, UAC-1.4, UAC-1.3, UAC-4.1 |
| **Scenario 2** | Student searches for a recipe, uses unit conversion, and finds ingredient substitutions | UAC-3.1, UAC-3.2, UAC-3.4, UAC-5.3, UAC-5.4, UAC-5.1, UAC-5.2, UAC-5.6 |
| **Scenario 3** | Young man creates a story with audio recording and links a newly created recipe | UAC-1.5, UAC-3.6, UAC-3.7, UAC-2.1, UAC-3.8 |
| **Scenario 4** | Student watches a recipe, contacts the cook via messaging to ask about technique | UAC-1.1, UAC-1.3, UAC-2.5, UAC-4.5, UAC-4.6 |
| **Scenario 5** | Researcher searches recipes by region filter and navigates to detail pages | UAC-3.1, UAC-3.2, UAC-3.3, UAC-3.4, UAC-3.5 |
| **Scenario 6** | Food enthusiast searches recipes by ingredients | UAC-3.1, UAC-3.2, UAC-3.4 |
| **Scenario 7** | Researcher browses story feed, reads a story, navigates to the linked recipe | UAC-3.8, UAC-3.9, UAC-2.5 |
| **Scenario 8** | Elderly content creator registers, uploads a recipe video with free-text description | UAC-1.3, UAC-1.5, UAC-2.1, UAC-2.2, UAC-2.5, UAC-6.3 |
| **Scenario 9** | Content creator edits a published recipe — adds missing ingredient, updates description | UAC-2.6, UAC-2.7, UAC-2.3, UAC-2.4, UAC-2.8, UAC-2.9 |
| **Scenario 10** | Food enthusiast creates a story and links an existing recipe | UAC-1.5, UAC-3.6, UAC-3.7, UAC-3.8, UAC-3.9 |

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
