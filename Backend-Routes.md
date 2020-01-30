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

### `list_videos`
* `GET /api/users/list_videos` - get user's list of saved media
* `POST /api/users/list_videos` - add media with the given id (in the body) to the current user's list
* `DELETE /api/users/list_videos` - delete media with the given id (in the body) from the current user's list 

### `genres`
* `GET /api/genres` - gets all of the genres
* `GET /api/genres/:id` - gets the genre with the given id, along with all of the the media for that genre