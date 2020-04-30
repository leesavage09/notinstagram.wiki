## Errors

### Sesion errors
````js
  errors: {
    session: {
      auth: [
        'username or password incorect'
      ]
    }
  }
````

### Signup errors
````js
  errors: {
    signup: {
      username: [
        'Username can only use letters, numbers, underscores and periods'
      ],
      email: [
        'You must have an email address'
      ],
      password: [
        'Password must be at least 6 characters long'
      ]
    }
  }
````

## Authorisation
````js
  auth: {
    user: {
      id: 20,
      email: 'someone@gmail.com',
      username: 'someone',
      name: 'Some Name',
      bio: 'This is my bio',
      profile_url: null,
      notifications: [16,17,18,19],  
      posts: [16,43,74],
      followers: [36,74,83],
      followed_users: [33,77,33],
      followed_tags: [2] 
    }
  }
````

## Normalized entities

### Profiles
````js
  entities: {
    profiles: {
      id: 42 {
        username: 'someone',
        name: 'Some Name',
        bio: 'This is my bio',
        image_url: null,
        posts: [34,57,95],
        followers: [34,62,34],
        followed_users: [23,37],
        followed_tags: [6,2]
      }
      id: 43 {
        ....
      }
    }
  }
````

### Posts
````js
  entities: {
    posts: {
      id: 22 {
        author: 5,
        image_url: '###/some.jpg',
        body: 'this is the post body',
        created: '1 Hour ago',
        hashtags: [34,57,95], 
        likes: {
          id: 6 {
            liker: 5
          }
          id: 54 {
            liker: 9
          }
        }
        comments: {
          id: 53 {
            author: 3,
            body: 'this is the comment',
            comments: {
              id: {
                ...
              }
            }
            likes: {
              id: 8 {
                liker: 14
              }
            }
          }
          id: 77 {
            ...
          }
        }
      }
      id: 26 {
        ....
      }
    }
  }
````

### Notifications
````js
  entities: {
    notifications: {
      id: 6 {
        source_user: 5,
        subject_type: 'like',
        subject_id: 66
      }
      id: 7 {
        source_user: 2,
        subject_type: 'follow',
        subject_id: 10
      }
      id: 8 {
        source_user: 5,
        subject_type: 'comment',
        subject_id: 66
      }
    }
  }
````


### Hashtags
````js
  entities: {
    hashtags: {
      id: 6 {
        name: '#notinstagram',
        posts: [3,6,86,34]
      }
      id: 32 {
        ....
      }
    }
  }
````




[Back](https://github.com/leesavage09/notinstagram/wiki)