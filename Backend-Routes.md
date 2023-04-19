# Backend Routes 

# HTML
* `
    GET / ` - ` StaticPagesController#FrontendIndex
`

# API ENDPOINTS

### `users`

*    `POST /api/users` - creates a new user

###  `products`

*    `GET /api/products/:category_id/products` - gets all the products sold in a category
*    `GET /api/products/:id` - gets a product listing and its related reviews

### `reviews`

*    `POST /api/reviews` - creates a review
*    `PATCH /api/reviews/:id` - updates a review
*    `DELETE /api/reviews/:id` - deletes a review

### `cart items`


*    `POST /api/cart` - adds item to a cart
*    `GET /api/cart/:id` - gets a users cart
*    `PATCH /api/cart/:id` - updates items in a cart
*    `DELETE /api/cart/:id` - deletes items in a cart


