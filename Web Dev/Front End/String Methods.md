JavaScript provides a wide variety of built-in methods on the `String` prototype to inspect, manipulate, search, and transform text.

> **Important Rule:** Strings in JavaScript are **immutable**. None of these methods modify the original string; they always return a **new string** or a new value.

### 1. Changing Case

- **`toUpperCase()`**: Converts all characters to uppercase.
    
- **`toLowerCase()`**: Converts all characters to lowercase.
    

JavaScript

```
let text = "JavaScript";

console.log(text.toUpperCase()); // "JAVASCRIPT"
console.log(text.toLowerCase()); // "javascript"
```

### 2. Searching & Checking Content

- **`includes(searchString)`**: Returns `true` if the string contains the specified text, otherwise `false`.
    
- **`startsWith(searchString)`**: Checks if the string begins with the given text.
    
- **`endsWith(searchString)`**: Checks if the string ends with the given text.
    
- **`indexOf(searchString)`**: Returns the index of the **first occurrence** of a substring, or `-1` if not found.
    
- **`lastIndexOf(searchString)`**: Returns the index of the **last occurrence** of a substring, or `-1` if not found.
    

JavaScript

```
let phrase = "Learning JavaScript is fun";

console.log(phrase.includes("Java"));     // true
console.log(phrase.startsWith("Learn"));  // true
console.log(phrase.endsWith("fun"));      // true
console.log(phrase.indexOf("a"));         // 2 (first 'a' in "Learning")
console.log(phrase.lastIndexOf("a"));     // 12 (in "JavaScript")
console.log(phrase.indexOf("Python"));    // -1 (not found)
```

### 3. Extracting Substrings

- **`slice(startIndex, endIndex)`**: Extracts a portion of the string from `startIndex` up to (but not including) `endIndex`. Supports negative indices to count from the end.
    
- **`substring(startIndex, endIndex)`**: Similar to `slice`, but treats negative values as `0`.
    
- **`at(index)`**: Returns the character at the specified index. Unlike bracket notation `str[index]`, `at()` supports negative integers to count from the end.
    
- **`charAt(index)`**: Returns the character at the specified index (returns `""` if index is out of range).
    

JavaScript

```
let str = "Frontend Developer";

console.log(str.slice(0, 8));     // "Frontend" (indexes 0 to 7)
console.log(str.slice(-9));       // "Developer" (last 9 characters)
console.log(str.substring(0, 8)); // "Frontend"

console.log(str.charAt(0));       // "F"
console.log(str.at(-1));          // "r" (last character)
```

### 4. Trimming & Padding

- **`trim()`**: Removes whitespace from both the beginning and end of a string. Useful for trimming spaces in passwords as there cannot be spaces in the beginning and end of password.
    
- **`trimStart()` / `trimEnd()`**: Removes whitespace only from the start or end.
    
- **`padStart(targetLength, padString)`**: Pads the start of a string until it reaches the target length.
    
- **`padEnd(targetLength, padString)`**: Pads the end of a string until it reaches the target length.
    

JavaScript

```
let rawEmail = "   user@example.com  ";
console.log(rawEmail.trim()); // "user@example.com"

let cardLastDigits = "4321";
console.log(cardLastDigits.padStart(8, "*")); // "****4321"
```

### 5. Replacing Content

- **`replace(searchValue, newValue)`**: Replaces the **first occurrence** of a substring or pattern.
    
- **`replaceAll(searchValue, newValue)`**: Replaces **all occurrences** of a substring or pattern.
    

JavaScript

```
let message = "Cats are cool. Cats are fast.";

console.log(message.replace("Cats", "Dogs"));    // "Dogs are cool. Cats are fast."
console.log(message.replaceAll("Cats", "Dogs")); // "Dogs are cool. Dogs are fast."
```

### 6. Splitting & Repeating

- **`split(separator)`**: Splits a string into an array of substrings based on a delimiter.
    
- **`repeat(count)`**: Returns a new string with the specified number of copies joined together.
    

JavaScript

```
// Splitting into an array
let tags = "html,css,javascript";
let tagArray = tags.split(",");
console.log(tagArray); // ["html", "css", "javascript"]

// Repeating strings
console.log("Ha".repeat(3)); // "HaHaHa"
```

### Quick Cheat Sheet

|**Method**|**What It Does**|**Example Return**|
|---|---|---|
|`str.toUpperCase()`|Converts to upper case|`"JS"`|
|`str.toLowerCase()`|Converts to lower case|`"js"`|
|`str.trim()`|Removes leading/trailing spaces|`"clean"`|
|`str.includes("abc")`|Checks for presence of substring|`true` / `false`|
|`str.indexOf("a")`|First index of substring (or `-1`)|`0`|
|`str.slice(start, end)`|Extracts slice by index|`"sub"`|
|`str.replace(a, b)`|Replaces first occurrence|`"new string"`|
|`str.replaceAll(a, b)`|Replaces all occurrences|`"new string"`|
|`str.split(delimiter)`|Converts string to array|`["a", "b"]`|
|`str.repeat(n)`|Repeats string $n$ times|`"abab"`|