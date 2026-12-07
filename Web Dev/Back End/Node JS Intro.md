
**Node.js** is an open-source, cross-platform JavaScript runtime environment built on Google Chrome's **V8 engine** and an asynchronous I/O library called **libuv**. It allows you to run JavaScript code outside of a web browser—primarily on servers, local machines, and command-line environments.

### Why is it Called "Node.js"?

- **The "Node" concept:** Creator Ryan Dahl envisioned web applications as vast distributed systems composed of many lightweight, single-purpose microservices and server instances communicating with one another. Each independent server or background worker represents a single **"node"** in a larger connected network graph.
    
- **The ".js" suffix:** It was appended simply because the primary language chosen to build and script these network nodes was JavaScript.

### Node.js vs. JavaScript: What Is the Difference?

A common interview trap is confusing the **language** with the **runtime environment**.

- **JavaScript** is a standardized programming language defined by the ECMAScript specification. It defines core syntax, data types, control flow, scoping rules, and memory behavior.
    
- **Node.js** is a **runtime container** that embeds the JavaScript engine (V8) and adds system-level operating system APIs (file system, network sockets, child processes) that the core language specification does not possess.

|**Dimension**|**JavaScript (The Language)**|**Node.js (The Runtime Environment)**|
|---|---|---|
|**Classification**|Programming language / ECMAScript standard.|Runtime environment executing JS on machines/servers.|
|**Execution Host**|Needs a host environment: Web Browser, Node.js, Deno, Bun.|Runs directly on the operating system (Windows, Linux, macOS).|
|**Global Object**|`window` (in browser host).|`global` (or unified `globalThis`).|
|**DOM & Browser APIs**|Access to `document`, DOM elements, `localStorage`, `alert()`.|**No DOM**. `document` and `window` do not exist.|
|**System & I/O Access**|Sandboxed; no direct access to OS files, disk, or hardware.|Full OS access: Read/write files (`fs`), TCP/HTTP servers (`http`, `net`), OS metrics (`os`).|
|**Module Systems**|ES Modules (`import`/`export`).|CommonJS (`require`/`module.exports`) and ES Modules (`import`/`export`).|
|**Primary Role**|Client-side logic, interactivity, dynamic UI rendering.|Backend APIs, microservices, databases, scripts, build tooling.|

### Under the Hood: Node.js Architecture

When answering FAANG/MAANG system-level questions, you must know what happens behind Node's single thread:

```
   ┌────────────────────────────────────────────────────────┐
   │                  Your JavaScript Code                  │
   └───────────────────────────┬────────────────────────────┘
                               │
   ┌───────────────────────────▼────────────────────────────┐
   │                     Node.js Bindings                   │
   │               (C++ wrappers exposing OS APIs)          │
   └─────────────┬────────────────────────────┬─────────────┘
                 │                            │
   ┌─────────────▼──────────┐   ┌─────────────▼─────────────┐
   │      V8 Engine         │   │          libuv            │
   │ (Compiles JS to machine│   │  (Event Loop + Worker Pool│
   │  code via JIT)         │   │   for Non-Blocking I/O)   │
   └────────────────────────┘   └───────────────────────────┘
```

- **V8 Engine:** Google's high-performance C++ engine. It parses your JavaScript into an Abstract Syntax Tree (AST), generates bytecode, and uses JIT (Just-In-Time) compilation to produce optimized machine code.
    
- **libuv:** A multi-platform C library that handles the **Event Loop** and non-blocking asynchronous I/O. It abstracts operating-system-level notification systems (like `epoll` on Linux, `kqueue` on macOS, and `IOCP` on Windows).
    
- **The Thread Pool:** While your JavaScript executes on a single main thread, libuv maintains an internal thread pool (typically 4 worker threads by default, configurable via `UV_THREADPOOL_SIZE`) to handle operations that cannot be performed asynchronously by the OS kernel—such as disk file I/O, DNS lookups, and intensive cryptographic calculations.

### Core Strengths & Weaknesses

- **Strengths (I/O-Bound Tasks):** Exceptional throughput for network-heavy, real-time applications (chat apps, streaming services, REST/GraphQL APIs, microservices) because the single thread never sits idle waiting for database queries or disk reads.
    
- **Weaknesses (CPU-Bound Tasks):** Poor choice for raw computational work (video encoding, complex math simulations, machine learning). Because JavaScript runs on a single main thread, a heavy CPU task blocks the Call Stack, preventing other network requests from being processed until that computation finishes.

## Node REPL

The **Node.js REPL** (Read-Eval-Print Loop) is an interactive shell built directly into Node.js that allows you to execute JavaScript and Node runtime commands line-by-line without writing scripts or running build steps.

### What "REPL" Stands For

- **Read:** Takes user input via the terminal and parses the syntax into memory.
    
- **Eval:** Evaluates the JavaScript code using Google's V8 engine.
    
- **Print:** Formats and outputs the result or returned value immediately back to stdout.
    
- **Loop:** Waits for the next command while preserving variables and function declarations in current memory.

### How to Start and Exit

Start the REPL from any terminal where Node is installed:

Bash

```
node
```

The prompt changes to `>` to indicate it is ready for input.

To exit:

- Hit `Ctrl + D` once.
    
- Hit `Ctrl + C` twice consecutively.
    
- Type `.exit` and press Enter.

### Key REPL Features and Shortcuts

- **The Underscore (`_`) Variable:** Stores the result of the last evaluated expression:
    
    JavaScript
    
    ```
    > 10 + 20
    30
    > _ * 2
    60
    ```
    
- **Tab Autocompletion:** Press `Tab` once to autocomplete variable names or methods. Press `Tab` twice on a blank line to inspect every global object and module available in the current context.
    
- **Top-Level `await`:** You do not need to wrap asynchronous code inside an `async function`:
    
    JavaScript
    
    ```
    > await Promise.resolve("Done");
    'Done'
    ```
    
- **Direct Access to Built-in Modules:** Core Node modules can be evaluated without manual `require()` calls in modern versions:
    
    JavaScript
    
    ```
    > fs.readdirSync(".")
    [ 'first.js', 'package.json' ]
    ```
    

### Special Dot Commands

The REPL provides internal control commands prefixed by a dot (`.`):

|Command|Action|
|---|---|
|`.help`|Lists all available dot commands.|
|`.break`|Cancels a multiline input or resets out of a compound statement.|
|`.clear`|Resets the REPL session context (clears variables from memory).|
|`.editor`|Opens a multiline editor mode. Press `Ctrl + D` to finish and run it.|
|`.save <file>`|Saves your active REPL session history into a local file.|
|`.load <file>`|Reads and executes JavaScript code from a file into the active session.|
|`.exit`|Terminates the REPL session.|

### Node REPL vs. Browser Console

|Feature|Node.js REPL|Browser DevTools Console|
|---|---|---|
|**Environment**|Operating system / Terminal|Web Browser window|
|**Global Scope**|`global`, `globalThis`|`window`, `document`|
|**DOM APIs**|None (`document` throws `ReferenceError`)|Full access (`document.querySelector`)|
|**OS Access**|File system (`fs`), OS info (`os`), child processes|Sandboxed; no direct local filesystem access|

### Running a Node.js File

To run a JavaScript file on your machine using Node.js, pass the file path directly to the `node` CLI command in your terminal:

Bash

```
node app.js
```

You can omit the `.js` extension—Node resolves it automatically:

Bash

```
node app
```

### The `process` Global Object

`process` is a built-in, global object available everywhere in Node.js without needing an import. It provides information about, and control over, the currently running Node.js runtime process:

- **`process.version`**: The running Node.js version string.
    
- **`process.cwd()`**: Current Working Directory (the folder where the terminal ran the command).
    
- **`process.env`**: An object containing all system environment variables (e.g., `process.env.PORT`, `process.env.NODE_ENV`).
    
- **`process.exit(code)`**: Terminates the active process immediately (`0` = clean exit, `1` = error/abnormal exit).
    
- **`process.memoryUsage()`**: Returns a memory consumption snapshot (heap used, heap total, external).
    

### Command-Line Arguments: `process.argv`

`process.argv` is an array containing all command-line arguments passed when launching the Node process.

Create a file called `args.js`:

JavaScript

```
// args.js
console.log(process.argv);
```

Run it with custom arguments:

Bash

```
node args.js apples bananas 42
```

Output:

JavaScript

```
[
  '/home/joyboy/.nvm/versions/node/v22.0.0/bin/node', // Index 0: Absolute path to the node binary
  '/home/joyboy/args.js',                              // Index 1: Absolute path to the executed script
  'apples',                                          // Index 2: First custom argument
  'bananas',                                         // Index 3: Second custom argument
  '42'                                               // Index 4: Third custom argument (always parsed as a String!)
]
```

#### Extracting Custom Arguments

Because the first two elements are always the binary path and script path, use `Array.prototype.slice(2)` to extract user-supplied arguments:

JavaScript

```
const userArgs = process.argv.slice(2);
console.log(userArgs); // ['apples', 'bananas', '42']
```

### Module Systems: CommonJS vs. ES Modules (ESM)

Node.js supports two distinct module architectures:

- **CommonJS (CJS):** Node's traditional default (`require` and `module.exports`). Works out of the box in `.js` or `.cjs` files.
    
- **ES Modules (ESM):** The modern ECMAScript standard (`import` and `export`). Used by setting `"type": "module"` in your `package.json`, or by using the `.mjs` file extension.
    

### Exporting and Importing in Files (CommonJS)

#### Method 1: Exporting an Object or Function (`module.exports`)

Create a math utility file `math.js`:

JavaScript

```
// math.js
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
const PI = 3.14159;

// Exporting single entity, function, or an aggregated object
module.exports = {
  add,
  multiply,
  PI
};
```

Import it inside `index.js`:

JavaScript

```
// index.js
// 1. Require entire object
const math = require('./math');
console.log(math.add(5, 3)); // 8

// 2. Destructure directly on import
const { multiply, PI } = require('./math');
console.log(multiply(2, 4)); // 8
console.log(PI);            // 3.14159
```

#### Method 2: The `exports` Shortcut

`exports` is simply a reference pointing to `module.exports`:

JavaScript

```
// utils.js
exports.greet = (name) => `Hello, ${name}!`;
exports.logDate = () => console.log(new Date().toISOString());

// ⚠️ GOTCHA: Never reassign `exports = ...` directly!
// Doing `exports = { ... }` breaks the reference to `module.exports`.
// Always use `module.exports = { ... }` if replacing the entire export object.
```

### Exporting and Importing in Files (ES Modules)

To use standard `import`/`export` syntax, initialize a `package.json` with `"type": "module"` (explained below).

JavaScript

```
// math.js (ESM)
export const add = (a, b) => a + b;
export const PI = 3.14159;

export default function logResult(val) {
  console.log("Result:", val);
}
```

JavaScript

```
// index.js (ESM)
// Note: In ESM, local relative imports require the explicit file extension (.js)
import logResult, { add, PI } from './math.js';

logResult(add(10, PI));
```

### Exporting and Importing Entire Directories

When you require a directory rather than a specific file, Node checks for an entry point called `index.js` inside that folder automatically:

Plaintext

```
my-project/
├── index.js
└── shapes/
    ├── circle.js
    ├── square.js
    └── index.js   <-- Aggregator entry point
```

#### Step 1: Define individual files

JavaScript

```
// shapes/circle.js
module.exports = { area: (r) => Math.PI * r * r };

// shapes/square.js
module.exports = { area: (s) => s * s };
```

#### Step 2: Aggregate inside `shapes/index.js`

JavaScript

```
// shapes/index.js
const circle = require('./circle');
const square = require('./square');

module.exports = {
  circle,
  square
};
```

#### Step 3: Require the directory directly

JavaScript

```
// index.js
// Node automatically locates ./shapes/index.js
const shapes = require('./shapes');

console.log(shapes.circle.area(3));
console.log(shapes.square.area(4));
```

### What is NPM?

**NPM (Node Package Manager)** is two things:

1. **The Public Registry:** A massive online registry/database of open-source libraries and command-line tools.
    
2. **The CLI Client:** The command-line tool bundled with Node that allows you to install, update, and manage project dependencies.
    

### Initializing a Project: `package.json`

The `package.json` file is the central manifest of a Node application. It records project metadata, scripts, configuration, and dependencies.

Generate a new `package.json`:

Bash

```
# Interactive prompt
npm init

# Default configuration (skips questions)
npm init -y
```

#### Structure of `package.json`

JSON

```
{
  "name": "my-node-app",
  "version": "1.0.0",
  "description": "Learning Node.js",
  "main": "index.js",
  "type": "commonjs", 
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "nodemon": "^3.1.0"
  }
}
```

- **`scripts`**: Custom terminal shortcuts. Run using `npm run <name>` (or `npm start` / `npm test` without "run").
    
- **`dependencies`**: Packages mandatory for production runtime.
    
- **`devDependencies`**: Packages needed only during local development/testing (e.g., test runners, linters, hot-reload tools).
    
- **`package-lock.json`**: An automatically generated snapshot storing exact dependency trees and cryptographic hashes to guarantee deterministic builds across machines.
    

### Installing Packages

- **Install a production dependency:**
    
    Bash
    
    ```
    npm install <package-name>
    # Short syntax:
    npm i express
    ```
    
- **Install a development dependency (`--save-dev` or `-D`):**
    
    Bash
    
    ```
    npm i -D nodemon
    ```
    
- **Reinstall all dependencies:**
    
    If you clone a repo from GitHub (which does not include the heavy `node_modules` directory), restore everything specified in `package.json`:
    
    Bash
    
    ```
    npm install
    ```
    
- **Uninstall a package:**
    
    Bash
    
    ```
    npm uninstall <package-name>
    ```
    

### Local vs. Global Installations

|**Characteristic**|**Local Installation (npm i <pkg>)**|**Global Installation (npm i -g <pkg>)**|
|---|---|---|
|**Install Target**|Local `./node_modules` inside the active project directory.|User root (`~/.nvm/...` or `/usr/local/lib/node_modules`).|
|**Scope**|Available **only** to that specific project codebase.|Available system-wide via the terminal shell.|
|**Tracking**|Tracked inside the project's `package.json`.|Not tracked in project files.|
|**Typical Use Cases**|Libraries your code imports directly: `express`, `lodash`, `dotenv`, `cors`.|Command-line CLI tools and process runners: `pm2`, `create-react-app`, `npm-check-updates`.|

> **Modern Best Practice:** Avoid installing command-line tools globally whenever possible. Instead, run executable packages on demand without polluting your machine using **`npx`**:
> 
> Bash
> 
> ```
> npx cowsay "Hello Node.js!"
> ```

### Summary: Requiring Core vs. External vs. Local Modules

Node uses three distinct resolution paths depending on how the import string is formatted:

JavaScript

```
// 1. Built-in Core Modules (No './', resolved internally by Node binary)
const fs = require('fs');
const path = require('path');

// 2. External NPM Packages (No './', resolved inside local 'node_modules/')
const express = require('express');
const lodash = require('lodash');

// 3. Local Files and Directories (Requires relative path './' or '../')
const myHelper = require('./utils');
const database = require('../config/db');
```