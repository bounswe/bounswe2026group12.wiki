# Sequence Diagram

## Scenario 1: Guest — Surf and Restricted Usage

### Overview

This sequence diagram models the flow of a guest (unauthenticated) user who browses public heritage content such as videos, recipes, and cultural stories, and is guided to sign up when attempting a restricted action like commenting.

Actors:

- Database — Persistent data store
- App — The web application (frontend + backend)
- User — Guest food enthusiast browsing the platform

---

### Diagram

```
sequenceDiagram
    actor User
    participant App
    participant Database

    Note over User,Database: Pre-condition: User is NOT logged in (Guest)

    User->>App: 1. Open Home Page
    App->>Database: 2. Fetch public content (videos, recipes, stories)
    Database-->>App: 3. Return public content list
    App-->>User: 4. Display Home Page with featured content

    User->>App: 5. Click on Video Card "Aegean Herb Stew – History & Technique"
    App->>Database: 6. Fetch video details, metadata, and comments
    Database-->>App: 7. Return video data, region/culture tags, and comments
    App-->>User: 8. Display Content Detail Page (video player, recipe summary, tags, read-only comments)

    Note over User,App: User watches the video and scrolls to Comments area

    User->>App: 9. Click "Write a comment"
    App->>App: 10. Check authentication status

    alt User is Guest (not authenticated)
        App-->>User: 11. Show Authentication Gate modal ("Sign up or Log in to comment")

        alt Sign Up
            User->>App: 12. Click "Sign Up" and submit registration form
            App->>Database: 13. Create new user account
            Database-->>App: 14. Account created, session token returned
        else Log In
            User->>App: 12. Click "Log In" and submit credentials
            App->>Database: 13. Validate credentials
            Database-->>App: 14. Authentication success, session token returned
        end

        App-->>User: 15. Redirect back to Content Detail Page (context preserved)

        User->>App: 16. Type and submit comment
        App->>Database: 17. Store comment
        Database-->>App: 18. Comment saved
        App-->>User: 19. Display newly posted comment

    else User is already authenticated
        User->>App: 11. Type and submit comment
        App->>Database: 12. Store comment
        Database-->>App: 13. Comment saved
        App-->>User: 14. Display newly posted comment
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
