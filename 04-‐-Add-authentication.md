The application needs the calls to the APIs to be authenticated with a JWT token.

## What is a JWT token?

A JWT, or JSON Web Token, is a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. 

JWTs can be used in various scenarios, such as web-based authorization and information exchange, where they help in verifying the integrity of the claims contained within them. They consist of three parts: a header, a payload, and a signature, ensuring that the data has not been tampered with and authenticating the sender's identity.

There are a few online tools to inspect what the JWT token contains. The most popular one is [JWT.io](https://jwt.io).

## How to add the authentication?

In this project, the application has a self-created JWT token. The file `auth.js` is designed to verify via the `login` API that the user is valid and present in the database and then returns the token. The token must be passed in the header of every other call. The validation of the token comes from the file `verifyToken.js` under the `validations` folder.

### Libraries

The library `jsonwebtoken` is providing the functionalities to manage the JWT token. So, once the user is verified, the token is created with this code:

```javascript
const token = jsonwebtoken.sign({_id: userToValidate._id}, process.env.TOKEN_SECRET)
```

`userToValidate` is the user from the database and `_id` is the `ID` of the user set by MongoDB. The `process.env.TOKEN_SECRET` is read from the file `.env` when the application starts.

### Verify the token in the APIs

Now, when an API receives a call, it must verify if the call has a valid token in the header. For that, when I define each API, in the `router` function from `express` package, I can pass also the function to verify the header before continuing with the request. For example:

```javascript
const verifyToken = require('../validations/verifyToken.js')

router.get('/', verifyToken, async (req, res) => {
    // code
}
```

## Consume the APIs

After that, I must follow the correct sequence for calling the APIs. 

```mermaid
sequenceDiagram
    App->>+APIs: Authenticate a user with Login API
    APIs->>APIs: Validate the user
    APIs-->>-App: Provide the JWT token
    App->>+APIs: Send a request for the full list of posts with the JWT token
    APIs->>APIs: Validate the token
    App->>+APIs: Send the list of posts
```

### Get a token

The verb `POST` for `/api/auth/login` is expecting a payload like the following one

```json
{
  "username": "test6",
  "password": "Enrico!1975"
}
```

to validate the user. If the user is valid, this API returns a `json` with the token like

```json
{
  "auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2NzE2MzMzMzc4ZjhhYTVkYmQ1NmYxODAiLCJpYXQiOjE3Mjk1MTQ4OTZ9.nCGIZBthOTBZwH4INIcBAadaqxzWZGowgvgJnfn_O2o"
}
```

The `auth-token` is the key that contains the token to pass for the next calls.

![image](https://github.com/user-attachments/assets/f14d0886-d799-4385-a17e-9daa74019464)

### Consume the APIs

In order to call the APIs and get a valid response, in the `headers` of the request, I have to pass the key `auth-token` with the token from the previous call. Without this token, the APIs will return an authentication error.

This is a screenshot of a valid call and the HTTP status is `200`.

![image](https://github.com/user-attachments/assets/dbc81606-5e04-493d-936c-ba558d8b319c)

If the token is not valid, the APIs will return an HTTP status `401` and an `json` error.

![image](https://github.com/user-attachments/assets/dbddbf75-daf3-48f1-a4bd-afd5b67f9df4)
