
📌 1) users
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
username | varchar(50) | unique, not null | —
email | varchar(255) | unique, not null | —
hashedPassword | varchar | not null | —
firstName | varchar | — | —
lastName | varchar | — | —
address | varchar | — | —
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()


📌 2) categories
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
name | varchar(100) | unique, not null | —
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()


📌 3) listings  (what users post)
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
ownerId | int | not null, ref: > users.id | —
categoryId | int | not null, ref: > categories.id | —
name | varchar(150) | not null | —
description | text | — | —
price | numeric(10,2) | not null | —
imageUrl | varchar | — | —
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()


📌 4) cart_items  (quantity lives here)
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
userId | int | not null, ref: > users.id | —
listingId | int | not null, ref: > listings.id | —
quantity | int | not null | 1
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()
Indexes

(userId, listingId) unique


📌 5) reviews
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
userId | int | not null, ref: > users.id | —
listingId | int | not null, ref: > listings.id | —
rating | int | not null | —
comment | text | — | —
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()
Indexes

(userId, listingId) unique




📌 6) wishlists
Column | Type | Constraints | Default
-- | -- | -- | --
id | int | pk, increment | —
userId | int | not null, ref: > users.id | —
listingId | int | not null, ref: > listings.id | —
createdAt | timestamp | not null | now()
updatedAt | timestamp | not null | now()

Indexes

(userId, listingId) unique

