# Wireframes (low fidelity)

© 2026 Eden Jewelry. All rights reserved.

Arrows show navigation. Every page has the Navbar on top, the Footer at the bottom
and the round WhatsApp button at the bottom right.

## Navigation map

```
Home ──► Shop ──► Product ──► Cart ──► (Login / Signup) ──► Order sent ──► Account (My orders)
  │                                                                          ▲
  └──────────────────────────── Navbar links ────────────────────────────────┘
Admin (owner only): Dashboard ─► Products tab (add / edit / upload photos)
                               └► Orders tab (change status)
```

## Home  `/`
```
+------------------------------------------------------------+
| EDEN JEWELRY     Shop   Cart(2)   Account   Login          |
+------------------------------------------------------------+
|   [ Forge animation: melt silver -> pour -> hammer ring ]   |
|   "Every ring is born in fire."          (scroll to play)  |
+------------------------------------------------------------+
|  Silver and gold today:  [Silver $/g  $/oz] [Gold $/g $/oz]|
+------------------------------------------------------------+
|  Featured:  [card] [card] [card] [card]   -> Shop          |
|  Stones  |  How ordering works (1-2-3)  |  Workshop story  |
+------------------------------------------------------------+
| Footer  © Eden Jewelry                              (WA)   |
+------------------------------------------------------------+
```

## Shop  `/shop`
```
+-----------------+------------------------------------------+
| Filters         |  Search [__________]   Sort [New v]      |
| Type: All/Ring/ |  [photo]  [photo]  [photo]               |
|   Chain/Pendant |  name     name     name                  |
| Stone  [v]      |  $price   $price   $price  -> Product    |
| Color  [v]      |  [photo]  [photo]  [photo]               |
| Price  min-max  |          < 1 2 >  pages                  |
+-----------------+------------------------------------------+
```

## Product  `/shop/:id`
```
+-------------------------+----------------------------------+
|  [ main photo ]         |  Name                    ♡       |
|  [th][th][th]           |  $price · stone · silver 925     |
|                         |  Size: (5)(6)(7)(8)  Size guide  |
|                         |  Qty [1]   [ Add to cart ]       |
|                         |  [ Ask about this ring (WA) ]    |
|                         |  Description                     |
+-------------------------+----------------------------------+
```

## Cart  `/cart`
```
+------------------------------------------------------------+
| [img] Name  size 8   qty [-1+]   $45           remove      |
| [img] Name  size 7   qty [-1+]   $60           remove      |
|                                    Total: $105             |
| [ Download cart as PDF ]  [ Send this cart on WhatsApp ]   |
| Phone [____]  Address [____]  Note [____]                  |
| [ Send order request ]  (logged out -> Login)              |
+------------------------------------------------------------+
```

## Login / Signup  `/login`  `/signup`
```
+-------------------------------+
|  Log in                       |
|  Email    [______________]    |
|  Password [______________]    |
|  [        Log in         ]    |
|  New here? Create an account  |
+-------------------------------+
```

## Account  `/account` (protected)
```
+------------------------------------------------------------+
| My orders                                                  |
|  #1234  $105   requested ● ─ confirmed ─ shipped ─ delivered|
|         [ Cancel ]  (only while requested)                 |
| Favorites: [card] [card]                                   |
+------------------------------------------------------------+
```

## Admin  `/admin` (admin only)
```
+------------------------------------------------------------+
| Manage Eden      [ Products ] [ Orders ]                   |
| Products: table  code | name | price | stock | Edit Delete |
|   [ + Add piece ] -> form: code, name, type, stone, price, |
|      sizes, description, [ Upload photos ] (ImageKit)      |
| Orders: customer, items, total, status [Confirm][Ship]...  |
+------------------------------------------------------------+
```
