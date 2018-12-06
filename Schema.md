### _proposal_
![schema-graphic](https://lh3.googleusercontent.com/EU8diKyZFi42AIqiVX4isErAlwYP-7PMIhr_N6Vqn6cBPmkpFbc8yNFae-6GXQ2EpTbnuWZZsGkek1FlJBwBXkKexBZY3X9L84WsKVH0FBE82AiuuTSVuaFt52Tl5adQJ-CV2J7jx9NJXWtQ6Yetv_DbVdKyma81QoikgZftLJ7sqR02HKOTdA23gz_fb9MWT9ceq9yR9yD-J5oJvf1eHxwUlwR5f8TUCpFO1xCj16FDKe512CeShjhttaXQG2L6eFVkCl0fXr_TZ_QKx2zjagiYzGgGxPrUodOqmS8vzaPmu8QkDbRdwqhJnrpBsRfl3FANMjxRlXLjHWyCyqUTqjq-JV6-EnF1qRkMdX1DcwoRJijXRtEDe96CNshyIXy62CzBPe_eSl4K_s4oJJZsYxOdfuXmBKf22JNAtCDqF7G9_NSFy7VrDfGXLYtA6aVi5-1emfc_ZBBcwJC9e0cm5t87zCiMyfyUD_V7fAFze1HI608bBKZ20GabmFiV6iUApkEOVRZ_8CMA05fqwqr2bfnFtuy9KuKewosboGTA7X7PKMFE5llzb1_fYQok_z8kCeVc5_KCzv1JU-r7bZ-GkCjBUTybQC1VkIQkLim56kZpn2LwmbHLAxkJil1zYeCj_Tf3ovJ9gG9E91ndcTDitA4S=w1956-h1522-no)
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