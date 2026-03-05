## Class Diagram

The following classes were identified by analyzing the fundamental use cases in Scenario 3:

| Use Case | Key Classes Involved |
|--------|----------------------|
| Navigate to Home Page | User |
| Search Recipes / Stories | User, SearchService, Content |
| View Search Results | SearchService, Content |
| View Recipe / Story Detail | User, Recipe, Story |
| View Username of Recipe Owner | Content, User |
| Check Off Available Ingredients | Recipe, IngredientItem |
| Convert Units | Recipe, UnitConverter |
| Toggle Between Unit Systems | UnitConverter |
| Find Ingredient Substitutions | SubstitutionService, IngredientItem |
| View Substitution Suggestions | SubstitutionService |
| Select Substitutes | SubstitutionService, Recipe |
| Update Shopping List | ShoppingList |

---

## Elementary Classes

### User
Represents a registered user of the platform. Users can search for recipes or stories and view their details.

### Content
Abstract base class representing shared content in the platform. Both recipes and stories inherit from this class. It stores common attributes such as title and description.

### Recipe
Represents a cooking recipe shared on the platform. A recipe contains ingredients and cooking steps.

### Story
Represents a cultural or personal story related to a recipe. It may include media such as videos or transcripts.

### IngredientItem
Represents an ingredient within a recipe. It stores quantity, unit information, and whether the user has the ingredient available.

### SearchService
Handles searching functionality across recipes and stories. It returns search results based on user queries.

### UnitConverter
Responsible for converting ingredient units (e.g., grams to cups) and toggling between different measurement systems.

### SubstitutionService
Provides alternative ingredient suggestions when a user does not have a required ingredient.

### ShoppingList
Maintains a list of ingredients that the user needs to buy when preparing a recipe.

---

## Design Notes

- **Content** is modeled as an abstract class to unify common behavior between **Recipe** and **Story**.
- **SearchService**, **UnitConverter**, and **SubstitutionService** are modeled as service classes because they implement system functionality rather than representing stored entities.
- **IngredientItem** belongs to a **Recipe** and contains information about ingredient quantity, units, and availability.
- **ShoppingList** is updated when users select ingredient substitutions or mark ingredients as missing.
- Fields and methods are kept at an **elementary level**, since this stage focuses on identifying core system classes rather than detailed implementation.



"""@mermaid
classDiagram
    %% Core Domain
    class User {
        +UUID id
        +String username
        +String email
        +String profileBio
        +search(query) List~Content~
        +viewDetail(contentId)
        +viewProfile()
        +shareStory(story)
        +shareRecipe(recipe)
    }

    class Content {
        <<abstract>>
        +UUID id
        +String title
        +String description
        +Date creationDate
        +getOwnerUsername() String
    }

    class Recipe {
        +int servings
        +String instructions
        +getIngredients() List~IngredientItem~
        +getSteps() List~String~
        +getPreview() String
    }

    class Story {
        +String body
        +String videoUrl
        +Date publishDate
        +Boolean isPublished
        +getTranscript() String
        +fillContent(title, body)
        +linkRecipe(recipe)
        +publish()
    }

    class IngredientItem {
        +String name
        +double quantity
        +String unit
        +boolean available
        +markAvailable()
        +markMissing()
    }

    %% Controllers & Services
    class PlatformController {
        +getHomeFeed() Feed
        +search(keyword) List~Content~
        +searchStories(keyword) List~Story~
        +searchRecipes(keyword) List~Recipe~
        +listAndPreviewRecipes(user) List~Recipe~
        +selectRecipe(recipeId) Recipe
    }

    class UnitConverter {
        +convert(value, fromUnit, toUnit) double
        +toggleSystem(system)
    }

    class SubstitutionService {
        +findSubstitutes(ingredientName) List~String~
        +selectSubstitute(oldName, newName)
    }

    class ShoppingList {
        +List~String~ items
        +addItem(itemName)
        +removeItem(itemName)
    }

    %% Inheritance Relationships
    Content <|-- Recipe
    Content <|-- Story

    %% Associations & Aggregations
    User "1" --> "*" Content : creates / views
    Recipe "1" *-- "*" IngredientItem : contains
    Story "*" --> "*" Recipe : links to

    %% Dependencies (Controllers/Services)
    PlatformController ..> User : manages
    PlatformController ..> Content : manages
    Recipe ..> UnitConverter : uses
    Recipe ..> SubstitutionService : uses
    SubstitutionService ..> ShoppingList : updates

"""