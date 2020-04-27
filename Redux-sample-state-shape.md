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

## User errors
  errors: {
    user: {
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

== Session

  session: {
    user: {
      id: 4,
      email: 'someone@gmail.com',
      username: 'someone',
      name: 'Some Name',
      bio: 'This is my bio',
      profile_url: null
    }
  }

  posts: {
    34: {
      id: 34,
      author_id: 4,
      body: 'text'
      image_url:  '###'      
    }
  }
