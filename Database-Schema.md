## `users`
   

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| id                 | integer   | not null, primary key          |
| username           | string    | not null, indexed, unique      |
| password_digest    | string    | not null                       |
| session_token      | string    | not null, indexed, unique      |
| first_name         | string    | not null                       |
| last_name          | string    | not null                       |
| birth_date         | datetime  | not null                       |
| gender             | string    | not null                       |
| interested_in      | string    |                                |
| languages          | string    |                                |
| religion           | string    |                                |
| political_views    | string    |                                |
| about_you          | text      |                                |
| name_pronunciation | string    |                                |
| other_names        | string    |                                |
| favorite_quotes    | text      |                                |
| website            | string    |                                |
| created_at         | datetime  | not null                       |
| updated_at         | datetime  | not null                       |
   

## `friends`

   
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| user_id           | integer   | not null, indexed, foreign_key |
| friend_id         | integer   | not null, indexed, foreign_key |
| relationship_type | string    | not null, `default: "friends"` |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* `user_id` references `users`
* `friend_id` references `users`
* index on `[:user_id, :friend_id], unique: true`
* index on `:friend_id, unique: true`

_We don't need a separate index for `user_id` because the first index automatically adds it for us_

   
## `posts`
   

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| author_id        | integer   | not null, indexed, foreign_key |
| content          | text      | not null                       |
| photo_ids        | integer   | `default: []`, foreign_keys    |
| tag_ids          | integer   | `default: []`, foreign_keys    |
| publication_type | string    | `default: "public"`            |
| feeling_id       | string    | not null, indexed, foreign_key |
| background_id    | integer   | indexed, foreign_key           |
| life_event       | boolean   | `default: false`               |
| event_category   | string    | not null                       |
| event_title      | string    | not null                       |
| event_type       | string    |                                |
| event_date       | datetime  | not null                       |
| location_id      | integer   | indexed, foreign_key           |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* `author_id` references `users`
* `tag_ids` references `users`
* `location_id` references `locations`
* `photo_id` references `photos`
* `feeling_id` references `feelings`
* `background_id` references `backgrounds`

_`publication_type` includes: `"friends"`, `"public"`, `"only_me"`_

   
## `comments`

   
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign_key |
| post_id     | integer   | not null, indexed, foreign_key |
| parent_id   | integer   | not null, indexed, foreign_key |
| tag_ids     | integer   | `default: []`, foreign_keys    |
| content     | text      | not null                       |
| image_url   | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* `tag_ids` references `users`
* `post_id` references `posts`
* `parent_id` references `comments`

   
## `notifications`
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| content     | string    | not null                       |
| post_id     | integer   | not null, indexed, foreign_key |
| page_url    | string    |                                |
| type        | string    | not null                       |
| read        | boolean   | `default: false`               |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`

_`type` includes: `"birthday"`, `"comment"`, `"message"`, `"post"`_

   
## `post_likes` 
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| post_id     | integer   | not null, indexed, foreign_key |
| type        | string    | `default: "like"`              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[:user_id, :post_id], unique: true`
* index on `:post_id, unique: true`

_We don't need a separate index for `user_id` because the first index automatically adds it for us_
_`type` includes: `"like"`, `"love"`, `"haha"`, `"wow"`, `"sad"`, `"angry"`_

   
## `comment_likes`

   
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| comment_id  | integer   | not null, indexed, foreign_key |
| type        | string    | `default: "like"`              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `comment_id` references `comments`
* index on `[:user_id, :comment_id], unique: true`
* index on `:comment_id, unique: true`

_We don't need a separate index for `user_id` because the first index automatically adds it for us_
_`type` includes: `"like"`, `"love"`, `"haha"`, `"wow"`, `"sad"`, `"angry"`_

   
## `photos`
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| tag_ids     | integer   | `default: []`, foreign_keys    |
| location_id | integer   | indexed, foreign_key           |
| album_id    | integer   | indexed, foreign_key           |
| image_url   | string    | not null                       |
| type        | string    | `default: "photo"`             |
| date_taken  | datetime  |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `location_id` references `locations`
* `album_id` references `albums`
* `tag_ids` references `users`

_`type` includes: `"photo"`, `"cover"`, `"profile"`_
   

## `albums`
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| title       | string    | not null                       |
| description | text      |                                |
| tag_ids     | integer   | `default: []`, foreign_keys    |
| date_taken  | datetime  |                                |
| location_id | integer   | indexed, foreign_key           |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `location_id` references `locations`
* `tag_ids` references `users`

   
## `locations`
   

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| city        | string    | not null              |
| state       | string    | not null              |
| country     | string    | not null              |
| description | text      |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

   
## `feelings`

   
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| category    | string    | not null              |
| title       | string    | not null              |
| image_url   | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

   
## `backgrounds`

   
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| image_url   | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

   
## `messages`
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| sender_id   | integer   | not null, indexed, foreign_key |
| receiver_id | integer   | not null, indexed, foreign_key |
| content     | text      | not null                       |
| media_url   | string    |                                |
| read        | boolean   | `default: false`               |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `sender_id` references `users`
* `receiver_id` references `users`