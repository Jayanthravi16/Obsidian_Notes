In JavaScript, data types define the kind of value a variable can hold. JavaScript has **8 primary data types**, categorized into two groups: **Primitive Types** (immutable values stored directly by value) and the **Non-Primitive / Reference Type** (stored by reference).

## 1. Primitive Data Types (7 Types)

Primitives are the basic building blocks. They are immutable, meaning their actual value cannot be altered in-place—reassigning a variable just replaces the value.

### 1. `Number`

Represents both integers and floating-point (decimal) numbers.

JavaScript

```
let age = 25;       // Integer
let price = 19.99;  // Floating-point
let notANumber = NaN; // "Not a Number" (still technically of type Number)
let infinity = Infinity;
```

### 2. `String`

Represents textual data enclosed in single quotes (`'`), double quotes (`"`), or backticks (`` ` `` for template literals).

JavaScript

```
let greeting = "Hello";
let message = `Total: ${price}`; // Template literal with string interpolation
```

### 3. `Boolean`

Represents a logical entity with only two possible values: `true` or `false`.

JavaScript

```
let isLoggedIn = true;
let hasPermission = false;
```

### 4. `Undefined`

A variable that has been declared but has **not yet been assigned a value** automatically defaults to `undefined`.

JavaScript

```
let user;
console.log(user); // undefined
```

### 5. `Null`

Represents the intentional absence of any object value. Unlike `undefined`, you assign `null` explicitly when you want to signal "empty" or "no value."

JavaScript

```
let selectedItem = null; // Deliberately empty
```

### 6. `BigInt`

Used to store integers of arbitrary precision that are larger than the safe integer limit of the standard `Number` type ($2^{53} - 1$).

JavaScript

```
let hugeNumber = 9007199254740991n; // Appending 'n' makes it a BigInt
```

### 7. `Symbol`

Introduced in ES6, a `Symbol` represents a unique and immutable identifier, often used as private/unique keys in objects.

JavaScript

```
const id = Symbol("userId");
```

## 2. Non-Primitive / Reference Type (`Object`)

Any data type that is not a primitive is an **Object**. Objects store collections of data and more complex entities.

- **Standard Objects:** Key-value pairs.
    
    JavaScript
    
    ```
    const user = { name: "Alex", age: 25 };
    ```
    
- **Arrays:** Ordered lists (technically a specialized type of object).
    
    JavaScript
    
    ```
    const colors = ["red", "green", "blue"];
    ```
    
- **Functions:** First-class executable blocks of code (also internally objects).
    
    JavaScript
    
    ```
    function sayHi() { return "Hi!"; }
    ```
    

## Checking Types: The `typeof` Operator

You can check the type of any variable using the `typeof` operator:

JavaScript

```
typeof 42;             // "number"
typeof "hello";        // "string"
typeof true;           // "boolean"
typeof undefined;      // "undefined"
typeof 100n;           // "bigint"
typeof Symbol("id");   // "symbol"
typeof { a: 1 };       // "object"
typeof [1, 2, 3];      // "object" (Arrays are objects)
typeof function(){};   // "function"
```

> **A Famous JS Quirk to Remember:** > Running `typeof null` returns `"object"`. This is a well-known legacy bug from the first version of JavaScript that was kept for backward compatibility. `null` is still a primitive value.

Markdown

````
# JavaScript: `typeof` Operator

The `typeof` operator returns a **string** indicating the data type of an unevaluated operand.

### Syntax
```javascript
typeof operand
typeof(operand) // Parentheses are optional
````

### Return Values Summary

|Value / Type|`typeof` Result|Notes|
|---|---|---|
|`42`, `3.14`, `NaN`, `Infinity`|`"number"`|All numbers evaluate to `"number"`|
|`"hello"`, `'text'`, `` `template` ``|`"string"`|Text values|
|`true`, `false`|`"boolean"`|Logical flags|
|`undefined`|`"undefined"`|Declared but unassigned|
|`100n`|`"bigint"`|Arbitrary precision integers|
|`Symbol("id")`|`"symbol"`|Unique identifiers|
|`{ a: 1 }`|`"object"`|Standard key-value object|
|`[1, 2, 3]`|`"object"`|Arrays are specialized objects|
|`null`|`"object"`|⚠️ **Legacy bug** (it is a primitive)|
|`function() {}`|`"function"`|First-class callable objects|

### Key Gotchas to Remember

- **The `null` Bug:** `typeof null === "object"` due to a legacy implementation error kept for backward compatibility. To check for `null`, use strict equality: `val === null`.
    
- **Arrays:** `typeof [] === "object"`. To specifically verify an array, use `Array.isArray(arr)`.
    
- **NaN:** `typeof NaN === "number"`. Use `Number.isNaN(val)` to check if a value is `NaN`.
    
- **Undeclared Variables:** `typeof undeclaredVar` returns `"undefined"` without throwing a `ReferenceError`.


````
# JavaScript: Strings, Indices, Length & Concatenation

A **String** is a primitive data type used to represent text, enclosed in single quotes (`'`), double quotes (`"`), or backticks (`` ` ``).

---

### 1. String Indices (Zero-Based Indexing)

Strings are indexed starting from `0`. Every individual character has an integer position:

```javascript
let word = "JavaScript";
// Index:   0123456789

console.log(word[0]); // "J" (First character)
console.log(word[4]); // "S"
console.log(word[99]); // undefined (Out of bounds)
````

> **Note on Immutability:** Strings are immutable. You cannot alter a specific character using index assignment:
> 
> JavaScript
> 
> ```
> let str = "Cat";
> str[0] = "B"; // ❌ Does not change the string
> console.log(str); // "Cat"
> ```

### 2. The `.length` Property

The `.length` property returns the total number of characters in a string (including spaces and punctuation).

JavaScript

```
let greeting = "Hello World";
console.log(greeting.length); // 11

// Finding the last character dynamically:
let lastChar = greeting[greeting.length - 1]; // "d"
```

### 3. String Concatenation

There are two primary ways to join multiple strings together:

#### A. The `+` Operator

JavaScript

```
let firstName = "Alex";
let lastName = "Dev";

let fullName = firstName + " " + lastName;
console.log(fullName); // "Alex Dev"

// Shortcut assignment:
let msg = "Hello";
msg += " World!"; // "Hello World!"
```

#### B. Template Literals (Modern Standard: Backticks `` ` ``)

Allows embedded expressions using `${}` syntax:

JavaScript

```
let user = "Alex";
let score = 95;

// Cleaner and easier to read than '+' concatenation:
let summary = `Player ${user} scored ${score} points!`;
console.log(summary); // "Player Alex scored 95 points!"
```

### Quick Reference Summary

|Concept|Example|Result|
|---|---|---|
|**First Character**|`"Code"[0]`|`"C"`|
|**Length**|`"Code".length`|`4`|
|**Last Character**|`"Code"["Code".length - 1]`|`"e"`|
|**`+` Concatenation**|`"Hi " + "there"`|`"Hi there"`|
|**Template Literal**|`` `2 + 2 = ${2 + 2}` ``|`"2 + 2 = 4"`|


### 1. What is `undefined`?
````
# JavaScript: `null` vs `undefined`

Both `null` and `undefined` are primitive values in JavaScript used to indicate the absence of a meaningful value, but they represent fundamentally different concepts: **unintentional absence (uninitialized)** vs **intentional absence (deliberately empty)**.

---

### 1. What is `undefined`?

`undefined` means a variable has been declared, but has **not yet been assigned a value**. It is JavaScript’s default placeholder for missing values.

#### Common Scenarios Producing `undefined`:
```javascript
// 1. Uninitialized variable
let score;
console.log(score); // undefined

// 2. Accessing a non-existent object property
const user = { name: "Alex" };
console.log(user.age); // undefined

// 3. Missing function arguments
function greet(name) {
  console.log(name);
}
greet(); // undefined

// 4. Functions that do not explicitly return a value
function doNothing() {}
console.log(doNothing()); // undefined
````

### 2. What is `null`?

`null` represents the **intentional absence of an object or value**. It is explicitly assigned by developers to indicate that a variable is intentionally empty or cleared out.

#### Common Scenarios for `null`:

JavaScript

```
// 1. Explicitly setting an empty state
let currentUser = null; // No user is logged in right now

// 2. Clearing out an existing value / reference
let activeSession = { id: 101 };
activeSession = null; // Cleared from memory / no active session

// 3. DOM methods when an element is not found
let element = document.querySelector("#non-existent-id");
console.log(element); // null
```

### 3. Comparison & Differences

|Feature|`undefined`|`null`|
|---|---|---|
|**Meaning**|Value does not exist / unassigned|Value is intentionally empty / set to nothing|
|**Set by**|JavaScript engine (by default)|Developer (explicitly)|
|**Type (`typeof`)**|`"undefined"`|`"object"` (legacy bug)|
|**Numeric Value**|`NaN` (in math operations)|`0` (converts to zero)|
|**JSON Support**|Ignored / stripped out|Preserved (`null`)|

### 4. Equality & Comparison Gotchas

- **Loose Equality (`==`):** Treats them as equal because both represent "falsy / empty" values.
    
- **Strict Equality (`===`):** Treats them as different because their data types do not match.
    

JavaScript

```
null == undefined;   // true  (Both are loosely empty)
null === undefined;  // false (Different types: "object" vs "undefined")
```

#### Math Operations Behavior:

JavaScript

```
10 + undefined; // NaN (Not a Number — undefined cannot convert to a number)
10 + null;      // 10  (null coerces to 0)
```

### Key Takeaway Rule

- Let **JavaScript** use `undefined` for things that are not yet set or missing.
    
- You (the **developer**) use `null` when you want to explicitly state: _"This variable exists, but it currently has no value."_