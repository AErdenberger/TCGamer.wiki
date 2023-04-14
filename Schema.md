***Users***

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

