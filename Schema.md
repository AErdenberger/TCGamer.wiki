# `users`

***

| column name  | data type  | Details |
|---|---|---|
|`id`  |  bigint | not null, primary key  |
| `username`  | string  |  not null, indexed, unique |
| `email` | string  | not null, indexed unique  |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many: Cart_Items`
* `has_many: Comments`

# `cards`

***

| column name  | data type  | Details |
|---|---|---|
| `id`  |  bigint | not null, primary key  |
| `name`  | string  | not null, indexed |
| `game` | string  | not null, indexed  |
| `image_url` | string | not null |
| `set` | string | not null |
| `rarity` | string | not null |
| `printing` | string | not null |
| `foil` | boolean | not null |
| `price` | float | not null |

* index on `name`
* index on `game`
* `belongs_to: Cart_Items`

# `comments`

***

| column name  | data type  | Details |
|---|---|---|
| `id` |  bigint | not null, primary key  |
| `body`  | text  |  not null |
| `author_id` | bigint  | not null, indexed, foreign key  |
| `card_id` | bigint | not null, indexed, foreign key |

* `author_id references users`
* index on `author_id`
* `belongs_to: author_id`
* `card_id references cards`
* index on `card_id`
* `belongs_to: card_id`

# `cart_items`

***

| column name  | data type  | Details |
|---|---|---|
| `id` |  bigint | not null, primary key  |
| `buyer_id` | bigint  | not null, indexed, foreign key  |
| `card_id` | bigint | not null, indexed, foreign key |
| `quantity` | int | not null |

* `buyer_id references users`
* index on `buyer_id`
* `belongs_to buyer_id`
* `card_id references cards`
* index on `card_id`
* `belongs_to card_id`