# Express.js – Installation and Introduction

## 1. Introduction

Express.js is a fast, lightweight and flexible web application framework for Node.js. It is used to develop web applications, web servers and REST APIs.

Express.js simplifies the process of handling HTTP requests and responses.

## 2. Features of Express.js

- **Routing:** Handles different URL paths and HTTP methods.
- **Middleware:** Processes requests before sending responses.
- **Fast and Lightweight:** Provides a simple development environment.
- **REST API Support:** Helps create APIs for web applications.
- **Easy Integration:** Can be connected with databases like MongoDB.

## 3. Installation of Express.js

### Step 1: Install Node.js

Download Node.js from:

https://nodejs.org/

Verify the installation using:

```bash
node -v
npm -v
```

### Step 2: Create a Project Folder

Open the terminal and execute:

```bash
mkdir express-project
cd express-project
```

### Step 3: Initialize the Project

```bash
npm init -y
```

This command creates a `package.json` file that stores project information and dependencies.

### Step 4: Install Express.js

```bash
npm install express
```

This command installs Express.js in the project.

## 4. Creating an Express.js Application

Create a file named `server.js`.

Add the following code:

```javascript
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to Express.js');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

## 5. Running the Application

Execute the following command in the terminal:

```bash
node server.js
```

The server starts running on port 3000.

Open the browser and enter:

http://localhost:3000

Output:

Welcome to Express.js

## 6. Important Express.js Concepts

### Routing
Routing determines how an application responds to client requests for different URLs.

### Middleware
Middleware functions execute during the request-response cycle. They can access the request and response objects.

### Request and Response
- Request (`req`): Contains information sent by the client.
- Response (`res`): Sends information back to the client.

## 7. Applications of Express.js

- Developing web servers.
- Creating REST APIs.
- Building backend services.
- Handling client requests.
- Connecting frontend applications with databases.

## 8. Result

Successfully installed Express.js, created a basic Express application and executed a web server using Node.js.
