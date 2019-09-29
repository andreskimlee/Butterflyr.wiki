# HTML
* GET / StaticPagesController#root

# API Endpoints

## Users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## Comment
* GET /api/comments - returns relevant comment (filtered by data/params)
* GET /api/comments/:id - returns comment
* POST /api/comments - creates a comment
* PATCH /api/comments/:id - edit a comment
* DELETE /api/comments/:id - remove a comment

## Post
* GET /api/posts - returns relevant post (filtered by data/params)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

## likes
* POST /api/comments/:comment_id/likes - like a comment
* DELETE /api/comments/:comment_id/likes - unlike a comment
* POST /api/posts/:post_id/likes - like a comment
* DELETE /api/posts/:post_id/likes - unlike a comment

## Friends
* POST /api/friends/:user_id/ - add friend
* DELETE /api/friends/:comment_id/ - delete friend
* GET /api/friends/ - get Friend list
* GET /api/friends/ - get releveant friends(filtered by data/params)