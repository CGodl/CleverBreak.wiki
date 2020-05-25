# `users`
| Column Name      | Data Type   |Details|
| -----------      | ----------- |--------
| `id`         | integer         | not null, primary key 
| `email`        | string        | not null, unique, indexed
| `name`     | string        | not null,
| `password_digest` |string      | not null
|`session_token` | string | not null, indexed
| `group_id`     | integer|
| `created_at`   | datetime | not null
| `updated_at`   | datetime | not null
* `group_id` references `groups`

# `bills`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key 
| `author_id`| integer     | not null, foreign key
| `bill_id`  | integer     | not null, foreign key
| `cost`     | decimal     | not null
| `created_at`   | datetime | not null
| `updated_at`   | datetime | not null
* `author_id` references `users`
* `bill_id` references `bills`

# `comments`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key 
| `author_id`| integer     | not null, foreign key
| `bill_id`  | integer     | not null, foreign key
| `text_body`| text        | not null
| `created_at`   | datetime | not null
| `updated_at`   | datetime | not null
* `author_id` references `users`
* `bill_id` references `bills`

# `friends`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key 
| `author_id`| integer     | not null, foreign key
| ``  | integer     | not null, foreign key
| `created_at`   | datetime | not null
| `updated_at`   | datetime | not null
* `author_id` references `users`
* `bill_id` references `bills`


# `groups`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key
| `author_id` | integer     | not null, foreign key
| `created_at`   | datetime | not null
| `updated_at`   | datetime | not null
* `author_id` references `user` that created `group`



