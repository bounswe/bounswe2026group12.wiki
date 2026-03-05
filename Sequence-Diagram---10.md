# Story Creation and Recipe Linking - Sequence Diagram

## Use Case: Create a Story Post and Link an Existing Recipe

```mermaid
sequenceDiagram
    actor User
    participant HomePage
    participant AuthService
    participant SharePage
    participant StoryCreationScreen
    participant RecipeSearchService
    participant RecipeService
    participant StoryService
    participant Database

    Note over User,Database: Pre-Condition: User is already registered

    %% Main Flow: Starting from Home Page
    User->>HomePage: 1. Navigate to Home Page
    HomePage->>AuthService: Check authentication status
    AuthService-->>HomePage: User authenticated
    
    %% Step 2: Click Share Button
    User->>HomePage: 2. Click "Share" button
    HomePage->>SharePage: Navigate to Share Page
    
    %% Step 3-4: Select Story Option
    SharePage-->>User: 3. Display "Story" and "Recipe" options
    User->>SharePage: 4. Click "Story" button
    
    %% Step 5: Show Story Creation Screen
    SharePage->>StoryCreationScreen: Open Story Creation Screen
    StoryCreationScreen-->>User: 5. Display draft state (empty form)
    
    %% Step 6: Fill Story Content
    User->>StoryCreationScreen: 6. Fill Title and Body text fields
    StoryCreationScreen->>StoryCreationScreen: Store draft content locally
    
    %% Step 7-9: Link Recipe
    User->>StoryCreationScreen: 7. Click "Link a Recipe" button
    StoryCreationScreen->>RecipeSearchService: Request recipe list
    RecipeSearchService->>Database: Query existing recipes
    Database-->>RecipeSearchService: Return recipe data (titles, images, IDs)
    RecipeSearchService-->>StoryCreationScreen: Return recipe preview list
    StoryCreationScreen-->>User: 8. Display recipe preview area<br/>(Recipe titles and images)
    
    User->>StoryCreationScreen: 9. Select desired recipe
    StoryCreationScreen->>StoryCreationScreen: Store selected recipe ID
    
    %% Step 10: Publish Story
    User->>StoryCreationScreen: 10. Click "Publish Story" button
    
    %% Validation and Publishing
    StoryCreationScreen->>StoryCreationScreen: Validate required fields<br/>(Title, Body)
    
    alt Validation Successful
        StoryCreationScreen->>StoryService: Publish story<br/>(title, body, recipeId)
        StoryService->>Database: Store story with recipe link
        Database-->>StoryService: Story saved successfully
        StoryService-->>StoryCreationScreen: Publication successful
        StoryCreationScreen-->>User: Redirect to Story Detail Page
        Note over User,Database: Story is now publicly visible
    else Validation Failed
        StoryCreationScreen-->>User: Display validation error<br/>(Required fields missing)
    end
    
    %% Display Story Detail (Post-Publishing)
    StoryCreationScreen->>StoryService: Request story details
    StoryService->>Database: Fetch story with recipe link
    Database-->>StoryService: Return story data
    StoryService->>RecipeService: Fetch linked recipe details
    RecipeService->>Database: Query recipe by ID
    Database-->>RecipeService: Return recipe data
    RecipeService-->>StoryService: Return recipe details
    StoryService-->>StoryCreationScreen: Return complete story data
    StoryCreationScreen-->>User: Display Story Detail Page<br/>with linked recipe preview
    
    %% Navigate to Recipe Detail
    User->>StoryCreationScreen: Click linked recipe preview
    StoryCreationScreen->>RecipeService: Navigate to recipe detail
    RecipeService->>Database: Fetch recipe details
    Database-->>RecipeService: Return recipe data
    RecipeService-->>User: Display Recipe Detail Page
```

## Alternative Flow: Unauthenticated User Access

```mermaid
sequenceDiagram
    actor User
    participant HomePage
    participant AuthService
    participant LoginPage

    User->>HomePage: Navigate to Home Page
    HomePage->>AuthService: Check authentication status
    AuthService-->>HomePage: User not authenticated
    
    User->>HomePage: Click "Share" button
    HomePage->>AuthService: Verify authentication
    AuthService-->>HomePage: Authentication failed
    HomePage->>LoginPage: Redirect to Login/Register Page
    LoginPage-->>User: Display login/register form
```

## Notes

### Actors and Components:
- **User**: Food enthusiast using the system
- **HomePage**: Initial landing page
- **AuthService**: Handles authentication checks
- **SharePage**: Page offering Story/Recipe options
- **StoryCreationScreen**: UI for creating stories
- **RecipeSearchService**: Service for searching/listing recipes
- **RecipeService**: Service for recipe operations
- **StoryService**: Service for story operations
- **Database**: Data persistence layer

### Key Requirements Covered:
- ✅ **1.1 & 1.2**: Authentication checks before story creation
- ✅ **2.1**: Title and body text fields
- ✅ **2.2**: Optional recipe linking
- ✅ **3.1-3.3**: Recipe search, selection, and ID storage
- ✅ **4.1-4.2**: Validation and public visibility on publish
- ✅ **5.1-5.2**: Recipe preview display and navigation
