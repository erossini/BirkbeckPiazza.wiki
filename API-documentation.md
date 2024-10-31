I added in the code the attributes to generate the `Swagger` documentation. This is available on the following URLs:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

or if you run the project on your local machine:

> [http://localhost:3000/docs/index.html](http://localhost:3000/docs/index.html)

![image](https://github.com/user-attachments/assets/78644c1b-5e4e-49dd-85b1-8b58aede149e)

In from of the partial URL in the following documentation, add the root of the project URL. If you run the project locally use `http://localhost:3000`, otherwise `http://34.39.30.22:8080`.

## Authentication

### POST /api/auth/login

```json
{
  "username": "test6",
  "password": "Enrico!1975"
}
```

## Posts

### GET /api/posts

Get all posts

### POST /api/posts

Add a new post

```json
{
  "title": "Title test3",
  "body": "This is a short body for the post.",
  "topic": "Tech",
  "owner": "6716333378f8aa5dbd56f180",
  "expirationTime": 3600
}
```

### GET /api/posts/{topic}

Get all posts for a specific topic

### GET /api/posts/popular/{topic}

Returns the expired posts for a topic

### GET /api/posts/expired/{topic}

Returns the expired posts for a topic

### PUT /api/posts/{id}/dislike

Add a new dislike to a specific post

```json
{
  "userId": "67153b48d9fa9bcddc10769a"
}
```

### PUT /api/posts/{id}/like

Add a new like to a specific post

```json
{
  "userId": "67153b48d9fa9bcddc10769a"
}
```

### POST /api/posts/{id}/comment

Add a new comment to a specific post

```json
{
  "userId": "67153b48d9fa9bcddc10769a",
  "comment": "This is a new comment"
}
```

## Users

### DELETE /api/users/{userId}

Delete user by `userId`

### GET /api/users/{userId}

Get a user by `userId`

### DELETE /api/users/username/{username}

Delete user by `username`

### DELETE /api/users/email/{email}

Delete user by email

### GET /api/users

Get all users

### POST /api/users/register

Register a new user

```json
{
  "email": "enrico.rossini£@live.com",
  "username": "test6",
  "password": "Enrico!1975"
}
```

### GET /api/users/searchByEmail/{email}

Get a user by email