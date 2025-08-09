
---

## 🔌 API-Endpoints.md
```markdown
# 🔌 API Endpoints

Base URL: `http://localhost:8000`

## CSRF / Health
- `GET /hello/world` → sets `XSRF-TOKEN`, returns text
- `GET /api/csrf/restore` → `{ "XSRF-Token": "<token>" }`

## Auth
- `POST /api/users` — Sign up
  - body: `{ username, email, password, firstName?, lastName? }`
- `POST /api/session` — Login
  - body: `{ credential, password }` (`credential` can be username or email)
- `DELETE /api/session` — Logout
- `GET /api/session` — Restore session (returns current user or null)

## Categories
- `GET /api/categories` — List all
- `POST /api/categories` — Create (auth, optional admin in future)
- `PUT /api/categories/:id` — Update (auth)
- `DELETE /api/categories/:id` — Delete (auth)

## Items (any logged-in user can post)
- `GET /api/items` — List with filters
  - query: `q` (text), `categoryId`, `minPrice`, `maxPrice`, `page`, `size`
- `GET /api/items/:id` — Details
- `POST /api/items` — Create (auth)
  - body: `{ name, description?, price, quantity, categoryId?, imageUrl? }`
- `PUT /api/items/:id` — Update (auth, **owner-only**)
- `DELETE /api/items/:id` — Delete (auth, **owner-only**)

## Reviews
- `GET /api/items/:id/reviews`
- `POST /api/items/:id/reviews` (auth; 1 per user per item)
  - body: `{ rating (1–5), comment? }`
- `PUT /api/reviews/:reviewId` (auth, author-only)
- `DELETE /api/reviews/:reviewId` (auth, author-only)

## Wishlist
- `GET /api/wishlist` (auth) — User’s wishlist
- `POST /api/wishlist` (auth)
  - body: `{ itemId }` (unique per user)
- `DELETE /api/wishlist/:itemId` (auth)

## Cart
- `GET /api/cart` (auth)
- `POST /api/cart` (auth) — upsert by (`userId`,`itemId`)
  - body: `{ itemId, quantity }`
- `PUT /api/cart/:itemId` (auth) — update quantity
  - body: `{ quantity }`
- `DELETE /api/cart/:itemId` (auth)

### Auth rules summary
- **Anyone**: browse `GET /api/items`, `GET /api/items/:id`, read reviews
- **Logged in**: create items, review, wishlist, cart
- **Owner-only**: edit/delete own items; edit/delete own reviews
