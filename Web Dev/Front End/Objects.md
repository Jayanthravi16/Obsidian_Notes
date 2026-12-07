In JavaScript, an **Object** is a non-primitive reference data type used to store collections of keyed data and more complex entities.

Objects are made up of **properties**, which are associations between a **key** (or property name) and a **value**.

### 1. Creating an Object (Object Literal)

The most common and clean way to create an object is using curly braces `{}`:

JavaScript

```
const user = {
  name: "Alex",
  age: 25,
  isLoggedIn: true,
  skills: ["HTML", "CSS", "JavaScript"]
};
```

### 2. Accessing and Modifying Properties

There are two ways to access, add, update, or delete properties:

#### A. Dot Notation (`object.property`)

Fast, clean, and preferred when the property key is a known, valid identifier:

JavaScript

```
// Accessing
console.log(user.name); // "Alex"

// Updating
user.age = 26;

// Adding a new property
user.role = "Developer";

// Deleting a property
delete user.isLoggedIn;
```

#### B. Bracket Notation (`object["property"]`)

Required when property names have special characters/spaces or when accessing properties dynamically via a variable:

JavaScript

```
const person = {
  "home address": "123 Main St",
  score: 95
};

// Accessing properties with spaces
console.log(person["home address"]); // "123 Main St"

// Dynamic property access using a variable
const keyToLookup = "score";
console.log(person[keyToLookup]); // 95
```

### 3. Object Methods & the `this` Keyword

When a function is stored as a property inside an object, it is called a **method**. The `this` keyword inside a method refers to the object itself:

JavaScript

```
const car = {
  brand: "Toyota",
  model: "Corolla",
  year: 2022,
  
  // Method definition (ES6 shorthand)
  getDetails() {
    return `${this.year} ${this.brand} ${this.model}`;
  }
};

console.log(car.getDetails()); // "2022 Toyota Corolla"
```

### 4. Useful Built-in `Object` Utility Methods

JavaScript provides static helper methods on the global `Object` constructor to inspect and transform objects:

- **`Object.keys(obj)`**: Returns an array of all property keys.
    
- **`Object.values(obj)`**: Returns an array of all property values.
    
- **`Object.entries(obj)`**: Returns an array of nested `[key, value]` pairs.
    
- **`Object.assign(target, source)`**: Copies properties from a source object to a target object.
    

JavaScript

```
const product = { id: 101, title: "Book", price: 15 };

console.log(Object.keys(product));   // ["id", "title", "price"]
console.log(Object.values(product)); // [101, "Book", 15]
console.log(Object.entries(product));// [["id", 101], ["title", "Book"], ["price", 15]]
```

### 5. Objects Are Passed by Reference

Just like arrays, objects are stored and copied by **reference**, not by value:

JavaScript

```
const original = { score: 10 };
const alias = original; // Both variables point to the same object in memory

alias.score = 20;

console.log(original.score); // 20 (Mutated!)
```

#### Cloning an Object (Shallow Copy)

To create an independent copy rather than copying the reference:

JavaScript

```
const trueCopy = { ...original }; // Using Spread Operator
trueCopy.score = 100;

console.log(original.score); // 20 (Unchanged)
console.log(trueCopy.score); // 100
```

### Quick Comparison: Dot vs Bracket Notation

|**Feature**|**Dot Notation (user.prop)**|**Bracket Notation (user["prop"])**|
|---|---|---|
|**Cleanliness**|Preferred for standard names|Slightly more verbose|
|**Variables as Keys**|❌ No (`user.key` looks for literal property "key")|Yes (`user[variable]`)|
|**Keys with spaces/hyphens**|❌ No (`user.first-name` causes SyntaxError)|Yes (`user["first-name"]`)|



An **Object of Objects** (also called nested objects) is a data structure where the values of an object's properties are themselves other objects.

This structure is ideal for organizing grouped, structured records by unique identifiers (like user IDs, usernames, or SKU codes) rather than numerical array indices.

### 1. Creating an Object of Objects

JavaScript

```
const classStudents = {
  student101: {
    name: "Alex",
    age: 20,
    grade: "A",
    city: "New York"
  },
  student102: {
    name: "Sara",
    age: 22,
    grade: "B",
    city: "London"
  },
  student103: {
    name: "John",
    age: 21,
    grade: "A+",
    city: "Tokyo"
  }
};
```

### 2. Accessing Nested Properties

You can access deeply nested values by chaining dot notation, bracket notation, or a mix of both.

JavaScript

```
// Accessing using dot notation
console.log(classStudents.student101.name); // "Alex"
console.log(classStudents.student102.city); // "London"

// Accessing using dynamic keys (bracket notation)
const targetId = "student103";
console.log(classStudents[targetId].name);  // "John"
console.log(classStudents[targetId]["grade"]); // "A+"
```

### 3. Adding, Updating, and Deleting Nested Data

JavaScript

```
// 1. Updating a nested property
classStudents.student101.grade = "A+";

// 2. Adding a new nested property to an existing object
classStudents.student102.email = "sara@example.com";

// 3. Adding an entirely new student object
classStudents.student104 = {
  name: "Emily",
  age: 19,
  grade: "A",
  city: "Paris"
};

// 4. Deleting a specific nested property
delete classStudents.student103.city;

// 5. Deleting an entire nested object entry
delete classStudents.student104;
```

### 4. Iterating Over an Object of Objects

#### A. Using `for...in`

JavaScript

```
for (const studentId in classStudents) {
  const student = classStudents[studentId];
  console.log(`${student.name} is from ${student.city}`);
}
```

#### B. Using `Object.values()` (Most Popular)

Extracts an array of all the nested inner objects:

JavaScript

```
Object.values(classStudents).forEach(student => {
  console.log(`Student: ${student.name}, Grade: ${student.grade}`);
});
```

#### C. Using `Object.entries()`

Gives you access to both the outer key and the inner object at the same time:

JavaScript

```
for (const [id, student] of Object.entries(classStudents)) {
  console.log(`ID: ${id} -> Name: ${student.name}`);
}
```

### 5. Safe Access: Optional Chaining (`?.`)

If an inner object or property might not exist, attempting to access it directly can throw an error (`TypeError: Cannot read properties of undefined`). Use **optional chaining (`?.`)** to safely return `undefined` instead of crashing:

JavaScript

```
// Without optional chaining:
// console.log(classStudents.student999.name); // ❌ Throws TypeError

// With optional chaining:
console.log(classStudents.student999?.name); // undefined (No crash)
```

An **Array of Objects** is one of the most common data structures in modern JavaScript. It consists of an array containing individual objects as its elements, making it ideal for representing ordered lists of structured records (such as a list of users, products, or blog posts).

### 1. Creating an Array of Objects

JavaScript

```
const products = [
  { id: 101, title: "Laptop", price: 999, inStock: true },
  { id: 102, title: "Phone", price: 699, inStock: false },
  { id: 103, title: "Headphones", price: 149, inStock: true }
];
```

### 2. Accessing and Modifying Elements

Access individual items by combining **array bracket indexing** with **object dot/bracket notation**:

JavaScript

```
// Accessing the first product's title
console.log(products[0].title); // "Laptop"

// Accessing the last product's price
console.log(products[products.length - 1].price); // 149

// Modifying an existing property
products[1].inStock = true;

// Adding a new property to a specific object
products[0].rating = 4.8;

// Adding a completely new object to the array
products.push({ id: 104, title: "Mouse", price: 29, inStock: true });
```

### 3. Iterating & Processing Arrays of Objects

JavaScript’s higher-order array methods work exceptionally well on arrays of objects:

#### A. Loop / Print Elements (`forEach` or `for...of`)

JavaScript

```
// Using forEach
products.forEach(item => {
  console.log(`${item.title}: $${item.price}`);
});

// Using for...of
for (const item of products) {
  console.log(`Product ID: ${item.id}`);
}
```

#### B. Transform Data (`map`)

Extract or reshape data into a new array:

JavaScript

```
// Extract only the product titles
const productTitles = products.map(item => item.title);
console.log(productTitles); // ["Laptop", "Phone", "Headphones", "Mouse"]
```

#### C. Filter Records (`filter`)

Return only objects matching a condition:

JavaScript

```
// Get all available products in stock
const availableItems = products.filter(item => item.inStock);
console.log(availableItems);
```

#### D. Find a Specific Record (`find` / `findIndex`)

JavaScript

```
// Find the item with id = 102
const foundProduct = products.find(item => item.id === 102);
console.log(foundProduct.title); // "Phone"
```

#### E. Calculate Cumulative Totals (`reduce`)

JavaScript

```
// Calculate total value of all products
const totalCartValue = products.reduce((sum, item) => sum + item.price, 0);
console.log(totalCartValue); // 1876
```

### 4. Sorting an Array of Objects (`sort`)

To sort objects by a specific numerical or string property:

JavaScript

```
// Sort by price: Ascending (lowest to highest)
products.sort((a, b) => a.price - b.price);

// Sort alphabetically by title
products.sort((a, b) => a.title.localeCompare(b.title));
```

### Array of Objects vs. Object of Objects

| **Feature**       | **Array of Objects ([ {}, {} ])**                      | **Object of Objects ({ id1: {}, id2: {} })**  |
| ----------------- | ------------------------------------------------------ | --------------------------------------------- |
| **Ordering**      | Guaranteed ordered sequence                            | Key-based (unordered collection)              |
| **Direct Access** | Fast by index (`arr[0]`), slow by ID (needs `.find()`) | Instant direct access by key (`obj["id101"]`) |
| **Best Used For** | Lists, tabular data, search results, shopping carts    | Lookups/dictionaries grouped by unique IDs    |


In JavaScript, the **`Math`** object is a built-in standard object that provides static properties (mathematical constants) and methods for performing mathematical operations.

> Unlike other global objects, `Math` is **not a constructor**. You do not create instances of it with `new Math()`. All properties and methods are static and called directly on `Math`.

### 1. Common `Math` Properties (Constants)

|**Property**|**Description**|**Value**|
|---|---|---|
|`Math.PI`|Ratio of the circumference of a circle to its diameter|$\approx 3.14159$|
|`Math.E`|Euler's constant / base of natural logarithms|$\approx 2.718$|
|`Math.SQRT2`|Square root of 2|$\approx 1.414$|

JavaScript

```
console.log(Math.PI); // 3.141592653589793
```

### 2. Rounding Methods

- **`Math.round(x)`**: Rounds to the nearest integer.
    
- **`Math.floor(x)`**: Rounds **down** to the nearest integer.
    
- **`Math.ceil(x)`**: Rounds **up** to the nearest integer.
    
- **`Math.trunc(x)`**: Truncates the decimal part (returns just the integer portion).
    

JavaScript

```
console.log(Math.round(4.7)); // 5
console.log(Math.round(4.4)); // 4

console.log(Math.floor(4.9)); // 4
console.log(Math.ceil(4.1));  // 5

console.log(Math.trunc(4.9)); // 4
console.log(Math.trunc(-4.9)); // -4 (unlike floor, which would round down to -5)
```

### 3. Arithmetic & Power Methods

- **`Math.pow(base, exponent)`**: Returns base to the exponent power (equivalent to `base ** exponent`).
    
- **`Math.sqrt(x)`**: Returns the square root of a number.
    
- **`Math.cbrt(x)`**: Returns the cube root of a number.
    
- **`Math.abs(x)`**: Returns the absolute (positive) value of a number.
    

JavaScript

```
console.log(Math.pow(2, 3)); // 8
console.log(Math.sqrt(64));   // 8
console.log(Math.cbrt(27));   // 3
console.log(Math.abs(-25));   // 25
```

### 4. Min, Max, and Clamping

- **`Math.min(...values)`**: Returns the smallest of zero or more numbers.
    
- **`Math.max(...values)`**: Returns the largest of zero or more numbers.
    

JavaScript

```
console.log(Math.min(10, 5, 20, 2)); // 2
console.log(Math.max(10, 5, 20, 2)); // 20

// Using with arrays via the Spread Operator (...)
const scores = [88, 92, 79, 99, 65];
console.log(Math.max(...scores)); // 99
console.log(Math.min(...scores)); // 65
```

### 5. Random Numbers (`Math.random()`)

`Math.random()` returns a pseudo-random floating-point number in the range **`[0, 1)`** (inclusive of 0, but exclusive of 1).

JavaScript

```
// 1. Basic decimal between 0 and 1
console.log(Math.random()); // e.g., 0.7291837482

// 2. Random integer between 1 and 10
let random1to10 = Math.floor(Math.random() * 10) + 1;
console.log(random1to10);

// 3. Reusable helper: Random integer between 'min' and 'max' (inclusive)
function getRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(getRandomInt(50, 100)); // Random number between 50 and 100
```

### Quick Cheat Sheet

| **Method**            | **Example**         | **Output** |
| --------------------- | ------------------- | ---------- |
| `Math.round(x)`       | `Math.round(3.5)`   | `4`        |
| `Math.floor(x)`       | `Math.floor(3.9)`   | `3`        |
| `Math.ceil(x)`        | `Math.ceil(3.1)`    | `4`        |
| `Math.trunc(x)`       | `Math.trunc(3.9)`   | `3`        |
| `Math.abs(x)`         | `Math.abs(-7)`      | `7`        |
| `Math.sqrt(x)`        | `Math.sqrt(16)`     | `4`        |
| `Math.pow(x, y)`      | `Math.pow(3, 2)`    | `9`        |
| `Math.max(a, b, ...)` | `Math.max(1, 9, 3)` | `9`        |
| `Math.min(a, b, ...)` | `Math.min(1, 9, 3)` | `1`        |
| `Math.random()`       | `Math.random()`     | `0.453...` |

