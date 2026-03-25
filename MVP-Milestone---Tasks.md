# MVP Roadmap & Checklist (Due April 7, 2026)

## Milestone 1: Foundation & Authentication

### Guest Access
* [ ] **Public Routing:** Configure routing to allow unauthenticated access to the Home, Search, Recipe Detail, and Story Detail pages. `[Frontend]`
* [ ] **Public Endpoints:** Ensure search and retrieval APIs do not require an authorization token. `[Backend]`

### User Authentication
* [ ] **Auth Database Schema:** Set up the User table/collection (ID, Email, Password Hash, Name). `[Backend, DevOps-Backend]`
* [ ] **Auth API Endpoints:** Implement `/register`, `/login`, and `/logout` endpoints with JWT or session management. `[Backend]`
* [ ] **Auth UI Flows:** Build the Registration and Login forms with basic validation. `[Frontend]`
* [ ] **State Management:** Implement user session state (e.g., Context API/Redux) to track if a user is logged in. `[Frontend]`
* [ ] **Protected Routes:** Implement route guards to redirect unauthenticated users to the Login page when they try to create a recipe/story. `[Frontend]`
* [ ] **Endpoint Protection:** Secure creation/editing APIs via middleware to verify authentication tokens. `[Backend]`

---

## Milestone 2: Core Recipe Features

### Ingredient & Unit Database
* [ ] **Database Seeding:** Design the schema and seed the initial predefined Ingredient and Unit tables. `[Backend, DevOps-Backend]`
* [ ] **Lookup APIs:** Create GET endpoints to fetch lists of ingredients and units for the frontend dropdowns. `[Backend]`
* [ ] **Custom Submission API:** Build endpoints allowing users to submit new ingredients/units if not found. `[Backend]`
* [ ] **Selection UI:** Implement searchable dropdown components for selecting or adding ingredients/units during recipe creation. `[Frontend]`

### Recipe Creation & Publishing
* [ ] **Media Storage Setup:** Configure cloud storage (e.g., AWS S3) for handling video and image uploads. `[DevOps-Backend, Backend]`
* [ ] **Recipe Creation API:** Build the POST endpoint to save a new recipe, linking it to the author, ingredients, and media URLs. Validate that required fields are present and ingredient amounts are positive numbers. `[Backend]`
* [ ] **Creation UI:** Build the Recipe Upload form, including fields for description, dynamic ingredient list, and video upload. Implement client-side validation. `[Frontend]`
* [ ] **Recipe Detail View:** Build the UI page to consume the Recipe API and display the video, description, and ingredients clearly. `[Frontend]`

### Recipe Editing
* [ ] **Edit API & Authorization:** Build the PUT/PATCH endpoint to update a recipe. Crucially, verify that the requester is the original author before saving changes. `[Backend]`
* [ ] **Edit UI:** Build the pre-populated Edit Page (reusing the creation form components where possible). `[Frontend]`
* [ ] **Author-Only Visibility:** Implement logic on the Recipe Detail page to only render the "Edit" button if the logged-in user ID matches the recipe author ID. `[Frontend]`
* [ ] **Success Notifications:** Implement a toast/notification system to confirm successful updates. `[Frontend]`
* [ ] **Q&A Toggle:** Add a boolean field to the Recipe schema for Q&A status and implement the toggle in the UI. `[Backend, Frontend]`

---

## Milestone 3: Search & Stories

### Search & Discovery
* [ ] **Search & Filter API:** Build a robust GET endpoint that accepts query parameters (keywords, region) and returns matching recipes and stories. `[Backend]`
* [ ] **Search UI:** Implement the search bar and region filter dropdown on the home page. `[Frontend]`
* [ ] **Results Display UI:** Build the grid/list layout to display result cards (Title, Thumbnail, Region Tag). `[Frontend]`
* [ ] **Empty State UI:** Design and implement a user-friendly "No results found" message. `[Frontend]`

### Stories
* [ ] **Story Database Schema:** Create the Story table (ID, AuthorID, Title, Body, LinkedRecipeID). `[Backend]`
* [ ] **Story API:** Build POST and GET endpoints for creating and retrieving stories. `[Backend]`
* [ ] **Story Creation UI:** Build the form for writing a story, including client-side validation for required fields. `[Frontend]`
* [ ] **Recipe Linking UI:** Build a mini-search component inside the Story Creation form to allow users to find and select one of their recipes to link. `[Frontend]`
* [ ] **Story Detail View:** Build the UI to display the story text alongside a clickable preview card of the linked recipe. `[Frontend]`