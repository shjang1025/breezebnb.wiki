## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `gender`          | string    | not null                  |

+ index on `email`, `unique: true`
+ index on `username`, `unique: true`
+ index on `session_token`, `unique: true`
+ `has_many :likes`
+ `has_many :reviews`
+ `has_many :reservations`

## `likes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `room_id`     | integer   | not null, indexed, foreign key |

+ index on `user_id` and `room_id`
+ `belongs_to :users`
+ foreign key `user_id` references `users`
+ `belongs_to :rooms` 
+ foreign key `room_id` references `rooms`

## `rooms`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `price`       | integer   | not null                       |
| `location`    | string    | not null                       |
| `category`    | string    | not null                       |
| `max_person`  | integer   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |

+ index on `user_id`
+ foreign key `user_id` references `users`
+ `has_many :likes`
+ `has_many :reviews`
+ `has_many :reservations`

## `reviews`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `room_id`     | integer   | not null, indexed, foreign key |
| `rating`      | integer   | not null                       |
| `comment`     | text      |                                |

+ index on `user_id` and `room_id`
+ `belongs_to :users`
+ foreign key `user_id` references `users`
+ `belongs_to :rooms`
+ foreign key `room_id` references `rooms`

## `reservations`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `room_id`     | integer   | not null, indexed, foreign key |
| `start_date`  | date      | not null                       |
| `end_date`    | date      | not null                       |

+ index on `user_id` and `room_id`
+ `belongs_to :users`
+ foreign key `user_id` references `users`
+ `belongs_to :rooms`
+ foreign key `room_id` references `rooms`