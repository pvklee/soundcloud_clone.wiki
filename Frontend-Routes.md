# Frontend Routes
Components will be organized as follows:
* `Root`
  * `App` 
    * `NavBar`
    * main component
    * `Footer`

The following routes are defined in the main component in `App`:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/discover`
  * `SongIndex`
    * `SongIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `SongIndex`
    * `SongIndexItem`
* `/songs/new`
  * `SongForm`
* `/songs/:songId`
  * `SongShow`
* `/songs/:songId/edit`
  * `SongForm`