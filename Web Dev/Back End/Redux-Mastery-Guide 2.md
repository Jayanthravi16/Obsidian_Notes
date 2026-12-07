---
title: Redux & Redux Toolkit Mastery Guide
tags: [redux, redux-toolkit, rtk-query, react, state-management, interviews, faang]
aliases: [Redux Guide, RTK Guide]
---

# 🧠 Redux & Redux Toolkit Mastery Guide: Beginner → Advanced → FAANG-Ready

> [!abstract] What this guide is
> A complete single-file path from "why does state management even need a library?" to designing state for machine-coding rounds and answering senior-level interview questions. It follows a **6-chapter syllabus** (Chapters 1-6), plus bonus chapters on advanced architecture, an interview bank, and a project plan.
> It complements [[React-FAANG-Mastery-Guide]].
>
> **Every topic uses the same structure:** 1. **Theory** (what/why/problem solved) · 2. **Code** (modern RTK 2.x / Redux 5 / React-Redux 9) · 3. **Walkthrough** (what each function does and *why*) · 4. **Pitfalls & Performance** · 5. **Interview POV** (questions with ideal answers).

> [!warning] Honest note about big-tech interviews
> FAANG/MAANG loops rarely ask Redux API trivia. They test **state-management reasoning**: where state lives, data flow, normalization, async, caching, performance, testing, and trade-offs between tools. Redux knowledge is directly valued at many product companies and large React codebases, and its mental models (unidirectional flow, reducers, selectors, normalization, optimistic updates) transfer to every state system. This guide trains both the API depth and the reasoning.

## ✅ Syllabus Coverage Matrix

| Syllabus item | Where it's covered |
|---|---|
| **Ch 1** Why Redux? Prop drilling, unpredictable mutations, complex trees | §1.1 (with runnable demos of each problem) |
| Flux architecture vs MVC | §1.2 (MVC cascade problem, mini Flux dispatcher, MVC vs Flux vs Redux table) |
| Core principles (single source of truth, read-only, pure functions) | §1.3 (each principle with violation + enforcement) |
| Redux vs Context vs Zustand (system-design question) | §1.6 (same feature built 3 ways, re-render analysis, scenario table, answer template) |
| **Ch 2** Why RTK replaced classic Redux (boilerplate, Immer) | §2.1, §2.6 |
| `configureStore`: setup, root reducer, default middleware | §2.2 |
| `createSlice` | §2.3-§2.6 |
| `<Provider>`, `useSelector`, `useDispatch` | §2.7 |
| **Ch 3** Problem with async in pure reducers | §3.1 |
| `createAsyncThunk`: pending / fulfilled / rejected | §3.3 |
| `extraReducers` for actions outside the slice | §3.4 |
| Redux-Saga / Redux-Observable (interview awareness) | §3.5 |
| **Ch 4** Flat/normalized vs nested state | §4.1 |
| `createEntityAdapter` CRUD | §4.2 |
| Why `useSelector` re-renders; `createSelector` fixes it | §4.3, §4.4 |
| Shallow vs reference equality | §4.5 |
| **Ch 5** Why RTK Query | §5.1 |
| `createApi`, `fetchBaseQuery` | §5.2 |
| Queries vs Mutations | §5.3 |
| Cache management, refetching, tags | §5.4 (+ §5.6-§5.7 production examples) |
| **Ch 6** Machine-coding state design: E-commerce cart, nested comments, live chat | §6.2, §6.3, §6.4 |
| Testing slices, thunks, connected components (Jest + RTL) | §6.5 |
| Redux DevTools: time-travel debugging, state inspection | §6.6 |
| **Bonus** | Ch 7 advanced patterns · Ch 8 interview bank · Ch 9 projects + cheat-sheet |

## 📚 Table of Contents

- [[#Roadmap - How To Master Redux]]
- [[#Chapter 1 - The State Management Problem and Flux Architecture]]
- [[#Chapter 2 - Redux Toolkit Fundamentals]]
- [[#Chapter 3 - Asynchronous Data and Side Effects]]
- [[#Chapter 4 - Performance Normalization and State Shape]]
- [[#Chapter 5 - RTK Query The Modern Data Fetching Era]]
- [[#Chapter 6 - FAANG Machine Coding and Execution]]
- [[#Chapter 7 - Advanced Architecture Patterns Bonus]]
- [[#Chapter 8 - Interview Question Bank]]
- [[#Chapter 9 - Projects Plan and Cheat-Sheet]]

---

# Roadmap - How To Master Redux

```mermaid
flowchart LR
    P["Prereqs: immutability, closures, React hooks"] --> C1["Ch1: Problem + Flux + core Redux + build mini-Redux"]
    C1 --> C2["Ch2: Redux Toolkit"]
    C2 --> C3["Ch3: Async (thunks, extraReducers, sagas awareness)"]
    C3 --> C4["Ch4: State shape, normalization, selectors, equality"]
    C4 --> C5["Ch5: RTK Query"]
    C5 --> C6["Ch6: Machine coding, testing, DevTools"]
    C6 --> B["Bonus: advanced patterns + interview drills"]
```

| Phase | Chapters | Time | You've mastered it when... |
|---|---|---|---|
| 0 Prereqs | Immutability, pure functions, closures, hooks (main guide Ch 1-3) | 3-5 days | You can explain why `state.push(x)` doesn't re-render |
| 1 Foundations | Ch 1 | 1 week | You can whiteboard `createStore` + middleware, and defend Redux vs Context vs Zustand |
| 2 Toolkit | Ch 2 | 4-5 days | You build a CRUD feature with slices in < 30 min |
| 3 Async | Ch 3 | 4-5 days | You can pick thunk vs saga vs listener vs RTK Query and justify it |
| 4 Shape & perf | Ch 4 | 1 week | You can normalize any API response and fix re-render storms |
| 5 Server state | Ch 5 | 1 week | You design tag-based caching + optimistic updates confidently |
| 6 Execution | Ch 6 | 1-1.5 weeks | You can complete cart / comments / chat rounds in 45-60 min with tests |
| 7 Polish | Ch 7-9 | ongoing | You answer the whole question bank aloud, unprompted |

> [!tip] How to practice
> After each section: close the guide and re-implement the code, explain every function aloud ("what/why"), then answer the Interview POV questions out loud. If you can't explain *why*, you haven't learned it yet.

---

# Chapter 1 - The State Management Problem and Flux Architecture

> [!info] Chapter goal
> Understand *why* Redux exists before learning *how*. By the end you can describe the three problems it solves, contrast Flux with MVC, state and defend the three principles, build Redux's core from scratch, and answer the classic "Redux vs Context vs Zustand" system-design question.

---

## 1.1 Why Do We Need Redux? The State Management Problem

### 1️⃣ Core Theory

**State** is any data that changes over time and affects what the user sees: logged-in user, cart items, filters, fetched lists, UI flags. In a small app, `useState` is enough. As an app grows, three problems appear **together**:

| Problem | What it feels like |
|---|---|
| **Prop drilling** | Data must pass through components that don't use it just to reach a deep descendant |
| **Unpredictable state mutations** | Anyone can change shared data anywhere; bugs say "who changed this and when?" |
| **Complex component trees** | Distant components (header badge, product page, checkout) must stay in sync with the same data |

```mermaid
flowchart TD
    subgraph Without["Without a central store"]
      A["App (owns user, cart)"] --> L["Layout"] --> S["Sidebar"] --> U["UserMenu"] --> AV["Avatar (needs user)"]
      A --> H["Header"] --> CB["CartBadge (needs cart)"]
      A --> P["ProductPage"] --> AB["AddToCart (changes cart)"]
    end
```

### 2️⃣ Code: the three problems, reproduced

#### Problem A: Prop drilling

```jsx
function App() {
  const [user, setUser] = useState({ name: "Ada", avatar: "/ada.png" });
  const [cart, setCart] = useState([]);
  return <Layout user={user} cart={cart} setCart={setCart} onLogout={() => setUser(null)} />;
}
// Layout and Sidebar don't use user/cart. They only forward them.
function Layout({ user, cart, setCart, onLogout }) {
  return (<><Header cart={cart} /><Sidebar user={user} onLogout={onLogout} /><Main cart={cart} setCart={setCart} /></>);
}
function Sidebar({ user, onLogout }) { return <UserMenu user={user} onLogout={onLogout} />; }
function UserMenu({ user, onLogout }) { return <Avatar user={user} />; }   // finally used 3 levels down
```
**Pain:** adding one field (`user.role`) or one callback means editing **every intermediate component**; refactors are risky; each intermediate re-renders when the prop changes.

#### Problem B: Unpredictable mutations ("who changed this?")

```jsx
const settings = { theme: "light", currency: "USD" };       // shared mutable object

function PricingTable() { settings.currency = "EUR"; /* "just for this table" */ }   // mutates shared data
function Navbar() { return <span>{settings.theme}</span>; }                          // not re-rendered, silently stale
function Checkout() { return <p>Pay in {settings.currency}</p>; }                    // sometimes EUR, sometimes USD?!
```
```jsx
// Direct mutation of React state: UI doesn't update, state is corrupted
const [cart, setCart] = useState([]);
cart.push(item);        // mutates in place; same reference
setCart(cart);          // React sees the same reference → bails out → no re-render
```
**Pain:** results depend on *call order and timing*. There's no log of changes, no single place to put a breakpoint, no way to replay. These are "Heisenbugs".

#### Problem C: Complex trees and cross-tree communication

```jsx
// "Fix": lift all state to the root and re-render the world on every change...
// ...or use ad-hoc event buses / globals:
const bus = new EventTarget();
function AddToCart() { bus.dispatchEvent(new CustomEvent("cart:add", { detail: item })); }
function CartBadge() {
  const [n, setN] = useState(0);
  useEffect(() => { const h = () => setN((x) => x + 1); bus.addEventListener("cart:add", h); return () => bus.removeEventListener("cart:add", h); }, []);
  return <span>{n}</span>;                                 // count duplicated in each listener, can drift
}
function Checkout() { /* needs the same cart → its own copy → inconsistent with the badge */ }
```
```mermaid
flowchart LR
    subgraph Tangled["Ad-hoc sharing: tangled, untraceable"]
      A1["AddToCart"] -.-> B1["CartBadge"]
      A1 -.-> C1["Checkout"]
      D1["Coupon"] -.-> C1
      D1 -.-> B1
      E1["Wishlist"] -.-> A1
    end
    subgraph Hub["Central store: hub and spoke"]
      A2["AddToCart"] --> S["Store"]
      D2["Coupon"] --> S
      S --> B2["CartBadge"]
      S --> C2["Checkout"]
    end
```

### What we actually want (requirements for a solution)
1. **One place** the shared state lives (single source of truth).
2. **One explicit way** to change it (so every change is named, loggable, and traceable).
3. **Predictable** updates (same inputs → same state).
4. Components **subscribe only to the slice they need** (no drilling, no needless re-renders).
5. **Testable** logic, separated from UI.
6. **Debuggable**: inspect, replay, and time-travel state changes.

That is exactly Redux's design.

### 3️⃣ Walkthrough
- **A** fails on *coupling*: structure is tied to data flow. **B** fails on *traceability*: no controlled write path. **C** fails on *consistency*: multiple copies of the same truth.
- Redux answers with **a store (where), actions (what happened), reducers (how state changes)**, covered in §1.3-§1.5.

### 4️⃣ Pitfalls & Performance (be balanced)
- Not every problem needs Redux. **Composition** (`children`/slots) often removes drilling; **Context** handles low-frequency globals; **local state** covers most UI.
- Redux is not "faster": its performance comes from **selector-based subscriptions** (§4.3).
- Misuse: putting *all* state (inputs, hover, modals) in Redux inflates ceremony with no benefit.

### 5️⃣ Interview POV

> [!question] Q1: "Why do we need a state management library like Redux?"
> **Ideal:** As apps grow, shared state causes prop drilling, scattered/untraceable mutations, and inconsistent copies across distant components. Redux centralizes state in a single store, makes changes explicit through dispatched actions handled by pure reducers, and lets components subscribe to just what they need, giving predictability, debuggability, and testability.

> [!question] Q2: "Prop drilling is bad: is Redux the only fix?"
> **Ideal:** No. Escalate: composition (children/slots) → colocate/lift state → Context (low-frequency data) → external store (Redux Toolkit/Zustand) for frequently-changing cross-tree state. Pick the least powerful tool that works.

> [!question] Q3: "What does 'unpredictable state mutation' mean in practice?"
> **Ideal:** Shared mutable objects changed from many places, with timing-dependent results, no history, and React missing the change because the reference didn't change. Redux forbids direct mutation: all writes go through reducers that return new state, which is loggable and replayable.

---

## 1.2 Flux Architecture vs MVC

### 1️⃣ Core Theory

#### MVC (Model-View-Controller)
- **Model:** data + business logic. **View:** UI. **Controller:** mediates user input → model updates → view updates.
- In classic server-side MVC this is clean: request → controller → model → view → response.
- In **client-side MVC** (Backbone, early Angular), there are **many models and many views**; views listen to models, models can update other models, and frameworks added **two-way data binding**. Flow becomes a **graph, not a line**.

```mermaid
flowchart LR
    V1["View A"] <--> M1["Model 1"]
    V2["View B"] <--> M1
    M1 <--> M2["Model 2"]
    V3["View C"] <--> M2
    M2 --> M1
    C["Controller(s)"] --> M1
    C --> M2
    V1 --> C
```

**The cascade problem:** a user action updates Model 1 → Model 1's change handler updates Model 2 → Model 2 updates Model 1 (derived value) → three views re-render in an order nobody can predict. Facebook's engineers described this class of problem (for example, an unread-notification badge that got out of sync with the real data) as the motivation for Flux in their 2014 talks.

#### Flux (Facebook, 2014)
A **pattern**, not a library, enforcing a **unidirectional** loop with four roles:

| Role | Responsibility |
|---|---|
| **Action** | Plain object describing something that happened (`{type: "ADD_TODO", text}`) |
| **Dispatcher** | Single hub; delivers every action to every registered store; no dispatching during a dispatch |
| **Store** | Holds state and logic for a domain; only changes in response to actions; emits `change` |
| **View** (React) | Reads from stores; user interaction creates new **actions** |

```mermaid
flowchart LR
    V["View"] -->|"creates"| A["Action"]
    A --> D["Dispatcher"]
    D --> S1["Store 1"]
    D --> S2["Store 2"]
    S1 -->|"change event"| V
    S2 -->|"change event"| V
```

**Key rule:** data flows **one way**. Views never mutate stores directly; stores never call each other's setters. Every state change has **an action with a name**, so you can answer "what happened?"

#### Redux = Flux simplified (inspired by Elm)

| | **MVC (client-side)** | **Flux** | **Redux** |
|---|---|---|---|
| Flow | Multi-directional graph | **Unidirectional** | **Unidirectional** |
| State location | Many models | Many stores | **One store**, one state tree |
| Who changes state | Models/controllers/views (two-way binding) | Stores, in response to actions | **Reducers** (pure functions) |
| Dispatcher | None | Explicit singleton | **Built into the store** (`store.dispatch`) |
| Mutability | Mutable models | Mutable inside stores | **Immutable** state, new objects |
| Traceability | Hard | Better (action log possible) | **Excellent** (action log, time-travel) |
| Side effects | Anywhere | In stores/action creators | **Middleware** (outside reducers) |
| Testing | Needs mocks of models/views | Stores need dispatcher | Reducers = pure functions |

### 2️⃣ Code

#### A. MVC-style cascade (the problem)

```js
// Backbone-flavoured: models notify each other
class Cart { constructor(){ this.items = []; this.listeners = []; }
  add(i){ this.items.push(i); this.listeners.forEach(l => l()); } }               // mutation + implicit notify
class Totals { constructor(cart, tax){ this.cart = cart; this.tax = tax;
  cart.listeners.push(() => { this.total = cart.items.length * 10; tax.recalc(this); }); } }   // model updates model
class Tax { constructor(){ this.listeners = []; } recalc(totals){ this.value = totals.total * 0.1; this.listeners.forEach(l => l()); } }
// Views listen to cart, totals, AND tax → order of updates depends on registration order; add one more listener and bugs appear.
```

#### B. A tiny Flux implementation

```js
// dispatcher.js
class Dispatcher {
  #callbacks = new Map(); #nextId = 1; #dispatching = false;
  register(cb) { const id = this.#nextId++; this.#callbacks.set(id, cb); return id; }
  unregister(id) { this.#callbacks.delete(id); }
  dispatch(action) {
    if (this.#dispatching) throw new Error("Cannot dispatch in the middle of a dispatch.");
    this.#dispatching = true;
    try { for (const cb of this.#callbacks.values()) cb(action); }
    finally { this.#dispatching = false; }
  }
}
export const dispatcher = new Dispatcher();

// todoStore.js
class TodoStore {
  #todos = []; #listeners = new Set();
  constructor() { dispatcher.register((action) => this.#onAction(action)); }
  #onAction(action) {
    switch (action.type) {
      case "todo/added":   this.#todos = [...this.#todos, { id: crypto.randomUUID(), text: action.text, done: false }]; break;
      case "todo/toggled": this.#todos = this.#todos.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t)); break;
      default: return;                                   // not my action → no change event
    }
    this.#listeners.forEach((l) => l());                 // emit change
  }
  getAll() { return this.#todos; }
  subscribe(l) { this.#listeners.add(l); return () => this.#listeners.delete(l); }
}
export const todoStore = new TodoStore();

// actions.js: the ONLY way views change data
export const addTodo = (text) => dispatcher.dispatch({ type: "todo/added", text });

// React view
function TodoList() {
  const todos = useSyncExternalStore(todoStore.subscribe.bind(todoStore), () => todoStore.getAll());
  return <ul>{todos.map((t) => <li key={t.id}>{t.text}</li>)}</ul>;
}
// <button onClick={() => addTodo("Learn Flux")}>
```

### 3️⃣ Walkthrough
- **A:** `Cart.add` mutates and notifies; `Totals` reacts by recalculating and poking `Tax`, which notifies views. The final state depends on **listener registration order**; there is no single place showing "what happened".
- **B:**
  - `Dispatcher.dispatch` hands the action to **every** registered store; the `#dispatching` guard prevents re-entrant dispatches (the Flux rule that avoids cascades).
  - `TodoStore` is the **only** code that mutates its data; it reacts to named actions via `switch` and ignores unknown ones.
  - The view subscribes (via `useSyncExternalStore`) and re-renders on change. The view can only call `addTodo` (an **action creator**) → data flows one way.
  - Redux keeps this loop but **replaces many stores + dispatcher with one store whose reducers are pure functions**.

### 4️⃣ Pitfalls & Performance
- Flux/Redux add **indirection**: more code for simple features. The payoff is traceability at scale.
- "Unidirectional" does not mean *no cycles*: UI → action → state → UI is a **loop**, but each step is explicit and ordered.
- MVC is not "bad"; it fits server-rendered apps well. The problem is **unconstrained client-side two-way binding graphs**.

### 5️⃣ Interview POV

> [!question] Q1: "Explain Flux vs MVC."
> **Ideal:** MVC (esp. client-side) lets models and views update each other in a graph, often with two-way binding, causing cascading, hard-to-trace updates. Flux enforces a unidirectional loop: View → Action → Dispatcher → Store → View. Stores change only in response to actions, so every state change has a name and a single path, making apps predictable and debuggable.

> [!question] Q2: "How is Redux different from Flux?"
> **Ideal:** Single store instead of many; no separate dispatcher (`store.dispatch`); reducers are pure functions instead of store logic with mutable state; immutable state enabling time-travel and cheap change detection; middleware for side effects.

> [!question] Q3: "Is Flux a library?"
> **Ideal:** It's an architecture/pattern; many implementations exist (Facebook's Flux, Reflux, Alt, Redux, etc.). Redux is the one that won.

> [!example] Q4 (Coding): "Implement a minimal dispatcher and one store, and subscribe a view."
> → §1.2-B. Mention re-entrancy guard, unsubscribe, and how you'd evolve it into Redux (one store + reducer).

---

## 1.3 Core Redux Principles

### 1️⃣ Core Theory

Redux is built on **three principles**. Each one *removes a class of bugs*.

#### Principle 1: Single source of truth
The **entire application state** lives in **one object tree inside one store**.

```js
// ❌ Truth scattered: each can disagree
const [user] = useState(...);           // component A
localStorage.setItem("cart", ...);      // module B
window.__theme = "dark";                // global C

// ✅ One tree
{
  auth:  { userId: "u1", status: "authenticated" },
  cart:  { items: { p1: { qty: 2 } } },
  prefs: { theme: "dark" }
}
```
**Why it matters:** serialize the whole app (bug reports, persistence), **hydrate** from the server (`preloadedState`), debug in one inspector, implement undo/redo as "swap the tree".

```js
const store = configureStore({ reducer, preloadedState: JSON.parse(window.__PRELOADED_STATE__) });
```

#### Principle 2: State is read-only
The **only** way to change state is to **dispatch an action**: a plain object describing *what happened*.

```js
// ❌ Direct write
store.getState().cart.items.p1.qty = 5;       // bypasses the system (RTK freezes state in dev → TypeError)

// ✅ Intent as an action
store.dispatch({ type: "cart/qtyChanged", payload: { id: "p1", qty: 5 } });
```
**Why:** every change is **named, serializable, loggable, replayable**. Views and network callbacks can't write; they *request* a change.

#### Principle 3: Changes are made with pure functions (reducers)
`(previousState, action) => nextState`: same input → same output, **no side effects**, **no mutation**.

```js
// ✅ Pure
function cartReducer(state = { items: {} }, action) {
  switch (action.type) {
    case "cart/itemAdded": {
      const prev = state.items[action.payload.id];
      return { ...state, items: { ...state.items, [action.payload.id]: { ...action.payload, qty: (prev?.qty ?? 0) + 1 } } };
    }
    default: return state;
  }
}

// ❌ Impure: mutation, randomness, network, time
function bad(state, action) { state.items.push(action.payload); fetch("/log"); return { ...state, at: Date.now(), id: Math.random() }; }
```
**Purity checklist:** no mutation of arguments · no `fetch`/timers/`localStorage` · no `Date.now()`/`Math.random()` · no dispatching · deterministic. **Why:** replay/time-travel, easy tests (`expect(reducer(a, x)).toEqual(b)`), safe re-execution (StrictMode, concurrent rendering), cheap change detection (`prev === next`).

```mermaid
flowchart LR
    UI["UI / network / timers"] -->|"dispatch(action)"| ST["Store"]
    ST -->|"(state, action)"| R["Pure reducer"]
    R -->|"new state"| ST
    ST -->|"notify"| UI
```

### Key vocabulary

| Term | Meaning | Example |
|---|---|---|
| **State** | The single JS object tree | `{ todos: [...], user: {...} }` |
| **Action** | Plain object with a string `type` (+ optional payload) describing an event | `{ type: "todos/added", payload: "Learn Redux" }` |
| **Action creator** | Function that returns an action | `const added = (text) => ({ type: "todos/added", payload: text })` |
| **Reducer** | Pure `(state, action) => newState` | `todosReducer` |
| **Store** | Holds state; exposes `getState`, `dispatch`, `subscribe` | `createStore(reducer)` |
| **Dispatch** | Sends an action to the store | `store.dispatch(added("x"))` |
| **Selector** | Function that reads/derives data from state | `(state) => state.todos.length` |
| **Middleware** | Code that intercepts actions between dispatch and reducer | thunk, logger |
| **Enhancer** | Extends the store itself | `applyMiddleware`, devtools |

### Benefits and costs (be balanced in interviews)

| ✅ Benefits | ⚠️ Costs |
|---|---|
| Predictable: same state + action → same result | Indirection; more files/concepts |
| **Time-travel debugging**, action log, Redux DevTools | Boilerplate (greatly reduced by RTK) |
| Centralized, testable logic (reducers are pure functions) | Overkill for small apps |
| Great for large teams: conventions & structure | Learning curve (immutability, middleware) |
| Middleware ecosystem (async, logging, persistence) | Every dispatch runs all reducers/selectors (needs good selector discipline) |
| Works outside React (any UI, Node) | Not a data-fetching cache by itself (use RTK Query) |

> [!important] When to use Redux (the Redux team's own guidance)
> Use it when: lots of app state needed in many places; state updates frequently; update logic is complex; app code is medium/large with multiple devs; you want to inspect/replay state changes (devtools). **Don't** use it for: purely local UI state, simple apps, or server cache alone (prefer RTK Query/TanStack Query).

### The Mental Model: A Bank Ledger

Think of a **bank ledger**:
- **State** = current balance.
- **Action** = a transaction slip: "Deposit $50" (describes what happened).
- **Reducer** = the teller's rulebook: given current balance and slip, compute the new balance. *The teller never edits history; they write a new balance.*
- **Store** = the bank vault holding the balance and the record of the process.
- **Subscribers** = notification service telling customers the balance changed.
- **DevTools** = the audit log listing every slip, enabling "rewind to Tuesday".

### When Redux Is the Wrong Tool (Pitfalls)
- Don't put **everything** in Redux. Local UI state (open/closed, input text) belongs in `useState`; form state in a form library; server cache in RTK Query/TanStack Query; URL state in the router.
- Redux isn't "faster": its performance comes from **selector-based subscriptions** (components re-render only when their selected data changes) and from structuring state well.

---

## 1.4 Redux Core Fundamentals in Practice (Vanilla Redux)


> [!note] About `createStore`
> In **Redux 5**, `createStore` is marked **deprecated** (still works) to steer people to **Redux Toolkit's `configureStore`**. We use `legacy_createStore` (identical) in this module so you understand the core. Real projects should use RTK (Chapters 2 and 4).

### 1.4.1 Theory

#### Actions
Plain objects with a **string `type`** (Redux 5 enforces string types). Convention: **`"domain/eventName"`**, written as an **event** ("what happened"), not a setter.

```js
{ type: "todos/added", payload: { id: 1, text: "Learn Redux" } }
```
- `payload` is a convention (Flux Standard Action); `error`, `meta` are optional.
- **Action creators** reduce typos and centralize shape.

#### Reducers: rules
1. Signature `(state = initialState, action) => nextState`.
2. **Never mutate** `state` or `action`. Return **new** objects/arrays for changed parts.
3. **No side effects:** no API calls, no `Date.now()`, no `Math.random()`, no dispatching.
4. Return the **same state** for unknown actions (`default: return state`).
5. Handle `undefined` state by default parameter (Redux dispatches an init action).

#### Store API (just 3 methods that matter)
| Method | Purpose |
|---|---|
| `getState()` | Return current state |
| `dispatch(action)` | Run reducer, save state, notify subscribers |
| `subscribe(listener)` | Register callback after each dispatch; returns `unsubscribe` |

#### `combineReducers`
Splits state management into **slices**: each key of the state is managed by its own reducer, and `combineReducers` produces one root reducer that calls each slice reducer with *its slice* of state, and returns a new root only if some slice changed (reference check).

```mermaid
graph TD
    Root["rootReducer = combineReducers(( todos, filter ))"] --> T["todosReducer(state.todos, action)"]
    Root --> F["filterReducer(state.filter, action)"]
    T --> N["new state.todos"]
    F --> M["new state.filter"]
    N --> O["new root state (todos, filter)"]
    M --> O
```

#### Selectors
Functions that **read and derive** data from state: `selectVisibleTodos(state)`. Keep state minimal (raw data) and **derive** everything else, so there's one source of truth and no sync bugs.

### 1.4.2 Code: Vanilla Redux (counter + todos)

```js
// vanilla-redux.js
import { legacy_createStore as createStore, combineReducers } from "redux";

/* ---------- Action types & creators ---------- */
const ADDED = "todos/added";
const TOGGLED = "todos/toggled";
const REMOVED = "todos/removed";
const FILTER_CHANGED = "filter/changed";

let nextId = 1; // NOTE: in a real app generate ids in the action creator, not the reducer
export const todoAdded = (text) => ({ type: ADDED, payload: { id: nextId++, text, done: false } });
export const todoToggled = (id) => ({ type: TOGGLED, payload: id });
export const todoRemoved = (id) => ({ type: REMOVED, payload: id });
export const filterChanged = (filter) => ({ type: FILTER_CHANGED, payload: filter });

/* ---------- Reducers ---------- */
function todosReducer(state = [], action) {
  switch (action.type) {
    case ADDED:
      return [...state, action.payload];                                  // new array
    case TOGGLED:
      return state.map((t) => (t.id === action.payload ? { ...t, done: !t.done } : t)); // new object only for changed todo
    case REMOVED:
      return state.filter((t) => t.id !== action.payload);
    default:
      return state;                                                       // unknown action => same ref
  }
}

function filterReducer(state = "all", action) {
  return action.type === FILTER_CHANGED ? action.payload : state;
}

const rootReducer = combineReducers({ todos: todosReducer, filter: filterReducer });

/* ---------- Store ---------- */
export const store = createStore(rootReducer);

/* ---------- Selectors ---------- */
export const selectTodos = (s) => s.todos;
export const selectFilter = (s) => s.filter;
export const selectVisibleTodos = (s) => {
  const todos = selectTodos(s);
  switch (selectFilter(s)) {
    case "done":   return todos.filter((t) => t.done);
    case "active": return todos.filter((t) => !t.done);
    default:       return todos;
  }
};

/* ---------- Using it ---------- */
const unsubscribe = store.subscribe(() => {
  console.log("state changed:", store.getState());
});

store.dispatch(todoAdded("Learn Redux"));
store.dispatch(todoAdded("Build mini-Redux"));
store.dispatch(todoToggled(1));
store.dispatch(filterChanged("done"));
console.log(selectVisibleTodos(store.getState())); // [{id:1, text:"Learn Redux", done:true}]
unsubscribe();                                      // stop listening
```

### 1.4.3 Walkthrough (function by function)

| Piece | What it does | Why |
|---|---|---|
| `todoAdded(text)` | Action creator: builds `{type, payload}` | Central place for action shape → no typos, easy reuse. (Id generation here keeps the reducer **pure/deterministic**.) |
| `todosReducer(state = [], action)` | Computes next `todos` array for each action | Pure function: same input → same output, enabling time travel and tests. `state = []` provides the initial value when Redux dispatches its init action. |
| `case ADDED: [...state, payload]` | Returns **new array** with the item appended | Mutation (`push`) would keep the same reference → subscribers/React can't detect change. |
| `case TOGGLED: state.map(...)` | New array; only the matching item is replaced by `{...t, done: !t.done}` | **Structural sharing**: untouched todos keep identity → cheap comparisons, memoized children skip rendering. |
| `default: return state` | Returns the *same reference* for unrelated actions | Required: every slice reducer sees **every** action; returning the same reference tells `combineReducers` "nothing changed". |
| `combineReducers({...})` | Builds the root reducer mapping state keys → slice reducers | Modularity: each slice owns its logic; root state is `{todos, filter}`. |
| `createStore(rootReducer)` | Creates the store, runs init action to populate initial state | Gives `getState/dispatch/subscribe`. |
| `store.subscribe(cb)` | Registers a callback invoked **after every dispatch**; returns `unsubscribe` | This is how UI bindings (React-Redux) learn about changes. The callback **doesn't receive state**; call `getState()`. |
| `selectVisibleTodos` | Derives filtered list from raw state | Keeps state **normalized/minimal**; derived data is computed, never stored. |

**Execution trace of `store.dispatch(todoToggled(1))`:**
1. Store calls `rootReducer(currentState, action)`.
2. `combineReducers` calls `todosReducer(state.todos, action)` → new todos array; `filterReducer(state.filter, action)` → same string.
3. Since `todos` changed, it returns a **new root object** `{todos: newTodos, filter}`.
4. Store replaces `currentState`, then calls each subscriber.

### 1.4.4 Using Vanilla Redux with React (React-Redux basics)

React-Redux binds a store to React components using `Provider` (context) and hooks.

```jsx
// main.jsx
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { store } from "./vanilla-redux";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

```jsx
// TodoApp.jsx
import { useState } from "react";
import { useSelector, useDispatch } from "react-redux";
import { todoAdded, todoToggled, selectVisibleTodos } from "./vanilla-redux";

export default function TodoApp() {
  const todos = useSelector(selectVisibleTodos);   // subscribe to derived data
  const dispatch = useDispatch();                  // get dispatch function
  const [text, setText] = useState("");            // LOCAL UI state stays local

  const submit = (e) => {
    e.preventDefault();
    if (!text.trim()) return;
    dispatch(todoAdded(text.trim()));
    setText("");
  };

  return (
    <>
      <form onSubmit={submit}>
        <input value={text} onChange={(e) => setText(e.target.value)} />
        <button>Add</button>
      </form>
      <ul>
        {todos.map((t) => (
          <li key={t.id} onClick={() => dispatch(todoToggled(t.id))}
              style={{ textDecoration: t.done ? "line-through" : "none" }}>
            {t.text}
          </li>
        ))}
      </ul>
    </>
  );
}
```

**Walkthrough:**
- `<Provider store>` puts the store in React Context so any descendant can access it. It does **not** re-render the tree on every state change; it only provides the *store reference*.
- `useSelector(selector)`: runs `selector(store.getState())`, subscribes to the store, and **re-renders the component only if the selected value changes** (strict `===` by default). Internally uses `useSyncExternalStore`.
- `useDispatch()`: returns `store.dispatch` (stable reference).
- `text` is local UI state → `useState`. Not everything belongs in Redux.

### 1.4.5 Pitfalls & Performance

> [!bug] Classic bugs
> 1. **Mutating state** (`state.push`, `state.done = true`) → UI not updating, broken devtools.
> 2. **Impure reducer** (`Date.now()`, `Math.random()`, `fetch`) → non-reproducible state; generate IDs/timestamps in **action creators** or `prepare` callbacks (RTK).
> 3. **Forgetting `default: return state`** → state becomes `undefined`.
> 4. **Returning a new array from `useSelector` every time** (`state.todos.filter(...)` inline) → re-render on *every* dispatch. Memoize with `createSelector` (Chapters 2 and 4).
> 5. **Dispatching inside a reducer** → error ("Reducers may not dispatch actions").
> 6. **Non-serializable data** (functions, class instances, Promises) in state/actions breaks devtools/persist/time-travel.

**Redux Style Guide essentials (Priority A):** don't mutate; reducers must be pure; no non-serializable values in state/actions; one store per app; **write reducers as `switch` or (better) with RTK `createSlice`**; keep logic in reducers; model actions as **events**; name types `domain/eventName`; **normalize** relational data; **derive** data with selectors; **use RTK**.

### 1.4.6 Interview POV

> [!question] Q1: "Why must reducers be pure and must not mutate state?"
> **Ideal:** Redux (and React-Redux) detect changes by **reference equality**. Mutation keeps the same reference → no notification/re-render. Purity ensures reproducibility (time-travel, replay, testing, hot reload) and safe re-execution. Side effects belong in middleware/thunks/listeners.

> [!question] Q2: "What does `combineReducers` do internally?"
> **Ideal:** It returns a root reducer that iterates over slice reducers, passing each its own state slice and the action; collects results into a new object; and returns the **previous root state if every slice returned its previous reference**, otherwise the new object. It also validates that each reducer returns non-`undefined` for init/unknown actions.

> [!question] Q3: "How does the UI know when state changes?"
> **Ideal:** Store notifies subscribers after each dispatch; React-Redux's hooks subscribe via `useSyncExternalStore`, re-run selectors, and re-render only when the selected value changes by reference/equality function.

> [!question] Q4: "Why do actions need a `type` and should be serializable?"
> **Ideal:** `type` is how reducers identify events; serializable actions enable logging, persistence, replay, and devtools time-travel; middleware like thunk is the controlled exception for function "actions".

> [!example] Q5 (Coding): "Write a reducer for a shopping cart that increments quantity for duplicate items, removes at qty 0, and computes total via a selector."
> ```js
> function cartReducer(state = [], { type, payload }) {
>   switch (type) {
>     case "cart/itemAdded": {
>       const found = state.find((i) => i.id === payload.id);
>       return found
>         ? state.map((i) => (i.id === payload.id ? { ...i, qty: i.qty + 1 } : i))
>         : [...state, { ...payload, qty: 1 }];
>     }
>     case "cart/itemDecremented":
>       return state
>         .map((i) => (i.id === payload ? { ...i, qty: i.qty - 1 } : i))
>         .filter((i) => i.qty > 0);
>     default: return state;
>   }
> }
> const selectTotal = (state) => state.cart.reduce((s, i) => s + i.price * i.qty, 0);
> ```

---

## 1.5 Build Redux From Scratch (Internals)


> [!info] Why do this?
> Interviewers love "implement `createStore` / `applyMiddleware` / thunk". Building it makes middleware, enhancers, and the entire Redux model obvious. This is **the highest ROI exercise** in the guide.

### 1.5.1 Theory: what a store really is

A store is a **closure** holding `state`, a list of `listeners`, and the `reducer`; it exposes three functions. Middleware wraps `dispatch`; enhancers wrap `createStore`.

```mermaid
flowchart LR
    A["dispatch(action)"] --> M1["middleware 1"] --> M2["middleware 2"] --> M3["middleware 3"] --> D["store.dispatch (reducer)"]
    D --> L["notify listeners"]
```

### 1.5.2 Code: mini-Redux library

```js
// mini-redux.js

/* ============ createStore ============ */
export function createStore(reducer, preloadedState, enhancer) {
  // Support createStore(reducer, enhancer)
  if (typeof preloadedState === "function" && enhancer === undefined) {
    enhancer = preloadedState;
    preloadedState = undefined;
  }
  // Enhancer wraps createStore itself (e.g., applyMiddleware, devtools)
  if (enhancer !== undefined) return enhancer(createStore)(reducer, preloadedState);

  let state = preloadedState;
  let listeners = [];
  let isDispatching = false;

  function getState() {
    if (isDispatching) throw new Error("You may not call store.getState() while the reducer is executing.");
    return state;
  }

  function subscribe(listener) {
    let subscribed = true;
    listeners.push(listener);
    return function unsubscribe() {
      if (!subscribed) return;
      subscribed = false;
      listeners = listeners.filter((l) => l !== listener);
    };
  }

  function dispatch(action) {
    if (typeof action !== "object" || action === null)
      throw new Error("Actions must be plain objects. Use middleware for async actions.");
    if (typeof action.type !== "string")
      throw new Error('Actions must have a string "type" property.');
    if (isDispatching) throw new Error("Reducers may not dispatch actions.");

    try {
      isDispatching = true;
      state = reducer(state, action);          // the ONLY place state changes
    } finally {
      isDispatching = false;
    }

    const snapshot = [...listeners];            // listeners added during notify run next time
    snapshot.forEach((l) => l());
    return action;
  }

  dispatch({ type: "@@redux/INIT" });           // populate initial state from reducers' defaults
  return { getState, subscribe, dispatch };
}

/* ============ combineReducers ============ */
export function combineReducers(reducers) {
  const keys = Object.keys(reducers);
  return function combination(state = {}, action) {
    let hasChanged = false;
    const next = {};
    for (const key of keys) {
      const prevSlice = state[key];
      const nextSlice = reducers[key](prevSlice, action);
      if (nextSlice === undefined) throw new Error(`Reducer "${key}" returned undefined.`);
      next[key] = nextSlice;
      hasChanged ||= nextSlice !== prevSlice;
    }
    hasChanged ||= keys.length !== Object.keys(state).length;
    return hasChanged ? next : state;           // preserve reference if nothing changed
  };
}

/* ============ compose ============ */
export function compose(...fns) {
  if (fns.length === 0) return (arg) => arg;
  if (fns.length === 1) return fns[0];
  return fns.reduce((a, b) => (...args) => a(b(...args)));   // compose(f,g,h)(x) = f(g(h(x)))
}

/* ============ applyMiddleware ============ */
export function applyMiddleware(...middlewares) {
  return (createStoreFn) => (reducer, preloadedState) => {
    const store = createStoreFn(reducer, preloadedState);

    let dispatch = () => {
      throw new Error("Dispatching while constructing middleware is not allowed.");
    };
    const api = {
      getState: store.getState,
      dispatch: (action) => dispatch(action),   // late-bound: uses the FINAL composed dispatch
    };

    const chain = middlewares.map((mw) => mw(api));          // each returns (next) => (action) => ...
    dispatch = compose(...chain)(store.dispatch);            // wrap original dispatch
    return { ...store, dispatch };
  };
}

/* ============ Middleware examples ============ */
// signature: (api) => (next) => (action) => result
export const thunk = ({ dispatch, getState }) => (next) => (action) =>
  typeof action === "function" ? action(dispatch, getState) : next(action);

export const logger = ({ getState }) => (next) => (action) => {
  console.group(action.type);
  console.log("prev", getState());
  const result = next(action);
  console.log("action", action);
  console.log("next", getState());
  console.groupEnd();
  return result;
};
```

```js
// usage.js
import { createStore, combineReducers, applyMiddleware, thunk, logger } from "./mini-redux";

const counter = (state = 0, a) => (a.type === "inc" ? state + 1 : state);
const store = createStore(combineReducers({ counter }), applyMiddleware(thunk, logger));

store.dispatch({ type: "inc" });
store.dispatch((dispatch, getState) => {                    // thunk: function "action"
  setTimeout(() => dispatch({ type: "inc" }), 500);
});
```

#### Bonus: React bindings from scratch (`Provider`, `useSelector`, `useDispatch`)

```jsx
// mini-react-redux.jsx
import { createContext, useContext, useSyncExternalStore } from "react";

const StoreContext = createContext(null);

export function Provider({ store, children }) {
  return <StoreContext value={store}>{children}</StoreContext>;
}

export function useStore() {
  const store = useContext(StoreContext);
  if (!store) throw new Error("Wrap your app in <Provider store={...}>");
  return store;
}

export const useDispatch = () => useStore().dispatch;

export function useSelector(selector, isEqual = Object.is) {
  const store = useStore();
  let last;                                         // cache last selected value
  const getSnapshot = () => {
    const next = selector(store.getState());
    if (last !== undefined && isEqual(last, next)) return last;   // keep stable reference
    return (last = next);
  };
  return useSyncExternalStore(store.subscribe, getSnapshot, getSnapshot);
}
```

### 1.5.3 Walkthrough

**`createStore`**
- **Enhancer support:** `enhancer(createStore)(reducer, preloadedState)`. Enhancers receive `createStore`, return a new `createStore`. That's how middleware/devtools extend the store without modifying it.
- **Closure variables** (`state`, `listeners`) are private: the *only* way to change `state` is `dispatch` → enforcing principle #2.
- **Guards:** plain-object/`type` checks; `isDispatching` flag prevents reducers from dispatching or reading state mid-computation (keeps reducers pure).
- **`dispatch`:** run reducer → store result → notify listeners. Copying `listeners` to `snapshot` ensures subscribe/unsubscribe during notification doesn't corrupt iteration.
- **`dispatch({type:"@@redux/INIT"})`:** reducers see `undefined` state and return their default → initial state tree built.

**`combineReducers`**
- Loops slices; each slice reducer sees **its own slice** only; `hasChanged` becomes true if any slice reference differs; returns **old root state** if nothing changed → keeps references stable → prevents needless re-renders downstream.

**`compose`**
- Right-to-left function composition: `compose(a,b,c)(x) = a(b(c(x)))`. Used to chain middleware wrappers.

**`applyMiddleware`**
- Creates the base store, then builds the `api` object `{getState, dispatch}` passed to each middleware.
- `api.dispatch` is **late-bound** (`(action) => dispatch(action)`) so when middleware dispatches, the action goes through the **entire chain again** (e.g., thunk dispatching plain actions passes through logger too).
- `chain = middlewares.map(mw => mw(api))`: each yields `(next) => (action) => ...`.
- `compose(...chain)(store.dispatch)`: wraps the original dispatch so the first middleware runs first: `thunk(logger(dispatch))`.
- Returns the store with the **enhanced `dispatch`**.

**Middleware signature** `store => next => action => result`:
- `store` (api): `getState` & `dispatch`.
- `next`: calls the next middleware (or the real `dispatch` at the end).
- `action`: current action. **Calling `next(action)` passes it on; not calling it swallows the action** (that's how thunk intercepts functions).

**`thunk`:** if the "action" is a function, **call it with `(dispatch, getState)`** and don't pass it to the reducer; else forward. That's the entire library (really).

**`useSelector`:** uses `useSyncExternalStore(subscribe, getSnapshot)`. `getSnapshot` runs the selector and returns a **referentially stable** value when equal so React doesn't loop/re-render. Real React-Redux adds subscription batching, dev-mode stability checks, and tearing protection.

### 1.5.4 Pitfalls & Performance
- Middleware order matters: `applyMiddleware(thunk, logger)` → logger sees *plain* actions only (thunk consumed function actions); reversed order logs functions.
- A middleware that forgets `return next(action)` breaks `dispatch`'s return value (thunks returning promises rely on it).
- Don't call `dispatch` inside middleware **construction** (throws in Redux).
- `useSelector` that returns a **new object/array each call** breaks `useSyncExternalStore` stability → infinite loops/re-renders (real React-Redux warns in dev).
- Listeners are called on **every** dispatch even if state didn't change; efficiency comes from per-component selectors comparing results.

### 1.5.5 Interview POV

> [!question] Q1: "Implement `createStore`." → §1.5.2. Mention: closure state, init action, listener snapshot, enhancer support, validations.
> **Follow-ups:** What if a listener unsubscribes during notification? (snapshot copy). Why can't reducers dispatch? (purity/infinite loops)

> [!question] Q2: "Explain middleware. How does `applyMiddleware` work?"
> **Ideal:** Middleware are functions `store => next => action` forming a chain around `dispatch`. `applyMiddleware` creates the store, gives each middleware `{getState, dispatch}`, composes them right-to-left around the original dispatch so execution flows left-to-right. Each can inspect/transform/delay/swallow actions or dispatch new ones; enables async, logging, analytics, crash reporting.

> [!question] Q3: "Write redux-thunk." → one-liner in §1.5.2. Explain it intercepts function actions and injects `dispatch/getState`.

> [!question] Q4: "What's the difference between middleware and enhancer?"
> **Ideal:** Middleware customizes **`dispatch`** (action pipeline). Enhancers customize the **store** (`createStore`) itself: can add APIs/wrap any method (e.g., devtools, persistence). `applyMiddleware` is itself an enhancer.

> [!example] Q5 (Coding): "Write a `crashReporter` middleware and a `debounce` middleware."
> ```js
> export const crashReporter = () => (next) => (action) => {
>   try { return next(action); }
>   catch (err) { report(err, { action }); throw err; }
> };
>
> export const debounceMiddleware = () => {
>   const timers = {};                                  // per-store timer registry (closure)
>   return (next) => (action) => {                      // middleware: () => next => action
>     const delay = action.meta?.debounce;
>     if (!delay) return next(action);
>     clearTimeout(timers[action.type]);
>     timers[action.type] = setTimeout(() => next(action), delay);   // only the last action in the window proceeds
>   };
> };
> ```

---

## 1.6 Redux vs Context API vs Zustand (The System-Design Question)

> [!question] The question as interviewers ask it
> *"We're building a large React app. How do you decide between Context, Redux Toolkit, and Zustand for global state?"* A strong answer **classifies the state first**, compares tools on **specific axes** (re-rendering, tooling, scale, middleware, SSR), and ends with a **recommendation with trade-offs**, not a favorite.

### 1️⃣ Core Theory

| Tool | What it fundamentally is | Update model | Subscription granularity |
|---|---|---|---|
| **Context API** | A **dependency-injection channel**, not a state manager. Needs `useState`/`useReducer` to hold state. | `setState`/`dispatch` in a Provider | **None**: every consumer re-renders when the `value` reference changes |
| **Redux Toolkit** | Single **external store** with actions/reducers, middleware, devtools | `dispatch(action)` → pure reducers (Immer) | **Selectors**: re-render only if the selected value changes |
| **Zustand** | Minimal **external store** hook (`create`), no Provider required | `set()` calls inside store actions | **Selectors**: same idea, lighter API |

**Under the hood:** Redux and Zustand are *external stores* (`getState`, `setState`/`dispatch`, `subscribe`) bound to React through `useSyncExternalStore`, so components can subscribe to a **slice**. Context stores nothing; it only propagates a value down the tree and re-renders **all** consumers when it changes.

### 2️⃣ Code: the same feature, three ways

**Feature:** `theme` (rarely changes) + `cart` (changes often). Requirement: a `<ThemeToggle>` must **not** re-render when the cart changes.

#### A. Context + useReducer (naive: one context)

```jsx
const AppContext = createContext(null);

function appReducer(state, action) {
  switch (action.type) {
    case "cart/added":   return { ...state, cart: [...state.cart, action.item] };
    case "theme/toggled": return { ...state, theme: state.theme === "light" ? "dark" : "light" };
    default: return state;
  }
}

export function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, { theme: "light", cart: [] });
  const value = useMemo(() => ({ state, dispatch }), [state]);        // new object whenever ANY part changes
  return <AppContext value={value}>{children}</AppContext>;
}

function ThemeToggle() {
  const { state, dispatch } = useContext(AppContext);                 // subscribed to EVERYTHING
  console.log("ThemeToggle render");                                   // logs on every cart change ❌
  return <button onClick={() => dispatch({ type: "theme/toggled" })}>{state.theme}</button>;
}
```

**Fix within Context (split by domain and by read/write):**

```jsx
const ThemeContext = createContext(null);        // changes rarely
const CartStateContext = createContext(null);    // changes often
const CartDispatchContext = createContext(null); // never changes (dispatch is stable)
// Consumers pick only the contexts they need. Works, but more providers + manual discipline.
```

#### B. Zustand

```jsx
import { create } from "zustand";

export const useStore = create((set) => ({
  theme: "light",
  cart: [],
  toggleTheme: () => set((s) => ({ theme: s.theme === "light" ? "dark" : "light" })),
  addToCart: (item) => set((s) => ({ cart: [...s.cart, item] })),
}));

function ThemeToggle() {
  const theme = useStore((s) => s.theme);                 // subscribed ONLY to theme
  const toggleTheme = useStore((s) => s.toggleTheme);
  console.log("ThemeToggle render");                        // NOT logged on cart changes ✅
  return <button onClick={toggleTheme}>{theme}</button>;
}
// No Provider needed. Total code: ~15 lines.
```

#### C. Redux Toolkit

```jsx
const prefsSlice = createSlice({ name: "prefs", initialState: { theme: "light" },
  reducers: { themeToggled: (s) => { s.theme = s.theme === "light" ? "dark" : "light"; } } });
const cartSlice = createSlice({ name: "cart", initialState: { items: [] },
  reducers: { itemAdded: (s, a) => { s.items.push(a.payload); } } });

const store = configureStore({ reducer: { prefs: prefsSlice.reducer, cart: cartSlice.reducer } });

function ThemeToggle() {
  const theme = useSelector((s) => s.prefs.theme);        // re-renders only if theme changes ✅
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(prefsSlice.actions.themeToggled())}>{theme}</button>;
}
// + Provider at the root, DevTools, middleware, RTK Query available.
```

### 3️⃣ Walkthrough: what re-renders when `addToCart` runs?

| Tool / setup | `ThemeToggle` | `CartBadge` | Why |
|---|---|---|---|
| Context (single value) | ✅ re-renders (wasted) | ✅ | New context value reference → **all** consumers update |
| Context (split) | ❌ | ✅ | Only the cart context's consumers update |
| Zustand + selector | ❌ | ✅ | Selector result for theme unchanged (`===`) |
| RTK + `useSelector` | ❌ | ✅ | Same: selector compares results |

**Key insight:** Context's problem is **not performance of Context itself**; it's *lack of selector-based subscription*. Fix it by splitting, memoizing, or moving to a store that has selectors.

### 4️⃣ Decision matrix (use this in interviews)

| Axis | Context + hooks | Redux Toolkit | Zustand |
|---|---|---|---|
| **Boilerplate** | Low (but grows with splitting) | Medium (low for RTK) | **Lowest** |
| **Re-render control** | Poor (no selectors) | **Excellent** | **Excellent** |
| **DevTools / time-travel** | ❌ | ⭐ best-in-class | ✅ (devtools middleware) |
| **Middleware / side-effect story** | ❌ (DIY effects) | ⭐ thunks, listeners, RTK Query, sagas | basic middleware, DIY async |
| **Server-state caching** | ❌ | ✅ **RTK Query** | ❌ (pair with TanStack Query) |
| **Conventions for large teams** | weak | ⭐ strong (Style Guide, slices, typed hooks) | flexible → needs team rules |
| **SSR/RSC friendliness** | ✅ (per-tree) | ✅ with per-request store | ⚠️ avoid module singletons on server; use per-request store pattern |
| **Outside-React access** | ❌ | ✅ `store.getState()` | ✅ `useStore.getState()` |
| **Testing** | Wrap in providers | Pure reducers, real store | Reset store between tests |
| **Bundle size** | 0 KB | ~10-15 KB+ (RTKQ extra) | ~1 KB |
| **Learning curve** | Lowest | Medium | Low |
| **Hiring/ecosystem familiarity** | universal | very high | growing |

### Scenario table (what to choose and why)

| Scenario | Pick | Reasoning |
|---|---|---|
| Theme, locale, auth user (read-mostly) | **Context** | Low-frequency, app-wide, no extra dependency |
| Small/medium app, shared client state, fast iteration | **Zustand** | Minimal code, selectors, no provider |
| Large app, 20+ engineers, complex flows, audits/debugging | **Redux Toolkit** | Conventions, devtools, middleware, typed patterns |
| Heavy server data (lists, caching, invalidation) | **RTK Query** (or TanStack Query) | Server state ≠ client state |
| Drag position, cursor, video time (60 Hz) | **Local state / refs** | Don't notify a global store at frame rate |
| Filters, pagination, selected tab | **URL (router)** | Shareable/bookmarkable |
| Forms | Local state / form library | Per-keystroke global updates are wasteful |
| Undo/redo, replay, "attach app state to a bug report" | **Redux** | Pure reducers + serializable state |

### The system-design answer template (memorize this structure)

1. **Classify state:** server cache · client domain · UI-local · URL · form.
2. **Start minimal:** local state → lifted state/composition → Context for low-frequency globals.
3. **Escalate with evidence:** if updates are frequent, many components subscribe, or debugging/teams need structure → external store with selectors.
4. **Choose:** Zustand (lean) vs RTK (conventions, middleware, devtools, RTK Query, large teams).
5. **Mitigate risks:** normalize data, memoize selectors, serializable state, typed hooks, tests.
6. **State trade-offs and exit paths:** "Zustand and RTK both use selector subscriptions, so migrating later is feasible if hooks hide the store."

```mermaid
flowchart TD
    S["Need shared state"] --> Q1{"Server data?"}
    Q1 -- "Yes" --> RQ["RTK Query / TanStack Query"]
    Q1 -- "No" --> Q2{"Local to a subtree?"}
    Q2 -- "Yes" --> L["useState + lift/compose"]
    Q2 -- "No" --> Q3{"Low-frequency & app-wide?"}
    Q3 -- "Yes" --> C["Context"]
    Q3 -- "No" --> Q4{"Large team, complex flows, devtools/middleware needed?"}
    Q4 -- "Yes" --> R["Redux Toolkit"]
    Q4 -- "No" --> Z["Zustand"]
```

### 5️⃣ Pitfalls
- Context with a `value={{ a, b }}` literal re-renders every consumer on every provider render. Memoize (or let the React Compiler help), and still expect "all consumers update when it changes".
- Zustand selecting an object literal (`s => ({a: s.a, b: s.b})`) creates a new reference each time → use `useShallow` or select primitives.
- Redux misuse (everything global) is a bigger risk than Redux's boilerplate.
- Module-level singletons (Zustand/Redux) on the **server** leak state between requests: create per-request stores.

### Broader Landscape: Redux, Context, Zustand, Jotai, MobX, TanStack Query, XState

| | **Redux Toolkit** | **Context + useReducer** | **Zustand** | **Jotai/Recoil** | **MobX** | **TanStack Query** | **XState** |
|---|---|---|---|---|---|---|---|
| Model | Single store, actions/reducers | DI + local reducer | Small store hook | Atoms (bottom-up) | Observables (mutable, reactive) | Server-state cache | State machines/statecharts |
| Boilerplate | Medium (low with RTK) | Low | Very low | Low | Low | Low | Medium |
| Selectors/perf | ✅ built-in subscriptions | ❌ all consumers re-render | ✅ | ✅ fine-grained | ✅ auto-tracking | n/a | n/a |
| DevTools / time-travel | ⭐ best | ❌ | ✅ (middleware) | ✅ | ✅ | ✅ | ✅ visual |
| Middleware ecosystem | ⭐ rich | ❌ | basic | ❌ | ❌ | n/a | n/a |
| Server-state caching | ✅ **RTK Query** | ❌ | ❌ | ❌ | ❌ | ⭐ | ❌ |
| Predictability / large teams | ⭐ strict conventions | medium | medium | medium | lower (implicit) | high | ⭐ high |
| Learning curve | medium | low | low | low | medium | low | high |
| Best for | Large apps/teams, complex flows, audit/debug | Theme/auth/locale | Small-mid apps, speed | Derived graphs, fine-grained UI state | OOP/reactive teams | Any app with server data | Complex workflows (wizards, auth, media) |

### Extended Decision Guide

```mermaid
flowchart TD
    S["New state need"] --> A{"Server data?"}
    A -- "Yes" --> B["RTK Query or TanStack Query (match your stack)"]
    A -- "No" --> C{"Used by 1-2 nearby components?"}
    C -- "Yes" --> D["useState / lift state / composition"]
    C -- "No" --> E{"Low-frequency & app-wide (theme, auth)?"}
    E -- "Yes" --> F["Context"]
    E -- "No" --> G{"Large app, many devs, complex updates, audit/devtools needed?"}
    G -- "Yes" --> H["Redux Toolkit"]
    G -- "No" --> I["Zustand / Jotai"]
```

**Mixed stacks are normal:** RTK Query (server) + slices (client domain) + Context (theme) + local state (UI) + router (URL).

---

## 1.7 Chapter 1 Interview POV


> [!question] Q1: "What is Redux and why use it?"
> **Ideal:** A predictable state container implementing unidirectional data flow: single store, state changed only by dispatching actions handled by pure reducers. It solves prop drilling, scattered/untraceable updates, and hard-to-debug shared state; provides devtools/time-travel, middleware for side effects, and testable logic. Costs: boilerplate/indirection, so use for medium/large apps with significant shared state.

> [!question] Q2: "State the three principles of Redux."
> **Ideal:** Single source of truth; state is read-only (changed only via actions); changes made with pure reducers.

> [!question] Q3: "How is Redux different from Flux?"
> **Ideal:** One store (Flux has many), no separate dispatcher (store exposes `dispatch`), reducers are pure functions replacing store-specific update logic, immutable state with hot-reload/time-travel friendliness.

> [!question] Q4: "When would you NOT use Redux?"
> **Ideal:** Small apps; mostly local state; state fits in a few `useState`/Context values; primarily server data (use RTK Query/TanStack Query); highly frequent ephemeral UI state (drag positions), where refs/local state fit better.


> [!question] Q1: "Why would you choose Redux today when Zustand/Context exist?"
> **Ideal:** Strong conventions at team scale, mature **devtools/time-travel**, rich middleware/listener ecosystem, **RTK Query** integrated server cache, predictable event-driven updates across features, extensive TypeScript patterns, and a large hiring/knowledge base. For small apps or simple shared state, Zustand/Context are lighter: choose the smallest tool that meets requirements.

> [!question] Q2: "Redux vs MobX?"
> **Ideal:** Redux = immutable state + explicit actions/reducers (traceable, time-travel, strict); MobX = mutable observables with automatic dependency tracking (less boilerplate, implicit reactivity, harder to trace). Different philosophies: explicitness/predictability vs ergonomics/magic.

> [!question] Q3: "Is Redux dead?"
> **Ideal:** No. Usage evolved: RTK removed most criticisms; server state moved to RTK Query/TanStack Query; many apps need less global client state. Redux remains common in large, long-lived codebases, and its ideas (unidirectional flow, reducers, selectors) underpin modern state tools.

> [!question] Q: "Redux vs Context vs Zustand: when to use which?" *(the crucial one)*
> **Ideal:** Classify state first. Context is DI for low-frequency app-wide values; it re-renders all consumers on any value change and has no selectors, devtools or middleware. Zustand is a tiny selector-based store for lean client state. Redux Toolkit is for large teams/apps that benefit from conventions, DevTools time-travel, middleware/listeners, normalized entities and RTK Query. Server data goes to RTK Query/TanStack Query; URL, form and ephemeral UI state stay out of global stores. Then state trade-offs and how you'd migrate if needs change.

> [!question] Q: "Your Context-based app is slow: what do you do?"
> **Ideal:** Profile; identify consumers re-rendering from a broad value. Split contexts by domain and read/write, memoize values, move state down, or switch the hot slices to a selector-based store (Zustand/RTK). Keep Context for low-frequency values.

> [!question] Q: "Single store vs many stores: trade-offs?"
> **Ideal:** Single store gives one source of truth, simple devtools and consistent time-travel; many stores (Zustand-style) give modularity and avoid a monolith. Redux solves modularity with slices; Zustand teams use slices pattern or multiple stores deliberately.


---

# Chapter 2 - Redux Toolkit Fundamentals

> [!info] Chapter goal
> Know exactly why Redux Toolkit (RTK) replaced hand-written "classic" Redux, what `configureStore` and `createSlice` generate for you, how Immer makes immutable updates safe, and how React-Redux connects the store to components.

---

## 2.1 Why RTK Replaced Classic Redux

### 1️⃣ Core Theory

Classic Redux (2015-2019) was powerful but had three widely-felt problems, all acknowledged by the Redux team:

| Complaint | Cause | RTK's fix |
|---|---|---|
| "Too much boilerplate" | Action type constants + action creators + switch reducers + spread-heavy immutable updates | **`createSlice`** generates action types, creators and the reducer |
| "Too many decisions/packages" | Store setup needed devtools, thunk, middleware, `combineReducers`, `reselect`, `immer`... all wired by hand | **`configureStore`** wires good defaults; RTK bundles thunk, Immer, Reselect |
| "Easy to make mistakes" | Accidental mutation, non-serializable state, forgotten `default` case | **Immer** + dev-only **immutability/serializability checks** |

**Timeline facts worth knowing:** RTK (originally *redux-starter-kit*) reached 1.0 in 2019 and is the **officially recommended** way to write Redux. With **Redux 5.0**, the core `createStore` is marked deprecated in favor of `configureStore`.

### 2️⃣ Code: the same todo feature, before and after

#### ❌ Classic Redux (everything by hand)

```js
// actionTypes.js
export const ADD_TODO = "todos/ADD_TODO";
export const TOGGLE_TODO = "todos/TOGGLE_TODO";

// actions.js
export const addTodo = (text) => ({ type: ADD_TODO, payload: { id: Date.now(), text, done: false } }); // impure id/time in creator
export const toggleTodo = (id) => ({ type: TOGGLE_TODO, payload: id });

// reducer.js
import { ADD_TODO, TOGGLE_TODO } from "./actionTypes";
export default function todosReducer(state = [], action) {
  switch (action.type) {
    case ADD_TODO:    return [...state, action.payload];
    case TOGGLE_TODO: return state.map((t) => (t.id === action.payload ? { ...t, done: !t.done } : t));
    default:          return state;
  }
}

// store.js
import { createStore, applyMiddleware, combineReducers } from "redux";
import { composeWithDevTools } from "redux-devtools-extension";
import thunk from "redux-thunk";
const rootReducer = combineReducers({ todos: todosReducer });
export const store = createStore(rootReducer, composeWithDevTools(applyMiddleware(thunk)));
```

#### ✅ Redux Toolkit (same behavior)

```js
// todosSlice.js
import { createSlice, nanoid, configureStore } from "@reduxjs/toolkit";

const todosSlice = createSlice({
  name: "todos",
  initialState: [],
  reducers: {
    todoAdded: { reducer: (state, a) => { state.push(a.payload); },
                 prepare: (text) => ({ payload: { id: nanoid(), text, done: false } }) },
    todoToggled: (state, a) => { const t = state.find((t) => t.id === a.payload); if (t) t.done = !t.done; },
  },
});
export const { todoAdded, todoToggled } = todosSlice.actions;

export const store = configureStore({ reducer: { todos: todosSlice.reducer } });   // devtools + thunk + checks included
```

### 3️⃣ Walkthrough: what disappeared and why
- **Action type constants & creators** → generated from reducer names (`todos/todoAdded`).
- **Switch + default** → one function per case; unknown actions handled automatically.
- **Spreads** → Immer draft: `state.push(...)`, `t.done = !t.done` (see §2.6).
- **Store wiring** → `configureStore` composes `combineReducers`, thunk, dev-check middleware and the DevTools enhancer (see §2.2).
- **Result:** ~40 lines → ~15, with *fewer bug classes* (mutation, non-serializable data, impure ids via `prepare`).

### 4️⃣ Pitfalls & Performance
- RTK reduces boilerplate, **not** architectural thinking: bad state shape stays bad (Chapter 4).
- RTK is built on Redux: knowing the core (Chapter 1) is still required to debug middleware, selectors and DevTools.
- Don't mix styles within a feature; migrate **slice by slice** (see §7.7).

### 5️⃣ Interview POV

> [!question] Q: "Why did RTK replace classic Redux?"
> **Ideal:** To remove boilerplate (generated actions/reducers), misconfiguration (`configureStore` defaults, dev checks) and common mistakes (Immer prevents mutation bugs), while adding built-in solutions for async (`createAsyncThunk`, RTK Query), normalization (`createEntityAdapter`) and memoized selectors (`createSelector`). It's the officially recommended approach; classic hand-written Redux is legacy.

---

## 2.2 `configureStore`: Setup, Root Reducer & Default Middleware

### 1️⃣ Core Theory

`configureStore(options)` is a **pre-configured wrapper around Redux's `createStore`**. It does five things:

1. **Builds the root reducer:** an object of slice reducers → `combineReducers`; or accepts a single root reducer function.
2. **Adds default middleware** (see below).
3. **Adds the Redux DevTools** enhancer (dev only by default).
4. **Adds default enhancers** (e.g., `autoBatchEnhancer` to batch low-priority notifications).
5. Accepts `preloadedState` (hydration, tests, SSR).

#### The default middleware stack (`getDefaultMiddleware`)

| Middleware | When | Purpose |
|---|---|---|
| **thunk** | always | Lets you dispatch functions (`createAsyncThunk`, custom thunks) |
| **immutableStateInvariant** | development only | Throws if state is **mutated** between/inside dispatches |
| **serializableStateInvariant** | development only | Warns about **non-serializable** values in actions/state (functions, Promises, class instances, `Date`) |
| **actionCreatorCheck** | development only | Warns when you dispatch an **action creator** instead of an action (`dispatch(increment)` instead of `dispatch(increment())`) |

> The dev-only checks are **no-ops in production builds** (zero runtime cost).

```mermaid
flowchart LR
    D["dispatch(action)"] --> T["thunk"] --> I["immutable check (dev)"] --> S["serializable check (dev)"] --> A["actionCreator check (dev)"] --> YOURS["your middleware (.concat)"] --> R["reducers"]
```

### 2️⃣ Code

#### A. Minimal and fully configured stores

```js
// minimal
export const store = configureStore({ reducer: { todos: todosReducer, auth: authReducer } });
```

```js
// app/store.js: every knob
import { configureStore, combineReducers } from "@reduxjs/toolkit";
import { api } from "../api/apiSlice";
import { listener } from "./listeners";
import { crashReporter, analytics } from "./middleware";

const appReducer = combineReducers({
  todos: todosReducer,
  auth: authReducer,
  [api.reducerPath]: api.reducer,
});

// Custom root reducer: reset EVERYTHING on logout (also clears RTK Query cache)
const rootReducer = (state, action) =>
  action.type === "auth/loggedOut" ? appReducer(undefined, action) : appReducer(state, action);

export const store = configureStore({
  reducer: rootReducer,                       // object OR function
  preloadedState: undefined,                  // for SSR hydration / tests (shape must match reducers)

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      thunk: { extraArgument: { analytics } },                         // dependency injection into thunks
      immutableCheck: { warnAfter: 64 },                               // tune warn threshold (ms) for big state
      serializableCheck: {
        ignoredActions: ["socket/connected"],                          // known exceptions only
        ignoredPaths: ["chat.socketRef"],
      },
      actionCreatorCheck: true,
    })
      .prepend(listener.middleware, crashReporter)                     // runs BEFORE defaults
      .concat(api.middleware, analytics),                              // runs AFTER defaults

  devTools: process.env.NODE_ENV !== "production" && {                 // true/false or options object
    name: "MyApp",
    trace: true,
    maxAge: 50,
  },

  // enhancers: (getDefaultEnhancers) => getDefaultEnhancers().concat(myEnhancer),
});

```

#### B. What `configureStore` does, in ~15 lines (mental model)

```js
import { createStore, combineReducers, applyMiddleware, compose } from "redux";
import { thunk } from "redux-thunk";

function configureStoreLite({ reducer, middleware, preloadedState, devTools = true }) {
  const rootReducer = typeof reducer === "function" ? reducer : combineReducers(reducer);

  const isDev = process.env.NODE_ENV !== "production";
  const defaults = [thunk, ...(isDev ? [immutableCheck, serializableCheck, actionCreatorCheck] : [])];
  const list = typeof middleware === "function" ? middleware(() => defaults) : defaults;

  const composeEnhancers = devTools && globalThis.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
  return createStore(rootReducer, preloadedState, composeEnhancers(applyMiddleware(...list)));
}
```

#### C. Common mistake: replacing defaults by accident

```js
// ❌ Drops thunk + dev checks! (passing an array REPLACES the defaults)
configureStore({ reducer, middleware: [myLogger] });

// ✅ Extend defaults
configureStore({ reducer, middleware: (gdm) => gdm().concat(myLogger) });
```

### 3️⃣ Walkthrough
- **`reducer` object vs function:** an object means "each key is a slice" → `combineReducers`. A function lets you wrap logic around everything (reset on logout, `redux-persist`'s `persistReducer`, undoable root).
- **Root reducer reset:** passing `undefined` state forces every slice to return its `initialState`; the RTK Query cache lives in state too, so it resets as well.
- **`getDefaultMiddleware(options)`:** each key configures one default middleware; `false` disables it. `thunk.extraArgument` is what thunks receive as `thunkAPI.extra`.
- **`prepend` vs `concat`:** middleware order is a pipeline. Crash reporters/listeners usually go **first** (see all actions); `api.middleware`, loggers and analytics usually go **after**.
- **`devTools` option:** `false` in production unless you sanitize PII; `trace: true` records call stacks per action; `maxAge` caps history to limit memory.
- **`preloadedState`:** must be a **partial or full** state matching reducer shape; reducers' `initialState` fills missing slices.
- **`configureStoreLite`:** shows that nothing magical happens: it's `createStore` + `combineReducers` + `applyMiddleware` + devtools compose.

### 4️⃣ Pitfalls & Performance
- Passing `middleware: [...]` as an **array** drops thunk and dev checks.
- Forgetting `api.middleware` breaks RTK Query caching/invalidation silently.
- `serializableCheck` warnings: fix the data (store ISO strings/timestamps) before ignoring; never disable globally.
- `immutableCheck` can slow **development** on huge state (not production). Raise `warnAfter`, normalize state, or ignore specific paths.
- **Per-request store for SSR**: export a `makeStore()` factory; avoid a module singleton on the server (see §7.5).
- DevTools in production can leak sensitive data; disable or use `actionSanitizer`/`stateSanitizer` (§6.6).

### 5️⃣ Interview POV

> [!question] Q1: "What does `configureStore` do for you versus `createStore`?"
> **Ideal:** Builds the root reducer from slice reducers, installs thunk, dev-only immutability/serializability/action-creator checks, DevTools, and default enhancers, with a callback API to extend middleware safely. It's `createStore` + best practices.

> [!question] Q2: "How do you add custom middleware without losing defaults?"
> **Ideal:** Use the callback form: `middleware: (gdm) => gdm().concat(m)` or `.prepend(m)`. Passing an array replaces defaults.

> [!question] Q3: "How would you reset the whole store on logout?"
> **Ideal:** Wrap the root reducer: on `auth/loggedOut` call it with `undefined` state (also clears RTK Query cache); alternatively let each slice handle `loggedOut` in `extraReducers` and call `api.util.resetApiState()`.

> [!example] Q4 (Coding): "Write `configureStore` for an app with auth, cart, RTK Query, a logger and a crash reporter, ignoring one non-serializable action."
> → §2.2-A. Explain ordering: crash reporter first, API middleware after defaults, ignore only the specific action.

---

## 2.3 `createSlice`: Combining Actions and Reducers

### 1️⃣ Core Theory

`createSlice({ name, initialState, reducers, extraReducers, selectors })` returns an object containing **a reducer plus the action creators** that correspond to it.

```js
const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    incremented(state) { state.value += 1; },
    incrementedBy(state, action) { state.value += action.payload; },
    reset: () => ({ value: 0 }),               // return new state instead of mutating
  },
});
```

**What you get back:**

| Property | Meaning |
|---|---|
| `counterSlice.reducer` | The generated reducer function (give it to `configureStore`) |
| `counterSlice.actions` | Action creators keyed by reducer name: `incremented()`, `incrementedBy(5)` |
| `counterSlice.actions.incrementedBy.type` | `"counter/incrementedBy"` (`name/key`) |
| `.actions.incrementedBy.match(action)` | Type guard: true if `action.type` matches |
| `counterSlice.caseReducers` | The raw case reducer functions (testing) |
| `counterSlice.getInitialState()` | Returns initial state (lazy initializers supported) |
| `counterSlice.selectors` / `selectSlice` | Selectors defined in the slice / selects this slice from root state |
| `counterSlice.name` | `"counter"` |

```js
counterSlice.actions.incrementedBy(5);
// → { type: "counter/incrementedBy", payload: 5 }
```

**Under the hood**, `createSlice` is built from two lower-level utilities you should also know:

```js
// createAction: action creator with .type and .match
const incremented = createAction("counter/incremented");
incremented();                        // { type: "counter/incremented", payload: undefined }
incremented.type;                     // "counter/incremented"

// createReducer: builder API + Immer; no switch statement
const reducer = createReducer({ value: 0 }, (builder) => {
  builder
    .addCase(incremented, (state) => { state.value += 1; })
    .addMatcher((a) => a.type.endsWith("/failed"), (state) => { state.error = true; })
    .addDefaultCase((state) => state);
});
```

**`reducers` vs `extraReducers`:**
- `reducers` → define **this slice's own actions** (creators are generated).
- `extraReducers` → respond to **actions defined elsewhere** (other slices, `createAsyncThunk`, RTK Query), with no new creators generated (§3.4).

### 2️⃣ Code
See the end-to-end app in §2.4 and the Immer rules in §2.6. Extra patterns:

```js
// Slice-level selectors (RTK 2.x)
const slice = createSlice({
  name: "cart",
  initialState: { items: {} },
  reducers: { /* ... */ },
  selectors: {
    selectCount: (s) => Object.values(s.items).reduce((n, i) => n + i.qty, 0),
  },
});
export const { selectCount } = slice.selectors;     // call with ROOT state: selectCount(rootState)

// Lazy initial state (computed once)
createSlice({ name: "prefs", initialState: () => JSON.parse(localStorage.getItem("prefs") ?? "{}"), reducers: {} });

// Reducer handles payload-less and typed actions
dispatch(slice.actions.reset());
```

### 3️⃣ Walkthrough
- Each reducer key becomes **both** an action creator and a case reducer; the type string is `${name}/${key}`, which shows up in DevTools.
- Reducers receive an **Immer draft**: write mutating-looking code (`state.value += 1`); Immer returns an immutable update. Alternatively return a new value (`reset`).
- `createAction` + `createReducer` are what `createSlice` composes; use them directly for **cross-cutting actions** that don't belong to one slice (e.g., `const loggedOut = createAction("auth/loggedOut")` imported by many slices).
- `.match()` and `.type` let middleware/listeners identify actions without string constants.

### 4️⃣ Pitfalls & Performance
- **Name actions as events** (`todoAdded`, `orderPlaced`) not setters (`setTodos`): several slices can respond to one event.
- Don't generate ids/time inside reducers: use `prepare` (§2.4).
- Slice `name` collisions create duplicate action types: keep names unique.
- Circular imports when slices import each other's actions: put shared actions in a separate `actions.js` using `createAction`.

### 5️⃣ Interview POV

> [!question] Q1: "What does `createSlice` return and how are action types named?"
> **Ideal:** `{name, reducer, actions, caseReducers, selectors, getInitialState, ...}`. Types are `name/reducerKey`; action creators are generated per reducer function.

> [!question] Q2: "`reducers` vs `extraReducers`?"
> **Ideal:** `reducers` define the slice's own actions; `extraReducers` handle actions from elsewhere (thunks, other slices) without creating new creators.

> [!example] Q3 (Coding): "Build a counter slice with `incrementBy`, `reset`, and a selector, then wire it into a store."
> → §2.3 snippets + §2.2-A. Add a test calling `counterSlice.reducer(undefined, incrementedBy(5))`.

## 2.4 Your First RTK App, End to End (Code)

```
src/
  app/
    store.js            ← configureStore + root setup
    hooks.js            ← typed/pre-bound hooks (TS) or re-exports
  features/
    todos/
      todosSlice.js     ← slice: state + reducers + selectors
      TodoList.jsx
      AddTodo.jsx
    auth/
      authSlice.js
  api/
    apiSlice.js         ← RTK Query (Chapter 5)
  main.jsx
```

### A. `createSlice` with `prepare`, selectors, and filter state

```js
// features/todos/todosSlice.js
import { createSlice, nanoid } from "@reduxjs/toolkit";

const initialState = {
  items: [],              // [{ id, text, done, createdAt }]
  filter: "all",          // "all" | "active" | "done"
};

const todosSlice = createSlice({
  name: "todos",          // action type prefix: "todos/..."
  initialState,
  reducers: {
    todoAdded: {
      reducer(state, action) {
        state.items.push(action.payload);                 // "mutation": safe thanks to Immer
      },
      prepare(text) {                                     // impure work (id, time) lives HERE, not in the reducer
        return { payload: { id: nanoid(), text, done: false, createdAt: Date.now() } };
      },
    },
    todoToggled(state, action) {
      const todo = state.items.find((t) => t.id === action.payload);
      if (todo) todo.done = !todo.done;
    },
    todoRemoved(state, action) {
      state.items = state.items.filter((t) => t.id !== action.payload);
    },
    todoEdited(state, action) {
      const { id, text } = action.payload;
      const todo = state.items.find((t) => t.id === id);
      if (todo) todo.text = text;
    },
    filterChanged(state, action) {
      state.filter = action.payload;
    },
    completedCleared(state) {
      state.items = state.items.filter((t) => !t.done);
    },
  },
  selectors: {                                            // RTK 2.0: slice-level selectors receive the SLICE state
    selectItems: (slice) => slice.items,
    selectFilter: (slice) => slice.filter,
    selectRemainingCount: (slice) => slice.items.filter((t) => !t.done).length,
  },
});

export const { todoAdded, todoToggled, todoRemoved, todoEdited, filterChanged, completedCleared } =
  todosSlice.actions;
export const { selectItems, selectFilter, selectRemainingCount } = todosSlice.selectors;
export default todosSlice.reducer;
```

### B. `configureStore`

```js
// app/store.js
import { configureStore } from "@reduxjs/toolkit";
import todosReducer from "../features/todos/todosSlice";
import authReducer from "../features/auth/authSlice";

export const store = configureStore({
  reducer: {
    todos: todosReducer,     // state.todos
    auth: authReducer,       // state.auth
  },
  // devTools: true by default in dev
  // middleware: (getDefault) => getDefault().concat(myMiddleware)
});
```

### C. Provide the store & use hooks

```jsx
// main.jsx
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { store } from "./app/store";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <Provider store={store}><App /></Provider>
);
```

```jsx
// features/todos/TodoList.jsx
import { useSelector, useDispatch } from "react-redux";
import { createSelector } from "@reduxjs/toolkit";
import { selectItems, selectFilter, selectRemainingCount, todoToggled, todoRemoved, filterChanged } from "./todosSlice";

// Memoized derived data (see 4.4)
const selectVisibleTodos = createSelector([selectItems, selectFilter], (items, filter) =>
  filter === "done" ? items.filter((t) => t.done)
  : filter === "active" ? items.filter((t) => !t.done)
  : items
);

export default function TodoList() {
  const todos = useSelector(selectVisibleTodos);
  const remaining = useSelector((state) => selectRemainingCount(state)); // slice selectors accept root state
  const filter = useSelector((state) => selectFilter(state));
  const dispatch = useDispatch();

  return (
    <section>
      <p>{remaining} item(s) left</p>
      <div role="group" aria-label="Filter">
        {["all", "active", "done"].map((f) => (
          <button key={f} aria-pressed={filter === f} onClick={() => dispatch(filterChanged(f))}>{f}</button>
        ))}
      </div>
      <ul>
        {todos.map((t) => (
          <li key={t.id}>
            <label>
              <input type="checkbox" checked={t.done} onChange={() => dispatch(todoToggled(t.id))} />
              {t.text}
            </label>
            <button onClick={() => dispatch(todoRemoved(t.id))} aria-label={`Delete ${t.text}`}>✕</button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

```jsx
// features/todos/AddTodo.jsx
import { useState } from "react";
import { useDispatch } from "react-redux";
import { todoAdded } from "./todosSlice";

export default function AddTodo() {
  const [text, setText] = useState("");
  const dispatch = useDispatch();
  return (
    <form onSubmit={(e) => { e.preventDefault(); if (text.trim()) { dispatch(todoAdded(text.trim())); setText(""); } }}>
      <label>New todo <input value={text} onChange={(e) => setText(e.target.value)} /></label>
      <button>Add</button>
    </form>
  );
}
```

## 2.5 Walkthrough of the First RTK App

**`createSlice({name, initialState, reducers})`** → returns `{ actions, reducer, selectors, name, ... }`.
- `name: "todos"` + reducer key `todoAdded` → action type **`"todos/todoAdded"`** (shows in DevTools).
- Each function in `reducers` becomes **both** an *action creator* (`todoAdded(payload)` → `{type, payload}`) **and** a *case reducer* handling that type. No `switch`, no constants.
- **Immer:** the `state` argument is a **draft proxy**. `state.items.push(...)` and `todo.done = !todo.done` record changes; Immer then produces a **new immutable state** with structural sharing. You get safe immutability with mutation-style code.
- **`prepare` callback:** reducers must be pure, but ID/time generation isn't. `prepare` runs **before** the action is dispatched, creating the payload (`nanoid()`, `Date.now()`) so the reducer remains deterministic and the action stays serializable.
- **`selectors`** (RTK 2.0): colocated read functions that take **slice state**; `todosSlice.selectors.x(rootState)` automatically locates the slice by `reducerPath`/name, so UI code passes root state.
- **Exports:** named action creators + selectors, **default export the reducer** (convention).

**`configureStore({reducer})`**
- An object of slice reducers → internally `combineReducers` → state shape `{todos, auth}`.
- **Auto-adds:** Redux DevTools, `redux-thunk`, **immutability check** and **serializability check** middleware (development only).
- To add middleware: `middleware: (gdm) => gdm().concat(m1, m2)` (use `.concat/.prepend`; don't replace defaults accidentally).

**Components**
- `useSelector(selectVisibleTodos)`: subscribes to the **derived** list; with `createSelector` returns the **same array reference** until `items` or `filter` change → no needless re-render.
- `useDispatch()` + action creators: `dispatch(todoToggled(id))`.
- Local input text stays in `useState` (not Redux).

## 2.6 Immer Deep Dive: Mutable Syntax, Immutable Results

```js
// ✅ Mutate the draft
todoToggled(state, action) { state.items.find(t => t.id === action.payload).done = true; }

// ✅ OR return a new value (replace)
filterReset() { return { items: [], filter: "all" }; }

// ❌ NEVER do both mutate AND return a different value
bad(state) { state.items.push(1); return { ...state }; }   // Immer throws

// ❌ Assigning the draft to a new variable doesn't create copies
const copy = state;  copy.x = 1; // still the draft (fine), but don't leak drafts outside the reducer
```

**Rules & gotchas**
- Return **either** a new state **or** mutate; not both. Returning `undefined` = "use mutated draft".
- Drafts are Proxies: `console.log(state)` shows a Proxy; use **`current(state)`** from RTK to snapshot for logging.
- Mutating **outside** a reducer (in components) isn't protected: state from `useSelector` is **frozen in dev** (Immer auto-freeze), so mutation throws.
- `Map`/`Set` in state need `enableMapSet()` (but prefer plain objects/arrays for serializability).
- Immer copies **only along the changed path** (structural sharing): efficient. Giant arrays with frequent per-item edits → use normalization (`createEntityAdapter`).
- Class instances/Date inside state are non-serializable → avoid (store ISO strings/timestamps).

## 2.7 Hooking RTK to React: `<Provider>`, `useSelector`, `useDispatch`

### 1️⃣ Core Theory

**React-Redux** is the official binding layer.

| API | Purpose | How it works |
|---|---|---|
| `<Provider store>` | Makes the store available to descendants | Puts the **store reference** (and subscription helper) in **React Context**. It does *not* re-render the tree when state changes. |
| `useSelector(selector, equalityFn?)` | Read data from state and subscribe | Runs `selector(store.getState())` after each dispatch; re-renders **only if the returned value changed** (`===` by default) |
| `useDispatch()` | Get `store.dispatch` | Stable function reference |
| `useStore()` | Access the store object | Rarely needed (e.g., reading state inside event handlers without subscribing) |

React-Redux 8/9 uses React's **`useSyncExternalStore`** internally, which prevents "tearing" in concurrent rendering.

```mermaid
sequenceDiagram
    participant C as Component
    participant H as useSelector
    participant S as Store
    C->>H: useSelector(selector)
    H->>S: subscribe(listener)
    C->>S: dispatch(action)
    S->>S: reducers produce new state
    S->>H: notify listeners
    H->>H: run selector(newState), compare with previous
    alt value changed
      H->>C: schedule re-render
    else same
      H->>H: do nothing
    end
```

### 2️⃣ Code

```jsx
// main.jsx
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { store } from "./app/store";
createRoot(document.getElementById("root")).render(<Provider store={store}><App /></Provider>);
```

```jsx
// Counter.jsx
import { useSelector, useDispatch } from "react-redux";
import { incrementedBy, reset } from "./counterSlice";

export default function Counter() {
  const value = useSelector((state) => state.counter.value);   // select the SMALLEST thing needed
  const dispatch = useDispatch();
  return (
    <>
      <p aria-live="polite">Count: {value}</p>
      <button onClick={() => dispatch(incrementedBy(5))}>+5</button>
      <button onClick={() => dispatch(reset())}>Reset</button>
    </>
  );
}
```

```jsx
// Custom hooks hide store details (swap implementation later without touching components)
export const useCart = () => {
  const items = useSelector(selectCartItems);
  const total = useSelector(selectCartTotal);
  const dispatch = useDispatch();
  const add = useCallback((p) => dispatch(itemAdded(p)), [dispatch]);
  return { items, total, add };
};

// Selector with a parameter (per-instance)
function PostRow({ id }) {
  const post = useSelector((state) => selectPostById(state, id));   // inline arrow is fine; result is stable
  return <h3>{post?.title}</h3>;
}

// Read state in an event handler WITHOUT subscribing (no re-render)
const store = useStore();
const onExport = () => download(store.getState());

// Dispatch a thunk (typed hooks recommended; see §2.8)
useEffect(() => { const p = dispatch(fetchUsers()); return () => p.abort(); }, [dispatch]);
```

### 3️⃣ Walkthrough
- **`Provider`** is mounted once at the root. Context only carries the **store object**, so a state change doesn't re-render every component; subscriptions are per `useSelector`.
- **`useSelector`** subscribes on mount, runs the selector on every store update, and triggers a re-render **only when its result differs**. That is why selecting `state.counter.value` (a number) is cheap but selecting `state.counter` or `state` is risky.
- **`useDispatch`** returns the same function across renders: safe in deps arrays and as a prop.
- **Custom hooks** (`useCart`) hide how data is stored; useful for swapping stores and centralizing patterns.
- **`useStore().getState()`** reads current state on demand (e.g., export button) without causing re-renders when it changes.

### 4️⃣ Pitfalls & Performance
- `useSelector(state => state.items.filter(...))` returns a **new array every time** → re-render on every dispatch. Memoize with `createSelector` (§4.4) or select primitives.
- `useSelector(state => state)` subscribes to everything. (React-Redux 9 warns about identity selectors in dev.)
- Don't call hooks conditionally or in loops; render a child component per item instead.
- Don't put form field text per keystroke in Redux; keep it local until submit.
- `batch()` from React-Redux is a **no-op** now: React 18 batches automatically.
- `connect()` still works (legacy); new code uses hooks.
- Provider placement: put it **above** anything that reads state (including your router if route loaders use the store).

### 5️⃣ Interview POV

> [!question] Q1: "How does `useSelector` decide to re-render?"
> **Ideal:** After each store update it re-runs the selector and compares the result with the previous result using `===` (or a custom equality function); if different it schedules a re-render. Implemented with `useSyncExternalStore`.

> [!question] Q2: "Does `<Provider>` re-render the whole app when state changes?"
> **Ideal:** No. It provides the store via context (a stable reference). Components subscribe individually through `useSelector`.

> [!question] Q3: "`connect` vs hooks?"
> **Ideal:** `connect(mapState, mapDispatch)` is the legacy HOC; hooks are simpler, compose better, and are easier to type. Same underlying subscription model.

> [!example] Q4 (Coding): "Why does this component re-render on every dispatch, and fix it?"
> ```jsx
> const done = useSelector((s) => s.todos.items.filter((t) => t.done));   // new array each time
> ```
> **Fix:** `const selectDone = createSelector([(s) => s.todos.items], (items) => items.filter((t) => t.done));` then `useSelector(selectDone)`.

## 2.8 TypeScript Patterns for Redux Toolkit

```ts
// app/store.ts
import { configureStore } from "@reduxjs/toolkit";
import { useDispatch, useSelector, useStore } from "react-redux";

export const store = configureStore({ reducer: { todos: todosReducer, auth: authReducer } });

export type AppStore = typeof store;
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// Pre-typed hooks (React-Redux 9 / RTK 2): use everywhere instead of plain hooks
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
export const useAppStore = useStore.withTypes<AppStore>();

// Pre-typed thunk creator
import { createAsyncThunk } from "@reduxjs/toolkit";
export const createAppAsyncThunk = createAsyncThunk.withTypes<{
  state: RootState; dispatch: AppDispatch; rejectValue: string;
}>();
```

```ts
// slice typing
import { createSlice, type PayloadAction } from "@reduxjs/toolkit";

interface Todo { id: string; text: string; done: boolean }
interface TodosState { items: Todo[]; filter: "all" | "active" | "done" }

const initialState: TodosState = { items: [], filter: "all" };   // annotate initial state

const slice = createSlice({
  name: "todos",
  initialState,
  reducers: {
    todoToggled(state, action: PayloadAction<string>) { /* ... */ },
    filterChanged(state, action: PayloadAction<TodosState["filter"]>) { state.filter = action.payload; },
  },
});
```

**Why:** `RootState` is **inferred** from the store (never hand-written); pre-typed hooks avoid importing types everywhere and prevent "`dispatch` doesn't know about thunks" errors.

## 2.9 Pitfalls and Best Practices
- **Don't mutate state outside slices** (e.g., sorting `state.items` in a component with `.sort`; use `[...items].sort` or `toSorted`).
- **Non-serializable values:** RTK warns. Fix: store serializable data; for rare exceptions configure `serializableCheck: { ignoredActions: [...], ignoredPaths: [...] }`: don't disable globally.
- **Slice selectors returning new objects/arrays** → memoize.
- **Large state & frequent updates:** normalize, keep derived data out of state, keep state minimal/serializable, split subscriptions (select ids, then entities).
- **`useSelector` inside loops** is a hooks-rules violation; render child components that call it.
- **Action naming:** event-style `todoAdded`, `orderPlaced` (not `setTodos`). A single event can be handled by **many slices** (`extraReducers`) → this is Redux's superpower (e.g., `userLoggedOut` resets multiple slices).
- **Reset on logout:** root reducer wrapper:
  ```js
  const appReducer = combineReducers({ /* ... */ });
  const rootReducer = (state, action) => (action.type === "auth/loggedOut" ? appReducer(undefined, action) : appReducer(state, action));
  ```
- **Bundle size:** RTK ~ small; RTK Query adds more (code-split with `injectEndpoints`).
- **Dev-only checks cost time in dev** (large state) — you can tune/disable `immutableCheck` thresholds, not recommended to remove.

## 2.10 Chapter 2 Interview POV (Quick Recap)

> [!question] Q1: "Walk me through setting up Redux Toolkit in a React app."
> **Ideal:** Install `@reduxjs/toolkit react-redux` → create slices with `createSlice` → combine in `configureStore` (add API middleware if using RTK Query) → wrap the app with `<Provider store>` → read with `useSelector`, write with `useDispatch` → export typed hooks and `RootState/AppDispatch` for TypeScript.

> [!question] Q2: "How does Immer make mutation-style code safe?"
> **Ideal:** Reducers receive a Proxy draft; Immer records changes and produces a new immutable object using copy-on-write with structural sharing. Rules: mutate **or** return, never both; state is frozen outside reducers in dev.

> [!question] Q3: "What are the dev-only checks in `configureStore`?"
> **Ideal:** Immutability check (detects mutation), serializability check (warns on non-serializable values), action-creator check (warns when passing a creator instead of an action). They're stripped/no-ops in production.

> [!question] Q4: "Why generate IDs in `prepare` rather than the reducer?"
> **Ideal:** Reducers must be pure; `nanoid()`/`Date.now()` are impure. `prepare` runs before dispatch, so the action stays serializable/replayable and the reducer deterministic.


---

# Chapter 3 - Asynchronous Data and Side Effects

> [!info] Chapter goal
> Understand *why* async logic can't live in reducers, master `createAsyncThunk` and its three lifecycle states, use `extraReducers` to respond to actions defined elsewhere, and recognize Redux-Saga/Redux-Observable for interview awareness while focusing code on thunks (plus RTK Query in Chapter 5).

---

## 3.1 The Problem With Async in Pure Reducers

### 1️⃣ Core Theory

A reducer must be **pure, synchronous, deterministic**: `(state, action) → newState`. Real apps need **side effects**: network requests, timers, storage, analytics, navigation. Putting them in reducers breaks the contract.

| If a reducer did async/side effects… | Consequence |
|---|---|
| Returned a **Promise** instead of state | State becomes a Promise → UI crashes; `combineReducers` throws on `undefined`/invalid |
| Called `fetch` | **Runs multiple times**: StrictMode double-invokes, DevTools time-travel/replay re-runs reducers → duplicate requests |
| Used `Date.now()`/`Math.random()` | Replay yields different state → time-travel breaks |
| Mutated external variables | Tests and replays diverge |
| Dispatched actions | Redux throws: "Reducers may not dispatch actions" |

### 2️⃣ Code: what goes wrong

```js
// ❌ Broken: async reducer
function usersReducer(state = [], action) {
  if (action.type === "users/fetch") {
    return fetch("/api/users").then((r) => r.json());   // returns a Promise as STATE
  }
  return state;
}

// ❌ Impure: side effect inside reducer
function ordersReducer(state = [], action) {
  if (action.type === "orders/placed") {
    analytics.track("order");                // runs again on replay / time-travel / StrictMode
    return [...state, { ...action.payload, id: Math.random(), at: Date.now() }];
  }
  return state;
}
```

**The standard async flow instead (three actions, effect in the middle):**

```mermaid
sequenceDiagram
    participant UI
    participant MW as Middleware (thunk)
    participant API as Server
    participant R as Reducer
    UI->>MW: dispatch(fetchUsers())
    MW->>R: dispatch users/fetch/pending
    MW->>API: fetch(...)
    API-->>MW: response / error
    MW->>R: dispatch users/fetch/fulfilled (payload) or rejected (error)
    R-->>UI: new state (loading → data/error)
```

**Where side effects belong:** event handlers/`useEffect` (UI-triggered), **thunks** (imperative workflows), **RTK Query** (server cache), **listener middleware** (reactive effects), or sagas/observables (complex orchestration). Reducers only *record the outcome* as plain actions.

### 3️⃣ Walkthrough
- A reducer's only job is **state transition**. The effect runs **outside**, then dispatches plain, serializable actions describing results (`pending`, `fulfilled`, `rejected`).
- Because actions are plain data, DevTools can **log, replay, and time-travel** them without re-running network calls.
- Middleware sits *between* `dispatch` and the reducer, so it can intercept function "actions" (thunks), perform async work, and dispatch real actions later.

### 4️⃣ Pitfalls
- Storing a Promise in state (non-serializable, unrenderable).
- Calling `dispatch` inside a reducer ("fix" with a thunk or listener).
- Doing effects inside **selectors** (they run on every dispatch).
- Putting `fetch` directly in reducers "just for a prototype": it's the single most common beginner mistake.

### 5️⃣ Interview POV

> [!question] Q1: "Why can't you make API calls inside a reducer?"
> **Ideal:** Reducers must be pure and synchronous; effects make results non-deterministic and run multiple times (StrictMode, replay, time-travel). A Promise can't be state. Effects go in middleware (thunks), RTK Query, or listeners, which dispatch plain actions that reducers handle.

> [!question] Q2: "What are the three actions in a typical async flow?"
> **Ideal:** `pending` (request started: set loading), `fulfilled` (success: store data), `rejected` (failure: store error), generated automatically by `createAsyncThunk`.

---

## 3.2 Where Should Async Logic Live? (Choosing Between Tools)

Reducers must be pure, so **async work and side effects** live outside them. Redux gives **four** official tools; choose by problem:

```mermaid
flowchart TD
    Q["Need async / side effects?"] --> A{"Fetching & caching server data?"}
    A -- "Yes" --> RQ["RTK Query (default choice)"]
    A -- "No" --> B{"One-off imperative workflow initiated by UI?"}
    B -- "Yes" --> TH["Thunk / createAsyncThunk"]
    B -- "No" --> C{"React to actions/state changes automatically?"}
    C -- "Yes" --> LM["Listener middleware"]
    C -- "No (complex long-running flows)" --> SG["Saga / Observable (rare)"]
```

| Tool | Best for | Key idea |
|---|---|---|
| **Thunk** (`createAsyncThunk`) | Imperative workflows: login, checkout, multi-step with `getState`, one-off requests | A function dispatched like an action; receives `(dispatch, getState)`; `createAsyncThunk` auto-dispatches `pending/fulfilled/rejected` |
| **RTK Query** | **Server state**: fetching, caching, invalidation, polling, optimistic updates | Declarative endpoints → auto-generated hooks, cache lifecycle, dedupe |
| **Listener middleware** | "When X happens, do Y": autosave, analytics, debounce/throttle, cross-feature reactions | `startListening({predicate/actionCreator, effect})` |
| Sagas/Observables | Very complex orchestration, cancellation, race, long-lived workflows | Generators / RxJS; heavier, mostly legacy codebases |

## 3.3 Thunks and `createAsyncThunk`

### A. A plain thunk (concept)

```js
// A thunk = function returned by an action creator
export const incrementIfOdd = () => (dispatch, getState) => {
  if (getState().counter.value % 2 === 1) dispatch(incremented());
};
// usage: dispatch(incrementIfOdd())
```

### B. `createAsyncThunk` + slice with loading states

```js
// features/users/usersSlice.js
import { createSlice, createAsyncThunk, createEntityAdapter } from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk(
  "users/fetchAll",                                    // action type prefix
  async (_arg, { signal, rejectWithValue }) => {       // payloadCreator(arg, thunkAPI)
    try {
      const res = await fetch("/api/users", { signal });   // signal enables abort
      if (!res.ok) return rejectWithValue({ status: res.status, message: "Failed to load users" });
      return await res.json();                              // becomes action.payload (fulfilled)
    } catch (err) {
      return rejectWithValue({ message: err.message });
    }
  },
  {
    condition: (_arg, { getState }) => {               // skip if already loading/loaded
      const { status } = getState().users;
      if (status === "loading" || status === "succeeded") return false;
    },
  }
);

export const addUser = createAsyncThunk("users/add", async (newUser, { rejectWithValue }) => {
  const res = await fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(newUser),
  });
  if (!res.ok) return rejectWithValue(await res.json());
  return res.json();
});

const adapter = createEntityAdapter();

const usersSlice = createSlice({
  name: "users",
  initialState: adapter.getInitialState({ status: "idle", error: null }),
  reducers: {},
  extraReducers: (builder) => {                         // builder callback (the only supported form in RTK 2)
    builder
      .addCase(fetchUsers.pending, (state) => { state.status = "loading"; state.error = null; })
      .addCase(fetchUsers.fulfilled, (state, action) => { state.status = "succeeded"; adapter.setAll(state, action.payload); })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.status = "failed";
        state.error = action.payload?.message ?? action.error.message;   // payload if rejectWithValue, else serialized error
      })
      .addCase(addUser.fulfilled, adapter.addOne);
  },
});

export default usersSlice.reducer;
export const { selectAll: selectAllUsers, selectById: selectUserById } = adapter.getSelectors((s) => s.users);
```

```jsx
// Usage in a component
function Users() {
  const dispatch = useDispatch();
  const users = useSelector(selectAllUsers);
  const status = useSelector((s) => s.users.status);
  const error = useSelector((s) => s.users.error);

  useEffect(() => {
    const promise = dispatch(fetchUsers());
    return () => promise.abort();                       // cancel on unmount / StrictMode re-run
  }, [dispatch]);

  async function onAdd(user) {
    try {
      const created = await dispatch(addUser(user)).unwrap();   // unwrap: resolves payload or throws rejected value
      toast.success(`Created ${created.name}`);
    } catch (e) {
      toast.error(e.message ?? "Could not create user");
    }
  }
  /* render by status: loading / failed / succeeded */
}
```

### C. Walkthrough: `createAsyncThunk`
1. **Call** `fetchUsers()` returns a thunk; **dispatching** it runs the payload creator.
2. Immediately dispatches **`users/fetchAll/pending`** (with `meta.requestId`, `meta.arg`).
3. Awaits your async function:
   - Returns value → **`users/fetchAll/fulfilled`** with `payload`.
   - Throws → **`rejected`** with `error` (serialized `{name,message,stack}`).
   - `return rejectWithValue(x)` → **`rejected`** with `action.payload = x` (typed/custom errors).
4. The **promise returned by `dispatch(thunk)` always resolves** with the final action (never rejects), unless you call **`.unwrap()`**, which returns the payload or **throws** the error/payload.
5. `thunkAPI` gives `{dispatch, getState, extra, requestId, signal, rejectWithValue, fulfillWithValue}`. `signal` is an `AbortSignal` wired to `promise.abort()`.
6. `condition` runs **before** `pending`; returning `false` cancels (dedupes requests).
7. `extraReducers` + builder: `addCase(thunk.pending, ...)` for each lifecycle; `addMatcher(isAnyOf(...), ...)` for shared handling.

### D. Matchers and shared pending/rejected handling

```js
import { isPending, isRejected, isAnyOf } from "@reduxjs/toolkit";

builder
  .addMatcher(isPending(fetchUsers, addUser), (state) => { state.loading = true; })
  .addMatcher(isRejected(fetchUsers, addUser), (state, action) => { state.loading = false; state.error = action.error.message; })
  .addMatcher(isAnyOf(fetchUsers.fulfilled, addUser.fulfilled), (state) => { state.loading = false; });
```
Matchers must come **after** `addCase` calls (builder enforces ordering).

### E. Thunk using `getState`, `extra` (dependency injection), and chaining

```js
// store: configureStore({ ..., middleware: (g) => g({ thunk: { extraArgument: { api, analytics } } }) })
export const checkout = createAsyncThunk("cart/checkout", async (_, { getState, extra, dispatch }) => {
  const { items } = getState().cart;
  const order = await extra.api.createOrder(items);
  extra.analytics.track("checkout", { total: order.total });
  dispatch(cartCleared());
  return order;
});
```
`extra` injects services (API client, router, analytics) → **testability** (swap with mocks).

## 3.4 `extraReducers`: Responding to Actions Generated Outside the Slice

### 1️⃣ Core Theory

A slice's `reducers` generate **its own** actions. But actions are **global events**: any reducer can respond to *any* action. `extraReducers` is where a slice subscribes to actions it **didn't create**:

- **Async thunk lifecycle actions** (`fetchUsers.pending/fulfilled/rejected`)
- **Another slice's actions** (`auth/loggedOut` clears the cart)
- **RTK Query actions** (`api.endpoints.getX.matchFulfilled`)
- **Shared `createAction` events**
- **Any action that matches a predicate** (matchers)

In **RTK 2.x only the builder callback form is supported** (the old object-notation was removed).

| Builder method | Use |
|---|---|
| `.addCase(actionCreator, reducer)` | Handle one specific action (types are inferred) |
| `.addMatcher(predicate, reducer)` | Handle **any** action satisfying a predicate (e.g., all `*/rejected`) |
| `.addDefaultCase(reducer)` | Fallback when nothing matches |

**Order rule:** all `addCase` calls first, then `addMatcher`s, then `addDefaultCase`. Matchers run in order **after** case reducers (multiple matchers can all run).

### 2️⃣ Code

```js
// shared event (defined once, imported by many slices)
// features/auth/authActions.js
import { createAction } from "@reduxjs/toolkit";
export const loggedOut = createAction("auth/loggedOut");
```

```js
// features/cart/cartSlice.js
import { createSlice, isRejected, isAnyOf } from "@reduxjs/toolkit";
import { loggedOut } from "../auth/authActions";
import { checkout } from "./cartThunks";
import { productsApi } from "../../api/productsApi";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: {}, status: "idle", error: null, lastPricesAt: null },
  reducers: {
    itemAdded(state, { payload }) {
      const i = state.items[payload.id];
      i ? (i.qty += 1) : (state.items[payload.id] = { ...payload, qty: 1 });
    },
  },
  extraReducers: (builder) => {
    builder
      // 1) Another slice's event → reset this slice (cross-slice reaction)
      .addCase(loggedOut, () => ({ items: {}, status: "idle", error: null, lastPricesAt: null }))

      // 2) Async thunk lifecycle owned by cartThunks.js
      .addCase(checkout.pending, (state) => { state.status = "loading"; state.error = null; })
      .addCase(checkout.fulfilled, () => ({ items: {}, status: "succeeded", error: null, lastPricesAt: null }))
      .addCase(checkout.rejected, (state, action) => {
        state.status = "failed";
        state.error = action.payload ?? action.error.message;
      })

      // 3) RTK Query: sync cart prices whenever products refetch successfully
      .addMatcher(productsApi.endpoints.getProducts.matchFulfilled, (state, { payload }) => {
        for (const p of payload) if (state.items[p.id]) state.items[p.id].price = p.price;
        state.lastPricesAt = Date.now();   // acceptable here? prefer meta/prepare; shown for brevity
      })

      // 4) Matcher for several actions at once
      .addMatcher(isAnyOf(checkout.rejected /* , other.rejected */), (state) => { state.status = "failed"; })

      // 5) Default case (rare): fallback
      .addDefaultCase((state) => state);
  },
});
```

```js
// A different slice reacts to the SAME events
// features/orders/ordersSlice.js
builder
  .addCase(loggedOut, () => initialState)
  .addCase(checkout.fulfilled, (state, { payload: order }) => { ordersAdapter.addOne(state, order); });
```

```js
// Matchers shared across slices: generic error/loading handling
import { isPending, isRejected, isFulfilled } from "@reduxjs/toolkit";
builder
  .addMatcher(isPending, (state, action) => { if (action.type.startsWith("users/")) state.loading = true; })
  .addMatcher(isRejected, (state, action) => { if (action.type.startsWith("users/")) state.error = action.error.message; });
```

### 3️⃣ Walkthrough
- **Case 1:** `loggedOut` is a plain action created with `createAction`; every slice that must reset adds a case. One dispatch, many reducers react: this is why **actions model events**, not setters.
- **Case 2:** `checkout.pending/fulfilled/rejected` are action creators attached to the thunk; builder infers `action.payload` types. `action.payload` exists on `rejected` only when you `rejectWithValue`; otherwise use `action.error.message`.
- **Case 3:** RTK Query endpoints expose `matchFulfilled`, `matchPending`, `matchRejected` matchers: slices can react to cache fills without extra code in components.
- **Order:** `addCase` entries are registered first; matchers are evaluated after, in declaration order; `addDefaultCase` last.
- **Note on `Date.now()`:** shown for brevity; to keep reducers pure, put time in `meta` via `prepare`/thunk `fulfilled` meta.

### 4️⃣ Pitfalls & Performance
- Calling `addCase` **after** `addMatcher` throws (builder enforces order).
- **Circular imports**: slice A imports thunk from B that imports slice A's actions. Put shared actions (`createAction`) in a separate file.
- Overly broad matchers (`isRejected` for all) can touch unrelated slices: filter by type prefix or use specific thunks.
- Too many slices reacting to one event is powerful but can hide coupling: document cross-slice reactions near the event definition.
- Large `Object.values` loops inside matchers run on every fulfillment: keep them cheap or normalize.

### 5️⃣ Interview POV

> [!question] Q1: "What's the difference between `reducers` and `extraReducers`?"
> **Ideal:** `reducers` create this slice's own actions (and action creators); `extraReducers` let the slice handle actions defined elsewhere (thunks, other slices, RTK Query, shared `createAction`s) without generating new creators. Use the builder callback (`addCase`, `addMatcher`, `addDefaultCase`).

> [!question] Q2: "How do you clear multiple slices when the user logs out?"
> **Ideal:** Define a shared `loggedOut` action; each slice handles it in `extraReducers` (or wrap the root reducer to reset to `undefined`); also `api.util.resetApiState()` for the RTK Query cache.

> [!question] Q3: "Why must `addCase` come before `addMatcher`?"
> **Ideal:** The builder compiles case reducers into a lookup table first; matchers are evaluated afterward as predicates in order, then default case. Enforcing order keeps semantics unambiguous.

---

## 3.5 Redux-Saga & Redux-Observable (Interview Awareness)

> [!note] Scope
> The Redux team's current recommendation is **thunks + RTK Query + listener middleware**. Sagas and observables remain in many legacy codebases and appear in interviews; know **what they are, how they look, and why teams moved away**. We don't build apps with them here.

### 1️⃣ Core Theory

| | **Thunk** | **Redux-Saga** | **Redux-Observable** | **Listener middleware** |
|---|---|---|---|---|
| Style | Imperative `async/await` functions | **Generator functions** yielding *effect descriptions* | **RxJS** streams ("epics") | Declarative `startListening` + async effects |
| Triggered by | Dispatching the thunk | **Actions** (watchers like `takeLatest`) | **Actions** stream (`ofType`) | Actions/predicates/state changes |
| Cancellation | `AbortController`, `condition` | Built-in (`takeLatest`, `cancel`, `race`) | Built-in (`switchMap`, `takeUntil`) | `cancelActiveListeners`, `fork`, `AbortSignal` |
| Testing | Run with mocks | **Effects are data** → step through generator | Marble tests | Run through store |
| Learning curve | Low | High (generators, effects) | High (RxJS) | Low-medium |
| Best for | Most apps | Complex orchestration (race, long-running flows, retries) | Teams already deep in RxJS | Reactive side effects, debounce, autosave |

**Saga key idea:** a saga **yields plain objects describing effects** (`call`, `put`, `take`, `fork`, `race`), and a runner executes them. Because effects are data, tests don't need mocks: you assert yielded values.

### 2️⃣ Code (read-only awareness examples)

#### Redux-Saga

```js
import { call, put, takeLatest, delay, race, take } from "redux-saga/effects";
import createSagaMiddleware from "redux-saga";

function* fetchUsersSaga(action) {
  try {
    const users = yield call(api.fetchUsers, action.payload);        // call = run function (describable, mockable)
    yield put({ type: "users/fetchSucceeded", payload: users });      // put = dispatch
  } catch (e) {
    yield put({ type: "users/fetchFailed", error: e.message });
  }
}

function* searchSaga() {                                              // debounce + cancel previous automatically
  yield takeLatest("search/queryChanged", function* (action) {
    yield delay(300);
    const results = yield call(api.search, action.payload);
    yield put({ type: "search/received", payload: results });
  });
}

function* rootSaga() {
  yield takeLatest("users/fetchRequested", fetchUsersSaga);           // watcher: run on each matching action
  yield call(searchSaga);
}

const sagaMiddleware = createSagaMiddleware();
const store = configureStore({
  reducer,
  middleware: (g) => g({ thunk: false }).concat(sagaMiddleware),
});
sagaMiddleware.run(rootSaga);
```

```js
// Saga test: no mocks; assert yielded effects
const gen = fetchUsersSaga({ payload: 1 });
expect(gen.next().value).toEqual(call(api.fetchUsers, 1));
expect(gen.next(["Ada"]).value).toEqual(put({ type: "users/fetchSucceeded", payload: ["Ada"] }));
```

#### Redux-Observable (epics)

```js
import { ofType } from "redux-observable";
import { switchMap, map, catchError, debounceTime } from "rxjs/operators";
import { from, of } from "rxjs";

const searchEpic = (action$) =>
  action$.pipe(
    ofType("search/queryChanged"),
    debounceTime(300),
    switchMap((a) =>                                      // switchMap cancels previous in-flight request
      from(api.search(a.payload)).pipe(
        map((results) => ({ type: "search/received", payload: results })),
        catchError((err) => of({ type: "search/failed", error: err.message }))
      )
    )
  );
```

#### The modern equivalent with listener middleware (for comparison)

```js
listener.startListening({
  actionCreator: queryChanged,
  effect: async (action, api) => {
    api.cancelActiveListeners();                // like takeLatest
    await api.delay(300);                       // like delay
    const results = await fetchJson(`/api/search?q=${action.payload}`, { signal: api.signal });
    api.dispatch(searchReceived(results));
  },
});
```

### 3️⃣ Walkthrough
- **Saga:** `takeLatest` is a watcher: on each `fetchRequested` action it starts the worker saga and **cancels** a previous still-running one. `call` and `put` *describe* work instead of doing it, which makes tests trivial and flows cancellable.
- **Epic:** an epic maps the **stream of actions** to a new stream of actions; `switchMap` unsubscribes from the previous inner stream (cancel), `debounceTime` rate-limits.
- **Listener:** same capability with plain `async/await`, which is why RTK's listener middleware replaced most saga use cases.

### 4️⃣ Pitfalls & Awareness Points
- Sagas/epics add **learning and bundle cost**; hiring and onboarding are harder than with thunks/RTKQ.
- Mixing thunks and sagas in one code base is common in legacy apps; define clear ownership.
- Generators can be hard to debug; RxJS marble diagrams are hard to read for newcomers.
- Sagas shine for **complex orchestration** (race conditions between flows, long-lived background tasks, sophisticated retry/backoff). If you need that today, consider listener `fork/take` first.

### 5️⃣ Interview POV

> [!question] Q1: "Thunk vs Saga vs Observable: how do they differ and which would you pick?"
> **Ideal:** Thunks: simple async functions dispatched like actions, ideal for most flows. Sagas: generator-based middleware where effects are data, giving built-in cancellation/concurrency control and easy testing, at higher complexity. Observables: RxJS streams of actions, powerful for event composition but with an RxJS learning curve. For new code I'd use RTK Query for server state, thunks for imperative workflows, and listener middleware for reactive effects; sagas only if complex orchestration justifies them or the codebase already uses them.

> [!question] Q2: "What is `takeLatest` and what does `switchMap` correspond to?"
> **Ideal:** `takeLatest` (saga) cancels any running task of the same watcher when a new matching action arrives; `switchMap` (RxJS) unsubscribes from the previous inner observable when a new value arrives. Both implement "latest wins" for typeahead/search.

> [!question] Q3: "Why are sagas easy to test?"
> **Ideal:** Because they yield **plain descriptions of effects** (`call`, `put`), tests step through the generator and assert yielded objects: no network mocks.

---

## 3.6 Listener Middleware: Reacting to Actions and State Changes

```js
// app/listeners.js
import { createListenerMiddleware, isAnyOf } from "@reduxjs/toolkit";
import { todoAdded, todoToggled, todoRemoved } from "../features/todos/todosSlice";

export const listener = createListenerMiddleware();

// 1) Autosave todos (debounced)
listener.startListening({
  matcher: isAnyOf(todoAdded, todoToggled, todoRemoved),
  effect: async (_action, api) => {
    api.cancelActiveListeners();                  // cancel previous pending effect (debounce)
    await api.delay(500);                         // wait; cancelled if a newer action arrives
    localStorage.setItem("todos", JSON.stringify(api.getState().todos.items));
  },
});

// 2) Analytics on login
listener.startListening({
  actionCreator: loggedIn,
  effect: (action) => analytics.identify(action.payload.id),
});

// 3) Wait for a condition, then act
listener.startListening({
  predicate: (_action, cur) => cur.cart.items.length >= 10,
  effect: (_a, api) => { api.dispatch(showToast("Free shipping unlocked!")); api.unsubscribe(); },
});
```

```js
// store.js
configureStore({
  reducer,
  middleware: (g) => g().prepend(listener.middleware),   // prepend so it sees actions before others
});
```
**Walkthrough:** `startListening({matcher|actionCreator|predicate, effect})` registers an **effect** that runs **after the reducer** processed a matching action. `effect(action, listenerApi)` gets `getState`, `dispatch`, `delay`, `condition`, `take`, `cancelActiveListeners`, `fork`, `unsubscribe`. Great for **debounce/throttle**, **autosave**, **analytics**, **cross-feature orchestration**, replacing most simple sagas.

## 3.7 Choosing the Right Tool: Decision Table

| Scenario | Use |
|---|---|
| Load/cache/refetch lists, details, pagination | **RTK Query** |
| Create/update/delete with refresh of caches | **RTK Query mutations + tags** |
| Login: call API, set token, navigate, load profile | **Thunk** (imperative workflow) |
| Autosave to localStorage, analytics, "when X then Y" | **Listener middleware** |
| Multi-step checkout with `getState` and DI | **Thunk** with `extra` |
| Websocket streaming into cache | RTK Query `onCacheEntryAdded` |
| Complex cancellation/race/long-running orchestration | Listener `fork/take` or Saga |

## 3.8 Chapter 3 Interview POV (Quick Recap)

> [!question] Q1: "Explain the lifecycle states of `createAsyncThunk`."
> **Ideal:** `pending` → (`fulfilled` with payload | `rejected` with `error` or `rejectWithValue` payload). Reducers handle them via `extraReducers`; `.unwrap()` turns the dispatched promise into a throwing one; `condition` can skip; `abort()` cancels.

> [!question] Q2: "How would you prevent duplicate requests with thunks?"
> **Ideal:** `condition` option (skip if status is `loading`/data fresh), check `requestId`, cancel with `AbortController`/`abort()`, or use RTK Query which dedupes automatically.

> [!question] Q3: "Where would you put an analytics call that fires after every successful checkout?"
> **Ideal:** In a **listener** matching `checkout.fulfilled` (or inside the thunk using injected `extra.analytics`), never in a reducer.

> [!example] Q4 (Coding): "Handle loading/error/success for two thunks with one shared matcher and keep per-thunk success logic."
> → §3.4 matchers (`isPending/isRejected`) + `addCase(thunk.fulfilled, ...)` per thunk.


---

# Chapter 4 - Performance Normalization and State Shape

> [!info] Chapter goal
> The most important Redux skill in interviews: **designing the shape of global state**. You'll learn why nested state hurts, how to normalize, how `createEntityAdapter` gives you CRUD for free, why `useSelector` can cause re-render storms, how `createSelector` fixes them, and the difference between **reference**, **shallow** and **deep** equality.

---

## 4.1 Designing Global State: Flat/Normalized vs Nested

### 1️⃣ Core Theory

APIs usually return **nested** JSON (a post containing its author and comments, each with their own author). Storing it as-is feels natural, but it creates structural problems in a store that many components read and write.

| Problem with nested state | Why it hurts |
|---|---|
| **Duplication** | The same user appears in 50 comments → 50 copies that can disagree |
| **Deep immutable updates** | Updating one nested comment means copying every level above it |
| **O(n·m) lookups** | Finding comment `c9` means scanning posts, then comments |
| **Wide re-renders** | Changing one deep field creates new references up the whole path → parents re-render |
| **Inconsistent UI** | Editing a user in one place leaves stale copies elsewhere |

**Normalization = treat state like a database:** each entity type gets a table `{ ids: [], entities: { [id]: entity } }`, and relationships use **IDs**, not nested objects.

```mermaid
graph LR
    subgraph Nested["Nested (duplicated)"]
      P1["post 1"] --> A1["author: Ada (copy)"]
      P1 --> C1["comment c1"] --> A2["author: Ada (copy)"]
      P1 --> C2["comment c2"] --> A3["author: Bob (copy)"]
    end
    subgraph Normalized["Normalized (single source per entity)"]
      PT["posts.entities.p1 (authorId:'u1', commentIds:('c1','c2'))"]
      CT["comments.entities.c1 (authorId:'u1')"]
      UT["users.entities.u1 (name:'Ada')"]
      PT --> UT
      CT --> UT
    end
```

### 2️⃣ Code

#### A. The nested shape and its pain

```js
// Nested state
const state = {
  posts: [
    { id: "p1", title: "Redux", author: { id: "u1", name: "Ada" },
      comments: [
        { id: "c1", text: "Great!", author: { id: "u1", name: "Ada" }, votes: 2 },
        { id: "c2", text: "Thanks", author: { id: "u2", name: "Bob" }, votes: 0 },
      ] },
  ],
};

// 1) Upvote one comment (classic immutable deep update; error-prone)
function voteNested(state, postId, commentId) {
  return {
    ...state,
    posts: state.posts.map((p) =>
      p.id !== postId ? p : {
        ...p,
        comments: p.comments.map((c) => (c.id !== commentId ? c : { ...c, votes: c.votes + 1 })),
      }
    ),
  };
}

// 2) Rename user u1 → must update EVERY copy (post author + every comment author)
function renameUserNested(state, userId, name) {
  return {
    ...state,
    posts: state.posts.map((p) => ({
      ...p,
      author: p.author.id === userId ? { ...p.author, name } : p.author,
      comments: p.comments.map((c) => ({ ...c, author: c.author.id === userId ? { ...c.author, name } : c.author })),
    })),
  };
}
// 3) Find a comment: O(posts × comments)
const find = (state, id) => state.posts.flatMap((p) => p.comments).find((c) => c.id === id);
```
**Re-render cost:** `voteNested` creates a new `posts` array, a new post object and a new `comments` array: **every component that selected `state.posts[0]` or its `comments` re-renders**, even those showing other comments.

#### B. The normalized shape

```js
const state = {
  users:    { ids: ["u1", "u2"], entities: { u1: { id: "u1", name: "Ada" }, u2: { id: "u2", name: "Bob" } } },
  posts:    { ids: ["p1"], entities: { p1: { id: "p1", title: "Redux", authorId: "u1", commentIds: ["c1", "c2"] } } },
  comments: { ids: ["c1", "c2"], entities: {
    c1: { id: "c1", postId: "p1", authorId: "u1", text: "Great!", votes: 2 },
    c2: { id: "c2", postId: "p1", authorId: "u2", text: "Thanks", votes: 0 },
  } },
};
```

```js
// Updates become trivial (inside createSlice with Immer)
commentVoted(state, { payload: id }) { state.entities[id].votes += 1; }          // O(1), touches ONE comment
userRenamed(state, { payload: { id, name } }) { state.entities[id].name = name; } // ONE place; all views consistent
```

#### C. Normalizing an API response (manual, no library)

```js
export function normalizePost(apiPost) {
  const users = {}, comments = {};
  users[apiPost.author.id] = apiPost.author;
  const commentIds = apiPost.comments.map((c) => {
    users[c.author.id] = c.author;
    comments[c.id] = { id: c.id, postId: apiPost.id, authorId: c.author.id, text: c.text, votes: c.votes };
    return c.id;
  });
  const post = { id: apiPost.id, title: apiPost.title, authorId: apiPost.author.id, commentIds };
  return { post, users: Object.values(users), comments: Object.values(comments) };
}

// In a thunk / RTKQ transformResponse; then each slice ingests its part:
builder.addCase(fetchPost.fulfilled, (state, { payload }) => { usersAdapter.upsertMany(state, payload.users); });
```
(Libraries like **normalizr** do this declaratively with `schema.Entity`, but a 15-line helper is often enough in interviews.)

#### D. Denormalize for the UI with selectors

```js
export const selectPostView = createSelector(
  [
    (s, postId) => s.posts.entities[postId],
    (s) => s.comments.entities,
    (s) => s.users.entities,
  ],
  (post, comments, users) =>
    post && {
      ...post,
      author: users[post.authorId],
      comments: post.commentIds.map((id) => ({ ...comments[id], author: users[comments[id].authorId] })),
    }
);
```
**Rule:** store **normalized**, read **denormalized** through memoized selectors (§4.4).

#### E. Relationship patterns

| Relationship | Pattern |
|---|---|
| One-to-many (post → comments) | `post.commentIds[]` **or** `comment.postId` (pick one source of truth; derive the other with a selector) |
| Many-to-many (users ↔ groups) | Join table: `memberships: { [id]: { userId, groupId } }` or `group.memberIds[]` + selector for inverse |
| Tree (nested comments/folders) | Each node has `parentId` and/or `childIds[]`; root list separate (see §6.3) |
| Ordering | Keep `ids[]` order (entity adapter `sortComparer`) or separate `orderedIds` per list |

### 3️⃣ Walkthrough
- **A:** three typical needs (update one, update shared, look up) each cost nested loops and spread chains. Shared entities (`author`) are **copies**, so rename requires touching every copy.
- **B:** every entity lives in exactly one place. `votes += 1` touches one comment; Immer's structural sharing means **only that comment object and its parent containers change**; other comments keep identity.
- **C:** `normalizePost` splits one nested payload into per-type collections and replaces nested objects with ids. Dedupes users naturally via the `users` map.
- **D:** The selector **joins** tables at read time. `createSelector` memoizes the join so the view object only changes when its inputs change.
- **E:** Choose **one** direction as the source of truth to avoid desync.

### 4️⃣ Pitfalls & Performance

| Guideline | Why |
|---|---|
| Normalize **shared, relational, frequently-updated** data (entities) | Updates and consistency |
| Keep **small, ephemeral, tree-shaped UI state** nested per feature | Normalizing everything is over-engineering |
| Store **ids** for relationships, never nested copies | Single source of truth |
| Make lists select **ids only**; rows select **entity by id** | Row-level re-rendering (§4.2) |
| Don't store derived data (`fullName`, totals) | Derive with selectors |
| Serializable only | DevTools, persistence, SSR |
| Beware **orphans** on delete: remove dependents (cascade) or keep tombstones | Dangling ids crash selectors (`comments[id]` undefined) |
| Normalizing on every response costs CPU for huge payloads | Normalize in `transformResponse`/thunk once; consider RTK Query's per-endpoint cache if entities aren't shared |

> [!tip] When is nested fine?
> Small read-only data rendered once; response used only by a single component; RTK Query cache entries that aren't edited (RTKQ stores responses **as returned**; use `updateQueryData` for nested edits, or normalize into an entity adapter only when you need cross-view consistency).

### 5️⃣ Interview POV

> [!question] Q1 (the most important FAANG Redux question): "How would you design the state for X (feed/comments/cart/chat)? Nested or normalized?"
> **Ideal:** Identify entities and relationships; normalize shared/relational entities into `{ids, entities}` keyed by id with relationships as ids; keep UI-only state local; derive views with memoized selectors; decide ownership of each relationship; handle ordering, deletion cascades, optimistic temp ids; discuss re-render impact (list selects ids, rows select entities) and persistence/serialization.

> [!question] Q2: "Why is nested state a problem in Redux?"
> **Ideal:** Duplication/inconsistency, deep immutable updates (error-prone, create new references up the path causing wide re-renders), O(n) lookups, harder reducers/tests. Normalization gives O(1) updates/lookups and consistency.

> [!question] Q3: "How do you handle deleting a comment that has replies?"
> **Ideal:** Choose semantics: soft delete (tombstone, keeps thread structure) or cascade (traverse `childIds` iteratively and remove descendants, then remove id from parent's `childIds`). Update derived counts via selectors.

> [!example] Q4 (Coding): "Normalize this API response (posts with nested authors/comments) and write `selectPostView`."
> → §4.1-C and §4.1-D. Mention dedupe via maps, `upsertMany`, memoization.

### State Shape Design Principles and the Store Map

**Principles**
1. **Separate state by kind:** server cache (RTK Query) · client domain state (slices) · UI state (local `useState` unless shared) · URL state (router) · form state (form lib/local).
2. **Store the minimum; derive the rest** with selectors.
3. **Normalize** relational data (`ids` + `entities`); reference by ID; avoid nested copies.
4. **Serializable only** (no functions, class instances, Promises, DOM nodes).
5. **Model status with explicit states**, not booleans: `"idle" | "loading" | "succeeded" | "failed"` (impossible states become impossible).
6. **Events not setters:** `orderPlaced`, `userLoggedOut`: many slices react.
7. **Feature slices** (colocate slice + selectors + components + tests).

```mermaid
graph TD
    Root["Redux store"] --> API["api (RTK Query cache): server state"]
    Root --> Auth["auth: token, userId, status"]
    Root --> Cart["cart: items by id, couponCode"]
    Root --> Prefs["preferences: theme, locale (persisted)"]
    Root --> Notif["notifications: queue"]
    Local["Component-local: modal open, input text, hover"] -. "NOT in Redux" .- Root
    URL["Router: page, filters, tab"] -. "NOT in Redux" .- Root
```

**Anti-patterns:** copying server data into slices manually; storing derived values; storing form inputs per keystroke globally; storing refs/DOM nodes; one giant reducer; boolean soup (`isLoading`, `isError`, `isSuccess` all true at once).

## 4.2 `createEntityAdapter`: CRUD on Normalized Data

### 1️⃣ Core Theory

`createEntityAdapter` generates the **normalized `{ids, entities}` state**, a set of **CRUD case reducers**, and **memoized selectors**, so you stop hand-writing the plumbing from §4.1.

| Adapter method (reducer) | Does |
|---|---|
| `addOne(state, entity)` / `addMany(state, entities)` | Insert **if id doesn't exist** (existing ignored) |
| `setOne` / `setMany` / `setAll` | **Replace** entity (or whole collection); inserts if missing |
| `upsertOne` / `upsertMany` | **Insert or shallow-merge** into existing |
| `updateOne({id, changes})` / `updateMany([...])` | Shallow-merge `changes` into existing entity (ignored if missing) |
| `removeOne(id)` / `removeMany(ids)` / `removeAll()` | Delete |
| `getInitialState(extra?)` | `{ ids: [], entities: {}, ...extra }` |
| `getSelectors(selectState?)` | `selectAll`, `selectById`, `selectIds`, `selectEntities`, `selectTotal` |

**Options:** `selectId` (default `entity.id`), `sortComparer` (keeps `ids` sorted; entities stay unsorted object for O(1) access).

Methods can be used **as case reducers directly** (`reducers: { added: adapter.addOne }`) or **as helpers inside** a reducer/`extraReducers` (`adapter.setAll(state, payload)`), where `state` is the Immer draft.

### 2️⃣ Code: all CRUD operations

```js
// features/products/productsSlice.js
import { createSlice, createEntityAdapter, createAsyncThunk, createSelector } from "@reduxjs/toolkit";

const productsAdapter = createEntityAdapter({
  selectId: (p) => p.sku,                                                  // custom id field
  sortComparer: (a, b) => a.name.localeCompare(b.name),                    // ids kept sorted by name
});

export const fetchProducts = createAsyncThunk("products/fetch", async () => (await fetch("/api/products")).json());

const productsSlice = createSlice({
  name: "products",
  initialState: productsAdapter.getInitialState({ status: "idle", selectedSku: null }),
  reducers: {
    // adapter functions AS reducers
    productAdded: productsAdapter.addOne,                    // dispatch(productAdded(product))
    productsAdded: productsAdapter.addMany,                  // dispatch(productsAdded([..]))
    productUpserted: productsAdapter.upsertOne,
    productUpdated: productsAdapter.updateOne,               // dispatch(productUpdated({ id: "sku1", changes: { price: 9 } }))
    productsDiscounted(state, { payload: pct }) {            // adapter functions INSIDE a reducer
      const updates = state.ids.map((id) => ({ id, changes: { price: +(state.entities[id].price * (1 - pct / 100)).toFixed(2) } }));
      productsAdapter.updateMany(state, updates);
    },
    productRemoved: productsAdapter.removeOne,
    outOfStockRemoved(state) {
      const ids = state.ids.filter((id) => state.entities[id].stock === 0);
      productsAdapter.removeMany(state, ids);
    },
    cleared: productsAdapter.removeAll,
    productSelected(state, { payload }) { state.selectedSku = payload; },
  },
  extraReducers: (b) => {
    b.addCase(fetchProducts.pending, (s) => { s.status = "loading"; })
     .addCase(fetchProducts.fulfilled, (s, { payload }) => { productsAdapter.setAll(s, payload); s.status = "succeeded"; })
     .addCase(fetchProducts.rejected, (s) => { s.status = "failed"; });
  },
});

export const { productAdded, productUpdated, productRemoved, productSelected } = productsSlice.actions;
export default productsSlice.reducer;

// Selectors: pass a function that locates the slice in ROOT state
export const {
  selectAll: selectAllProducts,
  selectById: selectProductBySku,
  selectIds: selectProductSkus,
  selectEntities: selectProductEntities,
  selectTotal: selectProductCount,
} = productsAdapter.getSelectors((state) => state.products);

// Derived, memoized
export const selectInStock = createSelector([selectAllProducts], (all) => all.filter((p) => p.stock > 0));
export const selectProductsByCategory = createSelector(
  [selectAllProducts, (_s, category) => category],
  (all, category) => all.filter((p) => p.category === category)
);
```

#### Row-level rendering pattern (the performance payoff)

```jsx
function ProductList() {
  const skus = useSelector(selectProductSkus);                    // changes only when ids are added/removed/resorted
  return <ul>{skus.map((sku) => <ProductRow key={sku} sku={sku} />)}</ul>;
}

const ProductRow = React.memo(function ProductRow({ sku }) {
  const product = useSelector((s) => selectProductBySku(s, sku)); // changes only if THIS product changes
  const dispatch = useDispatch();
  return (
    <li>
      {product.name} ${product.price}
      <button onClick={() => dispatch(productUpdated({ id: sku, changes: { price: product.price + 1 } }))}>+$1</button>
    </li>
  );
});
```

### 2️⃣-b Worked Example: Posts Slice With an Entity Adapter

**Problem:** Arrays of entities make *update by id* O(n) and encourage duplicated nested data. **Normalize**: `{ ids: [], entities: { [id]: entity } }`.

```js
// features/posts/postsSlice.js
import { createSlice, createEntityAdapter, createSelector } from "@reduxjs/toolkit";

const postsAdapter = createEntityAdapter({
  selectId: (post) => post.id,                                  // default is entity.id
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt), // keep `ids` sorted (newest first)
});

const postsSlice = createSlice({
  name: "posts",
  initialState: postsAdapter.getInitialState({ status: "idle", error: null }), // {ids, entities, status, error}
  reducers: {
    postAdded: postsAdapter.addOne,                              // adapter methods ARE case reducers
    postUpdated: postsAdapter.updateOne,                         // payload: { id, changes }
    postRemoved: postsAdapter.removeOne,                         // payload: id
    postsReceived(state, action) { postsAdapter.setAll(state, action.payload); state.status = "succeeded"; },
    reactionAdded(state, { payload: { postId, reaction } }) {
      const post = state.entities[postId];                       // O(1) lookup
      if (post) post.reactions[reaction] = (post.reactions[reaction] ?? 0) + 1;
    },
  },
});

export const { postAdded, postUpdated, postRemoved, postsReceived, reactionAdded } = postsSlice.actions;
export default postsSlice.reducer;

// Prebuilt selectors, mapped to where the slice lives in root state
export const {
  selectAll: selectAllPosts,
  selectById: selectPostById,
  selectIds: selectPostIds,
  selectTotal: selectPostsTotal,
} = postsAdapter.getSelectors((state) => state.posts);

export const selectPostsByUser = createSelector(
  [selectAllPosts, (_s, userId) => userId],
  (posts, userId) => posts.filter((p) => p.userId === userId)
);
```

**Walkthrough:**
- `getInitialState(extra)` creates `{ids: [], entities: {}, ...extra}`.
- Adapter CRUD functions (`addOne`, `addMany`, `setAll`, `updateOne`, `upsertOne`, `removeOne`, `removeMany`) operate on the slice's state (with Immer) and maintain `ids` order using `sortComparer`.
- `getSelectors(selectSliceState)` returns `selectAll`, `selectById(state, id)`, `selectIds`, `selectEntities`, `selectTotal` already memoized.
- **Rendering optimization pattern:** list component selects only **ids** (`selectPostIds`); each `<PostRow id={id}/>` selects *its own* entity by id → editing one post re-renders **one row**, not the list.

```jsx
function PostsList() {
  const ids = useSelector(selectPostIds);                 // changes only on add/remove/sort change
  return ids.map((id) => <PostRow key={id} id={id} />);
}
const PostRow = React.memo(function PostRow({ id }) {
  const post = useSelector((s) => selectPostById(s, id)); // re-renders only if THIS post changes
  return <article>{post.title}</article>;
});
```

### 3️⃣ Walkthrough
- **`selectId`** tells the adapter where the unique key lives (default `id`).
- **`sortComparer`** keeps `ids` in sorted order after every mutation; `entities` stays a plain object for O(1) lookups.
- **Adapter methods as reducers:** `productAdded: productsAdapter.addOne` means the action payload **is** the entity.
- **Helpers inside reducers:** `updateMany(state, updates)` mutates the Immer draft safely; use for bulk logic.
- **`add*` vs `set*` vs `upsert*`:** `add` ignores existing ids; `set` replaces; `upsert` merges. Choose based on whether the server is authoritative (`setAll` after fetch) or you merge partial data (`upsertMany` from WebSocket events).
- **`update*`** only works on existing ids and **shallow-merges**: nested objects inside `changes` replace nested objects.
- **`getSelectors(state => state.products)`** binds selectors to where your slice lives. `selectById(state, id)` is memoized per call but cheap (object lookup).
- **Row pattern:** parent list depends only on `ids`; each row depends only on its entity → editing a product re-renders **one row**.

### 4️⃣ Pitfalls & Performance
- Forgetting `getSelectors(selectSliceState)` argument → selectors expect **slice** state, not root.
- `updateOne` with `{id, changes}` shape: passing a bare entity won't work.
- `selectAll` returns a **memoized array**, but inline `.filter` on it in a component creates a new array: wrap in `createSelector`.
- Very large collections: `sortComparer` re-sorts on changes (O(n log n)); omit it and sort in selectors if updates are frequent and order isn't needed.
- Relationship fields (`commentIds`) are **your** responsibility: adapters don't maintain cross-entity consistency; handle cascade deletes in reducers/extraReducers.
- `setAll` on every refetch replaces local-only fields (e.g., `selected`); keep UI flags outside entities or `upsertMany`.

### 5️⃣ Interview POV

> [!question] Q1: "What is `createEntityAdapter` and what do you get?"
> **Ideal:** A utility that standardizes normalized state `{ids, entities}`, provides CRUD reducers (`addOne/setAll/upsertMany/updateOne/removeOne...`) and memoized selectors (`selectAll/selectById/...`), with optional `selectId` and `sortComparer`.

> [!question] Q2: "Difference between `addOne`, `setOne` and `upsertOne`?"
> **Ideal:** `addOne` inserts only if absent; `setOne` replaces or inserts; `upsertOne` inserts or shallow-merges into existing.

> [!question] Q3: "How do you stop a list of 1,000 items re-rendering when one changes?"
> **Ideal:** Normalize; list selects `ids`; `React.memo` rows each select their entity by id; stable callbacks; consider virtualization.

> [!example] Q4 (Coding): "Implement a todos slice using an entity adapter with `toggleAll`, `removeCompleted` and a memoized `selectActiveCount`."
> ```js
> toggleAll(state, { payload: done }) { adapter.updateMany(state, state.ids.map((id) => ({ id, changes: { done } }))); },
> removeCompleted(state) { adapter.removeMany(state, state.ids.filter((id) => state.entities[id].done)); },
> // export const selectActiveCount = createSelector([selectAll], (all) => all.filter((t) => !t.done).length);
> ```

## 4.3 Why `useSelector` Causes Re-renders (and How to See It)

### 1️⃣ Core Theory

**The mechanism (React-Redux 8/9):**

1. The store notifies subscribers after **every** dispatch (even if state didn't change).
2. Each `useSelector` call **re-runs its selector** against the new state.
3. It compares the new result with its previous result (default: `===` / `Object.is`).
4. **Different → schedule a re-render. Same → do nothing.**

So the cost model is: *selectors run on every dispatch (cheap if simple); components re-render only when their selected value's identity changes.*

```mermaid
flowchart TD
    D["dispatch(action)"] --> N["store notifies all subscribers"]
    N --> S1["useSelector A: run selector"]
    N --> S2["useSelector B: run selector"]
    S1 --> C1{"result !== previous?"}
    S2 --> C2{"result !== previous?"}
    C1 -- "yes" --> R1["re-render component A"]
    C1 -- "no" --> X1["skip"]
    C2 -- "yes" --> R2["re-render component B"]
    C2 -- "no" --> X2["skip"]
```

**The usual culprits:**

| Cause | Example | Fix |
|---|---|---|
| Selector returns a **new reference each time** | `s => s.todos.filter(t => !t.done)` | `createSelector` (§4.4) |
| Selecting an **object/array literal** | `s => ({ a: s.a, b: s.b })` | Select primitives separately, `shallowEqual`, or `createStructuredSelector` |
| Selecting **too much** | `s => s.cart` when you only need count | Select the smallest thing: `s => s.cart.count` or a count selector |
| Identity selector | `s => s` | Never; select specific fields |
| Parent re-render cascades | Parent re-renders → all children re-render | `React.memo`, normalized ids + row components, React Compiler |
| Inline derived values passed to memo'd children | `<Row item={{...}} />` | Stable references |

### 2️⃣ Code: see it with your own eyes

```jsx
// useRenderCount.js: tiny debugging hook
import { useRef, useEffect } from "react";
export function useRenderCount(name) {
  const count = useRef(0);
  count.current += 1;
  useEffect(() => { console.log(`${name} rendered ${count.current}×`); });
}
```

```jsx
const selectActiveBad = (s) => s.todos.items.filter((t) => !t.done);               // new array each call
const selectActiveGood = createSelector([(s) => s.todos.items], (items) => items.filter((t) => !t.done));

function BadCounter() {
  useRenderCount("BadCounter");
  const active = useSelector(selectActiveBad);          // re-renders on EVERY dispatch (even unrelated: e.g. theme toggle)
  return <p>{active.length} active</p>;
}

function GoodCounter() {
  useRenderCount("GoodCounter");
  const active = useSelector(selectActiveGood);         // re-renders only when todos.items changes
  return <p>{active.length} active</p>;
}

function BestCounter() {
  useRenderCount("BestCounter");
  const n = useSelector((s) => s.todos.items.reduce((c, t) => c + (t.done ? 0 : 1), 0)); // primitive: stable by value
  return <p>{n} active</p>;
}
```

```jsx
// React Profiler programmatic measure
<Profiler id="TodoList" onRender={(id, phase, actualMs) => console.log(id, phase, actualMs)}>
  <TodoList />
</Profiler>
```

| Dispatch | BadCounter | GoodCounter | BestCounter |
|---|---|---|---|
| `themeToggled()` (unrelated) | ✅ re-renders | ❌ | ❌ |
| `todoToggled(id)` | ✅ | ✅ | ✅ only if count changes |
| `todoEdited(id)` (text only) | ✅ | ✅ (items changed → new array, but result recomputed) | ❌ (count unchanged) |

### 3️⃣ Walkthrough
- `selectActiveBad` creates a fresh array every call, so `prev !== next` for **every** dispatch → continuous re-rendering.
- `selectActiveGood` memoizes: while `items` keeps the same reference, the **same array** is returned → no re-render. After `todoEdited`, `items` changed, so the filter reruns and returns a new array (re-render).
- `BestCounter` selects a **primitive**: numbers compare by value, so even when `items` changes, if the count is identical it doesn't re-render. **Primitives are the cheapest selection.**
- React DevTools Profiler ("Highlight updates when components render", "Why did this render?") confirms behavior in the browser.

### 4️⃣ Pitfalls & Performance
- Dev mode (React-Redux 9) logs warnings for selectors returning different references for the same input and for identity selectors: **read them**, they point at real bugs.
- Selectors run on **every** dispatch: keep them O(1)-ish; heavy work belongs behind `createSelector`.
- High-frequency dispatches (typing, drag) re-run all selectors: keep that state local, debounce, or dispatch on end.
- Re-rendering isn't automatically bad: measure; optimize components that are both **frequent** and **expensive**.

### 5️⃣ Interview POV

> [!question] Q1: "Why does my component re-render on every dispatch?"
> **Ideal:** Its `useSelector` returns a new reference every time (inline `filter/map`, object literal), or selects too much (identity/whole slice). Fix with memoized selectors (`createSelector`), primitive selection, `shallowEqual`, and narrower selection; confirm with Profiler.

> [!question] Q2: "Does Redux notify only components whose data changed?"
> **Ideal:** The store notifies all subscribers; each `useSelector` re-runs its selector and compares results; only components whose result differs re-render.

---

## 4.4 Memoized Selectors: `createSelector` (Reselect)

### 1️⃣ Core Theory

A **selector** is a function `(state, ...args) => value`. **`createSelector(inputSelectors, resultFn)`** creates a **memoized** selector:

1. Runs each **input selector** on the state.
2. If **all input results are identical** (by reference) to the last call → returns the **cached result** (same reference!).
3. Otherwise runs `resultFn(...inputResults)` and caches the new result.

**Two benefits:** (1) skip expensive recomputation; (2) **stable output reference** so `useSelector`/`React.memo`/effects don't see false changes.

```mermaid
flowchart LR
    S["state"] --> I1["input selector 1"] --> M{"same inputs as last time?"}
    S --> I2["input selector 2"] --> M
    M -- "yes" --> CACHE["return cached result (same reference)"]
    M -- "no" --> F["resultFn(...inputs)"] --> NEW["new result cached"]
```

**Mental model of the implementation** (you should be able to write this, see §8.4-C):

```js
function createSelectorLite(inputs, resultFn) {
  let lastInputs = null, lastResult;
  return (...args) => {
    const next = inputs.map((s) => s(...args));
    if (lastInputs && next.every((v, i) => Object.is(v, lastInputs[i]))) return lastResult;
    lastInputs = next;
    return (lastResult = resultFn(...next));
  };
}
```

**Memoization details (Reselect 5 / RTK 2):**
- Default memoizer is **`weakMapMemoize`**: caches **per distinct argument tuple** (unlike the old cache-size-1 `lruMemoize`), good for selectors with parameters.
- Dev-mode checks warn about **unstable input selectors** (input selector returning new reference for same state) and **identity result functions**.
- **`createStructuredSelector({ a: selA, b: selB })`** builds an object of selector results (still memoized per field).

Key rules:
- Input selectors should be **simple, fast field accessors** (`s => s.todos.items`), not derived data.
- The result function should be **pure**.
- **Per-instance selectors** (same selector with different args from many components) need either `weakMapMemoize` (default) or a **selector factory** (`makeSelectX`) with `useMemo` per component.

### 2️⃣ Code and Rules: Selectors, Memoization, Parameters

```js
import { createSelector } from "@reduxjs/toolkit";

const selectTodos = (s) => s.todos.items;
const selectFilter = (s) => s.todos.filter;

// ❌ New array every call → useSelector re-renders on EVERY dispatch
const bad = (s) => s.todos.items.filter((t) => !t.done);

// ✅ Memoized: recomputes only when input selectors' results change
export const selectActiveTodos = createSelector([selectTodos], (items) => items.filter((t) => !t.done));

// Parameterized selector: pass extra arg through
export const selectTodosByText = createSelector(
  [selectTodos, (_state, query) => query],
  (items, query) => items.filter((t) => t.text.toLowerCase().includes(query.toLowerCase()))
);
// Note: cache size is 1 by default (Reselect 5 uses weakMapMemoize, which caches per distinct args); still prefer stable arguments.
```

**Why:** `useSelector` re-runs the selector on **every dispatch** and compares with `===`. Selectors returning a **new reference** (array/object) each time force a re-render each time. `createSelector` memoizes on input results.

**Rules:**
- Select the **smallest** thing; prefer primitives (`state.user.name`) over objects.
- Derived arrays/objects → `createSelector`.
- Avoid `useSelector(state => state)` (subscribes to everything).
- Selecting multiple primitives: call `useSelector` multiple times, or return an object with `shallowEqual`:
  ```js
  const { a, b } = useSelector((s) => ({ a: s.x.a, b: s.x.b }), shallowEqual);
  ```
- React-Redux 9 dev checks warn about **selectors returning different references for the same input** and about **identity selectors** (`state => state`).

---

## 4.5 Shallow Equality vs Reference Equality (and Deep)

### 1️⃣ Core Theory

| Kind | Question it asks | Cost | Redux/React usage |
|---|---|---|---|
| **Reference equality** (`===`, `Object.is`) | Same object in memory? | **O(1)** | `useSelector` default, `React.memo` for primitives/refs, `useMemo`/`useEffect` deps, Reselect inputs, **Immer's structural sharing** relies on it |
| **Shallow equality** | Same keys, and each value **reference-equal**? | O(keys) | `shallowEqual` (React-Redux), `React.memo` default props comparison, `useShallow` (Zustand) |
| **Deep equality** | Same structure and values, recursively? | O(size of tree) | Rarely; avoid in hot paths (cost, cycles, `Date`/`Map` edge cases) |

**Why Redux can rely on reference equality:** reducers return **new objects only for changed paths** (immutability + structural sharing). So "unchanged" ⇒ **same reference**, which makes `prev === next` a perfect, constant-time change detector. That's the deepest reason Redux demands immutability.

```mermaid
graph TD
    subgraph Before
      R1["root"] --> A1["slice A"] --> a1["item 1"]
      A1 --> a2["item 2"]
      R1 --> B1["slice B"]
    end
    subgraph After_update_item2
      R2["root (new)"] --> A2["slice A (new)"] --> a1
      A2 --> a2n["item 2 (new)"]
      R2 --> B1
    end
```
`slice B` and `item 1` keep identity → consumers of them see `===` and skip rendering.

**`Object.is` vs `===`:** nearly the same; `Object.is(NaN, NaN)` is `true` and `Object.is(0, -0)` is `false`.

### 2️⃣ Code

```js
// Reference equality
const a = { x: 1 }; const b = { x: 1 };
a === b;            // false  (different objects)
const c = a;
a === c;            // true

// Shallow equality: implementation (same idea as react-redux's shallowEqual)
export function shallowEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (typeof a !== "object" || a === null || typeof b !== "object" || b === null) return false;
  const ka = Object.keys(a), kb = Object.keys(b);
  if (ka.length !== kb.length) return false;
  for (const k of ka) {
    if (!Object.prototype.hasOwnProperty.call(b, k) || !Object.is(a[k], b[k])) return false;
  }
  return true;
}
shallowEqual({ a: 1, b: { z: 1 } }, { a: 1, b: { z: 1 } });  // false: nested objects differ by reference
shallowEqual({ a: 1, b: 2 }, { a: 1, b: 2 });                 // true

// Deep equality (conceptual; real code must handle cycles, Date, Map, Set...)
function deepEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (typeof a !== "object" || typeof b !== "object" || !a || !b) return false;
  const ka = Object.keys(a), kb = Object.keys(b);
  return ka.length === kb.length && ka.every((k) => deepEqual(a[k], b[k]));
}
```

```jsx
import { useSelector, shallowEqual } from "react-redux";
import { createStructuredSelector } from "reselect";            // from the "reselect" package (a dependency of RTK)

// ❌ new object each time → reference inequality → re-render on EVERY dispatch
const { name, role } = useSelector((s) => ({ name: s.user.name, role: s.user.role }));

// ✅ Option 1: shallow equality compares {name, role} by field
const user = useSelector((s) => ({ name: s.user.name, role: s.user.role }), shallowEqual);

// ✅ Option 2 (React-Redux 9): options object
const user2 = useSelector((s) => ({ name: s.user.name, role: s.user.role }), { equalityFn: shallowEqual });

// ✅ Option 3: separate primitive selectors (usually best)
const name2 = useSelector((s) => s.user.name);
const role2 = useSelector((s) => s.user.role);

// ✅ Option 4: memoized structured selector
const selectUserBits = createStructuredSelector({ name: (s) => s.user.name, role: (s) => s.user.role });
const bits = useSelector(selectUserBits);
```

```jsx
// React.memo uses SHALLOW comparison of props
const Row = React.memo(({ item, onSelect }) => /* ... */);
<Row item={item} onSelect={handleSelect} />   // item from store (stable ref), handleSelect stable ⇒ skips
<Row item={{ ...item }} />                    // new object each render ⇒ never skips
```

### 3️⃣ Walkthrough
- `a === b` is false for distinct objects even with equal contents, which is why **mutating** (same ref) hides changes and **cloning needlessly** (new ref) causes extra renders.
- `shallowEqual` compares **one level**: perfect for an object of **primitives or stable references**. It fails when a field holds a freshly-created nested object.
- Why not deep equality everywhere? It's O(n) on **every dispatch for every subscriber**: expensive, and unnecessary since immutability already gives O(1) change detection.
- The four options show escalating discipline: allow shallow comparison, or avoid object results entirely.

### 4️⃣ Pitfalls & Performance
- `shallowEqual` on results with **new nested objects/arrays** (e.g., `{ items: s.items.filter(...) }`) still fails → memoize those fields.
- Passing `shallowEqual` to **every** `useSelector` hides design issues; prefer smaller selectors.
- Mutating state then calling `dispatch` may still re-render (new action) but **memoized selectors/`memo` skip**, leading to stale UI.
- `JSON.stringify` equality or `lodash.isEqual` in selectors on big objects can stall the main thread.
- Immer **freezes** state in dev, so accidental mutation throws instead of silently breaking equality semantics.

### 5️⃣ Interview POV

> [!question] Q1: "Shallow vs reference equality: where does React-Redux use each?"
> **Ideal:** `useSelector` uses reference equality (`===`) on the selector's return by default; you can pass `shallowEqual` for object results made of primitives/stable references. `React.memo` uses shallow equality on props. Deep equality is avoided for cost.

> [!question] Q2: "Why can Redux rely on reference equality?"
> **Ideal:** Because reducers must be immutable and produce new references only along changed paths (structural sharing); unchanged subtrees keep identity, so `===` reliably indicates "no change" in O(1).

> [!example] Q3 (Coding): "Implement `shallowEqual` and use it to fix a `useSelector` that returns an object."
> → §4.5 code. Mention `Object.is` and key-count check.

> [!example] Q4 (Coding): "Implement `deepEqual` handling arrays, dates and cycles."
> **Approach:** `Object.is` fast path; type checks (`Array.isArray`, `Date.getTime`, `Map/Set` iteration); track visited pairs in a `WeakMap` to break cycles; compare keys with `Reflect.ownKeys`. Then explain why you'd *not* use it inside selectors.

---

## 4.6 Performance Playbook: Symptoms, Causes, Fixes

| Symptom | Cause | Fix |
|---|---|---|
| Component re-renders on **every** dispatch | Selector returns new reference each time | `createSelector`, select primitives, `shallowEqual` |
| Whole list re-renders when one item changes | List selects full array and rows aren't memoized | Normalize; list selects `ids`, rows `memo` + `selectById` |
| Slow dispatches | Huge state, heavy reducers, deep immutable checks in dev | Normalize, keep state small; measure in **production**; split slices |
| Many small dispatches in a loop | Multiple notifications | React 18+ auto-batches renders; combine into one action (`itemsAdded(items)`) |
| Expensive derived data recomputed | No memoization | `createSelector` with stable inputs |
| High-frequency updates (mousemove, drag, video time) | Global state notifications at 60 Hz | Keep in refs/local state; dispatch only on end/throttled |
| Big persisted state | Writing localStorage each change | Debounce via listener; whitelist |
| RTKQ refetch storms | Over-broad tags / `refetchOnFocus` everywhere | Entity-level tags, `keepUnusedDataFor`, `skip`, `pollingInterval` tuning |

**Debugging tools**
- **Redux DevTools:** action log, state diff, time-travel, action replay/export, trace (shows dispatch call site), "Skip" actions.
- **React DevTools Profiler** ("why did this render?").
- Temporary `useSelector` logging, `useWhyDidYouUpdate`.
- Enable `autoBatchEnhancer` (RTK default in `configureStore`) to batch low-priority notifications (like RTKQ's) — defaults are fine for most apps.

```js
// Measure selector cost / re-render frequency
const selectX = (s) => { console.count("selectX run"); return s.x; };
```

## 4.7 Chapter 4 Interview POV


> [!question] Q1: "What is Redux Toolkit and why was it created?"
> **Ideal:** Official opinionated toolset for Redux: `configureStore` (good defaults: devtools, thunk, dev checks), `createSlice` (generate actions + reducers, Immer for immutable updates), `createAsyncThunk`, RTK Query, entity adapter, `createSelector`. Created to reduce boilerplate and misconfiguration and prevent common bugs (mutation, non-serializable data). It's the recommended standard for all new Redux code.

> [!question] Q2: "How can you 'mutate' state inside `createSlice` reducers?"
> **Ideal:** Reducers receive an **Immer draft** (Proxy). Mutations are recorded and turned into a new immutable state via copy-on-write with structural sharing. Rule: mutate **or** return a new value, never both; outside reducers, state is frozen in dev.

> [!question] Q3: "What does `prepare` do in `createSlice`?"
> **Ideal:** Lets you customize the action payload creation (add `nanoid()` IDs, timestamps, meta) so impure computations occur *before* dispatch and the reducer stays pure/deterministic.

> [!question] Q4: "Why use `createSelector`? What problem does it solve?"
> **Ideal:** Memoizes derived data so unchanged inputs return the same reference/skip recomputation → prevents unnecessary re-renders with `useSelector` (strict equality) and avoids expensive recalculation.

> [!question] Q5: "What is normalization and `createEntityAdapter`?"
> **Ideal:** Store collections as `{ids, entities}` for O(1) lookup/update and no duplication. The adapter provides CRUD reducers + memoized selectors; list components select ids while rows select entities by id to minimize re-renders.

> [!question] Q6: "How do multiple slices respond to the same action?"
> **Ideal:** Each slice can handle any action type via `extraReducers` (builder `addCase`/`addMatcher`). Actions are **events**; many reducers can react (e.g., `auth/loggedOut` clears cart, user, caches), which is why modeling events vs setters is recommended.

> [!example] Q7 (Coding): "Build a cart slice with add/remove/changeQty, `selectCartTotal`, and clear-on-logout."
> ```js
> import { createSlice, createSelector } from "@reduxjs/toolkit";
> import { loggedOut } from "../auth/authSlice";
>
> const cartSlice = createSlice({
>   name: "cart",
>   initialState: { items: {} },                         // { [id]: {id, name, price, qty} }
>   reducers: {
>     itemAdded(state, { payload: p }) {
>       const item = state.items[p.id];
>       item ? (item.qty += 1) : (state.items[p.id] = { ...p, qty: 1 });
>     },
>     qtyChanged(state, { payload: { id, qty } }) {
>       if (qty <= 0) delete state.items[id]; else if (state.items[id]) state.items[id].qty = qty;
>     },
>   },
>   extraReducers: (b) => { b.addCase(loggedOut, () => ({ items: {} })); },   // cross-slice reaction
> });
> export const { itemAdded, qtyChanged } = cartSlice.actions;
> export const selectCartItems = (s) => s.cart.items;
> export const selectCartTotal = createSelector([selectCartItems], (items) =>
>   Object.values(items).reduce((sum, i) => sum + i.price * i.qty, 0));
> export default cartSlice.reducer;
> ```

> [!question] Q: "How do `createSelector`, `shallowEqual` and normalization fit together?"
> **Ideal:** Normalization keeps updates small and local; Immer's structural sharing preserves references for unchanged data; `createSelector` memoizes derived views so they keep stable references; `useSelector` then re-renders only when its (stable) result changes. `shallowEqual` is the escape hatch for object-of-primitives results.

> [!question] Q: "A product list of 5,000 rows is slow. Walk me through your diagnosis."
> **Ideal:** Profile with React DevTools; check selectors returning new refs and rows re-rendering; normalize + list selects ids + `memo` rows selecting by id; memoize derived data; stable callbacks; virtualize; ensure heavy transforms happen once (in `transformResponse`/selectors); verify in production build.


---

# Chapter 5 - RTK Query The Modern Data Fetching Era

> [!info] Chapter goal
> Stop hand-storing fetch state in slices. Learn how RTK Query's `createApi` + `fetchBaseQuery` turn endpoint definitions into cached, deduplicated, auto-refetching hooks, and how **tags** keep the cache fresh after mutations.

---

## 5.1 Why RTK Query? Moving Away From Fetch State in Slices

### 1️⃣ Core Theory

Most "global state" in real apps is **server state**: data owned by the backend, cached on the client, and potentially stale. Storing it with thunks and slices forces you to hand-write the same things for every endpoint:

| You wrote by hand (thunks + slices) | RTK Query does it automatically |
|---|---|
| `status: "idle" \| "loading" \| ...` flags per request | `isLoading`, `isFetching`, `isSuccess`, `isError` per cache entry |
| `if (status === "idle") dispatch(fetch())` dedupe hacks | Same args → **one request shared** by all subscribers |
| Manual cache & staleness rules | **Cache keyed by endpoint + args**, auto-removed when unused |
| Refetch after every mutation, by hand | **Tag invalidation** refetches only affected queries |
| Race condition handling | Handled per cache key (latest wins) |
| Polling, refetch on focus/reconnect | Options: `pollingInterval`, `refetchOnFocus`, `refetchOnReconnect` |
| Optimistic updates & rollback | `onQueryStarted` + `updateQueryData` + `patchResult.undo()` |
| Repeated action types/reducers per endpoint | Generated hooks, reducers, middleware |

```mermaid
flowchart LR
    subgraph Before["Before: slice per resource"]
      TH["thunk"] --> SL["slice (data, status, error)"] --> SEL["selectors"] --> CMP["component + useEffect"]
    end
    subgraph After["After: RTK Query"]
      EP["endpoint definition"] --> HK["auto-generated hook"] --> CMP2["component"]
    end
```

> **Principle:** *Redux slices are for client state; server state belongs in a server-state cache.* RTK Query (or TanStack Query) is that cache.

### 2️⃣ Code: the same feature before and after

#### ❌ Before: thunk + slice (≈ 40 lines for ONE read endpoint)

```js
export const fetchPosts = createAsyncThunk("posts/fetch", async (_, { signal }) => (await fetch("/api/posts", { signal })).json(),
  { condition: (_, { getState }) => getState().posts.status === "idle" });          // manual dedupe

const postsSlice = createSlice({
  name: "posts",
  initialState: { items: [], status: "idle", error: null },
  reducers: { /* manual invalidation helpers... */ },
  extraReducers: (b) => b
    .addCase(fetchPosts.pending, (s) => { s.status = "loading"; })
    .addCase(fetchPosts.fulfilled, (s, a) => { s.status = "succeeded"; s.items = a.payload; })
    .addCase(fetchPosts.rejected, (s, a) => { s.status = "failed"; s.error = a.error.message; }),
});
// component:
const posts = useSelector((s) => s.posts.items);
const status = useSelector((s) => s.posts.status);
useEffect(() => { dispatch(fetchPosts()); }, [dispatch]);
// ...and after creating a post you must remember to refetch/invalidate; stale data otherwise.
```

#### ✅ After: RTK Query

```js
export const api = createApi({
  reducerPath: "api",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Post"],
  endpoints: (b) => ({
    getPosts: b.query({ query: () => "/posts", providesTags: ["Post"] }),
    addPost: b.mutation({ query: (body) => ({ url: "/posts", method: "POST", body }), invalidatesTags: ["Post"] }),
  }),
});
export const { useGetPostsQuery, useAddPostMutation } = api;

// component:
const { data: posts = [], isLoading, isError } = useGetPostsQuery();     // fetches, caches, dedupes, refetches
const [addPost] = useAddPostMutation();                                   // after success, getPosts auto-refetches
```

### 3️⃣ Walkthrough
- The "before" code is a **hand-built cache**: manual status flags, dedupe `condition`, effect to trigger, and no automatic invalidation.
- The "after" code **declares** what the endpoints are; RTK Query generates reducer state, middleware (lifecycle, polling, invalidation) and hooks.
- The cache lives **inside Redux** (`state.api.queries[...]`), so it's visible in DevTools and can be read with selectors.

### 4️⃣ Pitfalls & Performance
- Don't copy RTKQ results into another slice (duplicate truth); derive with selectors or `selectFromResult`.
- RTK Query is **optional** in a Redux app: if you already use TanStack Query, don't add both for the same data.
- RTKQ caches responses **as returned** (not normalized): if multiple endpoints return the same entity and must stay consistent, use tags/invalidations or `updateQueryData` on each affected cache entry.

### 5️⃣ Interview POV

> [!question] Q: "Why use RTK Query instead of thunks + slices for data fetching?"
> **Ideal:** Fetching is **server state** with recurring concerns (loading/error flags, caching, dedupe, invalidation, polling, optimistic updates). RTKQ solves these declaratively with tag-based cache invalidation, generated hooks and lifecycle middleware, removing hand-written slices and effects and keeping data in the Redux store for DevTools.

---

## 5.2 `createApi` and `fetchBaseQuery`

### 1️⃣ Core Theory

`createApi` takes a **config** and returns a bundle:

| Output | Purpose |
|---|---|
| `api.reducer` + `api.reducerPath` | Cache state slice (`state[reducerPath]`) |
| `api.middleware` | Cache lifecycle, polling, invalidation, subscription tracking (**required**) |
| `api.endpoints.*` | Per-endpoint `.select()`, `.initiate()`, matchers (`matchFulfilled`...) |
| Hooks (from `@reduxjs/toolkit/query/react`) | `useXQuery`, `useXMutation`, `useLazyXQuery` |
| `api.util` | `updateQueryData`, `upsertQueryData`, `invalidateTags`, `prefetch`, `resetApiState` |
| `api.injectEndpoints` / `enhanceEndpoints` | Code-split endpoints / add tags/behaviors |

**`baseQuery`** is a function `(args, api, extraOptions) => Promise<{ data } | { error }>` that performs the actual request. **`fetchBaseQuery`** is the built-in `fetch` wrapper.

**`fetchBaseQuery` options:**

| Option | Use |
|---|---|
| `baseUrl` | Prefix for relative URLs |
| `prepareHeaders(headers, { getState, endpoint, type, forced })` | Set auth headers from state |
| `credentials` | `"include"` for cookies |
| `timeout` | ms before `TIMEOUT_ERROR` |
| `paramsSerializer` | Custom query-string encoding |
| `responseHandler` | `"json"` (default), `"text"`, or a function |
| `validateStatus` | Which statuses count as success |
| `fetchFn` | Custom fetch (tests/SSR polyfills) |

**Request shapes** an endpoint's `query` can return: a **string** (`"/posts/1"`) or an object `{ url, method, body, params, headers, responseHandler, validateStatus }`.

**Error shape** (`error` from hooks): `{ status: number, data }` for HTTP errors, or `{ status: "FETCH_ERROR" | "PARSING_ERROR" | "TIMEOUT_ERROR" | "CUSTOM_ERROR", error: string }`.

### 2️⃣ Code

```js
// api/apiSlice.js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  reducerPath: "api",                                            // key in store; default "api"
  baseQuery: fetchBaseQuery({
    baseUrl: "/api",
    credentials: "include",
    timeout: 10_000,
    prepareHeaders: (headers, { getState }) => {
      const token = getState().auth.token;
      if (token) headers.set("authorization", `Bearer ${token}`);
      return headers;                                             // must return headers
    },
  }),
  tagTypes: ["Post", "User"],
  keepUnusedDataFor: 60,                                         // seconds; default 60
  refetchOnFocus: true,                                          // needs setupListeners(store.dispatch)
  refetchOnReconnect: true,
  endpoints: () => ({}),                                         // start empty; inject per feature (see §5.7)
});
```

```js
// store.js
import { configureStore } from "@reduxjs/toolkit";
import { setupListeners } from "@reduxjs/toolkit/query";
import { api } from "./api/apiSlice";

export const store = configureStore({
  reducer: { [api.reducerPath]: api.reducer },
  middleware: (gdm) => gdm().concat(api.middleware),
});
setupListeners(store.dispatch);        // enables refetchOnFocus / refetchOnReconnect
```

#### Custom `baseQuery` (e.g., Axios) and error normalization

```js
import axios from "axios";

export const axiosBaseQuery = ({ baseUrl } = { baseUrl: "" }) =>
  async ({ url, method = "GET", data, params, headers }, { signal }) => {
    try {
      const res = await axios({ url: baseUrl + url, method, data, params, headers, signal });
      return { data: res.data };
    } catch (err) {
      return { error: { status: err.response?.status ?? "FETCH_ERROR", data: err.response?.data ?? err.message } };
    }
  };

// createApi({ baseQuery: axiosBaseQuery({ baseUrl: "/api" }), endpoints: (b) => ({
//   getPost: b.query({ query: (id) => ({ url: `/posts/${id}` }) }) }) });
```

#### Wrapping `baseQuery` (retry + global handling)

```js
import { retry } from "@reduxjs/toolkit/query/react";
const baseQueryWithRetry = retry(fetchBaseQuery({ baseUrl: "/api" }), { maxRetries: 3 });   // exponential backoff

const baseQueryWithLogout = async (args, api, extra) => {
  const result = await baseQueryWithRetry(args, api, extra);
  if (result.error?.status === 401) api.dispatch(loggedOut());
  return result;
};
```

### 3️⃣ Walkthrough
- **`reducerPath`** decides where RTKQ stores cache in the Redux tree; use `[api.reducerPath]` in `configureStore` to stay in sync.
- **`prepareHeaders`** runs **before every request** with access to Redux state: the idiomatic way to attach tokens.
- **`tagTypes`** declares valid tag names (type safety + clarity).
- **`api.middleware`** is mandatory: without it caching lifecycle, polling and invalidation silently fail.
- **`setupListeners`** subscribes to window focus/online events and dispatches actions that trigger refetch.
- **Custom baseQuery:** any async function returning `{data}` or `{error}` works; this lets you use Axios, GraphQL clients or Firebase while keeping RTKQ's cache logic.
- **Wrapping baseQuery** composes cross-cutting concerns (retry, auth refresh, global 401 handling) in one place.

### 4️⃣ Pitfalls & Performance
- Missing `api.middleware` or wrong `reducerPath` key → cache not working/warnings.
- `prepareHeaders` must **return** the `headers` object (RTK 2.x).
- Putting `tokens` in query args instead of `prepareHeaders` fragments the cache (token becomes part of cache key).
- Multiple `createApi` instances for the same backend duplicate middleware/cache; prefer **one API per base URL** and `injectEndpoints`.
- Large `keepUnusedDataFor` retains data in memory; tune per endpoint.

### 5️⃣ Interview POV

> [!question] Q1: "What does `createApi` return and what must you add to the store?"
> **Ideal:** A reducer (cache), middleware, hooks, endpoint helpers and `util`. You must add `api.reducer` under `api.reducerPath` and `api.middleware` to `configureStore`, and call `setupListeners` for focus/reconnect refetching.

> [!question] Q2: "What is `baseQuery` and how would you customize it?"
> **Ideal:** The function that executes requests, returning `{data}` or `{error}`. Use `fetchBaseQuery` with `prepareHeaders` for auth, wrap it for retry/reauth/global errors, or write a custom one (Axios/GraphQL).

---

## 5.3 Endpoints: Queries (GET) vs Mutations (POST/PUT/PATCH/DELETE)

### 1️⃣ Core Theory

| | **Query** (`builder.query`) | **Mutation** (`builder.mutation`) |
|---|---|---|
| Purpose | **Read** data | **Write** (create/update/delete) |
| Cached? | ✅ by `endpoint + args` | ❌ (results aren't cached; effect is on other caches) |
| Runs | Automatically when the hook mounts/args change | **Only when you call the trigger function** |
| Hook | `useGetXQuery(arg, options)` | `const [trigger, result] = useXMutation()` |
| Tags | `providesTags` | `invalidatesTags` |
| Typical HTTP | GET | POST / PUT / PATCH / DELETE |

**Query hook variants:** `useQuery` (auto), `useLazyQuery` (manual trigger), `useQuerySubscription` / `useQueryState` (split subscribe/read).

**Special tools:**
- `skip: true` or `skipToken` → don't run until args are ready.
- `transformResponse` / `transformErrorResponse` → reshape before caching/returning.
- `queryFn` → replace HTTP with **custom async logic** (non-HTTP sources, combining multiple requests).
- `query` arg design: **one argument** (use an object for several); args are **serialized** to form the cache key.

### 2️⃣ Code

```js
// api/postsApi.js
import { api } from "./apiSlice";
import { skipToken } from "@reduxjs/toolkit/query";

export const postsApi = api.injectEndpoints({
  endpoints: (b) => ({

    // --- QUERIES ---
    getPosts: b.query({
      query: ({ page = 1, limit = 10, q = "" } = {}) => ({ url: "/posts", params: { page, limit, q } }),   // GET /posts?page=1&limit=10&q=
      transformResponse: (res) => res.items,                                  // cache only the array
      transformErrorResponse: (res) => ({ status: res.status, message: res.data?.message ?? "Failed" }),
      providesTags: (result = []) => [...result.map(({ id }) => ({ type: "Post", id })), { type: "Post", id: "LIST" }],
    }),

    getPost: b.query({
      query: (id) => `/posts/${id}`,
      providesTags: (_r, _e, id) => [{ type: "Post", id }],
    }),

    // queryFn: combine two requests into one cache entry
    getPostWithAuthor: b.query({
      async queryFn(id, _api, _extra, fetchWithBQ) {
        const post = await fetchWithBQ(`/posts/${id}`);
        if (post.error) return { error: post.error };
        const author = await fetchWithBQ(`/users/${post.data.authorId}`);
        return author.error ? { error: author.error } : { data: { ...post.data, author: author.data } };
      },
      providesTags: (_r, _e, id) => [{ type: "Post", id }],
    }),

    // --- MUTATIONS ---
    addPost: b.mutation({
      query: (body) => ({ url: "/posts", method: "POST", body }),
      invalidatesTags: [{ type: "Post", id: "LIST" }],
    }),
    updatePost: b.mutation({
      query: ({ id, ...patch }) => ({ url: `/posts/${id}`, method: "PATCH", body: patch }),
      invalidatesTags: (_r, _e, { id }) => [{ type: "Post", id }],
    }),
    deletePost: b.mutation({
      query: (id) => ({ url: `/posts/${id}`, method: "DELETE" }),
      invalidatesTags: (_r, _e, id) => [{ type: "Post", id }, { type: "Post", id: "LIST" }],
    }),
  }),
});

export const {
  useGetPostsQuery, useGetPostQuery, useLazyGetPostsQuery, useGetPostWithAuthorQuery,
  useAddPostMutation, useUpdatePostMutation, useDeletePostMutation,
} = postsApi;
```

```jsx
// Components
function PostDetail({ id }) {
  const { data: post, isLoading, isError, error } = useGetPostQuery(id ?? skipToken);   // skip until id exists
  if (isLoading) return <Spinner />;
  if (isError) return <p role="alert">{error.message ?? "Error"}</p>;
  return <article>{post.title}</article>;
}

function NewPostForm() {
  const [addPost, { isLoading, error, reset }] = useAddPostMutation();
  async function onSubmit(e) {
    e.preventDefault();
    const form = new FormData(e.currentTarget);
    try {
      const created = await addPost({ title: form.get("title"), body: form.get("body") }).unwrap();   // throws on error
      toast.success(`Created #${created.id}`);
      e.currentTarget.reset();
    } catch (err) {
      toast.error(err.data?.message ?? "Could not create post");
    }
  }
  return <form onSubmit={onSubmit}>{/* fields */}<button disabled={isLoading}>Create</button></form>;
}

function Search() {
  const [trigger, { data, isFetching }] = useLazyGetPostsQuery();                       // manual (e.g., on submit)
  return <button onClick={() => trigger({ q: "redux" }, /* preferCacheValue */ true)}>Search</button>;
}
```

### 3️⃣ Walkthrough
- **`query`** returns request config; `params` are serialized into the URL; the **args object is the cache key** (so `{page:1}` and `{page:2}` are separate entries).
- **`transformResponse`** shapes the cached value; `transformErrorResponse` normalizes error objects for UI.
- **`queryFn`** replaces HTTP: here it calls `fetchWithBQ` twice to build one combined cache entry (and propagates errors manually).
- **Mutations** return a trigger that returns a promise; `.unwrap()` turns it into a throwing promise so you can `try/catch` and use the payload.
- **`skipToken`** is the type-safe way to say "don't run this query yet".
- **`useLazyQuery`** gives you a manual trigger, with `preferCacheValue = true` to reuse fresh cache.
- **Tags** connect mutations to queries (details next).

### 4️⃣ Pitfalls & Performance
- Passing **multiple positional args**: the hook accepts **one** arg; use an object.
- **Unstable arg objects** (new object every render) are fine (RTKQ serializes args) but avoid including volatile fields (timestamps, tokens).
- Not calling `.unwrap()` means `await trigger()` never throws; check `result.error` or use `unwrap`.
- `transformResponse` that drops fields you later need for optimistic updates → keep needed shape.
- Putting **mutation results** into slices duplicates data; prefer invalidation/`updateQueryData`.
- Forgetting `skip`/`skipToken` fires requests with `undefined` args.

### 5️⃣ Interview POV

> [!question] Q1: "Queries vs mutations in RTK Query?"
> **Ideal:** Queries read data, are cached by endpoint+args, run automatically and `providesTags`; mutations write, run only when triggered, aren't cached and `invalidatesTags` to refetch affected queries. Hooks: `useXQuery` vs `[trigger, result] = useXMutation()`.

> [!question] Q2: "When would you use `queryFn`?"
> **Ideal:** For non-HTTP data sources (Firebase, local DB) or composing multiple requests into one cache entry using `fetchWithBQ`.

> [!question] Q3: "What does `.unwrap()` do on a mutation trigger?"
> **Ideal:** Converts the returned promise to resolve with `data` or **throw** the error, enabling `try/catch` and direct use of the payload.

---

## 5.4 Cache Management, Automated Re-fetching & Cache Tags

### 1️⃣ Core Theory

#### How the cache works
- **Cache key** = endpoint name + serialized args. Each key has **one cache entry** in `state.api.queries`.
- **Subscriptions:** every mounted hook subscribes to its entry. Entry data is shared; **requests are deduplicated**.
- **Lifetime:** when the **last subscriber unmounts**, the entry stays for `keepUnusedDataFor` seconds (default **60**), then is removed. Returning within that window shows cached data instantly.
- **Freshness:** data is not "stale" by time alone; refetching is triggered by **events** (mount with `refetchOnMountOrArgChange`, focus, reconnect, polling, tag invalidation, manual `refetch()`).

```js
// What the cache looks like in DevTools (simplified)
state.api = {
  queries: {
    'getPosts({"limit":10,"page":1})': {
      status: "fulfilled", endpointName: "getPosts", requestId: "...", data: [ /* ... */ ],
      startedTimeStamp: 1730000000000, fulfilledTimeStamp: 1730000000123,
    },
    'getPost("p1")': { status: "pending", /* ... */ },
  },
  mutations: { /* in-flight mutation records */ },
  provided: { /* tag → cache keys index: { Post: { p1: ['getPost("p1")'], LIST: [...] } } */ },
  subscriptions: { /* cacheKey → subscriber ids */ },
}
```

#### Automated re-fetching options

| Mechanism | Option | When |
|---|---|---|
| On mount / arg change | `refetchOnMountOrArgChange: true \| seconds` | Force refetch if cache exists (or if older than N seconds) |
| Window focus | `refetchOnFocus: true` (+ `setupListeners`) | User returns to the tab |
| Network reconnect | `refetchOnReconnect: true` (+ `setupListeners`) | Back online |
| Polling | `pollingInterval: ms` | Live-ish dashboards |
| Tag invalidation | `invalidatesTags` | After mutations |
| Manual | `refetch()` / `api.util.invalidateTags([...])` | User-driven |
| Force by args | `forceRefetch` (+ `serializeQueryArgs`/`merge` for infinite scroll) | Custom caching strategies |

#### Cache tags: the invalidation system
- **Queries `providesTags`** → "this cache entry contains data belonging to these tags".
- **Mutations `invalidatesTags`** → "after I succeed, any cache entry providing these tags is stale".
- RTKQ refetches **only invalidated queries that currently have subscribers**; unsubscribed entries are removed/marked so they refetch next time.
- In RTK 2.x, invalidation is **delayed** by default until all in-flight queries/mutations settle (`invalidationBehavior: "delayed"`), avoiding refetch storms.

```mermaid
sequenceDiagram
    participant UI
    participant M as updatePost mutation
    participant C as Cache (provided tags index)
    participant S as Server
    UI->>M: trigger({ id: "p1", title })
    M->>S: PATCH /posts/p1
    S-->>M: 200 OK
    M->>C: invalidatesTags [{Post, p1}]
    C->>C: find entries providing {Post, p1} → getPost("p1"), getPosts(page 1)
    C->>S: refetch those (only subscribed ones)
    S-->>C: fresh data
    C-->>UI: components re-render with new data
```

#### Tag granularity patterns

| Pattern | `providesTags` | `invalidatesTags` | Effect |
|---|---|---|---|
| Coarse | `["Post"]` | `["Post"]` | Any post mutation refetches **all** post queries (simple, can over-fetch) |
| Entity + list (recommended) | `[{type:"Post", id}, {type:"Post", id:"LIST"}]` | create → `LIST`; update → `{Post,id}`; delete → both | Precise refetching |
| Per-parent | `{type:"Comment", id:"post-"+postId}` | add comment → that tag | Refetch only that post's comments |

### 2️⃣ Code

```js
export const commentsApi = api.injectEndpoints({
  endpoints: (b) => ({
    getComments: b.query({
      query: (postId) => `/posts/${postId}/comments`,
      providesTags: (result = [], _e, postId) => [
        ...result.map(({ id }) => ({ type: "Comment", id })),
        { type: "Comment", id: `POST-${postId}` },                   // per-parent list tag
      ],
      keepUnusedDataFor: 300,                                        // per-endpoint override
    }),
    addComment: b.mutation({
      query: ({ postId, text }) => ({ url: `/posts/${postId}/comments`, method: "POST", body: { text } }),
      invalidatesTags: (_r, _e, { postId }) => [{ type: "Comment", id: `POST-${postId}` }],
    }),
  }),
});
```

```jsx
// Hook-level freshness controls
const { data, refetch, isFetching } = useGetCommentsQuery(postId, {
  refetchOnMountOrArgChange: 30,      // refetch on mount if cached data is older than 30s
  refetchOnFocus: true,
  pollingInterval: 15_000,            // poll every 15s while subscribed
  skip: !postId,
});

// Manual cache operations
dispatch(api.util.invalidateTags([{ type: "Comment", id: "LIST" }]));   // mark stale
dispatch(api.util.resetApiState());                                      // clear EVERYTHING (e.g., on logout/profile switch)
dispatch(api.util.prefetch("getPost", "p1", { force: false }));          // warm cache on hover
dispatch(postsApi.util.updateQueryData("getPost", "p1", (draft) => { draft.title = "Edited"; }));  // manual patch
dispatch(postsApi.util.upsertQueryData("getPost", "p9", fullPostObject));                          // write entry directly
```

### 3️⃣ Walkthrough
- **Per-parent tag** (`POST-${postId}`) keeps invalidation tight: adding a comment to post 5 refetches only post 5's comments, not every comment query.
- **`keepUnusedDataFor`** can be overridden per endpoint (long for rarely changing data, short for volatile data).
- **`refetchOnMountOrArgChange: 30`** allows instant cached render **and** a background refresh if it's older than 30 s (`isFetching` true, `isLoading` false).
- **`pollingInterval`** only runs while at least one component is subscribed and the tab is active (when combined with focus options).
- **`util` methods** let you mutate/refresh/prefetch cache programmatically (optimistic updates in §5.6, prefetch-on-hover for perceived speed).
- **`resetApiState`** is essential on logout/profile switch to avoid showing the previous user's cached data.

### 4️⃣ Pitfalls & Performance
- **Over-broad tags** cause refetch storms; **under-specified tags** leave stale UI. Prefer entity + LIST (+ per-parent) tags.
- Forgetting to **invalidate related lists** after delete → ghost rows.
- `refetchOnFocus` everywhere can hammer APIs: enable selectively.
- Polling plus focus plus tags can stack: monitor network tab.
- **Cache identity:** different but equivalent args (`{a:1,b:2}` vs `{b:2,a:1}`) serialize consistently (keys sorted), but `undefined` vs missing keys may differ: normalize args.
- Security/privacy: `resetApiState` on logout; don't cache sensitive data longer than necessary.
- Infinite scroll needs `serializeQueryArgs` + `merge` + `forceRefetch` or separate cache entries per page (see §5.7).

### 5️⃣ Interview POV

> [!question] Q1: "Explain RTK Query's cache tags."
> **Ideal:** Queries declare `providesTags` (what data they contain); mutations declare `invalidatesTags`. When a mutation succeeds, RTKQ finds cache entries providing those tags and refetches those with active subscribers. Use entity-level + LIST tags for precision.

> [!question] Q2: "How long does RTK Query keep cached data and how do you control freshness?"
> **Ideal:** Data remains while subscribed; after the last unsubscribe it is kept `keepUnusedDataFor` seconds (default 60), globally or per endpoint. Freshness is event-driven: `refetchOnMountOrArgChange`, `refetchOnFocus`, `refetchOnReconnect`, polling, tag invalidation, manual refetch.

> [!question] Q3: "`isLoading` vs `isFetching`?"
> **Ideal:** `isLoading`: first fetch with no data yet. `isFetching`: any in-flight request including background refetches (data may be present).

> [!question] Q4: "How do you avoid showing user A's data to user B after logout?"
> **Ideal:** Dispatch `api.util.resetApiState()` (and reset slices) on logout/profile switch; also ensure auth is not part of cache keys incorrectly.

---

## 5.5 Hook Result Flags and Render Patterns

| Flag | Meaning |
|---|---|
| `isUninitialized` | Query hasn't started (e.g., `skip`) |
| `isLoading` | First load, **no data yet** |
| `isFetching` | **Any** request in flight (including refetch) |
| `isSuccess` | Has data from a successful request |
| `isError` / `error` | Last request failed; `error` has the shape from §5.2 |
| `data` | Latest returned data (**kept** while refetching/argument changes) |
| `currentData` | Data for the **current args only** (undefined while new args load) |
| `status` | `"uninitialized" \| "pending" \| "fulfilled" \| "rejected"` |
| `refetch()` | Force refetch |
| Mutation: `isLoading, isSuccess, isError, data, error, reset, originalArgs` | Per-trigger state |

```jsx
function Posts({ page }) {
  const { data, currentData, isLoading, isFetching, isError, error, refetch } = useGetPostsQuery({ page });

  if (isLoading) return <Skeleton />;                                     // very first load
  if (isError) return <ErrorPanel error={error} onRetry={refetch} />;

  return (
    <div aria-busy={isFetching}>
      {isFetching && <TopBarSpinner />}                                    {/* background refresh over stale data */}
      <PostList posts={data} dimmed={data !== currentData} />              {/* page change: show previous page dimmed */}
    </div>
  );
}
```
**Rule of thumb:** spinner replaces content on `isLoading`; a subtle indicator on `isFetching`; use `currentData` when showing *wrong* data (previous args) would be misleading.

## 5.6 Complete Example: Posts API With Optimistic Updates

### Code: full API slice

```js
// api/apiSlice.js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  reducerPath: "api",                                           // where it lives in state: state.api
  baseQuery: fetchBaseQuery({
    baseUrl: "/api",
    prepareHeaders: (headers, { getState }) => {
      const token = getState().auth.token;
      if (token) headers.set("authorization", `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ["Post", "User"],                                   // declare tags up front
  keepUnusedDataFor: 60,
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: ({ page = 1, limit = 10 } = {}) => `/posts?page=${page}&limit=${limit}`,
      transformResponse: (response) => response.items,          // reshape before caching
      providesTags: (result = []) => [
        ...result.map(({ id }) => ({ type: "Post", id })),      // one tag per entity
        { type: "Post", id: "LIST" },                           // a tag for "the list itself"
      ],
    }),

    getPost: builder.query({
      query: (id) => `/posts/${id}`,
      providesTags: (_res, _err, id) => [{ type: "Post", id }],
    }),

    addPost: builder.mutation({
      query: (body) => ({ url: "/posts", method: "POST", body }),
      invalidatesTags: [{ type: "Post", id: "LIST" }],          // refetch lists
    }),

    updatePost: builder.mutation({
      query: ({ id, ...patch }) => ({ url: `/posts/${id}`, method: "PATCH", body: patch }),
      invalidatesTags: (_res, _err, { id }) => [{ type: "Post", id }],  // refetch only that post (and lists providing it)

      // Optimistic update with rollback
      async onQueryStarted({ id, ...patch }, { dispatch, queryFulfilled }) {
        const patchResult = dispatch(
          api.util.updateQueryData("getPost", id, (draft) => { Object.assign(draft, patch); }) // Immer draft of cached data
        );
        try { await queryFulfilled; }
        catch { patchResult.undo(); }                            // rollback on failure
      },
    }),

    deletePost: builder.mutation({
      query: (id) => ({ url: `/posts/${id}`, method: "DELETE" }),
      invalidatesTags: (_r, _e, id) => [{ type: "Post", id }, { type: "Post", id: "LIST" }],
    }),
  }),
});

export const {
  useGetPostsQuery, useGetPostQuery, useAddPostMutation, useUpdatePostMutation, useDeletePostMutation,
  useLazyGetPostsQuery,
} = api;
```

```js
// app/store.js
import { configureStore } from "@reduxjs/toolkit";
import { setupListeners } from "@reduxjs/toolkit/query";
import { api } from "../api/apiSlice";

export const store = configureStore({
  reducer: { [api.reducerPath]: api.reducer, /* other slices */ },
  middleware: (getDefault) => getDefault().concat(api.middleware),   // REQUIRED: cache lifecycle, polling, invalidation
});
setupListeners(store.dispatch);   // enables refetchOnFocus / refetchOnReconnect
```

```jsx
// Usage
function Posts() {
  const { data: posts = [], isLoading, isFetching, isError, error, refetch } = useGetPostsQuery(
    { page: 1 },
    { pollingInterval: 0, refetchOnFocus: true, refetchOnReconnect: true, skip: false }
  );
  const [addPost, { isLoading: isAdding }] = useAddPostMutation();

  if (isLoading) return <Skeleton />;                 // first load (no data yet)
  if (isError) return <p role="alert">{error.status ?? "Error"}</p>;

  return (
    <>
      {isFetching && <TopSpinner />}                  {/* background refetch while showing stale data */}
      <button disabled={isAdding} onClick={() => addPost({ title: "Hello", body: "..." })}>New</button>
      {posts.map((p) => <PostRow key={p.id} id={p.id} />)}
    </>
  );
}

function PostRow({ id }) {
  // selectFromResult → re-render this row only when ITS post changes
  const { post } = useGetPostsQuery({ page: 1 }, {
    selectFromResult: ({ data }) => ({ post: data?.find((p) => p.id === id) }),
  });
  return <article>{post?.title}</article>;
}
```

### Walkthrough: RTK Query
- **`createApi`** produces: a **reducer** (cache state), **middleware** (cache lifecycle/polling/invalidation), **hooks**, and **`util`** (manual cache ops).
- **`fetchBaseQuery`**: thin `fetch` wrapper (JSON parsing, headers, errors as `{status, data}`); `prepareHeaders` injects auth from Redux state.
- **`builder.query`**: define how to fetch (`query` returns URL or request config). Cache key = **endpoint name + serialized args** → same args across components share one cache entry and **one request (dedupe)**.
- **`providesTags` / `invalidatesTags`:** the relational layer. A mutation invalidating `{type:"Post", id:"LIST"}` marks list queries as stale and **refetches those with active subscribers**.
- **`transformResponse`:** normalize/shape server payload before caching.
- **`isLoading` vs `isFetching`:** `isLoading` = first load with no data; `isFetching` = any in-flight request (including background refetch). Use `isFetching` for spinners over existing data.
- **`onQueryStarted`:** lifecycle hook for **optimistic updates**: apply patch immediately with `updateQueryData` (Immer), await server, `patchResult.undo()` on error.
- **`selectFromResult`:** subscribe to a *slice* of the query result to minimize re-renders.
- **`skip`**, **`pollingInterval`**, **`refetchOnFocus/Reconnect`**, **`refetchOnMountOrArgChange`**: control freshness.
- **`setupListeners`:** wires window focus/online events to refetch.

## 5.7 Advanced RTK Query: Reauth, Code Splitting, Prefetch, Streaming, Infinite Scroll

```js
// 1) Auth refresh with a wrapped baseQuery
import { fetchBaseQuery } from "@reduxjs/toolkit/query";
import { Mutex } from "async-mutex";

const mutex = new Mutex();
const rawBaseQuery = fetchBaseQuery({ baseUrl: "/api", credentials: "include" });

export const baseQueryWithReauth = async (args, api, extra) => {
  await mutex.waitForUnlock();                              // wait if a refresh is in progress
  let result = await rawBaseQuery(args, api, extra);
  if (result.error?.status === 401) {
    if (!mutex.isLocked()) {
      const release = await mutex.acquire();                // only ONE refresh at a time
      try {
        const refresh = await rawBaseQuery({ url: "/auth/refresh", method: "POST" }, api, extra);
        if (refresh.data) {
          api.dispatch(tokenReceived(refresh.data.token));
          result = await rawBaseQuery(args, api, extra);    // retry original
        } else {
          api.dispatch(loggedOut());
        }
      } finally { release(); }
    } else {
      await mutex.waitForUnlock();
      result = await rawBaseQuery(args, api, extra);
    }
  }
  return result;
};

// 2) Code-splitting endpoints
export const extendedApi = api.injectEndpoints({
  endpoints: (b) => ({ getStats: b.query({ query: () => "/stats" }) }),
  overrideExisting: false,
});

// 3) Prefetch on hover
const prefetchPost = api.usePrefetch("getPost");  // in component: onMouseEnter={() => prefetchPost(id)}

// 4) Streaming updates (websocket) with cache lifecycle
getMessages: builder.query({
  query: (room) => `/rooms/${room}/messages`,
  async onCacheEntryAdded(room, { updateCachedData, cacheDataLoaded, cacheEntryRemoved }) {
    const ws = new WebSocket(`wss://example.com/rooms/${room}`);
    try {
      await cacheDataLoaded;                                 // wait for initial fetch
      ws.onmessage = (e) => updateCachedData((draft) => { draft.push(JSON.parse(e.data)); });
    } catch {}
    await cacheEntryRemoved;                                 // component unsubscribed + cache expired
    ws.close();
  },
}),

// 5) Infinite scroll / pagination: merge pages
getFeed: builder.query({
  query: (page) => `/feed?page=${page}`,
  serializeQueryArgs: ({ endpointName }) => endpointName,    // one cache entry for all pages
  merge: (cache, incoming) => { cache.push(...incoming); },  // append (Immer)
  forceRefetch: ({ currentArg, previousArg }) => currentArg !== previousArg,
}),
```

## 5.8 Pitfalls and Performance (Async and RTK Query)
- **Forgetting `api.middleware`** → caching/polling/invalidation silently don't work.
- **Using thunks to re-implement RTK Query** → re-invent caching badly.
- **Tag mistakes:** not providing `id`-level tags → coarse invalidation → refetch storms. Provide **entity tags + LIST tag**.
- **Non-serializable errors/payloads** from thunks (class instances); always `rejectWithValue` with plain data.
- **StrictMode double effects** with thunks: use `condition`/`abort()` to avoid duplicate/wasted requests.
- **Over-subscribing:** each `useGetXQuery` call subscribes; unsubscribed entries clear after `keepUnusedDataFor`; tune per endpoint.
- **`isLoading` vs `isFetching` confusion** → flashing spinners.
- **Selecting entire query results** in rows → every row re-renders on any list change: use `selectFromResult` or an entity-adapter-backed pattern.
- **Race conditions:** RTK Query handles per-cache-key; thunks need `condition`/`requestId` checks (`action.meta.requestId`) for latest-wins semantics.
- **Don't store RTKQ results in another slice** (duplication); derive via selectors (`api.endpoints.getPosts.select(args)(state)`).

## 5.9 Chapter 5 Interview POV


> [!question] Q1: "How do you handle async logic in Redux? Why can't reducers do it?"
> **Ideal:** Reducers must be pure/synchronous. Async logic lives in **middleware**: thunks (imperative flows), RTK Query (server state), listener middleware (reactive side effects), or sagas/observables for complex orchestration. Thunk middleware lets you dispatch functions that receive `(dispatch, getState)`.

> [!question] Q2: "Explain `createAsyncThunk` lifecycle and error handling."
> **Ideal:** Dispatches `pending` → runs payload creator → `fulfilled` (payload = return) or `rejected` (error or `rejectWithValue` payload). The dispatched promise always resolves with the final action; use `.unwrap()` to get payload/throw. `condition` can skip; `signal`/`abort()` cancel; `meta.requestId` tracks the request.

> [!question] Q3: "Thunk vs RTK Query vs listener middleware vs saga?"
> **Ideal:** (Use §3.7 table.) Emphasize: RTK Query for server cache (dedupe, invalidation, lifecycle), thunks for imperative UI-triggered flows, listeners for reactive side effects/debounce, saga for rare complex workflows.

> [!question] Q4: "How does RTK Query cache and invalidate data?"
> **Ideal:** Cache key = endpoint + serialized args; entries ref-counted by subscribers and removed after `keepUnusedDataFor`. Queries `providesTags`; mutations `invalidatesTags`; invalidated tags trigger refetch of subscribed queries providing them. Requests deduped; `isLoading` vs `isFetching`; polling/refetch-on-focus options.

> [!question] Q5: "How would you implement optimistic updates?"
> **Ideal:** In RTKQ `onQueryStarted`: dispatch `api.util.updateQueryData` (Immer) immediately, await `queryFulfilled`, `patchResult.undo()` on failure (or invalidate to refetch). With thunks: handle `pending` to apply, `rejected` to rollback using stored snapshot keyed by `requestId`.

> [!question] Q6: "How do you handle token refresh with many concurrent 401s?"
> **Ideal:** Wrapped `baseQuery` with a **mutex** so only one refresh occurs; others wait then retry; on refresh failure dispatch logout. (See §5.7.)

> [!example] Q7 (Coding): "Create a thunk that fetches a user, and only if `user.isAdmin` fetches admin stats, with cancellation on unmount."
> ```js
> export const loadDashboard = createAsyncThunk("dash/load", async (userId, { dispatch, signal, rejectWithValue }) => {
>   const user = await fetch(`/api/users/${userId}`, { signal }).then((r) => r.json());
>   const stats = user.isAdmin ? await fetch("/api/admin/stats", { signal }).then((r) => r.json()) : null;
>   return { user, stats };
> });
> // component: useEffect(() => { const p = dispatch(loadDashboard(id)); return () => p.abort(); }, [id]);
> ```

> [!example] Q8 (Coding): "Debounced autosave without extra libs."
> → Listener middleware example (§3.6): `cancelActiveListeners()` + `await delay(500)`.


---

# Chapter 6 - FAANG Machine Coding and Execution

> [!info] Chapter goal
> Turn Redux knowledge into **timed-round performance**: design state for an **E-commerce cart**, **nested comments/threads** and a **live chat app**; test slices, thunks and connected components with **Jest + React Testing Library**; and use **Redux DevTools** for time-travel debugging and state inspection.

---

## 6.1 The Redux Machine-Coding Playbook

```mermaid
flowchart LR
    A["1 Clarify scope (3-5 min)"] --> B["2 Classify state + draw the shape (5-8 min)"]
    B --> C["3 Actions as events + reducers (10 min)"]
    C --> D["4 Selectors + UI wiring (15 min)"]
    D --> E["5 Async / edge cases (10 min)"]
    E --> F["6 Tests + trade-offs (5-10 min)"]
```

**Say this out loud in every round:**
1. **Clarify:** features, scale, real API vs mock, persistence, offline, a11y, TypeScript?
2. **Classify state:** server cache (RTK Query) · client domain (slices) · UI-local (`useState`) · URL (router) · ephemeral/high-frequency (refs/local).
3. **Draw the state shape** *(the highest-signal artifact)*: normalized entities `{ids, entities}`, relationships by id, status enums, no derived data.
4. **Name actions as events:** `itemAdded`, `commentReplied`, `messageReceived`.
5. **Selectors derive everything** (totals, counts, sorted lists) and are memoized.
6. **Components subscribe narrowly** (list → ids, row → entity by id).
7. **Edge cases:** optimistic updates + rollback, duplicates, ordering, deletion cascades, reconnection, double-submit, money as integers (cents).
8. **Test the pure parts** (reducers/selectors), then one integration test.

| Time (60 min) | Deliverable |
|---|---|
| 0-5 | Requirements, state classification, **state shape on screen** |
| 5-20 | Slice(s) with reducers + selectors, store wiring |
| 20-40 | Components subscribing correctly, core flows working |
| 40-52 | Async, optimistic updates, edge cases, persistence |
| 52-60 | Tests, trade-offs, extensions |

---

## 6.2 E-commerce Cart

### 1️⃣ Requirements
- Browse products (from API), add to cart, change quantity (min 1, max stock), remove.
- Coupon codes (validated by server), totals: subtotal, discount, tax, shipping, grand total.
- Persist cart across reloads; clear on logout/order success.
- Header badge shows item count; product cards show quantity in cart.
- Handle price/stock changes after items were added; prevent double checkout.

### 2️⃣ State design

```mermaid
graph TD
    Root["store"] --> API["api (RTK Query): products, coupons validation"]
    Root --> Cart["cart slice"]
    Cart --> Items["items: EntityState keyed by productId"]
    Cart --> Coupon["coupon: (code, type, value) or null"]
    Cart --> Status["checkoutStatus, couponStatus, error"]
    Root --> Auth["auth"]
```

```js
// Shape
state.cart = {
  ids: ["p1", "p7"],
  entities: {
    p1: { productId: "p1", name: "Keyboard", priceCents: 4999, qty: 2, maxQty: 5, unavailable: false },
    p7: { productId: "p7", name: "Mouse",    priceCents: 2500, qty: 1, maxQty: 10, unavailable: false },
  },
  coupon: { code: "SAVE10", type: "percent", value: 10 },     // or { type: "fixed", value: 500 } (cents)
  couponStatus: "idle", checkoutStatus: "idle", error: null,
}
```
**Design decisions (state them):**
- **Products live in RTK Query** (server cache); the cart stores a **snapshot** (`name`, `priceCents`) so the cart stays stable if the catalog refetches, and **reconcile** on price change (see below).
- **Money in integer cents** to avoid floating-point errors.
- **Normalized by `productId`** → O(1) qty updates and "is in cart?" lookups.
- **Totals are derived** by selectors, never stored.

### 3️⃣ Code

```js
// features/cart/cartSlice.js
import { createSlice, createEntityAdapter, createAsyncThunk, createSelector } from "@reduxjs/toolkit";
import { loggedOut } from "../auth/authActions";
import { productsApi } from "../../api/productsApi";

const cartAdapter = createEntityAdapter({ selectId: (i) => i.productId });

export const applyCoupon = createAsyncThunk("cart/applyCoupon", async (code, { rejectWithValue }) => {
  const res = await fetch(`/api/coupons/${encodeURIComponent(code)}`);
  if (!res.ok) return rejectWithValue("Invalid or expired coupon");
  return res.json();                                      // { code, type, value }
});

export const checkout = createAsyncThunk(
  "cart/checkout",
  async (_, { getState, rejectWithValue }) => {
    const { items, coupon } = selectCheckoutPayload(getState());          // read state at call time
    const res = await fetch("/api/checkout", {
      method: "POST",
      headers: { "Content-Type": "application/json", "Idempotency-Key": crypto.randomUUID() },
      body: JSON.stringify({ items, couponCode: coupon?.code ?? null }),
    });
    if (!res.ok) return rejectWithValue(await res.json());                // e.g. { code: "OUT_OF_STOCK", productId }
    return res.json();                                                    // order
  },
  {
    condition: (_, { getState }) => {                                     // block double-submit & empty carts
      const s = getState().cart;
      return s.checkoutStatus !== "loading" && s.ids.length > 0;
    },
  }
);

const initialState = cartAdapter.getInitialState({ coupon: null, couponStatus: "idle", checkoutStatus: "idle", error: null });

const cartSlice = createSlice({
  name: "cart",
  initialState,
  reducers: {
    itemAdded: {
      reducer(state, { payload: item }) {
        const existing = state.entities[item.productId];
        if (existing) existing.qty = Math.min(existing.qty + 1, existing.maxQty);   // clamp to stock
        else cartAdapter.addOne(state, item);
      },
      prepare: (product) => ({ payload: { productId: product.id, name: product.name, priceCents: product.priceCents, qty: 1, maxQty: product.stock, unavailable: false } }),
    },
    qtyChanged(state, { payload: { productId, qty } }) {
      const item = state.entities[productId];
      if (!item) return;
      if (qty <= 0) cartAdapter.removeOne(state, productId);
      else item.qty = Math.min(qty, item.maxQty);
    },
    itemRemoved: cartAdapter.removeOne,
    couponRemoved(state) { state.coupon = null; state.couponStatus = "idle"; },
    cartCleared: (state) => { cartAdapter.removeAll(state); state.coupon = null; },
  },
  extraReducers: (b) => {
    b.addCase(loggedOut, () => initialState)

     .addCase(applyCoupon.pending, (s) => { s.couponStatus = "loading"; s.error = null; })
     .addCase(applyCoupon.fulfilled, (s, { payload }) => { s.couponStatus = "succeeded"; s.coupon = payload; })
     .addCase(applyCoupon.rejected, (s, { payload }) => { s.couponStatus = "failed"; s.error = payload ?? "Coupon failed"; })

     .addCase(checkout.pending, (s) => { s.checkoutStatus = "loading"; s.error = null; })
     .addCase(checkout.fulfilled, () => ({ ...initialState, checkoutStatus: "succeeded" }))        // clear cart on success
     .addCase(checkout.rejected, (s, { payload, error }) => { s.checkoutStatus = "failed"; s.error = payload?.code ?? error.message; })

     // Reconcile with the catalog whenever products are (re)fetched
     .addMatcher(productsApi.endpoints.getProducts.matchFulfilled, (s, { payload: products }) => {
       const byId = Object.fromEntries(products.map((p) => [p.id, p]));
       for (const id of s.ids) {
         const item = s.entities[id], p = byId[id];
         if (!p || p.stock === 0) { item.unavailable = true; continue; }       // removed / out of stock
         item.unavailable = false;
         item.priceCents = p.priceCents;                                       // price changed → update snapshot
         item.maxQty = p.stock;
         item.qty = Math.min(item.qty, p.stock);
       }
     });
  },
});

export const { itemAdded, qtyChanged, itemRemoved, couponRemoved, cartCleared } = cartSlice.actions;
export default cartSlice.reducer;

// ---------- Selectors (all derived, all memoized) ----------
const { selectAll: selectCartItems, selectById: selectCartItemById } = cartAdapter.getSelectors((s) => s.cart);
export { selectCartItems };

export const selectQtyInCart = (s, productId) => s.cart.entities[productId]?.qty ?? 0;      // primitive → cheap
export const selectItemCount = createSelector([selectCartItems], (items) => items.reduce((n, i) => n + i.qty, 0));
export const selectSubtotalCents = createSelector([selectCartItems], (items) => items.reduce((t, i) => t + i.priceCents * i.qty, 0));
const selectCoupon = (s) => s.cart.coupon;

export const selectDiscountCents = createSelector([selectSubtotalCents, selectCoupon], (subtotal, c) => {
  if (!c) return 0;
  return c.type === "percent" ? Math.round((subtotal * c.value) / 100) : Math.min(c.value, subtotal);
});
const TAX_RATE = 0.08, FREE_SHIPPING_OVER = 5000, SHIPPING = 599;
export const selectSummary = createSelector([selectSubtotalCents, selectDiscountCents], (subtotal, discount) => {
  const taxable = subtotal - discount;
  const tax = Math.round(taxable * TAX_RATE);
  const shipping = taxable === 0 || taxable >= FREE_SHIPPING_OVER ? 0 : SHIPPING;
  return { subtotal, discount, tax, shipping, total: taxable + tax + shipping };
});
export const selectHasUnavailable = createSelector([selectCartItems], (items) => items.some((i) => i.unavailable));
export const selectCheckoutPayload = createSelector([selectCartItems, selectCoupon], (items, coupon) => ({
  items: items.map(({ productId, qty }) => ({ productId, qty })), coupon,
}));
```

```jsx
// UI wiring: each component subscribes narrowly
const fmt = (cents) => new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(cents / 100);

function CartBadge() {
  const count = useSelector(selectItemCount);                     // primitive; re-renders only when count changes
  return <button aria-label={`Cart, ${count} items`}>🛒 <span aria-live="polite">{count}</span></button>;
}

const ProductCard = React.memo(function ProductCard({ product }) {
  const qty = useSelector((s) => selectQtyInCart(s, product.id));  // only this card re-renders on its own qty change
  const dispatch = useDispatch();
  const soldOut = product.stock === 0 || qty >= product.stock;
  return (
    <article>
      <h3>{product.name}</h3><p>{fmt(product.priceCents)}</p>
      <button disabled={soldOut} onClick={() => dispatch(itemAdded(product))}>{qty ? `In cart (${qty})` : "Add to cart"}</button>
    </article>
  );
});

function CartDrawer() {
  const items = useSelector(selectCartItems);
  const summary = useSelector(selectSummary);
  const status = useSelector((s) => s.cart.checkoutStatus);
  const blocked = useSelector(selectHasUnavailable);
  const dispatch = useDispatch();
  return (
    <aside aria-label="Shopping cart">
      <ul>{items.map((i) => <CartLine key={i.productId} id={i.productId} />)}</ul>
      <dl>
        <dt>Subtotal</dt><dd>{fmt(summary.subtotal)}</dd>
        {summary.discount > 0 && (<><dt>Discount</dt><dd>-{fmt(summary.discount)}</dd></>)}
        <dt>Tax</dt><dd>{fmt(summary.tax)}</dd>
        <dt>Shipping</dt><dd>{summary.shipping ? fmt(summary.shipping) : "Free"}</dd>
        <dt>Total</dt><dd>{fmt(summary.total)}</dd>
      </dl>
      <button disabled={status === "loading" || blocked || items.length === 0} onClick={() => dispatch(checkout())}>
        {status === "loading" ? "Placing order…" : "Checkout"}
      </button>
    </aside>
  );
}

const CartLine = React.memo(function CartLine({ id }) {
  const item = useSelector((s) => s.cart.entities[id]);
  const dispatch = useDispatch();
  return (
    <li>
      {item.name} {item.unavailable && <em>(unavailable)</em>}
      <label>Qty <input type="number" min="1" max={item.maxQty} value={item.qty}
        onChange={(e) => dispatch(qtyChanged({ productId: id, qty: Number(e.target.value) }))} /></label>
      <button onClick={() => dispatch(itemRemoved(id))} aria-label={`Remove ${item.name}`}>✕</button>
    </li>
  );
});
```

```js
// Persistence (listener middleware, debounced) + hydration
const saved = JSON.parse(localStorage.getItem("cart") ?? "null");
configureStore({ reducer, preloadedState: saved ? { cart: saved } : undefined, middleware: (g) => g().prepend(listener.middleware).concat(api.middleware) });

listener.startListening({
  predicate: (_a, cur, prev) => cur.cart !== prev.cart,
  effect: async (_a, api) => { api.cancelActiveListeners(); await api.delay(300); localStorage.setItem("cart", JSON.stringify(api.getState().cart)); },
});
```

```js
// Tests (Jest): reducers + selectors are pure, so no store needed
import reducer, { itemAdded, qtyChanged, selectSummary } from "./cartSlice";
const product = { id: "p1", name: "Keyboard", priceCents: 5000, stock: 2 };

test("adding twice increments qty, clamped by stock", () => {
  let s = reducer(undefined, itemAdded(product));
  s = reducer(s, itemAdded(product)); s = reducer(s, itemAdded(product));
  expect(s.entities.p1.qty).toBe(2);
});
test("qty 0 removes the item", () => {
  let s = reducer(undefined, itemAdded(product));
  s = reducer(s, qtyChanged({ productId: "p1", qty: 0 }));
  expect(s.ids).toEqual([]);
});
test("summary: percent coupon, tax and free shipping threshold", () => {
  const state = { cart: { ids: ["p1"], entities: { p1: { productId: "p1", priceCents: 6000, qty: 1 } }, coupon: { type: "percent", value: 10 } } };
  expect(selectSummary(state)).toEqual({ subtotal: 6000, discount: 600, tax: 432, shipping: 0, total: 5832 });
});
```

### 4️⃣ Walkthrough
- **Snapshot + reconcile:** items keep their own `priceCents`; when the catalog refetches (`matchFulfilled`) we reconcile price/stock and flag `unavailable`: prevents silent price changes and impossible quantities.
- **`itemAdded.prepare`:** maps a product to a cart item, keeping the reducer pure and the action serializable.
- **Reducers clamp invariants** (`qty ≤ maxQty`, remove at 0): business rules live in reducers, easy to unit test.
- **Thunk `condition`:** blocks double-submit and empty checkout *before* `pending` is dispatched; an `Idempotency-Key` header makes retries safe on the server.
- **Selectors chain:** `selectSubtotalCents → selectDiscountCents → selectSummary`; each recomputes only if its inputs change, and returns stable references.
- **Subscriptions:** `CartBadge` selects a **number**; `ProductCard` selects **its own qty** (primitive); `CartLine` selects **its entity**: changing one line doesn't re-render others.
- **Persistence:** debounced listener writes only when `cart` slice reference changes; hydration via `preloadedState`.

### 5️⃣ Edge cases & trade-offs (mention these)
| Edge case | Handling |
|---|---|
| Price changed after add | Reconcile on catalog refetch; show "price updated" toast; re-validate on server at checkout |
| Out-of-stock / removed product | `unavailable` flag, block checkout until removed |
| Double click on Checkout | `condition` + disabled button + idempotency key |
| Coupon stacking/expiry | Server-validated; clear coupon on `loggedOut`; re-validate at checkout |
| Currency/rounding | Integer cents; `Math.round` once per line item/summary; document rounding policy |
| Multi-tab | `storage` event listener to rehydrate or accept last-write-wins |
| Logged-in cart | Server-side cart as source of truth with RTK Query + optimistic updates; local slice for guests |
| Persistence security | Don't persist PII/payment data |

> [!question] Interview follow-ups
> *"Server-side cart?"* → RTKQ endpoints `getCart`/`updateItem` with `onQueryStarted` optimistic patch; merge guest cart on login. *"Inventory race?"* → server authoritative; handle `409`; refetch product tags. *"Scale to 10k SKUs?"* → normalization already O(1); paginate products via RTKQ; cart stays small.

---

## 6.3 Nested Comments / Threads

### 1️⃣ Requirements
- Threaded comments of **arbitrary depth** under a post; reply, edit, delete, upvote, collapse.
- Load flat list from API; sort children (top/new); optimistic reply with rollback; "load more replies".
- Voting one comment must **not** re-render the whole thread.

### 2️⃣ State design

```mermaid
graph TD
    P["rootIdsByPost: ( p1: (c1, c4) )"] --> C1["c1 (childIds:(c2,c3))"]
    C1 --> C2["c2 (parentId:c1, childIds:(c5))"]
    C1 --> C3["c3 (parentId:c1, childIds:())"]
    C2 --> C5["c5 (parentId:c2)"]
    P --> C4["c4 (childIds:())"]
```

```js
state.comments = {
  ids: ["c1", "c2", ...],
  entities: {
    c1: { id: "c1", postId: "p1", parentId: null, authorId: "u1", text: "...", createdAt: 1730000000, votes: 3,
          deleted: false, status: "sent", childIds: ["c2", "c3"] },
    c2: { id: "c2", postId: "p1", parentId: "c1", ..., childIds: ["c5"] },
  },
  rootIdsByPost: { p1: ["c1", "c4"] },
  status: "idle",
}
// users live in a separate normalized users slice (authorId references)
```
**Decisions:** flat entity map (O(1) by id) + **`childIds`** for tree structure (O(1) children lookup, order preserved) + **`rootIdsByPost`**. `collapsed` is **ephemeral UI** → component-local `useState` (or a `Set` in a UI slice only if it must persist).

### 3️⃣ Code

```js
// features/comments/commentsSlice.js
import { createSlice, createEntityAdapter, createAsyncThunk, createSelector, nanoid } from "@reduxjs/toolkit";

const adapter = createEntityAdapter({ sortComparer: undefined });          // order is defined by childIds, not by adapter

export const postComment = createAsyncThunk(
  "comments/post",
  async ({ postId, parentId, text }, { rejectWithValue }) => {
    const res = await fetch(`/api/posts/${postId}/comments`, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ parentId, text }) });
    return res.ok ? res.json() : rejectWithValue("Could not post");
  }
);
// call with a client-generated tempId so reducers can track the optimistic comment:
export const postCommentWithTemp = (arg) => postComment({ ...arg, tempId: nanoid() });
```
> To keep `tempId` in `meta.arg`, we pass it as part of the argument; `pending` reads `action.meta.arg.tempId`.

```js
const initialState = adapter.getInitialState({ rootIdsByPost: {}, status: "idle" });

function collectDescendants(state, id) {                                    // iterative DFS: no recursion limit
  const out = [], stack = [...(state.entities[id]?.childIds ?? [])];
  while (stack.length) { const cur = stack.pop(); out.push(cur); stack.push(...(state.entities[cur]?.childIds ?? [])); }
  return out;
}

const slice = createSlice({
  name: "comments",
  initialState,
  reducers: {
    // Load a FLAT list from the API; derive childIds + roots
    commentsReceived(state, { payload: { postId, comments } }) {
      const withChildren = comments.map((c) => ({ ...c, childIds: [], status: "sent", deleted: !!c.deleted }));
      const byId = Object.fromEntries(withChildren.map((c) => [c.id, c]));
      const roots = [];
      for (const c of withChildren) (c.parentId ? byId[c.parentId]?.childIds : roots)?.push(c.id);   // orphan-safe
      adapter.upsertMany(state, withChildren);
      state.rootIdsByPost[postId] = roots;
      state.status = "succeeded";
    },

    commentVoted(state, { payload: { id, delta } }) { const c = state.entities[id]; if (c) c.votes += delta; },   // touches ONE entity
    commentEdited(state, { payload: { id, text } }) { const c = state.entities[id]; if (c && !c.deleted) c.text = text; },

    // Soft delete: keeps thread structure ("[deleted]")
    commentSoftDeleted(state, { payload: id }) { const c = state.entities[id]; if (c) { c.deleted = true; c.text = ""; } },

    // Hard delete with cascade (remove subtree) + unlink from parent/root
    commentCascadeRemoved(state, { payload: id }) {
      const c = state.entities[id]; if (!c) return;
      adapter.removeMany(state, [id, ...collectDescendants(state, id)]);
      const siblings = c.parentId ? state.entities[c.parentId]?.childIds : state.rootIdsByPost[c.postId];
      if (siblings) { const i = siblings.indexOf(id); if (i !== -1) siblings.splice(i, 1); }
    },
  },
  extraReducers: (b) => {
    b.addCase(postComment.pending, (state, { meta }) => {                   // OPTIMISTIC insert
      const { tempId, postId, parentId, text } = meta.arg;
      adapter.addOne(state, { id: tempId, postId, parentId: parentId ?? null, authorId: "me", text, createdAt: Date.now(), votes: 0, deleted: false, status: "sending", childIds: [] });
      (parentId ? state.entities[parentId]?.childIds : (state.rootIdsByPost[postId] ??= []))?.push(tempId);
    })
    .addCase(postComment.fulfilled, (state, { meta, payload: real }) => {   // swap temp → real id in place
      const { tempId, parentId, postId } = meta.arg;
      adapter.removeOne(state, tempId);
      adapter.addOne(state, { ...real, childIds: [], status: "sent", deleted: false });
      const list = parentId ? state.entities[parentId]?.childIds : state.rootIdsByPost[postId];
      const i = list?.indexOf(tempId); if (i != null && i !== -1) list[i] = real.id;
    })
    .addCase(postComment.rejected, (state, { meta }) => {                   // keep it visible, allow retry
      const c = state.entities[meta.arg.tempId]; if (c) c.status = "failed";
    });
  },
});

export const { commentsReceived, commentVoted, commentEdited, commentSoftDeleted, commentCascadeRemoved } = slice.actions;
export default slice.reducer;

// -------- selectors --------
export const { selectById: selectCommentById } = adapter.getSelectors((s) => s.comments);
export const selectRootIds = (s, postId) => s.comments.rootIdsByPost[postId] ?? EMPTY;
const EMPTY = [];                                                             // stable empty array (avoid new [] each call)
export const selectChildIds = (s, id) => s.comments.entities[id]?.childIds ?? EMPTY;

// Sorted children: selector FACTORY so each thread level can memoize independently
export const makeSelectSortedChildIds = () =>
  createSelector(
    [(s, id) => s.comments.entities[id]?.childIds ?? EMPTY, (s) => s.comments.entities, (_s, _id, sort) => sort],
    (childIds, entities, sort) =>
      sort === "top" ? [...childIds].sort((a, b) => entities[b].votes - entities[a].votes)
      : sort === "new" ? [...childIds].sort((a, b) => entities[b].createdAt - entities[a].createdAt)
      : childIds                                                              // "old": insertion order
  );

export const selectDescendantCount = (s, id) => {                            // cheap iterative count (memoize if hot)
  let n = 0; const stack = [...selectChildIds(s, id)];
  while (stack.length) { const cur = stack.pop(); n++; stack.push(...selectChildIds(s, cur)); }
  return n;
};
```

```jsx
// features/comments/CommentThread.jsx
const MAX_DEPTH = 6;

const CommentThread = React.memo(function CommentThread({ id, depth = 0, sort = "top" }) {
  const comment = useSelector((s) => selectCommentById(s, id));              // re-render only when THIS comment changes
  const selectSorted = useMemo(makeSelectSortedChildIds, []);                // per-instance memoized selector
  const childIds = useSelector((s) => selectSorted(s, id, sort));            // changes only when children list/votes (for "top") change
  const [collapsed, setCollapsed] = useState(false);                         // ephemeral UI → local state
  const [replying, setReplying] = useState(false);
  const dispatch = useDispatch();
  if (!comment) return null;

  return (
    <li style={{ marginLeft: Math.min(depth, MAX_DEPTH) * 16 }}>
      <article aria-label={`Comment by ${comment.authorId}`}>
        <p>{comment.deleted ? <em>[deleted]</em> : comment.text}</p>
        {comment.status === "sending" && <small>Sending…</small>}
        {comment.status === "failed" && <button onClick={() => dispatch(retry(comment))}>Retry</button>}
        <button aria-label="Upvote" onClick={() => dispatch(commentVoted({ id, delta: 1 }))}>▲ {comment.votes}</button>
        <button onClick={() => setReplying((r) => !r)}>Reply</button>
        {childIds.length > 0 && (
          <button aria-expanded={!collapsed} onClick={() => setCollapsed((c) => !c)}>
            {collapsed ? `Show ${childIds.length} replies` : "Hide replies"}
          </button>
        )}
      </article>

      {replying && <ReplyForm parentId={id} postId={comment.postId} onDone={() => setReplying(false)} />}

      {!collapsed && childIds.length > 0 && (
        depth >= MAX_DEPTH
          ? <a href={`/comments/${id}`}>Continue thread →</a>                   // depth cap
          : <ul style={{ listStyle: "none", padding: 0 }}>
              {childIds.map((cid) => <CommentThread key={cid} id={cid} depth={depth + 1} sort={sort} />)}
            </ul>
      )}
    </li>
  );
});

function ReplyForm({ parentId, postId, onDone }) {
  const [text, setText] = useState("");
  const dispatch = useDispatch();
  const submit = (e) => { e.preventDefault(); if (!text.trim()) return; dispatch(postCommentWithTemp({ postId, parentId, text: text.trim() })); onDone(); };
  return (<form onSubmit={submit}><label>Reply <input autoFocus value={text} onChange={(e) => setText(e.target.value)} /></label><button>Post</button></form>);
}

export function CommentSection({ postId }) {
  const rootIds = useSelector((s) => selectRootIds(s, postId));
  return <ul style={{ listStyle: "none", padding: 0 }}>{rootIds.map((id) => <CommentThread key={id} id={id} />)}</ul>;
}
```

```js
// Tests (Jest)
import reducer, { commentsReceived, commentVoted, commentCascadeRemoved, selectChildIds } from "./commentsSlice";
const flat = [
  { id: "c1", postId: "p1", parentId: null, text: "root", votes: 0, createdAt: 1 },
  { id: "c2", postId: "p1", parentId: "c1", text: "reply", votes: 0, createdAt: 2 },
  { id: "c3", postId: "p1", parentId: "c2", text: "nested", votes: 0, createdAt: 3 },
];
test("builds tree from flat list", () => {
  const s = reducer(undefined, commentsReceived({ postId: "p1", comments: flat }));
  expect(s.rootIdsByPost.p1).toEqual(["c1"]);
  expect(s.entities.c1.childIds).toEqual(["c2"]);
  expect(s.entities.c2.childIds).toEqual(["c3"]);
});
test("voting changes only that comment's reference", () => {
  const s1 = reducer(undefined, commentsReceived({ postId: "p1", comments: flat }));
  const s2 = reducer(s1, commentVoted({ id: "c3", delta: 1 }));
  expect(s2.entities.c1).toBe(s1.entities.c1);           // structural sharing → c1 not re-rendered
  expect(s2.entities.c3.votes).toBe(1);
});
test("cascade removal deletes descendants and unlinks from parent", () => {
  let s = reducer(undefined, commentsReceived({ postId: "p1", comments: flat }));
  s = reducer(s, commentCascadeRemoved("c2"));
  expect(s.ids).toEqual(["c1"]);
  expect(s.entities.c1.childIds).toEqual([]);
});
```

### 4️⃣ Walkthrough
- **Flat entities + `childIds`:** gives O(1) access to any comment *and* O(1) child traversal; a vote touches one entity, so `CommentThread` for other comments sees the **same reference** and skips rendering (the test asserts this identity).
- **`commentsReceived`:** one pass builds `childIds`/roots from `parentId` (orphans are skipped safely via optional chaining).
- **Optimistic reply:** `pending` inserts a temp comment (`status: "sending"`) and links it into the parent's `childIds`; `fulfilled` swaps the temp id for the real one **in place** (keeps order); `rejected` marks `failed` so the UI can offer **retry** instead of silently losing text.
- **Cascade delete:** iterative DFS collects descendants (safe for deep threads), removes them, then unlinks from parent/root list. **Soft delete** is the product-friendly alternative that preserves context.
- **Selector factory:** each `CommentThread` instance has its own memoized sorted-children selector, avoiding cache thrash from many different args.
- **Collapsed state is local** because it's ephemeral and per-view; moving it to Redux would cause store-wide notifications for a UI toggle.

### 5️⃣ Edge cases & trade-offs
| Edge case | Handling |
|---|---|
| Very deep threads | Depth cap + "Continue thread" route; iterative algorithms (no recursion overflow) |
| Thousands of comments | Lazy-load replies per parent (`loadMoreReplies` thunk/RTKQ), virtualize flattened visible rows |
| Orphaned replies | Skip or attach to a placeholder root |
| Sorting by votes while voting | Re-sort selector recomputes; consider freezing order during interaction |
| Editing/deleting someone else's comment | Authorization on server; UI checks are cosmetic |
| Real-time new replies | `upsertMany` + insert id into `childIds` if absent (idempotent by id) |
| Alternative design | Only `parentId` on entities + derive `childIds` via memoized selector (single source of truth, slower reads) |

> [!question] Interview follow-ups
> *"Why not nest replies inside parents?"* → duplication, deep updates, wide re-renders. *"Where does collapse state live?"* → local UI state unless persistence needed. *"RTK Query instead?"* → fetch with RTKQ, normalize via `transformResponse`/`onQueryStarted` into the comments slice, or use `updateQueryData` for optimistic edits when entities aren't shared across views.

## 6.4 Live Chat Application

### 1️⃣ Requirements
- Multiple rooms; message history per room; real-time incoming messages over **WebSocket**.
- **Optimistic send** (message appears instantly, shows sending → sent → failed with retry).
- Unread counts per room; typing indicators; connection status banner with **auto-reconnect**.
- No duplicates, correct ordering, resume after disconnect without losing messages.
- Smooth UI for thousands of messages (auto-scroll rules, virtualization).

### 2️⃣ State design

```mermaid
graph TD
    Root["store"] --> Conn["connection: (status, retries, lastSeenByRoom)"]
    Root --> Rooms["rooms: EntityState"]
    Root --> Msgs["messages: EntityState (all messages by id)"]
    Root --> Idx["messageIdsByRoom: ( roomId: (ids in order) )"]
    Root --> Eph["ephemeral: typingByRoom, presence"]
    Root --> UI["activeRoomId, unreadByRoom"]
```

```js
state.chat = {
  connection: { status: "disconnected" /* connecting | connected | reconnecting */, retries: 0 },
  activeRoomId: "r1",
  rooms:    { ids: ["r1","r2"], entities: { r1: { id: "r1", name: "general" } } },
  messages: { ids: [...], entities: {
    m1:        { id: "m1", roomId: "r1", authorId: "u2", text: "hi", createdAt: 1730000001, seq: 41, status: "sent" },
    "tmp-9x":  { id: "tmp-9x", clientId: "tmp-9x", roomId: "r1", authorId: "me", text: "hello", createdAt: 1730000050, status: "sending" },
  } },
  messageIdsByRoom: { r1: ["m1", "tmp-9x"] },
  lastSeqByRoom: { r1: 41 },                 // for resume-from-gap after reconnect
  unreadByRoom: { r2: 3 },
  typingByRoom: { r1: { u2: 1730000049000 } },   // userId → expiry timestamp (ephemeral)
}
```
**Decisions to state:**
- **Messages normalized** + **ordered id list per room** (append-mostly, O(1) append; room switch is just a different list).
- **`clientId` (temp) vs `id` (server)** for optimistic sends; **dedupe by id**; server echo **reconciles** the temp message.
- **`seq` per room** (server sequence number) → correct ordering and gap detection on reconnect.
- **Typing indicators are ephemeral**: store expiry timestamps and expire via a listener/timer; never persist.
- **Socket object is NOT in state** (non-serializable): it lives in middleware's closure.
- **High-frequency stuff** (scroll position, typing keystrokes) stays local/throttled.

### 3️⃣ Code

```js
// features/chat/chatSlice.js
import { createSlice, createEntityAdapter, createAction, createSelector, nanoid } from "@reduxjs/toolkit";

const messagesAdapter = createEntityAdapter();
const roomsAdapter = createEntityAdapter();

// Socket-related actions (plain, serializable): the middleware translates them to/from the wire
export const socketConnect = createAction("chat/socketConnect");
export const socketDisconnect = createAction("chat/socketDisconnect");
export const connectionChanged = createAction("chat/connectionChanged");           // payload: status
export const messageSendRequested = createAction("chat/messageSendRequested", (roomId, text) => ({
  payload: { roomId, text, clientId: `tmp-${nanoid()}`, createdAt: Date.now() },    // prepare: impure data created BEFORE dispatch
}));
export const serverMessageReceived = createAction("chat/serverMessageReceived");    // payload: message from server
export const messageAcked = createAction("chat/messageAcked");                      // payload: { clientId, message }
export const messageFailed = createAction("chat/messageFailed");                    // payload: clientId
export const typingReceived = createAction("chat/typingReceived");                  // payload: { roomId, userId, until }
export const typingExpired = createAction("chat/typingExpired");                    // payload: { roomId, userId }

const initialState = {
  connection: { status: "disconnected", retries: 0 },
  activeRoomId: null,
  rooms: roomsAdapter.getInitialState(),
  messages: messagesAdapter.getInitialState(),
  messageIdsByRoom: {}, lastSeqByRoom: {}, unreadByRoom: {}, typingByRoom: {},
};

function insertIntoRoom(state, msg) {
  const list = (state.messageIdsByRoom[msg.roomId] ??= []);
  if (list.includes(msg.id)) return;                                  // dedupe (O(n) ok; use Set/Map for huge lists)
  // keep ordered by seq when present, else by createdAt (append fast-path)
  const last = state.messages.entities[list[list.length - 1]];
  if (!last || (msg.seq ?? msg.createdAt) >= (last.seq ?? last.createdAt)) list.push(msg.id);
  else { const i = list.findIndex((id) => (state.messages.entities[id].seq ?? state.messages.entities[id].createdAt) > (msg.seq ?? msg.createdAt)); list.splice(i, 0, msg.id); }
}

const chatSlice = createSlice({
  name: "chat",
  initialState,
  reducers: {
    roomsLoaded(state, { payload }) { roomsAdapter.setAll(state.rooms, payload); },
    roomActivated(state, { payload: roomId }) { state.activeRoomId = roomId; state.unreadByRoom[roomId] = 0; },
    historyLoaded(state, { payload: { roomId, messages } }) {            // from RTK Query/thunk (older messages)
      for (const m of messages) { messagesAdapter.upsertOne(state.messages, { ...m, status: "sent" }); insertIntoRoom(state, { ...m, roomId }); }
      const maxSeq = Math.max(state.lastSeqByRoom[roomId] ?? 0, ...messages.map((m) => m.seq ?? 0));
      state.lastSeqByRoom[roomId] = maxSeq;
    },
  },
  extraReducers: (b) => {
    b.addCase(connectionChanged, (s, { payload: status }) => {
        s.connection.status = status;
        s.connection.retries = status === "connected" ? 0 : s.connection.retries + (status === "reconnecting" ? 1 : 0);
      })

      // OPTIMISTIC SEND
      .addCase(messageSendRequested, (s, { payload: p }) => {
        messagesAdapter.addOne(s.messages, { id: p.clientId, clientId: p.clientId, roomId: p.roomId, authorId: "me", text: p.text, createdAt: p.createdAt, status: "sending" });
        insertIntoRoom(s, { id: p.clientId, roomId: p.roomId, createdAt: p.createdAt });
      })
      .addCase(messageAcked, (s, { payload: { clientId, message } }) => {   // server confirmed → replace temp by real, in place
        const list = s.messageIdsByRoom[message.roomId] ?? [];
        const already = s.messages.entities[message.id];                      // server echo may have arrived first
        messagesAdapter.removeOne(s.messages, clientId);
        if (!already) messagesAdapter.addOne(s.messages, { ...message, status: "sent" });
        const i = list.indexOf(clientId);
        if (i !== -1) { already ? list.splice(i, 1) : (list[i] = message.id); }
        s.lastSeqByRoom[message.roomId] = Math.max(s.lastSeqByRoom[message.roomId] ?? 0, message.seq ?? 0);
      })
      .addCase(messageFailed, (s, { payload: clientId }) => { const m = s.messages.entities[clientId]; if (m) m.status = "failed"; })

      // INCOMING (idempotent by id)
      .addCase(serverMessageReceived, (s, { payload: m }) => {
        if (s.messages.entities[m.id]) return;                                // duplicate delivery → ignore
        messagesAdapter.addOne(s.messages, { ...m, status: "sent" });
        insertIntoRoom(s, m);
        s.lastSeqByRoom[m.roomId] = Math.max(s.lastSeqByRoom[m.roomId] ?? 0, m.seq ?? 0);
        if (m.roomId !== s.activeRoomId) s.unreadByRoom[m.roomId] = (s.unreadByRoom[m.roomId] ?? 0) + 1;   // unread logic
      })

      // EPHEMERAL TYPING
      .addCase(typingReceived, (s, { payload: { roomId, userId, until } }) => { (s.typingByRoom[roomId] ??= {})[userId] = until; })
      .addCase(typingExpired, (s, { payload: { roomId, userId } }) => { delete s.typingByRoom[roomId]?.[userId]; });
  },
});

export const { roomsLoaded, roomActivated, historyLoaded } = chatSlice.actions;
export default chatSlice.reducer;

// ---------- selectors ----------
const EMPTY = [];
export const selectConnectionStatus = (s) => s.chat.connection.status;
export const selectActiveRoomId = (s) => s.chat.activeRoomId;
export const selectMessageIds = (s, roomId) => s.chat.messageIdsByRoom[roomId] ?? EMPTY;      // stable ref
export const selectMessage = (s, id) => s.chat.messages.entities[id];
export const selectUnread = (s, roomId) => s.chat.unreadByRoom[roomId] ?? 0;
export const selectTotalUnread = (s) => Object.values(s.chat.unreadByRoom).reduce((a, b) => a + b, 0);
export const selectTypingUsers = createSelector([(s, roomId) => s.chat.typingByRoom[roomId]], (t) => Object.keys(t ?? {}));
// time is NOT read in the selector: typing entries are removed by `typingExpired` actions (see listener below)
```

```js
// middleware/socketMiddleware.js: the ONLY place the socket lives
import { connectionChanged, serverMessageReceived, messageSendRequested, messageAcked, messageFailed, typingReceived,
         socketConnect, socketDisconnect } from "../features/chat/chatSlice";

export const socketMiddleware = (url) => (storeApi) => {
  let socket = null, retryTimer = null, manualClose = false;
  const pending = new Map();                                          // clientId → timeout for ack

  const connect = () => {
    storeApi.dispatch(connectionChanged(socket ? "reconnecting" : "connecting"));
    socket = new WebSocket(url);

    socket.onopen = () => {
      storeApi.dispatch(connectionChanged("connected"));
      // RESUME: ask server for messages after the last seq we saw, per room
      socket.send(JSON.stringify({ type: "resume", lastSeqByRoom: storeApi.getState().chat.lastSeqByRoom }));
    };
    socket.onmessage = (e) => {
      const evt = JSON.parse(e.data);
      if (evt.type === "message") storeApi.dispatch(serverMessageReceived(evt.message));
      if (evt.type === "ack") { clearTimeout(pending.get(evt.clientId)); pending.delete(evt.clientId); storeApi.dispatch(messageAcked({ clientId: evt.clientId, message: evt.message })); }
      if (evt.type === "typing") storeApi.dispatch(typingReceived({ roomId: evt.roomId, userId: evt.userId, until: Date.now() + 3000 }));
    };
    socket.onclose = () => {
      storeApi.dispatch(connectionChanged("disconnected"));
      if (manualClose) return;
      const retries = storeApi.getState().chat.connection.retries;
      const delay = Math.min(30_000, 1000 * 2 ** retries) + Math.random() * 500;    // exponential backoff + jitter
      retryTimer = setTimeout(connect, delay);
    };
  };

  return (next) => (action) => {
    if (socketConnect.match(action)) { manualClose = false; if (!socket || socket.readyState === WebSocket.CLOSED) connect(); }
    if (socketDisconnect.match(action)) { manualClose = true; clearTimeout(retryTimer); socket?.close(); socket = null; }

    if (messageSendRequested.match(action)) {
      const result = next(action);                                    // reducer inserts optimistic message FIRST
      const { clientId, roomId, text } = action.payload;
      if (socket?.readyState === WebSocket.OPEN) {
        socket.send(JSON.stringify({ type: "send", clientId, roomId, text }));
        pending.set(clientId, setTimeout(() => storeApi.dispatch(messageFailed(clientId)), 10_000));   // ack timeout → failed
      } else {
        storeApi.dispatch(messageFailed(clientId));                   // offline → mark failed (or queue for retry)
      }
      return result;
    }
    return next(action);
  };
};

// store
configureStore({ reducer, middleware: (g) => g().concat(socketMiddleware("wss://chat.example.com/ws")) });
```

```js
// Typing expiry + desktop notifications via listeners (side effects stay out of reducers)
listener.startListening({
  actionCreator: typingReceived,
  effect: async ({ payload: { roomId, userId, until } }, api) => {
    await api.delay(Math.max(0, until - Date.now()));
    api.dispatch(typingExpired({ roomId, userId }));
  },
});
listener.startListening({
  actionCreator: serverMessageReceived,
  effect: ({ payload: m }, api) => {
    const s = api.getState();
    if (document.hidden && m.roomId !== s.chat.activeRoomId) new Notification(`New message in #${s.chat.rooms.entities[m.roomId]?.name}`, { body: m.text });
  },
});
```

```jsx
// UI: narrow subscriptions
function MessageList({ roomId }) {
  const ids = useSelector((s) => selectMessageIds(s, roomId));         // changes when messages are added
  const endRef = useRef(null);
  const nearBottom = useRef(true);
  useLayoutEffect(() => { if (nearBottom.current) endRef.current?.scrollIntoView({ block: "end" }); }, [ids.length]);
  return (
    <div role="log" aria-live="polite" onScroll={(e) => { const el = e.currentTarget; nearBottom.current = el.scrollHeight - el.scrollTop - el.clientHeight < 80; }}>
      {ids.map((id) => <MessageRow key={id} id={id} />)}               {/* virtualize with react-window/Virtuoso for 10k+ */}
      <div ref={endRef} />
    </div>
  );
}
const MessageRow = React.memo(function MessageRow({ id }) {
  const m = useSelector((s) => selectMessage(s, id));                   // only this row re-renders on status change
  const dispatch = useDispatch();
  return (
    <p data-status={m.status}>
      <strong>{m.authorId}</strong> {m.text}
      {m.status === "sending" && <small> · sending…</small>}
      {m.status === "failed" && <button onClick={() => dispatch(messageSendRequested(m.roomId, m.text))}>Retry</button>}
    </p>
  );
});

function Composer({ roomId }) {
  const [text, setText] = useState("");                                // draft stays LOCAL (never per-keystroke in Redux)
  const dispatch = useDispatch();
  const send = (e) => { e.preventDefault(); if (text.trim()) { dispatch(messageSendRequested(roomId, text.trim())); setText(""); } };
  return <form onSubmit={send}><input value={text} onChange={(e) => setText(e.target.value)} aria-label="Message" /><button>Send</button></form>;
}
function ConnectionBanner() {
  const status = useSelector(selectConnectionStatus);
  return status === "connected" ? null : <div role="status">{status === "reconnecting" ? "Reconnecting…" : "Offline"}</div>;
}
```

```js
// Tests (Jest): reducer logic needs no sockets
import reducer, { messageSendRequested, messageAcked, serverMessageReceived, roomActivated, selectMessageIds } from "./chatSlice";

test("optimistic send then ack replaces temp id in place", () => {
  let s = reducer(undefined, messageSendRequested("r1", "hello"));
  const tmp = s.messageIdsByRoom.r1[0];
  expect(s.messages.entities[tmp].status).toBe("sending");
  s = reducer(s, messageAcked({ clientId: tmp, message: { id: "m9", roomId: "r1", authorId: "me", text: "hello", createdAt: 1, seq: 5 } }));
  expect(s.messageIdsByRoom.r1).toEqual(["m9"]);
  expect(s.messages.entities.m9.status).toBe("sent");
  expect(s.lastSeqByRoom.r1).toBe(5);
});
test("duplicate server delivery is ignored; unread increments for inactive rooms", () => {
  let s = reducer(undefined, roomActivated("r1"));
  const m = { id: "m1", roomId: "r2", authorId: "u2", text: "hi", createdAt: 1, seq: 1 };
  s = reducer(s, serverMessageReceived(m)); s = reducer(s, serverMessageReceived(m));
  expect(s.messageIdsByRoom.r2).toEqual(["m1"]);
  expect(s.unreadByRoom.r2).toBe(1);
});
```

### 4️⃣ Walkthrough
- **Socket in middleware, not state:** sockets are non-serializable; the middleware owns lifecycle (connect/close/reconnect) and translates **wire events ⇄ plain actions**, keeping reducers pure and DevTools-friendly.
- **Optimistic send:** `messageSendRequested` (with `prepare` supplying `clientId`/`createdAt`) hits the reducer **first** (instant UI), then the middleware sends over the wire and starts an **ack timeout**; `ack` replaces temp with the real message **in place**; timeout/offline → `failed` with retry.
- **Idempotency:** `serverMessageReceived` ignores ids already present; `messageAcked` handles the case where the server echo arrived **before** the ack (remove temp, don't double-add).
- **Ordering & gaps:** `seq` orders messages; `lastSeqByRoom` is sent in a `resume` message after reconnect so the server replays only missed messages.
- **Reconnect:** exponential backoff + jitter; `retries` lives in state for UI/telemetry.
- **Unread:** incremented when a message arrives for a non-active room; reset on `roomActivated`.
- **Typing:** a listener schedules expiry actions, so the **selector stays pure** and the reducer never reads time.
- **UI:** `MessageList` selects **ids**; each `MessageRow` selects its message → a status change re-renders one row; the draft text is local; auto-scroll only if the user is near the bottom.

### 5️⃣ Edge cases & trade-offs
| Edge case | Handling |
|---|---|
| Reconnect gap | `resume` with `lastSeqByRoom`; server replays; reducers dedupe by id |
| Duplicate/out-of-order delivery | Idempotent reducers; insert by `seq` |
| Offline sending | Mark failed (simple) or **outbox queue** flushed on `connected` (listener on `connectionChanged`) |
| Huge history | Paginate older messages (RTKQ infinite query/`merge`), virtualize, cap in-memory per room |
| Multi-tab | `BroadcastChannel`/SharedWorker owning the socket, or accept one socket per tab |
| Presence/typing flood | Throttle outbound typing events (≥ 2-3 s), expire inbound by timestamp |
| Security | Auth on the socket handshake, server validates room membership, sanitize message text (render as text) |
| Alternative | RTK Query `onCacheEntryAdded` streaming into per-room query cache (less custom code; weaker for cross-room unread/outbox logic) |

> [!question] Interview follow-ups
> *"Why not store the WebSocket in Redux?"* → non-serializable, breaks devtools/persistence/SSR; keep in middleware closure. *"How do you guarantee no duplicates?"* → idempotent by id + clientId reconciliation. *"What about 100k messages?"* → normalization, per-room caps, virtualization, windowed history fetching. *"How would you add read receipts?"* → `readUpToSeqByRoom` per user, a single number per room/user rather than per-message flags.

---

## 6.5 Testing Redux: Slices, Thunks and Connected Components (Jest + React Testing Library)

### 1️⃣ Core Theory

**What to test and how** (Redux's designed-for-testability payoff):

| Unit | Technique | Why |
|---|---|---|
| **Reducers / slices** | Call `reducer(prevState, action)` | Pure functions: fastest, most stable tests |
| **Selectors** | Call with a hand-built state object | Pure; verify derivations and **memoization (same reference)** |
| **Thunks** | Dispatch to a **real store**; mock the **network** (MSW or `fetch` mock) | Tests behavior (pending → fulfilled/rejected state), not internals |
| **Middleware / listeners** | Real store (+ fake timers) or a fake `{getState, dispatch}` + `next = jest.fn()` | Verify ordering, swallowing, effects |
| **RTK Query** | Real store + MSW; reset API state between tests | Exercises cache, tags, hooks |
| **Connected components** | RTL `render` with a real `Provider` + `preloadedState`; assert on **UI** | Users see UI, not dispatches |

> [!tip] The Redux testing philosophy
> **Prefer integration tests with a real store; avoid mocking `useSelector`/`useDispatch`.** Mocks test implementation details and break on refactors. Mock only **boundaries** (network, time, browser APIs).

### 2️⃣ Code

#### A. Jest setup

```bash
npm i -D jest jest-environment-jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom msw babel-jest @babel/preset-env @babel/preset-react
# MSW v2 in Jest needs fetch/Response/TextEncoder in the test env: use `jest-fixed-jsdom` as the environment (or polyfills)
```

```js
// jest.config.js
export default {
  testEnvironment: "jest-fixed-jsdom",               // jsdom + Node globals (fetch, Response...) for MSW v2
  setupFilesAfterEnv: ["<rootDir>/src/setupTests.js"],
  transform: { "^.+\\.[jt]sx?$": "babel-jest" },
  moduleNameMapper: { "\\.(css|svg)$": "<rootDir>/src/__mocks__/fileMock.js" },
  clearMocks: true,                                   // reset jest.fn() calls between tests
};

// src/setupTests.js
import "@testing-library/jest-dom";
import { server } from "./test/server";
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

```js
// src/test/server.js: MSW handlers shared by tests
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";
export const handlers = [
  http.get("/api/users", () => HttpResponse.json([{ id: 1, name: "Ada" }])),
  http.get("/api/posts", () => HttpResponse.json({ items: [{ id: "p1", title: "Hello" }] })),
];
export const server = setupServer(...handlers);
```

#### B. Test utilities: fresh store per test + `renderWithProviders`

```jsx
// src/test/utils.jsx
import { render } from "@testing-library/react";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";
import { rootReducer } from "../app/rootReducer";
import { api } from "../api/apiSlice";

export function setupStore(preloadedState) {
  return configureStore({
    reducer: rootReducer,
    preloadedState,
    middleware: (g) => g().concat(api.middleware),
  });
}

export function renderWithProviders(ui, { preloadedState = {}, store = setupStore(preloadedState), ...options } = {}) {
  const Wrapper = ({ children }) => <Provider store={store}>{children}</Provider>;
  return { store, ...render(ui, { wrapper: Wrapper, ...options }) };
}
```

#### C. Testing slices and selectors

```js
import reducer, { todoAdded, todoToggled, selectActiveTodos } from "./todosSlice";

describe("todosSlice", () => {
  test("adds a todo", () => {
    const state = reducer(undefined, todoAdded("Learn Redux"));
    expect(state.items).toHaveLength(1);
    expect(state.items[0]).toMatchObject({ text: "Learn Redux", done: false });
  });

  test("toggle does not mutate the previous state (Immer) and keeps other references", () => {
    const prev = { items: [{ id: "1", text: "a", done: false }, { id: "2", text: "b", done: false }], filter: "all" };
    const next = reducer(prev, todoToggled("1"));
    expect(prev.items[0].done).toBe(false);             // untouched
    expect(next.items[0].done).toBe(true);
    expect(next.items[1]).toBe(prev.items[1]);          // structural sharing
  });

  test("unknown action returns the SAME state reference", () => {
    const prev = { items: [], filter: "all" };
    expect(reducer(prev, { type: "unknown" })).toBe(prev);
  });
});

describe("selectors", () => {
  test("memoized selector returns same reference for same inputs", () => {
    const state = { todos: { items: [{ id: "1", done: false }], filter: "all" } };
    expect(selectActiveTodos(state)).toBe(selectActiveTodos(state));
  });
  test("recomputes when inputs change", () => {
    const a = { todos: { items: [{ id: "1", done: false }] } };
    const b = { todos: { items: [{ id: "1", done: false }, { id: "2", done: false }] } };
    expect(selectActiveTodos(b)).not.toBe(selectActiveTodos(a));
  });
});
```

#### D. Testing thunks

```js
// Option 1: real store + MSW (recommended)
import { setupStore } from "../test/utils";
import { server } from "../test/server";
import { http, HttpResponse } from "msw";
import { fetchUsers, selectAllUsers } from "./usersSlice";

test("fetchUsers: pending → fulfilled", async () => {
  const store = setupStore();
  const promise = store.dispatch(fetchUsers());
  expect(store.getState().users.status).toBe("loading");           // pending reducer ran synchronously
  await promise;
  expect(store.getState().users.status).toBe("succeeded");
  expect(selectAllUsers(store.getState())).toEqual([{ id: 1, name: "Ada" }]);
});

test("fetchUsers: rejected on 500", async () => {
  server.use(http.get("/api/users", () => HttpResponse.json({ message: "boom" }, { status: 500 })));
  const store = setupStore();
  await store.dispatch(fetchUsers());
  expect(store.getState().users.status).toBe("failed");
  expect(store.getState().users.error).toBeTruthy();
});

test("unwrap throws for rejected thunks", async () => {
  server.use(http.get("/api/users", () => HttpResponse.error()));
  await expect(setupStore().dispatch(fetchUsers()).unwrap()).rejects.toBeDefined();
});

test("condition prevents duplicate requests", async () => {
  const store = setupStore();
  const spy = jest.spyOn(global, "fetch");
  await Promise.all([store.dispatch(fetchUsers()), store.dispatch(fetchUsers())]);
  expect(spy).toHaveBeenCalledTimes(1);
});
```

```js
// Option 2: mock fetch directly with Jest (no MSW)
beforeEach(() => {
  global.fetch = jest.fn().mockResolvedValue({ ok: true, json: async () => [{ id: 1, name: "Ada" }] });
});
test("calls the endpoint", async () => {
  await setupStore().dispatch(fetchUsers());
  expect(global.fetch).toHaveBeenCalledWith("/api/users", expect.objectContaining({ signal: expect.anything() }));
});

// Option 3: test a plain thunk with a fake dispatch/getState
test("incrementIfOdd dispatches only for odd values", () => {
  const dispatch = jest.fn();
  incrementIfOdd()(dispatch, () => ({ counter: { value: 3 } }));
  expect(dispatch).toHaveBeenCalledWith(incremented());
});
```

#### E. Testing middleware and listeners

```js
// Middleware in isolation: fake store API + next
const create = (mw, state = {}) => {
  const store = { getState: jest.fn(() => state), dispatch: jest.fn() };
  const next = jest.fn();
  const invoke = (action) => mw(store)(next)(action);
  return { store, next, invoke };
};
test("rateLimit swallows rapid duplicates", () => {
  const { next, invoke } = create(rateLimit(1000));
  invoke({ type: "x", meta: { rateLimited: true } });
  invoke({ type: "x", meta: { rateLimited: true } });
  expect(next).toHaveBeenCalledTimes(1);
});

// Listener with fake timers (debounced autosave)
test("autosave debounces", async () => {
  jest.useFakeTimers();
  const store = setupStore();
  store.dispatch(todoAdded("x")); store.dispatch(todoAdded("y"));
  expect(localStorage.getItem("todos")).toBeNull();
  await jest.advanceTimersByTimeAsync(500);
  expect(JSON.parse(localStorage.getItem("todos"))).toHaveLength(2);
  jest.useRealTimers();
});
```

#### F. Testing connected components

```jsx
import { screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { renderWithProviders } from "../test/utils";
import TodoList from "./TodoList";

test("shows remaining count and toggles a todo", async () => {
  const user = userEvent.setup();
  const { store } = renderWithProviders(<TodoList />, {
    preloadedState: { todos: { items: [{ id: "1", text: "Write tests", done: false, createdAt: 0 }], filter: "all" } },
  });

  expect(screen.getByText(/1 item\(s\) left/i)).toBeInTheDocument();
  await user.click(screen.getByRole("checkbox", { name: /write tests/i }));
  expect(screen.getByText(/0 item\(s\) left/i)).toBeInTheDocument();
  expect(store.getState().todos.items[0].done).toBe(true);           // optional: assert store too
});

test("adds a todo through the form", async () => {
  const user = userEvent.setup();
  renderWithProviders(<><AddTodo /><TodoList /></>);
  await user.type(screen.getByLabelText(/new todo/i), "Ship it{enter}");
  expect(await screen.findByText("Ship it")).toBeInTheDocument();
});
```

#### G. Testing RTK Query components

```jsx
import { api } from "../api/apiSlice";

test("renders posts from the API (loading → data)", async () => {
  renderWithProviders(<Posts />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByText("Hello")).toBeInTheDocument();
});

test("shows an error state", async () => {
  server.use(http.get("/api/posts", () => HttpResponse.json({ message: "nope" }, { status: 500 })));
  renderWithProviders(<Posts />);
  expect(await screen.findByRole("alert")).toBeInTheDocument();
});

test("creating a post refetches the list (tag invalidation)", async () => {
  let posts = [{ id: "p1", title: "Hello" }];
  server.use(
    http.get("/api/posts", () => HttpResponse.json({ items: posts })),
    http.post("/api/posts", async ({ request }) => { const b = await request.json(); posts = [...posts, { id: "p2", ...b }]; return HttpResponse.json(posts.at(-1)); })
  );
  const user = userEvent.setup();
  renderWithProviders(<><NewPostForm /><Posts /></>);
  await screen.findByText("Hello");
  await user.type(screen.getByLabelText(/title/i), "Second");
  await user.click(screen.getByRole("button", { name: /create/i }));
  expect(await screen.findByText("Second")).toBeInTheDocument();       // list refetched automatically
});

// Because setupStore creates a NEW store per test, the RTKQ cache never leaks between tests.
// If you share one store: afterEach(() => store.dispatch(api.util.resetApiState()));
```

#### H. Accessibility assertion

```jsx
import { axe, toHaveNoViolations } from "jest-axe";
expect.extend(toHaveNoViolations);
test("cart drawer has no a11y violations", async () => {
  const { container } = renderWithProviders(<CartDrawer />, { preloadedState: cartFixture });
  expect(await axe(container)).toHaveNoViolations();
});
```

### 3️⃣ Walkthrough
- **`setupStore(preloadedState)`** makes an **isolated store per test**; `preloadedState` sets scenarios in one line (no UI clicking to build state).
- **`renderWithProviders`** wraps the UI with `<Provider>` and returns the `store` so tests can assert on state when behavior is only visible there.
- **Reducer tests** assert **three invariants**: expected change, **no mutation of previous state**, **same reference for unknown actions** (+ structural sharing for untouched entities).
- **Selector tests** verify derivation and **memoization identity** (`toBe`), which directly guards against re-render regressions.
- **Thunk tests** dispatch to a real store and assert **state transitions**: `pending` state is visible synchronously right after dispatch; `await` the promise for the final state; `.unwrap()` for rejection paths.
- **MSW vs `fetch` mock:** MSW tests your real request code and lets you simulate errors/timeouts per test with `server.use`; a Jest `fetch` mock is quicker for tiny unit tests but couples to call shapes.
- **Middleware tests** use a fake `{getState, dispatch}` and a `jest.fn()` `next` to assert pass-through vs swallow.
- **Listeners** use `jest.useFakeTimers()` + `advanceTimersByTimeAsync` to test debounce deterministically.
- **Component tests** use `userEvent` (realistic interactions) and `getByRole` queries (a11y-friendly); `findBy*` waits for async updates.

### 4️⃣ Pitfalls & Performance
- **Mocking `react-redux` hooks** → brittle tests. Use a real store.
- **Shared singleton store across tests** → state leakage and order-dependent failures. Use a factory.
- **MSW v2 + Jest:** missing `fetch`/`Response` in jsdom → use `jest-fixed-jsdom` (or polyfills); **forgetting `onUnhandledRequest: "error"`** hides missing handlers.
- **Not awaiting** `userEvent` calls or thunks → flaky tests and `act` warnings.
- **Snapshot-testing whole state/DOM** → noisy, approve-blindly diffs. Prefer targeted assertions.
- **Testing Immer internals/`current` proxies**: test behavior only.
- **RTKQ cache leakage** when reusing a store → reset with `api.util.resetApiState()`.
- **Real timers** in debounce/typing tests → slow/flaky; use fake timers.
- **Coverage ≠ quality:** target reducers' branches, selectors' derivations, error/empty states and one integration test per critical flow.
- **Speed:** keep most tests at reducer/selector level (milliseconds); a handful of RTL integration tests; E2E (Playwright) for checkout/login journeys.

> [!note] Vitest instead of Jest?
> The API is nearly identical: swap `jest.fn/spyOn/useFakeTimers/mock` → `vi.fn/spyOn/useFakeTimers/mock`, set `environment: "jsdom"` in `vitest.config`, and import `@testing-library/jest-dom/vitest`.

### 5️⃣ Interview POV

> [!question] Q1: "How do you test Redux code?"
> **Ideal:** Reducers/selectors as pure functions (assert result, no mutation, same ref for unknown actions, memoization identity). Thunks/listeners/RTK Query via a real store with the network mocked (MSW) and fake timers. Components via RTL with a real `Provider` and `preloadedState`, asserting UI. Don't mock `useSelector`/`useDispatch`.

> [!question] Q2: "Why create a store per test?"
> **Ideal:** Isolation (no leaked state or RTKQ cache), deterministic order independence, and easy setup via `preloadedState`.

> [!question] Q3: "How do you test a thunk's loading state?"
> **Ideal:** Dispatch it without awaiting and assert state is `loading` (pending reducer ran synchronously), then await the returned promise and assert the final state; use `.unwrap()` to assert rejection.

> [!example] Q4 (Coding): "Write tests for a `checkout` thunk: success clears cart; failure keeps cart and sets error; double click triggers one request."
> **Approach:** `setupStore` with `preloadedState` containing items; MSW handler for POST `/api/checkout`; success → assert `cart.ids` empty & `checkoutStatus === "succeeded"`; failure via `server.use` returning 409 → items retained, `error` set; double click → dispatch twice, assert handler hit once (thunk `condition`).

> [!example] Q5 (Coding): "Test that a connected `CartBadge` updates when an item is added."
> **Approach:** `renderWithProviders(<><CartBadge/><AddButton/></>)`, click add with `userEvent`, assert badge text via `getByLabelText(/cart, 1 items/i)`.

---

## 6.6 Redux DevTools: Time-Travel Debugging and State Inspection

### 1️⃣ Core Theory

**Redux DevTools** (browser extension for Chrome/Edge/Firefox, plus a standalone/remote app) records **every dispatched action and the resulting state**, letting you **inspect, replay, skip and time-travel**. It works because Redux's three principles hold: **serializable actions + pure reducers + immutable state**.

`configureStore` enables DevTools **automatically in development** (`devTools: true`). The extension injects `window.__REDUX_DEVTOOLS_EXTENSION__`, and the store's enhancer reports to it.

#### The UI (what each tab shows)

| Panel | What it gives you |
|---|---|
| **Action list (left)** | Chronological log of actions with timestamps; click to select. Controls per action: **Jump** (go to state *after* this action), **Skip** (toggle this action off and recompute subsequent states), **Sweep** (remove skipped actions), **Commit** (set current state as new baseline), **Revert**, **Reset** |
| **Inspector → Action** | The action object (`type`, `payload`, `meta`) |
| **Inspector → State** | Full state tree after the selected action (searchable, tree/JSON view) |
| **Inspector → Diff** | **Exactly what changed** in state due to this action: the fastest way to find unintended updates |
| **Inspector → Trace** | Call stack of where the action was dispatched (needs `trace: true`) |
| **Inspector → Test** | Auto-generates a test skeleton from the action |
| **Slider / Playback** | Scrub through history; **play** actions back like a movie |
| **Chart / Tree** | Visual state tree |
| **Dispatcher** | Manually **dispatch custom actions** to try scenarios |
| **Import / Export** | Save/load an action log or state to **reproduce bugs** (attach to bug reports) |
| **Lock / Pause / Persist** | Stop recording; lock changes; persist history across reloads |

#### Time-travel: how it works
DevTools **wraps your reducer** ("lifted reducer") and stores `{ actionsById, computedStates, currentStateIndex, skippedActionIds }`. To **jump** to action *n*, it simply shows `computedStates[n]`. To **skip** an action it **replays** subsequent actions through your reducer from the last known state. This only gives correct results because **reducers are pure and deterministic**: impure reducers (random, time, network) break replay.

```mermaid
flowchart LR
    A0["initial"] --> A1["action 1 → state 1"] --> A2["action 2 → state 2"] --> A3["action 3 → state 3"]
    J["Jump to 1: show computedStates(1)"] -.-> A1
    S["Skip action 2: replay 3 on state 1"] -.-> A3
```

### 2️⃣ Code

```js
// Configure DevTools (RTK)
export const store = configureStore({
  reducer,
  devTools: process.env.NODE_ENV !== "production" && {
    name: "Shop (staging)",                       // label in the extension's instance dropdown
    trace: true,                                  // record call stack for each action
    traceLimit: 25,
    maxAge: 100,                                  // keep last 100 actions (memory!)
    actionsDenylist: ["chat/typingReceived", "ui/mouseMoved"],   // hide noisy actions
    actionSanitizer: (action) =>                  // hide sensitive/huge payloads
      action.type === "auth/loggedIn" ? { ...action, payload: "<<redacted>>" } : action,
    stateSanitizer: (state) => ({ ...state, auth: { ...state.auth, token: "<<redacted>>" } }),
  },
});
```

```js
// Make actions informative for debugging
// ✅ Event-style names + meaningful payloads
dispatch(cartItemAdded({ productId: "p1" }));      // "cart/itemAdded"
// ❌ vague
dispatch(update({ x: 1 }));
// RTK thunks automatically show pending/fulfilled/rejected with meta.arg and requestId
```

```js
// A mini time-travel reducer: to show WHY purity matters
const replay = (reducer, initial, log, skipped, cursor) =>
  log.slice(0, cursor + 1).reduce((state, action, i) => (skipped.includes(i) ? state : reducer(state, action)), initial);

export function withTimeTravel(reducer) {
  const initial = reducer(undefined, { type: "@@INIT" });
  const start = { log: [], skipped: [], cursor: -1, current: initial };
  return (lifted = start, action) => {
    switch (action.type) {
      case "@@tt/JUMP": return { ...lifted, cursor: action.index, current: replay(reducer, initial, lifted.log, lifted.skipped, action.index) };
      case "@@tt/SKIP": {
        const skipped = lifted.skipped.includes(action.index) ? lifted.skipped.filter((i) => i !== action.index) : [...lifted.skipped, action.index];
        return { ...lifted, skipped, current: replay(reducer, initial, lifted.log, skipped, lifted.cursor) };
      }
      default: {                                              // normal action: append to log, compute next state
        const log = [...lifted.log.slice(0, lifted.cursor + 1), action];
        const cursor = log.length - 1;
        return { log, skipped: lifted.skipped, cursor, current: reducer(lifted.current, action) };
      }
    }
  };
}
// Jump/skip give correct results ONLY if `reducer` is pure and deterministic.
```

#### Debugging workflows (use these in interviews)

1. **"The UI is wrong":** open DevTools → find the action that made state wrong (scrub the slider) → **Diff** tab shows what changed → **Trace** shows the dispatch call site → fix.
2. **"Why is this state changing?":** filter actions, **Skip** suspected ones to see if the bug disappears; spot unexpected duplicate actions.
3. **Reproduce a user's bug:** ask for an **exported action log** (or session state), **Import** it locally, **replay** (needs the same reducer version).
4. **Verify RTK Query:** inspect `state.api.queries` (status, data, timestamps), `provided` tags, `subscriptions`; watch `api/executeQuery/pending|fulfilled` and `api/invalidateTags`; confirm refetch happens after mutations.
5. **Find perf culprits:** combine with React Profiler: look for **high-frequency actions** (mousemove, typing) flooding the log; remove from global state or throttle.
6. **Experiment safely:** use **Dispatcher** to fire an action (e.g., `cart/itemAdded`) without UI.

### 3️⃣ Walkthrough
- **`name`** distinguishes multiple stores/apps in one tab; **`maxAge`** bounds memory (DevTools keeps every state snapshot!); **`actionsDenylist`** removes noise that hides real signal.
- **Sanitizers** keep secrets/PII out of the extension (and out of exported logs); large payloads (images/blobs) should be sanitized to avoid freezing DevTools.
- **`trace: true`** adds stack traces at some performance cost in dev: invaluable to find *who* dispatched.
- **`withTimeTravel`** demonstrates the mechanism: time travel = **re-reducing the action log**. If a reducer called `Date.now()`, jumping back and forth would yield different states each time.
- **Production:** DevTools are enabled by default in dev only; if enabled in production, sanitize and restrict (or use a feature flag).

### 4️⃣ Pitfalls & Performance
- **Huge state/many actions** slow DevTools and the page: reduce `maxAge`, denylist noisy actions, sanitize large payloads.
- **Non-serializable actions/state** (functions, class instances, Promises) break display/replay (serializable-check also warns).
- **Impure reducers** make time-travel inconsistent: keep side effects in thunks/middleware/listeners.
- **Replaying logs after code changes**: reducer logic must match the logged era; hot-reloaded reducers can recompute history (feature) but may crash on old shapes.
- **PII leakage** in exported logs: sanitize, and never ship DevTools config exposing secrets to production users.
- DevTools affect **performance** (it stores snapshots): don't profile perf with DevTools open; use a production build.
- Time-travel only affects **Redux state**, not external effects (network calls already made, DOM, local state, localStorage).

### 5️⃣ Interview POV

> [!question] Q1: "How does Redux DevTools time-travel work, and what must be true for it to work?"
> **Ideal:** DevTools wraps the reducer, records actions and computed states; jumping shows a stored state, skipping replays later actions through the reducer. Requires **serializable actions, pure/deterministic reducers and immutable state**; side effects belong outside reducers.

> [!question] Q2: "How would you use DevTools to debug a state bug reported by a user?"
> **Ideal:** Reproduce or import their exported action log; scrub to the first wrong state; use **Diff** to see which action changed what, **Trace** for the dispatch site; skip/replay to confirm the cause; add a failing test around the reducer/selector.

> [!question] Q3: "What would you do about sensitive data and DevTools in production?"
> **Ideal:** Disable in production or restrict; use `actionSanitizer`/`stateSanitizer` to redact tokens/PII; avoid logging large payloads; control `maxAge`.

> [!example] Q4 (Coding): "Implement a minimal time-travel reducer enhancer."
> → §6.6 `withTimeTravel`. Explain log + replay + why purity is required.

## 6.7 Chapter 6 Interview POV (Machine Coding Recap)

> [!question] Q1: "Design the Redux state for an e-commerce cart."
> **Ideal:** Products in RTK Query; cart slice normalized by `productId` (snapshot name/price/qty/maxQty), coupon object, status enums; money in integer cents; derived totals via memoized selectors; reducers clamp invariants; thunks for coupon/checkout with `condition` + idempotency key; reconcile price/stock when catalog refetches; persist via debounced listener; clear on logout/order success; narrow subscriptions (badge selects count, row selects its qty).

> [!question] Q2: "Design nested comments in Redux."
> **Ideal:** Flat entities by id + `childIds` per comment + `rootIdsByPost`; local UI state for collapse; recursive memoized component with each node selecting its own entity; optimistic reply with temp id/rollback; cascade or soft delete; sort via selector factories; depth cap and lazy reply loading; discuss why nesting replies in state is wrong.

> [!question] Q3: "Design a live chat client."
> **Ideal:** Normalized messages + ordered ids per room; `clientId`/server `id` reconciliation; `seq` for ordering/resume; WebSocket owned by middleware (not state) translating wire events to plain actions; exponential backoff reconnect; idempotent reducers; unread counts; ephemeral typing with expiry actions; virtualization; outbox for offline; tests on reducers + fake socket.

> [!question] Q4: "How do you test Redux code?" → §6.5. "How do you debug it?" → §6.6.

---


---

# Chapter 7 - Advanced Architecture Patterns Bonus

> [!info] Chapter goal
> Production patterns beyond the core syllabus: custom middleware, persistence, undo/redo, lazy reducers, SSR-safe stores, the RTK 2.0 callback syntax, and migrating legacy Redux.

## 7.1 Custom Middleware (Production Uses)

```js
// middleware/index.js
export const analytics = (api) => (next) => (action) => {
  const result = next(action);                                  // let reducers run first
  if (action.meta?.track) track(action.type, { ...action.meta.track, state: api.getState().auth.userId });
  return result;                                                // ALWAYS return (thunk promises rely on it)
};

export const crashReporter = () => (next) => (action) => {
  try { return next(action); }
  catch (err) { Sentry.captureException(err, { extra: { action } }); throw err; }
};

export const rateLimit = (limitMs = 300) => {
  const last = new Map();
  return () => (next) => (action) => {
    if (!action.meta?.rateLimited) return next(action);
    const now = Date.now();
    if (now - (last.get(action.type) ?? 0) < limitMs) return;   // swallow: don't call next
    last.set(action.type, now);
    return next(action);
  };
};

// store
configureStore({
  reducer,
  middleware: (getDefault) =>
    getDefault()
      .prepend(crashReporter)                    // wrap everything
      .concat(api.middleware, analytics, rateLimit(500)),   // rateLimit(500) returns a ready-to-use middleware
});
```

**Walkthrough:** Each middleware is `api => next => action`. **Before `next`** = pre-processing (validate, block, transform); **after `next`** = post-processing (state already updated: analytics, persistence). Not calling `next` **swallows** the action. `prepend` places middleware *before* defaults (e.g., crash reporting must see thunk/serializability errors); `concat` after.

## 7.2 Persistence

### Option A: `redux-persist` (batteries included)

```js
import { persistReducer, persistStore, FLUSH, REHYDRATE, PAUSE, PERSIST, PURGE, REGISTER } from "redux-persist";
import storage from "redux-persist/lib/storage";           // localStorage

const rootReducer = combineReducers({ auth: authReducer, cart: cartReducer, prefs: prefsReducer, [api.reducerPath]: api.reducer });

const persistedReducer = persistReducer(
  { key: "root", version: 1, storage, whitelist: ["cart", "prefs"],          // NEVER persist server cache or secrets in localStorage
    migrate: (state) => Promise.resolve(state) },                             // versioned migrations
  rootReducer
);

export const store = configureStore({
  reducer: persistedReducer,
  middleware: (g) => g({ serializableCheck: { ignoredActions: [FLUSH, REHYDRATE, PAUSE, PERSIST, PURGE, REGISTER] } }).concat(api.middleware),
});
export const persistor = persistStore(store);

// <Provider store={store}><PersistGate loading={<Splash />} persistor={persistor}><App/></PersistGate></Provider>
```

### Option B: lightweight, explicit (listener middleware)

```js
// load once
const preloaded = JSON.parse(localStorage.getItem("cart") ?? "null") ?? undefined;
const store = configureStore({ reducer, preloadedState: preloaded && { cart: preloaded }, middleware: (g) => g().prepend(listener.middleware) });

listener.startListening({
  predicate: (_a, cur, prev) => cur.cart !== prev.cart,              // only when slice changed
  effect: async (_a, api) => { api.cancelActiveListeners(); await api.delay(300); localStorage.setItem("cart", JSON.stringify(api.getState().cart)); },
});
```
**Walkthrough:** redux-persist wraps the root reducer to **rehydrate** and **flush** (requires ignoring its non-serializable actions in the check; `PersistGate` delays render until rehydration). The listener approach is simpler, fully transparent, and easy to version/validate (use Zod when reading). **Always:** whitelist only what must persist, version/migrate, never store tokens in `localStorage` if XSS is a concern (prefer httpOnly cookies).

## 7.3 Undo and Redo (Reducer Enhancer Pattern)

```js
// undoable.js: higher-order reducer
export function undoable(reducer, { limit = 50 } = {}) {
  const initial = { past: [], present: reducer(undefined, { type: "@@UNDOABLE_INIT" }), future: [] };

  return function undoableReducer(state = initial, action) {
    const { past, present, future } = state;
    switch (action.type) {
      case "history/undo":
        return past.length
          ? { past: past.slice(0, -1), present: past[past.length - 1], future: [present, ...future] }
          : state;
      case "history/redo":
        return future.length
          ? { past: [...past, present], present: future[0], future: future.slice(1) }
          : state;
      default: {
        const next = reducer(present, action);
        if (next === present) return state;                           // no-op action → no history entry
        return { past: [...past, present].slice(-limit), present: next, future: [] };  // new branch clears redo
      }
    }
  };
}
// configureStore({ reducer: { editor: undoable(editorReducer) } });
// selector: (s) => s.editor.present
```
**Why it works:** state is **immutable snapshots with structural sharing**, so storing history costs only changed paths. Interview point: this is *only possible* because reducers are pure and state is immutable. (Library: `redux-undo`.)

## 7.4 Dynamic Reducers and Code Splitting (combineSlices)

```js
// RTK 2.0
import { combineSlices, configureStore } from "@reduxjs/toolkit";
import { authSlice } from "./authSlice";

export const rootReducer = combineSlices(authSlice, api).withLazyLoadedSlices();
export const store = configureStore({ reducer: rootReducer, middleware: (g) => g().concat(api.middleware) });

// Later, when the admin route loads:
import { adminSlice } from "./adminSlice";
const injected = adminSlice.injectInto(rootReducer);       // register reducer lazily
// use injected.selectors.xxx(state): safe even before injection (returns initial state)
```
**Why:** big apps shouldn't ship every feature's reducer upfront; inject slices with their route chunks (pairs with `React.lazy`, and RTKQ `injectEndpoints`).

## 7.5 SSR and Next.js: Store Per Request

```jsx
// lib/store.js
export const makeStore = (preloadedState) => configureStore({ reducer: rootReducer, preloadedState });

// app/StoreProvider.jsx
"use client";
import { useRef } from "react";
import { Provider } from "react-redux";
import { makeStore } from "../lib/store";

export default function StoreProvider({ preloadedState, children }) {
  const storeRef = useRef(null);
  if (!storeRef.current) storeRef.current = makeStore(preloadedState);   // create ONCE per client/request tree
  return <Provider store={storeRef.current}>{children}</Provider>;
}
```
**Walkthrough/rules:**
- **Never use a module-level singleton store on the server:** it's shared across users/requests → **data leaks**. Create a store **per request** (and once on the client).
- Redux is **client-side** (Client Components only). In RSC apps, fetch server data in Server Components and pass `preloadedState`, or keep server data in RSC/RTK Query and use Redux for client-only shared state.
- Hydration: initial client state must match what the server rendered; avoid time/random-dependent initial state.
- `useRef` guard prevents re-creating the store on re-render.

## 7.6 The RTK 2.0 Callback Slice Syntax

```js
const slice = createSlice({
  name: "posts",
  initialState: { items: [], status: "idle" },
  reducers: (create) => ({
    postAdded: create.reducer((state, action) => { state.items.push(action.payload); }),
    postAddedWithId: create.preparedReducer(
      (text) => ({ payload: { id: nanoid(), text } }),
      (state, action) => { state.items.push(action.payload); }
    ),
    fetchPosts: create.asyncThunk(                        // thunk defined inside the slice
      async (_arg, { rejectWithValue }) => { /* ... */ },
      {
        pending: (state) => { state.status = "loading"; },
        fulfilled: (state, action) => { state.status = "succeeded"; state.items = action.payload; },
        rejected: (state) => { state.status = "failed"; },
      }
    ),
  }),
});
```
Use when you want colocated thunks + reducers; the object syntax remains fine.

## 7.7 Migrating Legacy Redux to Modern Redux

| Legacy | Modern | Why |
|---|---|---|
| `createStore` + manual middleware/devtools | `configureStore` | defaults + checks |
| Action constants/creators/switch reducers | `createSlice` | 70% less code |
| Spread-heavy reducers | Immer drafts | fewer bugs |
| `connect(mapState, mapDispatch)(Component)` | `useSelector` / `useDispatch` | simpler, hooks, better typing |
| `redux-thunk` fetch boilerplate | RTK Query / `createAsyncThunk` | caching & lifecycle |
| `redux-saga` for simple effects | Listener middleware | no generators |
| Hand-written reselect | `createSelector` from RTK | same API, fewer deps |
| `normalizr` | `createEntityAdapter` | integrated |
| Gradual path | Migrate **slice by slice**; old and new reducers can coexist under `configureStore` | no big-bang rewrite |

## 7.8 Chapter 7 Interview POV

> [!question] Q1: "How would you design the state architecture for a large app?"
> **Ideal:** Classify state (server/cache, auth/session, shared client domain, UI-local, URL, form). Use RTK Query for server state; slices for shared client state with normalized entities and explicit status enums; keep UI/form/URL state local to components/router; feature-folder structure; selectors for derivations; listeners/thunks for side effects; lazy-inject reducers per route; persist only what's needed; TypeScript with inferred `RootState`; devtools + tests. Then discuss trade-offs and scaling.

> [!question] Q2: "Redux re-renders too much: how do you diagnose and fix?"
> **Ideal:** Profile (React DevTools "why did this render"), log selector runs; find selectors returning new references or selecting too much; fix via memoized selectors/primitives/`shallowEqual`; normalize and select ids at list level + `memo` rows; avoid storing high-frequency state; ensure derived data isn't stored; verify with production build.

> [!question] Q3: "How do you implement undo/redo with Redux?"
> **Ideal:** Wrap reducer with `{past, present, future}` history reducer (or `redux-undo`); push `present` to `past` on state-changing actions; undo/redo move pointers; limit history; exploits immutability + structural sharing.

> [!question] Q4: "Is Redux safe for SSR?"
> **Ideal:** Yes if a **new store is created per request**, state is serializable, and hydration matches server output. A global singleton on the server leaks state between users.

> [!question] Q5: "How do you persist Redux state safely?"
> **Ideal:** Whitelist non-sensitive slices; version & migrate persisted shape; validate on load; debounce writes (listener middleware); don't persist server cache or secrets; handle storage quota/errors; consider rehydration timing (`PersistGate`) and SSR mismatches.

> [!example] Q6 (Coding): "Add undo/redo to a drawing editor's `shapes` slice; make drag operations a single undo step."
> **Approach:** `undoable(shapesReducer)`; during drag dispatch **transient** actions flagged `meta.transient` that update `present` **without** pushing history; on drag end dispatch `shapeCommitted` that snapshots once (modify enhancer to skip history for transient actions and push the *start* state on commit). Discuss memory limits and high-frequency updates staying local until commit.


---

# Chapter 8 - Interview Question Bank


> [!info] How to use
> Answer **aloud** first, then compare. Aim for: *definition → why → example → trade-off*. Questions are grouped by level.

## 8.1 Theory: Fundamentals (screening level)

| # | Question | Ideal answer (condensed) |
|---|---|---|
| 1 | What is Redux? | Predictable state container; single store, state changed via actions handled by pure reducers; unidirectional flow. |
| 2 | Three principles? | Single source of truth; state read-only; changes via pure functions. |
| 3 | What is an action? action creator? | Plain object with string `type` (+payload) describing an event; function that builds it. |
| 4 | What is a reducer? | Pure `(state, action) => newState`; no mutation/side effects; returns same state for unknown actions. |
| 5 | What does `dispatch` do? | Sends an action through middleware to reducers, updates state, notifies subscribers. |
| 6 | Store methods? | `getState`, `dispatch`, `subscribe` (and `replaceReducer`). |
| 7 | Why immutability? | Change detection by reference; time-travel; predictability; safe concurrent rendering. |
| 8 | What is `combineReducers`? | Combines slice reducers into root; each manages its slice; keeps reference if nothing changed. |
| 9 | Selectors & why? | Functions deriving data from state; centralize shape knowledge; memoize derived data. |
| 10 | `Provider`, `useSelector`, `useDispatch`? | Provide store via Context; subscribe to a slice (re-render on change); get dispatch. |
| 11 | What is middleware? | `store => next => action` chain around dispatch for async/logging/etc. |
| 12 | Redux vs `useReducer`? | `useReducer` = local component state; Redux = global store with middleware/devtools/selectors/subscriptions. |
| 13 | Connected components vs hooks? | `connect` HOC (legacy) vs hooks (`useSelector`/`useDispatch`): preferred now. |
| 14 | Can you have multiple stores? | Possible but discouraged; use one store with multiple slices. |
| 15 | How is state initialized? | Reducer default params / `preloadedState`. |

## 8.2 Theory: Redux Toolkit & async (mid level)

| # | Question | Ideal answer |
|---|---|---|
| 16 | Why RTK? | Less boilerplate, safe defaults, Immer, async tools, devtools; official recommendation. |
| 17 | What does `configureStore` add? | Devtools, thunk, immutability & serializability checks (dev), combineReducers from object. |
| 18 | How does `createSlice` work? | Generates action creators + reducer from case-reducer map; uses Immer; `name/key` types. |
| 19 | Immer: how and rules? | Proxy drafts → immutable result; mutate or return, not both; use `current` to log. |
| 20 | `extraReducers` vs `reducers`? | `reducers` define this slice's actions; `extraReducers` respond to external actions (thunks, other slices). |
| 21 | `createAsyncThunk` lifecycle? | pending → fulfilled/rejected; `rejectWithValue`; `unwrap`; `condition`; `abort`. |
| 22 | Thunk vs saga? | Thunk: simple functions; saga: generators with powerful effects/cancellation; choose thunk/listeners for most. |
| 23 | What is RTK Query? | Data-fetching/caching layer with tags, hooks, dedupe, polling, optimistic updates. |
| 24 | Tags/invalidations? | Queries provide tags, mutations invalidate them → refetch. |
| 25 | `isLoading` vs `isFetching`? | First load without data vs any in-flight request. |
| 26 | Entity adapter? | Normalized state helpers + selectors. |
| 27 | `createSelector`? | Memoized selector via input selectors; prevents recompute/re-render. |
| 28 | Serializability check? | Warns on non-serializable values in actions/state (devtools/persist/time-travel concerns). |
| 29 | Listener middleware use cases? | Autosave, analytics, debounce, cross-feature reactions. |
| 30 | `prepare` callback? | Customize payload creation (ids/timestamps) keeping reducer pure. |

## 8.3 Theory: Advanced / senior

| # | Question | Ideal answer |
|---|---|---|
| 31 | How does `useSelector` decide to re-render? | Runs selector after each store update; compares result by `===` (or custom equality); uses `useSyncExternalStore`; re-renders if changed. |
| 32 | `useSyncExternalStore` & tearing? | React API for external stores ensuring consistent reads across a concurrent render; avoids tearing. |
| 33 | Explain middleware order issues. | First in array = outermost; order affects what each sees (thunk before logger → logger sees plain actions). |
| 34 | How to reset state on logout? | Root reducer wrapper returning `appReducer(undefined, action)` or each slice handles `loggedOut` via `extraReducers`; also reset RTKQ via `api.util.resetApiState()`. |
| 35 | How to avoid stale closures/getState pitfalls in thunks? | Read `getState()` at the time you need it (after awaits); don't capture state before async gaps. |
| 36 | Why are non-serializable values discouraged? | Break devtools, persistence, SSR hydration, replay; use IDs/plain data; ignore checks selectively. |
| 37 | Race conditions with thunks? | Use `condition`, `signal`/abort, compare `requestId`, or RTKQ (per-key dedupe). |
| 38 | How would you scale Redux for 50 engineers? | Feature slices, ownership boundaries, lint rules, typed hooks, conventions (Style Guide), code-split reducers, shared API layer, contract tests, devtools in QA, docs. |
| 39 | How do you handle form state? | Local/form library; Redux only for multi-step/shared drafts; submit via thunk/mutation. |
| 40 | Redux in React Server Components world? | Client-only; fetch in RSC; use Redux for shared client state; per-request store for SSR; avoid global singletons on server. |
| 41 | What are `getDefaultMiddleware` pitfalls? | Passing `middleware: [..]` array replaces defaults; use callback + `concat/prepend`. |
| 42 | Optimistic update strategies? | RTKQ `onQueryStarted` + `updateQueryData`/undo; thunk pending/rejected snapshot by requestId; or invalidate after success. |
| 43 | How do you keep `useSelector` cheap for huge lists? | Normalize, select ids, memo rows with `selectById`, avoid selecting arrays, virtualize. |
| 44 | When store shape changes in persisted apps? | Versioned migrations; validate; fallback to defaults. |
| 45 | Single store: bottleneck? | Dispatch is cheap; cost is selectors/re-renders; design subscriptions properly; split slices; don't put high-frequency ephemeral data in it. |

## 8.4 Coding bank (with solutions)

### C1. `createSelector` (memoize)

```js
export function createSelectorLite(inputSelectors, resultFn) {
  let lastInputs = null, lastResult;
  return function selector(...args) {
    const nextInputs = inputSelectors.map((s) => s(...args));
    if (lastInputs && nextInputs.every((v, i) => Object.is(v, lastInputs[i]))) return lastResult;
    lastInputs = nextInputs;
    return (lastResult = resultFn(...nextInputs));
  };
}
```
*Why:* returns the **same reference** while input selector results are identical → `useSelector` won't re-render. *Follow-up:* parameterized selectors need per-key caches (WeakMap/LRU) → Reselect's `weakMapMemoize`.

### C2. `createSlice` lite (Immer-based)

```js
import { produce } from "immer";
export function createSliceLite({ name, initialState, reducers }) {
  const actions = {}, handlers = {};
  for (const [key, fn] of Object.entries(reducers)) {
    const type = `${name}/${key}`;
    actions[key] = Object.assign((payload) => ({ type, payload }), { type });  // creator with .type
    handlers[type] = fn;
  }
  const reducer = (state = initialState, action) => {
    const h = handlers[action.type];
    return h ? produce(state, (draft) => h(draft, action)) : state;
  };
  return { name, actions, reducer };
}
```

### C3. `createAsyncThunk` lite

```js
export function createAsyncThunkLite(prefix, payloadCreator) {
  const thunk = (arg) => async (dispatch, getState) => {
    const requestId = crypto.randomUUID();
    const meta = { arg, requestId };
    dispatch({ type: `${prefix}/pending`, meta });
    try {
      const payload = await payloadCreator(arg, { dispatch, getState, requestId });
      const done = { type: `${prefix}/fulfilled`, payload, meta };
      dispatch(done); return done;
    } catch (e) {
      const fail = { type: `${prefix}/rejected`, error: { message: e.message }, meta };
      dispatch(fail); return fail;                      // like RTK: dispatched promise resolves
    }
  };
  thunk.pending = `${prefix}/pending`; thunk.fulfilled = `${prefix}/fulfilled`; thunk.rejected = `${prefix}/rejected`;
  return thunk;
}
```

### C4. `bindActionCreators`

```js
export const bindActionCreators = (creators, dispatch) =>
  typeof creators === "function"
    ? (...a) => dispatch(creators(...a))
    : Object.fromEntries(Object.entries(creators).map(([k, fn]) => [k, (...a) => dispatch(fn(...a))]));
```

### C5. `normalize` (nested → entities)

```js
function normalizePosts(posts) {
  const entities = { posts: {}, users: {}, comments: {} };
  const ids = [];
  for (const p of posts) {
    ids.push(p.id);
    entities.users[p.author.id] = p.author;
    const commentIds = p.comments.map((c) => {
      entities.users[c.author.id] = c.author;
      entities.comments[c.id] = { ...c, author: c.author.id };
      return c.id;
    });
    entities.posts[p.id] = { ...p, author: p.author.id, comments: commentIds };
  }
  return { ids, entities };
}
```
*Why:* single copy of each user; O(1) updates; consistent UI across views.

### C6. Undo/redo → §7.3. Middleware (`logger`, `thunk`, `applyMiddleware`) → §1.5.2. `useSelector` → §1.5.2.

### C7. Predict the output (middleware order)

```js
const a = () => (next) => (action) => { console.log("a before"); const r = next(action); console.log("a after"); return r; };
const b = () => (next) => (action) => { console.log("b before"); const r = next(action); console.log("b after"); return r; };
const store = createStore(reducer, applyMiddleware(a, b));
store.dispatch({ type: "x" });
```
**Output:** `a before, b before, (reducer runs), b after, a after`: an **onion/stack** (first middleware is outermost).

### C8. Rate-limit/throttle middleware → §7.1. Debounce middleware → §1.5.5.

### C9. Bug hunt (find & fix)

```js
// 1) Mutation
case "todos/toggled": { const t = state.find(t => t.id === action.id); t.done = !t.done; return state; }
// FIX: return state.map(t => t.id === action.id ? { ...t, done: !t.done } : t);

// 2) New array each time
const todos = useSelector((s) => s.todos.filter((t) => !t.done));
// FIX: createSelector or select s.todos then filter with useMemo

// 3) Forgot to call thunk creator
dispatch(fetchUsers);          // dispatches the function reference → thunk factory not invoked
// FIX: dispatch(fetchUsers());

// 4) Non-serializable in state
state.createdAt = new Date();  // warns
// FIX: Date.now() or toISOString()

// 5) Mutate AND return in createSlice
reducers: { add(state, a) { state.items.push(a.payload); return state; } }   // OK (returning the draft is allowed)
reducers: { add(state, a) { state.items.push(a.payload); return { ...state, x: 1 }; } } // ERROR: both
// FIX: pick one approach

// 6) RTKQ not working
configureStore({ reducer: { [api.reducerPath]: api.reducer } });   // missing middleware
// FIX: middleware: g => g().concat(api.middleware)

// 7) Stale state in thunk
const { token } = getState().auth;  await refresh();  fetch(url, { headers: { token } });   // old token
// FIX: read getState() again after the await.

// 8) Random in reducer
case "added": return [...state, { id: Math.random(), ...action.payload }];
// FIX: generate id in action creator or `prepare`.
```

## 8.5 Machine-coding rounds with Redux

### M1. Shopping cart (RTK Query + slice + persistence + optimistic)

**Spec:** Product list (API), add to cart, change qty, remove, total with coupon, persist cart, optimistic "like" on products, loading/error states, accessible.

**Solution skeleton (key parts):**

```js
// api: products + like mutation (optimistic)
export const shopApi = createApi({
  reducerPath: "shopApi",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Product"],
  endpoints: (b) => ({
    getProducts: b.query({ query: () => "/products", providesTags: (r = []) => [...r.map(({ id }) => ({ type: "Product", id })), { type: "Product", id: "LIST" }] }),
    likeProduct: b.mutation({
      query: (id) => ({ url: `/products/${id}/like`, method: "POST" }),
      async onQueryStarted(id, { dispatch, queryFulfilled }) {
        const patch = dispatch(shopApi.util.updateQueryData("getProducts", undefined, (draft) => {
          const p = draft.find((x) => x.id === id); if (p) { p.liked = !p.liked; p.likes += p.liked ? 1 : -1; }
        }));
        try { await queryFulfilled; } catch { patch.undo(); }
      },
    }),
  }),
});

// cart slice: normalized by id + coupon
const cartSlice = createSlice({
  name: "cart",
  initialState: { items: {}, coupon: null },
  reducers: {
    added(state, { payload: p }) { const i = state.items[p.id]; i ? (i.qty += 1) : (state.items[p.id] = { id: p.id, name: p.name, price: p.price, qty: 1 }); },
    qtyChanged(state, { payload: { id, qty } }) { qty <= 0 ? delete state.items[id] : (state.items[id].qty = qty); },
    couponApplied(state, { payload }) { state.coupon = payload; },     // e.g. { code: "SAVE10", pct: 10 }
    cleared: () => ({ items: {}, coupon: null }),
  },
});

export const selectSubtotal = createSelector([(s) => s.cart.items], (items) => Object.values(items).reduce((t, i) => t + i.price * i.qty, 0));
export const selectTotal = createSelector([selectSubtotal, (s) => s.cart.coupon], (sub, c) => +(sub * (1 - (c?.pct ?? 0) / 100)).toFixed(2));
```

**Talking points:** server vs client state split; entity-level tags; normalized cart; derived totals via memoized selectors; persistence via listener (debounced); a11y (`aria-live` for cart count); tests (reducer, selector, component with preloaded state, MSW).

### M2. Kanban board (normalized, drag & drop, undo)
- State: `{ columns: {byId, order}, cards: {byId} }`; `cardMoved({cardId, from, to, index})` handled immutably; selectors: `selectCardsByColumn`; list renders ids; undo via `undoable`; optimistic move with rollback on server failure; throttle persistence.

### M3. Notification/toast system
- Slice with queue `[{id, type, message}]`; `toastShown` with `prepare` (nanoid); **listener** auto-dismisses after N seconds (`delay`); selector for visible toasts; `role="status"/aria-live`.

## 8.6 System-design style question

> [!question] "Design the client state architecture for a Netflix-style web app (profiles, browse rows, search, playback, continue watching, notifications)."
> **Ideal outline:**
> 1. **Classify state:**
>    - *Server cache*: catalog rows, titles, search results, continue watching → **RTK Query** (tags per title/profile; prefetch next rows; infinite scroll via `merge`).
>    - *Session/profile*: active profile, auth → slice (+ httpOnly cookies for tokens).
>    - *Preferences*: language, subtitles, autoplay → persisted slice.
>    - *Playback*: current time/buffer (**high-frequency**) → refs/local player state, **not Redux**; dispatch only discrete events (`playbackStarted`, `progressCheckpointed` every ~15 s via listener → API).
>    - *UI*: hover cards, modals → local state; *URL*: route, title id, search query → router.
>    - *Notifications*: slice + listener for auto-dismiss.
> 2. **Performance:** virtualized rows/carousels; `selectFromResult`; normalized titles; code-split routes & reducers; image prefetch; avoid global state for hover.
> 3. **Resilience:** error boundaries per row; retry/backoff; optimistic "my list" toggles with rollback; offline queue via listener.
> 4. **Consistency:** invalidate "continue watching" on playback checkpoint; `resetApiState` on profile switch.
> 5. **Observability/testing:** devtools in QA, analytics middleware, MSW tests, contract tests.
> 6. **Trade-offs:** Redux vs Zustand for the small client slices (could be lighter); chosen RTKQ for cache semantics; discuss when RSC/SSR would shift server-state responsibility.

## 8.7 Behavioral / judgment questions

- *"Tell me about a time you simplified state management."* → Show classification of state, removed duplication (server data in slices), introduced RTK Query/selectors, measured fewer renders/bugs.
- *"How do you convince a team to adopt/skip Redux?"* → Criteria: size, complexity, team conventions, debugging needs; propose a pilot on one feature; measure.
- *"What would you do if the Redux store became a dumping ground?"* → Audit by state category; move local/UI/server state out; enforce feature boundaries and lint rules.
- *"What are Redux's downsides?"* → Indirection, boilerplate (reduced), misuse for all state, over-subscription if selectors are sloppy.

## 8.8 Answering framework (for any Redux question)

1. **Define** it in one sentence. 2. **Why** it exists (problem). 3. **How** it works (flow/diagram). 4. **Example** (tiny code). 5. **Trade-offs/pitfalls.** 6. **Alternative** & when you'd choose it. Practicing this structure makes answers feel senior.


## 8.9 Additional Questions for the Syllabus Topics

| # | Question | Ideal answer (condensed) |
|---|---|---|
| 46 | Flux vs MVC? | MVC (client) = many models/views with multi-directional/two-way updates and cascades; Flux = unidirectional Action → Dispatcher → Store → View with named changes. |
| 47 | Redux vs Flux? | One store, no dispatcher, pure reducers, immutable state, middleware. |
| 48 | Redux vs Context vs Zustand? | See §1.6: classify state; Context = DI w/o selectors; Zustand = lean selector store; RTK = conventions + devtools + middleware + RTKQ. |
| 49 | What's in `getDefaultMiddleware`? | thunk (always) + dev-only immutability, serializability and action-creator checks. |
| 50 | How do you reset all state on logout? | Root reducer wrapper (`undefined` state) or each slice handles `loggedOut`; plus `api.util.resetApiState()`. |
| 51 | `reducers` vs `extraReducers`? | Own actions (creators generated) vs external actions (thunks, other slices, RTKQ) via builder. |
| 52 | Why can't reducers do async? | Purity/determinism; replay and time-travel; Promise can't be state; effects go to middleware. |
| 53 | Saga vs thunk vs observable? | Imperative functions vs generator effects-as-data vs RxJS streams; prefer thunks + RTKQ + listeners today. |
| 54 | Why normalize? | Dedup, O(1) updates/lookups, consistency, fewer re-renders; denormalize with selectors. |
| 55 | `addOne` vs `setOne` vs `upsertOne`? | Insert-if-absent vs replace/insert vs insert/merge. |
| 56 | Why does `useSelector` re-render? | New reference from selector, too-broad selection, or parent cascade; fix with memoized selectors, primitives, `shallowEqual`. |
| 57 | Shallow vs reference vs deep equality? | `===` O(1) (default for `useSelector`); shallow compares one level of references (`shallowEqual`, `React.memo`); deep is O(n) and avoided. |
| 58 | Why is reference equality enough in Redux? | Immutable updates + structural sharing give new refs only on changed paths. |
| 59 | Why RTK Query over thunks? | Declarative server-state cache: dedupe, tags, polling, optimistic updates, generated hooks. |
| 60 | Queries vs mutations? | Cached reads with `providesTags` vs triggered writes with `invalidatesTags`. |
| 61 | How do tags work? | Providers declare tags; mutations invalidate; subscribed matching queries refetch. |
| 62 | `isLoading` vs `isFetching` vs `currentData`? | First load / any request / data for current args only. |
| 63 | How do you keep a WebSocket out of Redux state? | Closure in middleware; actions describe events; reducers pure. |
| 64 | How to avoid duplicate chat messages? | Idempotent reducers keyed by server id; clientId→id reconciliation; seq ordering; resume from last seq. |
| 65 | How does time-travel debugging work? | DevTools wraps reducer, stores action log + computed states, replays on jump/skip; requires purity. |
| 66 | How do you test a thunk? | Real store + mocked network; assert pending state synchronously, final state after await, `unwrap` for errors. |
| 67 | Why not mock `useSelector` in tests? | Tests implementation, brittle; use real store + `preloadedState`. |
| 68 | Optimistic update patterns? | RTKQ `onQueryStarted` + `updateQueryData` + undo; thunk pending/rejected with temp ids and rollback. |


---

# Chapter 9 - Projects Plan and Cheat-Sheet


## 9.1 Projects (build in this order)

| # | Project | Concepts mastered | Stretch |
|---|---|---|---|
| 1 | **Mini-Redux library + tests** | createStore, combineReducers, middleware, thunk, bindings | Add `replaceReducer`, devtools-like action log |
| 2 | **Todo app (vanilla Redux)** | actions, reducers, selectors, react-redux | Convert to RTK; compare LOC |
| 3 | **Todo/Notes app (RTK)** | createSlice, prepare, selectors, entity adapter, persistence via listener | Undo/redo |
| 4 | **E-commerce (RTK Query)** | queries/mutations, tags, optimistic like, cart slice, coupon selectors | Reauth baseQuery, prefetch, code-split reducers |
| 5 | **Kanban / Trello clone** | normalization, drag & drop events, optimistic moves, undo | Real-time sync with websockets (`onCacheEntryAdded`) |
| 6 | **Chat app** | streaming cache updates, listener middleware, notifications | Offline queue + retry |
| 7 | **Next.js app with per-request store** | SSR hydration, store factory | Mix RSC data + Redux client state |

## 9.2 Machine-Coding Drill List (timed, 45-60 min each)

| # | Drill | Must demonstrate |
|---|---|---|
| 1 | **E-commerce cart** (§6.2) | Normalized cart, cents, coupon/tax/shipping selectors, persistence, reconciliation, tests |
| 2 | **Nested comments** (§6.3) | `childIds` tree, recursive memoized component, optimistic reply, cascade delete |
| 3 | **Live chat** (§6.4) | WebSocket middleware, optimistic send, dedupe/resume, unread, reconnect |
| 4 | **Kanban board** | Normalized columns/cards, move action, optimistic move, undo |
| 5 | **Notifications/toasts** | Slice queue + listener auto-dismiss + `aria-live` |
| 6 | **Infinite feed** | RTKQ `merge`/`forceRefetch`, virtualization, prefetch |
| 7 | **Todo with undo/redo + persistence** | `undoable` reducer, listener persistence |
| 8 | **Search with debounce + cancel** | Listener `cancelActiveListeners` + `delay`, RTKQ lazy query |

**For each drill:** (1) draw the state shape first, (2) list actions as events, (3) write selectors, (4) build components with narrow subscriptions, (5) add edge cases, (6) write reducer + integration tests, (7) narrate trade-offs.

## 9.3 Mastery checklist ✅

**Fundamentals**
- [ ] I can explain the 3 principles and draw the data-flow diagram.
- [ ] I can write reducers without mutation and explain why.
- [ ] I can implement `createStore`, `combineReducers`, `applyMiddleware`, thunk from memory.

**Redux Toolkit**
- [ ] I can set up a store with `configureStore`, slices, typed hooks.
- [ ] I understand Immer rules and can debug drafts (`current`).
- [ ] I can write memoized selectors and normalized entity state.

**Async**
- [ ] I can pick between thunk / RTK Query / listener / saga and justify it.
- [ ] I can build RTKQ endpoints with tags, optimistic updates, auth refresh.
- [ ] I can handle races, cancellation, and error shapes.

**Advanced**
- [ ] I can diagnose and fix re-render problems.
- [ ] I can design a store shape for a large app and defend it.
- [ ] I can do persistence, undo/redo, lazy reducers, SSR-safe stores.

**Testing & interview**
- [ ] I test reducers, thunks, and components with a real store + MSW.
- [ ] I can answer all Chapter 8 questions aloud in structured form.
- [ ] I can complete a cart/kanban machine-coding round in 45-60 min.

## 9.4 Master cheat-sheet

| Concept | One-liner |
|---|---|
| Store | `getState`, `dispatch`, `subscribe`; one per app |
| Action | `{type: "domain/event", payload}`: describes *what happened* |
| Reducer | Pure `(state, action) => next`; same ref when unchanged |
| Middleware | `api => next => action`; wraps dispatch; async/logging/analytics |
| Enhancer | Wraps `createStore`; `applyMiddleware` is one |
| RTK `configureStore` | Store + devtools + thunk + dev checks |
| `createSlice` | Actions + reducer + selectors from case reducers (Immer) |
| Immer | Mutate draft **or** return new; never both |
| `prepare` | Impure payload creation (ids/time) outside reducer |
| `createSelector` | Memoized derived data → stable references |
| `createEntityAdapter` | `{ids, entities}` + CRUD + selectors |
| `createAsyncThunk` | pending/fulfilled/rejected; `rejectWithValue`; `unwrap`; `condition` |
| RTK Query | Server-state cache: tags, dedupe, polling, optimistic updates |
| Listener middleware | Reactive side effects: debounce, autosave, analytics |
| `useSelector` | Subscribe to selected value; re-render on `!==` change |
| Typed hooks | `useDispatch.withTypes`, `useSelector.withTypes` |
| SSR | New store per request; serializable preloaded state |
| What not to store | Local UI, form inputs, refs, derived data, high-frequency values, non-serializable |

## 9.5 Study resources (search by these exact names)
- **Official docs:** redux.js.org (Essentials → Fundamentals → Style Guide → Usage Guides), redux-toolkit.js.org (incl. RTK Query).
- **Tutorials:** "Redux Essentials" (RTK-first, build with a real app) and "Redux Fundamentals" (core concepts); read **"Redux Style Guide"** fully; Mark Erikson's blog posts on Redux/RTK design decisions ("Idiomatic Redux", "Why Redux Toolkit is how you should write Redux").
- **Source reading:** the `createStore`, `combineReducers`, `applyMiddleware` source in the Redux repo is ~300 lines; reading it after §1.5 cements everything.
- **Practice:** re-implement each module without looking, then explain aloud; do timed machine-coding rounds weekly.

> [!success] You're ready when…
> You can take any state-management requirement, classify the state, choose the right tool (RTK Query / slice / listener / local), implement it cleanly with tests, and explain trade-offs, including *when not to use Redux*. That judgment, not API memorization, is what top-tier interviews reward.
