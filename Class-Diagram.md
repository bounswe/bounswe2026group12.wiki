# Class Diagram - All Scenarios (Unified)

Elementary class design for the **Cross-Generational Recipe & Food Heritage Platform**.
Derived from four use case scenarios and the core domain features: video demonstrations, ingredient substitution, story collection, and cook-learner matching.

## Key Classes

| Class | Responsibility | Scenario |
|---|---|---|
| `User` | Base actor; authentication, profile, Q&A, and matching | Core |
| `Recipe` | Core content with region, language, ingredients, and videos | Core |
| `Ingredient` | Part of a recipe; supports availability check and substitution | S3 |
| `IngredientSubstitution` | Ingredient ontology; maps originals to substitutes | S3 |
| `Video` | Video demonstration linked to a recipe | Core |
| `VideoAnnotation` | Marks a specific technique at a timestamp in a video | Core |
| `Story` | User-written mealtime story; optionally linked to a recipe | S4 |
| `Comment` | Question or reply on a recipe; can be marked helpful | S1 |
| `Message` | Direct message between users | Core |
| `Notification` | Triggered by comments and messages | S1 |
| `ShoppingList` | Tracks selected substitute ingredients per user | S3 |
| `ShoppingListItem` | Individual item in a shopping list | S3 |
| `SearchService` | Search by keyword, region, language, or available ingredients | S2 |
| `Region` | Geographic/cultural region used as filter criterion | S2 |
| `SearchResult` | Individual search result entry referencing Recipe or Story | S2 |
| `UnitConverter` | Converts ingredient units between measurement systems | S3 |
| `MatchingService` | Connects users based on region and interest | S1 |

## Diagram

```mermaid
classDiagram
    class User {
        id: int
        username: String
        email: String
        passwordHash: String
        role: String
        bio: String
        region: String
        preferredLanguage: String
        createdAt: DateTime
        login()
        logout()
        updateProfile()
        getNotifications()
        askQuestion(recipeId, content)
        replyToComment(commentId, content)
        markCommentAsHelpful(commentId)
        sendMessage(recipientId, content)
        getMessages()
        shareRecipe(recipe)
        getMatchedUsers()
    }

    class Recipe {
        id: int
        title: String
        description: String
        region: String
        language: String
        authorId: int
        isPublished: boolean
        createdAt: DateTime
        publish()
        update()
        delete()
        getIngredients()
        getVideos()
    }

    class Ingredient {
        id: int
        name: String
        quantity: float
        unit: String
        recipeId: int
        isAvailable: boolean
        checkAvailability()
        findSubstitutes()
    }

    class IngredientSubstitution {
        id: int
        originalIngredientId: int
        substituteIngredientId: int
        notes: String
        similarityScore: float
        getSuggestions(ingredientId)
    }

    class Video {
        id: int
        recipeId: int
        url: String
        duration: int
        language: String
        createdAt: DateTime
        upload()
        getAnnotations()
    }

    class VideoAnnotation {
        id: int
        videoId: int
        timestamp: int
        technique: String
        description: String
        addAnnotation()
    }

    class Story {
        id: int
        title: String
        body: String
        authorId: int
        linkedRecipeId: int
        language: String
        isPublished: boolean
        createdAt: DateTime
        publish()
        update()
        linkRecipe(recipeId)
    }

    class Comment {
        id: int
        content: String
        authorId: int
        recipeId: int
        parentCommentId: int
        isMarkedHelpful: boolean
        createdAt: DateTime
        send()
        markAsHelpful()
        getReplies()
    }

    class Message {
        id: int
        content: String
        senderId: int
        recipientId: int
        isRead: boolean
        createdAt: DateTime
        send()
        markAsRead()
    }

    class Notification {
        id: int
        type: String
        recipientId: int
        message: String
        isRead: boolean
        createdAt: DateTime
        send()
        markAsRead()
    }

    class ShoppingList {
        id: int
        userId: int
        updatedAt: DateTime
        addItem(ingredient)
        removeItem(itemId)
        clear()
    }

    class ShoppingListItem {
        id: int
        listId: int
        ingredientName: String
        quantity: float
        unit: String
        isChecked: boolean
        toggle()
    }

    class SearchService {
        search(query, region, language)
        searchByAvailableIngredients(ingredientList)
        executeSearchByRegion(query, region)
        filterByRegion(region)
        getRecipeResults()
        getStoryResults()
    }

    class Region {
        regionId: int
        name: String
        getRecipes() List~Recipe~
        getStories() List~Story~
    }

    class SearchResult {
        resultType: ResultType
        title: String
        regionTag: String
        navigateToDetail() void
    }

    class ResultType {
        <<enumeration>>
        RECIPE
        STORY
    }

    class UnitConverter {
        currentSystem: String
        convert(value, fromUnit, toUnit)
        toggleUnitSystem()
    }

    class MatchingService {
        getSuggestedUsers(userId)
        matchByRegion(userId)
    }

    User "1" --> "*" Recipe : creates
    User "1" --> "*" Story : creates
    User "1" --> "1" ShoppingList : owns
    User "1" --> "1" SearchService : uses
    Recipe "1" --> "*" Ingredient : contains
    Recipe "1" --> "*" Comment : has
    Recipe "1" --> "*" Video : has
    Recipe "0..*" -- "1" Region : belongsTo
    Video "1" --> "*" VideoAnnotation : has
    Comment "1" --> "*" Comment : replies to
    Story "*" --> "0..1" Recipe : links
    Story "0..*" -- "1" Region : belongsTo
    Comment --> Notification : triggers
    User "1" --> "*" Message : sends
    User "1" --> "*" Message : receives
    ShoppingList "1" --> "*" ShoppingListItem : contains
    Ingredient --> IngredientSubstitution : has
    Ingredient --> UnitConverter : uses
    SearchService --> "0..*" SearchResult : returns
    SearchService --> "0..*" Region : filters by
    SearchResult "0..*" --> "0..1" Recipe : references
    SearchResult "0..*" --> "0..1" Story : references
    SearchResult ..> ResultType
    MatchingService --> User : suggests
```

---

## Relationships Summary

| Relationship | Type | Multiplicity | Scenario |
|---|---|---|---|
| User --> Recipe | Association | 1 --- * | Core |
| User --> Story | Association | 1 --- * | Core |
| User --> ShoppingList | Association | 1 --- 1 | S3 |
| User --> SearchService | Association | 1 --- 1 | S2 |
| Recipe --> Ingredient | Association | 1 --- * | S3 |
| Recipe --> Comment | Association | 1 --- * | S1 |
| Recipe --> Video | Association | 1 --- * | Core |
| Recipe -- Region | Association | 0..* --- 1 | S2 |
| Video --> VideoAnnotation | Association | 1 --- * | Core |
| Comment --> Comment | Association | 1 --- * | S1 |
| Story --> Recipe | Association | * --- 0..1 | S4 |
| Story -- Region | Association | 0..* --- 1 | S2 |
| Comment --> Notification | Dependency | | S1 |
| User --> Message | Association | 1 --- * | Core |
| ShoppingList --> ShoppingListItem | Association | 1 --- * | S3 |
| Ingredient --> IngredientSubstitution | Association | | S3 |
| Ingredient --> UnitConverter | Dependency | | S3 |
| SearchService --> SearchResult | Association | --- 0..* | S2 |
| SearchService --> Region | Dependency | --- 0..* | S2 |
| SearchResult --> Recipe | Association | 0..* --- 0..1 | S2 |
| SearchResult --> Story | Association | 0..* --- 0..1 | S2 |
| SearchResult ..> ResultType | Dependency | | S2 |
| MatchingService --> User | Dependency | | S1 |

---

## Scenario Coverage

### Scenario 1: Connecting with the Cook Logic (Q&A)

| Requirement | Mapped To |
|---|---|
| User asks question on recipe | `User.askQuestion(recipeId, content)` -> `Comment.send()` |
| User receives notification | `Comment --> Notification : triggers` -> `Notification.send()` |
| User replies to comment | `User.replyToComment(commentId, content)` -> `Comment.send()` |
| User receives notification of reply | `Comment --> Notification : triggers` -> `Notification.send()` |
| User marks comment as helpful | `User.markCommentAsHelpful(commentId)` -> `Comment.markAsHelpful()` |
| User matching | `MatchingService.getSuggestedUsers(userId)` |

**Classes:** User, Recipe, Comment, Notification, MatchingService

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
