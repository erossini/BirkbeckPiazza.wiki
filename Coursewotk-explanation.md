In this document, I explain and discuss this coursework's structure, organization and implementation. The full documentation and source code is available in a public repository on [GitHub](https://github.com/erossini/BirkbeckPiazza).

## Phase A: Install and deploy software in virtualised environments

On the virtual machine, I have only installed *Docker* in order to pull and run the container from the *Docker Hub*. The application is available, until the November 30th 2024, on this URL:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

### Setup

I created a virtual machine in Google Cloud to host the application. Using Docker, I pull the container created on my local machine from the *Docker Hub* and then run the container. Also, I set Docker to start at the startup of the machine and then run automatically the container for this project.

### APIs

I added in the code the attributes to generate the `Swagger` documentation. This is available on the following URLs:

> [http://34.39.30.22:8080/docs/](http://34.39.30.22:8080/docs/)

or if you run the project on your local machine:

> [http://localhost:3000/docs/index.html](http://localhost:3000/docs/index.html)

![image](https://github.com/user-attachments/assets/fee7d05c-d0d6-4d1e-a298-539aa0ba2962)
