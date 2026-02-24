# User Profile

<img width="1024" height="1024" alt="ChatGPT Image Feb 24, 2026, 10_09_14 AM" src="https://github.com/user-attachments/assets/35322971-e225-4c29-ab58-ade619e9d72a" />


The user is a college student living in a dormitory who misses home-cooked meals. As an authenticated "Student Learner" on the platform, they have basic cooking equipment (like a kitchen scale) but lack access to specialized, traditional regional ingredients and measuring tools.

# Goals

The user's motivation is to find a traditional regional lentil soup recipe and successfully adapt its traditional measurements and specific regional ingredients to fit their available tools (metric scale) and accessible dormitory pantry items.

# Pre-Conditions

* User is already registered and logged into the system.
* The platform has an existing database of traditional recipes populated by content creators.
* The platform possesses an active, mapped ingredient ontology and a functional unit conversion engine.

# Main Flow

1. User navigates to the Home Page.
2. User searches for "Traditional Lentil Soup" via the search bar.
3. User selects a recipe uploaded by a "Neighborhood Cook" from the search results.
4. System displays the Recipe Detail Page, listing ingredients in traditional units (e.g., "3 coffee cups of lentils," "1 knob of butter").
5. User clicks the "Convert Units" toggle.
6. System transforms traditional measurements into metric units (grams/ml) using the unit conversion engine.
7. User identifies missing ingredients, specifically "Clarified Butter (Ghee)" and "Köy Biberi" (Village Pepper).
8. User clicks the "Find Substitutions" button located next to the missing ingredients.
9. System queries the ingredient ontology and displays suggestions: "Butter + Oil" as a flavor-profile match for Ghee, and "Bell Pepper" as a structural match for Village Pepper.
10. User selects the suggested substitutes.
11. System automatically updates the active recipe view and the corresponding Shopping List with the chosen substitutes.

# Criteria

* 1.1 System shall maintain a hierarchy of ingredients based on flavor, texture, and chemical properties.
* 1.2 System shall automatically suggest alternative ingredients when a user requests a substitution for an unavailable item.
* 1.3 System shall categorize and label substitutions by type, such as "Flavor Match" or "Texture Match."
* 2.1 System shall support dynamic unit conversion between traditional/informal units (cups, pinches, spoons) and standard metric/imperial units.
* 2.2 System shall execute ingredient-specific conversions (calculating that a "cup" of flour has a different metric weight than a "cup" of lentils).
* 3.1 System shall allow users to toggle back and forth between original and converted measurement units on the recipe page.
* 3.2 System shall allow users to "check off" available ingredients to isolate what needs to be substituted.
* 4.1 System shall update the user's shopping list dynamically based on the selected ingredient substitutes.

# Mock-up

* **Image 1: Search & Discovery:** Home Page with the search bar active, showing auto-complete for "Traditional Lentil Soup".
<img width="1366" height="768" alt="8" src="https://github.com/user-attachments/assets/9a90d859-49c2-427b-9255-cdb55659148b" />

* **Image 2: Traditional Recipe View:** Recipe Detail Page displaying original informal measurements and the prominent "Convert Units" toggle.
<img width="1366" height="768" alt="9" src="https://github.com/user-attachments/assets/3fd9fbe9-557c-4c27-ace2-288c4c67a85f" />

* **Image 3: Converted Metric View:** The same Recipe Detail Page updated to show exact grams/milliliters after the toggle is engaged.
<img width="1366" height="768" alt="10" src="https://github.com/user-attachments/assets/adf16f20-c21b-41f9-9c3a-a9236061ad71" />


* **Image 4: Substitution Modal:** A pop-up or dropdown UI triggered by the "Find Substitutions" button, displaying the Ingredient Ontology's recommendations (e.g., Flavor Match: Butter + Oil).

<img width="1366" height="768" alt="11" src="https://github.com/user-attachments/assets/85d41d25-c634-4bf7-8b55-5e0f110d8569" />

* **Image 5: Final State:** The updated recipe and dynamically generated shopping list reflecting the user's chosen substitutes.

<img width="1366" height="768" alt="12" src="https://github.com/user-attachments/assets/a4dda952-d98c-4f6c-a317-938c076745dc" />


---