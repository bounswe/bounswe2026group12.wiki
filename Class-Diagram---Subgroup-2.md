# Class Diagram

## Scenario 2: Searching a Recipe or Story by Region

### Identified Use Cases and Key Classes

The following classes were identified by analyzing the fundamental use cases in Scenario 2:

| Use Case | Key Classes Involved |
|---|---|
| Execute Search | User, SearchService |
| Execute Search by Region | SearchService, Region |
| Select Region | User, Region |
| Navigate a Recipe | SearchResult, Recipe |
| Select a Recipe | Recipe |
| Navigate a Story | SearchResult, Story |
| Select a Story | Story |

### Elementary Classes

**User** — The actor initiating the search. Uses SearchService to perform queries.

**SearchService** — Handles search execution. Supports both general search and region-filtered search. Returns a list of SearchResult items. Stateless service class.

**Region** — Represents a geographic or cultural region. Used as a filter criterion to narrow down search results.

**Recipe** — Content entity returned in search results. Belongs to a region and can be selected for detailed view.

**Story** — Content entity returned in search results. Belongs to a region, optionally linked to a recipe, and can be selected for detailed view.

**SearchResult** — Represents an individual search result entry. Holds a reference to either a Recipe or a Story, and supports navigation to its detail view.

**ResultType** — Enumeration distinguishing between RECIPE and STORY result types.

### Class Diagram

```mermaid
classDiagram
    direction TB

    class User {
        -int userId
        -String username
        -String email
        +search(keyword: String, region: Region) List~SearchResult~
    }

    class SearchService {
        +executeSearch(keyword: String) List~SearchResult~
        +executeSearchByRegion(keyword: String, region: Region) List~SearchResult~
    }

    class Region {
        -int regionId
        -String name
        +getRecipes() List~Recipe~
        +getStories() List~Story~
    }

    class Recipe {
        -int recipeId
        -String title
        -String description
        -Date createdAt
        +getDetail() Recipe
    }

    class Story {
        -int storyId
        -String title
        -String body
        -Date createdAt
        +getDetail() Story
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

    User "1" --> "1" SearchService : uses
    SearchService --> "0..*" SearchResult : returns
    SearchService --> "0..*" Region : filters by
    SearchResult "0..*" --> "0..1" Recipe : references
    SearchResult "0..*" --> "0..1" Story : references
    Recipe "0..*" -- "1" Region : belongsTo
    Story "0..*" -- "1" Region : belongsTo
    Story "0..1" -- "0..1" Recipe : linkedRecipe
    SearchResult ..> ResultType
```

### Design Notes

- **SearchService** is a separate stateless class (no stored query/region fields). This follows Single Responsibility Principle — User delegates search logic to SearchService rather than handling it internally.
- **Fields are private (-)**, methods are public (+), following proper encapsulation.
- **ResultType enum** distinguishes between recipe and story results in a type-safe way.
- **Region** is a standalone class since it is explicitly selected by the user and used as a filter criterion.
- **SearchResult** represents an individual result item (not a collection), each referencing either a Recipe or a Story.
- **Story** has an optional association to Recipe to support cross-referencing between stories and recipes.
- **Multiplicities** are specified on all relationships.
- Fields and methods are kept at an elementary level; pagination, sorting, and caching details are deferred to later design stages.
