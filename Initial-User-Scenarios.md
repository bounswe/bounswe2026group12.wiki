# Initial User Scenarios

---

## Scenario 1 | Guest (Surf and Restricted Usage)

**Background:**  
User is a food enthusiast browsing the web for regional food history.

**Flow:**  
They land on the platform → watch a public video → prompted to sign up to comment.

---

## Scenario 2 | Student Learner (Substitution Logic)

**Background:**  
User is a college student who misses home-cooked meals and wants to make lentil soup but they are missing standard ingredients.

**Flow:**  
They enter the platform → register & log in → search for the soup → see the ingredients and their substitutions.

---

## Scenario 3 | Student Learner (Commenting Logic)

**Background:**  
User is a college student who loves trying new recipes and is social enough to leave comments.

**Flow:**  
They enter the platform → register & log in → watch a recipe → try it themselves → leave a comment on the recipe post.

---

## Scenario 4 | Student Learner (Connecting with the Cook Logic)

**Background:**  
User is a college student who likes to learn about cooking techniques.

**Flow:**  
They enter the platform → register & log in → watch a recipe → have questions about the cooking techniques → contact the cook.

---

## Scenario 5 | Student Researcher (Search by Region, Filtering Logic)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about food traditions across regions.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by preferred region → platform lists the recipes and stories belonging to that region.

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
User is an elderly lady who shared her recipe but noticed a mistake in the automated structuring logic and wants to edit the post.

**Flow:**  
They click on the three dots on their shared post → click edit → change the structure as they like → update their post.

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

