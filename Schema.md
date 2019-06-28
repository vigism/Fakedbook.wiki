# Database Schema

## users
| coulumn name    | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unqiue |
| birthday     | datetime | not null |
| location     | string   |          |
| relationship | string   |          |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## profiles
| coulumn name | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |