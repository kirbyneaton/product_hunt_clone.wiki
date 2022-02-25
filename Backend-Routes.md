# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users` - returns users for the user search feature
- `GET /api/users/:id` - returns a user
- `POST /api/users` - user sign up
- `PATCH /api/user/:id` - user can edit username

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `products`
- `GET /api/products` - returns products for the product search feature and for displaying on the homepage
- `GET /api/products/:id` - returns a product
- `POST /api/products` - creates a new product
- `PATCH /api/products/:id` - edits a product
- `DELETE /api/products/:id` - deletes a product

### `comments`
- `POST /api/comments` - creates a new comment
- `DELETE /api/comments` - deletes a comment