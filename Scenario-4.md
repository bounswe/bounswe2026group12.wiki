## User Profile
User is a food enthusiast who researches background stories of different foods and wants to share a story while linking an already uploaded related recipe.

## Goals
Create a Story Post and Link an Existing Recipe

## Pre-Conditions
User is already registered to the system.

## Main Flow

1. User is on the Home Page.
2. User clicks the “Share” button.
3. Application opens share page offering "Story" and "Recipe" options.
4. Users clicks "Story" button in share page.
5. Application shows the draft state of the Story Creation screen.
6. User fills in the Title and Body text fields.
7. User clicks the “Link a Recipe” button.
8. Application shows a recipe preview area listing: Recipe titles and Recipe images
9. User selects the desired recipe and links it to the story.
10. User clicks the “Publish Story” button.

## Criteria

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

## Mock-up
<img width="417" height="796" alt="Screenshot 2026-02-19 at 13 59 57" src="https://github.com/user-attachments/assets/eeaa8d38-d8dd-482e-96b3-719152030455" />
<img width="408" height="784" alt="Screenshot 2026-02-19 at 14 00 03" src="https://github.com/user-attachments/assets/7f2e16da-ab75-408d-beff-aca69e36ad55" />

<img width="436" height="779" alt="Screenshot 2026-02-19 at 14 00 10" src="https://github.com/user-attachments/assets/e4799b87-908b-4b9f-ae6d-c268e3dfcbd0" />
<img width="396" height="776" alt="Screenshot 2026-02-19 at 14 00 17" src="https://github.com/user-attachments/assets/ef7c673f-d795-4f89-891d-457b78d89f7e" />


<img width="401" height="783" alt="Screenshot 2026-02-19 at 14 00 23" src="https://github.com/user-attachments/assets/83075c2a-f0b0-4431-9ba2-b4a1c4732f02" />
<img width="400" height="791" alt="Screenshot 2026-02-19 at 14 00 30" src="https://github.com/user-attachments/assets/0d1ed316-3103-437a-bd3d-07e5cd5b4cc9" />
