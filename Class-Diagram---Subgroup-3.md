Class Diagram

User

Represents a registered user of the platform. Users can search for recipes or stories and view their details.

Content

Abstract base class representing shared content in the platform. Both recipes and stories inherit from this class. It stores common attributes such as title and description.

Recipe

Represents a cooking recipe shared on the platform. A recipe contains ingredients and cooking steps.

Story

Represents a cultural or personal story related to a recipe. It may include media such as videos or transcripts.

IngredientItem

Represents an ingredient within a recipe. It stores quantity, unit information, and whether the user has the ingredient available.

SearchService

Handles searching functionality across recipes and stories. It returns search results based on user queries.

UnitConverter

Responsible for converting ingredient units (e.g., grams to cups) and toggling between different measurement systems.

SubstitutionService

Provides alternative ingredient suggestions when a user does not have a required ingredient.

ShoppingList

Maintains a list of ingredients that the user needs to buy when preparing a recipe.


<img width="864" height="874" alt="class" src="https://github.com/user-attachments/assets/d8158eeb-d087-47c5-bec7-fc2ce8340501" />
