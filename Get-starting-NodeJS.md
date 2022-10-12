# 20 minutes NodeJS

## Installation:

Go to [Nodjs](nodejs.org) to install node.

Then install Nodemon:

`npm install -g nodemon`
`npm install express`

## Set up the server

Create a server.js file
```js
const http = require('http');
const app = require('./app');

const normalizePort = val => {
  const port = parseInt(val, 10);

  if (isNaN(port)) {
    return val;
  }
  if (port >= 0) {
    return port;
  }
  return false;
};
const port = normalizePort(process.env.PORT || '3000');
app.set('port', port);

const errorHandler = error => {
  if (error.syscall !== 'listen') {
    throw error;
  }
  const address = server.address();
  const bind = typeof address === 'string' ? 'pipe ' + address : 'port: ' + port;
  switch (error.code) {
    case 'EACCES':
      console.error(bind + ' requires elevated privileges.');
      process.exit(1);
      break;
    case 'EADDRINUSE':
      console.error(bind + ' is already in use.');
      process.exit(1);
      break;
    default:
      throw error;
  }
};

const server = http.createServer(app);

server.on('error', errorHandler);
server.on('listening', () => {
  const address = server.address();
  const bind = typeof address === 'string' ? 'pipe ' + address : 'port ' + port;
  console.log('Listening on ' + bind);
});

server.listen(port);
```
Then create the ` App.js` file called by `server.js` representing the entry point of the backend.
```js
const express = require('express');

const app = express();

//allowing request from everywhere
app.use((req, res, next) => {
    res.setHeader('Access-Control-Allow-Origin', '*');
    res.setHeader('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content, Accept, Content-Type, Authorization');
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, PATCH, OPTIONS');
    next();
  });


  //Get 
  app.get('/api/something', (req, res, next) => {
    var stuff={ message: 'nothing' }
    res.status(200).json(stuff);
  });

  //POST
  app.post('/api/something', (req, res, next) => {
    console.log(req.body);
    res.status(201).json({
      message: 'Objet créé !'
    });
  });

```

Run the server: `nodemon server`


## Connect to MangoDB

First install mangoose: `npm install mongoose`, then import it `const mongoose = require('mongoose');`

In your `backend `folder, create a folder called `models` to store JS schema use by mango like the following: 

Create an account in mango atlas and create a user with password and all right. Then install the extension `MongoDB for VS Code` in VisualCode if you use it.

```js
const mongoose = require('mongoose');

const schema = mongoose.Schema({
  title: { type: String, required: true },
  description: { type: String, required: true },
});

module.exports = mongoose.model('dataExample', schema);
```

Then you can retrieve the schema as follows:
```js
const dataExample= require('./models/dataExample');
```


## Manage user authentication
`npm install mongoose-unique-validator`
`npm install bcrypt`
`npm install jsonwebtoken`

## Manage files
`npm install multer`
