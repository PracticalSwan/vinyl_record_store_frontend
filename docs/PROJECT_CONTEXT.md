# Frontend Project Context

> **Completed November 2, 2026.** This repository preserves the course source. The former hosted demo and classroom database were retired.

This is the frontend source of truth for the Vinyl Record Store Recommender System.

## Current State

Groovehaus is an implemented Vite 8.1 and React 19.2.7 storefront. It loads the backend's active versioned catalog, nullable/provenance-aware product metadata, structured artwork, and recommendation results; restores signed-cookie authentication; persists authenticated customer state; sends privacy-controlled interaction events; exposes a role-gated administrator workspace with dataset status; and runs a client-only checkout summary through `VITE_API_BASE_URL`.

The historical deployment used a GitHub-linked Netlify storefront and API. Both sites and the classroom database are retired; branch pushes do not restore them.

## Responsibilities

- Render catalog, debounced live search with scoped recent history, independently scrollable filters, product details, recommendations, wishlist, cart, registration, login, protected account, onboarding, and preference screens.
- Render dynamic genre/format facets and safe Unknown/Unavailable states for dataset products; disable purchase when price or stock is unknown without disabling browsing, wishlist, or rating.
- Own responsive layout, accessibility, navigation, URL query state, and API state surfaces.
- Display backend-generated recommendation reasons and shopper-facing labels mapped from the internal mode contract.
- Gate recommendation loading on restored auth, call `/api/recommendations/me` without a client-selected identity, and prevent stale cross-identity responses through subject keys, aborts, and request generations.
- Keep guest wishlist/cart/rating state in versioned `sessionStorage` and authenticated state behind one `StoreProvider` interface.
- Merge guest state only into a brand-new registration. A persisted merge key resumes a failed merge after refresh; existing-account login and ordinary restore discard unrelated guest state.
- Capture bounded pseudonymous analytics with an immediate visible opt-out and recommendation request/list attribution.
- Render artwork through one resilient `ProductImage` state machine. Strict dataset rows use verified local -> proxy -> placeholder; presentation-only supplemental mappings use proxy -> placeholder; unresolved dataset rows use placeholder; legacy/seed remains proxy -> local -> placeholder. The strict 208-file v3 bundle remains source evidence, while 1,124 supplemental mappings bring visible artwork to 1,300/2,259 without Amazon images or exact-pressing claims.
- FFP-07 administrator workspace: a `RequireRole`-guarded `/admin` area (dashboard, product table with soft-delete/restore, create/edit form with optimistic-concurrency conflict re-fetch, import preview/apply, artwork refresh) consumes role-gated `/api/admin/*` routes. FFP-08 checkout: a `/checkout` wizard and `/checkout/complete/:reference` confirmation with `GH-XXXXXXXX` references, sessionStorage persistence, availability blocking, and cart clear on confirm. No real payment or backend order.
- Preference clearing is draft-only. The data router intercepts every dirty SPA/history transition, preserves the pending destination, and provides a focus-contained save/discard/cancel dialog plus a direct back path to `/account`. The flex page shell keeps the footer below short content on every route.

The frontend does not own database access, catalog ingestion/enrichment, API route implementation, scoring algorithms, raw private interaction rows, or offline evaluation.

## Canonical Source

- `src/` is the active application; `code_for_website/` is a retained design-import snapshot only.
- `src/lib/api.js` is the backend boundary.
- `AuthProvider` owns session/auth operations and preferences; `StoreProvider` owns guest/authenticated customer state; `TrackingProvider` owns the usage-data choice; `CatalogProvider` loads shared user recommendations only on Home and Recommendations.
- Route query hooks own fetched catalog/product data.

## Current Limitations

- Preferences are saved and, when the backend's default-off ranking flags are enabled, can participate in preference, behavior, aggregate-popularity, Item-Based CF, and hybrid modes; the disabled path remains deterministic cold-start/fallback ranking. The frontend maps shopper-facing copy through `recommendationPresentation` and exposes the course-method label only for the exact professor-compliant algorithm version.
- User results retain the internal `cold-start`, `preference-profile`, `behavior-profile`, `item-collaborative`, `popularity`, `personalized-hybrid`, `anonymous-fallback`, and restricted `demo-profile` contracts. `weighted-hybrid-v2` means Item-CF actually participated; a no-CF hybrid retains legacy `personalized-hybrid-v1`. Session ownership is real, negative feedback is exact-item-only, and no quality claim is made.
- Guest state ends with the tab by design. Existing-account login never imports guest state.
- Checkout is a client-only checkout summary: no real payment, no backend order, and sessionStorage-only confirmation persistence. The administrator workspace requires the MongoDB catalog source for writes; in seed-catalog mode, admin reads work but create/edit/delete/restore/import/artwork surface a persistence-unavailable error.
- The active MongoDB source contains 2,305 sealed products; the customer presentation overlay suppresses 46 duplicate display rows and exposes 2,259. Admin labels 2,305 as a source count. Dataset-managed rows remain CLI-managed/read-only. The three showcase customers now have canonical synthetic Jazz/Rock/Soul preference, rating, and wishlist state; historical Amazon pseudonyms never reach the client.
- Interaction and recommendation logs use 90-day eventual TTL retention in MongoDB mode; seed mode does not persist recommendation request logs.
- PERS-00 through PERS-09 / FFP-09 through FFP-14 are complete; PERS-04 through PERS-08 remain behind default-off backend flags and no quality claim is made.
- NEXT-01 through NEXT-05 remain historical approved evidence. The backend historical benchmark measured random, positive-popularity, content, and one observed-only biased-MF candidate; biased MF was negative and remains offline-only. The professor's 2026-09-12 requirement extends MongoDB/v3 Profile C with real `item-cf-v1` Item-Based Collaborative Filtering and `weighted-hybrid-v2`, while preserving the existing preference, behavior, aggregate-popularity, exact-feedback, and tracking boundaries. Committed defaults remain unchanged; see `DEMO_PERSONALIZATION_RUNBOOK.md`.

## Academic Focus

The interface supports decision-making through product metadata, filtering, stock information, ranked suggestions, explanations, and a reconstructable privacy-bounded evidence trail. Behavior tests do not establish recommendation quality. The aggregate historical metrics apply only to the pinned Amazon cohort and do not validate live preference, behavior, or hybrid ranking.

## Update Rule

Update this file when routes, state ownership, tracking/privacy behavior, API dependencies, recommendation presentation, or limitations change.
