A **Function** in JavaScript is a reusable block of code designed to perform a particular task. Functions allow you to write code once and execute it multiple times with different inputs.

### 1. Function Declarations

The traditional way to define a function using the `function` keyword. These are **hoisted** (they can be called before they are defined in the code).

JavaScript

```
function greet(name) {
  return `Hello, ${name}!`;
}

// Calling / Invoking the function
console.log(greet("Alex")); // "Hello, Alex!"
```

### 2. Function Expressions

A function can also be stored inside a variable. Function expressions are **not hoisted**.

JavaScript

```
const add = function (a, b) {
  return a + b;
};

console.log(add(5, 3)); // 8
```

### 3. Arrow Functions (ES6)

A modern, concise syntax for writing function expressions using the `=>` ("fat arrow") token.

JavaScript

```
// Standard arrow function
const multiply = (x, y) => {
  return x * y;
};

// Implicit return (single expression without curly braces)
const square = n => n * n;

console.log(square(4)); // 16
```

> **Key differences for Arrow Functions:**
> 
> - If there is only **one parameter**, parentheses `()` are optional.
>     
> - If the body contains only **one expression**, you can omit `{}` and the `return` keyword (implicit return).
>     
> - Arrow functions do not have their own `this` context (they inherit `this` from the surrounding scope).
>     

### 4. Parameters vs. Arguments

- **Parameters:** The variable names listed in the function definition.
    
- **Arguments:** The real values passed to the function when calling it.
    

#### Default Parameters (ES6)

You can assign fallback values to parameters if no argument is passed:

JavaScript

```
function welcome(user = "Guest") {
  return `Welcome, ${user}!`;
}

console.log(welcome());        // "Welcome, Guest!"
console.log(welcome("Sarah")); // "Welcome, Sarah!"
```

#### Rest Parameters (`...rest`)

Collects an indefinite number of arguments into an array:

JavaScript

```
function sumAll(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(sumAll(1, 2, 3, 4)); // 10
```

### 5. Return Values

A function immediately stops executing when it hits the `return` statement and outputs a value. If no `return` is specified, the function outputs **`undefined`** by default.

JavaScript

```
function checkScore(score) {
  if (score >= 50) {
    return "Passed"; // Exits here if true
  }
  return "Failed";
}

function doNothing() {}
console.log(doNothing()); // undefined
```

### 6. Function Scope

Variables declared inside a function are local to that function and cannot be accessed from the outside:

JavaScript

```
function testScope() {
  let secret = "12345";
  console.log(secret); // Accessible inside
}

testScope();
// console.log(secret); // ❌ ReferenceError: secret is not defined
```

### Summary Comparison

| **Type**           | **Syntax Example**           | **Hoisted?** | **Has Own this?** |
| ------------------ | ---------------------------- | ------------ | ----------------- |
| **Declaration**    | `function name() {}`         | Yes          | Yes               |
| **Expression**     | `const name = function() {}` | ❌ No         | Yes               |
| **Arrow Function** | `const name = () => {}`      | ❌ No         | ❌ No (Lexical)    |

## Create a Function to roll a dice n display numbers from 1 to 6

```
function dice(){
	let val=Math.floor(Math.random()*6)+1;
	console.log(val);
}

dice()
```

## Function to print Multiplication Table of any number

```
let n=prompt("Enter the number you want tables for");

n=parseInt(n);

function tables(n) {
	for(let i=1; i<=10; i++){
		console.log(n*i);
	}
}

tables(n)
```


## Nameless Functions

```
let sum = function(a,b){
	return a+b;
}
sum(4,5);
```

## Higher Order Functions

```
function multiplegreet(func, n){
	for(let i=1; i<=n; i++){
	func();
	}
}
let greet=function(){
	console.log("hello");
}
multiplegreet(greet, 5);
```

```
function multiplegreet(func, n){
	for(let i=1; i<=n; i++){
	func();
	}
}
multiplegreet(function(){console.log("namaste")}, 100);
```

## Higher Order Functions with Returns

```
function oddEvenFactory(request){
	if(request=="odd"){
		let odd=function(n){
			console.log(!(n%2==0));
		}
		return odd;
	}
	else if(request=="even"){
		return function(n){
			console.log(n%2==0);
		}
	}
	else{
		console.log("wrong request");
	}
}
let request="odd";
```

A **Higher-Order Function (HOF)** is a function that does at least one of the following:

1. Takes one or more functions as arguments (callbacks).
    
2. **Returns a new function as its result.**
    

When a higher-order function returns another function, it acts as a **function factory**—dynamically generating customized functions tailored to specific parameters.

### 1. Basic Example: A Function Returning a Function

Instead of returning a primitive value like a number or string, the outer function returns an entire function definition:

JavaScript

```
function greetFactory(greeting) {
  // Returns a new function
  return function (name) {
    return `${greeting}, ${name}!`;
  };
}

// Step 1: Generate specialized functions
const sayHello = greetFactory("Hello");
const sayHola = greetFactory("Hola");

// Step 2: Invoke the returned functions
console.log(sayHello("Alex")); // "Hello, Alex!"
console.log(sayHola("Carlos")); // "Hola, Carlos!"

// Direct invocation (calling both in one line)
console.log(greetFactory("Good morning")("Sara")); // "Good morning, Sara!"
```

### 2. How It Works: Lexical Scope & Closures

When an inner function is returned, it retains access to the variables and parameters of its parent outer function even **after the outer function has finished executing**. This mechanism is called a **closure**.

JavaScript

```
function createMultiplier(multiplier) {
  // 'multiplier' is remembered by the inner function
  return function (number) {
    return number * multiplier;
  };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(10)); // 20
console.log(triple(10)); // 30
```

### 3. Arrow Function Syntax (Currying / Concise Factories)

Using arrow functions makes returning functions concise:

JavaScript

```
// Verbose
const multiply = function (a) {
  return function (b) {
    return a * b;
  };
};

// Modern, single-line arrow function
const multiplyArrow = a => b => a * b;

const multiplyBy5 = multiplyArrow(5);
console.log(multiplyBy5(6)); // 30
```

### 4. Practical Real-World Patterns

#### A. Role/Permission Validator

Create reusable check functions based on role requirements:

JavaScript

```
function checkPermission(requiredRole) {
  return function (userRole) {
    return userRole === requiredRole;
  };
}

const isAdmin = checkPermission("admin");
const isEditor = checkPermission("editor");

console.log(isAdmin("admin")); // true
console.log(isAdmin("guest")); // false
```

#### B. Custom Discount / Tax Calculator

JavaScript

```
function createTaxCalculator(taxRate) {
  return function (amount) {
    return amount + amount * taxRate;
  };
}

const applyStandardTax = createTaxCalculator(0.18); // 18% tax
const applyReducedTax = createTaxCalculator(0.05);   // 5% tax

console.log(applyStandardTax(100)); // 118
console.log(applyReducedTax(100));   // 105
```

### Key Takeaways

- Returning a function allows you to configure a base set of logic once and reuse it across different contexts.
    
- The returned function remembers its outer environment via closures.
    
- Calling the outer function returns a function reference; adding a second pair of parentheses `()` executes the inner function.

# Methods

```
const calculator = {
num : 66,
add: function(a,b){
return a+b;
},
sub: function(a,b){
return a-b;
},
mul: function(a,b){
return a*b;
}
};
```

In JavaScript, a **method** is simply a function that is stored as a property inside an object.

While regular functions exist independently, methods are called on or associated with specific objects, prototypes, or data types.

### 1. Defining Methods on Objects

There are a few standard ways to define methods on an object literal:

#### A. Modern Method Shorthand (ES6 — Preferred)

JavaScript

```
const calculator = {
  brand: "Casio",
  
  // Method definition shorthand
  add(a, b) {
    return a + b;
  },
  
  subtract(a, b) {
    return a - b;
  }
};

console.log(calculator.add(10, 5));      // 15
console.log(calculator.subtract(10, 5)); // 5
```

#### B. Traditional Function Expression Property

JavaScript

```
const user = {
  name: "Alex",
  greet: function () {
    return `Hello, my name is ${this.name}`;
  }
};

console.log(user.greet()); // "Hello, my name is Alex"
```

### 2. The `this` Keyword in Methods

Inside an object method, the keyword **`this`** refers to the **object executing the method**:

JavaScript

```
const person = {
  firstName: "Jane",
  lastName: "Doe",
  fullName() {
    // 'this' refers to the person object
    return `${this.firstName} ${this.lastName}`;
  }
};

console.log(person.fullName()); // "Jane Doe"
```

> **Important Arrow Function Gotcha:**
> 
> Do **not** use arrow functions for object methods if you need access to `this`. Arrow functions do not bind their own `this` context—they inherit `this` from the outer lexical scope, which usually points to the global `window` object instead of your object.
> 
> JavaScript
> 
> ```
> const car = {
>   speed: 100,
>   // ❌ Arrow function has no 'this' binding for 'car'
>   checkSpeed: () => console.log(this.speed) 
> };
> car.checkSpeed(); // undefined
> ```

### 3. Categories of Built-in Methods in JavaScript

JavaScript provides hundreds of built-in methods across its native prototypes and static namespaces:

- **Object Methods (`Object.*`):** Static utilities like `Object.keys()`, `Object.values()`, and `Object.entries()` to inspect and iterate over object properties.
    
- **String Methods (`String.prototype.*`):** Methods to manipulate and inspect text, such as `.toUpperCase()`, `.trim()`, `.slice()`, `.includes()`, and `.split()`.
    
- **Array Methods (`Array.prototype.*`):** Methods to modify or process arrays, like `.push()`, `.pop()`, `.splice()`, `.map()`, `.filter()`, and `.reduce()`.
    
- **Math Methods (`Math.*`):** Static mathematical utilities like `Math.round()`, `Math.floor()`, `Math.max()`, and `Math.random()`.
    

### 4. Method Chaining

Because many methods return an updated object or new array/string, you can chain multiple methods consecutively in a single line:

JavaScript

```
const rawInput = "   learn javascript   ";

// String method chaining: trim -> uppercase -> replace
const formatted = rawInput
  .trim()
  .toUpperCase()
  .replace("JAVASCRIPT", "JS");

console.log(formatted); // "LEARN JS"

// Array method chaining: filter -> map
const numbers = [1, 2, 3, 4, 5, 6];
const result = numbers
  .filter(n => n % 2 === 0) // [2, 4, 6]
  .map(n => n * 10);        // [20, 40, 60]

console.log(result); // [20, 40, 60]
```

### Function vs. Method Summary

|**Feature**|**Standalone Function**|**Object Method**|
|---|---|---|
|**Definition**|Standalone code block|Function attached as a property of an object|
|**Invocation**|`myFunction()`|`myObject.myMethod()`|
|**`this` Context**|Global/undefined (in strict mode)|Points to the owner/calling object|



# Practice Questions

### Qs1. Return Array Elements Larger Than a Number

Iterate through the array and collect elements that satisfy the condition (or use the built-in `.filter()` method).

JavaScript

```
// Approach 1: Using a standard for...of loop
function getLargerElements(arr, num) {
  let result = [];
  for (let el of arr) {
    if (el > num) {
      result.push(el);
    }
  }
  return result;
}

// Approach 2: Using .filter()
// const getLargerElements = (arr, num) => arr.filter(el => el > num);

// Test
console.log(getLargerElements([10, 5, 20, 8, 15, 3], 9)); // [10, 20, 15]
```

### Qs2. Extract Unique Characters from a String

Traverse the string and append characters to a result string only if they haven't been added yet.

JavaScript

```
// Approach 1: Iterative check
function getUniqueChars(str) {
  let uniqueStr = "";
  for (let char of str) {
    if (!uniqueStr.includes(char)) {
      uniqueStr += char;
    }
  }
  return uniqueStr;
}

// Approach 2: Using Set and .join()
// const getUniqueChars = str => [...new Set(str)].join("");

// Test
let str = "abcdabcdefgggh";
console.log(getUniqueChars(str)); // "abcdefgh"
```

### Qs3. Find the Longest Country Name

Track the longest string found while looping through the list.

JavaScript

```
function getLongestCountry(countries) {
  let longest = countries[0] || "";

  for (let country of countries) {
    if (country.length > longest.length) {
      longest = country;
    }
  }

  return longest;
}

// Test
const countryList = ["Australia", "Germany", "United States of America"];
console.log(getLongestCountry(countryList)); // "United States of America"
```

### Qs4. Count the Number of Vowels in a String

Check each lowercase character against the vowel set (`a, e, i, o, u`).

JavaScript

```
function countVowels(str) {
  let count = 0;
  const vowels = "aeiouAEIOU";

  for (let char of str) {
    if (vowels.includes(char)) {
      count++;
    }
  }

  return count;
}

// Test
console.log(countVowels("JavaScript")); // 3 ('a', 'a', 'i')
console.log(countVowels("developer"));  // 4 ('e', 'e', 'o', 'e')
```

### Qs5. Generate a Random Number Within a Range `(start, end)`

Use `Math.random()` scaled by the difference between `end` and `start` (inclusive).

JavaScript

```
function getRandomInRange(start, end) {
  return Math.floor(Math.random() * (end - start + 1)) + start;
}

// Test
console.log(getRandomInRange(10, 20)); // Random integer between 10 and 20
console.log(getRandomInRange(1, 6));   // Random dice roll (1 to 6)
```