# Class Diagram - All Scenarios (Unified)

Elementary class design for the **Cross-Generational Recipe & Food Heritage Platform**.
Derived from four use case scenarios and the core domain features: video demonstrations, ingredient substitution, story collection, and cook-learner matching.

## Key Classes

| Class | Responsibility | Scenario |
|---|---|---|
| `User` | Base actor; authentication, profile, Q&A, and matching | Core |
| `Recipe` | Core content with region, language, ingredients, and videos; supports editing and structured data | Core, S9 |
| `RecipeStructure` | Holds structured (parsed) fields of a recipe; can be edited independently of the raw description | S9 |
| `Ingredient` | Part of a recipe; supports availability check and substitution | S3 |
| `IngredientSubstitution` | Ingredient ontology; maps originals to substitutes | S3 |
| `Video` | Video demonstration linked to a recipe | Core |
| `VideoAnnotation` | Marks a specific technique at a timestamp in a video | Core |
| `Story` | User-written mealtime story; optionally linked to a recipe | S4 |
| `Message` | Question or reply on a recipe; can be marked helpful | S1 |
| `Notification` | Triggered by messages or recipe edit confirmations | S1, S9 |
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
        replyToMessage(messageId, content)
        markMessageAsHelpful(messageId)
        shareRecipe(recipe)
        getMatchedUsers()
        getOwnedRecipes()
    }

    class Recipe {
        id: int
        title: String
        rawDescription: String
        region: String
        language: String
        authorId: int
        isPublished: boolean
        isDraft: boolean
        createdAt: DateTime
        updatedAt: DateTime
        publish()
        update()
        delete()
        edit()
        saveDraft()
        republish()
        getIngredients()
        getVideos()
        getStructure()
    }

    class RecipeStructure {
        id: int
        recipeId: int
        parsedIngredients: String
        parsedSteps: String
        parsedTitle: String
        structuringSource: String
        lastEditedBy: int
        lastEditedAt: DateTime
        updateField(fieldName, value)
        resetToAutoStructured()
        getEditHistory()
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
        replace(newVideoFile)
        getAnnotations()
    }

    class VideoAnnotation {
        id: int
        videoId: int
        timestamp: int
        technique: String
        description: String
        addAnnotation()
        editAnnotation()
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

    class Message {
        id: int
        content: String
        authorId: int
        recipeId: int
        parentMessageId: int
        isMarkedHelpful: boolean
        createdAt: DateTime
        send()
        markAsHelpful()
        getReplies()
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

    class NotificationType {
        <>
        NEW_MESSAGE
        REPLY
        RECIPE_UPDATED
        RECIPE_PUBLISHED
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
        <>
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
    Recipe "1" --> "*" Message : has
    Recipe "1" --> "*" Video : has
    Recipe "1" --> "1" RecipeStructure : has
    Recipe "0..*" -- "1" Region : belongsTo
    RecipeStructure "1" --> "1" Recipe : structuredFor
    Video "1" --> "*" VideoAnnotation : has
    Message "1" --> "*" Message : replies to
    Story "*" --> "0..1" Recipe : links
    Story "0..*" -- "1" Region : belongsTo
    Message --> Notification : triggers
    Recipe --> Notification : triggers on edit
    ShoppingList "1" --> "*" ShoppingListItem : contains
    Ingredient --> IngredientSubstitution : has
    Ingredient --> UnitConverter : uses
    SearchService --> "0..*" SearchResult : returns
    SearchService --> "0..*" Region : filters by
    SearchResult "0..*" --> "0..1" Recipe : references
    SearchResult "0..*" --> "0..1" Story : references
    SearchResult ..> ResultType
    Notification ..> NotificationType
    MatchingService --> User : suggests
```

---


## Relationships Summary

| Relationship | Type | Multiplicity | Scenario |
| --- | --- | --- | --- |
| User --> Recipe | Association | 1 --- * | Core |
| User --> Story | Association | 1 --- * | Core |
| User --> ShoppingList | Association | 1 --- 1 | S3 |
| User --> SearchService | Association | 1 --- 1 | S2 |
| Recipe --> Ingredient | Association | 1 --- * | S3 |
| Recipe --> Message | Association | 1 --- * | S1 |
| Recipe --> Video | Association | 1 --- * | Core |
| Recipe --> RecipeStructure | Composition | 1 --- 1 | S9 |
| Recipe -- Region | Association | 0..* --- 1 | S2 |
| RecipeStructure --> Recipe | Association | 1 --- 1 | S9 |
| Video --> VideoAnnotation | Association | 1 --- * | Core |
| Message --> Message | Association | 1 --- * | S1 |
| Story --> Recipe | Association | * --- 0..1 | S4 |
| Story -- Region | Association | 0..* --- 1 | S2 |
| Message --> Notification | Dependency | | S1 |
| Recipe --> Notification | Dependency | | S9 |
| ShoppingList --> ShoppingListItem | Association | 1 --- * | S3 |
| Ingredient --> IngredientSubstitution | Association | | S3 |
| Ingredient --> UnitConverter | Dependency | | S3 |
| SearchService --> SearchResult | Association | --- 0..* | S2 |
| SearchService --> Region | Dependency | --- 0..* | S2 |
| SearchResult --> Recipe | Association | 0..* --- 0..1 | S2 |
| SearchResult --> Story | Association | 0..* --- 0..1 | S2 |
| SearchResult ..> ResultType | Dependency | | S2 |
| Notification ..> NotificationType | Dependency | | S1, S9 |
| MatchingService --> User | Dependency | | S1 |

---

## Scenario Coverage

### Scenario 1: Connecting with the Cook Logic (Q&A)

| Requirement | Mapped To |
|---|---|
| User asks question on recipe | `User.askQuestion(recipeId, content)` -> `Message.send()` |
| User receives notification | `Message --> Notification : triggers` -> `Notification.send()` |
| User replies to message | `User.replyToMessage(messageId, content)` -> `Message.send()` |
| User receives notification of reply | `Message --> Notification : triggers` -> `Notification.send()` |
| User marks message as helpful | `User.markMessageAsHelpful(messageId)` -> `Message.markAsHelpful()` |
| User matching | `MatchingService.getSuggestedUsers(userId)` |

**Classes:** User, Recipe, Message, Notification, MatchingService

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


### Scenario 9: Content Creator — Edit the Recipe After Sharing

| Requirement | Mapped To |
| --- | --- |
| User navigates to own recipes | `User.getOwnedRecipes()` -> list of `Recipe` authored by user |
| User opens edit mode on a published recipe | `Recipe.edit()` sets `isDraft = true`, opens edit view |
| System displays auto-structured content for review | `Recipe.getStructure()` -> `RecipeStructure` with `parsedIngredients`, `parsedSteps`, `parsedTitle` |
| User modifies structured fields (e.g., fix ingredient quantity, reorder steps) | `RecipeStructure.updateField(fieldName, value)` |
| User saves changes without publishing immediately (draft) | `Recipe.saveDraft()` persists changes, keeps `isPublished = false` or retains previous published state |
| User re-publishes the updated recipe | `Recipe.republish()` sets `isPublished = true`, updates `updatedAt` |
| System notifies relevant parties of the update | `Recipe --> Notification : triggers on edit` using `NotificationType.RECIPE_UPDATED` |
| User can reset structure to auto-generated version | `RecipeStructure.resetToAutoStructured()` |
| System records who last edited the structure and when | `RecipeStructure.lastEditedBy`, `RecipeStructure.lastEditedAt` |

**Classes:** User, Recipe, RecipeStructure, Notification, NotificationType
