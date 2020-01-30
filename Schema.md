# Database Schema
## `Users`
| Column Name        | Data type     | Details                   |
| -------------------|:-------------:| -------------------------:|
| `id`               | integer       | not null, primary key     |
| `username`         | string        | not null, indexed, unique |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `session_token`    | string        | not null, indexed, unique |
| `list_id`          | integer       | not null, indexed, unique |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `list_id, unique: true`

## `Movies`
| Column Name      | Data type     | Details                    |
| -----------------|:-------------:| --------------------------:|
| `id`             | integer       | not null, primary key      |
| `title`          | string        | not null, indexed          |
| `description`    | string        | not null                   |
| `year`           | integer       | not null                   |
| `length`         | string        | not null                   |                   
| `rating`         | string        | not null                   |
| `starring_actors`| string        | not null                   |
| `genres`         | string        | not null, indexed          |
| `created_at`     | datetime      | not null                   |
| `updated_at`     | datetime      | not null                   |
* index on `genres`

## `List_Items`
| Column Name        | Data type     | Details                    |
| -------------------|:-------------:| --------------------------:|
| `id`               | integer       | not null, primary key      |
| `user_id`          | integer       | not null, foreign key      |
| `movies_id`        | integer       |                            |
* `user_id` references `users` table
* `movies_id` references `movies` table
