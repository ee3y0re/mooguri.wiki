## `users`
| Column Name       | Data Type | Details                                |
| ------------------| ----------| -------------------------------------- |
| `id`              | integer   | not null, primary key, indexed, unique |
| `username`        | string    | not null, indexed, unique              |
| `email`           | string    | not null, indexed, unique              |
| `password_digest` | string    | not null                               |
| `session_token `  | string    | not null, indexed, unique              |
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many sold_products`
+ `has_many shopping_carts`
+ `has_many comments`

## `products`
| Column Name      | Data Type | Details                               |
| -----------------| ----------| --------------------------------------|
| `id`             | integer   | not null, primary key, indexed, unique|
| `product_name`   | string    | not null                              |
| `description`    | text      | not null                              |
| `price`          | float     | not null                              |
| `category`       | string    | not null                              |
| `seller_id`      | integer   | not null, indexed, foreign key        |
| `availability`   | integer   | not null                              |
| `created_at`     | datetime  | not null                              |
| `updated_at`     | datetine  | not null                              |

+ `seller_id` references `user`
+ index on `seller_id`
+ `belongs_to seller`
+ `has_many shopping_carts`
+ `has_many comments`

## `shopping_cart`
| Column Name       | Data Type | Details                           |
|-------------------|-----------|-----------------------------------|
| `id`              | integer   | primary key, indexed, unique      |
| `buyer_id`        | integer   | foreign key, foreign key, indexed |
| `product_id`      | integer   | foreign key, foreign key, indexed |
| `created_at`      | datetime  |                                   |
| `updated_at`      | datetime  |                                   |

+ `buyer_id` references `users`
+ `product_id` references `products`
+ index on `buyer_id`
+ index on `product_id`
+ `belongs_to buyer`
+ `belongs_to products`

## `reviews`
| Column Name    | Data Type | Details                                |
|----------------|-----------|----------------------------------------|
| `id`           | integer   | not null, primary key, indexed, unique |
| `body`         | text      | not null                               |
| `reviewer_id`  | integer   | not null, foreign key, indexed         |
| `product_id`   | integer   | not null, foreign key, indexed         |
| `created_at`   | datetime  | not null                               |
| `updated_at`   | datetime  | not null                               |

+ `reveiwer_id` references `users`
+ `product_id` references `products`
+ index on `reviwer_id, unique: true`
+ index on `product_id, unique: true`
+ `belongs_to reviewer`
+ `belongs_to product`

