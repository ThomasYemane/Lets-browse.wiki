# 🗂 Database Schema

> Dev DB: SQLite • Prod DB: Postgres (prefer `DECIMAL(10,2)` for money)

## Entities & constraints

### Users
- `id` PK
- `username` (unique, required)
- `email` (unique, required)
- `hashedPassword` (required)
- `firstName` (optional)
- `lastName` (optional)
- `address` (optional)
- `createdAt`, `updatedAt`

### Categories
- `id` PK
- `name` (unique, required)
- `createdAt`, `updatedAt`

### Items
- `id` PK
- `ownerId` → Users.id (required, CASCADE on delete)
- `categoryId` → Categories.id (nullable; `SET NULL` on delete)
- `name` (required)
- `description` (text)
- `price` (DECIMAL(10,2), default 0, required)
- `quantity` (INT, default 0, required)
- `imageUrl` (string, optional)
- `createdAt`, `updatedAt`

### Reviews
- `id` PK
- `userId` → Users.id (required, CASCADE)
- `itemId` → Items.id (required, CASCADE)
- `rating` (INT 1–5, required)
- `comment` (text, optional)
- `createdAt`, `updatedAt`
- **Unique** (`userId`, `itemId`) to prevent duplicate reviews

### Wishlist
- `id` PK
- `userId` → Users.id (required, CASCADE)
- `itemId` → Items.id (required, CASCADE)
- `createdAt`, `updatedAt`
- **Unique** (`userId`, `itemId`) to avoid duplicates

### Cart
- `id` PK
- `userId` → Users.id (required, CASCADE)
- `itemId` → Items.id (required, CASCADE)
- `quantity` (INT, default 1, required)
- `createdAt`, `updatedAt`
- **Unique** (`userId`, `itemId`) so one row per item per user

---

## ERD (DBML)
```dbml
Table users {
  id int [pk, increment]
  username varchar [unique, not null]
  email varchar [unique, not null]
  hashedPassword varchar [not null]
  firstName varchar
  lastName varchar
  address varchar
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Table categories {
  id int [pk, increment]
  name varchar [unique, not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Table items {
  id int [pk, increment]
  ownerId int [ref: > users.id, not null]
  categoryId int [ref: > categories.id]
  name varchar [not null]
  description text
  price decimal
  quantity int
  imageUrl varchar
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

Table reviews {
  id int [pk, increment]
  userId int [ref: > users.id, not null]
  itemId int [ref: > items.id, not null]
  rating int [not null]
  comment text
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
  Indexes {
    (userId, itemId) [unique]
  }
}

Table wishlist {
  id int [pk, increment]
  userId int [ref: > users.id, not null]
  itemId int [ref: > items.id, not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
  Indexes {
    (userId, itemId) [unique]
  }
}

Table cart {
  id int [pk, increment]
  userId int [ref: > users.id, not null]
  itemId int [ref: > items.id, not null]
  quantity int [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
  Indexes {
    (userId, itemId) [unique]
  }
}
