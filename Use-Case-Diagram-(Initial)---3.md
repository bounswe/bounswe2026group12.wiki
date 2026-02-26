Use Case Diagram (Initial) - 3

  Assumptions:                                                                                                                                                    
  - User is already registered and logged in, as per preconditions.
  - "Navigate to Home Page" is the single entry point for the user.                                                                                               
  - Unit conversion and ingredient substitution are modeled as include from View Recipe/Story Detail, as they are core features of the detail page.
  - "View Username of Recipe Owner" is a use case since the scenario mentions selecting a recipe by a specific creator ("Neighborhood Cook").

  Ambiguities:
  - Whether identifying missing ingredients is manual or system-assisted is unclear. We modeled "Check Off Available Ingredients" separately based on criteria
  3.2.
  - "Ingredient ontology" and "conversion engine" are internal system components, so we did not model them as separate actors.


<img width="1712" height="258" alt="UseCaseDiagram" src="https://github.com/user-attachments/assets/936ade89-5987-4f2c-9ad3-288ce64204b5" />
