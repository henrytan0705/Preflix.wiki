### HTML
* GET / StaticPagesControlller#Root 

## API Endpoints

### Users 
* GET /api/users/id - Return user information from database
* POST /api/users - Send sign up information to database

### Session 
* POST /api/session - login with correct credentials
* DELETE /api/session - logout user

### Videos
* GET /api/videos - retrieve all videos
* GET /api/videos/:id - retrieve specific video

### Genre
* GET /api/genre/:genre_id - retrieve all videos of genre type

### List
* GET /api/list - retrieve user's list
* POST /api/list/:video_id - add video to user's list
* DELETE /api/list/:video_id - delete video from user's list

### Search 
* GET /api/search/query - retrieve videos that correspond to query 
* POST /api/search/query - send query for video/videos that want to be searched