## HTML

* `GET` to `/` directs us to `StaticPagesController#root`

## API Endpoints

### `users`

* `GET` to `/api/users/:id` returns user information corresponding for the specified user as per the `:id` wildcard. 
* `GET` to `/api/users` returns all users. 
* `POST` to `/api/users` - sign up.

### `session`

* `POST` to `/api/session` - log in.
* `DELETE` to `/api/session` - log out.

### `posts`

* `GET` to `/api/posts` returns post information that corresponds to the passed `params`. 
* `GET` to `/api/posts/:id` returns information for a specific post. 
* `POST` to `/api/posts` creates a new post. 
* `PATCH` to `/api/posts/:id` edits a specific post. 
* `DELETE` to `/api/posts/:id` removes a specific post. 

### `likes`

* `POST` to `/api/posts/:post_id/likes` allows us to like a post
* `DELETE` to `/api/posts/:post_id/likes` unlikes a post 
* `POST` to `/api/comment/:comment_id/likes` allows us to like a comment
* `DELETE` to `/api/comment/:comment_id/likes` unlikes a comment

### `friends`

* `GET` to `/api/users/:user_id/friends` returns all friends of the specified user
* `DELETE` to `/api/users/:user_id/friends/:id` removes a friendship connection between two users

### `photos`

* `GET` to `/api/users/:user_id/photos` returns all photos for the specified user
* `DELETE` to `/api/users/:user_id/photos/:id` removes a specific picture belonging to the specified user