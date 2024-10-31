In this document, I explain and discuss this coursework's structure, organization and implementation. The full documentation and source code is available in a public repository on [GitHub](https://github.com/erossini/BirkbeckPiazza).

![image](https://github.com/user-attachments/assets/d800c60a-21e5-4fbd-9ee1-35d750786b06)

## Phase A: Install and deploy software in virtualised environments

On the virtual machine, I have only installed *Docker* in order to pull and run the container from the *Docker Hub*. The application is available, until the November 30th 2024, on this URL:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

### Setup

I created a virtual machine in Google Cloud to host the application. Using Docker, I pull the container created on my local machine from the *Docker Hub* and then run the container. Also, I set Docker to start at the startup of the machine and then run automatically the container for this project.

### APIs

For the API documentation, please see this [document](https://github.com/erossini/BirkbeckPiazza/wiki/API-documentation).

### Project structure

The project has the following structure:

- *models* contains the files related to the database and its structure. 
    - *post* is the MongoDb definition of the fields for a single post
    - *user* is the MongoDb definition of the fields for a single user
- *routes* contains 3 files
    - *auth* provides the API for the user authentication and returns a token if the user is valid
    - *posts* contains all the HTTP verbs for insert, update or retrieve posts
    - *users* contains all the HTTP verbs for insert, update, delete or retrieve users
- *tests* is a folder that contains the definition of the tests for 2 popular clients: Postman and Thunder Client. In each folder, the definition of the environment and the collection for the tests
- *validations* contains the files for the validation of:
    - *authValidations* is responsible for validating the user at the login
    - *postValidation* exposes functions for validating the element of a post before inserting or update
    - *userValidation* expose the function for validating the data related to a user before inserting
    - *verifyToken* is responsible for validating the user token

![image](https://github.com/user-attachments/assets/b7dc0e2b-b643-45f2-92c8-25bc7ca5e6cd)

## Phase B: Enforcing authentication/verification functionalities

As required, almost all the APIs require user authentication to respond. The first call the UI/application has to do is to the *authentication* endpoint to validate the use.

```mermaid
sequenceDiagram
    App->>+APIs: Authenticate a user with Login API
    APIs->>APIs: Validate the user
    APIs-->>-App: Provide the JWT token
    App->>+APIs: Send a request to get posts
    APIs-->>-App: Return the list of posts
```

If the user is validated, the API returns a valid token to use for the next calls. To pass the token, the UI/application has to add in the header of the HTTP request the following value

```
auth-token <token>
```

When a request reaches the APIs, the first activity the code for the API does is to validate the token. If the token is not valid, it returns an error.

By design, the only APIs that don't require authentication are:

- register a new user
- get the list of live posts

## Phase C: Development of Piazza RESTful APIs

As the above, all the APIs require an authenticated user to return valid data. All the required fields are present in the model for posts and users.

## Phase D: Testing your application 

In the [API documentation](https://github.com/erossini/BirkbeckPiazza/wiki/API-documentation), I added all the definitions of the APIs with an example of response. Also, under the folder `tests`, you have the collections for *ThunderClient* and *Postman*.

## Phase E: Deploy your Piazza project into a VM using Docker

The APIs are available on the virtual machine created on Google Cloud. The project provides a Swagger definition at this address

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

For more information about Docker and how I publish the container, see the [this document](https://github.com/erossini/BirkbeckPiazza/wiki/60-%E2%80%90-Docker).

## Phase F: Report your solution in a technical report

This document provides the technical support for the application.

## Phase G: Submit quality scripts

I think the code is quite good. I added the reusable function in a different file to reuse the code. In the `posts` route file, I created a function `retrieveAndCheckPost` and use it in multiple API's implementations to avoid code redundancy.

## Phase H: Go beyond the coursework requirements

Nothing to add