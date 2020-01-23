# Database Schema
## `Users`
| Column Name        | Data type     | Details                   |
| -------------------|:-------------:| -------------------------:|
| `id`               | integer       | not null, primary key     |
| `username`         | string        | not null, indexed, unique |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `session_token`    | string        | not null, indexed, unique |
| `created_at`       | datetime      | not null                  |
| `updated_at`       | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Movies`
| Column Name      | Data type     | Details                    |
| -----------------|:-------------:| --------------------------:|
| `id`             | integer       | not null, primary key      |
| `title`          | string        | not null, indexed          |
| `description`    | string        | not null                   |
| `year`           | integer       | not null                   |
| `length`         | string        | not null                   |
| `audience_rating`| string        | not null                   |
| `MPAA_rating`    | string        | not null                   |
| `starring_actors`| string        | not null                   |
| `genres`         | string        | not null                   |
| `created_at      | datetime      | not null                   |
| `updated_at`     | datetime      | not null                   |

## `TV Shows`
| Column Name        | Data type     | Details                    |
| -------------------|:-------------:| --------------------------:|
| `id`               | integer       | not null, primary key      |
| `title`            | string        | not null, indexed          |
| `description`      | string        | not null                   |
| `year`             | integer       | not null                   |
| `num_of_seasons`   | string        | not null                   |
| `audience_rating`  | string        | not null                   |
| `tv_rating`        | string        | not null                   |
| `creators`         | string        | not null                   |
| `created_at`       | datetime      | not null                   |
| `updated_at`       | datetime      | not null                   |

## `List`
| Column Name        | Data type     | Details                    |
| -------------------|:-------------:| --------------------------:|
| `id`               | integer       | not null, primary key      |
| `title`            | string        | not null                   |
| `user_id`          | integer       | not null, foreign key      |
* `user_id` references `users` table

