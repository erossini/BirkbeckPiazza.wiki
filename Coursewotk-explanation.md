In this document, I explain and discuss this coursework's structure, organization and implementation. The full documentation and source code is available in a public repository on [GitHub](https://github.com/erossini/BirkbeckPiazza).

## Phase A: Install and deploy software in virtualised environments

On the virtual machine, I have only installed *Docker* in order to pull and run the container from the *Docker Hub*. The application is available, until the November 30th 2024, on this URL:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

### Setup

I created a virtual machine in Google Cloud to host the application. Using Docker, I pull the container created on my local machine from the *Docker Hub* and then run the container. Also, I set Docker to start at the startup of the machine and then run automatically the container for this project.

### APIs

For the API documentation, please see this [document](https://github.com/erossini/BirkbeckPiazza/wiki/API-documentation).