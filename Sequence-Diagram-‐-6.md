Here is the **Mermaid sequence diagram for Scenario 6 — Student Researcher (Search by Ingredients, Filtering Logic)**, following the same structure and style as the example you provided.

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
