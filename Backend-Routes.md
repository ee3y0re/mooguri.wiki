# HTML
+ `GET /` - `StaticPagesController#root`

# API Endpoints

## `users`
+ `GET /api/users/:id` - return user's profile page containing favorite items and shops

## `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

## `products`
+ `GET /api/products/:id` - returns product

## `shopping_carts`
+ 

## `reviews`
+ `POST /api/products/reviews/new` - creates a review
+ `PATCH /api/products/reviews/:id` - updates a review
+ `DELETE /api/products/reviews/:id` - deletes a review