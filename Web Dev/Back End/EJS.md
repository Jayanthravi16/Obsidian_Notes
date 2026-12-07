### Templating & EJS Fundamentals

**EJS (Embedded JavaScript)** is a templating engine that allows you to dynamically generate HTML using plain JavaScript. In static HTML, you cannot iterate over arrays or display dynamic database values. EJS solves this by acting as the **View** layer in an MVC (Model-View-Controller) architecture, merging server-side data with HTML structures before sending the final string to the browser.

### Why is it Needed? 
* **Server-Side Rendering (SSR):** Instead of shipping an empty HTML shell and relying on client-side JS (like React) to build the DOM, EJS compiles templates directly on the server, injecting data and sending fully rendered HTML back to the browser.
* **Dynamic Content:** It bridges the gap between backend logic (Node.js/Express) and frontend presentation (HTML/CSS) without requiring complex frontend build steps or single-page application (SPA) frameworks.

## Installing EJS

- **Configuration:** Install via `npm i ejs`. Tell Express to use it: `app.set("view engine", "ejs")`.
    
- **The `views` Directory:** Express automatically expects your `.ejs` template files to be housed in a folder named `views` located in the root of your project.
    
- **Includes (Partials):** To adhere to the DRY (Don't Repeat Yourself) principle, you can separate headers and footers into modular files (e.g., `views/includes/nav.ejs`) and inject them using `<%- include("includes/nav") %>`.
    

### Configuring Express to Use EJS

You don't need to `import` or `require` EJS in your main server file. Express handles template integration automatically once you set the view engine:

JavaScript

```
const express = require("express");
const app = express();

// 1. Set the view engine to ejs
app.set("view engine", "ejs");

// 2. Optional: Explicitly define the views directory (Express looks here by default)
const path = require("path");
app.set("views", path.join(__dirname, "views"));
```

### The `views` Directory Structure

Express implicitly searches for template files inside a folder named **`views`** located at the root of your project directory.

Plaintext

```
my-node-app/
├── node_modules/
├── views/
│   ├── home.ejs
│   ├── instagram.ejs
│   └── includes/
│       └── navbar.ejs
├── public/
│   └── style.css
├── package.json
└── index.js
```

## 3. Passing Data to EJS (`res.render`)

To send data from your Express route handler to an EJS template, use the **`res.render()`** method instead of `res.send()`.

- **Syntax:** `res.render("filename", dataObject)`
    
- Note: You do not need to append `.ejs` in the filename if you defined the view engine globally.
    

JavaScript

```
// Express Route
app.get("/welcome", (req, res) => {
    const username = "Aman";
    const role = "Software Engineer";
    
    // Pass data as an object property
    res.render("home.ejs", { username, role });
});
```

## 4. EJS Interpolation Syntax & Tags

EJS uses specific delimiter tags to execute JavaScript logic and inject variables into HTML markup:

|**Tag Syntax**|**Name**|**Purpose**|**Example**|
|---|---|---|---|
|`<%= %>`|**Interpolation**|Evaluates the expression, escapes HTML entities, and outputs the result as a string.|`<p>Hello, <%= username %></p>`|
|`<%- %>`|**Raw Output**|Outputs unescaped raw HTML strings directly into the DOM (⚠️ XSS risk if used with user input).|`<%- "<h1>Bold Title</h1>" %>`|
|`<% %>`|**Control Flow**|Executes standard JavaScript logic (loops, conditionals, variable declarations) silently.|`<% if (isLoggedIn) { %>`|
|`<%# %>`|**Comment**|Comments out code lines; omitted entirely from the compiled output.|`<%# This is a server-side comment %>`|

## 5. Control Flow: Conditionals & Loops in EJS

Because EJS embeds real JavaScript, you can use native control structures wrapped inside `<% %>` tags.

### A. Conditional Statements (`if / else`)

Code snippet

```
<!-- views/profile.ejs -->
<h1>Welcome, <%= user.name %></h1>

<% if (user.isPremium) { %>
    <span class="badge premium">VIP Member</span>
<% } else { %>
    <span class="badge free">Standard Account</span>
<% } %>
```

### B. Loops (`for`, `while`, `forEach`)

Code snippet

```
<!-- views/dashboard.ejs -->
<h3>Your Active Tasks:</h3>
<ul>
    <% for(let i = 0; i < tasks.length; i++) { %>
        <li><%= tasks[i] %></li>
    <% } %>
</ul>

<!-- Alternatively using array .forEach() -->
<ul>
    <% tasks.forEach(task => { %>
        <li><%= task %></li>
    <% }) %>
</ul>
```

## 6. Partials and Includes (`<%- include(...) %>`)

To adhere to the **DRY (Don't Repeat Yourself)** principle, repetitive layout components (like navigation bars, headers, footers, and metadata scripts) should be broken down into modular files called **partials**.

### Step 1: Create a Partial File

Code snippet

```
<!-- views/includes/header.ejs -->
<head>
    <meta charset="UTF-8">
    <title>My App</title>
    <link rel="stylesheet" href="/style.css">
</head>
<body>
    <nav>
        <a href="/">Home</a> | <a href="/profile">Profile</a>
    </nav>
    <hr>
```

### Step 2: Include it inside your main template

Use the raw output include tag `<%- include('path') %>`:

Code snippet

```
<!-- views/home.ejs -->
<%- include("includes/header.ejs") %>

<main>
    <h1>Home Page Content</h1>
    <p>Welcome to our server-rendered web application!</p>
</main>

<%- include("includes/footer.ejs") %>
```

_(Note: Paths inside `include()` are resolved relative to the file currently being rendered)._

## 7. Serving Static Files in Express

If your EJS template references external CSS stylesheets, client-side JavaScript files, or images, the browser will issue separate HTTP GET requests for those files. Express blocks direct file-system access by default.

### The Solution: `express.static` Middleware

You must explicitly expose a static asset directory using built-in middleware:

JavaScript

```
// index.js
const express = require("express");
const path = require("path");
const app = express();

// Expose the 'public' folder to the network
app.use(express.static(path.join(__dirname, "public")));
```

### Referencing Static Assets in EJS

Once configured, reference assets relative to the public root folder:

Code snippet

```
<!-- views/home.ejs -->
<head>
    <!-- Resolves to http://localhost:3000/css/style.css -->
    <link rel="stylesheet" href="/css/style.css">
</head>
```

## 8. Practical Case Study: Dynamic Instagram Profile Page

Let's build a mini Instagram profile route and template combining path parameters, data lookups, conditional checks, loops, and static asset rendering.

### Express Controller (`index.js`)

JavaScript

```
const express = require("express");
const path = require("path");
const app = express();

app.set("view engine", "ejs");
app.use(express.static(path.join(__dirname, "public")));

// Mock Database (Object of Objects)
const INSTA_DATABASE = {
    "aman_dev": {
        name: "Aman Ravi",
        bio: "Backend Engineer | Node.js & System Design",
        followers: 12500,
        following: 340,
        verified: true,
        posts: [
            { image: "post1.jpg", likes: 420, comments: 15 },
            { image: "post2.jpg", likes: 1200, comments: 84 },
            { image: "post3.jpg", likes: 89, comments: 2 }
        ]
    },
    "sara_ux": {
        name: "Sara Connor",
        bio: "Product Designer & UI Specialist",
        followers: 890,
        following: 450,
        verified: false,
        posts: [
            { image: "design1.jpg", likes: 150, comments: 9 }
        ]
    }
};

// Route using Path Parameters
app.get("/ig/:username", (req, res) => {
    const { username } = req.params;
    const userData = INSTA_DATABASE[username];

    if (userData) {
        // Render instagram template and pass user object
        res.render("instagram.ejs", { user: userData });
    } else {
        res.status(404).render("error.ejs", { message: "Instagram user not found." });
    }
});

app.listen(3000, () => console.log("Instagram server running on port 3000"));
```

### EJS Template (`views/instagram.ejs`)

Code snippet

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><%= user.name %> (@<%= user.username %>)</title>
    <link rel="stylesheet" href="/css/insta.css">
</head>
<body>
    <div class="profile-container">
        <header class="profile-header">
            <div class="profile-info">
                <h2>
                    <%= user.name %>
                    <% if (user.verified) { %>
                        <span class="verified-badge">✔</span>
                    <% } %>
                </h2>
                <p class="bio"><%= user.bio %></p>
                
                <div class="stats">
                    <span><strong><%= user.posts.length %></strong> posts</span>
                    <span><strong><%= user.followers %></strong> followers</span>
                    <span><strong><%= user.following %></strong> following</span>
                </div>

                <!-- Conditional Rendering -->
                <% if (user.followers > 10000) { %>
                    <div class="creator-tag">🌟 Popular Creator / Verified Public Figure</div>
                <% } %>
            </div>
        </header>

        <hr>

        <!-- Loop through posts array -->
        <div class="posts-grid">
            <% if (user.posts.length > 0) { %>
                <% user.posts.forEach(post => { %>
                    <div class="post-card">
                        <img src="/images/<%= post.image %>" alt="User Post">
                        <div class="post-overlay">
                            <span>❤️ <%= post.likes %></span>
                            <span>💬 <%= post.comments %></span>
                        </div>
                    </div>
                <% }) %>
            <% } else { %>
                <p class="no-posts">No posts yet.</p>
            <% } %>
        </div>
    </div>
</body>
</html>
```

## 9. Advanced EJS Concepts

### Custom Delimiters

If you work in an environment where standard `<% %>` symbols conflict with other tooling (such as frontend frameworks like Vue or Angular), you can configure custom delimiters globally:

JavaScript

```
ejs.delimiter = '?';
app.set("view options", { delimiter: '?' });

// Now use: <?== username ?> instead of <%= username ?>
```

### Production Caching

By default, EJS recompiles templates on every request during development. In production environments, enable view caching to cache compiled templates in memory for maximum performance:

JavaScript

```
app.set('view cache', true);
```

## 10. Interview Points & FAANG Architecture Considerations

- **SSR (Server-Side Rendering) vs. CSR (Client-Side Rendering):**
    
    - _EJS (SSR)_ constructs HTML on the server. The browser receives a fully rendered page instantly, which is ideal for SEO crawlability, fast First Contentful Paint (FCP), and lightweight client devices.
        
    - _React/SPA (CSR)_ sends an empty HTML shell (`<div id="root"></div>`) and relies on execution loops on the client side to fetch and paint data.
        
- **Security & XSS (Cross-Site Scripting) Prevention:**
    
    - Interviewers will probe how you handle malicious input injected via forms. Explain that EJS’s default interpolation tag (`<%= %>`) automatically sanitizes strings by escaping HTML special characters (converting `<script>alert(1)</script>` into safe text entities).
        
    - Warn against overusing `<%- %>` (raw output) with untrusted user input, as it exposes the application to direct XSS attacks.
        
- **Path Robustness:**
    
    - Always use Node's `path` module (`path.join(__dirname, "views")`) when defining configuration paths. Relying on relative strings (`./views`) will crash the server with template lookup failures if the Node process is launched from a different CLI working directory.
    
### FAANG Interview Points

- **Server-Side Rendering (SSR) vs Client-Side Rendering (CSR):** EJS performs SSR, meaning the HTML is fully constructed on the server before reaching the client. This is excellent for SEO and initial load speeds, unlike pure React (CSR) which sends an empty DOM and relies on client-side JavaScript to render the UI.
    
- **Security (XSS Prevention):** Interviewers will ask how to prevent users from injecting malicious scripts via input fields. You should explain that using EJS's `<%= %>` tag sanitizes inputs by converting `<script>` tags into harmless HTML entities.
    
- **File Path Robustness:** When setting up your `views` or `public` directories, always use Node's `path` module (`path.join(__dirname, "views")`) instead of relative strings. This guarantees the server won't crash if the Node process is launched from a different directory.