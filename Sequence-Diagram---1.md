
```
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-condition - User is NOT logged in [Guest]

    User->>App: 1. Open Home Page
    App->>Database: 2. Fetch public content
    Database-->>App: 3. Return content list
    App-->>User: 4. Display public content

    User->>App: 5. Click public Video Card
    App->>Database: 6. Fetch video details and comments
    Database-->>App: 7. Return video data and comments
    App-->>User: 8. Show Content Detail Page

    Note over User,App: User sees read-only comment preview

    User->>App: 9. Click Write a comment
    App->>App: 10. Check auth status

    alt User is guest - not authenticated
        App-->>User: 11. Show Auth Gate - Sign up or Log in
        User->>App: 12. Choose Sign up or Log in
        App->>Database: 13. Validate credentials or Create account
        Database-->>App: 14. Auth success
        App-->>User: 15. Redirect to Content Detail Page

        User->>App: 16. Submit comment
        App->>Database: 17. Store comment
        Database-->>App: 18. Comment saved
        App-->>User: 19. Display new comment
    else User already authenticated
        User->>App: 11. Submit comment
        App->>Database: 12. Store comment
        Database-->>App: 13. Comment saved
        App-->>User: 14. Display new comment
    end

```