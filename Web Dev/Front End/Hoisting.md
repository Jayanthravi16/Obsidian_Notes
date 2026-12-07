Hoisting is JavaScript's default behavior of allocating memory for variable and function declarations during the **creation phase** of the execution context, before any code is executed.

Conceptually, it feels as if declarations are "hoisted" (lifted) to the very top of their containing scope, though the actual physical source code stays right where you wrote it.

### How the JS Engine Handles Hoisting

When JavaScript runs a script, it executes in two phases:

1. **Creation/Compilation Phase:** The engine parses the code, sets up the scope chain, and allocates memory slots for variables and functions.
    
2. **Execution Phase:** The engine processes statements line by line, assigns values, and executes functions.
    

Because memory allocation happens before execution, your code behaves differently depending on _how_ an identifier was declared.

### 1. Function Declarations vs. Function Expressions

#### Function Declarations (Fully Hoisted)

Function declarations are hoisted with their **entire definition**. You can call them before they appear in the source code.

JavaScript

```
greet(); // Output: "Hello!"

function greet() {
  console.log("Hello!");
}
```

#### Function Expressions (Variable Hoisting Rules Apply)

When a function is assigned to a variable, only the variable declaration is hoisted—not the function assignment.

JavaScript

```
sayHi(); // TypeError: sayHi is not a function

var sayHi = function() {
  console.log("Hi!");
};
```

_Why?_ During the creation phase, `sayHi` is initialized to `undefined`. Trying to invoke `undefined()` results in a `TypeError`.

### 2. `var` vs. `let` and `const`

|Declaration Type|Hoisted?|Initial Value at Hoisting|Accessing Before Declaration|
|---|---|---|---|
|**`var`**|Yes|`undefined`|Returns `undefined`|
|**`let`**|Yes|Uninitialized (in TDZ)|Throws `ReferenceError`|
|**`const`**|Yes|Uninitialized (in TDZ)|Throws `ReferenceError`|

#### `var` Hoisting

Variables declared with `var` are registered in memory and immediately initialized with `undefined`.

JavaScript

```
console.log(age); // Output: undefined
var age = 25;
console.log(age); // Output: 25
```

#### `let` and `const` & The Temporal Dead Zone (TDZ)

A common misconception is that `let` and `const` are not hoisted. They **are hoisted**, but unlike `var`, they are not initialized with a value until the execution reaches their actual line of code.

The period between entering the scope and reaching the declaration is called the **Temporal Dead Zone (TDZ)**.

JavaScript

```
console.log(x); // ReferenceError: Cannot access 'x' before initialization

let x = 10;
```

**Proof that `let` is hoisted:**

JavaScript

```
let value = "global";

function test() {
  // If 'let' weren't hoisted, this would log "global" from outer scope.
  // Instead, the engine knows a local 'value' exists in this block, but it's in the TDZ.
  console.log(value); // ReferenceError: Cannot access 'value' before initialization
  let value = "local";
}

test();
```

### 3. Class Declarations

Like `let` and `const`, class declarations in JavaScript are hoisted to the top of their enclosing scope, but remain uninitialized in the TDZ until evaluated.

JavaScript

```
const user = new User(); // ReferenceError: Cannot access 'User' before initialization

class User {
  constructor(name) {
    this.name = name;
  }
}
```

### 4. Precedence: Functions vs. Variables

When a `var` declaration and a function declaration share the same identifier name in the same scope, **function declarations take precedence** during hoisting.

JavaScript

```
console.log(typeof item); // Output: "function"

var item = "apple";
function item() {
  return "banana";
}

console.log(typeof item); // Output: "string" (overwritten during execution)
```

### Best Practices to Avoid Hoisting Bugs

- **Use `const` by default and `let` when mutation is needed:** Avoid `var` to prevent accidental `undefined` bugs and scope leakage.
    
- **Declare variables at the top of their scope:** Keeps initialization explicit and clear.
    
- **Structure files logically:** Define utilities, functions, and helper modules before using them, or organize them into dedicated modules.


# Temporal Dead Zone (TDZ)

The **Temporal Dead Zone (TDZ)** is the specific window during code execution where a variable is already bound in memory within its scope, but cannot be accessed or modified because it has not yet been **initialized**.

Attempting to read or write to a variable while it is in its TDZ throws a **`ReferenceError: Cannot access '<variable>' before initialization`**.

### The Lifecycle of Variables

To understand why the TDZ exists, look at how the JavaScript engine treats a variable across its three lifecycle phases:

1. **Declaration:** The engine registers the identifier name in its enclosing scope/block.
    
2. **Initialization:** The engine allocates memory and binds a value (either `undefined` or a specified default).
    
3. **Assignment:** The engine assigns the evaluated value from your code.
    

```
       Scope Entry
           │
           │  <── Variable is DECLARED (Registered in memory)
           │
           │  ╔══════════════════════════════════════════════╗
           │  ║           TEMPORAL DEAD ZONE (TDZ)            ║
           │  ║  (Accessing the variable here throws a        ║
           │  ║   ReferenceError)                             ║
           │  ╚══════════════════════════════════════════════╝
           │
  let x = 42; <── Variable is INITIALIZED & ASSIGNED
           │
           │  <── Variable is SAFE to use
           ▼
```

- ==**For `var`:** Declaration and Initialization happen **simultaneously** at the top of the scope. It is immediately initialized to `undefined`. Therefore, `var` has **no TDZ**.==
    
- ==**For `let`, `const`, and `class`:** Declaration happens at the top of the scope, but Initialization only occurs when the execution line reaches the actual statement. The gap between those two points is the **TDZ**.==
    

### Why It Is Called _Temporal_ (Time-Based)

The word **temporal** means "related to time," not position in source code.

The TDZ depends on the **order of execution in time**, not just physical lines of code:

JavaScript

```
function printValue() {
  // Line-wise, this sits ABOVE the declaration.
  // But temporally, it executes AFTER the initialization occurs.
  console.log(myNumber); 
}

// TDZ for `myNumber` starts here (scope entry)
let myNumber = 100; // TDZ ends here (initialization)

printValue(); // Logs: 100 (No error, because it was called AFTER initialization)
```

Conversely, calling the function before the declaration line executes hits the TDZ:

JavaScript

```
function printValue() {
  console.log(myNumber); // Read attempt happens during the TDZ
}

printValue(); // ReferenceError: Cannot access 'myNumber' before initialization

let myNumber = 100;
```

### Subtle TDZ Traps

#### 1. Self-Referencing Default Arguments

Default parameters are evaluated from left to right in their own intermediate scope. Referencing a parameter before it initializes triggers the TDZ.

JavaScript

```
// Throws ReferenceError: Cannot access 'a' before initialization
function calculate(a = b, b = 5) {
  return a + b;
}

calculate(); 
```

_Fix:_ Swap the order: `function calculate(b = 5, a = b)`.

#### 2. The `typeof` Operator Is Not Safe in TDZ

With undeclared variables or `var`, `typeof` is historically safe and returns `"undefined"`. Inside a TDZ, `typeof` still throws a `ReferenceError`:

JavaScript

```
console.log(typeof undeclaredVar); // "undefined" (Safe)
console.log(typeof tdzVar);        // ReferenceError: Cannot access 'tdzVar' before initialization

let tdzVar = 50;
```

#### 3. Shadowing in Nested Blocks

If an inner block shadows an outer variable with `let` or `const`, the inner variable creates its own TDZ for that block, cutting off access to the outer variable:

JavaScript

```
let score = 10;

{
  // The TDZ for the inner 'score' starts here.
  // It completely blocks access to the outer 'score'.
  console.log(score); // ReferenceError: Cannot access 'score' before initialization
  
  let score = 20; // TDZ ends here
}
```

### Why Was the TDZ Introduced?

1. **Catching bugs early:** In older JavaScript (`var`), accessing an uninitialized variable quietly produced `undefined`, which cascaded into `NaN` or silent logic failures down the line. TDZ forces a loud, immediate runtime error.
    
2. **`const` integrity:** `const` cannot be reassigned. If `const` were initialized to `undefined` on hoisting like `var`, setting its actual value later (`const x = 5`) would technically violate the immutability guarantee. TDZ ensures `const` goes straight from uninitialized to its true value.


# Scopes

In JavaScript, **scope** refers to the current context of execution in which variables and functions are visible and accessible. If a variable or expression is not in the current scope, it is unavailable for use.

JavaScript has four primary levels of scope: **Global**, **Function (Local)**, **Block**, and **Lexical Scope**.

### 1. Global Scope

Variables declared outside of any function or curly braces `{}` are in the **global scope**. They are accessible from anywhere in your code.

JavaScript

```
const globalVar = "I am everywhere";

function checkScope() {
  console.log(globalVar); // Accessible inside functions
}

if (true) {
  console.log(globalVar); // Accessible inside blocks
}
```

### 2. Function Scope (Local Scope)

Variables declared inside a function body are only accessible within that specific function.

- Variables declared with `var`, `let`, and `const` inside a function are function-scoped.
    
- They are created when the function starts and destroyed when the function finishes execution.
    

JavaScript

```
function greet() {
  const secret = "hiddenPassword";
  console.log(secret); // Accessible inside
}

greet();
// console.log(secret); // ❌ ReferenceError: secret is not defined
```

### 3. Block Scope

A block is any code defined between a pair of curly braces `{}` (such as in `if` statements, `for` loops, or standalone `{}` blocks).

- **`let` and `const`** are **block-scoped**—they cannot be accessed outside the enclosing `{}`.
    
- **`var` is NOT block-scoped**—it leaks outside the block into the enclosing function or global scope.
    

JavaScript

```
if (true) {
  let blockLet = "I am locked in this block";
  const blockConst = "Me too";
  var leakedVar = "I can escape the block!";
}

// console.log(blockLet);   // ❌ ReferenceError
// console.log(blockConst); // ❌ ReferenceError
console.log(leakedVar);     //  "I can escape the block!" (var ignores block scope)
```

### 4. Lexical Scope (Static Scope) & Closures

Lexical scope means that **inner functions have access to variables defined in their outer (parent) enclosing scopes**, based on where the code is physically written in the file.

JavaScript
let n=prompt("Enter the number you want tables for");
// n=parseInt(n);
// function tables(n)  {
//     for(let i=1; i<=10; i++){
//         console.log(n*i);
//     }
// }

// tables(n)
```
function outerFunction() {
  const outerVar = "From Outer";

  function innerFunction() {
    const innerVar = "From Inner";
    // Can access both innerVar and outerVar
    console.log(`${outerVar} and ${innerVar}`);
  }

  innerFunction();
  // console.log(innerVar); // ❌ ReferenceError (outer cannot look inside inner)
}

outerFunction(); // Logs: "From Outer and From Inner"
```

### 5. The Scope Chain

When JavaScript engine tries to access a variable, it follows a step-by-step lookup process called the **Scope Chain**:

1. Checks the **current/local scope**.
    
2. If not found, steps up to the **enclosing/parent scope**.
    
3. Continues outward until it reaches the **global scope**.
    
4. If it reaches the global scope and still cannot find the variable, it throws a **`ReferenceError`**.
    

### Quick Comparison Matrix

| **Variable Declaration** | **Global Scope** | **Function Scope** | **Block Scope**      | **Hoisted?**                       |
| ------------------------ | ---------------- | ------------------ | -------------------- | ---------------------------------- |
| **`const`**              | Yes              | Yes                | **Yes**              | ❌ Temporal Dead Zone               |
| **`let`**                | Yes              | Yes                | **Yes**              | ❌ Temporal Dead Zone               |
| **`var`**                | Yes              | Yes                | ❌ **No** (leaks out) | Yes (initialized as **undefined**) |
