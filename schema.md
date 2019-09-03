## `users`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `channels`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, foreign key, indexed
`name` | string | not null, foreign key, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `author_id` references `users`
* index on `author_id`

## `videos`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, foreign key, indexed
`channel_id` | integer | not null, foreign key, indexed
`title` | string | not null, indexed
`description` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id`
* index on `channel_id`
* index on `title`

## `comments`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, foreign key, indexed
`video_id` | integer | not null, foreign key, indexed
`body` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `author_id` references `users`
* `video_id` references `video`
* index on `author_id`
* index on `video_id`

## `likes`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, foreign key, indexed
`video_id` | integer | not null, foreign key, indexed
`body` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `author_id` references `users`
* `video_id` references `video`
* index on `author_id, unique: true`
* index on `video_id, unique: true`

## `dislikes`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, foreign key, indexed
`video_id` | integer | not null, foreign key, indexed
`body` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `author_id` references `users`
* `video_id` references `video`
* index on `author_id, unique: true`
* index on `video_id, unique: true`