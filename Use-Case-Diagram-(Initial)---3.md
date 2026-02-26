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

<img width="1708" height="258" alt="UseCaseDiagram (1)" src="https://github.com/user-attachments/assets/5e0d0bf3-292c-4b05-b647-4d95273c8474" />


* Disclaimer: The arrow directions can be reversed due to get a better graph replacement.
