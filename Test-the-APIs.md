## Local address

If you run the application on your local machine, the URL to use is

```
http://localhost:3000
```

I will refer to this address as `{{url}}`. So, you can use your address in the following calls to test your APIs. The collections of the tests are available in the GitHub code under the folder `tests`. The collections are available for Postman and Thunder client.

## Posts

Here is the list of APIs for the *Posts*.

## Users

Here is the list of APIs for the *Users*. 

### Register a new user

> POST {{url}}/api/users/register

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
