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
| year             | string    | not null                  |      
| genre_id         | string    | not null                  |      
| created_at       | datetime  | not null                  |   
| updated_at       | datetime  | not null                  | 
* A movie belongs to a genre

## Genres
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |   
| genre       | string    | not null                  |    
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   

## VideoGenres (Joins table)
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |   
| video_genre_id | integer   | not null, indexed      |  
| movie_id    | integer   | not null, indexed         |    
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   
* A movie belongs to a genre
* A genre has many movies

## MyLists
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| id          | integer   | not null, pimary key      |
| user_id     | integer   | not null, indexed         |    
| video_id    | integer   | not null, unique, indexed |  
| created_at  | datetime  | not null                  |   
| updated_at  | datetime  | not null                  |   
* A user's list has many videos
* A video belong's to a list