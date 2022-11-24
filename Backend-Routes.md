## Setup
- `rails g controller <`api::` with plural form of table name>`
- edit routes page like the following:
```
Rails.application.routes.draw do
  namespace :api, defaults: { format: :json } do
    resources :<table name> <can leave as is or add a comma then `only: [<methods to include>]` or `except:<methods to exclude>`>
  end

  root to: 'static_pages#root'
end

```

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

### `categories`
+ `GET /api/categories/` - show list of all categories on mooguri
+ `GET /api/categories/:id` - show list of all products associated with one category