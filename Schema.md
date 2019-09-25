Database Schema
## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| session_token   | string    | not null, indexed, unique |

indexed on email, unique: true
index on session_token, unique: true 

##friendslist

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| friend_list_id | integer   | not null, primary key |
| user_id        | integer   | not null, foreign_key |
| other_users_id | integer   | not null, foreign_key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |