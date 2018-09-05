# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `img_url`         | string    |                           |             
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `categories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed, unique      |
| `img_url`            | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name, unique: true`

## `interests`
| column name      | data type | details                        |
|:-----------------|:---------:|:-------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed, unique      |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ index on `name, unique: true`


## `interests_categories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `interest_id`        | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `interest_id` references `interests`  
+ `category_id` references `categories`
+ index on `[:interest_id, :category_id], unique: true`
+ index on `:category_id`

// We don't need a separate index for `interest_id` because the first index adds it for us.

## `users_interests`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `interest_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `interest_id` references `interests`
+ index on `[:interest_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

// We don't need a separate index for `interest_id` because the first index adds it for us.

## `hometowns`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `hometown`        | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `hometown, unique: true`
