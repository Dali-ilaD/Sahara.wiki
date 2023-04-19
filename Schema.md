# Schemas 

## `Users`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `name` | string  | notnull  |
| `email`|  string |notnull, unique  |
| `password_digest` | string  | notnull  |
| `session_token`  | string  | notnull, unique  |
| `created_at`  | datetime  |  notnull |
| `updated_at`  | datetime  |  notnull |


*    `email, unique: true`
*    `session_token, unique: true`
*    `has_many reviews`
*    `has_many product listings`
*    `has_many cart_items`

## `Products`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `seller_id` | integer| notnull, foreignkey|
| `name` | string  | notnull  |
| `description`|  text |notnull  |
| `price` | float  | notnull  |
| `created_at`  | datetime  |  notnull |
| `updated_at`  | datetime  |  notnull |


* `has_many reviews`
* `belongs_to seller`

## `Reviews`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `author_id` | integer  | notnull  |
| `product_id`|  integer |notnull|
| `review_body` | text  | notnull  |
| `rating_score`  | integer  | notnull |
| `created_at`  | datetime  |  notnull |
| `updated_at`  | datetime  |  notnull |


* `belongs_to author_id`
* `belongs_to product_id`

## `Cart Items`
|  **Column name** | **Data Type**  | **Details**  |
|---|---|---|
| `id` | integer  | notnull, primary key |
| `user_id` | integer  | notnull, unique  |
| `product_id`|  integer |notnull |
| `quantitity` | integer  | notnull  |
| `created_at`  | datetime  |  notnull |
| `updated_at`  | datetime  |  notnull |

* `belongs_to user_id`
* `has_many product_id`



