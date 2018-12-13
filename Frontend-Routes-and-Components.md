### The component hierarchy:

* `Root`
   * `App`
      * `NavBar`
      * `(main component goes here)`
      * `Footer`
 ---
##### The following routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`.
* `/splash`
  * `Splash`
---
* `/splash/login`
  * `SessionForm`
* `/splash/signup`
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
  * `CommentIndex`
    * `CommentIndexItem` - returns comments that belong to the `songId`
* `/songs/:songId/edit`
   * `SongForm`
---
* `/artists/:artistId`
  * `ProfileComponent`
    * `SongIndex`
      * `SongIndexItem`
          - Logged-in users can see all of their songs