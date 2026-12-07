# Async/Await, Network Protocols, and Modern Fetch API

### 1. The `async` and `await` Keywords

`async/await` (ES2017) is syntactic sugar built on top of JavaScript Promises. It allows asynchronous code to be written and structured identically to synchronous, linear code.

#### The `async` Keyword

- Prepended to any function declaration, expression, or arrow function.
    
- **Guaranteed return value:** An `async` function **always returns a Promise**. If a primitive value is returned, JavaScript automatically wraps it in `Promise.resolve(value)`.
    
- If an unhandled error is thrown inside an async function, it returns a rejected Promise (`Promise.reject(error)`).
    

JavaScript

```
async function greet() {
  return "Hello Developer"; // Automatically wrapped in Promise.resolve()
}

greet().then((msg) => console.log(msg)); // Logs: "Hello Developer"
```

#### The `await` Keyword

- Can only be used inside `async` functions (or at the top level of ES modules).
    
- It pauses the execution of the `async` function until the targeted Promise **settles** (fulfills or rejects).
    
- Crucially, **`await` does not block the main JS thread**. It yields execution back to the browser runtime and Event Loop; once the Promise settles, resumption is scheduled as a **microtask**.
    

JavaScript

```
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function runDemo() {
  console.log("Start");
  await delay(1000); // Suspends runDemo execution for 1000ms
  console.log("Runs after 1 second");
}
runDemo();
```

### 2. Handling Rejections with `try...catch`

Because `await` unwraps fulfilled values, a rejected Promise will cause the `await` expression to throw an exception directly. You handle these using standard `try...catch...finally` blocks.

JavaScript

```
async function fetchAccountData(userId) {
  try {
    if (!userId) {
      throw new Error("User ID is required.");
    }
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
    
    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }
    
    const user = await response.json();
    return user;
  } catch (error) {
    // Catches network dropouts, HTTP throwbacks, or syntax errors
    console.error("Operation failed:", error.message);
    return null; // Graceful fallback
  } finally {
    console.log("Fetch attempt finalized.");
  }
}
```

### 3. APIs & JSON Deep Dive

#### What is an API?

An **API (Application Programming Interface)** is a structured contract that allows two software programs to communicate. Web APIs (REST APIs) expose HTTP endpoints that accept client requests and return computational resources or data payloads.

#### What is JSON?

**JSON (JavaScript Object Notation)** is a lightweight, text-based, language-agnostic data interchange format.

#### Rules of Valid JSON:

- Data is stored in key/value pairs.
    
- Keys **must** be enclosed in standard double quotes (`"key"`).
    
- Values can only be: `string`, `number`, `object`, `array`, `boolean`, or `null`.
    
- **Disallowed:** Functions, `undefined`, comments, trailing commas, and single quotes.
    

JSON

```
{
  "id": 101,
  "name": "Alex",
  "roles": ["admin", "developer"],
  "isActive": true
}
```

#### Parsing and Stringifying JSON

|**Method**|**Direction**|**Purpose**|
|---|---|---|
|`JSON.parse(str)`|JSON String $\rightarrow$ JS Object|Parsing data incoming from network calls.|
|`JSON.stringify(obj)`|JS Object $\rightarrow$ JSON String|Serializing payloads to send in request bodies.|

JavaScript

```
const rawResponse = '{"productId": 42, "inStock": true}';

// 1. Deserialization: String to Object
const parsedData = JSON.parse(rawResponse);
console.log(parsedData.productId); // 42

// 2. Serialization: Object to String
const payload = { event: "logout", timestamp: Date.now() };
const jsonString = JSON.stringify(payload);
console.log(typeof jsonString); // "string"
```

### 4. AJAX & Modern API Client Landscape

- **AJAX (Asynchronous JavaScript and XML):** An architectural concept introduced in the early 2000s allowing web pages to send and retrieve data asynchronously without triggering a full HTML page reload.
    
- **Evolution:** `XMLHttpRequest` (Legacy, verbose, event-based) $\rightarrow$ `fetch()` (Modern browser standard, Promise-based) $\rightarrow$ Third-Party Libraries (e.g., `axios`).
    

#### API Testing Tools

Before writing frontend code, APIs are tested and inspected using dedicated HTTP clients:

- **Postman:** Comprehensive GUI client for testing APIs, setting up environments, and generating test suites.
    
- **Insomnia / Bruno:** Lightweight, open-source Postman alternatives.
    
- **cURL:** Command-line utility available in terminals to fire raw requests:
    
    Bash
    
    ```
    curl -X GET https://jsonplaceholder.typicode.com/posts/1
    ```
    
- **Browser DevTools (Network Tab):** Inspect real-time client-initiated requests, headers, query params, and status codes.
    
- Hoppscotch

### 5. HTTP Protocols: Verbs & Status Codes

#### Common HTTP Request Methods (Verbs)

|**Verb**|**Purpose**|**Has Request Body?**|**Idempotent?**|
|---|---|---|---|
|`GET`|Retrieve a resource|❌ No|Yes|
|`POST`|Create a new resource|Yes|❌ No|
|`PUT`|Replace an entire resource|Yes|Yes|
|`PATCH`|Partially modify a resource|Yes|❌ No|
|`DELETE`|Remove a resource|Typically No|Yes|

_(Idempotent: Making the same request multiple times produces the exact same server state as making it once)._

#### HTTP Status Codes (The 5 Buckets)

- **`1xx` Informational:** Request received, continuing process.
    
- **`2xx` Success:**
    
    - `200 OK`: Request succeeded.
        
    - `201 Created`: Resource successfully created (common on `POST`).
        
    - `204 No Content`: Action succeeded, but no payload is returned (common on `DELETE`).
        
- **`3xx` Redirection:**
    
    - `301 Moved Permanently`: Resource now lives at a new URL.
        
    - `304 Not Modified`: Cached version matches server; reuse local copy.
        
- **`4xx` Client Error:**
    
    - `400 Bad Request`: Server cannot process malformed payload syntax.
        
    - `401 Unauthorized`: Authentication missing or invalid (log in first).
        
    - `403 Forbidden`: Authenticated, but lacking permissions.
        
    - `404 Not Found`: Endpoint or resource does not exist.
        
- **`5xx` Server Error:**
    
    - `500 Internal Server Error`: Unhandled crash/exception on the backend server.
        
    - `502 Bad Gateway`: Server received an invalid response from an upstream server.
        
    - `503 Service Unavailable`: Server overloaded or undergoing maintenance.
        

### 6. URLs & Query Strings (`URLSearchParams`)

HTTP endpoints accept contextual metadata through:

1. **Route/Path Parameters:** Target a distinct resource (`/users/101`).
    
2. **Query Parameters:** Filter, sort, or paginate results after the `?` symbol (`/users?role=admin&limit=10`).
    

#### Using the `URL` & `URLSearchParams` Interface

Construct queries safely to avoid manual string concatenation and broken encodings:

JavaScript

```
const baseURL = "https://api.example.com/v1/products";

const url = new URL(baseURL);
url.searchParams.append("category", "laptops & monitors"); // Handles spaces and & automatically
url.searchParams.append("page", "1");
url.searchParams.append("sort", "asc");

console.log(url.toString());
// Output: https://api.example.com/v1/products?category=laptops+%26+monitors&page=1&sort=asc
```

### 7. HTTP Headers

HTTP Headers are key-value pairs transmitted in both client requests and server responses to configure security, routing, content metadata, and authentication.

#### Common Request Headers:

- `Content-Type`: Tells the server the MIME type of the attached body (`application/json`, `multipart/form-data`).
    
- `Accept`: Informs the server what format the client expects to receive back (`application/json`).
    
- `Authorization`: Passes access tokens or API keys to verify identity (`Bearer <jwt_token>`).
    

### 8. Mastering the `fetch` API with `async/await`

The browser native `fetch()` method returns a Promise that resolves to a `Response` object representing the raw HTTP headers and stream.

#### The Top Interview Gotcha with `fetch()`

> **`fetch()` only rejects on a complete network failure or if the request was blocked (e.g., DNS resolution failure, offline, CORS block). It does NOT reject on HTTP error statuses like `404 Not Found` or `500 Internal Server Error`.**
> 
> You must manually check `response.ok` (which evaluates to `true` if `status` is within the `200-299` range).

#### Complete Boilerplate: Robust `GET` Request

JavaScript

```
async function getTodoItem(todoId) {
  try {
    const response = await fetch(`https://jsonplaceholder.typicode.com/todos/${todoId}`);

    // Critical Step: Guard against 4xx/5xx responses
    if (!response.ok) {
      throw new Error(`Request failed with status: ${response.status}`);
    }

    // Step 2: Read and parse the stream body as JSON
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Network or parsing error:", error.message);
    throw error;
  }
}
```

#### Complete Boilerplate: Robust `POST` Request

JavaScript

```
async function createPost(newPostData) {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST", // HTTP Verb
      headers: {
        "Content-Type": "application/json", // Instructs server how to parse payload
        "Accept": "application/json"
      },
      body: JSON.stringify(newPostData) // Serializes JS object to JSON string
    });

    if (!response.ok) {
      throw new Error(`Failed to create resource. Status: ${response.status}`);
    }

    const createdRecord = await response.json();
    return createdRecord;
  } catch (err) {
    console.error("Error creating post:", err.message);
    return null;
  }
}

// Invocation
createPost({ title: "Async Mastery", body: "Deep dive notes", userId: 1 });
```

### 9. Sequential vs. Concurrent Requests (`Promise.all`)

#### The Anti-Pattern: Unintended Sequential Waterfall

Awaiting independent calls one after another creates an artificial performance bottleneck:

JavaScript

```
// ❌ Slow: Takes total time = User Time (1s) + Posts Time (1s) = 2 seconds
async function loadDashboardSlow() {
  const user = await fetch("/api/user").then(res => res.json());
  const posts = await fetch("/api/posts").then(res => res.json());
  return { user, posts };
}
```

#### The Solution: Parallel Concurrent Execution

If requests do not depend on each other's return value, trigger them concurrently using `Promise.all()`:

JavaScript

```
// ⚡ Fast: Takes max time = 1 second total
async function loadDashboardFast() {
  try {
    const [userRes, postsRes] = await Promise.all([
      fetch("/api/user"),
      fetch("/api/posts")
    ]);

    if (!userRes.ok || !postsRes.ok) {
      throw new Error("One or more requests failed");
    }

    const [user, posts] = await Promise.all([
      userRes.json(),
      postsRes.json()
    ]);

    return { user, posts };
  } catch (error) {
    console.error("Dashboard error:", error);
  }
}
```

### 10. Interview Cheat Sheet

- **`async/await` Under the Hood:** Built on Promises and Generators. Marking a function `async` ensures it returns a Promise. `await` temporarily suspends execution until resolution without blocking the main browser thread.
    
- **The Two-Step `fetch` Process:**
    
    1. `const res = await fetch(url)` (Waits for headers to arrive; check `res.ok`).
        
    2. `const data = await res.json()` (Asynchronously reads and parses the remaining incoming stream body).
        
- **`PUT` vs. `PATCH`:** `PUT` replaces the resource entirely (missing fields are overwritten or removed). `PATCH` performs a partial delta update, leaving omitted fields intact.
    
- **`fetch()` Error Handling Traps:** A `404 Not Found` or `500 Internal Server Error` will **not** trigger the `catch` block automatically. Always test `if (!response.ok)` manually.
    
- **Headers:** `Content-Type` describes the outbound data sent by the client. `Accept` describes what inbound data format the client is willing to process.