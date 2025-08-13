# 🗂 Database Schema

1. 📌 Users

* id PK

* username VARCHAR(50) UNIQUE NOT NULL

* email VARCHAR(255) UNIQUE NOT NULL

* hashedPassword STRING NOT NULL

* firstName VARCHAR(100)

* lastName VARCHAR(100)

* address VARCHAR(255)

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

2. 📌 Categories

* id PK

* name VARCHAR(100) UNIQUE NOT NULL

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

3. 📌 Listings (what users post; replaces Items/Products)

* id PK

* ownerId INT FK → users(id) NOT NULL

* categoryId INT FK → categories(id) NOT NULL

* name VARCHAR(150) NOT NULL

* description TEXT

* price NUMERIC(10,2) NOT NULL

* imageUrl VARCHAR(2048)

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

4. 📌 CartItems

* id PK

* userId INT FK → users(id) NOT NULL

* listingId INT FK → listings(id) NOT NULL

* quantity INT NOT NULL DEFAULT 1

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

* unique(userId, listingId)

5. 📌 Reviews

* id PK

* userId INT FK → users(id) NOT NULL

* listingId INT FK → listings(id) NOT NULL

* rating INT NOT NULL CHECK 1–5

* comment TEXT

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

* unique(userId, listingId)

6. 📌 Wishlists

* id PK

* userId INT FK → users(id) NOT NULL

* listingId INT FK → listings(id) NOT NULL

* createdAt TIMESTAMP NOT NULL

* updatedAt TIMESTAMP NOT NULL

* unique(userId, listingId)

7. 📌 Removed / Deferred

* Remove roles/restrictions on users

* Remove legacy Customers/Accounts tables

* Remove separate Items line-item table

* Ignore the Orders table for now

8. 📌 Migration To-Do (Sequelize)

* Rename table: Items → Listings

* Drop column: Listings.quantity

* Change column: Listings.price → DECIMAL(10,2)

* Create table: CartItems (fields above) with unique(userId, listingId) and cascading FKs

* Update FKs: rename itemId → listingId in Reviews/Wishlists (or add listingId then drop itemId)

* Drop legacy tables no longer used (Customers, Accounts, Orders, old Cart)

* Ensure all tables have createdAt/updatedAt with defaults where needed