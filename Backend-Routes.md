## HTML
+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
+ `GET /api/users` - Get all Users
+ `POST /api/users` - Create New User
+ `GET /api/users/:id` - Get user by id

### `likes`
+ `GET /api/users/:id/likes` - Get rooms liked by a specific user (require authentication) 
+ `POST /api/rooms/:id/like` - Create a new like to a specific room (require authentication)
+ `DELETE /api/rooms/:room_id/likes/:id` - Delete the like to a specific room (require authentication)

### `rooms`
+ `GET /api/rooms` - Get all room listings
+ `GET /api/rooms/:id` - Get a specific room information
+ `GET /api/users/:user_id/rooms` - Get all rooms that the specific user has
+ `POST /api/users/:user_id/rooms` - create a new room listing for a specific user (if a user is a host)
+ `PATCH /api/users/:user_id/rooms/:id` - Edit room information that user posted
+ `DELETE /api/users/:user_id/rooms/:id` - Delete room from listing

### `reviews`
+ `GET /api/reviews` - Get all reviews
+ `GET /api/users/:user_id/reviews` - Get all reviews written by a specific user
+ `GET /api/rooms/:room_id/reviews` - Get all reviews for a specific room
+ `POST /api/rooms/:room_id/reviews`- Create a new review for a specific room
+ `PATCH /api/reviews/:id` - Update a specific review
+ `DELETE /api/reviews/:id` - Delete a specific review

### 'reservations'
+ `GET /api/reservations` - Get all reservations
+ `GET /api/reservations/:id` - Get a specific reservation by ID
+ `GET /api/users/:user_id/reservations` - Get all reservations made by a specific user
+ `POST /api/users/:user_id/reservations` - Create a new reservation for a specific user
+ `PATCH /api/users/:user_id/reservations/:id` - Update a specific reservation made by the user
+ `DELETE /api/users/:user_id/reservations/:id` - Cancel a specific reservation made by the user
