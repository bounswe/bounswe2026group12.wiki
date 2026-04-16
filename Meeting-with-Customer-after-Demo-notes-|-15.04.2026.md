**Date:** 15th April 2026

### Participants
* [x] Mustafa Ocak
* [x] Emirhan Şimşek
* [x] Ahmet Akdağ
* [x] Uygar Apan
* [x] Mustafa Çağan İslam
* [x] Ufuk Altunbulak
* [x] Eren Can Özkaya
* [x] Dağlar Tekşen
* [ ] Ahmet Ayberk Durak

---

### Agenda
1. **Topic 1:** Core Product Direction: Culture and Heritage
2. **Topic 2:** Onboarding, Personalization, and Filtering
3. **Topic 3:** Map View, Discoverability, and Alternative Explore Flows
4. **Topic 4:** Content Richness, Mock Data, and Cultural Modeling
5. **Topic 5:** Functional / Technical Issues and Product Improvements
6. **Topic 6:** Scope Realism and Final Milestone Planning

---

### Notes

**Core Product Direction: Culture and Heritage:**  
The main shared value of the platform should be **culture**, with **heritage** positioned as a central product concept. This should be reflected across onboarding, discovery, filtering, and content organization. Cultural elements should not remain superficial; instead, they should shape the product’s identity. The team emphasized the need to represent diverse cultural identities, regional contexts, and event-based heritage connections rather than relying only on static or time-based categorizations.

The team’s proposed direction for the final product includes:
- a personalized onboarding flow where users can select their interests and cultural preferences,
- a **map-based discovery experience** instead of a standard feed,
- an alternative **Explore** section grouped by special occasions such as holidays, seasons, and similar event-based structures,
- and rich filtering across both discovery flows.

It was also discussed that recipes should no longer be the primary element of the product; instead, they should become a supporting content type attached to stories.

**Onboarding and Personalization:**  
Onboarding should collect meaningful user preferences so that stories, recipes, and cultural content can be personalized from the start. Users should be able to express cultural and culinary interests, as well as what they want to avoid. Suggested preference areas include:
- cultures of interest,
- event types such as birth, graduation, funeral, wedding,
- dietary preferences and exclusions,
- and general interest areas.

The feedback on the personalization-oriented onboarding idea was positive. However, it was also noted that the onboarding must produce more **definite answers** and not remain too vague. The team should design onboarding questions in a way that leads to actionable recommendations, especially in cases where the user may not have a strong prior connection to the cultural topic being presented.

**Map View, Discoverability, and Alternative Explore Flows:**  
The role of the map view should be clarified and made purposeful. The answer to replacing the normal feed with a map-based experience was considered mostly a **UX question**, but the key focus should remain on the **heritage element**.

The map should support discovery through:
- geography,
- regional heritage,
- cultural clusters,
- and location-based or contextually relevant stories.

In addition to the map view, an alternative **Explore** section grouped by special occasions was seen as a strong idea. This section could organize content by:
- holidays,
- seasons,
- weddings,
- funerals,
- birthdays,
- and other cultural or social events.

It was also suggested that:
- when an **event** is selected, content can be grouped by **regions**,
- when a **region** is selected, content can be grouped by **events**.

For this Explore structure, an example interaction pattern similar to **Getir** was suggested. A horizontally scrollable and visually strong navigation bar under the search bar could be used to highlight many categories and make discovery easier.

**Domain-Specific Understanding and Smart Filtering:**  
The platform should demonstrate domain-specific understanding rather than relying only on plain keyword matching. Users should not need to type everything manually. The system should understand ingredients, meal types, cultural events, and heritage-related categories.

For example:
- if a user searches for an ingredient such as *kabak*, the system should return both direct and related results,
- if a user searches for *Balkan wedding dishes*, the system should understand both the regional/cultural context and the event context, then combine them meaningfully.

This kind of result should come from metadata or a structured domain-aware system rather than only free-text search.  
It was also noted that:
- if the user is looking for a cultural event, the system should surface an appropriate feed for that,
- if the user is looking for another type of post or content, the system should provide a different but relevant feed.

The team agreed that the system must know domain-specific concepts and relationships.

**Structured Categorization Beyond Dates:**  
Content should be categorized not only by date, but also by richer dimensions such as:
- events,
- history,
- culture,
- holidays,
- rituals,
- anniversaries,
- and special occasions.

Examples mentioned included weddings, holidays, mourning traditions, graduation, birth-related traditions, and other culturally significant moments. These should be tied directly back to heritage and should be discoverable through clicks and structured selections, not only through text search.

**Richer Content and More Realistic Data:**  
Recipe and story content should be richer and more complete. Stories in the new Explore areas should remain similar to the previous story structure, but they should be enhanced with richer **visual and audio content**.

A major recurring point was that **mock data is extremely important**. The product’s diversity, realism, and credibility will depend heavily on the quality of the data used in demos and evaluation.

Key points raised:
- mock data must be realistic,
- fake data is **not acceptable**,
- the platform must be filled with rich, believable, culturally grounded content,
- if there is not enough relevant content, especially for special event-based feeds, the feature can fail badly.

The team emphasized that diversity will mainly come from the quality and breadth of the data itself.

**Inclusive and Flexible Cultural Modeling:**  
The platform should support a broad and inclusive cultural structure. Examples mentioned included Turkish, Spanish, Iberian, Azerbaijani, and Arab cultures, along with culturally specific event types such as weddings in different traditions. The goal is to allow flexible combinations across:
- culture,
- geography,
- event type,
- and food-related characteristics.

This means cultural identity should not be modeled in a rigid way, but rather through intersecting structures that allow region-based and event-based grouping.

**Search and Filter UX:**  
Filtering should be more structured and easier to use. Users should be able to choose from predefined options instead of typing everything manually.

Example filters mentioned included:
- regional filters,
- event-based filters,
- ingredient-based preferences,
- culture-based filters,
- dietary preferences,
- and user-specific personalization filters.

Both the map-based discovery and the event-based Explore view should support many filters, including regional and preference-based ones. Users should be able to discover things beyond text, such as clicking directly into an event like a wedding and exploring related content from there.

**Mobile / Interface Structure:**  
The interface should support better discovery and visibility. One suggested structure was:
- a search bar at the top,
- a scrollable and attention-grabbing navigation bar underneath,
- many categories,
- and feed sections organized by topic.

This aligns with the suggestion to use a stronger category-first structure rather than relying only on traditional linear feed browsing.

**Profile and Story Interaction Issues:**  
A specific usability issue was identified: on the web version, users currently cannot click on the profile from a recipe post. This should be fixed, as profile access supports engagement and trust.

**Functional and Technical Fixes:**  
Several direct product and technical issues were noted:
- authentication has issues,
- state management has issues,
- login flows are not fully reliable,
- profile access from posts/stories should be enabled.

In addition, technical gaps in the current project setup were noted:
- there is no released MVP build yet,
- there is no Docker Compose file.

**Scope Realism and Final Milestone Planning:**  
The team also noted that the final milestone should be planned realistically. Before committing to all proposed features, the team should evaluate:
- how much time is left,
- which features are realistically implementable,
- and how much of the proposed scope can be completed to a good standard.

This should directly shape the final milestone plan.

---

### Action Items & Assignees
* [ ] **Task:** Design a more definite and actionable onboarding flow for personalization | **Assignee:** Product / Frontend Team
* [ ] **Task:** Collect culture, event, and preference-related onboarding inputs from users | **Assignee:** Product Team
* [ ] **Task:** Clarify and improve the role of the map view in discovery | **Assignee:** Product / UX Team
* [ ] **Task:** Design an alternative Explore section grouped by special occasions such as holidays and seasons | **Assignee:** Product / Frontend Team
* [ ] **Task:** Add rich filters for both map-based and event-based discovery flows | **Assignee:** Frontend / Backend Team
* [ ] **Task:** Build structured filters for ingredients, meal types, events, and cultural contexts | **Assignee:** Frontend / Backend Team
* [ ] **Task:** Improve domain-specific search understanding and semantic matching | **Assignee:** Backend Team
* [ ] **Task:** Support metadata-based discovery for searches such as “Balkan wedding dishes” | **Assignee:** Backend / Content Team
* [ ] **Task:** Organize content by events, culture, holidays, and traditions rather than only by date | **Assignee:** Backend / Content Team
* [ ] **Task:** Reposition recipes as supporting content attached to stories rather than the core element | **Assignee:** Product Team
* [ ] **Task:** Enrich stories with stronger visual and audio content | **Assignee:** Frontend / Content Team
* [ ] **Task:** Replace weak mock data with realistic, diverse, and culturally grounded content | **Assignee:** All members
* [ ] **Task:** Fix authentication and state management issues | **Assignee:** Backend Team
* [ ] **Task:** Enable profile navigation from recipe/story posts on web | **Assignee:** Frontend Team
* [ ] **Task:** Prepare MVP release output | **Assignee:** DevOps / All members
* [ ] **Task:** Add Docker Compose configuration | **Assignee:** DevOps Team
* [ ] **Task:** Reassess final milestone scope based on remaining time and implementation realism | **Assignee:** All members