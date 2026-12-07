The **Document Object Model (DOM)** is a programming interface for web documents. It represents the entire HTML page as a tree structure of JavaScript objects, allowing you to dynamically inspect, modify, add, or delete HTML elements, attributes, and styles.

### 1. The DOM Tree Structure

When a browser loads an HTML document, it parses the HTML and generates a tree-like hierarchy of objects:

```
                  ┌──────────────┐
                  │    window    │
                  └──────┬───────┘
                         │
                  ┌──────▼───────┐
                  │   document   │ (Root of DOM)
                  └──────┬───────┘
                         │
                  ┌──────▼───────┐
                  │   <html>     │
                  └──────┬───────┘
            ┌────────────┴────────────┐
            │                         │
     ┌──────▼───────┐          ┌──────▼───────┐
     │    <head>    │          │    <body>    │
     └──────┬───────┘          └──────┬───────┘
            │                  ┌──────┴──────┐
     ┌──────▼───────┐   ┌──────▼───────┐ ┌───▼──────┐
     │   <title>    │   │     <h1>     │ │   <p>    │
     └──────────────┘   └──────────────┘ └──────────┘
```

The top-level access point to the DOM in client-side JavaScript is the `document` object (which lives inside the global `window` object).

### 2. Selecting Elements from the DOM

To manipulate an HTML element, you first need to locate and select it.

#### Modern Selectors (Recommended)

- **`document.querySelector(cssSelector)`:** Returns the **first** element that matches the CSS selector.
    
- **`document.querySelectorAll(cssSelector)`:** Returns a **NodeList** (array-like collection) of **all** matching elements.
    

JavaScript

```
// Selecting by tag name
const mainHeading = document.querySelector("h1");

// Selecting by ID (#)
const submitButton = document.querySelector("#submit-btn");

// Selecting by class (.)
const firstCard = document.querySelector(".card");

// Selecting all elements with a class
const allCards = document.querySelectorAll(".card");
allCards.forEach(card => console.log(card));
```

#### Traditional Selectors

- **`document.getElementById("id")`:** Selects a single element by its unique ID string.
    
- **`document.getElementsByClassName("className")`:** Returns a live `HTMLCollection` of elements matching the class.
    
- **`document.getElementsByTagName("tagName")`:** Returns a live `HTMLCollection` of elements matching the tag.
    

### 3. Reading and Modifying Element Content

Once an element is selected, you can inspect or alter the text and HTML inside it:

- **`innerText`:** Returns/sets the visible rendered text content (respects CSS styling like `display: none`).
    
- **`textContent`:** Returns/sets the raw text content of all nodes (including hidden text and spacing).
    
- **`innerHTML`:** Gets or replaces the entire HTML markup inside the element.
    

JavaScript

```
const paragraph = document.querySelector("#intro");

console.log(paragraph.innerText);   // "Welcome to the site"
paragraph.innerText = "Updated Welcome Text";

// Inserting HTML tags dynamically:
paragraph.innerHTML = "Welcome to <strong>JavaScript</strong>!";
```

### 4. Manipulating Attributes

HTML elements have attributes like `src`, `href`, `id`, `class`, and `disabled`.

- **`getAttribute(name)`:** Reads the value of an attribute.
    
- **`setAttribute(name, value)`:** Sets or changes the attribute's value.
    
- **`hasAttribute(name)`:** Returns `true` or `false`.
    
- **`removeAttribute(name)`:** Removes an attribute entirely.
    

JavaScript

```
const userImage = document.querySelector("img");

// Get and change the source attribute
console.log(userImage.getAttribute("src")); // "old-avatar.png"
userImage.setAttribute("src", "new-avatar.png");
userImage.setAttribute("alt", "User Profile Avatar");
```

### 5. Manipulating Styles and Classes

#### A. Inline Styles (`element.style`)

Modifies styles directly via the HTML `style` attribute (uses camelCase for CSS property names):

JavaScript

```
const heading = document.querySelector("h1");

heading.style.color = "royalblue";
heading.style.backgroundColor = "#f0f0f0"; // 'background-color' becomes 'backgroundColor'
heading.style.fontSize = "2rem";
```

#### B. The `classList` API (Best Practice)

Instead of hardcoding inline styles, toggle CSS classes defined in your stylesheet:

JavaScript

```
const card = document.querySelector(".card");

card.classList.add("highlight");     // Adds a class
card.classList.remove("dimmed");      // Removes a class
card.classList.toggle("active");      // Toggles class on/off
console.log(card.classList.contains("active")); // true or false
```

### 6. Creating and Appending New Elements

You can create new HTML elements on the fly and insert them into the document tree:

- **`document.createElement(tagName)`:** Generates a new node in memory.
    
- **`parentElement.appendChild(childNode)`:** Adds a node to the end of the parent.
    
- **`parentElement.append(...nodesOrText)`:** Appends multiple nodes or plain text.
    
- **`parentElement.prepend(...nodesOrText)`:** Inserts at the very beginning of the parent.
    
- **`element.remove()`:** Removes the element from the DOM.
    

JavaScript

```
// 1. Create a new element
const newListItem = document.createElement("li");

// 2. Set content and classes
newListItem.innerText = "Learn DOM Manipulation";
newListItem.classList.add("list-item");

// 3. Attach it to an existing parent in the DOM
const list = document.querySelector("#todo-list");
list.appendChild(newListItem);

// 4. Remove an element
// newListItem.remove();
```

### 7. Navigating the DOM (Traversing)

You can move through the DOM tree relative to an already selected element:

- **`element.parentElement`:** The direct parent node.
    
- **`element.children`:** An `HTMLCollection` of direct children.
    
- **`element.previousElementSibling`:** The sibling element immediately preceding it.
    
- **`element.nextElementSibling`:** The sibling element immediately following it.
    

JavaScript

```
const item = document.querySelector("li.active");

console.log(item.parentElement);           // The <ul> parent
console.log(item.nextElementSibling);      // The next <li> sibling
```

### Core DOM Methods & Properties Summary

| **Action**                   | **Common Method / Property**    | **Example**                                 |
| ---------------------------- | ------------------------------- | ------------------------------------------- |
| **Select single element**    | `querySelector()`               | `document.querySelector(".btn")`            |
| **Select multiple elements** | `querySelectorAll()`            | `document.querySelectorAll("p")`            |
| **Modify plain text**        | `innerText` / `textContent`     | `el.innerText = "New text"`                 |
| **Modify HTML markup**       | `innerHTML`                     | `el.innerHTML = "<span>Hi</span>"`          |
| **Manage classes**           | `classList.add()` / `.toggle()` | `el.classList.toggle("dark-mode")`          |
| **Create new node**          | `createElement()`               | `const div = document.createElement("div")` |
| **Insert into tree**         | `appendChild()` / `append()`    | `parent.appendChild(div)`                   |
| **Delete node**              | `remove()`                      | `el.remove()`                               |

In JavaScript, "navigation" primarily refers to two distinct areas: **Browser Navigation (BOM / Routing)** and **DOM Tree Navigation (Traversing nodes and elements)**.

### 1. Browser Navigation (Browser Object Model - BOM)

Browser navigation allows JavaScript to inspect the current URL, redirect the user, reload pages, or move through the user's browsing history.

#### A. The `window.location` Object

The `location` object provides access to the current page's URL and methods to navigate to new URLs.

- **Properties for Reading the URL:**
    
    - `location.href`: The complete URL string.
        
    - `location.hostname`: Domain name (e.g., `[www.example.com](https://www.example.com)`).
        
    - `location.pathname`: Path after the domain (e.g., `/products/item1`).
        
    - `location.search`: Query parameter string (e.g., `?id=123&category=books`).
        
    - `location.hash`: Anchor/fragment identifier (e.g., `#reviews`).
        
- **Navigation Methods:**
    
    - `location.href = "[https://example.com](https://example.com)"`: Navigates to a new page (records in history).
        
    - `location.assign("[https://example.com](https://example.com)")`: Loads a new document (same behavior as changing `href`).
        
    - `location.replace("[https://example.com](https://example.com)")`: Navigates to a new page **without** saving the current page in the browser history (the "Back" button skips it).
        
    - `location.reload()`: Reloads the current page.
        

JavaScript

```
// Example: Redirecting on condition
function redirectToLogin() {
  window.location.href = "/login.html";
}

// Example: Force a page refresh
function refreshPage() {
  window.location.reload();
}
```

#### B. The `window.history` Object

The `history` object interacts with the browser's session history (pages visited within the current tab).

- **`history.back()`**: Navigates back one page in history (equivalent to clicking the browser's Back button).
    
- **`history.forward()`**: Navigates forward one page in history.
    
- **`history.go(n)`**: Moves $n$ steps in history.
    
    - `history.go(-1)` $\rightarrow$ Go back 1 page.
        
    - `history.go(2)` $\rightarrow$ Go forward 2 pages.
        
    - `history.go(0)` $\rightarrow$ Reload current page.
        

#### C. Single-Page Application (SPA) Navigation (`History API`)

Modern web applications change the URL without triggering a full page refresh using the History API:

- **`history.pushState(stateObject, unusedTitle, newURL)`**: Adds a new entry to the browser history and updates the URL bar without reloading.
    
- **`history.replaceState(stateObject, unusedTitle, newURL)`**: Modifies the current history entry without reloading.
    
- **`window.onpopstate`**: An event triggered whenever the user clicks the browser Back/Forward buttons.
    

JavaScript

```
// Update URL to /dashboard without refreshing the page
history.pushState({ page: "dashboard" }, "", "/dashboard");

// Listen to back/forward button presses
window.addEventListener("popstate", (event) => {
  console.log("Navigated to state:", event.state);
});
```

### 2. DOM Tree Navigation (DOM Traversing)

DOM navigation refers to traversing upwards, downwards, or sideways between nodes and elements in the HTML tree relative to an existing element.

```
                  ┌──────────────────┐
                  │  parentElement   │  ▲ (Upward)
                  └────────┬─────────┘  │
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
┌──────▼──────────────┐ ┌──▼───────────┐ ┌─────▼──────────────┐
│previousElementSibling│ │CURRENT NODE │ │ nextElementSibling  │ ◄► (Sideways)
└─────────────────────┘ └──────┬───────┘ └────────────────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
         ┌──────▼──────┐               ┌──────▼──────┐
         │ firstChild  │               │  lastChild  │  ▼ (Downward)
         └─────────────┘               └─────────────┘
```

#### A. Upward Navigation (Parents & Ancestors)

- **`element.parentElement`**: Returns the immediate parent **element**.
    
- **`element.parentNode`**: Returns the parent node (can be a document node or text node).
    
- **`element.closest(cssSelector)`**: Traverses up the DOM tree and returns the closest ancestor matching the selector (including the element itself).
    

JavaScript

```
const deleteBtn = document.querySelector(".btn-delete");

// Find the closest parent card container
const card = deleteBtn.closest(".card");
```

#### B. Downward Navigation (Children)

- **`element.children`**: Returns an `HTMLCollection` of all direct child **elements** (ignoring whitespace/text nodes).
    
- **`element.firstElementChild`**: The first child **element**.
    
- **`element.lastElementChild`**: The last child **element**.
    
- **`element.childNodes`**: Returns a `NodeList` of all child nodes (including comments and empty text whitespace).
    

JavaScript

```
const list = document.querySelector("#todo-list");

console.log(list.children.length);       // Number of child <li> items
console.log(list.firstElementChild.innerText); // Text of the first item
```

#### C. Sideways Navigation (Siblings)

- **`element.nextElementSibling`**: The next sibling **element** on the same level.
    
- **`element.previousElementSibling`**: The preceding sibling **element** on the same level.
    
- **`element.nextSibling` / `element.previousSibling`**: Returns the raw next/previous node (often text/whitespace).
    

JavaScript

```
const activeTab = document.querySelector(".tab.active");

// Move highlight to next sibling tab
if (activeTab.nextElementSibling) {
  activeTab.classList.remove("active");
  activeTab.nextElementSibling.classList.add("active");
}
```

### Node Properties vs. Element Properties

When navigating the DOM, prefer **Element** properties to avoid accidentally selecting invisible whitespace text nodes:

| **Goal**             | **Element-only (Recommended)** | **Any Node (Includes Whitespace/Comments)** |
| -------------------- | ------------------------------ | ------------------------------------------- |
| **Parent**           | `parentElement`                | `parentNode`                                |
| **Children List**    | `children`                     | `childNodes`                                |
| **First Child**      | `firstElementChild`            | `firstChild`                                |
| **Last Child**       | `lastElementChild`             | `lastChild`                                 |
| **Next Sibling**     | `nextElementSibling`           | `nextSibling`                               |
| **Previous Sibling** | `previousElementSibling`       | `previousSibling`                           |



Here is a detailed breakdown of the five core DOM methods used to create and insert elements into a webpage:

### 1. `document.createElement(tagName)`

Creates a new HTML element node in memory specified by its tag name (e.g., `'p'`, `'div'`, `'button'`, `'li'`).

- **Note:** It only exists in JavaScript memory until you explicitly attach it to the DOM using one of the insertion methods below.
    

JavaScript

```
// Step 1: Create the element
const newBtn = document.createElement("button");

// Step 2: Configure text, attributes, or classes
newBtn.innerText = "Click Me";
newBtn.classList.add("btn", "btn-primary");
newBtn.setAttribute("id", "main-btn");
```

### 2. `parentElement.appendChild(childNode)`

Inserts a node as the **last child** of the parent element.

- Only accepts a single **DOM node** (passing a plain string will throw an error).
    
- Returns the appended node.
    

JavaScript

```
const container = document.querySelector("#container");
const newHeading = document.createElement("h2");
newHeading.innerText = "Section Title";

// Adds newHeading as the last element inside #container
container.appendChild(newHeading);
```

### 3. `parentElement.append(...nodesOrText)`

A modern, more flexible method that inserts nodes or plain text strings at the **end** of the parent element.

- Can append **multiple elements** and **plain text strings** simultaneously in a single call.
    
- Does not have a return value (`undefined`).
    

JavaScript

```
const box = document.querySelector(".box");

const title = document.createElement("h3");
title.innerText = "Card Header";

const desc = document.createElement("p");
desc.innerText = "Card description text.";

// Appends elements and plain text all together at the end
box.append(title, desc, "Extra plain text at the bottom");
```

### 4. `parentElement.prepend(...nodesOrText)`

Inserts nodes or text strings at the very **beginning** of the parent element (before its first existing child).

- Works just like `.append()`, but places items at the start instead of the end.
    
- Accepts multiple elements and raw text strings.
    

JavaScript

```
const list = document.querySelector("#todo-list");

const firstItem = document.createElement("li");
firstItem.innerText = "Urgent: Complete this first!";

// Places firstItem as the very first child of #todo-list
list.prepend(firstItem);
```

### 5. `element.insertAdjacentElement(position, element)` & `insertAdjacentHTML()`

Inserts a given element node or raw HTML string at a **precise relative position** to the target element.

#### The 4 Position Values:

```
<!-- 'beforebegin' -->
<div id="targetElement">
  <!-- 'afterbegin' -->
  
  <p>Existing Child Content</p>
  
  <!-- 'beforeend' -->
</div>
<!-- 'afterend' -->
```

- `'beforebegin'`: Directly **before** the target element itself (as an older sibling).
    
- `'afterbegin'`: Inside the target element, **before its first child** (identical to `.prepend()`).
    
- `'beforeend'`: Inside the target element, **after its last child** (identical to `.appendChild()`).
    
- `'afterend'`: Directly **after** the target element itself (as a younger sibling).
    

#### Example with `insertAdjacentElement`:

JavaScript

```
const targetParagraph = document.querySelector("#intro-p");

const newBadge = document.createElement("span");
newBadge.innerText = " [NEW] ";
newBadge.style.color = "red";

// Places the badge right before the paragraph begins
targetParagraph.insertAdjacentElement("beforebegin", newBadge);
```

#### Example with `insertAdjacentHTML`:

Allows you to insert raw HTML strings without creating elements via `createElement`:

JavaScript

```
const heading = document.querySelector("h1");

// Inserts an italic subtitle directly after the <h1> tag
heading.insertAdjacentHTML("afterend", "<em>Published on Oct 24</em>");
```

### Quick Comparison Matrix

| **Method**                            | **Target Placement**                    | **Accepts Strings/Text?** | **Multiple Inputs?** |
| ------------------------------------- | --------------------------------------- | ------------------------- | -------------------- |
| **`document.createElement`**          | In-memory only (not attached yet)       | N/A                       | N/A                  |
| **`parentElement.appendChild()`**     | Last child                              | ❌ No (Nodes only)         | ❌ No (1 node)        |
| **`parentElement.append()`**          | Last child                              | Yes                       | Yes                  |
| **`parentElement.prepend()`**         | First child                             | Yes                       | Yes                  |
| **`element.insertAdjacentElement()`** | Relative position (`beforebegin`, etc.) | ❌ No (Element node only)  | ❌ No (1 element)     |


In JavaScript, elements can be deleted from the DOM using two primary methods: **`removeChild()`** and **`remove()`**.

### 1. `parentElement.removeChild(childNode)`

The traditional DOM method used to remove a specific child node from its parent.

- **How it works:** Called directly on the **parent** element, passing the target **child** node as an argument.
    
- **Return Value:** Returns the removed node (which remains in JavaScript memory if saved to a variable).
    
- **Limitation:** If you only have a reference to the element you want to delete, you must traverse to its parent first using `.parentElement`.
    

JavaScript

```
// HTML: <ul id="list"><li id="item1">First</li><li id="item2">Second</li></ul>

const list = document.querySelector("#list");
const itemToRemove = document.querySelector("#item1");

// Remove the child via the parent
const removedItem = list.removeChild(itemToRemove);

// The removed item still exists in JS memory:
console.log(removedItem.innerText); // "First"

// If you only have the child element reference:
const item2 = document.querySelector("#item2");
item2.parentElement.removeChild(item2);
```

### 2. `element.remove()`

The modern (ES6+) method that removes an element directly from the DOM without needing a reference to its parent.

- **How it works:** Called directly on the **element itself** that you want to delete.
    
- **Return Value:** `undefined`.
    
- **Advantage:** Cleaner, more readable syntax.
    

JavaScript

```
// HTML: <div class="card">Card Content</div>

const card = document.querySelector(".card");

// Directly remove the element
card.remove();
```

### Key Differences Comparison

| **Feature**           | **parentElement.removeChild(childNode)**          | **element.remove()**               |
| --------------------- | ------------------------------------------------- | ---------------------------------- |
| **Called On**         | The **parent** container                          | The **element itself**             |
| **Arguments**         | Requires the target child node                    | No arguments                       |
| **Return Value**      | Returns the removed node                          | Returns `undefined`                |
| **Browser Support**   | Legacy & Modern (All browsers)                    | Modern standard                    |
| **Syntax Complexity** | More verbose (`el.parentElement.removeChild(el)`) | Direct and concise (`el.remove()`) |
