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
