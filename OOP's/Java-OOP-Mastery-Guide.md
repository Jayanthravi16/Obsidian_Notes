---
title: "Java OOP Mastery Guide — FAANG/MANGO Interview Edition"
tags: [java, oop, interview, sde, fde, faang, system-design, lld]
aliases: [Java OOP, OOP Interview Guide]
cssclasses: [wide-page]
status: study-in-progress
---

# ☕ Java OOP Mastery Guide
### From "I know the definitions" to "I think like a design engineer"

> [!abstract] How to use this guide
> Every concept follows the same **5-step teaching loop**:
> 1. **🧠 Theory**: what it is, in plain language
> 2. **🌍 Real-world analogy**: the thing you will say in the interview
> 3. **💻 Code**: runnable Java
> 4. **⚙️ Under the hood**: what the JVM does (this is what separates you from 90% of candidates)
> 5. **🎤 Interview angle**: questions, traps, and "stand-out" answers
>
> Read it once end to end, then revisit the **🎯 Trap Questions** and **🎤 Stand-out Answers** sections before every interview.

> [!tip] The interview mindset
> FAANG/MANGO interviewers do **not** want definitions. They want to see that you:
> - Explain a concept with a **real system** (Uber, Netflix, UPI, Swiggy, Amazon)
> - Know the **"why"** (what problem does this solve?)
> - Know the **trade-offs** (inheritance vs composition, abstract class vs interface)
> - Can **spot bugs/traps** in 10 lines of code
> - Can apply OOP in **LLD/machine-coding** rounds

---

## 📑 Table of Contents

1. [[#1. Why OOP? The Big Picture]]
2. [[#2. Classes, Objects & Memory]]
3. [[#3. Constructors, `this`, `static`, Initialization Order]]
4. [[#4. Pillar 1 — Encapsulation]]
5. [[#5. Pillar 2 — Abstraction]]
6. [[#6. Pillar 3 — Inheritance]]
7. [[#7. Pillar 4 — Polymorphism]]
8. [[#8. Method Overloading (Compile-time Polymorphism)]]
9. [[#9. Method Overriding (Runtime Polymorphism)]]
10. [[#10. Interfaces in Depth]]
11. [[#11. Abstract Class vs Interface]]
12. [[#12. Relationships: Association, Aggregation, Composition]]
13. [[#13. The `Object` Class: equals, hashCode, toString]]
14. [[#14. `final`, `super`, Inner Classes, Casting]]
15. [[#15. Modern Java OOP: Records, Sealed, Enums, Pattern Matching]]
16. [[#16. SOLID Principles]]
17. [[#17. Design Patterns You Must Know]]
18. [[#18. Coupling, Cohesion, Immutability]]
19. [[#19. 🎯 Trap Questions: Predict the Output]]
20. [[#20. 🎤 Stand-out Interview Answers]]
21. [[#21. Capstone LLD: Parking Lot]]
22. [[#22. Cheat Sheet & Final Checklist]]

---

# 1. Why OOP? The Big Picture

## 🧠 Theory

**Object-Oriented Programming (OOP)** is a paradigm where you model software as a collection of **objects** that combine **state (data)** and **behavior (methods)** and **collaborate by sending messages** (calling methods) to each other.

| Procedural (C style) | Object-Oriented (Java style) |
|---|---|
| Functions operate on **separate** data | Data + functions **bundled** in objects |
| Global/shared data → easy to corrupt | Data **protected** behind an interface |
| Change data format → fix everywhere | Change internals → callers unaffected |
| Hard to scale to millions of LOC | Models real-world entities, scales with teams |

## 🌍 Real-world analogy

> *"Think of Uber. There's a `Rider`, a `Driver`, a `Trip`, a `PaymentMethod`. Each has its own data and rules. The Rider doesn't reach into the Driver's wallet. They interact via well-defined actions: `requestRide()`, `acceptTrip()`, `pay()`. That's OOP: **independent objects collaborating through contracts**."*

## The 4 Pillars at a glance

```mermaid
%%{init: {'theme':'base','themeVariables':{
  'cScale0':'#4c1d95','cScaleLabel0':'#ffffff',
  'cScale1':'#1d4ed8','cScaleLabel1':'#ffffff',
  'cScale2':'#047857','cScaleLabel2':'#ffffff',
  'cScale3':'#b45309','cScaleLabel3':'#ffffff',
  'cScale4':'#be123c','cScaleLabel4':'#ffffff',
  'cScale5':'#0e7490','cScaleLabel5':'#ffffff',
  'lineColor':'#94a3b8'
}}}%%
mindmap
  root((OOP))
    Encapsulation
      Hide data
      Expose behavior
      private + getters/setters
    Abstraction
      Hide complexity
      Show essentials
      interface / abstract class
    Inheritance
      IS-A
      Reuse code
      extends
    Polymorphism
      Many forms
      Compile-time: Overloading
      Runtime: Overriding
```

| Pillar | One-liner | Solves |
|---|---|---|
| **Encapsulation** | Bundle data + methods, restrict direct access | Data corruption, tight coupling |
| **Abstraction** | Expose *what*, hide *how* | Complexity |
| **Inheritance** | Child acquires parent's properties/behavior | Code duplication |
| **Polymorphism** | Same call, different behavior | Rigid `if-else` chains, extensibility |

> [!warning] Classic confusion
> **Encapsulation** = *hiding data* (implementation level, "how it's protected").
> **Abstraction** = *hiding complexity* (design level, "what it offers").
> Say this crisply in an interview: *"Abstraction is about the **outside view**, Encapsulation is about the **inside protection**."*

---

# 2. Classes, Objects & Memory

## 🧠 Theory

- **Class** = blueprint/template (no memory for instance data until used).
- **Object** = an instance of a class; has **identity**, **state**, **behavior**.
- **Reference variable** = a handle (pointer-like) to an object. It is **not** the object.

## 💻 Code

```java
public class Car {
    // STATE (instance variables / fields)
    private String model;
    private int speed;

    // BEHAVIOR (methods)
    public void accelerate(int delta) {
        speed += delta;
    }

    public int getSpeed() { return speed; }
}

public class Main {
    public static void main(String[] args) {
        Car c1 = new Car();   // object created on the HEAP
        Car c2 = c1;          // c2 points to the SAME object (reference copy)
        c2.accelerate(50);
        System.out.println(c1.getSpeed()); // 50 → c1 and c2 are aliases
    }
}
```

## ⚙️ Under the hood: JVM memory

```mermaid
flowchart LR
  subgraph STACK["🧵 Stack (per thread)"]
    c1["c1 → 0x1A"]
    c2["c2 → 0x1A"]
  end
  subgraph HEAP["🗃️ Heap (shared)"]
    obj["Car object @0x1A<br/>model=null<br/>speed=50"]
  end
  subgraph META["📚 Metaspace"]
    cls["Car.class metadata<br/>method table, static vars*"]
  end
  c1 --> obj
  c2 --> obj
  obj -.class pointer.-> cls
```

- **Stack**: local variables & references, method call frames. Auto-cleaned on method return.
- **Heap**: all objects. Garbage Collector reclaims unreachable ones.
- **Metaspace** (Java 8+): class metadata, method bytecode, runtime constant pool. (Static variables live with the class's `Class` object, in the heap in modern JVMs.)

> [!question]- 🎤 "Java is pass-by-value or pass-by-reference?"
> **Always pass-by-value.** For objects, the *value passed is the reference (address) itself*, copied. So:
> - Mutating the object through the copied reference → **visible** to the caller.
> - Reassigning the parameter (`p = new Car()`) → **not visible** to the caller.
>
> ```java
> static void change(Car p) { p.accelerate(10); p = new Car(); }
> // Caller's car speed increased by 10, but caller's reference still points to the original car.
> ```

---

# 3. Constructors, `this`, `static`, Initialization Order

## 3.1 Constructors

### 🧠 Theory
A **constructor** initializes a new object. Same name as class, **no return type**, called automatically by `new`.

| Type | Description |
|---|---|
| **Default** | Compiler-supplied no-arg ctor, *only if you write none* |
| **No-arg** | You write it explicitly |
| **Parameterized** | Takes args to set initial state |
| **Copy** | Convention (not built-in like C++): `Car(Car other)` |
| **Private** | Used in Singleton, utility classes, factories |

> [!important]
> - Constructors are **NOT inherited**, and **can't be overridden** (but can be overloaded).
> - Constructors **can't be** `static`, `final`, `abstract`.
> - If you define **any** constructor, the compiler **won't** generate the default one.
> - First line of every constructor is implicitly `super();` unless you write `this(...)` or `super(...)`.

### 💻 Constructor chaining

```java
public class Employee {
    private final String name;
    private final String dept;
    private final double salary;

    public Employee(String name) {
        this(name, "General");            // chain to 2-arg
    }
    public Employee(String name, String dept) {
        this(name, dept, 50_000);         // chain to 3-arg (the "master" constructor)
    }
    public Employee(String name, String dept, double salary) {
        this.name = name;                 // `this.` disambiguates field vs param
        this.dept = dept;
        this.salary = salary;
    }
}
```

**Interview tip:** funnel all constructors into **one master constructor** so validation lives in one place (DRY).

## 3.2 The `this` keyword

| Use | Example |
|---|---|
| Refer to current object's field | `this.name = name;` |
| Call another constructor | `this(name, "General");` (must be first statement) |
| Pass current object | `register(this);` |
| Return current object (fluent/builder) | `return this;` |

## 3.3 The `static` keyword

> *"`static` means **belongs to the class, not to any instance**."*

| Static member | Memory | Access |
|---|---|---|
| Variable | One copy shared by all instances | `ClassName.var` |
| Method | No `this`; can't touch instance members directly | `ClassName.method()` |
| Block | Runs **once**, when class is loaded | n/a |
| Nested class | Doesn't need outer instance | `Outer.Nested` |

```java
class Counter {
    static int totalCreated = 0;   // shared
    int id;                        // per-object
    Counter() { id = ++totalCreated; }
}
```

> [!bug] Why can't a static method access instance variables?
> Because a static method may be called **without any object**; there is no `this`, so *which* object's field would it read?

## 3.4 Initialization Order (💎 favourite interview puzzle)

```mermaid
flowchart TD
  A["1. Parent static variables & static blocks (once, at class load)"] --> B["2. Child static variables & static blocks (once)"]
  B --> C["3. Parent instance variables & instance init blocks"]
  C --> D["4. Parent constructor body"]
  D --> E["5. Child instance variables & instance init blocks"]
  E --> F["6. Child constructor body"]
```

```java
class Parent {
    static { System.out.println("1. Parent static"); }
    { System.out.println("3. Parent instance block"); }
    Parent() { System.out.println("4. Parent constructor"); }
}
class Child extends Parent {
    static { System.out.println("2. Child static"); }
    { System.out.println("5. Child instance block"); }
    Child() { System.out.println("6. Child constructor"); }
}
public class Demo {
    public static void main(String[] args) {
        new Child();
        System.out.println("---- second object ----");
        new Child();   // static blocks DO NOT run again
    }
}
```

**Output**
```
1. Parent static
2. Child static
3. Parent instance block
4. Parent constructor
5. Child instance block
6. Child constructor
---- second object ----
3. Parent instance block
4. Parent constructor
5. Child instance block
6. Child constructor
```

---

# 4. Pillar 1 — Encapsulation

## 🧠 Theory
**Encapsulation** = bundling **data and the methods that operate on it** into one unit (class) **and restricting direct access** to the data, so the object **controls how its state changes**.

How in Java: `private` fields + `public` methods that enforce **invariants** (rules that must always be true).

## 🌍 Real-world analogies

> [!example] 💊 The medicine capsule
> The capsule hides a mix of chemicals inside. You can't (and shouldn't) touch the powder; you just swallow the capsule. The shell **protects the contents** and **controls how they're delivered**.

> [!example] 🏧 The ATM / your bank account
> You can't walk into the bank's database and edit your balance. You can only call `deposit()`, `withdraw()`, `checkBalance()`. The bank enforces: *"balance can never go negative", "daily limit is ₹50,000"*. **Those rules live inside the account object.**

## 💻 Code: Broken vs Encapsulated

❌ **Without encapsulation**
```java
class BadAccount { public double balance; }

BadAccount a = new BadAccount();
a.balance = -1_000_000;   // 💥 invalid state; nobody can stop this
```

✅ **With encapsulation (production-quality)**
```java
import java.math.BigDecimal;
import java.util.*;

public class BankAccount {
    private final String accountId;
    private BigDecimal balance;                       // never use double for money!
    private final List<String> history = new ArrayList<>();

    public BankAccount(String accountId, BigDecimal openingBalance) {
        if (openingBalance.signum() < 0)
            throw new IllegalArgumentException("Opening balance cannot be negative");
        this.accountId = Objects.requireNonNull(accountId);
        this.balance = openingBalance;
    }

    public void deposit(BigDecimal amount) {
        requirePositive(amount);
        balance = balance.add(amount);
        history.add("DEPOSIT " + amount);
    }

    public void withdraw(BigDecimal amount) {
        requirePositive(amount);
        if (balance.compareTo(amount) < 0)
            throw new IllegalStateException("Insufficient funds");
        balance = balance.subtract(amount);
        history.add("WITHDRAW " + amount);
    }

    public BigDecimal getBalance() { return balance; }          // BigDecimal is immutable → safe
    public String getAccountId()   { return accountId; }        // read-only: no setter!

    public List<String> getHistory() {
        return Collections.unmodifiableList(history);           // 🛡️ don't leak internal mutable state
    }

    private void requirePositive(BigDecimal amt) {              // private helper = hidden implementation
        if (amt.signum() <= 0) throw new IllegalArgumentException("Amount must be positive");
    }
}
```

### What makes this "interview-grade" encapsulation?
- ✅ Fields are `private`; the `balance` can change **only** via validated methods.
- ✅ **No setter for `accountId`**: identity is immutable. *Don't blindly generate getters/setters for everything.*
- ✅ **Defensive copy / unmodifiable view** for collections → prevents *representation exposure*.
- ✅ Used `BigDecimal` for money (floating-point errors).
- ✅ Validation helper is `private`: callers can't depend on it.

## Access Modifiers (must memorize)

| Modifier | Same class | Same package | Subclass (other pkg) | Everywhere |
|---|:---:|:---:|:---:|:---:|
| `private` | ✅ | ❌ | ❌ | ❌ |
| *(default / package-private)* | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ (via inheritance) | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

## 🎤 Interview angle

> [!question]- Q: "If getters and setters just return/assign the field, how is that encapsulation? Why not make the field public?"
> **Stand-out answer:** *"Plain getters/setters alone are weak encapsulation. The real value is that the class **owns its invariants**. By going through a method, I can add validation, logging, lazy-loading, thread-safety, or change the internal representation (say, store paise as `long` instead of rupees as `BigDecimal`) **without breaking any caller**. A public field is a permanent public contract. A method is a replaceable one. And ideally I avoid setters entirely and expose **behavior** (`withdraw`) instead of **data mutation** (`setBalance`). That's the 'Tell, Don't Ask' principle."*

> [!question]- Q: "How do you make a class fully encapsulated AND immutable?"
> `final` class, `private final` fields, no setters, initialize via constructor, **defensive copies** of mutable inputs and outputs. (See [[#18. Coupling, Cohesion, Immutability]].)

> [!question]- Q: "What is a *leaky* encapsulation?"
> Returning a reference to an internal mutable object (e.g. `return this.list;`). The caller can then mutate your internals. Fix: return a copy or an unmodifiable view.

---

# 5. Pillar 2 — Abstraction

## 🧠 Theory
**Abstraction** = exposing **what an object does** while hiding **how it does it**. You program against a **contract**, not an implementation.

In Java, achieved via:
- **Interfaces** (100% contract, plus default/static methods)
- **Abstract classes** (partial implementation + contract)

## 🌍 Real-world analogies

> [!example] 🚗 Driving a car
> You use the steering wheel, accelerator and brake. You don't need to know about fuel injection, ECU, or gear ratios. The **dashboard is the abstraction**. A Tesla and a Maruti have totally different internals, but *the same driving interface*.

> [!example] 📱 UPI payment (Indian-context gold)
> You call "Pay ₹500 to Ramesh". Behind that single action: bank switch, NPCI routing, fraud checks, settlement, notifications. You don't see any of it. And whether you use PhonePe, GPay or Paytm, **the abstraction `pay()` is the same**.

## 💻 Code: Abstraction with interface

```java
// The CONTRACT: callers depend only on this
public interface PaymentMethod {
    PaymentResult pay(double amount);
}

public class UpiPayment implements PaymentMethod {
    private final String upiId;
    public UpiPayment(String upiId) { this.upiId = upiId; }

    @Override
    public PaymentResult pay(double amount) {
        // hidden complexity: VPA validation, NPCI call, PIN auth ...
        return PaymentResult.success("UPI:" + upiId);
    }
}

public class CreditCardPayment implements PaymentMethod {
    private final String cardNumber;
    public CreditCardPayment(String cardNumber) { this.cardNumber = cardNumber; }

    @Override
    public PaymentResult pay(double amount) {
        // hidden complexity: 3-D Secure, tokenization, issuer bank call ...
        return PaymentResult.success("CARD:****" + cardNumber.substring(cardNumber.length() - 4));
    }
}

public record PaymentResult(boolean ok, String reference) {
    static PaymentResult success(String ref) { return new PaymentResult(true, ref); }
}

// CLIENT: totally unaware of which payment method it is
public class CheckoutService {
    public PaymentResult checkout(PaymentMethod method, double total) {
        return method.pay(total);   // ← abstraction in action
    }
}
```

## 💻 Code: Abstraction with abstract class (Template Method)

When subclasses share **common steps** but differ in **some steps**:

```java
public abstract class DataExporter {

    // TEMPLATE METHOD: fixed algorithm skeleton, `final` so nobody breaks the order
    public final void export(List<String> rows) {
        connect();
        String data = format(rows);   // varies by subclass
        write(data);                  // varies by subclass
        disconnect();
    }

    private void connect()    { System.out.println("Connecting..."); }
    private void disconnect() { System.out.println("Disconnected."); }

    protected abstract String format(List<String> rows);
    protected abstract void write(String data);
}

public class CsvExporter extends DataExporter {
    @Override protected String format(List<String> rows) { return String.join(",", rows); }
    @Override protected void write(String data) { System.out.println("Writing CSV: " + data); }
}
```

## 🎤 Interview angle

> [!question]- Q: "Difference between Abstraction and Encapsulation?"
> **Stand-out answer:** *"Abstraction is a **design-level** idea: deciding what to expose, e.g. a `PaymentMethod` interface with a single `pay()`. Encapsulation is an **implementation-level** mechanism: making fields private and protecting invariants. Abstraction **uses** encapsulation to hide the how. Think of a **TV remote**: the buttons are the abstraction; the sealed plastic casing around circuitry is the encapsulation."*

> [!question]- Q: "Can you achieve 100% abstraction in Java?"
> Historically interfaces were 100% abstract. Since Java 8 (default/static methods) and Java 9 (private methods), interfaces can hold implementation, so *"100% abstraction"* is no longer strictly true. Mentioning this shows you're current.

---

# 6. Pillar 3 — Inheritance

## 🧠 Theory
**Inheritance** lets a class (**subclass/child**) **acquire** the fields and methods of another (**superclass/parent**) using `extends`. It models an **IS-A** relationship and enables **code reuse** + **polymorphism**.

```mermaid
classDiagram
  class Vehicle {
    #String regNo
    #int speed
    +start()
    +stop()
  }
  class Car {
    -int doors
    +openTrunk()
  }
  class ElectricCar {
    -int batteryKwh
    +charge()
  }
  Vehicle <|-- Car
  Car <|-- ElectricCar
```

## 🌍 Real-world analogy
> [!example] 👨‍👩‍👧 Genetics + Amazon products
> A child inherits traits from parents (eye colour) but also has its own (hobbies). Similarly, on Amazon every `Product` has `id, price, title`. A `Book` **IS-A** `Product` and adds `isbn, author`. An `Electronics` item adds `warrantyMonths`. Shared logic like `applyDiscount()` is written once in `Product`.

## 💻 Code

```java
public class Vehicle {
    protected final String regNo;
    protected int speed;

    public Vehicle(String regNo) { this.regNo = regNo; }

    public void start() { System.out.println(regNo + " started"); }
    public void stop()  { speed = 0; System.out.println(regNo + " stopped"); }
}

public class Car extends Vehicle {
    private final int doors;

    public Car(String regNo, int doors) {
        super(regNo);              // MUST initialize the parent part first
        this.doors = doors;
    }
    public void openTrunk() { System.out.println("Trunk opened"); }
}

public class ElectricCar extends Car {
    private int batteryPercent = 100;

    public ElectricCar(String regNo) { super(regNo, 4); }

    @Override
    public void start() {                        // specialize inherited behavior
        super.start();                           // reuse parent's logic
        System.out.println("Silent motor engaged ⚡");
    }
}
```

## Types of Inheritance in Java

| Type | Supported? | Notes |
|---|:---:|---|
| **Single** (A → B) | ✅ | |
| **Multilevel** (A → B → C) | ✅ | Depth > 3 is a design smell |
| **Hierarchical** (A → B, A → C) | ✅ | |
| **Multiple (classes)** (A, B → C) | ❌ | Avoided: **Diamond Problem** |
| **Multiple (interfaces)** | ✅ | `class C implements A, B` |
| **Hybrid** | ✅ only via interfaces | |

## The Diamond Problem (must be able to explain)

```mermaid
classDiagram
  class A { +show() }
  class B { +show() }
  class C { +show() }
  A <|-- B
  A <|-- C
  B <|-- D
  C <|-- D
```
If `D extends B, C` and both override `show()`, which one does `D` inherit? **Ambiguous.** Java avoids this by allowing **only one superclass**. For interfaces with `default` methods, the compiler **forces you to resolve** it explicitly (see [[#10. Interfaces in Depth]]).

## What is (and isn't) inherited?

| Member | Inherited by child? |
|---|---|
| `public` / `protected` fields & methods | ✅ |
| package-private members | ✅ only if same package |
| `private` members | ❌ (exist in object, but not accessible) |
| Constructors | ❌ |
| `static` members | accessible, but **hidden not overridden** |
| Instance/static init blocks | ❌ (run as part of init chain) |

## ⚠️ Inheritance's dark side: "Favor Composition over Inheritance"

> [!warning] The Fragile Base Class Problem
> Inheritance creates **tight coupling**: a change in the parent can silently break children. Also, child exposes the parent's whole API (even methods that make no sense).
>
> **Classic example:** `Stack extends Vector` in the JDK is a design mistake: a Stack lets you `insertElementAt(x, 0)`, violating LIFO!

**Use inheritance only when:**
1. There's a true **IS-A** relationship **and**
2. Child can be substituted for parent everywhere (**Liskov Substitution Principle**) **and**
3. You control (or the parent is designed for) extension.

**Otherwise use composition (HAS-A):**

```java
// ❌ Inheritance abuse: "A Stack IS-A ArrayList"? No.
// ✅ Composition: A Stack HAS-A list, and exposes only push/pop.
class MyStack<T> {
    private final Deque<T> items = new ArrayDeque<>();
    public void push(T t) { items.push(t); }
    public T pop()        { return items.pop(); }
}
```

## 🎤 Interview angle

> [!question]- Q: "Why doesn't Java support multiple inheritance of classes?"
> **Stand-out answer:** *"To avoid the **Diamond Problem** and the ambiguity & complexity that follows: which parent's method or field wins, and constructor-chaining order. Java gets the benefit through **multiple interface implementation**, and since Java 8 the compiler forces explicit resolution if two defaults clash, so the ambiguity is resolved at **compile time**, not left to hidden rules."*

> [!question]- Q: "IS-A vs HAS-A?"
> IS-A = inheritance (`Dog` is an `Animal`). HAS-A = composition/aggregation (`Car` has an `Engine`). *"I default to HAS-A and reach for IS-A only when substitutability truly holds."*

> [!question]- Q: "Can a child access a parent's private field?"
> Not directly. It *exists* in the child object's memory (the child object contains the parent part), but access is only via the parent's public/protected getters.

---

# 7. Pillar 4 — Polymorphism

## 🧠 Theory
**Polymorphism** (*poly* = many, *morph* = forms) = **one interface, many implementations**. The same method call produces **different behavior** depending on the **actual object**.

```mermaid
flowchart TD
  P[Polymorphism] --> CT["Compile-time / Static<br/>Method OVERLOADING<br/>(resolved by compiler)"]
  P --> RT["Runtime / Dynamic<br/>Method OVERRIDING<br/>(resolved by JVM via actual object type)"]
```

## 🌍 Real-world analogies

> [!example] 🧑‍💻 One person, many roles
> You are a *student* in class, a *son/daughter* at home, an *employee* at work. Same person, different behavior in context.

> [!example] 🔊 "Play" button
> Press **Play** on Netflix, Spotify, YouTube: same button, completely different media pipelines.

> [!example] 📲 Notification fan-out
> Your app says `notifier.send(msg)`. For one user it sends **SMS**, for another **Email**, for a third **Push**. The calling code never changes. **That is polymorphism enabling the Open/Closed Principle.**

## 💻 Code: Runtime polymorphism (the most important example)

```java
public interface Notifier {
    void send(String user, String message);
}

public class EmailNotifier implements Notifier {
    public void send(String user, String msg) { System.out.println("📧 Email to " + user + ": " + msg); }
}
public class SmsNotifier implements Notifier {
    public void send(String user, String msg) { System.out.println("📱 SMS to " + user + ": " + msg); }
}
public class PushNotifier implements Notifier {
    public void send(String user, String msg) { System.out.println("🔔 Push to " + user + ": " + msg); }
}

public class OrderService {
    private final List<Notifier> channels;                 // programming to an INTERFACE

    public OrderService(List<Notifier> channels) { this.channels = channels; }

    public void orderPlaced(String user) {
        for (Notifier n : channels) {
            n.send(user, "Your order is confirmed!");      // 🔥 which send()? Decided at RUNTIME
        }
    }
}

public class App {
    public static void main(String[] args) {
        OrderService svc = new OrderService(List.of(new EmailNotifier(), new SmsNotifier(), new PushNotifier()));
        svc.orderPlaced("Aman");
        // Tomorrow: add WhatsAppNotifier → ZERO changes to OrderService. 🎯
    }
}
```

### ❌ The same logic WITHOUT polymorphism (what interviewers hate)
```java
if (type.equals("EMAIL")) { ... }
else if (type.equals("SMS")) { ... }
else if (type.equals("PUSH")) { ... }   // every new channel = edit this file = risk of regression
```

## ⚙️ Under the hood: Dynamic Method Dispatch

```java
Notifier n = new SmsNotifier();   // reference type = Notifier, actual (runtime) type = SmsNotifier
n.send("Aman", "Hi");
```
1. **Compile time:** compiler checks `Notifier` has `send(String,String)` ✅ (it checks the **reference type**).
2. **Runtime:** JVM's `invokeinterface/invokevirtual` looks at the **actual object's class**, consults its **virtual method table (vtable)**, and jumps to `SmsNotifier.send`.

> [!tip] Golden rule
> **Reference type decides *what you're allowed to call* (compile time).**
> **Object type decides *which implementation runs* (runtime).**

## Upcasting & Downcasting

```java
Animal a = new Dog();        // Upcasting: implicit & always safe
a.eat();                     // ✅ OK (in Animal)
// a.bark();                 // ❌ compile error: reference type Animal has no bark()

if (a instanceof Dog d) {    // Java 16+ pattern matching: test + cast + bind
    d.bark();
}
Dog d2 = (Dog) a;            // Downcasting: explicit; ClassCastException if wrong at runtime
```

---

# 8. Method Overloading (Compile-time Polymorphism)

## 🧠 Theory
**Overloading** = multiple methods in the **same class (or inherited)** with the **same name but different parameter lists**. The **compiler** picks the method at **compile time**, based on the **static (declared) types of the arguments**.

> [!important] What counts as "different"?
> ✅ Different **number**, **types**, or **order** of parameters.
> ❌ Return type alone does **not** differentiate.
> ❌ Parameter names, access modifiers, `throws` clauses don't count either.

## 🌍 Real-world analogy
> [!example] 🔍 Search bar on Swiggy/Zomato
> You can search by **text** (`"pizza"`), by **text + location** (`"pizza", "Mandi"`), or by **text + location + filters**. Same action ("search"), different *inputs*. The app picks the right pipeline from what you gave it.

> [!example] 🖨️ `System.out.println()`
> One name, 10 overloads: `println(int)`, `println(String)`, `println(char[])`, `println(Object)`...

## 💻 Code

```java
public class SearchService {

    public List<String> search(String query) {
        return search(query, "ANYWHERE");
    }

    public List<String> search(String query, String city) {
        return search(query, city, 0.0);
    }

    public List<String> search(String query, String city, double minRating) {
        System.out.printf("Searching '%s' in %s with rating>=%.1f%n", query, city, minRating);
        return List.of();
    }

    public List<String> search(double lat, double lng) {          // different TYPES
        System.out.printf("Geo-search at (%.2f, %.2f)%n", lat, lng);
        return List.of();
    }
}
```

## ⚙️ Overload Resolution Order (💎 high-value knowledge)

The compiler tries phases **in this order** and stops at the first phase that finds a match:

```mermaid
flowchart LR
  A["1️⃣ Exact match /<br/>widening primitive"] --> B["2️⃣ Boxing / Unboxing"] --> C["3️⃣ Varargs"]
```

```java
static void m(long x)      { System.out.println("long"); }
static void m(Integer x)   { System.out.println("Integer"); }
static void m(int... x)    { System.out.println("varargs"); }

m(5);   // prints "long": widening (phase 1) beats boxing (phase 2) beats varargs (phase 3)
```

**Widening chain:** `byte → short → int → long → float → double`  and  `char → int`.

### The `null` trap
```java
static void p(Object o) { System.out.println("Object"); }
static void p(String s) { System.out.println("String"); }
p(null);   // "String": most specific type wins

static void q(String s)        { }
static void q(StringBuilder s) { }
// q(null);  // ❌ COMPILE ERROR: ambiguous: neither is more specific
```

### The `char`/`int` trap
```java
static void r(int x)  { System.out.println("int"); }
static void r(char x) { System.out.println("char"); }
r('a');        // char (exact)
r('a' + 1);    // int  (arithmetic promotes to int!)
```

## Overloading with Inheritance & Static Types
```java
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }
}
Printer p = new Printer();
Object o = "hello";
p.print(o);        // "Object"!  ← chosen by DECLARED type, not runtime type
p.print("hello");  // "String"
```
> [!tip] Memorize
> **Overloading → compile-time → declared type of ARGUMENTS.**
> **Overriding → runtime → actual type of the OBJECT (receiver).**

## Can you overload...?
| | Possible? |
|---|:---:|
| `main()` | ✅ (JVM only calls `public static void main(String[])`) |
| `static` methods | ✅ |
| Constructors | ✅ |
| By changing only return type | ❌ |
| By changing only `static` ↔ non-static | ❌ (same signature) |
| By changing `throws` | ❌ (not part of signature) |

## 🎤 Interview angle
> [!question]- Q: "Why is overloading called compile-time polymorphism?"
> *"Because the compiler resolves which overload to call from the **method signature** and the **static types of arguments** before the program runs. It's also called **static binding / early binding**. No JVM lookup is needed at runtime."*

> [!question]- Q: "Is overloading *real* polymorphism?"
> Purists say it's closer to **ad-hoc polymorphism / syntactic convenience**, because there's no substitution of subtypes. True subtype polymorphism = overriding. Showing you know this nuance impresses interviewers.

---

# 9. Method Overriding (Runtime Polymorphism)

## 🧠 Theory
**Overriding** = a subclass provides **its own implementation** of a method that its superclass (or interface) already defines, with the **same signature**. Chosen at **runtime** by the **actual object type** (dynamic binding / late binding).

## 🌍 Real-world analogy
> [!example] 🚖 Uber fare calculation
> Every ride has `calculateFare(km)`. **UberGo**, **UberXL**, **UberAuto**, **Bike** all respond to the *same request* but apply their own rates, surge rules, and minimum charges. The Trip service just says `ride.calculateFare(12)`.

> [!example] 🍽️ A recipe handed down
> Grandma's recipe says "make dal". Your mom overrides it with a different tadka; you override it with air-fryer version. Same dish name, **customized implementation**.

## 💻 Code

```java
public abstract class Ride {
    protected static final double BASE = 30;

    public double calculateFare(double km) {          // default behavior
        return BASE + km * 10;
    }

    public String describe() { return "Generic ride"; }
}

public class UberAuto extends Ride {
    @Override
    public double calculateFare(double km) {
        return BASE + km * 12;
    }
}

public class UberXL extends Ride {
    @Override
    public double calculateFare(double km) {
        return super.calculateFare(km) * 1.5 + 50;    // reuse parent + customize
    }
    @Override
    public String describe() { return "6-seater XL"; }
}

public class Main {
    public static void main(String[] args) {
        List<Ride> rides = List.of(new UberAuto(), new UberXL());
        for (Ride r : rides)
            System.out.println(r.describe() + " → ₹" + r.calculateFare(10));
    }
}
```

## 📜 Rules of Overriding (memorize as a table)

| # | Rule | Detail |
|---|---|---|
| 1 | **Same name & parameter list** | Else it's overloading (or a new method) |
| 2 | **Return type: same or covariant** | Covariant = a *subtype* of parent's return type (reference types only; primitives must match exactly) |
| 3 | **Access: same or wider** | `protected` → `protected`/`public`. Never narrower. (LSP!) |
| 4 | **Checked exceptions: same, narrower, or none** | Can't throw *new/broader* checked exceptions. May throw any unchecked |
| 5 | **Can't override `final`** methods | |
| 6 | **Can't override `static`**: it's *hiding* | |
| 7 | **Can't override `private`**: not visible to child | The child's method is a brand-new method |
| 8 | **Constructors can't be overridden** | |
| 9 | **Use `@Override`** | Compiler checks you truly override: catches typos like `calculateFAre` |
| 10 | **`abstract` methods must be overridden** by first concrete subclass | |

### Covariant return example
```java
class Animal { Animal reproduce() { return new Animal(); } }
class Dog extends Animal {
    @Override Dog reproduce() { return new Dog(); }   // ✅ covariant: Dog is-a Animal
}
```

### Exception rule example
```java
class Parent { void read() throws IOException { } }
class Child extends Parent {
    @Override void read() throws FileNotFoundException { }   // ✅ narrower
    // @Override void read() throws Exception { }            // ❌ broader → compile error
}
```
> *Why?* Caller code written for `Parent` catches `IOException`. If `Child` could throw `Exception`, substituting it would **break callers**. This is **Liskov Substitution** enforced by the compiler.

### Access rule example
```java
class Parent { protected void f() {} }
class Child extends Parent { @Override public void f() {} }   // ✅ widened
// class Bad extends Parent { @Override void f() {} }          // ❌ narrower (package-private)
```

## ⚙️ Under the hood: how the JVM dispatches

Every class has a **vtable** (virtual method table): an array of pointers to method implementations. Subclass copies the parent's table and **replaces** entries for overridden methods.

```mermaid
flowchart LR
  subgraph Ride_vtable["Ride vtable"]
    r1["calculateFare → Ride.calculateFare"]
    r2["describe → Ride.describe"]
  end
  subgraph UberXL_vtable["UberXL vtable"]
    x1["calculateFare → UberXL.calculateFare ✅ replaced"]
    x2["describe → UberXL.describe ✅ replaced"]
  end
  subgraph UberAuto_vtable["UberAuto vtable"]
    a1["calculateFare → UberAuto.calculateFare ✅"]
    a2["describe → Ride.describe (inherited)"]
  end
```
Call `ride.calculateFare(10)` → JVM reads the object's class pointer → looks up the slot → jumps. (The JIT may **inline** it if only one implementation is loaded, a common optimization.)

## 🔥 Overloading vs Overriding: The Master Table

| Feature | Overloading | Overriding |
|---|---|---|
| Relationship | Same class (or inherited) | Parent ↔ Child |
| Signature | **Must differ** | **Must be same** |
| Return type | Can differ | Same or covariant |
| Access modifier | Any | Same or wider |
| Exceptions | Any | Narrower/same (checked) |
| Binding | **Static / compile-time** | **Dynamic / runtime** |
| Decided by | Declared type of **arguments** | Actual type of **object** |
| `static` methods | Can overload | Can't override (hiding) |
| `private` / `final` | Can overload | Cannot override |
| Polymorphism type | Compile-time (ad hoc) | Runtime (subtype) |
| Purpose | Convenience / readability | Specialization / extensibility |

## Method Hiding (static) & Field Hiding

```java
class A {
    static String who() { return "A"; }
    String name = "A-field";
    String get() { return "A.get"; }
}
class B extends A {
    static String who() { return "B"; }      // HIDES (not overrides)
    String name = "B-field";                 // HIDES the field
    @Override String get() { return "B.get"; }
}

A obj = new B();
System.out.println(obj.who());   // "A"       → static: resolved by REFERENCE type
System.out.println(obj.name);    // "A-field" → fields: resolved by REFERENCE type
System.out.println(obj.get());   // "B.get"   → instance method: resolved by OBJECT type
```
> [!tip] Only **instance methods** are polymorphic. Fields, static methods, and private methods are bound **statically**.

## The `super` calls & the constructor trap

```java
class Parent {
    Parent() { show(); }              // calls an overridable method from constructor 😱
    void show() { System.out.println("Parent.show"); }
}
class Child extends Parent {
    private int x = 10;
    @Override void show() { System.out.println("Child.show x=" + x); }
}
new Child();   // prints: Child.show x=0   ← x not yet initialized!
```
> [!bug] **Never call overridable methods from a constructor.** The child's override runs *before* the child's fields are initialized.

## 🎤 Interview angle

> [!question]- Q: "Can we override a static method?"
> *"No. Static methods belong to the class, not the instance, so there's no dynamic dispatch. If a subclass declares a static method with the same signature it's **method hiding**, and the version called depends on the **reference type** at compile time."*

> [!question]- Q: "Can we override a private method? Why not?"
> *"No. `private` methods aren't visible to the subclass, so a same-named method in the child is a **completely separate method**. The call is bound at compile time (`invokespecial`)."*

> [!question]- Q: "What happens if you remove `@Override`?"
> Nothing functionally if the signature matches. But **you lose compile-time safety**: if you typo `calculateFAre`, it silently becomes a new method and the parent's runs. *Always use `@Override`.*

> [!question]- Q: "Can a constructor be overridden / is it polymorphic?"
> No. Constructors aren't inherited and are always bound statically to the class being instantiated.

> [!question]- Q: "How does `super.method()` work with polymorphism?"
> It uses `invokespecial`: bound **statically** to the parent's implementation, bypassing dynamic dispatch. That's how a child can *extend* rather than *replace* behavior.

---

# 10. Interfaces in Depth

## 🧠 Theory
An **interface** is a **pure contract**: it declares *what* a type can do, without (traditionally) saying *how*. A class that `implements` it **promises** to provide those behaviors. It defines a **CAN-DO** (capability) relationship, whereas inheritance defines **IS-A**.

## 🌍 Real-world analogies
> [!example] 🔌 Power socket / USB-C
> The socket specifies a *shape and voltage contract*. Any device that conforms (phone, laptop, lamp) plugs in. The socket doesn't care what the device is.

> [!example] 🛂 Driving licence
> A licence says *"this person CAN drive"*. It doesn't say they're a man/woman, doctor/engineer. A `Person`, a `Robot`, and an `Alien` could all implement `CanDrive`.

## What can an interface contain?

| Member | Since | Notes |
|---|:---:|---|
| Abstract methods | 1.0 | Implicitly `public abstract` |
| Constants | 1.0 | Implicitly `public static final` |
| `default` methods | **Java 8** | Have a body; inherited by implementers; can be overridden |
| `static` methods | **Java 8** | Called via `InterfaceName.method()`; **not inherited** |
| `private` methods | **Java 9** | Helper code shared by default/static methods |
| `private static` methods | **Java 9** | |
| Nested types | 1.0 | Classes/enums/interfaces |
| ❌ Instance fields (state) | | Interfaces can't hold per-object state |
| ❌ Constructors | | Can't instantiate an interface |

## 💻 Full-featured interface example

```java
public interface Streamable {
    int MAX_BITRATE_KBPS = 8000;                    // public static final

    void play(String title);                        // abstract (public implicit)

    default void playTrailer(String title) {        // default: add behavior without breaking implementers
        log("Trailer for " + title);
        play(title + " (Trailer)");
    }

    static Streamable noop() {                      // static factory on the interface
        return t -> {};                             // lambda → works since it has ONE abstract method
    }

    private void log(String msg) {                  // private helper (Java 9+)
        System.out.println("[LOG] " + msg);
    }
}

public class NetflixPlayer implements Streamable {
    @Override public void play(String title) { System.out.println("▶️ Netflix playing " + title); }
}
```

## Why were `default` methods introduced?
**Backward-compatible API evolution.** Java wanted to add `stream()` to `Collection`. Without `default`, adding a method to the interface would break *every* existing implementation in the world. With `default`, old classes just inherit the new method.

## The Diamond Problem with Interfaces (and how Java solves it)

```java
interface Flyer  { default String move() { return "fly"; } }
interface Swimmer{ default String move() { return "swim"; } }

class Duck implements Flyer, Swimmer {
    @Override
    public String move() {
        return Flyer.super.move() + " & " + Swimmer.super.move();   // explicit resolution
    }
}
```

**Resolution rules (in priority order):**
1. **Class wins**: a method from a class (or superclass) beats any interface default.
2. **More specific interface wins**: if `B extends A` and both define the default, `B`'s wins.
3. **Otherwise → compile error** until you override and pick explicitly with `X.super.method()`.

## Functional Interfaces & Lambdas
An interface with **exactly one abstract method** (SAM) is a **functional interface**; usable with lambdas.

```java
@FunctionalInterface
public interface Discount {
    double apply(double price);
}

Discount festive = price -> price * 0.8;
Discount none    = price -> price;
System.out.println(festive.apply(1000));   // 800.0
```
Built-ins: `Function<T,R>`, `Predicate<T>`, `Consumer<T>`, `Supplier<T>`, `BiFunction`, `UnaryOperator`, `Runnable`, `Comparator`.

## Marker Interfaces
Empty interfaces that "tag" a class: `Serializable`, `Cloneable`, `RandomAccess`. Today annotations are preferred, but you must know these.

## Interface Segregation in practice (small, focused interfaces)
```java
interface Readable  { String read(); }
interface Writable  { void write(String s); }
class ReadOnlyFile implements Readable { ... }          // not forced to implement write()
class ReadWriteFile implements Readable, Writable { ... }
```

## 🎤 Interview angle
> [!question]- Q: "Why program to an interface, not an implementation?"
> **Stand-out answer:** *"Because it decouples **what** from **how**. In `List<String> names = new ArrayList<>()`, if profiling shows `LinkedList` fits better, I change one token. In tests, I inject a **fake/mock** implementation. In production, I can swap `UpiPayment` for `CardPayment` without touching checkout. It gives me **testability, flexibility, and parallel team development**: teams agree on the interface, then build independently."*

> [!question]- Q: "Can an interface extend another interface? Multiple?"
> Yes, and **multiple**: `interface C extends A, B`. (Interfaces *extend* interfaces; classes *implement* interfaces.)

> [!question]- Q: "Can interface have a constructor / instance variable / `main`?"
> No constructor, no instance variables (only constants). **Yes it can have `main`** (it's just a static method).

> [!question]- Q: "What if a class implements two interfaces with the same abstract method?"
> No problem. One implementation satisfies both. Conflict arises only with *conflicting default methods*, handled above.

---

# 11. Abstract Class vs Interface

## 🧠 Abstract class refresher
A class declared `abstract`: **cannot be instantiated**; may have abstract + concrete methods, constructors, instance fields, any access modifiers.

```java
public abstract class Employee {
    private final String name;                       // state ✅
    protected Employee(String name) { this.name = name; }   // constructor ✅ (called via super())

    public abstract double salary();                 // must be implemented
    public String getName() { return name; }         // shared concrete behavior
}
```

## 🔥 The comparison table (draw this on the whiteboard)

| Aspect | **Abstract Class** | **Interface** |
|---|---|---|
| Purpose | **IS-A** with shared code/state | **CAN-DO** capability / contract |
| Instance variables (state) | ✅ any | ❌ only `public static final` constants |
| Constructors | ✅ | ❌ |
| Method bodies | ✅ any | `default`, `static`, `private` only |
| Access modifiers on methods | any | public (abstract/default/static), private helpers |
| Inheritance | **single** (`extends` one) | **multiple** (`implements` many) |
| Can extend | one class | many interfaces |
| Fits | Closely-related classes, template method | Unrelated classes sharing behavior; DI; lambdas |
| Evolution | Add concrete method → safe | Add abstract method → breaks implementers (use `default`) |
| Lambda-friendly | ❌ | ✅ (if functional) |

## 🧭 Decision framework (say this in the interview)

```mermaid
flowchart TD
  Q1{"Do implementers need to<br/>share STATE or constructor logic?"} -->|Yes| AC["Abstract Class"]
  Q1 -->|No| Q2{"Are the implementers<br/>unrelated types needing the same capability?"}
  Q2 -->|Yes| IF["Interface"]
  Q2 -->|No| Q3{"Need multiple inheritance<br/>of type?"}
  Q3 -->|Yes| IF
  Q3 -->|No| Q4{"Want template method<br/>with fixed skeleton?"}
  Q4 -->|Yes| AC
  Q4 -->|No| IF
```

> [!tip] 🏆 The "best of both" pattern
> **Interface + abstract skeletal class**: the JDK does this: `List` (interface) + `AbstractList` (abstract class). The interface is the contract; the abstract class gives a base implementation so implementers write less code.
> ```java
> interface Shape { double area(); double perimeter(); String describe(); }
> abstract class BaseShape implements Shape {
>     public String describe() { return getClass().getSimpleName() + " area=" + area(); }
> }
> class Circle extends BaseShape { ... }   // only implements area() & perimeter()
> ```

## 🎤 Interview angle
> [!question]- Q: "Since Java 8 interfaces have default methods, are abstract classes obsolete?"
> **Stand-out answer:** *"No. The key difference is **state**. Interfaces can't hold instance fields or constructors. If my subclasses need shared mutable state, or I need to enforce an initialization protocol via a constructor, or use a Template Method with `protected` hooks, I need an abstract class. Interfaces model **capabilities**; abstract classes model **a partial implementation of a kind of thing**."*

> [!question]- Q: "Can an abstract class have no abstract methods?"
> Yes. It simply prevents instantiation (e.g., a base class meant to be only extended).

> [!question]- Q: "Can abstract class have a constructor if it can't be instantiated?"
> Yes: it's invoked via `super(...)` from subclass constructors to initialize the inherited state.

> [!question]- Q: "Can you declare an abstract method `final`/`private`/`static`?"
> No: all contradict the need to override.

---

# 12. Relationships: Association, Aggregation, Composition

```mermaid
classDiagram
  Teacher "1..*" --> "0..*" Student : Association
  Department "1" o-- "0..*" Professor : Aggregation
  House "1" *-- "1..*" Room : Composition
```

| Relationship | Meaning | Lifecycle | Analogy | UML |
|---|---|---|---|---|
| **Association** | "Uses / knows about" | Independent | Teacher ↔ Student | `──>` |
| **Aggregation** | **HAS-A** (weak). Part can exist alone | Part **outlives** whole | Department ◇— Professor (professor survives if dept closes) | `◇──` |
| **Composition** | **HAS-A** (strong). Part **dies with** whole | Part's life **tied** to whole | House ◆— Room (demolish house → rooms gone) | `◆──` |
| **Inheritance** | **IS-A** | n/a | Dog → Animal | `──▷` |
| **Dependency** | Temporarily uses | Method-scope | `Chef` uses `Knife` as parameter | `- - >` |

```java
// COMPOSITION: Engine is created & owned by Car; it can't exist independently
class Car {
    private final Engine engine = new Engine();
}

// AGGREGATION: Professors are created elsewhere and passed in
class Department {
    private final List<Professor> profs;
    Department(List<Professor> profs) { this.profs = profs; }
}
```

> [!quote] Interview one-liner
> *"Composition is **'owns-a'**; aggregation is **'has-a'**; association is **'knows-a'**."*

---

# 13. The `Object` Class: `equals`, `hashCode`, `toString`

Every class implicitly extends `java.lang.Object`. Key methods:
`equals`, `hashCode`, `toString`, `clone`, `finalize` (deprecated), `getClass`, `wait/notify/notifyAll`.

## The `equals()` / `hashCode()` contract 💎

1. If `a.equals(b)` is true → `a.hashCode() == b.hashCode()` **must** be true.
2. Same hashCode doesn't imply equal (collisions OK).
3. `equals` must be **reflexive, symmetric, transitive, consistent**, and `x.equals(null)` is `false`.

```java
public final class Money {
    private final long paise;
    private final String currency;

    public Money(long paise, String currency) { this.paise = paise; this.currency = currency; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Money other)) return false;       // pattern matching (16+)
        return paise == other.paise && currency.equals(other.currency);
    }

    @Override
    public int hashCode() { return Objects.hash(paise, currency); }

    @Override
    public String toString() { return currency + " " + paise / 100.0; }
}
```

### 💥 What breaks if you override `equals` but not `hashCode`?
```java
Set<Money> set = new HashSet<>();
set.add(new Money(500, "INR"));
set.contains(new Money(500, "INR"));   // false! (different identity hashCodes → different buckets)
```
**HashMap flow:** `hashCode()` → picks the **bucket**; then `equals()` → finds the **exact key in bucket**. Break the contract and lookups fail.

> [!question]- Q: "`==` vs `.equals()`?"
> `==` compares **references** (identity) for objects / values for primitives. `equals()` compares **logical content**, *if overridden*; the default `Object.equals` is just `==`.

> [!question]- Q: "Why are Strings special?"
> `String` is **immutable**, overrides `equals/hashCode`, and has a **String Pool**: `"a" == "a"` is true (same pooled literal) but `new String("a") == "a"` is false. Always use `.equals()`.

## `clone()` quick note
Shallow copy by default (copies references, not referenced objects). Requires `Cloneable`. **Prefer copy constructors / static factories** (Effective Java, Item 13).

---

# 14. `final`, `super`, Inner Classes, Casting

## `final`
| Applied to | Effect |
|---|---|
| **Variable** | Can be assigned only once (constant). For references: the *reference* can't change, the *object* can still mutate |
| **Method** | Cannot be overridden |
| **Class** | Cannot be extended (`String`, `Integer`, `Math`) |
| **Parameter** | Can't be reassigned inside method |

> [!question]- Q: "`final` vs `finally` vs `finalize`?"
> `final` = modifier (constant/no-override/no-extend). `finally` = block that always runs after try/catch. `finalize()` = deprecated GC hook (**don't use**; use try-with-resources / `Cleaner`).

## `super`
1. `super.method()`: call parent's version
2. `super.field`: access hidden parent field
3. `super(args)`: call parent constructor (must be first statement)

## Nested & Inner classes

| Type | Declared | Has outer instance? | Typical use |
|---|---|:---:|---|
| **Static nested** | `static class N` inside outer | ❌ | Builder, Node in LinkedList |
| **Inner (non-static)** | `class I` inside outer | ✅ (implicit `Outer.this`) | Iterator over outer's data |
| **Local** | Inside a method | ✅ if instance method | One-off helpers |
| **Anonymous** | `new Iface() { ... }` | ✅ | Quick callbacks (now → lambdas) |

```java
class LinkedListX<T> {
    private Node<T> head;
    private static class Node<T> {            // static nested: doesn't need outer reference → no memory leak risk
        T val; Node<T> next;
        Node(T v) { val = v; }
    }
}
```
> [!tip] Make nested classes `static` by default. Non-static inner classes hold a hidden reference to the outer instance (potential memory leak).

## Casting rules recap
- **Upcast:** implicit, safe.
- **Downcast:** explicit, checked at **runtime**; use `instanceof` first.
- Casting between **unrelated** classes → compile error.
- Casting doesn't change the **object**, only the **view** (reference type).

---

# 15. Modern Java OOP: Records, Sealed, Enums, Pattern Matching

## 📦 Records (Java 16+): immutable data carriers
```java
public record Point(int x, int y) {
    public Point {                                  // compact constructor: validation
        if (x < 0 || y < 0) throw new IllegalArgumentException();
    }
    double distanceTo(Point o) { return Math.hypot(x - o.x, y - o.y); }
}
```
Auto-generates: private final fields, canonical constructor, accessors (`x()`, `y()`), `equals`, `hashCode`, `toString`. Implicitly `final`; can implement interfaces, **cannot extend classes**.

## 🔒 Sealed classes/interfaces (Java 17+): controlled inheritance
```java
public sealed interface Shape permits Circle, Rectangle, Triangle { }
public record Circle(double r) implements Shape { }
public record Rectangle(double w, double h) implements Shape { }
public record Triangle(double b, double h) implements Shape { }
```
Subclasses must be `final`, `sealed`, or `non-sealed`. Great for **domain modeling**; the compiler knows *all* possible subtypes.

## 🧩 Pattern matching for `switch` (Java 21)
```java
static double area(Shape s) {
    return switch (s) {                         // exhaustive: no default needed thanks to `sealed`
        case Circle c    -> Math.PI * c.r() * c.r();
        case Rectangle r -> r.w() * r.h();
        case Triangle t  -> 0.5 * t.b() * t.h();
    };
}
```
> [!tip] 🏆 Stand-out insight
> *"Classic OOP uses **polymorphism** (open set of types, closed set of operations). Sealed + pattern matching gives the *algebraic data type* style (closed set of types, open set of operations). Knowing when to pick which shows design maturity."*

## 🔢 Enums are full OOP citizens
```java
public enum VehicleType {
    BIKE(10) { @Override double fare(double km) { return km * rate; } },
    CAR(20)  { @Override double fare(double km) { return 50 + km * rate; } };

    protected final double rate;
    VehicleType(double rate) { this.rate = rate; }
    abstract double fare(double km);             // enums can have abstract methods + constant-specific bodies
}
```
Enums: implicitly `final`, can implement interfaces, constructors are private, **best Singleton** implementation (thread-safe, serialization-safe).

---

# 16. SOLID Principles

> [!abstract] SOLID = the **OOP quality checklist**. FAANG LLD rounds are basically "apply SOLID to a problem".

| Letter | Principle | One-liner | Relies on |
|:---:|---|---|---|
| **S** | Single Responsibility | A class has **one reason to change** | Encapsulation |
| **O** | Open/Closed | Open for **extension**, closed for **modification** | Polymorphism |
| **L** | Liskov Substitution | Subtypes must be **substitutable** for base types | Inheritance rules |
| **I** | Interface Segregation | Many **small** interfaces > one fat interface | Abstraction |
| **D** | Dependency Inversion | Depend on **abstractions**, not concretions | Interfaces + DI |

## S: Single Responsibility
```java
// ❌ Does 3 jobs: business logic, persistence, notification
class OrderService { void place(Order o){...} void saveToDb(Order o){...} void sendEmail(Order o){...} }

// ✅ Each class has ONE reason to change
class OrderService      { void place(Order o) {...} }
class OrderRepository   { void save(Order o)  {...} }
class EmailNotifier     { void send(Order o)  {...} }
```

## O: Open/Closed (💎 the polymorphism payoff)
```java
// ❌ Every new discount edits this method
double discount(String type, double amt) {
    if (type.equals("FESTIVE")) return amt * 0.8;
    else if (type.equals("STUDENT")) return amt * 0.9;
    return amt;
}

// ✅ New discount = new class. Zero edits to existing code.
interface DiscountStrategy { double apply(double amt); }
class Festive implements DiscountStrategy { public double apply(double a){ return a*0.8; } }
class Student implements DiscountStrategy { public double apply(double a){ return a*0.9; } }
class Cart { double total(double amt, DiscountStrategy d){ return d.apply(amt); } }
```

## L: Liskov Substitution (the Rectangle–Square trap)
```java
class Rectangle { protected int w, h; void setW(int w){this.w=w;} void setH(int h){this.h=h;} int area(){return w*h;} }
class Square extends Rectangle {                    // ❌ seems logical (a square IS-A rectangle)...
    @Override void setW(int w){ this.w = this.h = w; }
    @Override void setH(int h){ this.w = this.h = h; }
}
void test(Rectangle r){ r.setW(5); r.setH(4); assert r.area() == 20; }  // 💥 fails for Square (16)
```
> **Lesson:** IS-A in the *real world* ≠ IS-A in *behavior*. A subtype must honor the parent's **contract** (preconditions can't be strengthened, postconditions can't be weakened). Fix: make `Shape` an interface with `area()`; `Square` & `Rectangle` are siblings.

**Classic LSP violation:** `Bird.fly()` and `Penguin extends Bird` throwing `UnsupportedOperationException`. Fix: split `Flyable`.

## I: Interface Segregation
```java
// ❌ Fat interface: a basic printer is forced to implement fax()
interface Machine { void print(); void scan(); void fax(); }

// ✅ Segregated
interface Printer { void print(); }
interface Scanner { void scan(); }
class BasicPrinter implements Printer { public void print(){...} }
class AllInOne implements Printer, Scanner { ... }
```

## D: Dependency Inversion (+ Dependency Injection)
```java
// ❌ High-level module hard-wired to a low-level detail
class CheckoutService { private final StripeGateway gw = new StripeGateway(); }

// ✅ Both depend on an abstraction; dependency is INJECTED
interface PaymentGateway { void charge(double amt); }
class StripeGateway  implements PaymentGateway { public void charge(double a){...} }
class RazorpayGateway implements PaymentGateway { public void charge(double a){...} }

class CheckoutService {
    private final PaymentGateway gateway;
    CheckoutService(PaymentGateway gateway) { this.gateway = gateway; }   // constructor injection ✅
}
// In tests → inject a FakeGateway. That's why DI frameworks (Spring) exist.
```
> **DIP ≠ DI ≠ IoC.** DIP = *principle*; DI = *technique* (pass dependencies in); IoC = *framework takes control of wiring* (Spring).

---

# 17. Design Patterns You Must Know

> [!tip] You don't need all 23. For LLD rounds, master these **8**, each one *uses* a pillar.

| Pattern | Category | Problem | OOP pillar used |
|---|---|---|---|
| **Singleton** | Creational | Exactly one instance (config, logger) | Encapsulation (private ctor) |
| **Factory** | Creational | Hide object creation logic | Abstraction + Polymorphism |
| **Builder** | Creational | Many optional params | Encapsulation |
| **Strategy** | Behavioral | Swap algorithms at runtime | Polymorphism + Composition |
| **Observer** | Behavioral | One-to-many notifications | Abstraction (interface) |
| **Decorator** | Structural | Add behavior dynamically | Composition > Inheritance |
| **Adapter** | Structural | Make incompatible interfaces work | Abstraction |
| **Template Method** | Behavioral | Fixed skeleton, variable steps | Inheritance + abstract class |

### Singleton (thread-safe, the right way)
```java
public enum AppConfig {          // ✅ Effective Java's recommendation
    INSTANCE;
    private final Properties props = new Properties();
    public String get(String k) { return props.getProperty(k); }
}
// Or: Initialization-on-demand holder idiom
public final class Registry {
    private Registry() {}
    private static class Holder { static final Registry I = new Registry(); }   // lazy + thread-safe via class loading
    public static Registry getInstance() { return Holder.I; }
}
```

### Factory
```java
class NotifierFactory {
    static Notifier create(String type) {
        return switch (type) {
            case "EMAIL" -> new EmailNotifier();
            case "SMS"   -> new SmsNotifier();
            default -> throw new IllegalArgumentException("Unknown: " + type);
        };
    }
}
```

### Builder
```java
public class Pizza {
    private final String size; private final boolean cheese, olives;
    private Pizza(Builder b) { size = b.size; cheese = b.cheese; olives = b.olives; }

    public static class Builder {
        private final String size; private boolean cheese, olives;
        public Builder(String size) { this.size = size; }
        public Builder cheese(boolean v) { this.cheese = v; return this; }   // fluent: returns this
        public Builder olives(boolean v) { this.olives = v; return this; }
        public Pizza build() { return new Pizza(this); }
    }
}
Pizza p = new Pizza.Builder("LARGE").cheese(true).olives(false).build();
```

### Strategy (Polymorphism + Composition = 🔥)
```java
interface RoutingStrategy { Route compute(Location a, Location b); }
class FastestRoute  implements RoutingStrategy { ... }
class ShortestRoute implements RoutingStrategy { ... }
class Navigator {
    private RoutingStrategy strategy;
    Navigator(RoutingStrategy s) { this.strategy = s; }
    void setStrategy(RoutingStrategy s) { this.strategy = s; }    // swap at runtime (Google Maps toggles)
    Route go(Location a, Location b) { return strategy.compute(a, b); }
}
```

### Observer
```java
interface Subscriber { void onEvent(String event); }
class YouTubeChannel {
    private final List<Subscriber> subs = new ArrayList<>();
    void subscribe(Subscriber s) { subs.add(s); }
    void upload(String video) { subs.forEach(s -> s.onEvent("New video: " + video)); }
}
```

### Decorator (compose behaviors; used by `java.io`)
```java
interface Coffee { double cost(); }
class Espresso implements Coffee { public double cost() { return 100; } }
abstract class CoffeeDecorator implements Coffee {
    protected final Coffee inner;
    CoffeeDecorator(Coffee c) { this.inner = c; }
}
class Milk extends CoffeeDecorator {
    Milk(Coffee c) { super(c); }
    public double cost() { return inner.cost() + 20; }
}
Coffee c = new Milk(new Milk(new Espresso()));   // double milk: 140
```

---

# 18. Coupling, Cohesion, Immutability

## Coupling & Cohesion
| | Goal | Meaning |
|---|---|---|
| **Coupling** | **Low** (loose) | How much a class **depends on the internals** of others |
| **Cohesion** | **High** | How strongly the members of a class **belong together** |

> *"Great OOP = **high cohesion, low coupling**."* Tools to get there: encapsulation, interfaces, DI, composition, SRP.

## Immutable class recipe
```java
public final class Address {                              // 1. final class: no subclass can break immutability
    private final String city;                            // 2. private final fields
    private final List<String> landmarks;

    public Address(String city, List<String> landmarks) { // 3. set everything in constructor
        this.city = city;
        this.landmarks = List.copyOf(landmarks);          // 4. defensive copy IN
    }
    public String getCity() { return city; }              // 5. no setters
    public List<String> getLandmarks() { return landmarks; } // List.copyOf is already unmodifiable → safe OUT
}
```
**Why immutability?** Thread-safe without locks, safe as `HashMap` keys, cache-friendly, easy to reason about. Examples: `String`, `Integer`, `LocalDate`, records.

---

# 19. 🎯 Trap Questions: Predict the Output

> [!warning] Try each **before** expanding the answer.

> [!question]- **Trap 1:** Overload + null
> ```java
> static void f(Object o) { System.out.println("Object"); }
> static void f(String s) { System.out.println("String"); }
> f(null);
> ```
> **→ `String`**: most specific overload wins.

> [!question]- **Trap 2:** Declared type for overloads
> ```java
> static void g(Object o) { System.out.println("Object"); }
> static void g(String s) { System.out.println("String"); }
> Object o = "hi"; g(o);
> ```
> **→ `Object`**: overloads resolved at compile time using the **declared** type.

> [!question]- **Trap 3:** Field vs method on upcast
> ```java
> class A { int x = 1; int get() { return x; } }
> class B extends A { int x = 2; int get() { return x; } }
> A a = new B();
> System.out.println(a.x + " " + a.get());
> ```
> **→ `1 2`**: field via reference type (A), method via object type (B).

> [!question]- **Trap 4:** Static hiding
> ```java
> class P { static void hi() { System.out.println("P"); } }
> class C extends P { static void hi() { System.out.println("C"); } }
> P p = new C(); p.hi();
> ```
> **→ `P`**: static methods are hidden, bound to reference type.

> [!question]- **Trap 5:** Constructor calls overridden method
> ```java
> class P { P() { show(); } void show() { System.out.println("P"); } }
> class C extends P { int v = 5; void show() { System.out.println("C " + v); } }
> new C();
> ```
> **→ `C 0`**: child's `v` isn't initialized yet when the parent constructor runs.

> [!question]- **Trap 6:** private method "override"
> ```java
> class P { private void m() { System.out.println("P"); } void call() { m(); } }
> class C extends P { void m() { System.out.println("C"); } }
> new C().call();
> ```
> **→ `P`**: `P.m()` is private; `C.m()` is an unrelated method. `call()` is in P, so it binds to `P.m()`.

> [!question]- **Trap 7:** Widening vs boxing
> ```java
> static void h(long x) { System.out.println("long"); }
> static void h(Integer x) { System.out.println("Integer"); }
> h(10);
> ```
> **→ `long`**: widening beats boxing.

> [!question]- **Trap 8:** `char` arithmetic
> ```java
> static void k(int x) { System.out.println("int"); }
> static void k(char x) { System.out.println("char"); }
> char c = 'a'; k(c); k(c + 1); k((char)(c + 1));
> ```
> **→ `char`, `int`, `char`**: `c + 1` is promoted to `int`.

> [!question]- **Trap 9:** equals without hashCode
> ```java
> class K { int id; K(int i){id=i;} public boolean equals(Object o){ return o instanceof K k && k.id==id; } }
> Map<K,String> m = new HashMap<>(); m.put(new K(1), "x");
> System.out.println(m.get(new K(1)));
> ```
> **→ `null`** (almost certainly): the identity `hashCode()` differs, so lookup lands in a different bucket.

> [!question]- **Trap 10:** Which `catch` compiles?
> ```java
> class P { void r() throws IOException {} }
> class C extends P { void r() throws Exception {} }
> ```
> **→ Compile error**: overriding method can't throw broader checked exceptions.

> [!question]- **Trap 11:** Interface default conflict
> ```java
> interface X { default void hi(){ System.out.println("X"); } }
> interface Y { default void hi(){ System.out.println("Y"); } }
> class Z implements X, Y { }
> ```
> **→ Compile error**: must override `hi()` in `Z` (e.g. `X.super.hi();`).

> [!question]- **Trap 12:** Class beats interface
> ```java
> interface I { default String name() { return "I"; } }
> class Base { public String name() { return "Base"; } }
> class D extends Base implements I { }
> System.out.println(new D().name());
> ```
> **→ `Base`**: "class wins" rule.

---

# 20. 🎤 Stand-out Interview Answers

> [!abstract] Formula for answers that impress
> **① One-line definition → ② Real-world analogy → ③ Tiny code/system example → ④ Trade-off or pitfall → ⑤ Where you've seen it (JDK/Spring/etc.)**

> [!question]- "Explain the four pillars of OOP."
> *"I like to explain them through one system: an e-commerce checkout.*
> - ***Encapsulation:** `Order` keeps its `status` and `totalAmount` private and only changes them via `addItem()`, `cancel()`, so invariants like "can't cancel a shipped order" are enforced in one place.*
> - ***Abstraction:** Checkout talks to a `PaymentGateway` interface with `charge()`. It doesn't know about Razorpay's HTTP calls or Stripe's SDK.*
> - ***Inheritance:** `PhysicalProduct` and `DigitalProduct` extend `Product` to reuse `id`, `price`, `applyDiscount()`; though I'd prefer composition when the relationship isn't strictly IS-A.*
> - ***Polymorphism:** `for (Notifier n : channels) n.send()`. Email, SMS, push all behave differently from the same call; adding WhatsApp requires zero changes to Checkout. That's Open/Closed through runtime polymorphism."*

> [!question]- "Overloading vs overriding: when would you actually use each?"
> *"**Overloading** is an API ergonomics tool, like `search(query)` and `search(query, city)`; the compiler binds it statically by argument types. **Overriding** is the extensibility tool: `Ride.calculateFare()` overridden by Auto/XL/Bike; the JVM picks the implementation from the object's actual class via the vtable. A subtle trap I watch for: overloads use the **declared** type, so passing an `Object`-typed variable holding a `String` picks the `Object` overload."*

> [!question]- "Abstract class or interface?"
> *"I start with an interface to define the **capability** (`Payable`, `Comparable`). I add an abstract class only if implementers share **state or constructor logic**, or if I want a **Template Method**. Often I combine both, like the JDK's `List` + `AbstractList`: the interface is the stable contract; the abstract class cuts boilerplate."*

> [!question]- "Inheritance vs Composition?"
> *"Inheritance is a **compile-time, white-box, tight** coupling. The child depends on the parent's implementation details (fragile base class). Composition is **runtime-swappable and black-box**. My rule: **inherit only for true IS-A that obeys Liskov, otherwise compose.** E.g., instead of `class SmsEmailNotifier extends EmailNotifier`, I'd compose a list of `Notifier`s or use a Decorator."*

> [!question]- "How does polymorphism work internally?"
> *"The compiler checks the call against the **reference type**. At runtime, `invokevirtual` / `invokeinterface` uses the object's header → class pointer → **vtable** (itable for interfaces) → finds the most-derived override. HotSpot's JIT often does **inline caching** and devirtualizes monomorphic call sites, which is why polymorphism is cheaper than people think."*

> [!question]- "Why is String immutable? (the OOP angle)"
> *"Security (class names, file paths, DB URLs can't be altered after validation), thread-safety, **hash caching** (so great as `HashMap` keys), and the **String pool** (interning only works if strings never change). Encapsulation taken to the extreme: `final` class + private final `byte[]`."*

> [!question]- "Design a class to be a HashMap key."
> *"Make it **immutable**, override `equals` and `hashCode` consistently using the same fields, and ensure `hashCode` doesn't change over time. Mutating a key after insertion makes the entry unreachable."*

> [!question]- "How would you stop someone from subclassing or instantiating your class?"
> *"`final` prevents subclassing; a `private` constructor prevents instantiation from outside (Singleton/utility); a `sealed` class restricts subclasses to a permitted list; an `abstract` class prevents direct instantiation."*

> [!question]- "What are the downsides of OOP?"
> *"Over-engineering (deep hierarchies, 'AbstractSingletonProxyFactoryBean' 😄), object-allocation overhead, indirection hurting readability, and shared mutable state making concurrency hard. That's why modern Java blends OOP with **immutability, records, sealed types and functional style**."* ← showing balance impresses seniors.

> [!question]- "A bug you'd flag in code review?" (Pick-and-say list)
> - Public mutable fields / returning internal collections
> - `equals` without `hashCode`
> - Calling overridable methods in constructors
> - Inheritance used purely for code reuse
> - `if/else` on type or `instanceof` chains where polymorphism fits
> - `new ConcreteClass()` inside business logic (should be injected)
> - Setters on what should be immutable value objects

---

# 21. Capstone LLD: Parking Lot

> [!tip] Walk the interviewer through: **Requirements → Entities → Relationships → Patterns → Code → Extensions.** This one problem showcases all 4 pillars + SOLID.

```mermaid
classDiagram
  class Vehicle { <<abstract>> -String plate +type() VehicleType }
  class Car
  class Bike
  class Truck
  Vehicle <|-- Car
  Vehicle <|-- Bike
  Vehicle <|-- Truck

  class ParkingSpot { -String id -VehicleType supports -boolean free +canFit(Vehicle) +park() +vacate() }
  class Ticket { -String id -Vehicle v -ParkingSpot s -Instant in }
  class PricingStrategy { <<interface>> +price(Duration, VehicleType) double }
  class HourlyPricing
  class FlatPricing
  PricingStrategy <|.. HourlyPricing
  PricingStrategy <|.. FlatPricing
  class ParkingLot { -List~ParkingSpot~ spots -PricingStrategy pricing +park(Vehicle) Ticket +exit(Ticket) double }
  ParkingLot o-- ParkingSpot
  ParkingLot --> PricingStrategy
  ParkingLot ..> Ticket
```

```java
enum VehicleType { BIKE, CAR, TRUCK }

abstract class Vehicle {                                    // INHERITANCE + ABSTRACTION
    private final String plate;
    protected Vehicle(String plate) { this.plate = plate; }
    public String getPlate() { return plate; }
    public abstract VehicleType type();
}
class Car  extends Vehicle { Car(String p)  { super(p); } public VehicleType type() { return VehicleType.CAR; } }
class Bike extends Vehicle { Bike(String p) { super(p); } public VehicleType type() { return VehicleType.BIKE; } }

class ParkingSpot {                                         // ENCAPSULATION: state changes only via methods
    private final String id;
    private final VehicleType supports;
    private boolean free = true;

    ParkingSpot(String id, VehicleType supports) { this.id = id; this.supports = supports; }
    boolean canFit(Vehicle v) { return free && v.type() == supports; }
    void park()   { if (!free) throw new IllegalStateException("Occupied"); free = false; }
    void vacate() { free = true; }
    String getId() { return id; }
}

interface PricingStrategy {                                 // STRATEGY + OCP + DIP
    double price(Duration d, VehicleType t);
}
class HourlyPricing implements PricingStrategy {
    public double price(Duration d, VehicleType t) {
        long hours = Math.max(1, (long) Math.ceil(d.toMinutes() / 60.0));
        double rate = switch (t) { case BIKE -> 10; case CAR -> 30; case TRUCK -> 60; };
        return hours * rate;
    }
}

record Ticket(String id, Vehicle vehicle, ParkingSpot spot, Instant entry) { }   // immutable value object

class ParkingLot {
    private final List<ParkingSpot> spots;
    private final PricingStrategy pricing;                  // injected abstraction

    ParkingLot(List<ParkingSpot> spots, PricingStrategy pricing) {
        this.spots = List.copyOf(spots);
        this.pricing = pricing;
    }

    Ticket park(Vehicle v) {
        ParkingSpot spot = spots.stream().filter(s -> s.canFit(v)).findFirst()
            .orElseThrow(() -> new IllegalStateException("Lot full for " + v.type()));
        spot.park();
        return new Ticket(UUID.randomUUID().toString(), v, spot, Instant.now());
    }

    double exit(Ticket t) {
        t.spot().vacate();
        return pricing.price(Duration.between(t.entry(), Instant.now()), t.vehicle().type());
    }
}
```

### 🔭 Extension talking points (this is where you win)
- **New pricing (weekend/surge)?** New `PricingStrategy` class → **OCP**.
- **Multiple floors / nearest-spot allocation?** Introduce `SpotAllocationStrategy` interface.
- **Concurrency (two cars, same spot)?** Make `park()` atomic: `synchronized`/`AtomicBoolean.compareAndSet`, or lock per spot.
- **Payments?** `PaymentMethod` interface (reuse from [[#5. Pillar 2 — Abstraction]]).
- **Add EV charging?** New `VehicleType.EV` + `ChargingSpot extends ParkingSpot`; check LSP isn't violated.

---

# 22. Cheat Sheet & Final Checklist

## ⚡ One-page revision

| Concept | Remember this |
|---|---|
| Class vs Object | Blueprint vs instance (on heap) |
| Java passing | Always by value (reference value for objects) |
| Encapsulation | `private` fields + validated methods; no leaky references |
| Abstraction | Expose *what*, hide *how*: interface / abstract class |
| Inheritance | IS-A; single class, multiple interfaces; prefer composition |
| Polymorphism | Same call, many behaviors |
| Overloading | Same class, different params, **compile-time**, declared arg types |
| Overriding | Parent/child, same signature, **runtime**, actual object type |
| Only polymorphic | **Instance, non-private, non-final** methods |
| Statically bound | `static`, `private`, `final` methods, **fields**, constructors, overloads |
| Interface | Contract; `default/static/private` since 8/9; no state |
| Abstract class | Partial impl; has state & constructors |
| Init order | Static (parent→child) → instance+ctor (parent→child) |
| `equals`/`hashCode` | Override together, same fields |
| Composition | Part dies with whole; aggregation: part survives |
| SOLID | S-OCP-L-I-DIP: one job / extend not edit / substitutable / small interfaces / depend on abstractions |
| Modern Java | `record`, `sealed`, pattern `switch`, `instanceof` patterns |

## ✅ Pre-interview checklist

- [ ] I can explain all 4 pillars using **one** real system (not 4 random examples)
- [ ] I can draw the **overloading vs overriding** table from memory
- [ ] I can explain **vtable / dynamic dispatch** in 3 sentences
- [ ] I know **all 12 trap questions** by heart
- [ ] I can write **Strategy, Factory, Builder, Singleton, Observer** from scratch
- [ ] I can fix **LSP violation** (Rectangle/Square, Bird/Penguin)
- [ ] I can explain **abstract class vs interface** with a decision framework
- [ ] I can write a correct **equals/hashCode** and explain what breaks otherwise
- [ ] I can design **Parking Lot / Vending Machine / Elevator / BookMyShow** end-to-end
- [ ] I can say why **composition > inheritance** with a JDK example (`Stack extends Vector`)

## 🏋️ Practice problems (do these next)
1. **LLD:** Vending Machine, Elevator System, BookMyShow, Splitwise, Chess, Tic-Tac-Toe, LRU Cache, Rate Limiter, Library Management.
2. Refactor an `if-else` chain on `type` into **Strategy + Factory**.
3. Build an **immutable** `Order` class with a `Builder` and defensive copies.
4. Write a tiny **event bus** with Observer, then make it thread-safe.
5. Implement your own **`Stack` via composition** and explain why `java.util.Stack` is a mistake.

## 📚 Go deeper
- *Effective Java*: Joshua Bloch (Items on equals/hashCode, composition over inheritance, immutability, builders)
- *Head First Design Patterns*
- *Clean Code* / *Clean Architecture*: Robert C. Martin
- *Java Concurrency in Practice*: for the immutability/thread-safety angle

---

> [!success] 🏁 You're ready when…
> You stop reciting definitions and start **telling stories**: *"At Uber, fare calculation is overridden per ride type…"*, *"When I need to add WhatsApp notifications, I add a class and change nothing else."* **That** is what makes an interviewer lean forward.
>
> **Now go crack it. 🚀**
