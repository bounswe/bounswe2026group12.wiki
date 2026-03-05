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
