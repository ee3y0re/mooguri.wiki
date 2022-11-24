## Set Up
- `rails g model <SINGULAR NAME FOR TABLE>` to start creating the migration with timestamps creation line and model
- Add to the migration table like so:
```
class Create<Plural Version of Table Name> < ActiveRecord::Migration[6.0]
  def change
    create_table :categories do |t|
      t.<datatype> :<key name assigned to data type>, <`null: false` statement if requiring key>
      t.timestamps
    end

    add_index <plural version of table name>, :<key name assigned to data type to be indexed>, <`unique: true` if wanting the table to not have repeated instances>
  end
end
```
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

