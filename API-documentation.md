## Local address

If you run the application on your local machine, the URL to use is

```
http://localhost:3000
```

I will refer to this address as `{{url}}`. So, you can use your address in the following calls to test your APIs. The collections of the tests are available in the GitHub code under the folder `tests`. The collections are available for Postman and Thunder client.

## Swagger

Although this is not required, I added Swagger to the application to easily test it. Swagger is configured to respond to this address:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

or if you run the project on your local machine:

> [http://localhost:3000/docs/index.html](http://localhost:3000/docs/index.html)

This is a screenshot of the Swagger page.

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

#### Example of response

```json
{
  "auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NzE2MzMzMzc4ZjhhYTVkYmQ1NmYxODAiLCJpYXQiOjE3MzAzODUzMTN9.m28bba6wNeJPYiwqBwNMGAf66ZP0qiGncxCha8QHhX4"
}
```

## Posts

### GET /api/posts

Get all posts

#### Example of response

```json
[
  {
    "_id": "67176eecfc02abe66787e430",
    "title": "Title test2",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-11-16T09:22:52.472Z",
    "status": "Live",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [
      "67153b48d9fa9bcddc10769a"
    ],
    "dislikes": [],
    "comments": [
      {
        "_id": "671a20ef9c9cbece6c474c40",
        "comment": "This is a new comment",
        "timestamp": "2024-10-24T10:26:55.262Z"
      }
    ],
    "__v": 0,
    "commentsCount": 1
  },
  {
    "_id": "6717a96de01ae016e5517672",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-10-23T01:32:29.001Z",
    "status": "Expired",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0,
    "commentsCount": 0
  },
  {
    "_id": "671a0cabf8337a05f31cd497",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-10-26T21:00:27.845Z",
    "status": "Live",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0,
    "commentsCount": 0
  }
]
```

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

#### Example of response

```json
{
  "title": "Title test3",
  "body": "This is a short body for the post.",
  "topic": "Tech",
  "expirationTime": "2024-11-03T03:25:22.613Z",
  "status": "Live",
  "owner": "6716333378f8aa5dbd56f180",
  "likes": [],
  "dislikes": [],
  "_id": "6723a162c33f44c1b0065839",
  "comments": [],
  "__v": 0
}
```

### GET /api/posts/{topic}

Get all posts for a specific topic

#### Example of response

> /api/posts/Tech

```json
[
  {
    "_id": "67176eecfc02abe66787e430",
    "title": "Title test2",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-11-16T09:22:52.472Z",
    "status": "Live",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [
      "67153b48d9fa9bcddc10769a"
    ],
    "dislikes": [],
    "comments": [
      {
        "_id": "671a20ef9c9cbece6c474c40",
        "comment": "This is a new comment",
        "timestamp": "2024-10-24T10:26:55.262Z"
      }
    ],
    "__v": 0,
    "commentsCount": 1
  },
  {
    "_id": "6717a96de01ae016e5517672",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-10-23T01:32:29.001Z",
    "status": "Expired",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0,
    "commentsCount": 0
  },
  {
    "_id": "671a0cabf8337a05f31cd497",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-10-26T21:00:27.845Z",
    "status": "Live",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0,
    "commentsCount": 0
  },
  {
    "_id": "6723a162c33f44c1b0065839",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-11-03T03:25:22.613Z",
    "status": "Live",
    "owner": {
      "_id": "6716333378f8aa5dbd56f180",
      "username": "test6"
    },
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0,
    "commentsCount": 0
  }
]
```

### GET /api/posts/popular/{topic}

Returns the expired posts for a topic

#### Example of response

> /api/posts/popular/Tech

```json
{
  "_id": "67176eecfc02abe66787e430",
  "title": "Title test2",
  "body": "This is a short body for the post.",
  "topic": "Tech",
  "expirationTime": "2024-11-16T09:22:52.472Z",
  "status": "Live",
  "owner": "6716333378f8aa5dbd56f180",
  "likes": [
    "67153b48d9fa9bcddc10769a"
  ],
  "dislikes": [],
  "comments": [
    {
      "comment": "This is a new comment",
      "_id": "671a20ef9c9cbece6c474c40",
      "timestamp": "2024-10-24T10:26:55.262Z"
    }
  ],
  "__v": 0
}
```

### GET /api/posts/expired/{topic}

Returns the expired posts for a topic

#### Example of response

> /api/posts/expired/Tech

```json
[
  {
    "_id": "6717a96de01ae016e5517672",
    "title": "Title test3",
    "body": "This is a short body for the post.",
    "topic": "Tech",
    "expirationTime": "2024-10-23T01:32:29.001Z",
    "status": "Expired",
    "owner": "6716333378f8aa5dbd56f180",
    "likes": [],
    "dislikes": [],
    "comments": [],
    "__v": 0
  }
]
```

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

#### Example of response

> /api/posts/67176eecfc02abe66787e430/comment

```json
{
  "_id": "67176eecfc02abe66787e430",
  "title": "Title test2",
  "body": "This is a short body for the post.",
  "topic": "Tech",
  "expirationTime": "2024-11-16T09:22:52.472Z",
  "status": "Live",
  "owner": "6716333378f8aa5dbd56f180",
  "likes": [
    "67153b48d9fa9bcddc10769a"
  ],
  "dislikes": [],
  "comments": [
    {
      "comment": "This is a new comment",
      "_id": "671a20ef9c9cbece6c474c40",
      "timestamp": "2024-10-24T10:26:55.262Z"
    }
  ],
  "__v": 0
}
```

## Users

### DELETE /api/users/{userId}

Delete user by `userId`

### GET /api/users/{userId}

Get a user by `userId`

#### Example of response

> GET {{url}}/api/users/6714fec0f0078e119daed2bf

```json
{
  "_id": "6714fec0f0078e119daed2bf",
  "username": "test",
  "email": "erossi03@student.birkbeck.ac.uk",
  "password": "Test!2024",
  "createdAt": "2024-10-20T12:59:44.774Z",
  "__v": 0
}
```

### DELETE /api/users/username/{username}

Delete user by `username`

### DELETE /api/users/email/{email}

Delete user by email

### GET /api/users

Get all users

#### Example of the response

```json
[
  {
    "_id": "6714fec0f0078e119daed2bf",
    "username": "test",
    "email": "erossi03@student.birkbeck.ac.uk",
    "password": "Test!2024",
    "createdAt": "2024-10-20T12:59:44.774Z",
    "__v": 0
  },
  {
    "_id": "6714ff7ce59b3af2b2bf52fa",
    "username": "test",
    "email": "enrico.rossini.uk@live.com",
    "password": "Test!2024",
    "createdAt": "2024-10-20T13:02:52.164Z",
    "__v": 0
  }
]
```

### POST /api/users/register

Register a new user

```json
{
  "email": "enrico.rossini£@live.com",
  "username": "test6",
  "password": "Enrico!1975"
}
```

#### Example of response

```json
```

### GET /api/users/searchByEmail/{email}

Get a user by email

#### Example of response

```json
```