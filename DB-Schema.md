## users

column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, length(30)
username        | string    | not null, length(30), indexed, unique
bio             | text      | null, length(150)
email           | string    | not null, length(254), indexed, unique
session_token   | string    | not null, indexed, unique
password_digest | string    | not null
profile_url     | string    | null
created_at	| datetime  | not null
updated_at	| datetime  | not null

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

## follows

## hashtags

## likes

## comments

## chats