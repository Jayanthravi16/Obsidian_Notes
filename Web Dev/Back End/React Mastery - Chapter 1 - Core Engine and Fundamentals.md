---
title: React Mastery - Chapter 1 - Core Engine and Fundamentals
aliases: [React Chapter 1, React Core Engine, Virtual DOM Fiber JSX]
tags: [react, react19, frontend, interview, faang, chapter-1, fiber, virtual-dom, jsx, state, immutability]
series: React Mastery
chapter: 1
status: learning
next: "[[React Mastery - Chapter 2 - Hook Ecosystem Part 1]]"
---

# ⚛️ Chapter 1 - React Core Engine and Fundamentals

> [!abstract] What you will be able to do after this chapter
> - Explain **how React works under the hood**: Virtual DOM, **Reconciliation**, the **Diffing algorithm**, and **Fiber** (render phase vs commit phase, double buffering, lanes).
> - Read any JSX and know **exactly what it compiles to** (`createElement` vs the automatic `jsx` runtime) and what an **element object** looks like.
> - Build components, pass **props**, avoid **prop drilling**, and use **state** correctly (and know *why* a normal variable can't do the job).
> - Predict **when and why components re-render**, and explain **one-way data flow** and **immutability** the way an interviewer wants to hear it.
> - Write a **mini React from scratch** (virtual DOM + diff + `useState`), a classic senior-level interview exercise.

> [!tip] Every example in this chapter was executed
> I ran the code in this chapter against **React 19.2** in a real browser (Chromium) and in Node, and the outputs you'll see labelled *"Verified output"* are real results, not guesses. When something surprises you, run it yourself, since that is how this sticks.

---

## How every topic is structured

Each topic follows the same five-part template, so you can use it as a revision checklist:

| Part | What you get |
|---|---|
| **x.1 Core Theory** | What it is, why it exists, what problem it solves under the hood |
| **x.2 Code Implementation** | Clean, modern (React 19) code you can run |
| **x.3 Detailed Walkthrough** | Line-by-line explanation of the code and functions |
| **x.4 Performance and Optimizations** | Edge cases, memory leaks, how to optimize |
| **x.5 FAANG Interview POV** | Common questions (theory and coding) with ideal answers. Answers are in **foldable callouts**: try to answer out loud *before* unfolding |

**Extras I added beyond your syllabus** (because interviewers love them): *Rendering - when and why components re-render* (Topic 8), *Events, conditional rendering and lists* (Topic 11), a **capstone project**, a **common mistakes table**, **rapid-fire questions**, and **practice tasks**.

---

## 📑 Table of Contents
- [[#0. Setup and the Mental Model]]
- [[#1. The Virtual DOM]]
- [[#2. Reconciliation and the Diffing Algorithm]]
- [[#3. Fiber Architecture]]
- [[#4. JSX Behind the Scenes]]
- [[#5. Components]]
- [[#6. Props and Prop Drilling]]
- [[#7. State - useState vs Regular Variables]]
- [[#8. Rendering - When and Why Components Re-render]]
- [[#9. One-Way Data Flow and Controlled Components]]
- [[#10. Immutability]]
- [[#11. Events, Conditional Rendering and Lists]]
- [[#12. Capstone Project - Shopping Cart]]
- [[#13. Common Mistakes Table]]
- [[#14. Rapid-Fire Interview Round]]
- [[#15. Practice Tasks]]
- [[#16. Chapter 1 Cheat Sheet]]

---

## 0. Setup and the Mental Model

### 0.1 Running React locally (Vite)

```bash
npm create vite@latest react-mastery -- --template react
cd react-mastery
npm install
npm run dev          # http://localhost:5173
```

The entry file Vite generates (`src/main.jsx`) is where React meets the browser:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

**Walkthrough**
- `document.getElementById('root')` is a real DOM node (`<div id="root"></div>` in `index.html`). React will own everything inside it.
- `createRoot(container)` creates a **React root** (React 18+; it enables concurrent rendering). In **React 19** the old `ReactDOM.render` and `ReactDOM.hydrate` APIs are **removed**, so `createRoot` is the only way.
- `.render(<App />)` tells React: "the UI for this root is described by `<App />`".
- `<StrictMode>` is a **development-only** helper. It intentionally **renders components twice** and re-runs effects to expose impure code (we verify this in Topic 8). It has **no effect in production builds**.

> [!note] Vite vs frameworks
> For learning, SPAs and machine-coding rounds, Vite is perfect. For production apps with routing, data fetching and SSR, the React team recommends a framework (for example Next.js or React Router's framework mode). We reach Server Components in Chapter 7.

### 0.2 Imperative vs declarative, the problem React solves

**Imperative (vanilla JS):** you describe *how* to change the screen, step by step.

```js
// A "like" counter in vanilla JavaScript
let likes = 0;
const button = document.querySelector('#like');
const label = document.querySelector('#label');

button.addEventListener('click', () => {
  likes += 1;
  label.textContent = `${likes} likes`;            // you must remember to update EVERY place
  button.classList.toggle('liked', likes > 0);     // ...and keep them consistent by hand
  if (likes >= 10) document.querySelector('#badge').hidden = false;
});
```

As an app grows, the number of "which DOM nodes must change when X happens" combinations explodes. Forget one update and the UI **lies** about the data.

**Declarative (React):** you describe *what the UI should look like* for the current data. React figures out how to get there.

```jsx
import { useState } from 'react';

export default function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <>
      <button className={likes > 0 ? 'liked' : ''} onClick={() => setLikes(likes + 1)}>
        {likes} likes
      </button>
      {likes >= 10 && <span id="badge">🔥 Popular</span>}
    </>
  );
}
```

> [!important] The single most important formula in React
> **UI = f(state)**
> Your component is a *function*; given the same state and props it returns the same description of the UI. When state changes, React calls the function again and updates only what differs.

### 0.3 The pipeline in one picture

```mermaid
flowchart LR
    E["Event or data change<br/>click, fetch result, timer"] --> S["setState is called"]
    S --> R["Render phase<br/>call components and build a new element tree"]
    R --> D["Reconciliation<br/>diff the new tree against the previous one"]
    D --> C["Commit phase<br/>apply the minimal real DOM changes"]
    C --> P["Browser paints pixels"]
```

Reconciliation happens *inside* the render phase. The rest of this chapter zooms into each box.

### 0.4 React is split into packages (why this matters)

```mermaid
flowchart TD
    A["Your components and JSX"] --> B["react package<br/>elements, hooks, context"]
    B --> C["Reconciler<br/>Fiber, diffing, scheduling"]
    C --> D["react-dom<br/>renders to the browser DOM"]
    C --> E["react-native<br/>renders to native views"]
    C --> F["other renderers<br/>canvas, 3D, terminal, PDF"]
```

The **reconciler** knows nothing about the DOM. A **renderer** (`react-dom`, `react-native`...) tells it how to create and update real "host" nodes. That separation is why one mental model works on web **and** mobile, and why "Virtual DOM" is really a misnomer (it is a virtual *UI tree*).

### 0.5 JavaScript you must be fluent in first

| Concept | Why React needs it |
|---|---|
| **Closures** | Every render captures its own props and state (the "snapshot" rule, Topic 7) |
| **Destructuring, default params, rest/spread** | Props, state updates, immutable copies |
| **`map`, `filter`, `reduce`, `find`, `some`** | Rendering lists, derived data, immutable updates |
| **ES modules** (`import`/`export`) | Every file is a module |
| **Reference vs value, `===` and `Object.is`** | React's change detection is *reference* based (Topic 10) |
| **`async`/`await`, Promises, event loop** | Effects, data fetching (Chapter 2) |
| **Optional chaining `?.`, nullish `??`, `&&`** | Conditional rendering |

---

## 1. The Virtual DOM

### 1.1 Core Theory

**The real DOM** is the browser's in-memory tree of objects that represents the page. Scripts change the screen by calling DOM APIs (`createElement`, `appendChild`, `textContent = ...`). Each change may force the browser to recompute **style, layout (reflow) and paint**.

**The problem.** Two problems actually:
1. **Correctness (the bigger one).** With imperative code you must hand-write the exact DOM operations for *every* state transition. That's error-prone and doesn't scale.
2. **Efficiency.** Naively rewriting large parts of the DOM, or interleaving reads and writes (layout thrashing), is slow.

**React's solution: the Virtual DOM (VDOM).** Instead of touching the DOM directly, you return a **description of the UI** as plain JavaScript objects (called **React elements**). On each update React:
1. Calls your components to get a **new** tree of elements.
2. **Diffs** it against the **previous** tree.
3. Applies only the **necessary** changes to the real DOM (in one batch).

> [!warning] The classic myth (interviewers test this!)
> **"The Virtual DOM is faster than the real DOM" is misleading.** Building element objects and diffing them is *extra* work on top of the DOM updates. A hand-tuned vanilla update of one text node is faster than anything React does.
> **The honest claim:** the VDOM gives you a **declarative programming model with good-enough performance by default**: you write simple "UI = f(state)" code, and React avoids most unnecessary DOM work for you. Frameworks like **Svelte** (compile-time updates) and **Solid** (fine-grained reactivity) skip the VDOM entirely and can be faster, trading a different set of constraints.

**Vocabulary you must keep straight** (a very common interview trap):

| Term | What it is | Lifetime |
|---|---|---|
| **Component** | A function (or class) that returns UI: `function Button(props) {...}` | Your source code |
| **React element** | A plain **immutable object** describing what to render: `{ type: 'button', props: {...} }` | Created on **every render**, cheap, thrown away |
| **Component instance** | The "live" mounted component with its own state, tracked by React (a **fiber**) | From mount to unmount |
| **DOM node** | The real browser object (`HTMLButtonElement`) | While mounted |
| **Fiber** | React's internal work-unit object for an instance/element (Topic 3) | Reused across renders |

### 1.2 Code Implementation - a Virtual DOM from scratch

The best way to understand the VDOM is to build one. This is a real, tested mini implementation (~60 lines). It has four jobs: **describe** a UI (`h`), **create** real DOM from a description (`createEl`), **diff** two descriptions, and **patch** the real DOM (`patch`).

```js
/* ---------- 1. Virtual node factory ---------- */
function h(type, props, ...children) {
  return {
    type,
    props: props || {},
    children: children
      .flat(Infinity)
      .filter((c) => c !== null && c !== undefined && c !== false && c !== true)
      .map((c) => (typeof c === 'object' ? c : String(c))),
  };
}

/* ---------- 2. Props <-> real DOM ---------- */
function setProp(el, name, value) {
  if (name.startsWith('on') && typeof value === 'function') el.addEventListener(name.slice(2).toLowerCase(), value);
  else if (name === 'className') el.setAttribute('class', value);
  else if (value === true) el.setAttribute(name, '');
  else if (value !== false && value != null) el.setAttribute(name, value);
}
function removeProp(el, name, value) {
  if (name.startsWith('on') && typeof value === 'function') el.removeEventListener(name.slice(2).toLowerCase(), value);
  else if (name === 'className') el.removeAttribute('class');
  else el.removeAttribute(name);
}
function updateProps(el, oldProps, newProps) {
  for (const name of new Set([...Object.keys(oldProps), ...Object.keys(newProps)])) {
    const oldV = oldProps[name];
    const newV = newProps[name];
    if (oldV === newV) continue;
    if (oldV !== undefined) removeProp(el, name, oldV);
    if (newV !== undefined) setProp(el, name, newV);
  }
}

/* ---------- 3. Create real DOM from a virtual node ---------- */
function createEl(v) {
  if (typeof v === 'string') return document.createTextNode(v);
  const el = document.createElement(v.type);
  updateProps(el, {}, v.props);
  v.children.forEach((c) => el.appendChild(createEl(c)));
  return el;
}

/* ---------- 4. Diff + patch (index based) ---------- */
const changed = (a, b) => typeof a !== typeof b || (typeof a === 'object' && a.type !== b.type);

function patch(parent, oldV, newV, index = 0) {
  const el = parent.childNodes[index];
  if (oldV === undefined) { parent.appendChild(createEl(newV)); return; }          // new node
  if (newV === undefined) { parent.removeChild(el); return; }                       // removed node
  if (changed(oldV, newV)) { parent.replaceChild(createEl(newV), el); return; }     // different type
  if (typeof newV === 'string') { if (oldV !== newV) el.nodeValue = newV; return; } // same text node

  updateProps(el, oldV.props, newV.props);                                          // same element type
  const o = oldV.children;
  const n = newV.children;
  for (let i = 0; i < n.length; i++) patch(el, o[i], n[i], i);
  for (let i = o.length - 1; i >= n.length; i--) el.removeChild(el.childNodes[i]);  // remove extras from the END
}
```

**Using it**

```js
const list = (names) => h('ul', null, ...names.map((n) => h('li', null, n)));

const tree1 = list(['A', 'B', 'C']);
document.body.appendChild(createEl(tree1));          // first render: build everything

const tree2 = list(['B', 'C']);                      // user deleted "A"
patch(document.body, tree1, tree2, document.body.childNodes.length - 1);   // second render: diff and patch
```

> [!success] Verified output (real browser)
> - After a counter re-render the **same `<button>` and `<p>` DOM nodes were preserved**; only the text changed, which is exactly what "patching" means.
> - Diffing `A, B, C` → `B, C` produced `<ul><li>B</li><li>C</li></ul>` by **reusing li #0 and li #1** (changing text `A`→`B`, `B`→`C`) and **removing the last li**. The algorithm matched by **position**, not by identity. Hold that thought: it is the entire reason the `key` prop exists (Topic 2).

### 1.3 Detailed Walkthrough

**`h(type, props, ...children)`** (the "virtual node factory", same idea as `React.createElement`)
- Rest parameter `...children` collects every argument after `props` into an array.
- `.flat(Infinity)` flattens nested arrays (so `items.map(...)` can be passed as a child).
- `.filter(...)` drops `null`, `undefined`, `true`, `false` because **React renders nothing for them** (this is why `{cond && <X/>}` works).
- `.map(...)` turns numbers/strings into strings (text nodes); objects (virtual nodes) pass through.

**`setProp` / `removeProp` / `updateProps`**
- Props starting with `on` (`onClick`) become real **event listeners** (`'click'`). React itself uses *event delegation* instead (Topic 11), but direct listeners keep our version small.
- `className` maps to the `class` attribute; `true` becomes an empty attribute (`disabled=""`); `false`/`null` mean "no attribute".
- `updateProps` takes the **union** of old and new prop names. If a value changed, it removes the old one (important for event listeners: otherwise old handlers leak) and sets the new one. Unchanged props are skipped (`oldV === newV`), the micro-version of "minimal updates".

**`createEl(v)`** builds real DOM recursively: strings become **text nodes**, objects become elements with props applied and children appended.

**`changed(a, b)`** decides whether two nodes are fundamentally different: different kinds (string vs object) or different element types (`div` vs `span`). If so, we **replace** the whole subtree instead of trying to morph it, the same first heuristic real React uses.

**`patch(parent, oldV, newV, index)`** is the diff and patch step in one recursive function:
1. `oldV === undefined` → the node is **new** → append.
2. `newV === undefined` → the node is **gone** → remove.
3. `changed(...)` → **replace** the subtree.
4. Both text → update `nodeValue` only if the text differs.
5. Same element type → **keep the DOM node**, update props, then recurse into children **by index**.
6. Extra old children are removed **from the end backward**, because removing from the front would shift the indexes of the nodes we haven't visited yet (a classic bug).

> [!note] What this mini-VDOM is missing (real React has all of it)
> Keys (identity-based list diffing), component functions and state, batching, scheduling, and cleanup of unmounted components. Topics 2, 3 and 7 add these conceptually.

### 1.4 Performance and Optimizations

- **The VDOM isn't free.** Every render allocates element objects and walks the tree. Cost grows with *tree size*. If a component re-renders 1,000 children on every keystroke, that's 1,000 function calls + diffs. Reduce the **amount of tree** that renders (state colocation, memoization: Topics 8 and Chapter 4), or reduce the **amount rendered at all** (virtualization for long lists: Chapter 4).
- **Diffing is O(n)**, not O(n³) (Topic 2), but only because React makes assumptions (same position and type means same thing; keys). Breaking those assumptions (wrong keys, new component types every render) causes **full subtree remounts**.
- **Real DOM cost** still exists: the commit phase touches the DOM. Avoid layout thrashing in your own code (read layout, then write, not interleaved).
- **Third-party DOM mutation is dangerous.** If a library (or your own `document.querySelector(...).innerHTML = ...`) changes DOM that React owns, React's idea of the DOM and the real DOM diverge → crashes like *"Failed to execute 'removeChild' on 'Node'"*. Use **refs and effects** (Chapter 2) to integrate non-React widgets, and give them a dedicated container element that React renders but doesn't manage the inside of.
- **Memory:** element trees from old renders are garbage-collected automatically; the long-lived objects are **fibers** (Topic 3). Leaks come from *your* code: uncleaned timers, listeners and subscriptions (Chapter 2).

### 1.5 FAANG Interview POV

> [!question]- Q1 (Theory). What is the Virtual DOM? Is it faster than manipulating the real DOM?
> **Ideal answer:**
> - The VDOM is a lightweight JavaScript representation of the UI (a tree of React **elements**). On each update React builds a new tree, **diffs** it with the previous one, and applies only the differences to the real DOM in a batch.
> - It is **not inherently faster** than hand-optimized DOM code, because it adds the cost of creating and diffing objects. Its value is **developer productivity and correctness**: declarative UI (`UI = f(state)`), automatic minimal updates, batching, and **platform independence** (the same reconciler drives React DOM, React Native, etc.).
> - Alternatives (Svelte, Solid) avoid a VDOM using compile-time or fine-grained reactivity; the VDOM is a design trade-off, not a universal speed win.

> [!question]- Q2 (Theory). Explain the difference between a React element, a component, and a component instance.
> **Ideal answer:** A **component** is a function that returns UI. A **React element** is an **immutable plain object** `{ type, props, key }` that *describes* UI; it is cheap and recreated every render. A **component instance** is the mounted, stateful thing React tracks internally (its **fiber**) that persists across renders until unmount. `<Button />` is an *element*; `Button` is the *component*; the thing holding its `useState` memory is the *instance*.

**Q3 (Coding). Implement a minimal virtual DOM: `h`, `render` (create DOM) and `patch` (update DOM).**
Walk the interviewer through the code in 1.2. **Ideal talking points:**
1. Represent nodes as `{ type, props, children }`, with text as strings.
2. `createEl` recursively builds DOM; attach props (and listeners).
3. `patch(old, new)`: handle **added / removed / replaced (type changed) / text changed / same type → update props and recurse**.
4. **Pitfall 1:** remove extra children from the *end* to keep indexes stable.
5. **Pitfall 2:** remove old event listeners when props change.
6. **Limitation and improvement:** index-based matching causes wrong reuse in reordered lists, so add **keys**: build a map `key → old node` and move nodes instead of rewriting them.

---

## 2. Reconciliation and the Diffing Algorithm

### 2.1 Core Theory

**Reconciliation** is the process React uses to compare the **previous element tree** with the **next** one and decide the **minimum set of changes** to apply. **Diffing** is the comparison step of reconciliation.

**The problem.** The general algorithm for transforming one arbitrary tree into another has complexity **O(n³)**. For 1,000 elements that's on the order of a **billion** comparisons, far too slow for a UI. React gets **O(n)** by making two **heuristic assumptions**:

1. **Elements of different types produce different trees.** If the type at a position changes (`<div>` → `<span>`, or `<Counter>` → `<Profile>`), React doesn't try to morph one into the other: it **destroys** the old subtree (state and DOM) and **builds a new one**.
2. **A `key` prop hints which children are "the same" across renders.** This lets React match list items by **identity**, not by position.

```mermaid
flowchart TD
    A["Compare old element and new element at the same position"] --> B{"Same type?"}
    B -->|"no"| C["Unmount the old subtree<br/>destroy its state and DOM<br/>mount a brand new one"]
    B -->|"yes, host element"| D["Keep the DOM node<br/>update only the changed props<br/>recurse into children"]
    B -->|"yes, component"| E["Keep the instance and its state<br/>call it again with the new props<br/>recurse into its output"]
    D --> F{"Children are a list?"}
    E --> F
    F -->|"yes"| G["Match children by key<br/>fall back to index when no key"]
    F -->|"no"| H["Compare the single child"]
```

**The three outcomes for a given position in the tree:**

| Situation | What React does | State |
|---|---|---|
| **Same type** at the same position | **Update** the existing node/instance with new props | **Preserved** |
| **Different type** at the same position | **Unmount** old subtree, **mount** new | **Destroyed** |
| **Same type but different `key`** | Treated as a different element: unmount and mount | **Destroyed** (this is a *feature*) |

> [!important] Key insight: state lives at a *position in the tree*, not in your JSX
> React identifies a component instance by **(its position in the tree) + (its type) + (its key)**. Two `<Counter />` elements in different branches have independent state; moving JSX around in your source file doesn't matter. What matters is what React sees **at each position of the output tree**.

**How lists are reconciled** (simplified from React's `reconcileChildrenArray`):
1. Walk old and new children **in parallel while keys match**; update in place.
2. When a mismatch appears, put the **remaining old children in a map by key** (or by index if keyless).
3. For each remaining new child, **look it up in the map**: reuse the old fiber (and move its DOM node if needed), or create a new one.
4. Anything left in the map is **deleted**.

Keys therefore turn "A, B, C → B, C" into "**delete A**" instead of "**rewrite A to B, B to C, delete C**".

**Key rules**
- **Unique among siblings** (not globally).
- **Stable**: the same item must get the same key across renders (a database id, not `Math.random()`).
- **Not the array index** if the list can be reordered, filtered, or have items inserted or removed.
- `key` is **not passed as a prop**; it is for React only.

### 2.2 Code Implementation

**(a) Same position + same type = state preserved; different type = state reset**

```jsx
import { useState } from 'react';

function Counter({ label }) {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{label}: {count}</button>;
}

export default function App() {
  const [isFancy, setIsFancy] = useState(false);

  return (
    <div>
      {/* Same position, same type (Counter) -> state is PRESERVED when toggling */}
      {isFancy ? <Counter label="Fancy" /> : <Counter label="Plain" />}

      {/* Different type at the same position (<div> vs <section>) -> state is DESTROYED */}
      {isFancy ? <section><Counter label="B" /></section> : <div><Counter label="B" /></div>}

      <button onClick={() => setIsFancy(!isFancy)}>Toggle</button>
    </div>
  );
}
```
Click the first counter a few times, then **Toggle**: it keeps its count even though the label changed (same type, same position). The second counter **resets to 0** because its parent changed from `div` to `section`.

**(b) Using `key` to deliberately reset state**

```jsx
function ProfileEditor({ userId }) {
  const [draft, setDraft] = useState('');
  return <input value={draft} onChange={(e) => setDraft(e.target.value)} placeholder={`Notes for user ${userId}`} />;
}

export default function Page({ userId }) {
  // When userId changes, the key changes -> React throws away the old ProfileEditor
  // (and its draft state) and mounts a fresh one. No useEffect needed.
  return <ProfileEditor key={userId} userId={userId} />;
}
```

**(c) The index-key bug, and the fix (this is a favorite interview bug)**

```jsx
import { useState } from 'react';

export default function Items() {
  const [items, setItems] = useState([
    { id: 1, name: 'A' }, { id: 2, name: 'B' }, { id: 3, name: 'C' },
  ]);

  return (
    <ul>
      {items.map((item, index) => (
        // ❌ BUG: key={index}  ->  after deleting A, index 0 now means "B"
        // ✅ FIX: key={item.id}
        <li key={index}>
          <span>{item.name}</span>
          <input />                       {/* uncontrolled input: its text lives in the DOM node */}
          <button onClick={() => setItems(items.filter((x) => x.id !== item.id))}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

> [!success] Verified output (real browser, React 19.2)
> I typed `typed-into-A` into the first input, then deleted item **A**:
> - **`key={index}`** → rows became `B : "typed-into-A"`, `C : ""`. The text typed for **A** now appears next to **B**, because React reused DOM node #0 (same key `0`, same type) and only changed the `<span>` text.
> - **`key={item.id}`** → rows became `B : ""`, `C : ""`. Correct: React removed A's DOM node and kept B's.

**(d) Remount traps**

```jsx
// ❌ A new key every render means every item is destroyed and recreated every render
{items.map((item) => <Row key={Math.random()} item={item} />)}

// ❌ Component defined INSIDE another component = a brand-new component type every render
function Parent() {
  const [tick, setTick] = useState(0);
  function Inner() {                         // new function identity on every Parent render
    const [c, setC] = useState(0);
    return <button onClick={() => setC(c + 1)}>{c}</button>;
  }
  return <><button onClick={() => setTick(tick + 1)}>tick {tick}</button><Inner /></>;
}

// ✅ Define components at module level
function Inner() { /* ... */ }
```

> [!success] Verified output
> With `Inner` defined **inside** `Parent`, clicking Inner twice (count = 2) and then re-rendering `Parent` reset Inner to **0**. With `Inner` defined **outside**, it stayed at **2**.

### 2.3 Detailed Walkthrough

- **Example (a)**: `isFancy ? <Counter label="Fancy"/> : <Counter label="Plain"/>`: both branches produce an element of **type `Counter` at the same position**, so React updates the existing instance: it calls `Counter` again with the new `label`, and `useState`'s memory (count) is kept. For the second block, `<section>` ≠ `<div>`: rule 1 → unmount the whole subtree (the `Counter` inside included) and mount a new one, so the count restarts at 0.
- **Example (b)**: a different `key` is a different identity, so React **unmounts** the old `ProfileEditor` and **mounts** a new one with fresh state. This is the idiomatic way to "reset a form when the selected entity changes". Without it, you'd write a `useEffect` that calls `setDraft('')` and briefly render stale state.
- **Example (c)**: with `key={index}`, before deletion the keys are `0,1,2`; after deleting A they are `0,1`. React sees "key 0 is still there, same type `li`", so it **reuses DOM node #0** and just updates its children (`<span>A</span>` → `<span>B</span>`). The `<input>` is *uncontrolled* (its value lives in the DOM node), so the old text stays. With ids as keys, React sees "key 1 is gone" and removes exactly that node.
- **Example (d)**: `Math.random()` makes React see a brand-new key on every render, so it destroys and rebuilds each row (lost state, lost focus, bad performance). A component declared inside another creates a **new function object every render**, which React compares by identity (`type !==`), so rule 1 applies and the subtree remounts each time.

### 2.4 Performance and Optimizations

- **Stable, unique keys** let React **move** DOM nodes rather than rewrite their content, preserving focus, scroll position, CSS transitions and component state.
- **Index keys are acceptable only** for lists that are **static** (never reordered, filtered, prepended or deleted from) *and* whose items have no internal state.
- **Never generate keys during render** (`Math.random()`, `crypto.randomUUID()` inside `map`): generate ids when you *create the data* (in the event handler that adds an item).
- **Reordering cost:** in React's list algorithm, moving an item **from the end to the front** can cause many nodes to be "moved", while moving the first item to the end is cheap. For frequently reordered huge lists, prefer virtualization (Chapter 4) over fighting the algorithm.
- **Use `key` as a reset tool** instead of syncing state with `useEffect`. It's faster (no extra render with stale state) and simpler.
- **Changing the root element type** of a heavy subtree (wrapping/unwrapping in a `div`) remounts everything below. If you toggle a wrapper, keep the element type the same and change only props (for example a `className`).
- **Fragments with keys:** use `<Fragment key={id}>...</Fragment>` (the short `<>` syntax can't take a key) when mapping to multiple sibling elements.

### 2.5 FAANG Interview POV

> [!question]- Q1 (Theory). Explain React's diffing algorithm. Why is it O(n) when general tree diffing is O(n³)?
> **Ideal answer:** General tree edit-distance is O(n³). React relies on two heuristics: **(1)** elements of different **types** yield different trees (so it tears down and rebuilds instead of searching for a mapping), and **(2)** developers provide **keys** to identify stable children across renders. With these, React compares trees **level by level**, only walking each level once. For same-type elements it updates props and recurses; for lists it matches children by key (falling back to index). The cost is O(n) in the number of elements.

> [!question]- Q2 (Theory). Why do we need keys? What goes wrong with `key={index}`?
> **Ideal answer:** Keys give list items a stable **identity** across renders so React can match, reuse and move the right DOM nodes and component instances. With index keys, identity is tied to *position*: when items are inserted, removed, filtered or reordered, indexes shift, so React reuses the wrong instance and **state/DOM leaks between items** (uncontrolled input text, focus, animation, local `useState`) and it does unnecessary updates. Use a stable unique id from the data.

> [!question]- Q3 (Theory). What happens to state when a component's `key` or type changes? How would you intentionally reset a component's state?
> **Ideal answer:** Changing the **type** or the **key** at a position makes React unmount the old instance (state destroyed, effects cleaned up) and mount a new one. To reset state deliberately, pass a **`key`** derived from the thing that should "own" the state (for example `<Form key={userId} />`). It's preferable to a `useEffect` that calls `setState` on prop change.

**Q4 (Coding / debugging). "I delete the first item in my list but the text I typed in its input now shows up under the second item. Why? Fix it."**
**Ideal answer:** Index (or missing) keys: React reuses DOM node #0 for the new first item. Fix: give each item a stable id when it's created and use `key={item.id}`. Show the corrected `map` from 2.2(c). Bonus: mention that *controlled* inputs would hide this bug because their text comes from state keyed by item, but the identity bug (and wasted DOM mutation) still exists.

**Q5 (Coding / debugging). "My child component's state resets whenever the parent re-renders. Why?"**
**Ideal answer:** The component is **defined inside the parent** (or its `key` changes each render, for example `Math.random()`), so React sees a new component type/identity every render and remounts the subtree. Move the definition to module scope (and pass data via props), and use stable keys.

---
## 3. Fiber Architecture

### 3.1 Core Theory

**The problem (before React 16).** React's original reconciler (the **Stack reconciler**) was **recursive and synchronous**: once it started rendering a big tree it could not stop until the whole tree was processed. The browser has roughly **16.7 ms per frame** (at 60 fps) to run JS, handle input and paint. A long render blocks the **main thread**, so typing lags, animations stutter, and clicks feel dead.

**The solution: Fiber (React 16, rewritten reconciler).** Fiber makes rendering work **incremental**: the work is split into small **units of work**, and React can **pause, resume, abort, reuse, and prioritize** it. Two ideas make this possible:

1. **A Fiber is a plain JavaScript object (a data structure) per element/instance.** It is *also* the unit of work. Fibers are linked in a **tree stored as pointers** (`child`, `sibling`, `return`) rather than relying on the JS call stack.
2. **Because the traversal state lives in heap objects, not on the call stack**, React can stop after any fiber, hand control back to the browser, and continue later from the same pointer.

```mermaid
flowchart TD
    root["HostRoot fiber"] -->|"child"| app["App fiber"]
    app -->|"child"| div["div fiber"]
    div -->|"child"| h1["h1 fiber"]
    h1 -.->|"sibling"| p["p fiber"]
    p -->|"child"| span["span fiber"]
    div -.->|"sibling"| footer["footer fiber"]
```

Solid arrows are **`child`** pointers (first child only), dotted arrows are **`sibling`** pointers. Every fiber also has a **`return`** pointer back to its parent (not drawn). Walking the tree is therefore a **loop**: go to `child` if any; otherwise go to `sibling`; otherwise climb `return` and try the parent's sibling.

**What lives on a fiber** (these are the real field names; I inspected a live fiber in React 19.2):

| Field | Meaning |
|---|---|
| `tag` | What kind of fiber: `0` FunctionComponent, `1` ClassComponent, `3` HostRoot, `5` HostComponent (a DOM element like `button`), `6` HostText, `7` Fragment... |
| `type` / `elementType` | The function/class for components, or the string `'div'` for host elements |
| `key` | The key from the element |
| `stateNode` | For host fibers, the **real DOM node**; for class components, the instance |
| `return`, `child`, `sibling`, `index` | Tree pointers |
| `pendingProps` / `memoizedProps` | Props for the work in progress / props used in the last completed render |
| `memoizedState` | **Function components: the head of the linked list of hooks.** (Class components: state object.) |
| `updateQueue` | Pending effects / updates for this fiber |
| `flags` / `subtreeFlags` | "What must happen in commit" (Placement, Update, Deletion, Ref, Passive effect...), and the bubbled-up flags of descendants |
| `lanes` / `childLanes` | **Priority bitmasks**: pending work on this fiber / in its subtree |
| `alternate` | The **other version** of this fiber (double buffering, below) |
| `ref`, `dependencies`, `mode`, `deletions` | Ref, context dependencies, StrictMode/concurrent flags, children to delete |

> [!note] Dev-only extras
> In development builds a fiber also has profiling fields (`actualDuration`...) and debug fields (`_debugOwner`, `_debugStack`...). Don't rely on any of this in code: **fiber internals are private and change between versions**. We peek only to learn.

**Two trees and double buffering.** React keeps **two** fiber trees:
- **`current`**: what is on screen right now.
- **`workInProgress`**: the new tree being built during a render.

Each fiber has an `alternate` pointing to its twin in the other tree. React **recycles** the twin objects instead of allocating new fibers every render. When the render completes and commits, React **flips a single pointer** (`root.current = workInProgress`), an atomic swap, so the user never sees a half-built UI. The old tree becomes the spare for the next render (**double buffering**, like graphics frame buffers).

```mermaid
flowchart LR
    subgraph CUR["current tree - on screen"]
        c1["App"] --> c2["div"] --> c3["h1"]
    end
    subgraph WIP["workInProgress tree - being built"]
        w1["App"] --> w2["div"] --> w3["h1"]
    end
    c1 <-->|"alternate"| w1
    c2 <-->|"alternate"| w2
    c3 <-->|"alternate"| w3
```

**Two phases of every update**

```mermaid
flowchart TD
    T["Trigger<br/>root.render or setState"] --> B
    subgraph RP["Render phase - pure, may pause, restart or be thrown away"]
        B["beginWork on each fiber<br/>walk DOWN, call components, reconcile children"] --> CW["completeWork<br/>walk UP, create DOM nodes in memory, bubble up flags"]
    end
    CW --> M1
    subgraph CP["Commit phase - synchronous, cannot be interrupted"]
        M1["Before mutation<br/>read DOM snapshots"] --> M2["Mutation<br/>insert, update, delete real DOM nodes"]
        M2 --> M3["Layout<br/>run useLayoutEffect, attach refs"]
    end
    M3 --> PA["Browser paints"]
    PA --> PE["Passive effects<br/>useEffect callbacks run"]
```

| | **Render phase** | **Commit phase** |
|---|---|---|
| What happens | Call your components, reconcile, compute what changed | Apply the changes to the DOM, run effects |
| Interruptible? | **Yes** (in concurrent rendering), may restart or be discarded | **No**, runs synchronously to completion |
| Side effects allowed? | ❌ **Never** (must be pure) | ✅ In effects and event handlers |
| Can run multiple times for one update? | ✅ Yes (Strict Mode, interruptions, Suspense retries) | ❌ Once per committed render |

> [!important] This is *why* "render must be pure"
> Because the render phase can be **paused, repeated or thrown away**, any side effect inside it (mutating a global, sending a request, `console.log` that matters) may run zero, one or several times unpredictably. Side effects belong in **event handlers** and **effects** (Chapter 2).

**Priorities (lanes) and the Scheduler.** Not all updates are equal. React tags updates with **lanes** (bitmasks): roughly *Sync* (discrete events such as click and keypress), *InputContinuous* (hover, scroll, drag), *Default* (ordinary updates), *Transition* (`startTransition`, wrapped in "not urgent"), *Retry* (Suspense), *Idle*. Higher-priority work can **interrupt** lower-priority rendering. React's **Scheduler** hands out ~**5 ms time slices** (yielding via a `MessageChannel`) so the browser can paint and handle input between slices. In practice, **time slicing applies to non-urgent work** (transitions, deferred values, Suspense reveals); urgent updates like typing are rendered without yielding so input stays responsive.

**What actually happens when you call `setState`** (conceptual trace)
1. `setCount(...)` creates an **update object** and puts it on the hook's **queue**.
2. React **marks the fiber and all its ancestors** with the update's lane (`lanes` / `childLanes`) and schedules a render for the root.
3. **Render phase** starts at the root. Fibers with no pending work and unchanged props can be **skipped (bailout)** using `childLanes`; the fiber with the update re-renders (calls your function again, `useState` returns the new value from the queue).
4. React reconciles the returned elements into child fibers, marking `flags` (Placement/Update/Deletion).
5. **Commit phase** applies the flagged changes to the DOM, runs layout effects, swaps `root.current`, then schedules passive effects.

**Hooks live on the fiber.** For a function component, `fiber.memoizedState` is the **head of a singly linked list** of hook objects, one per hook call, **in call order**:

```mermaid
flowchart LR
    F["Fiber for Counter<br/>memoizedState"] --> H1["Hook 1<br/>useState count"]
    H1 -->|"next"| H2["Hook 2<br/>useState name"]
    H2 -->|"next"| H3["Hook 3<br/>useEffect"]
    H3 -->|"next"| N["null"]
```

That is the mechanical reason for the **Rules of Hooks**: hooks are matched to their saved data **by call order**, so you can't call them conditionally or in loops (we prove it in Topic 7).

### 3.2 Code Implementation

**(a) Peek at a real fiber (learning only, dev tools console)**

```js
// Paste in the browser console on any React 19 dev page
const button = document.querySelector('button');
const fiberKey = Object.keys(button).find((k) => k.startsWith('__reactFiber$'));
const fiber = button[fiberKey];

console.log(fiber.tag, fiber.type);              // 5 'button'  (HostComponent)
console.log(fiber.stateNode === button);         // true (host fiber -> real DOM node)
console.log(fiber.return.type.name);             // the function component that rendered this button

let hook = fiber.return.memoizedState;           // head of that component's hook list
while (hook) { console.log(hook.memoizedState); hook = hook.next; }   // each hook's current value
```

> [!success] Verified output (inspected live in React 19.2)
> For a `StateCounter` component with one `useState`: the button's fiber had **`tag 5`**; its `return` chain was **`5:button → 0:StateCounter → 3:null (HostRoot)`**; the component fiber's `memoizedState` was a hook object with keys **`memoizedState, baseState, baseQueue, queue, next`** (a chain of length 1); and after clicking, a fiber had a non-null **`alternate`**, which proves the double-buffer twin exists.

**(b) A simulation of Fiber's work loop (runnable in Node)**

This shows the *essence*: traversal with `child → sibling → return` pointers, split into slices that can **yield** to the browser.

```js
const tree = { name: 'App', children: [
  { name: 'div', children: [ { name: 'h1' }, { name: 'p', children: [{ name: 'span' }] } ] },
  { name: 'footer' } ] };

function buildFibers(node, parent = null) {
  const fiber = { name: node.name, return: parent, child: null, sibling: null };
  let prev = null;
  for (const c of node.children || []) {
    const cf = buildFibers(c, fiber);
    if (prev) prev.sibling = cf; else fiber.child = cf;
    prev = cf;
  }
  return fiber;
}

function performUnitOfWork(fiber, log) {
  log.push('begin    ' + fiber.name);             // beginWork: reconcile this fiber's children
  if (fiber.child) return fiber.child;            // 1) go DOWN
  let f = fiber;
  while (f) {
    log.push('complete ' + f.name);               // completeWork: this fiber is done
    if (f.sibling) return f.sibling;              // 2) go SIDEWAYS
    f = f.return;                                 // 3) go UP
  }
  return null;                                    // finished the whole tree
}

let nextUnitOfWork = buildFibers(tree);
const log = [];

function workLoop(unitsBeforeYield) {
  let units = 0;
  while (nextUnitOfWork && units < unitsBeforeYield) {   // "shouldYield()" stand-in
    nextUnitOfWork = performUnitOfWork(nextUnitOfWork, log);
    units++;
  }
  log.push(nextUnitOfWork ? '--- yield to browser (more work left) ---'
                          : '--- render phase finished, ready to commit ---');
  return nextUnitOfWork !== null;
}

while (workLoop(3)) { /* the browser gets a turn here: paint, handle input... */ }
console.log(log.join('\n'));
```

> [!success] Verified output
> ```text
> begin    App
> begin    div
> begin    h1
> complete h1
> --- yield to browser (more work left) ---
> begin    p
> begin    span
> complete span
> complete p
> complete div
> begin    footer
> complete footer
> complete App
> --- render phase finished, ready to commit ---
> ```
> Notice: **parents "begin" before children, and "complete" after them**, and the loop **paused after 3 units and resumed exactly where it left off**. Recursion couldn't do that.

### 3.3 Detailed Walkthrough

**(a) Fiber peek**
- React stores the fiber on the DOM node under a **private, randomized property** that starts with `__reactFiber$`. `Object.keys(...).find(...)` locates it.
- `fiber.tag === 5` means *HostComponent* (a real DOM element). `fiber.stateNode` is the DOM node itself.
- `fiber.return` is the **parent fiber**. For a DOM element rendered by a component, the parent fiber is that **function component's fiber** (`tag 0`), and *its* `memoizedState` is the hook list.
- The loop `hook = hook.next` walks the linked list: one object per hook call, in call order.

**(b) Work loop**
- `buildFibers` converts a nested tree into **linked pointers**: first child in `child`, later children chained through `sibling`, plus `return`. (React does this incrementally while reconciling.)
- `performUnitOfWork` does one fiber's worth of work: **begin** (reconcile children) → if there's a child, **return it** as the next unit (go down). If it's a leaf, **complete** it, then try its `sibling`; otherwise climb with `return`, completing each ancestor.
- `workLoop(unitsBeforeYield)` is the **time-slice**: process units until the budget is exhausted, then yield. Real React checks `shouldYield()` (is the ~5 ms slice over?) instead of counting units.
- The state of the traversal is just the variable `nextUnitOfWork`: a **pointer into the heap**. That's what recursion (state on the call stack) can't give you.

### 3.4 Performance and Optimizations

- **Keep render cheap and pure.** The 16.7 ms frame budget is shared with the browser. A render that takes 80 ms blocks input *unless* it's a low-priority (transition) render that React can slice.
- **Defer non-urgent work** with `startTransition` / `useTransition` / `useDeferredValue` (Chapters 4 and 5) so typing stays responsive while a heavy list re-renders in the background.
- **The commit phase is synchronous.** Heavy work in `useLayoutEffect`, ref callbacks, or enormous DOM changes can't be sliced. Keep DOM changes small (virtualize long lists, Chapter 4).
- **Bailouts:** React skips a fiber's subtree when it has **no pending work** and the **incoming props are `===` identical** and no context it uses changed. Understanding this explains `React.memo` and why *new object/array/function props every render* defeat it (Chapter 4).
- **Concurrent rendering = renders can restart.** Never rely on a component function running exactly once per update. Strict Mode double-invokes in dev to remind you.
- **Profile, don't guess.** React DevTools **Profiler** shows flame graphs and **"why did this render?"**; the Performance panel shows long tasks.
- **Memory:** fibers are retained as long as the component is mounted; the `alternate` doubles the *object* count but not allocations per update thanks to recycling. Real leaks come from retained closures and uncleaned subscriptions (Chapter 2).

### 3.5 FAANG Interview POV

> [!question]- Q1 (Theory). What is React Fiber and why was it introduced?
> **Ideal answer:** Fiber is the rewrite of React's reconciler (React 16). The old **stack reconciler** was recursive and synchronous, so a large update could block the main thread for long periods. Fiber represents each element/instance as a **fiber object** in a **linked-list tree** (`child`, `sibling`, `return`), turning rendering into a **loop of small units of work** that can be **paused, resumed, aborted and prioritized**. That enabled **concurrent rendering** (time slicing, transitions, Suspense), better error handling (error boundaries), and returning multiple elements (fragments).

> [!question]- Q2 (Theory). Explain the render phase vs the commit phase. Why must render be pure?
> **Ideal answer:** The **render phase** calls components and reconciles to determine *what* changed; it's side-effect free and, in concurrent mode, **interruptible and may run multiple times or be discarded**. The **commit phase** applies the changes to the DOM, runs layout effects (before paint), attaches refs, and schedules passive effects (`useEffect`); it's **synchronous and runs once per committed update**. Render must be pure because React may call it repeatedly or abandon it, so side effects there would run unpredictably (and Strict Mode double-invokes it in dev to catch this).

> [!question]- Q3 (Theory). What is double buffering / the `alternate` pointer?
> **Ideal answer:** React keeps a **current** tree (on screen) and a **workInProgress** tree being built. Each fiber's `alternate` points to its twin in the other tree; fiber objects are **recycled** between renders. After a successful commit React swaps the root's `current` pointer to the finished tree atomically, so users never see partial UI, and the old tree becomes the spare for the next render.

> [!question]- Q4 (Theory). When I call `setState`, how does React know what to re-render?
> **Ideal answer:** `setState` enqueues an update on the hook's queue and marks the owning fiber and its **ancestors** with a **lane** (priority) up to the root, then schedules a render. During the render phase React walks from the root, **skipping subtrees with no pending lanes**, and re-renders the fiber that owns the state; **by default its descendants re-render too** (they're called again with new element objects) unless a bailout applies (`React.memo`, identical element reference, compiler-memoized).

**Q5 (Coding). "Write an iterative (non-recursive) traversal of a tree using `child`, `sibling` and `return` pointers, and make it pausable."**
**Ideal answer:** Show the `performUnitOfWork` / `workLoop` code from 3.2(b). Key points: **begin on the way down, complete on the way up**, the *only* state is `nextUnitOfWork`, and pausing is just returning from the loop and later resuming with the saved pointer (`requestIdleCallback` / `MessageChannel` + a deadline check). Mention that this is why Fiber is a *linked list*, not a recursive tree.

---

## 4. JSX Behind the Scenes

### 4.1 Core Theory

**JSX** is a **syntax extension** for JavaScript that lets you write markup-like code inside JS. It is **not HTML**, **not a string**, and **not understood by browsers**. A **compiler** (Babel, SWC, esbuild, TypeScript) transforms it into **plain function calls** before the browser ever sees it.

**Why it exists.** Rendering logic and markup are inherently coupled (the same data decides both). JSX keeps them **together** in one component instead of splitting by technology (HTML templates vs JS). Because it compiles to ordinary JavaScript, you get the **full power of JS** (loops, conditions, functions) instead of a limited template language.

**Two compile modes**

| | **Classic runtime** | **Automatic runtime** (default since React 17) |
|---|---|---|
| Output | `React.createElement(type, props, ...children)` | `jsx(type, propsWithChildren, key)` / `jsxs(...)` from `react/jsx-runtime` |
| Needs `import React`? | ✅ Yes, in every file with JSX | ❌ No, the compiler injects the import |
| Children | Extra arguments | Inside `props.children` |
| `key` | Inside the props object | **Separate third argument** |
| `jsxs` vs `jsx` | n/a | `jsxs` when there are **multiple static children**, `jsx` otherwise |

**What an element is.** The call returns a plain **element object**, the node of the Virtual DOM:

```js
// React.createElement('h1', { className: 'title', key: 'k' }, 'Hello, ', 'Asha', '!') returns roughly:
const element = {
  $$typeof: Symbol(react.transitional.element),   // React 19 tag (was react.element before 19)
  type: 'h1',                                      // string = host (DOM) element; function = component
  key: 'k',
  props: { className: 'title', children: ['Hello, ', 'Asha', '!'] },
  // dev builds add _owner and _store for debugging
}
```

> [!important] Why `$$typeof` exists (security trivia interviewers love)
> It is a **`Symbol`**. JSON from a server cannot contain Symbols, so an attacker who injects JSON into your app **cannot forge a React element** and get arbitrary objects rendered as UI. It's an **XSS defence**. (React 19 renamed the tag to `react.transitional.element`.)

**`props.children`** is a single value when there's one child and an **array** when there are several (verified below).

**How the compiler decides what a tag means**

| JSX | Meaning |
|---|---|
| `<div>` (lowercase) | **Host element**: `type` is the **string** `'div'` |
| `<Card>` (Capitalized) | **Component**: `type` is the **variable** `Card` |
| `<Card.Header>` | Member expression: a component stored on an object |
| `<>...</>` | **Fragment**: group children with no extra DOM node |
| `const Tag = cond ? A : B; <Tag />` | Dynamic component (must start with a capital letter) |

**JSX vs HTML differences you must know**
- `className` (not `class`), `htmlFor` (not `for`), `tabIndex`, `onClick` (camelCase handlers).
- `style={{ color: 'red' }}`: an **object** with camelCase properties; the outer braces are "JS expression", the inner are the object.
- Every tag must **close** (`<img />`, `<br />`), and a component must return **one root** (use a Fragment).
- `{ }` embeds **any JS expression** (not statements: no `if`/`for` directly inside).
- Booleans/`null`/`undefined` render **nothing**; **`0` and `NaN` render as text**.
- `data-*` and `aria-*` keep their hyphens.

**Security:** React DOM **escapes** all values embedded in JSX (strings become text nodes, not HTML), which blocks most XSS by default. The escape hatch `dangerouslySetInnerHTML` bypasses that and must only receive **sanitized** HTML. Also sanitize URL-valued props (`href`, `src`) built from user input.

### 4.2 Code Implementation

**(a) What the compiler really produces** (real output from the TypeScript compiler):

```jsx
const el = <h1 className="title" onClick={handle}>Hello, {name}!</h1>;
const card = <Card title="Hi" key="k1"><p>One</p><p>Two</p></Card>;
const frag = <><Header /><main>{items.map(i => <li key={i.id}>{i.text}</li>)}</main></>;
const single = <p>Only child</p>;
```

**Classic runtime (`React.createElement`)**

```js
const el = React.createElement("h1", { className: "title", onClick: handle }, "Hello, ", name, "!");
const card = React.createElement(Card, { title: "Hi", key: "k1" },
    React.createElement("p", null, "One"),
    React.createElement("p", null, "Two"));
const frag = React.createElement(React.Fragment, null,
    React.createElement(Header, null),
    React.createElement("main", null, items.map(i => React.createElement("li", { key: i.id }, i.text))));
const single = React.createElement("p", null, "Only child");
```

**Automatic runtime (`jsx` / `jsxs`)**

```js
import { jsxs as _jsxs, jsx as _jsx, Fragment as _Fragment } from "react/jsx-runtime";

const el = _jsxs("h1", { className: "title", onClick: handle, children: ["Hello, ", name, "!"] });
const card = _jsxs(Card, { title: "Hi", children: [_jsx("p", { children: "One" }), _jsx("p", { children: "Two" })] }, "k1");
const frag = _jsxs(_Fragment, { children: [_jsx(Header, {}), _jsx("main", { children: items.map(i => _jsx("li", { children: i.text }, i.id)) })] });
const single = _jsx("p", { children: "Only child" });
```

**(b) JSX is just function calls: bring your own factory.** Our mini-VDOM `h` from Topic 1 works as a JSX target:

```jsx
/** @jsx h */
const v = <div className="a" onClick={go}>Hi {name}<b>!</b></div>;
// compiles to:
// h("div", { className: "a", onClick: go }, "Hi ", name, h("b", null, "!"))
```
(Compiler option: `jsxFactory: "h"` in TypeScript or `--jsx-factory=h` in esbuild.)

**(c) Writing React without any JSX**

```js
import { createElement as e } from 'react';

function Greeting({ name }) {
  return e('div', { className: 'card' },
    e('h2', null, 'Hello, ', name),
    e('p', null, 'No JSX was harmed.'));
}
```

**(d) Common rendering patterns**

```jsx
function Inbox({ messages, user, isLoading }) {
  if (isLoading) return <Spinner />;                       // early return

  return (
    <section>
      {/* && : renders the right side only when the left is TRUTHY */}
      {user && <Welcome name={user.name} />}

      {/* ternary: one of two outcomes */}
      {messages.length > 0 ? <MessageList items={messages} /> : <p>No messages</p>}

      {/* ❌ BUG: when messages.length is 0, React renders the number 0 on screen */}
      {messages.length && <MessageList items={messages} />}

      {/* ✅ make the condition a boolean */}
      {messages.length > 0 && <MessageList items={messages} />}

      {/* lists: map + a stable key */}
      <ul>{messages.map((m) => <li key={m.id}>{m.text}</li>)}</ul>
    </section>
  );
}
```

> [!success] Verified output
> `React.createElement('p', null, 'only').props.children` is a **string**; with two children it is an **array**. `renderToString(<div>{0 && <b/>}</div>)` produced `<div>0</div>` (the literal zero!), while `{false && <b/>}` produced `<div></div>`. In React 19, **`ref` is a normal entry in `props`** (we use that in Chapter 5).

### 4.3 Detailed Walkthrough

- **`jsx` vs `jsxs`:** the compiler emits `jsxs` (the "s" means *static children*) when it knows the children list is fixed at compile time (`"Hello, ", name, "!"`), which lets React skip some dev-time key warnings. A single child uses `jsx`. Dynamic lists (`items.map(...)`) are passed as one array child and **need keys**.
- **Why `key` is a separate argument** in the automatic runtime (`_jsxs(Card, {...}, "k1")`): `key` is *not a prop*. Components can't read it. Treating it separately lets React optimize and warn precisely.
- **Capitalization rule:** `<Card />` compiles to `jsx(Card, ...)` (a *variable reference*), whereas `<card />` compiles to `jsx("card", ...)` (a *string*, meaning an HTML tag named "card"). So a lowercase component name silently renders an unknown DOM element.
- **`{messages.length && ...}`:** `&&` returns the **left operand if it's falsy**. `0` is falsy so the expression's value is `0`, and React renders numbers. `false`, `null`, `undefined` and `true` render nothing, hence the `> 0` fix.
- **Fragments:** a function can return only **one value**. `<>...</>` is the standard "one root with no DOM footprint". Use `<Fragment key={...}>` when you need a key.
- **No JSX version (c):** `createElement(type, props, ...children)` is all JSX ever was.

### 4.4 Performance and Optimizations

- **Creating elements is cheap** (small objects) and they're **immutable** (in dev React even freezes them and their props). Re-creating the same JSX on every render isn't a real cost; **rendering** the components those elements describe is.
- **Identity matters, not equality.** React compares element/props by **reference**. A new `{}`, `[]` or arrow function created in JSX produces a *new reference every render*: harmless for plain DOM tags, but it **defeats `React.memo`** on child components (Chapter 4).
- **The "children as props" shortcut:** if a parent that re-renders receives `children` created **above** it, those child elements keep the **same reference**, so React **skips re-rendering them**. See the verified experiment in Topic 8; it's the cheapest optimization that exists.
- **Hoisting constants:** elements without dynamic data can be created once outside the component. The **React Compiler** (Chapter 5) and Babel's constant-elements plugin do this automatically.
- **Avoid giant conditional trees inline.** Extract components; it improves readability and lets React bail out per component.
- **Don't build HTML strings.** `dangerouslySetInnerHTML` skips diffing for that subtree and opens XSS holes; if you must, sanitize (for example DOMPurify).
- **Key warnings are real bugs**, not noise: fix them (Topic 2).

### 4.5 FAANG Interview POV

> [!question]- Q1 (Theory). What does JSX compile to? What's the difference between the classic and automatic runtimes?
> **Ideal answer:** JSX is syntax sugar that a compiler turns into function calls that return **element objects**. The **classic** runtime emits `React.createElement(type, props, ...children)` and requires `React` in scope. The **automatic** runtime (React 17+) emits `jsx()`/`jsxs()` imported from `react/jsx-runtime`, so you don't import React for JSX; children go inside `props.children`, and `key` is passed separately.

> [!question]- Q2 (Theory). Why must component names start with a capital letter?
> **Ideal answer:** The compiler uses the first letter to decide what the tag means: lowercase → a **string** (host/DOM element like `'div'`); Capitalized → a **variable reference** to a component. `<button />` renders an HTML button, `<Button />` calls your `Button` function.

> [!question]- Q3 (Theory). Why can't a component return two adjacent elements? What are Fragments?
> **Ideal answer:** A function returns one value, and JSX compiles each element to a separate call, so two siblings are two expressions. Wrap them in an array, a wrapper element, or a **Fragment** (`<>...</>`), which groups children without adding a DOM node. Use `<Fragment key={...}>` when a key is needed.

> [!question]- Q4 (Theory). What is `$$typeof` on a React element?
> **Ideal answer:** A `Symbol` tag identifying objects as genuine React elements. Since JSON can't carry Symbols, malicious server data can't masquerade as an element, which protects against a class of XSS attacks. (React 19 uses `Symbol.for('react.transitional.element')`.)

**Q5 (Coding / debugging). "Why does my component show a `0` on the screen when the list is empty?"**
**Ideal answer:** `{list.length && <List />}` evaluates to `0` (falsy, but React renders numbers). Fix with a boolean: `{list.length > 0 && <List />}`, or a ternary `? <List/> : null`.

**Q6 (Coding). "Without JSX, write the element tree for a card with a title and a list of tags."**
Use `createElement` as in 4.2(c) and show that `tags.map(t => createElement('li', { key: t }, t))` needs keys. Then say what the compiler would produce for the same JSX to prove you understand both forms.

---

## 5. Components

### 5.1 Core Theory

A **component** is a **function that takes props and returns a React node** (what to render). It's the unit of **reuse and composition** in React: you build a UI as a **tree of components**, each owning one responsibility.

**Why it exists.** Big UIs need to be split into pieces you can reason about, test and reuse. Components give you encapsulation (props in, UI out; private state and logic inside) without inheritance hierarchies. React favors **composition over inheritance**: build complex components by nesting and passing components/elements as props or `children`.

**What a component may return** (a `ReactNode`): a React element, a string/number, an **array** of nodes, a Fragment, a **portal** (Chapter 6), or `null`/`undefined`/boolean (renders nothing).

**Function vs class components.** Class components (`extends React.Component`, lifecycle methods) are **legacy** but still supported; the **only thing that still requires a class is an Error Boundary** (Chapter 6). Everything else uses **function components + hooks**.

> [!note] React 19 clean-ups to know
> - `propTypes` and `defaultProps` on **function components** are **removed** (silently ignored). Use **default parameter values** (and TypeScript for typing).
> - `ReactDOM.render` / `hydrate` removed (use `createRoot` / `hydrateRoot`).
> - `ref` is now a regular prop on function components, so **`forwardRef` is no longer needed** (Chapter 5).

**Naming and structure rules**
- **PascalCase** names (`UserCard`), one main component per file (default export), helpers below or in separate files.
- **Define components at module level**, never inside other components (Topic 2 showed the remount bug).
- Keep components **small and focused**; extract when a piece has its own state, is reused, or the file gets hard to read.

**The purity rule.** A component should be a **pure function of its props, state and context**: same inputs → same output, **no side effects during render**.
- ❌ Don't mutate **props, state, or variables declared outside** the component during render.
- ✅ **Local mutation is fine**: variables you create *inside* the render and mutate before returning (for example building an array).
- Side effects (network, timers, DOM, subscriptions, logging that matters) belong in **event handlers** or **effects** (Chapter 2).
- Strict Mode calls your component twice in development to catch impurity (verified in Topic 8).

### 5.2 Code Implementation

**(a) A basic component with props, defaults and children**

```jsx
function Card({ title, footer = null, children }) {          // default param replaces defaultProps
  return (
    <article className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
      {footer && <footer>{footer}</footer>}
    </article>
  );
}

export default function App() {
  return (
    <Card title="Welcome" footer={<small>Last updated today</small>}>
      <p>Components compose like building blocks.</p>
    </Card>
  );
}
```

**(b) Composition with "slots" (props that accept elements)**

```jsx
function PageLayout({ header, sidebar, children }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<PageLayout header={<NavBar user={user} />} sidebar={<Filters />}>
  <ProductGrid />
</PageLayout>
```

**(c) Pure vs impure**

```jsx
// ❌ IMPURE: mutates a variable that lives outside the component
let guestCount = 0;
function Cup() {
  guestCount = guestCount + 1;                 // each render changes the output!
  return <h2>Tea cup for guest #{guestCount}</h2>;
}
// Render <Cup /> twice (Strict Mode does, in dev) and you get "#2", "#4"...: output depends on call count.

// ✅ PURE: depends only on its props
function Cup({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}

// ✅ Local mutation is fine
function TeaSet({ guests }) {
  const cups = [];                             // created during this render
  for (let i = 1; i <= guests; i++) cups.push(<Cup key={i} guest={i} />);
  return <>{cups}</>;
}
```

**(d) A component that owns its UI logic (list + empty state)**

```jsx
function TodoList({ todos, onToggle }) {
  if (todos.length === 0) return <p>Nothing to do 🎉</p>;

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <label>
            <input type="checkbox" checked={todo.done} onChange={() => onToggle(todo.id)} />
            <span style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>{todo.text}</span>
          </label>
        </li>
      ))}
    </ul>
  );
}
```

### 5.3 Detailed Walkthrough

- **(a)** The parameter `{ title, footer = null, children }` **destructures props** and supplies a default for `footer`. `children` is the special prop holding whatever is nested between the tags (`<p>...</p>`). Conditional `{footer && <footer>...}` renders nothing when `footer` is `null`.
- **(b)** A prop can be **any JS value, including a React element**. Passing `header={<NavBar/>}` is "inversion of control": `PageLayout` decides *where* things go, the caller decides *what*. `NavBar` receives `user` directly from the caller, so **`PageLayout` doesn't need to know about `user` at all** (this is the cure for prop drilling, Topic 6).
- **(c)** The impure `Cup` returns different output each call even with identical inputs, and React is free to call a component multiple times, so the result is unpredictable. The pure version's output is a function of `guest` only. In `TeaSet`, `cups` is created and mutated *during the same render* and never shared, so it can't affect anything else: it's safe local mutation.
- **(d)** Early `return` handles the empty state. `onToggle` is a **callback prop**: the component doesn't own the data, so it asks the parent to change it (one-way data flow, Topic 9). `key={todo.id}` gives list items stable identity.

### 5.4 Performance and Optimizations

- **State colocation ("move state down").** If only one small part of the UI needs a piece of state, put the state *in that component*. Only that subtree re-renders on change, not the whole page.
- **Don't define components inside components** (remounts every render: bug + performance cost, verified in Topic 2).
- **Do no heavy computation in render.** It runs often (and twice in dev). Cache expensive derivations (`useMemo`, Chapter 4) or move them out of render.
- **Granularity trade-off.** Too-large components re-render too much; too-small ones add overhead and indirection. Split along **state ownership** and **reuse**, not arbitrarily.
- **Pure components are optimizable.** Because output depends only on inputs, React (and the React Compiler) can **safely skip** re-rendering when inputs are unchanged. Impurity breaks that guarantee.
- **Lists of components:** keep each item component lean; with thousands of rows use virtualization (Chapter 4).

### 5.5 FAANG Interview POV

> [!question]- Q1 (Theory). Function components vs class components: why did the ecosystem move to function components?
> **Ideal answer:** Hooks let function components have state, effects, context and refs, with **less boilerplate**, no `this` binding issues, and **logic reuse via custom hooks** (instead of HOCs/render props, which create wrapper hell). Related logic stays together (a subscription's setup and cleanup in one effect rather than split across lifecycle methods). Function components also optimize better (compiler, concurrent features). Classes are still supported; the only thing that requires one today is an **error boundary**.

> [!question]- Q2 (Theory). What does it mean for a component to be pure, and why does React care?
> **Ideal answer:** Pure = given the same props/state/context it returns the same JSX and **causes no side effects during render** (doesn't mutate external variables or props). React cares because it **may call render multiple times, in any order, pause or discard it** (concurrent rendering, Strict Mode, Suspense), and because optimizations like memoization and the React Compiler assume purity. Side effects go in event handlers and effects.

> [!question]- Q3 (Theory). Composition vs inheritance in React?
> **Ideal answer:** React recommends **composition**: components accept other components/elements via `children` or props ("slots") and compose them, rather than extending base classes. It's more flexible (no rigid hierarchy), keeps data flow explicit, and avoids the fragile base class problem. Shared behavior is extracted into **custom hooks** or plain functions.

**Q4 (Coding). "Build a reusable `Modal` (or `Card`) component that accepts a title, body and footer."**
**Ideal answer:** Use `children` for the body and slot props for header/footer (`footer`, `actions`). Make it **controlled by the parent** via `isOpen` and `onClose` props. Mention accessibility: `role="dialog"`, `aria-modal`, focus trap, close on `Escape` (Chapter 8) and that for real apps you'd render it through a **portal** (Chapter 6) to avoid stacking-context/overflow problems.

**Q5 (Debugging). "This component shows the wrong number when rendered twice. Why?"** (`let count = 0` outside the component, incremented during render.)
**Ideal answer:** Impure render: it mutates module-level state. Pass the value via props or compute from state; Strict Mode's double render exposes it in development.

---

## 6. Props and Prop Drilling

### 6.1 Core Theory

**Props** (short for *properties*) are the **inputs** to a component: a single object passed as the function's first argument. They flow **down** from parent to child.

**Rules of props**
- **Read-only.** A component must never modify its props (in dev, React freezes the props object). If a child needs to *change* something, it calls a **callback prop** the parent gave it (Topic 9).
- Props can be **any value**: strings, numbers, objects, arrays, **functions**, **JSX elements**, even components.
- **Props are a snapshot**: each render gets its own props object, and event handlers created in that render see *those* values (closures).
- `children` is just a prop holding the nested JSX.
- `key` is **not** a prop (React consumes it). In **React 19**, `ref` **is** a prop.

**Prop drilling** is passing data through **intermediate components that don't use it**, just to reach a deeply nested component.

```mermaid
flowchart TD
    subgraph BAD["Prop drilling - every layer carries user"]
        A1["App owns user"] -->|"user"| L1["Layout"] -->|"user"| S1["Sidebar"] -->|"user"| M1["UserMenu finally uses it"]
    end
    subgraph GOOD["Composition - the middle layers never see user"]
        A2["App builds the UserMenu element with user"] -->|"menu element as a prop"| L2["Layout"] -->|"menu element"| S2["Sidebar just renders it"]
    end
```

**Why drilling hurts:** noisy intermediate components, tight coupling (renaming a prop touches every layer), harder refactors, and re-render fan-out when the drilled value changes.

**The ladder of solutions** (reach for the **lowest** rung that works):
1. **Restructure first:** colocate state closer to where it's used, or use **composition** (pass elements/`children`; *inversion of control*).
2. **Context** (`useContext`, Chapter 3) for data many components need that changes rarely (theme, current user, locale).
3. **State libraries** (Redux Toolkit, Zustand: Chapter 6), **URL state**, or a **server-state cache** (TanStack Query) for shared/global or server-derived data.

> [!tip] Don't over-engineer
> Passing a prop through **2-3 layers is perfectly fine and the most explicit option**. Prop drilling becomes a *problem* when it's deep, wide, or the intermediate components are reusable in other contexts.

### 6.2 Code Implementation

**(a) Props fundamentals**

```jsx
function Avatar({ name, size = 48, src, onClick, ...rest }) {   // defaults + rest
  return (
    <img
      src={src ?? '/default-avatar.png'}
      alt={name}
      width={size}
      height={size}
      onClick={onClick}
      {...rest}                                  // forward className, id, data-*, aria-*...
    />
  );
}

<Avatar name="Asha" src={user.photo} size={64} className="rounded" onClick={() => openProfile(user.id)} />
```

**(b) Prop drilling (the problem)**

```jsx
function App() {
  const [user] = useState({ name: 'Asha', avatar: '/asha.png' });
  return <Layout user={user} />;
}
function Layout({ user }) {                 // doesn't use user, just passes it
  return <div><Sidebar user={user} /><main>...</main></div>;
}
function Sidebar({ user }) {                // doesn't use user either
  return <aside><UserMenu user={user} /></aside>;
}
function UserMenu({ user }) {               // finally uses it
  return <Avatar name={user.name} src={user.avatar} />;
}
```

**(c) Solution 1: composition (inversion of control)**

```jsx
function App() {
  const [user] = useState({ name: 'Asha', avatar: '/asha.png' });

  // App creates the element that needs `user` and hands it down as a slot
  const menu = <UserMenu user={user} />;
  return <Layout sidebar={<Sidebar menu={menu} />} />;
}
function Layout({ sidebar }) {              // no user, no knowledge of menus
  return <div>{sidebar}<main>...</main></div>;
}
function Sidebar({ menu }) {
  return <aside>{menu}</aside>;
}
function UserMenu({ user }) {
  return <Avatar name={user.name} src={user.avatar} />;
}
```

**(d) Child → parent communication with callback props**

```jsx
function SearchBox({ onSearch }) {
  const [text, setText] = useState('');
  return (
    <form onSubmit={(e) => { e.preventDefault(); onSearch(text.trim()); }}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button>Search</button>
    </form>
  );
}

function Page() {
  const [query, setQuery] = useState('');
  return (<><SearchBox onSearch={setQuery} /><Results query={query} /></>);   // state lives in the common parent
}
```

### 6.3 Detailed Walkthrough

- **(a)** `{ name, size = 48, src, onClick, ...rest }` destructures props, gives `size` a default, and **collects everything else** in `rest`. `{...rest}` spreads those onto `<img>` so callers can pass `className`, `id`, `aria-label`, etc. without `Avatar` listing each one. `src ?? '/default-avatar.png'` uses **nullish coalescing** (only `null`/`undefined` fall back, unlike `||`).
- **(b)** `Layout` and `Sidebar` are **couriers**: they accept `user` only to hand it on. Adding a new field (say `role`) forces edits to all four components.
- **(c)** `App` builds `<UserMenu user={user}/>` **itself**, since it already owns `user`, and passes the *finished element* down. `Layout` and `Sidebar` render `{sidebar}` / `{menu}` without knowing what's inside, so they're reusable and `user` never travels through them. This also has a **performance benefit** (Topic 8): elements created above a re-rendering component keep the same identity.
- **(d)** Data goes **down** (`query` prop to `Results`), events go **up** (`onSearch`). The shared state lives in the **nearest common parent** (`Page`): this is **"lifting state up"**. Passing `setQuery` directly works because React guarantees the **setter function has a stable identity** across renders.

### 6.4 Performance and Optimizations

- **Reference equality again:** `<Child data={{ a: 1 }} onSave={() => save()} />` creates a **new object and function every render**. If `Child` is memoized (`React.memo`), it still re-renders because props are `!==`. Hoist constants, or stabilize with `useMemo`/`useCallback` only when profiling shows it matters (Chapter 4; the React Compiler automates it in Chapter 5).
- **Pass the smallest thing needed.** Passing a whole `user` object means the child "depends on" all of it; passing `userName` (a string) lets a memoized child skip updates when other fields change.
- **Composition limits re-renders:** elements passed as `children`/slots from a parent that doesn't re-render **aren't re-rendered** when the stateful wrapper updates (verified in Topic 8).
- **Prop drilling of fast-changing values** (mouse position, input text) re-renders every layer on each change. Colocate that state or use a store with selectors.
- **Spread carefully.** `{...props}` forwards *everything*, including props the DOM element doesn't understand (React warns on unknown DOM attributes) and makes data flow harder to trace.
- **Context isn't a free fix:** every consumer re-renders when the context value changes (Chapter 3); it's for low-churn data.

### 6.5 FAANG Interview POV

> [!question]- Q1 (Theory). What is prop drilling, and how do you avoid it?
> **Ideal answer:** Passing props through multiple intermediate components that don't use them just to reach a deep descendant. It couples layers and creates noisy, brittle code. Options in order: **(1)** colocate state or use **composition** (pass elements/`children` so intermediates never see the data), **(2)** **Context** for low-churn global data (theme, auth, locale), **(3)** a **state manager** (Redux Toolkit, Zustand) or server-state cache for shared/complex data. Also acknowledge that **2-3 levels of drilling is fine**.

> [!question]- Q2 (Theory). Can a child modify its props? How does a child communicate with its parent?
> **Ideal answer:** No: props are read-only (React freezes them in dev). Data flows **down** via props; the parent passes **callback functions** as props and the child calls them to send events **up** (`onChange`, `onSubmit`). The parent updates its state and re-renders, passing new props down. That's one-way data flow.

> [!question]- Q3 (Theory). What's special about the `children`, `key` and `ref` props?
> **Ideal answer:** `children` is a normal prop containing the nested JSX. `key` is **not** a prop: React uses it for identity and it isn't available inside the component. In **React 19**, `ref` **is** a regular prop for function components (no more `forwardRef`); previously it was also reserved.

**Q4 (Coding). "Refactor this 4-level prop-drilled tree to avoid drilling without using Context."**
**Ideal answer:** Show 6.2(c): build the element that needs the data at the level that owns the data, and pass it as a slot/`children`. Explain the trade-off: composition is explicit and has no re-render cost for intermediates, but it moves "layout slots" into props, so when many distant consumers need the data, **Context** or a store is more ergonomic.

**Q5 (Coding). "Two sibling components need to share state: a `TemperatureInput` in Celsius and one in Fahrenheit. How do you build it?"**
**Ideal answer:** **Lift state up** to the common parent: store one canonical value (for example Celsius), derive the other during render, and pass `value` + `onChange` to each input. Don't keep two separate states that must be synced (they will drift). (Full version in Topic 9.)

---
## 7. State - useState vs Regular Variables

### 7.1 Core Theory

**State** is a component's **memory**: data that **persists between renders** and, when changed, **tells React to re-render**.

**Why can't a regular variable do the job?** Two independent reasons:

1. **It doesn't persist.** A component is just a function, and React **calls it again on every render**. Local variables are created fresh each call, so `let count = 0` is reset to `0` every time.
2. **Changing it doesn't trigger a re-render.** React has no idea you mutated a local variable, so the screen doesn't update.

`useState` solves both: React stores the value **outside your function** (on the component's **fiber**, in the hook linked list from Topic 3) and gives you a **setter** that both saves the new value *and* schedules a re-render.

```jsx
const [count, setCount] = useState(0);
//     ^value  ^setter           ^initial value (used only on the FIRST render)
```

**The snapshot model (the most important mental model for state)**
- Each render has **its own `count`**: a *constant* for that render (a snapshot). `setCount` doesn't change the variable in the code that is currently running; it **schedules a new render** in which `count` has the new value.
- Event handlers created in a render **capture that render's values** (closures). A handler from the render where `count` was `0` still sees `0`, even if it runs later.
- **Updates are batched.** React collects all `setState` calls in an event (and, since React 18, in promises/timeouts too: *automatic batching*) and does **one** re-render.

**Functional updates.** `setCount(prev => prev + 1)` hands you the **latest queued value**, not the render's snapshot. Use it whenever the next state depends on the previous one.

**Lazy initialization.** `useState(() => expensiveComputation())`: pass a **function** so it runs **only on the first render** (instead of every render).

**Bail-out.** If the new value is `Object.is`-equal to the current one, React skips re-rendering the children. (It may still call your component once more before bailing out; that's fine if render is pure.)

**Rules of Hooks**
1. Only call hooks **at the top level** of a component or custom hook (not in loops, conditions, nested functions).
2. Only call hooks from **React function components or custom hooks**.

**Why those rules exist:** hook data is stored in a **linked list matched by call order** (Topic 3). If the order changes between renders (a conditional hook), React hands your component the **wrong slot's data**. We prove it below.

**What belongs in state (design rules)**
- **Minimal:** store only what can't be computed from other state/props. **Derive** the rest during render (`fullName = first + ' ' + last`).
- **No duplication:** don't keep the same data in two places (they drift).
- **Don't mirror props** in state (`useState(props.value)`): it ignores later prop changes.
- **Group** related values that change together; **split** unrelated ones.
- **Colocate:** keep state as close as possible to where it's used; **lift it up** only to the nearest common parent when siblings need to share it.
- Things that **don't affect rendering** (timer ids, previous values, DOM nodes) belong in **refs**, not state (Chapter 2).

### 7.2 Code Implementation

**(a) Regular variable vs state**

```jsx
import { useState } from 'react';

function VarCounter() {
  let count = 0;                                     // reset to 0 on every render, and changes are invisible to React
  return <button onClick={() => { count++; }}>{count}</button>;
}

function StateCounter() {
  const [count, setCount] = useState(0);             // persisted by React, change triggers a re-render
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

> [!success] Verified output (clicked each button twice)
> `VarCounter` still shows **0**. `StateCounter` shows **2**.

**(b) Snapshots and batching**

```jsx
function Batch() {
  const [n, setN] = useState(0);

  return (
    <>
      {/* All three calls use the SAME snapshot value of n, so this adds 1, not 3 */}
      <button onClick={() => { setN(n + 1); setN(n + 1); setN(n + 1); }}>naive</button>

      {/* Each updater receives the latest queued value, so this adds 3 */}
      <button onClick={() => { setN((c) => c + 1); setN((c) => c + 1); setN((c) => c + 1); }}>updater</button>

      <output>{n}</output>
    </>
  );
}
```

> [!success] Verified output
> Starting at 0, one click on **naive** → **1**. Then one click on **updater** → **4** (1 + 3).

**(c) The stale closure trap**

```jsx
function Delayed() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setTimeout(() => alert(`count is ${count}`), 1000);   // alerts the OLD snapshot (e.g. 0), not 1
  }
  return <button onClick={handleClick}>{count}</button>;
}
```

**(d) Lazy initial state**

```jsx
// ❌ readTodosFromLocalStorage() runs on EVERY render (its result is ignored after the first)
const [todos, setTodos] = useState(readTodosFromLocalStorage());

// ✅ function form: runs only once
const [todos, setTodos] = useState(() => readTodosFromLocalStorage());
```

**(e) Derived state: don't store it**

```jsx
// ❌ Redundant state: fullName must be kept in sync manually
const [first, setFirst] = useState('');
const [last, setLast] = useState('');
const [fullName, setFullName] = useState('');

// ✅ Derive it while rendering
const [first, setFirst] = useState('');
const [last, setLast] = useState('');
const fullName = `${first} ${last}`.trim();
```

**(f) Build `useState` yourself (the classic senior interview exercise)**

Building on our Virtual DOM from Topic 1 (`h`, `createEl`, `patch`), a tiny "React" is only ~30 more lines:

```js
let rootEl = null, rootComponent = null, oldTree = null;
let hooks = [];                 // the "hook list" (React stores this on the fiber)
let cursor = 0;                 // which hook call are we on in THIS render?
let scheduled = false;

function useState(initial) {
  const idx = cursor++;                                                  // remember my slot, then advance
  if (!(idx in hooks)) hooks[idx] = typeof initial === 'function' ? initial() : initial;   // first render only

  const setState = (next) => {
    const value = typeof next === 'function' ? next(hooks[idx]) : next;  // functional update support
    if (Object.is(value, hooks[idx])) return;                            // bail out if unchanged
    hooks[idx] = value;
    scheduleRender();
  };
  return [hooks[idx], setState];
}

function scheduleRender() {
  if (scheduled) return;                       // BATCHING: many setState calls -> one render
  scheduled = true;
  queueMicrotask(() => { scheduled = false; render(); });
}

function render() {
  cursor = 0;                                  // every render starts reading hooks from slot 0
  const newTree = rootComponent();             // call the component (the "render phase")
  if (oldTree === null) rootEl.appendChild(createEl(newTree));   // first render: create DOM
  else patch(rootEl, oldTree, newTree, 0);                        // later: diff and patch (the "commit")
  oldTree = newTree;
}

function mount(component, container) {
  rootComponent = component; rootEl = container; oldTree = null; hooks = []; render();
}
```

Using it:

```js
function Counter() {
  const [count, setCount] = useState(0);
  return h('div', { className: 'box' },
    h('p', null, 'Count: ', count),
    h('button', { onClick: () => setCount(count + 1) }, '+1'),
    h('button', { onClick: () => { setCount((c) => c + 1); setCount((c) => c + 1); setCount((c) => c + 1); } }, '+3 batched'),
    count > 2 && h('em', null, 'big!'));
}
mount(Counter, document.getElementById('app'));
```

> [!success] Verified output (real browser)
> One click on **+1** → `Count: 1`. One click on **+3 batched** → `Count: 4` (three updater calls, one render). The **same `<button>` and `<p>` DOM nodes** were reused (patched, not recreated); when `count > 2`, `<em>big!</em>` was appended.
> In a Node test: three `setN(n + 1)` calls left `n = 1` (stale snapshot), three updater calls added 3, each burst caused **one** render, and `setN(sameValue)` caused **no** render.

**(g) Why conditional hooks break (proved with the mini version)**

```js
function App(showName) {
  cursor = 0;
  let name = '(none)';
  if (showName) { const [n] = useState('Asha'); name = n; }   // ❌ conditional hook
  const [age] = useState(30);
  return { name, age };
}
App(true);    // slot 0 = 'Asha', slot 1 = 30
App(false);   // the `if` is skipped, so `age` now reads SLOT 0
```

> [!success] Verified output
> Render 1 → `{"name":"Asha","age":30}`. Render 2 → `{"name":"(none)","age":"Asha"}`: **`age` received the name's value** because the call order changed. Real React detects this and throws/warns (*"React has detected a change in the order of Hooks"*), but the failure mode is exactly this.

### 7.3 Detailed Walkthrough

- **(a)** In `VarCounter`, `count++` mutates a local that dies when the function returns; nothing tells React to re-run, and the next call re-creates `count = 0` anyway. In `StateCounter`, `useState(0)` returns the **saved** value on later renders (`0` only the first time) and a **setter** that updates React's storage and schedules a render.
- **(b)** In the naive button, `n` is `0` for the whole render, so the three calls are `setN(1)`, `setN(1)`, `setN(1)` (the last one wins: result **1**). `c => c + 1` is **queued as a function**; React runs them in order against the latest value: 0→1→2→3.
- **(c)** `count` in the `setTimeout` callback is the **closure value from the render in which `handleClick` was created**. If you need the latest value later, use a functional update or a **ref** (Chapter 2).
- **(d)** `useState(f())` calls `f()` on *every* render and throws the result away after the first. Passing `() => f()` lets React call it once.
- **(e)** Anything computable from `first` and `last` should be computed. Duplicated state invites bugs (update one, forget the other).
- **(f)** `hooks` is a global array standing in for the fiber's hook list, and `cursor` is the "current hook index" that React resets before each component render. `useState` claims slot `idx`, initializes it once, and returns `[value, setter]`. The setter writes the slot and **schedules** (microtask) a single `render()`, which resets `cursor`, calls the component to get a **new element tree**, and `patch`es the DOM against the **previous** tree. This *is* the loop from Topic 0.3.
- **(g)** Because hooks are identified **only by call order**, skipping a call shifts every later hook's slot. That's the whole "Rules of Hooks" story.

> [!note] Real React vs the mini version
> Real React keeps hook data **per component instance** on its fiber (not one global array), processes updates with **queues and lanes**, supports concurrent rendering, and runs effects after commit. The *principles* (call-order slots, snapshots, batching, re-render and diff) are identical.

### 7.4 Performance and Optimizations

- **State colocation is the #1 optimization.** Every state change re-renders the owning component **and its descendants** (Topic 8). Keep state low in the tree so less re-renders.
- **Use lazy initialization** for expensive initial values (parsing, `localStorage`, large array creation).
- **Don't store derived data** (extra state = extra renders and sync bugs). If the derivation is genuinely expensive, memoize it (Chapter 4), don't store it.
- **Avoid unnecessary state updates**: React bails out when the value is `Object.is`-equal, but for **objects/arrays** a new reference always counts as "changed". Don't call `setItems([...items])` when nothing changed.
- **Split state by update frequency** (for example, mouse position vs form data) so fast-changing state doesn't re-render slow subtrees.
- **Many related states → `useReducer`** (Chapter 3) for cleaner transitions.
- **Never call `setState` unconditionally during render.** That schedules a render that calls `setState`... → *"Too many re-renders"*. (Setting state during render is allowed only in a narrow "derive from previous props" pattern guarded by a condition.) Also `onClick={setCount(1)}` calls it immediately during render: pass a function: `onClick={() => setCount(1)}`.
- **Pure initializers/updaters:** in Strict Mode React calls `useState` initializer and updater functions **twice** in dev. Side effects inside them will reveal themselves.
- **Memory:** state itself doesn't leak, but **closures capturing large state** inside long-lived timers/listeners do (cleanup in Chapter 2). Setting state after unmount is harmless in React 18+ (the warning was removed) but indicates un-cancelled async work.

### 7.5 FAANG Interview POV

> [!question]- Q1 (Theory). Why do we need `useState`? Why not a regular variable?
> **Ideal answer:** A component function runs again on every render, so locals reset; and mutating a local doesn't notify React. `useState` stores the value **outside** the function (on the fiber, matched by hook call order) and returns a setter that updates it and **schedules a re-render**. So state both **persists** and **drives updates**.

> [!question]- Q2 (Theory). Is `setState` asynchronous? Why does `setCount(count + 1)` three times only add 1?
> **Ideal answer:** It doesn't change the variable in the current render; it **enqueues an update** and React **batches** updates, re-rendering once. `count` is a **snapshot constant** for that render, so all three calls compute `count + 1` from the same value. Use the **functional form** `setCount(c => c + 1)` when the next value depends on the previous one. (Batching applies to all updates since React 18: events, timeouts, promises. `flushSync` opts out.)

> [!question]- Q3 (Theory). State the Rules of Hooks and explain *why* they exist.
> **Ideal answer:** Call hooks only at the top level and only from React functions/custom hooks. React stores hook state in a **linked list on the fiber, matched by call order**; a conditional or looped hook changes the order, so later hooks read the wrong slot's data. The linter rule `react-hooks/rules-of-hooks` enforces it.

> [!question]- Q4 (Theory). When should data be state, derived, or a ref?
> **Ideal answer:** **State** if it changes over time *and* affects what's rendered. **Derived** (computed during render) if it can be calculated from existing state/props. **Ref** if it must persist across renders but **shouldn't cause re-renders** (timer ids, DOM nodes, previous values).

**Q5 (Coding). "Implement `useState` from scratch."**
Present 7.2(f): global `hooks` array + `cursor`; slot allocation; initializer function support; setter with functional update + `Object.is` bail-out; a scheduled (batched) render that resets `cursor`. Then mention what's different in real React (per-fiber storage, queues/lanes, concurrent rendering) and the conditional-hook failure demo (7.2g) to prove you understand the Rules of Hooks.

**Q6 (Coding / debugging). "Why does this alert show an old value?"** (7.2c)
Closures capture the render's snapshot. Use the functional updater for state changes, or a ref to read the latest value in async callbacks.

**Q7 (Coding). "Build a Toggle and a counter with +/-/reset; then share the count between two components."**
Show `useState`, derived UI, and **lifting state up** to the parent with props + callbacks.

---

## 8. Rendering - When and Why Components Re-render

> [!tip] Extra topic (not in the syllabus, but one of the most asked FAANG React questions)

### 8.1 Core Theory

**"Rendering" means React calling your component function** to find out what the UI should look like. It's **not** the same as updating the DOM. The full cycle is **Trigger → Render → Commit**:

1. **Trigger:** something schedules a render.
2. **Render:** React calls components, builds the new element tree, **reconciles** (Topics 2 and 3).
3. **Commit:** React applies the **minimal DOM changes** (only if output differs) and then the browser **paints**.

> [!example] The restaurant analogy
> **Trigger** = a customer places an order. **Render** = the kitchen prepares it (can be redone or cancelled). **Commit** = the waiter serves it. Re-rendering a component with identical output means the kitchen cooked, but nothing was served: **the DOM wasn't touched.**

**What triggers a render**
1. **Initial render:** `root.render(<App />)`.
2. **State update** in a component (`setState`, `useReducer` dispatch).
3. **Context change:** every component that reads that context.
4. **Parent re-render** (the one people forget): **by default, when a component renders, all of its children render too, regardless of whether their props changed.**

> [!important] The most misunderstood fact in React
> **Changing props does not cause a re-render; the parent re-rendering does** (and a parent re-renders because *its* state/context changed). A child with **unchanged props still re-renders** when its parent renders, unless you prevent it (`React.memo`, same element reference via `children`, or the React Compiler).

```mermaid
sequenceDiagram
    participant U as User
    participant H as Event handler
    participant R as React
    participant D as DOM
    U->>H: click
    H->>R: setCount with the next value
    R->>R: queue the update and mark the fiber and its ancestors
    R->>R: render phase calls the component again
    R->>R: diff the new elements against the previous ones
    R->>D: commit only the changes
    D-->>U: browser paints the updated UI
```

**Other facts**
- **Re-render does not reset state.** State is stored on the fiber, so it persists across renders (until unmount).
- **Strict Mode (dev only)** renders every component **twice** (and re-runs effects once) to surface impure code. It does **not** double-render in production.
- **Automatic batching:** multiple updates in one tick produce **one** render.
- **Renders must be pure** (Topic 5).
- **`flushSync`** forces a synchronous render+commit (rarely needed, for example measuring DOM right after an update).

### 8.2 Code Implementation

**(a) Parent state change re-renders a child that receives no props**

```jsx
let childRenders = 0;

function Child() {
  childRenders++;                       // count how many times React calls this function
  return <p>I am a child</p>;
}

export default function Parent() {
  const [n, setN] = useState(0);
  return (
    <div>
      <button onClick={() => setN(n + 1)}>{n}</button>
      <Child />                          {/* no props at all */}
    </div>
  );
}
```

**(b) Strict Mode doubling**

```jsx
createRoot(root).render(<StrictMode><Parent /></StrictMode>);
```

**(c) Stopping needless re-renders with "children as props"**

```jsx
// ❌ <Heavy /> is created INSIDE the component that has the state:
//    every state change creates a NEW <Heavy /> element -> Heavy re-renders
function WrapperOwn() {
  const [n, setN] = useState(0);
  return <div><button onClick={() => setN(n + 1)}>{n}</button><Heavy /></div>;
}

// ✅ <Heavy /> is created by a parent that does NOT re-render and arrives as `children`:
//    React sees the SAME element object -> it skips re-rendering Heavy
function WrapperChildren({ children }) {
  const [n, setN] = useState(0);
  return <div><button onClick={() => setN(n + 1)}>{n}</button>{children}</div>;
}
function Page() {
  return <WrapperChildren><Heavy /></WrapperChildren>;
}
```

> [!success] Verified output (React 19.2, dev build, real browser)
> - **(a)** One click on the parent's button → `Child` function called **+1 time**, even though it has **no props**.
> - **(b)** Under `<StrictMode>`, one parent update → `Child` called **+2 times**; the initial mount also called it twice (dev only).
> - **(c)** After **2 state updates**: `Heavy` re-rendered **+2** times in `WrapperOwn` but **+0** times in `WrapperChildren`.

### 8.3 Detailed Walkthrough

- **(a)** `setN` marks `Parent` for re-render. In the render phase React calls `Parent`, which returns a **new** `<Child />` element object. React then reconciles: same type at the same position → **update the existing instance, which means calling `Child` again**. Children are re-rendered **by default** because React can't know whether `Child` secretly reads something that changed. The DOM commit, however, does **nothing** for `<p>` (same output).
- **(b)** Strict Mode intentionally calls function bodies twice and discards one result; if your component produces different output or side effects between calls, you've found a purity bug.
- **(c)** Why the second version skips work: React checks, for each child position, whether the **new element is the same object (`===`) as the previous one** (and no context/state requires work). In `WrapperChildren`, the `<Heavy />` element was created in `Page`, which didn't re-render, so the reference is **identical** → React **bails out** of that subtree. In `WrapperOwn`, `WrapperOwn` re-runs and creates a **new** `<Heavy />` element each time.

### 8.4 Performance and Optimizations

The optimization ladder (cheapest and most robust first):

1. **Measure.** React DevTools → Profiler → record → **"Why did this render?"**, or Settings → *Highlight updates when components render*. Don't optimize blind.
2. **Colocate state** (move it down, so fewer components render on change).
3. **Composition / children as props** (8.2c): free, no hooks.
4. **`React.memo`** (skip a component when its props are shallow-equal) + stable props (`useMemo`/`useCallback`): Chapter 4.
5. **Split context** or use a store with **selectors** so consumers don't re-render for irrelevant changes (Chapters 3 and 6).
6. **Virtualize** long lists (Chapter 4).
7. **React Compiler** (Chapter 5): automatic memoization, which removes most manual `memo`/`useMemo`/`useCallback`.

**Pitfalls**
- Premature memoization adds comparison cost and bugs (stale values). Re-rendering is *usually fine*; only fix what you measured.
- A re-render that produces identical output costs CPU but **no DOM work**. Focus on **slow renders** (heavy components, big lists), not render *counts*.
- Expensive work inside render re-runs on every render: memoize or move out.
- Putting frequently-changing state high in the tree is the classic cause of "the whole app re-renders when I type".

### 8.5 FAANG Interview POV

> [!question]- Q1 (Theory). When does a React component re-render?
> **Ideal answer:** When its **state** changes (including `useReducer`), when a **context** it reads changes, or when its **parent re-renders**. Prop changes themselves don't trigger it: they're a consequence of a parent render. By default a parent render re-renders **all descendants**, regardless of props, unless prevented with `React.memo`, a stable element reference (children as props), or the React Compiler.

> [!question]- Q2 (Theory). Does a child re-render if its parent re-renders but the child's props are unchanged?
> **Ideal answer:** Yes by default: React calls the child again. It skips only if the child is wrapped in `React.memo` and props are shallow-equal, or the element reference is identical, or it's auto-memoized by the Compiler. Note a re-render isn't a DOM update: the commit only changes what differs.

> [!question]- Q3 (Theory). Why does my `console.log` print twice in development?
> **Ideal answer:** `<StrictMode>` deliberately **double-invokes** component bodies (and `useState` initializers/updaters, and re-runs effects once) in development to surface impure rendering. It does not happen in production. Fix impurity rather than removing StrictMode.

> [!question]- Q4 (Theory). Render phase vs commit: does re-rendering mean the DOM is updated?
> **Ideal answer:** No. Render just computes the new element tree. After reconciliation React commits **only the differences** to the DOM. A component can render many times with zero DOM changes.

**Q5 (Coding / predict the output). "Parent has state and renders `<Child />` (no props). Child logs 'render'. How many logs after clicking the parent's button once?"**
**Ideal answer:** One more (so two total including the first mount) in production; in dev with StrictMode, two more per update. Then explain how to avoid it (`memo`, move state down, `children`).

**Q6 (Coding). "Optimize: typing in this search input re-renders a heavy chart. Fix it."**
**Ideal answer:** First measure. Then (1) **move the input state into its own component** (colocation) or pass the chart as `children`; (2) wrap the chart in `React.memo` with stable props; (3) defer the heavy update with `useDeferredValue`/`startTransition`; (4) debounce (Chapter 4).

---

## 9. One-Way Data Flow and Controlled Components

### 9.1 Core Theory

**One-way (unidirectional) data flow:** data travels **down** the component tree through **props**; changes travel **up** as **events** (callback props). A piece of state has a single **owner**, and everything else is derived from it.

```mermaid
flowchart TD
    P["Parent component<br/>owns the state"] -->|"props flow DOWN"| C1["Child A"]
    P -->|"props flow DOWN"| C2["Child B"]
    C1 -.->|"callback props send events UP"| P
    C2 -.->|"callback props send events UP"| P
```

**Contrast with two-way binding** (Angular `ngModel`, Vue `v-model`, Knockout): the view and the model automatically update **each other**. It looks convenient, but in large apps any model change can be caused by multiple views and watchers, so tracing "who changed this?" becomes hard (cascading updates, infinite loops).

| | **One-way (React)** | **Two-way binding** |
|---|---|---|
| Data direction | State → UI; events → state (explicit) | State ↔ UI (implicit) |
| Predictability | ✅ Easy to trace; single source of truth | ⚠️ Harder at scale |
| Boilerplate | More (you wire `value` + `onChange`) | Less |
| Debugging | Straightforward | Harder |

> [!note] "React has no two-way binding" - precisely
> What feels like two-way binding in React is **two one-way flows composed explicitly**: state → `value` prop, and `onChange` event → `setState`. That's called a **controlled component**.

**Controlled vs uncontrolled form elements**

| | **Controlled** | **Uncontrolled** |
|---|---|---|
| Source of truth | React **state** | The **DOM node** |
| Reading the value | From state | `ref`, or `FormData` on submit |
| Per-keystroke logic (validation, formatting, disabling) | ✅ Easy | ❌ Harder |
| Re-renders per keystroke | Yes | No |
| Typical use | Most forms, live validation | File inputs, huge forms, integrating non-React widgets |

> [!important] Single source of truth
> For any piece of data decide **who owns it**. If two components need it, **lift it up** to their nearest common parent (Topic 6). Never keep two copies that must be synchronized.

### 9.2 Code Implementation

**(a) A controlled input**

```jsx
import { useState } from 'react';

export default function NameForm() {
  const [name, setName] = useState('');                    // the single source of truth

  return (
    <form>
      <label>
        Name:
        <input value={name} onChange={(e) => setName(e.target.value)} />
      </label>
      <p>Hello, {name || 'stranger'}!</p>                  {/* derived from state: always in sync */}
    </form>
  );
}
```

**(b) Lifting state up: the temperature converter**

```jsx
import { useState } from 'react';

const toCelsius = (f) => ((f - 32) * 5) / 9;
const toFahrenheit = (c) => (c * 9) / 5 + 32;

function convert(text, fn) {
  const n = parseFloat(text);
  if (Number.isNaN(n)) return '';
  return String(Math.round(fn(n) * 100) / 100);
}

function TemperatureInput({ label, value, onChange }) {     // presentational: owns NO state
  return (
    <label>
      {label}: <input type="number" value={value} onChange={(e) => onChange(e.target.value)} />
    </label>
  );
}

export default function Converter() {
  // ONE state object remembers what the user typed and in which field
  const [input, setInput] = useState({ scale: 'c', text: '' });

  // The other value is DERIVED, never stored
  const celsius    = input.scale === 'c' ? input.text : convert(input.text, toCelsius);
  const fahrenheit = input.scale === 'f' ? input.text : convert(input.text, toFahrenheit);

  return (
    <>
      <TemperatureInput label="Celsius" value={celsius} onChange={(text) => setInput({ scale: 'c', text })} />
      <TemperatureInput label="Fahrenheit" value={fahrenheit} onChange={(text) => setInput({ scale: 'f', text })} />
    </>
  );
}
```

> [!success] Verified behavior (real browser)
> Typing `100` in Celsius shows **212** in Fahrenheit; typing `32` in Fahrenheit shows **0** in Celsius; clearing a field clears the other (no `NaN`).

**(c) Uncontrolled form (read on submit)**

```jsx
function Signup() {
  function handleSubmit(e) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);          // reads values straight from the DOM
    console.log(Object.fromEntries(data));               // { email: '...', plan: 'pro' }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" defaultValue="" />   {/* defaultValue = initial value only */}
      <select name="plan" defaultValue="free"><option value="free">Free</option><option value="pro">Pro</option></select>
      <button>Sign up</button>
    </form>
  );
}
```
(React 19 improves this with form **Actions** (`<form action={fn}>`): Chapter 5.)

**(d) Common controlled-input pitfalls**

```jsx
<input value={name} />                                      // ❌ no onChange: read-only field (React warns)
<input value={user.nickname} onChange={...} />              // ❌ if nickname is undefined at first, the input flips from
                                                            //    uncontrolled to controlled (React warns)
<input value={user.nickname ?? ''} onChange={...} />        // ✅ always a string
```

### 9.3 Detailed Walkthrough

- **(a)** The loop on each keystroke: the user types → browser fires `input` → React calls `onChange(e)` → `setName(e.target.value)` → React re-renders `NameForm` → the input receives the new `value`. The input never changes by itself; **state is the only way the text changes**, which is why `value` and `onChange` must travel together.
- **(b)** `Converter` owns the only state: *what was typed and in which scale*. Both inputs are **presentational** (value in, `onChange` out). The unfocused field is **derived** by converting the typed text, so the two fields **cannot** disagree (versus two states that need syncing). `convert` returns `''` for non-numeric text so the other field clears cleanly instead of showing `NaN`.
- **(c)** With uncontrolled inputs, the DOM stores the text; `defaultValue` sets only the **initial** value. `FormData(e.currentTarget)` collects values by `name`. There's no re-render per keystroke.
- **(d)** `value` without `onChange` freezes the input (React logs a warning). `undefined` → string switches the input between *uncontrolled* and *controlled*; always give controlled inputs a defined string (`''`, not `null`/`undefined`).

### 9.4 Performance and Optimizations

- **A controlled input re-renders its owner on every keystroke.** If that component renders a heavy tree, typing lags. Fixes: **colocate** the input state in a small component, wrap heavy siblings in `React.memo`, pass heavy parts as `children`, or defer expensive updates with `useDeferredValue`.
- **Debounce** expensive reactions to typing (API calls, filtering large lists), but keep the **input itself** responsive (Chapter 4).
- **Very large forms:** prefer **uncontrolled inputs** + a form library that reads from refs (for example React Hook Form), or read `FormData` on submit.
- **Don't derive state from props into state** just to "bind" them: use props directly or lift up.
- **Immutability matters** for objects in state used by controlled forms: `setForm({ ...form, [name]: value })` (Topic 10).
- **Accessibility:** pair inputs with `<label htmlFor>`/wrapping labels and expose validation errors with `aria-describedby` (Chapter 8).

### 9.5 FAANG Interview POV

> [!question]- Q1 (Theory). What is one-way data binding in React? How does it differ from two-way binding?
> **Ideal answer:** Data flows from parent to child via props, and changes flow back through callbacks that update the owner's state; the UI is always a function of state. Two-way binding (Angular/Vue `v-model`) automatically syncs view and model in both directions, which is concise but makes data flow harder to trace at scale. React reproduces the *feel* of two-way binding explicitly with a **controlled component** (`value` + `onChange`).

> [!question]- Q2 (Theory). Controlled vs uncontrolled components: when would you use each?
> **Ideal answer:** **Controlled** = React state is the source of truth; use for most forms, live validation/formatting, dependent fields. **Uncontrolled** = the DOM holds the value; read via ref or `FormData`; use for simple forms, file inputs, very large forms for performance, or wrapping non-React libraries. Don't switch an input between the two modes during its life.

> [!question]- Q3 (Theory). Why does React prefer unidirectional data flow?
> **Ideal answer:** Predictability and debuggability: every piece of data has one owner and one path, so "why is this value what it is?" has a single answer. It enables time-travel debugging, simpler testing (UI = f(state)), safer concurrent rendering, and fewer cascading-update bugs.

**Q4 (Coding). "Build a temperature converter (Celsius/Fahrenheit) where editing either field updates the other."**
**Ideal answer:** Lift state to the parent; store the **canonical** typed value plus which scale it came from; **derive** the other value; make inputs presentational. Mention NaN/empty handling and why storing both values would drift.

**Q5 (Coding / debugging). "My input won't let me type" / "React warns about switching from uncontrolled to controlled."**
**Ideal answer:** First: `value` without an `onChange` (or an `onChange` that doesn't update state). Second: `value` starts `undefined`/`null`. Fix with state initialized to `''` and `value={x ?? ''}`.

---

## 10. Immutability

### 10.1 Core Theory

**Immutability** means **never changing existing data in place**; instead you create a **new copy** with the changes. In React: **treat state (and props) as read-only; to update, create a new object/array and pass it to the setter.**

**Why React depends on it**

1. **Change detection by reference.** React (and `memo`, `useMemo`, `useEffect` dependencies, `useSyncExternalStore`...) detects changes with a **shallow `Object.is` comparison**, *not* by deep-comparing contents. A new reference = "changed"; the same reference = "nothing changed", **even if you mutated its insides**. Reference checks are O(1); deep comparison is O(size).
2. **Snapshots must stay intact.** Each render's state is a snapshot that closures from that render still use. Mutating the object retroactively corrupts those snapshots (and breaks concurrent rendering, where React may keep older and newer versions alive simultaneously).
3. **Predictability and tooling.** Immutable updates make history, undo/redo, time-travel debugging and "what changed?" diffs trivial.
4. **Safe sharing.** Many components can hold the same object without fear that someone mutates it.

**Shallow vs deep.** A **shallow copy** (`{...obj}`, `[...arr]`) copies one level: nested objects are **shared** between old and new. That's **fine and efficient**, because when you update a nested value you copy **only the path from the root to the changed leaf** and **reuse** every untouched branch. That's **structural sharing**.

**`Object.is` quick facts:** like `===`, except `Object.is(NaN, NaN) === true` and `Object.is(0, -0) === false` (verified below).

**Mutating vs non-mutating operations**

| Task | ❌ Mutates (don't, on state) | ✅ Immutable alternative |
|---|---|---|
| Add to array | `push`, `unshift`, `splice` | `[...arr, x]`, `[x, ...arr]`, `arr.concat(x)`, `arr.toSpliced(i, 0, x)` |
| Remove from array | `pop`, `shift`, `splice`, `delete arr[i]` | `arr.filter(...)`, `arr.toSpliced(i, 1)` |
| Replace item | `arr[i] = x` | `arr.map(...)`, `arr.with(i, x)` |
| Sort / reverse | `sort()`, `reverse()` | `arr.toSorted()`, `arr.toReversed()` (or `[...arr].sort()`) |
| Update object field | `obj.k = v` | `{ ...obj, k: v }` |
| Update nested field | `a.b.c = v` | `{ ...a, b: { ...a.b, c: v } }` |
| Remove object key | `delete obj.k` | `const { k, ...rest } = obj` |

(`toSorted`, `toReversed`, `toSpliced` and `with` are ES2023; supported in all modern browsers and Node 20+.)

**Deep immutable updates** get verbose, so people use **Immer**: you write "mutating" code against a **draft**, and Immer produces a new immutable object using copy-on-write Proxies (Redux Toolkit uses it internally; Chapter 6).

### 10.2 Code Implementation

**(a) The mutation bug**

```jsx
import { useState } from 'react';

export default function MutList() {
  const [items, setItems] = useState(['a']);

  return (
    <div>
      {/* ❌ mutates the SAME array, then passes the SAME reference to the setter */}
      <button onClick={() => { items.push('x'); setItems(items); }}>mutate</button>

      {/* ✅ builds a NEW array */}
      <button onClick={() => setItems([...items, 'y'])}>immutable</button>

      <output>{items.join(',')}</output>
    </div>
  );
}
```

> [!success] Verified output (real browser)
> Click **mutate** → the output stays **`a`** (React saw the same reference → no re-render, even though the array now secretly contains `x`).
> Then click **immutable** → the output jumps to **`a,x,y`**: the earlier mutation "leaked" in on the next real update. That's the worst kind of bug: the UI is wrong now and mysteriously *right* later.

**(b) Everyday immutable patterns**

```jsx
const [todos, setTodos] = useState([{ id: 1, text: 'Learn React', done: false }]);

// add
setTodos((prev) => [...prev, { id: crypto.randomUUID(), text, done: false }]);

// remove
setTodos((prev) => prev.filter((t) => t.id !== id));

// update one item
setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

// reorder / sort (never `prev.sort()`)
setTodos((prev) => prev.toSorted((a, b) => a.text.localeCompare(b.text)));

// nested object
const [user, setUser] = useState({ name: 'Asha', address: { city: 'Pune', zip: '411001' } });
setUser((u) => ({ ...u, address: { ...u.address, city: 'Delhi' } }));
```

**(c) A reusable deep immutable updater (`setIn`) with structural sharing**

```js
function setIn(obj, path, value) {
  const [head, ...rest] = path;
  const copy = Array.isArray(obj) ? [...obj] : { ...obj };      // shallow copy THIS level only
  copy[head] = rest.length ? setIn(obj?.[head], rest, value) : value;   // recurse along the path
  return copy;
}

const s = { user: { name: 'Asha', address: { city: 'Pune' } }, prefs: { theme: 'dark' }, tags: ['a', 'b'] };
const n = setIn(s, ['user', 'address', 'city'], 'Delhi');
```

> [!success] Verified output
> `n.user.address.city === 'Delhi'` and the original `s.user.address.city` is still `'Pune'`. The **changed path got new references** (`n !== s`, `n.user !== s.user`, `n.user.address !== s.user.address`), while **untouched branches are shared** (`n.prefs === s.prefs`, `n.tags === s.tags`). `toSorted()` left the source array `[3,1,2]` unchanged and returned `[1,2,3]`.

**(d) Immer: write mutating-looking code, get immutable results**

```jsx
import { produce } from 'immer';

setUser(produce((draft) => {            // curried form: returns an updater function for setUser
  draft.address.city = 'Delhi';         // looks like mutation, but `draft` is a Proxy
}));
```

**(e) `Object.is` vs `===`**

```js
Object.is(NaN, NaN);   // true   (NaN === NaN is false)
Object.is(0, -0);      // false  (0 === -0 is true)
Object.is({}, {});     // false  (different references)
```

### 10.3 Detailed Walkthrough

- **(a)** `items.push('x')` changes the array **in place**. `setItems(items)` passes the **same reference**, and React's `Object.is(old, new)` says "unchanged", so it **bails out**, with no re-render and no UI update. The array nevertheless contains `'x'` now, so the next *genuine* update (`[...items, 'y']` copies the already-mutated array) reveals it. The fix `[...items, 'y']` creates a **new array**, so React sees a change.
- **(b)** Each snippet uses the **functional updater** `prev => ...` so it always starts from the latest state, and returns a **new** array/object: `filter` and `map` always return new arrays; `{ ...t, done: !t.done }` copies only the matching item and **reuses** the other item objects (structural sharing); `toSorted` sorts a copy.
- **(c)** `setIn` copies *one level at a time*: a shallow copy of the current object/array, then recurses on the next path segment. The `obj?.[head]` tolerates missing intermediates. Only objects on the path get new identities; everything else is **shared**, which is both cheap and exactly what lets `React.memo` skip unaffected subtrees.
- **(d)** Immer hands your function a **draft Proxy**, records the "mutations", and then builds the next immutable object that structurally shares unchanged parts.
- **(e)** `Object.is` is what React uses for state bail-out and dependency checks.

### 10.4 Performance and Optimizations

- **Copy only along the changed path.** Shallow-copying is cheap; **don't `JSON.parse(JSON.stringify(x))` or deep-clone the whole state**: it's O(size), breaks reference equality for *every* nested object (so every memoized child re-renders), and drops functions/Dates/Maps.
- **`structuredClone`** deep-copies but also creates all-new references; use it for genuinely independent copies, not for routine updates.
- **Large arrays:** each update copies the array (O(n)). Fine up to thousands. For big, frequently updated collections use **normalized state** (an object keyed by id plus an array of ids) so updating one item copies a small object, or use Immer; extreme cases use persistent data structures.
- **Avoid accidental mutations:** `sort()`, `reverse()`, `splice()`, `Array.prototype.fill`, `delete`, and `obj.x++` on state. **Linting + TypeScript `readonly`** helps; in dev you can `Object.freeze` (shallow) to fail fast.
- **Mutating refs is fine** (`ref.current = ...`) because refs are *not* state and are not used for rendering (Chapter 2).
- **Local mutation during render is fine** (a fresh array you build and return).
- **Dependency arrays rely on identity:** an object recreated every render in a `useEffect` dependency array makes the effect run every render. Create such objects **inside** the effect or memoize them (Chapter 2).
- **Strict Mode / concurrent rendering** make hidden mutations show up as flaky behavior: another reason to keep updates pure.

### 10.5 FAANG Interview POV

> [!question]- Q1 (Theory). Why shouldn't you mutate state directly in React?
> **Ideal answer:** React detects changes by **reference** (`Object.is`). Mutating and passing the same reference gives no re-render, so the UI goes stale (and may "randomly" update later). It also corrupts the snapshots that closures and concurrent renders rely on, breaks memoization/dependency checks, and makes time-travel/debugging impossible. Always create a new object/array for updates.

> [!question]- Q2 (Theory). Shallow vs deep copy: what does the spread operator copy? Is it enough for nested state?
> **Ideal answer:** Spread makes a **shallow** copy: top-level properties are copied, nested objects are shared. For nested updates, spread **each level on the path** (or use Immer). That's efficient because untouched branches keep their identity (**structural sharing**), which is what lets memoization skip them. Deep-cloning everything is wasteful and defeats reference equality.

> [!question]- Q3 (Theory). What's the difference between `===` and `Object.is`? Which does React use?
> **Ideal answer:** They differ only for `NaN` (`Object.is(NaN, NaN)` is true) and signed zero (`Object.is(0, -0)` is false). React uses `Object.is` for state bail-out and hook dependency comparison (shallowly).

> [!question]- Q4 (Theory). How does Immer work, and why does Redux Toolkit use it?
> **Ideal answer:** You write mutating logic against a **draft** (a copy-on-write Proxy); Immer tracks modifications and produces a new immutable value, structurally sharing unchanged parts. It removes nested-spread boilerplate while preserving immutability guarantees, so reducers stay readable.

**Q5 (Coding). "Toggle the `done` flag of one todo by id, immutably."**
`setTodos(prev => prev.map(t => t.id === id ? { ...t, done: !t.done } : t))`. Mention it returns a new array, a new object **only for the changed item**, and reuses the rest.

**Q6 (Coding). "Implement `setIn(obj, path, value)` immutably. Prove untouched branches keep their identity."**
Use 10.2(c). Verify `n.prefs === s.prefs` and `n.user !== s.user`. Discuss arrays vs objects, missing intermediates, and the cost O(depth).

**Q7 (Coding / debugging). "I push to my state array and call `setState(arr)` but nothing renders."**
Same reference → bail-out. Replace with `setArr([...arr, item])` (or `concat`).

---

## 11. Events, Conditional Rendering and Lists

> [!tip] Extra topic: the everyday toolkit you'll use in every machine-coding round

### 11.1 Core Theory

**Events.** You attach handlers with **camelCase props** (`onClick`, `onChange`, `onSubmit`, `onKeyDown`). React wraps native events in a **SyntheticEvent** with the same interface across browsers (`e.target`, `e.preventDefault()`, `e.stopPropagation()`; the underlying event is `e.nativeEvent`).
- **Event delegation:** React doesn't attach a listener to every element; since **React 17** it attaches listeners at the **root container** you passed to `createRoot` and dispatches from there (the old behavior attached to `document`). That makes multiple React roots / micro-frontends coexist safely.
- **Event pooling was removed in React 17**, so you can read `e` asynchronously without issues.
- You pass a **function reference**, not the result of calling it.
- Event handlers are where **side effects and state updates in response to user actions** belong (not in render).
- Handlers have capture variants (`onClickCapture`), events **bubble** up the React tree, and `stopPropagation` stops them.
- `onChange` on inputs fires **on every keystroke** (unlike native `change`).

**Conditional rendering** is plain JavaScript: `if` + early `return`, `&&`, ternary `? :`, or assigning JSX to a variable. Remember `false/null/undefined/true` render nothing; **`0`/`NaN` render text**.

**Lists** render with `array.map(...)` returning elements **with stable keys** (Topic 2). Derive displayed lists (filter/sort) **during render** from state; don't store the filtered list.

### 11.2 Code Implementation

```jsx
import { useState } from 'react';

const PEOPLE = [
  { id: 1, name: 'Asha', role: 'dev' }, { id: 2, name: 'Ravi', role: 'pm' },
  { id: 3, name: 'Meera', role: 'dev' }, { id: 4, name: 'Kabir', role: 'design' },
];

export default function Directory() {
  const [role, setRole] = useState('all');
  const [query, setQuery] = useState('');
  const [selectedId, setSelectedId] = useState(null);

  // Derive the visible list from state: do NOT store it in state
  const visible = PEOPLE
    .filter((p) => (role === 'all' || p.role === role) && p.name.toLowerCase().includes(query.toLowerCase()))
    .toSorted((a, b) => a.name.localeCompare(b.name));

  return (
    <section>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search..." />

      <select value={role} onChange={(e) => setRole(e.target.value)}>
        {['all', 'dev', 'pm', 'design'].map((r) => <option key={r} value={r}>{r}</option>)}
      </select>

      {visible.length === 0 ? (
        <p>No matches.</p>
      ) : (
        <ul>
          {visible.map((p) => (
            <li key={p.id}>
              <button
                aria-pressed={selectedId === p.id}
                onClick={() => setSelectedId(p.id)}                 // function reference wrapped in an arrow: runs on click
              >
                {p.name} ({p.role})
              </button>
            </li>
          ))}
        </ul>
      )}

      {selectedId !== null && <p>Selected: {PEOPLE.find((p) => p.id === selectedId).name}</p>}
    </section>
  );
}
```

> [!success] Verified behavior (real browser)
> All four people appear sorted by name → choosing **dev** shows `Asha`, `Meera` → typing `me` narrows to `Meera` → clicking her shows "Selected: Meera" → typing `zzz` shows "No matches." The visible list is **derived**, with no extra state.

**Handler pitfalls**

```jsx
<button onClick={handleDelete(id)}>Delete</button>     // ❌ CALLS handleDelete during render, passes its RETURN VALUE
<button onClick={() => handleDelete(id)}>Delete</button> // ✅ passes a function that runs on click
<button onClick={handleDelete}>Delete</button>           // ✅ if it needs no arguments (React passes the event)

<form onSubmit={(e) => { e.preventDefault(); save(); }}>  // ✅ stop the browser's page reload

// Bubbling and stopPropagation
<div onClick={() => console.log('card clicked')}>
  <button onClick={(e) => { e.stopPropagation(); console.log('button clicked'); }}>Buy</button>
</div>
```

### 11.3 Detailed Walkthrough

- **Derived list:** `visible` is computed on every render from `PEOPLE`, `role` and `query`. There's **no** `visibleState` to keep in sync. `toSorted` avoids mutating the source array. Each `<li>` has `key={p.id}`.
- **Controlled filters:** `value={query}` + `onChange` and `value={role}` + `onChange` (Topic 9). A `<select>` in React uses `value` on the `<select>` (not `selected` on `<option>`).
- **Conditional rendering:** a ternary for "empty vs list", and `selectedId !== null && ...` (a boolean condition, safe even if the id were `0`).
- **`aria-pressed`** communicates the toggle state to assistive tech (Chapter 8).
- **`onClick={handleDelete(id)}`** executes immediately while rendering; if `handleDelete` calls `setState`, you get an infinite render loop (*"Too many re-renders"*). Wrap it in an arrow.
- **`e.stopPropagation()`** prevents the click from also triggering the parent `div` handler.

### 11.4 Performance and Optimizations

- **Inline arrow handlers are cheap** (a closure allocation). They matter only when passed to a **memoized** child (new function identity every render defeats `memo`): see Chapter 4.
- **Event delegation** means React doesn't register one listener per list item: thousands of `onClick`s don't create thousands of native listeners.
- **Expensive filtering/sorting in render** re-runs on every render (including unrelated state changes). For large data, memoize with `useMemo` (Chapter 4), and virtualize big lists.
- **High-frequency events** (`onScroll`, `onMouseMove`, `onChange` for search) → **throttle/debounce** and avoid storing every value in state (Chapter 4).
- **Passive scrolling:** React attaches some events (like `touchstart`, `wheel`) as passive at the root; calling `preventDefault` there may not work as expected. Use native listeners in effects when you need non-passive behavior.
- **Don't mutate while mapping.** Sorting `PEOPLE` in place (`.sort()`) during render mutates module data and creates subtle bugs.

### 11.5 FAANG Interview POV

> [!question]- Q1 (Theory). What are synthetic events? What changed in React 17?
> **Ideal answer:** A cross-browser wrapper around native events with a consistent API. React uses **event delegation**: it listens at the **root container** and dispatches handlers by walking the React tree. React 17 moved the listener from `document` to the root container (better for multiple roots/micro-frontends) and **removed event pooling**, so events can be used asynchronously.

> [!question]- Q2 (Theory). Why is `onClick={doIt()}` a bug? Why does `onClick={() => doIt(id)}` work?
> **Ideal answer:** `doIt()` runs **during render** and passes its *return value* (often `undefined`) as the handler; if it updates state it causes an infinite loop. The arrow creates a **function** that React calls later when the click happens.

> [!question]- Q3 (Theory). Why store `filter` and `sort` choices in state but compute the filtered list during render?
> **Ideal answer:** The filter criteria are the *source of truth*; the visible list is **derived**. Storing it duplicates data, and you must remember to update both. Deriving keeps them consistent; memoize if the computation is expensive.

**Q4 (Coding). "Render a list from an array with filter + sort controls, an empty state, and click-to-select."**
Use the `Directory` example: controlled inputs, derived list with stable keys, conditional rendering, immutable sorting. Call out the `0 &&` pitfall and key choice.

**Q5 (Coding). "Clicking the button inside a card also triggers the card's click. Stop it."**
`e.stopPropagation()` in the inner handler. Mention capture vs bubble phases, and that React's event system mirrors the DOM's bubbling through the **React tree** (including through portals).

---

## 12. Capstone Project - Shopping Cart

Everything from this chapter in one small app: **components, props, callback props, state, lifting state up, derived data, immutable updates, keys, conditional rendering, events**. This exact code was run in a real browser.

```jsx
import { useState } from 'react';

const PRODUCTS = [
  { id: 1, name: 'Mechanical Keyboard', price: 89 },
  { id: 2, name: 'USB-C Hub', price: 39 },
  { id: 3, name: 'Monitor Arm', price: 59 },
];

export default function App() {
  const [cart, setCart] = useState([]);                      // [{ id, qty }]  only the minimal data

  function addToCart(id) {
    setCart((prev) =>
      prev.some((line) => line.id === id)
        ? prev.map((line) => (line.id === id ? { ...line, qty: line.qty + 1 } : line))   // update one line
        : [...prev, { id, qty: 1 }]                                                       // or append a new one
    );
  }

  function changeQty(id, delta) {
    setCart((prev) =>
      prev
        .map((line) => (line.id === id ? { ...line, qty: line.qty + delta } : line))
        .filter((line) => line.qty > 0)                      // quantity 0 removes the line
    );
  }

  // DERIVED values: computed every render, never stored in state
  const lines = cart.map((line) => ({ ...line, product: PRODUCTS.find((p) => p.id === line.id) }));
  const total = lines.reduce((sum, line) => sum + line.product.price * line.qty, 0);
  const itemCount = lines.reduce((sum, line) => sum + line.qty, 0);

  return (
    <main>
      <h1>Shop ({itemCount} items)</h1>
      <ProductList products={PRODUCTS} onAdd={addToCart} />
      <Cart lines={lines} total={total} onChange={changeQty} />
    </main>
  );
}

function ProductList({ products, onAdd }) {
  return (
    <ul aria-label="Products">
      {products.map((p) => (
        <li key={p.id}>
          {p.name} - ${p.price} <button onClick={() => onAdd(p.id)}>Add {p.name}</button>
        </li>
      ))}
    </ul>
  );
}

function Cart({ lines, total, onChange }) {
  if (lines.length === 0) return <p>Your cart is empty.</p>;
  return (
    <section aria-label="Cart">
      <ul>
        {lines.map(({ id, qty, product }) => (
          <li key={id}>
            {product.name} x {qty}
            <button onClick={() => onChange(id, -1)} aria-label={`Decrease ${product.name}`}>-</button>
            <button onClick={() => onChange(id, +1)} aria-label={`Increase ${product.name}`}>+</button>
          </li>
        ))}
      </ul>
      <p>Total: ${total}</p>
    </section>
  );
}
```

> [!success] Verified behavior (real browser)
> Initial: `Shop (0 items)` + "Your cart is empty." → add keyboard twice and hub once → `Shop (3 items)`, **Total: \$217** → decrement keyboard → `Shop (2 items)`, **\$128** → remove hub → **\$89** → remove keyboard → "Your cart is empty."

**Concept map: where each Chapter 1 idea appears**

| Concept | In the code |
|---|---|
| **State (minimal)** | `cart` stores only `{ id, qty }`, not names, prices, totals |
| **Derived data** | `lines`, `total`, `itemCount` computed in render |
| **Immutability** | `map`, `filter`, spread, array literal: no `push`, no mutation |
| **Functional updates** | `setCart(prev => ...)` so rapid clicks never use stale state |
| **Lifting state up** | `cart` lives in `App`, the common parent of `ProductList` and `Cart` |
| **One-way data flow** | `products`, `lines`, `total` flow down; `onAdd`/`onChange` callbacks flow up |
| **Keys** | `key={p.id}` / `key={id}`: stable identity |
| **Conditional rendering** | Early `return` for the empty cart |
| **Composition** | Small presentational components with clear props |

**Stretch goals (do these before "Next Chapter")**
1. Normalize state to `{ [id]: qty }` and compare the update code with the array version.
2. Add a **discount code** field (controlled input) and derive a discounted total.
3. **Persist** the cart to `localStorage` using lazy `useState` initialization (and notice what's missing for saving: an effect, Chapter 2).
4. Turn on **Highlight updates** in React DevTools: which components re-render when you add an item? Reduce them with colocation / `children`.
5. Write the same app with **no JSX**, using `createElement`.

---

## 13. Common Mistakes Table

| # | Mistake | Symptom | Fix |
|---|---|---|---|
| 1 | Mutating state (`push`, `obj.x = ...`, `sort()`) | UI doesn't update, or updates "randomly" later | Create new arrays/objects; use `map`/`filter`/spread/`toSorted`/Immer |
| 2 | `key={index}` on dynamic lists | Wrong input text/state after delete/reorder | Stable unique ids (`key={item.id}`) |
| 3 | `key={Math.random()}` | Everything remounts every render, focus lost | Generate ids when creating data |
| 4 | Component defined inside another component | State resets on every parent render | Define at module level |
| 5 | `{count && <X />}` with `count = 0` | A stray `0` appears | `count > 0 && ...` or ternary |
| 6 | `onClick={fn()}` | Runs during render, "Too many re-renders" | `onClick={() => fn()}` |
| 7 | Reading state right after `setState` | Old value | Use the next value from a variable, or an effect/updater |
| 8 | `setCount(count + 1)` several times | Increments only once | `setCount(c => c + 1)` |
| 9 | Copying props into state (`useState(props.x)`) | State ignores later prop changes | Use the prop directly, or lift state, or reset with `key` |
| 10 | Storing derived data in state | Values drift out of sync | Compute during render |
| 11 | Calling hooks conditionally / in loops | "Order of Hooks changed" errors, wrong values | Always call at top level; put the condition *inside* the hook or component |
| 12 | `value` without `onChange` | Input is frozen | Add `onChange`, or use `defaultValue` for uncontrolled |
| 13 | `value={undefined}` initially | Uncontrolled → controlled warning | Initialize to `''` / `?? ''` |
| 14 | Arrow function returning an object literal: `() => { a: 1 }` | Returns `undefined` | Wrap in parentheses: `() => ({ a: 1 })` |
| 15 | Side effects in render (fetching, mutating globals) | Runs twice in dev, unpredictable | Move to event handlers or effects (Chapter 2) |
| 16 | Using `class`/`for` in JSX | Warnings, attributes ignored | `className`, `htmlFor` |
| 17 | Optimizing before measuring | Complexity with no speed-up | Profile first; use DevTools "Why did this render?" |

---

## 14. Rapid-Fire Interview Round

**Predict the output** (answers are verified results)

```jsx
// P1: Start at 0, click once. What does the screen show?
<button onClick={() => { setN(n + 1); setN(n + 1); setN(n + 1); }}>{n}</button>
```
> [!question]- Answer
> **1** (all three calls use the same snapshot `n = 0`).

```jsx
// P2: Same, but with updaters. Click once from 0.
<button onClick={() => { setN(c => c + 1); setN(c => c + 1); setN(c => c + 1); }}>{n}</button>
```
> [!question]- Answer
> **3**.

```jsx
// P3: What happens when you click?
<button onClick={() => { items.push('x'); setItems(items); }}>Add</button>
```
> [!question]- Answer
> **Nothing visible**: same reference → no re-render (and the array is silently corrupted).

```jsx
// P4: What renders when list = [] ?
<div>{list.length && <Items />}</div>
```
> [!question]- Answer
> The text **`0`**.

```jsx
// P5: In StrictMode (dev), a parent updates once. How many times is <Child /> (no props) called?
```
> [!question]- Answer
> **2** (double render). Without StrictMode: **1**. Initial mount in StrictMode also calls it twice.

**One-liners**

> [!question]- Name the two phases of a React update and one rule about each.
> **Render** (pure, may be paused/repeated/discarded) and **Commit** (synchronous DOM mutation; layout effects, refs).

> [!question]- What is `alternate` on a fiber?
> The twin fiber in the other tree (current ↔ workInProgress): enables double buffering and object reuse.

> [!question]- Why can't hooks be called conditionally?
> Hook data is stored in a linked list matched by call order; changing the order mismatches slots.

> [!question]- What does `key` do and what is it *not*?
> Gives list items stable identity for reconciliation; it isn't a prop and isn't readable inside the component.

> [!question]- What does the `$$typeof` Symbol protect against?
> Forged elements from JSON (XSS): Symbols can't be serialized.

> [!question]- Is the Virtual DOM faster than the DOM?
> Not inherently. It's a declarative-model trade-off that avoids most unnecessary DOM work automatically.

> [!question]- Does changing props re-render a component?
> Props change *because* the parent rendered. By default parent render → child render, props equal or not.

> [!question]- Controlled vs uncontrolled?
> State is the source of truth (controlled) vs the DOM is (uncontrolled).

> [!question]- Give two ways to avoid prop drilling without Context.
> Composition (pass elements/`children`) and colocating/lifting state appropriately.

> [!question]- Why does `setCount(count + 1)` ×3 add only 1?
> `count` is a per-render snapshot and updates are batched; use `setCount(c => c + 1)`.

---

## 15. Practice Tasks

1. ⭐ **Keyed diffing:** extend the mini-VDOM from Topic 1 so children with a `key` are matched by key (build a `key → old node` map, move nodes instead of rewriting). Test with `A,B,C → C,A` and verify DOM nodes are **moved**, not recreated.
2. ⭐ **Per-component state:** change the mini-React so hooks are stored **per component instance** (key hooks by tree path). Add a function-component type (`h(Counter, props)`) and show state surviving re-renders and resetting when the type or key changes.
3. **Break the Rules of Hooks** in your mini-React (and later in real React) and explain the symptoms in your own words.
4. **Fiber exploration:** in a dev build, inspect `fiber.memoizedState` for a component with 3 `useState` calls; walk the `next` chain and confirm the order. Find a fiber's `alternate` after an update.
5. **Reproduce and fix the index-key bug** with an uncontrolled input; then show a controlled version and explain why the bug is hidden but the identity problem remains.
6. **Refactor a prop-drilled tree** (4 levels) using composition. Measure re-renders in the Profiler before and after.
7. **Build the temperature converter** and a **todo app** (add, toggle, delete, filter, clear completed) using only immutable updates, with derived counts.
8. **Write `setIn`, `updateIn(path, fn)` and `removeAt(arr, i)`** and unit-test structural sharing with `===` assertions.
9. **Cart extensions:** normalized state, discount code, `localStorage` persistence. Re-profile "why did this render".
10. **Mock interview (record yourself):** explain *from `setState` to pixels* in 3 minutes: trigger → render phase (Fiber, reconciliation, diffing) → commit → paint, mentioning purity, batching and keys.

---

## 16. Chapter 1 Cheat Sheet

```text
MENTAL MODEL      UI = f(state) · declarative · components are pure functions · data down, events up

PIPELINE          trigger (setState/render) → RENDER phase (call components, reconcile; pure, interruptible)
                  → COMMIT phase (minimal DOM changes, layout effects, refs; synchronous) → paint → passive effects

VIRTUAL DOM       React ELEMENTS = plain immutable objects {$$typeof, type, key, props}
                  not "faster than the DOM", it's a declarative model with good defaults

RECONCILIATION    O(n) via 2 heuristics: different type => rebuild · same type => update · keys => identity in lists
                  state identity = position + type + key · change key = reset state

FIBER             unit of work + linked-list tree (child, sibling, return) · memoizedState = hook list
                  current vs workInProgress (alternate) · lanes = priorities · Scheduler time-slices (~5ms)

JSX               compiles to jsx()/jsxs() (automatic) or createElement (classic)
                  lowercase = DOM tag · Capitalized = component · <></> Fragment · className/htmlFor · {0 && x} renders 0

COMPONENTS        top-level functions, PascalCase, PURE · compose with children/slots · never define inside another
PROPS             read-only · callbacks go up · key is not a prop · React 19: ref IS a prop · no defaultProps/propTypes on functions
PROP DRILLING     composition → context → store (2-3 levels of drilling is fine)

STATE             persists + triggers render · snapshot per render · setX(prev => ...) for dependent updates
                  lazy init useState(() => ...) · Object.is bail-out · minimal, no derived/duplicated/mirrored state
RULES OF HOOKS    top level only · call order = slot identity

RE-RENDERS        triggers: state · context · parent render (props do NOT trigger) · StrictMode = double render (dev)
                  fix order: measure → colocate → children-as-props → memo → compiler/virtualize

DATA FLOW         one-way · controlled input = value + onChange · lift state up · derive, don't duplicate

IMMUTABILITY      never mutate · new reference = changed · copy only the changed path (structural sharing)
                  [...a, x] · filter · map · {...o, k:v} · toSorted · Immer for deep updates

EVENTS            camelCase · pass a function, not a call · delegated at the root container (React 17+) · stopPropagation
```

> [!quote] Mentor's note
> If you can **explain the journey from `setState` to pixels** and **justify every rule** (keys, purity, immutability, hook order) by pointing at the mechanism underneath, you are already answering at a senior level. The mini-React you built in Topics 1 and 7 is your secret weapon: interviewers remember candidates who can *derive* React instead of reciting it.
>
> **Before moving on:** finish Practice Tasks 1, 2 and 10, then do the cart's stretch goals.

> [!success] Ready for Chapter 2?
> Next up: **The Hook Ecosystem, Part 1 (Basics)**: component lifecycle mapped to hooks, deep dive on `useState` batching, **`useEffect`** (dependency arrays, cleanup, infinite loops, the *synchronization* mental model), and **`useRef`**.
> Type **`Next Chapter`** when you're ready.

#react #react19 #fiber #jsx #state #immutability #interview
