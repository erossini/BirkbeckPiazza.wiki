Swagger is a common tool for documenting the APIs. I found this package that can auto-generated the documentation: its name is `swagger-autogen` and [here](https://swagger-autogen.github.io/) the documentation. To install this package use this command:

```powershell
npm install --save-dev swagger-autogen
```

## Add the script for generation

This section shows a quick way to implement swagger-autogen in your project. The code below must be inserted in a separate file (e.g swagger.js):

```javascript
const swaggerAutogen = require('swagger-autogen')();

const doc = {
  info: {
    title: 'My API',
    description: 'Description'
  },
  host: 'localhost:3000'
};

const outputFile = './swagger-output.json';
const routes = ['./path/userRoutes.js', './path/bookRoutes.js'];

/* NOTE: If you are using the express Router, you must pass in the 'routes' only the 
root file where the route starts, such as index.js, app.js, routes.js, etc ... */

swaggerAutogen(outputFile, routes, doc);
```

To create the documentation, add the following script in your project's package.json file:

```json
{
  "name": "piazza",
  "scripts": {
    "start": "nodemon app.js",
    "swagger": "node swagger.js"
  },
  "dependencies": {
    "body-parser": "^1.20.3",
    "express": "^4.21.1",
    "mongoose": "^8.7.2",
    "nodemon": "^3.1.7",
    "swagger-ui-express": "^5.0.1"
  }
}
```

And run the following command:

```powershell
npm run swagger
```

this command generates a file called `swagger-output.json` that contains the documentation of our APIs. It is possible to add more details to this documentation adding specific data in your file. See the [documentation](https://swagger-autogen.github.io/docs/endpoints/).

## Add Swagger to the main project

Now, if I want to use `Swagger` from the main application, I have to add the packaged call `swagger-ui-express` using this command

```powershell
npm install --save-dev swagger-ui-express
```

Then, in the `app.js`, add the following lines before starting the application:

```javascript
const swaggerUi = require('swagger-ui-express')
const swaggerDocument = require('./swagger-output.json');
app.use('/docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument));
```

Now, when the application runs, I can see the documentation at the URL `http://localhost:3000/docs/` and I see a screen like that

![image](https://github.com/user-attachments/assets/7eca0253-c6d0-4f52-951c-0dcbb688bff3)

