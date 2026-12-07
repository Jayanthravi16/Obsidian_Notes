---
title: Error Handling (Server + Client) and Express Router
aliases: [Error Handling MERN, Express Router Notes]
tags: [mern, express, router, error-handling, react, axios, interview, faang]
created: 2026-10-21
status: learning
prev: "[[MERN - Middlewares Masterclass]]"
---

# 🛡️ Error Handling (Server + Client) and 🧭 Express Router

> [!abstract] Goal of this note
> 1. Understand **why** errors must be handled differently on the server and on the client, and how they travel through the whole MERN stack.
> 2. Build a **production-grade server error pipeline** (custom error class → async wrapper → 404 → global handler).
> 3. Build a **production-grade client error pipeline** (axios interceptors → normalized errors → Error Boundaries → UI feedback).
> 4. Master **`express.Router()`**: what each function does and how to structure a real API.

**Previous note:** [[MERN - Middlewares Masterclass]]. Error-handling middleware (4 args) is covered briefly there; here we go deep.

---

## 📑 Table of Contents
- [[#0. The Big Picture - Life of an Error in MERN]]
- [[#PART A - SERVER-SIDE ERROR HANDLING]]
  - [[#A1. Why error handling matters]]
  - [[#A2. Kinds of errors]]
  - [[#A3. HTTP status codes cheat table]]
  - [[#A4. AppError - custom error class (line by line)]]
  - [[#A5. asyncHandler (line by line)]]
  - [[#A6. Express 4 vs Express 5 async behavior]]
  - [[#A7. notFound middleware]]
  - [[#A8. Global error handler (line by line)]]
  - [[#A9. Using it in controllers]]
  - [[#A10. Validation errors with field details]]
  - [[#A11. Process-level errors]]
  - [[#A12. Logging errors]]
- [[#PART B - CLIENT-SIDE ERROR HANDLING]]
  - [[#B1. Types of client errors]]
  - [[#B2. fetch vs axios - the 4xx/5xx trap]]
  - [[#B3. The axios error object anatomy]]
  - [[#B4. ApiError and normalizeError (line by line)]]
  - [[#B5. Axios instance + interceptors]]
  - [[#B6. Silent token refresh with a request queue]]
  - [[#B7. Handling errors in components (loading / error / data)]]
  - [[#B8. Showing server field errors in forms]]
  - [[#B9. Error Boundaries (rendering errors)]]
  - [[#B10. Global safety nets]]
  - [[#B11. Retry with exponential backoff]]
  - [[#B12. UX rules for error messages]]
- [[#PART C - EXPRESS ROUTER]]
  - [[#C1. What is a Router and why use it]]
  - [[#C2. Creating a Router and its options]]
  - [[#C3. Every Router function explained]]
  - [[#C4. Controllers vs routes]]
  - [[#C5. router.route() chaining]]
  - [[#C6. router.param() (line by line)]]
  - [[#C7. Nested routers and mergeParams]]
  - [[#C8. Route ordering pitfalls]]
  - [[#C9. API versioning with an index router]]
  - [[#C10. Router-scoped error handlers]]
  - [[#C11. Express 5 path syntax changes]]
- [[#PART D - END-TO-END TRACE]]
- [[#PART E - INTERVIEW Q&A]]
- [[#PART F - PRACTICE TASKS]]
- [[#Cheat Sheet]]

---

## 0. The Big Picture - Life of an Error in MERN

An error can start in **any layer** (DB, controller, network, UI). Our job is to make sure it always ends as **a clear message for the user** and **a useful log for the developer**, and that **it never crashes the server or blanks the screen**.

```mermaid
flowchart TD
    subgraph CL["React Client"]
        UI["Component or Form"] --> AX["axios call"]
        INT["Response Interceptor<br/>normalizeError"] --> UI2["UI shows toast, field error or fallback page"]
        EB["Error Boundary<br/>catches render errors"] --> UI2
    end
    subgraph SV["Express Server"]
        R["Router"] --> MW["Middleware: auth, validate"]
        MW --> CTRL["Controller"]
        CTRL --> DB[("MongoDB")]
        CTRL -.->|"throw AppError"| EH["Global Error Handler"]
        MW -.->|"next err"| EH
        DB -.->|"Mongoose errors"| EH
        NF["404 notFound"] --> EH
    end
    AX -->|"HTTP request"| R
    EH -->|"JSON with status, message, errors"| INT
```

**Two golden rules**
1. **Server:** convert *every* failure into a **consistent JSON shape** + correct HTTP status code. Never leak stack traces in production.
2. **Client:** never trust that a request succeeds. Every API call has **three outcomes**: loading, success, failure. Design UI for all three.

---

# PART A - SERVER-SIDE ERROR HANDLING

## A1. Why error handling matters

| Without proper handling | With proper handling |
|---|---|
| Server crashes on one bad request | Server stays up, returns a clean error |
| Client receives HTML stack trace | Client receives predictable JSON |
| Security leak (file paths, DB details) | Generic message in production, details only in logs |
| try/catch copy-pasted in every controller | One central place for all error logic |
| Impossible to debug in production | Logs with request id and context |

## A2. Kinds of errors

| Category | Examples | Who is at fault | What to do |
|---|---|---|---|
| **Operational errors** | Invalid input, wrong password, resource not found, duplicate email, DB temporarily down, 3rd-party timeout | Environment / user | **Handle gracefully**: send proper status + message |
| **Programmer errors** | `undefined.property`, wrong argument type, forgot `await`, typo | Developer | **Fix the code.** Return generic 500, log in detail, (ideally) restart process |

This distinction is why our `AppError` has an `isOperational` flag. It tells the global handler *"this one is expected, show the message to the user"* vs *"this is a bug, hide the details"*.

## A3. HTTP status codes cheat table

| Code | Name | Use when |
|---|---|---|
| 400 | Bad Request | Malformed/invalid input, validation failure |
| 401 | Unauthorized | Not logged in / bad token (really "unauthenticated") |
| 403 | Forbidden | Logged in but lacks permission |
| 404 | Not Found | Resource or route doesn't exist |
| 409 | Conflict | Duplicate (unique key), version conflict |
| 413 | Payload Too Large | Body exceeds limit |
| 422 | Unprocessable Entity | Syntactically valid but semantically invalid (some teams use this for validation instead of 400) |
| 429 | Too Many Requests | Rate limited |
| 500 | Internal Server Error | Unexpected bug |
| 502/503/504 | Bad Gateway / Unavailable / Gateway Timeout | Upstream/overload/timeouts |

> [!tip] Interview line
> "**4xx = client's fault, don't retry blindly. 5xx = server's fault, may be retried** (if the operation is idempotent)."

---

## A4. AppError - custom error class (line by line)

```js
// src/utils/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500, options = {}) {
    super(message);                                   // (1)

    this.statusCode = statusCode;                     // (2)
    this.status = String(statusCode).startsWith('4') ? 'fail' : 'error';  // (3)
    this.code = options.code;                         // (4)
    this.errors = options.errors;                     // (5)
    this.isOperational = true;                        // (6)

    Error.captureStackTrace(this, this.constructor);  // (7)
  }
}

module.exports = AppError;
```

**What each line does**

1. `super(message)`: calls the built-in `Error` constructor so `err.message` and `err.stack` work, and `err instanceof Error` stays `true`.
2. `statusCode`: the HTTP status we want to send (404, 401, ...). The global handler reads this.
3. `status`: a human-readable category: `'fail'` for client errors (4xx), `'error'` for server errors (5xx). It follows the JSend convention; the client can branch on it.
4. `code`: optional **machine-readable** string like `'EMAIL_TAKEN'` or `'TOKEN_EXPIRED'`. Messages change and get translated; codes stay stable, so the **frontend should branch on `code`, not on message text**.
5. `errors`: optional array for field-level details, e.g. `[{ field: 'email', message: 'Invalid email' }]`.
6. `isOperational = true`: marks this as an expected, trusted error whose message is **safe to show** the user. Any error *not* created by us (a random `TypeError`) lacks this flag, so we treat it as a bug.
7. `Error.captureStackTrace(this, this.constructor)`: builds a clean stack trace that **excludes** the `AppError` constructor frame, so the stack starts where the error was actually created.

**Usage**
```js
throw new AppError('Post not found', 404);
throw new AppError('Email already in use', 409, { code: 'EMAIL_TAKEN' });
throw new AppError('Validation failed', 400, {
  code: 'VALIDATION_ERROR',
  errors: [{ field: 'email', message: 'Invalid email' }],
});
```

---

## A5. asyncHandler (line by line)

```js
// src/utils/asyncHandler.js
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

module.exports = asyncHandler;
```

**Step by step**

- `asyncHandler(fn)`: a **higher-order function**: takes your controller `fn` and returns a *new* middleware `(req, res, next)`. Express calls this new function.
- `fn(req, res, next)`: runs your real controller. If `fn` is `async`, it returns a **Promise**.
- `Promise.resolve(...)`: normalizes the result. If `fn` returned a non-promise value, it is wrapped in a resolved promise, so `.catch` is always available.
- `.catch(next)`: if the promise **rejects** (i.e. your async code threw or an `await` failed), `next` is called with the error → equivalent to `next(err)` → Express skips to the error handler.

**Without vs with**
```js
// ❌ Express 4: if User.find() rejects, nobody catches it → request hangs + unhandledRejection
router.get('/', async (req, res) => {
  const users = await User.find();
  res.json(users);
});

// ✅ with try/catch (verbose, repeated everywhere)
router.get('/', async (req, res, next) => {
  try {
    const users = await User.find();
    res.json(users);
  } catch (err) {
    next(err);
  }
});

// ✅ with asyncHandler (clean)
router.get('/', asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json(users);
}));
```

---

## A6. Express 4 vs Express 5 async behavior

| | Express 4 | Express 5 |
|---|---|---|
| `throw` inside **sync** handler | ✅ caught automatically | ✅ caught |
| `throw` / rejected promise in **async** handler | ❌ **not** caught → hang | ✅ **auto-forwarded** to error handler |
| Need `asyncHandler`? | Yes | Optional (still common in existing code) |

> [!warning] Interview safe answer
> "In Express 4 I wrap async handlers (or use `express-async-errors`). In Express 5 rejected promises are forwarded automatically, but I still understand the wrapper because most production codebases run v4 or keep the wrapper."

Either way, **errors thrown inside callbacks/timers** (`setTimeout`, event emitters) are never caught by Express; always forward with `next(err)` there.

---

## A7. notFound middleware

```js
// src/middleware/notFound.js
const AppError = require('../utils/AppError');

const notFound = (req, res, next) => {
  next(new AppError(`Route not found: ${req.method} ${req.originalUrl}`, 404, { code: 'ROUTE_NOT_FOUND' }));
};

module.exports = notFound;
```

- It is registered **after all routers**. If a request reaches it, **no route matched**.
- It doesn't send the response itself; it creates an `AppError` and calls `next(err)`, so the global handler formats it in the **same JSON shape** as every other error. Single source of truth.
- `req.originalUrl` shows the full path the user requested (including the mount prefix and query), which is great for debugging.

---

## A8. Global error handler (line by line)

```js
// src/middleware/errorHandler.js
const AppError = require('../utils/AppError');

/* ---------- Converters: turn library-specific errors into AppError ---------- */

// Mongoose CastError: e.g. /posts/abc where "abc" is not a valid ObjectId
const handleCastError = (err) =>
  new AppError(`Invalid ${err.path}: ${err.value}`, 400, { code: 'INVALID_ID' });

// MongoDB duplicate key (error code 11000): unique index violated
const handleDuplicateKey = (err) => {
  const field = Object.keys(err.keyValue || {})[0] || 'field';
  return new AppError(`${field} already exists`, 409, {
    code: 'DUPLICATE_KEY',
    errors: [{ field, message: `${field} already exists` }],
  });
};

// Mongoose schema validation (required, minlength, enum, ...)
const handleValidationError = (err) => {
  const errors = Object.values(err.errors).map((e) => ({ field: e.path, message: e.message }));
  return new AppError('Validation failed', 400, { code: 'VALIDATION_ERROR', errors });
};

// jsonwebtoken errors
const handleJWTError = () => new AppError('Invalid token. Please log in again.', 401, { code: 'TOKEN_INVALID' });
const handleJWTExpired = () => new AppError('Token expired. Please log in again.', 401, { code: 'TOKEN_EXPIRED' });

/* ---------- The actual global middleware ---------- */
const errorHandler = (err, req, res, next) => {
  // (A) If a response is already partially sent, we can't send JSON. Let Express close the connection.
  if (res.headersSent) return next(err);

  // (B) Normalize: transform known library errors into our AppError
  let error = err;
  if (err.name === 'CastError') error = handleCastError(err);
  else if (err.code === 11000) error = handleDuplicateKey(err);
  else if (err.name === 'ValidationError') error = handleValidationError(err);
  else if (err.name === 'JsonWebTokenError') error = handleJWTError();
  else if (err.name === 'TokenExpiredError') error = handleJWTExpired();
  else if (err.type === 'entity.parse.failed') {
    error = new AppError('Malformed JSON in request body', 400, { code: 'BAD_JSON' });
  } else if (err.type === 'entity.too.large') {
    error = new AppError('Request body too large', 413, { code: 'PAYLOAD_TOO_LARGE' });
  }

  // (C) Decide status code
  const statusCode = error.statusCode || 500;

  // (D) Always log server errors (5xx) fully; 4xx are usually noise
  if (statusCode >= 500) {
    console.error(`[${req.id || '-'}] ${req.method} ${req.originalUrl}`, err);
  }

  // (E) Build the response body
  const body = {
    status: error.status || 'error',
    message: error.message,
    code: error.code,
    errors: error.errors,
  };

  // (F) Production safety: hide internal details of unexpected (non-operational) errors
  if (process.env.NODE_ENV === 'production' && !error.isOperational) {
    body.message = 'Something went wrong. Please try again later.';
    delete body.errors;
    body.code = 'INTERNAL_ERROR';
  }

  // (G) In development include the stack for faster debugging
  if (process.env.NODE_ENV === 'development') {
    body.stack = err.stack;
  }

  res.status(statusCode).json(body);
};

module.exports = errorHandler;
```

**Walkthrough of each block**

| Block | Why it exists |
|---|---|
| **Signature `(err, req, res, next)`** | Four params = Express recognizes it as an error handler (`fn.length === 4`). Must be registered **last**. |
| **(A) `res.headersSent`** | If headers already went out (streaming, partial send), calling `res.json` would throw "Cannot set headers after they are sent". Delegating to `next(err)` lets Express's default handler terminate the connection safely. |
| **(B) Converters** | Libraries throw their own shapes (`CastError`, `ValidationError`, `11000`...). Without conversion everything becomes a 500 with a confusing message. Converting gives the **right status code + friendly message**. |
| **(C) `statusCode`** | Unknown errors (a plain `TypeError`) have no `statusCode` → 500. |
| **(D) Logging** | 5xx means *our* bug/outage; we must see the full error. 4xx are user mistakes; logging each as an error floods the logs (log at `info`/`warn` if needed). |
| **(E) Consistent body** | Frontend can rely on `{status, message, code, errors}` **always**. This is the "contract" between your server and client. |
| **(F) Production hiding** | A programmer error's `message` could be `Cannot read properties of undefined (reading 'x')`, which leaks implementation details. Operational ones are written by us, so they are safe. |
| **(G) Dev stack** | Fast feedback while developing; never in production. |

**Wire it in `app.js` (order is critical)**
```js
app.use('/api/v1', apiRouter);   // all routes
app.use(notFound);               // 404 for anything unmatched
app.use(errorHandler);           // LAST: catches everything above
```

**Resulting JSON examples**
```json
// 404
{ "status": "fail", "message": "Route not found: GET /api/v1/foo", "code": "ROUTE_NOT_FOUND" }

// 400 validation
{
  "status": "fail",
  "message": "Validation failed",
  "code": "VALIDATION_ERROR",
  "errors": [{ "field": "email", "message": "Invalid email" }]
}

// 500 in production
{ "status": "error", "message": "Something went wrong. Please try again later.", "code": "INTERNAL_ERROR" }
```

---

## A9. Using it in controllers

```js
// src/controllers/post.controller.js
const Post = require('../models/Post');
const AppError = require('../utils/AppError');
const asyncHandler = require('../utils/asyncHandler');

// GET /api/v1/posts/:id
exports.getPost = asyncHandler(async (req, res) => {
  const post = await Post.findById(req.params.id).populate('author', 'name');
  if (!post) throw new AppError('Post not found', 404, { code: 'POST_NOT_FOUND' });

  res.status(200).json({ status: 'success', data: { post } });
});

// POST /api/v1/posts
exports.createPost = asyncHandler(async (req, res) => {
  const post = await Post.create({ ...req.body, author: req.user.id });
  res.status(201).json({ status: 'success', data: { post } });
});

// DELETE /api/v1/posts/:id
exports.deletePost = asyncHandler(async (req, res) => {
  const post = await Post.findById(req.params.id);
  if (!post) throw new AppError('Post not found', 404);
  if (post.author.toString() !== req.user.id) {
    throw new AppError('You can only delete your own posts', 403, { code: 'NOT_OWNER' });
  }
  await post.deleteOne();
  res.status(204).send();
});
```

**What to notice**
- Controllers contain **only the happy path + `throw`**. No try/catch, no `res.status(500)`.
- `throw` inside the `asyncHandler`-wrapped async function → rejected promise → `.catch(next)` → global handler.
- `findById('abc')` with an invalid id makes Mongoose throw a `CastError` → our handler converts it to a 400 automatically. We wrote **zero** code for that case in the controller.
- Success responses use the same envelope: `{ status: 'success', data: {...} }`.

---

## A10. Validation errors with field details

Sending **which field** failed lets the client highlight inputs. Here's a Zod-based validate middleware producing `errors[]`:

```js
// src/middleware/validate.js
const AppError = require('../utils/AppError');

const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse({ body: req.body, params: req.params, query: req.query });

  if (!result.success) {
    const errors = result.error.issues.map((issue) => ({
      field: issue.path.slice(1).join('.'),      // drop the leading "body"/"params"/"query"
      message: issue.message,
    }));
    return next(new AppError('Validation failed', 400, { code: 'VALIDATION_ERROR', errors }));
  }

  req.body = result.data.body;                   // use the cleaned/coerced data
  next();
};

module.exports = validate;
```

- `schema.safeParse(...)`: validates **without throwing**; returns `{ success, data | error }`.
- `issue.path`: e.g. `['body', 'email']`; `.slice(1)` removes `'body'` so the client gets `'email'`.
- `return next(new AppError(...))`: stops this middleware and forwards to the error handler (`return` prevents also calling `next()` below).
- `req.body = result.data.body`: replaces raw input with validated, trimmed, type-coerced data. (In Express 5 don't assign to `req.query`; it's a getter.)

---

## A11. Process-level errors

Some errors escape Express entirely. Add these in `server.js`:

```js
// server.js
process.on('uncaughtException', (err) => {
  console.error('UNCAUGHT EXCEPTION. Shutting down...', err);
  process.exit(1);                       // state may be corrupted → restart
});

const server = app.listen(PORT);

process.on('unhandledRejection', (reason) => {
  console.error('UNHANDLED REJECTION. Shutting down...', reason);
  server.close(() => process.exit(1));   // finish in-flight requests, then exit
});
```

- **`uncaughtException`**: a synchronous throw nobody caught. The process is in an unknown state → log and exit; **PM2 / Docker / Kubernetes restarts it**.
- **`unhandledRejection`**: a rejected promise without `.catch`. We close the server gracefully (finish current requests) and exit.
- Never "swallow" these and continue as if nothing happened; that leads to zombie servers with corrupted state.

---

## A12. Logging errors

`console.error` is fine for learning. In production use a structured logger (**pino** or **winston**) and ship logs to a service (Datadog, ELK, Sentry).

```js
const pino = require('pino');
const logger = pino({ level: process.env.LOG_LEVEL || 'info' });

// inside errorHandler (D):
if (statusCode >= 500) {
  logger.error({ err, reqId: req.id, method: req.method, url: req.originalUrl, userId: req.user?.id }, 'Unhandled error');
} else {
  logger.warn({ reqId: req.id, status: statusCode, msg: error.message }, 'Client error');
}
```

**What good logs include:** request id, user id (not PII), route, status code, stack, timestamp. This lets you answer *"what happened to this user's request at 3:42 AM?"*

---

# PART B - CLIENT-SIDE ERROR HANDLING

## B1. Types of client errors

| Type | Example | Where it surfaces | How to handle |
|---|---|---|---|
| **Network errors** | Offline, DNS failure, CORS block, timeout | `fetch` rejects / axios `error.request` with no `response` | "Check your connection", retry button |
| **HTTP errors** | 401, 403, 404, 409, 500 from your API | axios rejects (fetch **doesn't**) | Branch on `status`/`code` → redirect to login, toast, etc. |
| **Validation errors** | Server 400 with `errors[]` | Same as HTTP errors | Show per-field messages |
| **Rendering errors** | `undefined.map` inside a component | React render phase | **Error Boundary** + fallback UI |
| **Event-handler / async errors** | Exception in `onClick`, in `setTimeout`, in `useEffect` promise | **Not** caught by Error Boundaries | `try/catch`, global handlers |
| **Unexpected runtime errors** | Bugs anywhere | `window.onerror`, `unhandledrejection` | Log to Sentry, show generic fallback |

---

## B2. fetch vs axios - the 4xx/5xx trap

> [!bug] `fetch` does NOT reject on HTTP error statuses
> A `404` or `500` is still a **successful network round-trip**, so the promise **resolves**. It only rejects on network failure.

```js
// ❌ Many beginners think this catches 404/500. It doesn't.
try {
  const res = await fetch('/api/v1/posts/123');
  const data = await res.json();        // runs even for 404! data = error JSON
} catch (e) {
  // only runs for network failure
}

// ✅ Must check res.ok manually
const res = await fetch('/api/v1/posts/123');
if (!res.ok) {                           // ok === status in 200–299
  const errBody = await res.json().catch(() => ({}));   // body might not be JSON
  throw new Error(errBody.message || `HTTP ${res.status}`);
}
const data = await res.json();
```

**axios** automatically rejects for any status outside 2xx (configurable via `validateStatus`), which is why most MERN apps use it (plus interceptors, cancellation, timeouts, JSON by default). The rest of this note uses axios.

---

## B3. The axios error object anatomy

```js
try {
  await axios.get('/api/v1/posts/123');
} catch (error) {
  if (error.response) {
    // Server responded with non-2xx
    console.log(error.response.status);   // 404
    console.log(error.response.data);     // { status:'fail', message:'Post not found', code:'POST_NOT_FOUND' }
    console.log(error.response.headers);
  } else if (error.request) {
    // Request was sent but NO response (network down, timeout, CORS blocked, server crashed)
    console.log(error.code);              // 'ERR_NETWORK' or 'ECONNABORTED' (timeout)
  } else {
    // Something went wrong while setting up the request (bad config, thrown in interceptor)
    console.log(error.message);
  }
}
```

**Three branches, memorize them:**
1. `error.response` → **server replied with an error** (we have status + body).
2. `error.request` (no response) → **network / timeout / CORS**.
3. else → **client-side setup bug**.

Also: `axios.isCancel(error)` is true when you aborted the request on purpose (AbortController); do **not** show an error for that.

---

## B4. ApiError and normalizeError (line by line)

Goal: no matter what went wrong, the rest of the app always receives **one predictable error type**.

```js
// src/api/errors.js
import axios from 'axios';

export class ApiError extends Error {
  constructor({ message, status = 0, code = 'UNKNOWN', errors = [], isNetworkError = false }) {
    super(message);
    this.name = 'ApiError';
    this.status = status;                 // HTTP status (0 = no response)
    this.code = code;                     // machine-readable code from server
    this.errors = errors;                 // field errors [{field, message}]
    this.isNetworkError = isNetworkError;
  }
}

export function normalizeError(error) {
  // (1) We deliberately cancelled the request (AbortController)
  if (axios.isCancel(error)) {
    return new ApiError({ message: 'Request cancelled', code: 'CANCELLED' });
  }

  // (2) Server responded with an error status
  if (error.response) {
    const { status, data } = error.response;
    return new ApiError({
      message: data?.message || defaultMessageFor(status),
      status,
      code: data?.code || `HTTP_${status}`,
      errors: data?.errors || [],
    });
  }

  // (3) No response: network down, timeout, CORS
  if (error.request) {
    const isTimeout = error.code === 'ECONNABORTED';
    return new ApiError({
      message: isTimeout
        ? 'The request timed out. Please try again.'
        : 'Cannot reach the server. Check your internet connection.',
      code: isTimeout ? 'TIMEOUT' : 'NETWORK_ERROR',
      isNetworkError: true,
    });
  }

  // (4) Anything else (bug in our code)
  return new ApiError({ message: error.message || 'Unexpected error', code: 'CLIENT_ERROR' });
}

function defaultMessageFor(status) {
  if (status === 401) return 'Please log in to continue.';
  if (status === 403) return 'You do not have permission to do that.';
  if (status === 404) return 'We could not find what you were looking for.';
  if (status === 429) return 'Too many requests. Please slow down.';
  if (status >= 500) return 'Server error. Please try again later.';
  return 'Something went wrong.';
}
```

**Explanation**
- `ApiError extends Error`: so it works with `try/catch`, has a stack, and `instanceof ApiError` checks work.
- Fields mirror the **server contract** (`message`, `code`, `errors`), so the UI can use `err.code === 'EMAIL_TAKEN'` or `err.errors` directly.
- `normalizeError` handles **all four** possibilities in a priority order. Branch (2) prefers the server's own `message` (written by you, user-safe) and falls back to a default if the body isn't JSON (e.g., an Nginx 502 HTML page: `data?.message` is `undefined`).
- `isNetworkError` lets UI decide whether to show a "Retry" button or an offline banner.

---

## B5. Axios instance + interceptors

```js
// src/api/client.js
import axios from 'axios';
import { normalizeError } from './errors';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:5000/api/v1',
  timeout: 15000,               // (1) don't wait forever
  withCredentials: true,        // (2) send/receive httpOnly cookies cross-origin
  headers: { 'Content-Type': 'application/json' },
});

/* Request interceptor: runs BEFORE every request is sent */
api.interceptors.request.use(
  (config) => {
    // Example: attach token if you store it in memory (not needed for cookie auth)
    const token = getAccessToken();                // your own function
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;                                 // MUST return config
  },
  (error) => Promise.reject(normalizeError(error))
);

/* Response interceptor: runs on EVERY response */
api.interceptors.response.use(
  (response) => response,                          // success: pass through unchanged
  (error) => Promise.reject(normalizeError(error)) // failure: convert to ApiError
);
```

**What each part does**
- `axios.create({...})`: creates an **isolated instance** with defaults; avoids repeating base URL/timeouts and avoids polluting the global axios.
- `timeout`: otherwise a hung server freezes your spinner forever.
- `withCredentials: true`: required for cookies on cross-origin requests; the server must also set `cors({ credentials: true, origin: <exact origin> })`.
- **Request interceptor:** central place for auth headers, request ids, language headers. Must `return config`.
- **Response interceptor:** two callbacks (success, error). Returning `Promise.reject(...)` from the error callback keeps the call *rejected* for the caller, so components can `catch` an already-normalized `ApiError`.

**Result in components:** every `catch (err)` receives an `ApiError`, never a raw axios error.

---

## B6. Silent token refresh with a request queue

Scenario: access token expires after 15 min → API returns **401** → we want to refresh once and replay failed requests, without bouncing the user to login.

```js
// src/api/client.js (continued): replace the response interceptor above with this
let isRefreshing = false;
let waiting = [];                                   // requests waiting for refresh to finish

const flushWaiting = (error) => {
  waiting.forEach(({ resolve, reject }) => (error ? reject(error) : resolve()));
  waiting = [];
};

api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const original = error.config;                  // the failed request's config
    const status = error.response?.status;
    const isAuthRoute = original?.url?.includes('/auth/');

    // Only try refresh for 401s, once per request, and never for auth routes themselves
    if (status === 401 && !original._retry && !isAuthRoute) {
      // (a) A refresh is already running → wait for it, then retry
      if (isRefreshing) {
        return new Promise((resolve, reject) => waiting.push({ resolve, reject }))
          .then(() => api(original));
      }

      // (b) We are the first 401 → start the refresh
      original._retry = true;
      isRefreshing = true;
      try {
        await api.post('/auth/refresh');            // server sets new cookie
        flushWaiting(null);                         // release queued requests
        return api(original);                       // replay this request
      } catch (refreshError) {
        flushWaiting(refreshError);
        window.dispatchEvent(new Event('auth:logout'));   // app listens → clear state, go to /login
        return Promise.reject(normalizeError(refreshError));
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(normalizeError(error));
  }
);
```

**Why each piece exists**
- `original._retry`: a flag preventing **infinite loops** (retry → 401 → retry ...).
- `isAuthRoute`: if `/auth/refresh` itself returns 401, refreshing again would loop forever.
- `isRefreshing` + `waiting`: if 5 requests fail with 401 at the same moment, we must call `/refresh` **once**, not five times (refresh-token rotation would break otherwise). The other 4 requests are parked in the queue and replayed when the refresh completes.
- `api(original)`: re-sends the original request with the same config (and the new cookie).
- `auth:logout` event: decouples the API layer from React; a listener in your `AuthProvider` clears the user and navigates.

---

## B7. Handling errors in components (loading / error / data)

### A reusable hook

```js
// src/hooks/useFetch.js
import { useEffect, useState, useCallback } from 'react';
import { api } from '../api/client';

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);       // ApiError | null
  const [loading, setLoading] = useState(true);

  const load = useCallback(async (signal) => {
    setLoading(true);
    setError(null);
    try {
      const res = await api.get(url, { signal });  // AbortController signal
      setData(res.data.data);
    } catch (err) {
      if (err.code !== 'CANCELLED') setError(err); // ignore intentional aborts
    } finally {
      setLoading(false);
    }
  }, [url]);

  useEffect(() => {
    const controller = new AbortController();
    load(controller.signal);
    return () => controller.abort();               // cleanup: cancel on unmount/url change
  }, [load]);

  return { data, error, loading, retry: () => load() };
}
```

**Explained**
- Three pieces of state = the **three outcomes** (loading, error, data).
- `AbortController`: when the component unmounts or `url` changes, we cancel the in-flight request. This prevents **"setState on unmounted component"** warnings and **race conditions** (old response overwriting newer one).
- `err.code !== 'CANCELLED'`: our `normalizeError` marks cancelled requests; we don't treat them as failures.
- `finally { setLoading(false) }`: runs on success *and* failure, so the spinner always stops.
- `retry`: lets the UI offer a "Try again" button.

### Using it

```jsx
function PostPage({ id }) {
  const { data: post, error, loading, retry } = useFetch(`/posts/${id}`);

  if (loading) return <Spinner />;

  if (error) {
    if (error.status === 404) return <NotFound message="This post doesn't exist." />;
    return (
      <ErrorMessage message={error.message}>
        {error.isNetworkError && <button onClick={retry}>Retry</button>}
      </ErrorMessage>
    );
  }

  return <PostView post={post} />;
}
```

> [!tip] In bigger apps use **TanStack Query (React Query)**. It gives you `isLoading`, `isError`, `error`, automatic retries, caching, refetch on focus, and `onError` callbacks, which replaces most of this hook.

### Mutations (button clicks) need try/catch

Error Boundaries do **not** catch errors in event handlers. Handle them yourself:

```jsx
async function handleDelete() {
  try {
    setDeleting(true);
    await api.delete(`/posts/${id}`);
    toast.success('Post deleted');
    navigate('/');
  } catch (err) {
    toast.error(err.message);          // already user-friendly thanks to normalizeError
  } finally {
    setDeleting(false);
  }
}
```

---

## B8. Showing server field errors in forms

The server sends `errors: [{ field: 'email', message: 'Email already exists' }]`. The client maps it onto inputs:

```jsx
function RegisterForm() {
  const [form, setForm] = useState({ name: '', email: '', password: '' });
  const [fieldErrors, setFieldErrors] = useState({});   // { email: '...', password: '...' }
  const [formError, setFormError] = useState('');       // general error (not tied to a field)
  const [submitting, setSubmitting] = useState(false);

  const handleChange = (e) => {
    setForm({ ...form, [e.target.name]: e.target.value });
    setFieldErrors({ ...fieldErrors, [e.target.name]: undefined });   // clear that field's error on edit
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setFormError('');
    setFieldErrors({});
    setSubmitting(true);

    try {
      await api.post('/auth/register', form);
      navigate('/dashboard');
    } catch (err) {
      if (err.errors?.length) {
        // Convert [{field,message}] → { field: message }
        setFieldErrors(Object.fromEntries(err.errors.map((x) => [x.field, x.message])));
      } else {
        setFormError(err.message);          // e.g. "Cannot reach the server..."
      }
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      {formError && <div role="alert" className="error-banner">{formError}</div>}

      <input name="email" value={form.email} onChange={handleChange}
             aria-invalid={!!fieldErrors.email} aria-describedby="email-err" />
      {fieldErrors.email && <p id="email-err" className="error">{fieldErrors.email}</p>}

      {/* ...other fields... */}
      <button disabled={submitting}>{submitting ? 'Creating...' : 'Register'}</button>
    </form>
  );
}
```

**Key ideas**
- `Object.fromEntries(array.map(x => [key, value]))`: turns the server array into a lookup object for O(1) access per input.
- Clear a field's error as soon as the user edits it: better UX.
- Distinguish **field errors** (inline) from **form errors** (banner/toast).
- `aria-invalid` / `role="alert"`: accessibility so screen readers announce errors.
- **Still validate on the client too** (instant feedback, fewer requests), but **never rely on it**; the server is the source of truth.

---

## B9. Error Boundaries (rendering errors)

A React component that throws during **render** unmounts the whole tree, giving a **white screen**. An Error Boundary catches that and shows a fallback.

```jsx
// src/components/ErrorBoundary.jsx
import React from 'react';

export default class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  // (1) Runs during render phase after a descendant throws → returns new state
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // (2) Runs after the error is committed → for side effects (logging)
  componentDidCatch(error, info) {
    console.error('Caught by boundary:', error);
    // reportToSentry(error, { componentStack: info.componentStack });
  }

  // (3) Let the user retry by resetting the boundary state
  reset = () => this.setState({ hasError: false, error: null });

  render() {
    if (this.state.hasError) {
      return this.props.fallback
        ? this.props.fallback(this.state.error, this.reset)
        : (
          <div role="alert">
            <h2>Something went wrong.</h2>
            <button onClick={this.reset}>Try again</button>
          </div>
        );
    }
    return this.props.children;
  }
}
```

**Lifecycle methods explained**
- `static getDerivedStateFromError(error)`: **pure**, no side effects; just flips state so the next render shows the fallback.
- `componentDidCatch(error, info)`: used for **logging**; `info.componentStack` shows which components were involved.
- Must be a **class component** (there's still no hook equivalent). Or use the `react-error-boundary` library.

**Where to place boundaries (granularity)**
```jsx
<ErrorBoundary>                     {/* App-level: last resort, full-page fallback */}
  <Layout>
    <ErrorBoundary>                 {/* Route-level: one broken page doesn't kill nav/sidebar */}
      <Dashboard />
    </ErrorBoundary>
    <ErrorBoundary>                 {/* Widget-level: a broken chart doesn't kill the page */}
      <RevenueChart />
    </ErrorBoundary>
  </Layout>
</ErrorBoundary>
```

> [!warning] What Error Boundaries do NOT catch
> - Errors in **event handlers** (use try/catch)
> - **Asynchronous** code (`setTimeout`, promises, `async/await`)
> - **Server-side rendering** errors
> - Errors thrown **in the boundary itself**
>
> Workaround for async: catch the error and **rethrow it during render** so the boundary sees it:
> ```jsx
> const [, setState] = useState();
> const rethrow = (e) => setState(() => { throw e; });
> useEffect(() => { fetchData().catch(rethrow); }, []);
> ```

### With `react-error-boundary` (recommended)

```jsx
import { ErrorBoundary, useErrorBoundary } from 'react-error-boundary';

function Fallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Oops: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary FallbackComponent={Fallback} onError={logToSentry} resetKeys={[userId]}>
  <Profile userId={userId} />
</ErrorBoundary>

// Inside a child: send an async/event error up to the nearest boundary
function Child() {
  const { showBoundary } = useErrorBoundary();
  const load = async () => {
    try { await api.get('/x'); } catch (e) { showBoundary(e); }
  };
}
```
`resetKeys`: when any key changes (e.g. user navigates to another profile), the boundary automatically resets.

---

## B10. Global safety nets

```js
// src/main.jsx (once, at startup)
window.addEventListener('error', (event) => {
  // Uncaught synchronous errors outside React render
  reportToSentry(event.error);
});

window.addEventListener('unhandledrejection', (event) => {
  // Promises rejected with no .catch
  reportToSentry(event.reason);
  // event.preventDefault();  // optionally stop the default console error
});
```

- These are **last-resort logging hooks**, not the place to build UX.
- Use **Sentry / LogRocket** to capture errors with stack traces, user context, and source maps (build with source maps so minified traces are readable).

---

## B11. Retry with exponential backoff

Retry only when it is **safe and useful**: network errors/5xx on **idempotent** requests (GET, PUT, DELETE). **Never auto-retry POST** (could create duplicates) unless the server supports idempotency keys.

```js
export async function withRetry(fn, { retries = 3, baseDelay = 500 } = {}) {
  let attempt = 0;
  while (true) {
    try {
      return await fn();
    } catch (err) {
      const retryable = err.isNetworkError || err.status >= 500 || err.status === 429;
      if (!retryable || attempt >= retries) throw err;

      const delay = baseDelay * 2 ** attempt + Math.random() * 100;  // 500, 1000, 2000 (+ jitter)
      await new Promise((r) => setTimeout(r, delay));
      attempt++;
    }
  }
}

// usage
const posts = await withRetry(() => api.get('/posts'));
```

- **Exponential backoff** (`2 ** attempt`): wait longer after each failure so you don't hammer a struggling server.
- **Jitter** (random component): prevents thousands of clients retrying at the exact same moment (thundering herd).
- `retryable` check: don't retry 400/401/403/404; those won't fix themselves.

---

## B12. UX rules for error messages

1. **Be human**: "We couldn't save your changes. Check your connection and try again." not "ERR_NETWORK".
2. **Say what happened + what to do next.**
3. **Preserve user input** (never clear a form on error).
4. **Inline for fields, toast/banner for general errors, full-page for fatal.**
5. **Don't blame the user**; don't expose technical details or server messages for 5xx.
6. **Always give a way out**: retry button, link home, contact support.
7. Handle **empty state** separately from **error state** (no results ≠ failure).
8. Branch on **`code`**, never parse `message` text.

---

# PART C - EXPRESS ROUTER

## C1. What is a Router and why use it

An `express.Router()` is a **mini Express application**: an isolated object that can hold its own middleware and routes, and is then **mounted** on the main app under a path prefix.

**Without Router:** one giant `app.js` with hundreds of routes:
```js
app.get('/api/v1/users', ...);
app.post('/api/v1/users', ...);
app.get('/api/v1/users/:id', ...);
app.get('/api/v1/posts', ...);
// ...500 more lines
```

**With Router:** one file per resource, mounted by prefix:
```js
app.use('/api/v1/users', userRouter);
app.use('/api/v1/posts', postRouter);
```

**Benefits**
| Benefit | Explanation |
|---|---|
| **Modularity** | Each resource (users, posts, orders) has its own file |
| **Reusability** | Mount the same router at multiple paths, or reuse in another app |
| **Scoped middleware** | `router.use(protect)` only affects that router's routes |
| **Cleaner paths** | Router defines `/` and `/:id`; the prefix is added at mount time |
| **Team scalability** | Different devs own different routers; fewer merge conflicts |
| **Easy versioning** | Mount `v1Router` and `v2Router` side by side |

---

## C2. Creating a Router and its options

```js
const express = require('express');
const router = express.Router({
  caseSensitive: false,   // /Users and /users treated the same (default false)
  strict: false,          // /users and /users/ treated the same (default false)
  mergeParams: false,     // true → child router can access parent's :params (see C7)
});
```

| Option | Default | Meaning |
|---|---|---|
| `caseSensitive` | `false` | If true, `/Foo` ≠ `/foo` |
| `strict` | `false` | If true, `/foo` ≠ `/foo/` |
| `mergeParams` | `false` | Preserve `req.params` from the parent router. **Needed for nested routes.** |

A Router is itself **middleware**, which is why you can pass it to `app.use()`.

---

## C3. Every Router function explained

### `router.METHOD(path, ...handlers)` (get, post, put, patch, delete, head, options)
Defines a handler for **one HTTP method + path**. Can take several handlers (middleware chain).

```js
router.get('/', listPosts);                         // GET    /api/v1/posts
router.post('/', protect, validate(schema), createPost);   // POST   /api/v1/posts
router.get('/:id', getPost);                        // GET    /api/v1/posts/42
router.patch('/:id', protect, updatePost);          // PATCH  /api/v1/posts/42
router.delete('/:id', protect, deletePost);         // DELETE /api/v1/posts/42
```
- The path is **relative to the mount point**. Mounted at `/api/v1/posts`, `'/'` means `/api/v1/posts` and `'/:id'` means `/api/v1/posts/42`.
- `:id` is a **route parameter** → available in `req.params.id` (always a **string**).
- Handlers run left to right; each must call `next()` to continue.

> [!note] PUT vs PATCH
> `PUT` replaces the entire resource; `PATCH` partially updates it. Most modern APIs use `PATCH` for edits.

### `router.use([path], ...middleware)`
Applies middleware to **all methods**, matching by **path prefix**. Without a path it applies to every request entering the router.

```js
router.use(protect);                    // everything defined BELOW requires login
router.use('/admin', authorize('admin'));   // only paths starting with /admin
```
- **Order matters:** routes registered *above* `router.use(protect)` stay public.
- Can also mount **child routers**: `router.use('/:postId/comments', commentRouter);`

### `router.all(path, ...handlers)`
Matches **every HTTP method** for the exact path pattern. Useful for method-agnostic logic.
```js
router.all('/secret', (req, res, next) => { console.log('someone touched /secret'); next(); });
```

### `router.route(path)`
Creates a **single route object** for one path so you can chain several methods and avoid repeating the path. See [[#C5. router.route() chaining]].

### `router.param(name, callback)`
Runs a callback whenever a route containing `:name` matches. See [[#C6. router.param() (line by line)]].

### Express request properties relevant to routing

| Property | Value inside a router mounted at `/api/v1/posts` for `GET /api/v1/posts/42?x=1` |
|---|---|
| `req.params` | `{ id: '42' }` |
| `req.query` | `{ x: '1' }` |
| `req.baseUrl` | `/api/v1/posts` (the mount path) |
| `req.path` | `/42` (path relative to the router) |
| `req.originalUrl` | `/api/v1/posts/42?x=1` |

---

## C4. Controllers vs routes

**Rule:** routes define *"which URL → which function(s)"*; controllers hold *"what actually happens"*. Keeps files small and testable.

```js
// ❌ Logic inside the route file
router.get('/:id', async (req, res) => {
  const post = await Post.findById(req.params.id);
  // 40 lines of logic...
});

// ✅ Route file only wires things together
const c = require('../controllers/post.controller');
router.get('/:id', c.getPost);
```

```
routes/          → URL map + middleware chain
controllers/     → request/response handling (HTTP layer)
services/        → business logic (optional, in bigger apps)
models/          → database schema
```

---

## C5. router.route() chaining

```js
// routes/post.routes.js
const express = require('express');
const { protect, authorize } = require('../middleware/auth');
const validate = require('../middleware/validate');
const { createPostSchema, updatePostSchema } = require('../validators/post.validator');
const c = require('../controllers/post.controller');

const router = express.Router();

router
  .route('/')
  .get(c.getPosts)
  .post(protect, validate(createPostSchema), c.createPost);

router
  .route('/:id')
  .get(c.getPost)
  .patch(protect, validate(updatePostSchema), c.updatePost)
  .delete(protect, authorize('admin'), c.deletePost);

module.exports = router;
```

**Why it's useful**
- The path (`'/:id'`) is written **once** → fewer typos, easier refactoring.
- Reads like a table: one block per URL listing all supported methods.
- Inside each method call, handlers are a **middleware chain**: `protect` → `validate` → controller.

**Mounting in `app.js`**
```js
app.use('/api/v1/posts', require('./routes/post.routes'));
```

---

## C6. router.param() (line by line)

`router.param` is middleware that fires **when a route parameter appears**, so you can load/validate the resource **once**, instead of repeating it in every handler.

```js
const mongoose = require('mongoose');
const Post = require('../models/Post');
const AppError = require('../utils/AppError');

router.param('id', async (req, res, next, id) => {
  try {
    // (1) Validate format first → avoids a CastError from Mongoose
    if (!mongoose.isValidObjectId(id)) {
      return next(new AppError(`Invalid post id: ${id}`, 400, { code: 'INVALID_ID' }));
    }

    // (2) Load the document
    const post = await Post.findById(id);
    if (!post) return next(new AppError('Post not found', 404, { code: 'POST_NOT_FOUND' }));

    // (3) Attach for later handlers
    req.post = post;
    next();
  } catch (err) {
    next(err);          // forward DB errors
  }
});

router.get('/:id', (req, res) => res.json({ status: 'success', data: { post: req.post } }));
router.patch('/:id', protect, ownerOnly, updatePost);   // all can use req.post
```

**Callback signature:** `(req, res, next, value)`: the **4th argument is the actual param value** (`id`), the same as `req.params.id`.

**Rules and gotchas**
- Runs **before** any handler of routes that contain `:id` **on this router**.
- Runs **only once per request cycle** even if multiple routes match the same param.
- **Local to the router** where it's defined: it is *not* triggered by params defined in other (child/parent) routers.
- Express 4 doesn't catch async rejections here, so we used try/catch (Express 5 forwards them).
- Don't over-use it for heavy logic; it hides control flow. Many teams prefer explicit middleware like `loadPost` per route.

---

## C7. Nested routers and mergeParams

Goal: `/api/v1/posts/:postId/comments` (comments belong to a post).

```js
// routes/comment.routes.js
const router = require('express').Router({ mergeParams: true });   // ⭐ crucial

router
  .route('/')
  .get(async (req, res) => {
    const comments = await Comment.find({ post: req.params.postId });  // postId from PARENT route
    res.json({ status: 'success', data: { comments } });
  })
  .post(protect, async (req, res) => {
    const comment = await Comment.create({
      text: req.body.text,
      post: req.params.postId,
      author: req.user.id,
    });
    res.status(201).json({ status: 'success', data: { comment } });
  });

module.exports = router;
```

```js
// routes/post.routes.js
const commentRouter = require('./comment.routes');
router.use('/:postId/comments', commentRouter);     // nested mount
```

**Why `mergeParams: true`?**
By default a child router gets **only its own** params. `:postId` is declared in the *parent's* `use()` path, so without `mergeParams`, `req.params.postId` would be `undefined` inside `commentRouter`. Setting the option merges the parent's params into the child's `req.params`.

**Resulting URLs**
```
GET  /api/v1/posts/42/comments
POST /api/v1/posts/42/comments
```

> [!tip] Design advice
> Don't nest more than ~2 levels (`/users/:id/posts/:postId/comments/:commentId` gets ugly). Prefer `/comments/:id` for direct access and use nesting only for **listing/creating within a parent**.

---

## C8. Route ordering pitfalls

Express matches routes **top to bottom** and the **first match wins**.

```js
// ❌ BUG: "/me" is captured by "/:id" (id = "me") → CastError
router.get('/:id', getUser);
router.get('/me', getMe);

// ✅ Specific routes BEFORE dynamic ones
router.get('/me', getMe);
router.get('/:id', getUser);
```

Other pitfalls:
- `router.use(protect)` placed **after** the routes it should guard → no effect on them.
- Two routers mounted on overlapping prefixes (`/api` and `/api/users`) → the first can swallow requests.
- Forgetting that the Router's `'/'` is the **mount path itself**.
- Trailing slashes: `/posts` vs `/posts/` are the same by default (`strict: false`).

---

## C9. API versioning with an index router

```js
// routes/index.js (aggregates all v1 routers)
const express = require('express');
const router = express.Router();

router.use('/auth', require('./auth.routes'));
router.use('/users', require('./user.routes'));
router.use('/posts', require('./post.routes'));

module.exports = router;

// app.js
app.use('/api/v1', require('./routes'));
// later: app.use('/api/v2', require('./routes/v2'));
```

**Why version?** You can ship breaking changes in `/v2` while old mobile apps keep using `/v1`.

**Folder layout**
```
src/
├── app.js
├── routes/
│   ├── index.js          # mounts everything under /api/v1
│   ├── auth.routes.js
│   ├── user.routes.js
│   ├── post.routes.js
│   └── comment.routes.js
├── controllers/
├── middleware/
├── models/
└── utils/
```

---

## C10. Router-scoped error handlers

An error-handling middleware can be added **inside** a router to handle errors specific to it before the global handler:

```js
// routes/upload.routes.js
const multer = require('multer');
const router = require('express').Router();

router.post('/avatar', upload.single('avatar'), (req, res) => res.json({ ok: true }));

// handles ONLY errors thrown within this router
router.use((err, req, res, next) => {
  if (err instanceof multer.MulterError) {
    return next(new AppError(`Upload error: ${err.message}`, 400, { code: err.code }));  // translate
  }
  next(err);              // not ours → pass along to the global handler
});
```
Pattern: **translate library-specific errors close to the source**, then pass a clean `AppError` to the global handler.

---

## C11. Express 5 path syntax changes

Express 5 uses a newer `path-to-regexp`, so some old patterns break:

| Express 4 | Express 5 |
|---|---|
| `app.get('/*', ...)` | `app.get('/*splat', ...)` (wildcards must be **named**) |
| `'/user/:id?'` (optional param) | `'/user{/:id}'` (braces mark optional segments) |
| Regex characters in strings (`'/ab?cd'`) | Not supported in string paths |
| `req.query` writable | `req.query` is a **getter** (read-only) |

If something from an older tutorial throws `Missing parameter name` or similar at startup, it's probably this.

---

# PART D - END-TO-END TRACE

**Scenario:** a logged-in user opens a post with an invalid id (`/posts/abc`).

```mermaid
sequenceDiagram
    participant UI as React Component
    participant AX as axios interceptor
    participant RT as Express Router
    participant PR as router.param id
    participant EH as Global errorHandler
    UI->>AX: api.get /posts/abc
    AX->>RT: GET /api/v1/posts/abc
    RT->>PR: param id is abc
    PR-->>EH: next with AppError 400 INVALID_ID
    EH-->>AX: 400 JSON with status fail and code INVALID_ID
    AX->>AX: normalizeError creates ApiError
    AX-->>UI: Promise rejects with ApiError
    UI->>UI: show Post not found page or toast
```

**Step by step**
1. React calls `api.get('/posts/abc')` (`useFetch`).
2. The request interceptor adds headers; request goes to `/api/v1/posts/abc`.
3. `app.use('/api/v1', router)` → index router → `postRouter`.
4. `router.param('id')` fires; `isValidObjectId('abc')` is false → `next(new AppError(..., 400))`.
5. Express skips all normal middleware and jumps to `errorHandler`.
6. `errorHandler` is already given an operational `AppError`, so it responds `400` + JSON body.
7. axios receives a 400 → rejects → response interceptor → `normalizeError` → `ApiError { status: 400, code: 'INVALID_ID' }`.
8. `useFetch` catches it → sets `error` state → component renders an error UI. No crash, no white screen, no leaked internals.

---

# PART E - INTERVIEW Q&A

### Server-side error handling

**Q1. How do you handle errors globally in Express?**
Create custom `AppError` for operational errors, wrap async handlers (or rely on Express 5), register a `notFound` middleware after routes, and a final 4-argument error middleware that normalizes known errors (Mongoose, JWT, JSON parse), logs 5xx, and returns a consistent JSON shape, hiding internals in production.

**Q2. Operational vs programmer errors?**
Operational = expected runtime problems (invalid input, DB down, not found) → handle and respond. Programmer errors = bugs (TypeError, wrong usage) → fix code; respond with generic 500; log; often restart the process.

**Q3. Why must the error handler have 4 parameters and be last?**
Express checks `fn.length === 4` to classify it as an error handler. Errors only propagate *forward* in the stack, so handlers registered earlier than the failing middleware never see the error.

**Q4. What happens with a rejected promise in an Express 4 async route?**
Nothing catches it: the request hangs and Node emits `unhandledRejection`. Fix with try/catch + `next(err)`, a wrapper like `asyncHandler`, or upgrade to Express 5, which forwards rejections automatically.

**Q5. How do you deal with errors that happen outside request handling?**
`process.on('unhandledRejection')` and `uncaughtException`: log, gracefully close the server, exit, and let a process manager restart. Never continue running in an unknown state.

**Q6. 401 vs 403? 400 vs 422? 404 vs 410?**
401 = not authenticated; 403 = authenticated but forbidden. 400 = malformed request; 422 = well-formed but semantically invalid (teams differ, be consistent). 404 = not found; 410 = was here, intentionally gone.

**Q7. Why include an error `code` besides `message`?**
Messages are for humans, may change or be localized. Codes are a stable contract the client can branch on (`TOKEN_EXPIRED` → refresh; `EMAIL_TAKEN` → show field error).

### Client-side error handling

**Q8. Does `fetch` reject on a 404/500?**
No; it only rejects on network failure. You must check `response.ok` yourself. Axios rejects for non-2xx by default.

**Q9. What are the three error cases in axios?**
`error.response` (server replied with an error status), `error.request` without response (network/timeout/CORS), and setup errors (`error.message`).

**Q10. What are Error Boundaries? What don't they catch?**
Class components with `getDerivedStateFromError`/`componentDidCatch` that catch errors in descendants' **render, lifecycle, and constructors** and show fallback UI. They don't catch event handler errors, async code, SSR errors, or errors in the boundary itself.

**Q11. How would you implement automatic token refresh?**
Axios response interceptor: on 401 (not from auth routes, not already retried) call `/auth/refresh` **once** (flag + queue so parallel 401s wait), then replay the queued requests; if refresh fails → clear auth state and redirect to login. Mark retried requests with `_retry` to avoid infinite loops.

**Q12. How do you avoid race conditions in data fetching?**
Cancel stale requests with `AbortController` in the effect cleanup (or use React Query), and ignore results of cancelled calls.

**Q13. When is it safe to retry a request?**
Network errors, 5xx, 429 on **idempotent** operations (GET/PUT/DELETE), with exponential backoff + jitter and a max count. Not for 4xx, and not for POST unless idempotency keys exist.

**Q14. Where would you log client errors?**
Error Boundary `componentDidCatch`, `window.onerror`, `unhandledrejection`, and API error interceptor → Sentry with release version, user id, breadcrumbs, source maps.

### Express Router

**Q15. What is `express.Router()` and why use it?**
A mini-app for grouping routes + middleware, mounted via `app.use(prefix, router)`. Gives modularity, scoped middleware, reuse, cleaner paths, versioning.

**Q16. Difference between `app.use(router)` and `app.get`?**
`app.use` mounts middleware/routers on a path **prefix** for all methods; `app.get` defines a single GET route.

**Q17. What does `mergeParams` do?**
Makes a child router see the parent route's params (e.g. `:postId`). Without it they are `undefined`.

**Q18. What is `router.route()`?**
Creates a chainable route for a path so you define multiple HTTP methods on it without repeating the path.

**Q19. What does `router.param` do and what are its limits?**
Pre-processing callback for a named parameter, run before route handlers, once per request cycle, local to that router. Good for loading/validating resources; avoid hiding too much logic.

**Q20. Why does `/users/me` sometimes hit `/:id`?**
Routes match in registration order; define static routes before dynamic ones.

**Q21. Difference between `req.baseUrl`, `req.path`, `req.originalUrl`?**
`baseUrl` = router mount path; `path` = path relative to the router; `originalUrl` = full original URL incl. query.

---

# PART F - PRACTICE TASKS

1. **Server:** Build `AppError`, `asyncHandler`, `notFound`, `errorHandler` from memory. Trigger: invalid ObjectId, duplicate email, bad JSON, expired JWT, unknown route, and a deliberate `TypeError`. Verify each response shape in dev and production mode.
2. **Server:** Create `users` and `posts` routers with `router.route()`, `router.param('id')`, and a nested `comments` router with `mergeParams`.
3. **Client:** Create the axios instance with `normalizeError`; write a `useFetch` hook with `AbortController` and retry.
4. **Client:** Build a registration form that shows server field errors inline and general errors in a banner.
5. **Client:** Implement the refresh-token interceptor with a request queue. Test by making 5 parallel calls with an expired token and confirm `/refresh` is called **once**.
6. **Client:** Add Error Boundaries at app, route, and widget levels; deliberately throw in a child to test each fallback.
7. **Integration:** Write Supertest tests asserting the exact JSON/status for each error scenario in task 1.
8. **Stretch:** Add `requestId` middleware, log it on the server, return it in error JSON, and show "Reference: `abc123`" in the client fallback UI so support can trace issues.

---

# Cheat Sheet

```text
SERVER
  throw new AppError(msg, status, {code, errors})   → operational error
  asyncHandler(fn)                                  → forwards rejections to next(err)
  ...routes → notFound → errorHandler(err,req,res,next)   (4 args, LAST)
  Convert: CastError→400, 11000→409, ValidationError→400, JWT→401
  Prod: hide non-operational messages · Dev: include stack
  process: unhandledRejection / uncaughtException → log, close, exit

CLIENT
  fetch → check res.ok · axios → error.response / error.request / else
  normalizeError → one ApiError {status, code, message, errors, isNetworkError}
  interceptors: request (headers), response (normalize, refresh on 401 once)
  Error Boundary → render errors only; try/catch for handlers & async
  AbortController for cleanup · backoff+jitter for retries (idempotent only)

ROUTER
  const r = express.Router({ mergeParams })
  r.use(mw) · r.get/post/patch/delete(path, ...handlers) · r.route(path).get().post()
  r.param('id', (req,res,next,id)=>{}) · app.use('/prefix', r)
  Static routes BEFORE dynamic (/me before /:id)
  Child router needs mergeParams:true to read parent params
```

> [!quote] Mentor's note
> Strong candidates don't just show a try/catch; they explain the **error contract** between server and client (status + code + message + field errors), the **distinction between operational and programmer errors**, and the **edge cases** (token refresh races, retries and idempotency, boundaries not catching async errors). If you can narrate the end-to-end trace in Part D without looking, you're interview-ready for this topic.

*Next suggested topics: [[JWT Authentication]] (access/refresh tokens, cookies vs headers, CSRF/XSS) → [[Node Event Loop]] → MongoDB indexing and aggregation.*

#mern #express #error-handling #react #interview
