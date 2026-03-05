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