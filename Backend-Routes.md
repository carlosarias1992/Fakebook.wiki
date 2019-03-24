## HTML

* `GET` to `/` directs us to `StaticPagesController#root`

## API Endpoints

### `users`

* `GET` to `/api/users` returns user information corresponding to the specified user. 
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

* `POST` to `/api/likeable/:likeable_id/likes` allows us to like a post or a comment (likeable component)
* `DELETE` to `/api/likeable/:likeable_id/likes` unlikes a post or a comment