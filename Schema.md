# Schemas 

## `users`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | not null, primary key |
| `username` | string  | not null, unique |
| `email`|  string |not null, unique  |
| `password_digest` | string  | not null  |
| `session_token`  | string  | not null, unique  |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |

*    `username, unique: true`
*    `email, unique: true`
*    `session_token, unique: true`
*    `has_many reviews`
*    `has_many product listings`
*    `has_many cart_items`

## `products`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | not null, primary key |
| `seller_id` | integer| not null, foreign key|
| `name` | string  | not null  |
| `description`|  text |not null  |
| `price` | float  | not null  |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |


* `has_many reviews`
* `belongs_to seller`
* `foreign_key: :users`

## `reviews`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `author_id` | integer  | not null, foreign key |
| `product_id`|  integer |not null, foreign key|
| `review_body` | text  | not null  |
| `rating_score`  | integer  | not null |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |


* `belongs_to author_id`
* `foreign_key: :users`
* `belongs_to product_id`
* `foreign_key: :products`

## `cart_items`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | not null, primary key |
| `product_id`|  integer |not null, foreign key |
| `quantitity` | integer  | not null  |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |

* `belongs_to product_id`
* `foreign_key: :products`



