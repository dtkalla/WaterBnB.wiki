# Database schema

### `users`

| column name       | data type| details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `username`        | string   | not null, unique, indexed |
| `email`           | string   | not null, unique, indexed |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null                  |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token`
+ `has_many listings`
+ `has_many reservations`
+ `has_many reviews`

### `listings`

| column name     | data type| details                   |
|-----------------|----------|---------------------------|
| `id`            | integer  | not null, primary key     |
| `lister_id`     | integer  | not null, foreign key     |
| `pictures`      | url      | not null                  |
| `city`          | string   | not null, indexed         |
| `price`         | string   | not null                  |
| `country`       | string   | not null, indexed         |
| `description`   | string   | not null                  |
| `latitude`      | decimal  | not null                  |
| `longitude`     | decimal  | not null                  |
| `created_at`    | datetime | not null                  |
| `updated_at`    | datetime | not null                  |

+ `belongs_to lister`
+ `lister_id` references `users`
+ index on `lister_id`
+ index on `city`
+ index on `country`
+ `has_many reservers`
+ `has_many reviews`

### `reservations`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `reserver_id` | integer  | not null, foreign key |
| `listing_id`  | integer  | not null, foreign key |
| `start_date`  | datetime | not null              |
| `end_date`    | datetime | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

+ `belongs_to reserver`
+ `reserver_id` references `users`
+ index on `reserver_id`
+ `belongs_to listing`
+ `listing_id` references `listings`
+ index on `listing_id`
+ `has_one review`

### `reviews`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `reviewer_id` | integer  | not null, foreign key |
| `listing_id`  | integer  | not null, foreign key |
| `review_text` | text     |                       |
| `rating`      | integer  | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

+ `belongs_to reviewer`
+ `reviewer_id` references `users`
+ index on `reviewer_id`
+ `belongs_to listing`
+ `listing_id` references `listings`
+ index on `listing_id`
+ `belongs_to reservation`