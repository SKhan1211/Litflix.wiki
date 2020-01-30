# Backend Routes
## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `movies`
* `GET /api/movies` - get all media
* `GET /api/movies/:id` - get media with the given id
* `GET /api/movies/:genres` - gets movies with specified genre wildcard
* `GET /api/movies/search?q={search_terms}` - gets movies by search terms

### `list_videos`
* `GET /api/list_movies` - get user's list of saved media
* `POST /api/list_movies` - add media with the given id (in the body) to the current user's list
* `DELETE /api/list_movies` - delete media with the given id (in the body) from the current user's list 