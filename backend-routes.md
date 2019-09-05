### Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `videos`
* `GET /api/videos` - video index
* `GET /api/videos/:id` - show video
* `POST /api/videos` - create video
* `PATCH /api/videos/:id` - edit video
* `DELETE /api/videos/:id` - delete video
### `comments`
* `POST /api/videos/:id/comments` - creates a comment
* `DELETE /api/comments/:id` - delete a comment
### `likes`
* `POST /api/videos/:video_id/likes` - like a video
* `DELETE /api/likes/:id` - delete like of a video
### `dislikes`
* `POST /api/videos/:video_id/dislikes` - dislike a video
* `DELETE /api/dislikes/:id` - delete dislike of a video