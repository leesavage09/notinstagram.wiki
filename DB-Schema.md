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

index on `username` `unique`  
index on `email` `unique`  
index on `session_token` `unique`  

## posts

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
author_id    | integer   | not null, indexed, foreign key (users)
caption      | string    | null length(2200)
image_url    | string    | not null
created_at   | datetime  | not null
updated_at   | datetime  | not null

## notifications

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
action           | string    | not null
source_user_id   | integer   | not null, foreign key (users)
target_user_id   | integer   | not null, foreign key (users)
target_id        | integer   | not null, foreign key (polymorphic)
created_at       | datetime  | not null
updated_at       | datetime  | not null

## follows

## hashtags

## likes

## comments

## chats