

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

