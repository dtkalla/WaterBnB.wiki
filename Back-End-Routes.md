# Back End Routes

## HTML 
`GET /` - `StaticPagesController#root`
## API Endpoints

### `users`  
`GET /api/users` - returns the user information for the User Search feature  
`POST /api/users` - sign up  

### `listings`  
`GET /api/listings` - returns listings  
`GET /api/listings/:id` - returns specific listing  
`POST /api/listings` - creates a new listing  
`PUT /api/listings/:id` - edit a listing  
`DELETE /api/listings/:id` - remove a listing  

### `reservations`  
`POST /api/reservations` - make a reservation  
`GET /api/reservations/new` - make a reservation  

### `reviews`  
`POST /api/reviews` - make a review  
`GET /api/reviews` - return reviews  