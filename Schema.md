# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `name`            | string    | not null,                 |
| `hometown_id`     | integer   | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `hometown_id` references `hometowns`

## `hometowns`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `hometown`        | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `hometown, unique: true`

## `groups`
| column name       | data type | details                             |
|:------------------|:---------:|:------------------------------------|
| `id`              | integer   | not null, primary key               |
| `name`            | string    | not null, indexed, unique           |
| `description`     | text      | not null, indexed, min length: 50   |
| `hometown_id`     | integer   | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

+ index on `name, unique: true`
+ index on `description`
+ index on `hometown_id`
+ `hometown_id` references `hometowns`

## `group_users`
| column name       | data type | details                             |
|:------------------|:---------:|:------------------------------------|
| `id`              | integer   | not null, primary key               |
| `group_id`        | integer   | not null, indexed, foreign key      |
| `user_id`         | integer   | not null, indexed, foreign key      |
| `member_type_id`  | integer   | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

+ index on `[:group_id, :user_id], unique: true`
+ index on `user_id`
+ index on `member_type_id`
+ `groups_id` references `groups`
+ `user_id` references `users`
+ `member_type_id` references `member_types`

// We don't need a separate index for `group_id` because the first index adds it for us.

## `member_types`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `type`            | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `type, unique: true`

## `countries`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `xountry_name`    | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `xountry_name, unique: true`

## `venues`
| column name       | data type | details                             |
|:------------------|:---------:|:------------------------------------|
| `id`              | integer   | not null, primary key               |
| `name`            | string    | not null, indexed,                  |
| `address`         | text      | not null                            |
| `address2`        | text      |                                     |
| `city`            | text      | not null, indexed                   |
| `zip_code`        | text      | indexed                             |
| `country_id`      | integer   | not null, foreign key               |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

+ index on `name`
+ index on `zip_code`
+ index on `city`
+ `country_id` references `countries`

## `events`
| column name       | data type | details                             |
|:------------------|:---------:|:------------------------------------|
| `id`              | integer   | not null, primary key               |
| `group_id`        | integer   | not null, indexed, foreign key      |
| `title`           | string    | not null, indexed, unique           |
| `description`     | text      | not null, indexed, max length: 4000 |
| `max_attendees`   | integer   |                                     |
| `start_at`        | datetime  | not null                            |
| `end_at`          | datetime  | not null                            |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

+ index on `name, unique: true`
+ index on `description`
+ index on `group_id`
+ `groups_id` references `groups`

## `event_users`
| column name       | data type | details                             |
|:------------------|:---------:|:------------------------------------|
| `id`              | integer   | not null, primary key               |
| `event_id`        | integer   | not null, indexed, foreign key      |
| `user_id`         | integer   | not null, indexed, foreign key      |
| `attendee_type_id`| integer   | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

+ index on `[:event_id, :user_id], unique: true`
+ index on `user_id`
+ index on `attendee_type_id`
+ `events_id` references `events`
+ `user_id` references `users`
+ `attendee_type_id` references `attendee_types`

// We don't need a separate index for `event_id` because the first index adds it for us.

## `attendee_types`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `type`            | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `type, unique: true`
