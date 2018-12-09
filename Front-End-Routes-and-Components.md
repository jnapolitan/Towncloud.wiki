### The component hierarchy:

* `Root`
   * `App`
      * `NavBar`
      * `(main component goes here)`
      * `Footer`
 ---
##### The following routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`.
* `/`
  * `Splash`
---
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
---
`users` mapped as `artists`
* `/artists`
  * `ArtistIndex`
    * `ArtistIndexItem` - returns relevant artists (filtered by location and tag in `data`/`params`)
* `/artists/new`
  * `ArtistForm`
* `/artists/:artistId`
  * `ArtistShow`
    * `SongIndex`
      * `SongItem`
* `/aritsts/:artistId/edit`
   * `ArtistForm`
---
* `/songs`
  * `SongIndex` 
    * `SongIndexItem` - returns relevant songs (filtered by location and tag in `data`/`params`)
* `/songs/new`
  * `SongForm`
* `/songs/:songId`
  * `SongShow`
* `/songs/:songId/edit`
   * `SongForm`
---
* `/tags`
  * `TagIndex` 
    * `TagIndexItem`
* `/tags/new`
  * `Tag`
* `/tags/:songId`
  * `TagShow`
* `/tags/:tagId/edit`
   * `TagForm`
---
* `/users/:userId`
  * `ProfileComponent`
    * `SongIndex`
      * `SongIndexItem`
          - Logged-in users can see all of their songs