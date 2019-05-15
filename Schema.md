# Database Schema

## `users`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `:username, unique: true`
* index on `:email, unique: true`
* index on `:session_token, unique: true`

## `songs`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|artist_id|integer|not null, indexed, foreign_key|
|genre|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `artist_id` references `users`
* index on `:artist_id`
* index on `[:artist_id, :title], unique: true`

## `favorites`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign_key|
|song_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references `users`
* `song_id` references `songs`
* index on `[:song_id, :user_id], unique: true`
* index on `:user_id, unique: true`

// Don't need separate index for song_id because first index adds it already

## `comments`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|body|string|not null|
|user_id|integer|not null, indexed, foreign_key|
|song_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references `users`
* `song_id` references `songs`
* index on `:song_id`
* index on `:user_id`