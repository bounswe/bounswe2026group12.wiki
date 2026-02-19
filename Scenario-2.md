## Scenario 2 | Student Researcher (Search by Region, Filtering Logic)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about food traditions across regions.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by preferred region → platform lists the recipes and stories belonging to that region.

**Actor:**
Authenticated User

**Goal:**  
Discover recipes and stories from a specific region by using the search bar with a region filter, in order to explore food traditions and cultural context.

**Pre-conditions:**
- User is signed up for the platform.
- User is logged in.
- The platform has recipes and stories tagged with region metadata.

---

**Detailed Flow**

**Flow diagram**

```mermaid
flowchart TD
    Start([User enters platform]) --> Home[Home Page]
    Home --> AuthCheck{Already logged in?}
    AuthCheck -->|No| AuthChoice{Register or Login?}
    AuthChoice -->|Register| Register[Registration Form]
    AuthChoice -->|Login| Login[Login Form]
    Register --> RegisterValidate{Valid?}
    Login --> LoginValidate{Valid?}
    RegisterValidate -->|No| Register
    LoginValidate -->|No| Login
    RegisterValidate -->|Yes| Home2[Home Page - Authenticated]
    LoginValidate -->|Yes| Home2
    AuthCheck -->|Yes| Home2
    Home2 --> SearchBar[Navigate to Search Bar]
    SearchBar --> RegionFilter[Select Region Filter]
    RegionFilter --> RegionSelect[Select Region from List]
    RegionSelect --> Execute[Execute Search]
    Execute --> HasResults{Results found?}
    HasResults -->|No| NoResults[Display 'No results found' message]
    NoResults --> RegionFilter
    HasResults -->|Yes| ResultsList[Display Recipes & Stories for Region]
    ResultsList --> ClickResult{User clicks a result?}
    ClickResult -->|Recipe| RecipeDetail[Recipe Detail Page]
    ClickResult -->|Story| StoryDetail[Story Detail Page]
    ClickResult -->|No| End([End])
    RecipeDetail --> End
    StoryDetail --> End
```

**Step-by-step summary**

1. **Entry:** User reaches the Home Page (via browser or mobile app).
2. **Authentication:** If not logged in, user Registers or Logs in; on success, redirect to Home Page.
3. **Search Initiation:** User navigates to the search bar.
4. **Region Filter Selection:** User selects a region from the available region filter options.
5. **Execute Search:** User submits the search with the selected region filter applied.
6. **Results Display:** System returns and displays a list of recipes and stories belonging to the selected region.
7. **No Results Handling:** If no content matches the selected region, the system displays an appropriate message and allows the user to adjust the filter.
8. **Select Content:** User clicks on a recipe or story from the results to view its detail page.
9. **Completion:** User continues exploring results or navigates elsewhere on the platform.

---

### Requirements

**Functional (FR-5.x)**

| ID | Requirement |
|----|-------------|
| FR-5.1 | The system shall provide a search bar accessible from the home page. |
| FR-5.2 | The system shall provide a region filter option within or alongside the search bar. |
| FR-5.3 | The system shall allow users to select a region from a predefined list of regions. |
| FR-5.4 | The system shall return recipes and stories matching the selected region filter. |
| FR-5.5 | The system shall display search results as a list showing recipe/story title, thumbnail, and region tag. |
| FR-5.6 | The system shall allow users to click on a result to navigate to the corresponding recipe or story detail page. |
| FR-5.7 | The system shall display an appropriate message when no results match the selected region. |
| FR-5.8 | The system shall require authentication before allowing access to search and filter functionality. |
| FR-5.9 | The system shall support user registration and login functionality. |

---

**Non-Functional (NFR-5.x)**

| ID | Requirement |
|----|-------------|
| NFR-5.1 | Search results shall load within an acceptable response time (e.g., ≤ 2 seconds under normal load). |
| NFR-5.2 | The region filter interface shall be intuitive and easy to use for student and researcher users. |
| NFR-5.3 | The system shall maintain consistency between region tags on content and the filter options presented to users. |
| NFR-5.4 | The search results shall be displayed in a clear, scannable layout. |
| NFR-5.5 | The system shall provide clear and actionable error messages for authentication and search failures. |

---

### Traceability

| Scenario Step | Requirement IDs |
|---------------|-----------------|
| Enter platform | FR-5.1 |
| Register & log in | FR-5.8, FR-5.9, NFR-5.5 |
| Use search bar | FR-5.1, FR-5.2 |
| Select region filter | FR-5.3 |
| View search results | FR-5.4, FR-5.5, FR-5.7 |
| Click on a result | FR-5.6 |
| Overall search usability | NFR-5.2, NFR-5.4 |
| System performance | NFR-5.1 |
| Data consistency | NFR-5.3 |


---