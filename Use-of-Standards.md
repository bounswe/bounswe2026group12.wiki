# Use of Standards

This page records web and data standards we deliberately align with in **Genipe** (web + mobile clients against a Django REST API). The goal is interoperability with common tooling, predictable payloads for frontends, and room to grow (search, sharing, SEO) without inventing ad‑hoc formats.

---

## 1. HTTP, HTTPS, and REST-style JSON APIs

**Standard / practice**  
- **HTTP/1.1** semantics (methods, status codes, headers) as defined by **IETF** specifications.  
- **HTTPS** for transport (TLS).  
- **JSON** bodies for most read/write operations (`Content-Type: application/json`), which follows common industry practice and is compatible with **RFC 8259** JSON syntax as used by browsers and mobile runtimes.

**Why we chose it**  
Our stack is a **single HTTP API** (`/api/...`) consumed by the React web app and the Expo mobile app. REST-like resource URLs (e.g. `/api/recipes/`, `/api/stories/`) are what our frameworks and libraries expect; JSON is the lowest-friction format for both clients.

**How it is integrated**  
- Backend: **Django REST Framework** viewsets expose list/detail/create/update endpoints with JSON serializers.  
- Web: **Axios** (or equivalent) calls the API with JSON request/response bodies.  
- Mobile: **`fetch`** with JSON `POST`/`PATCH` where no file is attached.  
- Errors map to HTTP status codes (4xx validation, 401 auth) so clients can branch without custom error protocols.

---

## 2. JWT bearer authentication

**Standard**  
**JSON Web Token (JWT)** — **RFC 7519** (plus JWS signing in practice). Access tokens are sent as **`Authorization: Bearer <token>`** on protected requests.

**Why we chose it**  
Stateless auth fits a **separate SPA / mobile client** talking to the same API. It matches what Expo and browser clients handle well (store token, attach header) and is what our backend already exposes for login/register flows.

**How it is integrated**  
- After `POST /api/auth/login/` (or register), the client stores **`access`** and sends it on subsequent requests.  
- Public routes (e.g. published recipe/story lists) stay readable **without** a token; author-only actions require a valid JWT.  
- Invalid/expired tokens surface as **401** with a clear message so clients can force re-login (we learned this matters in practice on mobile).

---

## 3. Multipart form data for file uploads

**Standard**  
**multipart/form-data** — **RFC 7578** (multipart), commonly used with **HTML file inputs** and mobile `FormData` for binary fields.

**Why we chose it**  
Django represents **images and videos** as `FileField` / `ImageField`. Uploading those as raw JSON is not practical. Multipart is the supported path in DRF when parsers include `MultiPartParser`.

**How it is integrated**  
- **Recipes**: create/update metadata as JSON where possible; **image** (`Recipe.image`) and **video** (`Recipe.video`) are sent as multipart file parts on `PATCH` (and similarly after create when needed).  
- **Stories**: **`image`** on `Story` is updated via multipart `PATCH` after JSON create, mirroring the pattern we use for recipe media.  
- Mobile: React Native **`FormData`** with `{ uri, name, type }` objects for files; web uses `FormData` from the browser for the same fields.

---

## 4. ISO 8601 / RFC 3339 timestamps in API JSON

**Standard**  
Date-time strings in responses follow **ISO 8601** conventions; in HTTP JSON APIs this is often profiled as **RFC 3339**-style strings (e.g. `2026-04-07T19:43:32Z`).

**Why we chose it**  
Parsing one universal string format in **JavaScript** (`Date.parse`) and in **Python** (`datetime.fromisoformat` / DRF serializers) avoids locale bugs and timezone ambiguity compared to ad-hoc formats.

**How it is integrated**  
- Django REST Framework serializes `DateTimeField` values into ISO-like strings in JSON responses.  
- Clients display or sort by time without custom parsers.  
- If we add caching or ETags later, stable datetime strings help with invalidation and logging.

---

## 5. Schema.org (Recipe / Article) and JSON-LD (optional, web-facing)

**Standard**  
**Schema.org** vocabulary, often published as **JSON-LD** (`<script type="application/ld+json">`) per **W3C JSON-LD 1.1** and **Schema.org** definitions (e.g. **`Recipe`**, **`Article`** for stories).

**Why we chose it**  
We already expose **structured recipe and story content** (title, description/body, author, media). Schema.org is what **search engines and social previews** understand. JSON-LD keeps markup out of the main HTML flow and is easy to generate from the same objects we render on `RecipeDetailPage` / story pages.

**How it is integrated (plan)**  
- **Recipes**: emit a `Recipe` JSON-LD block on the public recipe detail route: `name`, `description`, `image`, `author`, `datePublished` (from API), `recipeIngredient` where data exists.  
- **Stories**: emit `Article` (or `BlogPosting`) with `headline`, `image`, `author`, `datePublished`, `articleBody` (trimmed if needed).  
- Validate with **Google Rich Results Test** / Schema.org validator during milestone reviews.  
- No change required to the **REST JSON** contract for mobile; JSON-LD is an **additional** representation for HTML consumers.

---

## 6. Semantic HTML and accessible UI (WCAG-oriented)

**Standard / guidance**  
- **W3C HTML Living Standard** — semantic elements (`<main>`, headings, lists).  
- **WAI-ARIA** authoring practices where components are custom (dialogs, tabs).  
- **WCAG 2.x** principles (perceivable, operable, understandable, robust) as the bar for course deliverables.

**Why we chose it**  
Beyond “looking correct,” semantic structure improves **keyboard navigation**, **screen reader** support, and future styling. It also matches instructor expectations for professional web work.

**How it is integrated**  
- Page landmarks and heading hierarchy on list/detail pages.  
- Form labels tied to inputs on recipe/story forms.  
- Mobile: React Native **`accessibilityRole`**, **`accessibilityLabel`**, and visible error text tied to fields (same intent as ARIA labels on web).

---

## 7. OpenAPI description of the HTTP API (recommended follow-up)

**Standard**  
**OpenAPI Specification** (v3.x) — machine-readable HTTP API description.

**Why we chose it**  
DRF can expose or generate a schema; OpenAPI lets us **document endpoints once** and (optionally) generate client stubs or feed Postman/Insomnia for demos and grading.

**How it is integrated (plan)**  
- Enable **drf-spectacular** (or DRF’s built-in schema) on the backend and publish `/api/schema/` (or static `openapi.yaml` in the repo).  
- Link the schema from the wiki and milestone README so reviewers see **paths, request bodies, and auth** in one place.

---

## 8. API Pagination Strategy (Cursor-based)

**Standard**
**Cursor Pagination mechanism.**

**Why we chose it**
As the lists of Recipes and Stories grow, pagination becomes mandatory. Specifically for mobile applications utilizing infinite scrolling, cursor-based pagination offers superior performance and prevents data duplication/skipping compared to traditional offset-based methods.

**How it is integrated**

Django REST Framework's CursorPagination is established as the default pagination class for our list viewsets.

API responses include structured next and previous URL links, allowing clients to seamlessly fetch sequential data without calculating page offsets.

---

**9. Modern Media Formats and Optimization**

**Standard**
**Modern image compression formats like WebP or AVIF.**

**Why we chose it**
Following the multipart file uploads (mentioned in item 3), it is crucial to dictate how these files are served back to the clients. Delivering assets in WebP/AVIF formats significantly reduces payload sizes, drastically improving response times and adhering to modern web performance standards.

**How it is integrated**

Uploaded media files are processed (either via backend utilities like Pillow or a dedicated CDN) and converted into optimized formats.

Clients receive these fast-loading formats, reducing bandwidth consumption while maintaining visual fidelity across web and mobile.

## Summary

| Area | Standard / practice | Role in Genipe |
|------|---------------------|----------------|
| Transport & data | HTTP(S) + JSON | Default API contract for web + mobile |
| Auth | JWT (RFC 7519) | Bearer token for protected actions |
| Files | multipart/form-data | Recipe image/video, story image |
| Time | ISO 8601 / RFC 3339 style | Datetimes in JSON |
| Discoverability | Schema.org + JSON-LD | Planned for public HTML pages |
| UX / a11y | Semantic HTML + WCAG/ARIA | Web forms and layout; RN a11y props |
| Docs | OpenAPI | Planned API documentation |
| Pagination | Cursor-based Pagination | Consistent, performant infinite scrolling for lists
| Media | WebP / AVIF | Optimized asset delivery for improved load times



This set is **directly tied** to how we already communicate (JSON + JWT + multipart) and where we are heading (structured data for recipes/stories, documented API surface).
