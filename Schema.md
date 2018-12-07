
![schema-graphic](https://lh3.googleusercontent.com/m__TREW4h0BQvc-AL6lA27hN7LFp3kMWQc7Kf1Diq0xnLOWUrrWwSPEq8KZ5nfquS4XXXXML8kuLL1stH0pkCX8oSceX5C9ApeW7K-UBwklKCmFN6Gn-mGDmJwNvEPhPfl-Kys_riupNzSFkmc2S1A1ijR4G9nYsFARvFJGVJleWBlKVH89Axn7jC6vXPh6CrmlDun9ontqoFjAuidS70mAY1ybRxZQepnEwndczOP5fjrZOY1wPZBExtk-yAfai54z2dy8iSSZSXKhDfbqZW0-YUQVUpoLVoBjUWvKaTwkJhe1uOVQV37jPqHjh5vcwrEaCekYt85q_aaijoAGLF8BJiSwrFLsh8w07y6HVQPBK_fzSgOQwxYYvNdSJ3F7CKf16ejGaeoo9zh9DhgvA36hVqgz3nf-8yt5uQ6TPzYqfAz4HaA-JVXB-FT0fAq915hNwpOl5QuI9yJbN6F3uIa4VHtE5J6ghGWP6gJU8U10yt9rZkjh-aAqb-NPg5DHpHD9gOpou8dPkLtcrQIrBT5gZtLX7JjvmJmcz6X3VAx3DcHHx5vlO2mt0w_4cRYA_OO_5bJqxhnufpoeot43iXmyrypAjTlk8WYHI_Vx3D-00G9HxfpIF7CEbsA_sjcyLEUf14BJxfp-19vRGj4oJYILQ=w1216-h946-no)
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
- `has_many` taggings
- `has_many` tags (`through` taggings)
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

## `taggings`
column name     | data type | details
----------------|-----------|-----------------------
`id `            |  integer   | not null, primary key
`song_id `       | integer   | not null, foreign key, indexed
`tag_id `        | integer   | not null, foreign key, indexed

#### `associations`
- `belongs_to` song
- `belongs_to` tag
--- 

## `tags`
column name     | data type | details
----------------|-----------|-----------------------
`id `            |  integer | not null, primary key
`name `          | string   | not null, foreign key, indexed

#### `associations`
- `has_many` taggings
- `has_many` songs (`through` taggings)
--- 