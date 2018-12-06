![schema-graphic](https://lh3.googleusercontent.com/Jv6VOLXLg0mBx8rPhtzg6NmkRJ_vc8yOibmTXZ2EU87ItGROoyl_w4F85Cb2yc2OsksNRRGdgWZR4BAazv5a3Q7gISONBqn5IJ2KVKOV3D0YZ1B64qzWHvrR3xWx4jtHIHHI_hPqKCWC9a6yB1T9HdSTBoYsSdSAyJBsFl_KKab3Bd16ulv0EYNmcGAm-axBJgmbPSMNOibmjcg7i3ZfqjLRlwCFIAo-zq1DwlBtPX74YMCH6Q92sCBhltt1isr8VJA1p97-yZZb1KwOOZkSqerEUldObjEtD3zykoatqIvz6rZ0JakLiJkw4N73bG1kcuHR79X9txRG09gqz_MFT6oW1uAkq0_GqTN8C1K0w0n8Sm3cXOcqvhG676uZKnfDeMAtXEpJT1u6Ddb5L-zazmUVYHK01P6fH19Twx4jh_Jvc24Tqo8m1pgyHDyVPXcN2TeIaSEz2mAxAxOHRVzqOPvYIAcnTUqOujUmOG7-CUs60hQDG96pZ2xL_sLCa802fyhr3dEHst6Og7Z2pF0Jvewle8Fnan9qLb-_AYil9jiQ5avT8fDZqukMLV9zIo5tEoKYFUsSb98bZ2PWpXZ734-4bybQE23JziYvRoj_h_f_zDqf3H8OLaFvbHCUmJesNX2DX-E-3Gv4ZPr3RRrugolI=w2042-h1696-no)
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