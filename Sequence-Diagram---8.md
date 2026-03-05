# Sequence Diagram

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
