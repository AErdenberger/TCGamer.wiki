**Users**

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
* `has_one: Cart`
* `has_many: Comments`

**Cards**

***

| column name  | data type  | Details |
|---|---|---|
| `id`  |  bigint | not null, primary key  |
| `name`  | string  | not null, indexed |
| `game` | string  | not null, indexed  |
| `rarity` | string | not null |
| `printing` | string | not null |
| `foil` | boolean | not null |
| `price` | float | not null |

* index on `name`
* index on `game`
* `belongs_to: cart`