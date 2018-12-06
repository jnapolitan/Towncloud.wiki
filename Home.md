# Towncloud
## A Soundcloud clone with a focus on local artists
### Database schema proposal
![](https://i.ibb.co/dg2HrMr/Screen-Shot-2018-12-05-at-4-01-35-PM.png)
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`email  `         | string    | not null, unique
`location  `      | string    | not null
`image_url  `     | string    | 

- `has_many` tracks
- `has_many` playlists
- `has_many` comments
- `has_many` likes
- `has_many` playlist_songs (`through` playlists)
--- 

## `songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `        | integer   | not null, foreign key
`title  `         | string    | not null, indexed
`genre`           | string    | not null
`description`     | text      | 
`image_url  `     | string    | not null, unique
`audio_url  `     | string    | not null, unique

- `has_many` comments
- `has_many` likes
- `has_many` playlist_songs
- `has_many` playlists (`through` playlist_songs)
- `has_many` taggings
- `has_many` tags (`through` taggings)
- `belongs_to` user
--- 