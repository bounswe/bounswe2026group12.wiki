# Requirements (Draft)

# 📋 Software Requirements Specification (SRS)

**Project:** Cross-Generational Recipe & Food Heritage Platform
**Version:** 1.0
**Date:** 2026-02-19

---

## 1. Introduction
**Purpose:** To build a platform that preserves culinary heritage by connecting elder cooks with learners through structured recipes, video stories, and cultural context.
**Scope:** The platform will provide web-based access for users to browse, upload, and interact with culturally significant recipes and stories.

---

## 2. User Personas
These requirements were obtained from the elicitation questions asked to customers and scenarios 1 to 4 that were crucial in describing what the user interface should be able to do. These scenarios (user personas) were mostly cooking enthusiasts. Some are university students and eager to learn also the cultural background of the food. 

---

## 3. Functional Requirements

### 3.1 Authentication & Profiles
| ID | Requirement |
|----|-------------|
| 3.0.1 | System shall allow guests to browse the platform without requiring authentication.
| 3.0.2 | System shall allow users to register and log in to the platform.
| 3.1.1 | System shall require authentication before allowing access to post and message functionality. |
| 3.1.2 | Unauthenticated users shall be redirected to the login/register page when accessing protected features (e.g., message, story creation). |
| 3.1.3 | System shall allow authenticated users to create posts. |
| 3.1.4 | System shall allow guest users to browse stories, recipes and use search functionality. |

### 3.2 Recipe Management
| ID | Requirement |
|----|-------------|
| 3.2.1 | Recipe creators shall have the option to enable or disable the Q&A section on their individual recipes. |
| 3.2.2 | The system shall render the three-dot options menu **only** on recipe cards that belong to the currently logged-in user; the menu shall not appear on recipes authored by other users. |
| 3.2.3 | The three-dot options menu on the author's own recipe cards shall include an "Edit" action; this action shall not be exposed on any recipe card the user did not author. |
| 3.2.4 | The system shall open a Recipe Edit Page pre-populated with all existing recipe data (title, description, and ingredients with amounts and units) when the Edit action is triggered. |
| 3.2.5 | The system shall persist all changes made on the Recipe Edit Page and immediately update the public-facing recipe detail page upon successful save. |
| 3.2.6 | The system shall display a confirmation notification to the user after a successful recipe update. |
| 3.2.7 | The system shall allow the author to add new ingredients to a recipe by selecting from the predefined Ingredient database via a dropdown. |
| 3.2.8 | The system shall validate that the entered ingredient amount is a positive number before the ingredient row is accepted. |
| 3.2.9 | The system shall allow the author to select a unit for each ingredient from the predefined Unit database via a dropdown. |
| 3.2.10 | The system shall allow the author to update the recipe's free-text description field directly on the Recipe Edit Page. |
| 3.2.11 | The system shall validate all required recipe fields (title, at least one ingredient, description) before allowing the update to be saved. |

### 3.3 Search & Discovery
| ID | Requirement |
|----|-------------|
| 3.3.1 | System shall provide a search bar accessible from the home page. |
| 3.3.2 | System shall provide a region filter option within or alongside the search bar. |
| 3.3.3 | System shall allow users to select a region from a predefined list of regions. |
| 3.3.4 | System shall return recipes and stories matching the selected region filter. |
| 3.3.5 | Search results shall be displayed as a list showing recipe/story title, thumbnail, and region tag. |
| 3.3.6 | System shall display an appropriate message when no results match the selected region. |
| 3.3.7 | System shall allow users to click on a result to navigate to the corresponding recipe or story detail page. |
| 3.3.8 | When no results are found, system shall allow the user to adjust the filter and search again. |
| 3.3.9 | When creating a story, system shall allow users to search existing recipes, select a recipe, and store the selected recipe ID. |

### 3.4 Social & Interaction
| ID | Requirement |
|----|-------------|
| 3.4.1 | User shall be able to post questions or comments directly on a recipe page. |
| 3.4.2 | System shall notify the recipe creator when a new question is posted on their recipe. |
| 3.4.3 | System shall notify the user via push/in-app notifications when their question receives a reply. |
| 3.4.4 | User shall be able to upvote or mark a reply as "Helpful". |
| 3.4.5 | User shall be able to contact the owner of a recipe (a Cook) via a dedicated button in a recipe's page. |
| 3.4.6 | User shall be able to decide whether they can be contacted from their recipes by other users, letting others message them or not. | |

### 3.5 Stories
| ID | Requirement |
|----|-------------|
| 3.5.1 | Stories shall include title and body texts. |
| 3.5.2 | Stories may include linked recipes. |
| 3.5.3 | System shall validate that required fields are filled before allowing publishing of a story. |
| 3.5.4 | On successful publishing attempt, the story shall become publicly visible. |
| 3.5.5 | Story detail page shall display the linked recipe preview. |
| 3.5.6 | Clicking the linked recipe shall navigate to the recipe detail page. |

### 3.6 Recipes
| ID | Requirement |
|----|-------------|
| 3.6.1 | System shall allow authenticated users to upload recipes (e.g., with video and/or description). |
| 3.6.2 | Recipes shall support video upload and playback (e.g., demonstration of cooking technique). |
| 3.6.3 | Recipes shall support a free-text description field; system shall support parsing and normalization of free-text into structured data where applicable. |
| 3.6.4 | System shall support ingredient substitution suggestions (e.g., alternatives or hierarchy) where applicable. |
| 3.6.5 | System shall support unit conversion for recipe ingredients (e.g., diverse measurement systems). |
| 3.6.6 | System shall validate required recipe fields (e.g., title, video or description, ingredients) before allowing publishing. |
| 3.6.7 | On successful publishing, the recipe shall become visible according to platform rules (e.g., public or pending review). |
| 3.6.8 | Recipe detail page shall display video, description, and ingredients (and linked story if present from 3.5). |
| 3.6.9 | System shall maintain a hierarchy of ingredients based on flavor, texture, and chemical properties. |
| 3.6.10 | System shall automatically suggest alternative ingredients when a user requests a substitution for an unavailable item. |
| 3.6.11 | System shall categorize and label substitutions by type (e.g., "Flavor Match" or "Texture Match"). |
| 3.6.12 | System shall support dynamic unit conversion between traditional/informal units (e.g., cups, pinches, spoons) and standard metric/imperial units. |
| 3.6.13 | System shall execute ingredient-specific conversions (e.g., a "cup" of flour has a different metric weight than a "cup" of lentils). |
| 3.6.14 | System shall allow users to toggle between original and converted measurement units on the recipe page. |
| 3.6.15 | System shall allow users to "check off" available ingredients to isolate what needs to be substituted. |
| 3.6.16 | System shall update the user's shopping list dynamically based on the selected ingredient substitutes. |


### 3.7 Ingredient & Unit Database
| ID | Requirement |
|---|---|
| 3.7.1 | The system shall maintain a predefined ingredient database used to populate ingredient selection dropdowns across all recipe creation and editing flows. |
| 3.7.2 | The system shall maintain a predefined Unit database as a **flat, independent list** (not scoped per ingredient), used to populate unit selection dropdowns during ingredient entry. |
| 3.7.3 | During recipe creation and editing, the system shall provide an ingredient selection dropdown populated from the predefined ingredient database. |
| 3.7.4 | If a user cannot find a desired ingredient in the dropdown, the system shall allow the user to submit it as a new ingredient to the database directly from the selection screen. |
| 3.7.5 | If a user cannot find a desired unit in the dropdown, the system shall allow the user to submit it as a new unit to the database directly from the selection screen. |
| 3.7.6 | The system shall validate that the ingredient amount entered by the user is a positive number before saving the ingredient entry. |

---

## 4. Non-Functional Requirements

### 4.1 Accessibility
| ID | Requirement |
|----|-------------|
| 4.1.1 | System shall support readable font sizes and sufficient color contrast. |
| 4.1.2 | System shall support keyboard navigation for major interactions. |
| 4.1.3 | The recipe edit flow shall use large touch targets, clearly labelled dropdowns, plain-language prompts, and minimal required steps to remain accessible to elderly users. |

### 4.2 Performance
| ID | Requirement |
|----|-------------|
| 4.2.1 | Search results shall load within an acceptable response time (e.g., ≤ 2 seconds under normal load). |
| 4.2.2 | Ingredient and unit dropdown lists shall populate within an acceptable response time (e.g., ≤ 1 second under normal load). |
| 4.2.3 | Save/update operations for an edited recipe shall complete within an acceptable response time (e.g., ≤ 2 seconds under normal load). |

### 4.3 Data Integrity
| ID | Requirement |
|----|-------------|
| 4.3.1 | System shall ensure that each recipe and story has a unique identifier. |
| 4.3.2 | System shall maintain referential integrity between recipes and linked stories. |

## 4.4 Security & Data Governance
| ID | Requirement |
|---|---|
| 4.4.1 | Edit actions shall be enforced server-side; the UI restriction of hiding the three-dot menu and Edit action for non-authors is a convenience measure, not the sole security control. |
| 4.4.2 | New ingredients and units submitted by users during editing shall be flagged for moderator review before becoming active in the predefined database. |
| 4.4.3 | The system shall preserve a draft of in-progress edits if a save attempt fails or the user navigates away mid-edit, and shall offer to restore it on return. |

---


