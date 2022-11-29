# Back End Routes

users
GET /api/users - returns the user information for the User Search feature
POST /api/users - sign up

listings
GET /api/listings - returns listings
GET /api/listings/:id - returns specific listing
POST /api/listings - creates a new listing
PATCH /api/listings/:id - edit a listing
DELETE /api/listings/:id - remove a listing

reservations
POST /api/listings/:id/reservations - make a reservation
GET /api/listings/:id/reservations/new - make a reservation

reviews
POST ...