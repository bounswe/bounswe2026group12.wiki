# Initial User Scenarios

---

## Scenario 1 | Guest (Surf and Restricted Usage)

**Background:** User is a food enthusiast browsing the web for regional food history. They want to watch a traditional cooking video and read cultural context without creating an account, but they also want to interact by commenting.

**Actor:** Guest (Unauthenticated User)

**Goal:** Browse and consume public heritage content (videos/recipes/stories) and be guided to sign up when attempting restricted actions (e.g., commenting).

Pre-conditions:
 * User is not logged in.
 * The platform has publicly accessible content (at least one video/recipe/story marked as Public).
 * Access control rules exist for guest vs authenticated users.

Scenario Flow:
	1.	User lands on the Landing/Home Page from a search engine or shared link.
	2.	Application displays public content sections such as featured recipes, regional food stories, and videos.
	3.	User clicks on a public Video Card titled (e.g.) “Aegean Herb Stew – History & Technique.”
	4.	Application opens the Content Detail Page, showing:
* video player
* recipe summary (if linked)
* region/culture tags
* related story excerpt (if linked)
* read-only comment preview
	5.	User watches the public video and scrolls to the Comments area.
	6.	User clicks “Write a comment” (or the comment input field).
	7.	Application detects the user is a guest and shows an Authentication Gate modal/page:
* “Sign up or log in to comment”
* buttons: Sign up, Log in
* optional: Continue browsing
	8.	User selects Sign up (or Log in) and completes authentication.
	9.	Application redirects the user back to the same Content Detail Page (preserving context).
	10.	Comment box becomes enabled; user submits a comment and sees it posted.

Related Requirements:
	1.	Guest Access & Public Content

* 1.1 System shall allow guests to access the platform without authentication.
* 1.2 System shall allow guests to browse and view public videos/recipes/stories.
* 1.3 System shall display heritage metadata (e.g., region, cultural tags, story links) on public content pages.

	2.	Restricted Actions & Authentication Gate

* 2.1 System shall prevent guests from performing restricted actions (e.g., commenting, saving, messaging).
* 2.2 When a guest attempts a restricted action, the system shall display an authentication prompt (Sign up / Log in).
* 2.3 After successful authentication, the system shall redirect the user back to the originally requested content page.

	3.	Comments Visibility & Interaction

* 3.1 System shall display comments on public content to guests in read-only mode.
* 3.2 System shall enable comment creation only for authenticated users.
* 3.3 System shall provide basic abuse protection for comment-related endpoints (e.g., rate limiting/bot protection).

	4.	Search & Discovery (Guest Mode)

* 4.1 System shall allow guests to search and filter public recipes/videos/stories.
* 4.2 System shall restrict certain search results and/or detail fields based on visibility rules (Public vs Members-only).

---

## Scenario 2 | Student Learner (Substitution Logic)

**Background:** User is a college student living in a dormitory who misses home-cooked meals. They want to make a specific regional lentil soup, but they lack the exact traditional ingredients and only have a basic kitchen scale.

**Actor:** Authenticated User (Student Learner)

**Goal:** Find a recipe and adapt it to available ingredients and measurement systems.

**Pre-conditions:**

* User is signed up and logged in.
* The platform has an existing database of traditional recipes with mapped ingredient ontologies.

**Scenario Flow:**

1. User is on the **Home Page** and searches for "Traditional Lentil Soup."
2. User selects a recipe shared by a "Neighborhood Cook."
3. Application displays the **Recipe Detail Page**, showing ingredients in traditional units (e.g., "3 coffee cups of lentils," "1 knob of butter").
4. User clicks the **"Convert Units"** toggle.
5. Application uses the **Unit Conversion** engine to transform traditional measurements into metric units (grams/ml).
6. User notices they are missing "Clarified Butter (Ghee)" and "Köy Biberi" (Village Pepper).
7. User clicks the **"Find Substitutions"** button next to the missing ingredients.
8. Application queries the **Ingredient Ontology** and suggests:
* *Butter + Oil* as a flavor-profile match for Ghee.
* *Bell Pepper* as a structural match for Village Pepper.


9. User selects the suggested substitutes, and the application updates the **Shopping List** view accordingly.

**Related Requirements:**

1. **Ingredient Ontology & Substitution**
* **1.1** System shall maintain a hierarchy of ingredients based on flavor, texture, and chemical properties.
* **1.2** System shall suggest alternative ingredients when a user marks an item as "unavailable."
* **1.3** Substitutions shall be categorized by "Flavor Match" or "Texture Match."


2. **Unit Conversion Logic**
* **2.1** System shall support conversion between traditional/informal units (cups, pinches, spoons) and standard metric/imperial units.
* **2.2** Conversions must be ingredient-specific (e.g., a "cup" of flour has a different weight than a "cup" of lentils).


3. **Recipe Display & Interaction**
* **3.1** System shall allow users to toggle between original and converted units.
* **3.2** System shall allow users to "check off" available ingredients to see what remains to be substituted.


4. **Search & Discovery**
* **4.1** System shall allow users to filter search results based on the availability of ingredients in their "Digital Pantry."



---

---

## Scenario 3 | Preserve a Family Recipe with a Voice Story

**Background:**  
A young man wants to preserve a traditional dessert recipe that belongs to his elderly mother. The recipe has been passed down through generations in their family. During a Ramadan Bayram many years ago in their village, there was an abundance of pumpkin, semolina, milk, and melon. Using these ingredients, the family created a unique dessert called *melon semolina pudding*.  

The young man worries that this tradition might be lost in the future. His mother prefers speaking rather than writing, so she records the story behind the recipe using a voice recording. The young man then adds written details and publishes the story and recipe on the platform so it can be preserved and shared.

---

**Actor:**  
Young Man (Authenticated User)

---

**Goal:**  
Record his mother’s story and publish it together with the family recipe so that the tradition can be preserved.

---

**Pre-conditions:**
- The young man is signed up for the platform.
- The young man is logged in.
- The device supports audio recording.

---

**Scenario Flow:**

1. The young man is on the **Home Page**.
2. He clicks the **Share Story** button.
3. The application opens the **Story Creation screen** in draft mode.
4. The young man clicks the **Record Story** option.
5. His mother narrates the history of the dessert using a **voice recording**.
6. The application saves the **audio recording** as part of the story draft.
7. The young man adds a **title** and short **written description** explaining the recipe.
8. He clicks the **Add Recipe** option.
9. The application opens the **Recipe Creation screen**.
10. The young man enters the **ingredients and preparation steps** based on his mother’s instructions.
11. He links the recipe to the story.
12. The young man clicks the **Publish Story** button.
13. The application publishes the story together with the linked recipe so other users can discover it.

---

## Related Requirements

### 1. Authentication & Access Control
- **1.1** The system shall allow authenticated users to create stories and recipes.
- **1.2** Unauthenticated users shall be redirected to the login or register page before accessing content creation features.

### 2. Story Content Requirements
- **2.1** The system shall allow users to create stories that include text descriptions.
- **2.2** The system shall allow stories to include voice recordings.
- **2.3** The system shall store uploaded audio recordings as part of the story content.

### 3. Recipe Creation Requirements
- **3.1** The system shall allow users to create recipes by entering ingredients and preparation steps.
- **3.2** The system shall allow users to link a recipe to a story.

### 4. Publishing Requirements
- **4.1** The system shall validate that required fields are completed before allowing publishing.
- **4.2** After successful publishing, the story and its linked recipe shall become publicly visible.

### 5. Navigation & Display Requirements
- **5.1** The story detail page shall display the story text and the audio recording.
- **5.2** The story detail page shall display a preview of the linked recipe.
- **5.3** Clicking the linked recipe shall navigate to the recipe detail page.


```mermaid
flowchart TD

A[Young man opens Home Page] --> B[Clicks Share Story]
B --> C[Records mother's voice story]
C --> D[Adds title and short description]
D --> E[Creates recipe from mother's instructions]
E --> F[Links recipe to the story]
F --> G[Publishes story]
G --> H[Story and recipe become visible on the platform]
```


---
## Scenario 4 | Student Learner (Connecting with the Cook Logic)

**Background:**  
User is a college student who likes to learn about cooking techniques and wants to better understand the logic behind specific steps in a recipe.

**Flow:**  
They enter the platform → register & log in → watch a recipe → have questions about the cooking techniques → contact the cook.

**Goal:**  
Ask the cook questions about specific cooking techniques after watching a recipe, in order to better understand the cooking logic and improve personal skills.

---

**Detailed Flow**

**Flow diagram**


```mermaid
flowchart TD
    Start([User enters platform]) --> Home[Home Page]
    Home --> Browse[Browse / Search Recipes]
    Browse --> Select[Select Recipe]
    Select --> RecipeDetail[Recipe Detail Page]
    RecipeDetail --> Watch[Watch Video & Read Instructions]
    Watch --> Question{Has question about technique?}
    Question -->|No| End([End])
    Question -->|Yes| ContactClick[Click Contact the Cook]
    ContactClick --> AuthCheck{Already logged in?}
    AuthCheck -->|No| AuthChoice{Register or Login?}
    AuthChoice -->|Register| Register[Registration Form]
    AuthChoice -->|Login| Login[Login Form]
    Register --> RegisterValidate{Valid?}
    Login --> LoginValidate{Valid?}
    RegisterValidate -->|No| Register
    LoginValidate -->|No| Login
    RegisterValidate -->|Yes| MessageForm[Message Input Interface]
    LoginValidate -->|Yes| MessageForm
    AuthCheck -->|Yes| MessageForm
    MessageForm --> WriteMessage[Write Question]
    WriteMessage --> MessageValidate{Message empty?}
    MessageValidate -->|Yes| MessageError[Show error: message required]
    MessageError --> WriteMessage
    MessageValidate -->|No| Send[Send Message]
    Send --> SendSuccess{Message sent successfully?}
    SendSuccess -->|No| SendError[Show error: retry]
    SendError --> MessageForm
    SendSuccess -->|Yes| Confirmation[Show confirmation notification]
    Confirmation --> End

```

**Step-by-step summary**

1. **Entry:** User reaches the Home Page (via browser or mobile app).
2. **Browse/Search:** User browses or searches for publicly available recipes.
3. **Select Recipe:** User selects a recipe and is redirected to the Recipe Detail Page.
4. **Consume Content:** User watches the recipe video and reads ingredients and cooking steps.
5. **Question Trigger:** While reviewing the content, the user develops a question about a specific cooking technique.
6. **Initiate Contact:** User clicks the “Contact the Cook” button on the Recipe Detail Page.
7. **Authentication Check:**  
   - If the user is not logged in, the system redirects them to Register or Login.  
   - After successful authentication, the user is redirected back to the message interface.
8. **Compose Message:** User writes their question in the message input field.
9. **Validation:** System validates that the message field is not empty.
10. **Send Message:** Upon valid input, the system sends the message to the recipe owner and stores it with contextual metadata (sender, receiver, recipe ID, timestamp).
11. **Confirmation:** System displays a confirmation notification indicating successful message delivery.
12. **Completion:** User remains on the Recipe Detail Page or continues browsing the platform.


---

### Requirements

**Functional (FR-4.x)**

| ID | Requirement |
|----|-------------|
| FR-4.1 | The system shall allow users to browse and search publicly available recipes. |
| FR-4.2 | The system shall display recipe details including title, description, ingredients, preparation steps, and video (if available). |
| FR-4.3 | The system shall provide a “Contact the Cook” option on the recipe detail page. |
| FR-4.4 | The system shall require authentication before allowing a user to send a message to a cook. |
| FR-4.5 | The system shall support user registration and login functionality. |
| FR-4.6 | The system shall provide a message input interface for contacting the cook. |
| FR-4.7 | The system shall validate that the message field is not empty before submission. |
| FR-4.8 | The system shall store each message with sender ID, receiver ID, recipe ID, and timestamp. |
| FR-4.9 | The system shall notify the cook about a newly received message. |
| FR-4.10 | The system shall display a confirmation message after successful message submission. |
| FR-4.11 | The system shall handle message delivery failures and allow the user to retry submission. |

---

**Non-Functional (NFR-4.x)**

| ID | Requirement |
|----|-------------|
| NFR-4.1 | The messaging interface shall be simple and intuitive for student users. |
| NFR-4.2 | Message submission shall complete within an acceptable response time (e.g., ≤ 2 seconds under normal load). |
| NFR-4.3 | User messages shall be stored securely and protected from unauthorized access. |
| NFR-4.4 | The system shall maintain data consistency between recipe context and associated message threads. |
| NFR-4.5 | The system shall provide clear and actionable error messages for authentication and submission failures. |

---

### Traceability

| Scenario Step | Requirement IDs |
|---------------|-----------------|
| Enter platform & browse recipes | FR-4.1 |
| View recipe details | FR-4.2 |
| Click “Contact the Cook” | FR-4.3 |
| Authentication (Register / Login) | FR-4.4, FR-4.5 |
| Compose message | FR-4.6, FR-4.7 |
| Send message & store data | FR-4.8, FR-4.9, FR-4.10 |
| Handle submission failure | FR-4.11, NFR-4.5 |
| Overall messaging usability | NFR-4.1 |
| System performance during submission | NFR-4.2 |
| Message security & integrity | NFR-4.3, NFR-4.4 |


---


## Scenario 5 | Student Researcher (Search by Region, Filtering Logic)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about food traditions across regions.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by preferred region → platform lists the recipes and stories belonging to that region.

**Actor:**
Authenticated User

**Goal:**  
Discover recipes and stories from a specific region by using the search bar with a region filter, in order to explore food traditions and cultural context.

**Pre-conditions:**
- User is signed up for the platform.
- User is logged in.
- The platform has recipes and stories tagged with region metadata.

---

**Detailed Flow**

**Flow diagram**

```mermaid
flowchart TD
    Start([User enters platform]) --> Home[Home Page]
    Home --> AuthCheck{Already logged in?}
    AuthCheck -->|No| AuthChoice{Register or Login?}
    AuthChoice -->|Register| Register[Registration Form]
    AuthChoice -->|Login| Login[Login Form]
    Register --> RegisterValidate{Valid?}
    Login --> LoginValidate{Valid?}
    RegisterValidate -->|No| Register
    LoginValidate -->|No| Login
    RegisterValidate -->|Yes| Home2[Home Page - Authenticated]
    LoginValidate -->|Yes| Home2
    AuthCheck -->|Yes| Home2
    Home2 --> SearchBar[Navigate to Search Bar]
    SearchBar --> RegionFilter[Select Region Filter]
    RegionFilter --> RegionSelect[Select Region from List]
    RegionSelect --> Execute[Execute Search]
    Execute --> HasResults{Results found?}
    HasResults -->|No| NoResults[Display 'No results found' message]
    NoResults --> RegionFilter
    HasResults -->|Yes| ResultsList[Display Recipes & Stories for Region]
    ResultsList --> ClickResult{User clicks a result?}
    ClickResult -->|Recipe| RecipeDetail[Recipe Detail Page]
    ClickResult -->|Story| StoryDetail[Story Detail Page]
    ClickResult -->|No| End([End])
    RecipeDetail --> End
    StoryDetail --> End
```

**Step-by-step summary**

1. **Entry:** User reaches the Home Page (via browser or mobile app).
2. **Authentication:** If not logged in, user Registers or Logs in; on success, redirect to Home Page.
3. **Search Initiation:** User navigates to the search bar.
4. **Region Filter Selection:** User selects a region from the available region filter options.
5. **Execute Search:** User submits the search with the selected region filter applied.
6. **Results Display:** System returns and displays a list of recipes and stories belonging to the selected region.
7. **No Results Handling:** If no content matches the selected region, the system displays an appropriate message and allows the user to adjust the filter.
8. **Select Content:** User clicks on a recipe or story from the results to view its detail page.
9. **Completion:** User continues exploring results or navigates elsewhere on the platform.

---

### Requirements

**Functional (FR-5.x)**

| ID | Requirement |
|----|-------------|
| FR-5.1 | The system shall provide a search bar accessible from the home page. |
| FR-5.2 | The system shall provide a region filter option within or alongside the search bar. |
| FR-5.3 | The system shall allow users to select a region from a predefined list of regions. |
| FR-5.4 | The system shall return recipes and stories matching the selected region filter. |
| FR-5.5 | The system shall display search results as a list showing recipe/story title, thumbnail, and region tag. |
| FR-5.6 | The system shall allow users to click on a result to navigate to the corresponding recipe or story detail page. |
| FR-5.7 | The system shall display an appropriate message when no results match the selected region. |
| FR-5.8 | The system shall require authentication before allowing access to search and filter functionality. |
| FR-5.9 | The system shall support user registration and login functionality. |

---

**Non-Functional (NFR-5.x)**

| ID | Requirement |
|----|-------------|
| NFR-5.1 | Search results shall load within an acceptable response time (e.g., ≤ 2 seconds under normal load). |
| NFR-5.2 | The region filter interface shall be intuitive and easy to use for student and researcher users. |
| NFR-5.3 | The system shall maintain consistency between region tags on content and the filter options presented to users. |
| NFR-5.4 | The search results shall be displayed in a clear, scannable layout. |
| NFR-5.5 | The system shall provide clear and actionable error messages for authentication and search failures. |

---

### Traceability

| Scenario Step | Requirement IDs |
|---------------|-----------------|
| Enter platform | FR-5.1 |
| Register & log in | FR-5.8, FR-5.9, NFR-5.5 |
| Use search bar | FR-5.1, FR-5.2 |
| Select region filter | FR-5.3 |
| View search results | FR-5.4, FR-5.5, FR-5.7 |
| Click on a result | FR-5.6 |
| Overall search usability | NFR-5.2, NFR-5.4 |
| System performance | NFR-5.1 |
| Data consistency | NFR-5.3 |


---

## Scenario 6 | Student Researcher (Search by Ingredients, Filtering Logic)

**Background:**  
User is a food enthusiast, a researcher, or a rookie cook researching what they can do with their ingredients.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by ingredients → platform lists the recipes and stories containing that ingredient.

---

## Scenario 7 | Student Researcher (Search a Story, Navigate to Related Recipe)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about the background stories of different foods.

**Flow:**  
They enter the platform → register & log in → browse their story feed → click on a story → read the story and view a link to a related recipe → click the link → get navigated to that recipe’s post.

---

## Scenario 8 | Content Creator (Post a Recipe Video + Free Text Description)

**Background:**  
User is an elderly lady wanting to share her dessert recipe.

**Flow:**  
They enter the platform → click on “I want to share a recipe” button → register & log in → upload their video → edit the description freely → post their recipe.

**Goal:** Publish a recipe by uploading a video demonstration and adding a free-text description. The flow supports the platform’s focus on capturing family recipes and cooking techniques from elder home cooks.

---

**Detailed Flow**

**Flow diagram**

```mermaid
flowchart TD
    Start([User enters platform]) --> Landing[Landing Page]
    Landing --> CTA{"I want to share a recipe" clicked?}
    CTA -->|No| Landing
    CTA -->|Yes| AuthCheck{Already logged in?}
    AuthCheck -->|Yes| UploadFlow[Redirect to Upload Flow]
    AuthCheck -->|No| AuthChoice{Register or Login?}
    AuthChoice -->|Register| Register[Registration Form]
    AuthChoice -->|Login| Login[Login Form]
    Register --> RegisterValidate{Valid?}
    Login --> LoginValidate{Valid?}
    RegisterValidate -->|No| Register
    RegisterValidate -->|Yes| UploadFlow
    LoginValidate -->|No| Login
    LoginValidate -->|Yes| UploadFlow
    UploadFlow --> VideoUpload[Upload Video]
    VideoUpload --> VideoValidate{Format, size, duration OK?}
    VideoValidate -->|No| VideoError[Show error: unsupported format or too large]
    VideoError --> VideoUpload
    VideoValidate -->|Yes| DescriptionEdit[Edit free-text description]
    DescriptionEdit --> DescValidate{Description provided?}
    DescValidate -->|No| DescError[Prompt: add description]
    DescError --> DescriptionEdit
    DescValidate -->|Yes| Publish[Submit / Publish]
    Publish --> PublishAttempt{Upload succeeds?}
    PublishAttempt -->|No| PublishError[Show failure: retry or save draft]
    PublishError --> VideoUpload
    PublishAttempt -->|Yes| Success[Recipe published - Confirmation]
    Success --> PostSuccess{Post-success options}
    PostSuccess -->|View| ViewRecipe[View published recipe]
    PostSuccess -->|Edit| DescriptionEdit
    PostSuccess -->|Add story| AddStory[Add mealtime story]
    PostSuccess -->|Done| End([End])
    ViewRecipe --> End
    AddStory --> End
```

**Step-by-step summary**

1. **Entry:** User reaches the Landing Page (browser or app).
2. **Initiate share:** User clicks "I want to share a recipe" (available to guests and logged-in users).
3. **Authentication:** If not logged in, user Registers or Logs in; on success, redirect to upload flow.
4. **Video upload:** User uploads recipe video; system validates format, size, duration. Invalid → error and retry; valid → proceed.
5. **Description edit:** User edits free-text description; system may require minimum content before publish.
6. **Publish:** User submits; on success → confirmation; on failure → retry or save draft.
7. **Success:** User sees confirmation; recipe is published (or pending per platform rules).
8. **Post-success:** User can view recipe, edit (e.g. description), or add a mealtime story.

---

### Requirements

**Functional (FR-8.x)**

| ID | Requirement |
|----|-------------|
| FR-8.1 | The system shall provide an "I want to share a recipe" button or equivalent on the landing/home page, visible to guests and logged-in users. |
| FR-8.2 | The system shall support user registration (e.g., email, display name, password) and login. |
| FR-8.3 | The system shall redirect successfully authenticated users who entered via "I want to share a recipe" to the recipe upload flow. |
| FR-8.4 | The system shall accept video upload for recipes and enforce configurable constraints (formats, max file size, max duration). |
| FR-8.5 | The system shall validate uploaded video and inform the user when validation fails, allowing retry with a new file. |
| FR-8.6 | The system shall allow the user to edit a free-text recipe description before publishing. |
| FR-8.7 | The system shall enforce a minimum or required level of description content before allowing publish. |
| FR-8.8 | The system shall allow the user to submit/publish the recipe (video + description) and persist it. |
| FR-8.9 | The system shall confirm successful publication and display recipe status (e.g., published, pending review). |
| FR-8.10 | The system shall support post-success actions: view published recipe, edit recipe, and optionally add a mealtime story. |
| FR-8.11 | The system shall handle publish failures by informing the user and offering retry or save-as-draft when supported. |

**Non-Functional (NFR-8.x)**

| ID | Requirement |
|----|-------------|
| NFR-8.1 | The flow shall be accessible to elderly users: large touch targets, clear labels, minimal steps. |
| NFR-8.2 | Video upload shall show progress and handle failures with clear, actionable messages. |
| NFR-8.3 | Authentication pages shall be simple and avoid unnecessary fields for first-time elder users. |
| NFR-8.4 | Video format, size, and duration limits shall be documented and visible before or during upload. |
| NFR-8.5 | The system shall support saving draft state when publish fails or user leaves. |

---

### Traceability

| Scenario Step | Requirement IDs |
|---------------|-----------------|
| Enter platform | FR-8.1 |
| Click "I want to share a recipe" | FR-8.1 |
| Register & log in | FR-8.2, FR-8.3, NFR-8.3 |
| Upload video | FR-8.4, FR-8.5, NFR-8.2, NFR-8.4 |
| Edit description freely | FR-8.6, FR-8.7 |
| Post recipe | FR-8.8, FR-8.9, FR-8.11, NFR-8.5 |
| Post-success (view, edit, add story) | FR-8.10 |
| Overall elderly content creator | NFR-8.1 |


---


## Scenario 9 | Content Creator (Edit the Recipe After Sharing)

**Background:**
User is an elderly lady who shared her recipe but noticed she forgot an ingredient. She wants to edit the post, add the missing ingredient with the correct amount and unit, and update the description text if needed.

**Actor:** Authenticated User (Content Creator)

**Goal:** Edit a published recipe by adding a missing ingredient (selected from a predefined dropdown, with amount and unit) and optionally updating the free-text description, then save the changes so the live post reflects them.

**Pre-conditions:**

* User is signed up and logged in.
* User has at least one published recipe.
* The platform has a predefined Ingredient database and a separate predefined Unit database.

---

**Flow Diagram**

```mermaid
flowchart TD
    Start([User enters platform]) --> AuthCheck{Already logged in?}
    AuthCheck -->|No| Login[Login / Register]
    Login --> LoginValidate{Valid?}
    LoginValidate -->|No| Login
    LoginValidate -->|Yes| Home[Home Page - Authenticated]
    AuthCheck -->|Yes| Home

    Home --> MyRecipes[Navigate to My Recipes / Profile]
    MyRecipes --> RecipeCard[Locate own recipe card — Three-dot menu visible only on own cards]
    RecipeCard --> ThreeDot[Click three-dot menu]
    ThreeDot --> ClickEdit[Click Edit]
    ClickEdit --> EditPage[Recipe Edit Page loads pre-filled with existing data]

    EditPage --> AddIngredient[Click Add Ingredient]
    AddIngredient --> SelectIngredient[Select ingredient from predefined Ingredient DB dropdown]
    SelectIngredient --> IngFound{Ingredient found?}
    IngFound -->|No| ProposeIng[Propose new ingredient — Flagged for moderation]
    IngFound -->|Yes| EnterAmount[Enter numeric amount]
    ProposeIng --> EnterAmount
    EnterAmount --> AmountValid{Amount valid? Positive number?}
    AmountValid -->|No| EnterAmount
    AmountValid -->|Yes| SelectUnit[Select unit from predefined Unit DB dropdown]
    SelectUnit --> UnitFound{Unit found?}
    UnitFound -->|No| ProposeUnit[Propose new unit — Flagged for moderation]
    UnitFound -->|Yes| IngRowAdded[Ingredient row added to recipe]
    ProposeUnit --> IngRowAdded

    IngRowAdded --> EditDesc{Edit description?}
    EditDesc -->|Yes| UpdateDesc[Update free-text description field]
    UpdateDesc --> Validate[Validate required fields]
    EditDesc -->|No| Validate

    Validate --> ValidCheck{All fields valid?}
    ValidCheck -->|No| EditPage
    ValidCheck -->|Yes| Save[Click Save / Update]
    Save --> SaveResult{Save succeeds?}
    SaveResult -->|No| SaveError[Show error — Retry]
    SaveError --> Save
    SaveResult -->|Yes| Confirmation[Confirmation shown — Live post updated]
    Confirmation --> PostUpdate{Post-update action?}
    PostUpdate -->|View| ViewRecipe[View updated recipe]
    PostUpdate -->|Continue editing| EditPage
    PostUpdate -->|Done| End([End])
    ViewRecipe --> End
```

---

**Step-by-step Summary**

1. User enters the platform and logs in (or is already logged in).
2. User navigates to My Recipes / Profile page.
3. User locates their own recipe card. The three-dot (⋯) menu is visible only on cards the user authored.
4. User clicks the three-dot menu and selects **Edit**.
5. The Recipe Edit Page loads, pre-filled with the existing title, description, and ingredient list.
6. User clicks **Add Ingredient**.
7. System shows the predefined Ingredient dropdown. User searches and selects an ingredient.
   - If the ingredient is not found: user proposes a new name → flagged for moderator review before it becomes active.
8. User enters a numeric amount in the amount field. System validates it is a positive number.
9. System shows the predefined Unit dropdown (flat list, not scoped per ingredient). User selects a unit.
   - If the unit is not found: user proposes a new name → flagged for moderator review.
10. The ingredient row (name + amount + unit) is appended to the recipe's ingredient list.
11. Optionally, user edits the free-text **description** field directly.
12. System validates all required fields (title, at least one ingredient, description).
13. User clicks **Save / Update**.
14. On success: confirmation notification shown; live recipe post updated immediately.
15. On failure: error shown with retry option.
16. Post-update: user can view the updated recipe, continue editing, or finish.

---

**Functional Requirements**

| ID | Requirement |
| --- | --- |
| 3.0.2 | System shall allow users to register and log in to the platform. |
| 3.1.1 | System shall require authentication before allowing access to post and message functionality. |
| 3.1.3 | System shall allow authenticated users to create posts. |
| 3.2.2 | The system shall render the three-dot options menu **only** on recipe cards that belong to the currently logged-in user; the menu shall not appear on recipes authored by other users. |
| 3.2.3 | The three-dot options menu on the author's own recipe cards shall include an "Edit" action; this action shall not be exposed on any recipe card the user did not author. |
| 3.2.4 | The system shall open a Recipe Edit Page pre-populated with all existing recipe data (title, description, and ingredients with amounts and units) when the Edit action is triggered. |
| 3.2.5 | The system shall persist all changes made on the Recipe Edit Page and immediately update the public-facing recipe detail page upon successful save. |
| 3.2.6 | The system shall display a confirmation notification to the user after a successful recipe update. |
| 3.2.7 | The system shall allow the author to add new ingredients to a recipe by selecting from the predefined Ingredient database via a dropdown. |
| 3.2.8 | The system shall validate that the entered ingredient amount is a positive number before the ingredient row is accepted. |
| 3.2.9 | The system shall allow the author to select a unit for each ingredient from the predefined Unit database via a dropdown. |
| 3.2.10 | The system shall allow the author to update the recipe's free-text description field directly on the Recipe Edit Page. |
| 3.2.11 | The system shall validate all required recipe fields (title, at least one ingredient, description) before allowing the update to be saved. |
| 3.6.3 | Recipes shall support a free-text description field; system shall support parsing and normalization of free-text into structured data where applicable. |
| 3.6.6 | System shall validate required recipe fields (e.g., title, video or description, ingredients) before allowing publishing. |
| 3.6.8 | Recipe detail page shall display video, description, and ingredients (and linked story if present from 3.5). |
| 3.7.1 | The system shall maintain a predefined ingredient database used to populate ingredient selection dropdowns across all recipe creation and editing flows. |
| 3.7.2 | The system shall maintain a predefined Unit database as a **flat, independent list** (not scoped per ingredient), used to populate unit selection dropdowns during ingredient entry. |
| 3.7.3 | During recipe creation and editing, the system shall provide an ingredient selection dropdown populated from the predefined ingredient database. |
| 3.7.4 | If a user cannot find a desired ingredient in the dropdown, the system shall allow the user to submit it as a new ingredient to the database directly from the selection screen. |
| 3.7.5 | If a user cannot find a desired unit in the dropdown, the system shall allow the user to submit it as a new unit to the database directly from the selection screen. |

**Non-Functional Requirements**

| ID | Requirement |
| --- | --- |
| 4.1.1 | System shall support readable font sizes and sufficient color contrast. |
| 4.1.3 | The recipe edit flow shall use large touch targets, clearly labelled dropdowns, plain-language prompts, and minimal required steps to remain accessible to elderly users. |
| 4.2.2 | Ingredient and unit dropdown lists shall populate within an acceptable response time (e.g., ≤ 1 second under normal load). |
| 4.2.3 | Save/update operations for an edited recipe shall complete within an acceptable response time (e.g., ≤ 2 seconds under normal load). |
| 4.3.1 | System shall ensure that each recipe and story has a unique identifier. |
| 4.4.1 | Edit actions shall be enforced server-side; the UI restriction of hiding the three-dot menu and Edit action for non-authors is a convenience measure, not the sole security control. |
| 4.4.2 | New ingredients and units submitted by users during editing shall be flagged for moderator review before becoming active in the predefined database. |
| 4.4.3 | The system shall preserve a draft of in-progress edits if a save attempt fails or the user navigates away mid-edit, and shall offer to restore it on return. |

**Traceability**

| Scenario Step | Requirement IDs |
| --- | --- |
| Login / authenticate | 3.0.2, 3.1.1, 3.1.3 |
| Navigate to own recipes; three-dot menu visible | 3.2.2, 3.2.3 |
| Open Edit Page pre-filled | 3.2.4 |
| Select ingredient from dropdown |3.7.1, 3.7.3, 3.2.7 |
| Propose new ingredient if missing | 3.7.4, 4.4.2 |
| Enter and validate amount | 3.2.8 |
| Select unit from dropdown | 3.7.2, 3.2.9 |
| Propose new unit if missing | 3.7.5, 4.4.2 |
| Edit description text | 3.2.10, 3.6.3 |
| Final field validation | 3.2.11, 3.6.6 |
| Save and update live post | 3.2.5, 3.2.6, 4.2.3, 4.4.1 |
| View updated recipe | 3.6.8 |
| Accessibility throughout | 4.1.1, 4.1.3 |
| Dropdown performance | 4.2.2 |
| Unique recipe identity | 4.3.1 |
| Save failure / retry | 4.4.3 |

---


## Scenario 10 | Create a Story and Link an Existing Recipe

**Background:**  
User is a food enthusiast who researches background stories of different foods and wants to share a story while linking an already uploaded related recipe.

**Actor:** 
Authenticated User

**Goal:** 
Create a Story Post and Link an Existing Recipe

**Pre-conditions:**
- User is signed up for the platform.
- User is logged in.

**Scenario Flow:**

1. User is on the **Home Page**.
2. User clicks the **“Share a Story”** button.
3. Application shows the **draft state** of the Story Creation screen.
4. User fills in the **Title** and **Body** text fields.
5. User clicks the **“Link a Recipe”** button.
6. Application shows a **recipe preview area** listing:
   - Recipe titles
   - Recipe images
7. User selects the desired recipe and links it to the story.
8. User clicks the **“Publish Story”** button.

**Related Requirements:**

1. Authentication & Access Control
- **1.1** System shall allow authenticated users to create story posts.  
- **1.2** Unauthenticated users shall be redirected to the login/register page before accessing story creation.

2. Story Content Requirements
- **2.1** Stories shall include title and body texts. 
- **2.2** Stories may include linked recipes.

3. Recipe Linking Requirements

- **3.1** System shall allow users to search existing recipes when creating a story.
- **3.2** System shall allow users to select a recipe.
- **3.3** System shall store the selected recipe ID.

4. Publishing Requirements

- **4.1** System shall validate that required fields are filled before allowing publishing of a story.
- **4.2** On successful publishing attempt, the story shall become publicly visible.

5. Navigation & Display Requirements

- **5.1** Story detail page shall display the linked recipe preview.
- **5.2** Clicking the linked recipe shall navigate to the recipe detail page.

