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

### Index
````ruby
index on `username` `unique: true`  
index on `email` `unique: true`  
index on `session_token` `unique: true` 
````

### Relations
````ruby
  has_many :posts,
    class_name: 'Post',
    foreign_key: :author_id,
    dependent: :destroy

  has_many :notifications,
    class_name: 'Notification',
    foreign_key: :notified_user,
    dependent: :destroy

  has_many :followers, -> { where followed_entity: 'user' },   
    class_name: 'Follow',
    foreign_key: :followed_id, 
    dependent: :destroy

  has_many :follows,   
    class_name: 'Follow',
    foreign_key: :follower_id,
    dependent: :destroy
````


## posts

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
author_id    | integer   | not null, foreign key (users)
body         | string    | null, length(2200)
image_url    | string    | not null
created_at   | datetime  | not null
updated_at   | datetime  | not null

### Index
````ruby
index on `author_id`   
index on `created_at'   
````

### Relations
````ruby
  has_many :hashtags,   
    class_name: 'Hashtag',
    foreign_key: :post_id,
    dependent: :destroy

  has_many :likes,  -> { where entity_type: 'post' },   
    class_name: 'Like',
    foreign_key: :entity_id,
    dependent: :destroy

  has_many :comments,   
    class_name: 'Comment',
    foreign_key: :post_id,
    dependent: :destroy

  belongs_to :author,   
    class_name: 'User',   
    foreign_key: :author_id    
````

## notifications

column name       | data type | details
------------------|-----------|---------------
id                | integer   | not null, primary key
source_user_id    | integer   | not null, foreign key (users)
notified_user_id  | integer   | not null, foreign key (users)
notification_type | string    | not null, type(post-like, comment-like, comment-post, followed-user)
entity_id         | integer   | not null, foreign key (polymorphic(post, comment, follow))
created_at        | datetime  | not null
updated_at        | datetime  | not null

### Index
````ruby
index on `[notified_user, created_at]`  
````

### Relations
````ruby
  belongs_to :notified_user,   
    class_name: 'User',   
    foreign_key: :notified_user_id     

  belongs_to :source_user,   
    class_name: 'User',   
    foreign_key: :source_user_id  
````

## follows

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
follower_id      | integer   | not null, foreign key (users)
followed_type    | string    | not null, type(user, hashtag)
followed_id      | integer   | not null, foreign key (polymorphic(user, hashtag))
created_at       | datetime  | not null
updated_at       | datetime  | not null

## Index
````ruby
index on `user_id` `unique: true` 
index on `followed_id` `unique: true` 
````

### Relations
````ruby
  belongs_to :follower,   
    class_name: 'User',   
    foreign_key: :follower_id  

  belongs_to :followed, polymorphic: true    
````

## hashtags

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
name             | string    | not null
post_id          | integer   | not null, foreign key (posts)
created_at       | datetime  | not null
updated_at       | datetime  | not null

index on [`name`, `post_id`] `unique: true` 

belongs_to post

hasmany followers  ? can you see who is following a hastag

## likes

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
liker_id     | integer   | not null, foreign key(user)
entity_type  | string    | not null, type(post/comment)
entity_id    | integer   | not null, foreign key (polymorphic(post/comment))
created_at   | datetime  | not null
updated_at   | datetime  | not null

index on [`liker_id`, `entity_type`, `entity_id`]  `unique: true`
index on [`entity_type`, `entity_id`]

belongs_to liker

## comments

column name  | data type | details
-------------|-----------|---------------
id                | integer   | not null, primary key
author_id         | integer   | not null, foreign key(users)
body              | string    | not null, length(2200)
post_id           | integer   | not null, foreign key(post)
parent_comment_id | integer   | null, foreign key(comment)

index on `author_id`
index on `target_post`

belongs_to author, post, comment

has_many likes, comments

[Back](https://github.com/leesavage09/notinstagram/wiki)



````ruby
belongs_to :author,   
    class_name: 'User',   
    foreign_key: :author_id ,
    dependent: :destroy,   
    optional: true,   
    polymorphic: true      
````


notification missing assosation for entity - also rename entity