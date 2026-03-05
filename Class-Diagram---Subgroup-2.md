Class Diagram

```mermaid
classDiagram
    direction TB

    class User {
        -int userId
        -String username
        -String email
        -String password
        -UserRole role
        +register() void
        +login() void
        +search(keyword: String, region: Region) List~SearchResult~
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
        +getDetail() Story
        +publish() void
        +linkRecipe(r: Recipe) void
    }

    class Region {
        -int regionId
        -String name
        +getRecipes() List~Recipe~
        +getStories() List~Story~
    }

    class SearchResult {
        -ResultType resultType
        -String title
        -String thumbnailUrl
        -String regionTag
        -int targetId
        +navigateToDetail() void
    }

    class UserRole {
        <<enumeration>>
        GUEST
        AUTHENTICATED
    }

    class ResultType {
        <<enumeration>>
        RECIPE
        STORY
    }

    User "1" -- "0..*" Recipe : creates
    User "1" -- "0..*" Story : authors
    Recipe "0..*" -- "1" Region : belongsTo
    Story "0..*" -- "1" Region : belongsTo
    Story "0..1" -- "0..1" Recipe : linkedRecipe
    User ..> SearchResult : uses
    SearchResult ..> Recipe : references
    SearchResult ..> Story : references
    User ..> UserRole
    SearchResult ..> ResultType
```
