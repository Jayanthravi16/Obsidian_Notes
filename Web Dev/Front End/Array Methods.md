
```
arr = [1,2,3,4,5];
arr.forEach((el) => {
	console.log(el);
});

let double = arr.map((el)=>{
	return el*el; // returns squared arr array
});

let nums=[1,2,3,4,5,6,7,8,9];
let even = nums.filter((el)=>{ // returns even numbers from nums in form of array
	return el%2==0;
});

even.every((el)=>{
	return el%2==0; // True
});

nums.every((el)=>{
	return el%2==0; // False
});

nums.reduce((res, el) =>{
	return res+el;
});

nums.reduce((max, el)=>{
	if(el<max)
		return max;
	else
		return el;
});
```

### 1. The `map` Method

The `map()` method creates a **new array** populated with the results of calling a provided callback function on every element in the calling array. It does not modify the original array.

- **Syntax:** `array.map(function(element, index, array) { ... })`
    

JavaScript

```
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(numbers); // [1, 2, 3, 4, 5] (original unchanged)

// Transforming an array of objects
const users = [
  { id: 1, name: "Aman" },
  { id: 2, name: "Sara" }
];
const names = users.map(user => user.name);
console.log(names); // ["Aman", "Sara"]
```

### 2. The `filter` Method

The `filter()` method creates a **new array** containing only the elements from the original array that pass a truthy test condition specified in the callback function.

- **Syntax:** `array.filter(function(element, index, array) { ... })`
    

JavaScript

```
const numbers = [1, 2, 3, 4, 5, 6, 7, 8];

// Filter even numbers
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8]

// Filter active accounts
const accounts = [
  { username: "alex", active: true },
  { username: "john", active: false },
  { username: "emma", active: true }
];
const activeAccounts = accounts.filter(acc => acc.active);
console.log(activeAccounts); // [{ username: "alex", ... }, { username: "emma", ... }]
```

### 3. The `every` and `some` Methods

Both methods return a **boolean** (`true` or `false`) based on testing array elements.

#### A. `every()`

Tests whether **all** elements in the array pass the test condition. If even a single item fails, it returns `false`.

JavaScript

```
const scores = [85, 90, 78, 92];

// Check if all scores are passing (>= 50)
const allPassed = scores.every(score => score >= 50);
console.log(allPassed); // true

// Check if all scores are above 90
const allDistinction = scores.every(score => score > 90);
console.log(allDistinction); // false
```

#### B. `some()`

Tests whether **at least one** element in the array satisfies the test condition. It returns `true` if it finds a match and stops checking further.

JavaScript

```
const numbers = [1, 3, 5, 8, 9];

// Check if there is at least one even number
const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

// Check if any number is negative
const hasNegative = numbers.some(num => num < 0);
console.log(hasNegative); // false
```

### 4. The `reduce` Method

The `reduce()` method executes a user-supplied reducer callback function on each element of the array, passing in the return value from the calculation on the preceding element. The final result of running the reducer across all elements is a **single accumulated value**.

- **Syntax:** `array.reduce(function(accumulator, currentValue, index, array) { ... }, initialValue)`
    
    - `accumulator`: The accumulated value returned from the previous cycle (starts at `initialValue`).
        
    - `currentValue`: The current array element being processed.
        
    - `initialValue` _(optional but recommended)_: The starting baseline value for the accumulator.
        

#### A. Basic Sum of an Array

JavaScript

```
const nums = [10, 20, 30, 40];

const totalSum = nums.reduce((accumulator, current) => {
  return accumulator + current;
}, 0);

console.log(totalSum); // 100
```

#### B. Tallying / Grouping Data

JavaScript

```
const fruits = ["apple", "banana", "apple", "orange", "banana", "apple"];

const fruitCount = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});

console.log(fruitCount); // { apple: 3, banana: 2, orange: 1 }
```

### 5. Finding the Maximum (`Max`) in an Array

There are two standard, idiomatic ways to find the largest value in an array:

#### Approach 1: Using `Math.max()` with Spread Syntax (`...`)

Best for small to medium-sized arrays:

JavaScript

```
const values = [23, 89, 12, 99, 45, 67];

const maxVal = Math.max(...values);
console.log(maxVal); // 99
```

#### Approach 2: Using `reduce()`

Best for large arrays or when comparing property values within objects:

JavaScript

```
const values = [23, 89, 12, 99, 45, 67];

// Pure numbers
const maxVal = values.reduce((max, current) => (current > max ? current : max));
console.log(maxVal); // 99

// Finding object with maximum score
const students = [
  { name: "Aman", marks: 95 },
  { name: "John", marks: 88 },
  { name: "Sara", marks: 98 }
];

const topStudent = students.reduce((top, current) => {
  return current.marks > top.marks ? current : top;
});

console.log(topStudent); // { name: "Sara", marks: 98 }
```

### Quick Comparison Matrix

| **Method**   | **Return Value**                           | **Modifies Original?** | **Use Case**                                     |
| ------------ | ------------------------------------------ | ---------------------- | ------------------------------------------------ |
| **`map`**    | New array (same length)                    | ❌ No                   | Transform each element into something else       |
| **`filter`** | New array (subset length)                  | ❌ No                   | Keep only elements matching a criteria           |
| **`every`**  | `Boolean` (`true` / `false`)               | ❌ No                   | Verify if **all** elements satisfy a rule        |
| **`some`**   | `Boolean` (`true` / `false`)               | ❌ No                   | Verify if **any** element satisfies a rule       |
| **`reduce`** | Single value (number, object, array, etc.) | ❌ No                   | Aggregate, calculate totals, or restructure data |


### 1. Default Parameters

Default parameters allow you to initialize named function parameters with default values if no value or `undefined` is passed during invocation.

- **Syntax:** `function fn(param = defaultValue) { ... }`
    
- **Rule:** If a parameter is passed as `undefined` or omitted entirely, the default is triggered. If `null`, `0`, or `false` is passed, the default is **not** triggered.
    

JavaScript

```
function calculateTotal(price, tax = 0.05, discount = 0) {
  return price + (price * tax) - discount;
}

console.log(calculateTotal(100));            // 105 (tax = 0.05, discount = 0)
console.log(calculateTotal(100, 0.10));      // 110 (tax = 0.10, discount = 0)
console.log(calculateTotal(100, 0.10, 10));  // 100 (tax = 0.10, discount = 10)
```

### 2. Spread Operator (`...`)

The **Spread operator (`...`)** unpacks an iterable (like an array, string, or object) into individual elements or key-value pairs.

#### A. Spread in Array Literals

- **Combining/Concatenating Arrays:**
    
    JavaScript
    
    ```
    const primaryColors = ["red", "blue", "yellow"];
    const secondaryColors = ["green", "orange", "purple"];
    
    const allColors = [...primaryColors, ...secondaryColors];
    console.log(allColors); // ["red", "blue", "yellow", "green", "orange", "purple"]
    ```
    
- **Creating Shallow Copies:**
    
    JavaScript
    
    ```
    const original = [1, 2, 3];
    const copy = [...original]; // Creates an independent array reference
    copy.push(4);
    
    console.log(original); // [1, 2, 3] (Unchanged)
    console.log(copy);     // [1, 2, 3, 4]
    ```
    
- **Spreading Strings into Arrays:**
    
    JavaScript
    
    ```
    const letters = [..."JavaScript"];
    console.log(letters); // ['J', 'a', 'v', 'a', 'S', 'c', 'r', 'i', 'p', 't']
    ```
    

#### B. Spread in Object Literals

- **Cloning and Merging Objects:**
    
    JavaScript
    
    ```
    const user = { id: 101, name: "Aman" };
    const userDetails = { age: 24, city: "Delhi" };
    
    // Merging two objects
    const fullProfile = { ...user, ...userDetails };
    console.log(fullProfile); // { id: 101, name: "Aman", age: 24, city: "Delhi" }
    ```
    
- **Overriding Properties:**
    
    Properties that appear later in the object definition overwrite matching properties defined earlier.
    
    JavaScript
    
    ```
    const defaultSettings = { theme: "light", notifications: true, volume: 80 };
    
    // Customizing settings
    const userSettings = { ...defaultSettings, theme: "dark", volume: 50 };
    console.log(userSettings); // { theme: "dark", notifications: true, volume: 50 }
    ```
    

### 3. Rest Parameters (`...rest`)

The **Rest syntax (`...`)** looks identical to Spread but serves the opposite purpose: it **collects multiple remaining elements or arguments into a single array**.

- **Rule:** A rest parameter must always be the **last** parameter in a function definition.
    

JavaScript

```
// Collecting arbitrary arguments into an array
function sumAll(multiplier, ...numbers) {
  const sum = numbers.reduce((acc, curr) => acc + curr, 0);
  return sum * multiplier;
}

console.log(sumAll(2, 10, 20, 30)); // (10 + 20 + 30) * 2 = 120
```

#### Spread vs. Rest Difference

- **Spread:** _Expands_ an array/object into individual pieces (used inside function calls `fn(...arr)`, array brackets `[...arr]`, or object literals `{...obj}`).
    
- **Rest:** _Condenses_ multiple separate values into a single array (used in function parameter lists `function fn(...args)` or destructuring patterns).
    

### 4. Destructuring

Destructuring is a concise syntax that extracts values from arrays or properties from objects directly into distinct variables.

#### A. Array Destructuring

Elements are unpacked based on their **position/index**.

JavaScript

```
const rgb = [255, 140, 0];

// Basic assignment
const [red, green, blue] = rgb;
console.log(red);   // 255
console.log(green); // 140

// Skipping elements with blank commas
const [firstColor, , thirdColor] = ["red", "green", "blue"];
console.log(firstColor); // "red"
console.log(thirdColor); // "blue"

// Using Rest with Array Destructuring
const [winner, runnerUp, ...others] = ["Aman", "Sara", "John", "Emma", "Alex"];
console.log(winner); // "Aman"
console.log(others); // ["John", "Emma", "Alex"]
```

#### B. Object Destructuring

Properties are unpacked by matching **key names** (order does not matter).

JavaScript

```
const student = {
  name: "Sara",
  grade: "A",
  marks: 95,
  country: "Canada"
};

// Basic matching by key
const { name, grade } = student;
console.log(name);  // "Sara"
console.log(grade); // "A"

// Renaming variables during extraction (key: newVariableName)
const { marks: studentScore, country: origin = "USA" } = student;
console.log(studentScore); // 95
console.log(origin);       // "Canada" (used object's value instead of default)

// Destructuring in Function Parameters (Very common in UI frameworks)
function displayStudent({ name, marks }) {
  console.log(`${name} scored ${marks}%`);
}

displayStudent(student); // "Sara scored 95%"
```

#### C. Nested Destructuring

Unpacking data from deeply nested structures:

JavaScript

```
const order = {
  id: 5001,
  customer: {
    firstName: "John",
    address: { city: "London", zip: "EC1A" }
  },
  items: ["Book", "Pen"]
};

const {
  customer: {
    firstName,
    address: { city }
  },
  items: [firstItem]
} = order;

console.log(firstName); // "John"
console.log(city);      // "London"
console.log(firstItem); // "Book"
```

### Summary Reference

| **Feature**              | **Syntax Pattern**     | **Core Benefit**                                                    |
| ------------------------ | ---------------------- | ------------------------------------------------------------------- |
| **Default Parameters**   | `(param = defaultVal)` | Eliminates manual checks for missing/undefined arguments            |
| **Spread Operator**      | `[...arr]`, `{...obj}` | Unpacks iterable elements; creates shallow copies and merges data   |
| **Rest Parameter**       | `(...args)`            | Gathers indefinite arguments/elements into an array                 |
| **Array Destructuring**  | `const [a, b] = arr`   | Extracts items by position                                          |
| **Object Destructuring** | `const { x, y } = obj` | Extracts items by property key name with optional renaming/defaults |