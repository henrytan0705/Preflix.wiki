## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, pimary key      |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Videos
| column name      | data type | details                   |   
|------------------|-----------|---------------------------|
| id               | integer   | not null, pimary key      |   
| title            | string    | not null, unique, indexed |   
| description      | text      | not null                  |  
| director         | string    | not null, indexed         |   
| cast             | string    | not null                  |   
| match_percentage | string    | not null                  |   
| year             | string    | not null                  |  
| maturity_rating  | string    | not null                  |   
| show_type        | string    | not null                  |   
| genres           | string    | not null                  |   
| duration         | integer   | not null                  |  
| created_at       | datetime  | not null                  |   
| updated_at       | datetime  | not null                  | 
| video_length     | integer   | not null                  |

## Lists
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |   
| user_id     | integer   | not null, unique, indexed |   
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   

## MyLists
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |   
| video_id    | integer   | not null, unique, indexed |  
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   