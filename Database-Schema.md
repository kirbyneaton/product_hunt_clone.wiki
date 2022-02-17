# Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `name`            | string        |                           |
| `email`           | string        |                           |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `products`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `description`   | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

## `comments`
| **column name**     | **data type** | **details**                    |
|---------------------|---------------|--------------------------------|
| `id`                | integer       | not null, primary key          |
| `body`              | string        | not null                       |
| `user_id`           | integer       | not null, indexed, foreign key |
| `product_id`        | integer       | not null, indexed, foreign key |
| `parent_comment_id` | integer       | not null, indexed, foreign key |
| `created_at`        | datetime      | not null                       |
| `updated_at`        | datetime      | not null                       |