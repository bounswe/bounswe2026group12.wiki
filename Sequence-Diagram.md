# Sequence Diagrams

After discussions on how to do sequence diagrams we obtained sequence diagrams for each of our scenarios.

They are listed below:


## Scenario 1: Guest — Surf and Restricted Usage

### Overview

This sequence diagram models the flow of a guest (unauthenticated) user who browses public heritage content such as videos, recipes, and cultural stories, and is guided to sign up when attempting a restricted action like commenting.

Actors:

- Database — Persistent data store
- App — The web application (frontend + backend)
- User — Guest food enthusiast browsing the platform

---

### Diagram

```mermaid
sequenceDiagram
    actor User as User
    participant App as App
    participant Database as Database

    Note over User,Database: Pre-condition: User is NOT logged in (Guest)

    User->>App: Open Home Page
    App->>Database: Fetch public content (videos, recipes, stories)
    Database-->>App: Return public content list
    App-->>User: Display Home Page with featured content

    User->>App: Click on Video Card "Aegean Herb Stew"
    App->>Database: Fetch video details, metadata, and comments
    Database-->>App: Return video data, region/culture tags, and comments
    App-->>User: Display Content Detail Page (video player, recipe summary, tags, read-only comments)

    Note over User,App: User watches the video and scrolls to Comments area

    User->>App: Click "Write a comment"
    App->>App: Check authentication status

    alt User is Guest (not authenticated)
        App-->>User: Show Authentication Gate modal ("Sign up or Log in to comment")

        alt Sign Up
            User->>App: Click "Sign Up" and submit registration form
            App->>Database: Create new user account
            Database-->>App: Account created, session token returned
        else Log In
            User->>App: Click "Log In" and submit credentials
            App->>Database: Validate credentials
            Database-->>App: Authentication success, session token returned
        end

        App-->>User: Redirect back to Content Detail Page (context preserved)

        User->>App: Type and submit comment
        App->>Database: Store comment
        Database-->>App: Comment saved
        App-->>User: Display newly posted comment

    else User is already authenticated
        User->>App: Type and submit comment
        App->>Database: Store comment
        Database-->>App: Comment saved
        App-->>User: Display newly posted comment
    end
```

---

### Related Requirements

| # | Requirement | Description |
|---|------------|-------------|
| 1.1 | Guest Access | System shall allow guests to access the platform without authentication |
| 1.2 | Public Content Browsing | System shall allow guests to browse and view public videos, recipes, and stories |
| 1.3 | Heritage Metadata | System shall display heritage metadata (region, cultural tags, story links) on public content pages |
| 2.1 | Restricted Actions | System shall prevent guests from performing restricted actions (commenting, saving, messaging) |
| 2.2 | Authentication Gate | When a guest attempts a restricted action, the system shall display an authentication prompt |
| 2.3 | Context Preservation | After successful authentication, the system shall redirect the user back to the original content page |
| 3.1 | Read-Only Comments | System shall display comments on public content to guests in read-only mode |
| 3.2 | Authenticated Commenting | System shall enable comment creation only for authenticated users |



## Scenario 2: Guest — Surf and Restricted Usage

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-Condition: User is logged in and on the Home Page

    %% Recipe Search Flow
    User->>App: 1. Search for "Traditional Lentil Soup"
    App->>Database: Query recipes matching keyword
    Database-->>App: Return matching recipes

    alt Results Found
        App-->>User: 2. Display search results
        User->>App: 3. Select a recipe from the list
        App->>Database: Fetch recipe details and ingredients
        Database-->>App: Return recipe data (in traditional units)
        App-->>User: 4. Display Recipe Detail Page
    else No Results Found
        App-->>User: 2. Display "No results found" message
        Note over User,App: User may try a different search query
    end

    %% Unit Conversion Flow
    User->>App: 5. Click "Convert Units" toggle
    App->>App: Calculate metric equivalents (grams/ml)
    App-->>User: 6. Update UI with metric units

    %% Ingredient Substitution Flow
    Note over User,App: User reviews the ingredient list

    alt Missing Ingredients Detected
        User->>App: 7. Click "Find Substitutions" (e.g., for Clarified Butter)
        App->>Database: Fetch substitute mappings for ingredient
        Database-->>App: Return substitutes

        alt Substitutes Available
            App-->>User: 8. Display substitute options (e.g., Butter + Oil)
            User->>App: 9. Select preferred substitute
            
            %% Shopping List Flow
            User->>App: 10. Click "Add substitute to Shopping List"
            App->>Database: Save selected item to User's Shopping List
            Database-->>App: Confirm successful save
            App-->>User: 11. Display "Added to Shopping List" message
            
        else No Substitutes Found
            App-->>User: 8. Display "No substitutes available"
        end

    else All Ingredients Available
        Note over User,App: User proceeds directly to cooking instructions
    end

```

## Scenario 3

# Family Recipe Story Creation - Sequence Diagram

## Use Case: Preserve a Family Recipe with a Voice Story

```mermaid
sequenceDiagram
    actor YoungMan as Young Man
    participant App
    participant Database

    Note over YoungMan,Database: Pre-Condition: Young man is registered and logged in

    YoungMan->>App: Navigate to Home Page
    App->>App: Check authentication status

    YoungMan->>App: Click Share Story
    App-->>YoungMan: Display Story Creation Screen (draft)

    YoungMan->>App: Record mother's voice story
    App->>Database: Save audio recording
    Database-->>App: Audio saved

    YoungMan->>App: Add title and description

    YoungMan->>App: Click Add Recipe
    App-->>YoungMan: Display Recipe Creation Screen

    YoungMan->>App: Enter ingredients and preparation steps
    App->>Database: Store recipe
    Database-->>App: Recipe saved

    YoungMan->>App: Link recipe to story

    YoungMan->>App: Click Publish Story
    App->>App: Validate required fields

    alt Validation successful
        App->>Database: Store story with linked recipe
        Database-->>App: Story saved
        App-->>YoungMan: Redirect to Story Detail Page
        Note over YoungMan,Database: Story becomes publicly visible
    else Validation failed
        App-->>YoungMan: Display validation error
    end

    YoungMan->>App: Click linked recipe preview
    App->>Database: Fetch recipe details
    Database-->>App: Return recipe data
    App-->>YoungMan: Display Recipe Detail Page
```

## Alternative Flow: Unauthenticated Access

```mermaid
sequenceDiagram
    actor YoungMan
    participant App

    YoungMan->>App: Navigate to Home Page
    App->>App: Check authentication status

    YoungMan->>App: Click Share Story
    App->>App: Verify authentication
    App-->>YoungMan: Redirect to Login or Register Page
```

## Notes

### Actors and Components
- **Young Man**: Authenticated user preserving his mother's family recipe and story.
- **App**: The application interface and internal system logic.
- **Database**: Stores stories, audio recordings, recipes, and their relationships.

### Key Requirements Covered
- Authentication check before story creation
- Story creation with voice recording
- Recipe creation and linking
- Validation before publishing
- Story becomes publicly visible after publishing
- Story page displays linked recipe preview and allows navigation to recipe detail page


## Scenario 4


```mermaid
sequenceDiagram
    actor User as User
    actor Cook
    participant RDP as Recipe Detail Page
    participant Auth as Auth Service
    participant QnASvc as Q&A Service
    participant NotifSvc as Notification Service

    User->>RDP: Click "Contact the Cook" / Q&A Section

    RDP->>Auth: Check session
    alt Not logged in
        Auth-->>User: Redirect to Register/Login
        alt Register
            User->>Auth: Submit registration form
            Auth->>Auth: Validate fields
            alt Invalid
                Auth-->>User: Show validation errors
            end
        else Login
            User->>Auth: Submit login form
            Auth->>Auth: Validate credentials
            alt Invalid
                Auth-->>User: Show error: incorrect credentials
            end
        end
        Auth-->>User: Authentication successful
        Auth-->>RDP: Redirect back (with session)
    end

    RDP->>QnASvc: Check if Q&A enabled for recipe
    alt Q&A disabled by Cook
        QnASvc-->>RDP: Q&A section unavailable
        RDP-->>User: Show notice: "Cook has disabled questions on this recipe"
    end

    RDP-->>User: Show Q&A section & message input
    User->>RDP: Type & submit question
    RDP->>RDP: Validate message not empty
    alt Message is empty
        RDP-->>User: Show error: message required
    end

    RDP->>QnASvc: Post question (senderId, recipeId, content, timestamp)
    alt Submission failure
        QnASvc-->>User: Show error: retry
        User->>RDP: Retry submission
    end
    QnASvc-->>RDP: Question posted successfully
    RDP-->>User: Show question in Q&A section

    QnASvc->>NotifSvc: Trigger cook notification (new question on recipe)
    NotifSvc-->>Cook: Push notification: "New question on your recipe"

    rect rgb(240, 240, 255)
        Note over User,NotifSvc: Later: Cook Replies
        Cook->>RDP: Open recipe Q&A section
        Cook->>RDP: Write & submit reply to question
        RDP->>QnASvc: Post reply (cookId, questionId, content, timestamp)
        QnASvc-->>RDP: Reply posted successfully
        RDP-->>Cook: Show reply in Q&A thread
        QnASvc->>NotifSvc: Trigger student notification (reply received)
        NotifSvc-->>User: Push notification: "Chef replied to your question"
    end

    rect rgb(240, 255, 240)
        Note over User,NotifSvc: User Reads Reply
        User->>RDP: Click notification → open Q&A thread
        RDP-->>User: Display cook's reply
        User->>QnASvc: Click "Helpful" on reply
        QnASvc->>QnASvc: Increment helpful count
        QnASvc-->>RDP: Update helpful count
        RDP-->>User: Show updated "Helpful" state on reply
    end
```



## Scenario 5

# Search by Region - Sequence Diagram

## Use Case: Search Recipes and Stories by Region Filter

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-Condition: User is already registered

    %% Authentication Flow
    User->>App: 1. Navigate to Home Page
    App->>App: Check authentication status

    alt Not Logged In
        App-->>User: 2. Redirect to Login/Register Page
        User->>App: 3. Enter credentials and submit
        App->>Database: Validate user credentials
        Database-->>App: Return authentication result

        alt Valid Credentials
            App-->>User: 4. Redirect to Home Page (Authenticated)
        else Invalid Credentials
            App-->>User: Display error message
        end
    end

    %% Search Flow
    User->>App: 5. Navigate to Search Bar
    App-->>User: 6. Display Search Page<br/>(with Region Filter options)

    App->>Database: Fetch available regions
    Database-->>App: Return region list
    App-->>User: 7. Display region filter dropdown

    User->>App: 8. Select a region from the list
    User->>App: 9. Click "Search" button

    App->>Database: Query recipes and stories<br/>matching selected region
    Database-->>App: Return matching results

    alt Results Found
        App-->>User: 10. Display results list<br/>(title, thumbnail, region tag)

        User->>App: 11. Click on a result

        alt Recipe Selected
            App->>Database: Fetch recipe details
            Database-->>App: Return recipe data
            App-->>User: 12. Display Recipe Detail Page
        else Story Selected
            App->>Database: Fetch story details
            Database-->>App: Return story data
            App-->>User: 12. Display Story Detail Page
        end

    else No Results Found
        App-->>User: 10. Display "No results found" message
        Note over User,App: User can adjust region filter and retry
    end
```

## Alternative Flow: Unauthenticated User Tries to Search

```mermaid
sequenceDiagram
    actor User
    participant App

    User->>App: Navigate to Home Page
    App->>App: Check authentication status

    User->>App: Try to use Search Bar
    App->>App: Verify authentication
    App-->>User: Redirect to Login/Register Page
```

## Notes

### Actors and Components:
- **User**: Food enthusiast or researcher exploring food traditions
- **App**: Application (includes all pages, services, and UI components)
- **Database**: Data persistence layer

### Key Requirements Covered:
- **FR-5.1**: Search bar accessible from home page
- **FR-5.2**: Region filter option within search bar
- **FR-5.3**: Select region from predefined list
- **FR-5.4**: Return recipes and stories matching selected region
- **FR-5.5**: Display results with title, thumbnail, and region tag
- **FR-5.6**: Click result to navigate to detail page
- **FR-5.7**: Display message when no results match
- **FR-5.8**: Authentication required before search access
- **FR-5.9**: Registration and login functionality


## Scenario 6

Sequence diagram for Scenario 6 from [initial scenarios](https://github.com/bounswe/bounswe2026group12/wiki/Initial-User-Scenarios)

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-Condition: User enters the platform

    %% Registration and Login Flow
    User->>App: 1. Navigate to Platform
    App->>App: Check authentication status

    alt User Not Registered
        App-->>User: 2. Show Register Page
        User->>App: 3. Enter registration details
        App->>Database: Store new user information
        Database-->>App: Confirm user creation
        App-->>User: 4. Redirect to Login Page
    end

    alt User Not Logged In
        User->>App: 5. Enter login credentials
        App->>Database: Validate credentials
        Database-->>App: Authentication result

        alt Valid Credentials
            App-->>User: 6. Redirect to Home Page
        else Invalid Credentials
            App-->>User: Display login error
        end
    end

    %% Ingredient Search Flow
    User->>App: 7. Navigate to Search Bar
    App-->>User: 8. Display ingredient search interface

    User->>App: 9. Enter ingredient keyword
    User->>App: 10. Apply ingredient filter

    App->>Database: Query recipes and stories<br/>matching selected ingredient
    Database-->>App: Return matching content

    alt Results Found
        App-->>User: 11. Display recipes and stories<br/>(title, image, ingredient tags)

        User->>App: 12. Click on a result

        alt Recipe Selected
            App->>Database: Fetch recipe details
            Database-->>App: Return recipe data
            App-->>User: 13. Display Recipe Detail Page
        else Story Selected
            App->>Database: Fetch story details
            Database-->>App: Return story data
            App-->>User: 13. Display Story Detail Page
        end

    else No Results Found
        App-->>User: 11. Display "No results found" message
        Note over User,App: User may change ingredient filter and search again
    end
```

## Scenario 7 (Left the group)



## Scenario 8: Content Creator — Post a Recipe Video + Free Text Description

### Overview

This sequence diagram models the flow of an authenticated or guest user (typically an elder cook) who wants to share a recipe by uploading a video demonstration and adding a free-text description.

**Actors:**
- **User** — The content creator (e.g., elderly cook)
- **App** — The web application (frontend + backend)
- **VideoStorage** — External/internal service handling video validation and storage
- **Database** — Persistent data store

---

### Gaps Identified

The following items are required by this scenario but are not yet fully reflected in the existing class diagram or requirements:

| # | Gap | Related Requirement | Suggested Fix |
|---|---|---|---|
| 1 | `Video` class is missing `format` and `fileSize` fields | FR-8.4, FR-8.5 | Add `+String format` and `+int fileSize` to `Video` |
| 2 | `Recipe` class has only `isPublished: boolean`; no draft state | FR-8.11, NFR-8.5 | Replace or extend with `+String status` (DRAFT \| PUBLISHED \| PENDING) |
| 3 | `User` class has no `register()` method | FR-8.2, 3.0.2 | Add `+register(name, email, password)` to `User` |
| 4 | `VideoStorage` is not modeled in the class diagram | FR-8.4 | Add as an infrastructure-level note in the class diagram |

---

### Diagram

```mermaid
sequenceDiagram
    actor User
    participant App
    participant VideoStorage
    participant Database

    User->>App: Navigate to landing page
    App-->>User: Landing page + "Share a Recipe" button

    User->>App: Click "Share a Recipe"
    App->>Database: checkSession()

    alt Not authenticated
        Database-->>App: No active session
        App-->>User: Redirect to Register / Login page

        alt Register
            User->>App: Submit registration form (name, email, password)
            App->>Database: createUser(name, email, passwordHash)
            Database-->>App: User created (userId)
        else Login
            User->>App: Submit login form (email, password)
            App->>Database: validateCredentials(email, password)
            Database-->>App: Session token (userId)
        end

        App-->>User: Redirect to Recipe Upload Flow
    else Already authenticated
        Database-->>App: Session valid (userId)
        App-->>User: Redirect to Recipe Upload Flow
    end

    App-->>User: Display upload form (video + description)

    User->>App: Upload video file
    App->>VideoStorage: validate(format, size, duration)

    alt Validation fails
        VideoStorage-->>App: Error (unsupported format / exceeds limit)
        App-->>User: Show error message, prompt retry
        User->>App: Re-upload video file
        App->>VideoStorage: validate(format, size, duration)
    end

    VideoStorage-->>App: Stored successfully (videoUrl, duration)
    App-->>User: Video uploaded — show description editor

    User->>App: Enter free-text description
    App->>App: validate(description not empty)

    alt Description missing
        App-->>User: Prompt: description is required
        User->>App: Enter description
    end

    User->>App: Click "Publish"
    App->>Database: createRecipe(userId, description, status=DRAFT)
    Database-->>App: Recipe created (recipeId)
    App->>Database: createVideo(recipeId, videoUrl, duration)
    Database-->>App: Video record created (videoId)
    App->>Database: setRecipeStatus(recipeId, status=PUBLISHED)

    alt Publish success
        Database-->>App: OK
        App-->>User: Confirmation — Recipe is live

        alt View Recipe
            User->>App: Click "View Recipe"
            App->>Database: getRecipe(recipeId)
            Database-->>App: Recipe + Video data
            App-->>User: Recipe detail page
        else Edit
            User->>App: Click "Edit"
            App-->>User: Open description editor
        else Add Story
            User->>App: Click "Add Story"
            App-->>User: Story creation form
        end

    else Publish fails
        Database-->>App: Error
        App-->>User: Show failure — offer Retry or Save Draft

        alt Retry
            User->>App: Click "Retry"
            App->>Database: setRecipeStatus(recipeId, status=PUBLISHED)
            Database-->>App: OK
            App-->>User: Confirmation — Recipe is live
        else Save Draft
            App->>Database: setRecipeStatus(recipeId, status=DRAFT)
            Database-->>App: Draft saved
            App-->>User: Draft saved confirmation
        end
    end
```

---

### Design Notes

- **`VideoStorage`** is modeled as a separate participant because video validation and storage is delegated to a dedicated service before any database write occurs (FR-8.4, FR-8.5).
- **Two-phase write** (`status=DRAFT` → `status=PUBLISHED`) replaces a simple boolean flag to support the draft state required by FR-8.11 and NFR-8.5. This gap should be reflected in the class diagram.
- **Authentication alt block** covers both registration and login paths (FR-8.2, FR-8.3); on success, the user is immediately redirected to the upload flow without re-entering the share intent.
- **Post-success alt block** fully covers FR-8.10: view recipe, edit, and add a mealtime story are all modeled as distinct outcomes.
- **Add Story branch** shows only the transition to the story creation form; the full story creation flow is modeled separately under Scenario 4.



## Scenario 9


<img width="100%" height="auto" alt="sequence_diagram_scenario_9" src="https://github.com/user-attachments/assets/de4e253a-a4bf-4fff-8a0f-0f34b211a70e" />

## Notes

### Actors and Components:

* **Content Creator**: Authenticated user who previously published a recipe and wants to edit it
* **Frontend (UI)**: Application interface including the recipe feed, three-dot context menu, and edit form
* **AuthService**: Handles session verification and ownership authorization before allowing edit access
* **RecipeController**: Orchestrates the edit lifecycle — loading, field updates, draft saving, and republishing
* **Recipe**: Core domain entity holding publication state (`isPublished`, `isDraft`, `updatedAt`)
* **RecipeStructure**: Holds the auto-parsed structured fields (`parsedIngredients`, `parsedSteps`, `parsedTitle`) and tracks who last edited them
* **NotificationService**: Dispatches a `RECIPE_UPDATED` notification upon successful republishing

### Key Requirements Covered:

* ✅ **3.1.1**: Authentication and ownership are enforced before any edit operation is permitted
* ✅ **3.2.1**: Recipe creator has full control over the structure and content of their own recipe
* ✅ **3.6.3**: Structured fields parsed from free-text (`parsedIngredients`, `parsedSteps`, `parsedTitle`) are pre-filled in the edit form and can be corrected individually
* ✅ **3.6.6**: Required fields are validated before `republish()` proceeds; missing fields produce a `422` error with inline highlighting
* ✅ **3.6.7**: On successful republishing, `isPublished = true` and `updatedAt` is set, making the updated recipe publicly visible
* ✅ **FR-8.10**: Post-publish editing is supported as a post-success action (edit after sharing)
* ✅ **4.3.1 & 4.3.2**: Recipe identity and referential integrity are preserved throughout the edit; only structured fields change, the recipe `id` and linked stories remain intact


## Scenario 10

# Story Creation and Recipe Linking - Sequence Diagram

## Use Case: Create a Story Post and Link an Existing Recipe

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-Condition: User is already registered

    %% Main Flow
    User->>App: 1. Navigate to Home Page
    App->>App: Check authentication status
    
    User->>App: 2. Click "Share" button
    App-->>User: 3. Display Share Page<br/>("Story" and "Recipe" options)
    
    User->>App: 4. Click "Story" button
    App-->>User: 5. Display Story Creation Screen<br/>(draft state)
    
    User->>App: 6. Fill Title and Body text fields
    
    User->>App: 7. Click "Link a Recipe" button
    App->>Database: Query existing recipes
    Database-->>App: Return recipe data<br/>(titles, images, IDs)
    App-->>User: 8. Display recipe preview area
    
    User->>App: 9. Select desired recipe
    
    User->>App: 10. Click "Publish Story" button
    App->>App: Validate required fields<br/>(Title, Body)
    
    alt Validation Successful
        App->>Database: Store story with recipe link
        Database-->>App: Story saved successfully
        App-->>User: Redirect to Story Detail Page<br/>(with linked recipe preview)
        Note over User,Database: Story is now publicly visible
    else Validation Failed
        App-->>User: Display validation error
    end
    
    User->>App: Click linked recipe preview
    App->>Database: Fetch recipe details
    Database-->>App: Return recipe data
    App-->>User: Display Recipe Detail Page
```

## Alternative Flow: Unauthenticated User Access

```mermaid
sequenceDiagram
    actor User
    participant App

    User->>App: Navigate to Home Page
    App->>App: Check authentication status
    
    User->>App: Click "Share" button
    App->>App: Verify authentication
    App-->>User: Redirect to Login/Register Page
```

## Notes

### Actors and Components:
- **User**: Food enthusiast using the system
- **App**: Application (includes all pages, services, and UI components)
- **Database**: Data persistence layer

### Key Requirements Covered:
- ✅ **1.1 & 1.2**: Authentication checks before story creation
- ✅ **2.1**: Title and body text fields
- ✅ **2.2**: Optional recipe linking
- ✅ **3.1-3.3**: Recipe search, selection, and ID storage
- ✅ **4.1-4.2**: Validation and public visibility on publish
- ✅ **5.1-5.2**: Recipe preview display and navigation

