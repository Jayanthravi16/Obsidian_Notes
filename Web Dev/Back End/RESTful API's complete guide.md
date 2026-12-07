# RESTful APIs — Complete Guide (From Scratch, With Interview Prep)

Everything you need to go from "what is REST" to building a full RESTful resource with all 7 conventional routes, in Express — with the reasoning behind every convention, not just the code.

---

## 1. What is REST?

**REST** = **RE**presentational **S**tate **T**ransfer. It's not a protocol or a library — it's an **architectural style** (a set of conventions) for designing APIs, originally described by Roy Fielding in his 2000 doctoral dissertation.

A REST API lets clients (browsers, mobile apps, other servers) interact with **resources** (users, posts, products — any "noun" in your system) using standard HTTP methods, where the URL identifies *what* you're acting on and the HTTP method identifies *what action* you're taking.

### The 6 guiding principles (constraints) of REST

1. **Client-Server separation** — the frontend (client) and backend (server) are independent; either can change without breaking the other, as long as the interface (API contract) stays the same.
2. **Statelessness** — the server stores **no session/context** between requests. Every request must carry all the information needed to process it (e.g. an auth token), rather than relying on the server "remembering" you from a previous request.
3. **Cacheability** — responses should explicitly indicate whether they can be cached, to improve performance and scalability.
4. **Uniform interface** — the single biggest practical rule: resources are identified by URLs, and manipulated using a fixed, small set of standard HTTP methods (GET, POST, PUT/PATCH, DELETE). This is what "RESTful routing" (the topic of this whole guide) is really about.
5. **Layered system** — clients don't need to know whether they're talking directly to the server or through intermediaries (load balancers, proxies, caches) — the interface behaves the same either way.
6. **Code on demand** *(optional)* — a server can optionally send executable code (like JS) to extend client functionality. Rarely emphasized in typical API discussions.

### Interview points
- **Q: Is REST a protocol?** No — it's an architectural style/set of conventions built **on top of** HTTP; HTTP is the actual protocol.
- **Q: What does "stateless" really mean in practice?** The server doesn't keep track of "who you are" between requests in server memory — every request must be self-contained (e.g. include a token/cookie that identifies the user), rather than relying on server-side session state tied to a specific connection. (Note: using cookies/JWTs for auth is still considered "stateless" in the REST sense as long as the server doesn't need to remember prior requests to interpret the current one — the *token itself* carries the needed context.)
- **Q: What makes an API "RESTful" vs. just "an API that uses HTTP"?** Following the uniform interface convention — meaningful resource-based URLs + correct HTTP verbs for actions — rather than, say, using only POST for everything with an "action" field in the body (which is technically an API, but not RESTful).

---

## 2. CRUD Operations — the foundation of every resource

**CRUD** = **C**reate, **R**ead, **U**pdate, **D**elete — the four fundamental operations you can perform on any piece of data. REST maps each of these onto a specific HTTP method:

| CRUD operation | HTTP Method     | Example URL                      | Meaning                                  |
| -------------- | --------------- | -------------------------------- | ---------------------------------------- |
| **C**reate     | `POST`          | `POST /posts`                    | Create a new post                        |
| **R**ead       | `GET`           | `GET /posts` or `GET /posts/:id` | List all posts, or get one specific post |
| **U**pdate     | `PUT` / `PATCH` | `PUT /posts/:id`                 | Update an existing post                  |
| **D**elete     | `DELETE`        | `DELETE /posts/:id`              | Delete a specific post                   |

### `PUT` vs `PATCH` — a common interview distinction
- **`PUT`** — replaces the **entire** resource. Conventionally, you send the full object; any field you omit is assumed to be cleared/reset.
- **`PATCH`** — updates **only** the fields you send; everything else on the resource stays unchanged.

In practice, many simple apps (and this guide, matching typical beginner-project conventions) use `PUT` for "edit this resource" even when only sending changed fields — but in a strict REST design, `PATCH` is technically the more correct verb for partial updates.

### Interview point
Q: *Why does REST bother mapping CRUD to specific HTTP verbs instead of just using GET/POST for everything?* Because it makes the API **predictable and semantic** — any developer (or automated tool) can infer the *intent* of a request just from its method + URL, without reading documentation for every single endpoint. It also lets HTTP-level tooling (caches, browsers, proxies) behave correctly — e.g., browsers know GET is safe to prefetch/cache, but POST/PUT/DELETE are not.

---

## 3. The 7 RESTful Routes (the "index/new/create/show/edit/update/destroy" convention)

This is the **exact** pattern used by frameworks like Ruby on Rails (which popularized it) and commonly taught in Express courses. For a resource called `posts`, here are all 7 conventional routes:

| # | Purpose | Method | Path | What it does |
|---|---|---|---|---|
| 1 | **Index** | GET | `/posts` | Show a list of all posts |
| 2 | **New** | GET | `/posts/new` | Show the **form** to create a new post |
| 3 | **Create** | POST | `/posts` | Actually create the post (form submits here) |
| 4 | **Show** | GET | `/posts/:id` | Show one specific post in detail |
| 5 | **Edit** | GET | `/posts/:id/edit` | Show the **form** to edit an existing post |
| 6 | **Update** | PUT/PATCH | `/posts/:id` | Actually save the edited post |
| 7 | **Destroy** | DELETE | `/posts/:id` | Delete the post |

Notice the pattern: **New** and **Edit** are GET routes that show HTML forms (for humans using a browser); **Create** and **Update** are the routes those forms *submit to*, which actually perform the mutation. This separation — "show me a form" vs. "process the form" — is fundamental to how server-rendered RESTful apps work, and is a frequent point of confusion for beginners.

### Interview point
Q: *Why do you need both `/posts/new` (GET) and `/posts` (POST) — aren't they redundant?* No — they serve completely different purposes despite similar paths. `/posts/new` **renders an empty HTML form** for the browser to display. `/posts` (POST) is where that form's data actually gets **submitted and saved**. Confusing "the page that shows a form" with "the endpoint that processes the form" is one of the most common beginner mistakes in RESTful routing.

---

## 4. Setting up the project

```bash
mkdir restful-posts && cd restful-posts
npm init -y
npm install express ejs method-override uuid
```

- `express` — the framework itself.
- `ejs` — templating engine, to render the New/Edit/Show/Index HTML pages.
- `method-override` — lets HTML forms (which only natively support GET and POST) *simulate* PUT/PATCH/DELETE requests — explained fully in section 8.
- `uuid` — generates unique IDs for each resource — explained fully in section 6.

```js
// index.js
const express = require("express");
const app = express();
const path = require("path");
const methodOverride = require("method-override");
const { v4: uuidv4 } = require("uuid");

app.set("view engine", "ejs");
app.set("views", path.join(__dirname, "views"));
app.use(express.urlencoded({ extended: true })); // to parse form submissions into req.body
app.use(methodOverride("_method"));               // to support PUT/PATCH/DELETE from HTML forms

let posts = [
  { id: uuidv4(), title: "First Post", content: "This is my first post" },
  { id: uuidv4(), title: "Second Post", content: "Learning REST APIs" }
];

const port = 8080;
app.listen(port, () => console.log(`Listening on port ${port}`));
```

We're using an in-memory array (`posts`) instead of a real database purely so the CRUD logic itself is the focus — in a real app, every array operation below (`.find`, `.push`, `.filter`) would instead be a database query (e.g., Mongoose's `.findById()`, `.create()`, `.findByIdAndDelete()`).

---

## 5. Route 1 — Index (`GET /posts`)

```js
app.get("/posts", (req, res) => {
  res.render("index.ejs", { posts });
});
```

```html
<!-- views/index.ejs -->
<h1>All Posts</h1>
<a href="/posts/new">Create New Post</a>
<ul>
  <% for (let post of posts) { %>
    <li>
      <a href="/posts/<%= post.id %>"><%= post.title %></a>
    </li>
  <% } %>
</ul>
```

The Index route lists all resources and typically links each one to its Show page, plus a link to the New form.

**Interview point:** Q: *Why is Index almost always the "root" of a resource (`/posts`) rather than something like `/posts/all` or `/posts/list`?* Because in REST, the plural resource name itself represents "the collection" — `GET` on the collection URL naturally means "list everything in it." Adding extra words like `/all` or `/list` breaks the uniform interface convention and makes the API less predictable.

---

## 6. Creating IDs — What is a UUID and why use one?

Before looking at New/Create, you need to understand **how each resource gets a unique identifier**, since every other route (`Show`, `Edit`, `Update`, `Destroy`) depends on looking a resource up **by its ID**.

### What is a UUID?

**UUID** = **U**niversally **U**nique **ID**entifier — a 128-bit value, almost always represented as a 36-character string like:

```
110ec58a-a0f2-4ac4-8393-c866d813b8d1
```

It's generated using an algorithm (commonly UUID v4, which is based on random numbers) that makes **collisions astronomically unlikely** — even without any central coordinating authority, two independently generated UUIDs are, for all practical purposes, guaranteed to never be the same.

```js
const { v4: uuidv4 } = require("uuid");

const id = uuidv4();
console.log(id); // e.g. "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
```

### Why not just use auto-incrementing numbers (`1, 2, 3, ...`)?

| Auto-increment IDs | UUIDs |
|---|---|
| Simple, human-readable | Longer, not human-friendly to read/type |
| **Predictable** — an attacker can guess `id=5` exists if `id=4` does, enabling **ID enumeration attacks** (e.g., scraping every user's data by incrementing) | **Not guessable** — knowing one UUID gives you zero information about any other resource's ID |
| Requires a central counter (easy with SQL auto-increment, harder in distributed/NoSQL systems) | Can be generated **independently, anywhere** — client-side, multiple servers simultaneously — with no coordination and no risk of collision |
| Reveals scale/growth rate of your data (competitors can infer "how many users you have" from ID values) | Reveals nothing about your data's scale |
| Natural in traditional relational databases | Very natural in NoSQL databases (like MongoDB, which itself uses a UUID-like `ObjectId`) and distributed systems |

### Using UUIDs in our resource

```js
let posts = [
  { id: uuidv4(), title: "First Post", content: "This is my first post" }
];

// When creating a new one:
app.post("/posts", (req, res) => {
  const { title, content } = req.body;
  const id = uuidv4(); // generate a fresh, unique ID for this new post
  posts.push({ id, title, content });
  res.redirect("/posts");
});
```

### Interview points
- **Q: Are UUIDs guaranteed to be unique?** Not mathematically "guaranteed" in an absolute sense, but the probability of collision with UUID v4 (random-based) is so astronomically small (needing ~2.71 quintillion UUIDs generated to have a 50% chance of *any* collision) that it's treated as unique for all practical engineering purposes.
- **Q: What's the main real-world security reason to prefer UUIDs over sequential IDs in a public API?** Preventing **ID enumeration / scraping attacks** — if IDs are sequential, an attacker (or scraper) can simply iterate `id=1, 2, 3, ...n` and pull every single resource in your system, even ones they weren't explicitly given a link to. UUIDs make each ID individually unguessable.
- **Q: What's the trade-off of UUIDs vs. auto-increment?** UUIDs are larger (16 bytes vs. 4/8 bytes for an integer), which very slightly increases storage/index size and can marginally affect database indexing performance at very large scale — a real but usually acceptable trade-off for the security/distribution benefits.
- **Q: Does MongoDB use UUIDs?** Not exactly — MongoDB auto-generates its own `_id` field using `ObjectId`, a different 12-byte format that encodes a timestamp + machine identifier + counter, achieving similar "no central coordination needed" uniqueness with additional embedded metadata (like creation time).

---

## 7. Route 2 — New (`GET /posts/new`)

```js
app.get("/posts/new", (req, res) => {
  res.render("new.ejs");
});
```

```html
<!-- views/new.ejs -->
<h1>Create a New Post</h1>
<form action="/posts" method="POST">
  <label>Title:</label>
  <input type="text" name="title" required>
  <label>Content:</label>
  <textarea name="content" required></textarea>
  <button type="submit">Create Post</button>
</form>
```

This route's **only** job is to render an empty HTML form. It does **not** touch any data — no reading, no writing.

### The critical ordering rule: `/posts/new` must be declared *before* `/posts/:id`

```js
// ✅ CORRECT ORDER
app.get("/posts/new", (req, res) => res.render("new.ejs"));
app.get("/posts/:id", (req, res) => { /* show route */ });
```

```js
// ❌ WRONG ORDER — will break!
app.get("/posts/:id", (req, res) => { /* show route */ });
app.get("/posts/new", (req, res) => res.render("new.ejs")); // never reached!
```

If `/posts/:id` is declared first, a request to `/posts/new` matches it **first** (since Express walks routes top-down and `:id` is a wildcard that happily captures the literal string `"new"`), setting `req.params.id = "new"` — then your Show route tries to look up a post with `id === "new"`, fails, and you get an error page instead of your creation form. This is the exact same static-vs-dynamic ordering issue covered in earlier lessons, now showing up in a very real, very common RESTful-routing bug.

### Interview point
Q: *This is a very common interview "spot the bug" question — what happens if `/posts/:id` is registered above `/posts/new`?* `/posts/new` never gets reached, because Express matches routes top-down and the dynamic `:id` segment greedily matches the literal path segment `"new"` first. **Rule: always declare more specific/static routes before more generic/dynamic ones at the same nesting level.**

---

## 8. Route 3 — Create (`POST /posts`)

```js
app.post("/posts", (req, res) => {
  const { title, content } = req.body;
  const id = uuidv4();
  posts.push({ id, title, content });
  res.redirect("/posts"); // <-- redirect after creating
});
```

### Why `res.redirect()` instead of `res.render()` here?

This is one of the most important REST-related patterns to understand: **after a state-changing operation (POST/PUT/PATCH/DELETE), you redirect the browser to a GET route, rather than rendering a page directly.**

```js
res.redirect("/posts"); // sends an HTTP 302 response with a Location header
```

This triggers the browser to make a **brand-new GET request** to `/posts`, which then re-renders the Index page with the updated data.

### Why this matters — the "double form submission" problem

If instead you did `res.render("index.ejs", { posts })` directly inside the POST handler (without redirecting), the browser's current URL/history entry would still say you're "at" the POST request. If the user then hits **refresh**, most browsers will prompt "Resubmit form?" — and if they confirm, **the exact same POST request fires again**, creating a duplicate resource. This is a classic, real, historically well-known bug called the **"double submission" / "resubmission" problem**.

Redirecting avoids this entirely: after `res.redirect("/posts")`, the browser's address bar and history now show a **GET** request to `/posts` — refreshing simply re-fetches the list (a safe, idempotent GET), never resubmitting the original creation.

This is sometimes called the **POST-Redirect-GET (PRG) pattern**, and it's a foundational, industry-standard practice for any server-rendered form-based app.

### Interview points
- **Q: What HTTP status code does `res.redirect()` send by default?** `302 Found` (temporary redirect) — Express's default. You can specify others (`res.redirect(301, "/posts")` for a permanent redirect) when semantically appropriate.
- **Q: What is the POST-Redirect-GET pattern, and why does it matter?** After a state-changing POST/PUT/DELETE, redirect the client to a GET endpoint instead of rendering a response directly — this prevents accidental duplicate submissions if the user refreshes the resulting page, since the browser's most recent request in history becomes the safe, idempotent GET rather than the original mutating POST.
- **Q: Is this pattern relevant for JSON APIs (not server-rendered HTML)?** Less directly — a JSON API client (a JS frontend using `fetch`) typically handles "what to do after a successful POST" itself in JS (e.g., updating local state, or making its own follow-up GET request) rather than relying on an HTTP redirect, since there's no browser page/history involved in the same way. PRG is specifically a server-rendered-HTML-app pattern.

---

## 9. Route 4 — Show (`GET /posts/:id`)

```js
app.get("/posts/:id", (req, res) => {
  const { id } = req.params;
  const post = posts.find(p => p.id === id);
  if (!post) {
    return res.status(404).send("Post not found");
  }
  res.render("show.ejs", { post });
});
```

```html
<!-- views/show.ejs -->
<h1><%= post.title %></h1>
<p><%= post.content %></p>
<a href="/posts/<%= post.id %>/edit">Edit</a>

<form action="/posts/<%= post.id %>?_method=DELETE" method="POST">
  <button type="submit">Delete</button>
</form>

<a href="/posts">Back to all posts</a>
```

- `posts.find(p => p.id === id)` — since we're using string UUIDs (not numbers), a straightforward `===` comparison works correctly here (contrast this with numeric IDs from `req.params`, which always arrive as strings and need explicit conversion before comparing to a number).
- Notice the **early return** on 404 (`return res.status(404).send(...)`) — this is the exact same `ERR_HTTP_HEADERS_SENT`-avoidance pattern covered earlier: without the `return`, execution would continue to `res.render("show.ejs", { post })` with `post` being `undefined`, crashing the render.

### Interview point
Q: *What should a Show route do if the `:id` doesn't match anything?* Return an explicit, appropriate error response (typically `404 Not Found`) rather than letting the code crash on `undefined` data — and always with an early `return` to prevent a second response attempt further down the function.

---

## 10. Route 5 — Edit (`GET /posts/:id/edit`)

```js
app.get("/posts/:id/edit", (req, res) => {
  const { id } = req.params;
  const post = posts.find(p => p.id === id);
  if (!post) {
    return res.status(404).send("Post not found");
  }
  res.render("edit.ejs", { post });
});
```

```html
<!-- views/edit.ejs -->
<h1>Edit Post</h1>
<form action="/posts/<%= post.id %>?_method=PUT" method="POST">
  <label>Title:</label>
  <input type="text" name="title" value="<%= post.title %>" required>
  <label>Content:</label>
  <textarea name="content" required><%= post.content %></textarea>
  <button type="submit">Update Post</button>
</form>
```

Just like `New`, the Edit route's only job is to render a **form** — pre-filled with the existing resource's current values — so the user can modify and resubmit it. It never itself modifies data.

### Note the URL structure and the ordering trap again
`/posts/:id/edit` sits **between** `/posts/:id` (Show) and could similarly conflict with other dynamic routes if misordered — always keep this in mind as you add more nested routes to a resource.

### `?_method=PUT` — what is this and why is it here?

This is `method-override` in action, and deserves its own full explanation:

## 11. `method-override` — why HTML forms can't natively send PUT/DELETE

**The core problem:** HTML `<form>` elements only support `method="GET"` and `method="POST"` — that's a fundamental limitation of the HTML spec itself, not Express. There is no `method="PUT"` or `method="DELETE"` you can put on a form and have it work.

But RESTful conventions want you to use `PUT`/`PATCH` for Update and `DELETE` for Destroy. So how do server-rendered apps (without heavy client-side JS) achieve this?

**The solution:** the `method-override` middleware lets you *fake* the HTTP method using a query parameter, while the actual underlying request is still a POST.

```js
const methodOverride = require("method-override");
app.use(methodOverride("_method"));
```

```html
<form action="/posts/123?_method=PUT" method="POST">
```

What happens:
1. The browser sends a real `POST` request to `/posts/123?_method=PUT`.
2. The `method-override` middleware intercepts the request, sees the `_method` query parameter is `PUT`, and **overwrites `req.method` from `"POST"` to `"PUT"`** before your routes ever see it.
3. Express's router then matches this against your `app.put("/posts/:id", ...)` route, exactly as if the browser had genuinely sent a PUT request.

```js
app.put("/posts/:id", (req, res) => {
  const { id } = req.params;
  const post = posts.find(p => p.id === id);
  if (!post) return res.status(404).send("Post not found");

  post.title = req.body.title;
  post.content = req.body.content;

  res.redirect(`/posts/${id}`); // PRG pattern again: redirect after mutation
});
```

### Interview points
- **Q: Why can't HTML forms send PUT/DELETE natively?** It's a limitation baked into the HTML specification itself — `<form method="...">` only recognizes `GET` and `POST` as valid values; any other value is silently treated as `GET` by browsers.
- **Q: What does `method-override` actually do, mechanically?** It's Express middleware that inspects an incoming request (by default, looking at a query string parameter, though it can also check headers or the request body depending on configuration) for an override value, and if present, **replaces `req.method`** with that value before your route-matching logic runs — making the request indistinguishable from a "real" PUT/DELETE/PATCH request from the router's perspective.
- **Q: Is the actual HTTP method sent over the wire really PUT?** No — the wire-level request is still genuinely `POST`; only Express's internal understanding of `req.method` changes, purely for the purpose of routing it to the correct handler in your code. Tools like browser dev tools' Network tab will still show `POST` as the real method.
- **Q: Is there an alternative to `method-override`?** Yes — a frontend JS app (using `fetch`/`axios`, not a plain HTML form) can send a genuinely real `PUT`/`DELETE` request directly, no override needed, since JS's `fetch` API supports any HTTP method natively. `method-override` is specifically a workaround for **plain HTML forms without JavaScript**.

---

## 12. Route 6 — Update (`PUT /posts/:id`)

Already shown above in the `method-override` explanation — here it is again for completeness, isolated:

```js
app.put("/posts/:id", (req, res) => {
  const { id } = req.params;
  const post = posts.find(p => p.id === id);
  if (!post) return res.status(404).send("Post not found");

  post.title = req.body.title;
  post.content = req.body.content;

  res.redirect(`/posts/${id}`);
});
```

- Note this **mutates the existing object in place** (`post.title = ...`) rather than creating a new one — since `post` is a reference to the actual object living inside the `posts` array, this correctly updates it in memory. (In a real database-backed app, this would instead be something like `Post.findByIdAndUpdate(id, { title, content })`.)
- Redirects to the Show page (`/posts/:id`) rather than the Index — a common, sensible choice: after editing something, you usually want to see the result of your edit specifically, not just the general list.

### Interview point
Q: *If this used PATCH instead of PUT, would anything change in this specific code?* Functionally, no — since this example always sends both `title` and `content` from the edit form regardless. The distinction between PUT and PATCH only becomes practically meaningful when a client might send **only some fields**, in which case a true PATCH implementation should merge with existing data (`post.title = req.body.title ?? post.title`) rather than overwrite blindly.

---

## 13. Route 7 — Destroy (`DELETE /posts/:id`)

```js
app.delete("/posts/:id", (req, res) => {
  const { id } = req.params;
  posts = posts.filter(p => p.id !== id);
  res.redirect("/posts");
});
```

- `Array.prototype.filter()` returns a **new array** containing every post *except* the one matching `id` — a clean, immutable way to "remove" an item without directly mutating the original array via `.splice()`.
- Since `posts` was declared with `let` (not `const`), reassigning it here (`posts = posts.filter(...)`) is valid.
- Redirects to Index (`/posts`) after deletion, since the specific post being viewed no longer exists — redirecting to its own Show page would now 404.

The corresponding form (already shown in section 9's `show.ejs`) uses the same `method-override` trick:

```html
<form action="/posts/<%= post.id %>?_method=DELETE" method="POST">
  <button type="submit">Delete</button>
</form>
```

### Interview points
- **Q: Why use `.filter()` instead of `.splice()` here?** `.filter()` is non-mutating (returns a new array, doesn't touch the original in place), which is generally considered safer/more predictable — especially relevant in contexts where other code might hold a reference to the original array. `.splice()` mutates in place and requires knowing the item's numeric *index* (not just its `id`), requiring an extra `findIndex()` step first.
- **Q: Should DELETE be idempotent?** Yes, by REST convention — calling `DELETE /posts/123` a second time (after it's already deleted) should ideally still return a "success-ish"/no-op response (or a `404`, explicitly telling the client it's already gone) rather than crashing — the *end state* (post 123 no longer exists) is the same no matter how many times you call it.

---

## 14. Putting all 7 routes together (full file)

```js
const express = require("express");
const app = express();
const path = require("path");
const methodOverride = require("method-override");
const { v4: uuidv4 } = require("uuid");

app.set("view engine", "ejs");
app.set("views", path.join(__dirname, "views"));
app.use(express.urlencoded({ extended: true }));
app.use(methodOverride("_method"));

let posts = [
  { id: uuidv4(), title: "First Post", content: "This is my first post" },
  { id: uuidv4(), title: "Second Post", content: "Learning REST APIs" }
];

// 1. INDEX
app.get("/posts", (req, res) => {
  res.render("index.ejs", { posts });
});

// 2. NEW  (must come before "/posts/:id")
app.get("/posts/new", (req, res) => {
  res.render("new.ejs");
});

// 3. CREATE
app.post("/posts", (req, res) => {
  const { title, content } = req.body;
  const id = uuidv4();
  posts.push({ id, title, content });
  res.redirect("/posts");
});

// 4. SHOW
app.get("/posts/:id", (req, res) => {
  const post = posts.find(p => p.id === req.params.id);
  if (!post) return res.status(404).send("Post not found");
  res.render("show.ejs", { post });
});

// 5. EDIT
app.get("/posts/:id/edit", (req, res) => {
  const post = posts.find(p => p.id === req.params.id);
  if (!post) return res.status(404).send("Post not found");
  res.render("edit.ejs", { post });
});

// 6. UPDATE
app.put("/posts/:id", (req, res) => {
  const post = posts.find(p => p.id === req.params.id);
  if (!post) return res.status(404).send("Post not found");
  post.title = req.body.title;
  post.content = req.body.content;
  res.redirect(`/posts/${post.id}`);
});

// 7. DESTROY
app.delete("/posts/:id", (req, res) => {
  posts = posts.filter(p => p.id !== req.params.id);
  res.redirect("/posts");
});

app.listen(8080, () => console.log("Listening on port 8080"));
```

---

## 15. Building this as a JSON REST API instead (for a frontend/mobile client)

Everything above assumed a server-rendered HTML app (forms, EJS pages). If you're building an API for a separate frontend (React app, mobile app) instead, the same 7-route pattern collapses to **5 endpoints** — since "New" and "Edit" (which only exist to render HTML forms) aren't needed; the frontend renders its own forms and just calls the API directly with the real HTTP method:

```js
app.use(express.json()); // JSON body parsing instead of urlencoded

// INDEX
app.get("/api/posts", (req, res) => res.json(posts));

// CREATE
app.post("/api/posts", (req, res) => {
  const { title, content } = req.body;
  const post = { id: uuidv4(), title, content };
  posts.push(post);
  res.status(201).json(post); // 201 Created, and return the created resource
});

// SHOW
app.get("/api/posts/:id", (req, res) => {
  const post = posts.find(p => p.id === req.params.id);
  if (!post) return res.status(404).json({ error: "Post not found" });
  res.json(post);
});

// UPDATE
app.put("/api/posts/:id", (req, res) => {
  const post = posts.find(p => p.id === req.params.id);
  if (!post) return res.status(404).json({ error: "Post not found" });
  post.title = req.body.title;
  post.content = req.body.content;
  res.json(post);
});

// DESTROY
app.delete("/api/posts/:id", (req, res) => {
  posts = posts.filter(p => p.id !== req.params.id);
  res.status(204).send(); // 204 No Content — success, nothing to return
});
```

Key differences from the HTML version:
- No `res.redirect()` — a JSON API returns data directly; the *client* (frontend JS) decides what to do next (update its own UI state, navigate, etc.).
- No `method-override` needed — `fetch`/`axios` can send real `PUT`/`DELETE` requests directly; there's no HTML form limitation to work around.
- Correct status codes matter a lot more here, since there's no visual page to communicate success/failure — `201` for created, `204` for successful-delete-with-no-body, `404` for not found, etc.

### Interview point
Q: *Why does a JSON REST API typically have only 5 routes per resource instead of 7?* Because **New** and **Edit** exist purely to serve an HTML *form* to a browser — a pure JSON API has no HTML pages at all; the client (a separate frontend app) is responsible for rendering its own forms/UI and simply calls Create/Update directly with the final data, so those two "form-rendering" routes have no equivalent.

---

## 16. HTTP Status Codes — the ones you actually need for REST APIs

| Code | Meaning | When to use it |
|---|---|---|
| `200 OK` | Success | Default success response (GET, successful PUT with a body) |
| `201 Created` | Success, resource created | After a successful POST that creates something new |
| `204 No Content` | Success, nothing to return | After a successful DELETE (or PUT with no response body) |
| `301 / 302` | Redirect | Redirecting a browser (PRG pattern, or moved resources) |
| `400 Bad Request` | Client sent malformed/invalid data | Missing required field, invalid format |
| `401 Unauthorized` | Not authenticated | Missing/invalid auth credentials |
| `403 Forbidden` | Authenticated but not allowed | Logged in, but lacks permission for this action |
| `404 Not Found` | Resource doesn't exist | Wrong `:id`, wrong route entirely |
| `500 Internal Server Error` | Something broke on the server | Unhandled exceptions, bugs |

**Interview point:** Q: *What's the difference between 401 and 403?* `401` means the server doesn't know who you are (no/invalid credentials) — "please log in." `403` means the server knows exactly who you are, but you're not allowed to do this specific thing — "you're logged in, but this isn't for you." A very common, very real interview question.

---

## 17. Full RESTful route table (reference/cheat sheet)

| # | Name | Method | Path | Renders/Returns |
|---|---|---|---|---|
| 1 | Index | GET | `/posts` | List of all posts |
| 2 | New | GET | `/posts/new` | Form to create a post |
| 3 | Create | POST | `/posts` | Redirect to Index (or 201 + resource for JSON) |
| 4 | Show | GET | `/posts/:id` | One specific post |
| 5 | Edit | GET | `/posts/:id/edit` | Form to edit a post |
| 6 | Update | PUT/PATCH | `/posts/:id` | Redirect to Show (or updated resource for JSON) |
| 7 | Destroy | DELETE | `/posts/:id` | Redirect to Index (or 204 for JSON) |

---

## 18. Consolidated interview cheat sheet (everything in this guide)

- **REST is an architectural style, not a protocol** — a set of conventions (uniform interface, statelessness, client-server separation) built on top of HTTP.
- **CRUD maps to HTTP verbs**: Create → POST, Read → GET, Update → PUT/PATCH, Delete → DELETE.
- **PUT replaces the whole resource; PATCH updates part of it** — a subtle but real distinction many beginner projects blur.
- **The 7 RESTful routes** exist specifically for server-rendered apps with HTML forms: Index/New/Create/Show/Edit/Update/Destroy. A pure JSON API only needs 5 (no New/Edit, since there's no server-rendered form to show).
- **Static routes before dynamic routes** — `/posts/new` must be declared before `/posts/:id`, or the dynamic route will swallow it (classic "spot the bug" question).
- **UUIDs prevent ID enumeration attacks** and require no central coordination to stay unique, unlike auto-incrementing integers — critical for public-facing resource IDs.
- **The POST-Redirect-GET (PRG) pattern** prevents duplicate form resubmission on refresh — always redirect after a state-changing POST/PUT/DELETE in a server-rendered app.
- **`method-override` fakes PUT/PATCH/DELETE for HTML forms**, which natively only support GET/POST — the real wire-level request is still POST; only `req.method` is rewritten internally by the middleware before routing.
- **Always guard against missing resources** (`if (!post) return res.status(404)...`) with an explicit early `return`, to avoid both a confusing crash and the `ERR_HTTP_HEADERS_SENT` double-response bug.
- **Know your status codes**: 200/201/204 for success variants, 400/401/403/404 for client errors, 500 for server errors — and specifically the 401-vs-403 distinction, a favorite interview question.
- **Idempotency matters for DELETE and PUT** — calling either multiple times should leave the system in the same end state, unlike POST/Create, which is expected to create a new resource every time it's called.

---

### Suggested practice
1. Convert the `posts` array-based version into a real MongoDB-backed app using Mongoose — every `.find()`/`.push()`/`.filter()` call maps almost 1:1 onto `.findById()`/`.create()`/`.findByIdAndDelete()`.
2. Deliberately reorder `/posts/:id` above `/posts/new` and confirm the bug, then fix it — cements the routing-order lesson permanently.
3. Add proper input validation (e.g., reject an empty `title`) and return a `400` with a helpful message for the JSON API version.
4. Add authentication/authorization and practice returning the correct `401` vs `403` depending on the scenario.
