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

  has_many :inward_followers, -> { where followed_type: 'user' },   
    class_name: 'Follow',
    foreign_key: :followed_id, 
    dependent: :destroy

  has_many :outward_follows,   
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
  has_many :taggings,   
    class_name: 'Tagging',
    foreign_key: :post_id,
    dependent: :destroy

  has_many :hashtags,
    through: :taggings,
    source: :hashtag

  has_many :likes,  -> { where liked_type: 'post' },   
    class_name: 'Like',
    foreign_key: :liked_id,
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
activity_type     | string    | not null, 
activity_id       | integer   | not null, polymorphic(like, comment, follow)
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

  belongs_to :activity, polymorphic: true   
````

## follows

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
follower_id      | integer   | not null, foreign key (users)
followed_type    | string    | not null,
followed_id      | integer   | not null, polymorphic(user, hashtag)
created_at       | datetime  | not null
updated_at       | datetime  | not null

## Index
````ruby
index on `follower_id` `unique: true` 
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
tag_name         | string    | not null
created_at       | datetime  | not null
updated_at       | datetime  | not null

### Index
````ruby
index on `tag_name` `unique: true` 
````

### Relations    
````ruby
   has_many :posts,
    through: :taggings,
    source: :post
````


## taggings

column name      | data type | details
-----------------|-----------|---------------
id               | integer   | not null, primary key
hashtag_id       | integer   | not null foreign key (hashtags)
post_id          | integer   | not null, foreign key (posts)
created_at       | datetime  | not null
updated_at       | datetime  | not null

````ruby
index on [`hashtag_id`, `post_id`] `unique: true` 
index on `post_id`
````

### Relations 
````ruby
  belongs_to :hashtag,   
    class_name: 'Hashtag',   
    foreign_key: :hashtag_id 

  belongs_to :post,   
    class_name: 'Post',   
    foreign_key: :post_id    
````

## likes

column name  | data type | details
-------------|-----------|---------------
id           | integer   | not null, primary key
liker_id     | integer   | not null, foreign key(user)
liked_type   | string    | not null,
liked_id     | integer   | not null, polymorphic(post, comment)
created_at   | datetime  | not null
updated_at   | datetime  | not null

### Index
````ruby
index on [`liker_id`, `liked_type`, `liked_id`]  `unique: true`
index on [`liked_type`, `liked_id`]
````

### Relations
````ruby
  belongs_to :liker,   
    class_name: 'User',   
    foreign_key: :liker_id  

  belongs_to :liked, polymorphic: true    
````

## comments

column name  | data type | details
-------------|-----------|---------------
id                | integer   | not null, primary key
author_id         | integer   | not null, foreign key(users)
body              | string    | not null, length(2200)
post_id           | integer   | not null, foreign key(post)
parent_comment_id | integer   | null, foreign key(comment)

### Index
````ruby
index on `author_id`
index on `post_id`
index on `parent_comment_id`
````

### Relations
````ruby
  belongs_to :author,   
    class_name: 'User',   
    foreign_key: :author_id  

  belongs_to :post,   
    class_name: 'Post',   
    foreign_key: :post_id 

  belongs_to :parent,   
    class_name: :Comment,
    optional: true

  has_many :comments,   
    foreign_key: :parent_comment_id

  has_many :likes,   
    class_name: 'Like',
    foreign_key: :liked_id
````


[Back](https://github.com/leesavage09/notinstagram/wiki)