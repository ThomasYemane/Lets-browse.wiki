// ------------------------------------------------------
// 📌 1) users
// ------------------------------------------------------
Table users {
  id              int           [pk, increment]
  username        varchar(50)   [unique, not null]
  email           varchar(255)  [unique, not null]
  hashedPassword  varchar       [not null]
  firstName       varchar
  lastName        varchar
  address         varchar
  createdAt       timestamp     [not null, default: `now()`]
  updatedAt       timestamp     [not null, default: `now()`]
}

// ------------------------------------------------------
// 📌 2) categories
// ------------------------------------------------------
Table categories {
  id         int           [pk, increment]
  name       varchar(100)  [unique, not null]
  createdAt  timestamp     [not null, default: `now()`]
  updatedAt  timestamp     [not null, default: `now()`]
}

// ------------------------------------------------------
// 📌 3) listings  (what users post)
// ------------------------------------------------------
Table listings {
  id          int            [pk, increment]
  ownerId     int            [not null, ref: > users.id]
  categoryId  int            [not null, ref: > categories.id]
  name        varchar(150)   [not null]
  description text
  price       numeric(10,2)  [not null]        // DECIMAL
  imageUrl    varchar
  createdAt   timestamp      [not null, default: `now()`]
  updatedAt   timestamp      [not null, default: `now()`]
}

// ------------------------------------------------------
// 📌 4) cart_items  (quantity lives here)
// ------------------------------------------------------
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

// ------------------------------------------------------
// 📌 5) reviews
// ------------------------------------------------------
Table reviews {
  id         int        [pk, increment]
  userId     int        [not null, ref: > users.id]
  listingId  int        [not null, ref: > listings.id]
  rating     int        [not null]  // enforce 1–5 via app/DB constraint
  comment    text
  createdAt  timestamp  [not null, default: `now()`]
  updatedAt  timestamp  [not null, default: `now()`]

  Indexes {
    (userId, listingId) [unique]   // one review per user per listing
  }
}

// ------------------------------------------------------
// 📌 6) wishlists
// ------------------------------------------------------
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

/*
Removed per instructor guidance:
- roles on users
- customers / accounts tables
- items line-item table
- orders table (ignored for now)
- price stored as NUMERIC(10,2) on listings
*/
