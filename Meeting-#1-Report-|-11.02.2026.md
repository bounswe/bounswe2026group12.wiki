📅 **Date:** 18th February 2026  
⏰ **Time:** 20:30  
📍 **Location:** Remote on Zoom 💻  
⏳ **Duration:** 30 minutes  

### Participants
* [ ] Mustafa Ocak
* [ ] Ahmet Akdağ
* [ ] Uygar Apan
* [ ] Ege Uslu
* [ ] Mustafa Çağan İslam
* [ ] Ufuk Altunbulak
* [ ] Eren Can Özkaya

---

### Agenda
1. **Topic 1:** Team members' introduction to each other
2. **Topic 2:** Preparations before the first lab

---

### Notes

## TA Notes (Design Clarifications)

### Free Text → Structured Recipe Data

#### Must-have
- **Structured recipe data is mandatory.**
  - Users may input recipe instructions as free text, but the system must store the recipe in a **structured representation** (e.g., ingredients list, quantities, steps, time, region, tags).

#### Real-time vs Batch Conversion
- The system does **not** need to guarantee whether conversion happens:
  - **as the user types** (real-time NLP), or
  - **after submission** (batch processing).
- From the user’s perspective, the requirement is:
  - Free-text input must be **reliably converted** into structured form at some point, and
  - the result must be **viewable/editable**.

#### Error Handling & User Intervention
- When the system mis-parses or mis-structures content, users should be able to intervene:
  - **Editing feature (preferred):** user can directly edit the structured fields (ingredients, quantities, steps, tags, etc.).
  - **Reporting feature (also required / acceptable alternative):**
    - A **Report** button should exist for recipes (and potentially stories).
    - The report form should include:
      1. **Reason for reporting**
      2. **Type of error** (e.g., ingredient parsing, measurement, step segmentation, categorization, language)
      3. **Proposed correction** (what the user thinks the correct structured data should be)

---

### Search & Discoverability

#### Must-have
- Users should be able to **find recipes via search**.
- Search should support at least **basic filters** (and be extensible).

#### “Find Similar” / Quick Actions (Usability)
- If a user likes a recipe, they should be able to:
  - **like/save** it easily
  - **find similar recipes** easily
  - optionally **find cooks** who produce similar recipes/styles

---

### Ingredient Ontology & Categorization

#### Baseline
- The system should support **ingredient normalization** (e.g., “tomato” vs “tomatoes”) where possible.

#### Decision Direction
- Using strictly standard culinary terms is acceptable, but:
  - A **custom hierarchy / categorization** is considered a **plus**.
  - **“Signature touch” categorization** (meaningful, useful groupings) is preferred over a rigid generic taxonomy.

**Examples of “signature touch” categorization (illustrative):**
- Traditional / modern variants
- Regional styles
- Technique-based grouping
- Cultural context tags

---

### Video Annotation for Technique Marking

#### Not mandatory to decide now
- Whether technique marking is:
  - **automated** (AI detects actions), or
  - **manual** (uploader tags timestamps),
  is an implementation detail and can be postponed.

#### What matters
- Since elders are a core audience, **tagging UX and accessibility** matter.
- If tagging exists, it should be designed so **non-technical users can still benefit** (or avoid needing to tag at all).

---

### Matching & Communication Between Users

#### Status: ambiguous / to be determined
- “Matching” should **not** feel like a dating app / Tinder-like mechanic.
- Main goal: **easy communication** and **finding relevant people/recipes**.

#### What we want
- A user should be able to:
  - find an **experienced cook** easily (discoverability of mentors/experts)
  - connect in a **lightweight** way (messaging, comments, etc.)
  - optionally arrange **meetups** (not a major technical blocker)

#### Interaction mode (not fixed)
- Could be any combination that serves users well:
  - asynchronous chat
  - comments / Q&A under recipes
  - scheduling / meetups (optional)
  - live calls (optional)

---

### Mealtime Stories & Heritage Linking

#### Core direction
- Stories should be visible on the **homepage** (heritage emphasis).
- Stories should be:
  - **standalone content**, and
  - linked **bidirectionally** with recipes:
    - from a **recipe →** go to related story/stories
    - from a **story →** go to related recipe/recipes

#### Discoverability
- Stories should also be **searchable and filterable** (e.g., by region, event/occasion, time period, family origin, etc.).

#### Heritage emphasis requirement
- The platform should explicitly support **“heritage”** as a first-class concept (not just an optional description field).

**Example heritage dimensions:**
- region / origin
- cultural context
- family tradition / occasion
- narrative/story content connected to the dish

---

### Accessibility for Elders

#### Direction
- We should research common barriers elders face in tech usage and reflect it in UI decisions.

#### Likely needs (initial)
- larger readable typography
- high-contrast mode
- simpler flows (fewer steps, clear CTAs)
- optional **audio input** for recipe/story creation (strong candidate)

*(Exact standards can be decided later, but “elder-friendly” design is a requirement.)*

---

### Minimum Definition of a Recipe

#### Start basic
- Keep the minimum viable recipe definition small.
- Even **2 ingredients** can be acceptable for early versions.

#### Measurements
- Classic measurements (oz, g, kg, ml, etc.) should be stored clearly and displayed in **full/consistent** form.
- **Indefinite measurements must be supported:**
  - “a pinch”
  - “a handful”
  - “to taste”  
  These are often preferred by traditional cooks and are part of cultural authenticity.

---

### User Types & Visibility (Guest vs Registered)

#### Must-have
- Users should be able to **browse without registering** (guest mode).

#### Not everything should be visible
- We need to define:
  - what content is **public** (visible to guests),
  - what is **restricted** (requires account),
  - and what actions are restricted (**commenting, saving, messaging**, etc.).

#### Roles (conceptual)
- People who mainly **consume** recipes
- People who mainly **contribute** recipes
- And permutations (**both**)