## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - return user's profile page containing favorite items and shops

### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `products`
+ `GET /api/products/:id` - returns product

### `shopping_carts`
+ `GET /api/carts` - returns index of all items in cart
+ `POST /api/carts` - creates item in cart
+ `PATCH /api/carts` - edits item in cart
+ `DELETE /api/carts/:id` - deletes item off of cart

### `reviews`
+ `POST /api/products/reviews/new` - creates a review
+ `PATCH /api/products/reviews/:id` - updates a review
+ `DELETE /api/products/reviews/:id` - deletes a review