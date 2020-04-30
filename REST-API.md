## JSON endpoints

### Users
* Create user `POST /api/users`

### Session
* Login user `POST /api/session`

## JSON endpoints for authorised users

### Session 
* Logout user `DELETE /api/session`

### Users
* Update user `PATCH /api/users/:id`

### Search
* Find users and hashtags by search query `GET /api/search`

### Follows
* Follow user `POST /api/users/:id/follow/`
* Follow hashtags `POST /api/hashtags/:id/follow/`

### Posts
* Create new post `POST /api/posts`
* Update post `PATCH /api/posts/:id`
* Delete post `DELETE /api/posts/:id`

### Like
* Like a post `POST /api/posts/:id/like`
* Unlike a post `DELETE /api/posts/:id/like`
* Like a comment `POST /api/comments/:id/like`
* Unlike a comment `DELETE /api/comments/:id/like`

### Comment
* Comment on a post `POST /api/post/:id/comment`
* Delete a comment `DELETE /api/post/:id/comment`

### Notifications
* Get users notification `GET /api/notifications`

[Back](https://github.com/leesavage09/notinstagram/wiki)