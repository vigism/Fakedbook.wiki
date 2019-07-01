# Database Schema

## `users`
| Column Name    | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id   `           | integer   | not null, primary key     |
| `first_name`        | string    | not null, indexed         |
| `last_name`| string    | not null, indexed         |
| `email `          | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `bio`| string    | |
| `birthday `    | datetime | not null |
| `location`     | string   |          |
| `workplace`| string    |  |
| `hometown`| string    |  |
| `relationship` | string   |          |
| `created_at `     | datetime  | not null                  |
| `updated_at `     | datetime  | not null                  |

* user has_many posts
* user has_many friends

## `friends`

| Column Name    | Data Type | Details                   |
|---------------------|-----------|------------------------|
| `id  `                | integer   | not null, primary key  |
| `user_one_id  `          | integer   | not null, indexed, foreign key             |
| `user_two_id `           | integer   | not null, indexed, foreign key               |
| `relationship_status` | boolean    | not null               |

* friend belongs_to user_one(receiver)
* friend belongs_to user_two(sender)

## `comments`

| Column Name    | Data Type | Details                   |
|-------------------|-----------|-----------------------|
| `id   `             | integer   | not null, primary key |
| `post_id `          | integer   |  not null, indexed, foreign key             |
| `parent_comment_id` | integer   |  indexed, foreign key                   |
| `content `          | string    | not null              |

* comment belongs_to a post
* comment can belong to a parent comment

## `posts`
| Column Name    | Data Type | Details                   |
|-------------|-----------|------------------------|
| `id`          | integer   |  not null, primary key |
| `author_id`   | integer   | not null, indexed, foreign key               |
| `profile_id`  | integer   | not null, indexed, foreign key               |
| `content `    | string    | not null               |

* post belongs_to a author(user)
* post belongs_to a profile(user)
* post has_many comments
