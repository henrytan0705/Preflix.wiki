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

$$$ List
* GET /api/list/vid - retrieve user's list
* DELETE /api/list - delete user's list