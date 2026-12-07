---
title: Middlewares in Express (MERN) - Masterclass
aliases: [Express Middleware, Middleware Notes]
tags: [mern, nodejs, express, middleware, backend, interview, faang]
created: 2026-10-12
status: learning
difficulty: beginner-to-advanced
---

# 🧅 Middlewares in Express.js - Masterclass

> [!abstract] What you will be able to do after this note
> - Explain middleware from first principles (and *build your own mini-Express*)
> - Write auth, validation, logging, rate-limiting and error-handling middleware
> - Debug "why is my middleware not running?" in under 2 minutes
> - Answer FAANG/MANGA-style interview questions, both theory and machine-coding

**Prerequisites:** JavaScript (closures, higher-order functions, async/await), basic Node.js, basic Express routing.

**Related notes (create these as you progress):** [[Express Routing]] · [[JWT Authentication]] · [[Mongoose Hooks]] · [[Node Event Loop]] · [[REST API Design]]

---

## 📑 Table of Contents
1. [[#1. What is Middleware?]]
2. [[#2. Request-Response Lifecycle]]
3. [[#3. Anatomy of a Middleware]]
4. [[#4. Order of Execution (the biggest source of bugs)]]
5. [[#5. Types of Middleware]]
6. [[#6. The next() Function - All Variants]]
7. [[#7. Writing Custom Middleware (Hands-on)]]
8. [[#8. Error-Handling Middleware (Deep Dive)]]
9. [[#9. Under the Hood - Build Your Own Mini-Express]]
10. [[#10. The Onion Model (Koa) vs Express Chain]]
11. [[#11. Built-in and Third-Party Middleware You Must Know]]
12. [[#12. Real MERN Project - Putting It Together]]
13. [[#13. Middleware in the Rest of the MERN Stack]]
14. [[#14. Security and Performance]]
15. [[#15. Common Mistakes and Debugging]]
16. [[#16. Testing Middleware]]
17. [[#17. Interview Questions with Answers]]
18. [[#18. Machine-Coding Practice Problems]]
19. [[#19. Cheat Sheet]]
20. [[#20. What to Learn Next]]

---

## 1. What is Middleware?

**Definition:** Middleware is a function that sits **between the incoming request and the final route handler**. It can read or modify the request and response, run any code, end the request-response cycle, or pass control to the next function in line.

> [!example] Analogy: Airport journey ✈️
> You (the **request**) want to reach the plane (the **route handler**). On the way you pass through: ticket check → security scan → passport control → boarding gate.
> Each checkpoint is a **middleware**. Any checkpoint can:
> - let you pass (`next()`),
> - stop you (send a `401` response),
> - or flag a problem (`next(err)`).

**Why do we need middleware? (DRY principle)**
Without middleware you would copy-paste the same logic (auth check, logging, parsing JSON body) into every route. Middleware lets you write it **once** and apply it **everywhere** (or to selected routes).

```js
// ❌ Without middleware: repeated in every handler
app.get('/profile', (req, res) => {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ message: 'Unauthorized' });
  // ...verify token...
  // actual logic
});
app.get('/orders', (req, res) => {
  const token = req.headers.authorization;      // 😩 repeated
  if (!token) return res.status(401).json({ message: 'Unauthorized' });
  // actual logic
});

// ✅ With middleware: written once
app.get('/profile', authenticate, getProfile);
app.get('/orders',  authenticate, getOrders);
```

> [!note] Key insight
> In Express, **everything is middleware**. A route handler is just the *last* middleware in the chain (one that usually doesn't call `next()`). Even `app.get('/x', handler)` is a middleware restricted to GET + path `/x`.

---

## 2. Request-Response Lifecycle

```mermaid
flowchart LR
    C["Client or React App"] -->|"HTTP Request"| A["Express Server"]
    A --> M1["Middleware 1<br/>logger"]
    M1 -->|"next"| M2["Middleware 2<br/>express.json"]
    M2 -->|"next"| M3["Middleware 3<br/>auth"]
    M3 -->|"next"| R["Route Handler<br/>controller"]
    R -->|"res.json"| C
    M3 -.->|"401 stops here"| C
    M2 -.->|"next err"| E["Error Middleware"]
    M3 -.->|"next err"| E
    R -.->|"throw or next err"| E
    E -->|"error response"| C
```

**Reading the diagram:**
- Solid arrows = the "happy path" via `next()`.
- Dotted arrows = early exit (a response is sent) or an error jump to the error handler.
- A request **terminates** only when a response is sent (`res.send`, `res.json`, `res.end`, `res.redirect`...). If no middleware sends a response and no one calls `next()`, the request **hangs** until the client times out.

---

## 3. Anatomy of a Middleware

```js
function myMiddleware(req, res, next) {
  // 1. Do something (log, check, transform)
  // 2. EITHER end the cycle:   res.send(...)
  //    OR pass control:        next()
  //    OR signal an error:     next(err)
}
```

| Parameter | What it is |
|---|---|
| `req` | The request object (headers, body, params, query, cookies…). **Shared** across all middleware in the chain for this request. |
| `res` | The response object. Also shared. |
| `next` | A function that hands control to the **next matching middleware**. |

### The 5 things a middleware can do
1. **Execute any code** (logging, timing, DB calls)
2. **Mutate `req` / `res`** (e.g. `req.user = user`, `res.locals.x = ...`)
3. **End the request-response cycle** (`res.status(401).json(...)`)
4. **Call the next middleware** (`next()`)
5. **Forward an error** (`next(err)`)

> [!warning] The golden rule
> **Every middleware MUST do exactly one of: send a response, call `next()`, or call `next(err)`.**
> Doing none → request hangs. Doing two (e.g. `res.send()` *and* `next()`) → "Cannot set headers after they are sent" errors.

### Minimal working example

```js
const express = require('express');
const app = express();

// Middleware 1
app.use((req, res, next) => {
  console.log(`➡️  ${req.method} ${req.url}`);
  next();                     // pass control
});

// Middleware 2 (also a route handler, the last in chain)
app.get('/', (req, res) => {
  res.send('Hello MERN');     // ends cycle
});

app.listen(3000);
```

---

## 4. Order of Execution (the biggest source of bugs)

Express runs middleware **in the order they are registered** (top → bottom in your code).

```js
app.use(mwA);          // runs 1st
app.use(mwB);          // runs 2nd
app.get('/hi', hi);    // runs 3rd (only for GET /hi)
app.use(mwC);          // runs only if no previous one ended the request
```

### Classic bug 1 - body parser after routes
```js
// ❌ BROKEN: req.body is undefined in the route
app.post('/users', createUser);
app.use(express.json());

// ✅ FIXED
app.use(express.json());
app.post('/users', createUser);
```

### Classic bug 2 - error handler registered too early
```js
// ❌ Error handler must be LAST
app.use(errorHandler);
app.use('/api/users', userRoutes);

// ✅
app.use('/api/users', userRoutes);
app.use(errorHandler);
```

### Recommended order in a real app
```js
// 1. Security & infrastructure
app.use(helmet());
app.use(cors(corsOptions));
app.use(rateLimiter);

// 2. Parsers
app.use(express.json({ limit: '10kb' }));
app.use(express.urlencoded({ extended: true }));
app.use(cookieParser());

// 3. Logging / request-id / sanitization
app.use(morgan('dev'));

// 4. Routes
app.use('/api/v1/auth', authRoutes);
app.use('/api/v1/users', userRoutes);

// 5. 404 handler (no route matched)
app.use(notFound);

// 6. Global error handler (ALWAYS LAST)
app.use(errorHandler);
```

> [!tip] Mnemonic
> **"Secure → Parse → Log → Route → 404 → Error"**

---

## 5. Types of Middleware

### 5.1 Application-level middleware
Bound to the `app` instance with `app.use()` or `app.METHOD()`.

```js
app.use(logger);                       // every request
app.use('/admin', adminCheck);         // only paths starting with /admin
app.get('/health', (req, res) => res.sendStatus(200));
```

### 5.2 Router-level middleware
Same as application-level but bound to an `express.Router()` instance. Great for modularization.

```js
// routes/user.routes.js
const router = require('express').Router();

router.use(authenticate);                 // applies to ALL routes in this router

router.get('/me', getMe);
router.patch('/me', updateMe);
router.delete('/:id', authorize('admin'), deleteUser);  // route-specific extra middleware

module.exports = router;

// app.js
app.use('/api/v1/users', require('./routes/user.routes'));
```

### 5.3 Route-specific (inline) middleware
Passed directly in the route definition. Can pass several, or an array.

```js
router.post(
  '/posts',
  authenticate,                 // 1st
  upload.single('image'),       // 2nd
  validate(createPostSchema),   // 3rd
  createPost                    // controller
);

// Array form works too
const guard = [authenticate, authorize('admin')];
router.delete('/posts/:id', guard, deletePost);
```

### 5.4 Error-handling middleware
Has **4 parameters** `(err, req, res, next)`. Express detects it using `fn.length === 4`. See [[#8. Error-Handling Middleware (Deep Dive)]].

### 5.5 Built-in middleware
Shipped with Express: `express.json()`, `express.urlencoded()`, `express.static()`, `express.raw()`, `express.text()`.

### 5.6 Third-party middleware
From npm: `cors`, `helmet`, `morgan`, `cookie-parser`, `multer`, `express-rate-limit`, `compression`, `passport`…

### Summary table

| Type | Scope | Example |
|---|---|---|
| Application-level | Whole app | `app.use(logger)` |
| Router-level | One router | `router.use(auth)` |
| Route-level | One route | `router.get('/x', mw, handler)` |
| Error-handling | Errors only (4 args) | `app.use((err,req,res,next)=>{})` |
| Built-in | Whole app | `express.json()` |
| Third-party | Any | `cors()`, `helmet()` |

### Path-scoped `app.use` behavior
`app.use('/api', mw)` runs for `/api`, `/api/users`, `/api/users/5`; it matches by **prefix**. Inside the middleware, `req.url` is **stripped** of the mount path while `req.originalUrl` keeps the full URL.

```js
app.use('/api', (req, res, next) => {
  console.log(req.url);          // "/users/5"
  console.log(req.originalUrl);  // "/api/users/5"
  console.log(req.baseUrl);      // "/api"
  next();
});
```

---

## 6. The next() Function - All Variants

| Call | Meaning |
|---|---|
| `next()` | Continue to the next matching middleware/route. |
| `next(err)` | Skip all normal middleware; jump to the next **error-handling** middleware. (`err` is any truthy value, except the special strings below.) |
| `next('route')` | Skip the remaining handlers of the **current route** and go to the next matching *route*. Works only in `app.METHOD()` / `router.METHOD()`. |
| `next('router')` | Exit the current **router** entirely and go back to the parent app. |

```js
app.get(
  '/user/:id',
  (req, res, next) => {
    if (req.params.id === '0') return next('route'); // skip next handler below
    next();
  },
  (req, res) => res.send('regular user')              // skipped if id === '0'
);

app.get('/user/:id', (req, res) => res.send('special: id is 0'));
```

> [!bug] `return next()` vs `next()`
> `next()` does **not** stop your function. Code after it still runs!
> ```js
> function bad(req, res, next) {
>   if (!req.user) {
>     res.status(401).json({ msg: 'no' });
>     next();              // ❌ continues to the next handler → "headers already sent"
>   }
> }
> function good(req, res, next) {
>   if (!req.user) return res.status(401).json({ msg: 'no' });   // ✅ return!
>   next();
> }
> ```
> **Habit:** always `return` when you respond or call `next` early.

---

## 7. Writing Custom Middleware (Hands-on)

### 7.1 Request logger (the "Hello World" of middleware)

```js
// middleware/logger.js
const logger = (req, res, next) => {
  const start = Date.now();

  // 'finish' fires when the response has been handed to the OS
  res.on('finish', () => {
    const ms = Date.now() - start;
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} - ${ms}ms`);
  });

  next();
};

module.exports = logger;
```

> [!tip] Interview insight
> Express has no built-in "after-response" hook. To run code *after* the handler, listen to `res.on('finish')` or `res.on('close')`. This is how `morgan` works.

### 7.2 Configurable middleware - the "factory" pattern
Middleware that accepts options is a **function that returns a middleware** (closure). Almost all third-party middleware works like this.

```js
// middleware/requireHeader.js
const requireHeader = (headerName) => {
  return (req, res, next) => {
    if (!req.get(headerName)) {
      return res.status(400).json({ message: `Missing header: ${headerName}` });
    }
    next();
  };
};

app.use('/api', requireHeader('x-api-key'));
```

### 7.3 Request ID / attaching data to `req`

```js
const { randomUUID } = require('crypto');

const requestId = (req, res, next) => {
  req.id = req.get('x-request-id') || randomUUID();
  res.setHeader('x-request-id', req.id);   // helps tracing across microservices
  next();
};
```

> [!note] `req` vs `res.locals`
> - `req.xyz` → commonly used to pass data to later middleware/controllers (e.g. `req.user`).
> - `res.locals` → the Express-sanctioned place for per-request data, mainly for template rendering. Both are fine; `req.user` is the convention for auth.

### 7.4 Async handler wrapper (avoid try/catch everywhere)

> [!warning] Express 4 vs Express 5
> - **Express 4:** if an `async` handler rejects/throws, Express does **not** catch it → unhandled rejection, request hangs. You must `try/catch` + `next(err)` or wrap the handler.
> - **Express 5** (now the default on npm): rejected promises from handlers/middleware are **automatically forwarded to `next(err)`**. The wrapper becomes optional, but you will still see it in tons of codebases and interviews, so know it.

```js
// utils/asyncHandler.js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

module.exports = asyncHandler;

// usage
router.get('/', asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json(users);
}));
```

### 7.5 Custom error class (used by the next sections)

```js
// utils/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.status = String(statusCode).startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;      // expected errors (bad input, not found) vs programmer bugs
    Error.captureStackTrace(this, this.constructor);
  }
}
module.exports = AppError;
```

### 7.6 Authentication middleware (JWT) ⭐ (asked in almost every interview)

```js
// middleware/auth.js
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const AppError = require('../utils/AppError');
const asyncHandler = require('../utils/asyncHandler');

exports.protect = asyncHandler(async (req, res, next) => {
  // 1. Get the token (Bearer header OR httpOnly cookie)
  let token;
  const header = req.headers.authorization;
  if (header && header.startsWith('Bearer ')) {
    token = header.split(' ')[1];
  } else if (req.cookies && req.cookies.token) {
    token = req.cookies.token;
  }
  if (!token) throw new AppError('You are not logged in', 401);

  // 2. Verify signature + expiry
  let decoded;
  try {
    decoded = jwt.verify(token, process.env.JWT_SECRET);
  } catch (err) {
    throw new AppError('Invalid or expired token', 401);
  }

  // 3. Does the user still exist?
  const user = await User.findById(decoded.id).select('-password');
  if (!user) throw new AppError('User no longer exists', 401);

  // 4. (Optional) did the user change password after the token was issued?

  // 5. Grant access: attach user to request
  req.user = user;
  next();
});
```

### 7.7 Authorization / RBAC middleware (factory + closure)

```js
// Authentication = "WHO are you?"   Authorization = "WHAT can you do?"
exports.authorize = (...roles) => (req, res, next) => {
  if (!req.user || !roles.includes(req.user.role)) {
    return next(new AppError('You do not have permission to do this', 403));
  }
  next();
};

// usage
router.delete('/:id', protect, authorize('admin', 'moderator'), deleteUser);
```

> [!tip] 401 vs 403 (commonly asked)
> **401 Unauthorized** = not authenticated (no/invalid credentials). **403 Forbidden** = authenticated but not allowed.

### 7.8 Validation middleware (with Zod)

```js
// middleware/validate.js
const { z } = require('zod');
const AppError = require('../utils/AppError');

const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse({ body: req.body, params: req.params, query: req.query });
  if (!result.success) {
    const msg = result.error.issues.map(i => `${i.path.join('.')}: ${i.message}`).join(', ');
    return next(new AppError(msg, 400));
  }
  req.body = result.data.body;   // use sanitized/coerced data
  next();
};

// schema
const registerSchema = z.object({
  body: z.object({
    name: z.string().min(2),
    email: z.string().email(),
    password: z.string().min(8),
  }),
  params: z.object({}).passthrough(),
  query: z.object({}).passthrough(),
});

router.post('/register', validate(registerSchema), register);
```

> [!note] Express 5 detail
> In Express 5, `req.query` is a **read-only getter**, so don't assign to it (`req.query = ...`). Writing to `req.body` is fine.

### 7.9 Rate limiter - build it yourself (fixed window, in-memory)

```js
// middleware/simpleRateLimit.js
const simpleRateLimit = ({ windowMs = 60_000, max = 100 } = {}) => {
  const hits = new Map();  // ip -> { count, resetAt }

  // cleanup so the Map doesn't grow forever (memory leak!)
  setInterval(() => {
    const now = Date.now();
    for (const [ip, v] of hits) if (v.resetAt <= now) hits.delete(ip);
  }, windowMs).unref();

  return (req, res, next) => {
    const now = Date.now();
    const rec = hits.get(req.ip);

    if (!rec || rec.resetAt <= now) {
      hits.set(req.ip, { count: 1, resetAt: now + windowMs });
      return next();
    }
    if (rec.count >= max) {
      res.set('Retry-After', Math.ceil((rec.resetAt - now) / 1000));
      return res.status(429).json({ message: 'Too many requests' });
    }
    rec.count++;
    next();
  };
};
```

**Production version** uses `express-rate-limit` with a **Redis store**, because in-memory counters don't work across multiple server instances.

```js
const rateLimit = require('express-rate-limit');

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,                       // 10 login attempts / 15 min / IP
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  message: { message: 'Too many login attempts, try later' },
});
app.use('/api/v1/auth/login', authLimiter);
```

> [!question] Interview follow-up: algorithms
> Fixed window (above, simple, burst at boundaries) · Sliding window log/counter (more accurate) · **Token bucket** (allows bursts, smooth refill; common) · Leaky bucket (constant outflow).

### 7.10 Response-time header (overriding `res.end` / hooking into response)

```js
const responseTime = (req, res, next) => {
  const start = process.hrtime.bigint();
  const originalEnd = res.end;

  res.end = function (...args) {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    if (!res.headersSent) res.setHeader('X-Response-Time', `${ms.toFixed(2)}ms`);
    return originalEnd.apply(this, args);
  };
  next();
};
```
*(Monkey-patching `res.end` is how many libs work. Note: headers must be set before they're flushed, so real libs such as `response-time` use the `on-headers` package.)*

### 7.11 404 (Not Found) middleware

```js
const notFound = (req, res, next) => {
  next(new AppError(`Can't find ${req.method} ${req.originalUrl}`, 404));
};
```
Placed **after all routes**. If we got here, nothing matched.

### 7.12 Caching middleware (simple in-memory GET cache)

```js
const cache = (ttlMs = 30_000) => {
  const store = new Map();
  return (req, res, next) => {
    if (req.method !== 'GET') return next();
    const key = req.originalUrl;
    const hit = store.get(key);
    if (hit && hit.expires > Date.now()) {
      return res.set('X-Cache', 'HIT').json(hit.body);
    }
    const originalJson = res.json.bind(res);
    res.json = (body) => {
      store.set(key, { body, expires: Date.now() + ttlMs });
      res.set('X-Cache', 'MISS');
      return originalJson(body);
    };
    next();
  };
};
```

---

## 8. Error-Handling Middleware (Deep Dive)

### 8.1 Signature

```js
app.use((err, req, res, next) => { ... });   // 4 params, even if you don't use `next`!
```

> [!danger] You MUST declare all 4 parameters
> Express distinguishes error middleware by `fn.length === 4`. If you write `(err, req, res)`, Express treats it as a normal middleware, and it will **never** receive errors.

### 8.2 How errors reach it

```js
// 1. Synchronous throw → Express catches automatically
app.get('/a', (req, res) => { throw new Error('boom'); });

// 2. Async code in Express 4 → MUST call next(err) yourself
app.get('/b', async (req, res, next) => {
  try { await something(); } catch (e) { next(e); }
});

// 3. Callbacks → MUST call next(err)
app.get('/c', (req, res, next) => {
  fs.readFile('/nope', (err, data) => {
    if (err) return next(err);
    res.send(data);
  });
});

// 4. Express 5 → async handlers' rejections are forwarded automatically
app.get('/d', async (req, res) => { await something(); });  // OK in v5
```

> [!bug] Throwing inside `setTimeout` / event callbacks is NOT caught
> ```js
> app.get('/x', (req, res) => {
>   setTimeout(() => { throw new Error('crash'); }, 0);  // 💥 crashes the process
> });
> ```
> Thrown errors in later ticks are outside Express's call stack. Always `next(err)` or wrap.

### 8.3 Production-grade global error handler

```js
// middleware/errorHandler.js
const AppError = require('../utils/AppError');

const handleCastError = (err) => new AppError(`Invalid ${err.path}: ${err.value}`, 400);
const handleDuplicateKey = (err) => {
  const field = Object.keys(err.keyValue)[0];
  return new AppError(`Duplicate value for "${field}". Please use another.`, 409);
};
const handleValidation = (err) =>
  new AppError(Object.values(err.errors).map(e => e.message).join('. '), 400);
const handleJWT = () => new AppError('Invalid token. Please log in again.', 401);
const handleJWTExpired = () => new AppError('Your token has expired. Log in again.', 401);

const errorHandler = (err, req, res, next) => {
  // If headers were already sent, delegate to Express's default handler (closes the connection)
  if (res.headersSent) return next(err);

  let error = err;
  if (err.name === 'CastError') error = handleCastError(err);                 // bad Mongo ObjectId
  if (err.code === 11000) error = handleDuplicateKey(err);                    // unique index violation
  if (err.name === 'ValidationError') error = handleValidation(err);          // Mongoose validation
  if (err.name === 'JsonWebTokenError') error = handleJWT();
  if (err.name === 'TokenExpiredError') error = handleJWTExpired();
  if (err.type === 'entity.parse.failed') error = new AppError('Malformed JSON body', 400);

  const statusCode = error.statusCode || 500;

  if (process.env.NODE_ENV === 'development') {
    return res.status(statusCode).json({
      status: error.status || 'error',
      message: error.message,
      stack: err.stack,
    });
  }

  // production: never leak internals
  if (error.isOperational) {
    return res.status(statusCode).json({ status: error.status, message: error.message });
  }
  console.error('💥 UNEXPECTED ERROR:', err);       // send to Sentry/Datadog in real life
  res.status(500).json({ status: 'error', message: 'Something went wrong' });
};

module.exports = errorHandler;
```

### 8.4 Multiple error handlers (chained)

```js
app.use(logErrors);        // (err, req, res, next) => { console.error(err); next(err); }
app.use(clientErrorHandler);
app.use(finalErrorHandler);
```
Each can call `next(err)` to pass the error along.

### 8.5 Process-level safety net (outside middleware)

```js
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled Rejection:', reason);
  server.close(() => process.exit(1));   // let PM2/Docker/K8s restart the process
});
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1);
});
```

---

## 9. Under the Hood - Build Your Own Mini-Express

> [!success] This is the single best way to *truly* understand middleware, and a favorite deep-dive interview topic.

Idea: Keep an **array (stack)** of functions. Keep an **index**. `next()` increments the index and calls the next function. That's the whole trick.

```js
// mini-express.js
const http = require('http');

class MiniExpress {
  constructor() {
    this.stack = [];                         // list of { path, method, fn }
  }

  use(path, fn) {
    if (typeof path === 'function') { fn = path; path = '/'; }
    this.stack.push({ path, method: null, fn });
  }

  get(path, ...fns)  { fns.forEach(fn => this.stack.push({ path, method: 'GET',  fn, exact: true })); }
  post(path, ...fns) { fns.forEach(fn => this.stack.push({ path, method: 'POST', fn, exact: true })); }

  handle(req, res) {
    let i = 0;

    const next = (err) => {
      const layer = this.stack[i++];

      // End of stack: nothing handled it
      if (!layer) {
        res.statusCode = err ? 500 : 404;
        return res.end(err ? `Error: ${err.message}` : 'Not Found');
      }

      // Match method + path
      const pathMatches = layer.exact ? req.url === layer.path : req.url.startsWith(layer.path);
      const methodMatches = !layer.method || layer.method === req.method;
      if (!pathMatches || !methodMatches) return next(err);   // skip this layer

      const isErrorHandler = layer.fn.length === 4;

      try {
        if (err) {
          // we are in "error mode": only error handlers run
          return isErrorHandler ? layer.fn(err, req, res, next) : next(err);
        }
        // normal mode: skip error handlers
        if (isErrorHandler) return next();
        layer.fn(req, res, next);
      } catch (e) {
        next(e);                                            // sync throw → error mode
      }
    };

    next();
  }

  listen(port, cb) {
    return http.createServer((req, res) => this.handle(req, res)).listen(port, cb);
  }
}

module.exports = () => new MiniExpress();

// ---- usage ----
const app = module.exports();

app.use((req, res, next) => { console.log('LOG', req.method, req.url); next(); });
app.get('/hello', (req, res) => res.end('hi'));
app.get('/boom', () => { throw new Error('kaboom'); });
app.use((err, req, res, next) => { res.statusCode = 500; res.end('Handled: ' + err.message); });

app.listen(3000, () => console.log('mini-express on 3000'));
```

**What you just learned:**
- `next` is a **closure** over the index `i`.
- Error mode vs normal mode is just a flag (`err` argument) + `fn.length === 4`.
- Sync errors are caught using `try/catch` around each layer call.
- Ending the chain = simply not calling `next`.

---

## 10. The Onion Model (Koa) vs Express Chain

Express's flow is linear ("pipeline"). Koa (and `async/await` composition) gives an **onion**: code *before* `await next()` runs on the way in, code *after* runs on the way out.

```mermaid
sequenceDiagram
    participant Req as Request
    participant MW1 as Middleware 1
    participant MW2 as Middleware 2
    participant H as Handler
    Req->>MW1: enter
    MW1->>MW2: await next
    MW2->>H: await next
    H-->>MW2: returns
    MW2-->>MW1: resumes after next
    MW1-->>Req: response goes out
```

```js
// Koa-style compose, ~15 lines
function compose(middlewares) {
  return function (ctx) {
    let index = -1;
    function dispatch(i) {
      if (i <= index) return Promise.reject(new Error('next() called multiple times'));
      index = i;
      const fn = middlewares[i];
      if (!fn) return Promise.resolve();
      try {
        return Promise.resolve(fn(ctx, () => dispatch(i + 1)));
      } catch (err) {
        return Promise.reject(err);
      }
    }
    return dispatch(0);
  };
}

const run = compose([
  async (ctx, next) => { console.log('1 in');  await next(); console.log('1 out'); },
  async (ctx, next) => { console.log('2 in');  await next(); console.log('2 out'); },
  async (ctx)       => { console.log('handler'); },
]);
run({});
// 1 in → 2 in → handler → 2 out → 1 out
```

> [!tip] In Express you can *emulate* the "after" phase via `res.on('finish', ...)`, which is what loggers do. Redux middleware and Next.js middleware use similar compositional ideas.

---

## 11. Built-in and Third-Party Middleware You Must Know

| Middleware | Purpose | Notes |
|---|---|---|
| `express.json()` | Parse JSON bodies → `req.body` | Set `limit` (e.g. `'10kb'`) to block huge payloads |
| `express.urlencoded({extended:true})` | Parse HTML form bodies | |
| `express.static('public')` | Serve static files | Put it early to skip needless processing |
| `cors` | Set CORS headers | Needed when React (`:5173`) calls API (`:5000`) |
| `helmet` | Secure HTTP headers | CSP, HSTS, X-Frame-Options… |
| `morgan` | HTTP request logging | `dev`, `combined` formats |
| `cookie-parser` | Parse `Cookie` header → `req.cookies` | Needed for httpOnly JWT cookies |
| `multer` | `multipart/form-data` (file upload) | Use memory or disk storage; stream to S3/Cloudinary |
| `express-rate-limit` | Throttle requests | Use Redis store in prod |
| `compression` | Gzip/Brotli responses | |
| `express-mongo-sanitize` | Strip `$` and `.` from input → blocks NoSQL injection | Check compatibility with your Express version; or write a tiny sanitizer |
| `hpp` | HTTP parameter pollution protection | |
| `express-session` / `passport` | Sessions / auth strategies | |

### CORS in depth (very common confusion)

```js
const cors = require('cors');

app.use(cors({
  origin: ['http://localhost:5173', 'https://myapp.com'],  // whitelist, avoid '*' with credentials
  credentials: true,                                        // allow cookies
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));
```

- Browser sends a **preflight `OPTIONS`** request for "non-simple" requests (e.g. JSON content-type, custom headers, PUT/DELETE).
- The `cors` middleware answers preflight automatically *if it's registered before your routes*.
- React side with cookies: `fetch(url, { credentials: 'include' })` / `axios.defaults.withCredentials = true`.
- **CORS is enforced by the browser**, not the server. Postman/curl ignore it.

---

## 12. Real MERN Project - Putting It Together

### 12.1 Folder structure

```
server/
├── src/
│   ├── app.js                  # express app config (middleware wiring)
│   ├── server.js               # starts server, DB connect, graceful shutdown
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── post.controller.js
│   ├── middleware/
│   │   ├── auth.js             # protect, authorize
│   │   ├── errorHandler.js
│   │   ├── notFound.js
│   │   ├── validate.js
│   │   └── upload.js
│   ├── models/
│   │   ├── User.js
│   │   └── Post.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── post.routes.js
│   └── utils/
│       ├── AppError.js
│       └── asyncHandler.js
├── .env
└── package.json
```

> [!tip] Interview point: separate `app.js` and `server.js`
> `app.js` exports the Express app (no `listen`), so **supertest** can test it without opening a port.

### 12.2 `app.js`

```js
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const morgan = require('morgan');
const cookieParser = require('cookie-parser');
const rateLimit = require('express-rate-limit');

const authRoutes = require('./routes/auth.routes');
const postRoutes = require('./routes/post.routes');
const notFound = require('./middleware/notFound');
const errorHandler = require('./middleware/errorHandler');

const app = express();

app.set('trust proxy', 1);  // if behind Nginx/Heroku/Render so req.ip is correct for rate-limit

// 1. Security
app.use(helmet());
app.use(cors({ origin: process.env.CLIENT_URL, credentials: true }));
app.use(rateLimit({ windowMs: 15 * 60 * 1000, limit: 300 }));

// 2. Parsers
app.use(express.json({ limit: '10kb' }));
app.use(cookieParser());

// 3. Logging
if (process.env.NODE_ENV !== 'production') app.use(morgan('dev'));

// 4. Routes
app.get('/health', (req, res) => res.json({ ok: true }));
app.use('/api/v1/auth', authRoutes);
app.use('/api/v1/posts', postRoutes);

// 5. 404 + 6. Errors
app.use(notFound);
app.use(errorHandler);

module.exports = app;
```

### 12.3 `post.routes.js` - middleware chain per route

```js
const router = require('express').Router();
const { protect, authorize } = require('../middleware/auth');
const validate = require('../middleware/validate');
const upload = require('../middleware/upload');
const { createPostSchema } = require('../validators/post.validator');
const c = require('../controllers/post.controller');

router.get('/', c.getPosts);                          // public

router.use(protect);                                  // everything below needs login

router.post('/', upload.single('image'), validate(createPostSchema), c.createPost);
router.route('/:id')
  .get(c.getPost)
  .patch(c.updatePost)                                // ownership check inside controller/mw
  .delete(authorize('admin'), c.deletePost);

module.exports = router;
```

### 12.4 Ownership middleware (resource-level authorization)

```js
// middleware/checkOwnership.js
const checkOwnership = (Model) => async (req, res, next) => {
  const doc = await Model.findById(req.params.id);
  if (!doc) return next(new AppError('Not found', 404));

  const isOwner = doc.author.toString() === req.user.id;
  if (!isOwner && req.user.role !== 'admin') {
    return next(new AppError('You can only modify your own resources', 403));
  }
  req.resource = doc;      // avoid a 2nd DB query in the controller
  next();
};

router.patch('/:id', checkOwnership(Post), c.updatePost);
```

### 12.5 File upload with multer

```js
// middleware/upload.js
const multer = require('multer');
const AppError = require('../utils/AppError');

const storage = multer.memoryStorage();      // buffer in RAM, then upload to S3/Cloudinary

const fileFilter = (req, file, cb) => {
  if (!file.mimetype.startsWith('image/')) {
    return cb(new AppError('Only image files are allowed', 400), false);
  }
  cb(null, true);
};

module.exports = multer({ storage, fileFilter, limits: { fileSize: 2 * 1024 * 1024 } }); // 2MB
```

### 12.6 Login controller sending an httpOnly cookie

```js
const signToken = (id) =>
  jwt.sign({ id }, process.env.JWT_SECRET, { expiresIn: process.env.JWT_EXPIRES_IN || '7d' });

exports.login = asyncHandler(async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email }).select('+password');
  if (!user || !(await user.comparePassword(password))) {
    throw new AppError('Incorrect email or password', 401);
  }
  const token = signToken(user._id);

  res.cookie('token', token, {
    httpOnly: true,                                  // JS can't read it → XSS-safe
    secure: process.env.NODE_ENV === 'production',   // HTTPS only
    sameSite: 'lax',                                 // CSRF mitigation ('none' needs secure for cross-site)
    maxAge: 7 * 24 * 60 * 60 * 1000,
  });
  res.status(200).json({ status: 'success', user: { id: user._id, name: user.name } });
});
```

### 12.7 Graceful shutdown (`server.js`)

```js
const app = require('./app');
const mongoose = require('mongoose');

const server = app.listen(process.env.PORT || 5000);

const shutdown = () => {
  server.close(async () => {          // stop accepting new connections, finish in-flight
    await mongoose.connection.close();
    process.exit(0);
  });
};
process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

---

## 13. Middleware in the Rest of the MERN Stack

The *concept* (a function pipeline wrapping a core operation) shows up in every layer. Interviewers love when you connect them.

### 13.1 Mongoose middleware (hooks)
Run before/after Mongoose operations.

```js
const userSchema = new mongoose.Schema({ /* ... */ });

// pre-save: hash password
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

// pre-find: soft delete filter
userSchema.pre(/^find/, function (next) {
  this.where({ isDeleted: { $ne: true } });
  next();
});

// post-save: side effects
userSchema.post('save', function (doc) {
  console.log('User saved:', doc._id);
});
```

> [!warning] Gotchas
> - Use a **regular function**, not an arrow function, to keep `this` (document or query).
> - Document middleware (`save`, `validate`) vs **query middleware** (`find`, `updateOne`...) have different `this`.
> - `Model.updateOne()` etc. **don't** trigger `save` hooks.

### 13.2 Redux middleware (React side)
Sits between **dispatching an action** and the **reducer**. Signature is curried: `store => next => action => {}`.

```js
const logger = (store) => (next) => (action) => {
  console.log('dispatching', action);
  const result = next(action);       // pass to next middleware / reducer
  console.log('next state', store.getState());
  return result;
};
```
`redux-thunk` (async actions) and `redux-saga` are middleware. Redux Toolkit's `configureStore` includes thunk by default.

### 13.3 Axios interceptors (client-side "middleware")

```js
api.interceptors.request.use((config) => {
  config.headers.Authorization = `Bearer ${getToken()}`;
  return config;
});

api.interceptors.response.use(
  (res) => res,
  async (error) => {
    if (error.response?.status === 401) { /* refresh token or redirect to login */ }
    return Promise.reject(error);
  }
);
```

### 13.4 Next.js middleware (if you move beyond MERN)
`middleware.ts` at the project root runs **before** a request is completed (on the Edge runtime): used for auth redirects, i18n, A/B tests.

### 13.5 React "middleware-like" patterns
Higher-Order Components, `ProtectedRoute` wrappers and route loaders act as guards, the same concept as `authenticate` on the server.

```jsx
const ProtectedRoute = ({ children }) => {
  const { user, loading } = useAuth();
  if (loading) return <Spinner />;
  return user ? children : <Navigate to="/login" replace />;
};
```

> [!important] Never rely on client-side guards for security. They're UX only. **Real enforcement happens in server middleware.**

---

## 14. Security and Performance

### Security checklist (middleware-driven)
- [ ] `helmet()` for secure headers
- [ ] `cors` with an explicit origin whitelist
- [ ] `express.json({ limit })` to prevent huge-body DoS
- [ ] Rate limiting (stricter for `/login`, `/forgot-password`, OTP)
- [ ] Input validation (Zod / Joi / express-validator) on **every** external input
- [ ] NoSQL injection prevention: sanitize `$` operators (e.g. `{ "email": { "$gt": "" } }`)
- [ ] XSS: escape output on the client, set CSP, httpOnly cookies
- [ ] CSRF: `sameSite` cookies or CSRF tokens if using cookie auth
- [ ] Never expose stack traces in production
- [ ] Hash passwords with bcrypt/argon2; keep secrets in env vars
- [ ] `app.disable('x-powered-by')` (helmet does it)

### Performance tips
- **Order matters for speed:** put cheap, high-rejection middleware (rate-limit, static) early. Avoid running DB-hitting auth on public routes.
- Don't do heavy **synchronous** work (e.g. `bcrypt.hashSync`, big `JSON.parse`, `fs.readFileSync`) in middleware: it **blocks the event loop** for all users. See [[Node Event Loop]].
- Use `compression()`, caching headers (`ETag`, `Cache-Control`), and Redis caching for hot GETs.
- Mount middleware on specific routers/paths instead of globally if only a few routes need it.
- Stream big bodies/files; don't buffer them in memory.

---

## 15. Common Mistakes and Debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| `req.body` is `undefined` | `express.json()` missing or registered **after** routes; or wrong `Content-Type` | Register parser first; send `application/json` |
| Request hangs forever | Middleware neither responds nor calls `next()` | Add `next()` / `res.send()` |
| `Cannot set headers after they are sent to the client` | Responding twice, or `next()` after `res.send()`, or forgot `return` | `return res...`; `return next()` |
| Error handler never runs | Only 3 params; registered before routes; async error in Express 4 not passed to `next` | 4 params; register last; use `asyncHandler` |
| CORS error in browser | `cors()` missing/after routes; wrong origin; credentials mismatch | Register early; whitelist origin; `credentials: true` both sides |
| Middleware runs on all routes unexpectedly | `app.use(mw)` is global | Mount at path/router or inline |
| `req.user` undefined in controller | `protect` not applied or ran after the controller | Check order in route definition |
| Route returns 404 though defined | Router mounted at a different prefix; or an earlier `app.use('/api', mw)` ended request | Log `req.originalUrl`; check mounting |
| Rate limit blocks everyone as one user | Behind proxy and `req.ip` is proxy IP | `app.set('trust proxy', 1)` |

### Debugging toolkit

```js
// Print the registered middleware stack (Express 4)
app._router.stack.forEach((l, i) => console.log(i, l.name, l.regexp));
// Express 5 router internals changed: rely on logging middleware / DEBUG=express:* instead

// Verbose Express internals
// DEBUG=express:* node server.js
```

Drop temporary logs: `app.use((req,res,next)=>{ console.log('HIT mwX'); next(); })` between suspects to see where the chain breaks.

---

## 16. Testing Middleware

### Unit test (mock `req`, `res`, `next`) with Jest

```js
const { authorize } = require('../middleware/auth');

describe('authorize()', () => {
  const mockRes = () => ({ status: jest.fn().mockReturnThis(), json: jest.fn() });

  it('calls next() when role allowed', () => {
    const req = { user: { role: 'admin' } };
    const next = jest.fn();
    authorize('admin')(req, mockRes(), next);
    expect(next).toHaveBeenCalledWith();          // called with no args
  });

  it('forwards 403 error when role not allowed', () => {
    const req = { user: { role: 'user' } };
    const next = jest.fn();
    authorize('admin')(req, mockRes(), next);
    expect(next).toHaveBeenCalledWith(expect.objectContaining({ statusCode: 403 }));
  });
});
```

### Integration test with Supertest

```js
const request = require('supertest');
const app = require('../app');

describe('GET /api/v1/posts (protected)', () => {
  it('401 without token', async () => {
    const res = await request(app).get('/api/v1/posts/me');
    expect(res.statusCode).toBe(401);
  });

  it('200 with valid token', async () => {
    const token = await getTestToken();
    const res = await request(app)
      .get('/api/v1/posts/me')
      .set('Authorization', `Bearer ${token}`);
    expect(res.statusCode).toBe(200);
  });
});
```

---

## 17. Interview Questions with Answers

> [!tip] How to answer in interviews
> **Define → Explain how it works → Give a concrete example → Mention trade-offs/edge cases.** Draw the pipeline if there's a whiteboard.

### 🟢 Fundamentals

**Q1. What is middleware in Express?**
A function with access to `req`, `res`, and `next`. It runs during the request-response cycle, can modify req/res, end the cycle, or call `next()` to pass control to the next function. Express itself is essentially a routing + middleware framework.

**Q2. What happens if a middleware doesn't call `next()` or send a response?**
The request hangs (no response is ever sent) until the client or a proxy times out. It also holds the connection open → resource leak under load.

**Q3. Difference between `app.use()` and `app.get()`?**
`app.use(path?, fn)` matches **any HTTP method** and path **prefix**; `app.get(path, fn)` matches only **GET** and the **exact** path (with params). `use` mounts middleware; `get` defines a route handler (which is also middleware).

**Q4. Why does middleware order matter?**
Express executes layers sequentially in registration order. E.g., `express.json()` must be before routes using `req.body`; error handlers must be last; an auth middleware must be before protected routes; `cors` before routes so preflight is answered.

**Q5. Name the types of middleware.**
Application-level, router-level, route-level (inline), error-handling, built-in, third-party.

**Q6. How does Express identify error-handling middleware?**
By arity: `fn.length === 4` → `(err, req, res, next)`. Declaring only 3 params makes it a normal middleware.

**Q7. What is `next(err)`, and what does `next('route')` do?**
`next(err)` skips non-error middleware and jumps to the error handler. `next('route')` bypasses the remaining callbacks of the current route and goes to the next matching route.

**Q8. Difference between `res.send()`, `res.json()`, `res.end()`?**
`res.end()` is Node's low-level, ends the response with no content-type handling. `res.send()` is Express: sets Content-Type/Content-Length, handles strings/Buffers/objects. `res.json()` serializes with `JSON.stringify` and sets `application/json`. All end the cycle.

**Q9. Authentication vs Authorization? Where does each live?**
Authentication verifies identity (`protect` middleware: verify JWT, attach `req.user`). Authorization checks permission (`authorize('admin')`, ownership checks). Authentication always runs first.

### 🟡 Intermediate

**Q10. How do you handle errors in async middleware/handlers?**
Express 4: wrap in try/catch and call `next(err)`, or use an `asyncHandler` wrapper (`Promise.resolve(fn(...)).catch(next)`). Express 5: rejected promises are auto-forwarded to `next(err)`. Plus a global error handler and process-level `unhandledRejection` handling.

**Q11. How would you pass data from one middleware to another?**
Attach it to `req` (`req.user`, `req.id`) or `res.locals`. Each request has its own `req`/`res`, so no cross-request leakage (unlike module-level variables, which are shared across *all* requests, a classic bug).

**Q12. How do you create middleware that takes configuration?**
Use a factory (higher-order function) that returns the middleware, which closes over the options: `const limit = (max) => (req,res,next) => {...}`.

**Q13. Explain CORS and the preflight request. Why does the browser block my React → Express call?**
Browsers enforce the Same-Origin Policy. A cross-origin request needs the server to opt in with `Access-Control-Allow-Origin` etc. For non-simple requests the browser first sends an `OPTIONS` preflight; the `cors` middleware must respond to it with allowed methods/headers. With cookies, you need `credentials: true` on both sides and a non-wildcard origin.

**Q14. How does `express.json()` work? What if the body is huge or malformed?**
It reads the request stream, buffers it up to `limit` (default 100kb), checks `Content-Type`, parses with `JSON.parse`, and sets `req.body`. Over limit → `413`; malformed → `400` error with `type: 'entity.parse.failed'`, caught by your error handler.

**Q15. How would you implement rate limiting? What are the trade-offs?**
Per-IP/per-user counter in a window. Algorithms: fixed window (simple, boundary bursts), sliding window, token bucket. In-memory only works for a single instance; for multiple instances use **Redis** (atomic `INCR` + `EXPIRE`, or Lua scripts). Consider keying by user id/API key rather than IP (NAT/proxies), and `trust proxy`.

**Q16. Where do you put the 404 handler and why?**
After all routes, before the error handler. If the request reaches it, no route matched. It creates a 404 `AppError` and forwards via `next(err)` to the global handler for a consistent response shape.

**Q17. How do you apply middleware to only some routes?**
Mount on a path (`app.use('/admin', mw)`), on a specific router (`router.use(mw)`), or inline (`router.get('/x', mw, handler)`). Order inside the router matters: routes defined *before* `router.use(protect)` remain public.

**Q18. What's the difference between `req.url`, `req.originalUrl`, `req.baseUrl`, `req.path`?**
`originalUrl` is the full original URL; `baseUrl` is the mount path of the router; `url` is the path *relative to the mount point* (changes inside mounted middleware); `path` is `url` without the query string.

**Q19. How do Mongoose middleware (hooks) differ from Express middleware?**
Mongoose hooks wrap **model operations** (`save`, `find`, `deleteOne`…) rather than HTTP requests; they use `pre`/`post`, `this` refers to a document or query, and they live at the data layer. Express middleware wraps the HTTP cycle at the web layer. Same pipeline idea, different layer.

### 🔴 Advanced / Senior-leaning (FAANG-style)

**Q20. How is middleware implemented internally in Express?**
Express keeps an ordered stack of `Layer` objects (path matcher + handler). On each request, the router's `handle` function walks the stack with an index; `next()` advances the index and finds the next layer whose path/method matches. Error mode is entered when `next(err)` is called: non-error layers are skipped and only layers with arity 4 are invoked. Sync exceptions are caught via try/catch around each layer call. (Be ready to code a mini version: see [[#9. Under the Hood - Build Your Own Mini-Express]].)

**Q21. Express chain vs Koa's onion model?**
Express middleware is mostly linear and callback-based; "after" logic needs events like `res.on('finish')`. Koa uses `async (ctx, next)` with `await next()`, so downstream completes and control returns upstream: natural place for timing, try/catch error handling, response transformation.

**Q22. A request occasionally hangs in production. How do you debug it?**
Reproduce with logging: add request-id + entry/exit logs per middleware; use `DEBUG=express:*`; check for middleware missing `next()`/response in some branch (e.g. an `if` without `else`), unresolved promises, DB queries without timeouts, event loop blocked (check with `clinic.js`/`--prof`/event loop lag metrics), connection pool exhaustion, or upstream timeouts. Add server timeouts (`server.setTimeout`) and a timeout middleware.

**Q23. Design a scalable authentication system using middleware (access + refresh tokens).**
Short-lived access token (≈15 min) in memory or Authorization header; long-lived refresh token in **httpOnly, secure, sameSite cookie**, stored hashed server-side (allow revocation, rotation, reuse detection). `protect` middleware verifies access token; a `/refresh` endpoint issues new access tokens and **rotates** the refresh token. Add rate limiting on login, account lockout/backoff, and logout that invalidates the refresh token. Consider token blacklist (Redis) for forced logout.

**Q24. How would you implement idempotency for `POST /payments` using middleware?**
Client sends `Idempotency-Key`. Middleware checks Redis for the key: if completed → return the stored response; if in-progress → `409`; else mark in-progress (`SET NX` with TTL), let the handler run, capture response (monkey-patch `res.json`), store result with TTL. Handles retries/double-clicks safely.

**Q25. How do you make middleware work in a microservices / API gateway context?**
Move cross-cutting concerns (auth, rate limit, logging, request-id propagation, tracing headers) to an **API gateway** (Kong, NGINX, AWS API Gateway) or shared middleware package; services trust gateway-validated identity headers (with mTLS/internal network). Propagate `x-request-id`/`traceparent` for distributed tracing.

**Q26. What are the pitfalls of storing state in module-level variables inside middleware?**
Shared across all requests (race conditions, data leaks between users), lost on restart, not shared across processes/instances (cluster, K8s replicas), and can leak memory (unbounded Maps). Use per-request `req`/`res.locals`, or external stores (Redis).

**Q27. How does Express handle a request body when middleware order changes, and how do you handle webhooks needing the raw body (e.g. Stripe)?**
Signature verification needs the *raw* bytes. If `express.json()` runs first, the raw body is consumed/parsed. Solutions: mount the webhook route **before** `express.json()` with `express.raw({ type: 'application/json' })`, or use the `verify` callback in `express.json({ verify: (req,res,buf)=>{ req.rawBody = buf } })`.

**Q28. Explain `trust proxy`.**
Behind a reverse proxy/load balancer, the socket's IP is the proxy's. With `app.set('trust proxy', n)`, Express reads `X-Forwarded-For`/`-Proto` correctly so `req.ip`, `req.protocol`, `req.secure` are accurate. Mis-setting it lets attackers spoof IPs and bypass rate limits.

**Q29. How do you do request timeouts/cancellation in middleware?**
Set `server.requestTimeout`/`headersTimeout`; a timeout middleware that starts a timer and responds `503/408` if the handler hasn't finished, clearing the timer on `finish`. Pass an `AbortController` signal down to DB/HTTP calls so work is actually cancelled, since responding early doesn't stop the handler's work.

**Q30. Can you have two middleware both modify `res.json`? What breaks?**
Yes (wrapping), and it's order-dependent: each wrapper must call the previous implementation (`originalJson`). Pitfalls: forgetting to bind `this`, calling twice, `headersSent` issues, and `res.send` internally calling `res.json` in some paths. Prefer explicit response helper functions over monkey-patching when possible.

---

## 18. Machine-Coding Practice Problems

Do these **without looking** at the notes. Time yourself (30-45 min each). Test with `curl`/Postman/Jest.

1. ⭐ **Mini-Express:** implement `use`, `get`, `post`, `next`, error middleware, and path params (`/users/:id`).
2. ⭐ **Rate limiter:** token-bucket middleware with per-IP buckets, `429`, `Retry-After`, and `X-RateLimit-*` headers; then plug in Redis.
3. ⭐ **Auth system:** register/login/logout, `protect`, `authorize`, refresh-token rotation.
4. **Request logger:** JSON logs with request-id, method, url, status, duration, user id; write to a file via stream.
5. **Response cache:** `cache(ttl)` with LRU eviction (build LRU with `Map`), cache invalidation on non-GET to same resource.
6. **Idempotency middleware** (see Q24).
7. **Validation:** build a tiny schema validator (`string().min(3)`, `number()`, `email()`) and a `validate(schema)` middleware.
8. **Request timeout + circuit breaker** middleware for an upstream call.
9. **Pagination/filter/sort middleware** that parses `?page=&limit=&sort=&fields=` into `req.queryOptions` and sanitizes it.
10. **Maintenance mode / feature-flag** middleware toggled by an env var or Redis key.
11. **Compose function:** implement Koa's `compose` and add a test for "next() called multiple times".
12. **Audit-log middleware** that records who changed what (before/after) for `PATCH`/`DELETE`.

---

## 19. Cheat Sheet

```text
┌──────────────────────────────────────────────────────────────┐
│ MIDDLEWARE = fn(req, res, next)                              │
│ • Runs in registration order                                 │
│ • Must: respond  OR  next()  OR  next(err)                   │
│ • return before res.* / next() when exiting early            │
│ • Error middleware = 4 args (err, req, res, next), put LAST  │
│ • next('route') skip rest of route · next('router') leave    │
│ • Factory pattern for config: (opts) => (req,res,next)=>{}   │
│ • Async: Express4 → asyncHandler/try-catch; Express5 → auto  │
└──────────────────────────────────────────────────────────────┘
```

**Standard order:** `helmet → cors → rateLimit → json/urlencoded → cookieParser → logger → routes → notFound → errorHandler`

**Status codes:** `200 OK` · `201 Created` · `204 No Content` · `400 Bad Request` · `401 Unauthenticated` · `403 Forbidden` · `404 Not Found` · `409 Conflict` · `413 Payload Too Large` · `422 Unprocessable` · `429 Too Many Requests` · `500 Server Error` · `503 Unavailable`

**Snippets to memorize:** `asyncHandler`, `protect`, `authorize`, `validate`, `errorHandler`, `notFound`.

---

## 20. What to Learn Next

Suggested roadmap for a FAANG/MANGA-oriented MERN path. Tell me which one to teach next, and I'll write a full note like this one:

1. [[Node Event Loop]] (phases, microtasks vs macrotasks, blocking, worker threads, cluster, streams)
2. [[JWT Authentication]] (access/refresh, OAuth2, sessions vs tokens, CSRF/XSS)
3. [[REST API Design]] (resources, versioning, pagination, idempotency, HATEOAS, OpenAPI)
4. **MongoDB deep dive** (indexes, aggregation pipeline, transactions, schema design, sharding/replication)
5. **Mongoose** (populate, hooks, virtuals, lean, N+1)
6. **React internals** (reconciliation, hooks, memoization, concurrent rendering, performance)
7. **Redis & caching strategies**
8. **System design for web devs** (load balancers, CDN, queues, rate limiters, scaling Node)
9. **DSA track** (arrays/strings, hashmaps, two pointers, sliding window, trees/graphs, DP: this is what actually clears FAANG rounds, alongside the above)
10. **Testing & CI/CD, Docker, deployment**

> [!quote] Mentor's note
> Reading ≠ mastery. For this topic: **(1)** re-type the mini-Express from memory, **(2)** build the auth + error-handling stack in a small project, **(3)** solve 5 problems from section 18, **(4)** explain Q1-Q10 out loud as if in an interview. Come back with your code and I'll review it.

---
*Tags: #mern #express #middleware #interview #backend*
