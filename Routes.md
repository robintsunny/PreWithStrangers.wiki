# **Routes**

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### **`users`**
* `GET /api/users` - returns _______
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`cities`**
* `GET /api/cities` - returns collection of cities
* `GET /api/cities/:city_id` - returns specific city with event list

### **`events`**
* `GET /api/cities/:city_id/events` - returns events in a specific city
* `GET /api/cities/:city_id/events/:event_id` - returns event 
* `POST /api/cities/:city_id/events` - creates an event in a city
* `PATCH /api/cities/:city_id/events/:event_id` - edit an event
* `DELETE /api/cities/:city_id/events/:event_id` - remove an event
