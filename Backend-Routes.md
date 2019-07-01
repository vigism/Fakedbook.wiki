# Backend Routes

## HTML Routes
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users`- Returns the logged in user's information
* `POST /api/users`- Signs up a user

### `session`
* `POST /api/session`- logs a user in
* `DELETE /api/session` - logs a user out

### `posts`
* `GET /api/posts`- Returns all posts associated with a user, including it's comments
* `POST /api/posts`- creates a post
* `PATCH /api/posts/:id`- edit a post
* `DELETE /api/posts/:id`- delete a post

### `comments`
* `POST /api/posts/:post_id/comments`- create a comment on a post
* `DELETE /api/comments/:comment_id`- delete a comment

### `friends`
* `POST /api/friends`- add a new friendship
* `PATCH /api/friends/:id` - changes relationship status
* `DELETE /api/friends/:id`- delete a friendship

