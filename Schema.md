## Postgres Database Schema


### `users`

| **column_name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many :friends references user`
- `has_many :message`
- `belongs_to :server`

---

### `messages`

|**column name**|**data type**|**details**|
|:--|:-:|:--|
|`id`|bigint|not null, primary key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`server_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- `author_id` references `users`
- index on `author_id`
- `server_id` references `server`
- index on `server_id`
- `belongs_to :author`
- `belongs_to :server`

---

### `servers`

|**column name**|**data type**|**details**|
|:--|:-:|:--|
|`id`|bigint|not null, primary key|
|`user_id`|bigint|not null, indexed, foreign key|
|`message_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- `user_id` references `users`
- `message_id` references `messages`
- index on `[:user_id, :message_id], unique: true`
- `has_many :users`
- `has_many :messages`


