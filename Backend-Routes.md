# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user information of the displayed song, and used for User Search
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `songs`
* `GET /api/songs` - return relevant songs, filtered by `data`/`params`
* `GET /api/songs/:id` - returns a song
* `POST /api/songs` - posts a song
* `PATCH /api/songs/:id` - edits a song
* `DELETE /api/songs/:id` - deletes a song

### `favorites`
* `POST /api/songs/:song_id/favorites` - favorites a song
* `DELETE /api/songs/:song_id/favorites` - unfavorites a song

### `comments`
* `POST /api/songs/:song_id/comments` - comments on a song
* `DELETE /api/songs/:song_id/comments` - deletes comment

