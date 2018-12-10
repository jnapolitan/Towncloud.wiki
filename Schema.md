
![schema-graphic](http://i65.tinypic.com/2vbk744.png)
## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `         | string    | not null, unique
`username  `      | string    | not null, indexed, unique
`location  `      | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

#### `associations`
- `has_many` songs
- `has_many` comments
--- 

## `songs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `        | integer   | not null, foreign key, indexed
`title  `         | string    | not null, indexed
`genre`           | string    | not null
`description`     | text      | 

#### `associations`
- `has_many` comments
- `has_one` tag
- `belongs_to` user
--- 

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `        | integer   | not null, foreign key, indexed
`song_id `        | integer   | not null, foreign key, indexed
`body`            | text      | not null

#### `associations`
- `belongs_to` user
- `belongs_to` song
--- 


## `tags`
column name     | data type | details
----------------|-----------|-----------------------
`id `            |  integer | not null, primary key
`song_id `       |  integer | not null, foreign key
`name `          | string   | not null

#### `associations`
- `belongs_to` song