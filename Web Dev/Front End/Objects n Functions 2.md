### 1. The `this` Keyword in JavaScript

The `this` keyword refers to the **object executing the current function or method**. Its value is determined dynamically by **how** a function is called:

- **Inside an Object Method:** `this` refers to the parent object that owns/calls the method.
    
- **Standalone Function (Global Scope):** `this` refers to the global object (`window` in browsers), or `undefined` in strict mode.
    
- **Inside an Arrow Function:** Arrow functions do **not** have their own `this`; they inherit it lexically from the surrounding scope.
    

JavaScript

```
const student = {
  name: "Alex",
  marks: 92,
  // Regular method: 'this' refers to 'student'
  getDetails() {
    return `${this.name} scored ${this.marks}%`;
  }
};

console.log(student.getDetails()); // "Alex scored 92%"
```

```
const student = {

name : "Jayant",

age : 23,

eng : 95,

math : 90,

phy : 96,

getAvg(){

let avg = (this.eng+this.math+this.phy)/3;

console.log(`${this.name} got Average Marks = ${this.avg}`);

}

} // student.getAvg() returns the average 
```

### 2. Arrow Functions (ES6)

Arrow functions provide a clean, concise syntax for writing function expressions using the `=>` token.

- **Basic Syntax:**
    
    JavaScript
    
    ```
    const add = (a, b) => {
      return a + b;
    };
    ```
    
- **Implicit Return:** If the function body consists of a single expression, omit `{}` and the `return` keyword:
    
    JavaScript
    
    ```
    const square = n => n * n;
    console.log(square(5)); // 25
    ```

```
	const mul = (a,b) =>{
		a*b
	};
```
    
- **Lexical `this` Behavior (Important Gotcha):**
    
    Arrow functions inherit `this` from their parent execution context rather than binding to the object executing them. Avoid using arrow functions for object methods that rely on `this`:
    
    JavaScript
    
    ```
    const car = {
      speed: 120,
      // ❌ Arrow function inherits outer global 'this'
      showSpeed: () => console.log(this.speed)
    };
    
    car.showSpeed(); // undefined
    ```
    

### 3. Error Handling with `try...catch`

The `try...catch` statement handles runtime errors gracefully so that unexpected exceptions do not crash the entire script.

- **`try` Block:** Encloses the code that might potentially throw an error.
    
- **`catch` Block:** Executes only if an error is thrown inside the `try` block.
    
- **`finally` Block (Optional):** Always executes, regardless of whether an error occurred.
    

JavaScript

```
function parseData(jsonString) {
  try {
    const data = JSON.parse(jsonString);
    console.log("Parsed successfully:", data);
  } catch (error) {
    // Graceful fallback on error
    console.error("Failed to parse JSON:", error.message);
  } finally {
    console.log("Parsing attempt finished.");
  }
}

parseData('{"valid": true}'); // Parses successfully
parseData("invalid json");     // Caught by catch block without crashing
```


```
console.log("a");
console.log("b");
try{
	console.log(a);
}
catch(err){
	console.log("caught an error... a is not defined");
	console.log(err);
}
console.log("C");
```
#### Manually Throwing Errors (`throw new Error()`)

Trigger custom exceptions to halt bad input:

JavaScript

```
function setAge(age) {
  if (age < 0) {
    throw new Error("Age cannot be a negative number.");
  }
  return age;
}

try {
  setAge(-5);
} catch (err) {
  console.warn(err.message); // "Age cannot be a negative number."
}
```

### Summary Reference

| **Feature**         | **Primary Purpose**                        | **Key Rule**                                                        |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| **`this`**          | Contextual reference to the calling object | Value depends on invocation; arrow functions lack their own `this`. |
| **Arrow Functions** | Shorter function syntax                    | Use concise syntax `() => ...`; inherits `this` lexically.          |
| **`try...catch`**   | Catch and handle runtime exceptions        | Keeps applications running during unexpected failures.              |



## Window 

The **`window` object** represents the browser window containing the DOM document and serves as the **global object** in client-side JavaScript.

Any global variable, global function, or built-in browser API in the browser environment automatically becomes a property or method of `window`.

### 1. Global Scope & the `window` Object

When you declare functions or variables globally (specifically with `var`), they automatically attach to `window`:

JavaScript

```
var user = "Alex";
function sayHello() {
  return "Hello!";
}

// These are identical:
console.log(user);             // "Alex"
console.log(window.user);      // "Alex"

console.log(sayHello());       // "Hello!"
console.log(window.sayHello());// "Hello!"
```

> **Note on `let` & `const`:** Global variables declared with `let` and `const` do **not** become properties on the `window` object, though they are still globally accessible.

### 2. Common Built-in `window` Sub-Objects

The `window` object acts as an umbrella holding several key browser APIs:

- **`window.document` (DOM):** Represents the HTML document loaded in the window. Used to select and manipulate HTML/CSS elements.
    
    JavaScript
    
    ```
    window.document.title = "New Page Title";
    // Typically accessed directly as 'document'
    ```
    
- **`window.location` (BOM):** Contains information about the current URL and allows redirection.
    
    JavaScript
    
    ```
    console.log(window.location.href);     // Full URL
    // window.location.href = "https://google.com"; // Redirects page
    ```
    
- **`window.history`:** Represents the browser session history (navigation).
    
    JavaScript
    
    ```
    window.history.back();    // Go back one page
    window.history.forward(); // Go forward one page
    ```
    
- **`window.localStorage` & `window.sessionStorage`:** Storage mechanisms for saving key-value data directly in the browser.
    
    JavaScript
    
    ```
    window.localStorage.setItem("theme", "dark");
    ```
    

### 3. Key `window` Methods

Because `window` is global, you can call its methods directly without prepending `window.`:

#### A. Dialog Popups

- **`window.alert(msg)`**: Shows a basic popup message.
    
- **`window.prompt(msg)`**: Asks for text input from the user.
    
- **`window.confirm(msg)`**: Displays an OK/Cancel confirmation dialog.
    

#### B. Timers & Delays

- **`window.setTimeout(callback, delayMs)`**: Executes a function once after a specified number of milliseconds.
    
    JavaScript
    
    ```
    setTimeout(() => {
      console.log("Executed after 2 seconds");
    }, 2000);
    ```
    
- **`window.setInterval(callback, intervalMs)`**: Repeats a function continuously at specified time intervals.
    
    JavaScript
    
    ```
    const timerId = setInterval(() => {
      console.log("Tick every second");
    }, 1000);
    
    // Stop the interval
    clearInterval(timerId);
    ```
    

#### C. Viewport Dimensions

Inspect the visible browser window size:

JavaScript

```
console.log(window.innerWidth);  // Width of the viewport (excluding toolbars/scrollbars)
console.log(window.innerHeight); // Height of the viewport
```

### Summary Checklist

|**Concept**|**Description**|
|---|---|
|**Global Context**|All global functions and browser APIs live on `window`.|
|**Optional Prefix**|`window.alert()` and `alert()` refer to the exact same function.|
|**Environment Specific**|`window` exists only in **Browsers**. In **Node.js**, the global object is named `global`.|

### 1. `setTimeout` and `setInterval`

Both `setTimeout` and `setInterval` are asynchronous timer methods provided by the browser environment (`window` object).

#### A. `setTimeout()`

Executes a callback function **once** after waiting a specified delay in milliseconds ($1000\text{ ms} = 1\text{ second}$).

- **Syntax:** `const timerId = setTimeout(callback, delayInMs, ...args);`
    
- **Canceling:** Use `clearTimeout(timerId)` to cancel execution before the timer finishes.
    

JavaScript

```
console.log("Start");

const timerId = setTimeout(() => {
  console.log("Executed after 2 seconds");
}, 2000);

// To cancel:
// clearTimeout(timerId);
```

```
console.log("HI there ");
setTimeout(()=>{
	console.log("Apna College");
}, 4000);
console.log("Welcome to ");
```

#### B. `setInterval()`

Repeatedly executes a callback function at every fixed interval of time.

- **Syntax:** `const intervalId = setInterval(callback, intervalInMs, ...args);`
    
- **Stopping:** Use `clearInterval(intervalId)` to stop the recurring execution.
    

JavaScript

```
let count = 1;

const intervalId = setInterval(() => {
  console.log(`Tick ${count}`);
  count++;

  // Stop after 3 ticks
  if (count > 3) {
    clearInterval(intervalId);
    console.log("Timer stopped!");
  }
}, 1000);
```

```
setInterval( ()=>{
	console.log("Apna College");
}, 2000);
```
### 2. The `this` Keyword with Arrow Functions

Unlike traditional functions that bind their own `this` depending on how they are called, **arrow functions do not have their own `this` context**. Instead, they inherit `this` **lexically** from their parent enclosing scope at the time they are defined.

#### Code from the Image

JavaScript

```
const student = {
  name: "aman",
  marks: 95,
  prop: this, // global scope
  getName: function () {
    console.log(this);
    return this.name;
  },
  getMarks: () => {
    console.log(this); // parent's scope
    return this.marks;
  },
};
```

### Step-by-Step Explanation of the Code

- **`prop: this` (Line 4):**
    
    Object literals `{}` do not create a separate function scope. When this line runs in the global file execution context, `this` evaluates to the **global object** (`window` in browsers).
    
- **`getName: function () { ... }` (Lines 5–8):**
    
    This uses a traditional function expression. In standard functions, `this` is **dynamic** and bound to whichever object invoked the function. When called as `student.getName()`, `this` binds to `student`.
    
- **`getMarks: () => { ... }` (Lines 9–12):**
    
    This uses an arrow function. Arrow functions do not create their own `this` binding. Instead, they capture `this` **lexically** from where the function was created. The parent scope wrapping `student` is the global scope, so `this` resolves to `window`.
    

### Execution Output Comparison

JavaScript

```
// 1. Calling the traditional method:
console.log(student.getName());
// Logs: { name: 'aman', marks: 95, prop: Window, getName: f, getMarks: f }
// Returns: "aman"

// 2. Calling the arrow function method:
console.log(student.getMarks());
// Logs: Window { ... }
// Returns: undefined  (because window.marks does not exist)

// 3. Inspecting the property:
console.log(student.prop);
// Logs: Window { ... }
```

### Key Differences Between Normal Functions and Arrow Functions with `this`

|**Feature**|**Normal Function (getName)**|**Arrow Function (getMarks)**|
|---|---|---|
|**How `this` is determined**|**Dynamic**: Depends on _how_ the function is invoked.|**Lexical**: Inherited from the surrounding parent scope where it is defined.|
|**Inside an Object Method**|Points to the caller before the dot (`student`).|Points to the enclosing parent scope (`window`).|
|**Access to Object Properties**|Works (`this.name` $\rightarrow$ `"aman"`).|❌ Fails (`this.marks` $\rightarrow$ `undefined`).|
|**Best Used For**|Object methods that need to access `this`.|Callbacks (e.g., inside `setTimeout`, `.map()`, `.filter()`) where you want to retain the outer `this`.|

### Code from the Image

JavaScript

```
const student = {
  name: "aman",
  marks: 95,
  prop: this, // global scope
  getName: function () {
    console.log(this);
    return this.name;
  },
  getMarks: () => {
    console.log(this); // parent's scope -> window
    return this.marks;
  },
  getInfo1: function () {
    setTimeout(() => {
      console.log(this); // student
    }, 2000);
  },
  getInfo2: function () {
    setTimeout(function () {
      console.log(this); // window
    }, 2000);
  },
};
```

### Step-by-Step Explanation of `getInfo1` vs `getInfo2`

The additions in this code specifically contrast how callbacks handle `this` inside asynchronous functions like `setTimeout`:

#### 1. `getInfo1` — Arrow Function Callback (Lines 13–17)

- `getInfo1` is a regular method, so when `student.getInfo1()` is called, its `this` points to the **`student`** object.
    
- Inside `getInfo1`, `setTimeout` receives an **arrow function** `() => { ... }`.
    
- Arrow functions **inherit `this` lexically** from their enclosing parent function (`getInfo1`).
    
- **Result:** After 2 seconds, `console.log(this)` prints the **`student`** object.
    

#### 2. `getInfo2` — Regular Function Callback (Lines 18–22)

- Inside `getInfo2`, `setTimeout` receives a **traditional function** `function () { ... }`.
    
- Regular functions define their own `this` based on how they are invoked.
    
- Because the browser runtime (the timer API) invokes this callback independently without an object caller (e.g., as a standalone callback), `this` defaults to the **global `window` object**.
    
- **Result:** After 2 seconds, `console.log(this)` prints the **`window`** object.
    

### Output Comparison

JavaScript

```
// Calling getInfo1
student.getInfo1();
// After 2 seconds:
// { name: 'aman', marks: 95, prop: Window, ... }  <-- student object

// Calling getInfo2
student.getInfo2();
// After 2 seconds:
// Window { ... }                                  <-- global window object
```

### Summary Rule

- **Direct Object Methods:** Use **regular functions** (`getName`) so `this` points to the object itself.
    
- **Callbacks Inside Methods (e.g., Timers, Event Listeners):** Use **arrow functions** (`getInfo1`) so `this` is preserved from the parent method instead of resetting to `window`.
### 3. Combining Timers with `this` (Arrow Function vs Regular Function)

A classic problem in JavaScript happens when using `setTimeout` or `setInterval` inside an object method:

#### The Problem: Traditional Functions in Timers

In a regular function callback, the function is executed by the timer runtime (global context), causing `this` to point to the global `window` object instead of the parent instance:

JavaScript

```
const user = {
  name: "Alex",
  showDelayedName() {
    setTimeout(function () {
      // ❌ 'this' refers to the global window, not 'user'
      console.log(`Hello, ${this.name}`); 
    }, 1000);
  }
};

user.showDelayedName(); // Output: "Hello, undefined"
```

#### The Solution: Arrow Functions Preserve Lexical `this`

Because arrow functions inherit `this` from the outer scope, `this` inside the timer correctly refers to the `user` object:

JavaScript

```
const user = {
  name: "Alex",
  showDelayedName() {
    //  Arrow function inherits 'this' from showDelayedName (which is 'user')
    setTimeout(() => {
      console.log(`Hello, ${this.name}`);
    }, 1000);
  }
};

user.showDelayedName(); // Output: "Hello, Alex" (after 1s)
```

### Summary Checklist

|**Feature**|**Regular Function**|**Arrow Function**|
|---|---|---|
|**`this` Binding**|Determined dynamically at invocation time|Lexically inherited from enclosing scope|
|**Inside Object Methods**|Points to the calling object|Inherits global scope (avoid for methods)|
|**Inside Timers (`setTimeout`)**|Loses context; defaults to `window`|Retains outer object reference|

## Print Hello World 5 times with 2 sec interval inbetween

```
let count = 0; 
const intervalId = setInterval(() => { 
	count++; 
	console.log(`Hello World (${count})`); 
	if (count === 5) { 
		clearInterval(intervalId); // Stops repeating after 5 times 
		console.log("Stopped interval.");
	} 
}, 2000);
```

Another way,

```
let id=setInterval(()=>{
	console.log("Hello World");
}, 2000);

setTimeout(()=>{
	clearInterval(id);
	console.log("Clear Interval ran")
}, 10000);
```
