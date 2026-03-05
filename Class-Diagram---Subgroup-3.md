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


<img width="864" height="874" alt="class" src="https://github.com/user-attachments/assets/d8158eeb-d087-47c5-bec7-fc2ce8340501" />
