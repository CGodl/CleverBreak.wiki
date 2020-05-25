# `users`
| Column Name      | Data Type   |Details|
| -----------      | ----------- |--------
| `id`         | integer         | not null, primary key 
| `email`        | string        | not null, unique, indexed
| `username`     | string        | not null
| `password_digest` |string      | not null
|`session_token` | string 
| `group_id`     | integer      |

# `bills`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key 
| `user_id`| integer     | not null, foreign key
| `bill_id`  | integer     | not null, foreign key
| ``| decimal        | not null

# `comments`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key 
| `author_id`| integer     | not null, foreign key
| `bill_id`  | integer     | not null, foreign key
| `text_body`| text        | not null


# `groups`
| Column Name| Data Type   |Details|
| -----------| ----------- |--------
| `id`       | integer     | not null, primary key



