# Schemas 

## `Users`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | not null, primary key |
| `name` | string  | not null  |
| `email`|  string |not null, unique  |
| `password_digest` | string  | not null  |
| `session_token`  | string  | not null, unique  |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |


*    `email, unique: true`
*    `session_token, unique: true`
*    `has_many reviews`
*    `has_many product listings`
*    `has_many cart_items`

## `Products`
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

## `Reviews`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `author_id` | integer  | not null  |
| `product_id`|  integer |not null|
| `review_body` | text  | not null  |
| `rating_score`  | integer  | not null |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |


* `belongs_to author_id`
* `belongs_to product_id`

## `Cart Items`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | not null, primary key |
| `user_id` | integer  | not null, unique  |
| `product_id`|  integer |not null |
| `quantitity` | integer  | not null  |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  |  not null |

* `belongs_to user_id`
* `has_many product_id`



