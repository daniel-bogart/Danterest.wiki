# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | `integer` | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `password`      | string    | not null                  |
| `session token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`



## `likes`

| column name     | data type | details                        |
|-----------------|-----------|---------------------------     |
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer   | not null, indexed, foreign key |
| `pin_id`    | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `user_id` references `users`
- `pin_id` references `photos`
- index on [:user_id, :pin_id], unique: true