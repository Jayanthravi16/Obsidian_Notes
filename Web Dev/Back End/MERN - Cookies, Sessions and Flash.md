---
title: Cookies, Sessions, connect-flash and res.locals
aliases: [Cookies Notes, Express Session Notes, Flash Messages]
tags: [mern, express, cookies, sessions, flash, auth, security, interview, faang]
created: 2026-10-21
status: learning
prev: "[[MERN - Error Handling and Express Router]]"
---

# 🍪 Cookies → 🗂️ Sessions → 💬 Flash Messages

> [!abstract] What you will master
> 1. **State**: why HTTP forgets everything, and the ways we make it remember.
> 2. **Cookies**: anatomy, attributes, `cookie-parser`, **signed cookies** (and what signing does *not* do).
> 3. **Sessions** with `express-session`: every option, stores, lifecycle, security.
> 4. **`res.locals`**: passing data to views.
> 5. **`connect-flash`**: one-time messages, success/failure partials (`includes`).
> 6. A **complete project** with login, logout, protected routes and flash messages, walked through file by file.
> 7. How this maps to a **React (MERN) SPA**, and the **FAANG-style interview** questions around it.

**Previous notes:** [[MERN - Middlewares Masterclass]] · [[MERN - Error Handling and Express Router]]

> [!important] Honest scope note
> Flash messages and `res.locals` are **server-rendered-app** concepts (EJS/Pug/Handlebars). In a pure React SPA you'd return JSON and show a **toast** instead. Interviewers still ask about them (they test whether you understand sessions + redirects), and sessions/cookies are **fully relevant** to MERN auth. Section 12 shows the SPA version.

---

## 📑 Table of Contents
1. [[#1. What is State? (Why HTTP forgets)]]
2. [[#2. Cookies - Fundamentals]]
3. [[#3. Working with Cookies in Express (without any library)]]
4. [[#4. cookie-parser and Signed Cookies]]
5. [[#5. Sessions - Concept]]
6. [[#6. express-session - Setup and ALL Options]]
7. [[#7. Storing and Using Session Info]]
8. [[#8. res.locals (and app.locals)]]
9. [[#9. connect-flash]]
10. [[#10. PROJECT - Implement Sessions + Flash]]
11. [[#11. Flash Success and Failure Includes - Patterns]]
12. [[#12. Sessions in a MERN SPA (React + Express API)]]
13. [[#13. Security Checklist]]
14. [[#14. Debugging Table]]
15. [[#15. Testing Sessions with Supertest]]
16. [[#16. Build Your Own Mini Session Middleware (interview gold)]]
17. [[#17. Interview Q&A]]
18. [[#18. Practice Tasks]]
19. [[#Cheat Sheet]]

---

## 1. What is State? (Why HTTP forgets)

**HTTP is stateless.** Every request is independent; the server doesn't remember that the request from 10 seconds ago came from the same person.

```
Request 1:  POST /login   {email, password}   → 200 OK  ("you're logged in")
Request 2:  GET  /dashboard                    → ??? Server: "Who are you?"
```

**State** = data that must be *remembered across requests*: who is logged in, what's in the cart, the user's theme, a "Profile updated!" notice.

Since HTTP won't remember, **we must store state somewhere and re-attach it to each request**.

| Where state lives | Mechanisms | Sent automatically? | Size | Trust level |
|---|---|---|---|---|
| **Client** | Cookies | ✅ Yes (every matching request) | ~4 KB each | ❌ Users can edit → untrusted |
| **Client** | `localStorage` / `sessionStorage` | ❌ No (you add it manually) | ~5-10 MB | ❌ Untrusted, readable by JS (XSS risk) |
| **Client** | JWT (stored in cookie/storage) | Depends on where stored | small | Tamper-proof (signed) but readable |
| **Server** | **Sessions** (data on server, only an **ID** on client) | ID via cookie ✅ | large | ✅ Trusted: user can't edit it |
| **Server** | Database | n/a | huge | ✅ |

> [!tip] The key idea of this whole note
> **A session = state kept on the server, linked to a browser by a small random ID stored in a cookie.**
> The cookie is the *carrier*; the session is the *data*.

---

## 2. Cookies - Fundamentals

A **cookie** is a small piece of text the **server asks the browser to store**, and the browser then **sends back automatically** with later requests to that site.

### 2.1 The two headers that make it work

```http
# Server → Browser (in a response)
HTTP/1.1 200 OK
Set-Cookie: theme=dark; Max-Age=2592000; Path=/; HttpOnly; Secure; SameSite=Lax

# Browser → Server (in every later matching request)
GET /dashboard HTTP/1.1
Cookie: theme=dark; sid=s%3Aabc123.xyz
```

- `Set-Cookie`: one header **per cookie** in the response.
- `Cookie`: a **single** header with all matching cookies joined by `; `. Note it contains **only names and values**, never the attributes (browser keeps those private).

### 2.2 Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Express Server
    B->>S: GET /set-theme/dark
    S-->>B: 302 redirect with a Set-Cookie header for theme dark
    Note over B: Browser stores the cookie for this domain and path
    B->>S: GET /dashboard with Cookie header theme=dark
    S-->>B: 200 page rendered in dark theme
    B->>S: GET /anything with Cookie header theme=dark
    Note over B,S: Sent automatically on every matching request
```

### 2.3 Cookie attributes (memorize this table)

| Attribute | What it does | Why you care |
|---|---|---|
| **`Name=Value`** | The data | Keep tiny. Never store secrets/PII in plain cookies |
| **`Max-Age`** (seconds) / **`Expires`** (date) | Lifetime. **Omitted → *session cookie*** (deleted when browser closes, in most browsers) | Persistent vs temporary |
| **`Path`** | Cookie sent only for URLs under this path (default: current path directory) | Use `/` for app-wide |
| **`Domain`** | Which host(s) get the cookie. Not set → **only the exact host**. Set to `example.com` → also subdomains | Cross-subdomain auth (`app.example.com` + `api.example.com`) |
| **`HttpOnly`** | JavaScript (`document.cookie`) **cannot read it** | Blocks cookie theft via **XSS** ⭐ |
| **`Secure`** | Sent **only over HTTPS** | Blocks sniffing on plain HTTP ⭐ |
| **`SameSite`** | Controls if the cookie is sent on **cross-site** requests | Main **CSRF** defence ⭐ |
| **`Partitioned`** (CHIPS) | Third-party cookie isolated per top-level site | Embedded widgets; niche |

### 2.4 SameSite explained

| Value | Behavior | Use when |
|---|---|---|
| `Strict` | Cookie **never** sent on cross-site requests (even clicking a link to your site from elsewhere → arrives logged-out on the first load) | Banking-level sensitivity |
| `Lax` (default in modern browsers when unspecified) | Sent on **top-level navigations with safe methods** (clicking a link → GET), **not** on cross-site POSTs/iframes/fetch | **Best default for session cookies** |
| `None` (requires `Secure`) | Sent on all cross-site requests | Frontend and API on *different sites*, embedded third-party content |

> [!note] "Site" ≠ "Origin"
> **Origin** = scheme + host + port (`http://localhost:5173` vs `http://localhost:5000` are different origins). **Site** = scheme + registrable domain (eTLD+1). `localhost:5173` and `localhost:5000` are **same-site** but **cross-origin**, which is why CORS is needed, while SameSite doesn't block them.

### 2.5 Cookie prefixes (hardening)
- `__Secure-name`: browser only accepts it if set with `Secure` from HTTPS.
- `__Host-name`: must be `Secure`, `Path=/`, and **no `Domain`** → locked to the exact host. Strongest for session cookies.

### 2.6 Limits and facts
- ~**4 KB per cookie**, roughly 50-180 cookies per domain (browser dependent).
- Sent on **every** request (images, CSS, API calls) → big cookies = wasted bandwidth. Another reason to put only an **ID** in the cookie.
- Cookies are **per browser profile and per domain**. Not shared between Chrome and Firefox.
- The user can read/edit/delete any cookie via DevTools → **never trust an unsigned cookie**.

### 2.7 First-party vs third-party
- **First-party:** set by the site you're visiting (your login cookie).
- **Third-party:** set by another domain embedded in the page (ad trackers). Browsers increasingly restrict these, so **don't design your own auth around third-party cookies**. Keep frontend and API on the same site when possible.

---

## 3. Working with Cookies in Express (without any library)

Express can **set** cookies out of the box (`res.cookie`), but **reading** them from `req` needs a parser (Express doesn't parse the `Cookie` header by default). First, setting:

### 3.1 `res.cookie(name, value, [options])`

```js
const express = require('express');
const app = express();
const isProd = process.env.NODE_ENV === 'production';

app.get('/set-theme/:theme', (req, res) => {
  const { theme } = req.params;

  // (1) Validate input: never put unchecked user input into cookies
  if (!['light', 'dark'].includes(theme)) {
    return res.status(400).send('Invalid theme');
  }

  // (2) Set the cookie
  res.cookie('theme', theme, {
    maxAge: 30 * 24 * 60 * 60 * 1000,   // 30 days IN MILLISECONDS
    httpOnly: false,                    // frontend JS may need to read the theme
    secure: isProd,                     // HTTPS only in production
    sameSite: 'lax',
    path: '/',
  });

  // (3) Go back where the user came from
  res.redirect(req.get('Referrer') || '/');
});

app.listen(3000);
```

**Walkthrough**
1. **Validation:** cookie values are attacker-controlled input if you build them from `req.params`/`req.body`. Whitelisting (`includes`) prevents junk or header-injection style abuse.
2. **`res.cookie` options:**
   - `maxAge` is in **milliseconds** (Express converts to `Max-Age` seconds + `Expires`). Common bug: passing seconds.
   - `httpOnly: false` is deliberate here (a theme isn't secret). For **auth/session cookies it must be `true`**.
   - `secure: isProd` because during local development you're on `http://localhost` and a `Secure` cookie would be dropped. (Browsers treat `localhost` specially in some cases, but don't rely on it.)
   - `path: '/'` makes it available app-wide.
3. **`res.redirect(req.get('Referrer') || '/')`:** go back to the previous page. (`res.redirect('back')` was removed in Express 5, so use the `Referrer` header with a fallback.) Note: redirecting to a header value can be an open-redirect risk in sensitive flows, so validate it there.

### 3.2 Clearing a cookie

```js
app.get('/clear-theme', (req, res) => {
  res.clearCookie('theme', { path: '/' });   // options must match how it was set
  res.send('Theme cookie removed');
});
```
`clearCookie` sends a `Set-Cookie` with an **expired date**. The browser only deletes a cookie if **name + path + domain match** the original. If you set it with `path: '/api'`, you must clear with `path: '/api'`.

### 3.3 Reading cookies *without* cookie-parser (to understand what the library does)

```js
app.get('/raw', (req, res) => {
  const header = req.headers.cookie || '';           // "theme=dark; lang=en"
  const cookies = Object.fromEntries(
    header.split(';').map((pair) => {
      const [k, ...v] = pair.trim().split('=');       // split only on first "="
      return [k, decodeURIComponent(v.join('='))];    // values are URL-encoded
    })
  );
  res.json(cookies);                                  // { theme: 'dark', lang: 'en' }
});
```
This is basically what `cookie-parser` does (plus signed-cookie support and JSON-cookie support). Write it once to demystify it, then use the library.

---

## 4. cookie-parser and Signed Cookies

### 4.1 Install and basic use

```bash
npm i cookie-parser
```

```js
const cookieParser = require('cookie-parser');

app.use(cookieParser(process.env.COOKIE_SECRET));   // secret is optional, needed for SIGNED cookies

app.get('/read', (req, res) => {
  console.log(req.cookies);         // plain cookies         → { theme: 'dark' }
  console.log(req.signedCookies);   // verified signed ones  → { plan: 'pro' }
  res.json({ cookies: req.cookies, signed: req.signedCookies });
});
```

**What `cookieParser(secret)` does on each request**
1. Reads the `Cookie` header and splits it into name/value pairs.
2. URL-decodes the values.
3. If a value starts with `s:` → it's a **signed cookie**: verify the signature using `secret`.
   - ✅ valid → put the *original* value in **`req.signedCookies[name]`**
   - ❌ invalid/tampered → `req.signedCookies[name] = false`
4. If a value starts with `j:` → JSON cookie: parse it into an object (when you passed an object to `res.cookie`).
5. Everything else goes to **`req.cookies`**.

> [!note] Do I need cookie-parser for `express-session`?
> **No.** `express-session` parses its own cookie. Use `cookie-parser` only when you *yourself* need to read/write other cookies. If you use both, give them the **same secret** (or just don't pass one to `cookie-parser`).

### 4.2 Signed cookies

```js
app.get('/plan/pro', (req, res) => {
  res.cookie('plan', 'pro', {
    signed: true,            // ← sign it using the secret given to cookieParser
    httpOnly: true,
    maxAge: 24 * 60 * 60 * 1000,
  });
  res.send('Signed cookie set');
});

app.get('/plan', (req, res) => {
  const plan = req.signedCookies.plan;           // 'pro' | false | undefined
  if (plan === false) return res.status(400).send('Cookie was TAMPERED with!');
  if (!plan) return res.send('No plan cookie');
  res.send(`Your plan: ${plan}`);
});
```

**Walkthrough**
- `signed: true` → Express writes the cookie as `plan=s:pro.<signature>` (URL-encoded as `s%3Apro.<signature>`).
- `<signature>` is an **HMAC-SHA256** of the value computed with your secret, base64-encoded.
- On reading, the parser recomputes the HMAC. If the user edited the value (`pro` → `admin`), the signature no longer matches → `false`.
- **Three possible values** to handle: the real value, `false` (tampered), `undefined` (missing).

### 4.3 What signing does (and does NOT do)

| | Signed cookie |
|---|---|
| Can the user **read** the value? | ✅ **Yes**, it's plain text (`pro` is visible). **Signing ≠ encryption.** |
| Can the user **modify** it without detection? | ❌ No (HMAC verification fails) |
| Can the user **replay** an old valid cookie? | ✅ Yes (it's still validly signed) |
| Safe for secrets (passwords, SSN)? | ❌ **Never** |

> [!question] Interview trap
> *"Is a signed cookie secure to store the user's role?"* → It's **tamper-proof, not secret and not revocable**. If the role changes server-side, the old signed cookie still says the old role until expiry. For authorization data prefer **server-side sessions**.

### 4.4 Tamper demo (do this yourself!)

```bash
# 1. Get a signed cookie
curl -i http://localhost:3000/plan/pro
# Set-Cookie: plan=s%3Apro.Z3k...sig; Max-Age=86400; Path=/; Expires=...; HttpOnly

# 2. Send it back unmodified → works
curl --cookie "plan=s%3Apro.Z3k...sig" http://localhost:3000/plan      # Your plan: pro

# 3. Change "pro" → "admin" but keep the old signature → rejected
curl --cookie "plan=s%3Aadmin.Z3k...sig" http://localhost:3000/plan    # Cookie was TAMPERED with!
```

### 4.5 Secret management and rotation

```js
// cookie-parser accepts an ARRAY of secrets
app.use(cookieParser([process.env.COOKIE_SECRET_NEW, process.env.COOKIE_SECRET_OLD]));
```
- The **first** secret signs new cookies.
- **All** secrets are tried when verifying. This enables **zero-downtime rotation**: add a new secret in front; after old cookies expire, remove the old one.
- Secrets must be long and random (≥ 32 bytes), kept in env vars, never committed:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

### 4.6 Plain vs signed cookie - when to use what

| Use | Type |
|---|---|
| Theme, language, "dismissed banner" | Plain cookie |
| Value you read back and must not be forged (A/B bucket, non-sensitive flags) | Signed cookie |
| Session ID | Signed (express-session does this automatically) |
| Sensitive state (user id, role, cart with prices) | **Server session**, not a cookie |
| Need secrecy | Encrypt (e.g. `iron-session` / `cookie-session` with encryption) or keep server-side |

### 4.7 Sign/unsign from scratch (to see how little magic there is)

```js
const crypto = require('crypto');

function sign(value, secret) {
  const sig = crypto.createHmac('sha256', secret).update(value).digest('base64url');
  return `${value}.${sig}`;
}

function unsign(signed, secret) {
  const i = signed.lastIndexOf('.');
  if (i === -1) return false;
  const value = signed.slice(0, i);
  const expected = Buffer.from(sign(value, secret));
  const actual = Buffer.from(signed);
  // timingSafeEqual needs equal lengths and prevents timing attacks
  return expected.length === actual.length && crypto.timingSafeEqual(expected, actual)
    ? value
    : false;
}
```
- `createHmac('sha256', secret).update(value).digest(...)` → keyed hash; only someone with the secret can produce a matching signature.
- `timingSafeEqual` → compares in constant time. A normal `===` returns faster on early mismatch, which can leak info about the signature byte by byte.

---

## 5. Sessions - Concept

### 5.1 The idea

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Express with express-session
    participant DB as Session Store
    B->>S: POST /login with email and password
    S->>S: verify credentials
    S->>DB: save session Ab12 holding user id 7
    S-->>B: Set-Cookie sid with signed Ab12 and HttpOnly flag
    B->>S: GET /dashboard with Cookie sid
    S->>S: verify signature and extract id Ab12
    S->>DB: load session Ab12
    DB-->>S: user id 7
    S->>S: req.session.user is now available
    S-->>B: 200 dashboard for user 7
```

### 5.2 Cookie vs Session

|                           | Cookie              | Session                                    |
| ------------------------- | ------------------- | ------------------------------------------ |
| Data stored               | In the **browser**  | On the **server** (store)                  |
| What the browser holds    | The data itself     | Only a random **session ID**               |
| Size limit                | ~4 KB               | Practically unlimited                      |
| Can the user tamper?      | Yes (unless signed) | No, since the user only has an opaque ID   |
| Can the server revoke it? | No (until expiry)   | **Yes**, delete the session from the store |
| Server cost               | None                | Storage + a lookup per request             |
| Scales horizontally?      | Trivially           | Needs a **shared store** (Redis/Mongo)     |

### 5.3 Session vs JWT (a favorite interview comparison)

|                                | Server session                                 | JWT (stateless)                              |
| ------------------------------ | ---------------------------------------------- | -------------------------------------------- |
| State                          | Server keeps it                                | Token carries it                             |
| Revocation / logout-everywhere | ✅ Easy (delete session)                        | ❌ Hard (needs blacklist or short expiry)     |
| Per-request cost               | Store lookup                                   | Signature verification only                  |
| Horizontal scaling             | Shared store required                          | Trivial                                      |
| Payload visibility             | Hidden on server                               | Readable by the client (base64)              |
| Best for                       | Web apps with a single backend, strong control | Distributed APIs, mobile, service-to-service |

> [!tip] A good interview answer
> "It's a trade-off: sessions give **control** (instant revocation, server-held data), JWTs give **statelessness**. For a classic web app I default to sessions with an HttpOnly cookie. For microservices/mobile I'd use short-lived JWT access tokens plus refresh tokens."

---

## 6. express-session - Setup and ALL Options

### 6.1 Install and minimal example

```bash
npm i express-session
```

```js
const session = require('express-session');

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
}));

app.get('/count', (req, res) => {
  req.session.views = (req.session.views || 0) + 1;
  res.send(`You visited ${req.session.views} times`);
});
```

**What happens, step by step**
1. A request arrives with **no cookie** → middleware creates a new **empty session** with a fresh random ID in memory (`req.session` exists, `req.sessionID` is set).
2. Your handler modifies `req.session.views`.
3. Before the response is sent, express-session notices the session was **modified** → saves it to the store and adds `Set-Cookie: connect.sid=s:<id>.<signature>`.
4. The next request carries that cookie → the middleware verifies the signature, loads the session by ID, and sets `req.session` to the stored data (your `views` counter is back).

### 6.2 All important options

```js
app.use(session({
  name: 'sid',                      // cookie name
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  rolling: true,
  proxy: undefined,
  unset: 'destroy',
  genid: () => crypto.randomUUID(),
  store: sessionStore,
  cookie: {
    httpOnly: true,
    secure: isProd,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 24 * 7,
    domain: undefined,
    path: '/',
  },
}));
```

| Option | Default | What it does | Recommended |
|---|---|---|---|
| **`secret`** (required) | none | Signs the session-ID cookie (HMAC). Can be a **string or array** (array = rotation; first signs, all verify) | Long random string from env |
| **`name`** | `'connect.sid'` | Name of the session cookie | Rename (`sid`): hides the tech stack a bit and avoids clashes between apps on `localhost` |
| **`resave`** | `true` (deprecated default) | Force-save the session to the store **even if it wasn't modified** during the request | **`false`**. `true` causes needless writes and **race conditions** when two parallel requests overwrite each other |
| **`saveUninitialized`** | `true` (deprecated default) | Save a **new but unmodified** session to the store and send its cookie | **`false`**. Avoids a store entry + cookie for every anonymous visitor / bot; saves memory; better for cookie-consent laws; but *the session cookie won't exist until you put something in `req.session`* |
| **`store`** | `MemoryStore` | Where session data lives | **Never MemoryStore in production** (see 6.3) |
| **`rolling`** | `false` | Re-send the cookie with a **fresh expiry on every response** | `true` for **idle timeout** ("log out after 30 min of inactivity") |
| **`cookie.maxAge`** | `null` (browser session cookie) | Lifetime in **ms**. Also determines how long the store keeps the session | Choose per product (e.g. 7 days) |
| **`cookie.httpOnly`** | `true` | JS can't read it | **Always `true`** |
| **`cookie.secure`** | `false` | Only send over HTTPS | **`true` in production** (needs HTTPS + `trust proxy` behind a proxy) |
| **`cookie.sameSite`** | not set | CSRF protection | `'lax'` (or `'none'` + `secure` for cross-site SPA) |
| **`cookie.domain` / `path`** | host-only / `/` | Scope | Set `domain` only if sharing across subdomains |
| **`proxy`** | uses `trust proxy` setting | Whether to trust `X-Forwarded-Proto` for `secure` cookies | Use `app.set('trust proxy', 1)` instead |
| **`unset`** | `'keep'` | What to do when you do `delete req.session` / set it to `null`: keep the store entry or destroy it | `'destroy'` if you use that pattern |
| **`genid`** | uses `uid-safe` | Custom session-ID generator | Default is fine (cryptographically strong) |

### 6.3 Stores - why MemoryStore is dev-only

The default store keeps sessions in the Node process's RAM. Problems:
- ❌ **Memory leak** (expired sessions aren't cleaned efficiently; express-session itself warns about this in production).
- ❌ **Lost on restart/deploy/crash.** Everyone is logged out.
- ❌ **Doesn't scale**: with 2+ server instances each has its own memory, so a user bounced to another instance appears logged out (unless you use sticky sessions).

**Production stores:** `connect-mongo` (fits MERN, you already have MongoDB), `connect-redis` (fastest, TTL built in), `connect-pg-simple`, etc.

```bash
npm i connect-mongo
```
```js
const MongoStore = require('connect-mongo');

const sessionStore = MongoStore.create({
  mongoUrl: process.env.MONGO_URI,     // connection string
  collectionName: 'sessions',          // collection to hold sessions
  ttl: 14 * 24 * 60 * 60,              // fallback lifetime in SECONDS if cookie has no expiry
  autoRemove: 'native',                // let MongoDB's TTL index delete expired docs
  touchAfter: 24 * 3600,               // lazy update: don't rewrite an unchanged session more than once per 24h (seconds)
});
```
- **`mongoUrl`**: the store opens its own connection.
- **`ttl`**: used if the cookie has no `maxAge`/`expires`; otherwise the cookie's expiry wins.
- **`autoRemove: 'native'`**: creates a TTL index on `expires` so Mongo deletes old sessions automatically.
- **`touchAfter`**: with `rolling: true`, every request would rewrite the session just to extend its expiry; this throttles writes (the "lazy session update" optimization).

A stored session document looks like:
```json
{
  "_id": "k3Jd8fL9xQ2...",
  "expires": "2026-11-04T10:15:00.000Z",
  "session": "{\"cookie\":{\"originalMaxAge\":604800000,\"httpOnly\":true,\"path\":\"/\"},\"user\":{\"id\":\"65f..\",\"name\":\"Asha\"},\"flash\":{}}"
}
```
`_id` **is** the session ID (the cookie holds `s:<_id>.<signature>`).

### 6.4 Production-ready configuration

```js
const isProd = process.env.NODE_ENV === 'production';

if (isProd) app.set('trust proxy', 1);   // we're behind Nginx/Render/Heroku/AWS ALB

app.use(session({
  name: 'sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  rolling: true,                          // idle timeout
  store: sessionStore,
  cookie: {
    httpOnly: true,
    secure: isProd,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 2,           // 2 hours of inactivity
  },
}));
```

> [!bug] "Secure cookie never gets set in production"
> Behind a reverse proxy the Node app sees plain HTTP (TLS ends at the proxy). With `secure: true` express-session refuses to send the cookie unless it knows the original request was HTTPS. Fix: **`app.set('trust proxy', 1)`** (tells Express to believe `X-Forwarded-Proto`).

### 6.5 Middleware order matters
```js
app.use(express.static('public'));       // 1. static files FIRST (no session load for images/CSS)
app.use(express.urlencoded({ extended: true }));
app.use(session({...}));                 // 2. session
app.use(flash());                        // 3. flash (needs session)
app.use(setLocals);                      // 4. res.locals (needs session + flash)
app.use('/', routes);                    // 5. routes
```
If static comes *after* session, every `/logo.png` request would load a session from the DB (and with `rolling` might refresh cookies). Wasteful.

---

## 7. Storing and Using Session Info

### 7.1 Reading/writing - it's just a JavaScript object

```js
app.get('/demo', (req, res) => {
  req.session.cartCount = (req.session.cartCount || 0) + 1;   // write
  req.session.lastVisit = new Date().toISOString();           // write
  console.log(req.sessionID);                                  // the ID (what the cookie points to)
  res.json(req.session);                                       // read
});
```
Anything **JSON-serializable** works (strings, numbers, plain objects/arrays). **Not**: functions, class instances with methods, Mongoose documents, `Map`/`Set`; they won't survive serialization into the store.

### 7.2 What to store (and what not to)

| ✅ Store | ❌ Don't store |
|---|---|
| `userId`, `role`, small display name | Password/hash |
| Shopping-cart item ids + quantities | Entire Mongoose documents (stale + large) |
| `returnTo` URL, flash messages, CSRF secret | Huge arrays/blobs |
| Feature flags per user | Anything that must always be fresh (e.g. permissions that change often): **re-read from DB** |

> [!tip] Store the **id**, load the rest per request
> ```js
> req.session.userId = user.id;             // small, never stale
> // later: const user = await User.findById(req.session.userId);
> ```
> Trade-off: one DB query per request vs. potentially stale data. A common compromise is storing `{ id, name, role }` and reloading when something sensitive happens.

### 7.3 Session methods

| Method | What it does | When to use |
|---|---|---|
| `req.session.regenerate(cb)` | Destroys the current session and creates a **new one with a new ID** (empty) | **On login / privilege change** → prevents **session fixation** |
| `req.session.save(cb)` | Writes the session to the store **now** | Before `res.redirect` to avoid race conditions |
| `req.session.reload(cb)` | Re-reads from the store, discarding unsaved changes | Rare |
| `req.session.destroy(cb)` | Deletes the session from the store; `req.session` becomes undefined | **Logout** |
| `req.session.touch()` | Resets the expiry (the middleware calls it automatically with `rolling`) | Rare |
| `req.session.cookie.maxAge = ms` | Per-session cookie lifetime override | "Remember me" |
| `req.sessionID` | The current ID | Logging (don't expose) |

### 7.4 Login - step by step with explanation

```js
router.post('/login', async (req, res, next) => {
  try {
    const { email, password, remember } = req.body;

    // (1) Find the user (select the password hash explicitly)
    const user = await User.findOne({ email: email?.toLowerCase() }).select('+password');

    // (2) Same generic message for "no such user" and "wrong password" → avoids user enumeration
    if (!user || !(await user.comparePassword(password))) {
      req.flash('error', 'Invalid email or password');
      return res.redirect('/login');
    }

    // (3) Remember where the user wanted to go BEFORE regenerating (regenerate wipes the session)
    const returnTo = req.session.returnTo || '/dashboard';

    // (4) New session ID after authentication → defeats session fixation
    req.session.regenerate((err) => {
      if (err) return next(err);

      // (5) Store minimal identity in the NEW session
      req.session.user = { id: user.id, name: user.name, role: user.role };

      // (6) Optional "remember me": persistent cookie vs browser-session cookie
      if (remember) req.session.cookie.maxAge = 30 * 24 * 60 * 60 * 1000;

      // (7) Flash goes into the NEW session (old one is gone)
      req.flash('success', `Welcome back, ${user.name}!`);

      // (8) Save, THEN redirect (avoid race with async stores)
      req.session.save((err) => {
        if (err) return next(err);
        res.redirect(returnTo);
      });
    });
  } catch (err) {
    next(err);
  }
});
```

**Why each step exists**
1. `.select('+password')`: the schema hides the hash by default (`select: false`), so you opt in only where needed.
2. **One generic message**: telling "email not found" vs "wrong password" lets attackers discover which emails are registered.
3. **Capture `returnTo` first**: `regenerate` creates a fresh empty session; anything you stored earlier is gone.
4. **`regenerate` = session-fixation defence.** *Attack:* the attacker gets a session ID (e.g. by visiting the site), tricks the victim into using it (via a link/XSS/cookie injection), the victim logs in, and now the attacker's known ID is an **authenticated** session. Regenerating on login makes the pre-login ID worthless.
5. **Small identity object**, as discussed in 7.2.
6. **Remember-me:** by default the cookie has the `maxAge` from your config; here we extend it. (You can set it shorter or `expires = false` for a browser-session cookie.)
7. **Flash after regenerate**: flash lives *in* the session; if you flashed before regenerating, it would vanish with the old session.
8. **`save` then `redirect`:** express-session normally saves at the end of the response, but a `302` can reach the browser, which immediately requests `/dashboard`, **before** an async store (Mongo/Redis) finished writing. The next request then sees an old/empty session ("I log in but it says I'm logged out" bug). Explicit `save` guarantees the write completed first.

### 7.5 Logout

```js
router.post('/logout', (req, res, next) => {
  // Regenerate (not destroy) so we can still flash a message in the fresh anonymous session
  req.session.regenerate((err) => {
    if (err) return next(err);
    req.flash('success', 'You have been logged out.');
    req.session.save((err) => {
      if (err) return next(err);
      res.redirect('/login');
    });
  });
});
```

**Alternative (full destroy + clear cookie)**
```js
req.session.destroy((err) => {
  if (err) return next(err);
  res.clearCookie('sid');          // name must match session `name`; add path/domain if customised
  res.redirect('/login');          // ⚠️ can't flash: there's no session anymore
});
```
**Why POST for logout?** A `GET /logout` link can be triggered by anything (an `<img src="/logout">` on a malicious page logs users out → "logout CSRF"). State-changing actions should be POST.

### 7.6 Protecting routes - `requireLogin` middleware

```js
// middleware/auth.js
exports.requireLogin = (req, res, next) => {
  if (!req.session.user) {
    req.session.returnTo = req.originalUrl;        // come back here after login
    req.flash('error', 'Please log in to view that page.');
    return res.redirect('/login');
  }
  next();
};

exports.requireRole = (...roles) => (req, res, next) => {
  if (!roles.includes(req.session.user?.role)) {
    req.flash('error', 'You do not have permission to do that.');
    return res.redirect('/dashboard');
  }
  next();
};

exports.redirectIfLoggedIn = (req, res, next) => {
  if (req.session.user) return res.redirect('/dashboard');
  next();
};
```
- `req.originalUrl`: full URL incl. query; `req.url` would be relative to a mount point.
- `return` before `res.redirect`: stops execution so `next()` isn't also called.
- In production, **validate `returnTo`** is a local path (starts with `/`, not `//`) to avoid an open-redirect.

### 7.7 Idle vs absolute timeout

```js
// rolling: true + cookie.maxAge = 30 min  → IDLE timeout (extends on every response)

// Absolute timeout: force re-login after 8 hours no matter what
const ABSOLUTE_MS = 8 * 60 * 60 * 1000;

app.use((req, res, next) => {
  if (req.session.user) {
    req.session.createdAt ??= Date.now();       // set once at first sight
    if (Date.now() - req.session.createdAt > ABSOLUTE_MS) {
      return req.session.destroy(() => res.redirect('/login'));
    }
  }
  next();
});
```
(`createdAt` should really be set at login. Shown here for brevity.)

### 7.8 Example - shopping cart in a session (non-auth state)

```js
router.post('/cart/add/:productId', (req, res) => {
  const cart = (req.session.cart ??= {});                    // create {} if missing
  cart[req.params.productId] = (cart[req.params.productId] || 0) + 1;
  req.flash('success', 'Added to cart');
  res.redirect('/products');
});
```
Anonymous carts work because the session exists **without login**. (With `saveUninitialized: false`, the cookie appears the first time you write to `req.session`.)

---

## 8. res.locals (and app.locals)

### 8.1 What it is
`res.locals` is an object, **created fresh for every request**, whose properties are automatically available as **variables in any template rendered during that request**.

```js
app.use((req, res, next) => {
  res.locals.siteName = 'My Blog';
  res.locals.currentYear = new Date().getFullYear();
  next();
});

app.get('/', (req, res) => {
  res.render('home', { title: 'Home' });     // template can use: title, siteName, currentYear
});
```
```ejs
<h1><%= siteName %> - <%= title %></h1>
<footer>© <%= currentYear %></footer>
```

### 8.2 Why we need it
Without it you'd pass `currentUser`, `success`, `error`, etc. into **every** `res.render()` call (50 routes → 50 repeats, and you *will* forget one). Set once in middleware → available everywhere.

### 8.3 `res.locals` vs `app.locals` vs `req`

| | Lifetime | Scope | Use for |
|---|---|---|---|
| `app.locals` | App lifetime | All requests/templates | Constants: site name, helper functions, version |
| `res.locals` | **One request** | Templates rendered in that request | `currentUser`, flash messages, CSRF token, per-request flags |
| `res.render(view, data)` | One render call | One template | Page-specific data |
| `req.xyz` | One request | Middleware/controllers (**not** automatically templates) | Passing data between middleware |

**Precedence** if the same name exists in several: `res.render(data)` **>** `res.locals` **>** `app.locals`.

```js
app.locals.siteName = 'Global Name';
app.use((req, res, next) => { res.locals.siteName = 'Request Name'; next(); });
app.get('/', (req, res) => res.render('home', { siteName: 'Render Name' }));  // template sees 'Render Name'
```

> [!bug] Gotcha: JSON responses
> `res.locals` only affects **template rendering**. `res.json(...)` ignores it. In an API you'd read `res.locals.x` yourself.

### 8.4 The locals middleware we'll use in the project

```js
// middleware/setLocals.js
module.exports = (req, res, next) => {
  res.locals.currentUser = req.session.user || null;   // who is logged in (for navbar etc.)
  res.locals.success = req.flash('success');           // array of success messages (and clears them)
  res.locals.error = req.flash('error');               // array of error messages (and clears them)
  next();
};
```
**Order requirement:** must run **after** `session()` and `flash()` (it uses both), and **before** routes that render views.

---

## 9. connect-flash

### 9.1 What is a "flash message"?
A message stored in the session that is **shown exactly once** on the **next page** and then removed. Typical: "Profile updated!", "Invalid credentials", "Logged out."

### 9.2 Why it exists - the Post → Redirect → Get (PRG) pattern

After a form `POST` you should **redirect** (not render directly), otherwise pressing **refresh** re-submits the form (duplicate orders!). But a redirect starts a **new request**, so how do you carry "Saved successfully!" across? **Store it in the session, display it on the next GET, delete it**. That's flash.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: POST /login with wrong password
    S->>S: req.flash error message stored in session
    S-->>B: 302 redirect to /login
    B->>S: GET /login
    S->>S: locals middleware reads and deletes the flash
    S-->>B: 200 login page with red alert
    Note over B: User refreshes, GET /login again, flash is gone
```

### 9.3 Install and use

```bash
npm i connect-flash
```
```js
const flash = require('connect-flash');
app.use(session({...}));   // MUST come first, flash lives in the session
app.use(flash());          // adds req.flash()
```

### 9.4 The `req.flash` API

```js
req.flash('success', 'Profile updated');          // SET: returns new count for that type
req.flash('error', ['Name too short', 'Bad email']);   // SET many at once (array)
req.flash('info', 'Hello %s, you have %d items', name, count);  // SET with util.format-style placeholders

const msgs = req.flash('success');                // GET: returns an ARRAY, e.g. ['Profile updated'] and CLEARS that type
const empty = req.flash('success');               // second read in same request → []
const all = req.flash();                          // GET all types at once → { success: [...], error: [...] } and clears everything
```

**Rules to remember**
- With **two args** → *set*. With **one arg** → *get and clear*.
- It **always returns an array** (even for a single message). Hence the `forEach` in templates, or `msg[0]`.
- Reading **consumes** the messages. Read it **once** (in the locals middleware), then use `res.locals`.
- Stored under `req.session.flash` → **requires a working session** (and a working store).
- The "type" is any string you like: `success`, `error`, `info`, `warning`.

### 9.5 Gotchas
- ❌ **Flash then `res.render` in the same request**: the message is stored for the *next* request. For same-request display, pass it directly: `res.render('login', { error: 'Invalid' })`. Flash is for **redirects**.
- ❌ **Flash before `regenerate`** gets wiped (see 7.4).
- ❌ **Reading twice** → second read is empty.
- ❌ Used **before** `session()`: `req.flash` throws `Error: req.flash() requires sessions`.
- ❌ In `express-session` with `saveUninitialized: false`, flashing a message **modifies** the session, so it will be saved and the cookie sent. This is what we want, but now you know why a cookie suddenly appears.
- ⚠️ `connect-flash` is tiny and old (rarely updated) but works with Express 4/5 and sessions. Some teams write their own (10 lines). See 9.6.

### 9.6 Writing your own flash (interview-worthy, 12 lines)

```js
function ownFlash() {
  return (req, res, next) => {
    req.flash = function (type, message) {
      this.session.flash ??= {};
      if (message === undefined) {                       // GET (and clear) one type
        const msgs = this.session.flash[type] || [];
        delete this.session.flash[type];
        return msgs;
      }
      (this.session.flash[type] ??= []).push(...[].concat(message));   // SET (accepts string or array)
      return this.session.flash[type].length;
    };
    next();
  };
}
```
- `??=` creates the container only if missing.
- `[].concat(message)` normalizes "string or array" into an array.
- It's literally "an array per type in the session, popped on read." That's all flash is.

---

## 10. PROJECT - Implement Sessions + Flash

We'll build a small **server-rendered app (Express + EJS + MongoDB)**: register, login, logout, protected dashboard, with success/failure flash messages and a persistent session store.

### 10.1 Setup

```bash
mkdir session-flash-app && cd session-flash-app
npm init -y
npm i express ejs mongoose express-session connect-mongo connect-flash bcryptjs dotenv
npm i -D nodemon
```

`package.json` scripts: `"dev": "nodemon src/app.js"`

**Folder structure**
```
session-flash-app/
├── .env
├── src/
│   ├── app.js
│   ├── models/
│   │   └── User.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── setLocals.js
│   │   └── errorHandler.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── page.routes.js
│   └── views/
│       ├── home.ejs
│       ├── login.ejs
│       ├── register.ejs
│       ├── dashboard.ejs
│       ├── error.ejs
│       └── includes/
│           ├── header.ejs
│           ├── flash-success.ejs
│           ├── flash-failure.ejs
│           └── footer.ejs
```

`.env`
```bash
NODE_ENV=development
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/session_flash_app
SESSION_SECRET=replace-with-64-hex-chars-from-crypto-randomBytes
```

### 10.2 The User model

```js
// src/models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true, minlength: 2 },
    email: { type: String, required: true, unique: true, lowercase: true, trim: true },
    password: { type: String, required: true, minlength: 8, select: false },
    role: { type: String, enum: ['user', 'admin'], default: 'user' },
  },
  { timestamps: true }
);

// Hash the password before saving (only if it changed)
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

// Compare a candidate password with the stored hash
userSchema.methods.comparePassword = function (candidate) {
  return bcrypt.compare(candidate, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

**Walkthrough**
- `unique: true` creates a unique index → a duplicate email triggers Mongo error `11000` (we'll catch it in register).
- `lowercase`/`trim`: normalizes emails so `A@x.com` and `a@x.com` aren't different accounts.
- `select: false`: the hash is **excluded from queries by default**, so it can't accidentally leak via `res.json(user)` or a template.
- `pre('save')` with `isModified('password')`: hashes only when the password was set/changed; without this check, every `user.save()` (e.g. updating the name) would **re-hash the hash**.
- `bcrypt.hash(pw, 12)`: 12 = cost factor (2¹² rounds). Slow **on purpose** to resist brute force.
- `comparePassword` is an instance method so it reads naturally: `await user.comparePassword(pw)`.

### 10.3 `app.js` (the heart - middleware order)

```js
// src/app.js
require('dotenv').config();
const path = require('path');
const express = require('express');
const mongoose = require('mongoose');
const session = require('express-session');
const MongoStore = require('connect-mongo');
const flash = require('connect-flash');

const setLocals = require('./middleware/setLocals');
const errorHandler = require('./middleware/errorHandler');
const pageRoutes = require('./routes/page.routes');
const authRoutes = require('./routes/auth.routes');

const isProd = process.env.NODE_ENV === 'production';
const app = express();

/* ---------- View engine ---------- */
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

/* ---------- Behind a proxy in production (needed for secure cookies) ---------- */
if (isProd) app.set('trust proxy', 1);

/* ---------- 1. Static files BEFORE session ---------- */
app.use(express.static(path.join(__dirname, 'public')));

/* ---------- 2. Body parser for HTML forms ---------- */
app.use(express.urlencoded({ extended: true }));

/* ---------- 3. Session ---------- */
app.use(
  session({
    name: 'sid',
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    rolling: true,
    store: MongoStore.create({
      mongoUrl: process.env.MONGO_URI,
      collectionName: 'sessions',
      ttl: 14 * 24 * 60 * 60,
      touchAfter: 24 * 3600,
    }),
    cookie: {
      httpOnly: true,
      secure: isProd,
      sameSite: 'lax',
      maxAge: 1000 * 60 * 60 * 24 * 7,   // 7 days
    },
  })
);

/* ---------- 4. Flash (needs session) ---------- */
app.use(flash());

/* ---------- 5. res.locals (needs session + flash) ---------- */
app.use(setLocals);

/* ---------- 6. Routes ---------- */
app.use('/', pageRoutes);
app.use('/', authRoutes);

/* ---------- 7. 404 + error handler ---------- */
app.use((req, res) => res.status(404).render('error', { title: 'Not found', message: 'Page not found' }));
app.use(errorHandler);

/* ---------- Boot ---------- */
mongoose
  .connect(process.env.MONGO_URI)
  .then(() => {
    app.listen(process.env.PORT || 3000, () => console.log('Server running'));
  })
  .catch((err) => {
    console.error('DB connection failed', err);
    process.exit(1);
  });

module.exports = app;
```

**Walkthrough**
- `app.set('view engine', 'ejs')`: lets us write `res.render('login')` (finds `views/login.ejs`).
- `trust proxy`: explained in 6.4.
- **Static first**: assets skip the session machinery.
- `express.urlencoded`: parses `application/x-www-form-urlencoded` (what HTML forms send) into `req.body`. (Use `express.json()` too if you add JSON endpoints.)
- `session(...)`: all options explained in section 6; `MongoStore` persists sessions across restarts.
- `flash()` after `session()`; `setLocals` after both.
- **404 then error handler**: same idea as the previous note, but rendering views instead of JSON.
- **Connect to DB, then listen**: don't accept traffic before the DB is ready. If the DB connection fails we exit loudly instead of running half-broken.

### 10.4 `setLocals` and `errorHandler`

```js
// src/middleware/setLocals.js  (shown in 8.4)
module.exports = (req, res, next) => {
  res.locals.currentUser = req.session.user || null;
  res.locals.success = req.flash('success');
  res.locals.error = req.flash('error');
  next();
};
```

```js
// src/middleware/errorHandler.js
module.exports = (err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err);
  res.status(err.statusCode || 500).render('error', {
    title: 'Error',
    message: process.env.NODE_ENV === 'production' ? 'Something went wrong.' : err.message,
  });
};
```
(Four params = error handler, as in the earlier note. We render a view instead of JSON because this is a server-rendered app.)

### 10.5 Auth routes (register, login, logout)

```js
// src/routes/auth.routes.js
const express = require('express');
const User = require('../models/User');
const { redirectIfLoggedIn } = require('../middleware/auth');

const router = express.Router();

/* ----- REGISTER ----- */
router.get('/register', redirectIfLoggedIn, (req, res) => {
  res.render('register', { title: 'Register' });
});

router.post('/register', redirectIfLoggedIn, async (req, res, next) => {
  try {
    const { name = '', email = '', password = '' } = req.body;

    // Collect ALL problems so the user can fix them in one go
    const errors = [];
    if (name.trim().length < 2) errors.push('Name must be at least 2 characters.');
    if (!/^\S+@\S+\.\S+$/.test(email)) errors.push('Please enter a valid email address.');
    if (password.length < 8) errors.push('Password must be at least 8 characters.');

    if (errors.length) {
      req.flash('error', errors);              // array → several flash entries
      return res.redirect('/register');
    }

    await User.create({ name, email, password });

    req.flash('success', 'Account created! Please log in.');
    res.redirect('/login');
  } catch (err) {
    if (err.code === 11000) {                  // duplicate key (email)
      req.flash('error', 'That email is already registered.');
      return res.redirect('/register');
    }
    next(err);                                 // anything else → global error handler
  }
});

/* ----- LOGIN ----- */
router.get('/login', redirectIfLoggedIn, (req, res) => {
  res.render('login', { title: 'Login' });
});

router.post('/login', redirectIfLoggedIn, async (req, res, next) => {
  try {
    const { email = '', password = '', remember } = req.body;
    const user = await User.findOne({ email: email.toLowerCase().trim() }).select('+password');

    if (!user || !(await user.comparePassword(password))) {
      req.flash('error', 'Invalid email or password.');
      return res.redirect('/login');
    }

    const returnTo = req.session.returnTo || '/dashboard';
    const safeReturnTo = returnTo.startsWith('/') && !returnTo.startsWith('//') ? returnTo : '/dashboard';

    req.session.regenerate((err) => {
      if (err) return next(err);

      req.session.user = { id: user.id, name: user.name, role: user.role };
      if (remember) req.session.cookie.maxAge = 30 * 24 * 60 * 60 * 1000;
      req.flash('success', `Welcome back, ${user.name}!`);

      req.session.save((err) => {
        if (err) return next(err);
        res.redirect(safeReturnTo);
      });
    });
  } catch (err) {
    next(err);
  }
});

/* ----- LOGOUT ----- */
router.post('/logout', (req, res, next) => {
  req.session.regenerate((err) => {
    if (err) return next(err);
    req.flash('success', 'You have been logged out.');
    req.session.save((err) => {
      if (err) return next(err);
      res.redirect('/login');
    });
  });
});

module.exports = router;
```

**Walkthrough: what each part does and why**

| Piece | Purpose |
|---|---|
| `redirectIfLoggedIn` on GET/POST of login/register | A logged-in user has no reason to see these pages |
| `const { name = '', ... } = req.body` | Default values prevent `undefined.trim()` crashes if a field is missing |
| Collect `errors[]`, then **one** `req.flash('error', errors)` | Better UX than failing on the first problem; connect-flash accepts an array and stores each as a separate message |
| `redirect` after a failed POST | PRG: the refresh button won't resubmit; flash carries the message |
| `err.code === 11000` | Two users registering the same email at the same time pass any "findOne first" check; only the **unique index** guarantees uniqueness. We translate the DB error to a friendly message |
| `safeReturnTo` | Prevents **open redirect**: `returnTo=//evil.com` would be treated as a protocol-relative URL by browsers |
| `regenerate` → set data → `save` → `redirect` | Session-fixation defence + race-condition defence (7.4) |
| `POST /logout` | State-changing action must not be a GET link |

### 10.6 Page routes (protected pages)

```js
// src/routes/page.routes.js
const express = require('express');
const { requireLogin } = require('../middleware/auth');

const router = express.Router();

router.get('/', (req, res) => {
  res.render('home', { title: 'Home' });
});

router.get('/dashboard', requireLogin, (req, res) => {
  req.session.dashboardViews = (req.session.dashboardViews || 0) + 1;   // session state demo
  res.render('dashboard', {
    title: 'Dashboard',
    views: req.session.dashboardViews,
  });
});

module.exports = router;
```
The auth middleware file is the one from 7.6 (`requireLogin`, `requireRole`, `redirectIfLoggedIn`).

### 10.7 Views, including the flash partials

**`views/includes/flash-success.ejs`**
```ejs
<% if (locals.success && locals.success.length) { %>
  <% locals.success.forEach(function (msg) { %>
    <div class="alert alert-success" role="status">
      <%= msg %>
    </div>
  <% }) %>
<% } %>
```

**`views/includes/flash-failure.ejs`**
```ejs
<% if (locals.error && locals.error.length) { %>
  <div class="alert alert-danger" role="alert">
    <% if (locals.error.length === 1) { %>
      <%= locals.error[0] %>
    <% } else { %>
      <ul>
        <% locals.error.forEach(function (msg) { %>
          <li><%= msg %></li>
        <% }) %>
      </ul>
    <% } %>
  </div>
<% } %>
```

**Why written like this**
- `locals.success` (not bare `success`): EJS exposes all template variables on the `locals` object. Referencing a **bare undefined variable throws `ReferenceError`**, while `locals.success` is just `undefined`. This makes partials safe even on pages rendered outside the locals middleware (e.g. an error page).
- `.length` check: `req.flash()` returns `[]` when empty; an empty array is truthy in JS, so we check the length to avoid rendering an empty box.
- `<%= msg %>` **escapes HTML** (turns `<script>` into harmless text). **Never** use `<%- msg %>` (raw) for flash messages: some messages include user input (e.g. a name), which would become an **XSS** hole.
- `role="status"` (polite) for success and `role="alert"` (assertive) for failure → screen readers announce them properly.
- Failure partial shows a **list** when there are multiple validation errors, a **single line** otherwise.

**`views/includes/header.ejs`** (nav uses `currentUser` from `res.locals`)
```ejs
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title><%= locals.title || 'Session Flash App' %></title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 640px; margin: 2rem auto; padding: 0 1rem; }
    nav { display: flex; gap: 1rem; align-items: center; margin-bottom: 1.5rem; }
    .alert { padding: .75rem 1rem; border-radius: 6px; margin-bottom: 1rem; }
    .alert-success { background: #e6f4ea; color: #1e6b34; border: 1px solid #b7dfc2; }
    .alert-danger  { background: #fdecea; color: #a12622; border: 1px solid #f5c2be; }
    form label { display: block; margin: .75rem 0 .25rem; }
    input[type=text], input[type=email], input[type=password] { width: 100%; padding: .5rem; }
    button { margin-top: 1rem; padding: .5rem 1rem; }
  </style>
</head>
<body>
  <nav>
    <a href="/">Home</a>
    <% if (locals.currentUser) { %>
      <a href="/dashboard">Dashboard</a>
      <span>Hi, <%= currentUser.name %></span>
      <form action="/logout" method="POST" style="display:inline">
        <button type="submit">Logout</button>
      </form>
    <% } else { %>
      <a href="/login">Login</a>
      <a href="/register">Register</a>
    <% } %>
  </nav>

  <%- include('flash-success') %>
  <%- include('flash-failure') %>
```
- Header includes both flash partials **once**, so every page that includes the header automatically shows messages. No per-page repetition.
- **`<%- include('flash-success') %>`** uses `<%-` (**unescaped**) because include returns *HTML markup we trust* (the partial itself). Using `<%=` would print the HTML as text. This `<%-` vs `<%=` distinction is the opposite situation from user data.
- `include('flash-success')` path is **relative to the file that contains the include** (`header.ejs` lives in `includes/`, so no folder prefix).

**`views/includes/footer.ejs`**
```ejs
</body>
</html>
```

**`views/login.ejs`**
```ejs
<%- include('includes/header') %>

<h1>Login</h1>
<form action="/login" method="POST">
  <label for="email">Email</label>
  <input id="email" type="email" name="email" required />

  <label for="password">Password</label>
  <input id="password" type="password" name="password" required />

  <label><input type="checkbox" name="remember" /> Remember me for 30 days</label>

  <button type="submit">Log in</button>
</form>
<p>No account? <a href="/register">Register</a></p>

<%- include('includes/footer') %>
```

**`views/register.ejs`**
```ejs
<%- include('includes/header') %>

<h1>Create account</h1>
<form action="/register" method="POST">
  <label for="name">Name</label>
  <input id="name" type="text" name="name" required />

  <label for="email">Email</label>
  <input id="email" type="email" name="email" required />

  <label for="password">Password (min 8 chars)</label>
  <input id="password" type="password" name="password" required minlength="8" />

  <button type="submit">Register</button>
</form>

<%- include('includes/footer') %>
```

**`views/dashboard.ejs`**
```ejs
<%- include('includes/header') %>

<h1>Dashboard</h1>
<p>Welcome, <strong><%= currentUser.name %></strong> (role: <%= currentUser.role %>)</p>
<p>You've opened this page <strong><%= views %></strong> time(s) in this session.</p>

<%- include('includes/footer') %>
```

**`views/home.ejs`** and **`views/error.ejs`**
```ejs
<%- include('includes/header') %>
<h1>Welcome 👋</h1>
<p>A tiny demo of sessions and flash messages.</p>
<%- include('includes/footer') %>
```
```ejs
<%- include('includes/header') %>
<h1>Oops</h1>
<p><%= message %></p>
<%- include('includes/footer') %>
```
Note how `currentUser` and the flash arrays come from `res.locals`: **none of these routes pass them to `res.render`**. That's the whole value of `res.locals`.

### 10.8 Try it - what you should observe

1. `GET /dashboard` while logged out → redirected to `/login` with a red **"Please log in to view that page."** (flash + `returnTo`).
2. Register with a short password → red list of problems; refresh → message **gone**.
3. Register successfully → green "Account created!" on the login page.
4. Wrong password → red "Invalid email or password."
5. Correct login → redirected back to the page you originally wanted; green "Welcome back".
6. Refresh `/dashboard` several times → the **view counter increments** (session state).
7. Open DevTools → Application → Cookies: you'll see **`sid`**, `HttpOnly` ✔, value like `s%3A...`. Open MongoDB → `sessions` collection: your session JSON is there.
8. Restart the server → you're **still logged in** (MongoStore). With MemoryStore you'd be logged out.
9. Logout → green "You have been logged out." and `/dashboard` is blocked again.
10. Delete the cookie in DevTools → instantly logged out (server can't find the session).

### 10.9 Request lifecycle for `GET /dashboard`

```mermaid
flowchart TD
    A["Request with Cookie sid"] --> B["express.static: no file match, call next"]
    B --> C["express.urlencoded: no body, call next"]
    C --> D["session: verify signature, load session from Mongo"]
    D --> E["flash: attaches req.flash"]
    E --> F["setLocals: currentUser, success, error into res.locals"]
    F --> G{"requireLogin: is req.session.user set?"}
    G -->|"no"| H["flash error and returnTo, redirect to /login"]
    G -->|"yes"| I["route handler: increment views, render dashboard"]
    I --> J["EJS renders header and flash partials using res.locals"]
    J --> K["express-session saves modified session and sets cookie, response sent"]
```

---

## 11. Flash Success and Failure Includes - Patterns

### 11.1 Naming/conventions
| Type | Meaning | Template | CSS |
|---|---|---|---|
| `success` | Operation worked | `flash-success.ejs` | green |
| `error` | Operation failed / validation / auth | `flash-failure.ejs` | red |
| `info` (optional) | Neutral notice | `flash-info.ejs` | blue |
| `warning` (optional) | Needs attention | `flash-warning.ejs` | yellow |

### 11.2 Single generic partial (DRY alternative)

```js
// setLocals: expose ALL flash types at once
res.locals.flash = req.flash();     // { success: [...], error: [...] } and clears everything
```
```ejs
<%# includes/flash.ejs %>
<% Object.entries(locals.flash || {}).forEach(function ([type, messages]) { %>
  <% messages.forEach(function (msg) { %>
    <div class="alert alert-<%= type === 'error' ? 'danger' : type %>" role="<%= type === 'error' ? 'alert' : 'status' %>">
      <%= msg %>
    </div>
  <% }) %>
<% }) %>
```
- `req.flash()` with **no args** returns the whole object and clears it.
- One partial handles any number of types. **Trade-off:** less control per type vs. fewer files. The explicit success/failure pair is more readable for beginners and fine for most apps.

### 11.3 Common flash-writing patterns in routes

```js
// Success after create/update/delete
req.flash('success', 'Post created successfully.');
res.redirect(`/posts/${post.id}`);

// Failure from a try/catch
req.flash('error', 'Could not update profile. Please try again.');
res.redirect('back');                    // Express 4 only!
res.redirect(req.get('Referrer') || '/profile');   // ✅ works in 4 and 5

// With dynamic data (escaped by EJS on output)
req.flash('success', `Deleted "${title}"`);
```

### 11.4 Keeping form input after a failed submit (sticky forms)
Flash is for *messages*; to refill fields, stash the input in flash too (never passwords!):

```js
req.flash('formData', JSON.stringify({ name, email }));   // as a string, flash stores strings fine
// in setLocals:
const f = req.flash('formData')[0];
res.locals.formData = f ? JSON.parse(f) : {};
```
```ejs
<input name="email" value="<%= locals.formData?.email || '' %>">
```

---

## 12. Sessions in a MERN SPA (React + Express API)

In MERN, React renders the UI, so: **no EJS, no `res.locals`, no flash.** You still use cookies + sessions for auth, and show feedback with **toasts**.

### 12.1 Server

```js
const isProd = process.env.NODE_ENV === 'production';
if (isProd) app.set('trust proxy', 1);

app.use(cors({ origin: process.env.CLIENT_URL, credentials: true }));   // exact origin, NOT '*'
app.use(express.json());

app.use(session({
  name: 'sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  store: MongoStore.create({ mongoUrl: process.env.MONGO_URI }),
  cookie: {
    httpOnly: true,
    secure: isProd,
    sameSite: isProd ? 'none' : 'lax',   // 'none' needed if frontend & API are on different SITES in prod
    maxAge: 1000 * 60 * 60 * 24 * 7,
  },
}));

app.post('/api/auth/login', async (req, res, next) => {
  // ...verify credentials...
  req.session.regenerate((err) => {
    if (err) return next(err);
    req.session.user = { id: user.id, name: user.name, role: user.role };
    req.session.save((err) => (err ? next(err) : res.json({ user: req.session.user })));
  });
});

// Used by React on app load to learn "am I logged in?"
app.get('/api/auth/me', (req, res) => {
  if (!req.session.user) return res.status(401).json({ status: 'fail', message: 'Not authenticated' });
  res.json({ user: req.session.user });
});

app.post('/api/auth/logout', (req, res, next) => {
  req.session.destroy((err) => {
    if (err) return next(err);
    res.clearCookie('sid', { path: '/', sameSite: isProd ? 'none' : 'lax', secure: isProd });
    res.status(204).end();
  });
});
```

### 12.2 Client

```js
// api/client.js
import axios from 'axios';
export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,              // ← send/receive cookies on cross-origin requests
});

// AuthContext: on mount, ask the server who we are
useEffect(() => {
  api.get('/auth/me')
    .then((res) => setUser(res.data.user))
    .catch(() => setUser(null))
    .finally(() => setLoading(false));
}, []);

// "Flash" in React = toast
try {
  await api.post('/auth/login', form);
  toast.success('Welcome back!');
} catch (err) {
  toast.error(err.response?.data?.message || 'Login failed');
}
```

**Why each piece**
- `credentials: true` (server) **and** `withCredentials: true` (client) must **both** be set, or the browser silently drops the cookie.
- The browser handles the cookie; **React never touches the session ID** (HttpOnly) → XSS can't steal it. That's the main security advantage over storing a JWT in `localStorage`.
- `/auth/me` bootstrap: the SPA has no server-rendered page to tell it who's logged in, so it asks the API on load.
- **Dev tip:** use Vite's `server.proxy` so the browser sees the API as same-origin (`/api/...`): no CORS, no SameSite headaches in development.
- **CSRF matters for cookie auth:** `SameSite=Lax/Strict` blocks most cross-site POSTs. With `SameSite=None` you **must** add CSRF tokens (double-submit cookie / synchronizer token) or check the `Origin` header on state-changing requests. (The old `csurf` package is deprecated; use maintained alternatives or implement an Origin check + token.)

---

## 13. Security Checklist

- [ ] `httpOnly: true` on session cookie (XSS can't read it)
- [ ] `secure: true` in production + HTTPS + `trust proxy` behind a proxy
- [ ] `sameSite: 'lax'` (or `strict`); `none` only with `secure` **and** CSRF protection
- [ ] **Regenerate** session ID on login (and on privilege changes) → fixation defence
- [ ] **Destroy** session on logout; clear the cookie
- [ ] Long, random, env-stored `secret`; support **rotation** with an array
- [ ] Persistent **store** (Mongo/Redis), never `MemoryStore` in prod
- [ ] `resave: false`, `saveUninitialized: false`
- [ ] Idle timeout (`rolling`) **and** absolute timeout for sensitive apps
- [ ] Store **minimal** data in sessions; reload sensitive fields from DB
- [ ] Generic login errors (no user enumeration) + **rate-limit** login routes
- [ ] Hash passwords with bcrypt/argon2
- [ ] Escape output (`<%= %>`), never inject user input with `<%- %>` (XSS)
- [ ] POST for state-changing routes (logout!) + CSRF protection
- [ ] Validate `returnTo` / redirect targets (open redirect)
- [ ] Rename default cookie name; set `__Host-` prefix when possible
- [ ] Don't put secrets in cookies; signed ≠ encrypted
- [ ] Consider "logout everywhere" capability (delete all sessions for a user)

---

## 14. Debugging Table

| Symptom | Likely cause | Fix |
|---|---|---|
| `req.session` is `undefined` | `session()` not registered before the route; **session store disconnected** (express-session leaves `req.session` undefined when the store is down) | Check order; check DB connectivity; guard with `if (!req.session)` |
| Logged out on every request | `secure: true` on HTTP; cookie rejected; or `saveUninitialized:false` and you never wrote to the session | Use `secure: isProd`; ensure you set `req.session.user` |
| Works locally, not in production | Behind proxy without `trust proxy`; `secure` cookie but app thinks HTTP | `app.set('trust proxy', 1)` |
| Works in Postman, not browser (SPA) | Missing `credentials`/`withCredentials`; CORS origin `*`; `SameSite` blocking cross-site cookie | Set both sides; exact origin; `sameSite:'none'`+`secure` if cross-site |
| Login succeeds, next page says logged out | Race: redirected before session was saved to async store | `req.session.save(cb)` before redirect |
| Flash never shows | Flash set but displayed in same request; `flash()` before `session()`; read twice; `res.locals` not set; wrong variable name | See 9.5; check middleware order |
| `req.flash() requires sessions` | `flash()` registered before/without `session()` | Register `session()` first |
| Flash shows twice / on wrong page | Redirect chain (flash consumed by an intermediate redirecting request that renders nothing, e.g. `/` → `/login`) | Flash only on the final destination, or avoid extra redirects |
| `ReferenceError: success is not defined` in EJS | Template rendered without `setLocals` having run | Use `locals.success` in partials |
| Session grows / DB bloats | `saveUninitialized: true` with bots; no TTL index | Set it to `false`; use `autoRemove: 'native'`/TTL |
| Memory climbing | MemoryStore in prod | Switch to Mongo/Redis |
| Cookie not deleted on logout | `clearCookie` options (path/domain/sameSite/secure) differ from how it was set | Pass the same options |
| Two parallel requests overwrite each other's session changes | `resave: true` / last-write-wins on the store | `resave:false`, keep sessions small, avoid frequent writes |
| Express 5 error on `res.redirect('back')` | The `'back'` magic string was removed | Use `req.get('Referrer')` with a fallback to `'/'` |

---

## 15. Testing Sessions with Supertest

`request(app)` creates **a new client for every call (cookies lost)**. Use **`request.agent(app)`**: it keeps cookies like a browser.

```js
const request = require('supertest');
const app = require('../src/app');

describe('session auth', () => {
  const agent = request.agent(app);          // persistent cookie jar

  it('blocks dashboard when logged out and sets a flash', async () => {
    const res = await agent.get('/dashboard');
    expect(res.status).toBe(302);
    expect(res.headers.location).toBe('/login');

    const login = await agent.get('/login');             // flash is rendered once
    expect(login.text).toContain('Please log in');

    const again = await agent.get('/login');             // and gone on the second view
    expect(again.text).not.toContain('Please log in');
  });

  it('logs in and reaches the dashboard', async () => {
    await agent.post('/login').type('form').send({ email: 'a@a.com', password: 'password123' });
    const res = await agent.get('/dashboard');
    expect(res.status).toBe(200);
    expect(res.text).toContain('Dashboard');
  });
});
```
- `.type('form')` sends `application/x-www-form-urlencoded` (matches our HTML forms).
- The first test proves the **flash-once** behavior end to end.

---

## 16. Build Your Own Mini Session Middleware (interview gold)

Understanding this = understanding express-session.

```js
const crypto = require('crypto');
// sign / unsign from section 4.7

function parseCookies(header = '') {
  return Object.fromEntries(
    header.split(';').filter(Boolean).map((p) => {
      const [k, ...v] = p.trim().split('=');
      return [k, decodeURIComponent(v.join('='))];
    })
  );
}

function miniSession({ secret, cookieName = 'sid', ttlMs = 60 * 60 * 1000 } = {}) {
  const store = new Map();                       // sid → { data, expires }

  return function (req, res, next) {
    const raw = parseCookies(req.headers.cookie)[cookieName];
    let sid = raw ? unsign(raw, secret) : false;           // verify signature → sid or false
    let entry = sid ? store.get(sid) : null;

    if (!entry || entry.expires < Date.now()) {            // missing/forged/expired → new session
      sid = crypto.randomBytes(24).toString('base64url');  // unguessable ID (192 bits)
      entry = { data: {}, expires: Date.now() + ttlMs };
      store.set(sid, entry);
    }

    entry.expires = Date.now() + ttlMs;                    // rolling expiry
    req.session = entry.data;                              // handlers mutate this object directly
    req.sessionID = sid;

    res.cookie(cookieName, sign(sid, secret), { httpOnly: true, sameSite: 'lax', maxAge: ttlMs });
    next();
  };
}
```

**Walkthrough**
1. Parse the `Cookie` header, find our cookie.
2. `unsign` verifies it's one **we issued** (signature) → yields the session ID, or `false` for forged/missing.
3. Look up the ID in the store. No entry or expired → **create a new session** with a **cryptographically random ID** (`Math.random` would be predictable, which is a vulnerability).
4. Expose the data object as `req.session`; your code mutates it, and since it's the same reference held by the store, changes persist (in memory).
5. Send the signed ID back in a cookie.

**What it lacks vs express-session:** persistent stores, `save/regenerate/destroy`, saving only when modified (`resave`/`saveUninitialized`), serialization, `Secure` handling behind proxies, secret rotation, cleanup of expired entries (memory leak!). You can mention each as "how I'd extend it" in an interview.

---

## 17. Interview Q&A

> [!tip] Answer structure
> **Define → mechanism → trade-off/security angle → example.** Mention the *threat* each setting defends against; that's what separates senior answers.

### 🟢 Fundamentals

**Q1. What does "HTTP is stateless" mean and how do we work around it?**
Each request is independent; the server keeps no memory of previous ones. We re-attach identity/state on each request: cookies (client-stored), server sessions (ID in a cookie), tokens (JWT), or request parameters.

**Q2. What is a cookie? How does it work?**
A small key-value pair the server asks the browser to store via `Set-Cookie`; the browser sends it back in the `Cookie` header for matching requests (domain/path/secure rules). Attributes control lifetime and security.

**Q3. Explain `HttpOnly`, `Secure`, `SameSite`.**
`HttpOnly`: not accessible via JS → mitigates XSS cookie theft. `Secure`: HTTPS only → prevents sniffing. `SameSite` (Strict/Lax/None): limits cross-site sending → mitigates CSRF.

**Q4. Cookie vs localStorage vs sessionStorage?**
Cookies: ~4KB, sent automatically with every request, can be HttpOnly, have expiry/domain. localStorage: ~5-10MB, persistent, JS-only, never sent automatically, vulnerable to XSS theft. sessionStorage: like localStorage but per-tab and cleared on tab close.

**Q5. Session vs cookie?**
A cookie is a *storage/transport mechanism* on the client. A session is *server-side state* identified by an ID usually carried in a cookie. Sessions keep sensitive data off the client and allow revocation.

**Q6. What does `cookie-parser` do? Is it needed for express-session?**
Parses the `Cookie` header into `req.cookies`, verifies signed cookies into `req.signedCookies`, and parses JSON cookies. **Not** needed for express-session (it reads the cookie itself); if both are used, the secrets must match.

**Q7. What is a signed cookie? Is it encrypted?**
Value + HMAC signature (`s:value.sig`) computed with a server secret. It detects tampering but the value is **readable** and **replayable**. It's not encryption.

**Q8. What are `resave` and `saveUninitialized`?**
`resave`: re-save a session to the store even if unmodified → keep `false` to avoid needless writes and race conditions. `saveUninitialized`: save brand-new, unmodified sessions → keep `false` to avoid storing a session and sending a cookie for every anonymous visitor (storage, privacy/consent).

**Q9. Why shouldn't you use the default MemoryStore in production?**
Leaks memory, lost on restart, not shared across instances. Use Redis/Mongo store.

**Q10. What is `res.locals`? Difference from `app.locals`?**
`res.locals`: per-request data available to templates rendered in that request (current user, flash). `app.locals`: app-wide constants. Precedence: render data > `res.locals` > `app.locals`.

**Q11. What is a flash message and why is it needed?**
A one-time message stored in the session and removed after being read, used to carry feedback across a redirect (PRG pattern), so refresh doesn't resubmit forms.

**Q12. Why redirect after POST?**
Prevents duplicate submissions on refresh/back; separates "do the action" from "show a page" (PRG pattern).

### 🟡 Intermediate

**Q13. Walk me through what happens when a user logs in with sessions.**
Browser POSTs credentials → server verifies (bcrypt compare) → `regenerate` new session ID → store `{userId}` in the session → `save` to the store → response `Set-Cookie: sid=s:<id>.<sig>; HttpOnly; ...` → browser sends the cookie on later requests → middleware verifies the signature, loads the session from the store → `req.session.user` available → `requireLogin` allows access.

**Q14. What is session fixation and how do you prevent it?**
Attacker plants a known session ID in the victim's browser; if the ID stays the same after login, the attacker shares the authenticated session. Prevent by **regenerating the session ID on login/privilege change**, using HttpOnly/Secure cookies, and not accepting session IDs from URLs.

**Q15. How do you protect against CSRF with cookie-based auth?**
`SameSite=Lax/Strict`; CSRF tokens (synchronizer or double-submit); check `Origin`/`Referer` on state-changing requests; use POST/PUT/DELETE, not GET, for changes; custom headers for APIs (forces CORS preflight).

**Q16. XSS vs CSRF?**
XSS injects script into your site (steals data, acts as the user; mitigated by output escaping, CSP, HttpOnly). CSRF tricks the user's browser into sending an authenticated request from another site (mitigated by SameSite, tokens). HttpOnly doesn't stop XSS from *performing actions*, only from *reading the cookie*.

**Q17. Sessions vs JWT: how do you choose?**
Sessions: easy revocation, small cookie, server control, need shared store. JWT: stateless, scales trivially, harder to revoke, bigger, payload visible. Many production systems use sessions for browsers and tokens for APIs/mobile.

**Q18. How do you scale sessions across multiple servers?**
Shared external store (Redis/Mongo) so any instance can read any session; or sticky sessions at the load balancer (fragile; breaks on instance failure); or stateless tokens. Add TTLs and connection resilience.

**Q19. How do you implement "remember me"?**
Default session: short/idle cookie. If checked, set a longer `cookie.maxAge` for that session (or a separate long-lived, rotating **remember token** stored hashed in DB). Rotate tokens on use and revoke on logout/password change.

**Q20. Idle timeout vs absolute timeout?**
Idle: expire after N minutes of inactivity (`rolling: true`). Absolute: force re-login after a max age from login regardless of activity (store `createdAt`, check in middleware). Sensitive apps use both.

**Q21. Why does `Secure` cookie not work behind my proxy?**
TLS terminates at the proxy; Node sees HTTP and won't set a `Secure` cookie. Set `app.set('trust proxy', 1)` so Express honors `X-Forwarded-Proto`.

**Q22. How would you log a user out of all devices?**
Store `userId` on each session document; on "logout all", delete all session docs with that `userId` (`sessions.deleteMany({ 'session.user.id': id })` with Mongo store) or maintain a Redis set per user of session IDs. This is something stateless JWT can't do easily.

**Q23. Why is a signed cookie not suitable for storing roles/permissions?**
It can't be revoked or updated before expiry, and values are visible. A demoted admin keeps the old signed cookie until it expires. Keep authorization server-side or re-check against DB.

### 🔴 Advanced / Senior-level

**Q24. Design a secure session system for 10M users.**
Redis cluster as session store with TTL; session ID = 128+ bits random from CSPRNG; cookie `__Host-sid; HttpOnly; Secure; SameSite=Lax`; regenerate on login and privilege change; sliding idle + absolute timeout; store only user id + minimal claims; per-user session index for "logout all" and device list; rate-limit & lockout on login; CSRF tokens; session-store failover (replicas), circuit-breaker (fail closed for auth); metrics/alerts on session creation anomalies; encrypt at rest if sensitive; secret rotation via array.

**Q25. What race conditions exist with sessions?**
Concurrent requests read the same session, modify different fields, and the last write overwrites the other (last-write-wins). Mitigate: `resave: false`, keep sessions small/rarely written, use atomic operations in the store for counters (Redis `INCR`) instead of read-modify-write in the session, or move mutable state out of the session.

**Q26. Why `req.session.save()` before `res.redirect()`?**
express-session persists at response end, but with async stores the redirect response may reach the browser and trigger the next request before the write finishes → the next request loads stale state. Explicit `save` waits for the store.

**Q27. How would you migrate from sessions to JWT (or vice versa) with zero downtime?**
Support both in an auth middleware (check session cookie, else bearer token), issue the new credential type at login while still honoring old sessions until they expire, monitor traffic split, then remove the old path. Plan token revocation strategy (denylist or short expiry + refresh rotation) before moving away from sessions.

**Q28. What's the impact of browsers restricting third-party cookies?**
Cross-site embedded auth, SSO via iframes, and analytics based on third-party cookies break. Prefer first-party cookies (same site), redirects-based flows (OAuth/OIDC), `SameSite=None; Secure; Partitioned` only where truly needed, and put API and frontend under the same registrable domain.

**Q29. Cookie `Domain` attribute: security implication?**
Setting `Domain=example.com` makes the cookie visible to **all subdomains** (including a compromised/abandoned `blog.example.com`). Omitting `Domain` (host-only) and using the `__Host-` prefix limits exposure.

**Q30. What's wrong with `res.cookie('userId', user.id)` for auth?**
Unsigned & user-editable → anyone can set `userId=someoneElse` (broken authentication/IDOR). Even signed, it can't be revoked and is replayable. Use a random session ID bound to server state.

---

## 18. Practice Tasks

1. ⭐ **Cookie playground:** build `/set-theme/:theme`, `/clear-theme`, a visit counter using a **plain** cookie, then switch it to a **signed** cookie, and demonstrate tampering with `curl`. Write down what the browser sees.
2. ⭐ **Session login app:** rebuild section 10 *without looking*. Verify sessions persist across server restarts (MongoStore) and appear in Mongo.
3. ⭐ **Flash:** implement success + failure partials. Add `info` and `warning`. Then **replace `connect-flash` with your own 12-line version** and confirm tests still pass.
4. **Security drill:** (a) comment out `regenerate` and demonstrate session fixation with two browsers/curl; (b) set `httpOnly:false` and read the cookie in the console; (c) set `resave:true` and make two parallel requests to see overwrites.
5. **Idle + absolute timeouts:** `rolling:true` with 1-minute maxAge to watch idle logout; add absolute max age of 5 minutes.
6. **Remember me + "logout everywhere":** store `userId` in session docs; add a `/logout-all` that deletes all of a user's sessions.
7. **Rate-limit login** (reuse your limiter from [[MERN - Middlewares Masterclass]]) and flash "Too many attempts, try again later".
8. **SPA version:** convert the app to a JSON API + React client with `/auth/me`, `withCredentials`, and toasts. Test cross-origin cookie behavior in dev and via Vite proxy.
9. **Mini session middleware:** implement section 16 from scratch, then add `regenerate`, `destroy`, and cleanup of expired sessions.
10. **Supertest suite** with `request.agent` covering: blocked route + flash once, login success, logout, tampered cookie → treated as anonymous.

---

## Cheat Sheet

```text
STATE      HTTP is stateless → carry state via cookies / sessions / tokens

COOKIE     Set-Cookie (server→browser) · Cookie (browser→server)
           HttpOnly=no JS access (XSS) · Secure=HTTPS only · SameSite=CSRF
           res.cookie(name, val, {maxAge(ms), httpOnly, secure, sameSite, signed, path, domain})
           res.clearCookie(name, {same path/domain})

PARSER     app.use(cookieParser(secret))
           req.cookies (plain) · req.signedCookies (verified; false = tampered)
           signed = value + HMAC → tamper-proof, NOT secret, NOT revocable

SESSION    cookie holds ONLY a signed random ID · data lives in a store
           session({ name, secret, resave:false, saveUninitialized:false,
                     rolling, store: MongoStore/Redis,
                     cookie:{httpOnly:true, secure:isProd, sameSite:'lax', maxAge} })
           req.session.x = ... · .regenerate() on login · .save() before redirect · .destroy() on logout
           MemoryStore = dev only · behind proxy → app.set('trust proxy', 1)

LOCALS     res.locals.x → available in every template this request
           app.locals → app-wide · precedence: render data > res.locals > app.locals

FLASH      app.use(session()); app.use(flash());
           req.flash('error', msg|[msgs])   → set (for NEXT request)
           req.flash('error')               → get ARRAY + clear
           req.flash()                      → get all + clear
           PRG: POST → flash → redirect → GET shows once
           <%= msg %> escapes (use for data) · <%- include() %> raw (use for partials)
           use locals.success in partials to avoid ReferenceError

ORDER      static → body parser → session → flash → setLocals → routes → 404 → errorHandler

SECURITY   regenerate on login · HttpOnly+Secure+SameSite · random secret + rotation
           persistent store · minimal session data · POST logout · escape output · rate-limit login
```

> [!quote] Mentor's note
> The question that separates good from great candidates isn't *"how do you configure express-session?"* but *"what attack does each option defend against, and what breaks if you remove it?"*. Practice answering every setting in this note in that form: **HttpOnly → XSS theft; Secure → sniffing; SameSite → CSRF; regenerate → fixation; resave:false → write races; trust proxy → secure cookies behind TLS termination; MemoryStore → leaks & no scaling.**
> Then build Task 2 and Task 4 from memory. Come back with your code and I'll review it like an interviewer.

*Next suggested topics: [[JWT Authentication]] (access/refresh tokens, rotation, storing tokens safely) → CORS & CSRF deep dive → [[Node Event Loop]] → MongoDB indexing and aggregation.*

#mern #express #cookies #sessions #flash #auth #interview
