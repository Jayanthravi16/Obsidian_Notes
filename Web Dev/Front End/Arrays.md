An **Array** in JavaScript is an ordered collection of values. Arrays can store multiple elements under a single variable name, including mixed data types (numbers, strings, booleans, objects, or other arrays).

### 1. Creating and Accessing Arrays

Arrays are zero-indexed (the first element is at index `0`).

JavaScript

```
// Creating an array using array literal notation []
const fruits = ["Apple", "Banana", "Cherry"];

// Accessing elements by index
console.log(fruits[0]); // "Apple"
console.log(fruits[1]); // "Banana"
console.log(fruits[fruits.length - 1]); // "Cherry" (Last element)

// Modifying elements (Arrays are mutable)
fruits[1] = "Blueberry";
console.log(fruits); // ["Apple", "Blueberry", "Cherry"]
```

### 2. Common Array Properties and Basic Methods

#### Adding and Removing Elements

- **`push(...items)`**: Adds one or more elements to the **end** and returns the new length.
    
- **`pop()`**: Removes and returns the **last** element.
    
- **`unshift(...items)`**: Adds one or more elements to the **beginning** and returns the new length.
    
- **`shift()`**: Removes and returns the **first** element.
    

JavaScript

```
const colors = ["red", "green"];

colors.push("blue");      // ["red", "green", "blue"]
colors.pop();             // Returns "blue", array is ["red", "green"]
colors.unshift("yellow"); // ["yellow", "red", "green"]
colors.shift();           // Returns "yellow", array is ["red", "green"]
```

### 3. Searching and Slicing

- **`includes(value)`**: Returns `true` if the array contains the value, otherwise `false`.
    
- **`indexOf(value)`**: Returns the first index of an element, or `-1` if not found.
    
- **`slice(start, end)`**: Returns a shallow copy of a portion of an array (non-mutating).
    
- **`splice(start, deleteCount, ...items)`**: Adds, removes, or replaces elements in-place (mutating).
    

JavaScript

```
const numbers = [10, 20, 30, 40, 50];

// Searching
console.log(numbers.includes(20)); // true
console.log(numbers.indexOf(99));  // -1

// Slicing (non-mutating)
const subset = numbers.slice(1, 4); // [20, 30, 40]

// Splicing (mutating: remove 1 element at index 2, insert 99)
numbers.splice(2, 1, 99);
console.log(numbers); // [10, 20, 99, 40, 50]
```

### 4. Joining and Reversing

- **`join(separator)`**: Converts all array elements into a single string joined by the separator.
    
- **`reverse()`**: Reverses an array in place (mutating). Changes the Parent Array Permanently.
    
- **`concat(...arrays)`**: Merges two or more arrays into a new array. A new array is created, parents reamin same with no changes.
    

JavaScript

```
const letters = ["J", "a", "v", "a"];

console.log(letters.join("")); // "Java"
console.log(letters.reverse()); // ["a", "v", "a", "J"]
```

### 5. Higher-Order Array Iteration Methods

Modern JavaScript relies heavily on built-in iteration methods that accept callback functions:

- **`forEach(callback)`**: Executes a function once for each array element.
    
- **`map(callback)`**: Creates a **new array** populated with the results of calling the function on every element.
    
- **`filter(callback)`**: Creates a **new array** with all elements that pass the test condition.
    
- **`find(callback)`**: Returns the **first element** that satisfies the condition, or `undefined`.
    
- **`reduce(callback, initialValue)`**: Reduces the array to a single cumulative value.
    

JavaScript

```
const nums = [1, 2, 3, 4, 5];

// map: Double every number
const doubled = nums.map(n => n * 2); // [2, 4, 6, 8, 10]

// filter: Keep only even numbers
const evens = nums.filter(n => n % 2 === 0); // [2, 4]

// find: Find the first number greater than 3
const found = nums.find(n => n > 3); // 4

// reduce: Sum all numbers
const total = nums.reduce((sum, n) => sum + n, 0); // 15
```

### Quick Summary Reference

| **Method**                 | **Purpose**                       | **Modifies Original?** |
| -------------------------- | --------------------------------- | ---------------------- |
| `push()` / `pop()`         | Add/remove from end               | Yes                    |
| `unshift()` / `shift()`    | Add/remove from start             | Yes                    |
| `slice()`                  | Extract a sub-array               | ❌ No                   |
| `splice()`                 | Add/remove elements at an index   | Yes                    |
| `map()` / `filter()`       | Transform/filter into a new array | ❌ No                   |
| `includes()` / `indexOf()` | Check existence / find index      | ❌ No                   |

### 1. `concat()` — Merging Arrays

Combines two or more arrays into a **new array**. It is non-mutating and leaves the original arrays unchanged.

- **Syntax:** `array.concat(value1, value2, ...)`
    

JavaScript

```
const fruits = ["apple", "banana"];
const veggies = ["carrot", "spinach"];

const combined = fruits.concat(veggies);

console.log(combined); // ["apple", "banana", "carrot", "spinach"]
console.log(fruits);   // ["apple", "banana"] (original unchanged)
```

### 2. `reverse()` — Reversing Order

Reverses the elements of an array **in place** (mutating the original array).

- **Syntax:** `array.reverse()`
    

JavaScript

```
const numbers = [1, 2, 3, 4, 5];

numbers.reverse();

console.log(numbers); // [5, 4, 3, 2, 1] (mutated)
```

### 3. `slice()` — Extracting Elements (Non-Mutating)

Returns a shallow copy of a portion of an array from `startIndex` up to (but not including) `endIndex`. It supports negative indices to count from the end.

- **Syntax:** `array.slice(startIndex, endIndex)`
    

JavaScript

```
const animals = ["cat", "dog", "elephant", "tiger", "lion"];

const pets = animals.slice(0, 2);       // Indices 0 and 1
const wildAnimals = animals.slice(2);   // From index 2 to the end
const lastTwo = animals.slice(-2);      // Last two elements

console.log(pets);        // ["cat", "dog"]
console.log(wildAnimals); // ["elephant", "tiger", "lion"]
console.log(lastTwo);     // ["tiger", "lion"]
console.log(animals);     // Original array remains unchanged
```

### 4. `splice()` — Adding / Removing / Replacing Elements (Mutating)

Changes the contents of an array **in place** by removing existing elements and/or adding new elements. It returns an array of the deleted elements.

- **Syntax:** `array.splice(startIndex, deleteCount, item1, item2, ...)`
    

JavaScript

```
// A. Deleting elements
const months = ["Jan", "March", "April", "June"];
const removed = months.splice(1, 2); // Removes 2 elements starting at index 1
console.log(months);  // ["Jan", "June"]
console.log(removed); // ["March", "April"]

// B. Inserting elements without deleting
months.splice(1, 0, "Feb"); // At index 1, delete 0 elements, insert "Feb"
console.log(months); // ["Jan", "Feb", "June"]

// C. Replacing elements
months.splice(2, 1, "March"); // At index 2, replace 1 element with "March"
console.log(months); // ["Jan", "Feb", "March"]
```

### 5. `sort()` — Sorting Elements (Mutating)

Sorts the elements of an array **in place** and returns the sorted array.

> **Important Gotcha:** By default, `.sort()` converts elements into strings and compares their UTF-16 code unit values. To sort numbers correctly, you **must** pass a comparison function.

- **Syntax:** `array.sort(compareFunction)`
    

JavaScript

```
// A. Alphabetical sorting (works fine by default)
const names = ["Charlie", "Alice", "Bob"];
names.sort();
console.log(names); // ["Alice", "Bob", "Charlie"]

// B. Numeric sorting (Default failure vs Custom Comparator)
const scores = [40, 100, 1, 5, 25, 10];
scores.sort(); 
console.log(scores); // [1, 10, 100, 25, 40, 5] -> Incorrect (sorted as strings)

// Ascending Order (a - b)
scores.sort((a, b) => a - b);
console.log(scores); // [1, 5, 10, 25, 40, 100]

// Descending Order (b - a)
scores.sort((a, b) => b - a);
console.log(scores); // [100, 40, 25, 10, 5, 1]
```

### Comparison Summary

| **Method**      | **Primary Purpose**              | **Mutates Original Array?** | **Returns**                             |
| --------------- | -------------------------------- | --------------------------- | --------------------------------------- |
| **`concat()`**  | Merge multiple arrays into one   | ❌ No                        | A brand new merged array                |
| **`reverse()`** | Invert the order of elements     | **Yes**                     | The reversed original array             |
| **`slice()`**   | Extract a segment by index range | ❌ No                        | A new array containing the sliced items |
| **`splice()`**  | Add, remove, or replace elements | **Yes**                     | An array of deleted items               |
| **`sort()`**    | Arrange elements in order        | **Yes**                     | The sorted original array               |

### 1. Array References (Pass-by-Reference)

In JavaScript, primitive data types (like numbers and strings) are stored and copied by **value**, while arrays and objects are stored and copied by **reference**.

When you assign an array to a new variable, you are **not** creating a new, independent copy. Instead, you are copying the **memory address (pointer)** where the array lives.

JavaScript

```
let original = [1, 2, 3];
let alias = original; // Both variables point to the exact same array in memory

alias.push(4);

console.log(original); // [1, 2, 3, 4] -> Mutated!
console.log(alias);    // [1, 2, 3, 4]
console.log(original === alias); // true (Identical memory reference)
```

#### Comparing Arrays

Because arrays are compared by memory address (reference), two separate arrays containing the exact same values will evaluate to `false`:

JavaScript

```
let arr1 = [1, 2, 3];
let arr2 = [1, 2, 3];

console.log(arr1 === arr2); // false (different locations in memory)
```

#### Creating a True Shallow Copy

To create a new, detached copy rather than copying the reference, use the **Spread Operator (`...`)** or **`slice()`**:

JavaScript

```
let original = [1, 2, 3];
let trueCopy = [...original]; // or original.slice()

trueCopy.push(99);
console.log(original); // [1, 2, 3] (Unchanged)
console.log(trueCopy); // [1, 2, 3, 99]
```

### 2. Constant Arrays (`const` with Arrays)

Declaring an array with `const` does **not** make the array immutable.

- **What `const` protects:** It prevents the variable from being **reassigned** to a new memory address or value.
    
- **What `const` allows:** You are completely free to **mutate** the array (add, remove, or modify elements).
    

JavaScript

```
const numbers = [10, 20, 30];

//  Allowed: Modifying the contents
numbers[0] = 99;
numbers.push(40);
numbers.pop();
console.log(numbers); // [99, 20, 30]

// ❌ Not Allowed: Reassigning the variable to a new array
// numbers = [1, 2, 3]; // TypeError: Assignment to constant variable.
```

### 3. Nested Arrays (Multidimensional Arrays)

A nested array is simply an array that contains other arrays as its elements. They are commonly used to represent grids, tables, matrices, or coordinate systems.

#### Accessing Nested Elements (Chained Bracket Notation)

Access elements using consecutive bracket pairs: `array[outerIndex][innerIndex]`.

JavaScript

```
// A 3x3 Grid (Tic-Tac-Toe board)
const grid = [
  ["X", "O", "X"], // Index 0
  ["O", "X", "O"], // Index 1
  ["O", "O", "X"]  // Index 2
];

// Row index 0, column index 1
console.log(grid[0][1]); // "O"

// Row index 2, column index 2
console.log(grid[2][2]); // "X"

// Modifying an element inside a nested array
grid[1][0] = "X";
console.log(grid[1]); // ["X", "X", "O"]
```

#### Iterating Over Nested Arrays

Use nested loops to traverse multidimensional arrays:

JavaScript

```
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

for (let row = 0; row < matrix.length; row++) {
  for (let col = 0; col < matrix[row].length; col++) {
    console.log(`Element at [${row}][${col}]: ${matrix[row][col]}`);
  }
}
```

### Quick Takeaway Summary

| **Concept**         | **Key Behavior**                                                                        |
| ------------------- | --------------------------------------------------------------------------------------- |
| **Array Reference** | Assigning `arrB = arrA` links them to the same memory space; changing one affects both. |
| **`const` Arrays**  | The variable pointer is locked, but you can freely mutate the array contents.           |
| **Nested Arrays**   | Arrays within arrays; access data using chained brackets like `matrix[i][j]`.           |