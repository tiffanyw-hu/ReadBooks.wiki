## Frontend Routes
* /login
* /signup
* /browse
* /browse/book
* /users/:userId
* /users/shelf/:shelfId
* /books
* /books/:bookId

## API Endpoints

### users
* GET /api/users - returns user information 
* POST /api/users - signs up

### reviews
* GET - /api/book/reviews - displays all reviews
* GET - /api/book/reviews/:id - display single review
* POST - /api/book/reviews - creates a review
* PATCH - /api/book/reviews/:id - edits a review
* DELETE - /api/book/reviews/:id - removes a review

### shelves
* GET - /api/shelves - displays all shelves
* GET - /api/shelves/:id - displays specific shelf
* PATCH - /api/shelves/:id - edits a specific shelf
