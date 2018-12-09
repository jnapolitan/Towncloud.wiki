### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
## `users`
* `GET /api/users/:user_id` - returns a user's profile page
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `songs`
* `GET /api/songs` - returns relevant songs (filtered by location and tag in `data`/`params`)
* `GET /api/songs/:id` - returns a song
* `POST /api/songs` - creates a song
* `PATCH /api/songs/:id` - updates a song
* `DELETE /api/songs/:id` - removes a song

## `comments`
* `POST /api/songs/:id/comments` - creates a comment
* `DELETE /api/comments/:id` - removes a comment

## `tags`
* `POST /api/songs/:id/tags` - creates a tag
* `DELETE /api/tags/:id` - removes a tag
