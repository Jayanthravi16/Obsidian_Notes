Operators are symbols used to perform operations on values and variables.

### 1. Arithmetic Operators

Perform standard mathematical computations.

|Operator|Name|Example|Result|
|---|---|---|---|
|`+`|Addition|`10 + 5`|`15`|
|`-`|Subtraction|`10 - 5`|`5`|
|`*`|Multiplication|`10 * 5`|`50`|
|`/`|Division|`10 / 2`|`5`|
|`%`|Modulus (Remainder)|`10 % 3`|`1`|
|`**`|Exponentiation|`2 ** 3`|`8`|
|`++`|Increment|`let x = 5; x++;`|`6`|
|`--`|Decrement|`let x = 5; x--;`|`4`|

### 2. Assignment Operators

Assign values to variables, often combining an arithmetic operation with assignment.

|Operator|Example|Equivalent To|
|---|---|---|
|`=`|`x = 10`|`x = 10`|
|`+=`|`x += 5`|`x = x + 5`|
|`-=`|`x -= 3`|`x = x - 3`|
|`*=`|`x *= 2`|`x = x * 2`|
|`/=`|`x /= 4`|`x = x / 4`|
|`%=`|`x %= 3`|`x = x % 3`|

### 3. Comparison Operators

Comparison operators test for relationships and return a **Boolean** (`true` or `false`).

|Operator|Meaning|Example|Result|
|---|---|---|---|
|`==`|Loose Equality (converts types)|`'5' == 5`|`true`|
|`===`|Strict Equality (checks type + value)|`'5' === 5`|`false`|
|`!=`|Loose Inequality|`'5' != 5`|`false`|
|`!==`|Strict Inequality|`'5' !== 5`|`true`|
|`>`|Greater Than|`10 > 5`|`true`|
|`<`|Less Than|`3 < 2`|`false`|
|`>=`|Greater Than or Equal To|`5 >= 5`|`true`|
|`<=`|Less Than or Equal To|`4 <= 2`|`false`|

### `==` (Loose Equality) vs `===` (Strict Equality)

- **`==` (Abstract / Loose Equality):** Performs **implicit type coercion** before comparing. If types differ, JavaScript converts them to a common type first.
    
- **`===` (Strict Equality):** Compares **both value and data type** without conversion. If the types differ, it immediately evaluates to `false`.
    

JavaScript

```
// Loose Equality (==) -> Coerces types
5 == "5";           // true  (string "5" converts to number 5)
0 == false;         // true  (false converts to 0)
"" == false;        // true  (empty string converts to 0)
null == undefined;  // true  (special rule: both represent empty values)

// Strict Equality (===) -> Checks value AND type
5 === "5";          // false (number vs string)
0 === false;        // false (number vs boolean)
"" === false;       // false (string vs boolean)
null === undefined; // false (object/null vs undefined)

// Same type and value
5 === 5;            // true
"hello" === "hello";// true
```

> **Best Practice:** Always default to `===` and `!==` to prevent unexpected bugs caused by automatic type coercion.

### 4. Logical Operators

Used to combine or invert boolean conditions.

| Operator | Name        | Logic                                      | Example         | Result  |
| -------- | ----------- | ------------------------------------------ | --------------- | ------- |
| `&&`     | Logical AND | `true` if **both** operands are true       | `true && false` | `false` |
| `\|`     | Logical OR  | `true` if **at least one** operand is true | `true \| false` | `true`  |
| `!`      | Logical NOT | Inverts the boolean value                  | `!true`         | `false` |

JavaScript

```
let age = 20;
let hasID = true;

// AND: Both conditions must evaluate to true
if (age >= 18 && hasID) {
  console.log("Allowed entry");
}

// OR / Short-circuiting evaluation
let username = "" || "Guest"; // "Guest" (falls back if first value is falsy)
```

### 5. Ternary Operator (Conditional)

A concise, one-line alternative to an `if...else` statement.

- **Syntax:** `condition ? expressionIfTrue : expressionIfFalse`
    

JavaScript

```
let score = 75;
let result = score >= 50 ? "Pass" : "Fail";

console.log(result); // "Pass"
```

### 6. Unary & Type Operators

Operate on a single operand.

JavaScript

```
// 1. typeof: Returns data type as a string
typeof "JavaScript"; // "string"

// 2. Unary plus (+): Converts a string/boolean to a number
let numStr = "42";
let converted = +numStr; // 42 (Number)

// 3. Unary negation (-): Converts and negates the value
let pos = 5;
let neg = -pos; // -5
```

## Template Literals 

**Template Literals** (introduced in ES6) are a modern way to create strings in JavaScript. Instead of single quotes (`'`) or double quotes (`"`), template literals are enclosed by **backtick** characters (`` ` ``).

They solve major annoyances with traditional strings by providing **string interpolation**, **multi-line strings**, and **expression embedding**.

### 1. Syntax & Core Difference

- **Traditional String:** `'Hello'` or `"Hello"`
    
- **Template Literal:** `` `Hello` `` (Key located above the Tab key on standard keyboards)
    

### 2. Key Features

#### A. String Interpolation (`${...}`)

Instead of breaking strings apart with `+` signs, you can inject variables directly inside `${variableName}`.

JavaScript

```
const name = "Alex";
const role = "Developer";

// Old way (+ concatenation)
console.log("Hello, my name is " + name + " and I am a " + role + ".");

// Modern way (Template Literal)
console.log(`Hello, my name is ${name} and I am a ${role}.`);
```

#### B. Embedding Expressions and Logic

Inside `${}`, you can write any valid JavaScript expression, math calculation, function call, or ternary operator.

JavaScript

```
const price = 50;
const taxRate = 0.08;

// 1. Math expressions
console.log(`Total: $${price * (1 + taxRate)}`); // "Total: $54"

// 2. Ternary operator (inline conditionals)
const isMember = true;
console.log(`Status: ${isMember ? "Active Member" : "Guest"}`); // "Status: Active Member"

// 3. Function calls inside strings
function formatName(str) {
  return str.toUpperCase();
}
console.log(`Welcome, ${formatName("alex")}!`); // "Welcome, ALEX!"
```

#### C. Multi-line Strings

Standard strings require newline escape characters (`\n`). Template literals preserve line breaks and whitespace naturally.

JavaScript

```
// Old way (cumbersome)
const oldEmail = "Hello User,\n\nThank you for signing up.\n\nBest,\nSupport Team";

// Modern way (natural multi-line)
const modernEmail = `Hello User,

Thank you for signing up.

Best,
Support Team`;

console.log(modernEmail);
```

#### D. Writing HTML Templates Dynamically

Template literals are widely used to construct dynamic HTML markup.

JavaScript

```
const product = {
  title: "Mechanical Keyboard",
  price: 89.99,
  inStock: true
};

const productCard = `
  <div class="card">
    <h2>${product.title}</h2>
    <p>Price: $${product.price}</p>
    <span>${product.inStock ? "In Stock" : "Out of Stock"}</span>
  </div>
`;
```

#### E. Escaping Backticks

If you need to display an actual backtick inside a template literal, escape it with a backslash (`\`):

JavaScript

```
const text = `Use the \` symbol to create template literals.`;
console.log(text); // Use the ` symbol to create template literals.
```

### Summary Checklist

| Feature                  | Old String (`""` or `''`)   | Template Literal ( )                        |
| ------------------------ | --------------------------- | ------------------------------------------- |
| **Variable Injection**   | `"Hello " + name`           | `` `Hello ${name}` ``                       |
| **Multi-line**           | Requires `\n`               | Hit **Enter** directly                      |
| **Embedded Math/Logic**  | Break string with `+`       | Put inside `${ ... }`                       |
| **Quotes inside string** | Must escape matching quotes | Can freely use `'` and `"` without escaping |

## Truthsy and Falsy

In JavaScript, **truthy** and **falsy** describe values that evaluate to either `true` or `false` when cast into a boolean context, such as in an `if` condition or logical operation.

### 1. Falsy Values (The Exact List)

In JavaScript, there are only **8 values** that are considered falsy. Everything else is truthy.

|**Value**|**Type**|**Description**|
|---|---|---|
|`false`|`Boolean`|The boolean literal `false`|
|`0`|`Number`|The number zero|
|`-0`|`Number`|Negative zero|
|`0n`|`BigInt`|BigInt zero|
|`""`, `''`, ````|`String`|Empty strings (any string with zero length)|
|`null`|`Null`|Absence of any value|
|`undefined`|`Undefined`|Unassigned/uninitialized value|
|`NaN`|`Number`|"Not-a-Number" (invalid numeric calculation)|

JavaScript

```
// Examples of falsy conditions failing an if statement:
if (0) {
  // Will NOT run
}

if ("") {
  // Will NOT run
}

if (null) {
  // Will NOT run
}
```

### 2. Truthy Values

**Every value that is not on the falsy list is truthy.**

This includes values that often trip up beginners:

- **Non-empty strings:** `"hello"`, `"false"`, `"0"`, `" "` (a string containing just a space is truthy because its length is 1)
    
- **Non-zero numbers:** `42`, `-10`, `3.14`, `Infinity`, `-Infinity`
    
- **All objects and arrays (even if empty):**
    
    - `{}` (empty object is **truthy**)
        
    - `[]` (empty array is **truthy**)
        
- **Functions:** `function() {}`
    

JavaScript

```
if ("0") {
  console.log("Runs! Any non-empty string is truthy.");
}

if ([]) {
  console.log("Runs! Empty arrays are objects, so they are truthy.");
}

if ({}) {
  console.log("Runs! Empty objects are truthy.");
}
```

### 3. How to Check if a Value is Truthy or Falsy

#### A. The Double NOT Operator (`!!`)

The fastest way to convert any value into its explicit boolean equivalent:

JavaScript

```
console.log(!!"Hello"); // true
console.log(!!0);       // false
console.log(!![]);      // true
console.log(!!null);    // false
```

#### B. The `Boolean()` Function

Explicitly casts a value to a boolean:

JavaScript

```
Boolean("");        // false
Boolean("Code");    // true
Boolean(undefined); // false
Boolean(100);       // true
```

### 4. Practical Use Cases

#### Default Values / Fallbacks with `||`

JavaScript

```
let userInput = ""; // Falsy
let username = userInput || "Anonymous";

console.log(username); // "Anonymous" (falls back because userInput is falsy)
```

#### Guarding Against Missing Data

JavaScript

```
function printUser(user) {
  if (user) {
    console.log(`Hello, ${user.name}`);
  } else {
    console.log("No user provided.");
  }
}

printUser(null); // "No user provided."
```

In JavaScript, browser dialogs and console methods handle notifications, user input, and debugging diagnostics.

### 1. Browser UI Dialogs (`window` Methods)

These methods display native browser modal dialogs to interact with the user directly.

- **`alert(message)`:** Displays a pop-up box with a message and an **OK** button to present information.
    
    JavaScript
    
    ```
    alert("This is an alert!"); // Pauses execution until OK is clicked
    ```
    
- **`prompt(message, defaultValue)`:** Displays a text input box with **OK** and **Cancel** buttons.
    
    - Returns the entered **string** if the user confirms.
        
    - Returns **`null`** if canceled.
        
    
    JavaScript
    
    ```
    let username = prompt("Enter your username:", "Guest");
    ```
    
- **`confirm(message)`:** Displays a dialog asking for confirmation with **OK** and **Cancel** buttons.
    
    - Returns **`true`** for OK, **`false`** for Cancel.
        
    
    JavaScript
    
    ```
    let proceed = confirm("Do you want to continue?");
    ```
    

### 2. Developer Console Logging & Warnings (`console` Methods)

Use the developer console (`F12` $\rightarrow$ **Console**) to monitor execution, track states, and print non-intrusive notices.

|**Method**|**Visual Indicator**|**Purpose**|**Example**|
|---|---|---|---|
|**`console.log()`**|Standard text|General logging and debugging|`console.log("Status: OK");`|
|**`console.info()`**|Blue icon / info badge|Informational messages|`console.info("Connected to server.");`|
|**`console.warn()`**|Yellow highlight with warning icon $\Delta$|Non-critical deprecations or potential issues|`console.warn("API method is deprecated.");`|
|**`console.error()`**|Red highlight with error icon $\otimes$|Prints an error message along with a stack trace|`console.error("Failed to load user profile.");`|

JavaScript

```
// Console Example
const apiVersion = 1;
if (apiVersion === 1) {
  console.warn("Warning: API v1 is deprecated. Upgrade to v2.");
}
```

### 3. JavaScript Errors and Exceptions

Errors represent abnormal program states or exceptions that disrupt regular script execution.

#### A. Throwing Custom Errors (`throw new Error()`)

You can manually trigger an error to halt execution when critical conditions fail:

JavaScript

```
function setAge(age) {
  if (age < 0) {
    throw new Error("Age cannot be negative."); // Stops execution and triggers an error
  }
  return age;
}
```

#### B. Error Handling with `try...catch`

Wrap potentially failing code inside `try...catch` blocks to handle runtime errors gracefully without crashing the application:

JavaScript

```
try {
  // Risky operation
  let result = nonExistentVariable + 10;
} catch (error) {
  // Runs if an error occurs inside the 'try' block
  console.error("An error occurred:", error.message);
} finally {
  // Always runs regardless of whether an error was thrown
  console.log("Cleanup operations completed.");
}
```

#### C. Common Built-in Error Types

- **`ReferenceError`:** Occurs when referencing a variable that has not been declared.
    
    JavaScript
    
    ```
    console.log(score); // ReferenceError: score is not defined
    ```
    
- **`TypeError`:** Occurs when performing an invalid operation on a specific data type (e.g., calling a non-function or mutating a `const`).
    
    JavaScript
    
    ```
    const num = 10;
    num = 20; // TypeError: Assignment to constant variable.
    ```
    
- **`SyntaxError`:** Occurs when code violates the grammar rules of JavaScript.
    
    JavaScript
    
    ```
    // let 123name = "test"; // SyntaxError: Invalid or unexpected token
    ```
    
- **`RangeError`:** Occurs when a value is outside its allowable numerical range.
    
    JavaScript
    
    ```
    let arr = new Array(-1); // RangeError: Invalid array length
    ```