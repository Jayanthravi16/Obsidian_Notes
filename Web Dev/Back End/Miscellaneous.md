# GET vs POST, Handling Form Data in Express, and JavaScript OOP — Complete Guide

Two big topics bundled together: (1) HTTP methods and how Express handles incoming data, and (2) how objects, prototypes, and classes actually work in JavaScript — with the factory functions section expanded in more depth. Every section has code + an interview angle.

---

# PART A — GET vs POST

## 1. The core difference

|Aspect|GET|POST|
|---|---|---|
|Purpose|**Retrieve** data|**Submit/create** data|
|Data location|Appended to the URL as a query string (`?key=value`)|Sent in the **request body**, invisible in the URL|
|Visibility|Visible in browser history, server logs, bookmarks|Not visible in the URL (though still visible on the wire unless HTTPS)|
|Idempotent?|Yes — calling it repeatedly has no additional side effect|No (by convention) — POST typically creates a new resource each time|
|Cacheable?|Yes, by default|No, by default|
|Data size limit|Practically limited (~2000 chars, browser/server dependent)|Effectively unlimited (server-config dependent)|
|Can send files/binary?|No|Yes|
|Safe for sensitive data?|No — passwords in a query string leak into logs/history|Better — body isn't logged/bookmarked the same way (still needs HTTPS for real safety)|

## 2. GET in Express

```js
app.get("/search", (req, res) => {
  const { q } = req.query; // data comes from the URL: /search?q=shoes
  res.send(`You searched for: ${q}`);
});
```

No special middleware needed — `req.query` is parsed by Express core automatically for every request.

## 3. POST in Express — and why you need it at all

Any time you're **creating** something (a new user, a comment, a login submission, an uploaded file) you use POST, because:

1. GET data sits in the URL — completely unsuitable for passwords, long text, or file uploads.
2. Browsers/proxies cache and log GET URLs, which is a security and correctness problem for anything that changes server state.
3. Semantically, REST convention says GET must never have side effects (it should be "safe"); POST is explicitly for state-changing/creating operations.

```html
<!-- views/login.ejs -->
<form action="/login" method="POST">
  <input type="text" name="username">
  <input type="password" name="password">
  <button type="submit">Login</button>
</form>
```

```js
app.post("/login", (req, res) => {
  console.log(req.body); // { username: '...', password: '...' }
  res.send("Login received");
});
```

**But this won't work by default** — `req.body` will be `undefined` unless you add body-parsing middleware. That's the next section.

### Interview points

- **Q: Is GET "less secure" than POST?** Not inherently more or less encrypted (HTTPS protects both equally on the wire) — but GET exposes data in URLs, browser history, and server access logs, which is why sensitive data should never travel via GET.
- **Q: What does "idempotent" mean, and which is idempotent?** An idempotent operation produces the same result no matter how many times you repeat it. GET (and PUT, DELETE by convention) are idempotent; POST is not — submitting the same "create a comment" POST twice typically creates two comments.
- **Q: Can you send a body with GET?** Technically the HTTP spec doesn't forbid it, but it's non-standard, unsupported by many servers/proxies, and Express's own `req.body` parsing isn't guaranteed to work with GET — treat GET as "no body" in practice.

---

## 4. Parsing form data: `express.urlencoded()`

HTML `<form>` submissions (without `enctype="multipart/form-data"`) send data in **URL-encoded** format by default — literally the same `key=value&key2=value2` format as a query string, just placed in the request body instead of the URL.

```js
app.use(express.urlencoded({ extended: true }));
```

- This is **built-in Express middleware** (wraps the `body-parser` library internally since Express 4.16+ — you don't need to `npm install body-parser` separately anymore).
- `extended: true` allows parsing of rich/nested objects and arrays using the `qs` library (e.g. `user[name]=Adam&user[age]=20` becomes `{ user: { name: 'Adam', age: '20' } }`). `extended: false` uses the simpler built-in `querystring` module and only supports flat key-value pairs. **`true` is almost always what you want** unless you have a specific reason not to.
- Without this middleware, a form POST leaves `req.body` as `undefined`, and any code that does `req.body.username` throws `Cannot read properties of undefined`.

```js
app.use(express.urlencoded({ extended: true }));

app.post("/login", (req, res) => {
  const { username, password } = req.body;
  res.send(`Welcome ${username}`);
});
```

### What the raw request actually looks like on the wire

```
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=adam&password=1234
```

`express.urlencoded()` reads that raw body stream, decodes percent-encoding (`%20` → space, etc.), and turns it into the `req.body` object.

## 5. Parsing JSON data: `express.json()`

When your client is a frontend JS app (`fetch`, `axios`) rather than an HTML form, it typically sends JSON instead:

```js
// Client side (e.g. in app.js served statically)
fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Adam", age: 20 })
});
```

```js
app.use(express.json());

app.post("/api/users", (req, res) => {
  console.log(req.body); // { name: 'Adam', age: 20 } — already a real JS object
  res.status(201).json({ created: true });
});
```

- `express.json()` reads the raw request body, checks `Content-Type: application/json`, and runs `JSON.parse()` on it internally, attaching the result to `req.body`.
- If `Content-Type` isn't set to `application/json`, this middleware **skips** parsing entirely (leaves `req.body` untouched for the next middleware to potentially handle) — this is a common gotcha: forgetting to set the header on the client means the server never parses the body.

### Registering both together (very common in real apps)

```js
app.use(express.json());                       // for JSON API requests
app.use(express.urlencoded({ extended: true })); // for HTML form submissions
```

Both can coexist — each only activates for requests whose `Content-Type` matches what it expects, so there's no conflict.

### File uploads — the one case neither of these handles

Neither `express.json()` nor `express.urlencoded()` can parse `multipart/form-data` (used for file uploads via `<form enctype="multipart/form-data">`). For that you need a separate library like `multer`:

```js
const multer = require("multer");
const upload = multer({ dest: "uploads/" });

app.post("/upload", upload.single("avatar"), (req, res) => {
  console.log(req.file); // uploaded file metadata
  console.log(req.body); // any other text fields in the same form
  res.send("Uploaded");
});
```

### Interview points

- **Q: What's the difference between `express.json()` and `express.urlencoded()`?** They parse different `Content-Type`s — `application/json` vs `application/x-www-form-urlencoded` — into the same destination, `req.body`. A request will only be parsed by whichever middleware matches its actual `Content-Type` header.
- **Q: Why is `extended: true` recommended for `express.urlencoded()`?** It enables parsing of nested objects/arrays (via the `qs` library) instead of only flat key-value string pairs, matching what most real forms/clients expect.
- **Q: What happens if you POST JSON but forget `app.use(express.json())`?** `req.body` stays `undefined` (or `{}` in some Express versions) — the raw body is never read/parsed, leading to confusing "why is my data missing" bugs. This is one of the most common real-world Express bugs.
- **Q: Why can't `express.json()`/`urlencoded()` handle file uploads?** Because file uploads use a fundamentally different body encoding (`multipart/form-data`, which mixes binary file data with text fields using boundary markers) — a different parser (`multer`, `busboy`) is needed to handle that binary/text mix correctly.

---

# PART B — Object-Oriented Programming in JavaScript

JS OOP is a favorite interview area because JavaScript's object model is fundamentally different from classical OOP languages (Java/C++) — it's **prototype-based**, not class-based, even though ES6 added `class` syntax that _looks_ classical.

## 1. Objects — the foundation

```js
const user = {
  name: "Adam",
  age: 20,
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
};

user.greet(); // "Hi, I'm Adam"
```

Every object is just a collection of key-value pairs (properties), where values can be primitives, other objects, or functions (called **methods** when they live on an object).

**Interview point:** `this` inside a regular method refers to whatever object the method was called _on_ — not necessarily where it was defined. This is a classic JS gotcha, especially relevant once we discuss classes below.

---

## 2. Factory Functions — expanded deep dive

A **factory function** is an ordinary function whose entire job is to **construct and return a new object**. No `new`, no `class`, no `this` — just a function that builds something and hands it back, the same way a factory in the real world takes raw materials in and produces a finished product out, on demand, repeatedly.

### 2.1 The basic pattern

```js
function createUser(name, age) {
  return {
    name,
    age,
    greet() {
      console.log(`Hi, I'm ${name}`);
    }
  };
}

const adam = createUser("Adam", 20);
const bob = createUser("Bob", 25);

adam.greet(); // "Hi, I'm Adam"
bob.greet();  // "Hi, I'm Bob"
```

Notice `greet` doesn't even need `this.name` here — it directly references the parameter `name` via **closure**. This is one of the biggest practical advantages of factory functions: since the returned object's methods close over the function's local variables, you never have to worry about `this` losing its binding (a very real, very common bug with regular methods/classes when passed around as callbacks — see 2.4 below).

### 2.2 Encapsulation / "private" variables via closures

This is arguably the single biggest reason experienced JS developers still reach for factory functions even in a codebase full of classes: **true privacy**, before JS had a native private-field syntax.

```js
function createBankAccount(owner, initialBalance) {
  let balance = initialBalance; // NOT exposed directly — truly private via closure

  return {
    owner,
    deposit(amount) {
      balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log("Insufficient funds");
        return balance;
      }
      balance -= amount;
      return balance;
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount("Adam", 100);
console.log(account.getBalance()); // 100
account.deposit(50);
console.log(account.getBalance()); // 150
console.log(account.balance); // undefined — no direct access at all, not even readable
```

There is **no way** to reach `balance` from outside except through the methods that were deliberately given access to it — not even by inspecting the object's own properties (`Object.keys(account)` would only show `owner`, `deposit`, `withdraw`, `getBalance`, never `balance`). Compare this to a class using `this.balance = initialBalance` — that would be a regular enumerable property, visible and directly mutable (`account.balance = 999999`) unless you specifically use ES2022 private fields (`#balance`) or an underscore convention (which is only a _convention_, not real enforcement).

### 2.3 Composability — combining behavior without inheritance chains

Factory functions make it very natural to build up an object's behavior by composing multiple smaller factories together, instead of extending a class hierarchy:

```js
function canEat(state) {
  return {
    eat() { console.log(`${state.name} is eating`); }
  };
}

function canBark(state) {
  return {
    bark() { console.log(`${state.name} says Woof!`); }
  };
}

function createDog(name) {
  const state = { name };
  return {
    ...state,
    ...canEat(state),
    ...canBark(state)
  };
}

const rex = createDog("Rex");
rex.eat();  // "Rex is eating"
rex.bark(); // "Rex says Woof!"
```

This is the **mixin pattern** — you assemble an object's capabilities from independent pieces (`canEat`, `canBark`) rather than forcing everything into a single-parent inheritance chain. It sidesteps the classic "multiple inheritance" limitation of class-based languages entirely, because you're just merging plain objects with the spread operator.

### 2.4 Why factory functions dodge the `this`-binding problem

This is one of the most common real interview/practical bugs, so it's worth seeing directly:

```js
class Counter {
  constructor() {
    this.count = 0;
  }
  increment() {
    this.count++;
    console.log(this.count);
  }
}

const counter = new Counter();
const btn = { onClick: counter.increment }; // method extracted, detached from its instance
btn.onClick(); // ❌ TypeError: Cannot read properties of undefined (reading 'count')
// because `this` inside increment() is now whatever btn.onClick() was called on — not `counter`
```

```js
function createCounter() {
  let count = 0;
  return {
    increment() {
      count++; // closure over `count`, not `this.count` — no binding issue possible
      console.log(count);
    }
  };
}

const counter2 = createCounter();
const btn2 = { onClick: counter2.increment };
btn2.onClick(); // ✅ 1 — works perfectly regardless of how/where it's called
```

Because the factory version never relies on `this` at all — it closes over local variables instead — you can freely pass `increment` around as a callback (to `setTimeout`, an event listener, `array.map`, anywhere) without ever worrying about losing its context. This single property is why factory functions remain popular in callback-heavy code (DOM event handlers, Node event emitters) even in modern codebases that otherwise use classes.

### 2.5 The trade-off: memory

```js
function createUserFactory(name) {
  return {
    name,
    greet() { console.log(`Hi, I'm ${name}`); } // NEW function object, every single call
  };
}

const users = [];
for (let i = 0; i < 100000; i++) {
  users.push(createUserFactory(`user${i}`));
}
// 100,000 separate `greet` function objects now sit in memory
```

Compare with a prototype/class-based approach:

```js
class UserClass {
  constructor(name) { this.name = name; }
  greet() { console.log(`Hi, I'm ${this.name}`); } // lives ONCE on UserClass.prototype
}

const users2 = [];
for (let i = 0; i < 100000; i++) {
  users2.push(new UserClass(`user${i}`));
}
// only ONE `greet` function exists, shared via the prototype chain by all 100,000 instances
```

This is the real, measurable cost of the factory pattern at scale: every object gets its **own copy** of every method defined inside the factory, whereas prototype/class methods are defined once and shared. For a handful of objects this is irrelevant; for tens of thousands of instances, it becomes a genuine memory consideration.

### 2.6 A middle-ground pattern: factory function + shared prototype

You can actually get both benefits — encapsulation-style creation _and_ shared methods — by manually wiring a factory function to a shared prototype object with `Object.create()`:

```js
const userMethods = {
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
};

function createUser(name, age) {
  const user = Object.create(userMethods); // shares userMethods, doesn't copy it
  user.name = name;
  user.age = age;
  return user;
}

const adam = createUser("Adam", 20);
const bob = createUser("Bob", 25);

adam.greet(); // "Hi, I'm Adam"
console.log(adam.greet === bob.greet); // true — same function in memory, not duplicated
```

This hybrid is less common in day-to-day code than plain classes, but it's a great thing to bring up in an interview: it demonstrates you understand _why_ prototypes exist and that factory functions and prototypes aren't mutually exclusive — `class` is simply the standardized, ergonomic version of wiring this up yourself.

### 2.7 Interview points specific to factory functions

- **Q: What's the core difference between a factory function and a constructor function?** A factory function is a plain function that explicitly builds and `return`s a new object — no `new`, no `this` required. A constructor function relies on the `new` keyword to implicitly create the object and bind `this` to it.
- **Q: How do factory functions achieve "private" data?** Through **closures** — variables declared inside the factory function are only accessible to the inner functions (methods) that reference them; there is no property on the returned object exposing them directly, unlike `this.someField` in a class.
- **Q: What's the biggest downside of factory functions at scale?** Memory — every object produced gets its own independent copy of every method defined inside the factory, unlike prototype/class methods which are defined once and shared across all instances via the prototype chain.
- **Q: Why are factory functions well-suited to callback-heavy code?** Because their methods rely on closures over local variables instead of `this`, they can be detached, passed around, and invoked in any context without losing access to their data — completely avoiding the classic "lost `this` binding" bug common with class methods used as callbacks.
- **Q: Can factory functions support "inheritance"?** Not in the classical sense (no `extends`), but they support **composition** just as well or better — combining multiple smaller factories' returned objects together (often via the spread operator or `Object.assign`), commonly called the mixin pattern.

---

## 3. Constructor Functions and the `new` Operator

```js
function User(name, age) {
  this.name = name;
  this.age = age;
}

User.prototype.greet = function() {
  console.log(`Hi, I'm ${this.name}`);
};

const adam = new User("Adam", 20);
adam.greet(); // "Hi, I'm Adam"
```

### What `new` actually does, step by step

When you write `new User("Adam", 20)`, JavaScript performs **four** implicit steps:

1. Creates a brand-new empty object: `{}`.
2. Sets that new object's internal `[[Prototype]]` link to `User.prototype` (this is what makes `adam.greet` findable later).
3. Calls `User.call(newObj, "Adam", 20)` — runs the constructor function with `this` bound to the new object, so `this.name = name` assigns onto the new object.
4. If the constructor doesn't explicitly `return` an object of its own, `new` automatically returns the object created in step 1.

You can manually simulate this to prove you understand it (a common interview exercise: _"implement your own `new`"_):

```js
function myNew(Constructor, ...args) {
  const obj = Object.create(Constructor.prototype); // steps 1 + 2
  const result = Constructor.apply(obj, args);       // step 3
  return (typeof result === "object" && result !== null) ? result : obj; // step 4
}

const adam2 = myNew(User, "Adam", 20);
adam2.greet(); // "Hi, I'm Adam"
```

### Interview points

- **Q: What happens if you call a constructor function _without_ `new`?** `this` inside the function would refer to the global object (`window`/`globalThis`) in non-strict mode, or be `undefined` in strict mode/modules — silently corrupting globals or throwing an error, rather than creating a new object. This is exactly why ES6 classes **forbid** calling them without `new` (throws `TypeError: Class constructor cannot be invoked without 'new'`) — a deliberate safety improvement over plain constructor functions.
- **Q: Why put `greet` on `User.prototype` instead of inside the constructor?** So every instance shares the _same_ function in memory instead of each instance getting its own copy — directly solving the factory-function memory problem above.

---

## 4. Prototypes and the Prototype Chain

Every JS object has an internal, hidden link — `[[Prototype]]` — to another object (or `null`). Property/method lookups that fail on the object itself automatically continue up this chain.

```js
function Animal(name) {
  this.name = name;
}
Animal.prototype.eat = function() {
  console.log(`${this.name} is eating`);
};

const dog = new Animal("Rex");
dog.eat(); // "Rex is eating"

console.log(dog.hasOwnProperty("eat"));      // false — eat is NOT on dog itself
console.log(Object.getPrototypeOf(dog) === Animal.prototype); // true
console.log(dog.__proto__ === Animal.prototype); // true (older, discouraged way to access it)
```

### The chain in action

```js
console.log(dog.__proto__);              // Animal.prototype
console.log(dog.__proto__.__proto__);    // Object.prototype (base of nearly everything)
console.log(dog.__proto__.__proto__.__proto__); // null — chain ends here
```

When you call `dog.eat()`:

1. JS checks if `dog` itself has an `eat` property — no.
2. JS checks `dog`'s prototype (`Animal.prototype`) — yes, found, executes it with `this = dog`.

If it weren't found there either, JS would continue up to `Object.prototype`, and finally to `null`, at which point it throws `TypeError: dog.eat is not a function`.

### `Object.create()` — building the prototype chain directly

```js
const animalBase = {
  eat() {
    console.log(`${this.name} is eating`);
  }
};

const dog2 = Object.create(animalBase);
dog2.name = "Rex";
dog2.eat(); // "Rex is eating"
```

`Object.create(proto)` creates a brand-new object whose `[[Prototype]]` is _exactly_ the object you pass in — this is the most direct, low-level way to set up prototypal inheritance, and it's actually what `new` does internally in step 1/2 above.

### Interview points

- **Q: What's the difference between `__proto__` and `prototype`?** `prototype` is a property that exists **on functions** (specifically constructor functions) — it's the object that will become the `[[Prototype]]` of instances created via `new`. `__proto__` is an accessor property that exists **on every object**, exposing its own actual `[[Prototype]]` link. So: `dog.__proto__ === Animal.prototype` is true, but `dog.prototype` is `undefined` (`dog` isn't a function).
- **Q: Why is `hasOwnProperty` important when iterating objects?** `for...in` loops traverse the **entire prototype chain**, including inherited properties — `hasOwnProperty` lets you filter to only the object's _own_ properties, avoiding accidental iteration over inherited methods.
- **Q: Is JS "really" prototype-based even when you use `class`?** Yes — `class` is syntactic sugar. Under the hood, class methods still end up on `SomeClass.prototype`, and instances still get linked via the same `[[Prototype]]` mechanism described above.

---

## 5. ES6 `class` Syntax

```js
class Animal {
  constructor(name) {
    this.name = name;
  }

  eat() {
    console.log(`${this.name} is eating`);
  }

  static compare(a1, a2) {
    return a1.name === a2.name;
  }
}

const dog = new Animal("Rex");
dog.eat(); // "Rex is eating"
```

- `class` is **syntactic sugar over prototypes/constructor functions** — `Animal` under the hood is still a function, `eat` still lives on `Animal.prototype`, and `new` still performs the exact 4 steps described earlier.
- `constructor()` is the special method that runs when you call `new Animal(...)` — equivalent to the body of the old-style `function Animal(name) { this.name = name; }`.
- `static` methods (`Animal.compare`) belong to the **class itself**, not to instances — you call `Animal.compare(a, b)`, not `dog.compare(...)`. Common for utility/factory-style methods related to the class but not needing a specific instance.

### Key differences from constructor functions

- Class declarations are **not hoisted** the same way function declarations are (they exist in a "temporal dead zone" — you can't use a class before its declaration in code, unlike a `function` which can be called before its textual definition due to hoisting).
- Calling a class **without** `new` throws a `TypeError` immediately (safer than plain constructor functions, as noted above).
- Everything inside a `class` body runs in **strict mode** automatically, even without `"use strict"`.

**Interview point:** Q: _If `class` is "just" syntactic sugar, why did JS add it at all?_ Readability and safety: it enforces `new`, groups constructor + methods + statics in one clear block, and standardizes patterns (like `super`, below) that were verbose and error-prone to write manually with raw prototypes.

---

## 6. Inheritance

### 6a. Prototypal inheritance (pre-ES6 style)

```js
function Animal(name) {
  this.name = name;
}
Animal.prototype.eat = function() {
  console.log(`${this.name} is eating`);
};

function Dog(name, breed) {
  Animal.call(this, name); // manually invoke the "parent constructor"
  this.breed = breed;
}

// Manually link Dog's prototype chain to Animal's
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog; // fix constructor reference

Dog.prototype.bark = function() {
  console.log(`${this.name} says Woof!`);
};

const rex = new Dog("Rex", "Labrador");
rex.eat();  // inherited from Animal.prototype → "Rex is eating"
rex.bark(); // own method → "Rex says Woof!"
```

This is exactly the kind of boilerplate `class`/`extends` was introduced to eliminate.

### 6b. `class` inheritance with `extends` and `super`

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  eat() {
    console.log(`${this.name} is eating`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // MUST call super() before using `this` — runs Animal's constructor
    this.breed = breed;
  }
  bark() {
    console.log(`${this.name} says Woof!`);
  }
  eat() {
    super.eat();          // call the parent's version first
    console.log("...specifically, dog food");
  }
}

const rex = new Dog("Rex", "Labrador");
rex.eat();  // "Rex is eating" then "...specifically, dog food"
rex.bark(); // "Rex says Woof!"

console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true — inheritance chain confirmed
```

- **`extends`** sets up the prototype chain automatically: `Dog.prototype.__proto__ === Animal.prototype`.
- **`super(name)`** inside the constructor calls the parent class's constructor — **mandatory** before you can use `this` in a derived class's constructor; skipping it throws `ReferenceError: Must call super constructor before accessing 'this'`.
- **`super.eat()`** inside a regular method calls the parent's version of that method specifically — useful for _extending_ rather than fully replacing parent behavior (as shown in the overridden `eat()` above).

### Interview points

- **Q: Why must `super()` be called before `this` in a derived class constructor?** Because in class-based inheritance, the _parent_ constructor is responsible for actually creating/initializing `this` — the derived class doesn't have a valid `this` to use until the parent's constructor has run.
- **Q: What does `instanceof` actually check?** Whether the object's prototype chain contains the given constructor's `.prototype` anywhere along it — `rex instanceof Animal` walks up `rex → Dog.prototype → Animal.prototype` and finds a match.
- **Q: Difference between overriding and calling `super.method()`?** Overriding fully replaces the parent's method (define `eat()` on `Dog` with no `super.eat()` call and the parent version is entirely shadowed for `Dog` instances). Calling `super.eat()` first, then adding more logic, extends rather than replaces the behavior.
- **Q: Is multiple inheritance possible in JS?** No — `extends` only supports a single parent class (single inheritance), same as Java. JS achieves multiple-inheritance-like behavior via **mixins** (composing behavior from multiple plain objects/functions) rather than a language-level multiple-inheritance feature.

---

## 7. Quick comparison: Factory Functions vs Constructor Functions vs Classes

||Factory Function|Constructor Function|ES6 Class|
|---|---|---|---|
|Syntax|Plain function returning an object|Function used with `new`|`class` keyword|
|Needs `new`?|No|Yes (required to work correctly)|Yes (enforced — throws without it)|
|Methods shared across instances?|No (duplicated per object) unless manually using a shared prototype object|Yes, via `.prototype`|Yes, via `.prototype` (automatic)|
|`this`-binding risk|None (no `this` used)|Yes, if called without `new` or method detached|Lower creation risk, but detached methods still lose `this` like constructor functions|
|Private data|True privacy via closures|Not private by default (needs `#field` syntax)|Not private by default (needs `#field` syntax)|
|Inheritance mechanism|Manual composition/closures (mixins)|Manual (`Object.create`, `.call()`)|`extends` + `super` (built-in)|

---

## 8. Consolidated OOP interview cheat sheet

- **JS is prototype-based, not class-based** — `class` is syntactic sugar; everything ultimately resolves through the `[[Prototype]]` chain.
- **`new` performs 4 steps**: create object → link its prototype → run constructor with `this` bound to it → return the object (unless the constructor explicitly returns a different object).
- **Methods belong on the prototype, not the instance**, for memory efficiency — one shared function, looked up via the chain, instead of one copy per object. Factory functions are the clearest illustration of the cost of _not_ doing this.
- **Factory functions give real privacy via closures** — no native class field can match this without the newer `#privateField` syntax, and even that is a different mechanism (enforced by the engine, not by closures).
- **`hasOwnProperty()`** distinguishes an object's own properties from ones inherited via the prototype chain; `for...in` walks the whole chain, `Object.keys()`/`Object.entries()` only return own enumerable properties.
- **Calling a constructor function without `new`** silently misbehaves (wrong `this`); calling a `class` without `new` throws immediately — a deliberate safety fix in ES6.
- **`super()` must run before `this`** in a derived class's constructor — the parent is responsible for initializing the instance first.
- **Static methods/properties** belong to the class/constructor itself, not instances — used for utility functions logically related to the class (e.g. `Array.isArray()`, `Object.keys()` are exactly this pattern on built-in classes).
- **Factory functions avoid `this` entirely** by using closures — a good choice when you want simplicity, real encapsulation, or need methods that survive being detached and passed around as callbacks (event handlers, `setTimeout`, etc.) without losing context.