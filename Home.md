# Towncloud
## A Soundcloud clone with a focus on local artists
### Database schema proposal

***
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`email  `         | string    | not null, indexed, unique
`location  `      | string    | not null
`image_url  `     | string    | 

- `has_many` tracks
- `has_many` playlists
- `has_many` comments
- `has_many` likes
- `has_many` playlist_songs (`through` playlists)
- `has_many` authored reviews
--- 