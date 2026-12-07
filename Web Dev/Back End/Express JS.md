### What is Express.js?

**Express.js** is a fast, unopinionated, minimalist web application framework for Node.js that runs on the server.

### What Does Express.js Do?

At its core, it acts as an abstraction layer over Node’s low-level networking primitives. When a client (such as a browser or API client) sends an HTTP request across the network, Express:

- **Listens for incoming connections:** Binds to a specific network port (e.g., `8000`) to capture raw TCP/HTTP streams.
    
- **Parses raw HTTP traffic:** Converts raw HTTP headers, query strings, URL paths, and incoming data chunks into structured JavaScript objects (`req` and `res`).
    
- **Routes requests to appropriate handlers:** Inspects the incoming HTTP verb (`GET`, `POST`, `PUT`, `DELETE`) and URL endpoint, then directs execution to the designated callback function.
    
- **Processes requests through middleware:** Passes the request through an onion-style pipeline of intermediate functions for tasks like authentication, body parsing, logging, or input validation before hitting business logic.
    
- **Formats and sends responses:** Packages outgoing headers, status codes (such as `200 OK` or `404 Not Found`), and serialized body payloads (HTML, JSON strings) back to the client.
    

```
Client (Browser / Postman)
          │
          │ 1. HTTP Request (GET /api/users)
          ▼
┌────────────────────────────────────────────────────────┐
│                      Express.js                        │
│                                                        │
│  Incoming Network Stream ──► req (Request Object)      │
│                                   │                    │
│                                   ▼                    │
│                           Middleware Pipeline          │
│                                   │                    │
│                                   ▼                    │
│                         Route Matching Engine          │
│                      (app.get('/api/users', ...))      │
│                                   │                    │
│                                   ▼                    │
│  Outgoing Network Stream ◄── res (Response Object)     │
└────────────────────────────────────────────────────────┘
          │
          │ 2. HTTP Response (JSON / Status 200)
          ▼
Client Receives Formatted Data
```

### Why is Express.js Used? (Native Node vs. Express)

Node.js provides a built-in `http` module out of the box, but writing production services directly in native Node requires massive amounts of repetitive, error-prone boilerplate. Express was built to eliminate that friction.

#### 1. Native Node.js HTTP Server (Verbose, Manual)

In native Node, you must manually inspect URLs, parse strings, and read incoming payload streams chunk by chunk using event buffers:

JavaScript

```
// Native Node.js HTTP (Low-level and cumbersome)
import http from 'http';
import url from 'url';

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);

  // Manual method & path routing
  if (req.method === 'GET' && parsedUrl.pathname === '/api/user') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ id: 1, name: 'Aman' }));
  } 
  // Manual POST body extraction via stream chunks
  else if (req.method === 'POST' && parsedUrl.pathname === '/api/user') {
    let body = '';
    req.on('data', chunk => {
      body += chunk.toString();
    });
    req.on('end', () => {
      const data = JSON.parse(body);
      res.writeHead(201, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ success: true, user: data }));
    });
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(8000);
```

#### 2. The Express.js Equivalent (Declarative, Clean)

Express abstracts low-level stream reading and header configurations into simple, readable methods:

JavaScript

```
// Express.js
import express from 'express';

const app = express();
app.use(express.json()); // Automatically parses incoming JSON request bodies

app.get('/api/user', (req, res) => {
  res.status(200).json({ id: 1, name: 'Aman' });
});

app.post('/api/user', (req, res) => {
  res.status(201).json({ success: true, user: req.body });
});

app.listen(8000);
```

### Core Reasons Express is the Industry Standard

- **Minimalist & Unopinionated:** It provides essential routing and request handling without forcing a specific folder structure, database ORM, or architectural design pattern. You can build small microservices or scale up to complex MVC (Model-View-Controller) enterprise architectures.
    
- **Middleware Architecture:** Express makes it straightforward to compose reusable functions that run across routes—such as verifying JWT authorization tokens, rate-limiting traffic, handling CORS restrictions, or catching unhandled exceptions globally.
    
- **Built-in Parameter Parsing:** Automatically breaks down complex URLs into easy-to-read properties like `req.params` (for dynamic resource IDs) and `req.query` (for filters and pagination).
    
- **Unified Response Helpers:** Methods like `res.json()`, `res.status()`, `res.sendFile()`, and `res.redirect()` manage header types and encoding automatically without manual `res.writeHead` management.
    
- **Massive Ecosystem:** The vast majority of backend Node.js third-party utilities (for security headers like `helmet`, authentication like `passport`, or file uploads like `multer`) are built as drop-in Express middleware.

### Installing Express & Nodemon

Bash

```
# 1. Install Express as a runtime dependency
npm install express

# 2. Install Nodemon as a development-only dependency
npm install -D nodemon
```

#### What is Nodemon?

In standard Node.js development, when you execute `node app.js`, the process reads your files into memory and stays in that state. If you modify source code, the server does **not** pick up the changes until you manually kill the process (`Ctrl + C`) and restart it.

**Nodemon** is a development utility that monitors your project directory for file alterations (`.js`, `.json`, `.mjs`) and automatically restarts the Node process instantly upon file saves.

#### Configuring `package.json` Scripts

Open your `package.json` and add executable scripts:

JSON

```
{
  "name": "backend",
  "version": "1.0.0",
  "type": "module",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.21.0"
  },
  "devDependencies": {
    "nodemon": "^3.1.7"
  }
}
```

- Run in production mode: `npm start`
    
- Run in auto-reloading development mode: `npm run dev`
    

_(Note: Node.js 18+ also includes a native `--watch` flag: `node --watch app.js`, but `nodemon` remains the cross-platform standard due to fine-grained ignore rules and legacy compatibility)._

### Core Server Lifecycle: Requests & Responses

Every web server operates on the **Client-Server Request-Response Cycle**:

Plaintext

```
 Client (Browser / Postman / Hoppscotch)
          │
          │ 1. HTTP Request (Method, URL, Headers, Body)
          ▼
 ┌──────────────────────────────────────────────┐
 │             Express Web Server               │
 │                                              │
 │  Incoming Stream ──► req (Request Object)    │
 │                           │                  │
 │                           ▼                  │
 │                  Route Handler Callback      │
 │                           │                  │
 │  Outgoing Stream ◄── res (Response Object)   │
 └──────────────────────────────────────────────┘
          │
          │ 2. HTTP Response (Status Code, Headers, Body Payload)
          ▼
 Client Receives Parsed Data
```

#### Basic Express Server: `app.js`

JavaScript

```
// app.js
import express from 'express';

const app = express();
const PORT = 8000;

// Listen for incoming network traffic on PORT 8000
app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

### Handling Requests: The `req` Object

The `req` (Request) object contains all information sent by the client:

- `req.method`: The HTTP verb (`GET`, `POST`, `PUT`, `DELETE`, etc.).
    
- `req.url` / `req.path`: The endpoint path visited by the client.
    
- `req.headers`: Key-value map of incoming request headers (`authorization`, `content-type`, `user-agent`).
    
- `req.ip`: The remote IP address of the client connection.
    
- `req.params`: Key-value object containing path parameters.
    
- `req.query`: Key-value object containing query string parameters.
    
- `req.body`: The payload body (requires middleware like `express.json()` to parse).
    

### Sending Responses: The `res` Object

The `res` (Response) object provides helper methods to finalize the HTTP cycle and stream data back to the client:

- **`res.send([body])`**: General-purpose response method. Accepts a string, buffer, or object. Automatically sets the matching `Content-Type` header (e.g., `text/html` or `application/json`) and `Content-Length`.
    
- **`res.json([body])`**: Explicitly serializes a JavaScript object or array to a JSON string and automatically sets the header: `Content-Type: application/json`.
    
- **`res.status(code)`**: Sets the HTTP Status Code (e.g., `200`, `201`, `400`, `404`, `500`). It returns the `res` object itself, allowing **method chaining**:
    
    JavaScript
    
    ```
    res.status(201).json({ success: true, message: "Resource created" });
    ```
    
- **`res.sendStatus(code)`**: Sets the status code and sends its default string representation as the response body (e.g., `res.sendStatus(404)` sends `"Not Found"`).
    
- **`res.redirect([status,] url)`**: Issues a 301/302 redirect instructing the client to navigate to another URL.
    

### Basic Routing

Routing defines how an application responds to a client request at a specific endpoint URI (path) and HTTP request method.

JavaScript

```
import express from 'express';

const app = express();

// 1. Root GET Route
app.get('/', (req, res) => {
  res.send('<h1>Welcome to the Backend API</h1>');
});

// 2. GET API Data Route
app.get('/api/users', (req, res) => {
  const users = [
    { id: 1, name: 'Aman' },
    { id: 2, name: 'Sara' }
  ];
  res.status(200).json(users);
});

// 3. POST Route (Creating a resource)
app.post('/api/users', (req, res) => {
  res.status(201).json({ message: 'User record successfully created' });
});

// 4. Wildcard Route (404 Fallback)
// Handlers execute sequentially. If no preceding route matches, app.use catches it.
app.use((req, res) => {
  res.status(404).send('Resource not found on this server');
});

app.listen(8000);
```

### Path Parameters vs. Query Strings

A foundational topic for both system architecture and technical interviews is understanding when and how to extract data from URLs.

| **Dimension**         | **Path Parameters (req.params)**                                                           | **Query Strings (req.query)**                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Syntax in URL**     | `/users/101/orders/5`                                                                      | `/users?role=admin&sort=asc`                                                                       |
| **Syntax in Route**   | `app.get('/users/:id', ...)`                                                               | `app.get('/users', ...)`                                                                           |
| **Primary Role**      | **Resource Identification:** Locates a specific, distinct resource entity in the database. | **Resource Modification / Filtering:** Filters, sorts, searches, or paginates a list of resources. |
| **Optionality**       | Usually mandatory to match the route schema.                                               | Optional by default; route matches whether queries are passed or not.                              |
| **Access in Express** | `req.params.id`                                                                            | `req.query.role`                                                                                   |

#### 1. Path Parameters (`:param`)

Path parameters are named URL segments used to capture values at specific positions in the URL. They are defined with a colon prefix (`:`):

JavaScript

```
// Route definition with two dynamic parameters: :category and :productId
app.get('/products/:category/:productId', (req, res) => {
  // Access via req.params
  console.log(req.params); 
  // If user visits: /products/laptops/402
  // req.params = { category: "laptops", productId: "402" }

  const { category, productId } = req.params;

  res.json({
    status: "success",
    data: {
      categorySearched: category,
      id: Number(productId) // ⚠️ req.params values are ALWAYS strings
    }
  });
});
```

#### 2. Query Strings (`?key=value&key2=value2`)

Query parameters are appended after a question mark (`?`) in the URL and separated by ampersands (`&`). Express uses an internal query parser that auto-populates `req.query`:

JavaScript

```
// Client hits: /search?q=nodejs&limit=10&page=2
app.get('/search', (req, res) => {
  console.log(req.query);
  // req.query = { q: "nodejs", limit: "10", page: "2" }

  const { q, limit = 5, page = 1 } = req.query;

  if (!q) {
    return res.status(400).json({ error: "Query parameter 'q' is required." });
  }

  res.json({
    results: [],
    searchTerm: q,
    pageNumber: Number(page),
    limitRecords: Number(limit)
  });
});
```

### Putting It All Together: Complete REST Example

Here is a functional, production-structured snippet you can paste into your project (`server.js`):

JavaScript

```
import express from 'express';

const app = express();
const PORT = 8000;

// Mock database collection
const COURSES = [
  { id: 1, title: 'Node.js Core', category: 'backend', price: 49 },
  { id: 2, title: 'React Mastery', category: 'frontend', price: 59 },
  { id: 3, title: 'System Design', category: 'architecture', price: 99 },
  { id: 4, title: 'Express In-Depth', category: 'backend', price: 39 }
];

// 1. Root route
app.get('/', (req, res) => {
  res.send('Online Academy API is live.');
});

// 2. Query Parameter demonstration (Filtering list)
// Example request: http://localhost:8000/courses?category=backend&maxPrice=50
app.get('/courses', (req, res) => {
  const { category, maxPrice } = req.query;
  let filtered = COURSES;

  if (category) {
    filtered = filtered.filter(c => c.category.toLowerCase() === category.toLowerCase());
  }

  if (maxPrice) {
    filtered = filtered.filter(c => c.price <= Number(maxPrice));
  }

  res.status(200).json({
    count: filtered.length,
    data: filtered
  });
});

// 3. Path Parameter demonstration (Fetching single resource)
// Example request: http://localhost:8000/courses/2
app.get('/courses/:id', (req, res) => {
  const courseId = Number(req.params.id);
  const course = COURSES.find(c => c.id === courseId);

  // If resource doesn't exist, return proper HTTP 404
  if (!course) {
    return res.status(404).json({
      success: false,
      error: `Course with ID ${courseId} does not exist.`
    });
  }

  res.status(200).json({
    success: true,
    data: course
  });
});

app.listen(PORT, () => {
  console.log(`Server actively listening on http://localhost:${PORT}`);
});
```

### Top Interview Questions & Common Traps

#### 1. The "Headers Already Sent" Error (`ERR_HTTP_HEADERS_SENT`)

- **The Error:** `Cannot set headers after they are sent to the client.`
    
- **Why it happens:** In HTTP, a transaction consists of one request and **exactly one** response. If your callback attempts to call `res.json()`, `res.send()`, or `res.redirect()` twice for the same request, the Node engine crashes with this exception.
    
- **How to prevent it:** Always use the `return` keyword when responding inside conditional branches:
    
    JavaScript
    
    ```
    if (!user) {
      return res.status(404).json({ error: "User not found" }); // Exits callback execution
    }
    res.json(user);
    ```
    

#### 2. Why are `req.params` and `req.query` types always strings?

- HTTP is fundamentally a text-based protocol. Whatever travels through the URL path or query string arrives at the server as a raw string.
    
- **The Trap:** Performing strict equality checks like `c.id === req.params.id` fails if `c.id` is a number (`1 === "1"` evaluates to `false`). Always explicitly parse them using `Number()`, `parseInt()`, or validation schemas like Zod/Joi.
    

#### 3. Route Order Precedence

Express resolves routes in the exact order they are registered in the source code:

JavaScript

```
// ❌ WRONG: The parameterized route intercepts '/users/special'
app.get('/users/:id', (req, res) => { ... });
app.get('/users/special', (req, res) => { ... }); // Will NEVER be hit!

//  CORRECT: Place static paths before dynamic parameter paths
app.get('/users/special', (req, res) => { ... });
app.get('/users/:id', (req, res) => { ... });
```