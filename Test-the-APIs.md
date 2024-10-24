## Local address

If you run the application on your local machine, the URL to use is

```
http://localhost:3000
```

I will refer to this address as `{{url}}`. So, you can use your address in the following calls to test your APIs. The collections of the tests are available in the GitHub code under the folder `tests`. The collections are available for Postman and Thunder client.

## Swagger

Although this is not required, I added Swagger to the application to easily test it. Swagger is configured to respond to this address:

```
http://localhost:3000/docs
```

This is a screenshot of the Swagger page.

![image](https://github.com/user-attachments/assets/fefb7dda-93e1-4946-b6c3-22f0893ad580)

## Posts

Here is the list of APIs for the *Posts*.

## Users

Here is the list of APIs for the *Users*. 

### Register a new user

> POST {{url}}/api/users/register

*Payload*:

```json
{
  "email": "erossi03@student.birkbeck.ac.uk",
  "username": "test",
  "password": "Test!2024"
}
```

#### Example of response

```json
{
  "username": "test",
  "email": "erossi03@student.birkbeck.ac.uk",
  "password": "Test!2024",
  "_id": "6714d336ee1b82795db4f7ff",
  "createdAt": "2024-10-20T09:53:58.232Z",
  "__v": 0
}
```

![image](https://github.com/user-attachments/assets/8ef6a7ab-3220-4745-a687-19f0c3b96ad3)

### Get all users

> GET {{url}}/api/users

*Payload* not required

#### Example of response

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

### Get user by Id

> GET {{url}}/api/users/{{Id}}

where `{{Id}}` is the Id of the user in the MongoDB.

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