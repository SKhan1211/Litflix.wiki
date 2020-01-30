## Frontend Routes

My components are organized as follows:
* `Root`
  * `App`
    * `NavBar` (when signed in)
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignForm`
* `/browse`
  * `Media`
  * `MediaIndex`
    * `MediaIndexItem`
* `/browse/genre/movies`
  * `Movies`
  * `MediaIndex`
    * `MediaIndexItem`
* `/latest`
  * `LatestMedia`
  * `MediaIndex`
    * `MediaIndexItem`
* `/my-list`
  * `MyList`
  * `MediaIndex`
    * `MediaIndexItem`
* `/search?q={search_terms}`
  * `SearchIndex`
    * `MediaIndexItem`
* `/logout`
  * `Splash`
* `/watch/:mediaId`
  * `MediaPlayer`