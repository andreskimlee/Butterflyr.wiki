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

indexed on email, unique: true <br>
index on session_token, unique: true 

## friendslist
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| friend_list_id | integer   | not null, primary key |
| user_id        | integer   | not null, foreign_key |
| other_users_id | integer   | not null, foreign_key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

index on user_id, unique: true <br>
index on other_users_id, unique: true   

## status
| column name    | data type | details                       |
|----------------|-----------|-------------------------------|
| Status_id      | integer   | not null, primary key         |
| status_owner_id| integer   | not null, foreign_key,        |
| user_likes     | integer   | foreign_key, unique           |
| photo_id       | datetime  | foreign_key                   |
| comment_id     | integer   | foreign_key                   |
| created_at     | datetime  | not null                      |
| updated_at     | datetime  | not null                      |

index on user_likes unique:true <br>
index on comment_id

## comment
| column name    | data type | details                       |
|----------------|-----------|-------------------------------|
| comment_id     | integer   | not null, primary key         |
| commentowner_id| integer   | not null, foreign_key,        |
| user_likes     | integer   | foreign_key, unique           |
|reply_comment_id| integer   | foreign_key                   |
| created_at     | datetime  | not null                      |
| updated_at     | datetime  | not null                      |

index on commentowner_id unique: true <br>
index user_likes unqiue: true 


## photos
| column name | data type  | details              |
|-------------|------------|----------------------|
| photo_id    | integer    | not_null primary key |
| owner_id    | integer    | not_null foreign key |
| status_id   | integer    | not null foreign key |

index on owner_id unique: true <br>
index on user_likes unique: true 

## messages
| column name | data type | details                      |
|-------------|-----------|------------------------------|
| message_id  | integer   | not_null primary key, unique |
| user_id     | integer   | not_null primary key,        |
| photo_id    | integer   | not_null primary key         |

index on user_id unique: true <br>
index on photo_id unique: true 

## likes 

| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null primary key   |
| user_id     | integer   | not null foreign key,  |
| status_id   | integer   | not null foreign key   |
| comment_id  | integer   | not null foreign key   |

index on user_id unique true <br> 
index on status_id unique true <br> 
index on comment_id unique true 