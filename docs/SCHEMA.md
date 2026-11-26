# Database schema (MongoDB Atlas + Mongoose)

© 2026 Eden Jewelry. All rights reserved.

Three collections. `→` marks a reference (stored ObjectId).

## users
| Field | Type | Rules |
|---|---|---|
| _id | ObjectId | auto |
| name | String | required, 2-60 chars |
| email | String | required, unique, lowercase |
| phone | String | optional |
| passwordHash | String | bcrypt (12 rounds), never returned (`select: false`) |
| role | String | `customer` (default) or `admin` |
| favorites | [ObjectId] | → products |
| createdAt / updatedAt | Date | timestamps |

## products
| Field | Type | Rules |
|---|---|---|
| _id | ObjectId | auto |
| code | String | required, unique, like `R01` |
| name | String | required, max 100 |
| type | String | `ring`, `chain` or `pendant` |
| stone | String | e.g. `green`, `diamond`, `none` |
| color | String | default `silver` |
| price | Number | USD, ≥ 0 |
| description | String | max 2000 |
| images | [String] | ImageKit https links or `/products/...` paths |
| videos | [String] | optional |
| sizes | [Number] | ring sizes, default 5-12 |
| inStock / featured | Boolean | |
| createdAt / updatedAt | Date | timestamps |

Index: `{ type, stone, color, price }` for the shop filters.

## orders
| Field | Type | Rules |
|---|---|---|
| _id | ObjectId | auto |
| user | ObjectId | → users, required, set from the JWT (never from the body) |
| items | [{ product → products, code, name, price, quantity 1-10, size, image }] | at least 1; name and price copied at order time |
| total | Number | computed on the server from database prices |
| status | String | `requested` → `confirmed` → `shipped` → `delivered`, or `cancelled` |
| history | [{ status, at }] | one entry per status change |
| contact | { phone, address, note } | phone and address required |
| createdAt / updatedAt | Date | timestamps |

## Relationships

```
users 1 ──── * orders        (orders.user)
users * ──── * products      (users.favorites)
orders * ─── * products      (orders.items[].product, with a price snapshot)
```
