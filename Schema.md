# Postgres Database Schema

## `users`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | `integer` | not null, primary key     |
| `first_name`     | string    | not null                  |
| `last_name`      | string    | not null                  |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`



## `boards`

| column name     | data type | details                        |
|-----------------|-----------|---------------------------     |
| `id`            | integer   | not null, primary key          |
| `username`      | string    | not null, primary key          |
| `user_id`       | integer   | not null, indexed, foreign key |
| `description`   | string    | not null                       |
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


## `pins_on_board`

| column name     | data type | details                        |
|-----------------|-----------|---------------------------     |
| `pin_id`        | integer   | not null, primary key          |
| `board_id`      | integer   | not null, indexed, foreign key |
| `description`          | string    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

`pin_id` references the `pins table`. A pin belongs to a board.
`board_id` references the `boards table`. A board has many pins.
