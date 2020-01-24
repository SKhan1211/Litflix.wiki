# Backend Routes
## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - get all media
* `GET /api/videos/:id` - get media with the given id

### `list_videos`
* `GET /api/users/list_videos` - get user's list of saved media
* `POST /api/users/list_videos` - add media with the given id (in the body) to the current user's list
* `DELETE /api/users/list_videos` - delete media with the given id (in the body) from the current user's list 

### `genres`
* `GET /api/genres` - gets all of the genres
* `GET /api/genres/:id` - gets the genre with the given id, along with all of the the media for that genre

### `Movies`
* `GET /api/movies` - gets only videos which are movies

### `TV Shows`
* `GET /api/shows` - gets only videos which are tv shows