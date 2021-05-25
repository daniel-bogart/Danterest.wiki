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
| `pin_id`        | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `user_id` references `users`
- `pin_id` references `photos`
- index on [:user_id, :pin_id], unique: true

## `pins`

| column name     | data type | details                        |
|-----------------|-----------|---------------------------     |
| `id`            | integer   | not null, primary key          |
| `author_id`     | integer   | not null, indexed, foreign key |
| `title`         | string    | not null                       |
| `note`          | string    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

- `author_id` references `users`
- index on `author_id`