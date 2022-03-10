## user
| Column Name       | Data Type   | Details                                  |
| ------------------| ----------- | ---------------------------------------- |
| `id`              | Integer     | null false, primary key, indexed, unique |
| `username`        | String      | null false, indexed, unique              |
| `email`           | Integer     | null false, indexed, unique              |
| `password_digest` | String      | null false                               |
| `session_token `  | Integer     | null false, indexed, unique              |
| `created_at`      | String      | null false                               |
| `updated_at`      | Integer     | null false                               |

## products
| Column Name       | Data Type   | Details                                  |
| ----------------- | ----------- | -----------------------------------------|
| `id`              | Integer     | null false, primary key, indexed, unique |
| `product_name`    | String      | null false                               |
| `picture_url`     | String      | null false, indexed, unique              |
| `seller_id`       | Integer     | null false                               |
| `description`     | Text        | null false                               |
| `category`        | String      | null false                               |
| `price`           | Integer     | null false                               |
| `stock`           | Boolean     | null false                               |
| `created_at`      | String      | null false                               |
| `updated_at`      | Integer     | null false                               |

index on `[:product_id, :seller_id], unique: true`