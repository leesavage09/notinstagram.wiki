## JSON endpoints

### users
* Create user `POST /api/users`

### session
* Login user `POST /api/session`

## JSON endpoints for authorised users

### session 
* Logout user `DELETE /api/session`

### users
* Update user `PATCH /api/users/:id`

### search
* Find users and hashtags by search query `GET /api/search`

### follows
* Follow user `POST /api/users/:id/follow/`
* Follow hashtags `POST /api/hashtags/:id/follow/`

### posts
* Create new post `POST /api/posts`
* Update post `PATCH /api/posts/:id`
* Delete post `DELETE /api/posts/:id`

### like
* Like a post `POST /api/posts/:id/like`
* Unlike a post `DELETE /api/posts/:id/like`
* Like a comment `POST /api/comments/:id/like`
* Unlike a comment `DELETE /api/comments/:id/like`

### comment
* Comment on a post `POST /api/post/:id/comment`
* Delete a comment `DELETE /api/post/:id/comment`

### notifications
* Get users notification `GET /api/notifications`

[Back](https://github.com/leesavage09/notinstagram/wiki)