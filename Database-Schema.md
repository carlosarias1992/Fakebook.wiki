# Basic Features:

## `users`
   

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| id                   | integer   | not null, primary key          |
| username             | string    | not null, indexed, unique      |
| password_digest      | string    | not null                       |
| session_token        | string    | not null, indexed, unique      |
| first_name           | string    | not null                       |
| last_name            | string    | not null                       |
| birth_date           | datetime  | not null                       |
| gender               | string    | not null                       |
| *interested_in*      | string    |                                |
| *languages*          | string    |                                |
| *religion*           | string    |                                |
| *political_views*    | string    |                                |
| *about_you*          | text      |                                |
| *name_pronunciation* | string    |                                |
| *other_names*        | string    |                                |
| *favorite_quotes*    | text      |                                |
| *website*            | string    |                                |
| created_at           | datetime  | not null                       |
| updated_at           | datetime  | not null                       |
   

## `friends`

   
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| id                  | integer   | not null, primary key          |
| sender_id           | integer   | not null, indexed, foreign_key |
| receiver_id         | integer   | not null, indexed, foreign_key |
| *relationship_type* | string    | not null, `default: "friends"` |
| status              | string    | not null, `default: "pending"` |
| created_at          | datetime  | not null                       |
| updated_at          | datetime  | not null                       |

* `sender_id` references `users`
* `receiver_id` references `users`
* index on `[:user_id, :friend_id], unique: true`
* index on `:friend_id, unique: true`
* `status` includes: `"pending"`, `"approved"`, `"deny"`
* `relationship_type` includes: `"Mother"`, `"Father"`, `"Daughter"`, `"Son"`, `"Sister"`, `"Brother"`, `"Aunt"`, `"Uncle"`, `"Niece"`, `"Nephew"`, `"Cousin (female)"`, `"Cousin (male)"`, `"Grandmother"`, `"Grandfather"`, `"Granddaughter"`, `"Grandson"`, `"Stepsister"`, `"Stepbrother"`, `"Stepmother"`, `"Stepfather"`, `"Stepdaughter"`, `"Stepson"`, `"Sister-in-law"`, `"Brother-in-law"`, `"Mother-in-law"`, `"Father-in-law"`, `"Daughter-in-law"`, `"Son-in-law"`, `"Sibling (gender neutral)"`, `"Parent (gender neutral)"`, `"Child (gender neutral)"`, `"Sibling of Parent (gender neutral)"`, `"Child of Sibling (gender neutral)"`, `"Cousin (gender neutral)"`, `"Grandparent (gender neutral)"`, `"Grandchild (gender neutral)"`, `"Step Sibling (gender neutral)"`, `"Step Parent (gender neutral)"`, `"Step Child (gender neutral)"`, `"Sibling-in-law (gender neutral)"`, `"Parent-in-law (gender neutral)"`, `"Child-in-law (gender neutral)"`, `"Pet (gender neutral)"`

_We don't need a separate index for `sender_id` because the first index automatically adds it for us_

   
## `posts`
   

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| id                 | integer   | not null, primary key          |
| author_id          | integer   | not null, indexed, foreign_key |
| content            | text      | not null                       |
| photo_ids          | integer   | `default: []`, foreign_keys    |
| *publication_type* | string    | `default: "public"`            |
| *feeling_id*       | string    | not null, indexed, foreign_key |
| *background_id*    | integer   | indexed, foreign_key           |
| *life_event*       | boolean   | `default: false`               |
| *event_category*   | string    | not null                       |
| *event_title*      | string    | not null                       |
| *event_type*       | string    |                                |
| *event_date*       | datetime  | not null                       |
| *location_id*      | integer   | indexed, foreign_key           |
| created_at         | datetime  | not null                       |
| updated_at         | datetime  | not null                       |

* `author_id` references `users`
* `location_id` references `locations`
* `photo_id` references `photos`
* `feeling_id` references `feelings`
* `background_id` references `photos`

_`publication_type` includes: `"friends"`, `"public"`, `"private"`_

   
## `comments`

   
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign_key |
| post_id     | integer   | not null, indexed, foreign_key |
| *parent_id* | integer   | not null, indexed, foreign_key |
| content     | text      | not null                       |
| *photo_ids* | integer   | `default: []`, foreign_keys    |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* `post_id` references `posts`
* `parent_id` references `comments`
* `photo_ids` references `photos`

   
## `notifications`
   

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign_key |
| content     | string    | not null                       |
| post_id     | integer   | not null, indexed, foreign_key |
| *page_url*  | string    |                                |
| *type*      | string    | not null                       |
| read        | boolean   | `default: false`               |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`

_`type` includes: `"birthday"`, `"comment"`, `"message"`, `"post"`_

   
## `likes` 
   

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign_key |
| *type*        | string    | `default: "like"`              |
| likeable_id   | integer   | not null, indexed, foreign_key |
| likeable_type | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users`
* index on `[:user_id, :post_id], unique: true`
* index on `:post_id, unique: true`
* `likeable_id` references `comments` or `posts` depending on the `likeable_type`

_We don't need a separate index for `user_id` because the first index automatically adds it for us_
_`type` includes: `"like"`, `"love"`, `"haha"`, `"wow"`, `"sad"`, `"angry"`_

   
## `photos`
   

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign_key |
| *location_id* | integer   | indexed, foreign_key           |
| *album_id*    | integer   | indexed, foreign_key           |
| image_url     | string    | not null                       |
| type          | string    | `default: "photo"`             |
| date_taken    | datetime  |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users`
* `location_id` references `locations`
* `album_id` references `albums`

_`type` includes: `"photo"`, `"cover"`, `"profile"`_
  
> All italicized columns refer to bonus features 

# Bonus Features:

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


## `chat_groups`


| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| id                  | integer   | not null, primary_key          |
| name                | string    | not null                       |
| chat_group_admin_id | integer   | not null, indexed, foreign_key |
| created_at          | datetime  | not null                       |
| updated_at          | datetime  | not null                       |

* `chat_group_admin_id` references `users`


## `tags`
   

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| owner_id      | integer   | not null, indexed, foreign_key |
| tagged_user_id| integer   | not null, indexed, foreign_key |
| *type*        | string    | `default: "like"`              |
| taggable_id   | integer   | not null, indexed, foreign_key |
| taggable_type | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |


* `owner_id` references `users`
* `tagged_user_id` references `users`
