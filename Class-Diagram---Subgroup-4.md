# Class Diagram - Scenario 4: Story Creation & Linking to a Recipe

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

## PlantUML Code

The PlantUML source is in `class-diagram-s4.puml`. Render at [plantuml.com](http://www.plantuml.com/plantuml/uml/).

---

## Classes

### User (Core)
| Visibility | Attribute / Method | Type |
|---|---|---|
| - | userId | int |
| - | username | String |
| - | email | String |
| - | password | String |
| - | role | UserRole |
| + | register() | void |
| + | login() | void |
| + | createStory(title: String, body: String) | Story |

### Recipe (Core)
| Visibility | Attribute / Method | Type |
|---|---|---|
| - | recipeId | int |
| - | title | String |
| - | description | String |
| - | thumbnailUrl | String |
| - | videoUrl | String |
| - | createdAt | Date |
| + | getDetail() | Recipe |
| + | publish() | void |

### Story
| Visibility | Attribute / Method | Type |
|---|---|---|
| - | storyId | int |
| - | title | String |
| - | body | String |
| - | thumbnailUrl | String |
| - | createdAt | Date |
| + | create() | Story |
| + | fillContent(title: String, body: String) | void |
| + | linkRecipe(r: Recipe) | void |
| + | publish() | void |
| + | getDetail() | Story |

### Enumerations

**UserRole:** GUEST, AUTHENTICATED

---

## Relationships

| Relationship | Type | Multiplicity | Description |
|---|---|---|---|
| User --- Recipe | Association | 1 --- 0..* | User creates recipes |
| User --- Story | Association | 1 --- 0..* | User authors stories |
| Story --- Recipe | Association | 0..1 --- 0..1 | Story links to one recipe |

---

## Requirements Mapping (Scenario 4)

| Req ID | Requirement | Mapped To |
|---|---|---|
| S4.1 | Auth User creates a new story | `User.createStory(title, body)` -> `Story.create()` |
| S4.2 | Fill in title and body content | `Story.fillContent(title, body)` |
| S4.3 | Link an existing recipe to the story | `Story.linkRecipe(r)` (association 0..1 -- 0..1) |
| S4.4 | Publish the story | `Story.publish()` |

---

## Scenario 4 Flow (Class Interaction)

```
User (AUTHENTICATED)
  -> createStory(title, body)
     -> Story.create()
     -> Story.fillContent(title, body)
     -> Story.linkRecipe(existingRecipe)
     -> Story.publish()
```
