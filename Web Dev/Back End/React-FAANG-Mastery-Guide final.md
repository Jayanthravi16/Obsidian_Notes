---
title: React FAANG Mastery Guide
tags: [react, frontend, interviews, faang, react19]
aliases: [React Guide, React Interview Prep]
---

# ⚛️ React Mastery Guide: Zero to FAANG

> [!abstract] How to use this guide
> Every topic follows the same 5-part structure:
> 1. **Core Theory** → what / why / the problem it solves under the hood
> 2. **Code Implementation** → modern React 19 code
> 3. **Detailed Walkthrough** → line-by-line
> 4. **Performance & Optimizations** → edge cases, leaks, fixes
> 5. **FAANG Interview POV** → questions with ideal answers
>
> Code assumes **React 19**, function components, ES modules, and the automatic JSX runtime.

## 📚 Table of Contents

- [[#Chapter 1 React Core Engine & Fundamentals]] ✅
- [[#Chapter 2 The Hook Ecosystem Part 1 - Basics]] ✅
- [[#Chapter 3 The Hook Ecosystem Part 2 - Advanced & Custom]] ✅
- [[#Chapter 4 Performance & Optimization - The Pre-Compiler Era]] ✅
- [[#Chapter 5 React 19 & The Modern Era]] ✅
- [[#Chapter 6 Architecture, State Management & Routing]] ✅
- [[#Chapter 7 React Server Components & Server Actions]] ✅
- [[#Chapter 8 FAANG Machine Coding & Interview Execution]] ✅

---

# Chapter 1 React Core Engine & Fundamentals

> [!info] Chapter goal
> By the end you should be able to explain, on a whiteboard, **what happens between `setState()` and pixels changing on screen**. This single mental model answers ~50% of React theory questions.

```mermaid
flowchart LR
    A["Event / setState"] --> B["Schedule update (Lane)"]
    B --> C["Render Phase: build WIP Fiber tree, diff"]
    C --> D["Commit Phase: apply DOM mutations"]
    D --> E["Browser paints"]
    E --> F["Passive effects (useEffect)"]
```

---

## 1.1 Virtual DOM, Fiber Architecture, Reconciliation & Diffing

### 1️⃣ Core Theory

#### The problem React solves
Imperative DOM code (`element.textContent = ...`) forces *you* to manually track every transition from state A to state B. As UIs grow, the number of possible transitions explodes and bugs appear (stale UI, forgotten updates).

React's answer is **declarative UI**: `UI = f(state)`. You describe *what* the screen should look like for the current state; React figures out *how* to get there.

#### Virtual DOM (VDOM)
The "Virtual DOM" is a **tree of plain JavaScript objects** (React elements) that describes the UI. Creating JS objects is cheap; touching the real DOM (layout, style recalculation, paint) is expensive.

> [!warning] Common misconception
> "Virtual DOM is faster than the DOM." **False.** VDOM is *extra work* on top of the DOM. Its value is: (a) a declarative programming model, (b) batching and minimizing real DOM writes, (c) a renderer-agnostic abstraction (DOM, Native, Canvas, PDF, terminal). Say this in interviews — it signals depth.

#### Reconciliation
**Reconciliation** is the algorithm that compares the previous element tree with the new one and decides the *minimal* set of changes to apply to the host environment (the DOM).

#### The Diffing Algorithm: O(n) heuristics
A general tree diff is O(n³). React reduces it to **O(n)** using two assumptions:

1. **Elements of different types produce different trees.** `<div>` → `<span>` means destroy the old subtree (unmount, state lost) and build a new one.
2. **Keys hint which children are stable across renders.** Siblings with the same `key` are treated as the same logical item.

Rules in practice:

| Situation | React's behavior |
|---|---|
| Same type, same position | **Update** props on the existing instance, recurse into children (state preserved) |
| Different type at same position | **Unmount** old subtree entirely, **mount** new one (state lost) |
| Lists with stable `key` | Match by key; reorder/move instead of recreate |
| Lists with index keys or no keys | Match by position → bugs when reordering/inserting |

#### Fiber Architecture (React 16+)
**The old problem:** The pre-16 "Stack Reconciler" was recursive and synchronous. Once a big render started it couldn't be interrupted → long tasks block the main thread → janky input, dropped frames.

**The solution: Fiber**, a reimplementation of the core algorithm where:

- Each element gets a **Fiber node**: a plain JS object representing a *unit of work* (type, props, state, effects, and pointers `child`, `sibling`, `return`).
- Recursion is replaced by a **linked-list traversal loop** (the "work loop"), so React can **pause, resume, abort, or reprioritize** work.
- Updates have **priorities (Lanes)**: a keystroke is urgent; a filtered 10,000-row list is not (this powers `useTransition` / `useDeferredValue`, concurrent features).

```mermaid
graph TD
    Root["HostRoot Fiber"] --> App["App (function component)"]
    App --> Div["div"]
    Div --> H1["h1"]
    Div --> List["ul"]
    List --> Li1["li"]
    List --> Li2["li"]
    H1 -. "sibling" .-> List
    Li1 -. "sibling" .-> Li2
```

**Two trees (double buffering):**
- `current` tree: what is on screen now.
- `workInProgress` (WIP) tree: being built during a render.
- On commit, React just **swaps the pointer** (`root.current = finishedWork`). No copying.

**Two phases:**

| Phase | What happens | Interruptible? | Side effects allowed? |
|---|---|---|---|
| **Render** | Call components, diff, mark Fibers with flags (Placement, Update, Deletion) | ✅ Yes (concurrent mode) | ❌ Must be pure |
| **Commit** | Apply DOM mutations, run layout effects, then schedule passive effects | ❌ Synchronous | ✅ Yes |

> [!tip] Why components must be pure
> Because the render phase can be **paused, restarted, or run twice** (Strict Mode double-invokes intentionally), rendering with side effects (mutating globals, fetching, subscribing) causes bugs.

### 2️⃣ Code Implementation

#### A. Entry point (React 19)

```jsx
// main.jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

#### B. Observing diffing: state preserved vs destroyed

```jsx
// DiffingDemo.jsx
import { useState } from "react";

function Counter({ label }) {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount((c) => c + 1)}>
      {label}: {count}
    </button>
  );
}

export default function DiffingDemo() {
  const [isFancy, setIsFancy] = useState(false);

  return (
    <div>
      {/* Case 1: SAME type & position => state PRESERVED */}
      {isFancy ? <Counter label="Fancy" /> : <Counter label="Plain" />}

      {/* Case 2: DIFFERENT type & position => state DESTROYED */}
      {isFancy ? <section><Counter label="B" /></section>
               : <div><Counter label="B" /></div>}

      {/* Case 3: key forces identity: changing key = remount */}
      <Counter key={isFancy ? "x" : "y"} label="Keyed" />

      <button onClick={() => setIsFancy((f) => !f)}>Toggle</button>
    </div>
  );
}
```

#### C. A toy reconciler (what you'd write in a "implement React" interview)

```jsx
// mini-react.js  (educational, not production)

// 1) Element factory
export function h(type, props, ...children) {
  return { type, props: { ...props, children: children.flat() } };
}

// 2) Create real DOM from a virtual node
function createDom(vnode) {
  if (typeof vnode === "string" || typeof vnode === "number") {
    return document.createTextNode(vnode);
  }
  const dom = document.createElement(vnode.type);
  setProps(dom, {}, vnode.props);
  vnode.props.children.forEach((child) => dom.appendChild(createDom(child)));
  return dom;
}

function setProps(dom, prev, next) {
  // remove old
  for (const k in prev) {
    if (k === "children") continue;
    if (!(k in next)) {
      k.startsWith("on") ? dom.removeEventListener(k.slice(2).toLowerCase(), prev[k])
                         : dom.removeAttribute(k);
    }
  }
  // add/update new
  for (const k in next) {
    if (k === "children" || prev[k] === next[k]) continue;
    if (k.startsWith("on")) {
      const evt = k.slice(2).toLowerCase();
      if (prev[k]) dom.removeEventListener(evt, prev[k]);
      dom.addEventListener(evt, next[k]);
    } else {
      dom.setAttribute(k, next[k]);
    }
  }
}

// 3) Diff: returns nothing, mutates parent DOM minimally
export function patch(parent, oldV, newV, index = 0) {
  const existing = parent.childNodes[index];

  if (oldV == null) {                           // ADD
    parent.appendChild(createDom(newV));
  } else if (newV == null) {                    // REMOVE
    parent.removeChild(existing);
  } else if (typeof oldV !== typeof newV ||
             (typeof newV === "string" || typeof newV === "number") && oldV !== newV ||
             oldV.type !== newV.type) {         // REPLACE (different type)
    parent.replaceChild(createDom(newV), existing);
  } else if (typeof newV === "object") {        // SAME type: UPDATE + recurse
    setProps(existing, oldV.props, newV.props);
    const max = Math.max(oldV.props.children.length, newV.props.children.length);
    for (let i = 0; i < max; i++) {
      patch(existing, oldV.props.children[i], newV.props.children[i], i);
    }
  }
}
```

### 3️⃣ Detailed Walkthrough

**`DiffingDemo` (B):**
- **Case 1:** Both branches return `<Counter />` at the *same position* with the *same type*. React reuses the Fiber and just updates the `label` prop. Click the counter, toggle → **count survives**.
- **Case 2:** `<section>` vs `<div>` differ in type → React tears down the subtree. The inner `Counter` is **unmounted** and a fresh one is mounted → **count resets to 0**.
- **Case 3:** `key` is part of identity. Changing the key tells React "this is a different component," forcing a remount. **Common trick to reset a component's state** (e.g. `<Form key={userId} />`).

**Toy reconciler (C):**
- `h()` mimics `createElement`: normalizes children into an array.
- `createDom()` recursively builds real DOM from VDOM (text nodes handled separately).
- `setProps()` diffs *attributes and listeners*, removing stale ones and adding new ones. Note it only touches what changed (`prev[k] === next[k]` skip).
- `patch()` implements the 4 cases React's diff considers: **add, remove, replace (type changed), update (same type → recurse)**. It uses index-based matching (no keys) → this is exactly *why* real React needs keys.

### 4️⃣ Performance & Optimizations

- **Unstable keys = silent perf killer.** `key={Math.random()}` remounts every item every render. Always use a stable ID.
- **Index as key** is only safe for *static* lists (never reordered/filtered/inserted). Otherwise state (inputs, focus) attaches to the wrong row.
- **Don't define components inside components.** A new function identity each render means a *different type* → full remount every render, state lost.

  ```jsx
  // ❌ BUG: Inner is a NEW type on every render of Outer
  function Outer() {
    function Inner() { return <input />; }
    return <Inner />;
  }
  ```
- **Wrapper changes destroy subtrees.** Conditionally wrapping `<Layout>` around children changes tree shape → remount.
- **Re-render ≠ DOM update.** A component can render (function runs) but cause **zero** DOM writes because the diff finds no changes. Rendering is the cost to minimize with memoization (Chapter 4), commits are usually cheap.
- **Memory leaks start at commit:** subscriptions/timers created in effects that aren't cleaned up when diffing unmounts a subtree (Chapter 2).
- **StrictMode double render (dev only)** surfaces impure renders. If it "breaks" your app, your component is impure.

### 5️⃣ FAANG Interview POV

> [!question] Q1 (Theory): "What is the Virtual DOM and is it faster than the real DOM?"
> **Ideal answer:** The VDOM is a lightweight JS object tree describing the UI. On state change React builds a new tree, **diffs** it against the previous one, and applies only the minimal DOM mutations. It's **not inherently faster** than hand-optimized DOM code, since it adds overhead. Its benefits are a declarative model, batched/minimized DOM writes, and cross-platform rendering. Libraries like Svelte and Solid skip VDOM entirely using compile-time/fine-grained reactivity, and can be faster.

> [!question] Q2 (Theory): "Explain React Fiber. Why was it introduced?"
> **Ideal answer:** The old Stack reconciler was recursive and uninterruptible, so large updates blocked the main thread. Fiber re-implements reconciliation as an **incremental, linked-list-based work loop** where each Fiber is a unit of work. This enables **pausing/resuming/aborting**, **priority scheduling via lanes**, and **double buffering** (`current` vs `workInProgress`). The **render phase is interruptible and must be pure**; the **commit phase is synchronous**. Fiber is the foundation of Concurrent React: `useTransition`, `useDeferredValue`, Suspense, and streaming SSR.

> [!question] Q3 (Theory): "Why do we need `key`? What happens with index keys?"
> **Ideal answer:** Keys give list items a stable identity so reconciliation can match old and new children, **moving** DOM nodes rather than recreating them and **preserving local state**. With index keys, inserting at the front shifts all indices, so React updates every row *and* attaches state (input values, focus, animations) to the wrong item. Use stable unique IDs from data.

> [!example] Q4 (Coding): "Implement a function that diffs two virtual nodes and returns a patch list."
> **Approach:** Return typed patches `{type: 'CREATE'|'REMOVE'|'REPLACE'|'UPDATE'|'PROPS', ...}`. Compare `type`, then diff props (added/removed/changed), then recurse children by index (mention keyed diff as the follow-up: build a `Map<key, child>` for old children, iterate new children, reuse by key, detect moves via the "last placed index" technique used by React). The `patch()` in §1.1-C is the apply half.

---

## 1.2 JSX Behind the Scenes (`React.createElement` → `jsx()`)

### 1️⃣ Core Theory

**JSX is syntactic sugar**, not HTML and not a template language. A compiler (Babel, SWC, esbuild, TypeScript) transforms each JSX tag into a function call that returns a **React element**: a plain, immutable object describing what you want on screen.

**Why it exists:** Rendering logic and markup are inherently coupled (what to show *depends on* data). JSX lets you co-locate them with the full power of JavaScript, instead of inventing a template DSL (`v-for`, `*ngIf`).

**Two compile targets:**

| Runtime | Output | Notes |
|---|---|---|
| Classic (old) | `React.createElement(type, props, ...children)` | Requires `import React` in scope |
| **Automatic (modern, default)** | `jsx(type, props, key)` / `jsxs(...)` from `react/jsx-runtime` | Auto-imported; no `import React` needed. `jsxs` is used when children are a static array |

**What a React element is** (simplified):

```js
{
  $$typeof: Symbol.for("react.transitional.element"), // security + identification (React 19 name)
  type: "div",            // string for host element, function/class/Symbol for components
  key: null,
  props: { className: "card", children: "Hello" }, // in React 19, `ref` is also just a prop
  _owner: /* Fiber that created it (dev/internal) */,
}
```

> [!note] `$$typeof` and XSS
> `$$typeof` is a `Symbol`. JSON can't carry Symbols, so an attacker can't inject a fake element via server-returned JSON and have React render it. That's a classic deep-dive interview detail.

**Rules that follow from the compile step:**
- Lowercase tag (`<div>`) → string type → **host element**. Uppercase (`<Card>`) → **variable reference** → component. That's why components must be capitalized.
- JSX must return **one root** because a function returns a single value (use `<>...</>` Fragment).
- `{}` embeds a **JavaScript expression** (not statements: no `if`/`for` inside).
- `class` → `className`, `for` → `htmlFor`, because these are JS property/reserved-word names (props map to DOM properties).
- Auto-escaping: strings in `{}` are escaped → XSS protection (except `dangerouslySetInnerHTML`).

### 2️⃣ Code Implementation

#### A. Same UI, three views

```jsx
// 1) What you write
function Greeting({ name }) {
  return (
    <div className="card">
      <h1>Hello, {name}!</h1>
      <p>Welcome back.</p>
    </div>
  );
}
```

```js
// 2) Classic runtime output
import React from "react";
function Greeting({ name }) {
  return React.createElement(
    "div",
    { className: "card" },
    React.createElement("h1", null, "Hello, ", name, "!"),
    React.createElement("p", null, "Welcome back.")
  );
}
```

```js
// 3) Automatic runtime output (what your bundler really emits today)
import { jsx as _jsx, jsxs as _jsxs } from "react/jsx-runtime";
function Greeting({ name }) {
  return _jsxs("div", {
    className: "card",
    children: [
      _jsxs("h1", { children: ["Hello, ", name, "!"] }),
      _jsx("p", { children: "Welcome back." }),
    ],
  });
}
```

#### B. Elements are just objects: and that enables patterns

```jsx
// Conditional rendering, lists, and "dynamic tag" via plain JS
const Tag = isHeading ? "h1" : "p";           // capitalized variable = valid JSX type

const items = users.map((u) => <li key={u.id}>{u.name}</li>); // array of element objects

const element = <Greeting name="Ada" />;
console.log(element.type === Greeting);        // true
console.log(element.props);                    // { name: "Ada" }
```

#### C. Writing a minimal `createElement`

```js
export function createElement(type, config, ...children) {
  const { key = null, ...props } = config ?? {};
  props.children = children.length === 1 ? children[0] : children;
  return { $$typeof: Symbol.for("react.element"), type, key, props };
}
```

### 3️⃣ Detailed Walkthrough

**Compile outputs (A):**
- `_jsxs` is used for `div` because it has **multiple static children**; `_jsx` for `p` (single child). This lets React skip key warnings for static children arrays.
- In the automatic runtime, **children moved into `props.children`** (not variadic args). `key` is passed separately as a third arg.
- `Hello, {name}!` becomes an array of three children: `"Hello, "`, `name`, `"!"`: this is why text and expressions are siblings in the tree.

**(B):**
- `Tag` works because JSX uppercase identifiers compile to a *reference*, not a string.
- `.map()` returns an array of element objects, and React flattens arrays of children. The `key` goes on the **outermost element returned by map**.
- `element.type === Greeting` proves `type` stores the **function reference**, which is what reconciliation compares (same reference → same type).

**(C):**
- Destructures `key` out of config because `key` is **not accessible as a prop** inside components.
- Single child → stored as-is; multiple → array. That asymmetry is real React behavior (and why `React.Children.*` utilities exist).

### 4️⃣ Performance & Optimizations

- **Elements are cheap but not free.** Creating thousands per render in a hot path adds GC pressure. Hoist static JSX out of components:

  ```jsx
  const staticIcon = <svg>...</svg>;       // created once
  function Button() { return <button>{staticIcon}</button>; }
  ```
  (The React Compiler in Ch. 5 does this automatically.)
- **Inline objects/functions in props create new references each render**: `style={{...}}`, `onClick={() => ...}`. Harmless for host elements; **breaks `React.memo`** on child components (Ch. 4).
- **`&&` pitfall:** `{count && <List />}` renders `0` when `count === 0`. Use `{count > 0 && <List />}` or ternary.
- **`dangerouslySetInnerHTML`** bypasses escaping → XSS. Sanitize (DOMPurify) if unavoidable.
- **Spreading props** (`<Comp {...props} />`) blurs data flow and can leak unknown props onto DOM nodes (warnings).
- **Never use array index for `key`** with dynamic data (see 1.1).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What does JSX compile to? Do I need to import React?"
> **Ideal:** JSX compiles to function calls returning element objects. Classic: `React.createElement`. Modern automatic runtime: `jsx`/`jsxs` from `react/jsx-runtime`, auto-injected by the compiler, so `import React` is no longer required just for JSX.

> [!question] Q2: "Why must component names start with a capital letter?"
> **Ideal:** The JSX compiler treats lowercase tags as **string literals** (host elements, `'div'`) and capitalized names as **identifier references** (components). `<card />` would become `createElement("card")`, rendering an unknown DOM element instead of your component.

> [!question] Q3: "Why does `{0 && <Comp />}` render `0`?"
> **Ideal:** `&&` returns the first falsy operand; `0` is a valid renderable value (number), whereas `false/null/undefined/true` render nothing. Fix with `count > 0 &&` or a ternary returning `null`.

> [!example] Q4 (Coding): "Write `createElement` and a `render()` that turns the result into DOM."
> Use §1.2-C + `createDom` from §1.1-B. Call out: children normalization, text nodes, event props (`onClick` → `addEventListener`), `key` extraction.

---

## 1.3 Components, Props & Prop Drilling

### 1️⃣ Core Theory

**Component:** a **pure function** `(props) => JSX` describing a piece of UI. Components let you decompose UI into reusable, testable, composable units.

**Props:** the component's **read-only inputs**, passed from parent to child. Think *function arguments*.

> [!important] The Golden Rule of Props
> **Props are immutable from the child's perspective.** A child never modifies props; it asks the parent to change data via a **callback prop**.

**Purity:** Same props + same state → same JSX. No mutating outer variables, no side effects during render.

**Composition over inheritance:** React favors passing components/JSX as props (`children`, slots) rather than class inheritance.

**Prop drilling:** passing props through many intermediate components that don't use them, only to reach a deep descendant.

```mermaid
graph TD
    App["App: user"] -->|user| Layout
    Layout -->|user| Sidebar
    Sidebar -->|user| Profile
    Profile -->|user| Avatar["Avatar (only one that needs user)"]
    style Layout fill:#fdd
    style Sidebar fill:#fdd
    style Profile fill:#fdd
```

**Why it hurts:** tight coupling, noisy APIs, every intermediate component re-renders when the prop changes, hard refactors.

**Solutions (in order of preference):**
1. **Composition** (`children` / slot props): often eliminates drilling with zero libraries.
2. **State colocation:** move state closer to where it's used.
3. **Context** (Ch. 3) for truly global/slow-changing data (theme, auth, locale).
4. **State libraries** (Redux Toolkit, Zustand; Ch. 6) for complex shared client state.

### 2️⃣ Code Implementation

#### A. Props basics (React 19: destructure, defaults, `ref` is a prop)

```jsx
// Button.jsx
export default function Button({
  variant = "primary",
  disabled = false,
  onClick,
  ref,                 // React 19: ref is just a prop (no forwardRef)
  children,
  ...rest              // forward unknown props (aria-*, data-*, id...)
}) {
  return (
    <button
      ref={ref}
      className={`btn btn-${variant}`}
      disabled={disabled}
      onClick={onClick}
      {...rest}
    >
      {children}
    </button>
  );
}
```

#### B. ❌ Prop drilling vs ✅ Composition fix

```jsx
// ❌ DRILLING: Layout & Sidebar don't care about `user`
function App() {
  const user = { name: "Ada", avatar: "/ada.png" };
  return <Layout user={user} />;
}
function Layout({ user }) { return <Sidebar user={user} />; }
function Sidebar({ user }) { return <Avatar user={user} />; }
function Avatar({ user }) { return <img src={user.avatar} alt={user.name} />; }
```

```jsx
// ✅ COMPOSITION: App builds the deep element and passes it down as children/slot
function App() {
  const user = { name: "Ada", avatar: "/ada.png" };
  return (
    <Layout sidebar={<Sidebar><Avatar user={user} /></Sidebar>} />
  );
}
function Layout({ sidebar }) {
  return <div className="layout">{sidebar}<main>...</main></div>;
}
function Sidebar({ children }) {
  return <aside>{children}</aside>;
}
function Avatar({ user }) {
  return <img src={user.avatar} alt={user.name} />;
}
```

#### C. Child → Parent communication via callback props

```jsx
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li>
      <input
        type="checkbox"
        checked={todo.done}
        onChange={() => onToggle(todo.id)}
      />
      <span>{todo.text}</span>
      <button onClick={() => onDelete(todo.id)}>✕</button>
    </li>
  );
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- Default values in destructuring (`variant = "primary"`) are applied when the prop is `undefined`. (`defaultProps` is **removed for function components in React 19**.)
- `ref` is destructured like any other prop (React 19). Previously you'd wrap with `forwardRef`.
- `...rest` forwards arbitrary props; place it **after** explicit ones so callers can't accidentally override critical ones, or before if you *want* them to be overridable. Order matters.
- `children` is a special prop: whatever sits between opening and closing tags.

**B:**
- In the "fixed" version, `<Avatar user={user} />` is **created in `App`**, where `user` lives. `Layout` and `Sidebar` just render slots/children, so they never see `user`. This is *inversion of control*.
- Bonus: if `user` changes, only `App` re-renders and creates new elements; `Layout` receiving a new `sidebar` element still re-renders, but its **signature stays stable** and unrelated props don't cascade.

**C:**
- `TodoItem` is **controlled by data** (`todo`) and communicates upward only via `onToggle`/`onDelete`: the **one-way data flow** contract (see 1.5).
- Arrow functions wrap the callback to pass the `id` argument (`onChange={() => onToggle(todo.id)}`), and *not* `onChange={onToggle(todo.id)}` (which would call immediately during render!).

### 4️⃣ Performance & Optimizations

- **Default behavior:** when a parent re-renders, **all children re-render** regardless of whether props changed. Fix with `React.memo` + stable prop references (Ch. 4).
- **`children` trick:** a component receiving `children` as a prop doesn't re-render those children when its *own* state changes, because the `children` elements were created by the parent and keep the same reference.

  ```jsx
  function MouseTracker({ children }) {
    const [pos, setPos] = useState({ x: 0, y: 0 });
    return <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children /* NOT re-rendered by pos changes */}
    </div>;
  }
  ```
- **Don't copy props into state** (`useState(props.value)`) unless you intentionally want an initial-value-only semantics. It goes stale (a top-3 React bug).
- **Over-spreading props** (`{...props}`) defeats memoization and obscures what a component needs.
- **Large object props:** pass only the fields needed (primitives compare cheaply), not a whole object that changes identity frequently.
- **Prop validation:** use **TypeScript** (PropTypes are removed in React 19's runtime checks).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is prop drilling and how do you solve it?"
> **Ideal:** Passing props through intermediate components that don't use them. Solve in escalating order: **(1)** component composition (children/slots), **(2)** colocate state, **(3)** Context for low-frequency global data, **(4)** external store (Redux Toolkit/Zustand) with selectors for high-frequency shared state. Mention Context's downside: *every consumer re-renders when the value changes* (Ch. 3).

> [!question] Q2: "Can a child modify props? How does a child update parent data?"
> **Ideal:** No. Props are read-only; mutating them breaks purity and one-way flow. The parent passes **callback props** (`onChange`, `onToggle`), the child calls them, the parent updates its own state, and new props flow back down.

> [!question] Q3: "Why does my child re-render even though its props didn't change?"
> **Ideal:** By default React re-renders all descendants of a re-rendered component; it doesn't compare props unless wrapped in `React.memo`. Also, inline objects/functions are new references each render, so even `memo` would fail without `useMemo`/`useCallback` (or the React Compiler).

> [!example] Q4 (Coding): "Build a reusable `Modal` that accepts a title, body and footer without prop-drilling."
> Use slots: `<Modal title="..." footer={<Actions />}>{body}</Modal>`. Explain why this beats a config object of booleans (`showFooter`, `showClose`...) and mention **compound components** (Ch. 6) as the next evolution.

---

## 1.4 State & `useState` vs Regular Variables

### 1️⃣ Core Theory

**State** is **memory that belongs to a component instance** and persists between renders; changing it **triggers a re-render**.

**Why can't a regular variable work?**

1. **No persistence.** A component is a function re-invoked on every render. A local `let count = 0` is **re-created** each call.
2. **No re-render.** Mutating a local variable doesn't notify React, so the UI never updates.

**How `useState` works under the hood:**
- React stores state on the **Fiber node**, in a linked list of **hook objects** (`memoizedState`). Each `useState()` call consumes the *next* node in that list.
- ➡️ **This is why hooks must be called in the same order** every render (no conditionals/loops).
- `setState(next)` **enqueues an update** on that hook and schedules a render. React then re-calls your component, and `useState` returns the **new snapshot**.

**State as a snapshot:** Each render is a frame with its *own* constant values of `state`, `props`, and event handlers (closures). `setCount(count + 1)` does **not** change `count` in the currently running function; it *requests* a new render.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Event Handler
    participant R as React
    participant C as Component fn
    U->>H: click
    H->>R: setCount(1)  (enqueue)
    Note over H: count is STILL 0 in this closure
    R->>C: re-render
    C-->>R: JSX using count = 1
    R->>R: diff + commit
```

**Other rules:**
- Bailout: if `Object.is(newState, oldState)` → React skips rendering children (mostly).
- **Lazy initialization:** `useState(() => expensive())` runs initializer only on mount.
- Local to **instance**: two `<Counter />` have independent state. State is tied to **position in the tree** (see diffing).

### 2️⃣ Code Implementation

#### A. The classic bug: regular variable

```jsx
function BrokenCounter() {
  let count = 0;                       // ❌ reset on every render, never triggers one
  return <button onClick={() => { count++; console.log(count); }}>
    Clicked {count}
  </button>;
}
```

#### B. Correct, with functional updates and lazy init

```jsx
import { useState } from "react";

function readFromStorage() {
  console.log("expensive read");
  return Number(localStorage.getItem("count") ?? 0);
}

export default function Counter() {
  const [count, setCount] = useState(readFromStorage); // pass FUNCTION, not call

  const addThreeWrong = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);          // all use the SAME snapshot => +1 total
  };

  const addThree = () => {
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);       // queue of updater fns => +3 total
  };

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={addThreeWrong}>+3 (buggy)</button>
      <button onClick={addThree}>+3 (correct)</button>
    </>
  );
}
```

#### C. Object & array state (never mutate)

```jsx
function Profile() {
  const [user, setUser] = useState({ name: "Ada", address: { city: "London" } });
  const [tags, setTags] = useState(["react"]);

  const rename = (name) => setUser((u) => ({ ...u, name }));
  const moveCity = (city) =>
    setUser((u) => ({ ...u, address: { ...u.address, city } }));

  const addTag = (t) => setTags((prev) => [...prev, t]);
  const removeTag = (t) => setTags((prev) => prev.filter((x) => x !== t));

  /* render ... */
}
```

#### D. Mini `useState` (the interview classic)

```js
// Simplified model of how hooks work: array of slots + a cursor
let hooks = [];
let cursor = 0;

export function useState(initial) {
  const i = cursor;
  hooks[i] ??= typeof initial === "function" ? initial() : initial;

  const setState = (next) => {
    const value = typeof next === "function" ? next(hooks[i]) : next;
    if (Object.is(value, hooks[i])) return; // bailout
    hooks[i] = value;
    rerender();
  };

  cursor++;
  return [hooks[i], setState];
}

function rerender() {
  cursor = 0;            // reset before each render
  render(<App />);
}
```

### 3️⃣ Detailed Walkthrough

**A:** `count` is a new `0` each call; `count++` mutates a local that's thrown away, and React is never told anything changed.

**B:**
- `useState(readFromStorage)` passes the **function reference** → called once on mount. `useState(readFromStorage())` would call it **every render** (result ignored after the first).
- `addThreeWrong`: inside this render, `count` is a constant (say `0`). So it enqueues `set(1)` three times → result `1`.
- `addThree`: updater function `c => c + 1` receives the **latest queued value**, so React chains `0→1→2→3`. Use updater form **whenever new state depends on previous state**.
- Both handlers' updates are **batched** into one re-render (React 18+ batches everywhere: events, timeouts, promises). Deep dive in Ch. 2.

**C:**
- Spread creates a *new* object at each level that changed; untouched branches keep references (**structural sharing**).
- `filter`, `map`, `[...arr]`, `toSorted()`, `toSpliced()`, `with()` return new arrays. Avoid `push`, `splice`, `sort`, `reverse` on state.

**D:**
- `hooks[]` + `cursor` models the Fiber's linked list. Each call takes the *next slot*, which is why **call order must not change**.
- `Object.is` bailout mirrors React. `cursor = 0` before each render re-aligns call order.

### 4️⃣ Performance & Optimizations

- **Lazy initializer** for expensive computations (parsing, storage reads, large array creation).
- **Don't store derived data in state.** `fullName = first + " " + last` should be computed during render; storing it creates sync bugs and extra renders.
- **Keep state minimal & colocated.** State high in the tree re-renders more components. Lift only as high as needed.
- **Split unrelated state** into multiple `useState`s (or `useReducer` for coupled state: Ch. 3).
- **Avoid state for values that don't affect rendering** (timers IDs, previous values, DOM nodes) → `useRef` (Ch. 2).
- **Setting same value** (`Object.is` equal) bails out; but `setUser({...user})` always re-renders (new reference).
- **Stale closures:** async callbacks capture the snapshot from the render that created them:

  ```jsx
  // After 3s alerts the count from the render when clicked, not the latest
  <button onClick={() => setTimeout(() => alert(count), 3000)}>Show</button>
  ```
  Fix with updater functions or `useRef` for latest value.
- **Big nested state:** deep spreads are error-prone → normalize state, or use **Immer** (`useImmer`) for ergonomic immutable updates.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Why can't I use a normal variable instead of state?"
> **Ideal:** Two reasons: variables declared in the component function are **re-initialized on each render** (no persistence), and mutating them **doesn't notify React** (no re-render). State is stored on the Fiber and its setter schedules a re-render.

> [!question] Q2: "After `setCount(count + 1)` I log `count` and get the old value. Why?"
> **Ideal:** State updates are **asynchronous snapshots**. `count` is a constant in the closure of the current render; `setCount` only schedules the next render, where `count` will have the new value. Use the updater form for sequential updates and `useEffect` (or compute the value in a variable) if you need the new value.

> [!question] Q3: "Why must hooks be called unconditionally and in the same order?"
> **Ideal:** React tracks hooks by **call order** in a per-Fiber linked list, with no names or keys. Skipping a hook shifts every subsequent hook onto the wrong state slot. Hence the Rules of Hooks (top-level only, React functions only).

> [!example] Q4 (Coding): "Implement `useState` without React." → §1.4-D.
> Follow-ups: *"How would you support multiple components?"* → hooks array **per component instance (Fiber)**. *"How would `useEffect` fit?"* → store `{deps, cleanup}` in slots and compare deps after render.

> [!example] Q5 (Coding): "Click this button 3 times fast: what does `setCount(count+1)` ×3 vs functional produce?" → See §1.4-B (1 vs 3).

---

## 1.5 One-Way Data Binding & Immutability

### 1️⃣ Core Theory

#### One-way (unidirectional) data flow
Data flows **down** (parent → child via props); events flow **up** (child → parent via callbacks).

```mermaid
flowchart TB
    subgraph Parent
      S["state"]
    end
    subgraph Child
      V["UI"]
    end
    S -- "props (data down)" --> V
    V -- "callback (events up)" --> S
```

**Why:** Predictability and debuggability. For any piece of data, there's exactly **one owner** (single source of truth). You can trace where a value came from and who can change it. Two-way binding (Angular 1 `ng-model`) creates cascades of implicit updates that are hard to reason about.

**Controlled components:** React owns the form value (`value` + `onChange`), so UI always reflects state. (`useState` ↔ `<input>`: "two-way feel, one-way mechanics.")

**Lifting state up:** when two siblings need the same data, move state to their closest common ancestor and pass it down.

#### Immutability
**Never mutate state or props in place; create a new copy with the changes.**

**Why React demands it:**
1. **Change detection by reference.** React (and `memo`, `useMemo`, `useEffect` deps, Redux selectors) uses `Object.is`/shallow equality. Mutated object = **same reference** = React thinks nothing changed → **no re-render**, stale UI.
2. **Predictability/time travel.** Old snapshots remain valid (undo/redo, devtools).
3. **Concurrent rendering safety.** Render may be paused/replayed; mutated shared data would produce torn/inconsistent UI.
4. **Cheap comparisons.** Comparing a reference is O(1) vs deep equality O(n).

**Structural sharing:** when updating immutably you copy only the *path* to the change; unchanged subtrees keep their references and are therefore cheap to skip.

```mermaid
graph TD
    subgraph Before
      A1["root"] --> B1["users[]"]
      A1 --> C1["settings"]
      B1 --> U1["user#1"]
      B1 --> U2["user#2"]
    end
    subgraph After_update_user2
      A2["root (new)"] --> B2["users[] (new)"]
      A2 --> C1
      B2 --> U1
      B2 --> U2n["user#2 (new)"]
    end
```
`settings` and `user#1` are **shared** → their consumers skip re-rendering.

### 2️⃣ Code Implementation

#### A. ❌ Mutation bug vs ✅ immutable update

```jsx
import { useState } from "react";

function BrokenList() {
  const [items, setItems] = useState([{ id: 1, done: false }]);

  const toggleBad = (id) => {
    const item = items.find((i) => i.id === id);
    item.done = !item.done;     // ❌ mutates existing object
    setItems(items);            // ❌ same array reference => bail out, no re-render
  };

  const toggleGood = (id) =>
    setItems((prev) =>
      prev.map((i) => (i.id === id ? { ...i, done: !i.done } : i))
    );
  /* ... */
}
```

#### B. One-way flow with lifted state + controlled input

```jsx
import { useState } from "react";

export default function SearchableList({ items }) {
  const [query, setQuery] = useState("");                       // single source of truth

  const visible = items.filter((i) =>                           // derived, not stored
    i.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <>
      <SearchBox value={query} onChange={setQuery} />           {/* data down, events up */}
      <ResultList items={visible} />
    </>
  );
}

function SearchBox({ value, onChange }) {
  return (
    <input
      value={value}                                  // controlled
      onChange={(e) => onChange(e.target.value)}
      placeholder="Search..."
    />
  );
}

function ResultList({ items }) {
  return <ul>{items.map((i) => <li key={i.id}>{i.name}</li>)}</ul>;
}
```

#### C. Immutable patterns cheat-sheet

```js
// Arrays
const add      = [...arr, item];
const prepend  = [item, ...arr];
const remove   = arr.filter((x) => x.id !== id);
const update   = arr.map((x) => (x.id === id ? { ...x, ...patch } : x));
const insertAt = arr.toSpliced(i, 0, item);        // ES2023
const sorted   = arr.toSorted((a, b) => a - b);    // non-mutating sort
const replace  = arr.with(i, newValue);            // ES2023

// Objects
const merged   = { ...obj, key: value };
const nested   = { ...obj, a: { ...obj.a, b: value } };
const omit     = (({ secret, ...rest }) => rest)(obj);

// Deep clone (rarely needed; costly)
const clone    = structuredClone(obj);
```

#### D. Same update with Immer (production favorite)

```jsx
import { useImmer } from "use-immer";

const [state, update] = useImmer({ user: { address: { city: "London" } } });
update((draft) => { draft.user.address.city = "Paris"; });  // "mutating" a draft; immutable result
```

### 3️⃣ Detailed Walkthrough

**A:**
- `toggleBad`: `find()` returns a reference to the **same object in state**; assigning `.done` mutates it. `setItems(items)` passes the **identical array reference**, so `Object.is(prev, next)` → `true` → React bails out. UI doesn't update (or updates inconsistently if something else triggers a render).
- `toggleGood`: `map` returns a **new array**; only the matching item is **replaced with a new object** (`{...i, done: !i.done}`), others keep identity → memoized rows for other items skip re-rendering.

**B:**
- `query` is **owned by** `SearchableList`. `SearchBox` receives `value` and `onChange` only: it holds no state, making it a pure *controlled* component.
- `visible` is **derived** during render (no `useState` for it). Storing it would require syncing in effects: the classic anti-pattern.
- Typing → `onChange` → `setQuery` → re-render → new `visible` → `ResultList` gets new props. Clear loop: **event up, data down**.

**C:** A reference for common update shapes. Note `toSorted`/`toSpliced`/`with` return copies (Node 20+/modern browsers).

**D:** Immer wraps state in a **Proxy draft**, records mutations, and produces a new immutable object with **structural sharing**. Great for deeply nested state.

### 4️⃣ Performance & Optimizations

- **Shallow copies are O(size of that level)**, not O(whole tree), thanks to structural sharing. Don't `JSON.parse(JSON.stringify())` or `structuredClone` entire state on every update (O(n), loses references → defeats memo).
- **Copying huge arrays on every keystroke** (e.g., 100k items) is costly → consider normalization (`{byId, allIds}`), **Immer**, virtualization (Ch. 4), or moving high-frequency state to refs / external stores.
- **Frozen objects in dev:** `Object.freeze` helps catch mutation early; Redux Toolkit does this automatically (Immer auto-freezes).
- **Mutation inside `useEffect` deps** is invisible: `[obj]` won't fire if `obj` was mutated.
- **Don't mutate in render** even for local temp arrays derived from props:

  ```jsx
  const sorted = items.sort(...)         // ❌ mutates props/state!
  const sorted = items.toSorted(...)     // ✅
  ```
- **Derived state over synced state:** fewer sources of truth → fewer bugs, fewer renders.
- **Avoid two-way sync:** `useEffect(() => setB(f(a)), [a])` causes an extra render pass; compute `f(a)` directly.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What does 'one-way data flow' mean in React, and why is it beneficial?"
> **Ideal:** Data moves from parent to child via props; children request changes through callbacks, so state has a **single owner**. Benefits: predictability, easy debugging (trace changes to one place), simpler mental model, and enables optimizations (reference checks). Contrast with two-way binding in Angular 1 / Vue's `v-model` (which is sugar over prop + event).

> [!question] Q2: "Why is mutating state directly a bug in React?"
> **Ideal:** React detects change by **reference equality** (`Object.is`). Mutating keeps the reference, so React bails out / memoized children skip updates → stale UI. It also breaks concurrent rendering, time-travel debugging and purity guarantees. Always create new objects/arrays with spread, `map`, `filter`, `toSorted`, or Immer.

> [!question] Q3: "How do you update a deeply nested value immutably? What's structural sharing?"
> **Ideal:** Copy each object **along the path** to the changed key; reuse all untouched branches. This gives O(depth) copying and preserves references for unchanged subtrees so memoized components skip re-rendering. Immer automates it.

> [!example] Q4 (Coding): "Implement `updateIn(obj, path, value)` immutably."
> ```js
> function updateIn(obj, [key, ...rest], value) {
>   if (rest.length === 0) {
>     return Array.isArray(obj)
>       ? obj.map((v, i) => (i === key ? value : v))
>       : { ...obj, [key]: value };
>   }
>   const child = updateIn(obj[key], rest, value);
>   return Array.isArray(obj)
>     ? obj.map((v, i) => (i === key ? child : v))
>     : { ...obj, [key]: child };
> }
> // updateIn({a:{b:[1,2]}}, ["a","b",1], 99) => {a:{b:[1,99]}}
> ```
> **Talk track:** recursion on the path, copy only at each level, preserve siblings (structural sharing), handle arrays vs objects, mention Immer and `structuredClone` trade-offs.

> [!example] Q5 (Coding): "This checkbox list doesn't update when I click. Why?" (Show §1.5-A `toggleBad`.)
> **Ideal:** Spot mutation + same-reference `setItems`. Fix with `map` + spread inside the functional updater.

---

## 🧾 Chapter 1 Cheat-Sheet

| Concept | One-liner |
|---|---|
| **UI = f(state)** | Describe the UI per state; React computes the DOM changes |
| **VDOM** | Plain-object tree describing UI; enables diffing & multi-platform rendering |
| **Fiber** | Interruptible unit-of-work tree; enables concurrency, priorities, double buffering |
| **Render vs Commit** | Render = pure, interruptible calc; Commit = synchronous DOM mutation |
| **Diff heuristics** | Different type → remount; same type → update; `key` → identity |
| **JSX** | Sugar for `jsx(type, props, key)`; returns an element object |
| **Props** | Read-only inputs; changes go through callbacks |
| **Prop drilling fixes** | Composition → colocation → Context → store |
| **State** | Per-instance memory on the Fiber; setter schedules re-render |
| **Snapshot rule** | State is constant within a render; use updater fn for sequential updates |
| **Hooks order** | Linked list by call order → no conditionals |
| **One-way flow** | Data down, events up; single source of truth |
| **Immutability** | New reference = change signal; structural sharing keeps it cheap |

### 🎯 Chapter 1 Rapid-Fire Practice

1. Draw the render → commit pipeline and mark which parts are interruptible.
2. Explain why `<div>` → `<section>` resets state but `<A label="x"/>` → `<A label="y"/>` doesn't.
3. Convert `<Card title="Hi">text</Card>` to `jsx()` output by hand.
4. Why does `setCount(count + 1)` ×3 add only 1? Fix it.
5. Rewrite a prop-drilled tree using only composition.
6. Implement `useState` with a hooks array, then add `useEffect` (deps compare).
7. Find the bug: `const [list, setList] = useState([]); list.push(x); setList(list);`
8. Why can `key={index}` corrupt input values in a reorderable list?

---


---

# Chapter 2 The Hook Ecosystem Part 1 - Basics

> [!info] Chapter goal
> Replace the "lifecycle methods" mindset with the **synchronization mindset**. Interviewers at top companies probe `useEffect` harder than any other hook, because most production bugs (stale closures, infinite loops, race conditions, leaks) live there.

---

## 2.1 Component Lifecycle Mapped to Hooks

### 1️⃣ Core Theory

Every component instance goes through three stages:

| Stage | Meaning | Class component | Hooks equivalent |
|---|---|---|---|
| **Mounting** | First render + DOM insertion | `constructor`, `componentDidMount` | `useState` initializer, `useEffect(fn, [])` |
| **Updating** | Re-render due to state/props/context change | `componentDidUpdate`, `shouldComponentUpdate` | re-run of body; `useEffect(fn, [deps])`; `React.memo` |
| **Unmounting** | Removed from tree | `componentWillUnmount` | cleanup function returned from `useEffect` |

```mermaid
flowchart TD
    subgraph Render["Render Phase (pure, may be paused)"]
      R1["Call component fn"] --> R2["useState / useReducer / useMemo run"]
    end
    subgraph Commit["Commit Phase (sync)"]
      C1["DOM mutations applied"] --> C2["Refs attached"]
      C2 --> C3["useLayoutEffect cleanup + setup"]
    end
    P["Browser paints"] --> E1["useEffect cleanup of previous render"]
    E1 --> E2["useEffect setup of this render"]
    R2 --> C1
    C3 --> P
```

> [!important] The mental-model shift
> Hooks are **not** lifecycle events. `useEffect` asks: *"After rendering with these values, what must be **synchronized** with the outside world (network, DOM APIs, subscriptions, timers)?"* The dependency array lists the **reactive values** that synchronization reads. Lifecycle (mount/unmount) is merely a *consequence* of the deps never changing / the component going away.

**Order of execution on update** (a common interview trivia):
1. Component function runs (render).
2. DOM updated (commit).
3. `useLayoutEffect` cleanups, then setups (sync, before paint).
4. Browser paints.
5. `useEffect` **cleanup of the previous render's effect**, then **setup of the new one** (only for effects whose deps changed).

On unmount: all cleanups run.

### 2️⃣ Code Implementation

```jsx
import { useState, useEffect } from "react";

export default function LifecycleLogger({ id }) {
  const [count, setCount] = useState(() => {
    console.log("1. state initializer (mount only)");
    return 0;
  });

  console.log("2. render body, count =", count);

  // MOUNT + UNMOUNT only
  useEffect(() => {
    console.log("3. mounted");
    return () => console.log("5. unmounted");
  }, []);

  // MOUNT + whenever `id` changes
  useEffect(() => {
    console.log("4. sync with id:", id);
    return () => console.log("4b. cleanup for old id:", id);
  }, [id]);

  // EVERY render (no deps array): rare, usually a smell
  useEffect(() => {
    console.log("every render");
  });

  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

### 3️⃣ Detailed Walkthrough

- **State initializer** logs once: it runs during the *first render only*.
- **Render body** logs on every render: proves the function is simply re-invoked.
- `useEffect(..., [])`: setup runs after first commit; cleanup runs only on unmount.
- `useEffect(..., [id])`: when `id` changes, React first runs the **old** cleanup (closure captured old `id`, so `4b` prints the old id) and then the new setup with the new id.
- No-deps effect runs after **every** commit.
- **StrictMode (dev):** React deliberately does *mount → unmount → mount* once to verify your effects are resilient to being torn down and re-created. In the console you'll see logs twice. That's a feature: it exposes missing cleanups.

### 4️⃣ Performance & Optimizations

- **Effects run after paint**, so they don't block rendering, but expensive effect work still blocks the next frame; chunk or defer it.
- **Don't use effects for things that aren't synchronization**: deriving data (compute in render), responding to events (do it in the handler), resetting state when a prop changes (use `key`).
- **Preserve resilience:** write each effect so it works if cleanup→setup runs at any time. That also makes it ready for **Offscreen/Activity** (hidden UI whose effects are unmounted but state preserved) and fast refresh.
- **Remount vs update:** changing `key` forces unmount+mount (full lifecycle), a cleaner reset than effect-based hacks.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Map class lifecycle methods to hooks. Is the mapping accurate?"
> **Ideal:** `componentDidMount` ≈ `useEffect(fn, [])`, `componentDidUpdate` ≈ `useEffect(fn, [deps])`, `componentWillUnmount` ≈ cleanup. But it's a *lossy* mapping: effects capture **values from each render** and are about **synchronization**, not timing. An effect with deps `[id]` handles mount *and* updates *and* cleanup of the old value with one description.

> [!question] Q2: "In what order do render, layout effects, and passive effects run?"
> **Ideal:** Render → commit DOM → `useLayoutEffect` (sync, pre-paint) → paint → `useEffect`. On update, **cleanup of the previous effect runs before the new setup**; children's effects run before parents'.

> [!question] Q3: "Why does my effect run twice in development?"
> **Ideal:** StrictMode re-mounts every component once to surface effects lacking cleanup. Fix the effect (add cleanup/abort), don't remove StrictMode. Production runs once.

---

## 2.2 `useState`: Batching & Functional Updates

### 1️⃣ Core Theory

(Chapter 1 covered what state is. Here: **how updates are processed**.)

**Batching:** React groups multiple `setState` calls in the same tick into **one re-render**. Since **React 18 batching is automatic everywhere**: event handlers, `setTimeout`, promises, native event handlers. (React 17 only batched inside React event handlers.)

**Why:** Avoid wasted intermediate renders and inconsistent intermediate UI (e.g., `loading=false` while `data` not yet set).

**How it works:** `setX(v)` pushes an update object onto the hook's **queue** and schedules a render (via lane → scheduler microtask/macrotask). During the next render, React **processes the queue in order**, folding updates into the final state:

```mermaid
flowchart LR
    S0["state = 0"] --> U1["setCount(c => c+1)"] --> U2["setCount(c => c+1)"] --> U3["setCount(5)"] --> U4["setCount(c => c*2)"] --> S1["state = 10"]
```

- **Value updates** (`setCount(5)`) replace the state.
- **Functional updates** (`setCount(c => c+1)`) receive the *latest queued* state → required when next state depends on previous.
- Updater functions must be **pure** (StrictMode calls them twice).

**`flushSync`** (from `react-dom`) opts out of batching to force a synchronous DOM update. Rare (e.g., scroll to a just-added item).

### 2️⃣ Code Implementation

```jsx
import { useState } from "react";
import { flushSync } from "react-dom";

export default function BatchingDemo() {
  const [count, setCount] = useState(0);
  const [flag, setFlag] = useState(false);
  const [log, setLog] = useState([]);

  console.log("render", { count, flag });   // observe # of renders

  function handleBatched() {
    setCount((c) => c + 1);
    setFlag((f) => !f);
    // => ONE render, even though two setters
  }

  function handleAsync() {
    setTimeout(() => {
      setCount((c) => c + 1);
      setFlag((f) => !f);
      // React 18+: STILL one render
    }, 0);
  }

  function handleFlush() {
    flushSync(() => setCount((c) => c + 1)); // render #1 now
    flushSync(() => setFlag((f) => !f));     // render #2 now
  }

  // Queue semantic puzzle: what is the result?
  function puzzle() {
    setCount(count + 5);          // value: set to (0+5) => 5
    setCount((c) => c + 1);       // 5 + 1 => 6
    setCount(42);                 // => 42
    setCount((c) => c * 2);       // => 84
  }

  return (
    <>
      <p>{count} / {String(flag)}</p>
      <button onClick={handleBatched}>Batched</button>
      <button onClick={handleAsync}>Async (still batched)</button>
      <button onClick={handleFlush}>flushSync (2 renders)</button>
      <button onClick={puzzle}>Puzzle → 84</button>
    </>
  );
}
```

### 3️⃣ Detailed Walkthrough

- `handleBatched`: both setters enqueue updates; render happens once after the handler returns → one `render` log.
- `handleAsync`: pre-React 18 this gave two renders; now one. Mention this in interviews to show version awareness.
- `handleFlush`: `flushSync` commits synchronously, so two renders. It's an escape hatch: it hurts performance.
- `puzzle`: shows queue folding. Walk through left-to-right: `5 → 6 → 42 → 84`.
- Remember: the logged `count` inside any handler is the **render snapshot**, not the queued result.

### 4️⃣ Performance & Optimizations

- **Don't fight batching.** Calling many setters in one handler is fine.
- **Related values that change together** → single state object or `useReducer` to guarantee atomic consistency.
- **Transitions:** wrap non-urgent updates in `startTransition` / `useTransition` so urgent updates (typing) aren't blocked:

  ```jsx
  const [isPending, startTransition] = useTransition();
  startTransition(() => setFilteredResults(expensiveFilter(query)));
  ```
- **Bailout:** `setX(sameValue)` (per `Object.is`) may skip the render. React may still call your component once more before bailing; don't rely on it for logic.
- **Updater functions with side effects** → bugs (double invoked in StrictMode).
- **Avoid setting state during render** except the supported "adjust state when a prop changes" pattern (guarded by a condition), which React handles by re-rendering immediately without committing:

  ```jsx
  if (prevId !== id) { setPrevId(id); setSelection(null); }
  ```

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is batching? What changed in React 18?"
> **Ideal:** Grouping multiple state updates into a single render. React 17 batched only inside React event handlers; React 18's `createRoot` batches **automatically everywhere** (timeouts, promises, native handlers). Opt out with `flushSync`.

> [!question] Q2: "When do you need the functional update form?"
> **Ideal:** Whenever new state derives from previous state *and* multiple updates may be queued or the update occurs in an async/stale closure (timers, intervals, event listeners). The updater receives the freshest queued value rather than the render snapshot.

> [!example] Q3 (Coding): "Why does this counter only increment once per second tick, and how to fix?"
> ```jsx
> useEffect(() => {
>   const id = setInterval(() => setCount(count + 1), 1000); // stale: count is 0 forever
>   return () => clearInterval(id);
> }, []);
> ```
> **Fix:** `setCount((c) => c + 1)` and keep `[]` deps. The effect doesn't need to *read* `count` at all.

---

## 2.3 `useEffect`: Dependencies, Cleanup, Loops & Synchronization

### 1️⃣ Core Theory

**What:** A hook to **synchronize a component with an external system** after render (network, subscriptions, timers, `window`/`document` APIs, third-party widgets, analytics).

**Signature:** `useEffect(setup, deps?)` where `setup` may return a `cleanup` function.

**Dependency array semantics:**

| Deps | Runs setup when | Typical use |
|---|---|---|
| omitted | After **every** render | rare |
| `[]` | After mount only (cleanup on unmount) | one-time subscriptions |
| `[a, b]` | Mount and whenever `a` or `b` changed (`Object.is`) | sync with reactive values |

> [!important] The dependency rule
> **Every reactive value (props, state, anything derived from them, including functions defined in the component) that the effect reads must be in the deps array.** Don't "lie" to the linter. If adding a dependency causes bad behavior, change the *code* (move value inside the effect, use functional updates, `useRef`, or `useEffectEvent`) rather than suppress the rule.

**Why cleanup:** Each effect run may create a resource (listener, connection, timer, request). Cleanup runs **before the next run** and **on unmount**, so resources never accumulate.

**Mental model: "synchronization, not lifecycle".** Think: *"Given the current `roomId`, keep a connection open to that room."* React handles: connect(new room) → (change) → disconnect(old room) → connect(new room).

**You might not need an effect.** Avoid effects for:
- Transforming data for rendering → compute during render (`useMemo` if truly expensive).
- Handling user events → do it in the event handler.
- Resetting state on prop change → `key`.
- Notifying parent of state change → call parent callback in the handler.
- Fetching data → prefer a data library (TanStack Query / SWR) or framework loaders / RSC / `use()` (Ch. 5, 7). If you do write it manually, handle races.

**`useEffectEvent` (stable in React 19.2):** extracts non-reactive "event" logic out of an effect so it always sees the latest props/state **without** being a dependency.

### 2️⃣ Code Implementation

#### A. Subscription with cleanup

```jsx
import { useState, useEffect } from "react";

export function useWindowWidth() {
  const [width, setWidth] = useState(() => window.innerWidth);

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize); // cleanup
  }, []); // reads no reactive values => []

  return width;
}
```

#### B. Data fetching: race conditions + abort

```jsx
import { useState, useEffect } from "react";

export default function UserProfile({ userId }) {
  const [state, setState] = useState({ status: "idle", data: null, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading", data: null, error: null });

    (async () => {
      try {
        const res = await fetch(`/api/users/${userId}`, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        setState({ status: "success", data, error: null });
      } catch (err) {
        if (err.name === "AbortError") return;           // expected on cleanup
        setState({ status: "error", data: null, error: err });
      }
    })();

    return () => controller.abort();                      // cancel stale request
  }, [userId]);

  if (state.status === "loading") return <p>Loading…</p>;
  if (state.status === "error") return <p role="alert">{state.error.message}</p>;
  return <h1>{state.data?.name}</h1>;
}
```

#### C. Infinite loop gallery (and fixes)

```jsx
// ❌ LOOP 1: set state in effect with no deps
useEffect(() => { setCount(count + 1); });

// ❌ LOOP 2: new object/array/function in deps every render
const options = { page };                           // new reference each render
useEffect(() => { fetchData(options); }, [options]); // runs every render => if it sets state => loop

// ✅ FIX: depend on primitives, or move object creation inside the effect
useEffect(() => { fetchData({ page }); }, [page]);

// ❌ LOOP 3: setting state that is also a dependency
useEffect(() => { setItems([...items, x]); }, [items]);
// ✅ FIX: functional update + remove dependency
useEffect(() => { setItems((prev) => [...prev, x]); }, [x]);
```

#### D. `useEffectEvent`: latest value without re-subscribing

```jsx
import { useEffect, useEffectEvent } from "react";

function ChatRoom({ roomId, theme }) {
  // Event: always reads latest `theme`, but is NOT a dependency
  const onConnected = useEffectEvent(() => {
    showToast("Connected!", theme);
  });

  useEffect(() => {
    const conn = createConnection(roomId);
    conn.on("connected", onConnected);
    conn.connect();
    return () => conn.disconnect();
  }, [roomId]);   // reconnect only when the ROOM changes, not the theme
}
```

#### E. Debounced search effect with timer cleanup

```jsx
useEffect(() => {
  const id = setTimeout(() => runSearch(query), 300);
  return () => clearTimeout(id);       // each keystroke cancels the previous timer
}, [query]);
```

### 3️⃣ Detailed Walkthrough

**A:**
- State initialized lazily from `window.innerWidth` (works in browser; guard on SSR).
- The handler is defined **inside** the effect so it's not an external dependency; `setWidth` is stable (React guarantees), hence `[]` is truthful.
- Cleanup removes **the same function reference** it added → no listener leak.

**B:**
- **Race condition:** if `userId` changes 1→2 quickly and response 1 arrives after response 2, naive code would show user 1's data for user 2. `controller.abort()` in cleanup cancels the in-flight request for the old `userId`.
- `AbortError` is swallowed because it's an intentional cancel; otherwise you'd set error state after unmount.
- Alternative pattern: `let ignore = false; ... if (!ignore) setState(...); return () => { ignore = true }`.
- Note: StrictMode will run setup→cleanup→setup; the first request is aborted; the second completes. That's the dev-only check working.

**C:**
- Loop 1: effect runs after every render; the setter triggers another render → forever.
- Loop 2: `{ page }` creates a **new reference every render**, so `Object.is` says changed. Depend on **primitive values**.
- Loop 3: effect changes what it depends on. Use **updater function** so it needn't read `items`.

**D:**
- `useEffectEvent` returns a stable function that reads latest props/state when *called* from inside the effect. It must **only be called from effects** (not passed to children or other hooks as deps). The linter knows it's non-reactive.

**E:** Classic debounce with cleanup: effect re-runs on each `query` change; the cleanup of the previous run clears the pending timer, so only the last keystroke within 300 ms fires.

### 4️⃣ Performance & Optimizations

- **Memory leaks:** (a) un-removed listeners/intervals, (b) un-closed WebSocket/EventSource, (c) setting state after unmount (harmless in modern React, but the underlying request is wasted), (d) closures retaining large objects inside long-lived subscriptions. **Always return cleanup for anything you start.**
- **Stale closure:** the effect closes over the values from its render. Either list them as deps, use functional updates, or `useEffectEvent`/refs for "latest value" reads.
- **Dependency stability:** functions/objects defined in the component body are new each render. Move them **inside** the effect, **outside** the component (if they don't use reactive values), or wrap with `useCallback`/`useMemo` (or rely on React Compiler).
- **Avoid chains of effects** (effect A sets state → triggers effect B → sets state...). Cascading re-renders. Compute together in event handlers or reducers.
- **Network waterfalls:** fetch-in-effect starts *after* render and child mounts: parent→child waterfalls. Prefer route loaders, RSC, or prefetching.
- **`useEffect` vs. `useLayoutEffect`:** if you see a visual flicker caused by measuring then adjusting layout, you need layout effect (Ch. 3).
- **External stores** (Redux, browser APIs) → `useSyncExternalStore` avoids tearing and effect boilerplate.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Explain the dependency array. What happens if you omit it, pass `[]`, or lie to the linter?"
> **Ideal:** Omitted → every render; `[]` → mount/unmount only; `[a,b]` → when any changed per `Object.is`. Lying (omitting a used reactive value) → **stale closure bugs**: effect keeps using old values. Fix by restructuring (functional updates, move into effect, `useEffectEvent`), never by suppressing.

> [!question] Q2: "How do you prevent race conditions when fetching in `useEffect`?"
> **Ideal:** `AbortController` with abort in cleanup (preferred, also cancels network), or an `ignore` flag set in cleanup so stale responses don't call `setState`. Even better: use TanStack Query/SWR or server-side loading.

> [!question] Q3: "What causes infinite render loops with `useEffect`, and how do you fix them?"
> **Ideal:** Effect updates state it depends on, or deps contain a new reference each render (object/array/function literal), or no deps array with a setState inside. Fix: primitives in deps, move object creation into effect, functional updates, memoize references, or remove the effect entirely if the value can be derived.

> [!question] Q4: "Is `useEffect` the right place to compute `fullName` from `first`/`last`?"
> **Ideal:** No. That's derived state. Compute during render (`const fullName = first + " " + last`). Effect would cause an extra render and a flash of stale content.

> [!example] Q5 (Coding): "Write a `useInterval(callback, delay)` hook that doesn't reset on every callback change."
> ```jsx
> import { useEffect, useRef } from "react";
> export function useInterval(callback, delay) {
>   const saved = useRef(callback);
>   useEffect(() => { saved.current = callback; });            // always latest
>   useEffect(() => {
>     if (delay == null) return;                               // pause support
>     const id = setInterval(() => saved.current(), delay);
>     return () => clearInterval(id);
>   }, [delay]);                                               // restarts only if delay changes
> }
> ```
> **Talk track:** latest-ref pattern avoids stale closure and avoids re-creating the interval.

---

## 2.4 `useRef`: Mutable References vs State & DOM Access

### 1️⃣ Core Theory

`useRef(initial)` returns a **stable object `{ current: initial }`** that persists for the full lifetime of the component. **Mutating `.current` does not trigger a re-render.**

| | `useState` | `useRef` |
|---|---|---|
| Persists across renders | ✅ | ✅ |
| Triggers re-render on change | ✅ | ❌ |
| Readable during render | ✅ (snapshot) | ⚠️ avoid reading/writing `.current` during render |
| Mutable in place | ❌ (immutable) | ✅ |
| Use for | Data the UI displays | Data the UI doesn't display: timer IDs, previous values, DOM nodes, instance objects, latest-callback pattern |

**Two main uses:**
1. **Escape hatch for DOM access:** focus, scroll, measure, play/pause media, integrate third-party libs. React sets `ref.current` to the DOM node on **commit** and to `null` on unmount.
2. **Mutable instance variable:** like a class instance field, for values that must survive renders without causing them.

**React 19 changes:**
- `ref` is a **regular prop** on function components → **no `forwardRef`** needed.
- **Ref callbacks can return a cleanup function** (invoked on detach), and React no longer calls the callback with `null` when a cleanup is returned.

### 2️⃣ Code Implementation

#### A. DOM access: focus & measure

```jsx
import { useRef, useEffect } from "react";

export default function SearchBar() {
  const inputRef = useRef(null);

  useEffect(() => {
    inputRef.current?.focus();            // after commit, node exists
  }, []);

  return (
    <>
      <input ref={inputRef} placeholder="Search…" />
      <button onClick={() => { inputRef.current.value = ""; inputRef.current.focus(); }}>
        Clear
      </button>
    </>
  );
}
```

#### B. React 19: `ref` as prop (no forwardRef)

```jsx
// FancyInput.jsx
export default function FancyInput({ ref, label, ...props }) {
  return (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  );
}

// Parent
function Form() {
  const ref = useRef(null);
  return (
    <>
      <FancyInput ref={ref} label="Email" />
      <button onClick={() => ref.current.focus()}>Focus</button>
    </>
  );
}
```

#### C. Ref callback with cleanup (React 19) for observers

```jsx
function Measured() {
  const [width, setWidth] = useState(0);

  const measureRef = (node) => {
    if (!node) return;
    const ro = new ResizeObserver(([entry]) => setWidth(entry.contentRect.width));
    ro.observe(node);
    return () => ro.disconnect();        // React 19: cleanup on detach
  };

  return <div ref={measureRef}>Width: {Math.round(width)}px</div>;
}
```

#### D. Mutable instance values

```jsx
function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);
  const intervalRef = useRef(null);       // timer id: not UI data

  const start = () => {
    if (intervalRef.current) return;
    const startAt = Date.now() - elapsed;
    intervalRef.current = setInterval(() => setElapsed(Date.now() - startAt), 10);
  };
  const stop = () => {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  };

  useEffect(() => stop, []);              // cleanup on unmount

  return (
    <>
      <p>{(elapsed / 1000).toFixed(2)}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}
```

#### E. Latest-value ref & render-count (no re-render)

```jsx
function Example({ onSave }) {
  const renders = useRef(0);
  renders.current += 1;          // fine for debug counters; avoid for logic

  const latestOnSave = useRef(onSave);
  useEffect(() => { latestOnSave.current = onSave; });   // sync after commit
  /* use latestOnSave.current() in long-lived callbacks */
}
```

### 3️⃣ Detailed Walkthrough

**A:** `useRef(null)` → `{current:null}`. Passing `ref={inputRef}` makes React assign the DOM node during commit. Effects run after commit, so `inputRef.current` is available. Event handlers also may use it. Optional chaining guards unmounted/conditional cases.

**B:** In React 19, `ref` arrives in `props` like any other, so we destructure and pass to the inner `<input>`. Before 19 this required `forwardRef((props, ref) => ...)`. (`forwardRef` still works but is deprecated going forward.)

**C:** The ref callback is invoked with the node on attach. Returning a function registers cleanup that React calls on detach/ref change: ideal for observers, no separate `useEffect`. (In callbacks without cleanup, React still calls with `null` on detach.)

**D:** The timer ID doesn't affect UI, so **ref, not state**; storing it in state would cause pointless re-renders. `useEffect(() => stop, [])` returns `stop` as the cleanup function to clear the interval on unmount.

**E:** Assigning `.current` inside an effect (not render) keeps render pure and aligns with concurrent rendering semantics. The latest-ref pattern gives stable callbacks that never go stale.

### 4️⃣ Performance & Optimizations

- **Don't read/write `ref.current` during render** (except lazy init: `if (ref.current === null) ref.current = new Expensive()`). Doing so breaks purity and can desync in concurrent rendering.
- **Refs for high-frequency values** (mouse position, scroll offset, animation frames) avoid re-render storms; update DOM imperatively or sample into state at a lower rate.
- **Ref doesn't notify:** if the UI needs to react to the value, you need state. Common bug: "I changed `ref.current` and UI didn't update."
- **Memory:** refs holding DOM nodes/large objects keep them alive; null them in cleanup. React nulls DOM refs automatically on unmount.
- **Avoid imperative DOM mutation of React-managed nodes** (changing `innerHTML`, removing nodes): React's tree will diverge → crashes on next update. Use refs for non-React-managed attributes (focus, scroll, play()).
- **Exposing imperative API:** use `useImperativeHandle(ref, () => ({ focus() {...} }))` to expose a *narrow* API rather than the raw node.
- **Arrays of refs:** use a ref **callback** and a `Map`, not `useRef` in a loop (hooks can't be in loops).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "`useRef` vs `useState`: when would you pick each?"
> **Ideal:** State for data that should drive UI and trigger re-renders; ref for mutable values that must persist but not render (timer IDs, previous values, DOM nodes, latest callbacks). Ref mutation is synchronous and not batched; state updates are scheduled snapshots.

> [!question] Q2: "Why does React 19 not need `forwardRef`?"
> **Ideal:** `ref` is now passed as a normal prop to function components; the old special-casing (stripping `ref` from props) was removed. Simpler API, fewer wrappers; a codemod is provided and `forwardRef` will be deprecated.

> [!question] Q3: "When is `ref.current` populated?"
> **Ideal:** During **commit**, after the DOM node is created; so it's `null` during the first render, available in `useLayoutEffect`/`useEffect` and event handlers; set back to `null` on unmount (or cleanup called with ref callbacks).

> [!example] Q4 (Coding): "Implement `usePrevious`." (see 3.4-B). Also: "Build a click-outside hook."
> ```jsx
> function useClickOutside(ref, handler) {
>   const saved = useRef(handler);
>   useEffect(() => { saved.current = handler; });
>   useEffect(() => {
>     const listener = (e) => {
>       if (ref.current && !ref.current.contains(e.target)) saved.current(e);
>     };
>     document.addEventListener("pointerdown", listener);
>     return () => document.removeEventListener("pointerdown", listener);
>   }, [ref]);
> }
> ```

---

## 🧾 Chapter 2 Cheat-Sheet

| Concept | One-liner |
|---|---|
| Lifecycle | Mount → Update → Unmount, expressed through effects + cleanup |
| Effects mindset | **Synchronize** with external systems, not "run on mount" |
| Batching | Multiple setters → one render (React 18+ everywhere) |
| Updater fn | `setX(prev => …)` for dependent/queued/stale-closure updates |
| Deps array | List every reactive value read; never lie to the linter |
| Cleanup | Runs before next setup & on unmount; always undo what you started |
| Race conditions | `AbortController` or ignore-flag |
| Infinite loops | Self-updating deps, new reference deps, no deps array + setState |
| `useEffectEvent` | Non-reactive "event" logic inside effects (React 19.2) |
| `useRef` | Mutable box, no re-render; DOM access, timers, latest-value |
| React 19 refs | `ref` is a prop; ref callbacks may return cleanup |

### 🎯 Chapter 2 Rapid-Fire Practice

1. Predict console output order for mount, update, unmount with two effects (one with cleanup).
2. Fix: `setInterval(() => setCount(count+1), 1000)` inside `useEffect(..., [])`.
3. Write a data-fetching effect that cannot display stale results.
4. Why is `useEffect(() => setFullName(first + last), [first, last])` an anti-pattern?
5. Implement `useInterval`, `useClickOutside`, and `useEventListener` using the latest-ref pattern.
6. Explain why StrictMode double-invokes effects and how to make an effect resilient.
7. Convert a `forwardRef` component to React 19 style.


---

# Chapter 3 The Hook Ecosystem Part 2 - Advanced & Custom

> [!info] Chapter goal
> Move from "I can use hooks" to "I can **design state architecture** and **build reusable hooks** with correct edge-case handling". Staff-level interviews test *when* to pick a hook as much as *how* to use it.

---

## 3.1 `useReducer`: Complex State Logic

### 1️⃣ Core Theory

`useReducer(reducer, initialArg, init?)` manages state through **dispatching actions** to a **pure reducer function** `(state, action) => newState`. It's Redux's core idea built into React.

**Why it exists / problem it solves:**
- When state has **many sub-values that change together** or the next state depends on **complex transitions**, scattered `useState` setters spread logic across many handlers and allow **impossible states** (`loading: true` and `error: "x"` simultaneously).
- A reducer **centralizes all transitions** in one testable, framework-independent function.

```mermaid
flowchart LR
    UI["UI event"] -->|"dispatch({type, payload})"| R["reducer(state, action)"]
    R -->|"new state"| S["React state"]
    S -->|"render"| UI
```

**`useState` vs `useReducer`:**

| Criterion | `useState` | `useReducer` |
|---|---|---|
| Simple independent values | ✅ | overkill |
| Next state depends on complex rules | ❌ gets messy | ✅ |
| Multiple related fields updated together | ⚠️ error-prone | ✅ atomic |
| Testing logic in isolation | needs component | ✅ pure function test |
| Passing update logic deep | pass many setters | pass **one stable `dispatch`** |
| Debugging (action log, time travel) | hard | ✅ natural |

**Guarantees & rules:**
- `dispatch` identity is **stable** across renders → safe in deps and as a prop without `useCallback`.
- Reducers must be **pure**: no mutation, no side effects, no randomness/`Date.now()` (StrictMode runs them twice).
- Returning the **same state reference** bails out of re-rendering.
- Model actions as **events** ("what happened"), e.g. `ITEM_ADDED`, not setters (`SET_ITEMS`). Use **discriminated unions** in TypeScript.

### 2️⃣ Code Implementation

#### A. Shopping cart reducer (pure, testable)

```jsx
// cartReducer.js
export const initialCart = { items: [], status: "idle", error: null };

export function cartReducer(state, action) {
  switch (action.type) {
    case "ITEM_ADDED": {
      const existing = state.items.find((i) => i.id === action.item.id);
      return {
        ...state,
        items: existing
          ? state.items.map((i) =>
              i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i
            )
          : [...state.items, { ...action.item, qty: 1 }],
      };
    }
    case "ITEM_REMOVED":
      return { ...state, items: state.items.filter((i) => i.id !== action.id) };

    case "QTY_CHANGED":
      return {
        ...state,
        items: state.items.map((i) =>
          i.id === action.id ? { ...i, qty: Math.max(1, action.qty) } : i
        ),
      };

    case "CHECKOUT_STARTED":
      return { ...state, status: "loading", error: null };
    case "CHECKOUT_SUCCEEDED":
      return { ...initialCart, status: "success" };
    case "CHECKOUT_FAILED":
      return { ...state, status: "error", error: action.error };

    default:
      throw new Error(`Unknown action: ${action.type}`); // fail loudly
  }
}
```

```jsx
// Cart.jsx
import { useReducer } from "react";
import { cartReducer, initialCart } from "./cartReducer";

export default function Cart() {
  const [state, dispatch] = useReducer(cartReducer, initialCart);

  const total = state.items.reduce((s, i) => s + i.price * i.qty, 0); // derived

  async function checkout() {
    dispatch({ type: "CHECKOUT_STARTED" });
    try {
      await fetch("/api/checkout", { method: "POST", body: JSON.stringify(state.items) });
      dispatch({ type: "CHECKOUT_SUCCEEDED" });
    } catch (e) {
      dispatch({ type: "CHECKOUT_FAILED", error: e.message });
    }
  }

  return (
    <section>
      <ul>
        {state.items.map((i) => (
          <li key={i.id}>
            {i.name} × {i.qty}
            <button onClick={() => dispatch({ type: "ITEM_REMOVED", id: i.id })}>Remove</button>
          </li>
        ))}
      </ul>
      <p>Total: ${total.toFixed(2)}</p>
      <button disabled={state.status === "loading"} onClick={checkout}>Checkout</button>
      {state.error && <p role="alert">{state.error}</p>}
    </section>
  );
}
```

#### B. Lazy init (third argument)

```jsx
function init(saved) {
  return saved ?? initialCart;           // runs once on mount
}
const [state, dispatch] = useReducer(cartReducer, JSON.parse(localStorage.getItem("cart")), init);
```

#### C. Unit testing a reducer (no React needed)

```js
import { cartReducer, initialCart } from "./cartReducer";

test("adding same item twice increments qty", () => {
  const item = { id: 1, name: "Pen", price: 2 };
  let s = cartReducer(initialCart, { type: "ITEM_ADDED", item });
  s = cartReducer(s, { type: "ITEM_ADDED", item });
  expect(s.items).toEqual([{ ...item, qty: 2 }]);
});
```

### 3️⃣ Detailed Walkthrough

- **Reducer:** every `case` returns a **new object** (spread) and leaves other fields untouched (immutability from Ch. 1). `ITEM_ADDED` handles both branches (increment vs append) in **one place**: in `useState` this logic would be duplicated in each caller.
- `QTY_CHANGED` uses `Math.max(1, ...)`: **business invariants enforced in the reducer**, not scattered in UI.
- `status` as a small state machine (`idle → loading → success|error`) eliminates impossible combos.
- `default: throw` catches typos in action types during development.
- **Component:** only dispatches *events*; computation (`total`) is **derived** during render, not stored.
- `dispatch` is passed around without `useCallback` since its identity never changes.
- **Lazy init:** `init(arg)` runs only once, good for expensive/storage-derived initial state.
- **Test:** the reducer is plain JS; no rendering, no mocking.

### 4️⃣ Performance & Optimizations

- **Same-reference bailout:** return `state` unchanged if the action is a no-op (e.g. removing a non-existent item) to skip re-render.
- **Large state:** deep updates are verbose → use **Immer** (`useImmerReducer`) to write "mutating" code safely.
- **Normalize** collections (`byId` + `allIds`) to make updates O(1) and avoid deep copies.
- **Don't put side effects in reducers** (fetch, localStorage writes). Do them in handlers/effects. Persist via `useEffect(() => localStorage.setItem(...), [state])` (debounce if hot).
- **Reducer + Context** pattern for app-level state (see 3.2): splitting `StateContext` and `DispatchContext` avoids re-rendering dispatch-only consumers.
- **Over-engineering warning:** if you have 2-3 independent fields and trivial updates, `useState` is simpler. Interviewers like pragmatic answers.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "When would you pick `useReducer` over `useState`?"
> **Ideal:** When state is an object with interdependent fields, when transitions have rules (state machine, forms, wizards, carts), when many handlers update the same state, or when I want logic unit-testable and a stable `dispatch` to pass down. For simple independent primitives, `useState`.

> [!question] Q2: "Why must reducers be pure? What breaks otherwise?"
> **Ideal:** React may invoke reducers more than once (StrictMode, concurrent re-renders/rebasing of queued updates). Impure reducers produce duplicated side effects, non-deterministic state and broken time-travel/testing. Mutating state also defeats reference-equality change detection.

> [!example] Q3 (Coding): "Build a multi-step form with `useReducer` supporting next/back/validation/submit states."
> **Approach:** State `{step, values, errors, status}`; actions `FIELD_CHANGED`, `NEXT`, `BACK`, `SUBMIT_STARTED/SUCCEEDED/FAILED`; validate inside `NEXT` and return same state + errors if invalid; derive `canProceed`; show how impossible states are prevented; mention extending to a discriminated-union state machine (`{status:'editing', step}` vs `{status:'submitting'}`).

> [!example] Q4 (Coding): "Implement `useReducer` using `useState`."
> ```jsx
> function useMyReducer(reducer, initial) {
>   const [state, setState] = useState(initial);
>   const dispatch = useCallback(
>     (action) => setState((prev) => reducer(prev, action)),
>     [reducer]
>   );
>   return [state, dispatch];
> }
> ```
> Mention: real React keeps the queue on the hook and `dispatch` is bound to the Fiber, so it's stable even if `reducer` changes.

---

## 3.2 `useContext`: Avoiding Prop Drilling & Rendering Caveats

### 1️⃣ Core Theory

**Context** lets a component **provide** a value to its whole subtree; any descendant can **consume** it without props passing through intermediates.

```mermaid
graph TD
    P["Provider value=theme"] --> A
    A --> B
    B --> C["Consumer: useContext(ThemeContext)"]
    P -.->|"skips A and B"| C
```

**API (React 19):**
- `createContext(defaultValue)`: default is used **only when there's no Provider above**.
- **`<ThemeContext value={...}>`** is now the Provider (React 19); `<ThemeContext.Provider>` still works but is being phased out.
- `useContext(Ctx)` reads the nearest provider's value. In React 19, **`use(Ctx)`** also works and can be called **conditionally** (Ch. 5).

**How it works under the hood:** when a Provider's `value` changes (`Object.is`), React **walks the subtree** and marks every component that read that context as needing to re-render, *skipping* intermediate `memo` boundaries.

> [!warning] The big caveat
> **Every consumer re-renders whenever the context value changes**, even if it only uses one field of an object value. Context has **no built-in selectors**. It is a **dependency-injection** mechanism, *not* a state-management library. Good for **low-frequency** data (theme, locale, auth user, feature flags); poor for **high-frequency** data (mouse position, form keystrokes, large store).

**Common caveats checklist:**
1. **Unstable value:** `value={{ user, login }}` creates a **new object every render of the Provider's parent** → all consumers re-render each time.
2. **`React.memo` doesn't shield consumers.** Context bypasses props.
3. **Default value trap:** forgetting the Provider silently uses the default → guard with an error in a custom hook.
4. **Provider placement:** put providers as low as practical to limit blast radius.
5. **Mixing state and dispatch** in one context forces dispatch-only consumers to re-render on state change.

### 2️⃣ Code Implementation

#### A. Basic theme context with safe custom hook

```jsx
// ThemeContext.jsx
import { createContext, useContext, useState, useMemo, useCallback } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  const toggle = useCallback(() => setTheme((t) => (t === "light" ? "dark" : "light")), []);

  const value = useMemo(() => ({ theme, toggle }), [theme, toggle]);  // stable reference

  return <ThemeContext value={value}>{children}</ThemeContext>;
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (ctx === null) throw new Error("useTheme must be used inside <ThemeProvider>");
  return ctx;
}
```

```jsx
// Usage
function ThemeToggle() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle}>Theme: {theme}</button>;
}

createRoot(root).render(<ThemeProvider><App /></ThemeProvider>);
```

#### B. Split State & Dispatch contexts + reducer (scalable pattern)

```jsx
// TodoContext.jsx
import { createContext, useContext, useReducer } from "react";

const TodoStateContext = createContext(null);
const TodoDispatchContext = createContext(null);

function todoReducer(state, action) {
  switch (action.type) {
    case "ADDED": return [...state, { id: crypto.randomUUID(), text: action.text, done: false }];
    case "TOGGLED": return state.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "DELETED": return state.filter((t) => t.id !== action.id);
    default: throw new Error("Unknown action " + action.type);
  }
}

export function TodoProvider({ children }) {
  const [todos, dispatch] = useReducer(todoReducer, []);
  return (
    <TodoStateContext value={todos}>
      <TodoDispatchContext value={dispatch}>{children}</TodoDispatchContext>
    </TodoStateContext>
  );
}

export const useTodos = () => {
  const v = useContext(TodoStateContext);
  if (v === null) throw new Error("useTodos outside provider");
  return v;
};
export const useTodoDispatch = () => {
  const v = useContext(TodoDispatchContext);
  if (v === null) throw new Error("useTodoDispatch outside provider");
  return v;
};
```

```jsx
// AddTodo only needs dispatch => does NOT re-render when todos change
function AddTodo() {
  const dispatch = useTodoDispatch();
  const [text, setText] = useState("");
  return (
    <form onSubmit={(e) => { e.preventDefault(); dispatch({ type: "ADDED", text }); setText(""); }}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button>Add</button>
    </form>
  );
}
```

#### C. Splitting by update frequency / by domain

```jsx
// Instead of one giant AppContext { user, theme, cart, notifications, ... }
<AuthProvider>
  <ThemeProvider>
    <CartProvider>
      <App />
    </CartProvider>
  </ThemeProvider>
</AuthProvider>
```

#### D. Simulating selectors (advanced): `useSyncExternalStore` store

```jsx
// Tiny store: consumers subscribe to a SLICE and re-render only when it changes
import { useSyncExternalStore } from "react";

function createStore(initial) {
  let state = initial;
  const listeners = new Set();
  return {
    get: () => state,
    set: (patch) => { state = { ...state, ...patch }; listeners.forEach((l) => l()); },
    subscribe: (l) => (listeners.add(l), () => listeners.delete(l)),
  };
}
export const store = createStore({ count: 0, name: "Ada" });

export function useStore(selector) {
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.get())          // must return a stable (===) value for same state
  );
}
// const count = useStore(s => s.count); // doesn't re-render when `name` changes
```

(This is the principle behind **Zustand** and Redux's `useSelector`. See Ch. 6.)

### 3️⃣ Detailed Walkthrough

**A:**
- `createContext(null)` + guard hook: forgetting the Provider throws a clear error instead of `Cannot read property 'theme' of undefined`.
- `useCallback` gives `toggle` a stable identity; `useMemo` gives `value` a stable identity **unless `theme` actually changes**. Without these, any re-render of `ThemeProvider` (e.g., its parent re-rendering) would produce a new `{theme, toggle}` object → all consumers re-render.
- `<ThemeContext value={value}>`: React 19 shorthand for `.Provider`.
- `children` pattern: `ThemeProvider` re-rendering doesn't re-render `children` elements (same references from the parent), only context consumers update. *This is the context + composition synergy.*

**B:**
- Two contexts: **state** changes often, **dispatch** never changes. `AddTodo` consumes only dispatch → **no re-render on todo changes**.
- Reducer lives next to the contexts → single source of truth for transitions.
- Custom hooks hide context identity, enforce provider presence, and give a clean API (`useTodos()`), and let you swap implementation later (e.g., to Zustand) without touching components.

**C:** Splitting contexts by domain/frequency limits blast radius: a cart update doesn't re-render theme consumers.

**D:**
- `subscribe` returns an unsubscribe. `useSyncExternalStore` calls `getSnapshot` after each notification and **re-renders only if the snapshot changed (`Object.is`)**; selector enables **fine-grained subscriptions** that Context lacks. Snapshot must be referentially stable for unchanged state (don't create new objects in the selector, or you get infinite loops).

### 4️⃣ Performance & Optimizations

- **Memoize provider values** (`useMemo`) or keep them primitives / single state references.
- **Split contexts** by domain and by *read vs write*.
- **Move state down** (colocation): if only a subtree needs it, put the Provider there.
- **Don't store fast-changing state in context** (pointer position, input text of big forms). Use local state, refs, or a selector-capable store.
- **Memoized child pattern:** a component that consumes context + renders an expensive subtree → split into `Consumer` (reads context) and `memo(Expensive)` receiving only needed primitives.
- **Context + `memo` caveat:** `memo` blocks *prop-driven* re-renders only.
- **Testing:** wrap in custom `renderWithProviders` helper.
- **React Compiler (Ch. 5)** auto-memoizes the Provider value but does **not** fix the "all consumers re-render" semantic.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Does Context replace Redux? Why or why not?"
> **Ideal:** No. Context is a *transport* mechanism for values; it has no selectors, middleware, devtools or update batching semantics, and **re-renders all consumers** on any value change. It's great for low-frequency global values (theme, auth). For high-frequency or complex shared state, use Redux Toolkit/Zustand/Jotai (subscription-based with selectors) or server-state libs for remote data.

> [!question] Q2: "Why do all my context consumers re-render even though they use only `user.name`?"
> **Ideal:** Context compares the **whole value** by reference. If the value object is new each render (or changes in any field), every consumer re-renders. Fix: memoize the value, split contexts, extract slices into separate contexts, or use a selector-based store.

> [!question] Q3: "How do you structure a Provider so that dispatch-only components don't re-render?"
> **Ideal:** Separate `StateContext` and `DispatchContext` (dispatch from `useReducer` is stable).

> [!example] Q4 (Coding): "Implement a `ThemeProvider` with persisted preference & system default, minimal re-renders."
> **Approach:** `useState(() => localStorage.getItem('theme') ?? (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'))`; effect to write `localStorage` and set `document.documentElement.dataset.theme`; memoized value; guard hook; cleanup for `matchMedia` listener if following system changes.

---

## 3.3 `useLayoutEffect` vs `useEffect`

### 1️⃣ Core Theory

Both run side effects after render. The difference is **timing relative to browser paint**:

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| Runs | **After** the browser paints (async) | **After DOM mutations, before paint** (sync) |
| Blocks paint? | ❌ No | ✅ **Yes** |
| Can read layout (`getBoundingClientRect`) and re-render before user sees frame | ❌ (user may see flicker) | ✅ |
| Server-side | Never runs | Never runs (don't depend on it for SSR output) |
| Default choice | ✅ | Only when needed |

```mermaid
sequenceDiagram
    participant R as React Render
    participant D as DOM
    participant L as useLayoutEffect
    participant B as Browser Paint
    participant E as useEffect
    R->>D: commit DOM mutations
    D->>L: run layout effects (sync)
    Note over L: setState here => re-render BEFORE paint
    L->>B: paint (user sees final result)
    B->>E: run passive effects
```

**Problem it solves:** *visual flicker (FOUC)* when you need to **measure the DOM** and then **adjust** based on measurements (tooltip positioning, auto-resize textarea, scroll restoration, animations' initial state). With `useEffect`, the browser may paint the un-adjusted layout first, then the corrected one: the user sees a jump.

**Rules:**
- Prefer `useEffect`; reach for `useLayoutEffect` only when you *see* flicker and the effect needs layout reads/writes.
- Keep it **fast**; it blocks painting.
- Related: `useInsertionEffect` (fires before layout effects) is reserved for CSS-in-JS libraries to inject `<style>`.

### 2️⃣ Code Implementation

#### A. Flicker demo

```jsx
import { useState, useEffect, useLayoutEffect, useRef } from "react";

function TooltipWithEffect({ children }) {
  const ref = useRef(null);
  const [top, setTop] = useState(0);

  useEffect(() => {                       // paint happens first => visible jump
    const { height } = ref.current.getBoundingClientRect();
    setTop(-height - 8);
  }, []);

  return <div ref={ref} style={{ position: "absolute", top }}>{children}</div>;
}

function Tooltip({ children }) {
  const ref = useRef(null);
  const [top, setTop] = useState(0);

  useLayoutEffect(() => {                 // measured + corrected before paint => no flicker
    const { height } = ref.current.getBoundingClientRect();
    setTop(-height - 8);
  }, []);

  return <div ref={ref} style={{ position: "absolute", top }}>{children}</div>;
}
```

#### B. Auto-growing textarea

```jsx
function AutoTextarea({ value, onChange }) {
  const ref = useRef(null);

  useLayoutEffect(() => {
    const el = ref.current;
    el.style.height = "auto";                 // reset to measure scrollHeight
    el.style.height = el.scrollHeight + "px"; // grow
  }, [value]);

  return <textarea ref={ref} value={value} onChange={onChange} rows={1} />;
}
```

#### C. Preserve scroll position when prepending items

```jsx
function Chat({ messages }) {
  const boxRef = useRef(null);
  const prevHeight = useRef(0);

  useLayoutEffect(() => {
    const el = boxRef.current;
    el.scrollTop += el.scrollHeight - prevHeight.current;  // keep viewport anchored
    prevHeight.current = el.scrollHeight;
  }, [messages]);

  return <div ref={boxRef} style={{ overflow: "auto", height: 300 }}>…</div>;
}
```

#### D. SSR-safe isomorphic helper

```jsx
const useIsoLayoutEffect = typeof window !== "undefined" ? useLayoutEffect : useEffect;
```

### 3️⃣ Detailed Walkthrough

**A:**
- Both measure the tooltip's height and shift it above. With `useEffect`, the sequence is: render (top=0) → **paint** → effect → setState → re-render → paint → *visible flash*. With `useLayoutEffect`: render (top=0) → layout effect → setState → **synchronous re-render** → *single paint* with the final position.
- The state update inside a layout effect is flushed synchronously before the browser paints.

**B:** Resetting height to `auto` lets `scrollHeight` reflect the content; setting it to `scrollHeight` makes the textarea fit. Done pre-paint so typing never shows a scrollbar flash. (No state needed: direct DOM write via ref is fine for non-React-managed style property.)

**C:** Measures before/after DOM growth to adjust `scrollTop` synchronously, preventing the "jump" when older messages are prepended.

**D:** `useLayoutEffect` is a no-op on the server, so some setups log warnings or mismatch layout. A tiny wrapper uses `useEffect` on the server. (Be aware the server render can't compute layout anyway; design for a sensible initial render.)

### 4️⃣ Performance & Optimizations

- **Synchronous = jank risk.** Heavy work in layout effects delays first paint of that frame → measure & batch reads/writes to avoid **layout thrashing** (read all, then write all).
- **Avoid unnecessary re-renders from layout effects:** if you only need to write styles, do it via ref (no setState) to skip an extra React render pass.
- **Don't fetch or subscribe** in layout effects.
- **Prefer CSS** (`position-anchor`, `field-sizing: content`, `scroll-anchoring`, `overflow-anchor`) when modern CSS solves the problem without JS.
- **ResizeObserver** is better than measuring in effects for responsive elements; combine with ref callbacks (Ch. 2.4-C).
- **SSR hydration:** state derived from measurements causes mismatch: render a placeholder server-side and measure after mount.
- Third-party UI libs (Floating UI/Popper) already implement this; use them in production.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Difference between `useEffect` and `useLayoutEffect`?"
> **Ideal:** `useLayoutEffect` fires synchronously after DOM mutations but **before the browser paints**, so it can measure/adjust layout without flicker, but **blocks painting**. `useEffect` fires **after paint** asynchronously and is the default for subscriptions, fetching, logging. Neither runs on the server.

> [!question] Q2: "I see a flash of wrong layout on first render of my tooltip. Why and how to fix?"
> **Ideal:** Measurement happens in `useEffect` (post-paint), so the browser paints the unmeasured layout first. Switch to `useLayoutEffect` (or use CSS/Floating UI). Keep it light since it blocks paint.

> [!example] Q3 (Coding): "Build a `useMeasure()` hook returning `[ref, {width,height}]`."
> ```jsx
> function useMeasure() {
>   const [rect, setRect] = useState({ width: 0, height: 0 });
>   const ref = useCallback((node) => {
>     if (!node) return;
>     const ro = new ResizeObserver(([e]) =>
>       setRect({ width: e.contentRect.width, height: e.contentRect.height }));
>     ro.observe(node);
>     return () => ro.disconnect();      // React 19 ref cleanup
>   }, []);
>   return [ref, rect];
> }
> ```

---

## 3.4 Building Robust Custom Hooks (`useFetch`, `useDebounce`, `usePrevious`)

### 1️⃣ Core Theory

A **custom hook** is a function whose name starts with `use` and that calls other hooks. It lets you **extract and reuse stateful logic** (not state itself: each call gets its **own isolated state**).

**Why they exist:** Before hooks, sharing stateful logic required HOCs/render props (wrapper hell, Ch. 6). Custom hooks provide **composition without changing component hierarchy**.

**Principles of a robust custom hook:**
1. **Single responsibility**, with a clear contract (inputs → outputs).
2. **Correct cleanup** (abort, unsubscribe, clear timers).
3. **Race-condition safe** and **StrictMode safe**.
4. **Stable return identities** for functions (`useCallback`) when consumers put them in deps.
5. **Handle all states**: loading / success / error / empty.
6. **No hidden globals**; accept config via parameters.
7. **Follow the Rules of Hooks** (top level, unconditional); linter enforces `use` prefix.
8. **Return shape:** array (`[value, setValue]`) for 1-2 values, object for many.

```mermaid
flowchart LR
    C1["Component A"] --> H["useFetch(url)"]
    C2["Component B"] --> H2["useFetch(url)"]
    H --> S1["own state"]
    H2 --> S2["own state (separate!)"]
```

### 2️⃣ Code Implementation

#### A. `useFetch` (abort, race-safe, refetch, reducer-driven)

```jsx
// useFetch.js
import { useReducer, useEffect, useCallback, useRef } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "FETCH_START":   return { ...state, status: "loading", error: null };
    case "FETCH_SUCCESS": return { status: "success", data: action.data, error: null };
    case "FETCH_ERROR":   return { ...state, status: "error", error: action.error };
    default: return state;
  }
}

export function useFetch(url, options) {
  const [state, dispatch] = useReducer(reducer, { status: "idle", data: null, error: null });
  const [tick, bump] = useReducer((n) => n + 1, 0);     // refetch trigger

  const optsRef = useRef(options);                       // latest options without making them a dep
  useEffect(() => { optsRef.current = options; });

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    dispatch({ type: "FETCH_START" });

    fetch(url, { ...optsRef.current, signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => dispatch({ type: "FETCH_SUCCESS", data }))
      .catch((error) => {
        if (error.name !== "AbortError") dispatch({ type: "FETCH_ERROR", error });
      });

    return () => controller.abort();
  }, [url, tick]);

  const refetch = useCallback(() => bump(), []);
  return { ...state, isLoading: state.status === "loading", refetch };
}
```

```jsx
// Usage
function Users({ page }) {
  const { data, isLoading, error, refetch } = useFetch(`/api/users?page=${page}`);
  if (isLoading) return <Spinner />;
  if (error) return <ErrorMsg error={error} onRetry={refetch} />;
  return <List items={data} />;
}
```

#### B. `usePrevious`

```jsx
import { useRef, useEffect } from "react";

export function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;          // runs AFTER render => during render we return the OLD value
  });                              // (no deps: update after every render)
  return ref.current;
}

// Usage
function PriceTag({ price }) {
  const prev = usePrevious(price);
  return <span>{price} {prev !== undefined && prev !== price && (price > prev ? "▲" : "▼")}</span>;
}
```

#### C. `useDebounce` (value) and `useDebouncedCallback`

```jsx
import { useState, useEffect, useRef, useCallback } from "react";

export function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}

export function useDebouncedCallback(fn, delay = 300) {
  const fnRef = useRef(fn);
  const timer = useRef();
  useEffect(() => { fnRef.current = fn; });

  useEffect(() => () => clearTimeout(timer.current), []);   // cleanup on unmount

  return useCallback((...args) => {
    clearTimeout(timer.current);
    timer.current = setTimeout(() => fnRef.current(...args), delay);
  }, [delay]);
}
```

```jsx
// Autocomplete: compose hooks
function Search() {
  const [q, setQ] = useState("");
  const debouncedQ = useDebounce(q, 400);
  const { data, isLoading } = useFetch(debouncedQ ? `/api/search?q=${encodeURIComponent(debouncedQ)}` : null);

  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      {isLoading ? <Spinner /> : <Results items={data} />}
    </>
  );
}
```

#### D. Bonus: `useLocalStorage` (SSR-safe, cross-tab sync)

```jsx
import { useSyncExternalStore, useCallback } from "react";

export function useLocalStorage(key, initial) {
  const subscribe = useCallback((cb) => {
    window.addEventListener("storage", cb);
    return () => window.removeEventListener("storage", cb);
  }, []);

  const raw = useSyncExternalStore(
    subscribe,
    () => localStorage.getItem(key),
    () => null                                   // server snapshot
  );

  const value = raw === null ? initial : JSON.parse(raw);

  const setValue = useCallback((next) => {
    const v = typeof next === "function" ? next(value) : next;
    localStorage.setItem(key, JSON.stringify(v));
    window.dispatchEvent(new StorageEvent("storage", { key }));   // notify same tab
  }, [key, value]);

  return [value, setValue];
}
```

### 3️⃣ Detailed Walkthrough

**A: `useFetch`**
- **Reducer** keeps `status/data/error` consistent (no impossible states, a single dispatch per transition).
- **`tick` trick:** `bump()` changes a dependency to re-run the effect → implements `refetch` without duplicating fetch logic.
- **`optsRef`:** `options` is usually an inline object (new each render). Putting it in deps would refetch every render. A **latest-ref** reads current options without being reactive. (Trade-off: changing options alone won't refetch; document it or serialize deps.)
- **Abort in cleanup:** cancels the previous request when `url` changes or on unmount → no race, no setState after unmount.
- **`AbortError` filter:** aborts are expected, not errors.
- **`if (!url) return;`** enables **conditional fetching** (`null` url). Not calling the hook conditionally; calling the effect's body conditionally (Rules of Hooks respected).
- Returns **stable `refetch`** via `useCallback`.

**B: `usePrevious`**
- During render `ref.current` still holds the value from the **previous commit**, so the hook returns the previous value. After commit the effect stores the current value for next time. Returns `undefined` on first render.
- Gotcha: if the component re-renders for *another* reason with the same value, `prev` becomes equal to current (it tracks *previous render*, not *previous distinct value*). For "previous distinct value" compare inside the effect: `if (ref.current !== value) ref.current = value`, plus keep a separate `prevDistinct`.

**C: Debounce**
- `useDebounce`: every `value` change schedules `setDebounced`; cleanup cancels the previous timer, so only the *last* change within `delay` wins. Great for deriving a *debounced value* that drives fetching.
- `useDebouncedCallback`: timer in a **ref** (no re-render), `fnRef` ensures the latest function runs, `useCallback([delay])` provides a stable debounced function, and unmount cleanup avoids firing after unmount.
- **Composition:** `Search` combines `useDebounce` → `useFetch`; typing stays instant (controlled input uses `q`), network uses `debouncedQ`. Race safety comes from `useFetch`'s abort.

**D:** `useSyncExternalStore` is the correct primitive for external mutable sources: avoids tearing in concurrent rendering and handles SSR (`getServerSnapshot`). `storage` events only fire in *other* tabs, so we dispatch a synthetic event for same-tab updates. (Production code would cache parsed value to keep snapshot referentially stable for objects.)

### 4️⃣ Performance & Optimizations

- **Cache & dedupe:** naive `useFetch` refetches on every mount, with no caching/dedupe/retry/pagination/stale-while-revalidate. In production prefer **TanStack Query/SWR** (or RSC/loaders). Explain this in interviews to show real-world judgment.
- **Stable references returned from hooks** (`useCallback`, `useMemo`) so consumers' effects/memo don't thrash.
- **Debounce vs throttle:** debounce = wait for pause (search); throttle = at most once per interval (scroll/resize). (Chapter 4.)
- **Avoid hooks that subscribe globally per instance** (100 rows each adding a `resize` listener). Share a single subscription (external store) and let components select.
- **Memory leaks:** always clear timers/abort/unsubscribe; test unmount scenarios.
- **Testing custom hooks:** `renderHook` from React Testing Library; use fake timers for debounce.
- **Naming and docs:** hooks are public APIs inside your codebase: typed params/returns, JSDoc, examples.
- **Don't over-abstract:** a hook used once with no reuse is just indirection. Extract when logic is reused or when it clarifies the component.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is a custom hook? Do two components using the same hook share state?"
> **Ideal:** A function prefixed `use` that composes built-in hooks to share **logic**. Each call creates **independent state**; to share state use Context/store/lifting. Benefits: reuse without wrapper components, easier testing, clearer separation.

> [!question] Q2: "Design a `useFetch` hook. What problems must it handle?"
> **Ideal:** Loading/error/data states (reducer), **race conditions** (abort/ignore flag), **cleanup on unmount**, **dependency handling** (url/options stability), **refetch**, conditional fetching, HTTP error handling (`fetch` doesn't reject on 404/500), StrictMode double-invocation, optional caching/dedupe/retry, and TypeScript generics. Mention TanStack Query as the production answer.

> [!question] Q3: "Debounce vs throttle: and how do you implement a debounce hook correctly in React?"
> **Ideal:** Debounce delays until activity stops; throttle caps frequency. In React, store the timer in a **ref** or use effect cleanup; keep the callback fresh via a ref; wrap in `useCallback` for stability; clear on unmount. Don't create a debounced function inline in render (new function/timer every render → no debouncing).

> [!question] Q4: "How does `usePrevious` work? Any pitfalls?"
> **Ideal:** Ref updated in an effect after render, so reading `ref.current` during render returns the previous render's value. Pitfall: returns previous *render's* value, undefined initially, and "previous" can equal "current" if an unrelated re-render happens.

> [!example] Q5 (Coding): "Write `useThrottle`, `useToggle`, `useOnScreen` (IntersectionObserver), or `useLocalStorage`."
> ```jsx
> function useOnScreen(options) {
>   const [visible, setVisible] = useState(false);
>   const ref = useCallback((node) => {
>     if (!node) return;
>     const io = new IntersectionObserver(([e]) => setVisible(e.isIntersecting), options);
>     io.observe(node);
>     return () => io.disconnect();
>   }, []);                       // options should be stable/primitive in real code
>   return [ref, visible];
> }
> ```
> **Talk track:** clean observer lifecycle via ref-callback cleanup, stable ref, discuss `options` identity, SSR guard, one-shot "reveal once" variant.

---

## 🧾 Chapter 3 Cheat-Sheet

| Hook / Concept | Use when | Watch out |
|---|---|---|
| `useReducer` | Interdependent state, complex transitions, testable logic | Keep reducers pure; actions = events |
| `dispatch` | Passing update logic deep | Stable identity, no `useCallback` needed |
| `useContext` | Low-frequency global data (theme, auth, locale) | All consumers re-render on value change |
| Context perf | Memoize value, split contexts, split state/dispatch | No selectors → use store for hot state |
| `useLayoutEffect` | Measure DOM + adjust before paint | Blocks paint; no-op on server |
| `useEffect` | Default for sync with outside world | Runs post-paint → possible flicker |
| Custom hook | Reuse stateful logic | Each call = isolated state |
| `useFetch` | Abort, race-safety, states, refetch | Prefer TanStack Query in prod |
| `useDebounce` | Delay reaction to fast input | Cleanup timers; keep callback fresh |
| `usePrevious` | Compare with previous render | Updated in effect, returns previous render's value |
| `useSyncExternalStore` | External mutable sources; selectors | Snapshots must be referentially stable |

### 🎯 Chapter 3 Rapid-Fire Practice

1. Convert a form with 6 `useState`s + validation into a `useReducer` and unit-test the reducer.
2. Build `ThemeContext` with split state/dispatch; prove (via `console.log` or Profiler) that dispatch-only consumers don't re-render.
3. Why does `value={{ a, b }}` on a Provider cause re-renders, and how do you fix it?
4. Reproduce a tooltip flicker with `useEffect` and eliminate it with `useLayoutEffect`.
5. Implement `useFetch` with AbortController, refetch, and conditional fetching; then explain what TanStack Query adds.
6. Implement `useDebounce`, `useThrottle`, `usePrevious`, `useEventListener`, `useOnScreen`.
7. Explain `useSyncExternalStore` and how Zustand-like selectors avoid Context's re-render problem.
8. Implement `useReducer` using `useState` and discuss differences with the real one.

---


---

# Chapter 4 Performance & Optimization - The Pre-Compiler Era

> [!info] Chapter goal
> Learn to **measure first, optimize second**, and to know exactly *why* each optimization works. Even though React Compiler (Ch. 5) automates much of this, interviews still test the underlying model: referential equality, render cost, bundle cost, and DOM cost.

```mermaid
flowchart TD
    A["Perf problem?"] --> B{"Measure: Profiler / DevTools / Lighthouse"}
    B -->|"Slow renders"| C["Reduce render work: colocate state, memo, virtualize"]
    B -->|"Big bundle / slow load"| D["Code split, lazy load, tree shake"]
    B -->|"Janky input"| E["Debounce / throttle / transitions"]
    B -->|"Huge DOM"| F["Virtualize list"]
```

> [!tip] Order of operations (say this in interviews)
> 1. **Measure** (React DevTools Profiler "why did this render?", Chrome Performance tab). 2. **Fix structure** (colocate state, lift content up as `children`). 3. **Then** memoize. 4. Reduce **bundle** and **DOM size**.

---

## 4.1 `React.memo`, `useMemo` & `useCallback`

### 1️⃣ Core Theory

**The problem:** By default, when a component re-renders, **all of its descendants re-render**, even if their props are unchanged. Usually that's cheap, but with expensive subtrees or large lists it adds up.

**The three tools** (all rely on **referential equality**, `Object.is`, from Ch. 1.5):

| Tool | What it caches | Skips |
|---|---|---|
| `React.memo(Component, areEqual?)` | A component's **rendered output** | Re-rendering when props are shallow-equal |
| `useMemo(() => value, deps)` | A **computed value** | Recomputing on every render |
| `useCallback(fn, deps)` | A **function identity** (`useMemo(() => fn, deps)`) | Creating a new function reference each render |

**Why `useCallback`/`useMemo` exist at all:** Functions/objects/arrays declared in a component are **new references on every render**. A `memo` child receiving `onClick={() => ...}` sees a *different prop each time* → memo is useless. So you stabilize references.

```mermaid
flowchart LR
    P["Parent re-renders"] --> Q{"Child wrapped in memo?"}
    Q -- "No" --> R["Child re-renders"]
    Q -- "Yes" --> S{"All props Object.is-equal?"}
    S -- "Yes" --> T["SKIP render"]
    S -- "No (e.g. new inline fn)" --> R
```

**When they are *useful*:**
- Expensive pure calculation (filtering/sorting thousands of items, heavy parsing).
- A `memo`-wrapped child (large subtree or list row) receiving callbacks/objects.
- A value used as a **dependency** of `useEffect`/`useMemo`/`useCallback` where identity matters.
- Context provider values (Ch. 3.2).

**When they are *harmful or pointless*:**
- Memoizing cheap work: the memo bookkeeping (storing deps, comparing) can cost more than recomputation.
- `memo` on components whose props **always change** (new object/array/inline function each render).
- Memoizing a function **not** passed to a memoized child or dependency list.
- Overly large dependency arrays / wrong deps → **stale values** (correctness bugs).
- Code-clutter and false sense of safety; memo caches live in memory (retention).
- Not a *semantic guarantee*: React may discard cache (e.g., offscreen/memory pressure); never rely on `useMemo` for correctness.

### 2️⃣ Code Implementation

#### A. Memo broken vs fixed

```jsx
import { memo, useState, useCallback, useMemo } from "react";

const Row = memo(function Row({ item, onSelect }) {
  console.log("render Row", item.id);
  return <li onClick={() => onSelect(item.id)}>{item.label}</li>;
});

export default function List({ items }) {
  const [selected, setSelected] = useState(null);
  const [query, setQuery] = useState("");

  // ❌ New function each render => every Row re-renders on every keystroke
  // const handleSelect = (id) => setSelected(id);

  // ✅ Stable identity
  const handleSelect = useCallback((id) => setSelected(id), []);

  // ✅ Cache expensive derivation
  const visible = useMemo(
    () => items.filter((i) => i.label.toLowerCase().includes(query.toLowerCase())),
    [items, query]
  );

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <p>Selected: {selected}</p>
      <ul>
        {visible.map((i) => <Row key={i.id} item={i} onSelect={handleSelect} />)}
      </ul>
    </>
  );
}
```

#### B. Custom comparator (use sparingly)

```jsx
const Chart = memo(
  function Chart({ data, theme }) { /* heavy render */ },
  (prev, next) => prev.data.version === next.data.version && prev.theme === next.theme
);
```

#### C. Memo-killers (things that silently break `memo`)

```jsx
<Row item={{ id, label }} />                 // ❌ new object every render
<Row tags={["a", "b"]} />                    // ❌ new array
<Row onSelect={() => select(id)} />          // ❌ new function
<Row><span>hi</span></Row>                   // ❌ `children` is a new element each render
```

#### D. Structural fix: no memo needed (colocation / lifting content up)

```jsx
// ❌ Typing re-renders <ExpensiveTree /> because state lives in the parent
function App() {
  const [text, setText] = useState("");
  return <><input value={text} onChange={(e) => setText(e.target.value)} /><ExpensiveTree /></>;
}

// ✅ Push the state down into its own component
function SearchBox() {
  const [text, setText] = useState("");
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
function App() { return <><SearchBox /><ExpensiveTree /></>; }
```

#### E. Mini implementations (interview favorites)

```js
// useMemo-like
function useMemoLite(factory, deps) {
  const ref = useRef({ deps: undefined, value: undefined });
  const changed =
    !ref.current.deps ||
    deps.length !== ref.current.deps.length ||
    deps.some((d, i) => !Object.is(d, ref.current.deps[i]));
  if (changed) ref.current = { deps, value: factory() };
  return ref.current.value;
}
const useCallbackLite = (fn, deps) => useMemoLite(() => fn, deps);

// memo-like
function memoLite(Component, areEqual = shallowEqual) {
  let prevProps, prevResult;
  return function Memoized(props) {
    if (prevProps && areEqual(prevProps, props)) return prevResult;
    prevProps = props;
    return (prevResult = Component(props));   // illustrative only; real memo is per-Fiber
  };
}
function shallowEqual(a, b) {
  const ka = Object.keys(a), kb = Object.keys(b);
  return ka.length === kb.length && ka.every((k) => Object.is(a[k], b[k]));
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- `Row` is wrapped in `memo`: React compares previous vs next props **shallowly**; if all equal, it reuses the last output.
- Typing in the input changes `query` → `List` re-renders. `handleSelect` is **stable** (`[]` deps; `setSelected` is stable) so `onSelect` is unchanged; `item` objects are the same references from `items`; thus **Rows for unchanged items skip rendering**.
- `visible` is recomputed only when `items` or `query` changes. (Here it changes on each keystroke, but `selected` changes won't recompute it.)
- With the inline `handleSelect`, `onSelect` is a new reference every render → memo comparison fails → all rows re-render on every keystroke.

**B:** Custom `areEqual` returns `true` to **skip** render. Dangerous: if the comparator ignores a prop that actually changes, UI goes stale. Prefer data shaped so shallow compare works.

**C:** Each line passes a *fresh reference* per render, so `memo`'s shallow comparison always fails. Fixes: hoist constants, `useMemo`/`useCallback`, or pass primitives (e.g., `id`, `label`).

**D:** `ExpensiveTree` is a sibling, not a child of the component that owns `text`. When `SearchBox` state changes, only `SearchBox` re-renders. *Zero memoization, zero risk.* Alternative: the `children` trick (Ch. 1.3).

**E:** Core idea: store last deps+value, compare deps with `Object.is`, recompute on change. `useCallback` is literally `useMemo(() => fn)`. Real React keeps this on the hook list of the Fiber (cursor model from Ch. 1.4-D).

### 4️⃣ Performance & Optimizations

- **Profile first.** DevTools Profiler → record → "Highlight updates" and "Why did this render?". Optimize components that are *both* slow (>~1-2 ms) *and* re-rendering frequently.
- **Hierarchy of fixes:** colocate state → lift content up (`children`) → `memo` expensive leaves → `useMemo`/`useCallback` to make `memo` effective.
- **Primitive props** (`id`, `label`) compare cheaply and avoid needing `useMemo` for objects.
- **Dependency correctness:** missing deps = stale data; extra unstable deps = no caching. Let the lint rule (`react-hooks/exhaustive-deps`) guide you.
- **Avoid `useMemo` for JSX trees** unless proven; prefer component boundaries + `memo`.
- **`useCallback` with changing deps** each render is pure overhead.
- **Lists:** memoize row components; pass `id` + stable handler instead of closures per row (`onSelect(item.id)` inside the row).
- **Context consumers** ignore `memo`; split contexts (Ch. 3.2).
- **Concurrent features:** `useTransition` / `useDeferredValue` keep input responsive while an expensive render is deferred:

  ```jsx
  const deferredQuery = useDeferredValue(query);
  const results = useMemo(() => heavyFilter(items, deferredQuery), [items, deferredQuery]);
  ```
- **Production vs dev:** StrictMode/dev double renders inflate times; profile production builds.
- **React Compiler** (Ch. 5) auto-memoizes; new code can omit manual memoization, but you must understand the model to debug and for legacy codebases.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Difference between `React.memo`, `useMemo`, and `useCallback`?"
> **Ideal:** `memo` memoizes a **component's render** based on shallow prop equality; `useMemo` memoizes a **computed value** between renders; `useCallback` memoizes a **function reference** (= `useMemo(() => fn)`). They work together: `useCallback`/`useMemo` provide stable props so `memo` can skip.

> [!question] Q2: "Should we wrap everything in `useMemo`/`useCallback`? When is it harmful?"
> **Ideal:** No. Memoization has costs (memory, comparisons, complexity, stale-closure risks) and only helps when the skipped work is expensive *and* reference stability actually matters. Pointless if props change every time or the child isn't memoized. Measure with the Profiler; prefer structural fixes first.

> [!question] Q3: "Why does my `memo` component still re-render?"
> **Ideal:** A prop changes identity every render (inline object/array/function, or `children` JSX), a context it consumes changed, or its own state changed. Fix by stabilizing refs, using primitives, or restructuring.

> [!example] Q4 (Coding): "Optimize this list where typing in the parent input re-renders 5,000 rows."
> **Approach:** (1) Move input state into a sibling/child. (2) If the list needs the query, `useDeferredValue(query)` + `memo(Row)` + stable `onSelect` via `useCallback`. (3) Virtualize (4.4). Explain each trade-off and how you'd verify with the Profiler.

> [!example] Q5 (Coding): "Implement `useMemo` / `useCallback` / `React.memo`." → §4.1-E. Call out `Object.is`, deps length checks, per-instance storage.

---

## 4.2 Code Splitting, `React.lazy` & `Suspense`

### 1️⃣ Core Theory

**The problem:** A single JS bundle forces users to download, parse and execute **all** code (every route, modal, chart lib) before the app is interactive → slow **LCP/TTI/INP**.

**Code splitting:** Break the bundle into **chunks** loaded on demand using **dynamic `import()`**, which bundlers (Webpack/Vite/Rspack/esbuild) turn into separate files.

**`React.lazy(() => import('./X'))`:** returns a component that, on first render, triggers the import, **suspends** until loaded, then renders. The module must have a **default export** that is a component.

**`<Suspense fallback={...}>`:** a boundary that shows `fallback` while any descendant is "suspended" (lazy component, `use(promise)`, Suspense-enabled data libs, RSC streaming). It's a **declarative loading state**.

```mermaid
sequenceDiagram
    participant U as User
    participant R as React
    participant N as Network
    U->>R: navigate to /dashboard
    R->>R: render <LazyDashboard/> → throws promise
    R-->>U: show <Suspense fallback/>
    R->>N: fetch dashboard.chunk.js
    N-->>R: chunk loaded
    R-->>U: render Dashboard
```

**Where to split (highest ROI first):**
1. **Routes** (users only need the current page).
2. **Heavy, conditionally-shown components** (modals, rich-text editors, charts, maps, PDF viewers).
3. **Rarely used features** (admin panels, settings).
4. **Heavy third-party libs** via dynamic `import()` inside handlers (e.g., `const { jsPDF } = await import('jspdf')`).

### 2️⃣ Code Implementation

#### A. Route-level splitting

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageSkeleton />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/settings" element={<Settings />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

#### B. Named exports + preloading on intent

```jsx
// Named export workaround
const Chart = lazy(() =>
  import("./Chart").then((m) => ({ default: m.Chart }))
);

// Preload on hover/focus so the click feels instant
const loadEditor = () => import("./Editor");
const Editor = lazy(loadEditor);

function EditButton({ onClick }) {
  return (
    <button onMouseEnter={loadEditor} onFocus={loadEditor} onClick={onClick}>
      Edit
    </button>
  );
}
```

#### C. Error boundary + Suspense (chunk load can fail!)

```jsx
<ErrorBoundary fallback={<p>Failed to load. <button onClick={() => location.reload()}>Retry</button></p>}>
  <Suspense fallback={<Spinner />}>
    <Editor />
  </Suspense>
</ErrorBoundary>
```

#### D. Avoid fallback flash on navigation with transitions

```jsx
import { useTransition } from "react";

function Tabs() {
  const [tab, setTab] = useState("home");
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <button onClick={() => startTransition(() => setTab("reports"))}>
        Reports {isPending && "…"}
      </button>
      <Suspense fallback={<Spinner />}>
        {tab === "reports" ? <Reports /> : <Home />}   {/* old UI stays while chunk loads */}
      </Suspense>
    </>
  );
}
```

#### E. Library-on-demand

```jsx
async function exportPdf() {
  const { jsPDF } = await import("jspdf");   // only loaded when clicked
  const doc = new jsPDF();
  doc.text("Hello", 10, 10);
  doc.save("report.pdf");
}
```

### 3️⃣ Detailed Walkthrough

**A:** Each `lazy(() => import(...))` is evaluated **once** and cached; the bundler emits a chunk per dynamic import. One `Suspense` at the router level shows a skeleton while the matched page chunk downloads. Nested Suspense boundaries allow finer fallbacks (e.g., a sidebar loads while the main content shows its own skeleton).

**B:** `lazy` requires `{default: Component}`; the `.then` adapter maps a named export. Calling `loadEditor()` early only starts the download (module cache means `lazy` reuses it) → reduces perceived latency (**predictive prefetch**).

**C:** Network failures/deploy-invalidated chunk hashes make dynamic imports **reject**; lazy rethrows during render → an **Error Boundary** (Ch. 6.3) is required. Offer retry/reload.

**D:** A normal state update that suspends would swap in the fallback immediately. Wrapping the update in `startTransition` tells React the update is non-urgent: it **keeps showing the old UI** (with `isPending` feedback) until the new tree is ready → no jarring spinners.

**E:** Dynamic import returns a promise; module executes only when needed → keeps heavy libs out of the initial bundle.

### 4️⃣ Performance & Optimizations

- **Analyze bundles:** `vite-bundle-visualizer` / `webpack-bundle-analyzer` / `source-map-explorer`; set budgets in CI.
- **Chunk granularity:** too many tiny chunks → waterfalls/HTTP overhead; too few → big downloads. Group by route/feature; let bundler dedupe shared chunks (`splitChunks`/Rollup manualChunks).
- **Prefetch/preload:** `<link rel="prefetch">` (idle, next navigation), `modulepreload`; webpack magic comments `/* webpackPrefetch: true */`; Vite preloads automatically for dynamic imports.
- **Suspense waterfalls:** nested lazy components load sequentially. Start loading together (preload parent+child chunks), or hoist data fetching to route loaders / RSC.
- **Layout shift:** make fallbacks the same size as content (skeletons) to avoid **CLS**.
- **Tree shaking:** use ESM, named imports (`import { debounce } from 'lodash-es'`, not `import _ from 'lodash'`), mark packages `sideEffects: false`.
- **Don't lazy-load above-the-fold critical UI** (hurts LCP); split below-the-fold/secondary.
- **SSR:** `React.lazy` works with streaming SSR + Suspense in React 18+/19; frameworks (Next.js `dynamic`, Remix/React Router lazy routes) integrate it.
- **Deployments:** old tabs referencing deleted chunk files fail → handle with Error Boundary + reload, keep previous chunks available for a time (immutable hashed assets).
- **Other loading strategies:** image `loading="lazy"`, `fetchpriority`, font `preload`, `content-visibility: auto`, `<script defer>`.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "How does `React.lazy` work with `Suspense`?"
> **Ideal:** `lazy` wraps a dynamic import. On first render it calls the loader; while pending it **throws a promise** (internal mechanism) that the nearest `Suspense` catches and shows the `fallback`. When the promise resolves, React retries rendering and shows the component. Needs a default export; wrap in Error Boundary to handle load failure.

> [!question] Q2: "How would you reduce the initial bundle size of a large React app?"
> **Ideal:** Measure with a bundle analyzer; route-based + component-based splitting; dynamic import heavy libs; tree-shaking & ESM imports; replace heavy deps (moment → date-fns/dayjs); remove dead code; compress (Brotli); caching with hashed filenames; `prefetch` likely next routes; server components (Ch. 7) to ship zero JS for non-interactive parts.

> [!question] Q3: "Suspense fallback keeps flashing when I switch tabs: how to fix?"
> **Ideal:** Wrap the state change in `startTransition`/`useTransition` so React keeps old UI until new content is ready; or use `useDeferredValue`; also position Suspense boundaries thoughtfully.

> [!example] Q4 (Coding): "Implement a route-based lazy-loading router with prefetch on link hover."
> **Approach:** Route map `{path, loader: () => import(...)}`; `lazy` per route; `<PrefetchLink>` calls `loader()` on `onMouseEnter/onFocus` (+ `IntersectionObserver` for visible links); `Suspense` + `ErrorBoundary` around outlet; transition-wrapped navigation.

---

## 4.3 Debouncing & Throttling in React

### 1️⃣ Core Theory

High-frequency events (keystrokes, scroll, resize, mousemove, drag) can trigger **expensive work** (network calls, layout, filtering). Two classic rate-limiters:

| | **Debounce** | **Throttle** |
|---|---|---|
| Behavior | Run **after** activity pauses for `delay` ms | Run **at most once per** `interval` ms |
| Result | Collapses bursts to one call (last) | Regular sampling during a burst |
| Use for | Search-as-you-type, auto-save, validation, window-resize end | Scroll/resize handlers, mousemove, drag, infinite-scroll checks, analytics |
| Variants | leading / trailing / maxWait | leading / trailing |

```mermaid
flowchart LR
    E["Burst of 6 events"] --> D["Debounce: waits for pause, fires ONCE with the last event"]
    E --> T["Throttle: fires every N ms during the burst"]
```

**React-specific pitfalls:**
- Components re-run on every render → a debounced function created **inline in render** is **recreated each render** (new timer state) → debounce never works. It must be **stable**: `useRef`/`useMemo`/`useCallback`.
- Closures can be stale → keep latest callback in a ref.
- Timers must be **cleaned up** on unmount.

**React-native alternatives (concurrent):**
- `useDeferredValue(value)`: React renders the old value first and updates in the background (interruptible), with no fixed delay; ideal for *local* expensive renders.
- `useTransition`: mark non-urgent updates.
- *They don't reduce network calls* (still need debounce/abort for that).

### 2️⃣ Code Implementation

#### A. Vanilla utilities

```js
export function debounce(fn, delay, { leading = false } = {}) {
  let timer;
  function debounced(...args) {
    const callNow = leading && !timer;
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (!leading) fn.apply(this, args);
    }, delay);
    if (callNow) fn.apply(this, args);
  }
  debounced.cancel = () => { clearTimeout(timer); timer = null; };
  return debounced;
}

export function throttle(fn, interval) {
  let last = 0, timer, lastArgs;
  function throttled(...args) {
    const now = Date.now();
    const remaining = interval - (now - last);
    lastArgs = args;
    if (remaining <= 0) {
      clearTimeout(timer); timer = null;
      last = now;
      fn.apply(this, args);
    } else if (!timer) {                     // trailing call
      timer = setTimeout(() => {
        last = Date.now(); timer = null;
        fn.apply(this, lastArgs);
      }, remaining);
    }
  }
  throttled.cancel = () => { clearTimeout(timer); timer = null; };
  return throttled;
}
```

#### B. React hooks

```jsx
import { useRef, useEffect, useMemo, useCallback, useState } from "react";

// Stable debounced function with latest callback
export function useDebouncedCallback(fn, delay) {
  const fnRef = useRef(fn);
  useEffect(() => { fnRef.current = fn; });

  const debounced = useMemo(
    () => debounce((...args) => fnRef.current(...args), delay),
    [delay]
  );
  useEffect(() => () => debounced.cancel(), [debounced]);   // cleanup
  return debounced;
}

export function useThrottledCallback(fn, interval) {
  const fnRef = useRef(fn);
  useEffect(() => { fnRef.current = fn; });
  const throttled = useMemo(
    () => throttle((...args) => fnRef.current(...args), interval),
    [interval]
  );
  useEffect(() => () => throttled.cancel(), [throttled]);
  return throttled;
}

// rAF-throttled scroll position (smoothest for visual work)
export function useScrollY() {
  const [y, setY] = useState(0);
  useEffect(() => {
    let ticking = false;
    const onScroll = () => {
      if (ticking) return;
      ticking = true;
      requestAnimationFrame(() => { setY(window.scrollY); ticking = false; });
    };
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, []);
  return y;
}
```

#### C. Typeahead: debounce + abort + deferred rendering

```jsx
function Typeahead() {
  const [input, setInput] = useState("");
  const [results, setResults] = useState([]);
  const controllerRef = useRef(null);

  const search = useDebouncedCallback(async (q) => {
    controllerRef.current?.abort();                    // cancel previous in-flight request
    if (!q.trim()) return setResults([]);
    controllerRef.current = new AbortController();
    try {
      const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, {
        signal: controllerRef.current.signal,
      });
      setResults(await res.json());
    } catch (e) { if (e.name !== "AbortError") console.error(e); }
  }, 300);

  useEffect(() => () => controllerRef.current?.abort(), []);

  return (
    <>
      <input
        value={input}
        onChange={(e) => { setInput(e.target.value); search(e.target.value); }}
        aria-label="Search"
      />
      <ResultList items={results} />
    </>
  );
}
```

#### D. Local heavy filtering with `useDeferredValue` (no timers)

```jsx
function FilterList({ items }) {
  const [q, setQ] = useState("");
  const deferredQ = useDeferredValue(q);
  const stale = q !== deferredQ;

  const filtered = useMemo(
    () => items.filter((i) => i.name.includes(deferredQ)),
    [items, deferredQ]
  );

  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      <ul style={{ opacity: stale ? 0.6 : 1 }}>{filtered.map(/*...*/)}</ul>
    </>
  );
}
```

### 3️⃣ Detailed Walkthrough

**A: `debounce`:** Closure keeps a `timer`. Each call clears the previous timer and schedules a new one → only the final call in a burst survives. `leading` invokes immediately on the first call of a burst. `.cancel()` allows cleanup.

**A: `throttle`:** Tracks `last` execution; if enough time elapsed → run immediately (leading); otherwise schedule **one trailing** call at the remaining time with the **latest args** so the last event isn't lost.

**B: hooks:**
- `useMemo(() => debounce(...), [delay])` creates **one** debounced function per delay value (stable identity across renders), preserving internal timer state.
- The wrapper calls `fnRef.current`, so the debounced function always runs the **latest** callback (no stale closure) without recreating the timer.
- Effects cancel pending timers on unmount/delay change.
- `useScrollY` uses `requestAnimationFrame` throttling (max once per frame, ~16 ms) and `{passive: true}` so scrolling isn't blocked.

**C:** The input updates instantly (controlled by `input`), while network work is debounced. Before each request, the previous is **aborted**, because debounce reduces *how many* requests; abort handles *out-of-order* responses. Unmount cleanup aborts in-flight request.

**D:** `q` updates urgently (typing stays responsive). `deferredQ` lags and React renders the heavy list in the background; if the user types again, the old background render is discarded. `stale` gives visual feedback.

### 4️⃣ Performance & Optimizations

- **Choose by intent:** *search/validate/save* → debounce; *scroll/resize/drag/mouse* → throttle (or rAF); *expensive local render* → `useDeferredValue`/transition.
- **Don't create inside render:** `onChange={debounce(fn, 300)}` makes a new debounced fn every render → doesn't work.
- **Debounce delay UX:** 200-400 ms for search; use **leading+trailing** for buttons (prevent double-submit), maxWait for auto-save.
- **Cleanup everything** (timers, listeners, aborts) to avoid leaks.
- **Passive listeners** for scroll/touch; prefer **IntersectionObserver** over scroll handlers for visibility checks, **ResizeObserver** over resize events.
- **CSS first:** `scroll-behavior`, sticky positioning, `content-visibility`, `will-change` avoid JS handlers.
- **Cache search responses** (Map keyed by query) and dedupe identical requests.
- **Server protection:** debounce client + rate limit server.
- **Stale closures in debounced functions** are the #1 bug; use the latest-ref pattern.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Debounce vs throttle: explain and give use cases."
> **Ideal:** Debounce waits for quiet then fires once (search box, autosave, resize-end). Throttle fires at a fixed max rate during continuous events (scroll, mousemove, drag, analytics). Mention leading/trailing options.

> [!question] Q2: "Why does `onChange={debounce(handler, 500)}` not work in React?"
> **Ideal:** Each render creates a *new* debounced function with its own timer, so calls aren't coalesced. Create it once (`useMemo`/`useRef`/`useCallback`) and keep the latest handler in a ref; clean up on unmount.

> [!question] Q3: "How do `useDeferredValue` and debouncing differ?"
> **Ideal:** Debounce is time-based and delays the *update*, reducing calls (good for network). `useDeferredValue` is priority-based: React renders urgent updates first and the deferred render in the background, interruptible, with no artificial delay (good for slow local renders). They compose; deferred values don't reduce API requests.

> [!example] Q4 (Coding): "Implement `debounce` with `leading`, `trailing`, `cancel`, `flush`." / "Implement `throttle`."
> → Use §4.3-A. Add `flush` (execute pending immediately), preserve `this` and arguments, discuss `Date.now` vs `performance.now`, and testing with `jest.useFakeTimers()`.

> [!example] Q5 (Coding): "Build an autocomplete input that doesn't show out-of-order results."
> → §4.3-C: debounce + `AbortController` (or request-id guard), loading/empty/error states, keyboard nav (Ch. 8).

---

## 4.4 Windowing / Virtualization for Large Lists

### 1️⃣ Core Theory

**The problem:** Rendering 10,000+ rows creates 10,000+ Fibers and DOM nodes → slow initial render, heavy memory, sluggish layout/paint/scroll, slow reconciliation on updates.

**Virtualization (windowing):** Render **only the items visible in the viewport (plus a small overscan buffer)**, and fake the rest of the scroll height with spacing. DOM node count stays ~constant (e.g., 20-30) regardless of dataset size.

```mermaid
graph TD
    subgraph Scroll Container
      S1["Spacer: top (startIndex × rowHeight)"]
      V["Visible window: items[start .. end] + overscan"]
      S2["Spacer: bottom ((n - end) × rowHeight)"]
    end
```

**Core math (fixed row height `h`, viewport height `H`, scrollTop `t`, total `N`):**
- `startIndex = floor(t / h)`
- `visibleCount = ceil(H / h)`
- `endIndex = min(N - 1, startIndex + visibleCount + overscan)`
- Total scroll height = `N × h`; offset the rendered block with `transform: translateY(startIndex * h)` (or absolute positioning).

**Libraries:** `react-window` (lightweight; fixed/variable size lists & grids: note v2 has a different API than v1's `FixedSizeList`), `react-virtualized` (older, heavier), **TanStack Virtual** (headless, dynamic measurement), `react-virtuoso` (auto-sizing, sticky headers, reverse/chat lists).

**Challenges:** variable heights (need measurement/estimation + caching), dynamic content, sticky headers, keyboard/a11y, "find in page" (Ctrl+F can't see unrendered rows), scroll restoration, infinite loading, bidirectional (chat).

**Alternatives:** pagination, "load more", **CSS `content-visibility: auto`** (skips rendering of offscreen content cheaply, good for medium lists).

### 2️⃣ Code Implementation

#### A. DIY fixed-height virtual list

```jsx
import { useState, useRef, useCallback, memo } from "react";

export default function VirtualList({
  items,
  rowHeight = 40,
  height = 400,
  overscan = 5,
  renderRow,
}) {
  const [scrollTop, setScrollTop] = useState(0);

  const total = items.length;
  const start = Math.max(0, Math.floor(scrollTop / rowHeight) - overscan);
  const visible = Math.ceil(height / rowHeight) + overscan * 2;
  const end = Math.min(total, start + visible);

  const onScroll = useCallback((e) => setScrollTop(e.currentTarget.scrollTop), []);

  const rows = [];
  for (let i = start; i < end; i++) {
    rows.push(
      <div
        key={i}
        style={{ position: "absolute", top: i * rowHeight, height: rowHeight, left: 0, right: 0 }}
        role="row"
        aria-rowindex={i + 1}
      >
        {renderRow(items[i], i)}
      </div>
    );
  }

  return (
    <div
      onScroll={onScroll}
      style={{ height, overflowY: "auto", position: "relative" }}
      role="grid"
      aria-rowcount={total}
    >
      <div style={{ height: total * rowHeight, position: "relative" }}>{rows}</div>
    </div>
  );
}
```

```jsx
// Usage with 100k items
const data = Array.from({ length: 100_000 }, (_, i) => ({ id: i, name: `Item ${i}` }));
<VirtualList items={data} renderRow={(item) => <span>{item.name}</span>} />
```

#### B. Smooth scrolling: rAF throttle + `useDeferredValue`-free approach

```jsx
const onScroll = (e) => {
  const top = e.currentTarget.scrollTop;
  if (rafId.current) return;
  rafId.current = requestAnimationFrame(() => {
    setScrollTop(top);
    rafId.current = null;
  });
};
```

#### C. Variable heights (concept)

```js
// Prefix-sum of heights (measured or estimated) + binary search for start index
const offsets = [0];
for (let i = 0; i < n; i++) offsets[i + 1] = offsets[i] + (heights[i] ?? estimate);

function findStart(scrollTop) {
  let lo = 0, hi = n - 1;
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    offsets[mid + 1] <= scrollTop ? (lo = mid + 1) : (hi = mid);
  }
  return lo;
}
// After rendering a row, measure it (ref callback/ResizeObserver), update heights[i], recompute offsets
```

#### D. Library usage sketch (TanStack Virtual: headless)

```jsx
import { useVirtualizer } from "@tanstack/react-virtual";

function List({ rows }) {
  const parentRef = useRef(null);
  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 48,
    overscan: 8,
  });

  return (
    <div ref={parentRef} style={{ height: 500, overflow: "auto" }}>
      <div style={{ height: virtualizer.getTotalSize(), position: "relative" }}>
        {virtualizer.getVirtualItems().map((v) => (
          <div
            key={v.key}
            data-index={v.index}
            ref={virtualizer.measureElement}      // dynamic height
            style={{ position: "absolute", top: 0, transform: `translateY(${v.start}px)`, width: "100%" }}
          >
            {rows[v.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- `scrollTop` state drives which slice to render. `start` computed from scroll offset minus `overscan` (render extra rows above/below to avoid blank flashes during fast scrolling).
- Outer div is the **scroll viewport** (fixed height, `overflow-y:auto`); inner div has the **full virtual height** (`total * rowHeight`) so the scrollbar behaves as if all rows exist.
- Each rendered row is **absolutely positioned** at `i * rowHeight`. Keys use the item index within the full dataset (stable positions), but prefer item IDs if rows can reorder.
- ARIA roles `grid/row`, `aria-rowcount`, `aria-rowindex` preserve semantics for assistive tech even though most rows aren't in the DOM.
- Only ~`visible` rows exist in DOM at once; 100k items cost the same as 20.

**B:** Scroll events can fire faster than frames; coalescing with rAF means at most one state update per frame.

**C:** With variable heights, offsets form a **prefix sum array**; binary search finds the first row whose bottom edge is below `scrollTop` in O(log n). After measuring, update the cache and offsets (libraries handle correction of scroll anchoring).

**D:** The virtualizer computes the visible range; you render items and position them via `transform` (GPU-friendly). `measureElement` observes real sizes for dynamic rows.

### 4️⃣ Performance & Optimizations

- **Memoize rows** (`memo(Row)`) so scroll-driven re-renders of the list don't re-render unchanged rows; pass stable callbacks.
- **Overscan tuning:** small (3-10) balances blank flicker vs render cost.
- **Use `transform` / absolute positioning**, not changing `margin/top` of a big flow container (avoids layout cost).
- **Avoid heavy row content** (images → lazy-load/`decoding="async"`, avoid effects per row; share one observer/listener).
- **Stable keys** and **item identity**: if row state matters (expanded/selected), store it **by item ID in parent state**, not inside the row, since rows unmount when scrolled away and **local state is lost**.
- **Scroll restoration:** persist `scrollOffset`/`startIndex` in router state.
- **Accessibility:** keyboard navigation (arrow keys, Home/End, PageUp/Down) must scroll *virtually* to offscreen items; manage focus (`aria-activedescendant` or roving tabindex).
- **Infinite scroll:** trigger fetch when `end` is within N rows of `total` (sentinel via IntersectionObserver); append immutably.
- **Large data in memory** still costs RAM: paginate/stream from the server for millions.
- **Alternatives for moderate size (1-5k simple rows):** `content-visibility: auto; contain-intrinsic-size: 40px;` may suffice without JS.
- **Search/find-in-page:** provide in-app search because browser Ctrl+F can't see virtualized rows.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Why does rendering 50,000 list items freeze the page, and how would you fix it?"
> **Ideal:** Huge Fiber tree + DOM nodes → expensive initial render, reconciliation on every update, memory, layout/paint. Fix by **virtualization** (render viewport window + overscan), pagination/infinite scroll, memoized rows, and `content-visibility` for lighter cases.

> [!question] Q2: "How does `react-window` work conceptually? How do you handle variable heights?"
> **Ideal:** Container with total virtual height, compute visible index range from `scrollTop`, render only that slice absolutely positioned with offsets. For variable heights, maintain measured/estimated height cache + prefix sums, binary search for start, update after measuring (ResizeObserver), correct scroll position to prevent jumps. (TanStack Virtual / Virtuoso do this.)

> [!question] Q3: "What are the downsides of virtualization?"
> **Ideal:** Complexity; row-local state loss when unmounted; Ctrl+F and some a11y behaviors; scroll jumpiness with dynamic sizes; SEO/printing; keyboard focus management. Use only when list size warrants it.

> [!example] Q4 (Coding): "Implement a virtualized list component from scratch (fixed height)." → §4.4-A. Follow-ups: *variable height?* (4.4-C), *sticky header?*, *infinite loading?*, *horizontal/grid?*

---

## 🧾 Chapter 4 Cheat-Sheet

| Problem | Tool | Key insight |
|---|---|---|
| Child re-renders needlessly | `memo` + stable props | Shallow `Object.is` comparison on props |
| Expensive calculation | `useMemo` | Cache by deps; not a semantic guarantee |
| Callback identity breaks memo | `useCallback` | `useMemo(() => fn)` |
| Typing re-renders heavy tree | Colocate state / lift content up | Best fix needs no memo |
| Large initial bundle | `lazy` + `Suspense` + dynamic `import()` | Split routes & heavy components |
| Chunk load failure | Error Boundary | Dynamic imports can reject |
| Fallback flash | `useTransition` | Keep old UI during suspend |
| Search/typing API spam | Debounce + abort | Stable function + latest-ref |
| Scroll/resize handlers | Throttle / rAF / observers | Passive listeners |
| Heavy local render | `useDeferredValue` | Priority-based, interruptible |
| Huge lists | Virtualization | Render window only; ID-keyed state |

### 🎯 Chapter 4 Rapid-Fire Practice

1. Profile a list where typing re-renders 2,000 rows; fix using 3 different techniques and compare.
2. Write a `memo` child that keeps re-rendering; find the unstable prop.
3. Implement route-level lazy loading with prefetch-on-hover and an error boundary with retry.
4. Implement `debounce` (leading/trailing/cancel/flush) and `throttle`; test with fake timers.
5. Build a virtual list (fixed height) with overscan, then extend to variable heights.
6. Explain when `useMemo` makes things *slower*.
7. Describe how you'd cut a 2 MB bundle to under 300 KB initial JS.


---

# Chapter 5 React 19 & The Modern Era

> [!info] Chapter goal
> Know what changed in React 19 (and 19.x), *why*, and how it reshapes everyday code: **less manual memoization, less `useEffect`, less boilerplate for forms and data**. Interviewers in 2026 expect you to write modern React by default and to explain the legacy patterns you're replacing.

| Legacy pattern | Modern replacement |
|---|---|
| Manual `useMemo`/`useCallback`/`memo` everywhere | **React Compiler** |
| `useEffect` + `useState` data fetching | `use(promise)` + Suspense, loaders, RSC, TanStack Query |
| `useContext` only at top level | `use(Context)` (conditional OK) |
| Controlled inputs + `onSubmit` + `isLoading` state | `<form action>` + `useActionState` + `useFormStatus` |
| Hand-rolled optimistic UI | `useOptimistic` |
| `forwardRef` | `ref` as a prop |
| `react-helmet` | Native `<title>`, `<meta>`, `<link>` in components |
| `<Context.Provider>` | `<Context>` |

---

## 5.1 The React Compiler: Automatic Memoization

### 1️⃣ Core Theory

**The problem:** Chapter 4's manual memoization is *error-prone* (wrong deps, forgotten wraps, noisy code) and *incomplete* (can't memoize after an early `return`, can't memoize individual JSX fragments cheaply).

**The solution:** The **React Compiler** is a **build-time optimizing compiler** (Babel plugin; also SWC/Vite/Next integrations) that analyzes your components and hooks and **inserts fine-grained memoization automatically**. It reached **stable 1.0** in late 2025.

**How it works (conceptually):**
1. Parses a component into a control-flow/data-flow representation (HIR).
2. Verifies it follows the **Rules of React** (pure render, no mutation of props/state, hooks rules, no ref reads in render).
3. Computes which values depend on which inputs, groups them into **reactive scopes**.
4. Emits code that caches each scope's result in a **per-component cache** (`useMemoCache`, exposed as `_c(n)` from `react/compiler-runtime`) and **recomputes only when its inputs change** (`Object.is`).
5. If a component **violates the rules**, the compiler **skips** it (safe bailout) instead of breaking it.

```mermaid
flowchart LR
    S["Your source (plain React)"] --> A["Compiler: analyze data flow"]
    A --> V{"Follows Rules of React?"}
    V -- "Yes" --> M["Emit cached reactive scopes"]
    V -- "No" --> K["Skip component (unchanged)"]
    M --> O["Optimized output"]
    K --> O
```

**Compared to manual memoization:**

| | Manual | Compiler |
|---|---|---|
| Granularity | Whole component/value you choose | Every JSX element/value/function |
| After early return | ❌ impossible (hooks can't be conditional) | ✅ |
| Dependency correctness | Human (lint helps) | Computed by compiler |
| Code noise | High | None |
| Failure mode | Stale values / ineffective memo | Bails out safely |

**What the compiler does NOT do:**
- Fix **algorithmic** slowness (O(n²) filters), huge DOM, or large bundles.
- Prevent **context consumers** from re-rendering when the context value changes.
- Fix impure components (it skips them).
- Replace virtualization, code splitting, or `useDeferredValue`.

### 2️⃣ Code Implementation

#### A. Setup (Vite)

```bash
npm i -D babel-plugin-react-compiler eslint-plugin-react-hooks
```

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: { plugins: [["babel-plugin-react-compiler", { /* options */ }]] },
    }),
  ],
});
```

Incremental adoption and opt-in/out:

```js
// Only compile functions explicitly marked
["babel-plugin-react-compiler", { compilationMode: "annotation" }]
```

```jsx
function HotPath() {
  "use memo";            // opt this component IN (annotation mode)
  /* ... */
}

function Legacy() {
  "use no memo";         // opt OUT (e.g. while refactoring a rule violation)
  /* ... */
}
```

#### B. Before (manual) vs after (what you write now)

```jsx
// ❌ Pre-compiler style
const Row = memo(function Row({ item, onSelect }) { /* ... */ });

function List({ items, onSelect }) {
  const sorted = useMemo(() => [...items].sort(by("name")), [items]);
  const handle = useCallback((id) => onSelect(id), [onSelect]);
  return sorted.map((i) => <Row key={i.id} item={i} onSelect={handle} />);
}
```

```jsx
// ✅ With React Compiler: write plain code
function Row({ item, onSelect }) { /* ... */ }

function List({ items, onSelect }) {
  const sorted = [...items].sort(by("name"));
  return sorted.map((i) => (
    <Row key={i.id} item={i} onSelect={() => onSelect(i.id)} />
  ));
}
// Compiler caches `sorted` on [items], and each <Row/> element on its inputs.
```

#### C. Conceptual compiled output

```js
import { c as _c } from "react/compiler-runtime";

function List(t0) {
  const $ = _c(4);                          // 4 cache slots for this component
  const { items, onSelect } = t0;
  let sorted;
  if ($[0] !== items) {                     // recompute only when `items` changes
    sorted = [...items].sort(by("name"));
    $[0] = items; $[1] = sorted;
  } else {
    sorted = $[1];
  }
  /* ...same pattern for the JSX, keyed on its inputs... */
}
```

#### D. Code that makes the compiler bail out (fix these)

```jsx
function Bad({ list }) {
  list.push("x");                  // ❌ mutating props
  window.counter++;                // ❌ side effect in render
  const w = ref.current.width;     // ❌ reading ref during render
  if (Math.random() > 0.5) { /*...*/ } // ❌ impure/non-deterministic render
}
```

### 3️⃣ Detailed Walkthrough

- **Setup:** The Babel plugin runs at build time, so **zero new runtime API** for you (small runtime helper `_c`). `eslint-plugin-react-hooks` includes compiler-powered lint rules that surface violations ("this component can't be optimized because...").
- **`compilationMode`:** `"infer"` (default) auto-detects components/hooks; `"annotation"` compiles only functions with `"use memo"`: great for **gradual rollout** in big codebases. `"use no memo"` is the escape hatch.
- **Before/after:** you stop reasoning about identities. The compiler sees `onSelect` and `i.id` as the only inputs to the inline arrow and caches it *per row* with those inputs.
- **Compiled output:** `_c(4)` allocates a cache array living on the component's Fiber. Each reactive scope checks whether its inputs are `!==` the cached ones; if not changed, **return cached value** (same references → child `memo`-like skipping). This is exactly `useMemo` logic generated *everywhere, correctly*.
- **Bailouts:** The compiler can only guarantee correctness for **pure** code. Mutating props, reading refs in render, or mutating non-local values breaks assumptions, so it leaves the component untouched. DevTools shows a **"Memo ✨"** badge on compiled components.

### 4️⃣ Performance & Optimizations

- **Don't delete all existing `useMemo`/`useCallback` blindly.** Compiler preserves them; keeping them is safe. Remove selectively where noise matters.
- **Keep manual memo when:** you need *precise control over effect dependencies* (a memoized value used as a dep must not change unexpectedly), or the compiler bails on that component.
- **Verify wins:** React DevTools Profiler (fewer commits/renders) + "Memo ✨" badges; compare production builds.
- **Library compatibility:** libraries that return **mutable objects** (older MobX/some form libs) or rely on render-time mutation can conflict; test, or `"use no memo"`.
- **Adoption strategy:** upgrade to React 19 → enable lint rules and fix violations → turn on compiler for a directory (annotation mode) → measure → expand.
- **Build time:** adds some compile cost; negligible for most apps.
- **Still design for performance:** colocation, virtualization, splitting, avoiding expensive renders remain essential.
- **Debugging:** compiled code differs from source; source maps work; use the Compiler Playground to inspect output.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is the React Compiler and how does it replace `useMemo`/`useCallback`?"
> **Ideal:** A build-time Babel plugin that analyzes component data flow and auto-memoizes values and JSX at fine granularity using a per-component cache keyed on inputs (`Object.is`). It requires code to follow the Rules of React; otherwise it bails out per component. It reduces manual memoization noise and fixes cases manual hooks can't (post-early-return, granular JSX).

> [!question] Q2: "Does the compiler mean we never think about performance again?"
> **Ideal:** No. It removes *accidental re-render* overhead but not inherently expensive work: big lists (virtualize), heavy computations (algorithms/workers), bundle size (splitting), network waterfalls, context fan-out. It also depends on pure components.

> [!question] Q3: "What kinds of code prevent compilation?"
> **Ideal:** Mutating props/state/shared objects during render, side effects in render, reading/writing `ref.current` in render, conditional hooks, non-idempotent renders. Lint rules surface them; fix or `"use no memo"`.

> [!example] Q4 (Coding): "Given this component with `useCallback`/`memo`, rewrite for compiler-era React and list what stays manual."
> **Approach:** Remove wrappers, keep semantics, move impurity out, keep `useMemo` only where a stable dependency is required by an effect or for truly expensive work you want guaranteed, explain verification (Profiler + badge).

---

## 5.2 The `use()` API: Promises & Context in Render

### 1️⃣ Core Theory

`use(resource)` reads the value of a **Promise** or a **Context** during render.

**Why it exists:** `useEffect`-based fetching starts *after* render (waterfalls, loading flags, races). `use(promise)` lets a component **declaratively await data during render**, integrated with **Suspense** (loading) and **Error Boundaries** (errors) → no manual `isLoading/error` state.

**How it behaves:**
- **Promise:** if pending → component **suspends** (nearest `<Suspense>` shows fallback); when resolved → render continues with the value; if rejected → throws to the nearest **Error Boundary**.
- **Context:** `use(Ctx)` ≈ `useContext(Ctx)`, but...

> [!important] `use` is *not* a normal hook
> It **can be called conditionally and inside loops** (after early returns, in `if`, in `for`), because it doesn't rely on hook call order. But it **cannot be called inside `try/catch`** (suspension works by throwing) and, like hooks, must be called in a component or hook.

> [!warning] The big gotcha: promise identity
> The promise must be **stable across renders**. Creating `fetch(...)` inside a Client Component's render creates a **new promise every render** → suspend → re-render → new promise → infinite loop (React warns about uncached promises). Create the promise **outside render** (parent/Server Component, route loader, module-level/cache layer, or a Suspense-compatible library) and **pass it down**.

```mermaid
sequenceDiagram
    participant P as Parent (creates promise once)
    participant C as Child: use(promise)
    participant S as Suspense
    P->>C: <Child promise={p}/>
    C->>C: use(p) pending → suspend
    C-->>S: show fallback
    Note over C: p resolves
    C->>C: re-render → value available
    C-->>S: show content
```

### 2️⃣ Code Implementation

#### A. Promise created by the parent, consumed with `use`

```jsx
import { use, Suspense, useState } from "react";
import { ErrorBoundary } from "react-error-boundary";

// Tiny cache so identical requests reuse the same promise
const cache = new Map();
function fetchUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetch(`/api/users/${id}`).then((r) => {
      if (!r.ok) throw new Error(`HTTP ${r.status}`);
      return r.json();
    }));
  }
  return cache.get(id);
}

function UserCard({ userPromise }) {
  const user = use(userPromise);               // suspends until resolved
  return <h2>{user.name}</h2>;
}

export default function Profile({ id }) {
  const userPromise = fetchUser(id);            // stable per id thanks to cache
  return (
    <ErrorBoundary fallback={<p role="alert">Could not load user.</p>}>
      <Suspense fallback={<p>Loading…</p>}>
        <UserCard userPromise={userPromise} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

#### B. Conditional context reading (impossible with `useContext`)

```jsx
import { use } from "react";
import { ThemeContext } from "./ThemeContext";

function Heading({ children, withTheme }) {
  if (!withTheme) return <h1>{children}</h1>;   // early return BEFORE use()
  const theme = use(ThemeContext);              // ✅ conditional read
  return <h1 className={theme.heading}>{children}</h1>;
}
```

#### C. Streaming a promise from server to client (preview of Ch. 7)

```jsx
// Server Component
export default async function Page() {
  const commentsPromise = getComments();          // NOT awaited → streaming
  return (
    <>
      <Article />
      <Suspense fallback={<Skeleton />}>
        <Comments commentsPromise={commentsPromise} />
      </Suspense>
    </>
  );
}

// Client Component
"use client";
import { use } from "react";
export function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);          // resolves as stream arrives
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

#### D. Transition-friendly navigation

```jsx
function Search() {
  const [q, setQ] = useState("a");
  const [promise, setPromise] = useState(() => search("a"));
  const [pending, startTransition] = useTransition();

  return (
    <>
      <input value={q} onChange={(e) => {
        setQ(e.target.value);
        startTransition(() => setPromise(search(e.target.value)));  // keep old results visible
      }} />
      <Suspense fallback={<Spinner />}>
        <Results promise={promise} dimmed={pending} />
      </Suspense>
    </>
  );
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- `fetchUser` memoizes the **promise** by id, so re-rendering `Profile` returns the *same promise* → `use` doesn't loop.
- `UserCard` has **no loading/error state code**: Suspense handles pending, ErrorBoundary handles rejection.
- Boundaries wrap the consumer; layout shows fallback only for that region.
- In real apps, this cache is provided by a framework/library (TanStack Query suspense mode, Relay, Next.js, React Router loaders) with invalidation and cleanup (this toy cache grows forever).

**B:** Because `use` is not subject to "call order" rules, it can come after a conditional return. `useContext` would violate the Rules of Hooks here.

**C:** Server starts the query and *doesn't await it*: HTML shell streams immediately; the promise is serialized across the boundary; the client component suspends until data arrives (RSC streaming).

**D:** Wrapping `setPromise` in `startTransition` tells React the new data is non-urgent: it keeps the previous results on-screen (with `pending` hint) instead of replacing with the fallback each keystroke. (Combine with debounce to avoid spamming requests.)

### 4️⃣ Performance & Optimizations

- **Never create the promise in the same component that `use`s it** (Client Components): leads to loops/waterfalls.
- **Avoid waterfalls:** start all independent promises **early (in parallel)** then `use` them, instead of `await`-ing sequentially.

  ```jsx
  const userP = fetchUser(id), postsP = fetchPosts(id);   // kick off together
  ```
- **Cache invalidation & cleanup:** unbounded caches leak; use TTL/LRU or a data library.
- **Error handling:** every Suspense data region needs a nearby Error Boundary (or `.catch` that resolves a fallback value).
- **Suspense granularity:** many small boundaries show progressive content; one huge boundary delays everything.
- **Don't `use` in `try/catch`.** Use Error Boundaries or `promise.catch(...)`.
- **Race conditions disappear** structurally: the rendered promise corresponds to the latest state.
- **Prefer libraries for mutations, caching, retries**: `use` is a *primitive*, not a data layer.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "How is `use()` different from other hooks?"
> **Ideal:** It can be called conditionally/in loops; reads Promises (suspending) or Context; integrates with Suspense/Error Boundaries; can't be used in `try/catch`. It's not order-dependent like `useState`.

> [!question] Q2: "Why can't I do `use(fetch('/api'))` inside a Client Component?"
> **Ideal:** Each render creates a new promise; React sees an unresolved new promise each time, suspends and retries → loop/waterfall. Promises must be cached/stable (created in parent, loader, server component, or via a cache keyed by inputs).

> [!question] Q3: "`use(promise)` vs `useEffect` fetching: trade-offs?"
> **Ideal:** `use` starts earlier (not post-render), gives declarative loading/error via boundaries, avoids isLoading boilerplate and races, enables streaming/SSR. Effects run only on the client after paint, cause waterfalls and need manual cleanup. For production use a data library or framework primitives.

> [!example] Q4 (Coding): "Build a `<Comments>` section that loads in parallel with the article and has independent loading/error states."
> **Approach:** Start both promises at the top, pass to children, separate `Suspense` + `ErrorBoundary` per section, discuss retry (reset key on boundary), transition for pagination.

---

## 5.3 Forms & Actions: `useActionState`, `useFormStatus`, `useOptimistic`

### 1️⃣ Core Theory

**The problem:** A typical form needed: controlled inputs, `onSubmit`, `preventDefault`, `isPending`, `error`, success reset, race handling, optimistic UI: lots of repetitive, bug-prone boilerplate.

**Actions (React 19):** An **Action** is a function (often `async`) used in a **transition** to perform a mutation. React manages the lifecycle: **pending state, errors, optimistic updates, ordering, and form reset** automatically.

**Pieces:**

| API | Purpose | Notes |
|---|---|---|
| `<form action={fn}>` | Pass a function as the action; React calls `fn(formData)` inside a transition | Uncontrolled inputs read via `FormData`; **resets form** after success |
| `useActionState(action, initialState)` | Returns `[state, formAction, isPending]` | `action(prevState, formData)` returns the next state (errors/success) |
| `useFormStatus()` (from `react-dom`) | `{pending, data, method, action}` of the **parent `<form>`** | Must be used in a component **rendered inside** the form |
| `useOptimistic(state, updateFn)` | Returns `[optimisticState, addOptimistic]` | Shows temporary state during the action; **auto-reverts** to real state when action settles |
| `useTransition` | Now supports **async functions** | Basis of actions |

```mermaid
sequenceDiagram
    participant U as User
    participant F as form action
    participant R as React
    participant S as Server/API
    U->>F: submit
    F->>R: start transition (pending = true)
    R->>R: useOptimistic shows temporary UI immediately
    R->>S: await action(formData)
    S-->>R: result (or error)
    R->>R: commit real state, revert optimistic, pending = false
```

**Progressive enhancement:** With Server Actions (Ch. 7) the form works **before JS hydrates**.

### 2️⃣ Code Implementation

#### A. `useActionState` + validation + pending

```jsx
// actions.js
export async function signup(prevState, formData) {
  const email = formData.get("email")?.toString().trim() ?? "";
  const password = formData.get("password")?.toString() ?? "";

  const errors = {};
  if (!/^\S+@\S+\.\S+$/.test(email)) errors.email = "Enter a valid email";
  if (password.length < 8) errors.password = "Min 8 characters";
  if (Object.keys(errors).length) return { ok: false, errors, values: { email } };

  const res = await fetch("/api/signup", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ email, password }),
  });
  if (!res.ok) return { ok: false, errors: { form: "Signup failed" }, values: { email } };

  return { ok: true, errors: {}, values: {} };
}
```

```jsx
// SignupForm.jsx
import { useActionState } from "react";
import { signup } from "./actions";

export default function SignupForm() {
  const [state, formAction, isPending] = useActionState(signup, {
    ok: false, errors: {}, values: {},
  });

  return (
    <form action={formAction} noValidate>
      <label>
        Email
        <input
          name="email"
          type="email"
          defaultValue={state.values.email}              // preserve after action-reset
          aria-invalid={!!state.errors.email}
          aria-describedby="email-err"
        />
      </label>
      <p id="email-err" role="alert">{state.errors.email}</p>

      <label>
        Password
        <input name="password" type="password" aria-invalid={!!state.errors.password} />
      </label>
      <p role="alert">{state.errors.password}</p>

      <SubmitButton />
      {state.errors.form && <p role="alert">{state.errors.form}</p>}
      {state.ok && <p role="status">Welcome aboard! 🎉</p>}
    </form>
  );
}
```

#### B. `useFormStatus` in a reusable submit button

```jsx
import { useFormStatus } from "react-dom";

export function SubmitButton({ children = "Submit" }) {
  const { pending } = useFormStatus();         // reads the PARENT form's status
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? "Submitting…" : children}
    </button>
  );
}
```

#### C. `useOptimistic`: instant UI for a comment list

```jsx
import { useOptimistic, useRef, useState, startTransition } from "react";

export default function Comments({ initial, postComment }) {
  const [comments, setComments] = useState(initial);
  const formRef = useRef(null);

  const [optimistic, addOptimistic] = useOptimistic(
    comments,
    (current, newText) => [
      ...current,
      { id: "tmp-" + crypto.randomUUID(), text: newText, sending: true },
    ]
  );

  async function action(formData) {
    const text = formData.get("text");
    addOptimistic(text);                          // 1) show immediately
    const saved = await postComment(text);        // 2) real request (may throw)
    setComments((c) => [...c, saved]);            // 3) commit real data
    formRef.current?.reset();
  }

  return (
    <>
      <ul>
        {optimistic.map((c) => (
          <li key={c.id} style={{ opacity: c.sending ? 0.5 : 1 }}>
            {c.text} {c.sending && <small>Sending…</small>}
          </li>
        ))}
      </ul>
      <form ref={formRef} action={action}>
        <input name="text" required />
        <SubmitButton>Post</SubmitButton>
      </form>
    </>
  );
}
```

#### D. Button-level actions & manual action in a transition

```jsx
<form action={saveDraft}>
  <input name="title" />
  <button type="submit">Save</button>
  <button formAction={publish}>Publish</button>   {/* different action per button */}
</form>

// Outside a form
const [isPending, startTransition] = useTransition();
<button onClick={() => startTransition(async () => { await deleteItem(id); })}>
  {isPending ? "Deleting…" : "Delete"}
</button>
```

### 3️⃣ Detailed Walkthrough

**A:**
- `signup(prevState, formData)` is a **reducer-like async function**: takes previous state, returns next. Validation errors are *returned*, not thrown (expected outcomes); unexpected exceptions bubble to an Error Boundary.
- `useActionState` wires `formAction` into `<form action>`; React executes it in a transition, sets `isPending`, and updates `state` with the return value.
- **Gotcha:** after a successful action React **resets uncontrolled form fields**. To keep user-entered values after a validation failure, return them and use `defaultValue` (as shown). (You may also use controlled inputs.)
- `aria-invalid`, `aria-describedby`, `role="alert"`: accessible error announcements (Ch. 8).

**B:** `useFormStatus` reads from the **nearest parent `<form>`**: it won't work if called in the same component that renders the `<form>`. That's why `SubmitButton` is a separate component. Great for design-system buttons that auto-disable.

**C:**
- `useOptimistic(comments, reducer)`: derived "optimistic view" of `comments`. `addOptimistic(text)` immediately adds a temp item while the async action runs.
- When the action finishes (success *or* failure), React **drops the optimistic layer and re-renders with the real `comments`**: on success we've appended `saved` (so the temp row is replaced seamlessly); on failure the row disappears automatically (add error UI via `useActionState` or try/catch).
- Must run inside an action/transition (form `action` qualifies).

**D:** `formAction` on `<button>` overrides the form's action → multiple intents without `onClick` hacks. `useTransition` with async function gives pending state for non-form mutations.

### 4️⃣ Performance & Optimizations

- **Fewer renders and state variables:** no `isLoading`/`error` `useState`s; React batches pending/state changes in one transition.
- **Race handling:** actions submitted in sequence are **queued/ordered** by React; avoid manual `AbortController` logic unless needed.
- **Optimistic UI safety:** only for operations with high success probability and reversible; always render an error path. Use temp IDs and reconcile with server IDs (key stability: swapping `tmp-id` → real `id` remounts the row; keep a stable client `key` field if you care).
- **Server validation is mandatory;** client validation is UX. Return structured errors (`{field: message}`).
- **Controlled vs uncontrolled:** use uncontrolled + `FormData` by default (fewer re-renders per keystroke). Use controlled for live validation, masking, dependent fields.
- **Disable double-submit** via `useFormStatus`/`isPending`; also idempotency keys server-side.
- **File uploads:** `formData.get("file")` is a `File`; stream/chunk large uploads; show progress via XHR/fetch streams.
- **Preserve scroll/focus** after action; manage focus to the first error (`useEffect` on `state.errors`).
- **Avoid `useFormStatus` in the form component itself;** it returns `pending: false`.
- **Interop with form libs:** React Hook Form/Formik still valid for complex dynamic forms; Actions complement them (submit handler).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is a React Action and what problems does it solve?"
> **Ideal:** A function executed inside a transition (async supported) for mutations; React handles pending state, errors (via Error Boundaries), ordering, optimistic updates and form reset. It replaces repetitive `isLoading/error/onSubmit` boilerplate and enables progressive enhancement with Server Actions.

> [!question] Q2: "Explain `useActionState`, `useFormStatus`, and `useOptimistic`: when does each apply?"
> **Ideal:** `useActionState` → holds the result state of an action + `formAction` + `isPending` (validation/errors/success). `useFormStatus` → child components read parent form's pending status (submit buttons). `useOptimistic` → show immediate temporary state while an async action is in flight, auto-revert afterward.

> [!question] Q3: "Why does my `useFormStatus` always return `pending: false`?"
> **Ideal:** It must be called from a component rendered *inside* the `<form>`; calling it in the component that renders the form reads no parent form.

> [!question] Q4: "My inputs clear after a failed submit. Why?"
> **Ideal:** React resets uncontrolled forms after an action. Return submitted values in state and use `defaultValue`, or use controlled inputs.

> [!example] Q5 (Coding): "Build a Todo list with optimistic add/toggle/delete and error rollback."
> **Approach:** `useOptimistic` with a reducer handling `{type:'add'|'toggle'|'delete'}`; actions call API inside transitions; on failure show toast and let optimistic layer revert; temp IDs; disable controls while pending; mention server idempotency and ordering.

---

## 5.4 `ref` as a Prop & Document Metadata (plus other React 19 changes)

### 1️⃣ Core Theory

#### `ref` as a standard prop
In React ≤18, `ref` was **stripped** from props (special-cased), forcing `forwardRef`. In React 19 **function components receive `ref` as a normal prop**. Less wrapper code, simpler TypeScript types, easier composition. Ref callbacks may also return **cleanup functions**.

#### Document Metadata
React 19 renders `<title>`, `<meta>`, and `<link>` **anywhere in the tree** and **hoists them into `<head>`** automatically (works with SSR, streaming, and CSR). The component that knows the data (e.g., a product page) can own its SEO tags: no `react-helmet`.

#### Stylesheets & scripts
- `<link rel="stylesheet" href precedence="default">` → React **orders**, **dedupes**, and (with Suspense) **waits for load** before revealing content (prevents FOUC).
- `<script async src>` can be rendered in any component and is **deduplicated**.
- Resource hints via `react-dom` APIs: `preload`, `preinit`, `preconnect`, `prefetchDNS`.

#### Other notable changes (know these for interviews)
| Change | Detail |
|---|---|
| `<Context>` as provider | `<ThemeContext value={...}>` replaces `.Provider` |
| Removed APIs | `propTypes` & `defaultProps` on function components (use TS + default params), string refs, legacy Context, `ReactDOM.render/hydrate` (use `createRoot/hydrateRoot`), `react-test-renderer` deprecated; `act` imported from `react` |
| Better errors | Single deduplicated error report; hydration mismatch **diffs**; `onCaughtError`/`onUncaughtError`/`onRecoverableError` root options |
| `useDeferredValue(value, initial)` | Optional initial value to render first |
| Custom Elements | Full support (props vs attributes) |
| **19.2:** `<Activity>` | Hide/restore UI while **preserving state** & unmounting effects |
| **19.2:** `useEffectEvent` | Non-reactive event logic inside effects (Ch. 2.3) |

### 2️⃣ Code Implementation

#### A. `ref` prop: components & composition

```jsx
function Input({ ref, label, ...rest }) {
  return <label>{label}<input ref={ref} {...rest} /></label>;
}

function Form() {
  const emailRef = useRef(null);
  return (
    <>
      <Input ref={emailRef} label="Email" name="email" />
      <button type="button" onClick={() => emailRef.current?.focus()}>Focus</button>
    </>
  );
}
```

```jsx
// Expose a narrow imperative API (still valid in 19)
function Player({ ref, src }) {
  const video = useRef(null);
  useImperativeHandle(ref, () => ({
    play: () => video.current.play(),
    pause: () => video.current.pause(),
  }), []);
  return <video ref={video} src={src} />;
}
```

#### B. Metadata co-located with the page

```jsx
function ProductPage({ product }) {
  return (
    <article>
      <title>{product.name} | MyShop</title>
      <meta name="description" content={product.summary} />
      <meta property="og:image" content={product.image} />
      <link rel="canonical" href={`https://myshop.com/p/${product.slug}`} />

      <h1>{product.name}</h1>
      {/* ...content... */}
    </article>
  );
}
```

#### C. Stylesheets, scripts & resource hints

```jsx
import { preload, preconnect } from "react-dom";

function Chart() {
  preconnect("https://cdn.example.com");
  preload("https://cdn.example.com/chart-font.woff2", { as: "font", crossOrigin: "anonymous" });

  return (
    <Suspense fallback={<Skeleton />}>
      <link rel="stylesheet" href="/chart.css" precedence="default" />  {/* Suspends until loaded */}
      <script async src="https://cdn.example.com/analytics.js" />        {/* deduped */}
      <ChartCanvas />
    </Suspense>
  );
}
```

#### D. Migration snippets

```jsx
// forwardRef → ref prop
-const Input = forwardRef((props, ref) => <input ref={ref} {...props} />);
+const Input = ({ ref, ...props }) => <input ref={ref} {...props} />;

// defaultProps → default params
-Button.defaultProps = { variant: "primary" };
+function Button({ variant = "primary" }) { /* ... */ }

// Provider
-<ThemeContext.Provider value={v}>
+<ThemeContext value={v}>

// ReactDOM.render → createRoot
-ReactDOM.render(<App />, el);
+createRoot(el).render(<App />);
```

#### E. `<Activity>` (19.2) preserving tab state

```jsx
import { Activity } from "react";

function Tabs({ tab }) {
  return (
    <>
      <Activity mode={tab === "inbox" ? "visible" : "hidden"}><Inbox /></Activity>
      <Activity mode={tab === "drafts" ? "visible" : "hidden"}><Drafts /></Activity>
    </>
  );
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- `ref` is destructured from props like `label`. If you spread `...rest`, make sure `ref` is not duplicated; it's extracted first.
- `useImperativeHandle(ref, factory, deps)` replaces the exposed value with a **limited API**, encapsulating internals (preferred over exposing the raw DOM node for complex widgets).

**B:**
- Tags render *in place* in JSX but React **hoists** them into `<head>`. Multiple components may render `<title>`: the **last rendered/deepest wins**, keeping route-level control simple.
- Works on server (streamed into head early) and client (updates `document.title`).
- For complex SEO needs, frameworks provide `metadata`/`head` APIs (Next.js `generateMetadata`, React Router `meta`), but native tags cover many cases.

**C:**
- `precedence` tells React where the stylesheet sits relative to others (ordering for cascade) and enables **dedupe** if multiple components request the same href.
- Inside `Suspense`, React **suspends until the stylesheet loads**, so users never see unstyled content.
- `preconnect`/`preload` start network work *early* (during render), improving LCP.

**D:** Each snippet is mechanical (codemods exist). Note `defaultProps` for **class** components still works.

**E:** `Activity mode="hidden"` hides UI (`display: none`), **keeps state**, and **unmounts effects** (cleanups run), so hidden tabs don't keep subscriptions/timers alive; it also lets React **pre-render** likely-next UI at low priority.

### 4️⃣ Performance & Optimizations

- **Metadata hoisting** removes `react-helmet`/`react-helmet-async` dependency and its re-render overhead.
- **Preload critical resources** during render (hero image/font) but don't overdo it, since competing preloads slow critical ones. Use `fetchPriority="high"` for LCP image.
- **Stylesheet precedence** prevents FOUC and duplicate downloads; keep critical CSS inline for first paint when possible.
- **`ref` cleanup callbacks** replace extra effects for observers (less code, fewer renders).
- **`Activity`** retains scroll/inputs state across tab switches without paying for background effects; renders hidden content at lower priority.
- **Hydration:** fix mismatches (dates, `Math.random`, `typeof window`) since React 19 diffs help find them; mismatches force client re-render of subtrees.
- **Custom error reporting:** wire `onUncaughtError`/`onCaughtError` to Sentry in `createRoot(root, {...})`.
- **Migration risk:** check libraries relying on `forwardRef`/`defaultProps` types; upgrade deps; run codemods (`npx codemod@latest react/19/migration-recipe`).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What changed regarding `ref` in React 19? Why?"
> **Ideal:** `ref` is a regular prop for function components, so `forwardRef` isn't needed; reduces wrapper boilerplate and simplifies types. Ref callbacks can return cleanup functions. `forwardRef` remains temporarily but will be deprecated.

> [!question] Q2: "How do you manage `<title>`/meta tags in React 19 without react-helmet?"
> **Ideal:** Render `<title>`, `<meta>`, `<link>` directly in any component; React hoists them into `<head>` on server and client, handles ordering/dedup. Frameworks add route-level metadata APIs on top.

> [!question] Q3: "Name five breaking/notable changes in React 19."
> **Ideal:** Actions & new form hooks, `use()`, `ref` as prop, `<Context>` provider, removal of `propTypes`/`defaultProps` (function comps)/string refs/legacy context/`ReactDOM.render`, document metadata & resource APIs, better error reporting, compiler (companion), Server Components stable, `act` from `react`.

> [!example] Q4 (Coding): "Migrate this `forwardRef` + `defaultProps` + `Provider` component to React 19 style and add per-page `<title>`."
> **Approach:** Use §5.4-D snippets; mention codemods and verifying types.

---

## 🧾 Chapter 5 Cheat-Sheet

| Topic | One-liner |
|---|---|
| React Compiler | Build-time auto-memoization; needs pure components; bails out safely |
| `"use no memo"` | Opt-out escape hatch; `compilationMode: "annotation"` for gradual adoption |
| `use(promise)` | Suspends until resolved; promise must be stable (not created in render) |
| `use(Context)` | Like `useContext` but conditional-friendly |
| `<form action={fn}>` | Function actions run in transitions; uncontrolled inputs → `FormData` |
| `useActionState` | `[state, formAction, isPending]`; action = `(prev, formData) => next` |
| `useFormStatus` | Parent form's pending status; call from a child component |
| `useOptimistic` | Temp UI during action; auto-reverts when it settles |
| `ref` prop | No `forwardRef`; ref callbacks can return cleanup |
| Metadata | `<title>/<meta>/<link>` hoisted to `<head>` automatically |
| `<Activity>` (19.2) | Hide UI, preserve state, pause effects |

### 🎯 Chapter 5 Rapid-Fire Practice

1. Enable the compiler in annotation mode, fix lint violations, verify with the Profiler badge.
2. Implement a data-loading component with `use()` + Suspense + ErrorBoundary and a stable promise cache.
3. Build a signup form with `useActionState`, accessible errors, and preserved values after failures.
4. Add optimistic "like" with rollback on error using `useOptimistic`.
5. Convert a `forwardRef`/`defaultProps`/`Provider` component to React 19.
6. Explain why `useFormStatus` must live in a child of the form.
7. Why does `use(fetch(...))` in a Client Component loop forever?


---

# Chapter 6 Architecture, State Management & Routing

> [!info] Chapter goal
> Make **architectural decisions** you can defend: where state lives, which tool to choose, how the app navigates, how it fails gracefully, and which composition pattern to apply. Staff-level system-design and "design a frontend" rounds live here.

```mermaid
flowchart TD
    Q["What kind of state?"] --> L["Local UI state (open/closed, input text)"]
    Q --> S["Shared client state (cart, filters, wizard)"]
    Q --> R["Server state (users, posts: remote, cacheable)"]
    Q --> U["URL state (page, filters, tab)"]
    Q --> F["Form state"]
    L --> L1["useState / useReducer"]
    S --> S1["Context (low freq) / Zustand / Redux Toolkit / Jotai"]
    R --> R1["TanStack Query / RTK Query / SWR / RSC loaders"]
    U --> U1["Router (search params, path params)"]
    F --> F1["Actions / React Hook Form"]
```

> [!tip] The senior-level insight
> **Most "global state" problems are actually server-state or URL-state problems.** Separate them first; the remaining client state is usually small.

---

## 6.1 Global State: Context API vs Redux Toolkit vs Zustand

### 1️⃣ Core Theory

| | **Context + hooks** | **Redux Toolkit (RTK)** | **Zustand** |
|---|---|---|---|
| Nature | DI mechanism (not a store) | Predictable, centralized store (Flux) | Tiny hook-based external store |
| Update model | `useState`/`useReducer` in a Provider | Dispatch actions → reducers (Immer inside) | Call `set()` in actions; no providers needed |
| Subscription | **All consumers re-render** on value change | `useSelector(selector)` re-renders only if selected slice changes | `useStore(selector)` same |
| Boilerplate | Low | Medium (much improved vs old Redux) | Very low |
| Devtools / time-travel | ❌ | ✅ excellent | ✅ via middleware |
| Middleware / side effects | ❌ | ✅ thunks, listener middleware, RTK Query | ✅ middleware (persist, immer, devtools) |
| Outside React access | ❌ | ✅ `store.getState()` | ✅ `useStore.getState()` |
| Bundle size | 0 | ~10-15 KB+ | ~1 KB |
| Best for | Theme, auth user, locale, DI of services | Large teams/apps, complex flows, strict conventions, audit/logging | Mid-size apps, fast iteration, UI/client state |

**Under the hood:** Redux and Zustand are **external stores** exposing `getState`, `setState/dispatch`, `subscribe`; React binds via **`useSyncExternalStore`** (tear-free in concurrent rendering). **Selectors** let components subscribe to *slices*, which is the key perf difference vs Context.

**Decision guide:**
1. Is it **server data**? → TanStack Query / RTK Query / RSC. Not global state.
2. Is it **URL-representable** (filters, page, selected tab)? → router.
3. Is it local to one subtree? → lift state / composition / Context scoped low.
4. Low-frequency & app-wide? → Context.
5. Shared, frequently updated, cross-tree? → **Zustand** (simple) or **RTK** (large org, strict patterns, heavy devtools/middleware needs).
6. Atomic derived graphs with fine-grained dependencies? → **Jotai/Recoil-style** atoms.

### 2️⃣ Code Implementation

#### A. Redux Toolkit: slice + async thunk + typed usage

```jsx
// store.js
import { configureStore, createSlice, createAsyncThunk, createSelector } from "@reduxjs/toolkit";

export const fetchTodos = createAsyncThunk("todos/fetch", async (_, { rejectWithValue, signal }) => {
  const res = await fetch("/api/todos", { signal });
  if (!res.ok) return rejectWithValue(`HTTP ${res.status}`);
  return res.json();
});

const todosSlice = createSlice({
  name: "todos",
  initialState: { items: [], status: "idle", error: null, filter: "all" },
  reducers: {
    added: (state, { payload }) => { state.items.push({ id: crypto.randomUUID(), text: payload, done: false }); },
    toggled: (state, { payload: id }) => {
      const t = state.items.find((t) => t.id === id);
      if (t) t.done = !t.done;                         // "mutation" is safe: Immer
    },
    filterChanged: (state, { payload }) => { state.filter = payload; },
  },
  extraReducers: (b) =>
    b
      .addCase(fetchTodos.pending, (s) => { s.status = "loading"; })
      .addCase(fetchTodos.fulfilled, (s, { payload }) => { s.status = "succeeded"; s.items = payload; })
      .addCase(fetchTodos.rejected, (s, { payload, error }) => { s.status = "failed"; s.error = payload ?? error.message; }),
});

export const { added, toggled, filterChanged } = todosSlice.actions;

export const store = configureStore({ reducer: { todos: todosSlice.reducer } });

// Memoized selector: recomputes only when inputs change
export const selectVisibleTodos = createSelector(
  [(s) => s.todos.items, (s) => s.todos.filter],
  (items, filter) =>
    filter === "all" ? items : items.filter((t) => (filter === "done" ? t.done : !t.done))
);
```

```jsx
// main.jsx
import { Provider, useSelector, useDispatch } from "react-redux";
createRoot(root).render(<Provider store={store}><App /></Provider>);

// TodoList.jsx
function TodoList() {
  const todos = useSelector(selectVisibleTodos);   // re-renders only if result changes
  const dispatch = useDispatch();
  useEffect(() => { const p = dispatch(fetchTodos()); return () => p.abort(); }, [dispatch]);
  return todos.map((t) => (
    <label key={t.id}>
      <input type="checkbox" checked={t.done} onChange={() => dispatch(toggled(t.id))} />
      {t.text}
    </label>
  ));
}
```

#### B. Zustand: store, selectors, middleware

```jsx
// useCartStore.js
import { create } from "zustand";
import { persist, devtools } from "zustand/middleware";
import { immer } from "zustand/middleware/immer";
import { useShallow } from "zustand/react/shallow";

export const useCartStore = create(
  devtools(
    persist(
      immer((set, get) => ({
        items: [],
        add: (item) =>
          set((s) => {
            const found = s.items.find((i) => i.id === item.id);
            found ? (found.qty += 1) : s.items.push({ ...item, qty: 1 });
          }),
        remove: (id) => set((s) => { s.items = s.items.filter((i) => i.id !== id); }),
        total: () => get().items.reduce((sum, i) => sum + i.price * i.qty, 0),
        clear: () => set({ items: [] }),
      })),
      { name: "cart" }                        // localStorage persistence
    )
  )
);
```

```jsx
// Components subscribe to slices only
function CartCount() {
  const count = useCartStore((s) => s.items.reduce((n, i) => n + i.qty, 0)); // primitive ⇒ cheap
  return <span>{count}</span>;
}

function CartActions() {
  // Select multiple stable values: useShallow avoids infinite loops/re-renders from new objects
  const { add, clear } = useCartStore(useShallow((s) => ({ add: s.add, clear: s.clear })));
  return <button onClick={clear}>Clear</button>;
}

// Outside React (e.g., in an API interceptor)
useCartStore.getState().clear();
```

#### C. Build mini-Zustand (interview classic)

```jsx
import { useSyncExternalStore } from "react";

export function create(initializer) {
  let state;
  const listeners = new Set();

  const setState = (partial) => {
    const next = typeof partial === "function" ? partial(state) : partial;
    if (!Object.is(next, state)) {
      const prev = state;
      state = { ...state, ...next };          // shallow merge
      listeners.forEach((l) => l(state, prev));
    }
  };
  const getState = () => state;
  const subscribe = (l) => (listeners.add(l), () => listeners.delete(l));

  state = initializer(setState, getState);

  function useStore(selector = (s) => s) {
    return useSyncExternalStore(subscribe, () => selector(state), () => selector(state));
  }
  useStore.getState = getState;
  useStore.setState = setState;
  useStore.subscribe = subscribe;
  return useStore;
}
```

#### D. Context for what it's good at (auth)

```jsx
const AuthContext = createContext(null);
export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, login: setUser, logout: () => setUser(null) }), [user]);
  return <AuthContext value={value}>{children}</AuthContext>;
}
```

#### E. Server state is *not* Redux's job: TanStack Query sketch

```jsx
const { data, isPending, error } = useQuery({
  queryKey: ["todos", filter],
  queryFn: ({ signal }) => fetch(`/api/todos?f=${filter}`, { signal }).then((r) => r.json()),
  staleTime: 30_000,
});
const qc = useQueryClient();
const mutation = useMutation({
  mutationFn: addTodo,
  onSuccess: () => qc.invalidateQueries({ queryKey: ["todos"] }),
});
```

### 3️⃣ Detailed Walkthrough

**A (RTK):**
- `createSlice` generates action creators and the reducer; **Immer** lets you write "mutating" code that produces immutable updates.
- `createAsyncThunk` dispatches `pending/fulfilled/rejected` actions automatically; `signal` supports aborting; `rejectWithValue` carries typed errors.
- `configureStore` sets up devtools, thunk middleware, and dev-time immutability/serializability checks.
- `createSelector` memoizes derived data: `useSelector` compares results by reference, so returning a **new filtered array every call** (without memoization) would re-render on *every* store update.
- `useEffect` returns `p.abort()` as cleanup to cancel in-flight thunks.

**B (Zustand):**
- A store is a hook created by `create`. No Provider required (module-level singleton).
- Middleware composes: `immer` (mutative syntax), `persist` (storage), `devtools`.
- `useCartStore(selector)` subscribes to just that slice; `CartCount` re-renders only when the computed count changes.
- Selecting an **object literal** creates a new reference each time, so wrap with `useShallow` (shallow-compares keys) or select primitives separately.
- `getState()` allows non-React code access.

**C (mini-Zustand):** Holds `state` in closure, notifies subscribers on change. `useSyncExternalStore(subscribe, getSnapshot)` re-renders when `getSnapshot()` result changes (`Object.is`). Selector returns slices; **snapshot must be referentially stable for unchanged state** or you get infinite loops.

**D:** Auth is read-mostly and rarely changes → Context is perfect; memoized value avoids needless consumer updates.

**E:** TanStack Query handles caching, dedupe, background refetch, retries, pagination, invalidation: things that people painfully re-implement in Redux. Query keys are **dependency arrays for server state**.

### 4️⃣ Performance & Optimizations

- **Selector discipline:** select the **smallest slice**; return primitives or stable references; memoize derived arrays/objects (`createSelector`, `useShallow`).
- **Normalize** entities (`createEntityAdapter` in RTK) for O(1) updates and fewer re-renders.
- **Split stores** (Zustand) by domain or use slices pattern; avoid one monolith updated at 60 Hz.
- **High-frequency state** (drag, cursor, animation) belongs in refs/local state/transient subscriptions (`subscribe` outside React), not in a global store that notifies everything.
- **Serializable state** (RTK): don't store class instances, promises, functions (breaks devtools/persistence/SSR hydration).
- **SSR/RSC:** global singletons are shared across requests on the server → **create a store per request** (Redux) to avoid data leaks; avoid module-level Zustand state on the server for user-specific data.
- **Persistence:** version your persisted schema (`persist` `version` + `migrate`) to avoid breaking returning users; don't persist secrets.
- **Dev ergonomics:** Redux DevTools, action logs, time-travel are real productivity gains for large teams.
- **Avoid premature global state:** each global value is an implicit dependency that complicates testing and reasoning.
- **Optimistic updates & cache sync** belong to the server-state layer (TanStack Query `onMutate`) or RTK Query.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Context vs Redux vs Zustand: how do you choose?"
> **Ideal:** Classify the state first (server, URL, local, shared client). Context for low-frequency DI (theme/auth/locale) since all consumers re-render. Zustand for lightweight shared client state with selector subscriptions and minimal boilerplate. RTK for large codebases needing strict conventions, devtools/time-travel, middleware, normalized entities and RTK Query. Server data → TanStack Query/RTK Query/RSC regardless.

> [!question] Q2: "Why do Redux/Zustand scale better than Context for frequently-changing state?"
> **Ideal:** They are external stores with **selector-based subscriptions** via `useSyncExternalStore`; only components whose selected slice changed re-render. Context re-renders every consumer on any value change and lacks selectors.

> [!question] Q3: "What is `useSyncExternalStore` and why does it exist?"
> **Ideal:** Official primitive to subscribe React components to external mutable sources safely under concurrent rendering (prevents **tearing**: different components reading different versions of data during one render). Requires `subscribe` and a `getSnapshot` returning referentially stable values.

> [!question] Q4: "What is normalized state and why?"
> **Ideal:** Store entities in `{byId, allIds}` (like a DB) to avoid duplication and deep nesting → O(1) lookups/updates, consistent edits, fewer re-renders.

> [!example] Q5 (Coding): "Implement a tiny Redux (`createStore`, `dispatch`, `subscribe`) and `useSelector`."
> ```js
> export function createStore(reducer, preloaded) {
>   let state = preloaded; const subs = new Set();
>   return {
>     getState: () => state,
>     dispatch(action) { state = reducer(state, action); subs.forEach((s) => s()); return action; },
>     subscribe: (fn) => (subs.add(fn), () => subs.delete(fn)),
>   };
> }
> export const useSelector = (store, sel) =>
>   useSyncExternalStore(store.subscribe, () => sel(store.getState()));
> ```
> **Follow-ups:** middleware (`applyMiddleware` = function composition), thunks (dispatch accepts functions), selectors memoization, devtools, `combineReducers`.

---

## 6.2 Routing Patterns (React Router v6+)

### 1️⃣ Core Theory

**Client-side routing:** In an SPA, the router intercepts navigation, updates the URL via the **History API** (`pushState`/`popstate`), and renders different components **without a full page reload**.

**Why a router (vs conditional rendering):** deep-linkable URLs, back/forward buttons, nested layouts, code splitting per route, data loading per route, SEO (with SSR), shareable state.

**React Router v6 → v7 key ideas** (v7 merged Remix features; package is `react-router`, v6 is `react-router-dom`; the APIs below are the same concepts, imports differ):

| Concept | API |
|---|---|
| Route config | `createBrowserRouter([...])` + `<RouterProvider>` ("data router") or `<Routes>/<Route>` |
| Nested routes & layouts | `children` routes + `<Outlet />` |
| Navigation | `<Link>`, `<NavLink>` (active styling), `useNavigate`, `redirect()` |
| URL params | `useParams()` (`/users/:id`), `useSearchParams()` (`?q=`) |
| Data loading | route `loader` (runs **before render**, parallel for nested routes) |
| Mutations | route `action` + `<Form>` (revalidates loaders automatically) |
| Errors | `errorElement` per route; `useRouteError()` |
| Code splitting | route `lazy` |
| Pending UI | `useNavigation()`, `useFetcher()` |

```mermaid
graph TD
    Root["/ RootLayout (Navbar + Outlet)"] --> Home["index → Home"]
    Root --> Dash["dashboard → DashboardLayout"]
    Dash --> DIdx["index → Overview"]
    Dash --> DSet["settings → Settings"]
    Root --> Users["users/:id → UserDetail (loader)"]
    Root --> NF["* → NotFound"]
```

**Why loaders matter:** They eliminate **render-then-fetch waterfalls**. Parent and child route loaders run **in parallel** as soon as navigation starts, and the UI can stay on the old page (with pending indicators) until data arrives.

### 2️⃣ Code Implementation

#### A. Data router with nested routes, loaders, actions, lazy and error handling

```jsx
// router.jsx
import { createBrowserRouter, redirect } from "react-router-dom";   // v7: from "react-router"
import RootLayout from "./layouts/RootLayout";

export const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    errorElement: <RootError />,
    children: [
      { index: true, element: <Home /> },

      {
        path: "users/:userId",
        loader: async ({ params, request }) => {
          const res = await fetch(`/api/users/${params.userId}`, { signal: request.signal });
          if (res.status === 404) throw new Response("Not found", { status: 404 });
          if (!res.ok) throw new Error("Failed to load user");
          return res.json();
        },
        lazy: async () => {
          const { UserDetail } = await import("./pages/UserDetail");
          return { Component: UserDetail };                          // code-split route
        },
        errorElement: <UserError />,
      },

      {
        path: "dashboard",
        loader: requireAuth,                                          // route guard
        children: [
          { index: true, element: <Overview /> },
          {
            path: "settings",
            element: <Settings />,
            action: async ({ request }) => {                          // handles <Form method="post">
              const data = Object.fromEntries(await request.formData());
              await saveSettings(data);
              return redirect("/dashboard");
            },
          },
        ],
      },

      { path: "*", element: <NotFound /> },
    ],
  },
]);

async function requireAuth({ request }) {
  const user = await getUser();
  if (!user) {
    const url = new URL(request.url);
    throw redirect(`/login?from=${encodeURIComponent(url.pathname + url.search)}`);
  }
  return user;
}
```

```jsx
// main.jsx
import { RouterProvider } from "react-router-dom";   // v7: from "react-router/dom"
createRoot(root).render(<RouterProvider router={router} />);
```

#### B. Layout with `Outlet`, `NavLink` and pending UI

```jsx
import { Outlet, NavLink, useNavigation } from "react-router-dom";

export default function RootLayout() {
  const navigation = useNavigation();                // "idle" | "loading" | "submitting"
  return (
    <>
      <nav aria-label="Main">
        <NavLink to="/" end className={({ isActive }) => (isActive ? "active" : "")}>Home</NavLink>
        <NavLink to="/dashboard">Dashboard</NavLink>
      </nav>
      {navigation.state === "loading" && <TopProgressBar />}
      <main><Outlet /></main>
    </>
  );
}
```

#### C. Reading data, params, and search params

```jsx
import { useLoaderData, useParams, useSearchParams, Form } from "react-router-dom";

function UserDetail() {
  const user = useLoaderData();                       // data from the loader
  const { userId } = useParams();
  const [params, setParams] = useSearchParams();
  const tab = params.get("tab") ?? "overview";

  return (
    <>
      <h1>{user.name} (#{userId})</h1>
      <button onClick={() => setParams({ tab: "posts" })}>Posts</button>
      <Form method="post"><button>Follow</button></Form>  {/* hits route action, then revalidates */}
      <p>Current tab: {tab}</p>
    </>
  );
}
```

#### D. Declarative (non-data) router & protected routes

```jsx
function ProtectedRoute({ children }) {
  const { user } = useAuth();
  const location = useLocation();
  return user ? children : <Navigate to="/login" replace state={{ from: location }} />;
}

<Routes>
  <Route path="/login" element={<Login />} />
  <Route element={<ProtectedRoute><AppShell /></ProtectedRoute>}>
    <Route path="/" element={<Home />} />
  </Route>
</Routes>
```

#### E. Mini router (interview whiteboard)

```jsx
import { createContext, useContext, useState, useEffect } from "react";

const RouterCtx = createContext();

export function Router({ children }) {
  const [path, setPath] = useState(location.pathname);
  useEffect(() => {
    const onPop = () => setPath(location.pathname);
    window.addEventListener("popstate", onPop);
    return () => window.removeEventListener("popstate", onPop);
  }, []);
  const navigate = (to) => { history.pushState({}, "", to); setPath(to); };
  return <RouterCtx value={{ path, navigate }}>{children}</RouterCtx>;
}

export function Route({ path, children }) {
  const { path: current } = useContext(RouterCtx);
  return current === path ? children : null;
}

export function Link({ to, children }) {
  const { navigate } = useContext(RouterCtx);
  return <a href={to} onClick={(e) => { e.preventDefault(); navigate(to); }}>{children}</a>;
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- Route objects form a tree. A URL like `/dashboard/settings` matches **parent + child** → both layouts/loaders participate.
- `loader` receives `{params, request}`; throwing a `Response` triggers the route's `errorElement` (404-style); `request.signal` aborts the fetch if the user navigates away (race safety).
- `lazy` loads the route module on demand and returns route properties (e.g., `Component`, `loader`): built-in code splitting with data-aware preloading.
- `requireAuth` loader **redirects before rendering** (no flash of protected content), preserving the intended destination in a query param.
- `action` receives a `<Form>` POST; after it completes, React Router **revalidates active loaders** so UI reflects mutations automatically.

**B:** `Outlet` is the slot where the matched child route renders (layout composition). `NavLink` exposes `isActive`; `end` makes `/` exact. `useNavigation` gives global pending state for loading bars.

**C:** `useLoaderData` is typed to the loader result; `useSearchParams` models **URL as state** (shareable filters, back-button friendly). `Form` submits without full reload.

**D:** Older/declarative pattern: guard component redirects with `Navigate`, passing `state.from` for post-login redirect. Client-side guards are **UX only**; enforce authorization on the server.

**E:** Router = (current path in state) + History API (`pushState`) + `popstate` listener for back/forward + context to share `navigate`. Real routers add params matching, nested routes, scroll restoration, blocking, etc.

### 4️⃣ Performance & Optimizations

- **Eliminate waterfalls:** use loaders (parallel) or prefetch. Fetching inside components = sequential parent→child delays.
- **Route-level code splitting** via `lazy`; **prefetch on intent** with `<Link prefetch="intent">` (framework mode) or manual preload on hover.
- **Keep layouts stable:** shared layouts shouldn't remount between child route changes; put expensive providers at the right level.
- **URL as state:** filters/pagination in search params → shareable, restorable, fewer global stores. Debounce updates to the URL while typing; use `replace` for transient changes.
- **Scroll restoration:** `<ScrollRestoration />`; manage focus on navigation for a11y (move focus to `<h1>`/main, announce route change via `aria-live`).
- **Revalidation control:** `shouldRevalidate` to skip unnecessary loader reruns.
- **`useFetcher`** for non-navigation mutations (like buttons, inline edits) without changing URL.
- **Security:** never trust client-side auth gates; sanitize `redirect` targets (open-redirect vulnerability: only allow same-origin paths).
- **SSR/framework mode (v7/Remix/Next):** streaming, preloading, and nested data loading improve TTFB/LCP.
- **Error resilience:** per-route `errorElement` isolates failures instead of crashing the whole app.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "How does client-side routing work under the hood?"
> **Ideal:** Intercept link clicks (`preventDefault`), update URL with `history.pushState/replaceState`, store location in router state/context, listen for `popstate` for back/forward, match URL against route config, render matched elements. Server must serve `index.html` for unknown paths (SPA fallback).

> [!question] Q2: "Loaders vs `useEffect` fetching: why do routers have loaders?"
> **Ideal:** Loaders start fetching at navigation time (before rendering), run nested routes' loaders in parallel (no waterfalls), integrate with pending UI/error elements/revalidation after actions, and allow cancellation. `useEffect` fetch begins after render and commonly creates waterfalls and flicker.

> [!question] Q3: "How would you implement protected routes? Is client-side protection enough?"
> **Ideal:** Guard via loader redirect (preferred) or wrapper component with `Navigate`; keep `from` location for return. Not enough alone: always enforce authz on the server/API; guards are UX.

> [!question] Q4: "Where should filters/pagination state live?"
> **Ideal:** In the URL search params: shareable, bookmarkable, back/forward-friendly, survives reload; sync with inputs (debounced) and drive data fetching/query keys.

> [!example] Q5 (Coding): "Build a simplified router supporting params (`/users/:id`), nested routes, and `<Link>`." → Extend §6.2-E: compile path to regex (`/users/([^/]+)`), extract param names, provide `useParams` through context; nested via `Outlet` receiving the next matched element.

---

## 6.3 Error Boundaries & Handling Component Crashes

### 1️⃣ Core Theory

**The problem:** An uncaught error during **rendering** unmounts the **entire React tree** → blank white screen. One broken widget shouldn't take down the whole app.

**Error Boundary:** A component that **catches errors thrown while rendering its descendants** (render, lifecycle methods, constructors of children), **logs** them, and **renders a fallback UI**. Think `try/catch` for the component tree.

**Implementation requirement:** must be a **class component** defining `static getDerivedStateFromError(error)` (switch to fallback UI; render phase) and/or `componentDidCatch(error, info)` (side effects: logging; commit phase). There's no hook equivalent; use the `react-error-boundary` library for a function-friendly API.

```mermaid
flowchart TD
    A["App"] --> B["ErrorBoundary (page)"]
    B --> C["Header"]
    B --> D["ErrorBoundary (widget)"]
    D --> E["Chart: throws"]
    E -. "error caught" .-> D
    D --> F["Fallback UI (only the widget)"]
```

**What Error Boundaries do NOT catch:**
1. **Event handlers** (no render involved: use try/catch).
2. **Asynchronous code** (`setTimeout`, promises, `fetch().then`).
3. **Server-side rendering** errors (handled by the server/framework).
4. Errors **thrown in the boundary itself** (propagate to the next boundary above).

> [!tip] Trick to surface async/event errors to a boundary
> Rethrow during render: `setState(() => { throw error; })` or use `useErrorBoundary().showBoundary(error)` from `react-error-boundary`. In React 19, **`use(promise)` rejections and Actions errors propagate to boundaries** automatically.

**React 19 error reporting:** `createRoot(root, { onCaughtError, onUncaughtError, onRecoverableError })` gives central hooks for telemetry (errors caught by boundaries vs not).

### 2️⃣ Code Implementation

#### A. Class-based boundary with reset

```jsx
import { Component } from "react";

export class ErrorBoundary extends Component {
  state = { error: null };

  static getDerivedStateFromError(error) {
    return { error };                                  // next render shows fallback
  }

  componentDidCatch(error, info) {
    reportToSentry(error, { componentStack: info.componentStack });  // side-effect: logging
  }

  componentDidUpdate(prevProps) {
    // Auto-reset when resetKeys change (e.g., route or id)
    if (this.state.error && prevProps.resetKey !== this.props.resetKey) {
      this.reset();
    }
  }

  reset = () => this.setState({ error: null });

  render() {
    if (this.state.error) {
      const { fallback: Fallback } = this.props;
      return Fallback
        ? <Fallback error={this.state.error} reset={this.reset} />
        : <DefaultFallback error={this.state.error} reset={this.reset} />;
    }
    return this.props.children;
  }
}

function DefaultFallback({ error, reset }) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <pre style={{ whiteSpace: "pre-wrap" }}>{error.message}</pre>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

#### B. Granular boundaries

```jsx
<ErrorBoundary resetKey={location.pathname} fallback={PageCrash}>
  <Layout>
    <ErrorBoundary fallback={WidgetCrash}><RevenueChart /></ErrorBoundary>
    <ErrorBoundary fallback={WidgetCrash}><ActivityFeed /></ErrorBoundary>
  </Layout>
</ErrorBoundary>
```

#### C. `react-error-boundary` (production-friendly) + async errors

```jsx
import { ErrorBoundary, useErrorBoundary } from "react-error-boundary";
import { QueryErrorResetBoundary } from "@tanstack/react-query";

function SaveButton() {
  const { showBoundary } = useErrorBoundary();
  return (
    <button onClick={async () => {
      try { await save(); } catch (e) { showBoundary(e); }   // route async error to boundary
    }}>Save</button>
  );
}

<ErrorBoundary
  FallbackComponent={({ error, resetErrorBoundary }) => (
    <div role="alert">{error.message}<button onClick={resetErrorBoundary}>Retry</button></div>
  )}
  onError={(error, info) => reportToSentry(error, info)}
  resetKeys={[userId]}                                       // reset when userId changes
>
  <Profile userId={userId} />
</ErrorBoundary>
```

#### D. Root-level telemetry (React 19)

```jsx
createRoot(document.getElementById("root"), {
  onCaughtError: (error, info) => log("caught-by-boundary", error, info.componentStack),
  onUncaughtError: (error, info) => log("uncaught", error, info.componentStack),
  onRecoverableError: (error) => log("recoverable", error),
}).render(<App />);

// Non-React errors
window.addEventListener("error", (e) => log("global", e.error));
window.addEventListener("unhandledrejection", (e) => log("promise", e.reason));
```

#### E. Testing a boundary

```jsx
test("shows fallback when child throws", () => {
  const Bomb = () => { throw new Error("boom"); };
  vi.spyOn(console, "error").mockImplementation(() => {});   // silence expected noise
  render(<ErrorBoundary><Bomb /></ErrorBoundary>);
  expect(screen.getByRole("alert")).toHaveTextContent("Something went wrong");
});
```

### 3️⃣ Detailed Walkthrough

**A:**
- `getDerivedStateFromError` is **pure/static**: it only returns new state; React then re-renders the boundary with `error` set → shows fallback.
- `componentDidCatch` runs after commit: safe place for **logging** (Sentry/Datadog) with `info.componentStack` (which component tree path crashed).
- `reset` clears the error so children re-mount (retry). `resetKey` pattern auto-resets when navigating, otherwise the boundary would show the error forever even after the user goes to another page.
- Fallback receives `error` and `reset` for actionable UI.

**B:** Placing boundaries at multiple levels gives **fault isolation**: a failing chart shows a small fallback while the rest of the dashboard works; the page-level boundary is a safety net.

**C:** `useErrorBoundary().showBoundary(e)` throws inside React's render path so the nearest boundary catches async errors. `resetKeys` automatically resets on dependency changes. For data libs, reset query caches/errors alongside boundary reset (`QueryErrorResetBoundary`).

**D:** Root options centralize reporting. Note the three categories; also hook global `error` and `unhandledrejection` for non-React failures.

**E:** React logs errors to `console.error` even when caught; mock to keep test output clean; use `role="alert"` for accessible assertions.

### 4️⃣ Performance & Optimizations

- **Granularity trade-off:** too coarse → big blast radius; too fine → noisy UI and overhead. Typical: app-level + route-level + risky widgets (charts, third-party embeds, user-generated content renderers).
- **Don't swallow errors:** always log with context (user ID, route, release version, component stack). Use source maps for production stack traces.
- **Resetting state:** after reset, children remount (state lost). Use `resetKeys` and consider error-specific fallbacks (retry for network, "report issue" for logic bugs).
- **Retry strategies:** exponential backoff for transient errors (query libs); for lazy chunk failures → reload.
- **Avoid error loops:** if retry immediately throws again, cap attempts or show "contact support".
- **Fallback must be simple** and not itself throw (otherwise error bubbles up).
- **Combine with Suspense:** `<ErrorBoundary><Suspense>...</Suspense></ErrorBoundary>` handles *loading* and *failure* declaratively.
- **User privacy:** don't render raw `error.message`/stack in prod UI; log it, show friendly text.
- **Defensive rendering:** optional chaining, schema validation (Zod) of API data prevents many render crashes before they hit boundaries.
- **Next.js/React Router:** `error.js` / `errorElement` are route-level boundaries with framework integration.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What are Error Boundaries? What errors do they not catch?"
> **Ideal:** Class components using `getDerivedStateFromError`/`componentDidCatch` that catch errors in the **render phase/lifecycles of descendants** and show fallback UI. Not caught: event handlers, async code, SSR, errors in the boundary itself. Use try/catch or `showBoundary` for the first two.

> [!question] Q2: "Why can't Error Boundaries be function components?"
> **Ideal:** There are no hook equivalents of `getDerivedStateFromError`/`componentDidCatch`, as the error-catching lifecycle needs to run in the render/commit phases of the boundary itself. Use a class or `react-error-boundary`.

> [!question] Q3: "How would you architect error handling in a large React app?"
> **Ideal:** Layered boundaries (app/route/widget), centralized logging (`onCaughtError`/Sentry, global handlers), `resetKeys`, friendly fallbacks with retry, validate API data, route-level `errorElement`s, handle async errors via query library/`showBoundary`, monitor error rates with release tagging and alerts, test failure paths.

> [!example] Q4 (Coding): "Write an ErrorBoundary that supports a `fallbackRender`, `onError`, and resets when `resetKeys` change."
> Build from §6.3-A; compare `resetKeys` array shallowly in `componentDidUpdate`; call `onError` inside `componentDidCatch`.

---

## 6.4 Design Patterns: HOCs, Render Props & Compound Components

### 1️⃣ Core Theory

These patterns solve **reuse and composition**: sharing logic or UI structure across components. Hooks replaced many uses of HOCs/render props, but they remain in legacy code, libraries, and interview questions.

| Pattern | What | Solves | Drawbacks | Modern take |
|---|---|---|---|---|
| **HOC** (`withX(Component)`) | Function taking a component → returning an enhanced component | Cross-cutting concerns (auth, theming, logging, data injection) | Wrapper hell, prop collisions, lost static props/refs, hard typing, indirection | Prefer **custom hooks**; still used by libs (`connect`, `withRouter`) |
| **Render Props** (`<X render={data => <UI/>}/>`, or children-as-function) | Component calls a function prop to render with shared state | Share stateful logic **and** let the consumer control rendering | Callback nesting ("pyramid"), perf pitfalls with inline functions | Prefer **hooks**; still good for *headless* UI (Downshift, Formik, Headless UI) |
| **Compound Components** | A set of components sharing **implicit state** via Context (`<Tabs><Tabs.List/><Tabs.Panel/></Tabs>`) | Flexible, declarative APIs without prop explosion | Requires Context; child restrictions | **Still the standard** for design-system components (Radix, Reach, Headless UI) |

```mermaid
graph LR
    subgraph HOC
      A["Component"] --> W["withAuth()"] --> B["Enhanced"]
    end
    subgraph RenderProp
      M["MouseTracker (owns state)"] -->|"render(x,y)"| U["Consumer UI"]
    end
    subgraph Compound
      T["Tabs (state + Context)"] --> TL["Tabs.List"]
      T --> TP["Tabs.Panel"]
    end
```

**Related patterns:** Custom hooks (logic reuse), **Provider** (DI), **Container/Presentational** (data vs UI), **Controlled/Uncontrolled**, **Slots** (children/props), **Headless components** (logic without markup), **Props getters** (`getInputProps()`), **State reducer pattern** (consumer overrides internal reducer).

### 2️⃣ Code Implementation

#### A. Higher-Order Component

```jsx
import { forwardRef } from "react";   // (React 19: ref is a prop, but HOCs must forward it explicitly)

export function withAuth(Wrapped, { redirectTo = "/login" } = {}) {
  function WithAuth(props) {
    const { user, loading } = useAuth();
    if (loading) return <Spinner />;
    if (!user) return <Navigate to={redirectTo} replace />;
    return <Wrapped {...props} user={user} />;          // inject prop; pass through the rest
  }
  WithAuth.displayName = `withAuth(${Wrapped.displayName || Wrapped.name || "Component"})`;
  return WithAuth;
}

const ProtectedDashboard = withAuth(Dashboard);

// Composition of multiple HOCs
const Enhanced = compose(withAuth, withLogging, withTheme)(Page);
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
```

#### B. Render Prop (and children-as-function)

```jsx
function MouseTracker({ children }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div style={{ height: "100vh" }} onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}
    </div>
  );
}

<MouseTracker>{({ x, y }) => <p>Cursor at {x}, {y}</p>}</MouseTracker>

// The hook alternative: simpler
function useMouse() { /* same state, return pos */ }
```

#### C. Compound Components with Context (accessible Tabs)

```jsx
import { createContext, useContext, useId, useState } from "react";

const TabsContext = createContext(null);
const useTabs = () => {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error("Tabs.* must be used inside <Tabs>");
  return ctx;
};

export function Tabs({ defaultValue, value, onValueChange, children }) {
  const baseId = useId();
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const active = isControlled ? value : internal;
  const setActive = (v) => { if (!isControlled) setInternal(v); onValueChange?.(v); };

  return (
    <TabsContext value={{ active, setActive, baseId }}>
      <div>{children}</div>
    </TabsContext>
  );
}

function List({ children }) {
  return <div role="tablist">{children}</div>;
}

function Tab({ value, children }) {
  const { active, setActive, baseId } = useTabs();
  const selected = active === value;
  return (
    <button
      role="tab"
      id={`${baseId}-tab-${value}`}
      aria-selected={selected}
      aria-controls={`${baseId}-panel-${value}`}
      tabIndex={selected ? 0 : -1}
      onClick={() => setActive(value)}
    >
      {children}
    </button>
  );
}

function Panel({ value, children }) {
  const { active, baseId } = useTabs();
  if (active !== value) return null;
  return (
    <div role="tabpanel" id={`${baseId}-panel-${value}`} aria-labelledby={`${baseId}-tab-${value}`}>
      {children}
    </div>
  );
}

Tabs.List = List; Tabs.Tab = Tab; Tabs.Panel = Panel;
```

```jsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>
    <Tabs.Tab value="billing">Billing</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel value="profile"><ProfileForm /></Tabs.Panel>
  <Tabs.Panel value="billing"><Billing /></Tabs.Panel>
</Tabs>
```

#### D. Headless hook + props getters (modern evolution)

```jsx
function useToggle({ initial = false, reducer = (s, a) => a.next } = {}) {
  const [on, dispatch] = useReducer(
    (state, action) => reducer(state, { ...action, next: !state }), initial
  );
  const toggle = () => dispatch({ type: "toggle" });
  const getTogglerProps = (props = {}) => ({
    "aria-pressed": on,
    onClick: (e) => { props.onClick?.(e); toggle(); },
    ...props,
  });
  return { on, toggle, getTogglerProps };
}
```

### 3️⃣ Detailed Walkthrough

**A (HOC):**
- `withAuth` is a **function returning a component**; the inner component calls hooks (allowed: it's a component), checks auth, and renders the wrapped component with **injected props**.
- `displayName` helps DevTools debugging.
- `{...props}` forwards pass-through props; injecting `user` risks **prop name collisions** (document or namespace it).
- **Create HOCs outside render**: `withAuth(Dashboard)` inside a component creates a new component type every render → remount (Ch. 1.1).
- `compose` applies HOCs right-to-left: shows the "wrapper hell" cost.
- Must hoist statics (`hoist-non-react-statics`) and forward refs (in React 19, `ref` is a prop and gets forwarded via `{...props}` automatically if you don't destructure it away).

**B (Render prop):** The tracker owns state/behavior; the consumer decides UI by supplying a function. Each mouse move re-renders `MouseTracker` and calls the function → inline function is fine because there's no memo boundary. The hook version avoids nesting and is typically preferable.

**C (Compound):**
- `Tabs` holds state (supports **controlled and uncontrolled** modes: `value` vs `defaultValue`) and exposes it via Context.
- Subcomponents read context; **consumers control structure/order/markup** (put anything between), no prop-passing needed. Static properties (`Tabs.Tab`) namespace them for discoverability.
- `useId` creates stable, SSR-safe IDs for ARIA relationships (`aria-controls`/`aria-labelledby`).
- Accessibility: correct roles (`tablist`, `tab`, `tabpanel`), roving `tabIndex` (arrow-key navigation would be added in `List` with `onKeyDown`).
- Guard hook throws if used outside the parent.

**D:** Headless pattern exposes **state + prop getters**, leaving markup/styling to the consumer. `reducer` param implements the **state reducer pattern** (consumer can veto/modify transitions).

### 4️⃣ Performance & Optimizations

- **HOCs:** avoid applying inside render; beware of re-wrapping causing remounts; many layers deepen the Fiber tree and DevTools noise; hoist statics; consider replacing with hooks.
- **Render props:** inline render functions create new references each render, which defeats `memo` of the *consumer subtree* but isn't an issue if the tracker is the only re-rendering thing. Extract to a stable component or `useCallback` if the child is memoized.
- **Compound components & Context:** the Context value should be **memoized** (`useMemo`) or compiled; otherwise every child re-renders on each parent render. Split state/dispatch contexts if needed.
- **Avoid `React.Children.map/cloneElement` magic** for implicit props: fragile (breaks with wrappers/fragments). Context-based compound components are robust.
- **Lazy panel rendering:** return `null` for inactive panels (unmounts, loses state) or keep mounted/hidden (`Activity` in 19.2 / `hidden` attribute) when state preservation matters.
- **Public API stability:** compound components + headless hooks form long-lived design-system APIs; design for controlled/uncontrolled, `ref` forwarding, `data-*`/ARIA attributes, and `className` overrides (`asChild` pattern in Radix).
- **Bundle size:** HOC composition chains and big render-prop libs can add weight; hooks tree-shake better.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is a HOC? What are its downsides and what replaced it?"
> **Ideal:** A function that takes a component and returns a new one adding behavior/props (e.g., `withAuth`). Downsides: wrapper hell, prop collisions, lost refs/statics, indirection, typing complexity, remount bugs if created in render. **Custom hooks** replaced most use cases; HOCs remain for cross-cutting concerns in legacy/libs.

> [!question] Q2: "Explain the render props pattern. How do hooks improve on it?"
> **Ideal:** A component takes a function prop (or children function) that it calls with its internal state to let the consumer render UI. Hooks share the same logic without nesting or extra components. Render props remain useful for **headless components** and cases where the provider must control *where/when* rendering occurs (virtualized lists, `Formik`-style).

> [!question] Q3: "What are compound components and when would you use them?"
> **Ideal:** A group of components that share implicit state through Context to form a cohesive UI (Tabs, Accordion, Select, Menu). Gives consumers flexible composition and a clean API (no prop explosion), enabling accessible, customizable design-system parts (Radix/Headless UI style). Support controlled and uncontrolled usage.

> [!question] Q4: "HOC vs render props vs hooks: when each?"
> **Ideal:** Hooks by default for logic reuse. Compound components for UI families with shared state. Render props/headless for rendering-control inversion. HOCs for wrapping cross-cutting concerns around *whole components* (error boundary wrappers, instrumentation), especially in libraries and class-component codebases.

> [!example] Q5 (Coding): "Build an accessible Accordion as compound components with single/multiple expand modes."
> **Approach:** `Accordion` (context: `openItems`, `toggle`, `type: 'single'|'multiple'`), `Accordion.Item` (value context), `Accordion.Trigger` (button with `aria-expanded`, `aria-controls`), `Accordion.Content` (`role="region"`, `hidden`); keyboard: Up/Down/Home/End moves focus among triggers; controlled/uncontrolled; `useId` for IDs.

> [!example] Q6 (Coding): "Write a HOC `withLoading` and then rewrite it as a hook/component and compare."
> **Approach:** HOC injects `isLoading` handling; hook returns `{isLoading, data}`; discuss testing, typing, composition, and DevTools readability.

---

## 🧾 Chapter 6 Cheat-Sheet

| Decision | Choose |
|---|---|
| Server data | TanStack Query / RTK Query / RSC |
| Filters, pagination, tabs | URL search params |
| Theme, auth, locale | Context |
| Shared mutable client state, simple | **Zustand** |
| Large app, strict patterns, devtools | **Redux Toolkit** |
| Fine-grained derived atoms | Jotai |
| Fetch before render, no waterfalls | Router **loaders** |
| Mutations + auto revalidation | Router **actions** + `<Form>` |
| Fail gracefully | Layered **Error Boundaries** + logging |
| Reuse logic | **Custom hooks** |
| Reuse UI families | **Compound components** |
| Control rendering | Render props / headless |
| Cross-cutting wrapper | HOC (legacy/lib) |

### 🎯 Chapter 6 Rapid-Fire Practice

1. Take a prop-drilled app and classify each piece of state (local/shared/server/URL), then assign a tool.
2. Implement mini-Redux and mini-Zustand with `useSyncExternalStore`; add selector support and prove a slice update doesn't re-render unrelated consumers.
3. Create a React Router data router with nested layouts, loader-based auth, lazy routes, and `errorElement`s.
4. Implement a router from scratch supporting params and nested routes.
5. Build an ErrorBoundary with `resetKeys`, logging, and tests; explain what it can't catch.
6. Write an HOC, a render-prop, and a hook for the same behavior and compare trade-offs.
7. Build a compound `Select`/`Accordion` with controlled/uncontrolled modes and keyboard navigation.
8. Explain why URL state beats global state for filters.

---


---

# Chapter 7 React Server Components & Server Actions

> [!info] Chapter goal
> Understand RSC as a **new component type with a different execution environment**, not "SSR 2.0". You should be able to explain the server/client boundary, why it exists, what crosses it, and how mutations flow back through Server Actions, **including the security model**.

> [!note] Framework note
> RSC is a React *feature* that needs a **bundler + server integration**. Examples here use the **Next.js App Router** (the most widely deployed implementation). Other frameworks (React Router v7 RSC mode, Waku, Parcel RSC) follow the same React primitives (`"use client"`, `"use server"`, async components, `use`). **Caching and routing semantics are framework-specific**; verify against your framework's current docs.

```mermaid
flowchart LR
    B["Browser request"] --> S["Server: render Server Components"]
    S --> P["RSC payload (serialized tree)"]
    P --> H["SSR: HTML for first paint (optional)"]
    P --> C["Client: reconstruct tree, hydrate Client Components only"]
    C -->|"Server Action (POST)"| S
```

---

## 7.1 Client Boundaries (`"use client"`) vs Server Components

### 1️⃣ Core Theory

**Two kinds of components in an RSC app:**

| | **Server Component** (default in App Router) | **Client Component** (`"use client"`) |
|---|---|---|
| Runs where | **Only on the server** (build time or per request) | Server (SSR for first HTML) **and** browser (hydrated) |
| Shipped as JS to browser | ❌ **Never** (zero bundle) | ✅ Yes |
| Can be `async` / `await` data | ✅ | ❌ (use `use(promise)`, libs, effects) |
| Direct access to DB, filesystem, secrets | ✅ | ❌ |
| `useState`, `useEffect`, `useReducer`, `useRef` | ❌ | ✅ |
| Event handlers (`onClick`), browser APIs | ❌ | ✅ |
| `useContext` / providers | ❌ (can't read context) | ✅ |
| Re-renders on client state change | ❌ (no client state) | ✅ |

**`"use client"` is a *boundary marker*, not a component marker.** It's a directive at the **top of a module**: that module **and everything it imports** become part of the client bundle. You put it at the *entry points* of interactivity.

```mermaid
graph TD
    L["layout.jsx (Server)"] --> P["page.jsx (Server, async)"]
    P --> A["ProductList (Server)"]
    P --> S["SearchBox 'use client'"]
    S --> I["Icon (becomes Client by import)"]
    A --> B["AddToCartButton 'use client'"]
    style S fill:#cde
    style I fill:#cde
    style B fill:#cde
```

**What can cross the boundary (props must be serializable):**
- ✅ Primitives, plain objects/arrays, `Date`, `Map`/`Set`, typed arrays, `BigInt`, **Promises** (consumed with `use`), **JSX/React elements** (e.g., `children`), `FormData`, **Server Actions** (as references).
- ❌ Functions (except Server Actions), class instances, Symbols, DOM nodes, closures over non-serializable values.

**The "donut"/children pattern:** A Client Component can render **Server Components passed to it as props/`children`** because the server renders them *before* handing the resulting tree to the client. (A Client Component **cannot `import`** a Server Component. The import would pull it into the client bundle and turn it into a Client Component.)

**Direction of imports:** Server → can import Client ✅. Client → importing Server code ✗ (becomes client). Share *pure* utilities freely.

### 2️⃣ Code Implementation

#### A. Server Component with direct data access

```jsx
// app/products/page.jsx  (Server Component by default)
import { db } from "@/lib/db";                // server-only module
import AddToCart from "./AddToCart";          // Client Component

export default async function ProductsPage({ searchParams }) {
  const { q = "" } = await searchParams;      // Next 15+: searchParams is a Promise
  const products = await db.product.findMany({
    where: { name: { contains: q } },
    take: 20,
  });

  return (
    <main>
      <h1>Products</h1>
      <ul>
        {products.map((p) => (
          <li key={p.id}>
            {p.name} — ${p.price}
            <AddToCart productId={p.id} />    {/* serializable prop */}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

#### B. Client Component (interactivity)

```jsx
// app/products/AddToCart.jsx
"use client";
import { useState, useTransition } from "react";
import { addToCart } from "./actions";       // Server Action (7.3)

export default function AddToCart({ productId }) {
  const [added, setAdded] = useState(false);
  const [pending, startTransition] = useTransition();

  return (
    <button
      disabled={pending}
      onClick={() =>
        startTransition(async () => {
          await addToCart(productId);
          setAdded(true);
        })
      }
    >
      {pending ? "Adding…" : added ? "Added ✓" : "Add to cart"}
    </button>
  );
}
```

#### C. Passing Server Components through a Client wrapper (children pattern)

```jsx
// components/Modal.jsx
"use client";
import { useState } from "react";
export default function Modal({ trigger, children }) {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>{trigger}</button>
      {open && <dialog open>{children}<button onClick={() => setOpen(false)}>Close</button></dialog>}
    </>
  );
}

// app/page.jsx  (Server)
import Modal from "@/components/Modal";
import HeavyServerContent from "./HeavyServerContent";   // Server Component (DB access)

export default function Page() {
  return (
    <Modal trigger="Details">
      <HeavyServerContent />      {/* rendered on the server, passed as already-rendered output */}
    </Modal>
  );
}
```

#### D. Providers: keep the boundary low

```jsx
// app/providers.jsx
"use client";
import { ThemeProvider } from "next-themes";
export default function Providers({ children }) {
  return <ThemeProvider attribute="class">{children}</ThemeProvider>;
}

// app/layout.jsx (Server)
import Providers from "./providers";
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body><Providers>{children}</Providers></body>   {/* children can still be Server Components */}
    </html>
  );
}
```

#### E. Parallel data + streaming + passing a promise to a Client Component

```jsx
// app/dashboard/page.jsx (Server)
import { Suspense } from "react";
import { cache } from "react";
import Comments from "./Comments";

const getUser = cache(async (id) => (await fetch(`${API}/users/${id}`)).json()); // request-scoped dedupe

export default async function Dashboard({ params }) {
  const { id } = await params;
  const userPromise = getUser(id);                       // start immediately
  const statsPromise = getStats(id);                     // parallel, not sequential
  const commentsPromise = getComments(id);               // NOT awaited: stream later

  const [user, stats] = await Promise.all([userPromise, statsPromise]);

  return (
    <>
      <Header user={user} />
      <Stats stats={stats} />
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments commentsPromise={commentsPromise} />   {/* Client Component uses use() */}
      </Suspense>
    </>
  );
}
```

```jsx
// app/dashboard/Comments.jsx
"use client";
import { use } from "react";
export default function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);                 // suspends until streamed in
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

#### F. `server-only` guard & common mistakes

```jsx
// lib/db.js
import "server-only";                    // build error if imported into a Client Component
export const db = /* ... */;
```

```jsx
// ❌ Mistakes
"use client";
export default async function Bad() { /* async Client Component not supported */ }

// ❌ passing a function prop from Server to Client
<ClientButton onClick={() => console.log("hi")} />      // Error: functions can't be serialized

// ❌ using hooks in a Server Component
export default function Page() { const [x, setX] = useState(0); }   // Error
```

### 3️⃣ Detailed Walkthrough

**A:** `ProductsPage` is `async` and awaits the DB **during render on the server**. No API route, no `useEffect`, no loading state for the initial HTML. Only the *output* (a serialized tree of elements) is sent to the browser. `db` code, queries and credentials never reach the client.

**B:** `"use client"` makes `AddToCart` interactive: hooks and handlers work. `productId` (a string/number) crosses the boundary as a serializable prop. The imported `addToCart` is a **Server Action reference** (a stub on the client that POSTs to the server).

**C:** `HeavyServerContent` is rendered **by the server** into the RSC payload and passed to `Modal` as `children`. `Modal` merely decides *where/when* to display that already-rendered output. `Modal` never imports the server component → no bundle cost.

**D:** Providers need context (client-only), so they live in a tiny Client Component. Because `children` is passed through, the rest of the tree **remains Server Components**. Mark *leaf-ward* things as client, not whole layouts.

**E:**
- `cache()` memoizes a function **per request** so multiple components can call `getUser(id)` and share one fetch (dedupe without prop drilling).
- Starting promises **before** awaiting avoids sequential waterfalls; `Promise.all` waits for the critical ones.
- `commentsPromise` isn't awaited: the page shell streams immediately; the Suspense fallback shows; when the data resolves, React streams the content and `use()` unblocks (Ch. 5.2).

**F:** `server-only` turns accidental secret leakage into a **build-time error**. The "mistakes" list is the top-three interview gotchas: async client components, non-serializable props, hooks in server components.

### 4️⃣ Performance & Optimizations

- **Push `"use client"` to the leaves.** Wrap only the interactive widget (button, dropdown), not the whole page/layout. Less JS, more server-rendered HTML.
- **Don't import big libs in Client Components if the work can be done on the server** (markdown parsing, syntax highlighting, date formatting, sanitizers).
- **Avoid server→client prop bloat:** props are serialized into the payload. Passing a 5 MB array inflates the payload and hydration cost → send only needed fields (DTO/select).
- **Parallelize fetches** (start early, `Promise.all`) and **stream** slow parts with `Suspense`; put Suspense boundaries around independent slow sections.
- **Use `cache()`** (request-scoped) and your framework's data cache (revalidation/tags) for cross-request caching. **Defaults differ between framework versions**: verify behavior (e.g., Next's `fetch` caching defaults changed across 14 → 15 → 16 and its `"use cache"` model).
- **Hydration cost** scales with Client Component count/size. RSC lowers it because Server Components never hydrate.
- **Third-party components without `"use client"`** that use hooks → wrap them in your own Client Component file.
- **Never trust the boundary for secrets:** anything passed as props to a Client Component is visible to the user (view payload). Use `taintObjectReference`/`taintUniqueValue` (experimental) + DTOs, and `server-only`.
- **State loss on navigation:** server re-renders replace server output while preserving client state of matching Client Components (framework-dependent). Keep that in mind for forms/inputs.
- **Security patching:** RSC deserialization is security-critical server code. A critical vulnerability in the RSC server packages was disclosed in December 2025: always keep React and your framework on patched versions and monitor official advisories.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What's the difference between a Server Component and a Client Component? Is `"use client"` per component?"
> **Ideal:** Server Components run only on the server, can be async, access backend resources directly, and ship **zero JS**; Client Components are hydrated in the browser and support state, effects, and events. `"use client"` marks a **module boundary**: the file and its import subtree become client code. Props crossing the boundary must be serializable; Server Components can be passed as `children` into Client Components.

> [!question] Q2: "Can a Client Component import a Server Component? Can it render one?"
> **Ideal:** It **cannot import** one (the import makes it client code). It **can render** one passed via `children`/props, since the server has already rendered it. That's the composition pattern for modals, providers and layouts.

> [!question] Q3: "Why does `<Button onClick={handler}>` fail when Button is a Client Component rendered by a Server Component?"
> **Ideal:** Functions aren't serializable across the server→client boundary. Either define the handler *inside* a Client Component, or pass a **Server Action** (`"use server"`) which React serializes as a reference.

> [!example] Q4 (Coding): "Refactor this page (all `"use client"`, fetching in `useEffect`) to RSC."
> **Approach:** (1) Remove top-level `"use client"`, make page `async` and fetch on server; (2) extract interactive bits (`LikeButton`, `Filters`) into small Client Components; (3) pass data as serializable props; (4) parallelize with `Promise.all`; (5) wrap slow sections in `Suspense`; (6) show bundle diff (analyzer) and TTFB/LCP improvement.

---

## 7.2 Why RSC Exists: Zero-Bundle Components & Direct Backend Access

### 1️⃣ Core Theory

**Problems with the "classic" SPA/SSR model:**
1. **Bundle bloat:** every component, plus every dependency it uses (markdown, date libs, parsers), ships to every user, even for non-interactive UI.
2. **Network waterfalls:** client renders → fetches → renders children → fetches more. Each hop is a browser↔server round trip over a slow network.
3. **Backend access needs an API layer:** REST/GraphQL endpoints written only to feed one component.
4. **Hydration cost:** SSR sends HTML, but the browser still downloads and executes *all* the component code to hydrate *everything*, including static parts.
5. **Secrets/privacy:** logic touching DB/keys must be hidden behind endpoints.

**RSC's answer:** Split the component tree by *where code should run*. Non-interactive, data-heavy UI runs on the **server** (near the data, with full access, and **never shipped**), and only interactive islands ship JS.

**How it works (conceptually):**
- The server renders Server Components into a **serialized tree** (the *RSC payload*/"Flight" format): a streamable description of elements, **placeholders/references for Client Components** (module ID + props), and Suspense boundaries.
- The client **reconstructs** the React tree from this stream, loading only the referenced Client Component chunks, and **hydrates only those**.
- On navigation, the client requests a **new RSC payload** for the new route; React **merges it into the existing tree** without a full reload and **preserves client state** (e.g., input text in a sidebar).

```mermaid
sequenceDiagram
    participant Br as Browser
    participant Sv as Server
    participant DB as Database
    Br->>Sv: GET /products
    Sv->>DB: query (same data center, ~1-5ms)
    DB-->>Sv: rows
    Sv->>Sv: render Server Components → RSC payload (+ HTML via SSR)
    Sv-->>Br: stream HTML + payload (Suspense chunks arrive progressively)
    Br->>Br: load only Client Component JS, hydrate islands
```

**RSC vs SSR vs SSG vs CSR: not mutually exclusive:**

| | What it is | Ships component JS? | Dynamic data |
|---|---|---|---|
| **CSR** | Render in browser | All | Fetch after load |
| **SSR** | Render **to HTML** on server per request; then hydrate | **All** (needed to hydrate) | At request |
| **SSG** | Render HTML at build | All (to hydrate) | Build-time (+ ISR) |
| **RSC** | Component *types* that run only on server; output is a payload | **Only Client Components** | Direct, in-component |

> **Key insight:** SSR answers *"when/where do we produce HTML?"*; RSC answers *"which components' code runs where, and ships?"* They **combine**: RSC + SSR (first HTML) + streaming.

**Trade-offs (be honest in interviews):**
- Steeper mental model (two environments, boundary rules, serialization).
- Server infrastructure required (not static hosting-only for dynamic parts).
- Navigation needs a server round trip (mitigated by prefetch + router cache).
- Ecosystem friction (libs needing hooks must be wrapped; context usage patterns change).
- Bundler/framework coupling and caching complexity.

### 2️⃣ Code Implementation

#### A. Zero-bundle: heavy library stays on the server

```jsx
// app/blog/[slug]/page.jsx (Server Component)
import { marked } from "marked";                // ~40KB+: NEVER sent to the browser
import sanitizeHtml from "sanitize-html";       // heavy: server only
import hljs from "highlight.js";                // very heavy: server only
import { getPost } from "@/lib/posts";
import LikeButton from "./LikeButton";          // tiny Client Component

export default async function BlogPost({ params }) {
  const { slug } = await params;
  const post = await getPost(slug);

  const html = sanitizeHtml(marked.parse(post.markdown), {
    allowedTags: sanitizeHtml.defaults.allowedTags.concat(["img", "pre", "code"]),
  });

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: html }} />   {/* sanitized on server */}
      <LikeButton postId={post.id} initialLikes={post.likes} />
    </article>
  );
}
```

#### B. No API layer: query where you render

```jsx
// Before (SPA): component → fetch('/api/orders') → API route → DB
// After (RSC): component → DB
import { db } from "@/lib/db";
import { auth } from "@/lib/auth";

export default async function Orders() {
  const session = await auth();                       // read cookies/headers on server
  if (!session) redirect("/login");

  const orders = await db.order.findMany({
    where: { userId: session.user.id },               // authorization at the data layer
    select: { id: true, total: true, status: true },  // send minimal fields
    orderBy: { createdAt: "desc" },
    take: 20,
  });

  return <OrderTable orders={orders} />;
}
```

#### C. Eliminating waterfalls by colocating server-side fetches

```jsx
// Sequential (waterfall): each await blocks the next
const user = await getUser(id);
const posts = await getPosts(user.id);          // depends on user: unavoidable
const stats = await getStats(id);               // ❌ independent but waits for the previous

// Parallel where independent
const userP = getUser(id);
const statsP = getStats(id);
const user = await userP;
const posts = await getPosts(user.id);          // dependent
const stats = await statsP;                     // ✅ already in flight
```

#### D. What the payload conceptually looks like (illustrative, not literal format)

```text
Tree sent over the wire (simplified):
  <main>
    <h1>Products</h1>
    <ul>
      <li>Keyboard — $49  <ClientRef module="AddToCart.js#default" props={{productId: 7}} /></li>
      <li>Mouse — $25     <ClientRef module="AddToCart.js#default" props={{productId: 8}} /></li>
    </ul>
    <Suspense id="s1" fallback=... />      ← later chunk: resolved content for s1
  </main>
```

### 3️⃣ Detailed Walkthrough

**A:** `marked`, `sanitize-html`, `highlight.js` execute during the server render; the browser receives only resulting HTML (as part of the tree). In a classic SPA these libraries would add **hundreds of KB** to the bundle. Only `LikeButton` + React runtime ship as interactive JS. Sanitization on the server also keeps the XSS defense out of user control.

**B:** The component *is* the data layer call. `auth()` reads request cookies; the `where` clause enforces row-level authorization; `select` limits fields so sensitive columns (password hashes) can't leak into the payload. One network hop (browser → server) replaces browser → API → DB chains.

**C:** `await` inside a Server Component is sequential by default. Start independent promises first and await later. Since the server sits near the DB, even sequential awaits are far cheaper than client round trips, but parallelism still matters.

**D:** Server Components are **not in the payload as code**, only their rendered output. Client Components appear as **references** (module ID + serializable props) that the client resolves by loading the chunk. Suspense boundaries create separately streamed chunks.

### 4️⃣ Performance & Optimizations

- **Measure with a bundle analyzer** before/after: expect large wins when moving heavy, non-interactive libs server-side.
- **Streaming + Suspense** improves TTFB/FCP: shell first, slow parts later. Place boundaries around independent slow regions; avoid one giant boundary that blocks everything.
- **Cache deliberately:** per-request memoization via `cache()`; cross-request via framework (tags/revalidate); personalized data must **not** be cached publicly. Avoid accidentally static-rendering user-specific pages and vice-versa.
- **Minimize payload:** return DTOs, paginate, avoid sending entire ORM objects (Dates/BigInt/relations bloat).
- **Hydration budget:** fewer/lighter Client Components → faster INP. Replace "interactive by default" habits with "server by default".
- **DB connection pooling** in serverless/edge (connection storms); co-locate compute near the database; consider edge runtime limits (no Node APIs).
- **Error handling:** Server Component errors propagate to the nearest error boundary (`error.js`); sanitize error messages in production (don't leak internals).
- **Observability:** trace server render time per component/fetch; slow data calls directly delay TTFB when not streamed.
- **Don't RSC everything:** highly interactive apps (editors, dashboards with constant client state, offline-first) may stay mostly client; RSC shines for content/data-heavy pages with islands of interactivity.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "Why were React Server Components created? Isn't SSR enough?"
> **Ideal:** SSR only changes *where HTML is first produced*; the browser still downloads and hydrates **all** component code and typically fetches data via client round trips. RSC changes *where components run*: server-only components never ship JS, can query data directly (no API layer, fewer waterfalls), and keep secrets/heavy deps off the client; only Client Components hydrate. They compose with SSR and streaming.

> [!question] Q2: "How do RSCs reduce bundle size and waterfalls?"
> **Ideal:** Server Components and their imports are excluded from client bundles (e.g., markdown/syntax-highlighter libs). Data fetching occurs on the server next to the DB (low latency), can be parallelized/streamed via Suspense, avoiding browser-initiated serial request chains.

> [!question] Q3: "What are the downsides/trade-offs of RSC?"
> **Ideal:** Added complexity (boundary and serialization rules), server infra and cold starts, navigation round trips, caching complexity, ecosystem/library friction, tighter coupling to a framework/bundler, security considerations (public endpoints for actions, deserialization attack surface), and debugging across two runtimes.

> [!question] Q4: "How does navigation work in an RSC app without losing client state?"
> **Ideal:** The router requests the next route's RSC payload; React reconciles it against the current tree: Server Component output is replaced/updated, while matching Client Components keep their state. Prefetching/caching reduces latency.

> [!example] Q5 (System design): "Design a product detail page for an e-commerce site: SEO, fast LCP, personalized price, interactive gallery, live inventory."
> **Approach:** Static/cached Server Component for product shell + SEO metadata; image priority; **Suspense-streamed** personalized price and inventory (uncached, per-user), Client Components only for gallery/add-to-cart; Server Action for cart mutation with optimistic UI; cache tags + revalidation on product update; measure Core Web Vitals; fallback skeletons sized to avoid CLS.

---

## 7.3 Server Actions (`"use server"`): Mutating Data Seamlessly

### 1️⃣ Core Theory

**The problem:** Mutations (create/update/delete) traditionally require: an API endpoint, `fetch` boilerplate, serialization, loading/error state, cache invalidation, and keeping client + server types in sync.

**Server Actions:** `async` functions marked with `"use server"` that **run on the server** but can be **called from the client like normal functions** (or passed to `<form action>`). React/the framework compiles the call into an **HTTP POST** to an auto-generated endpoint and serializes arguments/return values.

**Two ways to declare:**
```jsx
// 1) File-level: every export in the file is a Server Action
"use server";
export async function createPost(formData) { /* ... */ }

// 2) Inline inside a Server Component
async function save(formData) { "use server"; /* ... */ }
```

**How it works (conceptually):**
```mermaid
sequenceDiagram
    participant C as Client Component / <form>
    participant R as React + Framework runtime
    participant S as Server Action
    participant D as DB
    C->>R: call action(args) (inside transition)
    R->>S: POST (action ID + serialized args)
    S->>S: authenticate, validate, authorize
    S->>D: mutate
    S->>S: revalidate cache / redirect
    S-->>R: return value + updated RSC payload
    R-->>C: UI updates (fresh server data), pending → false
```

**Key properties:**
- **Progressive enhancement:** when used as `<form action={serverAction}>`, the form works **even before JS loads** (native form POST), then upgrades to a client-side transition.
- **Revalidation built in:** frameworks let the action refresh affected data (`revalidatePath`, `revalidateTag`, `refresh`) and return the **updated UI in the same round trip**.
- **Sequential execution:** actions invoked from the client are **queued one at a time** per client (not for parallel fetching: use for mutations only).
- **Works with Chapter 5 primitives:** `useActionState`, `useFormStatus`, `useOptimistic`, `useTransition`.

> [!danger] Security model: Server Actions are PUBLIC HTTP endpoints
> Treat every Server Action like an **API route exposed to the internet**. Anyone can craft a POST to it with arbitrary input, even if no button in your UI calls it. **Always:** (1) **authenticate**, (2) **authorize** (does *this* user own *this* resource?), (3) **validate** input (Zod/Valibot), (4) rate-limit sensitive ones, (5) never trust client-sent IDs/prices/roles. Closed-over variables in inline actions are encrypted by the framework, but don't rely on that for secrets.

### 2️⃣ Code Implementation

#### A. Basic action + form (progressive enhancement)

```jsx
// app/posts/actions.js
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { auth } from "@/lib/auth";
import { db } from "@/lib/db";

const PostSchema = z.object({
  title: z.string().trim().min(3, "Title too short").max(120),
  body: z.string().trim().min(10, "Body too short"),
});

export async function createPost(prevState, formData) {
  const session = await auth();
  if (!session) return { ok: false, errors: { form: "Please sign in" } };       // authN

  const parsed = PostSchema.safeParse(Object.fromEntries(formData));            // validate
  if (!parsed.success) {
    return { ok: false, errors: parsed.error.flatten().fieldErrors, values: Object.fromEntries(formData) };
  }

  const post = await db.post.create({
    data: { ...parsed.data, authorId: session.user.id },                        // never trust client authorId
  });

  revalidatePath("/posts");                                                     // refresh lists
  redirect(`/posts/${post.id}`);                                                // throws internally; keep outside try/catch
}
```

```jsx
// app/posts/NewPostForm.jsx
"use client";
import { useActionState } from "react";
import { useFormStatus } from "react-dom";
import { createPost } from "./actions";

function Submit() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Publishing…" : "Publish"}</button>;
}

export default function NewPostForm() {
  const [state, formAction] = useActionState(createPost, { ok: false, errors: {}, values: {} });
  return (
    <form action={formAction}>
      <input name="title" defaultValue={state.values?.title} aria-invalid={!!state.errors?.title} />
      <p role="alert">{state.errors?.title}</p>
      <textarea name="body" defaultValue={state.values?.body} />
      <p role="alert">{state.errors?.body}</p>
      <Submit />
      <p role="alert">{state.errors?.form}</p>
    </form>
  );
}
```

#### B. Binding arguments & inline actions in Server Components

```jsx
// Server Component
import { deleteTodo } from "./actions";

export default async function Todos() {
  const todos = await db.todo.findMany();
  return (
    <ul>
      {todos.map((t) => {
        const deleteThis = deleteTodo.bind(null, t.id);            // pre-bind first arg
        return (
          <li key={t.id}>
            {t.text}
            <form action={deleteThis}><button>Delete</button></form>
          </li>
        );
      })}
    </ul>
  );
}

// actions.js
"use server";
export async function deleteTodo(id) {
  const session = await auth();
  const todo = await db.todo.findUnique({ where: { id } });
  if (!session || todo?.ownerId !== session.user.id) throw new Error("Forbidden");  // authZ!
  await db.todo.delete({ where: { id } });
  revalidatePath("/todos");
}
```

#### C. Calling an action from an event handler with optimistic UI

```jsx
"use client";
import { useOptimistic, startTransition } from "react";
import { toggleLike } from "./actions";

export default function LikeButton({ postId, initialLikes, initiallyLiked }) {
  const [state, setOptimistic] = useOptimistic(
    { likes: initialLikes, liked: initiallyLiked },
    (cur) => ({ liked: !cur.liked, likes: cur.likes + (cur.liked ? -1 : 1) })
  );

  return (
    <button
      aria-pressed={state.liked}
      onClick={() =>
        startTransition(async () => {
          setOptimistic();                       // instant UI
          await toggleLike(postId);              // real mutation (server)
        })
      }
    >
      {state.liked ? "♥" : "♡"} {state.likes}
    </button>
  );
}
```

#### D. Returning data & handling errors

```jsx
"use server";
export async function updateProfile(prev, formData) {
  try {
    await db.user.update({ /* ... */ });
    revalidateTag("profile");
    return { ok: true };
  } catch (e) {
    console.error(e);                           // log details server-side
    return { ok: false, errors: { form: "Could not save. Try again." } };   // generic to client
  }
}
// NOTE: redirect()/notFound() work by throwing; call them outside try/catch (or rethrow).
```

#### E. A reusable safe-action wrapper (production pattern)

```jsx
// lib/safe-action.js
import "server-only";
export function action(schema, handler) {
  return async (prev, formData) => {
    const session = await auth();
    if (!session) return { ok: false, errors: { form: "Unauthorized" } };

    const parsed = schema.safeParse(Object.fromEntries(formData));
    if (!parsed.success) return { ok: false, errors: parsed.error.flatten().fieldErrors };

    await rateLimit(session.user.id);
    return handler(parsed.data, session);
  };
}
```

### 3️⃣ Detailed Walkthrough

**A:**
- `"use server"` at file top: every export becomes an action; the client imports a **reference** (action ID), not the code.
- Signature `(prevState, formData)` matches `useActionState`. We **return** validation errors (expected outcomes) rather than throw.
- Order: authenticate → validate → authorize/own → mutate → revalidate → redirect. `authorId` comes from the **session**, not form data: classic IDOR protection.
- `redirect` throws a special control-flow exception, so it must not be swallowed by a `try/catch`.
- Client: `useActionState` supplies `formAction`; `defaultValue` restores values after failed validation (React resets uncontrolled forms after actions).
- Without JS, the form still POSTs natively and the server handles it (progressive enhancement).

**B:** `.bind(null, id)` creates a new action with `id` pre-supplied (serializable); no hidden inputs needed. **But the id is still client-controllable** → `deleteTodo` re-checks ownership server-side. Never assume that "only my UI calls this".

**C:** `setOptimistic()` updates the UI immediately inside the transition; `await toggleLike()` runs the server mutation; when the transition settles React replaces optimistic state with real props (refreshed through revalidation). Errors → optimistic layer reverts automatically.

**D:** Return user-safe messages, log details on the server. Don't leak stack traces or DB errors. Errors thrown (uncaught) go to the nearest error boundary.

**E:** A wrapper centralizes authN, validation, and rate limiting so individual actions can't forget them: **secure by default**. `server-only` prevents accidental client import.

### 4️⃣ Performance & Optimizations

- **Actions are for mutations, not reads.** They run **serially**; using them for data fetching creates waterfalls. Fetch in Server Components/loaders; mutate via actions.
- **Return minimal data**; rely on revalidation to refresh UI instead of returning huge objects.
- **Targeted revalidation:** `revalidateTag`/specific paths instead of revalidating everything (avoids re-rendering/refetching unrelated pages and cache stampedes).
- **Optimistic UI** for latency-sensitive interactions (likes, toggles, reordering); keep reversible and idempotent.
- **Idempotency & double-submit:** disable button while pending; use idempotency keys for payments/orders; handle retries (network flakiness).
- **File uploads:** body size limits apply (framework/server config); for large files use **pre-signed URLs** and upload direct to storage; validate type/size server-side.
- **Rate limiting & abuse protection:** per user/IP; CAPTCHA for public forms; log and alert on validation failures.
- **CSRF:** frameworks mitigate action POSTs (e.g., Origin/Host checks, POST-only). Configure allowed origins if behind proxies/CDNs; don't use GET for mutations.
- **Closure capture:** inline actions capturing variables serialize them (encrypted in Next). Don't capture secrets/large objects; prefer passing IDs and re-fetching server-side.
- **Error strategy:** return typed results for expected errors; throw for unexpected (boundary). Avoid leaking internals.
- **Testing:** unit-test the action function directly (mock `auth`, `db`); integration/E2E test the form flow (Playwright).
- **Observability:** wrap actions with tracing/logging (action name, user, duration, outcome).
- **Keep patched:** RSC/Server Action endpoints are an attack surface (deserialization); upgrade promptly when security advisories land.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What is a Server Action and how does it work under the hood?"
> **Ideal:** An async function marked `"use server"` that executes on the server. The bundler replaces client imports with a reference/ID; calling it triggers a framework-managed **POST** with serialized args, runs the function, optionally revalidates cache, and returns the result plus updated UI. It integrates with forms (progressive enhancement), transitions, `useActionState`, and `useOptimistic`.

> [!question] Q2: "What security considerations apply to Server Actions?"
> **Ideal:** They're **public endpoints**: authenticate, authorize per resource (prevent IDOR), validate inputs with a schema, rate limit, don't trust client-supplied IDs/roles/prices, avoid leaking errors, mitigate CSRF (framework Origin checks; no GET mutations), cap payload sizes, don't capture secrets in closures, and keep dependencies patched.

> [!question] Q3: "Server Actions vs REST/GraphQL API routes: when would you still build an API?"
> **Ideal:** Actions are great for **UI-coupled mutations** inside the same app (less boilerplate, typed end-to-end, progressive enhancement). Use API endpoints for **public/third-party/mobile clients**, webhooks, long-running/streaming jobs, non-React consumers, or when you need strict versioned contracts, caching semantics, and independent scaling.

> [!question] Q4: "Why shouldn't you fetch data with Server Actions?"
> **Ideal:** They're POST-based and executed sequentially per client, so reads become serialized waterfalls and bypass HTTP caching. Use Server Components/loaders/query libraries for reads.

> [!example] Q5 (Coding): "Implement an optimistic 'add todo' with Server Action, validation, and error rollback."
> **Approach:** `useOptimistic` with reducer append `{id:'tmp-…', pending:true}`; form `action` wrapped in a function that calls `addOptimistic(text)` then awaits the Server Action; action validates (Zod) + authorizes + inserts + `revalidatePath`; on error return `{error}` shown via `useActionState`; optimistic row disappears automatically; discuss temp-ID/key stability and idempotency.

> [!example] Q6 (Coding): "Write a `withAuth(schema, handler)` wrapper for actions."
> → See §7.3-E. Follow-ups: typed results (discriminated union), error mapping, audit logging, rate-limit strategy, testability.

---

## 🧾 Chapter 7 Cheat-Sheet

| Concept | One-liner |
|---|---|
| Server Component | Runs only on server; async; zero client JS; no state/effects/events |
| Client Component | `"use client"`; hydrated; state/effects/events/browser APIs |
| `"use client"` | **Module boundary**: file + its imports become client code |
| Serializable props | Primitives, plain data, Date/Map/Set, Promises, JSX, Server Actions: **not** functions |
| Children pattern | Client wrapper renders Server Components passed as `children` |
| `server-only` | Build error if server code leaks into client |
| `cache()` | Request-scoped memoization/dedupe of server fetches |
| Streaming | `Suspense` boundaries stream slow parts after the shell |
| Why RSC | Smaller bundles, direct backend access, fewer waterfalls, less hydration |
| SSR vs RSC | SSR = where HTML is produced; RSC = which code runs/ships where |
| Server Action | `"use server"` async fn → framework POST endpoint; usable in forms/transitions |
| Action security | **Public endpoint**: authN + authZ + validate + rate-limit |
| Actions ≠ reads | Serial POSTs; fetch via Server Components/loaders |
| Redirect gotcha | `redirect()` throws: don't wrap in try/catch |

### 🎯 Chapter 7 Rapid-Fire Practice

1. Take a fully client-rendered page and split it into Server + Client Components; report bundle size change.
2. Build a layout with a Client `ThemeProvider` that still renders Server Component children.
3. Write a Server Component that fetches three resources (two parallel, one dependent) and streams one section via Suspense.
4. Why can't you pass `onClick={() => ...}` from a Server to Client Component, and what are two fixes?
5. Implement a secure Server Action (`auth` + Zod + ownership check + `revalidateTag`) and unit test it.
6. Compare SSR, SSG, CSR, and RSC in a table for a news site and a dashboard.
7. Explain how `redirect()` works in actions and why it breaks inside `try/catch`.
8. Design when you'd use an API route instead of a Server Action.


---

# Chapter 8 FAANG Machine Coding & Interview Execution

> [!info] Chapter goal
> Convert knowledge into **offers**. Machine-coding rounds (45-90 min, build a working UI in a sandbox/editor) evaluate **requirements gathering, component design, state modeling, edge cases, accessibility, performance awareness, and communication**, not just whether it "works".

---

## 8.0 The Machine-Coding Playbook (use for every problem)

```mermaid
flowchart LR
    A["1. Clarify (5 min)"] --> B["2. Design: data model + components (5 min)"]
    B --> C["3. Build MVP, working end-to-end (20-25 min)"]
    C --> D["4. Harden: edge cases, a11y, perf (10 min)"]
    D --> E["5. Extend / discuss follow-ups (5-10 min)"]
```

**1. Clarify requirements (ask, don't assume)**
- Scope: "Is it client-side data or an API? Mock or real? How big is the dataset?"
- Features: must-have vs nice-to-have (keyboard support? responsive? animations?).
- Constraints: libraries allowed? styling? browser support? TypeScript?

**2. Model data first.** Choose the **state shape** (flat vs tree, IDs vs indexes). Derive everything else (never store derived state, Ch. 1.5).

**3. Component tree + ownership.** Who owns which state? (lift state up only as far as needed). Write a 5-line plan on screen.

**4. Build the thin vertical slice first**, then layer features. Commit working states mentally ("this works; now add X").

**5. Harden:** loading/empty/error states, rapid input, race conditions, large data, a11y (roles, labels, keyboard), cleanup in effects.

**6. Narrate.** Explain trade-offs aloud: "I'm using index-free IDs because items can reorder", "I'd debounce this at 300 ms".

> [!tip] Scoring rubric interviewers actually use
> **Problem solving** (clarification, decomposition) · **Code quality** (naming, structure, reuse, immutability) · **Correctness & edge cases** · **React fluency** (state placement, effects hygiene, keys, memoization where justified) · **UX/a11y** · **Communication**. Working code with a few gaps and clear reasoning beats perfect code you can't explain.

**Universal checklist (say it out loud):**
- [ ] Stable `key`s (IDs) · [ ] Immutable updates · [ ] Controlled inputs · [ ] Derived state computed in render
- [ ] Effect cleanup + abort · [ ] Loading / empty / error states · [ ] Keyboard + ARIA
- [ ] No unnecessary re-renders (state colocated; memo only if measured) · [ ] Reasonable file/component split

---

## 8.1 Common Machine-Coding Problems

### 1️⃣ Core Theory

Almost every problem reduces to **a handful of patterns**:

| Pattern | Seen in |
|---|---|
| Derived view from base state | Pagination, filters, search |
| Recursive component + tree immutability | Nested comments, file explorer, nested menus |
| Debounce + abort + cache | Autocomplete, typeahead |
| Index/state machine + timers + events | Carousel, tabs, stepper, accordion |
| Roving focus & ARIA widgets | Dropdown, tree, tabs, menu |
| Optimistic updates | Like button, todo, voting |
| Virtualization / infinite scroll | Feeds, tables |

We'll implement five classics end-to-end. Each section has: **Requirements → Approach → Code → Walkthrough → Edge cases/perf → Follow-ups.**

---

### Problem A: Pagination

**Requirements:** Show N items per page; Prev/Next; numbered pages with ellipsis (`1 … 4 5 6 … 20`); page size selector; works for client-side data (and server-side variant).

**Approach:** State = `page`, `pageSize`. Derive `totalPages`, `slice`, and the page-number list via a pure function (easy to unit test).

```jsx
// pagination.js (pure logic, testable)
export function getPageRange(current, total, siblings = 1) {
  const totalNumbers = siblings * 2 + 5;                // first, last, current, 2 ellipses
  if (total <= totalNumbers) return Array.from({ length: total }, (_, i) => i + 1);

  const left = Math.max(current - siblings, 1);
  const right = Math.min(current + siblings, total);
  const showLeftDots = left > 2;
  const showRightDots = right < total - 1;

  if (!showLeftDots && showRightDots) {
    const count = 3 + 2 * siblings;
    return [...Array.from({ length: count }, (_, i) => i + 1), "…", total];
  }
  if (showLeftDots && !showRightDots) {
    const count = 3 + 2 * siblings;
    return [1, "…", ...Array.from({ length: count }, (_, i) => total - count + 1 + i)];
  }
  return [1, "…", ...Array.from({ length: right - left + 1 }, (_, i) => left + i), "…", total];
}
```

```jsx
// Pagination.jsx
import { useState, useMemo } from "react";
import { getPageRange } from "./pagination";

export default function PaginatedList({ items, initialPageSize = 10 }) {
  const [page, setPage] = useState(1);
  const [pageSize, setPageSize] = useState(initialPageSize);

  const totalPages = Math.max(1, Math.ceil(items.length / pageSize));
  const safePage = Math.min(page, totalPages);                       // clamp if data shrinks

  const pageItems = useMemo(
    () => items.slice((safePage - 1) * pageSize, safePage * pageSize),
    [items, safePage, pageSize]
  );
  const range = getPageRange(safePage, totalPages);

  const changeSize = (e) => { setPageSize(Number(e.target.value)); setPage(1); };  // reset page

  return (
    <section>
      <ul>{pageItems.map((i) => <li key={i.id}>{i.title}</li>)}</ul>

      <nav aria-label="Pagination">
        <button onClick={() => setPage(safePage - 1)} disabled={safePage === 1}>Prev</button>

        {range.map((p, idx) =>
          p === "…" ? (
            <span key={`dots-${idx}`} aria-hidden="true">…</span>
          ) : (
            <button
              key={p}
              onClick={() => setPage(p)}
              aria-current={p === safePage ? "page" : undefined}
              aria-label={`Page ${p}`}
            >
              {p}
            </button>
          )
        )}

        <button onClick={() => setPage(safePage + 1)} disabled={safePage === totalPages}>Next</button>

        <label>
          Per page
          <select value={pageSize} onChange={changeSize}>
            {[5, 10, 20, 50].map((n) => <option key={n}>{n}</option>)}
          </select>
        </label>
      </nav>
      <p aria-live="polite">Page {safePage} of {totalPages}</p>
    </section>
  );
}
```

**Server-side variant:** replace slice with `useFetch(`/api/items?page=${page}&limit=${pageSize}`)`; keep previous page data visible while loading (`useTransition`/`keepPreviousData`); prefetch next page; **cursor-based** pagination for large/changing datasets.

**Walkthrough:** `getPageRange` always returns a constant-length window (stable UI width): first page, last page, current ± siblings, with ellipses when gaps exist. `safePage` clamps if `items` shrink (filters). Changing page size resets to page 1 (otherwise you could land on a page that doesn't exist). `aria-current="page"` marks the active button; `aria-live` announces changes.

**Edge cases/perf:** empty list (`totalPages = 1`, show empty state), page > total after filtering, offset vs cursor (inserts shift offset pages), URL sync (`?page=3` for shareable links), prefetch next page on hover, memoize slice only if items are huge.

**Follow-ups:** infinite scroll variant (IntersectionObserver sentinel), URL-synced pagination, virtualized table, jump-to-page input.

---

### Problem B: Nested Comments (Recursive Tree)

**Requirements:** Display threaded comments of arbitrary depth; reply (inline form); delete; collapse/expand thread; upvote.

**Approach:** State = tree `{id, author, text, votes, replies: []}`. **Recursive component** renders `replies`. Immutable tree updates via **pure recursive helpers** (or normalize into a flat map for O(1) updates).

```jsx
// treeUtils.js: immutable operations
export const addReply = (nodes, parentId, reply) =>
  nodes.map((n) =>
    n.id === parentId
      ? { ...n, replies: [...n.replies, reply] }
      : { ...n, replies: addReply(n.replies, parentId, reply) }
  );

export const removeNode = (nodes, id) =>
  nodes.filter((n) => n.id !== id).map((n) => ({ ...n, replies: removeNode(n.replies, id) }));

export const updateNode = (nodes, id, patch) =>
  nodes.map((n) =>
    n.id === id ? { ...n, ...patch(n) } : { ...n, replies: updateNode(n.replies, id, patch) }
  );

// Build tree from flat API data [{id, parentId, ...}] in O(n)
export function buildTree(flat) {
  const map = new Map(flat.map((c) => [c.id, { ...c, replies: [] }]));
  const roots = [];
  for (const c of map.values()) {
    if (c.parentId == null) roots.push(c);
    else map.get(c.parentId)?.replies.push(c);
  }
  return roots;
}
```

```jsx
// Comments.jsx
import { useReducer, useState, memo } from "react";
import { addReply, removeNode, updateNode } from "./treeUtils";

function reducer(state, a) {
  switch (a.type) {
    case "REPLY":  return addReply(state, a.parentId, a.reply);
    case "ROOT":   return [...state, a.reply];
    case "DELETE": return removeNode(state, a.id);
    case "VOTE":   return updateNode(state, a.id, (n) => ({ votes: n.votes + a.delta }));
    default: return state;
  }
}

export default function CommentSection({ initial = [] }) {
  const [comments, dispatch] = useReducer(reducer, initial);
  return (
    <section aria-label="Comments">
      <CommentForm onSubmit={(text) =>
        dispatch({ type: "ROOT", reply: newComment(text) })} />
      <ul style={{ listStyle: "none", paddingLeft: 0 }}>
        {comments.map((c) => <Comment key={c.id} comment={c} dispatch={dispatch} depth={0} />)}
      </ul>
    </section>
  );
}

const newComment = (text) => ({ id: crypto.randomUUID(), author: "You", text, votes: 0, replies: [] });

const Comment = memo(function Comment({ comment, dispatch, depth }) {
  const [collapsed, setCollapsed] = useState(false);
  const [replying, setReplying] = useState(false);
  const regionId = `replies-${comment.id}`;

  return (
    <li style={{ marginLeft: depth ? 16 : 0 }}>
      <div>
        <strong>{comment.author}</strong>
        <p>{comment.text}</p>
        <button onClick={() => dispatch({ type: "VOTE", id: comment.id, delta: 1 })} aria-label="Upvote">▲</button>
        <span>{comment.votes}</span>
        <button onClick={() => setReplying((r) => !r)}>Reply</button>
        <button onClick={() => dispatch({ type: "DELETE", id: comment.id })}>Delete</button>
        {comment.replies.length > 0 && (
          <button onClick={() => setCollapsed((c) => !c)} aria-expanded={!collapsed} aria-controls={regionId}>
            {collapsed ? `Show ${comment.replies.length} replies` : "Hide replies"}
          </button>
        )}
      </div>

      {replying && (
        <CommentForm
          autoFocus
          onSubmit={(text) => {
            dispatch({ type: "REPLY", parentId: comment.id, reply: newComment(text) });
            setReplying(false);
          }}
        />
      )}

      {!collapsed && comment.replies.length > 0 && (
        <ul id={regionId} style={{ listStyle: "none", paddingLeft: 0 }}>
          {comment.replies.map((r) => (
            <Comment key={r.id} comment={r} dispatch={dispatch} depth={depth + 1} />
          ))}
        </ul>
      )}
    </li>
  );
});

function CommentForm({ onSubmit, autoFocus }) {
  const [text, setText] = useState("");
  return (
    <form onSubmit={(e) => { e.preventDefault(); if (text.trim()) { onSubmit(text.trim()); setText(""); } }}>
      <label className="sr-only" htmlFor="c">Comment</label>
      <input id="c" autoFocus={autoFocus} value={text} onChange={(e) => setText(e.target.value)} placeholder="Write a comment…" />
      <button type="submit">Post</button>
    </form>
  );
}
```

**Walkthrough:** `Comment` renders itself for each reply (**recursion**: base case = no replies). All tree mutations live in **pure helpers** that copy only the path to the changed node (structural sharing, Ch. 1.5) so `memo(Comment)` can skip untouched branches. UI state that's *local to a comment* (`collapsed`, `replying`) stays in the component, while *data* lives in the reducer. `dispatch` is stable → no `useCallback` needed. `aria-expanded`/`aria-controls` expose collapse state.

**Edge cases/perf:** deep nesting (limit indentation depth, "continue thread" link), very large threads (virtualize or lazy-load replies), **normalize** to `{byId, childrenIds}` for O(1) updates, optimistic reply with temp ID, XSS (render text as text, never `dangerouslySetInnerHTML`), delete semantics (soft-delete "[deleted]" keeps thread structure), sorting (top/new) done via derived `useMemo`.

**Follow-ups:** persistence/API sync, load-more replies, edit, @mentions, real-time updates, a11y tree semantics.

---

### Problem C: Autocomplete / Typeahead Search

**Requirements:** Input shows suggestions as you type; debounce; keyboard navigation (↑ ↓ Enter Esc); highlight matched text; handle loading/empty/error; no stale/out-of-order results; accessible.

**Approach:** Combine hooks from Chapters 2-3: **debounce → abortable fetch → cache → derived highlighted list**, plus an **ARIA combobox** pattern.

```jsx
// useAutocomplete.js
import { useState, useEffect, useRef } from "react";

export function useAutocomplete(query, { delay = 300, minChars = 2, fetcher }) {
  const [state, setState] = useState({ status: "idle", items: [], error: null });
  const cache = useRef(new Map());

  useEffect(() => {
    const q = query.trim();
    if (q.length < minChars) { setState({ status: "idle", items: [], error: null }); return; }
    if (cache.current.has(q)) { setState({ status: "success", items: cache.current.get(q), error: null }); return; }

    const controller = new AbortController();
    const id = setTimeout(async () => {                    // debounce
      setState((s) => ({ ...s, status: "loading", error: null }));
      try {
        const items = await fetcher(q, controller.signal);
        cache.current.set(q, items);
        setState({ status: "success", items, error: null });
      } catch (error) {
        if (error.name !== "AbortError") setState({ status: "error", items: [], error });
      }
    }, delay);

    return () => { clearTimeout(id); controller.abort(); };  // cancel timer AND request
  }, [query, delay, minChars, fetcher]);

  return state;
}
```

```jsx
// Autocomplete.jsx
import { useState, useId, useRef } from "react";
import { useAutocomplete } from "./useAutocomplete";

const fetchCities = (q, signal) =>
  fetch(`/api/cities?q=${encodeURIComponent(q)}`, { signal }).then((r) => {
    if (!r.ok) throw new Error("Network error");
    return r.json();
  });

function Highlight({ text, query }) {
  const i = text.toLowerCase().indexOf(query.toLowerCase());
  if (!query || i === -1) return text;
  return (
    <>
      {text.slice(0, i)}<mark>{text.slice(i, i + query.length)}</mark>{text.slice(i + query.length)}
    </>
  );
}

export default function Autocomplete({ onSelect }) {
  const [query, setQuery] = useState("");
  const [open, setOpen] = useState(false);
  const [active, setActive] = useState(-1);
  const inputRef = useRef(null);
  const listId = useId();

  const { status, items, error } = useAutocomplete(query, { fetcher: fetchCities });

  const choose = (item) => { setQuery(item.name); setOpen(false); setActive(-1); onSelect?.(item); };

  const onKeyDown = (e) => {
    if (!open && e.key === "ArrowDown") { setOpen(true); return; }
    switch (e.key) {
      case "ArrowDown": e.preventDefault(); setActive((i) => (i + 1) % items.length); break;
      case "ArrowUp":   e.preventDefault(); setActive((i) => (i <= 0 ? items.length - 1 : i - 1)); break;
      case "Enter":     if (active >= 0) { e.preventDefault(); choose(items[active]); } break;
      case "Escape":    setOpen(false); setActive(-1); break;
    }
  };

  return (
    <div>
      <label htmlFor={`${listId}-input`}>City</label>
      <input
        id={`${listId}-input`}
        ref={inputRef}
        role="combobox"
        aria-expanded={open}
        aria-controls={listId}
        aria-autocomplete="list"
        aria-activedescendant={active >= 0 ? `${listId}-opt-${active}` : undefined}
        value={query}
        onChange={(e) => { setQuery(e.target.value); setOpen(true); setActive(-1); }}
        onKeyDown={onKeyDown}
        onBlur={() => setTimeout(() => setOpen(false), 100)}    // allow click on option first
        autoComplete="off"
      />

      {open && (
        <ul id={listId} role="listbox">
          {status === "loading" && <li role="presentation">Searching…</li>}
          {status === "error" && <li role="alert">{error.message}</li>}
          {status === "success" && items.length === 0 && <li role="presentation">No results</li>}
          {items.map((item, i) => (
            <li
              key={item.id}
              id={`${listId}-opt-${i}`}
              role="option"
              aria-selected={i === active}
              onMouseDown={(e) => e.preventDefault()}           // keep input focus
              onClick={() => choose(item)}
              style={{ background: i === active ? "#def" : undefined }}
            >
              <Highlight text={item.name} query={query.trim()} />
            </li>
          ))}
        </ul>
      )}
      <div aria-live="polite" className="sr-only">
        {status === "success" ? `${items.length} suggestions available` : ""}
      </div>
    </div>
  );
}
```

**Walkthrough:**
- **Hook:** guard short queries; **cache by query** (instant repeat results); `setTimeout` debounces, and the effect cleanup clears the timer **and aborts** in-flight requests → no stale/out-of-order responses (Ch. 2.3, 4.3).
- **Component:** `role="combobox"` + `aria-controls` + `aria-activedescendant` is the ARIA 1.2 pattern: DOM focus stays in the input while the "virtual focus" moves through options. `onMouseDown preventDefault` stops blur before click registers. Highlight splits text around the first match. Live region announces result counts for screen readers.
- **Keyboard:** wrap-around navigation; Enter selects; Esc closes.

**Edge cases/perf:** stale closures (effect deps include `fetcher`: must be stable, so define outside component or `useCallback`); cache growth (LRU/TTL); IME composition (`onCompositionStart/End` to avoid searching mid-composition); special chars in highlight (escape regex if you use regex); race conditions (handled by abort); large result lists (limit to ~10, virtualize if bigger); mobile keyboards; i18n; throttling server load; scroll active option into view (`scrollIntoView({block: 'nearest'})`); `useDeferredValue` for local filtering.

**Follow-ups:** multi-select chips, async-created items, grouped results, fuzzy search (Fuse.js), recent searches, server-side ranking, prefetch on focus.

---

### Problem D: File Explorer (Recursive Tree with CRUD)

**Requirements:** Nested folders/files; expand/collapse; add file/folder; rename; delete; (bonus) keyboard navigation and persisted expanded state.

**Approach:** Tree data `{id, name, type, children?}`. State: tree (reducer) + expanded IDs (`Set`). Recursive `Node` component. Pure helpers for immutable ops.

```jsx
// explorerUtils.js
export const mapTree = (node, id, fn) =>
  node.id === id
    ? fn(node)
    : node.children
    ? { ...node, children: node.children.map((c) => mapTree(c, id, fn)) }
    : node;

export const addChild = (root, parentId, child) =>
  mapTree(root, parentId, (n) => ({ ...n, children: [...(n.children ?? []), child] }));

export const rename = (root, id, name) => mapTree(root, id, (n) => ({ ...n, name }));

export const remove = (node, id) =>
  node.children
    ? { ...node, children: node.children.filter((c) => c.id !== id).map((c) => remove(c, id)) }
    : node;
```

```jsx
// FileExplorer.jsx
import { useReducer, useState, memo } from "react";
import { addChild, rename, remove } from "./explorerUtils";

const initial = {
  id: "root", name: "project", type: "folder",
  children: [
    { id: "src", name: "src", type: "folder", children: [
      { id: "app", name: "App.jsx", type: "file" },
      { id: "idx", name: "index.js", type: "file" },
    ]},
    { id: "pkg", name: "package.json", type: "file" },
  ],
};

function reducer(tree, a) {
  switch (a.type) {
    case "ADD":    return addChild(tree, a.parentId, { id: crypto.randomUUID(), name: a.name, type: a.kind, ...(a.kind === "folder" && { children: [] }) });
    case "RENAME": return rename(tree, a.id, a.name);
    case "DELETE": return remove(tree, a.id);
    default: return tree;
  }
}

export default function FileExplorer() {
  const [tree, dispatch] = useReducer(reducer, initial);
  return (
    <div role="tree" aria-label="File explorer">
      <Node node={tree} dispatch={dispatch} level={1} defaultOpen />
    </div>
  );
}

const Node = memo(function Node({ node, dispatch, level, defaultOpen = false }) {
  const isFolder = node.type === "folder";
  const [open, setOpen] = useState(defaultOpen);
  const [editing, setEditing] = useState(false);

  const add = (kind) => {
    const name = prompt(`New ${kind} name`);          // fine for interview; mention inline input as upgrade
    if (name?.trim()) { dispatch({ type: "ADD", parentId: node.id, kind, name: name.trim() }); setOpen(true); }
  };

  return (
    <div
      role="treeitem"
      aria-expanded={isFolder ? open : undefined}
      aria-level={level}
      style={{ marginLeft: level > 1 ? 16 : 0 }}
    >
      <div className="row">
        {isFolder && (
          <button onClick={() => setOpen((o) => !o)} aria-label={open ? "Collapse" : "Expand"}>
            {open ? "▾" : "▸"}
          </button>
        )}
        <span aria-hidden>{isFolder ? "📁" : "📄"}</span>

        {editing ? (
          <input
            autoFocus
            defaultValue={node.name}
            onBlur={(e) => { dispatch({ type: "RENAME", id: node.id, name: e.target.value || node.name }); setEditing(false); }}
            onKeyDown={(e) => {
              if (e.key === "Enter") e.currentTarget.blur();
              if (e.key === "Escape") setEditing(false);
            }}
          />
        ) : (
          <span onDoubleClick={() => setEditing(true)}>{node.name}</span>
        )}

        {isFolder && (<>
          <button onClick={() => add("file")} aria-label={`Add file to ${node.name}`}>＋📄</button>
          <button onClick={() => add("folder")} aria-label={`Add folder to ${node.name}`}>＋📁</button>
        </>)}
        {node.id !== "root" && (
          <button onClick={() => dispatch({ type: "DELETE", id: node.id })} aria-label={`Delete ${node.name}`}>🗑</button>
        )}
      </div>

      {isFolder && open && (
        <div role="group">
          {node.children.map((c) => (
            <Node key={c.id} node={c} dispatch={dispatch} level={level + 1} />
          ))}
        </div>
      )}
    </div>
  );
});
```

**Walkthrough:** Recursion terminates at files/empty folders. `open` and `editing` are **local UI state**; the tree is **domain state** in a reducer. Helpers copy only the changed path, so `memo(Node)` skips unaffected subtrees. `role="tree"/"treeitem"/"group"`, `aria-expanded`, `aria-level` expose structure. Inline rename on double-click with Enter/Escape/blur semantics.

**Edge cases/perf:** duplicate names in the same folder (validate), deleting a node that's being edited, moving nodes (drag & drop; prevent dropping a folder into its own descendant), huge trees (lazy-load children on expand, virtualize flattened visible rows), persisting expanded IDs (`Set` in state or URL), sorting (folders first), **normalized state** (`byId` + `childrenIds`) for O(1) updates, keyboard navigation (roving tabindex: ↑↓ move, →/← expand/collapse, Home/End, F2 rename, Delete).

**Follow-ups:** drag-and-drop, search/filter with auto-expand of matches, context menu, undo/redo (history stack), multi-select, file-type icons, path breadcrumbs.

---

### Problem E: Image Carousel

**Requirements:** Show one slide at a time; Prev/Next with wrap-around; dot indicators; autoplay that pauses on hover/focus; keyboard arrows; swipe on touch; accessible; no layout shift.

**Approach:** State = `index`. Timer in an effect with cleanup. Use CSS `transform: translateX(-index*100%)` for GPU-accelerated sliding. Pointer events for swipe.

```jsx
// Carousel.jsx
import { useState, useEffect, useRef, useCallback } from "react";

export default function Carousel({ slides, interval = 4000 }) {
  const [index, setIndex] = useState(0);
  const [paused, setPaused] = useState(false);
  const startX = useRef(null);
  const n = slides.length;

  const goTo = useCallback((i) => setIndex(((i % n) + n) % n), [n]);   // safe modulo (negatives)
  const next = useCallback(() => setIndex((i) => (i + 1) % n), [n]);
  const prev = useCallback(() => setIndex((i) => (i - 1 + n) % n), [n]);

  // Autoplay: respects pause + reduced motion
  useEffect(() => {
    const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    if (paused || reduce || n < 2) return;
    const id = setInterval(next, interval);
    return () => clearInterval(id);
  }, [paused, interval, next, n]);

  const onKeyDown = (e) => {
    if (e.key === "ArrowRight") next();
    if (e.key === "ArrowLeft") prev();
  };

  const onPointerDown = (e) => { startX.current = e.clientX; };
  const onPointerUp = (e) => {
    if (startX.current == null) return;
    const dx = e.clientX - startX.current;
    if (Math.abs(dx) > 50) (dx < 0 ? next : prev)();     // swipe threshold
    startX.current = null;
  };

  return (
    <section
      aria-roledescription="carousel"
      aria-label="Featured images"
      onMouseEnter={() => setPaused(true)}
      onMouseLeave={() => setPaused(false)}
      onFocus={() => setPaused(true)}
      onBlur={() => setPaused(false)}
      onKeyDown={onKeyDown}
      style={{ position: "relative", overflow: "hidden", aspectRatio: "16 / 9" }}   // no CLS
    >
      <div
        onPointerDown={onPointerDown}
        onPointerUp={onPointerUp}
        style={{
          display: "flex", height: "100%", touchAction: "pan-y",
          transform: `translateX(-${index * 100}%)`,
          transition: "transform 400ms ease",
        }}
        aria-live={paused ? "polite" : "off"}               // don't spam SR during autoplay
      >
        {slides.map((s, i) => (
          <div
            key={s.id}
            role="group"
            aria-roledescription="slide"
            aria-label={`${i + 1} of ${n}`}
            aria-hidden={i !== index}
            style={{ flex: "0 0 100%" }}
          >
            <img
              src={s.src}
              alt={s.alt}
              loading={i === 0 ? "eager" : "lazy"}
              draggable={false}
              style={{ width: "100%", height: "100%", objectFit: "cover" }}
            />
          </div>
        ))}
      </div>

      <button onClick={prev} aria-label="Previous slide" style={{ position: "absolute", left: 8, top: "50%" }}>‹</button>
      <button onClick={next} aria-label="Next slide" style={{ position: "absolute", right: 8, top: "50%" }}>›</button>

      <div role="tablist" aria-label="Choose slide" style={{ position: "absolute", bottom: 8, left: "50%", transform: "translateX(-50%)" }}>
        {slides.map((s, i) => (
          <button
            key={s.id}
            role="tab"
            aria-selected={i === index}
            aria-label={`Go to slide ${i + 1}`}
            onClick={() => goTo(i)}
            style={{ opacity: i === index ? 1 : 0.5 }}
          >●</button>
        ))}
      </div>
    </section>
  );
}
```

**Walkthrough:** All slides are rendered side-by-side in a flex row; `translateX` slides the track (compositor-only → smooth). `safe modulo` handles wrap-around for negative values. The autoplay effect re-subscribes when `paused/interval` change and always **cleans up** the interval. Pause on hover **and focus** (WCAG: users must be able to pause moving content). `prefers-reduced-motion` disables autoplay. `aria-roledescription` + labels give SR users "slide 2 of 5"; `aria-hidden` hides off-screen slides from AT; live region only active when not autoplaying. Pointer events cover mouse + touch + pen; `touch-action: pan-y` preserves vertical scroll.

**Edge cases/perf:** 0 or 1 slide, images failing (placeholder), **preload next image**, `aspect-ratio` prevents CLS, `loading="lazy"` for non-first, **infinite loop illusion** (clone first/last slides), tab hidden (`document.visibilitychange` → pause), rapid clicking during transition, RTL, avoid re-render of all slides each tick (memoize `Slide`, or only render index±1 for large sets), responsive images (`srcset`/`sizes`).

**Follow-ups:** infinite loop with clones, thumbnails, fullscreen lightbox, drag-follow swipe with velocity, lazy-loaded slides via IntersectionObserver, controlled API (`index`/`onChange`).

---

### 4️⃣ Performance & Optimizations (cross-cutting)

- **Colocate state; derive the rest.** (Pagination slice, filtered lists, highlighted text.)
- **Recursion + immutability + `memo`** = efficient tree updates; **normalize** for very large trees.
- **Always cancel work:** timers (`clearTimeout/Interval`), requests (`AbortController`), listeners.
- **Animate with `transform`/`opacity`;** avoid layout-triggering properties; `will-change` sparingly.
- **Avoid layout shift:** reserve space (`aspect-ratio`, skeleton sizes).
- **Large lists:** virtualize (Ch. 4.4) or paginate; **debounce** inputs; **cache** repeated queries.
- **Measure** with Profiler *if asked* "how would you optimize?": identify wasted renders first.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "How do you approach a machine-coding question you've never seen?"
> **Ideal:** Clarify requirements and constraints; define data model and component boundaries; build the simplest end-to-end slice; layer features by priority; handle loading/empty/error + keyboard/a11y; narrate trade-offs; finish with performance and extension discussion. (§8.0 playbook.)

> [!question] Q2: "Where do you put state in a recursive component tree (comments / file explorer)?"
> **Ideal:** Domain data (the tree) lives at the root in a reducer with pure immutable helpers; node-local UI state (expanded, editing, reply form open) stays in each node. Pass a stable `dispatch`. For scale: normalized state, memoized nodes, lazy children.

> [!question] Q3: "How do you prevent out-of-order responses in autocomplete?"
> **Ideal:** Debounce input; abort previous request in effect cleanup (AbortController) or compare a request ID; cache by query; show loading/empty/error states; keyboard + ARIA combobox.

> [!question] Q4: "What would you add to your carousel/pagination/explorer with more time?"
> **Ideal:** Prioritized list: a11y gaps, edge cases, URL sync/persistence, performance (virtualization/prefetch), tests, responsiveness, analytics. Show you can *prioritize*.

> [!example] Q5 (Coding): "Implement these under time pressure: Star Rating, Tabs, Accordion, Modal, Toast system, Infinite Scroll, Todo with undo, Tic-Tac-Toe, Stopwatch, Debounced search, OTP input, Multi-step form, Kanban drag & drop."
> **Approach:** Map each to the patterns table in §8.1: *Accordion/Tabs* → compound components + ARIA (Ch. 6.4); *Toast* → context + queue + timers w/ cleanup + `aria-live`; *Infinite scroll* → IntersectionObserver sentinel + cursor pagination + virtualization; *OTP* → array of refs, focus management, paste handling; *Undo* → history stack in reducer (`past/present/future`); *Tic-Tac-Toe* → derive winner from board state, don't store it.

---

## 8.2 Accessibility (a11y) Basics for Interviews

### 1️⃣ Core Theory

**Accessibility** means people with disabilities (blind/low vision, deaf, motor, cognitive) can perceive, operate, and understand your UI. It's a legal requirement in many regions (WCAG 2.2 AA is the common standard), improves SEO/UX for everyone, and **big tech interviewers explicitly check it**.

**WCAG's POUR principles:** **P**erceivable · **O**perable · **U**nderstandable · **R**obust.

**The First Rule of ARIA:** *If a native HTML element does the job, use it instead of adding ARIA.* `<button>` gives you focus, Enter/Space activation, role, and disabled semantics for free. `<div onClick>` gives none.

**How assistive tech works:** browsers build an **accessibility tree** from the DOM (role, name, state, value). Screen readers announce it; keyboard users traverse via Tab/arrow keys. Your job: ensure every interactive element has a **role, accessible name, state, and keyboard operability**.

```mermaid
flowchart LR
    DOM["DOM + ARIA attributes"] --> AT["Accessibility tree: role, name, state, value"]
    AT --> SR["Screen reader announcements"]
    AT --> VC["Voice control: 'click Submit'"]
    KB["Keyboard events"] --> DOM
```

**Core checklist (memorize):**

| Area | Practice |
|---|---|
| **Semantic HTML** | `<button>`, `<a href>`, `<nav>`, `<main>`, `<header>`, `<h1>-<h6>` in order, `<ul>/<li>`, `<table>` with `<th scope>`, `<label>` |
| **Names** | Every control has an accessible name: visible `<label for>`, `aria-label`, or `aria-labelledby`. Icon buttons need `aria-label`. |
| **Images** | Meaningful → descriptive `alt`; decorative → `alt=""`. |
| **Keyboard** | All functionality via keyboard; logical Tab order; **visible focus** (`:focus-visible`); no keyboard traps (except modals, intentionally). |
| **Focus management** | Move focus on route change/modal open; **restore** on close. |
| **Forms** | Labels, `aria-invalid`, `aria-describedby` for errors, `role="alert"`/live region for errors, `autocomplete` attributes. |
| **Dynamic content** | `aria-live` regions announce updates (toasts, results counts, form status). |
| **Color/contrast** | ≥ **4.5:1** text, 3:1 large text/UI; don't rely on color alone. |
| **Motion** | Respect `prefers-reduced-motion`; provide pause for auto-moving content. |
| **Touch targets** | ≥ 24×24 CSS px (WCAG 2.2 min), ideally 44×44. |
| **Language** | `<html lang>`; mark language changes. |

**Frequently used ARIA:** `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-expanded`, `aria-controls`, `aria-pressed`, `aria-selected`, `aria-current`, `aria-hidden`, `aria-live`, `aria-busy`, `role="alert|status|dialog|tablist|tab|tabpanel|listbox|option|combobox|menu|tree"`.

> [!warning] Bad ARIA is worse than no ARIA
> ARIA changes **semantics only**, not behavior. `role="button"` on a `div` still needs `tabIndex={0}` and Enter/Space handlers. `aria-hidden="true"` on a focusable element creates "ghost" controls.

### 2️⃣ Code Implementation

#### A. Native over fake

```jsx
// ❌ Inaccessible
<div className="btn" onClick={save}>Save</div>

// ✅ Native
<button type="button" onClick={save}>Save</button>

// If you absolutely must (don't): role + tabIndex + keyboard
<div role="button" tabIndex={0} onClick={save}
     onKeyDown={(e) => (e.key === "Enter" || e.key === " ") && (e.preventDefault(), save())}>
  Save
</div>
```

#### B. Accessible form with errors

```jsx
function Field({ id, label, error, hint, ...props }) {
  const hintId = hint ? `${id}-hint` : undefined;
  const errId = error ? `${id}-err` : undefined;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      {hint && <p id={hintId}>{hint}</p>}
      <input
        id={id}
        aria-invalid={!!error}
        aria-describedby={[hintId, errId].filter(Boolean).join(" ") || undefined}
        {...props}
      />
      {error && <p id={errId} role="alert">{error}</p>}
    </div>
  );
}
```

#### C. Modal with native `<dialog>` + focus restore (modern, minimal code)

```jsx
import { useEffect, useRef } from "react";

export function Modal({ open, onClose, title, children }) {
  const ref = useRef(null);

  useEffect(() => {
    const dialog = ref.current;
    if (open && !dialog.open) dialog.showModal();        // traps focus, inert background, Esc closes, restores focus
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog ref={ref} onClose={onClose} aria-labelledby="modal-title">
      <h2 id="modal-title">{title}</h2>
      {children}
      <button onClick={onClose}>Close</button>
    </dialog>
  );
}
```

#### D. Custom focus trap & return focus (if `<dialog>` isn't an option)

```jsx
function useFocusTrap(active, containerRef) {
  useEffect(() => {
    if (!active) return;
    const previouslyFocused = document.activeElement;
    const el = containerRef.current;
    const focusables = () =>
      el.querySelectorAll('a[href], button:not([disabled]), input, select, textarea, [tabindex]:not([tabindex="-1"])');
    focusables()[0]?.focus();

    const onKeyDown = (e) => {
      if (e.key !== "Tab") return;
      const items = [...focusables()];
      const first = items[0], last = items.at(-1);
      if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus(); }
      else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus(); }
    };
    el.addEventListener("keydown", onKeyDown);
    return () => { el.removeEventListener("keydown", onKeyDown); previouslyFocused?.focus(); };
  }, [active, containerRef]);
}
```

#### E. Roving tabindex (toolbar/tabs/menu/tree)

```jsx
function Toolbar({ items }) {
  const [active, setActive] = useState(0);
  const refs = useRef([]);

  const onKeyDown = (e) => {
    const last = items.length - 1;
    const map = { ArrowRight: (active + 1) % items.length, ArrowLeft: (active - 1 + items.length) % items.length, Home: 0, End: last };
    if (e.key in map) { e.preventDefault(); setActive(map[e.key]); refs.current[map[e.key]]?.focus(); }
  };

  return (
    <div role="toolbar" aria-label="Text formatting" onKeyDown={onKeyDown}>
      {items.map((it, i) => (
        <button
          key={it.id}
          ref={(el) => (refs.current[i] = el)}
          tabIndex={i === active ? 0 : -1}                 // only one tab stop
          onFocus={() => setActive(i)}
        >{it.label}</button>
      ))}
    </div>
  );
}
```

#### F. Live region announcer, skip link, reduced motion

```jsx
// Live announcements (toasts, async status)
function Announcer({ message }) {
  return <div role="status" aria-live="polite" className="sr-only">{message}</div>;
}

// Skip link (first focusable element in <body>)
<a href="#main" className="skip-link">Skip to content</a>
<main id="main" tabIndex={-1}>…</main>
```

```css
.sr-only { position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0 0 0 0); white-space:nowrap; }
.skip-link { position:absolute; left:-999px; }
.skip-link:focus { left:8px; top:8px; background:#fff; padding:8px; z-index:1000; }
:focus-visible { outline: 3px solid #1a73e8; outline-offset: 2px; }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
```

#### G. SPA route-change focus management

```jsx
function RouteAnnouncer() {
  const { pathname } = useLocation();
  const h1Ref = useRef(null);
  useEffect(() => {
    document.title = getTitleFor(pathname);
    document.querySelector("h1")?.focus();              // h1 has tabIndex={-1}
  }, [pathname]);
  return null;
}
```

### 3️⃣ Detailed Walkthrough

- **A:** The native `<button>` is focusable, activates on Enter/Space, exposes `role=button`, supports `disabled`, and works with voice control: all for free. The ARIA fallback replicates *only some* of it (must hand-code keyboard and focus styles).
- **B:** `label[for]` ties text to input (click target + accessible name). `aria-describedby` points to hint/error IDs so the screen reader reads them *after* the label. `aria-invalid` conveys state; `role="alert"` makes new errors announced immediately.
- **C:** `showModal()` gives **top-layer rendering, focus trapping, inert background, Esc handling, and focus restoration** natively, which replaces hundreds of lines of custom code. `aria-labelledby` gives the dialog a name.
- **D:** On activation: save the previously focused element, focus the first focusable inside, wrap Tab/Shift+Tab at edges; on cleanup restore focus. These are the three modal requirements (**trap, escape, restore**).
- **E:** Roving tabindex = **one Tab stop** for a composite widget; arrow keys move within. Active item gets `tabIndex=0`, others `-1`. Same pattern for tabs, menus, radio groups, trees, grids.
- **F:** `role=status` + `aria-live=polite` announces without interrupting; skip link lets keyboard users bypass nav; `:focus-visible` shows focus only for keyboard modality; reduced motion media query respects OS settings.
- **G:** SPAs don't reload the page, so screen readers don't know the "page" changed → update `document.title` and move focus (or announce) on route change.

### 4️⃣ Performance & Optimizations

- **Semantic HTML is free** (no JS/ARIA overhead) and improves SEO, reader modes, and testing queries.
- **Avoid over-announcing:** `aria-live="assertive"` interrupts; use `polite` and debounce rapid updates (e.g., typeahead counts).
- **Virtualized lists:** set `aria-rowcount/aria-rowindex` / `aria-setsize/aria-posinset` so SR users know the total (Ch. 4.4).
- **Focus management cost:** don't steal focus on every update; only on user-initiated context changes (open modal, route change, error on submit).
- **Automated testing:** `eslint-plugin-jsx-a11y` (static), `jest-axe`/`@axe-core/playwright` (runtime), Lighthouse; automation catches ~30-40% of issues: **manual keyboard + screen reader testing** (VoiceOver, NVDA) still required.
- **Design systems:** build accessible primitives once (Radix UI, React Aria, Headless UI) instead of reinventing menus/dialogs/comboboxes, since they encode years of a11y edge cases.
- **Don't remove focus outlines** (`outline: none`) without an equivalent replacement.
- **Hidden content:** `display:none`/`hidden` removes from AT & tab order; `aria-hidden` only removes from AT: don't hide focusable content. Use `inert` to disable subtrees.
- **Color contrast** with dark mode; test both themes.

### 5️⃣ FAANG Interview POV

> [!question] Q1: "What makes a component accessible? What do you check first?"
> **Ideal:** Semantic element choice; accessible name/role/state; full keyboard operability with visible focus; correct focus management for dynamic UI; proper labels/error associations; sufficient contrast; announcements for dynamic changes; motion preferences. Validate with axe + manual keyboard/screen reader pass.

> [!question] Q2: "When should you use ARIA? Explain the first rule of ARIA."
> **Ideal:** Prefer native elements; use ARIA only to fill gaps (custom widgets like combobox/tabs/tree) or to add relationships/state (`aria-expanded`, `aria-describedby`). ARIA adds semantics, not behavior; you must implement keyboard handling and focus yourself.

> [!question] Q3: "How do you make a modal accessible?"
> **Ideal:** Use `<dialog>.showModal()` or implement: `role="dialog"` + `aria-modal` + accessible name; **move focus in**, **trap** Tab, **close on Esc**, make background inert, **restore focus** to the trigger; prevent body scroll; announce title.

> [!question] Q4: "What is roving tabindex and when do you use it?"
> **Ideal:** Composite widgets expose a single tab stop; arrow keys move focus among children by toggling `tabIndex` 0/-1. Used in toolbars, tabs, menus, radio groups, trees, grids.

> [!example] Q5 (Coding): "Make this `div`-based dropdown accessible."
> **Approach:** Replace with `<button aria-haspopup="listbox" aria-expanded>` + `role="listbox"`/`option` (or native `<select>`), manage `aria-activedescendant` or roving focus, keyboard (↑↓ Home End Enter Esc, typeahead), label association, focus return on close, click-outside; explain why native `<select>` might be the best answer.

---

## 8.3 Testing React: React Testing Library & Jest Fundamentals

### 1️⃣ Core Theory

**Philosophy (the most important sentence in this section):**
> *"The more your tests resemble the way your software is used, the more confidence they can give you."* (Kent C. Dodds)

Test **user-visible behavior**, not **implementation details** (internal state, hook calls, component names, CSS classes, snapshot of entire trees).

| ❌ Implementation-detail test | ✅ Behavior test |
|---|---|
| `expect(wrapper.state('count')).toBe(1)` | Click "Increment", expect text "Count: 1" |
| Spy that `setState` was called | Expect the UI changed |
| Query by CSS class / test id first | Query by **role/label/text** (how users & AT find elements) |
| Giant snapshot | Targeted assertions |

**The tools:**
- **Jest** (or **Vitest**: near-identical API, faster with Vite): test runner, assertions (`expect`), mocks (`jest.fn`, `jest.mock`), fake timers, coverage.
- **React Testing Library (RTL):** renders components into a DOM (jsdom) and gives queries mimicking user perspective.
- **`@testing-library/user-event`:** realistic interactions (typing, clicking, keyboard, tab) → prefer over `fireEvent`.
- **`@testing-library/jest-dom`:** matchers like `toBeInTheDocument`, `toBeDisabled`, `toHaveAccessibleName`.
- **MSW (Mock Service Worker):** intercept network at the boundary → tests don't mock `fetch` internals.
- **Playwright/Cypress:** E2E for critical flows.

**Query priority (use top-most that works):**
1. `getByRole(role, {name})` ← best (also validates a11y)
2. `getByLabelText` (forms) → `getByPlaceholderText` (weak) → `getByText`
3. `getByDisplayValue`, `getByAltText`, `getByTitle`
4. `getByTestId` ← last resort

**Query variants:** `getBy*` (throws if missing; sync) · `queryBy*` (returns null: assert **absence**) · `findBy*` (**async**, waits: for things that appear later) · `*AllBy*` for multiple.

**Testing pyramid / trophy:** many **integration-style component tests** (RTL), fewer unit tests (pure functions/reducers/hooks), few E2E, plus static analysis (TypeScript, ESLint) as the base.

```mermaid
flowchart BT
    S["Static: TS + ESLint"] --> U["Unit: pure functions, reducers"]
    U --> I["Integration: RTL component tests (most value)"]
    I --> E["E2E: Playwright (critical journeys)"]
```

**React 19 specifics:** `act` is imported from `react` (not `react-dom/test-utils`); RTL v16+ requires installing `@testing-library/dom` and `@testing-library/react`; `react-test-renderer` is deprecated: don't use it.

### 2️⃣ Code Implementation

#### A. Setup (Vitest + RTL, similar for Jest)

```bash
npm i -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom msw jest-axe
```

```js
// vitest.config.js
export default { test: { environment: "jsdom", setupFiles: "./src/setupTests.js", globals: true } };

// src/setupTests.js
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";
afterEach(() => cleanup());
```

#### B. Basic interaction test

```jsx
// Counter.jsx
export default function Counter() {
  const [count, setCount] = useState(0);
  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
    </>
  );
}

// Counter.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increments the count when the button is clicked", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  expect(screen.getByText("Count: 0")).toBeInTheDocument();
  await user.click(screen.getByRole("button", { name: /increment/i }));
  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

#### C. Forms + async + network mocking (MSW)

```jsx
// LoginForm.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";
import LoginForm from "./LoginForm";

const server = setupServer(
  http.post("/api/login", async ({ request }) => {
    const { email } = await request.json();
    return email === "ada@example.com"
      ? HttpResponse.json({ ok: true })
      : HttpResponse.json({ message: "Invalid credentials" }, { status: 401 });
  })
);
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test("shows success after valid login", async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.type(screen.getByLabelText(/email/i), "ada@example.com");
  await user.type(screen.getByLabelText(/password/i), "secret123");
  await user.click(screen.getByRole("button", { name: /sign in/i }));

  expect(await screen.findByText(/welcome back/i)).toBeInTheDocument();   // async: findBy*
});

test("shows an accessible error for bad credentials", async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.type(screen.getByLabelText(/email/i), "bad@example.com");
  await user.type(screen.getByLabelText(/password/i), "nope");
  await user.click(screen.getByRole("button", { name: /sign in/i }));

  expect(await screen.findByRole("alert")).toHaveTextContent(/invalid credentials/i);
  expect(screen.getByRole("button", { name: /sign in/i })).toBeEnabled();
});

test("disables submit while pending", async () => {
  const user = userEvent.setup();
  render(<LoginForm />);
  await user.type(screen.getByLabelText(/email/i), "ada@example.com");
  await user.type(screen.getByLabelText(/password/i), "secret123");
  await user.click(screen.getByRole("button", { name: /sign in/i }));
  expect(screen.getByRole("button", { name: /signing in/i })).toBeDisabled();
});
```

#### D. Absence, `within`, and lists

```jsx
import { within } from "@testing-library/react";

test("removes a todo", async () => {
  const user = userEvent.setup();
  render(<Todos initial={["Buy milk", "Walk dog"]} />);

  const item = screen.getByRole("listitem", { name: /buy milk/i });   // or getByText(...).closest("li")
  await user.click(within(item).getByRole("button", { name: /delete/i }));

  expect(screen.queryByText("Buy milk")).not.toBeInTheDocument();     // queryBy for absence
  expect(screen.getAllByRole("listitem")).toHaveLength(1);
});
```

#### E. Timers (debounce) with fake timers

```jsx
test("debounces search requests", async () => {
  vi.useFakeTimers();                                   // jest.useFakeTimers() in Jest
  const onSearch = vi.fn();
  const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
  render(<SearchBox onSearch={onSearch} delay={300} />);

  await user.type(screen.getByRole("searchbox"), "react");
  expect(onSearch).not.toHaveBeenCalled();

  await vi.advanceTimersByTimeAsync(300);
  expect(onSearch).toHaveBeenCalledTimes(1);
  expect(onSearch).toHaveBeenCalledWith("react");
  vi.useRealTimers();
});
```

#### F. Context/providers: custom render helper

```jsx
// test-utils.jsx
import { render } from "@testing-library/react";
import { MemoryRouter } from "react-router-dom";
import { ThemeProvider } from "./ThemeContext";

export function renderWithProviders(ui, { route = "/", ...options } = {}) {
  const Wrapper = ({ children }) => (
    <MemoryRouter initialEntries={[route]}>
      <ThemeProvider>{children}</ThemeProvider>
    </MemoryRouter>
  );
  return render(ui, { wrapper: Wrapper, ...options });
}
```

#### G. Testing custom hooks & reducers

```jsx
import { renderHook, act } from "@testing-library/react";

test("useToggle toggles", () => {
  const { result } = renderHook(() => useToggle(false));
  expect(result.current.on).toBe(false);
  act(() => result.current.toggle());
  expect(result.current.on).toBe(true);
});

// Pure reducer: plain Jest/Vitest, no React
test("cartReducer adds item", () => {
  expect(cartReducer(initialCart, { type: "ITEM_ADDED", item: { id: 1, price: 2 } }).items).toHaveLength(1);
});
```

#### H. Mocking modules & functions

```jsx
vi.mock("./api", () => ({ fetchUser: vi.fn() }));      // jest.mock in Jest
import { fetchUser } from "./api";

test("renders user", async () => {
  fetchUser.mockResolvedValueOnce({ name: "Ada" });
  render(<Profile id="1" />);
  expect(await screen.findByRole("heading", { name: "Ada" })).toBeInTheDocument();
  expect(fetchUser).toHaveBeenCalledWith("1");
});
```

#### I. Accessibility assertion with axe

```jsx
import { axe, toHaveNoViolations } from "jest-axe";
expect.extend(toHaveNoViolations);

test("form has no a11y violations", async () => {
  const { container } = render(<SignupForm />);
  expect(await axe(container)).toHaveNoViolations();
});
```

#### J. Error boundary & Suspense behavior

```jsx
test("shows fallback on error", () => {
  vi.spyOn(console, "error").mockImplementation(() => {});
  const Bomb = () => { throw new Error("boom"); };
  render(<ErrorBoundary><Bomb /></ErrorBoundary>);
  expect(screen.getByRole("alert")).toBeInTheDocument();
});

test("shows skeleton then content", async () => {
  render(<Suspense fallback={<p>Loading…</p>}><LazyWidget /></Suspense>);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByRole("heading", { name: /widget/i })).toBeInTheDocument();
});
```

### 3️⃣ Detailed Walkthrough

- **Setup:** `jsdom` simulates a browser DOM; `cleanup` unmounts between tests; `jest-dom` adds readable DOM matchers.
- **B:** `userEvent.setup()` creates an instance that simulates real sequences (pointer down/up, focus, click), unlike `fireEvent.click` which dispatches a single synthetic event. `getByRole("button", {name})` finds the button *as assistive tech would*, and fails if the accessible name is wrong → **tests double as a11y checks**.
- **C:** MSW intercepts at the network layer, so the component's real `fetch` code runs (good: you're testing what ships). `onUnhandledRequest: "error"` catches forgotten mocks. `findBy*` = `waitFor` + `getBy` (polls until it appears or times out). Asserting the **pending** state ("Signing in…") verifies loading UX; asserting `role="alert"` verifies the error is announced.
- **D:** `queryBy*` returns `null` → the only correct query for "not in document". `within(item)` scopes queries to a subtree (avoids ambiguity with multiple "Delete" buttons).
- **E:** Fake timers make debounce deterministic (no real waiting). `advanceTimers` option keeps `userEvent` working with fake timers. Assert **no call before delay**, **one call after**.
- **F:** A custom render helper wraps providers once (router, theme, store, query client) to avoid repetition, and a fresh provider per test avoids state leakage.
- **G:** `renderHook` + `act` test hook logic in isolation; reducers are pure so skip React entirely.
- **H:** Module mocks isolate boundaries (API clients). Prefer **MSW** for network; mock modules for non-network collaborators (analytics, feature flags).
- **I:** `axe` runs WCAG rules on the rendered DOM; catches missing labels, bad ARIA, contrast (limited in jsdom), etc.
- **J:** Silence expected `console.error`; test fallback UI and async Suspense transitions with `findBy*`.

### 4️⃣ Performance & Optimizations (of your test suite & strategy)

- **Prefer integration tests over many shallow unit tests**: better confidence per test, fewer brittle mocks.
- **Query by role** → resilient to refactors (markup/CSS changes) and enforces accessibility.
- **Avoid snapshot sprawl:** big snapshots are noisy and get "update-blindly" approved. Use small, intentional snapshots (e.g., a serialized reducer output) or none.
- **Don't test implementation details:** no assertions on hook calls, internal state, or component instance methods; refactoring shouldn't break tests.
- **Avoid `waitFor` with side effects** and avoid wrapping `getBy*` in `waitFor` (use `findBy*`).
- **Flaky tests:** caused by real timers/network, shared global state, unawaited async, and order dependence. Use fake timers, MSW, isolated providers per test, `await` every `userEvent` call, reset mocks (`restoreMocks`/`clearMocks` config).
- **Speed:** Vitest/Jest parallelism, `--changed` / `--related`, avoid heavy global setup, mock expensive modules (charts, maps), shard in CI, keep jsdom tests focused (jsdom can't do layout: use Playwright for layout-dependent behavior).
- **Coverage ≠ quality:** chase meaningful behavior coverage (critical paths, edge cases), not 100% lines. Branch/mutation testing can highlight weak assertions.
- **Test the contract:** props in → UI out; user actions → callbacks/network; error and empty states; accessibility.
- **Server Components & Server Actions:** unit-test actions as plain async functions (mock auth/db); test Server Components via integration/E2E (Playwright) in the framework runtime, since RTL can't fully render async RSC.
- **Visual/regression:** Storybook + Chromatic/Percy for visual diffs; Playwright for cross-browser E2E of critical journeys (login, checkout).

### 5️⃣ FAANG Interview POV

> [!question] Q1: "How do you decide what to test in a React component?"
> **Ideal:** Test **behavior from the user's perspective**: what renders for given props/state, what happens on interactions, async states (loading/success/error/empty), accessibility roles/names, and integration with boundaries (network, router, context). Avoid testing internal state/implementation details so refactors don't break tests.

> [!question] Q2: "`getBy` vs `queryBy` vs `findBy`: when do you use each?"
> **Ideal:** `getBy*` for elements that must be present now (throws otherwise); `queryBy*` to assert **absence** (returns `null`); `findBy*` for elements that appear **asynchronously** (returns a promise, retries until timeout). Plural `*AllBy*` for multiple matches.

> [!question] Q3: "`fireEvent` vs `userEvent`? Why prefer `getByRole`?"
> **Ideal:** `userEvent` simulates complete realistic interaction sequences (focus, keydown/up, pointer events, typing delays) and catches issues like disabled/hidden elements; `fireEvent` dispatches one low-level event. `getByRole` mirrors how users/AT locate elements, encourages semantic HTML and doubles as an a11y check; `getByTestId` is a last resort.

> [!question] Q4: "How do you test code that calls an API / uses timers / uses context?"
> **Ideal:** Network → **MSW** at the boundary (or mock the API module for unit isolation). Timers → fake timers (`advanceTimersByTime`) with `userEvent`'s `advanceTimers`. Context/router/store → custom `renderWithProviders` wrapper with fresh instances per test.

> [!question] Q5: "Why are snapshot tests often discouraged?"
> **Ideal:** Large snapshots couple tests to markup details, produce noisy diffs that get blindly updated, and don't assert intent. Prefer explicit behavioral assertions; keep snapshots tiny/targeted if used.

> [!example] Q6 (Coding): "Write tests for this Autocomplete (debounced, async, keyboard)."
> **Approach:** MSW handler returning results by query; fake timers for debounce; type "ne" → assert no request before 300 ms, results after; `ArrowDown` ×2 + `Enter` → `onSelect` called with 2nd item and `aria-activedescendant` updated; request aborted when typing continues (assert handler call count); error state → `role="alert"`; empty state; axe check.

> [!example] Q7 (Coding): "Test a `useDebounce` hook."
> ```jsx
> test("useDebounce returns latest value after delay", () => {
>   vi.useFakeTimers();
>   const { result, rerender } = renderHook(({ v }) => useDebounce(v, 300), { initialProps: { v: "a" } });
>   rerender({ v: "ab" }); rerender({ v: "abc" });
>   expect(result.current).toBe("a");
>   act(() => vi.advanceTimersByTime(300));
>   expect(result.current).toBe("abc");
>   vi.useRealTimers();
> });
> ```

---

## 🧾 Chapter 8 Cheat-Sheet

| Topic | Key points |
|---|---|
| Playbook | Clarify → model data → thin slice → harden → extend; narrate trade-offs |
| Pagination | Derived `totalPages`/slice; clamp page; ellipsis algorithm; URL sync; cursor for big data |
| Nested comments | Recursive component; pure immutable tree helpers; local UI state vs domain state; normalize |
| Autocomplete | Debounce + abort + cache; ARIA combobox; keyboard; loading/empty/error |
| File explorer | Recursive tree; reducer + helpers; ARIA tree; lazy-load children; roving tabindex |
| Carousel | `transform` slide; safe modulo; autoplay w/ cleanup; pause on hover/focus; reduced motion; swipe |
| a11y core | Semantic HTML > ARIA; names/roles/states; keyboard + focus; live regions; contrast |
| Modal | `<dialog>.showModal()` or trap + Esc + restore focus |
| Testing | RTL: behavior over implementation; `getByRole` first; `userEvent`; `findBy` for async |
| Network/timers | MSW; fake timers; fresh providers per test |
| Test strategy | Integration-heavy; few E2E; no giant snapshots; fix flakiness at the source |

### 🎯 Chapter 8 Rapid-Fire Practice

1. Build Pagination (with ellipsis) + unit-test `getPageRange` for edge cases (total ≤ 7, first/last pages).
2. Build Nested Comments with add/delete/vote/collapse; then refactor to a normalized `byId` model.
3. Build Autocomplete with keyboard nav + ARIA combobox; write RTL tests with MSW and fake timers.
4. Build a File Explorer with rename/delete/add; add keyboard navigation (roving tabindex) and persist expanded folders.
5. Build a Carousel with autoplay, pause on hover/focus, swipe, reduced motion, and infinite loop.
6. Audit a page with axe + keyboard-only navigation; fix 5 issues.
7. Implement Modal (focus trap + restore), Toast (live region), Tabs (roving tabindex) from scratch.
8. Write behavior-driven tests for a login form: success, error, pending, validation, a11y.
9. Do a mock interview: 45 minutes, pick a random component from §8.1-Q5, narrate aloud, record yourself, and review against the rubric.

---

# 🏁 Course Wrap-Up: Your FAANG React Roadmap

```mermaid
flowchart LR
    C1["Ch1: Engine (VDOM, Fiber, JSX, state, immutability)"] --> C2["Ch2: Hooks basics"]
    C2 --> C3["Ch3: Advanced + custom hooks"]
    C3 --> C4["Ch4: Performance"]
    C4 --> C5["Ch5: React 19 (Compiler, use, Actions)"]
    C5 --> C6["Ch6: Architecture + routing + patterns"]
    C6 --> C7["Ch7: RSC + Server Actions"]
    C7 --> C8["Ch8: Machine coding, a11y, testing"]
```

### The 10 sentences that win interviews

1. **UI = f(state)**; React reconciles a new element tree against the old using O(n) heuristics (type + key).
2. **Render is pure and interruptible; commit is synchronous.** Side effects belong in handlers/effects.
3. **State is a snapshot per render**; use updater functions for dependent updates.
4. **Immutability enables cheap change detection** (`Object.is`) across `memo`, deps arrays, selectors.
5. **`useEffect` synchronizes with external systems**; it needs correct deps and cleanup. Don't use it for derived data or event handling.
6. **Measure before optimizing**; fix structure first (colocation), then memoize. The Compiler automates the rest.
7. **Server state ≠ client state ≠ URL state**: choose tools per category (TanStack Query / Zustand or RTK / router).
8. **Error boundaries + Suspense** give declarative failure and loading UX at the right granularity.
9. **RSC changes where code runs and ships**; Server Actions are public endpoints that need authN/authZ/validation.
10. **Accessibility and tests are part of "done"**: semantic HTML, keyboard, roles; test behavior, not implementation.

### 6-week study plan

| Week | Focus | Deliverable |
|---|---|---|
| 1 | Ch. 1-2 | Re-implement mini-React (`createElement`, `useState`, `useEffect` model) |
| 2 | Ch. 3-4 | 10 custom hooks + profile & optimize a slow list (memo → virtualization) |
| 3 | Ch. 5-6 | Rebuild a CRUD app with Actions + Zustand/TanStack Query + React Router loaders |
| 4 | Ch. 7 | Next.js app: RSC pages, streaming, Server Actions with Zod + auth |
| 5 | Ch. 8.1 | 2 machine-coding problems every 2 days, timed (45 min), with a11y pass |
| 6 | Ch. 8.2-8.3 + mocks | Full test suites for your projects; 3+ live mock interviews |

### Final interview-day checklist
- [ ] Ask clarifying questions · [ ] State assumptions · [ ] Model data first
- [ ] Working vertical slice before polish · [ ] Narrate trade-offs
- [ ] Keys, immutability, cleanup, loading/error/empty states
- [ ] Keyboard + labels + roles · [ ] Mention performance + testing + scaling follow-ups
- [ ] Leave 5 minutes to review and discuss extensions

> [!success] You've completed the syllabus 🎉
> Re-read each chapter's **FAANG Interview POV** sections, then practice the coding prompts under a timer. Ask me anytime for **mock interviews**, **deep dives** (Fiber internals, concurrent rendering/lanes, Suspense internals), **system-design for front-end** (feed, chat, Google Docs-like editor, design system), or **TypeScript for React**.

