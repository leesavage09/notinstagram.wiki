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
      follows: [33,77,33], 
    }
  }
````

## Normalized entities
````js
  entities: {
    profiles: {
      id: 42,
      email: 'someone@gmail.com',
      username: 'someone',
      name: 'Some Name',
      bio: 'This is my bio',
      profile_url: null,
      posts: [34,57,95],
      followers: [34,62,34],
      follows: [23,37],
    }
  }
````