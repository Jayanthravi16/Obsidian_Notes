## Using the Console

Javascript uses **REPL** (Read Evaluate Print Loop)

**REPL** stands for **Read-Eval-Print Loop**. It is an interactive programming environment where you can type code and get immediate feedback without having to create files, set up build tools, or compile anything.

### How the Cycle Works:

- **Read:** It takes the line of JavaScript code you typed and parses it into memory.
- **Eval (Evaluate):** It executes/runs the code.    
- **Print:** It prints the result or return value immediately to your screen.
- **Loop:** It waits for your next input, keeping whatever variables or functions you defined in memory for that session.

### Where Can You Find a JavaScript REPL?

1. **Your Web Browser Console (Zero Setup):**
    
    - Right-click anywhere on this page $\rightarrow$ select **Inspect** $\rightarrow$ click the **Console** tab.
        
    - Type `2 + 2` or `console.log("Hello World!")` and press **Enter**.
        
2. **Node.js REPL (In Your Terminal):**
    
    - If you have Node.js installed, open your terminal/command prompt, type `node`, and hit **Enter**. You now have a terminal-based playground.
        

> **Why it matters:** As a beginner, use the REPL to test small snippets, experiment with syntax, or check how built-in methods behave before writing them into a larger project.

## 2. What Kind of Language is JavaScript?

To understand JavaScript, it helps to look at its core characteristics:

### High-Level

You don’t have to manage computer memory (like allocating RAM or freeing pointers in C/C++). JavaScript has an automatic **Garbage Collector** that cleans up unused data behind the scenes.

### Dynamically Typed (and Weakly Typed)

- **Dynamic:** You don’t need to declare what type of data a variable holds (e.g., `number`, `string`). The type is determined automatically at runtime and can change:
``` 
let score = 100;    // Number
score = "One Hundred"; // Totally valid in JS (though use with care!) 
```
- **Weakly Typed:** JavaScript tries to be helpful by coercing (converting) types automatically when performing operations, which can sometimes lead to quirks (like `'5' + 3` resulting in `'53'`).

### Interpreted / Just-In-Time (JIT) Compiled

Traditionally, JS was a purely interpreted language (read line-by-line). Modern engines like Chrome's **V8** or Firefox's **SpiderMonkey** use **JIT Compilation**—they compile JavaScript into optimized machine code right before it runs, making it blazing fast.

### Multi-Paradigm
An **Array** in JavaScript is an ordered collection of values. Arrays can store multiple elements under a single variable name, including mixed data types (numbers, strings, booleans, objects, or other arrays).

JavaScript is technically a **hybrid: a Just-In-Time (JIT) compiled language**.

While it was originally created as a purely interpreted, line-by-line scripting language, modern engines (such as Google Chrome's **V8**, Mozilla Firefox's **SpiderMonkey**, or Node.js) compile JavaScript source code directly into optimized machine code right before and during execution.

### How the Modern JavaScript Engine Works

```
                     ┌────────────────────────┐
                     │   JavaScript Code      │
                     └───────────┬────────────┘
                                 │
                                 ▼
                     ┌────────────────────────┐
                     │   Parser / Lexer       │  (Tokenizes code)
                     └───────────┬────────────┘
                                 │
                                 ▼
                     ┌────────────────────────┐
                     │  Abstract Syntax Tree  │  (AST)
                     │        (AST)           │
                     └───────────┬────────────┘
                                 │
                                 ▼
                     ┌────────────────────────┐
                     │      Interpreter       │  (e.g., Ignition in V8)
                     │ (Generates Bytecode)   │
                     └─────┬────────────┬─────┘
                           │            │
                           │ Executes   │ Monitors "Hot Code"
                           ▼            ▼
                   ┌──────────────┐   ┌────────────────────────┐
                   │  Bytecode    │   │     JIT Compiler       │ (e.g., TurboFan)
                   │  Execution   │   │  (Optimizing Compiler) │
                   └──────────────┘   └───────────┬────────────┘
                                                  │
                                                  ▼
                                      ┌────────────────────────┐
                                      │ Highly Optimized       │
                                      │ Machine Code           │
                                      └────────────────────────┘
```

### Step-by-Step Breakdown

- **1. Parsing & Lexical Analysis:** The engine's parser reads the source code, breaks it down into individual tokens (keywords, operators, identifiers), and builds an **Abstract Syntax Tree (AST)**—a hierarchical tree representing the syntactic structure of your program.
    
- **2. Bytecode Generation (Interpreter):** The interpreter (such as _Ignition_ in V8) takes the AST and translates it into unoptimized **bytecode** so the program can start running almost instantly without waiting for full compilation.
    
- **3. Profiling & Execution:** As the bytecode executes, a background profiler continuously monitors the running code for "hot spots"—functions or loops that run repeatedly.
    
- **4. JIT Compilation (Optimizing Compiler):** When a section of code is identified as "hot," the engine passes it to the JIT compiler (such as _TurboFan_ in V8). The JIT compiler transforms that bytecode into **highly optimized machine code** tailored directly to the CPU architecture.
    
- **5. De-optimization (Fallback):** Because JavaScript is dynamically typed, if the compiler makes an assumption (e.g., assuming a function always receives numbers) and your code suddenly passes a string instead, the engine will de-optimize the machine code and fall back to bytecode execution.
    

### Summary

| **Classification**                     | **Meaning for JavaScript**                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------ |
| **Not Purely Interpreted**             | It does not slowly read and execute raw source text line by line.              |
| **Not Ahead-of-Time (AOT) Compiled**   | You don't produce a binary file (like in C++ or Rust) before running it.       |
| **JIT Compiled (Runtime Compilation)** | Code is compiled and optimized dynamically on-the-fly right inside the engine. |


JavaScript doesn't force you into one style of programming:

- **Imperative / Procedural:** Step-by-step instructions.
    
- **Object-Oriented (OOP):** Based on prototypes and classes to bundle data and behavior.
    
- **Functional (FP):** First-class functions, allowing you to pass functions as arguments, return them from other functions, and assign them to variables.
    

### Single-Threaded & Non-Blocking (Event-Driven)

JavaScript has a **single call stack**, meaning it can only execute one chunk of code at a time. However, it handles heavy tasks (like network requests or timers) asynchronously via the **Event Loop**, so the user interface never freezes while waiting for data.

# Variables

In JavaScript, **variables** are containers used to store data values.

There are three main keywords used to declare variables: **`const`**, **`let`**, and **`var`**.

### The Three Variable Keywords

| **Keyword** | **Scope**         | **Can Be Reassigned?** | **Can Be Re-declared?** | **Best Practice**                                       |
| ----------- | ----------------- | ---------------------- | ----------------------- | ------------------------------------------------------- |
| **`const`** | Block-scoped `{}` | ❌ No                   | ❌ No                    | **Default choice** for values that shouldn't change.    |
| **`let`**   | Block-scoped `{}` | Yes                    | ❌ No                    | Use when the value **needs to change**.                 |
| **`var`**   | Function-scoped   | Yes                    | Yes                     | **Avoid** (legacy syntax with tricky scoping/hoisting). |

```
// 1. const: Cannot be reassigned
const birthYear = 2000;
// birthYear = 2001; //  TypeError: Assignment to constant variable.

// 2. let: Can be updated
let score = 10; [cite: 19]
score = 15; //  Valid

// 3. Block Scope Example
if (true) {
  let blockVariable = "inside";
  const alsoBlock = "inside too";
}
// console.log(blockVariable); //  ReferenceError (not accessible outside the block)
```

Now, lets move on to the next part i.e [[Data Types]]

- [[Operators in JS]]
- [[String Methods]]
- [[Arrays]]
- [[Loops]]
- [[Objects]]
- [[todo]]
- [[Guessing Game]]
- [[Functions]]
- [[Hoisting]]
- [[Objects n Functions 2]]
- [[Array Methods]]
- [[DOM]]
- [[DOM events]]
- [[JS Call Stack, Promises]]
- [[Async Functions, Apis]]