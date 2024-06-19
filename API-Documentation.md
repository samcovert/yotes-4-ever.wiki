# Homepage
* GET /

# Users
### Get all users
* GET /users
### Get current user
* GET /users/:user_id
### Login
* POST /auth/login
### Logout
* GET /auth/logout
### Signup
* POST /auth/signup

# Merchandise
### Get all products
* GET /merch
### Product Details
* GET /merch/:productId
### Create a product to sell
* POST /merch/new
### Update product
* PUT /merch/:productId/edit
### Delete Product
* DELETE /merch/:productId

# Cart
### Get cart items
* GET /cart
### Add item to cart
* POST /cart
### Edit item quantity in cart
* PUT /cart/:itemId
### Delete item from cart
* DELETE /cart/:itemId
### Purchase cart
* /cart/purchase/:userId

# Team History
### View team history page
* GET /history
### View specific team details
* GET /history/:teamId
### Add a new team to history
* POST /history/new
### Edit a team's history page
* PUT /history/:teamId/edit
### Delete a teams history
* DELETE /history/:teamId

# News Page
### View all news posts
* GET /news
### View a specific post
* GET /news/:postId
### Create a new post
* POST /news/new
### Add a comment to a post
* POST /news/:postId/comment
### Edit a post
* PUT /news/:postId
### Delete a post
* DELETE /news/:postId

# Memories page
### View all memories
* GET /memories
### View a specific memory
* GET /memories/:memoryId
### Create a new memory
* POST /memories/new
### Add a comment to a memory
* POST /memories/:memoryId/comment
### Edit a memory
* PUT /memories/:memoryId
### Delete a memory
* DELETE /memories/:memoryId