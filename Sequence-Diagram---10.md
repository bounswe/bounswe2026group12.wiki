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
