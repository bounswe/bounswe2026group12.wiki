# MVP Demo Plan 

---

## 1. User Scenarios

### 1.1 Scenario 1 — Student (Recipe Discovery Flow)

**Goal:** Demonstrate recipe discovery, filtering, and decision making flow.

**Steps:**
1. The user starts with the intention of making soup using yogurt they already have.
2. Applies **ingredient filter: "yogurt"**.
3. Observes that results include non-soup dishes.
4. Adds **meal type filter: "soup"**.
5. Selects the first recipe in the list.
6. Notices the recipe contains minced meat (meatball soup) and decides not to proceed.
7. Navigates back to the results page.
8. Adds an additional **cuisine filter: "Black Sea"**.
9. Selects another recipe from the updated results.
10. Opens the recipe detail page and watches the embedded video.

**Features Demonstrated:**
- Multi-filter search
- Dynamic filtering updates
- Recipe detail view
- Video integration

---

### 1.2 Scenario 2 — Content Creator (Teyze) (Story & Recipe Creation Flow)

**Goal:** Demonstrate user generated content, validation, and editing capabilities.

**Steps:**
1. User browses the story feed.
2. Searches for **"içli köfte"**.
3. Opens a story related to the search.
4. Notices the story does not include a linked recipe.
5. Clicks **"Add Recipe"**.
6. System displays a validation warning (user does not own the story).
7. User returns to the story feed.

**Content Creation:**
8. Decides to create a new story based on a personal experience (mother’s recipe with a pistachio twist).
9. Clicks **"Create Story"**.
10. Writes the story content.
11. Uploads a photo (with their mother).
12. Publishes the story.

**Recipe Creation & Editing:**
13. Creates a new recipe linked to the story and publishes it.
14. Opens the recipe in edit mode.
15. Uploads a cooking video.
16. Realizes a missing step (adding pistachio).
17. Adds the missing step to the recipe.
18. Updates the ingredient list by adding pistachio.

**Features Demonstrated:**
- Story feed and interaction
- Ownership validation
- Story creation
- Recipe creation and linking
- Media upload (image & video)
- Recipe editing (steps & ingredients)

---

## 2. Demo Timeline (Script)

### 0:00 – 0:20 (Erencan)
- Introduction
- Web app is already open and authenticated as Student

---

### 0:20 – 2:00 (Erencan)
**Student Scenario**
- Apply yogurt filter
- Show mixed results
- Add soup filter
- Open first recipe → reject due to minced meat
- Go back
- Add Black Sea filter
- Open new recipe
- Play video

---

### 2:00 – 2:15 (Transition)
- Switch to mobile device 

---

### 2:15 – 4:30 (Mustafa)
**Teyze Scenario – Story Interaction**
- Browse story feed
- Search "içli köfte"
- Open story
- Attempt to add recipe → show validation error
- Return to feed

---

### 4:30 – 6:30 (Mustafa)
**Content Creation & Editing**
- Create new story
- Write content + upload image
- Publish story
- Create linked recipe
- Edit recipe
- Upload video
- Add missing step
- Add ingredient

---

### 6:30 – 7:00 (Erencan & Mustafa)
- Summary and value proposition

---

## 3. Demo Data Strategy

### User Roles

- **User**
  - Can browse and view recipes  
  - Can filter and search recipes (ingredient, meal type, cuisine, etc.)  
  - Can view stories  
  - Can create recipes and stories  
  - Can link stories to their own recipes  
  - Can link recipes to their own stories  

---

### Pre-populated State

- **Users:**
  - One *Student user* (Scenario 1)
  - One *Content Creator user (Teyze)* (Scenario 2)

- **Recipes:**
  - Yogurt-based recipes (soup and non-soup)
  - At least one minced-meat soup
  - Black Sea cuisine recipes
  - At least one recipe with video

- **Stories:**
  - Multiple stories in feed
  - At least one story without a linked recipe
  - At least one story with a linked recipe

---

### Edge Case Data

- **Story without Recipe**
  - Used to trigger recipe creation flow

- **Recipe without Story**
  - Demonstrates optional linking

- **Ownership Constraint**
  - Prevents users from modifying others’ content

---

## 4. Role Assignment

### Presentation Roles
- **Web Presenter:** Erencan  
- **Mobile Presenter:** Mustafa 

### Demo Execution
- **Driver:** Dağlar  

### Time & Coordination
- **Timekeeper:** Emirhan, Ufuk  

### Observation
- **Observer:** Uygar  

### Note Taking
- **Notetakers:** Çağan, Ayberk  

---

### Q&A

- **Data and Backend Q&A:** Ahmet, Ayberk, Ufuk  
- **Frontend QA:** Erencan  
- **Mobile QA:** Mustafa, Çağan  

---