# Class Diagram - All Scenarios (Unified)

Elementary class design for the **Cross-Generational Recipe & Food Heritage Platform**.
Derived from four use case scenarios and the core domain features: video demonstrations, ingredient substitution, story collection, and cook-learner matching.

## Key Classes

| Class | Responsibility | Scenario |
|---|---|---|
| `User` | Base actor; authentication and profile | Core |
| `StudentLearner` | Can ask questions, mark replies helpful, get matched cooks | S1 |
| `Cook` | Can reply to questions, share recipes, get matched learners | S1 |
| `Recipe` | Core content with region, language, ingredients, and videos | Core |
| `Ingredient` | Part of a recipe; supports availability check and substitution | S3 |
| `IngredientSubstitution` | Ingredient ontology; maps originals to substitutes | S3 |
| `Video` | Video demonstration linked to a recipe | Core |
| `VideoAnnotation` | Marks a specific technique at a timestamp in a video | Core |
| `Story` | User-written mealtime story; optionally linked to a recipe | S4 |
| `Question` | Asked on a recipe by a student | S1 |
| `Reply` | Cook's answer to a question; can be marked helpful | S1 |
| `Notification` | Triggered by questions and replies | S1 |
| `ShoppingList` | Tracks selected substitute ingredients per user | S3 |
| `ShoppingListItem` | Individual item in a shopping list | S3 |
| `SearchService` | Search by keyword, region, language, or available ingredients | S2 |
| `Region` | Geographic/cultural region used as filter criterion | S2 |
| `SearchResult` | Individual search result entry referencing Recipe or Story | S2 |
| `UnitConverter` | Converts ingredient units between measurement systems | S3 |
| `MatchingService` | Connects cooks with learners based on region and interest | S1 |

## Diagram

```mermaid
classDiagram
    class User {
        +int id
        +String username
        +String email
        -String passwordHash
        +String role
        +String region
        +String preferredLanguage
        +DateTime createdAt
        +login()
        +logout()
        +updateProfile()
        +getNotifications()
    }

    class StudentLearner {
        +askQuestion(recipeId, content)
        +markReplyAsHelpful(replyId)
        +getMatchedCooks()
    }

    class Cook {
        +String bio
        +replyToQuestion(questionId, content)
        +shareRecipe(recipe)
        +getMatchedLearners()
    }

    class Recipe {
        +int id
        +String title
        +String description
        +String region
        +String language
        +int authorId
        +boolean isPublished
        +DateTime createdAt
        +publish()
        +update()
        +delete()
        +getIngredients()
        +getVideos()
    }

    class Ingredient {
        +int id
        +String name
        +float quantity
        +String unit
        +int recipeId
        +boolean isAvailable
        +checkAvailability()
        +findSubstitutes()
    }

    class IngredientSubstitution {
        +int id
        +int originalIngredientId
        +int substituteIngredientId
        +String notes
        +float similarityScore
        +getSuggestions(ingredientId)
    }

    class Video {
        +int id
        +int recipeId
        +String url
        +int duration
        +String language
        +DateTime createdAt
        +upload()
        +getAnnotations()
    }

    class VideoAnnotation {
        +int id
        +int videoId
        +int timestamp
        +String technique
        +String description
        +addAnnotation()
    }

    class Story {
        +int id
        +String title
        +String body
        +int authorId
        +int linkedRecipeId
        +String language
        +boolean isPublished
        +DateTime createdAt
        +publish()
        +update()
        +linkRecipe(recipeId)
    }

    class Question {
        +int id
        +String content
        +int authorId
        +int recipeId
        +DateTime createdAt
        +ask()
        +getReplies()
    }

    class Reply {
        +int id
        +String content
        +int authorId
        +int questionId
        +boolean isMarkedHelpful
        +DateTime createdAt
        +markAsHelpful()
    }

    class Notification {
        +int id
        +String type
        +int recipientId
        +String message
        +boolean isRead
        +DateTime createdAt
        +send()
        +markAsRead()
    }

    class ShoppingList {
        +int id
        +int userId
        +DateTime updatedAt
        +addItem(ingredient)
        +removeItem(itemId)
        +clear()
    }

    class ShoppingListItem {
        +int id
        +int listId
        +String ingredientName
        +float quantity
        +String unit
        +boolean isChecked
        +toggle()
    }

    class SearchService {
        +search(query, region, language)
        +searchByAvailableIngredients(ingredientList)
        +executeSearchByRegion(query, region)
        +filterByRegion(region)
        +getRecipeResults()
        +getStoryResults()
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
        -String regionTag
        +navigateToDetail() void
    }

    class ResultType {
        <<enumeration>>
        RECIPE
        STORY
    }

    class UnitConverter {
        +String currentSystem
        +convert(value, fromUnit, toUnit)
        +toggleUnitSystem()
    }

    class MatchingService {
        +getSuggestedCooks(learnerId)
        +getSuggestedLearners(cookId)
        +matchByRegion(userId)
    }

    User <|-- StudentLearner
    User <|-- Cook
    User "1" --> "*" Recipe : creates
    User "1" --> "*" Story : creates
    User "1" --> "1" ShoppingList : owns
    User "1" --> "1" SearchService : uses
    Recipe "1" --> "*" Ingredient : contains
    Recipe "1" --> "*" Question : has
    Recipe "1" --> "*" Video : has
    Recipe "0..*" -- "1" Region : belongsTo
    Video "1" --> "*" VideoAnnotation : has
    Question "1" --> "*" Reply : has
    Story "*" --> "0..1" Recipe : links
    Story "0..*" -- "1" Region : belongsTo
    Reply --> Notification : triggers
    Question --> Notification : triggers
    ShoppingList "1" --> "*" ShoppingListItem : contains
    Ingredient --> IngredientSubstitution : has
    Ingredient --> UnitConverter : uses
    SearchService --> "0..*" SearchResult : returns
    SearchService --> "0..*" Region : filters by
    SearchResult "0..*" --> "0..1" Recipe : references
    SearchResult "0..*" --> "0..1" Story : references
    SearchResult ..> ResultType
    MatchingService --> Cook : suggests
    MatchingService --> StudentLearner : suggests
```

---

## Relationships Summary

| Relationship | Type | Multiplicity | Scenario |
|---|---|---|---|
| User \<\|-- StudentLearner | Inheritance | | S1 |
| User \<\|-- Cook | Inheritance | | S1 |
| User --> Recipe | Association | 1 --- * | Core |
| User --> Story | Association | 1 --- * | Core |
| User --> ShoppingList | Association | 1 --- 1 | S3 |
| User --> SearchService | Association | 1 --- 1 | S2 |
| Recipe --> Ingredient | Association | 1 --- * | S3 |
| Recipe --> Question | Association | 1 --- * | S1 |
| Recipe --> Video | Association | 1 --- * | Core |
| Recipe -- Region | Association | 0..* --- 1 | S2 |
| Video --> VideoAnnotation | Association | 1 --- * | Core |
| Question --> Reply | Association | 1 --- * | S1 |
| Story --> Recipe | Association | * --- 0..1 | S4 |
| Story -- Region | Association | 0..* --- 1 | S2 |
| Reply --> Notification | Dependency | | S1 |
| Question --> Notification | Dependency | | S1 |
| ShoppingList --> ShoppingListItem | Association | 1 --- * | S3 |
| Ingredient --> IngredientSubstitution | Association | | S3 |
| Ingredient --> UnitConverter | Dependency | | S3 |
| SearchService --> SearchResult | Association | --- 0..* | S2 |
| SearchService --> Region | Dependency | --- 0..* | S2 |
| SearchResult --> Recipe | Association | 0..* --- 0..1 | S2 |
| SearchResult --> Story | Association | 0..* --- 0..1 | S2 |
| SearchResult ..> ResultType | Dependency | | S2 |
| MatchingService --> Cook | Dependency | | S1 |
| MatchingService --> StudentLearner | Dependency | | S1 |

---

## Scenario Coverage

### Scenario 1: Connecting with the Cook Logic (Q&A)

| Requirement | Mapped To |
|---|---|
| Student asks question on recipe | `StudentLearner.askQuestion(recipeId, content)` -> `Question.ask()` |
| Cook receives notification | `Question --> Notification : triggers` -> `Notification.send()` |
| Cook replies to question | `Cook.replyToQuestion(questionId, content)` -> `Reply` |
| Student receives notification of reply | `Reply --> Notification : triggers` -> `Notification.send()` |
| Student marks reply as helpful | `StudentLearner.markReplyAsHelpful(replyId)` -> `Reply.markAsHelpful()` |
| Cook-learner matching | `MatchingService.getSuggestedCooks()` / `.getSuggestedLearners()` |

**Classes:** User, StudentLearner, Cook, Recipe, Question, Reply, Notification, MatchingService

### Scenario 2: Searching a Recipe or Story by Region

| Requirement | Mapped To |
|---|---|
| Execute search | `User` --> `SearchService.search(query, region, language)` |
| Search by region filter | `SearchService.executeSearchByRegion(query, region)` -> `Region` |
| Results returned | `SearchService` --> `SearchResult` (returns) |
| Navigate to recipe detail | `SearchResult.navigateToDetail()` -> `Recipe.getDetails()` |
| Navigate to story detail | `SearchResult.navigateToDetail()` -> `Story.getDetails()` |
| Region-based filtering | `Recipe/Story -- Region : belongsTo` |

**Classes:** User, SearchService, Region, SearchResult, ResultType, Recipe, Story

### Scenario 3: Unit Conversion & Ingredient Substitutions

| Requirement | Mapped To |
|---|---|
| View recipe ingredients | `Recipe "1" --> "*" Ingredient : contains` |
| Check ingredient availability | `Ingredient.checkAvailability()` |
| Find substitutes | `Ingredient.findSubstitutes()` -> `IngredientSubstitution.getSuggestions()` |
| Convert measurement units | `UnitConverter.convert(value, fromUnit, toUnit)` |
| Toggle unit system | `UnitConverter.toggleUnitSystem()` |
| Add to shopping list | `ShoppingList.addItem(ingredient)` -> `ShoppingListItem` |

**Classes:** User, Recipe, Ingredient, IngredientSubstitution, UnitConverter, ShoppingList, ShoppingListItem

### Scenario 4: Story Creation & Linking to a Recipe

| Requirement | Mapped To |
|---|---|
| Create a new story | `Story.publish()` with title, body |
| Fill in content | `Story.update()` sets title, body |
| Link existing recipe | `Story.linkRecipe(recipeId)` (association * --> 0..1 Recipe) |
| Publish the story | `Story.publish()` sets `isPublished = true` |

**Classes:** User, Story, Recipe
