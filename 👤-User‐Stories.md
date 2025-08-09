# 👤 User Stories

## Guests
- As a guest, I can **browse items** so I can explore before signing up.
- As a guest, I can **filter/search** by text, category, and price.
- As a guest, I can **view item details** including reviews.

## Authenticated users
- As a user, I can **sign up / log in / log out** to manage my account.
- As a user, I can **post new items** with name, price, quantity, category, image.
- As a user, I can **edit or delete my items** to keep listings accurate.
- As a user, I can **save items to my wishlist** to remember them later.
- As a user, I can **add items to my cart** and set **quantity**.
- As a user, I can **review items** (one review per item) to share feedback.

## Edge/validation
- As a user, I **cannot** edit or delete items I don’t own.
- As a user, I **cannot** review the same item twice.
- As a user, I **cannot** add the same item twice to wishlist or cart (it upserts).
