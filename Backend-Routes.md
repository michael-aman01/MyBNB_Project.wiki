# Backend Routes


## API Endpoints

### `HTML`
+ GET '*path', to: "static_pages#frontend_index

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out


### `listings`
+ `GET /api/listings` - returns relevant bnb offerings (filtered by location)
+ `GET /api/listings/:id` - returns listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing

### `reviews`
+  `GET /api/listings/:listing_id/reviews/:review_id` - returns listing
+ `POST /api/listings/:listing_id/reviews` - create a review for a listing
+ `PATCH /api/listings/:listing_id/reviews/:review_id` - edit a review
+ `DELETE /api/listings/:listing_id/reviews/:review_id` - remove a review from a listing