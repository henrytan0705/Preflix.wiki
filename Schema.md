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
| cast             | text      | not null                  |  
| year             | string    | not null                  |   
| match_percentage | string    | not null                  |   
| maturity_rating  | string    | not null                  |   
| show_type        | string    | not null                  |   
| genres           | text      | not null                  |   
| duration         | integer   | not null                  |
| on_user_list     | boolean   | not null                  | 
| genre_id         | integer   | not null,         indexed |   
| created_at       | datetime  | not null                  |   
| updated_at       | datetime  | not null                  | 
* show_type - video can be a movie or a show with a series


## Genres
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |   
| genre       | integer   | not null, indexed         |  
| movie_id    | integer   | not null, indexed         |    
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   

## MyLists
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |
| user_id     | integer   | not null, unique, indexed |    
| video_id    | integer   | not null, unique, indexed |  
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   