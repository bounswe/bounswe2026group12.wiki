<img width="100%" height="auto" alt="sequence_diagram_scenario_9" src="https://github.com/user-attachments/assets/de4e253a-a4bf-4fff-8a0f-0f34b211a70e" />

## Notes

### Actors and Components:

* **Content Creator**: Authenticated user who previously published a recipe and wants to edit it
* **Frontend (UI)**: Application interface including the recipe feed, three-dot context menu, and edit form
* **AuthService**: Handles session verification and ownership authorization before allowing edit access
* **RecipeController**: Orchestrates the edit lifecycle — loading, field updates, draft saving, and republishing
* **Recipe**: Core domain entity holding publication state (`isPublished`, `isDraft`, `updatedAt`)
* **RecipeStructure**: Holds the auto-parsed structured fields (`parsedIngredients`, `parsedSteps`, `parsedTitle`) and tracks who last edited them
* **NotificationService**: Dispatches a `RECIPE_UPDATED` notification upon successful republishing

### Key Requirements Covered:

* ✅ **3.1.1**: Authentication and ownership are enforced before any edit operation is permitted
* ✅ **3.2.1**: Recipe creator has full control over the structure and content of their own recipe
* ✅ **3.6.3**: Structured fields parsed from free-text (`parsedIngredients`, `parsedSteps`, `parsedTitle`) are pre-filled in the edit form and can be corrected individually
* ✅ **3.6.6**: Required fields are validated before `republish()` proceeds; missing fields produce a `422` error with inline highlighting
* ✅ **3.6.7**: On successful republishing, `isPublished = true` and `updatedAt` is set, making the updated recipe publicly visible
* ✅ **FR-8.10**: Post-publish editing is supported as a post-success action (edit after sharing)
* ✅ **4.3.1 & 4.3.2**: Recipe identity and referential integrity are preserved throughout the edit; only structured fields change, the recipe `id` and linked stories remain intact