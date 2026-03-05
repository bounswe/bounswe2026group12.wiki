## Mermaid Class Diagram

```mermaid
classDiagram
    direction TB

    %% ═══════════════ CORE CLASSES ═══════════════

    class User {
        -int userId
        -String username
        -String email
        -String password
        -UserRole role
        +register() void
        +login() void
        +createStory(title: String, body: String) Story
    }

    class Recipe {
        -int recipeId
        -String title
        -String description
        -String thumbnailUrl
        -String videoUrl
        -Date createdAt
        +getDetail() Recipe
        +publish() void
    }

    class Story {
        -int storyId
        -String title
        -String body
        -String thumbnailUrl
        -Date createdAt
        +create() Story
        +fillContent(title: String, body: String) void
        +linkRecipe(r: Recipe) void
        +publish() void
        +getDetail() Story
    }

    %% ═══════════════ ENUMERATIONS ═══════════════

    class UserRole {
        <<enumeration>>
        GUEST
        AUTHENTICATED
    }

    %% ═══════════════ RELATIONSHIPS ═══════════════

    User "1" -- "0..*" Recipe : creates
    User "1" -- "0..*" Story : authors
    Story "0..1" -- "0..1" Recipe : linkedRecipe
    User ..> UserRole
```


