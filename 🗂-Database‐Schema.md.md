// -------------------------------
// Lets-browse — DBML schema
// -------------------------------

Table users {
  id              int            [pk, increment]
  username        varchar(50)    [unique, not null]
  email           varchar(255)   [unique, not null]
  hashedPassword  varchar        [not null]
  firstName       varchar
  lastName        varchar
  address         varchar
  createdAt       timestamp      [not null, default: `now()`]
  updatedAt       timestamp      [not null, default: `now()`]
}

Table categories {
  id         int           [pk, increment]
  name       varchar(100)  [unique, not null]
  createdAt  timestamp     [not null, default: `now()`]
  updatedAt  timestamp     [not null, default: `now()`]
}

Table listings {                     // what users post
  id          int             [pk, increment]
  ownerId     int             [not null, ref: > users.id]
  categoryId  int             [not null, ref: > categories.id]
  name        varchar(150)    [not null]
  description text
  price       numeric(10,2)   [not null]
  imageUrl    varchar
  createdAt   timestamp       [not null, default: `now()`]
  updatedAt   timestamp       [not null, default: `now()`]
}

Table cart_items {
  id         int        [pk, increment]
  userId     int        [not null, ref: > users.id]
  listingId  int        [not null, ref: > listings.id]
  quantity   int        [not null, default: 1]
  createdAt  timestamp  [not null, default: `now()`]
  updatedAt  timestamp  [not null, default: `now()`]

  Indexes {
    (userId, listingId) [unique]   // one row per listing in a user's cart
  }
}

Table reviews {
  id         int        [pk, increment]
  userId     int        [not null, ref: > users.id]
  listingId  int        [not null, ref: > listings.id]
  rating     int        [not null]  // 1–5 (enforce via app/DB constraint)
  comment    text
  createdAt  timestamp  [not null, default: `now()`]
  updatedAt  timestamp  [not null, default: `now()`]

  Indexes {
    (userId, listingId) [unique]   // one review per user per listing
  }
}

Table wishlists {
  id         int        [pk, increment]
  userId     int        [not null, ref: > users.id]
  listingId  int        [not null, ref: > listings.id]
  createdAt  timestamp  [not null, default: `now()`]
  updatedAt  timestamp  [not null, default: `now()`]

  Indexes {
    (userId, listingId) [unique]   // prevent duplicates
  }
}

// Removed / not included per requirements:
// - roles on users
// - customers / accounts tables
// - items line-item table
// - orders table (ignored for now)
