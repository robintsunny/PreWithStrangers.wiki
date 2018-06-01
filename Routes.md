/login
/signup
/feed - events in your hometown if hometown is set
/users/:userId - user profile

/cities - what cities the app functions in 
/cities/:city_id - specific city

/cities/:city_id/users - users with a set hometown

/cities/:city_id/events - events in a city show
/cities/:city_id/events/:eventID - event show with comments
/cities/:city_id/events/new - new event, city and host will be assigned 
/cities/:city_id/events/:eventID/edit - event show


API Endpoints

USERS
GET /api/users - returns the user information for the User Search feature
POST /api/users - sign up

EVENTS
GET /api/:city_id/events - returns relevant events in a city
GET /api/:city_id/events/:event_id - returns event 
POST /api/:city_id/events - creates an event in a city
PATCH /api/:city_id/events/:event_id - edit an event
DELETE /api/:city_id/events/:event_id - remove an event
