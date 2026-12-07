# Express + EJS Mini Project — Full Code Walkthrough (Interview Edition)

This breaks down your actual project — an "Instagram profile" viewer built with Express + EJS — line by line, function by function, plus the interview angle for each piece.

---

## 1. `index.js` — top to bottom

```js
const express = require("express");
const app = express();
const path = require("path");
const port = 8080;
```

- `require("express")` loads the Express factory function; `express()` instantiates your application object (callable request handler + all the `.get/.use/.set/.listen` methods attached to its prototype).
- `require("path")` loads Node's **built-in** `path` module — used purely to build absolute, OS-safe file paths (so the app works identically on Windows/Mac/Linux, where slash direction/format differs).
- `port = 8080` is just a JS variable holding the number your server will bind to. Nothing special — could be any free port.

**Interview point:** Why use `path.join()` instead of just concatenating strings like `__dirname + "/public/css"`? Because manual string concatenation breaks on Windows (`\` vs `/`) and can produce malformed paths with double slashes; `path.join()` normalizes this cross-platform and is considered the "correct" way to build filesystem paths in Node.

---

### Serving static files

```js
app.use(express.static(path.join(__dirname, "/public/css")));
app.use(express.static(path.join(__dirname, "/public/js")));
```

- `express.static(dir)` is **built-in middleware** that serves any file inside `dir` directly, mapped to the URL path minus the folder prefix.
- `__dirname` is a special Node variable available in every module — it always resolves to the **absolute path of the folder containing the current file** (`index.js`'s folder here), regardless of where you run `node index.js` from.
- So: a file at `public/css/style.css` becomes reachable at `http://localhost:8080/style.css` — Express strips `public/css` entirely, because that's the _root_ you handed to `express.static()`.
- Similarly, `public/js/app.js` becomes reachable at `/app.js` — which is exactly why your EJS files can do:
    
    ```html
    <link rel="stylesheet" href="/style.css">
    <script src="/app.js"></script>
    ```
    
    without any `/public/css` or `/public/js` prefix in the URL.
- You have **two separate `express.static()` calls**, one per folder — Express checks each in the order registered; if a file isn't found in the first static root, it falls through and checks the second, then falls through further to your routes if nothing matches at all.

**Interview point:**

- Q: _Why does `href="/style.css"` work even though the real file lives at `public/css/style.css`?_ Because `express.static()`'s first argument is treated as the **root** — everything inside it is served relative to `/`, with the folder name itself invisible in the URL.
- Q: _Could you combine both into one static root instead of two calls?_ Yes — e.g. serve `public/` as one static root, and then `style.css` would need to live at `public/style.css` (or you'd reference it as `/css/style.css`). Two separate `express.static()` calls is a deliberate (if slightly unusual) choice to make both `css/` and `js/` contents appear at the URL root simultaneously.
- Q: _What happens if `style.css` doesn't exist in either folder?_ The static middleware calls `next()` internally and Express falls through to your routes below — it does not throw an error by itself, the browser just gets a 404 for that specific asset request (unrelated to your page routes).

---

### View engine setup

```js
app.set("view engine", "ejs");
app.set("views", path.join(__dirname, "/views"));
```

- `app.set(key, value)` stores app-wide configuration. This is **not** middleware — it doesn't run per-request, it configures Express once at startup.
- `app.set("view engine", "ejs")` tells Express: whenever `res.render("something")` is called, treat `"something"` as an `.ejs` file and use the `ejs` npm package to compile/render it. (You need `npm install ejs` for this — Express doesn't force you to `require("ejs")` yourself; it does that internally once it knows the engine name.)
- `app.set("views", path.join(__dirname, "/views"))` tells Express where to _look_ for those template files. This line is technically **optional** here since `"views"` is already the default folder name Express assumes relative to the project root — but setting it explicitly with `path.join(__dirname, ...)` makes it robust regardless of the working directory you launch `node` from.

**Interview point:** Q: _What does `res.render()` actually do internally?_ It looks up the configured `view engine`, finds the file inside the configured `views` directory, compiles the EJS template (interpolating any data object you pass), and then calls `res.send()` internally with the resulting HTML string — setting the correct `Content-Type: text/html` automatically.

---

### Home route

```js
app.get("/", (req, res)=>{
  // res.send("This is home");
  res.render("home.ejs");
});
```

- `app.get("/", callback)` registers a GET-only route for the exact root path `/`.
- The commented-out `res.send("This is home")` is the "raw string response" approach — replaced by `res.render("home.ejs")`, which instead renders a full template file. Both `res.send` and `res.render` ultimately end the response cycle, but `render` goes through the EJS compilation step first.
- No data object is passed here (`res.render("home.ejs")` with no second argument), so `home.ejs` must not rely on any dynamic variables — it's essentially a static page served through the templating pipeline (useful mainly so it can still use `<%- include(...) %>` for shared header/footer).

**Interview point:** Q: _Why render a template at all if there's no dynamic data?_ So the page can still include shared partials (`head.ejs`, `footer.ejs`) via `<%- include() %>`, keeping the `<head>`/navbar/footer consistent across every page without copy-pasting HTML.

---

### Dynamic Instagram profile route

```js
app.get("/ig/:username", (req, res)=>{
  let {username} = req.params;
  const instaData = require("./data.json");
  const data = instaData[username];
  if(data){
    res.render("instagram.ejs", {data});
  }
  else{
    res.render("error.ejs");
  }
})
```

This is the most important route in the file — walk through it carefully:

1. **`app.get("/ig/:username", ...)`** — registers a dynamic route. `:username` is a **path parameter**: anything after `/ig/` in the URL becomes available as `req.params.username`. E.g. `GET /ig/adam` → `req.params = { username: "adam" }`.
    
2. **`let {username} = req.params;`** — object destructuring, pulls `username` out into its own variable for convenience (equivalent to `let username = req.params.username;`).
    
3. **`const instaData = require("./data.json");`** — Node can `require()` a `.json` file directly; it's automatically parsed into a plain JS object (no need for `JSON.parse()` yourself). So if `data.json` looks like:
    
    ```json
    {
      "adam": { "name": "Adam", "followers": 120, "following": 80, "posts": [...] },
      "bob": { "name": "Bob", "followers": 45, "following": 60, "posts": [...] }
    }
    ```
    
    then `instaData` is exactly that object, keyed by username.
    
4. **`const data = instaData[username];`** — **bracket notation** dynamic property lookup. Since `username` is a _variable_ (not a literal known key name), you can't write `instaData.username` (that would literally look for a key named `"username"`) — you must use `instaData[username]`, which evaluates the variable first, then looks up that key. This is a **very common interview trap**: dot notation only works with literal, known-at-write-time property names; bracket notation works with any expression.
    
5. **`if(data){ ... } else { ... }`** — if the username exists as a key in `data.json`, `data` is a truthy object → render the real profile. If the username doesn't exist, `instaData[username]` is `undefined` (falsy) → render the `error.ejs` "No Such Account" page instead.
    
6. **`res.render("instagram.ejs", {data})`** — the second argument to `render()` is the **local variables object** made available inside the EJS template. `{data}` is shorthand for `{ data: data }` (ES6 object property shorthand) — so inside `instagram.ejs`, you can reference `data.name`, `data.followers`, etc.
    

**Interview points:**

- Q: _Why `require("./data.json")` and not `fs.readFileSync` + `JSON.parse`?_ Node's `require()` has built-in support for `.json` files — it reads and parses them automatically, caching the result. It's simpler, but note: `require()` caches the module, so if `data.json` changes on disk while the server is running, you won't see updates without restarting the server (a subtlety worth mentioning — this is very different from re-reading a database on every request).
- Q: _What if `data.json` doesn't have a `username` key at all?_ `instaData[username]` returns `undefined`, `if(data)` is falsy, and you correctly fall to the `error.ejs` branch — this is exactly why the code checks truthiness rather than assuming the key always exists.
- Q: _Where would this route sit relative to `/hello` or `/rolldice` in terms of matching risk?_ `/ig/:username` only matches paths starting with `/ig/`, so it's already scoped and won't accidentally swallow `/hello` or `/rolldice` — unlike the earlier `/:username/:id` example, which had no fixed prefix and was dangerously broad.
- Q: _Real-world equivalent?_ This entire pattern — look up a record by a URL parameter, render success or fallback template — is exactly what a real Express app does when fetching from a database instead of a JSON file (e.g. `await User.findOne({ username })` instead of `instaData[username]`).

---

### Simple static-string route

```js
app.get("/hello", (req, res)=>{
  res.send("hello");
});
```

- Nothing dynamic here — a plain `res.send()` with a string, no rendering, no params. Included in your file mainly as the simplest possible contrast to the routes around it.

---

### Dice roll route — passing computed (not database) data into EJS

```js
app.get("/rolldice", (req, res)=>{
  let diceVal = Math.floor(Math.random()*6)+1;
  res.render("rolldice", {diceVal});
});
```

- `Math.random()` returns a float in `[0, 1)`. Multiplying by `6` gives `[0, 6)`. `Math.floor()` truncates to an integer in `{0,1,2,3,4,5}`. Adding `1` shifts the range to `{1,2,3,4,5,6}` — a correctly weighted six-sided die roll.
- `res.render("rolldice", {diceVal})` — note you didn't write `.ejs` here (`"rolldice"` not `"rolldice.ejs"`); Express automatically appends the default extension based on the configured view engine, so both forms work identically. This demonstrates the exact pattern the comment above it is hinting at: _"Suppose some data comes from database then how do we parse it in ejs"_ — whether the data comes from `Math.random()`, a JSON file, or a real database query, the mechanism for getting it into the template is identical: compute/fetch it in the route handler, then pass it as the second argument to `res.render()`.

**Interview point:** Q: _If this value came from a database instead of `Math.random()`, what would change in the EJS file?_ Nothing at all — this is precisely the point of the templating layer: the view doesn't care _where_ `diceVal` came from, only that it exists in the locals object passed to `render()`. This separation (route/controller computes data → view only displays it) is a basic form of separation of concerns, often brought up when interviewers ask about MVC-style architecture in Express apps.

---

### Starting the server

```js
app.listen(port, ()=>{
  console.log(`Listening on port ${port}`);
});
```

- Already covered in depth previously: this is Express's wrapper around `http.createServer(app).listen(port, callback)`. The callback fires once the OS confirms the port is bound and listening.

---

## 2. The EJS templates

### `head.ejs` (a partial, included by every page)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Instagram</title>
  <link rel="stylesheet" href="/style.css">
</head>
</html>
```

- This is a **partial template** — a reusable fragment, not a full standalone page (even though it happens to contain a full `<html>` shell here, which is a slightly unconventional but workable pattern for a small project).
- `<link rel="stylesheet" href="/style.css">` — this URL works _because_ of the `express.static()` line earlier serving `public/css` at the root `/`.

**Interview point:** In stricter/larger projects, you'd typically split this differently — `head.ejs` would contain only `<head>...</head>` content, and the outer `<html><body>` tags would live in each page or in a separate `layout.ejs`. Having the full `<html>` tag inside a partial that then gets `include`d inside another file's `<body>` (as happens in `instagram.ejs` below) is technically invalid HTML nesting, but browsers are forgiving about it and it still renders fine — worth mentioning as a "code smell to be aware of" if asked to review this code.

---

### `instagram.ejs`

```html
<%- include("includes/head.ejs") %>
<body>
<h2>This page belongs to @<%= data.name %> </h2>
<button>Follow</button>
<button>Message</button>
<p>followers : <%= data.followers %> &nbsp; &nbsp; &nbsp; &nbsp; following : <%= data.following %></p>
<hr>
<% for(let post of data.posts){ %>
  <img src="<%= post.image %>" alt="some image">
  <p>Likes : <%= post.likes %> &nbsp; &nbsp; &nbsp; &nbsp; Comments : <%= post.comments %></p>
<% } %>
<%- include("includes/footer.ejs") %>
</body>
<script src="/app.js"></script>
```

- **`<%- include("includes/head.ejs") %>`** — inserts the head partial's rendered HTML _unescaped_ (`<%-`). This is essential: if you used `<%=` instead, EJS would HTML-escape the partial's output, and you'd see literal `&lt;html&gt;` text on the page instead of an actual rendered `<head>` tag.
- **`<%= data.name %>`** — outputs `data.name`, HTML-escaped. Since `data` was passed in as `{data}` from `res.render("instagram.ejs", {data})`, this works directly.
- **`<% for(let post of data.posts){ %> ... <% } %>`** — this is a **scriptlet tag** (`<%` with no `=` or `-`): pure JavaScript logic, produces no output itself. It opens a `for...of` loop over the `posts` array; everything between the opening and closing scriptlet tags gets repeated once per post.
- Inside the loop: `<%= post.image %>` and `<%= post.likes %>`/`<%= post.comments %>` reference the _current_ loop variable `post`, which only exists inside this block (standard JS `let` scoping applies exactly as it would in a normal `.js` file).
- **`&nbsp;`** is just an HTML entity for a non-breaking space, used purely for layout spacing — nothing EJS-specific about it.
- **`<script src="/app.js"></script>`** — again works because of `express.static()` serving `public/js` at root.

**Interview points:**

- Q: _Why `<%- %>` for `include()` but `<%= %>` for `data.name`?_ Because `include()` returns a string of **already-formed HTML** that you want rendered as markup; `data.name` is plain **text data** that should be escaped to prevent it from being interpreted as HTML (and to prevent XSS if the value ever came from user input). Mixing these up is the single most common EJS bug: using `<%=` for an include prints the raw HTML source as visible text; using `<%-` for user data creates an XSS vector if that data isn't trustworthy.
- Q: _What would happen if `data.posts` were `undefined`?_ The `for...of` loop would throw a `TypeError: data.posts is not iterable` — crashing the render. This is exactly why the route's `if(data){...} else {...}` guard matters: it ensures `instagram.ejs` is only ever rendered when a full, valid `data` object (including `posts`) exists in `data.json`. In a production app you'd likely add an additional defensive check (e.g. `data.posts && data.posts.length`) for extra safety.
- Q: _Can you use `<% %>` (plain scriptlet) for something other than loops?_ Yes — any JS statement: `if/else` blocks (as seen in `rolldice.ejs` below), variable declarations local to the template, etc. Only `<%=` and `<%-` actually _print_ something to the output HTML.

---

### `rolldice.ejs`

```html
<%- include("includes/head.ejs") %>
<body>
<h1>Dice gave value : <%= diceVal %> </h1>
<% if(diceVal==6){%>
  <h2>Nice! Roll dice again.</h2>
<% } %>
</body>
```

- Straightforward: prints `diceVal` (passed from the route as `{diceVal}`), then a conditional scriptlet block that only outputs the "Roll dice again" message when the roll happened to be `6`.
- `diceVal==6` uses loose equality (`==`) rather than strict (`===`) — since `diceVal` is guaranteed to be a `Number` from `Math.floor(...)+1` in the route, this particular case is safe, but it's a common interview nudge to ask "should this be `===`?" — good practice is to default to strict equality unless you specifically need type coercion.

**Interview point:** Q: _Does the `if` block inside EJS run on the server or the client?_ On the **server**, at render time, before the HTML is ever sent to the browser — this is fundamentally different from JS `if` statements inside a `<script>` tag, which run in the browser after the page loads. EJS templates are fully resolved into plain HTML on the server; by the time the client receives the response, there is no more "EJS" — just the resulting static markup (plus whatever `<script>` tags you separately included, like `/app.js`).

---

### `error.ejs`

```html
<%- include("includes/head.ejs") %>
<body>
<h1>No Such Account</h1>
</body>
```

- The fallback template rendered when `instaData[username]` was `undefined`. Notice it needs **no data object** passed to `render()` at all (`res.render("error.ejs")` with no second argument) — it doesn't reference any dynamic variable, so nothing needs to be supplied.

**Interview point:** Q: _Why not just `res.status(404).send("No Such Account")` instead of a full template?_ You could — that's simpler for a truly minimal case. Rendering a full `error.ejs` here is preferable in a real app because it keeps a **consistent look** (same head/footer/styling) across every page, success or failure, rather than a plain unstyled text response. A slightly more complete version would also set `res.status(404)` explicitly before rendering, since technically this response is still returning `200 OK` by default even though semantically it represents a "not found" case — a good thing to point out if asked to critique this code.

---

## 3. End-to-end request lifecycle example

Walking through `GET /ig/adam` from start to finish, to tie everything together:

1. Request hits the server; Express walks `_router.stack` top-down.
2. The two `express.static()` layers check if `/ig/adam` corresponds to a real file in `public/css` or `public/js` — it doesn't, so both fall through.
3. Express reaches `app.get("/ig/:username", ...)`, matches the pattern, sets `req.params = { username: "adam" }`.
4. Handler runs: destructures `username`, loads `data.json`, looks up `instaData["adam"]`.
5. Assuming `"adam"` exists in the JSON, `data` is truthy → `res.render("instagram.ejs", { data })`.
6. EJS engine reads `views/instagram.ejs`, resolves `<%- include("includes/head.ejs") %>` by rendering that partial and splicing its HTML in, evaluates every `<%= %>`/`<% %>` tag using the `data` object, produces one final HTML string.
7. Express sends that HTML string as the response body with `Content-Type: text/html`, ending the request.
8. Browser receives the HTML, then issues **separate, new HTTP requests** for `/style.css` and `/app.js` (referenced in the markup) — these get served by the `express.static()` middleware from step 2, this time actually matching.

**Interview point:** Q: _Is the CSS/JS fetched as part of the same response as the HTML?_ No — this is a common beginner misconception. The server sends **one** HTML response for `/ig/adam`; the browser then parses that HTML and fires off completely separate HTTP requests for every `<link>`/`<script src>` it finds, each hitting the server again independently (and each potentially served by different middleware — static files vs. rendered routes).

---

## 4. Quick-fire interview recap for this exact project

- **Q: What's the difference between `res.send()` and `res.render()`?** `send()` writes a raw string/buffer/object directly as the response body. `render()` compiles a template file (using the configured view engine) with a data object first, then internally sends the resulting HTML.
- **Q: Why `instaData[username]` and not `instaData.username`?** Bracket notation evaluates the variable `username` to get the actual key to look up; dot notation would look for a literal property named `"username"`, which doesn't exist in `data.json`.
- **Q: What happens if you forget to pass `{data}` into `res.render("instagram.ejs", {data})`?** Every `data.xxx` reference inside the template throws `data is not defined` at render time — the whole page fails to render, resulting in a server error, not a blank page.
- **Q: Why does `/ig/:username` need an `if/else` at all — couldn't `instagram.ejs` just check for `undefined` itself?** You could push that logic into the template, but doing the check in the route keeps templates "dumb" (pure presentation) and keeps branching logic in the controller/route layer — generally considered better separation of concerns, and it lets you choose an entirely different template (`error.ejs`) rather than conditionally hiding sections of the same one.
- **Q: Where does `express.static()` need to be declared relative to your other routes, and does it matter here?** It can go anywhere relative to routes with distinct, non-overlapping paths (as in this file), since static file requests (`/style.css`, `/app.js`) never collide with your defined routes (`/`, `/ig/:username`, `/hello`, `/rolldice`). It would matter more if you had a route that could ambiguously match a static asset's path.