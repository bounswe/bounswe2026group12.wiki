# Initial User Scenarios

---

## Scenario 1 | Guest (Surf and Restricted Usage)

**Background:**  
User is a food enthusiast browsing the web for regional food history.

**Flow:**  
They land on the platform → watch a public video → prompted to sign up to comment.

---

## Scenario 2 | Student Learner (Substitution Logic)

**Background:**  
User is a college student who misses home-cooked meals and wants to make lentil soup but they are missing standard ingredients.

**Flow:**  
They enter the platform → register & log in → search for the soup → see the ingredients and their substitutions.

---

## Scenario 3 | Student Learner (Commenting Logic)

**Background:**  
User is a college student who loves trying new recipes and is social enough to leave comments.

**Flow:**  
They enter the platform → register & log in → watch a recipe → try it themselves → leave a comment on the recipe post.

---

## Scenario 4 | Student Learner (Connecting with the Cook Logic)

**Background:**  
User is a college student who likes to learn about cooking techniques.

**Flow:**  
They enter the platform → register & log in → watch a recipe → have questions about the cooking techniques → contact the cook.

---

## Scenario 5 | Student Researcher (Search by Region, Filtering Logic)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about food traditions across regions.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by preferred region → platform lists the recipes and stories belonging to that region.

---

## Scenario 6 | Student Researcher (Search by Ingredients, Filtering Logic)

**Background:**  
User is a food enthusiast, a researcher, or a rookie cook researching what they can do with their ingredients.

**Flow:**  
They enter the platform → register & log in → use the search bar and filter by ingredients → platform lists the recipes and stories containing that ingredient.

---

## Scenario 7 | Student Researcher (Search a Story, Navigate to Related Recipe)

**Background:**  
User is a food enthusiast or a researcher who likes to learn about the background stories of different foods.

**Flow:**  
They enter the platform → register & log in → browse their story feed → click on a story → read the story and view a link to a related recipe → click the link → get navigated to that recipe’s post.

---

## Scenario 8 | Content Creator (Post a Recipe Video + Free Text Description)

**Background:**  
User is an elderly lady wanting to share her dessert recipe.

**Flow:**  
They enter the platform → click on “I want to share a recipe” button → register & log in → upload their video → edit the description freely → post their recipe.

---

## Scenario 9 | Content Creator (Edit the Recipe After Sharing)

**Background:**  
User is an elderly lady who shared her recipe but noticed a mistake in the automated structuring logic and wants to edit the post.

**Flow:**  
They click on the three dots on their shared post → click edit → change the structure as they like → update their post.

---

## Scenario 10 | Create a Story and Link an Existing Recipe

**Background:**  
User is a food enthusiast who researches background stories of different foods and wants to share a story while linking an already uploaded related recipe.

**Actor:** 
Authenticated User

**Goal:** 
Create a Story Post and Link an Existing Recipe

**Pre-conditions:**
- User is signed up for the platform.
- User is logged in.

**Scenario Flow:**

1. User is on the **Home Page**.
2. User clicks the **“Share a Story”** button.
3. Application shows the **draft state** of the Story Creation screen.
4. User fills in the **Title** and **Body** text fields.
5. User clicks the **“Link a Recipe”** button.
6. Application shows a **recipe preview area** listing:
   - Recipe titles
   - Recipe images
7. User selects the desired recipe and links it to the story.
8. User clicks the **“Publish Story”** button.

**Related Requirements:**

1. Authentication & Access Control
- **1.1** System shall allow authenticated users to create story posts.  
- **1.2** Unauthenticated users shall be redirected to the login/register page before accessing story creation.

2. Story Content Requirements
- **2.1** Stories shall include title and body texts. 
- **2.2** Stories may include linked recipes.

3. Recipe Linking Requirements

- **3.1** System shall allow users to search existing recipes when creating a story.
- **3.2** System shall allow users to select a recipe.
- **3.3** System shall store the selected recipe ID.

4. Publishing Requirements

- **4.1** System shall validate that required fields are filled before allowing publishing of a story.
- **4.2** On successful publishing attempt, the story shall become publicly visible.

5. Navigation & Display Requirements

- **5.1** Story detail page shall display the linked recipe preview.
- **5.2** Clicking the linked recipe shall navigate to the recipe detail page.

