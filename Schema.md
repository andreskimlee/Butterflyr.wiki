Database Schema
## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| prof_photo_id   | string    |                           |
| cover_photo_id  | string    |                           |
| Gender          | string    | not null,                 |
| firstName       | string    | not null,                 | 
| lastName        | string    | not null,                 | 
| DOB             | integer   | not null,                 |
| phone_number    | integer   | not null,                 |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| session_token   | string    | not null, indexed, unique |

indexed on email, unique: true <br>
index on session_token, unique: true 

## friendslist
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, foreign_key |
| other_users_id | integer   | not null, foreign_key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

index on user_id, unique: true <br>
index on other_users_id, unique: true   

## comment
| column name    | data type | details                       |
|----------------|-----------|-------------------------------|
| id             | integer   | not null, primary key         |
| author_id      | integer   | not null, foreign_key,        |
| body           | string    | not null                      |
| post_id        | integer   | not null foreign_key          |
| created_at     | datetime  | not null                      |
| updated_at     | datetime  | not null                      |

index on commentowner_id unique: true <br>
index user_likes unqiue: true 



## Post/status
| column name    | data type | details                       |
|----------------|-----------|-------------------------------|
| id             | integer   | not null, primary key         |
| author_id      | integer   | not null, foreign_key,        |
| comments_id    | integer   | not null foreign_key          |
| body           | string    | not null                      |
| created_at     | datetime  | not null                      |
| updated_at     | datetime  | not null                      |


## likes 

| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null primary key   |
| user_id     | integer   | not null foreign key,  |
|likeable_type| string    | not null               |

index on user_id unique true <br> 
index on status_id unique true <br> 
index on comment_id unique true 