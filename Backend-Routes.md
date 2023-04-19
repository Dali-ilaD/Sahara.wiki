# Backend Routes 

# HTML
* `
    GET / ` - ` StaticPagesController#FrontendIndex
`

# API ENDPOINTS

### `users`


*    `POST /api/users` - creates a new user
*    `GET /api/users/:id` - gets a user information
*    `PATCH /api/users/:id` - updates a users information
*    `DELETE /api/users/:id` - delete a users account

###  `products`

*    `GET /api/products/:seller_id/products` - gets all the products sold by a seller
*    `GET /api/products/:id` = gets a product listing
*    `POST /api/products` - creates a product listing
*    `PATCH /api/products/:id` - updates a product listing
*    `DELETE /api/products/:id` - deletes a product listing

### `reviews`


*    `POST /api/reviews` - creates a review
*    `PATCH /api/reviews/:id` - updates a review
*    `DELETE /api/reviews/:id` - deletes a review

### `cart items`


*    `POST /api/cart` - adds item to a cart
*    `GET /api/cart/:id` - gets a users cart
*    `PATCH /api/cart/:id` - updates items in a cart
*    `DELETE /api/cart/:id` - deletes items in a cart


