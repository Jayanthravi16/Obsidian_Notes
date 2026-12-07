Loops in JavaScript are control structures used to repeat a block of code multiple times until a specified condition is met.

### 1. The Standard `for` Loop

Used when you know beforehand how many times you need to iterate.

- **Syntax:** `for (initialization; condition; step) { ... }`
    

JavaScript

```
for (let i = 1; i <= 5; i++) {
  console.log(`Count: ${i}`);
}
// Output: 1, 2, 3, 4, 5

// Iterating over an array using index
const tasks = ["clean", "code", "sleep"];
for (let i = 0; i < tasks.length; i++) {
  console.log(tasks[i]);
}
```

### 2. The `while` Loop

Runs continuously as long as the test condition remains `true`. Use this when you don’t know in advance how many iterations are required.

- **Syntax:** `while (condition) { ... }`
    

JavaScript

```
let count = 3;

while (count > 0) {
  console.log(`T-minus: ${count}`);
  count--;
}
console.log("Liftoff!");
```

### 3. The `do...while` Loop

Similar to the `while` loop, but it guarantees that the code block executes **at least once** before checking the condition.

- **Syntax:** `do { ... } while (condition);`
    

JavaScript

```
let number = 10;

do {
  console.log(`Runs once even if condition is false: ${number}`);
  number++;
} while (number < 5);
```

### 4. The `for...of` Loop (Iterables: Arrays, Strings, etc.)

Introduced in ES6, this is the modern, cleanest way to loop directly over the **values** of an iterable collection (such as an Array, String, Map, or Set).

- **Syntax:** `for (const item of iterable) { ... }`
    

JavaScript

```
// Iterating over an array
const colors = ["red", "green", "blue"];
for (const color of colors) {
  console.log(color);
}

// Iterating over a string
for (const char of "Dev") {
  console.log(char); // "D", "e", "v"
}
```

### 5. The `for...in` Loop (Object Keys)

Used to iterate over all enumerable **keys (properties)** of an object.

- **Syntax:** `for (const key in object) { ... }`
    

JavaScript

```
const user = {
  name: "Alex",
  role: "Admin",
  level: 5
};

for (const key in user) {
  console.log(`${key}: ${user[key]}`);
}
// name: Alex
// role: Admin
// level: 5
```

> **Caution:** Avoid using `for...in` on arrays because it iterates over indices as string keys rather than values and does not guarantee index order. Use `for...of` or standard `for` on arrays.

### 6. Loop Control Statements: `break` and `continue`

- **`break`**: Immediately terminates the entire loop and jumps to the code following it.
    
- **`continue`**: Skips the rest of the current iteration and jumps directly to the next cycle.
    

JavaScript

```
// break: Exit early when 3 is reached
for (let i = 1; i <= 5; i++) {
  if (i === 3) break;
  console.log(i); // 1, 2
}

// continue: Skip odd numbers
for (let i = 1; i <= 6; i++) {
  if (i % 2 !== 0) continue; // Skip iteration if odd
  console.log(i); // 2, 4, 6
}
```

### Quick Selection Guide

|**Loop Type**|**Best Used For**|**Iterates Over**|
|---|---|---|
|**`for`**|Exact numerical steps / custom index stepping|Index counters (`i`)|
|**`while`**|Unknown number of cycles based on a state change|Boolean condition|
|**`do...while`**|When code must execute at least once (e.g., user prompts)|Boolean condition|
|**`for...of`**|Arrays, Strings, Sets, Maps|Element **values**|
|**`for...in`**|Plain objects|Object **keys**|

## Print Odd Numbers 

Print all Odd Numbers from 1 to 15

```
for(let i=1; i<=15; i++){
	if(i%2!=0){
		console.log(i);
	}
}
```


## Print Even Numbers 

Print all Even Numbers from 2 to 10

```
for(let i=2; i<=10; i++){
	if(i%2==0){
		console.log(i);
	}
}
```

## Print the multiplication table of 5

```
for(let i=1; i<=10; i++){
	console.log(i*5);
}
```

## Print Tables for the Number by taking input from the user

```
let n=prompt("Enter Your Number")
n=parseInt(n);
for(let i=1; i<=10; i++){
	console.log(i*n);
}
```

Here we use the **prompt** keyword  to take input from the user. **prompt** by default takes the input in string format, so we use **parseInt()** function to convert/extract the number from string.

## Movie Guessr Game

```
let guess = prompt("Enter the movie name");
const movie = "aarya";
while(guess!=movie){
	if(guess=="quit"){
		console.log("Game exitted");
		break;
	}
	else{
		guess=prompt("Wrong guess. Please try again")
	}
}
if(guess==movie){
	console.log("You got it right!!!")
}
```


