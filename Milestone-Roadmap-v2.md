> 🚀 **MVP Milestone:** April 7, 2026
🏁 **Final Milestone:** May 14, 2026
> 

---

## 🚀 MVP Milestone — April 7, 2026

### Milestone 1: Foundation & Authentication

> **Requirements:** 3.0.1, 3.0.2, 3.1.1–3.1.4
> 

### Guest Access

- Guests shall be able to browse the platform without authentication (3.0.1)
- Guests shall be able to use the search bar and view recipes and stories (3.1.4)

### User Authentication

- Users shall be able to register and log in to the platform (3.0.2)
- Unauthenticated users shall be redirected to login/register when accessing protected features (3.1.2)
- Authenticated users shall be able to create posts and access messaging (3.1.1, 3.1.3)

---

### Milestone 2: Core Recipe Features

> **Requirements:** 3.2.1–3.2.11, 3.6.1–3.6.8, 3.7.1–3.7.6
> 

### Recipe Creation & Publishing

- Authenticated users shall be able to upload recipes with video and/or description (3.6.1, 3.6.2)
- Recipe detail page shall display video, description, and ingredients (3.6.8)
- System shall validate required fields before allowing publishing (3.6.6)
- Published recipes shall become publicly visible (3.6.7)

### Recipe Editing

- Authors shall be able to edit their own recipes via a pre-populated Edit Page (3.2.3, 3.2.4)
- Edit option shall only be visible to the recipe's author (3.2.2)
- Changes shall be persisted and immediately reflected on the detail page (3.2.5)
- A confirmation notification shall be shown after a successful update (3.2.6)
- Authors shall be able to enable or disable the Q&A section on their recipes (3.2.1)

### Ingredient & Unit Database

- System shall maintain a predefined ingredient database for recipe creation/editing flows (3.7.1, 3.7.3)
- System shall maintain a flat, independent unit database (3.7.2)
- Users shall be able to submit new ingredients and units if not found in the dropdown (3.7.4, 3.7.5)
- Ingredient amount shall be validated as a positive number (3.7.6, 3.2.8)

---

### Milestone 3: Search & Stories

> **Requirements:** 3.3.1–3.3.9, 3.5.1–3.5.6
> 

### Search & Discovery

- A search bar shall be accessible from the home page (3.3.1)
- A region filter shall be available alongside the search bar (3.3.2, 3.3.3)
- Search shall return recipes and stories matching the selected region (3.3.4)
- Results shall display title, thumbnail, and region tag (3.3.5)
- Clicking a result shall navigate to the corresponding detail page (3.3.7)
- An appropriate message shall be shown when no results are found (3.3.6, 3.3.8)

### Stories

- Stories shall include a title and body text (3.5.1)
- Stories may include linked recipes; users shall be able to search and select a recipe when creating a story (3.5.2, 3.3.9)
- Required fields shall be validated before publishing (3.5.3)
- Published stories shall be publicly visible (3.5.4)
- Story detail page shall display the linked recipe preview with a navigable link (3.5.5, 3.5.6)

---

## 🏁 Final Milestone — May 14, 2026

> 🆕 **Guiding Principle — Culture First (new):** Following the 15.04.2026 customer demo debrief and 16.04.2026 planning meeting, the platform's primary identity is cultural heritage; recipes are a vehicle. Every milestone below incorporates this direction.
> 

### Milestone 4: Social, Interaction & Personalization 🆕 *(renamed — added "& Personalization")*

> **Requirements:** 3.4.1–3.4.6 • 🆕 D.5 Cultural Onboarding v2 • 🆕 D.6 Rich Filtering • 🆕 D.7 Daily Cultural Content • 🆕 D.9 Profile Navigation
> 

### Q&A and Comments

- Users shall be able to post questions or comments on recipe pages (3.4.1)
- Recipe creators shall be notified when a new question is posted on their recipe (3.4.2)
- Users shall receive in-app notifications when their question receives a reply (3.4.3)
- Users shall be able to upvote or mark a reply as "Helpful" (3.4.4)

### Messaging

- Users shall be able to contact a recipe's author via a dedicated button on the recipe page (3.4.5)
- Authors shall be able to toggle whether other users can contact them via their recipes (3.4.6)

### 🆕 Personalization & Cultural Entry Points *(new section)*

- During registration, users shall be able to specify cultural interests, regional ties, religious preferences, and traditional/event interests (D.5.1)
- Preferences collected during onboarding shall personalize the home feed, Explore section, map discovery, and recommendations (D.5.2)
- Discovery flows shall support positive/negative filters (e.g., "vegan included", "garlic excluded") combinable across culture, event, diet, and ingredient axes (D.6)
- The home feed shall surface daily cultural facts, quizzes, and calendar/holiday-driven themed content personalized by user profile (D.7)
- Post and story cards shall link to the author's profile page across web and mobile (D.9)

---

### Milestone 5: Advanced Recipe Features & Cultural Discovery 🆕 *(renamed — added "& Cultural Discovery")*

> **Requirements:** 3.6.4–3.6.5, 3.6.9–3.6.16 • 🆕 D.1 Story-Centric • 🆕 D.2 Map-Based Discovery • 🆕 D.3 Event-Based Explore • 🆕 D.4 Domain-Aware Search • 🆕 D.8 Realistic Mock Data
> 

### Ingredient Substitution

- System shall maintain a hierarchy of ingredients based on flavor, texture, and chemical properties (3.6.9)
- System shall automatically suggest alternative ingredients when a substitution is requested (3.6.10)
- Substitutions shall be categorized and labeled by type (e.g., "Flavor Match", "Texture Match") (3.6.11)
- Users shall be able to check off available ingredients to isolate what needs substitution (3.6.15)
- Shopping list shall update dynamically based on selected substitutes (3.6.16)

### Unit Conversion

- System shall support dynamic unit conversion between informal and standard units (3.6.5, 3.6.12)
- Conversions shall be ingredient-specific (e.g., a cup of flour ≠ a cup of lentils by weight) (3.6.13)
- Users shall be able to toggle between original and converted measurements on the recipe page (3.6.14)
- A generic conversion API shall be exposed to clients (3.6.5) 🆕

### 🆕 Cultural Discovery *(new section)*

- Stories shall become the primary content unit, with recipes modeled as supporting elements linked to stories (D.1.1)
- Recipe detail pages shall link to their associated story, and story detail pages shall link to their associated recipes (D.1.2)
- A map-based discovery screen shall organize content by geographic and cultural regions, adapting visual theme to the focused region (D.2.1, D.2.2)
- Map interactions shall surface region-specific stories and recipes for discovery (D.2.3)
- An Explore section shall surface content organized around life events such as weddings, funerals, graduations, and religious holidays (D.3.1)
- Event categories shall be combinable with cultural context such as religion and region (D.3.2)
- Search shall combine region, event, and dietary context so that queries like "Balkan wedding dishes" return culturally aligned results (D.4)
- Demo-era mock content shall be replaced with culturally grounded, realistic seed data (D.8.1)
- User-submitted cultural tags (event, region, tradition) shall be routed through moderator review, aligned with 4.4.2 (D.8.2)

---

### Milestone 6: Non-Functional Requirements, Polish & Release 🆕 *(renamed — added "Polish & Release")*

> **Requirements:** 4.1.1–4.4.3 • 🆕 D.10 Release Artifacts
> 

### Accessibility

- System shall support readable font sizes and sufficient color contrast (4.1.1)
- System shall support keyboard navigation for major interactions (4.1.2)
- Recipe edit flow shall be optimized for elderly users with large targets and plain-language prompts (4.1.3)

### Performance

- Search results shall load within ≤ 2 seconds under normal load (4.2.1)
- Ingredient and unit dropdowns shall populate within ≤ 1 second (4.2.2)
- Save/update operations shall complete within ≤ 2 seconds (4.2.3)

### Data Integrity & Security

- Each recipe and story shall have a unique identifier (4.3.1)
- Referential integrity between recipes and linked stories shall be maintained (4.3.2)
- Edit actions shall be enforced server-side in addition to UI-level restrictions (4.4.1)
- User-submitted ingredients and units shall be flagged for moderator review (4.4.2)
- In-progress edits shall be auto-saved as drafts and offered for restoration on return (4.4.3)

### 🆕 Release Artifacts *(new section)*

- Final delivery shall include a signed APK and a production-ready web build (D.10.1)
- A validated `docker-compose.prod.yml` shall be provided for backend deployment (D.10.1)
- Release notes and setup documentation shall be available at the repository root (D.10.2)

---

### 🆕 Cross-Cutting: Tech Debt & Fixes *(new section)*

> **Timeframe:** Apr 17 – Apr 24 (front-loaded, before feature work accelerates)
> 

### Stability Fixes Flagged in Demo

- Login flow reliability issues shall be reproduced, fixed, and covered by regression tests
- Session, timeout, and state management shall be refactored for consistency across web and mobile
- Authentication race conditions observed during the demo shall be eliminated
- The MVP build shall be tagged and its artifact preserved for reference
- An on-device APK manual test suite shall be executed before the final release

---

## 🆕 📝 Draft Requirement Notes *(new section)*

> The requirements labeled D.1–D.10 above originate from the 15.04.2026 customer meeting and 16.04.2026 planning meeting. They are currently in **draft** status and will be assigned formal numbering (e.g., 3.8 Cultural Discovery, 3.9 Personalization & Cultural Onboarding, 3.10 Rich Filtering, 3.11 Daily Cultural Content, 3.12 Content Quality & Moderation, 4.5 Release & Packaging) after team review and merged into the Requirements wiki.
>