## Users

| Column Name | Data Type | Details |
| --- | :---: | ---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`

## Homes

| Column Name | Data Type | Details |
| --- | :---: | ---|
| `id` | integer | not null, primary key |
| `address` | string | not null, unique |
| `latitude` | float | not null, indexed |
| `longitude` | float | not null, indexed |
| `beds` | integer | not null, indexed |
| `baths` | integer | not null, indexed |
| `price` | integer | not null, indexed |
| `sale` | boolean | not null |
| `rent` | boolean | not null |
| `owner_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `owner_id` references `users`
* index on `owner_id`
* index on `[latitude, longitude], unique: true`
* index on `longitude`
* index on `bed`
* index on `baths`
* index on `price`
* `sale, default: false`

## Saved Homes

| Column Name | Data Type | Details |
| --- | :---: | ---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `home_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `home_id` references `homes`
* index on `[:home_id, :user_id], unique: true`
* index on `user_id, unique: true` 
