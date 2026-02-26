Use Case Diagram (Initial) - 4 image will be inserted here.

Assumptions

* User is already registered and logged in, as stated in the preconditions.

* “Access Home Page” is the single entry point for initiating the story creation process.

* Story creation and publishing are modeled under one main use case: “Share a Story”.

* Recipe linking is modeled as an included use case under story creation, since it is an optional but supported feature.

* Searching and selecting an existing recipe are treated as part of the Link Existing Recipe use case.

* Validation of required fields (Title & Body) is assumed to occur automatically when the user clicks Publish Story.

* Story becomes publicly visible after successful validation and publishing.

Ambiguities

* It is unclear whether recipe search is keyword-based, filter-based, or only preview-based. The scenario mentions a preview list, while the criteria mention search capability.

* It is not explicitly stated whether linking a recipe is mandatory or optional. Based on criteria (2.2), it is assumed to be optional.

* The draft-saving behavior (auto-save, manual save, or no save) is not specified.

* Error handling details (e.g., what exact message appears if validation fails) are not defined.

* Internal components such as database storage, validation logic, and routing/navigation logic are system internals and therefore not modeled as separate actors.

Issues to be considered for merging with other use case diagrams

* The relationship between Story and Recipe (linking vs referencing vs embedding) should be designed considering all diagrams.

* Optional behavior (publishing without linking a recipe) should be consistently modeled considering all diagrams.

<img width="1725" height="300" alt="image" src="https://github.com/user-attachments/assets/287d6f32-5838-4c74-9a70-4b814e2ad07e" />
