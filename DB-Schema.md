## users

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, length(30)
username        | string    | not null, length(30)
bio             | text      | null, length(150)
email           | string    | not null, length(254)
session_token   | string    | not null
password_digest | string    | not null
profile_url     | string    | null
created_at	| datetime  | not null
updated_at	| datetime  | not null

index on `username` `unique: true`  
index on `email` `unique: true`  
index on `session_token` `unique: true`  

has_many 
posts
notifications
follows
followers

## posts

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
author_id    | integer   | not null, foreign key (users)
body      | string    | null, length(2200)
image_url    | string    | not null
created_at   | datetime  | not null
updated_at   | datetime  | not null

index on `[author_id, created_at]` 

belongs_to
author

has_many
hastags
likes
comments


## notifications

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
source_user      | integer   | not null, foreign key (users)
notify_user      | integer   | not null, foreign key (users)
target_type      | string    | not null, type(like-post, like-comment, comment-post, follow-user)
target_id        | integer   | not null, foreign key (polymorphic(post, comment, user))
created_at       | datetime  | not null
updated_at       | datetime  | not null

index on `[target_user, created_at]`  

## follows

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
user_id          | integer   | not null, foreign key (users)
followed_type    | string    | not null, type(user, hashtag)
followed_id      | integer   | not null, foreign key (polymorphic(user, hashtag))
created_at       | datetime  | not null
updated_at       | datetime  | not null

index on `user_id` `unique: true` 
index on `followed_id` `unique: true`  

## hashtags

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
tag              | string    | not null
created_at       | datetime  | not null
updated_at       | datetime  | not null

index on `tag` `unique: true` 

## likes

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
liker_id     | integer   | not null, foreign key(user)
target_type  | string    | not null, type(post/comment)
target_id    | integer   | not null, foreign key (polymorphic(post/comment))
created_at   | datetime  | not null
updated_at   | datetime  | not null

index on `liker_id`
index on `target_id`

## comments

column name  | data type | details
-------------|-----------|---------------
id                | integer   | not null, primary key
author_id         | integer   | not null, foreign key(users)
body              | string    | not null, length(2200)
target_post       | integer   | not null, foreign key(post)
target_comment    | integer   | null, foreign key(comment)

index on `author_id`
index on `target_post`

[Back](https://github.com/leesavage09/notinstagram/wiki)