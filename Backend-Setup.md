
------------------------------------------------------------------------

## Step 1 --- Create Project Folder and Initialize Node

### Command

``` bash
mkdir backend-training
cd backend-training
npm init -y
```

### Explanation

-   Creates project directory
-   Initializes Node project
-   Generates `package.json`

------------------------------------------------------------------------

## Step 2 --- Install Dependencies

### Command

``` bash
npm install express mongoose
```

Optional (recommended):

``` bash
npm install nodemon --save-dev
```

### Add script in package.json

``` json
"scripts": {
  "start": "nodemon server.js"
}
```

### Explanation

-   Express → backend framework
-   Mongoose → MongoDB ODM
-   Nodemon → auto restart server

------------------------------------------------------------------------

## Step 3 --- Create Basic Server

Create file:

    server.js

### Code

``` js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send("Server is running");
});

app.listen(5000, () => {
    console.log("Server started on port 5000");
});
```

### Run server

``` bash
npm start
```

Open browser:

    http://localhost:5000

------------------------------------------------------------------------

## Step 4 --- Middleware and JSON Parsing

Add JSON middleware:

``` js
app.use(express.json());
```

### Explanation

-   Parses incoming JSON request body
-   Required for POST and PUT APIs

------------------------------------------------------------------------

## Step 5 --- Connect MongoDB

Ensure MongoDB is running.

``` js
const mongoose = require('mongoose');

mongoose.connect("mongodb://127.0.0.1:27017/trainingDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));
```

### Explanation

-   Connects Node to MongoDB
-   Database name = trainingDB

------------------------------------------------------------------------

## Step 6 --- Create User Schema

Create folder:

    models/

Create file:

    models/User.js

### Code

``` js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    age: Number
});

module.exports = mongoose.model("User", userSchema);
```

------------------------------------------------------------------------

## Step 7 --- Create POST API

``` js
const User = require('./models/User');

app.post('/users', async (req, res) => {
    try {
        const user = await User.create(req.body);
        res.json(user);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});
```

------------------------------------------------------------------------

## Step 8 --- Create GET API

``` js
app.get('/users', async (req, res) => {
    const users = await User.find();
    res.json(users);
});
```

------------------------------------------------------------------------

## Step 9 --- Test APIs

### Create user

POST → http://localhost:5000/users

Body:

``` json
{
  "name": "Anmol",
  "email": "anmol@gmail.com",
  "age": 22
}
```

### Get users

GET → http://localhost:5000/users

------------------------------------------------------------------------

## Step 10 --- Backend Request Flow

    Client Request
        ↓
    Route
        ↓
    Controller Logic
        ↓
    Mongoose Model
        ↓
    MongoDB Database
        ↓
    Response

------------------------------------------------------------------------

## Final Project Structure

    backend-training
    │
    ├── models
    │   └── User.js
    │
    ├── server.js
    └── package.json

------------------------------------------------------------------------

## Full Working server.js

``` js
const express = require('express');
const mongoose = require('mongoose');
const User = require('./models/User');

const app = express();

app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/trainingDB")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

app.get('/', (req, res) => {
    res.send("Server is running");
});

app.post('/users', async (req, res) => {
    try {
        const user = await User.create(req.body);
        res.json(user);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
});

app.get('/users', async (req, res) => {
    const users = await User.find();
    res.json(users);
});

app.listen(5000, () => {
    console.log("Server started on port 5000");
});
```

------------------------------------------------------------------------

## Learning Outcomes

-   Backend server creation
-   REST API development
-   MongoDB integration
-   Mongoose schema & model
-   CRUD operations
-   Request lifecycle
