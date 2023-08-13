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

- `has_many :messages`
- `has_many :servers and channels through :memberships`

---

### `messages`

|**column name**|**data type**|**details**|
|:--|:-:|:--|
|`id`|bigint|not null, primary key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`channel_id`|bigint|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- `author_id` references `users`
- `belongs_to :channel`
- `belongs_to :author references users`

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

---

### `memberships`

| **column name** | **data type** | **description**                |
|-----------------|---------------|--------------------------------|
| `id`              | bigint        | not null, primary_key          |
| `user_id`         | bigint        | not null, indexed, foreign_key |
| `membershipable`  | references    | not null, `polymorphic: true`  |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

- `belongs_to :user`
- `belongs_to :channel`

---

### `channels`

| **column name** | **data type** | **description**       |
|-----------------|---------------|-----------------------|
| `id`              | bigint        | not null, primary_key |
| `title`           | string        |                       |
| `owner_id`        | bigint        |                       |
| `server_id`       | bigint        |                       |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- `has_many :messages`
- `belongs_to :server (optional)`
- `belongs to :owner (optional) reference to :user_id`

