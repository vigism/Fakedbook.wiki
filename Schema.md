# Database Schema

## users
| column name    | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| bio| string    | |
| birthday     | datetime | not null |
| location     | string   |          |
| workplace| string    |  |
| hometown| string    |  |
| relationship | string   |          |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## friends

| column name         | data type | details                |
|---------------------|-----------|------------------------|
| id                  | integer   | not null, primary key  |
| user_one            | integer   | not null               |
| user_two            | integer   | not null               |
| relationship_status | string    | not null               |

