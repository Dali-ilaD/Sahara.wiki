# Backend Routes 

# HTML
* `
    GET / ` - ` StaticPagesController#FrontendIndex
`

# API ENDPOINTS

### `users`

*    `POST /api/users` - creates a new user

### `session`

*    `GET /api/session` - restore session
*    `POST /api/session` - log in
*    `DELETE /api/session` - log out


###  `products`

*    `GET /api/products/:category_id/products` - gets all the products sold in a category
*    `GET /api/products/:id` - gets a product listing and its related reviews
*    `GET /api/products/search?` search function

### `reviews`

*    `POST /api/reviews` - creates a review
*    `PATCH /api/reviews/:id` - updates a review
*    `DELETE /api/reviews/:id` - deletes a review

### `cart_items`


*    `POST /api/cart_items` - adds item to a cart
*    `GET /api/cart_items` - gets a users cart
*    `PATCH /api/cart_items/:id` - updates items in a cart
*    `DELETE /api/cart_items/:id` - deletes items in a cart


