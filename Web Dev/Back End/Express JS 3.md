# Express.js — Complete Guide (with Interview Prep)

Express is a minimal, unopinionated web framework for Node.js. It sits on top of Node's built-in `http` module and gives you routing, middleware, and helpers so you don't write raw HTTP handling yourself.

---

## 1. Setup

```bash
mkdir my-express-app && cd my-express-app
npm init -y
npm install express
```

Minimal server:

```js
// app.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello Express!');
});

const PORT = 3000;
app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
```

Run: `node app.js`

**Interview point:** Express doesn't replace Node's `http` module — `app.listen()` internally creates an `http.Server` and calls `.listen()` on it. You can even do `http.createServer(app).listen(3000)` manually (useful when you need to attach the same handler to `https` or `socket.io`).

---

## 2. Routing basics

```js
app.get('/users', (req, res) => res.json({ users: [] }));
app.post('/users', (req, res) => res.status(201).json({ created: true }));
app.put('/users/:id', (req, res) => res.send(`Update user ${req.params.id}`));
app.delete('/users/:id', (req, res) => res.send(`Delete user ${req.params.id}`));

// Route params
app.get('/users/:id', (req, res) => {
  res.send(`User ID: ${req.params.id}`);
});

// Query params: /search?q=express&page=2
app.get('/search', (req, res) => {
  const { q, page } = req.query;
  res.json({ q, page });
});

// Multiple params / optional segments
app.get('/files/:folder/:file', (req, res) => {
  res.json(req.params); // { folder: '...', file: '...' }
});
```

**Interview point:** `req.params` = path segments (`/users/:id`), `req.query` = the `?key=value` string, `req.body` = parsed payload (needs middleware — see below). These three are commonly confused in interviews.

---

## 3. Middleware — the core concept

Middleware is just a function `(req, res, next)` that runs in the request pipeline. This is _the_ Express interview topic — understand it deeply.

```js
function logger(req, res, next) {
  console.log(`${req.method} ${req.url}`);
  next(); // MUST call next(), or the request hangs forever
}

app.use(logger); // applies to every route, in order of declaration
```

Types of middleware:

|Type|Example|
|---|---|
|Application-level|`app.use(fn)`|
|Router-level|`router.use(fn)`|
|Built-in|`express.json()`, `express.static()`|
|Third-party|`cors`, `morgan`, `helmet`|
|Error-handling|`(err, req, res, next) => {}` (4 args)|

Route-specific middleware:

```js
const isAuthenticated = (req, res, next) => {
  if (req.headers.authorization) return next();
  res.status(401).json({ error: 'Unauthorized' });
};

app.get('/dashboard', isAuthenticated, (req, res) => {
  res.send('Welcome to dashboard');
});
```

Built-in body parsers (needed for `req.body`):

```js
app.use(express.json());                       // parses application/json
app.use(express.urlencoded({ extended: true })); // parses form submissions
```

**Interview point:** Middleware executes in the exact order it's registered. If you forget `next()`, the request stalls (no response, no error) — a classic bug interviewers ask about. Also: middleware with 4 parameters `(err, req, res, next)` is automatically treated as **error-handling middleware** by Express.

---

## 4. Serving static files

This is your specifically requested topic. `express.static()` is built-in middleware that serves files (HTML, CSS, JS, images) directly from a folder, without you writing a route for each file.

```js
const path = require('path');

// Folder structure:
// project/
//   app.js
//   public/
//     style.css
//     script.js
//     images/logo.png

app.use(express.static(path.join(__dirname, 'public')));
```

Now `public/style.css` is reachable at `http://localhost:3000/style.css` — Express strips the `public` prefix automatically.

### Mounting at a custom URL prefix

```js
app.use('/static', express.static(path.join(__dirname, 'public')));
// public/style.css is now served at /static/style.css
```

### Multiple static directories

```js
app.use(express.static(path.join(__dirname, 'public')));
app.use(express.static(path.join(__dirname, 'uploads')));
// Express checks them in order, first match wins
```

### Useful options

```js
app.use(express.static('public', {
  maxAge: '1d',        // cache-control header
  index: 'home.html',  // default file for a directory (default: index.html)
  extensions: ['html'], // try appending .html if exact file not found
  dotfiles: 'ignore',   // how to treat dotfiles: 'allow' | 'deny' | 'ignore'
}));
```

**Interview point:**

- `express.static` uses `send` internally, which handles range requests, conditional GET (`ETag`/`Last-Modified`), and streams files efficiently — you don't get this for free with a hand-rolled `fs.readFile` route.
- Static middleware should usually be declared **early** (before your API routes) so static file requests don't unnecessarily pass through unrelated middleware/logging, though this is a performance nuance, not a hard rule.
- If no static file matches, Express falls through to the next middleware/route — it does not 404 immediately.

---

## 5. Templating engines and "includes" / partials

You mentioned "includes" — this almost always refers to **partial templates** (reusable header/footer/navbar snippets) in a server-side templating engine like **EJS** or **Pug**. Express supports a "view engine" abstraction for this.

### Setup with EJS (most common for beginners)

```bash
npm install ejs
```

```js
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views')); // default is already './views'

app.get('/', (req, res) => {
  res.render('index', { title: 'Home Page', user: 'Aditya' });
});
```

Folder structure:

```
views/
  partials/
    header.ejs
    footer.ejs
  index.ejs
```

`views/partials/header.ejs`:

```html
<header>
  <h1><%= title %></h1>
  <nav><a href="/">Home</a> | <a href="/about">About</a></nav>
</header>
```

`views/index.ejs` — **this is the "include"**:

```html
<!DOCTYPE html>
<html>
<head><title><%= title %></title></head>
<body>
  <%- include('partials/header.ejs') %>

  <main>
    <p>Welcome, <%= user %>!</p>
  </main>

  <%- include('partials/footer.ejs') %>
</body>
</html>
```

Key EJS syntax:

|Tag|Meaning|
|---|---|
|`<%= value %>`|Output, **HTML-escaped** (safe for user input)|
|`<%- value %>`|Output, **unescaped raw HTML** (used for includes, since you want the partial's HTML rendered, not escaped)|
|`<% code %>`|Plain JS logic, no output (loops, ifs)|
|`<%- include('path') %>`|Insert another template file here|

Loop example inside a template:

```html
<ul>
  <% users.forEach(u => { %>
    <li><%= u.name %></li>
  <% }) %>
</ul>
```

### Same concept with Pug (formerly Jade)

```bash
npm install pug
```

```js
app.set('view engine', 'pug');
```

`views/partials/header.pug`:

```pug
header
  h1= title
```

`views/index.pug`:

```pug
doctype html
html
  head
    title= title
  body
    include partials/header
    main
      p Welcome, #{user}!
```

**Interview point:**

- `<%- %>` vs `<%= %>` in EJS is a classic gotcha — escaped vs unescaped output. Using `<%= %>` for an include would print the literal HTML tags as text instead of rendering them.
- "Includes"/partials exist to follow **DRY** (Don't Repeat Yourself) — one header/footer file reused across every page.
- Server-side rendering (SSR) with a view engine is the "old-school" approach vs. modern SPA + REST API (React/Vue on the frontend, Express purely as an API). Interviewers may ask when you'd choose one over the other: SSR is better for SEO and simple content sites; API+SPA is better for rich interactivity.

---

## 6. Express Router — modularizing routes

In real apps you never put every route in `app.js`. You use `express.Router()`.

```js
// routes/users.js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => res.send('List users'));
router.get('/:id', (req, res) => res.send(`User ${req.params.id}`));
router.post('/', (req, res) => res.status(201).send('User created'));

module.exports = router;
```

```js
// app.js
const usersRouter = require('./routes/users');
app.use('/users', usersRouter);
// GET /users, GET /users/:id, POST /users all now work
```

Router-level middleware (e.g., auth only for this group of routes):

```js
router.use((req, res, next) => {
  console.log('Users router hit');
  next();
});
```

**Interview point:** `express.Router()` is a "mini Express app" — it supports its own middleware, `.get/.post/.use`, and can be mounted at any path prefix. This is how large apps stay organized (feature-based folders: `routes/`, `controllers/`, `models/`).

---

## 7. Error handling

```js
// A route that might throw
app.get('/risky', (req, res, next) => {
  try {
    throw new Error('Something broke');
  } catch (err) {
    next(err); // passes control to error-handling middleware
  }
});

// Error-handling middleware — MUST be defined LAST, and takes 4 args
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: err.message });
});
```

404 handler (also goes near the end, before the error handler):

```js
app.use((req, res) => {
  res.status(404).json({ error: 'Route not found' });
});
```

**Async errors** — a common trap: Express does **not** automatically catch rejected promises inside route handlers (in Express 4). You must catch manually or use a wrapper:

```js
app.get('/async-route', async (req, res, next) => {
  try {
    const data = await someAsyncCall();
    res.json(data);
  } catch (err) {
    next(err); // forward to error middleware
  }
});

// Or a reusable wrapper to avoid try/catch everywhere:
const asyncHandler = fn => (req, res, next) => fn(req, res, next).catch(next);

app.get('/async-route', asyncHandler(async (req, res) => {
  const data = await someAsyncCall();
  res.json(data);
}));
```

**Interview point:** "How does Express handle errors from async/await code?" is a very common question. The answer: it doesn't, automatically (in v4) — an unhandled rejection in an `async` route handler will just hang or crash depending on Node version; you must call `next(err)` yourself, or use `express-async-errors` / a wrapper, or upgrade to **Express 5**, where async rejections ARE automatically forwarded to error middleware.

---

## 8. Request & Response object cheat-sheet

```js
app.get('/demo/:id', (req, res) => {
  req.params;      // { id: '...' }
  req.query;       // ?key=value pairs
  req.body;        // parsed JSON/form body (needs express.json()/urlencoded())
  req.headers;     // all headers
  req.method;      // 'GET'
  req.path;        // '/demo/123'
  req.cookies;     // needs cookie-parser middleware

  res.send('text or html');
  res.json({ key: 'value' });
  res.status(201).json({ ok: true });
  res.redirect('/login');
  res.sendFile(path.join(__dirname, 'file.pdf'));
  res.set('X-Custom-Header', 'value');
  res.cookie('token', 'abc', { httpOnly: true });
});
```

---

## 9. A realistic mini REST API (putting it together)

```js
const express = require('express');
const path = require('path');
const app = express();

app.use(express.json());
app.use(express.static(path.join(__dirname, 'public'))); // static assets
app.set('view engine', 'ejs');                            // for SSR pages

let books = [{ id: 1, title: 'Clean Code' }];

app.get('/', (req, res) => res.render('index', { books }));

app.get('/api/books', (req, res) => res.json(books));

app.get('/api/books/:id', (req, res) => {
  const book = books.find(b => b.id === +req.params.id);
  if (!book) return res.status(404).json({ error: 'Not found' });
  res.json(book);
});

app.post('/api/books', (req, res) => {
  const book = { id: books.length + 1, title: req.body.title };
  books.push(book);
  res.status(201).json(book);
});

app.use((req, res) => res.status(404).json({ error: 'Route not found' }));
app.use((err, req, res, next) => res.status(500).json({ error: err.message }));

app.listen(3000, () => console.log('Server on 3000'));
```

---

## 10. Other important topics worth knowing

- **CORS**: `npm install cors` → `app.use(cors())` — needed when your frontend (different origin) calls your Express API.
- **Environment variables**: `npm install dotenv` → `require('dotenv').config()`, then `process.env.PORT`.
- **Security basics**: `helmet` (sets safe HTTP headers), rate limiting (`express-rate-limit`), input validation (`express-validator` or `zod`/`joi`).
- **Sessions/Auth**: `express-session` or JWT (`jsonwebtoken`) for stateless auth.
- **`app.set()` vs `app.locals`**: `app.set('key', val)` stores app-wide config (like `view engine`); `app.locals` stores variables available to all templates.
- **`next('route')`**: skips the rest of the current route's remaining handlers and moves to the next matching route.
- **Express 4 vs Express 5**: v5 (stable as of 2024/2025) removes some deprecated methods, auto-forwards async errors to error middleware, and changes some routing syntax (e.g., `*` wildcards must be named like `*splat`).

---

## 11. Interview Q&A — quick fire round

**Q: What is Express.js and why use it over raw Node `http`?** A: Express is a thin framework adding routing, middleware chaining, and response helpers on top of Node's `http` module, removing a lot of repetitive boilerplate (manual URL parsing, header setting, etc.).

**Q: What is middleware? Give the signature.** A: A function `(req, res, next)` (or `(err, req, res, next)` for error handlers) that can inspect/modify the request-response cycle and either end it or call `next()` to pass control along.

**Q: Difference between `app.use()` and `app.get()`?** A: `app.use()` matches **all HTTP methods** and matches the URL as a **prefix**; `app.get()` matches only GET requests and (by default) matches the exact path pattern.

**Q: How does `express.static` work internally?** A: It's built-in middleware (using the `serve-static`/`send` packages) that maps incoming URL paths to files in a given directory and streams them back, handling caching headers and range requests, falling through to `next()` if no file matches.

**Q: What are "includes" in templating and why use them?** A: Reusable template fragments (header, footer, navbar) inserted into pages via engine-specific syntax (`<%- include('partials/header') %>` in EJS, or `include partials/header` in Pug) — keeps markup DRY.

**Q: How do you handle a 404 in Express?** A: Add a middleware with no matching path, placed after all your defined routes, that sends a 404 response — Express falls through to it if nothing else matched.

**Q: How do you handle errors thrown inside async route handlers?** A: In Express 4, you must catch them yourself and call `next(err)`, or use a wrapper/`express-async-errors`. Express 5 forwards rejected promises to error middleware automatically.

**Q: What's the difference between `req.params`, `req.query`, and `req.body`?** A: `params` = named URL segments (`/users/:id`), `query` = the querystring (`?a=1`), `body` = the parsed payload of POST/PUT requests (requires body-parsing middleware).

**Q: Can you have multiple `express.static()` calls?** A: Yes — Express checks each in registration order and serves the first match found.

**Q: What does `express.Router()` give you?** A: A modular, mountable mini-app with its own routes and middleware, letting you split a large app into feature-based files and mount them with `app.use('/prefix', router)`.

**Q: What happens if you forget to call `next()` inside a middleware?** A: The request hangs — no error is thrown by default, the client just waits until timeout, since nothing ever sent a response.

**Q: How would you secure an Express app in production?** A: Use `helmet` for headers, validate/sanitize input, rate-limit sensitive routes, use HTTPS, keep secrets in environment variables (not source control), and use a process manager (PM2) or containerization for reliability.

---

### Suggested next steps

- Build the mini REST API above, then add a database (MongoDB with Mongoose, or PostgreSQL with Prisma).
- Convert the SSR EJS example into a full CRUD app with create/edit/delete forms.
- Try rewriting one route with async/await and deliberately break error handling to see the hang, then fix it — this cements the concept better than reading about it.