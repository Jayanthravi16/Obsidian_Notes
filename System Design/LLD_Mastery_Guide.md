---
title: "LLD Mastery Guide: Java, Zero to FAANG"
aliases: [LLD Guide, Machine Coding Handbook, LLD Dashboard]
tags: [lld, java, system-design, interview-prep, faang, design-patterns]
created: 2026-11-23
updated: 2026-11-25
status: complete
chapters_completed: 10
chapters_total: 10
language: Java 17+
related_vaults: ["HLD", "DSA"]
---

# 🧭 LLD Mastery Guide Dashboard

> [!info] What this is
> A single Obsidian note that takes you from **zero** to **FAANG-level Low-Level Design (LLD) and Machine Coding** in Java: all 10 chapters plus a revision appendix. Use the roadmap below to jump around; do the **Self-Test** at the end of each chapter before moving on.

## 🗺️ Roadmap

| # | Chapter | Focus | Status |
|---|---------|-------|--------|
| 1 | [[#Chapter 1 - LLD vs HLD and OOP Foundations]] | HLD vs LLD, 4 pillars, class relationships, composition over inheritance | ✅ Done |
| 2 | [[#Chapter 2 - SOLID Principles and Clean Code Architecture]] | SRP, OCP, LSP, ISP, DIP, DRY, KISS, YAGNI, Law of Demeter | ✅ Done |
| 3 | [[#Chapter 3 - UML Diagrams and System Modeling]] | Requirements → entities, class/sequence/state diagrams | ✅ Done |
| 4 | [[#Chapter 4 - Creational Design Patterns (Object Creation)]] | Singleton, Factory, Abstract Factory, Builder, Prototype | ✅ Done |
| 5 | [[#Chapter 5 - Structural Design Patterns (Object Composition)]] | Adapter, Decorator, Facade, Proxy, Composite | ✅ Done |
| 6 | [[#Chapter 6 - Behavioral Design Patterns (Object Communication)]] | Strategy, Observer, State, Command, CoR, Template Method | ✅ Done |
| 7 | [[#Chapter 7 - Concurrency and Multithreading in Java (The Senior/FAANG Differentiator)]] | Locks, atomics, CAS, concurrent collections, deadlocks | ✅ Done |
| 8 | [[#Chapter 8 - The FAANG LLD and Machine Coding Interview Framework]] | 6-step framework, package structure, live requirement changes, worked example | ✅ Done |
| 9 | [[#Chapter 9 - Classic LLD Case Studies: Foundational and Stateful Systems]] | Parking Lot, Vending Machine, Logging Framework, LRU/LFU Cache | ✅ Done |
| 10 | [[#Chapter 10 - Classic LLD Case Studies: Complex and Concurrency-Heavy Systems]] | BookMyShow, Splitwise, Elevator, Rate Limiter | ✅ Done |
| A | [[#Appendix A - Master Cheat Sheets, Study Plan and Mock Interview Bank]] | Pattern index, concurrency cheat sheet, 3-week plan, 28-problem mock bank | ✅ Bonus |

## 🧱 How the Chapters Build on Each Other

```mermaid
flowchart LR
    C1["Ch 1: OOP Foundations"] --> C2["Ch 2: SOLID"]
    C2 --> C3["Ch 3: UML Modeling"]
    C3 --> C4["Ch 4: Creational"]
    C3 --> C5["Ch 5: Structural"]
    C3 --> C6["Ch 6: Behavioral"]
    C4 --> C8["Ch 8: Interview Framework"]
    C5 --> C8
    C6 --> C8
    C7["Ch 7: Concurrency"] --> C8
    C8 --> C9["Ch 9: Case Studies I"]
    C9 --> C10["Ch 10: Case Studies II"]
```

## 🎨 Callout Legend

> [!info] Insight
> Core ideas worth remembering.

> [!warning] Anti-Pattern
> Code or thinking that fails in production or in interviews.

> [!tip] Interview Gold
> Things interviewers explicitly reward.

> [!quote] HLD Connection
> Where LLD meets your HLD vault.
---
> [!bug] Concurrency / Edge-Case Trap
> Where candidates silently lose points.

## ✅ Progress Tracker

- [ ] Chapter 1: LLD vs HLD and OOP Foundations
- [ ] Chapter 2: SOLID & Clean Code
- [ ] Chapter 3: UML & System Modeling
- [ ] Chapter 4: Creational Patterns
- [ ] Chapter 5: Structural Patterns
- [ ] Chapter 6: Behavioral Patterns
- [ ] Chapter 7: Concurrency
- [ ] Chapter 8: Interview Framework
- [ ] Chapter 9: Case Studies I
- [ ] Chapter 10: Case Studies II

## 🔗 Cross-Vault Links (fill in as you learn)

- HLD vault: [[HLD vs LLD]], [[Microservices]], [[API Gateway]], [[Idempotency]]
- DSA vault: [[HashMap Internals]], [[Heap and Priority Queue]], [[Doubly Linked List]]

---

# Chapter 1 - LLD vs HLD and OOP Foundations

> [!abstract] Chapter Goals
> By the end of this chapter you will be able to:
> 1. Explain **[[HLD vs LLD]]** and zoom from a box on an HLD diagram into classes.
> 2. Use the **4 pillars of OOP** the way production code uses them, not the textbook way.
> 3. Draw and choose between **Association, Aggregation, Composition, and Dependency**.
> 4. Defend **"Favor Composition over Inheritance"** with concrete failure cases.

---

## 1.1 HLD vs LLD

### Core Concept & The "Why"

**High-Level Design (HLD)** answers: *"What are the big deployable pieces, and how do they talk?"* Think services, databases, queues, caches, load balancers, and the data flowing between them.

**Low-Level Design (LLD)** answers: *"Inside one of those pieces, what classes and interfaces exist, who owns what data, and how do they collaborate?"* Think classes, interfaces, method signatures, and design patterns.

| Dimension | HLD | LLD |
|---|---|---|
| Unit of thought | Services, databases, queues | Classes, interfaces, enums |
| Main concern | Scalability, availability, latency, consistency | Maintainability, extensibility, correctness, testability |
| Artifacts | Architecture diagram, data flow, API contracts | Class diagram, sequence diagram, code skeleton |
| Failure mode if done badly | System falls over under load | Code becomes unchangeable; every feature breaks three others |
| Interview round | "Design Twitter / YouTube" | "Design a Parking Lot / Splitwise" |
| Typical output | Boxes and arrows | Compilable Java |

> [!info] The core relationship
> HLD decides **which boxes exist**. LLD decides **what is inside one box**. A perfect HLD with a messy LLD yields a fast system nobody can safely change. A beautiful LLD inside a badly chosen architecture yields clean code that does not scale. You need both.

**The problem LLD solves:** Software spends 90% of its life being *modified*, not written. Without deliberate design, each new requirement (a new payment method, a new discount rule, a new notification channel) forces edits across many files, and each edit risks breaking old behavior. LLD is the discipline of making **change cheap and safe**.

### Zooming From HLD Into LLD (the key mental model)

**Step 1: HLD view.** A user places an order. The system is a set of services.

```mermaid
flowchart LR
    Client["Mobile / Web Client"] --> GW["API Gateway"]
    GW --> OS["Order Service"]
    GW --> US["User Service"]
    OS --> PS["Payment Service"]
    OS --> IS["Inventory Service"]
    PS --> PG["External Payment Gateway - Stripe / Razorpay"]
    PS --> DB[("Payments DB")]
    OS --> MQ[["Message Queue"]]
    MQ --> NS["Notification Service"]
```

**Step 2: Zoom into the single `Payment Service` box.** LLD answers: what classes live inside it?

```mermaid
classDiagram
    direction LR
    class PaymentController {
        -PaymentService paymentService
        +handlePayRequest(PayRequest req) PayResponse
    }
    class PaymentService {
        -PaymentGatewayFactory gatewayFactory
        -PaymentRepository repository
        +pay(PaymentRequest req) PaymentResult
    }
    class PaymentGateway {
        <<interface>>
        +charge(Money amount, PaymentMethod method) GatewayResponse
        +refund(String transactionId, Money amount) GatewayResponse
    }
    class StripeGateway {
        +charge(Money amount, PaymentMethod method) GatewayResponse
        +refund(String transactionId, Money amount) GatewayResponse
    }
    class RazorpayGateway {
        +charge(Money amount, PaymentMethod method) GatewayResponse
        +refund(String transactionId, Money amount) GatewayResponse
    }
    class PaymentGatewayFactory {
        +forMethod(PaymentMethod method) PaymentGateway
    }
    class PaymentRepository {
        <<interface>>
        +save(Payment payment) void
        +findById(String id) Optional~Payment~
    }
    class Payment {
        -String id
        -Money amount
        -PaymentStatus status
    }
    class PaymentStatus {
        <<enumeration>>
        INITIATED
        SUCCESS
        FAILED
        REFUNDED
    }
    PaymentController --> PaymentService
    PaymentService --> PaymentGatewayFactory
    PaymentService --> PaymentRepository
    PaymentGatewayFactory ..> PaymentGateway : creates
    PaymentGateway <|.. StripeGateway
    PaymentGateway <|.. RazorpayGateway
    PaymentRepository ..> Payment : stores
    Payment --> PaymentStatus
```

**Step 3: Zoom into one request over time.** A sequence diagram shows the objects collaborating.

```mermaid
sequenceDiagram
    autonumber
    participant OS as Order Service (HLD box)
    participant PC as PaymentController
    participant PSvc as PaymentService
    participant F as PaymentGatewayFactory
    participant GW as StripeGateway
    participant R as PaymentRepository
    OS->>PC: POST /payments
    PC->>PSvc: pay(request)
    PSvc->>F: forMethod(CARD)
    F-->>PSvc: StripeGateway
    PSvc->>GW: charge(amount, method)
    GW-->>PSvc: GatewayResponse
    PSvc->>R: save(payment)
    PSvc-->>PC: PaymentResult
    PC-->>OS: 200 OK
```

> [!quote] HLD Connection
> In your HLD vault, the **API Gateway** and **Message Queue** boxes are where [[Idempotency]] and retries are decided. In LLD, that decision becomes a concrete class: for example an `IdempotencyKeyStore` that `PaymentService` consults before calling the gateway. **Every HLD guarantee must land on some class in LLD, or it is only a wish.**

### Bad vs. Good Java

**❌ Naive: one class does everything**

```java
public class PaymentService {
    public String pay(String method, double amount, String cardNo, String upiId) {
        if (method.equals("CARD")) {
            // call Stripe directly
            System.out.println("Calling Stripe with card " + cardNo);
        } else if (method.equals("UPI")) {
            // call Razorpay directly
            System.out.println("Calling Razorpay with upi " + upiId);
        }
        // write straight to the DB
        System.out.println("INSERT INTO payments ...");
        return "SUCCESS";
    }
}
```

> [!warning] Anti-Pattern
> - `double` for money (rounding errors).
> - Strings for payment methods (typo-prone, no compile-time safety).
> - Adding a wallet payment means **editing this method** and re-testing card and UPI.
> - Cannot unit test without hitting Stripe and the database.

**✅ Clean: roles separated behind interfaces**

```java
import java.math.BigDecimal;
import java.util.Optional;

public enum PaymentMethod { CARD, UPI, WALLET }

public record Money(BigDecimal value, String currency) { }

public interface PaymentGateway {
    GatewayResponse charge(Money amount, PaymentMethod method);
}

public interface PaymentRepository {
    void save(Payment payment);
    Optional<Payment> findById(String id);
}

public class PaymentService {
    private final PaymentGatewayFactory gatewayFactory;
    private final PaymentRepository repository;

    public PaymentService(PaymentGatewayFactory gatewayFactory,
                          PaymentRepository repository) {
        this.gatewayFactory = gatewayFactory;
        this.repository = repository;
    }

    public PaymentResult pay(PaymentRequest request) {
        PaymentGateway gateway = gatewayFactory.forMethod(request.method());
        GatewayResponse response = gateway.charge(request.amount(), request.method());
        Payment payment = Payment.from(request, response);
        repository.save(payment);
        return PaymentResult.of(payment);
    }
}
```

**Line-by-line walkthrough**

1. `enum PaymentMethod`: replaces magic strings; the compiler now rejects `"CRAD"`.
2. `record Money(BigDecimal, String)`: immutable value object; no floating-point drift; currency travels with the number.
3. `PaymentGateway` interface: the *only* thing `PaymentService` knows about Stripe/Razorpay. This is the seam where you plug in new gateways.
4. `PaymentRepository` interface: hides whether data lives in MySQL, DynamoDB, or an in-memory map (tests).
5. Constructor takes **dependencies as parameters** (constructor injection, see [[Dependency Inversion Principle (DIP)]]); fields are `final`.
6. `pay(...)` only **orchestrates**: pick gateway, charge, build payment, save, return. No `if-else` on method types.

### Trade-offs & Over-Engineering Warnings

> [!warning] When NOT to go full LLD
> - A 40-line internal script or a one-off migration does not need a factory, repository interface, and three layers.
> - Creating an interface for a class that will **never** have a second implementation adds indirection with zero benefit. Rule of thumb: introduce an interface when you have (or can name) **two real implementations**, or you need to **mock** the dependency in tests.
> - In an interview, drawing 25 classes for a 45-minute problem is worse than 8 well-chosen ones.

### FAANG Interview POV

- **What they evaluate:** Can you move from vague requirements to *named responsibilities*? Do you put logic in the right class? Is the design **extensible without modification**?
- **Follow-ups:** *"Add Apple Pay."* (New `ApplePayGateway` + one factory entry; nothing else changes.) *"Gateway times out."* (Retry/idempotency: where does that live?) *"Two requests for the same order arrive simultaneously."* (Concurrency, Chapter 7.)

> [!tip] Interview Gold
> Say out loud: *"This is the Payment Service box from my HLD. Inside it I'll have a controller, a service orchestrating, a gateway abstraction with multiple implementations, and a repository."* This one sentence shows you separate HLD from LLD, which many candidates cannot.

> [!bug] Concurrency / Edge-Case Trap
> A charge that succeeds at the gateway but fails to save to the DB leaves money taken and no record. Mention **idempotency keys** and a reconciliation job. You do not have to implement them; naming the failure mode is the signal.

---

## 1.2 The Four Pillars of OOP in Production Java

> [!info] Mindset shift
> Textbooks define pillars by *syntax* (private fields, `extends`, interfaces). Production engineers define them by **the problem they solve**:
> - Encapsulation → **protect invariants**
> - Abstraction → **hide volatility**
> - Inheritance → **share a true "is-a" contract (sparingly)**
> - Polymorphism → **eliminate type-switching**

### 1.2.1 Encapsulation: protecting invariants

**Core Concept & The "Why":** Encapsulation is not "make fields private and add getters/setters." That is *data exposure with extra steps*. Real encapsulation means **an object guards its own rules** so it can never be put into an invalid state by outside code. It solves the scaling problem of *"anyone can break the object from anywhere."*

```mermaid
classDiagram
    class BankAccountBad {
        +double balance
        +String accountNumber
    }
    class BankAccount {
        -String accountNumber
        -BigDecimal balance
        -List~Transaction~ history
        +deposit(BigDecimal amount) void
        +withdraw(BigDecimal amount) void
        +getBalance() BigDecimal
        +getHistory() List~Transaction~
    }
```

**❌ Bad: public state, rules enforced by hope**

```java
public class BankAccount {
    public double balance;
    public java.util.List<String> history = new java.util.ArrayList<>();
}

// Somewhere else in the codebase:
account.balance = -5000;          // overdrawn, no one checked
account.history.clear();          // audit trail erased
```

**✅ Good: object enforces its own invariants**

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class BankAccount {
    private final String accountNumber;
    private BigDecimal balance = BigDecimal.ZERO;
    private final List<Transaction> history = new ArrayList<>();

    public BankAccount(String accountNumber) {
        this.accountNumber = java.util.Objects.requireNonNull(accountNumber);
    }

    public synchronized void deposit(BigDecimal amount) {
        requirePositive(amount);
        balance = balance.add(amount);
        history.add(Transaction.deposit(amount));
    }

    public synchronized void withdraw(BigDecimal amount) {
        requirePositive(amount);
        if (balance.compareTo(amount) < 0) {
            throw new InsufficientFundsException(accountNumber, balance, amount);
        }
        balance = balance.subtract(amount);
        history.add(Transaction.withdrawal(amount));
    }

    public synchronized BigDecimal getBalance() { return balance; }

    public synchronized List<Transaction> getHistory() {
        return Collections.unmodifiableList(new ArrayList<>(history)); // defensive copy
    }

    private static void requirePositive(BigDecimal amount) {
        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
    }
}
```

**Walkthrough**

1. `accountNumber` is `final`: identity never changes.
2. No `setBalance`. Balance changes only through `deposit`/`withdraw`, so **every change passes through validation**.
3. `withdraw` enforces "no overdraft" *inside* the class. Callers cannot forget the rule.
4. `getHistory` returns an **unmodifiable defensive copy**; returning the raw list would let callers mutate internal state (a leak that breaks encapsulation even with a `private` field).
5. `synchronized` makes check-then-act (`balance >= amount` then subtract) **atomic**. Without it, two threads could both pass the check (see Chapter 7).

> [!warning] Anti-Pattern: The Anemic Domain Model
> Classes with only getters/setters and all logic in `*Service` classes. `Order` becomes a bag of data and `OrderService` becomes a 2,000-line monster. Put behavior **with the data it protects**.

**Trade-offs:** Excess encapsulation (wrapping every primitive in a class, generating getters for everything) creates ceremony. Use **records** for pure immutable data carriers; use rich classes when there are *rules*.

**FAANG POV:** Interviewers watch whether you expose collections and mutable objects directly. **Follow-up:** *"Make `BankAccount` thread-safe."* **Trap:** `getBalance()` unsynchronized can show stale values (visibility problem, see [[Java Memory Model]]); `transfer(a, b)` locking two accounts risks deadlock (see [[Deadlock]]).

---

### 1.2.2 Abstraction: hiding volatility

**Core Concept & The "Why":** Abstraction means exposing **what** something does and hiding **how**. The practical goal: put a stable interface in front of things that **change often** (vendors, algorithms, storage, protocols). It solves the problem of *"a vendor change ripples through 200 files."*

```mermaid
classDiagram
    class NotificationChannel {
        <<interface>>
        +send(User user, String message) void
    }
    class EmailChannel {
        +send(User user, String message) void
    }
    class SmsChannel {
        +send(User user, String message) void
    }
    class PushChannel {
        +send(User user, String message) void
    }
    class OrderService {
        -NotificationChannel channel
        +confirm(Order order) void
    }
    NotificationChannel <|.. EmailChannel
    NotificationChannel <|.. SmsChannel
    NotificationChannel <|.. PushChannel
    OrderService --> NotificationChannel
```

**❌ Bad: caller knows SendGrid specifics**

```java
public class OrderService {
    public void confirm(Order order) {
        SendGridClient client = new SendGridClient("API_KEY");
        client.setFrom("noreply@shop.com");
        client.setSubject("Order confirmed");
        client.sendHtml(order.getUser().getEmail(), "<b>Done</b>");
    }
}
```

**✅ Good: depend on the abstraction**

```java
public interface NotificationChannel {
    void send(User user, String message);
}

public class EmailChannel implements NotificationChannel {
    private final EmailClient client; // wraps SendGrid / SES

    public EmailChannel(EmailClient client) { this.client = client; }

    @Override
    public void send(User user, String message) {
        client.sendHtml(user.email(), "Notification", message);
    }
}

public class OrderService {
    private final NotificationChannel channel;

    public OrderService(NotificationChannel channel) { this.channel = channel; }

    public void confirm(Order order) {
        channel.send(order.user(), "Order " + order.id() + " confirmed");
    }
}
```

**Walkthrough:** `OrderService` never imports SendGrid. Swapping to SES, or adding SMS, means writing a new class that implements `NotificationChannel`. In tests, pass a lambda: `(u, m) -> captured.add(m)`.

> [!info] Abstract class vs interface (interview classic)
> - **Interface:** a *capability/contract* (`Comparable`, `NotificationChannel`). A class can implement many. No state (only constants).
> - **Abstract class:** a *partial implementation with shared state or a template* (`AbstractList`). A class extends only one.
> - Default: start with an interface; reach for an abstract class only when implementations share real code/state (see [[Template Method Pattern]]).

> [!warning] Over-Engineering
> *Leaky abstractions* are worse than none: if `NotificationChannel.send` needs `isEmail` flags, the abstraction is wrong. Also avoid "`IFoo` + `FooImpl` for everything"; premature abstraction guesses the future wrong.

**FAANG POV:** *"Add Slack notifications and let users choose channels."* Expect to extend into a list of channels (see [[Strategy Pattern]], [[Observer Pattern]]). **Trap:** Failure of one channel must not block the others; discuss retries and async dispatch.

---

### 1.2.3 Inheritance: a true "is-a" contract

**Core Concept & The "Why":** Inheritance lets a subclass reuse and specialize a parent's behavior *and* be substituted wherever the parent is expected. It solves **code duplication across genuinely related types**, but introduces the **tightest coupling Java offers**. A subclass depends on the parent's *implementation details*, not only its public API.

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        -String licensePlate
        +getLicensePlate() String
        +calculateFee(Duration d)* Money
    }
    class Car {
        +calculateFee(Duration d) Money
    }
    class Motorcycle {
        +calculateFee(Duration d) Money
    }
    class Truck {
        +calculateFee(Duration d) Money
    }
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
    Vehicle <|-- Truck
```

**✅ Healthy inheritance: shared identity + a varying operation**

```java
public abstract class Vehicle {
    private final String licensePlate;

    protected Vehicle(String licensePlate) { this.licensePlate = licensePlate; }

    public String getLicensePlate() { return licensePlate; }

    public abstract Money calculateFee(java.time.Duration parked);
}

public class Car extends Vehicle {
    public Car(String plate) { super(plate); }

    @Override
    public Money calculateFee(java.time.Duration parked) {
        long hours = Math.max(1, parked.toHours());
        return new Money(java.math.BigDecimal.valueOf(20 * hours), "INR");
    }
}
```

**❌ Unhealthy inheritance: reuse without an "is-a"** (this is a real JDK mistake)

```java
// java.util.Stack extends Vector. A Stack is NOT a Vector.
Stack<Integer> s = new Stack<>();
s.push(1); s.push(2); s.push(3);
s.add(0, 99);   // inserts at the BOTTOM of a stack. Contract broken.
```

> [!warning] Anti-Pattern: Fragile Base Class
> A change in the parent silently alters subclass behavior. Classic example (*Effective Java*): `InstrumentedHashSet extends HashSet` overrides `add` and `addAll` to count insertions, but `HashSet.addAll` internally calls `add`, so each element is **counted twice**. The subclass depends on a parent *implementation detail*.

**Rules of thumb**
- Use inheritance only for a real **"is-a"** *and* when the subclass can honor **every promise** of the parent (see [[Liskov Substitution Principle (LSP)]], Chapter 2).
- Prefer **abstract base + interface**, keep hierarchies **≤ 2 levels**.
- Mark classes `final` unless designed for extension; document `protected` hooks.

**FAANG POV:** *"Why not make `PremiumUser` and `AdminUser` subclasses of `User`?"* Strong answer: roles change at runtime and combine (a premium admin). Subclassing models *fixed identity*, not *changing behavior*; use composition (a `Role` object). **Trap:** Calling an overridable method from a constructor sees the subclass's *uninitialized* fields.

---

### 1.2.4 Polymorphism: eliminating type-switching

**Core Concept & The "Why":** Polymorphism lets one call, `shape.area()`, run **different code depending on the real object**. In production its value is **killing `if (type == X) ... else if (type == Y)` chains**. Each new type otherwise forces edits in *every* place that switches on type, and one is always forgotten.

```mermaid
classDiagram
    class DiscountPolicy {
        <<interface>>
        +apply(Money subtotal) Money
    }
    class NoDiscount {
        +apply(Money subtotal) Money
    }
    class PercentageDiscount {
        -int percent
        +apply(Money subtotal) Money
    }
    class FlatDiscount {
        -Money amount
        +apply(Money subtotal) Money
    }
    class Checkout {
        -DiscountPolicy policy
        +total(Money subtotal) Money
    }
    DiscountPolicy <|.. NoDiscount
    DiscountPolicy <|.. PercentageDiscount
    DiscountPolicy <|.. FlatDiscount
    Checkout --> DiscountPolicy
```

**❌ Bad: type-switching spread everywhere**

```java
public double total(double subtotal, String discountType, double value) {
    if (discountType.equals("PERCENT")) {
        return subtotal - subtotal * value / 100;
    } else if (discountType.equals("FLAT")) {
        return subtotal - value;
    }
    return subtotal;
}
```

**✅ Good: runtime polymorphism**

```java
import java.math.BigDecimal;

public interface DiscountPolicy {
    Money apply(Money subtotal);
}

public class PercentageDiscount implements DiscountPolicy {
    private final BigDecimal percent;

    public PercentageDiscount(int percent) { this.percent = BigDecimal.valueOf(percent); }

    @Override
    public Money apply(Money subtotal) {
        BigDecimal off = subtotal.value().multiply(percent).divide(BigDecimal.valueOf(100));
        return new Money(subtotal.value().subtract(off), subtotal.currency());
    }
}

public class Checkout {
    private final DiscountPolicy policy;

    public Checkout(DiscountPolicy policy) { this.policy = policy; }

    public Money total(Money subtotal) { return policy.apply(subtotal); }
}
```

**Walkthrough:** `Checkout.total` has **no knowledge** of discount kinds. Adding `BuyOneGetOne` is a new class only; `Checkout` is untouched. This is the engine behind the [[Open/Closed Principle (OCP)]] and the [[Strategy Pattern]].

> [!info] Two kinds of polymorphism
> - **Compile-time (overloading):** method chosen by *declared argument types*.
> - **Runtime (overriding):** method chosen by the *actual object type* via dynamic dispatch (vtable lookup). This is the one that matters for design.

> [!tip] Modern Java
> Java 17+ **sealed interfaces** with pattern-matching `switch` give you *closed* polymorphism: the compiler checks exhaustiveness. Use polymorphism when the **set of types grows** (open set); use sealed + switch when the **set of operations grows** and types are fixed.

**Trade-offs:** Polymorphism for a type with only two stable cases (`true/false`) is overkill; a plain `if` is clearer.

**FAANG POV:** The most common signal: *"I see a `switch` on type, so I'll replace it with polymorphism."* **Follow-up:** *"Stack two discounts."* (Leads to [[Decorator Pattern]] or a list of policies.) **Trap:** Returning `null` instead of a `NoDiscount` object; use the **Null Object** pattern.

---

## 1.3 Class Relationships

### Core Concept & The "Why"

Classes relate in a small number of ways. Picking the **right relationship** decides **lifetime ownership** (who creates and destroys whom), **coupling** (how far a change travels), and **testability**. Interviewers read your class diagram to decide whether you understand ownership.

> [!info] Strength ladder (weakest → strongest coupling)
> **Dependency** → **Association** → **Aggregation** → **Composition** → **Inheritance**

### Mermaid Arrow Cheat-Sheet

```mermaid
classDiagram
    direction LR
    class A1
    class B1
    class A2
    class B2
    class A3
    class B3
    class A4
    class B4
    class A5
    class B5
    class A6
    class B6
    A1 ..> B1 : Dependency uses temporarily
    A2 --> B2 : Association has a reference
    A3 o-- B3 : Aggregation whole has parts, parts live independently
    A4 *-- B4 : Composition whole owns parts, parts die with whole
    A5 <|-- B5 : Inheritance B is-a A
    A6 <|.. B6 : Realization B implements A
```

### The Four Core Relationships, With Java

| Relationship | UML | Plain English | Lifetime | Java signal |
|---|---|---|---|---|
| **Dependency** | `A ..> B` | A *uses* B briefly | B independent | B is a method parameter, local variable, or return type |
| **Association** | `A --> B` | A *knows* B | Independent | B is a **field** (set from outside) |
| **Aggregation** | `A o-- B` | A *has a* B (shared/collected) | B outlives A | Field is a collection/reference **injected** |
| **Composition** | `A *-- B` | A *owns* B | B dies with A | A **creates** B internally; B not exposed |

```mermaid
classDiagram
    direction LR
    class ReportPrinter {
        +print(Report r) void
    }
    class Report
    class Student {
        -String name
        -Course favorite
    }
    class Course
    class Department {
        -List~Professor~ professors
    }
    class Professor
    class House {
        -List~Room~ rooms
    }
    class Room
    ReportPrinter ..> Report : Dependency
    Student --> Course : Association
    Department o-- Professor : Aggregation
    House *-- Room : Composition
```

**Java for each**

```java
// 1) DEPENDENCY: Report is only a parameter; ReportPrinter stores nothing.
public class ReportPrinter {
    public void print(Report report) {
        System.out.println(report.render());
    }
}

// 2) ASSOCIATION: Student keeps a reference to a Course that exists independently.
public class Student {
    private final String name;
    private Course favorite;

    public Student(String name) { this.name = name; }
    public void setFavorite(Course course) { this.favorite = course; }
}

// 3) AGGREGATION: Professors are created elsewhere and passed in.
// Deleting the Department does NOT delete the Professors.
public class Department {
    private final List<Professor> professors = new ArrayList<>();

    public void addProfessor(Professor p) { professors.add(p); }
}

// 4) COMPOSITION: House creates and owns its Rooms; no one else holds them.
public class House {
    private final List<Room> rooms = new ArrayList<>();

    public House(int roomCount) {
        for (int i = 0; i < roomCount; i++) {
            rooms.add(new Room("Room-" + i)); // created inside; dies with House
        }
    }
    // Rooms are never exposed directly. No getRooms() returning the raw list.
}
```

> [!tip] Interview Gold: The 3-question test
> 1. **Does A create B?** → likely Composition.
> 2. **Can B exist if A is deleted?** Yes → Aggregation/Association. No → Composition.
> 3. **Is B only used inside one method?** → Dependency.

**Real-world mapping (use in interviews)**

- `ParkingLot *-- ParkingFloor *-- ParkingSpot` (composition: floors/spots have no meaning without the lot).
- `Order *-- OrderItem` (composition) but `OrderItem --> Product` (association: the product outlives the order).
- `Team o-- Player` (aggregation: players can move teams).
- `OrderService ..> EmailClient` only if used inside one method; if injected as a field, it is an **association** (and, by [[Dependency Inversion Principle (DIP)]], to an *interface*).

> [!bug] Concurrency / Edge-Case Trap
> Composition makes thread safety easier: the owner controls access. Aggregation (shared parts) means *others can mutate the part* while you read it. Expect: *"Two floors share the same `Elevator` object. Who locks it?"*

### Trade-offs & Warnings

> [!warning] Over-Engineering
> Do not agonize over aggregation vs association in an interview. The *distinguishing question* is **lifetime**: say it aloud, pick one, move on. Drawing every dependency arrow makes diagrams unreadable; draw **structural** relationships (fields, inheritance) and skip incidental ones.

### FAANG Interview POV

- **Evaluated:** Does `ParkingLot` own `Floor`s (composition) or reference them (association)? Do you avoid **bidirectional** references (`Order ↔ OrderItem`) unless needed? They cause cyclic dependencies and serialization headaches.
- **Follow-up:** *"What if a spot can be shared across lots?"* (Composition becomes aggregation; ownership and locking change.)
- **Trap:** Cardinality (`1` to `*`) and **who holds the reference**. Mention it explicitly. (Deep dive in Chapter 3.)

---

## 1.4 Favor Composition over Inheritance

### Core Concept & The "Why"

- **Inheritance** = "I **am** a kind of X" (fixed at compile time, inherits *everything*).
- **Composition** = "I **have** an X and delegate to it" (can change at runtime, exposes *only what you choose*).

The scaling problem: with inheritance, every new **dimension of variation** multiplies subclasses (**class explosion**), and every subclass is chained to its parent's internals. Composition lets you **assemble behaviors** like building blocks.

### The Class Explosion Problem

Requirement: ducks can **fly** or not, and **quack**, **squeak**, or stay **silent**.

**❌ Bad: inheritance forces a subclass per combination**

```mermaid
classDiagram
    class Duck {
        +fly() void
        +quack() void
    }
    class MallardDuck
    class RubberDuck
    class DecoyDuck
    class RedheadDuck
    Duck <|-- MallardDuck
    Duck <|-- RubberDuck
    Duck <|-- DecoyDuck
    Duck <|-- RedheadDuck
    note for RubberDuck "Overrides fly to do nothing and quack to squeak"
    note for DecoyDuck "Overrides fly and quack to do nothing"
```

```java
public abstract class Duck {
    public void fly()   { System.out.println("Flying"); }
    public void quack() { System.out.println("Quack"); }
}

public class RubberDuck extends Duck {
    @Override public void fly()   { /* does nothing, violates the parent's promise */ }
    @Override public void quack() { System.out.println("Squeak"); }
}

public class DecoyDuck extends Duck {
    @Override public void fly()   { }
    @Override public void quack() { }
}
```

> [!warning] Anti-Pattern
> Empty or `UnsupportedOperationException` overrides are an LSP violation: the subclass *refuses* the parent's contract. Every new duck copy-pastes these overrides, and a new behavior (`swim`) must be reviewed in every subclass.

**✅ Good: compose behaviors**

```mermaid
classDiagram
    class Duck {
        -FlyBehavior flyBehavior
        -QuackBehavior quackBehavior
        +Duck(FlyBehavior f, QuackBehavior q)
        +performFly() void
        +performQuack() void
        +setFlyBehavior(FlyBehavior f) void
    }
    class FlyBehavior {
        <<interface>>
        +fly() void
    }
    class QuackBehavior {
        <<interface>>
        +quack() void
    }
    class FlyWithWings
    class FlyNoWay
    class LoudQuack
    class Squeak
    class Silent
    Duck *-- FlyBehavior
    Duck *-- QuackBehavior
    FlyBehavior <|.. FlyWithWings
    FlyBehavior <|.. FlyNoWay
    QuackBehavior <|.. LoudQuack
    QuackBehavior <|.. Squeak
    QuackBehavior <|.. Silent
```

```java
public interface FlyBehavior   { void fly(); }
public interface QuackBehavior { void quack(); }

public class FlyWithWings implements FlyBehavior {
    @Override public void fly() { System.out.println("Flapping wings"); }
}
public class FlyNoWay implements FlyBehavior {
    @Override public void fly() { /* intentionally nothing: it is a *behavior*, not a broken promise */ }
}
public class Squeak implements QuackBehavior {
    @Override public void quack() { System.out.println("Squeak"); }
}

public class Duck {
    private FlyBehavior flyBehavior;
    private final QuackBehavior quackBehavior;

    public Duck(FlyBehavior flyBehavior, QuackBehavior quackBehavior) {
        this.flyBehavior = flyBehavior;
        this.quackBehavior = quackBehavior;
    }

    public void performFly()   { flyBehavior.fly(); }
    public void performQuack() { quackBehavior.quack(); }

    // Behavior can change at RUNTIME. Impossible with inheritance.
    public void setFlyBehavior(FlyBehavior behavior) { this.flyBehavior = behavior; }
}

// Usage
Duck rubber = new Duck(new FlyNoWay(), new Squeak());
Duck mallard = new Duck(new FlyWithWings(), () -> System.out.println("Quack"));
mallard.setFlyBehavior(new FlyNoWay()); // wing injured mid-program
```

**Walkthrough**

1. `FlyBehavior`/`QuackBehavior` are the **axes of variation**, each one an interface.
2. `Duck` is a **single concrete class**; it *has* behaviors and **delegates** to them.
3. 3 fly types x 3 quack types = 6 small classes (3 + 3) **instead of 9 subclasses**. With a third axis the gap widens: additive vs multiplicative growth.
4. `setFlyBehavior` shows **runtime flexibility**.
5. A lambda works as `QuackBehavior` because the interface has a single method (functional interface).

This is the [[Strategy Pattern]] (Chapter 6).

### Second Failure Mode: Breaking Encapsulation

```java
// ❌ Inheritance: exposes ALL of ArrayList's methods and depends on its internals
public class UniqueList<T> extends ArrayList<T> {
    @Override public boolean add(T t) { return !contains(t) && super.add(t); }
    // addAll, add(index, e), set(...) still bypass uniqueness!
}

// ✅ Composition: expose only the safe API
public class UniqueList<T> {
    private final List<T> items = new ArrayList<>();

    public boolean add(T t) { return !items.contains(t) && items.add(t); }
    public int size()       { return items.size(); }
    public List<T> asList() { return java.util.Collections.unmodifiableList(items); }
}
```

> [!info] Delegation (a.k.a. the Forwarding Wrapper)
> The composed class forwards calls to a held object. This is exactly how [[Decorator Pattern]] and [[Proxy Pattern]] work (Chapter 5).

### When Inheritance IS Right

- A genuine, stable **is-a** with the child honoring every parent promise (`ArrayList` is-a `List`).
- **Framework extension points** designed for it (`HttpServlet`, `Thread`, abstract base classes with a [[Template Method Pattern]]).
- **Shared invariants and state** that all children truly need.

### Trade-offs & Over-Engineering Warnings

> [!warning] Cost of Composition
> - More small classes and more wiring (usually handled by dependency injection).
> - **Delegation boilerplate** (forwarding methods). Lombok `@Delegate` or records help.
> - Cannot use a composed object where the parent type is required unless you also implement an interface.
> - Do **not** create `FlyBehavior`-style abstractions for variation that will never occur. One duck type with one behavior needs no strategy.

> [!tip] Heuristic
> *Is there more than one reason a class might vary? Then each reason deserves its own axis of composition.* *Does the subtype need to be substituted for the parent everywhere, with no surprises? Then inheritance is fine.*

### FAANG Interview POV

- **Evaluated:** You propose interfaces + composed fields for volatile behavior (pricing, notification, payment) and use inheritance only for stable taxonomy.
- **Follow-ups ("What if...")**
  - *"What if vehicles need different pricing per time of day?"* → Pricing strategy per vehicle; `Vehicle` should not own pricing code.
  - *"What if a character can switch weapons mid-game?"* → Weapon is a composed, swappable field.
  - *"Why did you not subclass?"* → "Behavior varies independently and at runtime; subclassing would multiply types and tie us to one axis."
- **Traps**
  - Fragile base class (parent changes break children).
  - Calling overridable methods in constructors.
  - Mutable shared composed objects across threads (**who owns the strategy instance?** Make strategies **stateless or immutable** so they are safely shareable).

> [!bug] Concurrency / Edge-Case Trap
> `setFlyBehavior` changes a non-`volatile`, non-synchronized field. Another thread may keep seeing the old behavior (visibility) or a half-updated object. For runtime-swappable strategies in concurrent code, use a `volatile` field or an `AtomicReference<Strategy>` (Chapter 7).

---

## 📌 Chapter 1 Summary (Cheat Sheet)

| Topic | One-liner | Red flag in an interview |
|---|---|---|
| [[HLD vs LLD]] | HLD = boxes between services; LLD = classes inside a box | Jumping into classes with no scope, or drawing only boxes |
| Encapsulation | Object guards its own invariants | Public fields, setters for everything, returning raw collections |
| Abstraction | Stable interface over volatile detail | Leaky interfaces, `IFoo`/`FooImpl` everywhere |
| Inheritance | Only for true, substitutable is-a | Deep hierarchies, empty overrides |
| Polymorphism | Replace type-switches with objects | `instanceof` / `switch` on type spread across code |
| Relationships | Ask: who creates it? who outlives whom? | Calling everything "association" |
| Composition > Inheritance | Assemble behaviors; swap at runtime | Class-per-combination explosion |

## 🧪 Self-Test (answer without looking)

1. A microservice box says "Inventory Service". List five classes you would find inside and name one relationship between two of them.
2. Why is `public List<Item> getItems()` a potential encapsulation breach? Give two fixes.
3. Draw `Library`, `Book`, `Member`, `Loan`. Mark which are composition and which are association.
4. Why does `Stack extends Vector` violate the "is-a" rule?
5. You see `if (user.getType().equals("PREMIUM")) ...` in six files. Describe the refactor.

## 🎯 Chapter 1 Mini-Exercise (Machine Coding Warm-up)

> Model a **Notification System**: users can receive notifications via Email/SMS/Push; a notification may be urgent or normal; users can mute channels.
> 1. Write the nouns/verbs list. 2. Draw the `classDiagram`. 3. Use composition for channel choice and urgency policy. 4. Identify one aggregation and one composition.

*(You will formalize this approach in Chapter 3 and Chapter 8.)*

---

# Chapter 2 - SOLID Principles and Clean Code Architecture

> [!abstract] Chapter Goals
> Learn the five **[[SOLID Principles]]** plus DRY, KISS, YAGNI and the Law of Demeter. Each comes with a **Bad → Good** refactor. These are the vocabulary interviewers use to critique your design.

> [!info] The one-sentence version of each
> - **S**: A class has **one reason to change**.
> - **O**: Add behavior by **adding code**, not editing code.
> - **L**: A subtype must be **usable anywhere its parent is**, with no surprises.
> - **I**: Clients should not depend on methods they **do not use**.
> - **D**: Depend on **abstractions**, not concrete classes.

---

## 2.1 Single Responsibility Principle (SRP)

### Core Concept & The "Why"
A class should have **one, and only one, reason to change**. "Reason" means a *stakeholder or axis of change*: the finance team (tax rules), the DBA (schema), the UX team (report format). If three different people can force edits to the same class, it has three responsibilities.

**Problem solved:** God classes. Edits for one concern break unrelated concerns, merge conflicts pile up, and unit tests need a database, an SMTP server and a printer.

```mermaid
classDiagram
    class InvoiceBad {
        +calculateTotal() Money
        +saveToDatabase() void
        +printPdf() void
        +emailToCustomer() void
    }
    class Invoice {
        -List~LineItem~ items
        +calculateTotal() Money
    }
    class InvoiceRepository {
        +save(Invoice i) void
    }
    class InvoicePdfRenderer {
        +render(Invoice i) byte[]
    }
    class InvoiceMailer {
        +send(Invoice i, String email) void
    }
    InvoiceRepository ..> Invoice
    InvoicePdfRenderer ..> Invoice
    InvoiceMailer ..> Invoice
```

**❌ Bad**
```java
public class Invoice {
    private final List<LineItem> items = new ArrayList<>();

    public BigDecimal calculateTotal() { /* tax rules here */ return BigDecimal.ZERO; }
    public void saveToDatabase()       { /* JDBC code */ }
    public byte[] printPdf()           { /* layout code */ return new byte[0]; }
    public void emailToCustomer(String to) { /* SMTP code */ }
}
```

**✅ Good**
```java
public class Invoice {
    private final List<LineItem> items;
    public Invoice(List<LineItem> items) { this.items = List.copyOf(items); }
    public BigDecimal calculateTotal() {
        return items.stream().map(LineItem::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    public List<LineItem> items() { return items; }
}

public interface InvoiceRepository { void save(Invoice invoice); }

public class InvoicePdfRenderer {
    public byte[] render(Invoice invoice) { /* layout only */ return new byte[0]; }
}

public class InvoiceMailer {
    private final MailClient client;
    public InvoiceMailer(MailClient client) { this.client = client; }
    public void send(Invoice invoice, String to) { client.send(to, "Your invoice", "..."); }
}
```

**Walkthrough:** `Invoice` now only changes when *billing math* changes. Layout changes touch `InvoicePdfRenderer`; DB changes touch the repository implementation; SMTP changes touch the mailer. `Invoice` is testable with zero infrastructure.

> [!warning] Over-Engineering
> SRP is **not** "one method per class." A responsibility is a *reason to change*, not a verb. Splitting `Invoice` into `InvoiceTotalCalculator`, `InvoiceTaxCalculator`, `InvoiceDiscountCalculator` when they always change together is **shotgun surgery** in reverse. If you cannot name two different stakeholders, do not split.

**FAANG POV:** Interviewers look at your *first class diagram*. A `ParkingLot` class that parks cars, calculates fees, prints tickets and manages payments is the classic SRP fail. **Follow-up:** *"Where does fee calculation live?"* → a separate `PricingStrategy`. **Trap:** Putting `save()` on entities couples your domain to persistence.

---

## 2.2 Open/Closed Principle (OCP)

### Core Concept & The "Why"
Software entities should be **open for extension, closed for modification**. When a new variant appears (new discount, new payment type), you add a **new class**; existing, tested code stays untouched.

**Problem solved:** Every `if/else` or `switch` on a type is a *modification hotspot*. Each new requirement edits a battle-tested method and risks regressions.

```mermaid
classDiagram
    class DiscountCalculator {
        -Map~CustomerType,DiscountRule~ rules
        +calculate(Customer c, Money total) Money
    }
    class DiscountRule {
        <<interface>>
        +apply(Money total) Money
    }
    class RegularRule
    class PremiumRule
    class StudentRule
    DiscountCalculator --> DiscountRule
    DiscountRule <|.. RegularRule
    DiscountRule <|.. PremiumRule
    DiscountRule <|.. StudentRule
```

**❌ Bad**
```java
public class DiscountCalculator {
    public double calculate(String customerType, double total) {
        if (customerType.equals("REGULAR"))      return total;
        else if (customerType.equals("PREMIUM")) return total * 0.9;
        else if (customerType.equals("STUDENT")) return total * 0.85;
        return total; // adding "SENIOR" means EDITING this method
    }
}
```

**✅ Good**
```java
public enum CustomerType { REGULAR, PREMIUM, STUDENT, SENIOR }

public interface DiscountRule {
    BigDecimal apply(BigDecimal total);
}

public class PremiumRule implements DiscountRule {
    @Override public BigDecimal apply(BigDecimal total) {
        return total.multiply(new BigDecimal("0.90"));
    }
}

public class DiscountCalculator {
    private final Map<CustomerType, DiscountRule> rules;

    public DiscountCalculator(Map<CustomerType, DiscountRule> rules) {
        this.rules = Map.copyOf(rules);
    }

    public BigDecimal calculate(CustomerType type, BigDecimal total) {
        return rules.getOrDefault(type, t -> t).apply(total); // default: no discount
    }
}
```

**Walkthrough:** `DiscountCalculator` is now *closed*: it never changes when `SENIOR` arrives. You write `SeniorRule` and register it in the map (wiring code, not logic). `getOrDefault(type, t -> t)` is a lambda **Null Object**.

> [!warning] Over-Engineering
> OCP is applied **after the second occurrence of change**, not speculatively. First time: write the `if`. Second time you add a branch: refactor to polymorphism. Guessing extension points up front is how you build 14 interfaces nobody implements twice. Also, you cannot be closed against *everything*; choose the axes that actually vary.

**FAANG POV:** *"Now add Black Friday pricing."* If you must edit existing classes, interviewers note it. **Trap:** Even good OCP designs need a *place where the new class is registered* (factory/map/DI config); say that explicitly. See [[Strategy Pattern]], [[Factory Method Pattern]].

---

## 2.3 Liskov Substitution Principle (LSP)

### Core Concept & The "Why"
If `S` is a subtype of `T`, you must be able to use an `S` **anywhere a `T` is expected without breaking correctness**. Subtypes may *strengthen* what they return and *weaken* what they require, but must not **refuse, restrict or surprise**.

**Problem solved:** Code that takes a base type and then needs `instanceof` checks or `try/catch UnsupportedOperationException` to stay safe. Polymorphism silently becomes a lie.

**Contract rules (memorize):**
- Preconditions cannot be **strengthened** in a subtype.
- Postconditions cannot be **weakened**.
- Invariants of the parent must be **preserved**.
- No new checked exceptions the parent did not declare.

```mermaid
classDiagram
    class Bird {
        <<abstract>>
        +eat() void
    }
    class FlyingBird {
        <<interface>>
        +fly() void
    }
    class Sparrow
    class Penguin
    Bird <|-- Sparrow
    Bird <|-- Penguin
    FlyingBird <|.. Sparrow
```

**❌ Bad: the classic Rectangle/Square**
```java
public class Rectangle {
    protected int width, height;
    public void setWidth(int w)  { this.width = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

public class Square extends Rectangle {
    @Override public void setWidth(int w)  { this.width = w; this.height = w; }
    @Override public void setHeight(int h) { this.width = h; this.height = h; }
}

void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20; // FAILS for Square (16). The substitution lied.
}
```

**✅ Good: model what is true, not what sounds true**
```java
public interface Shape { int area(); }

public record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}
public record Square(int side) implements Shape {
    public int area() { return side * side; }
}
```

**Walkthrough:** In math a square *is a* rectangle, but with **mutable setters** the behavioral contract differs. The fix is immutability plus a shared `Shape` abstraction. LSP is about **behavior**, not taxonomy.

**Another real-world smell**
```java
// ❌ Penguin forced to honor Bird.fly()
class Penguin extends Bird {
    @Override public void fly() { throw new UnsupportedOperationException(); }
}
// Fix: split capabilities (FlyingBird interface), as in the diagram above.
```

> [!warning] Over-Engineering
> Do not fragment hierarchies into one-method interfaces for every conceivable ability. Split only when a **real substitution failure** exists in your requirements.

**FAANG POV:** *"Add `ElectricCar` to `Vehicle`, which has `refuel()`."* Throwing from `refuel()` is an LSP violation; split `Refuelable`/`Chargeable` or model `EnergySource`. **Trap:** A subclass overriding to do *nothing* silently (worse than throwing). See [[Favor Composition over Inheritance]].

---

## 2.4 Interface Segregation Principle (ISP)

### Core Concept & The "Why"
No client should be **forced to depend on methods it does not use**. Prefer several small, role-specific interfaces over one fat one.

**Problem solved:** Fat interfaces force implementors to stub out irrelevant methods (usually throwing exceptions), and any change to one method recompiles and risks every implementor.

```mermaid
classDiagram
    class Workable {
        <<interface>>
        +work() void
    }
    class Eatable {
        <<interface>>
        +eat() void
    }
    class Chargeable {
        <<interface>>
        +charge() void
    }
    class HumanWorker
    class RobotWorker
    Workable <|.. HumanWorker
    Eatable <|.. HumanWorker
    Workable <|.. RobotWorker
    Chargeable <|.. RobotWorker
```

**❌ Bad**
```java
public interface Worker {
    void work();
    void eat();
    void charge();
}

public class RobotWorker implements Worker {
    public void work()   { /* ok */ }
    public void eat()    { throw new UnsupportedOperationException(); } // forced
    public void charge() { /* ok */ }
}
```

**✅ Good**
```java
public interface Workable   { void work(); }
public interface Eatable    { void eat(); }
public interface Chargeable { void charge(); }

public class HumanWorker implements Workable, Eatable {
    public void work() { }
    public void eat()  { }
}
public class RobotWorker implements Workable, Chargeable {
    public void work()   { }
    public void charge() { }
}

// A client only asks for what it needs:
public class Scheduler {
    public void assign(List<? extends Workable> workers) { workers.forEach(Workable::work); }
}
```

**Walkthrough:** `Scheduler` depends only on `Workable`. Adding `sleep()` to a human no longer touches robots. ISP also improves **mocking**: a test double implements one method.

> [!warning] Over-Engineering
> Taken too far you get 40 one-method interfaces. Segregate by **client roles** (who calls it), e.g. `ReadableRepository` vs `WritableRepository` for CQRS-like needs, not by every method.

**FAANG POV:** `Printer`/`Scanner`/`Fax` multi-function device is the standard prompt. **Follow-up:** *"Add stapling."* → new `Stapler` interface only on devices that staple. **Trap:** The interviewer may ask *"does ISP conflict with having a rich `List` interface?"*; answer: the JDK splits roles (`Iterable`, `Collection`, `RandomAccess`) so clients take the smallest.

---

## 2.5 Dependency Inversion Principle (DIP)

### Core Concept & The "Why"
1. **High-level modules should not depend on low-level modules; both should depend on abstractions.**
2. Abstractions should not depend on details; details depend on abstractions.

"Inversion" means the *source-code dependency arrow points opposite to the flow of control*: the business rule defines the interface it needs, and infrastructure implements it.

**Problem solved:** Business logic hard-wired to MySQL/Stripe/Kafka cannot be tested without them or migrated without rewriting.

> [!info] DIP ≠ Dependency Injection ≠ IoC
> **DIP** is the *design principle*. **Dependency Injection** is a *technique* (constructor passing). **IoC containers** (Spring, Guice) are *tools* automating injection.

```mermaid
classDiagram
    class OrderService {
        -OrderRepository repo
        -PaymentGateway gateway
        +placeOrder(Order o) void
    }
    class OrderRepository {
        <<interface>>
        +save(Order o) void
    }
    class PaymentGateway {
        <<interface>>
        +charge(Money m) boolean
    }
    class MySqlOrderRepository
    class InMemoryOrderRepository
    class StripeGateway
    OrderService --> OrderRepository
    OrderService --> PaymentGateway
    OrderRepository <|.. MySqlOrderRepository
    OrderRepository <|.. InMemoryOrderRepository
    PaymentGateway <|.. StripeGateway
```

**❌ Bad**
```java
public class OrderService {
    private final MySqlOrderRepository repo = new MySqlOrderRepository(); // hard-wired
    private final StripeGateway gateway = new StripeGateway("sk_live_...");

    public void placeOrder(Order o) {
        if (gateway.charge(o.total())) repo.save(o);
    }
}
```

**✅ Good**
```java
public interface OrderRepository { void save(Order order); }
public interface PaymentGateway  { boolean charge(Money amount); }

public class OrderService {
    private final OrderRepository repo;
    private final PaymentGateway gateway;

    public OrderService(OrderRepository repo, PaymentGateway gateway) { // constructor injection
        this.repo = repo;
        this.gateway = gateway;
    }

    public void placeOrder(Order order) {
        if (gateway.charge(order.total())) repo.save(order);
    }
}

// Composition root (main / Spring config): the ONLY place that knows concretes
OrderService svc = new OrderService(new MySqlOrderRepository(ds), new StripeGateway(key));

// Test: no DB, no network
OrderService test = new OrderService(new InMemoryOrderRepository(), amount -> true);
```

**Walkthrough:** `OrderService` imports **zero** infrastructure packages. `new` appears only at the *composition root*. The test passes a lambda for `PaymentGateway`.

> [!warning] Over-Engineering
> Do not invert dependencies on **stable, standard types** (`String`, `List`, `Instant`). Interface-izing every collaborator, including pure helpers with no alternate implementation and no I/O, is noise.

**FAANG POV:** In machine coding, **constructor injection of interfaces** is the strongest cheap signal. **Follow-up:** *"Switch from in-memory to Redis."* → new implementation; `Service` untouched. **Trap:** Hidden dependencies via `Singleton.getInstance()` inside methods defeat DIP and testing (see [[Singleton Pattern]] trade-offs).

> [!quote] HLD Connection
> DIP is the code-level twin of "services depend on contracts (APIs), not on each other's internals." A repository interface is the in-process equivalent of an API contract.

---

## 2.6 Supporting Principles

### 2.6.1 DRY: Don't Repeat Yourself
**Why:** Every piece of *knowledge* should have one authoritative representation, so a rule change happens in one place.

```java
// ❌ Same validation copied in three controllers
if (email == null || !email.contains("@")) throw new IllegalArgumentException();

// ✅ One authority
public record Email(String value) {
    public Email {
        if (value == null || !value.contains("@")) throw new IllegalArgumentException("Invalid email");
    }
}
```
> [!warning] Trap: Wrong abstraction
> DRY is about duplicated **knowledge**, not duplicated **text**. Two code blocks that look alike but change for different reasons should stay separate. Merging them creates a function full of boolean flags. ("Duplication is far cheaper than the wrong abstraction.")

### 2.6.2 KISS: Keep It Simple
**Why:** Complexity is a recurring cost on every reader and every change.
```java
// ❌ Over-clever
public boolean isEven(int n) { return ((n & 1) ^ 1) == 1; }
// ✅ Obvious
public boolean isEven(int n) { return n % 2 == 0; }
```
> [!tip] Interview Gold
> Start with the simplest design that satisfies stated requirements and **say what you'd add if X changed**. Patterns for their own sake are a negative signal.

### 2.6.3 YAGNI: You Aren't Gonna Need It
**Why:** Features built "just in case" cost design, tests and maintenance and are usually wrong.
```java
// ❌ Requirement: store one address
class User { List<Address> addresses; AddressType type; Instant validFrom, validTo; GeoLocation geo; }
// ✅ Requirement met
class User { Address address; }
```
> [!warning] YAGNI vs OCP
> They *do* tension. Resolution: **do not build the extension; keep the code easy to extend** (small classes, interfaces at real seams).

### 2.6.4 Law of Demeter (Principle of Least Knowledge)
**Why:** A method should talk only to: itself, its parameters, its own fields, objects it creates. "**Only talk to your immediate friends.**" Long chains (`a.getB().getC().doIt()`) couple you to the entire structure.

```mermaid
sequenceDiagram
    participant Client
    participant Order
    participant Customer
    participant Wallet
    Note over Client,Wallet: BAD: client navigates the object graph
    Client->>Order: getCustomer()
    Client->>Customer: getWallet()
    Client->>Wallet: deduct(amount)
    Note over Client,Wallet: GOOD: tell, don't ask
    Client->>Order: pay(amount)
    Order->>Customer: charge(amount)
    Customer->>Wallet: deduct(amount)
```

```java
// ❌ Train wreck: Client knows Order → Customer → Wallet
order.getCustomer().getWallet().deduct(amount);

// ✅ Tell, don't ask
order.pay(amount);   // Order delegates internally; structure can change freely
```
> [!warning] Trap
> Fluent builders and streams (`list.stream().map(...).filter(...)`) are **not** violations: they return the *same* abstraction. Do not create dozens of trivial forwarding methods just to satisfy the rule.

---

## 2.7 FAANG Interview POV for the Whole Chapter

| Principle | How it appears in an interview | Typical follow-up |
|---|---|---|
| SRP | Class diagram review: "what does `ParkingLot` do?" | "Where does pricing/notification live?" |
| OCP | Adding a variant | "Add a new vehicle/discount/payment type" |
| LSP | Inheritance questions | "Can `ElectricCar` extend `Car`?" |
| ISP | Interface design | "Split this `Vehicle` interface" |
| DIP | Constructor signatures | "How would you unit test this?" |

> [!tip] Interview Gold: How to *use* SOLID aloud
> Do not recite acronyms. Say: *"I'm putting pricing behind a `PricingStrategy` interface so adding surge pricing doesn't modify `ParkingLot`."* Naming the **benefit** beats naming the principle.

> [!bug] Concurrency / Edge-Case Trap
> SRP and concurrency meet at **lock scope**. A God class with one big lock serializes unrelated work. Splitting responsibilities lets you lock **per resource** (per floor, per account), which is the path to throughput (Chapter 7).

## 📌 Chapter 2 Cheat Sheet
- **SRP:** one reason to change → split by stakeholder.
- **OCP:** replace `if/switch` on type with polymorphism **after the second change**.
- **LSP:** subtypes keep the parent's promises; beware empty/throwing overrides.
- **ISP:** small, client-focused interfaces.
- **DIP:** constructors take interfaces; `new` lives at the composition root.
- **DRY/KISS/YAGNI/LoD:** reduce duplicated knowledge, complexity, speculation, and coupling.

## 🧪 Self-Test
1. Refactor a `UserService` that registers users, hashes passwords, sends emails and writes SQL.
2. Why does `Square extends Rectangle` break LSP only when setters exist?
3. Make `ReportGenerator` open to new formats (PDF, CSV, JSON) without modification.
4. Where in an application should `new StripeGateway()` appear?
5. Name a case where OCP and YAGNI conflict, and resolve it.

---

---

# Chapter 3 - UML Diagrams and System Modeling

> [!abstract] Chapter Goals
> Turn a vague prompt ("Design a library system") into **entities, relationships and flows**, and express them in Mermaid `classDiagram`, `sequenceDiagram` and `stateDiagram-v2`. This is the skill that fills your first 10 minutes of every LLD round.

---

## 3.1 From Ambiguous Prompt to Concrete Entities

### Core Concept & The "Why"
Interview prompts are intentionally vague: *"Design a library management system."* The first skill is **requirements extraction**, then **noun/verb analysis**:

- **Nouns** → candidate **classes / enums / value objects**
- **Verbs** → candidate **methods** (owned by the class that holds the data needed)
- **Adjectives / fixed sets** ("active", "overdue") → **enums / states**
- **Rules** ("max 5 books", "late fee after 14 days") → **validation, policies, strategies**

**Problem solved:** Without a method, candidates start coding the first class they think of and discover missing entities at minute 40.

### Worked Example

> *"Users can search books, borrow up to 5 for 14 days, return them, and pay a fine if late. Librarians add and remove books."*

| Noun (candidate) | Decision | Reason |
|---|---|---|
| User / Member | **Class** (`Member`) | Has identity, borrows |
| Librarian | **Class or role** | Different permissions; maybe enum `Role` |
| Book | **Class** | Metadata (title, author, ISBN) |
| Book copy | **Class** (`BookItem`) | Physical copy; one `Book` has many copies |
| Loan | **Class** | Relationship with its own data (dates, status) |
| Fine | **Class / value** | Amount, paid status |
| Search | Not a class | A **verb** → `CatalogService.search()` |

| Verb | Owner | Why |
|---|---|---|
| borrow | `LoanService` (or `Member`) | Spans member + item + rules |
| return | `LoanService` | Updates loan, item, fine |
| calculate fine | `FinePolicy` (strategy) | Rule that changes |
| search | `Catalog` | Owns the books |

> [!warning] Anti-Pattern: Noun = Class blindly
> "Search" is a noun in the prompt but should not be a class with one method. Also avoid `Manager`/`Helper`/`Util` classes; they signal you could not find the owner of the behavior.

> [!tip] Interview Gold: The Clarification Script
> Before drawing anything ask: *Scope* (which features are out?), *Actors* (who uses it?), *Scale* (single machine? concurrent users?), *Rules* (limits, fees), *Extensibility* (what is likely to change?). Write the answers as a **5-line requirements list** and reuse it for every follow-up.

### Responsibility Assignment (GRASP "Information Expert")
Give a behavior to the class that **has the information needed**. `Loan` knows `dueDate` → `Loan.isOverdue(now)` belongs on `Loan`, not on `LibraryService`.

```java
public class Loan {
    private final BookItem item;
    private final Member member;
    private final LocalDate borrowedOn;
    private final LocalDate dueOn;
    private LocalDate returnedOn;

    public Loan(BookItem item, Member member, LocalDate borrowedOn, int days) {
        this.item = item;
        this.member = member;
        this.borrowedOn = borrowedOn;
        this.dueOn = borrowedOn.plusDays(days);
    }

    public boolean isOverdue(LocalDate today) {                 // Information Expert
        return returnedOn == null && today.isAfter(dueOn);
    }
    public long daysLate(LocalDate today) {
        LocalDate end = returnedOn != null ? returnedOn : today;
        return Math.max(0, java.time.temporal.ChronoUnit.DAYS.between(dueOn, end));
    }
    public void markReturned(LocalDate date) { this.returnedOn = date; }
}
```

### FAANG Interview POV
- **Evaluated:** Do you produce 6-10 *well-named* entities, not 25? Do you separate `Book` (catalog entry) from `BookItem` (physical copy)? That single insight signals experience.
- **Follow-ups:** *"A member can reserve a borrowed book."* (New `Reservation` entity + `Observer` to notify.) *"Different limits for students and faculty."* (Policy object, not `if (isStudent)`.)
- **Trap:** Giving `Member` a `List<Book>` and *also* `Book` a `Member` reference (**bidirectional**, easy to desync). Prefer `Loan` as the single link.

---

## 3.2 Mastering Mermaid `classDiagram`

### Core Concept & The "Why"
The class diagram is your **structural contract**: what exists, what it exposes, how it connects. In interviews it replaces 5 minutes of talking with 30 seconds of drawing, and it is the artifact interviewers use to ask "what if" questions.

### Syntax Cheat-Sheet

| Feature | Mermaid | Meaning |
|---|---|---|
| Public / private / protected / package | `+` `-` `#` `~` | Visibility modifiers |
| Static / abstract method | `method()$` / `method()*` | Italic/underline rendering |
| Interface | `<<interface>>` | Stereotype |
| Enum | `<<enumeration>>` | Stereotype |
| Abstract class | `<<abstract>>` | Stereotype |
| Generic | `List~String~` | Use `~` instead of `<>` |
| Cardinality | `"1" --> "*"` | Quoted labels at either end |
| Label | `A --> B : borrows` | Relationship name |
| Direction | `direction LR` | Layout hint |
| Note | `note for A "text"` | Annotation |

### Complete Example: Library System

```mermaid
classDiagram
    direction TB
    class Library {
        -String name
        -Catalog catalog
        +addBook(Book b, int copies) void
        +removeBookItem(String barcode) void
    }
    class Catalog {
        -Map~String,Book~ booksByIsbn
        +search(String query) List~Book~
        +findByIsbn(String isbn) Optional~Book~
    }
    class Book {
        -String isbn
        -String title
        -List~String~ authors
    }
    class BookItem {
        -String barcode
        -BookStatus status
        +isAvailable() boolean
    }
    class BookStatus {
        <<enumeration>>
        AVAILABLE
        LOANED
        RESERVED
        LOST
    }
    class Member {
        -String memberId
        -String name
        -MembershipType type
    }
    class Loan {
        -LocalDate borrowedOn
        -LocalDate dueOn
        -LocalDate returnedOn
        +isOverdue(LocalDate today) boolean
    }
    class FinePolicy {
        <<interface>>
        +calculate(Loan loan, LocalDate today) Money
    }
    class PerDayFinePolicy {
        -Money ratePerDay
        +calculate(Loan loan, LocalDate today) Money
    }
    class LoanService {
        -LoanRepository loans
        -FinePolicy finePolicy
        +borrow(Member m, String barcode) Loan
        +returnItem(String barcode) Money
    }
    Library "1" *-- "1" Catalog : owns
    Catalog "1" o-- "*" Book : indexes
    Book "1" *-- "1..*" BookItem : has copies
    BookItem --> BookStatus
    Member "1" --> "0..5" Loan : active
    Loan "*" --> "1" BookItem : of
    FinePolicy <|.. PerDayFinePolicy
    LoanService --> FinePolicy
    LoanService ..> Loan : creates
```

### Reading Cardinality
| Notation | Meaning | Example |
|---|---|---|
| `"1"` | exactly one | A loan has exactly one member |
| `"0..1"` | optional | A book item has 0 or 1 active loan |
| `"*"` or `"0..*"` | zero or many | A member has many loans over time |
| `"1..*"` | at least one | A book has at least one copy |
| `"0..5"` | bounded | Active loans limit |

### Translating Diagram → Java (Mapping Rules)

| Diagram feature | Java |
|---|---|
| `1 → *` | `private final List<X> xs` (initialize, never null) |
| `1 → 0..1` | `Optional<X>` getter or nullable field with documented contract |
| `*--` composition | Created inside the owner; no public `add` that accepts outside instances |
| `o--` aggregation | Passed in via constructor/`add` |
| `<<enumeration>>` | `enum` |
| `<<interface>>` | `interface` |
| `-field` | `private` (almost always) |

```java
public class Book {
    private final String isbn;
    private final String title;
    private final List<BookItem> items = new ArrayList<>(); // 1 -> 1..*  (composition)

    public Book(String isbn, String title) { this.isbn = isbn; this.title = title; }

    public BookItem addCopy(String barcode) {               // owner creates children
        BookItem item = new BookItem(barcode, this);
        items.add(item);
        return item;
    }
    public List<BookItem> items() { return List.copyOf(items); }
}
```

> [!warning] Anti-Pattern: Over-detailed diagrams
> Do not list getters/setters, every private helper, or `toString`. List **key fields and key public behaviors**. A 40-class diagram drawn in an interview is unreadable and unfinishable.

### Trade-offs
- **Too sparse:** interviewer cannot see responsibilities.
- **Too detailed:** you run out of time and invite nitpicks.
- **Sweet spot:** 6-12 classes, 2-4 methods each, arrows labeled with intent.

### FAANG Interview POV
- **Evaluated:** Correct arrows (composition vs association), cardinality, interfaces at the right places, no cyclic mess.
- **Follow-up:** *"Add multiple library branches."* (`Library` → `Branch`; `BookItem` now belongs to a branch; check what changes in your diagram.)
- **Trap:** Putting `FinePolicy` inside `Loan` as a hardcoded rule; interviewer then asks for "different fines for different member types."

---

## 3.3 Mastering Mermaid `sequenceDiagram`

### Core Concept & The "Why"
Class diagrams show **structure**; sequence diagrams show **behavior over time**: *who calls whom, in what order, with what return*. They expose hidden problems: a class that has to call six others (too coupled), or a missing method on an object.

### Syntax Cheat-Sheet

| Feature | Mermaid |
|---|---|
| Participant with alias | `participant LS as LoanService` |
| Actor (stick figure) | `actor M as Member` |
| Sync call | `A->>B: borrow(item)` |
| Return | `B-->>A: Loan` |
| Self-call | `A->>A: validate()` |
| Activation bar | `activate A` / `deactivate A` or `A->>+B:` / `B-->>-A:` |
| Conditional | `alt cond` ... `else` ... `end` |
| Optional | `opt cond` ... `end` |
| Loop | `loop each item` ... `end` |
| Parallel | `par` ... `and` ... `end` |
| Notes | `Note right of A: text` |
| Numbering | `autonumber` |

### Example: Borrow a Book (happy path + failures)

```mermaid
sequenceDiagram
    autonumber
    actor M as Member
    participant LS as LoanService
    participant C as Catalog
    participant LR as LoanRepository
    participant BI as BookItem
    participant N as NotificationService

    M->>+LS: borrow(memberId, barcode)
    LS->>+C: findItem(barcode)
    C-->>-LS: BookItem
    LS->>LR: countActiveLoans(memberId)
    LR-->>LS: 3
    alt limit reached or item unavailable
        LS-->>M: throw BorrowNotAllowedException
    else allowed
        LS->>BI: markLoaned()
        LS->>LR: save(new Loan)
        LS-)N: notifyDueDate(member, dueOn)
        LS-->>-M: Loan
    end
```

> [!info] Arrow types in Mermaid
> `->>` solid with arrowhead (sync call) · `-->>` dashed (return) · `-)` async (fire-and-forget, open arrowhead) · `-x` call that fails/lost.

### Example: Concurrency Made Visible

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant T2 as Thread 2
    participant S as Seat A1
    T1->>S: isAvailable()
    S-->>T1: true
    T2->>S: isAvailable()
    S-->>T2: true
    T1->>S: book()
    T2->>S: book()
    Note over T1,T2: RACE: both booked A1 (check-then-act)
```

Drawing this in an interview is a **powerful signal** that you see the race before the interviewer points it out (see Chapter 7).

### Trade-offs
- Not every flow deserves a sequence diagram. Draw it for the **1-2 central use cases** (e.g. "park a vehicle", "place order") and for **anything involving concurrency or external systems**.
- Too many participants (>7) means a God orchestrator or unclear boundaries.

### FAANG Interview POV
- **Evaluated:** Does each arrow correspond to a real method in your class diagram? Are returns/exceptions shown? Is orchestration in a *service*, not in entities with infrastructure access?
- **Follow-up:** *"What if notification fails?"* (Move to async queue; borrow still succeeds.) *"What if two members borrow the same copy?"* (Lock/atomic status update.)
- **Trap:** Sequence diagram uses methods missing from the class diagram. Interviewers check consistency.

---

## 3.4 State Diagrams for Object Lifecycles

### Core Concept & The "Why"
Many objects are not just data; they have a **lifecycle** with legal transitions: Orders go `CREATED → PAID → SHIPPED → DELIVERED`, and must never jump `CREATED → DELIVERED`. A state diagram makes **legal transitions explicit** so you can enforce them in code and avoid impossible states.

**Problem solved:** Boolean flags (`isPaid`, `isShipped`, `isCancelled`) allow 2^n combinations, most of them invalid. A single `status` with enforced transitions allows only what the business permits.

### Syntax Cheat-Sheet

| Feature | Mermaid |
|---|---|
| Start / end | `[*] --> A` / `A --> [*]` |
| Transition with trigger | `A --> B : pay()` |
| Guard | `A --> B : retry [attempts < 3]` |
| Composite state | `state Active { ... }` |
| Choice | `state if_state <<choice>>` |
| Note | `note right of A : text` |

### Example 1: Order Lifecycle

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAID : payment succeeds
    CREATED --> CANCELLED : user cancels
    PAID --> SHIPPED : warehouse dispatches
    PAID --> REFUND_PENDING : cancel after payment
    SHIPPED --> DELIVERED : courier confirms
    SHIPPED --> RETURN_REQUESTED : customer returns
    RETURN_REQUESTED --> REFUND_PENDING : item received
    REFUND_PENDING --> REFUNDED : refund processed
    DELIVERED --> [*]
    CANCELLED --> [*]
    REFUNDED --> [*]
```

### Example 2: Payment Lifecycle with Retries

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> PROCESSING : submit to gateway
    PROCESSING --> SUCCESS : gateway ok
    PROCESSING --> FAILED : gateway error
    FAILED --> PROCESSING : retry [attempts under 3]
    FAILED --> ABANDONED : retries exhausted
    SUCCESS --> REFUNDED : refund
    SUCCESS --> [*]
    ABANDONED --> [*]
    REFUNDED --> [*]
```

### Bad vs. Good Java

**❌ Bad: flags and unchecked jumps**
```java
public class Order {
    public boolean paid, shipped, delivered, cancelled;
    public void ship() { shipped = true; }   // allowed even if not paid or cancelled!
}
```

**✅ Good: enum with an explicit transition table**
```java
import java.util.EnumMap;
import java.util.EnumSet;
import java.util.Map;
import java.util.Set;

public enum OrderStatus {
    CREATED, PAID, SHIPPED, DELIVERED, CANCELLED, REFUND_PENDING, RETURN_REQUESTED, REFUNDED;

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = new EnumMap<>(OrderStatus.class);
    static {
        ALLOWED.put(CREATED,          EnumSet.of(PAID, CANCELLED));
        ALLOWED.put(PAID,             EnumSet.of(SHIPPED, REFUND_PENDING));
        ALLOWED.put(SHIPPED,          EnumSet.of(DELIVERED, RETURN_REQUESTED));
        ALLOWED.put(RETURN_REQUESTED, EnumSet.of(REFUND_PENDING));
        ALLOWED.put(REFUND_PENDING,   EnumSet.of(REFUNDED));
        ALLOWED.put(DELIVERED,        EnumSet.noneOf(OrderStatus.class));
        ALLOWED.put(CANCELLED,        EnumSet.noneOf(OrderStatus.class));
        ALLOWED.put(REFUNDED,         EnumSet.noneOf(OrderStatus.class));
    }

    public boolean canTransitionTo(OrderStatus next) { return ALLOWED.get(this).contains(next); }
}

public class Order {
    private OrderStatus status = OrderStatus.CREATED;

    public synchronized void transitionTo(OrderStatus next) {
        if (!status.canTransitionTo(next)) {
            throw new IllegalStateException(status + " -> " + next + " is not allowed");
        }
        status = next;
    }
    public synchronized OrderStatus status() { return status; }
}
```

**Walkthrough**
1. `ALLOWED` is a **data-driven transition table**; reviewing it equals reviewing the diagram.
2. `EnumMap`/`EnumSet` are compact, fast and type-safe.
3. `transitionTo` is the **only way** to change status → one choke point for validation, logging, event publishing.
4. `synchronized` makes check-and-set atomic (two threads cancelling and shipping simultaneously must not both succeed).

> [!info] Evolution path
> This enum-table approach is perfect for **simple** lifecycles. When each state has **different behavior** (a Vending Machine in `HAS_MONEY` vs `IDLE` reacts differently to `dispense()`), upgrade to the [[State Pattern]] (Chapter 6).

### Trade-offs & Warnings
> [!warning] Over-Engineering
> A State Pattern with 8 classes for a 3-state flag is overkill. Use an enum + table until behavior per state diverges.

### FAANG Interview POV
- **Evaluated:** You identify objects with lifecycles (Order, Payment, Booking, Elevator, Vending Machine) and draw legal transitions **before** coding.
- **Follow-ups:** *"Add partial refunds."* (New states or sub-state data?) *"Payment succeeds after the order timed out."* (Late event arrives in an illegal state; handle: compensate/refund, log, idempotently ignore.)
- **Trap:** **Concurrent transitions** and **idempotency**: the same "payment succeeded" webhook arrives twice. Either `transitionTo(PAID)` from `PAID` must be a no-op or you must dedupe by event ID.

> [!quote] HLD Connection
> A state diagram is the seed of a **saga** or workflow engine in HLD (Order → Payment → Inventory → Shipping with compensations). The same legal-transition thinking decides what each service's events can do.

---

## 3.5 Putting It All Together: The 15-Minute Modeling Routine

```mermaid
flowchart LR
    A["1. Clarify requirements"] --> B["2. Nouns and verbs"]
    B --> C["3. Class diagram: 6-10 classes"]
    C --> D["4. Sequence diagram for 1-2 core flows"]
    D --> E["5. State diagram for lifecycle objects"]
    E --> F["6. Confirm with interviewer, then code"]
```

> [!tip] Interview Gold
> Always **narrate while drawing** and ask *"Does this match your expectation before I code?"* This turns the interview into a collaboration and catches misunderstandings cheaply.

## 📌 Chapter 3 Cheat Sheet
- Nouns → classes/enums; verbs → methods on the **information expert**; rules → policies.
- Class diagram = structure; sequence = behavior; state = lifecycle legality.
- Use `*--` for ownership, `o--` for shared parts, `-->` for references, `..>` for transient use.
- Enum + transition table first; [[State Pattern]] only when behavior diverges per state.

## 🧪 Self-Test
1. Extract entities for "Design a hotel booking system." Which are enums? Which are policies?
2. Draw the sequence for "cancel a booking" including a refund and a notification.
3. Draw the lifecycle of a food-delivery order including "restaurant rejects".
4. Convert `Team 1 --> * Player` with `Player 1 --> 0..1 Team` into Java; what invariant must you maintain?

---

---

# Chapter 4 - Creational Design Patterns (Object Creation)

> [!abstract] Chapter Goals
> `new` is a hidden dependency. Creational patterns control **who creates objects, how, and when**, so the rest of your code never depends on concrete classes or messy construction logic.

> [!info] Pattern map
> | Pattern | Solves | One-liner |
> |---|---|---|
> | [[Singleton Pattern]] | Exactly one instance | Global access to a single shared object |
> | [[Factory Method Pattern]] | Which subclass to create | One creator, subclass decides the product |
> | [[Abstract Factory Pattern]] | Families of related objects | Create consistent sets of products |
> | [[Builder Pattern]] | Complex construction | Step-by-step, readable construction |
> | [[Prototype Pattern]] | Expensive creation | Clone an existing object |

---

## 4.1 Singleton Pattern

### Core Concept & The "Why"
Guarantee a class has **exactly one instance** and provide a global access point. **Real uses:** configuration registry, connection/thread pools, metrics registry, logger manager, in-process cache.

**Problem solved:** Multiple instances of something that must be unique (two config objects disagreeing, two pools exceeding DB connection limits).

```mermaid
classDiagram
    class ConfigManager {
        -ConfigManager instance$
        -Map~String,String~ properties
        -ConfigManager()
        +getInstance()$ ConfigManager
        +get(String key) String
    }
    class ClientA
    class ClientB
    ClientA ..> ConfigManager : getInstance
    ClientB ..> ConfigManager : getInstance
```

### Bad vs. Good

**❌ Bad: lazy, not thread-safe**
```java
public class ConfigManager {
    private static ConfigManager instance;
    private ConfigManager() { }
    public static ConfigManager getInstance() {
        if (instance == null) {                 // two threads can both see null
            instance = new ConfigManager();     // two instances created
        }
        return instance;
    }
}
```

**✅ Option 1: Eager initialization** (simplest, thread-safe via class loading)
```java
public final class ConfigManager {
    private static final ConfigManager INSTANCE = new ConfigManager();
    private ConfigManager() { }
    public static ConfigManager getInstance() { return INSTANCE; }
}
```

**✅ Option 2: Double-Checked Locking (DCL)** (lazy + fast after init)
```java
public final class ConfigManager {
    private static volatile ConfigManager instance;   // volatile is REQUIRED

    private ConfigManager() { }

    public static ConfigManager getInstance() {
        ConfigManager local = instance;               // 1st check, no lock
        if (local == null) {
            synchronized (ConfigManager.class) {
                local = instance;                     // 2nd check, with lock
                if (local == null) {
                    instance = local = new ConfigManager();
                }
            }
        }
        return local;
    }
}
```
**Why `volatile`?** `new X()` is three steps: allocate memory, run constructor, assign reference. Without `volatile`, the JVM may **reorder** so the reference is published *before* the constructor finishes, and another thread sees a **half-constructed object**. `volatile` forbids this reordering (see [[Java Memory Model]]).

**✅ Option 3: Bill Pugh (Initialization-on-Demand Holder)** (lazy, no explicit locking)
```java
public final class ConfigManager {
    private ConfigManager() { }

    private static class Holder {
        private static final ConfigManager INSTANCE = new ConfigManager();
    }

    public static ConfigManager getInstance() { return Holder.INSTANCE; }
}
```
The nested `Holder` class is loaded **only on first call** to `getInstance()`, and the JVM guarantees class initialization is **thread-safe**.

**✅ Option 4: Enum Singleton** (Joshua Bloch's recommendation)
```java
public enum ConfigManager {
    INSTANCE;

    private final Map<String, String> props = new java.util.concurrent.ConcurrentHashMap<>();

    public String get(String key) { return props.get(key); }
    public void set(String key, String value) { props.put(key, value); }
}
// ConfigManager.INSTANCE.get("db.url");
```
Immune to **reflection** and **serialization** attacks (both can create a second instance of a normal singleton).

### Comparison

| Approach | Lazy | Thread-safe | Reflection/Serialization safe | Complexity |
|---|---|---|---|---|
| Eager | No | Yes | No | Lowest |
| Synchronized method | Yes | Yes | No | Slow (lock each call) |
| DCL + `volatile` | Yes | Yes | No | Medium (easy to get wrong) |
| Bill Pugh | Yes | Yes | No | Low |
| Enum | No (on first use of enum class) | Yes | **Yes** | Lowest |

### Trade-offs & Over-Engineering Warnings
> [!warning] Anti-Pattern: Singleton is often a global variable in disguise
> - **Hidden dependencies:** `OrderService` calls `Config.getInstance()` internally; callers cannot see or replace it → hard to test (violates [[Dependency Inversion Principle (DIP)]]).
> - **Shared mutable state** → race conditions.
> - **Tests contaminate each other.**
>
> **Better:** make one instance at the composition root and **inject** it. "Singleton *lifetime*, not Singleton *pattern*." (This is what Spring's default bean scope does.)

> [!warning] Edge cases
> Multiple **class loaders** (app servers) → multiple "singletons". In **distributed systems**, a singleton is *per JVM*, not per cluster; cluster-wide uniqueness needs leader election/DB locks.

### FAANG Interview POV
- **Evaluated:** Can you write thread-safe lazy initialization and *explain `volatile`*? Do you know when **not** to use Singleton?
- **Follow-ups:** *"Make it testable."* (Inject an interface.) *"Break your own singleton."* (Reflection `setAccessible`, serialization, cloning, multiple class loaders.) *"Why enum?"*
- **Trap:** Using DCL **without `volatile`**. A very common elimination mistake.

> [!tip] Interview Gold
> Give the **Bill Pugh or Enum** version by default and *mention DCL* to show depth. Then say: "In a real service I'd inject it instead of calling `getInstance()` everywhere."

---

## 4.2 Factory Method Pattern

### Core Concept & The "Why"
Define an interface for creating an object, but let **subclasses (or a dedicated factory) decide which class to instantiate**. The caller asks for a *kind* of thing and receives an abstraction.

**Problem solved:** `new ConcreteClass()` scattered through the code, plus `if/switch` on type to choose the class. Adding a new type means hunting down every switch ([[Open/Closed Principle (OCP)]]).

```mermaid
classDiagram
    class Notification {
        <<interface>>
        +send(String to, String msg) void
    }
    class EmailNotification
    class SmsNotification
    class PushNotification
    class NotificationFactory {
        <<abstract>>
        +create()* Notification
        +notifyUser(String to, String msg) void
    }
    class EmailFactory
    class SmsFactory
    Notification <|.. EmailNotification
    Notification <|.. SmsNotification
    Notification <|.. PushNotification
    NotificationFactory <|-- EmailFactory
    NotificationFactory <|-- SmsFactory
    NotificationFactory ..> Notification : creates
```

**❌ Bad**
```java
public void notifyUser(String type, String to, String msg) {
    Notification n;
    if (type.equals("EMAIL")) n = new EmailNotification();
    else if (type.equals("SMS")) n = new SmsNotification();
    else throw new IllegalArgumentException();
    n.send(to, msg);
}
```

**✅ Good (a) Classic Factory Method**
```java
public abstract class NotificationFactory {
    protected abstract Notification create();            // the factory method

    public void notifyUser(String to, String msg) {      // shared logic uses the product
        Notification n = create();
        n.send(to, msg);
    }
}

public class EmailFactory extends NotificationFactory {
    @Override protected Notification create() { return new EmailNotification(); }
}
```

**✅ Good (b) Pragmatic "Simple Factory" with registry (what you'll usually write)**
```java
public enum Channel { EMAIL, SMS, PUSH }

public class NotificationFactory {
    private final Map<Channel, Supplier<Notification>> registry = new EnumMap<>(Channel.class);

    public NotificationFactory() {
        registry.put(Channel.EMAIL, EmailNotification::new);
        registry.put(Channel.SMS,   SmsNotification::new);
        registry.put(Channel.PUSH,  PushNotification::new);
    }

    public Notification create(Channel channel) {
        Supplier<Notification> s = registry.get(channel);
        if (s == null) throw new IllegalArgumentException("Unsupported channel: " + channel);
        return s.get();
    }

    public void register(Channel c, Supplier<Notification> s) { registry.put(c, s); } // extensible
}
```

**Walkthrough:** The `if/else` is replaced with a **map from key → constructor reference**. Adding `WHATSAPP` = one enum value + one `register`/map line + one class. Callers depend only on `Notification`. `Supplier` lets you inject configured instances too.

> [!info] Terminology (interviewers care)
> - **Simple Factory**: one class with a creation method (not a GoF pattern, but the most common).
> - **Factory Method**: creation deferred to **subclasses** via inheritance.
> - **Abstract Factory**: creates **families** of products (next section).

### Trade-offs & Warnings
> [!warning] Over-Engineering
> A factory for a class with one implementation and trivial constructor is ceremony. Use a factory when: the **concrete type varies** at runtime, construction is **non-trivial** (needs configuration, pooling, caching), or you want to **hide** concrete types from callers.

### FAANG Interview POV
- **Evaluated:** Notice vehicles, payment methods, notification channels, shapes: "types chosen at runtime" → factory.
- **Follow-ups:** *"Add a new payment method without modifying existing code."* (Registry or `ServiceLoader`.) *"Some gateways need API keys."* (Factory receives config; or `Supplier` closes over it.)
- **Trap:** The factory itself containing a growing `switch`: you only moved the `if/else`. Use a registry map. Also **thread safety** of the registry if registering at runtime (`ConcurrentHashMap`).

---

## 4.3 Abstract Factory Pattern

### Core Concept & The "Why"
Provide an interface for creating **families of related objects** without specifying concrete classes. The key guarantee is **consistency**: you cannot accidentally mix a Windows button with a macOS checkbox.

**Problem solved:** Multiple related products that must vary *together* (UI themes, cloud providers: AWS S3 + SQS + SNS vs GCP GCS + Pub/Sub, DB drivers: connection + statement + result set).

```mermaid
classDiagram
    class CloudFactory {
        <<interface>>
        +createStorage() Storage
        +createQueue() MessageQueue
    }
    class AwsFactory
    class GcpFactory
    class Storage {
        <<interface>>
        +upload(String key, byte[] data) void
    }
    class MessageQueue {
        <<interface>>
        +publish(String msg) void
    }
    class S3Storage
    class GcsStorage
    class SqsQueue
    class PubSubQueue
    CloudFactory <|.. AwsFactory
    CloudFactory <|.. GcpFactory
    Storage <|.. S3Storage
    Storage <|.. GcsStorage
    MessageQueue <|.. SqsQueue
    MessageQueue <|.. PubSubQueue
    AwsFactory ..> S3Storage
    AwsFactory ..> SqsQueue
    GcpFactory ..> GcsStorage
    GcpFactory ..> PubSubQueue
    class App {
        -CloudFactory factory
    }
    App --> CloudFactory
```

**❌ Bad: client mixes families by hand**
```java
Storage s = new S3Storage();
MessageQueue q = new PubSubQueue();   // AWS storage with GCP queue: inconsistent, compiles fine
```

**✅ Good**
```java
public interface CloudFactory {
    Storage createStorage();
    MessageQueue createQueue();
}

public class AwsFactory implements CloudFactory {
    public Storage createStorage()    { return new S3Storage(); }
    public MessageQueue createQueue() { return new SqsQueue(); }
}
public class GcpFactory implements CloudFactory {
    public Storage createStorage()    { return new GcsStorage(); }
    public MessageQueue createQueue() { return new PubSubQueue(); }
}

public class BackupApp {
    private final Storage storage;
    private final MessageQueue queue;

    public BackupApp(CloudFactory factory) {         // client sees ONLY abstractions
        this.storage = factory.createStorage();
        this.queue = factory.createQueue();
    }
    public void run(byte[] data) { storage.upload("backup", data); queue.publish("done"); }
}

// Selected once at startup:
CloudFactory f = "aws".equals(System.getenv("CLOUD")) ? new AwsFactory() : new GcpFactory();
new BackupApp(f).run(bytes);
```

**Walkthrough:** `BackupApp` cannot construct a mismatched pair, because both products come from one factory instance. Switching provider changes **one line** at startup.

### Trade-offs & Warnings
> [!warning] Over-Engineering and rigidity
> - Adding a **new product type** (e.g. `createCache()`) forces changes in **every factory**. Abstract Factory is closed to new *products*, open to new *families*.
> - Many classes for few real variations. If you only ever have one family, you do not need it.
> - Often replaced in modern Java by **DI containers/config profiles**.

### FAANG Interview POV
- **Evaluated:** Recognizing the "family" in game UIs (themes), cross-platform kits, multi-cloud, or multi-region payment stacks. Distinguishing it from Factory Method is a favorite question.
- **Follow-up:** *"Add a Dark theme / Azure provider."* (One new factory + products.) *"Add a Cache product."* (Pain point: now you discuss the trade-off.)
- **Trap:** Confusing with Factory Method. Say: *"Factory Method creates **one product** via inheritance; Abstract Factory creates **a family** via composition."*

---

## 4.4 Builder Pattern

### Core Concept & The "Why"
Separate the **construction** of a complex object from its representation, building it **step by step** with readable, named methods.

**Problem solved:** The **telescoping constructor** anti-pattern: many optional parameters produce unreadable calls (`new Pizza(12, true, false, true, null, 3)`), swapped same-typed arguments compile fine, and objects can be left in half-initialized states when using setters.

```mermaid
classDiagram
    class HttpRequest {
        -String url
        -String method
        -Map~String,String~ headers
        -String body
        -int timeoutMs
        -HttpRequest(Builder b)
        +builder()$ Builder
    }
    class Builder {
        -String url
        -String method
        -Map~String,String~ headers
        -String body
        -int timeoutMs
        +url(String u) Builder
        +method(String m) Builder
        +header(String k, String v) Builder
        +body(String b) Builder
        +timeoutMs(int t) Builder
        +build() HttpRequest
    }
    HttpRequest --> Builder : nested class
    Builder ..> HttpRequest : builds
```

**❌ Bad: telescoping constructors and mutable setters**
```java
new HttpRequest("https://api.x.com", "POST", null, "{...}", 0, 3, true, false); // what is 0? 3?

HttpRequest r = new HttpRequest();     // half-built object escapes
r.setUrl("https://api.x.com");         // forgot method; compiles, fails at runtime
```

**✅ Good: immutable object + fluent builder with validation**
```java
import java.util.HashMap;
import java.util.Map;
import java.util.Collections;

public final class HttpRequest {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final String body;
    private final int timeoutMs;

    private HttpRequest(Builder b) {                       // private: only Builder can construct
        this.url = b.url;
        this.method = b.method;
        this.headers = Collections.unmodifiableMap(new HashMap<>(b.headers));
        this.body = b.body;
        this.timeoutMs = b.timeoutMs;
    }

    public static Builder builder(String url) { return new Builder(url); }  // required params up front

    public String url() { return url; }
    public String method() { return method; }
    public Map<String, String> headers() { return headers; }
    public String body() { return body; }
    public int timeoutMs() { return timeoutMs; }

    public static final class Builder {
        private final String url;                           // required
        private String method = "GET";                      // optional with defaults
        private final Map<String, String> headers = new HashMap<>();
        private String body;
        private int timeoutMs = 3000;

        private Builder(String url) { this.url = url; }

        public Builder method(String m)             { this.method = m; return this; }
        public Builder header(String k, String v)   { this.headers.put(k, v); return this; }
        public Builder body(String b)               { this.body = b; return this; }
        public Builder timeoutMs(int t)             { this.timeoutMs = t; return this; }

        public HttpRequest build() {
            if (url == null || url.isBlank()) throw new IllegalStateException("url required");
            if (body != null && method.equals("GET")) throw new IllegalStateException("GET cannot have body");
            if (timeoutMs <= 0) throw new IllegalStateException("timeout must be positive");
            return new HttpRequest(this);                  // cross-field validation in ONE place
        }
    }
}

// Usage: reads like a sentence
HttpRequest req = HttpRequest.builder("https://api.x.com/orders")
        .method("POST")
        .header("Content-Type", "application/json")
        .body("{\"id\":1}")
        .timeoutMs(5000)
        .build();
```

**Walkthrough**
1. Private constructor → **the only path** to an `HttpRequest` is through a validated `build()`.
2. All fields `final` → the product is **immutable**, hence automatically thread-safe.
3. Required values are constructor args of the Builder; optional have defaults.
4. `build()` performs **cross-field validation** (impossible with setters).
5. Defensive copy of `headers` prevents later builder mutation from changing the product.

> [!tip] Modern shortcuts
> - Lombok `@Builder`; Java **records** for simple immutable data (but records lack optional-parameter ergonomics).
> - JDK examples: `StringBuilder`, `HttpRequest.newBuilder()`, `Stream.Builder`.
> - **Director** (GoF): a class that knows common recipes (`standardJsonPost()`); rarely needed in practice.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> A class with 2-3 parameters does not need a builder; use a constructor or static factory. Builders add **~30 lines of boilerplate** and one extra allocation. Do not build a builder for objects that are **mutable by nature**.

### FAANG Interview POV
- **Evaluated:** Natural fit for `Pizza`, `Computer`, `Query`, `Notification`, `Meeting` objects with many optional fields. Interviewers want **immutability + validation in `build()`**.
- **Follow-ups:** *"Make this thread-safe."* (Immutable product; builder itself is **not** thread-safe and should not be shared.) *"Add a new optional field."* (One field + one method; no constructor ripple.)
- **Trap:** Returning the *same* mutable collection from the product (`headers`) → defensive copies. Also forgetting that builder reuse after `build()` can leak state.

---

## 4.5 Prototype Pattern

### Core Concept & The "Why"
Create new objects by **cloning an existing instance (the prototype)** instead of constructing from scratch.

**Problem solved:** Construction that is **expensive** (loading from DB/network/disk, heavy computation, parsing a big config) or where you only know the *template* at runtime (game enemies, document templates, default user settings, test fixtures).

```mermaid
classDiagram
    class Prototype~T~ {
        <<interface>>
        +copy() T
    }
    class Enemy {
        -String type
        -int health
        -Weapon weapon
        -List~Skill~ skills
        +copy() Enemy
    }
    class EnemyRegistry {
        -Map~String,Enemy~ prototypes
        +register(String key, Enemy e) void
        +spawn(String key) Enemy
    }
    Prototype <|.. Enemy
    EnemyRegistry o-- Enemy : prototypes
```

**❌ Bad: re-do expensive work on every instance**
```java
for (int i = 0; i < 10_000; i++) {
    Enemy e = new Enemy(loadStatsFromDb("orc"), loadModelFromDisk("orc.obj")); // 10,000 DB + IO hits
    world.add(e);
}
```

**✅ Good: load once, clone many (deep copy where needed)**
```java
public class Enemy {
    private final String type;
    private int health;
    private final Weapon weapon;          // mutable → must be deep copied
    private final List<Skill> skills;     // mutable collection

    public Enemy(String type, int health, Weapon weapon, List<Skill> skills) {
        this.type = type; this.health = health; this.weapon = weapon; this.skills = skills;
    }

    // Copy constructor: explicit, type-safe, no Cloneable pitfalls
    public Enemy(Enemy other) {
        this.type = other.type;
        this.health = other.health;
        this.weapon = new Weapon(other.weapon);                       // deep
        this.skills = other.skills.stream().map(Skill::new).collect(java.util.stream.Collectors.toList());
    }

    public Enemy copy() { return new Enemy(this); }
}

public class EnemyRegistry {
    private final Map<String, Enemy> prototypes = new java.util.concurrent.ConcurrentHashMap<>();

    public void register(String key, Enemy prototype) { prototypes.put(key, prototype); }

    public Enemy spawn(String key) {
        Enemy proto = prototypes.get(key);
        if (proto == null) throw new IllegalArgumentException("Unknown enemy: " + key);
        return proto.copy();
    }
}

// Expensive load happens ONCE:
registry.register("orc", new Enemy("orc", 100, loadWeapon(), loadSkills()));
for (int i = 0; i < 10_000; i++) world.add(registry.spawn("orc"));
```

**Walkthrough:** A **copy constructor** replaces `Object.clone()`. The critical detail is **deep vs shallow copy**: if `skills` were copied by reference, changing one enemy's skill list would change all 10,000.

> [!warning] Anti-Pattern: `Cloneable` / `Object.clone()`
> Effective Java advises against it: it's a broken contract (no constructor call, `final` fields can't be reassigned, shallow by default, checked exception, protected). Prefer **copy constructors** or **copy factory methods**, or **serialization-based** deep copies for large graphs (slower).

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Deep copying complex graphs with cycles is hard and error-prone. If construction is cheap, just call `new`. Immutable objects need **no cloning at all**; share them.

### FAANG Interview POV
- **Evaluated:** Do you know **shallow vs deep** copy and the issues with `Cloneable`? Can you identify prototype use cases (game units, document/template copies, cached config snapshots)?
- **Follow-ups:** *"Spawning 1M enemies; memory?"* (Consider **Flyweight**: share immutable intrinsic data, store only per-instance state.) *"Clone while another thread modifies the prototype."* (Copy under a lock or keep prototypes immutable.)
- **Trap:** Shallow copy sharing a mutable `List` → silent cross-contamination bug.

---

## 4.6 Choosing the Right Creational Pattern

```mermaid
flowchart TD
    Q1{"Need exactly one shared instance?"} -->|Yes| S["Singleton, or better: inject a single instance"]
    Q1 -->|No| Q2{"Many optional or complex construction params?"}
    Q2 -->|Yes| B["Builder"]
    Q2 -->|No| Q3{"Type chosen at runtime?"}
    Q3 -->|Yes| Q4{"Need consistent families of products?"}
    Q4 -->|Yes| AF["Abstract Factory"]
    Q4 -->|No| FM["Factory Method / Simple Factory"]
    Q3 -->|No| Q5{"Construction expensive but similar objects needed?"}
    Q5 -->|Yes| P["Prototype"]
    Q5 -->|No| N["Plain constructor / static factory"]
```

> [!tip] Interview Gold
> In case-study rounds these patterns appear as: **Singleton** (`ParkingLot`, `Logger`), **Factory** (vehicle/payment/notification types), **Builder** (complex request/ticket objects). State the pattern **only when the requirement justifies it**: "Vehicle types are chosen from user input, so I'll use a factory to keep `new` out of the service."

> [!bug] Concurrency / Edge-Case Trap
> Singleton/lazy factories/registries are the **first place** interviewers probe for thread safety: lazy init races, non-`volatile` DCL, registries mutated while read. Prefer **immutable objects** and `ConcurrentHashMap.computeIfAbsent` for lazily created cached instances.

## 📌 Chapter 4 Cheat Sheet
- **Singleton:** Enum/Bill Pugh default; DCL needs `volatile`; prefer injection.
- **Factory Method / Simple Factory:** Remove `new` + `switch` from callers; use a registry map.
- **Abstract Factory:** Families that must stay consistent; easy new families, hard new products.
- **Builder:** Immutable product, validation in `build()`, kills telescoping constructors.
- **Prototype:** Clone expensive objects; copy constructors; deep vs shallow.

## 🧪 Self-Test
1. Why is DCL broken without `volatile`? Describe the reordering.
2. Write a factory that lets users add new `PaymentMethod` implementations at runtime thread-safely.
3. Difference between Factory Method and Abstract Factory in one sentence?
4. Build `Pizza` with size (required), cheese/toppings/crust (optional) using a Builder with validation ("vegan pizza cannot have cheese type = mozzarella").
5. List three ways to break a classic Singleton and how Enum resists each.

---

---

# Chapter 5 - Structural Design Patterns (Object Composition)

> [!abstract] Chapter Goals
> Structural patterns answer: **how do we assemble classes and objects into larger structures** while keeping them flexible? Nearly all of them are [[Favor Composition over Inheritance]] in action: wrap, delegate, and compose.

> [!info] Pattern map
> | Pattern | Intent | Memory hook |
> |---|---|---|
> | [[Adapter Pattern]] | Make incompatible interfaces work together | Travel plug adapter |
> | [[Decorator Pattern]] | Add behavior dynamically by wrapping | Russian dolls / toppings |
> | [[Facade Pattern]] | One simple entry point to a complex subsystem | Hotel concierge |
> | [[Proxy Pattern]] | Stand-in that controls access to another object | Bouncer / receptionist |
> | [[Composite Pattern]] | Treat single objects and groups uniformly | Folder contains files and folders |
>
> **Wrapper family tip (interview favorite):** Adapter *changes* the interface · Decorator *keeps* the interface and *adds* behavior · Proxy *keeps* the interface and *controls access* · Facade *defines a new, simpler* interface.

---

## 5.1 Adapter Pattern

### Core Concept & The "Why"
Convert the interface of a class into the interface **your code expects**. You cannot (or should not) modify the third-party/legacy class, so you write a thin translator.

**Problem solved:** Integrating multiple vendors with different method names, argument shapes, units and error models. Without an adapter, vendor-specific code leaks into business logic and every vendor change ripples everywhere.

```mermaid
classDiagram
    class PaymentProcessor {
        <<interface>>
        +pay(String orderId, Money amount) PaymentResult
    }
    class CheckoutService {
        -PaymentProcessor processor
        +checkout(Order o) void
    }
    class StripeAdapter {
        -StripeClient client
        +pay(String orderId, Money amount) PaymentResult
    }
    class RazorpayAdapter {
        -RazorpayApi api
        +pay(String orderId, Money amount) PaymentResult
    }
    class StripeClient {
        +createCharge(long cents, String currency, String token) StripeCharge
    }
    class RazorpayApi {
        +makePayment(double rupees, String ref) RpResponse
    }
    CheckoutService --> PaymentProcessor
    PaymentProcessor <|.. StripeAdapter
    PaymentProcessor <|.. RazorpayAdapter
    StripeAdapter --> StripeClient : adaptee
    RazorpayAdapter --> RazorpayApi : adaptee
```

**❌ Bad: vendor details leak into the service**
```java
public class CheckoutService {
    public void checkout(Order o, String vendor) {
        if (vendor.equals("STRIPE")) {
            StripeCharge c = new StripeClient().createCharge(o.total().multiply(BigDecimal.valueOf(100)).longValue(), "USD", o.token());
            if (!c.isPaid()) throw new RuntimeException();
        } else if (vendor.equals("RAZORPAY")) {
            RpResponse r = new RazorpayApi().makePayment(o.total().doubleValue(), o.id());
            if (!"captured".equals(r.getStatus())) throw new RuntimeException();
        }
    }
}
```

**✅ Good: object adapter (composition)**
```java
public interface PaymentProcessor {
    PaymentResult pay(String orderId, Money amount);
}

public class StripeAdapter implements PaymentProcessor {
    private final StripeClient client;                       // the adaptee, composed

    public StripeAdapter(StripeClient client) { this.client = client; }

    @Override
    public PaymentResult pay(String orderId, Money amount) {
        long cents = amount.value().movePointRight(2).longValueExact();   // unit translation
        try {
            StripeCharge charge = client.createCharge(cents, amount.currency(), orderId);
            return charge.isPaid() ? PaymentResult.success(charge.getId())
                                   : PaymentResult.failure(charge.getFailureMessage());
        } catch (StripeException e) {                                      // error-model translation
            return PaymentResult.failure(e.getMessage());
        }
    }
}

public class RazorpayAdapter implements PaymentProcessor {
    private final RazorpayApi api;
    public RazorpayAdapter(RazorpayApi api) { this.api = api; }

    @Override
    public PaymentResult pay(String orderId, Money amount) {
        RpResponse r = api.makePayment(amount.value().doubleValue(), orderId);
        return "captured".equals(r.getStatus()) ? PaymentResult.success(r.getRef())
                                                : PaymentResult.failure(r.getStatus());
    }
}

public class CheckoutService {
    private final PaymentProcessor processor;
    public CheckoutService(PaymentProcessor processor) { this.processor = processor; }

    public void checkout(Order o) {
        PaymentResult result = processor.pay(o.id(), o.total());
        if (!result.isSuccess()) throw new PaymentFailedException(result.message());
        // ...
    }
}
```

**Walkthrough**
1. `PaymentProcessor` is **your** interface, shaped by *your* domain, not by any vendor.
2. Each adapter does three translations: **method signature**, **units/types** (dollars → cents), and **error model** (vendor exceptions → `PaymentResult`).
3. `CheckoutService` is unaware of Stripe or Razorpay; adding PayPal = one new adapter ([[Open/Closed Principle (OCP)]]).
4. Pair with a [[Factory Method Pattern]] to select which adapter to build.

> [!info] Object vs Class Adapter
> **Object adapter** (above) uses composition: flexible, can adapt subclasses of the adaptee. **Class adapter** uses multiple inheritance, which Java lacks for classes; so in Java, always use object adapters.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> - Do not adapt code **you own**: change the interface instead.
> - Adapters can become **fat translators** with business logic. Keep them pure translation.
> - An adapter over an adapter over an adapter signals a design smell.
> - Avoid leaking vendor types (`StripeCharge`) through your interface.

### FAANG Interview POV
- **Evaluated:** Payment gateway integration, third-party logistics/maps/SMS providers, legacy XML → new JSON, temperature/unit conversions.
- **Follow-ups:** *"Stripe is down; fall back to Razorpay."* (Decorator or Chain around adapters: `FallbackPaymentProcessor`.) *"Gateways return async webhooks."* (Interface needs a callback/event or a state machine, a sign the abstraction was too narrow.)
- **Trap:** The **lowest-common-denominator** problem: gateway-specific features (3DS, saved cards) don't fit one interface. Discuss capability interfaces ([[Interface Segregation Principle (ISP)]]) instead of `instanceof` checks.

---

## 5.2 Decorator Pattern

### Core Concept & The "Why"
**Attach additional responsibilities to an object dynamically** by wrapping it in objects that implement the **same interface**. Each decorator *has a* component and *is a* component.

**Problem solved:** **Subclass explosion** when features combine freely. Pizza with cheese, olives, mushrooms (any combo) would need 2^n subclasses via inheritance. Decorators let you **stack** features at runtime.

```mermaid
classDiagram
    class Pizza {
        <<interface>>
        +cost() BigDecimal
        +description() String
    }
    class PlainPizza
    class ToppingDecorator {
        <<abstract>>
        #Pizza inner
        +cost() BigDecimal
        +description() String
    }
    class Cheese
    class Olives
    class Mushrooms
    Pizza <|.. PlainPizza
    Pizza <|.. ToppingDecorator
    ToppingDecorator o-- Pizza : wraps
    ToppingDecorator <|-- Cheese
    ToppingDecorator <|-- Olives
    ToppingDecorator <|-- Mushrooms
```

**❌ Bad: inheritance explosion**
```java
class Pizza {}
class CheesePizza extends Pizza {}
class CheeseOlivePizza extends Pizza {}
class CheeseOliveMushroomPizza extends Pizza {}
// ...2^n classes; "extra cheese twice" is impossible
```

**✅ Good**
```java
import java.math.BigDecimal;

public interface Pizza {
    BigDecimal cost();
    String description();
}

public class PlainPizza implements Pizza {
    public BigDecimal cost()      { return new BigDecimal("200"); }
    public String description()   { return "Plain pizza"; }
}

public abstract class ToppingDecorator implements Pizza {
    protected final Pizza inner;                           // wraps the SAME interface
    protected ToppingDecorator(Pizza inner) { this.inner = inner; }
}

public class Cheese extends ToppingDecorator {
    public Cheese(Pizza inner) { super(inner); }
    public BigDecimal cost()    { return inner.cost().add(new BigDecimal("40")); }
    public String description() { return inner.description() + ", cheese"; }
}

public class Olives extends ToppingDecorator {
    public Olives(Pizza inner) { super(inner); }
    public BigDecimal cost()    { return inner.cost().add(new BigDecimal("30")); }
    public String description() { return inner.description() + ", olives"; }
}

// Usage: stack at runtime, any order, any repetition
Pizza order = new Cheese(new Cheese(new Olives(new PlainPizza())));
System.out.println(order.description() + " = " + order.cost());   // Plain pizza, olives, cheese, cheese = 310
```

**Walkthrough:** Execution unwinds like nested calls: `Cheese.cost()` → `Cheese.cost()` → `Olives.cost()` → `PlainPizza.cost()` (200) → +30 → +40 → +40. N toppings = N classes, not 2^N.

**Second real-world example: Logger formatting / middleware** ([[Chain of Responsibility Pattern]] is similar)
```java
public interface Logger { void log(String msg); }

public class ConsoleLogger implements Logger {
    public void log(String msg) { System.out.println(msg); }
}
public class TimestampLogger implements Logger {
    private final Logger next;
    public TimestampLogger(Logger next) { this.next = next; }
    public void log(String msg) { next.log(java.time.Instant.now() + " " + msg); }
}
public class JsonLogger implements Logger {
    private final Logger next;
    public JsonLogger(Logger next) { this.next = next; }
    public void log(String msg) { next.log("{\"msg\":\"" + msg.replace("\"", "\\\"") + "\"}"); }
}

Logger logger = new TimestampLogger(new JsonLogger(new ConsoleLogger()));
```

> [!info] The JDK uses it everywhere
> `new BufferedReader(new InputStreamReader(new FileInputStream(f)))`, `Collections.unmodifiableList(...)`, `Collections.synchronizedMap(...)`.

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - **Many small classes**; debugging stack traces through 6 wrappers is painful.
> - **Order matters** (`Timestamp(Json(x))` ≠ `Json(Timestamp(x))`).
> - Identity checks (`==`, `instanceof`) break through wrappers.
> - Don't use it when the "decoration" is **fixed**; use a field/flag. Don't confuse with [[Proxy Pattern]] (access control, not feature addition).
> - If the interface is **large**, every decorator must forward every method; consider Java dynamic proxies.

### FAANG Interview POV
- **Evaluated:** Pizza/Coffee ("Starbucks") orders, text formatting, logging, compression/encryption streams, middleware, tax/fee stacking in a bill.
- **Follow-ups:** *"Add 'remove cheese'."* (Decorators can't un-wrap; discuss alternative models, e.g. an `OrderItem` with a topping list: decorators suit **additive** behavior.) *"Price differs by size."* (Size becomes part of the base; the decorator asks `inner.size()`, or pass a pricing strategy.)
- **Trap:** Mutable decorators shared across threads, e.g. a decorator that caches or counts. Make decorators **stateless/immutable**, or confine them per request.

---

## 5.3 Facade Pattern

### Core Concept & The "Why"
Provide a **single, simplified interface** to a complex subsystem (many classes, strict call ordering). Clients talk to the facade; the facade coordinates the internals.

**Problem solved:** Clients must know **which of 8 classes to call, in what order**, and how to handle partial failures. That knowledge gets duplicated (violating [[DRY]]) and couples every caller to the subsystem's internals ([[Law of Demeter]]).

```mermaid
classDiagram
    class OrderFacade {
        -InventoryService inventory
        -PaymentService payment
        -ShippingService shipping
        -NotificationService notifier
        +placeOrder(OrderRequest r) OrderConfirmation
    }
    class InventoryService {
        +reserve(String sku, int qty) boolean
    }
    class PaymentService {
        +charge(Money m) PaymentResult
    }
    class ShippingService {
        +schedule(Address a) TrackingId
    }
    class NotificationService {
        +send(String to, String msg) void
    }
    class Client
    Client --> OrderFacade
    OrderFacade --> InventoryService
    OrderFacade --> PaymentService
    OrderFacade --> ShippingService
    OrderFacade --> NotificationService
```

```mermaid
sequenceDiagram
    participant C as Client
    participant F as OrderFacade
    participant I as Inventory
    participant P as Payment
    participant S as Shipping
    participant N as Notifier
    C->>F: placeOrder(request)
    F->>I: reserve(sku, qty)
    I-->>F: true
    F->>P: charge(total)
    P-->>F: success
    F->>S: schedule(address)
    S-->>F: trackingId
    F-)N: send(confirmation)
    F-->>C: OrderConfirmation
```

**❌ Bad: every client orchestrates**
```java
// In controller A, controller B, batch job C ... copy-pasted:
if (!inventory.reserve(sku, qty)) throw new OutOfStock();
PaymentResult p = payment.charge(total);
if (!p.ok()) { inventory.release(sku, qty); throw new PaymentFailed(); }   // forgot in controller B!
TrackingId t = shipping.schedule(addr);
notifier.send(user, "Shipped " + t);
```

**✅ Good**
```java
public class OrderFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;
    private final NotificationService notifier;

    public OrderFacade(InventoryService i, PaymentService p, ShippingService s, NotificationService n) {
        this.inventory = i; this.payment = p; this.shipping = s; this.notifier = n;
    }

    public OrderConfirmation placeOrder(OrderRequest r) {
        if (!inventory.reserve(r.sku(), r.qty())) throw new OutOfStockException(r.sku());
        try {
            PaymentResult paid = payment.charge(r.total());
            if (!paid.isSuccess()) throw new PaymentFailedException(paid.message());
            TrackingId tracking = shipping.schedule(r.address());
            notifier.send(r.userEmail(), "Order shipped: " + tracking);
            return new OrderConfirmation(paid.transactionId(), tracking);
        } catch (RuntimeException e) {
            inventory.release(r.sku(), r.qty());          // compensation in ONE place
            throw e;
        }
    }
}
```

**Walkthrough:** The ordering, rollback and error handling live **once**. Clients call a single method. Subsystem classes remain public and usable directly for advanced cases (a facade **doesn't hide** them, it just offers a shortcut).

> [!quote] HLD Connection
> An **API Gateway / BFF (Backend-for-Frontend)** is a Facade at architecture scale; an **orchestrated saga** is a facade with compensations. In LLD, the `OrderFacade` above is the in-process version.

### Trade-offs & Warnings
> [!warning] Anti-Pattern: God Object
> A facade that accumulates business rules becomes a God class ([[Single Responsibility Principle (SRP)]] violation). It should **coordinate**, not **decide**. Also avoid one facade for the entire application; make one per cohesive use case/subsystem.

### FAANG Interview POV
- **Evaluated:** `OrderFacade`, `ATMFacade`, `HomeTheaterFacade`, `TravelBookingFacade`, `ParkingLotFacade` exposing `park()/unpark()`.
- **Follow-ups:** *"Payment succeeded but shipping fails."* (Compensation: refund; discuss idempotency and sagas.) *"Run inventory check and fraud check in parallel."* (`CompletableFuture`, Chapter 7.)
- **Trap:** Partial failure leaving **inconsistent state**. Also don't let the facade swallow exceptions.

---

## 5.4 Proxy Pattern

### Core Concept & The "Why"
Provide a **surrogate with the same interface** as the real object, to **control access** to it. The client cannot tell the difference.

**Problem solved:** Cross-cutting needs around an object *without modifying it*: lazy creation, authorization, caching, rate-limiting, logging, remote communication.

| Proxy type | Purpose | Example |
|---|---|---|
| **Virtual** | Lazy-load an expensive object | Image loaded only when displayed |
| **Protection** | Access control | Admin-only operations |
| **Caching** | Avoid repeated expensive calls | DB/API result cache |
| **Remote** | Local stand-in for remote object | RPC/gRPC stubs, Feign clients |
| **Logging/Smart** | Metrics, audit, retry | Spring AOP `@Transactional` |

```mermaid
classDiagram
    class ImageService {
        <<interface>>
        +display(String id) byte[]
    }
    class RealImageService {
        +display(String id) byte[]
    }
    class CachingImageProxy {
        -ImageService real
        -Map~String,byte[]~ cache
        +display(String id) byte[]
    }
    class AuthImageProxy {
        -ImageService real
        -User user
        +display(String id) byte[]
    }
    ImageService <|.. RealImageService
    ImageService <|.. CachingImageProxy
    ImageService <|.. AuthImageProxy
    CachingImageProxy --> ImageService
    AuthImageProxy --> ImageService
```

**❌ Bad: cross-cutting logic mixed into the real class**
```java
public class RealImageService {
    public byte[] display(String id) {
        if (!currentUser.canView(id)) throw new SecurityException();   // auth
        if (cache.containsKey(id)) return cache.get(id);                // cache
        byte[] data = loadFromDisk(id);                                 // the actual job
        cache.put(id, data);
        return data;
    }
}
```

**✅ Good: caching proxy and protection proxy**
```java
import java.util.concurrent.ConcurrentHashMap;

public interface ImageService { byte[] display(String id); }

public class RealImageService implements ImageService {
    public byte[] display(String id) { return loadFromDisk(id); }    // does ONE thing
    private byte[] loadFromDisk(String id) { /* slow IO */ return new byte[0]; }
}

public class CachingImageProxy implements ImageService {
    private final ImageService real;
    private final ConcurrentHashMap<String, byte[]> cache = new ConcurrentHashMap<>();

    public CachingImageProxy(ImageService real) { this.real = real; }

    @Override
    public byte[] display(String id) {
        return cache.computeIfAbsent(id, real::display);   // atomic per key: loads once even under contention
    }
}

public class AuthImageProxy implements ImageService {
    private final ImageService real;
    private final AccessPolicy policy;
    private final User user;

    public AuthImageProxy(ImageService real, AccessPolicy policy, User user) {
        this.real = real; this.policy = policy; this.user = user;
    }

    @Override
    public byte[] display(String id) {
        if (!policy.canView(user, id)) throw new AccessDeniedException(user, id);
        return real.display(id);
    }
}

// Compose: auth first, then cache, then real
ImageService svc = new AuthImageProxy(new CachingImageProxy(new RealImageService()), policy, user);
```

**Virtual (lazy) proxy snippet**
```java
public class LazyImageProxy implements ImageService {
    private volatile RealImageService real;                 // created on first use
    public byte[] display(String id) {
        RealImageService r = real;
        if (r == null) {
            synchronized (this) {
                if ((r = real) == null) real = r = new RealImageService();
            }
        }
        return r.display(id);
    }
}
```

**Walkthrough:** `RealImageService` has one job. `computeIfAbsent` guarantees at most one load per key even when 100 threads ask simultaneously (prevents a *cache stampede* for the same key within a JVM).

> [!tip] Dynamic proxies (Java standard library)
> `java.lang.reflect.Proxy.newProxyInstance(...)` builds proxies at runtime for any interface; Spring AOP, Hibernate lazy loading, and Mockito rely on this concept. Mentioning it signals production depth.

### Decorator vs Proxy (frequent question)
| | Decorator | Proxy |
|---|---|---|
| Intent | **Add** behavior/features | **Control access** to the object |
| Client awareness | Client typically composes layers | Client usually unaware of the proxy |
| Lifecycle | Wraps an existing object | Often creates/manages the real object (lazy) |
| Structure | Identical (wrapper with the same interface); **intent differs** |

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - Extra indirection and latency; a cache proxy needs **invalidation/TTL/size limits** (unbounded `ConcurrentHashMap` = memory leak).
> - Not all caching belongs in a proxy: if cache policy is complex (LRU, TTL), use a dedicated cache component (Chapter 9).
> - Self-invocation inside the real object bypasses a Spring-style proxy.

### FAANG Interview POV
- **Evaluated:** Caching layer in front of a DB repository, rate-limit/auth in front of an API client, lazy loading of heavy resources.
- **Follow-ups:** *"Cache expires after 5 minutes."* (Add TTL, e.g. store `(value, expiresAt)`.) *"Data updated: stale cache?"* (Invalidation strategy; write-through vs write-around.)
- **Trap:** `computeIfAbsent` with a **long-running or recursive** mapping function can block the map's bin or throw `IllegalStateException`/deadlock; and null results are not cached.

---

## 5.5 Composite Pattern

### Core Concept & The "Why"
Compose objects into **tree structures** and let clients treat **individual objects and compositions uniformly** through one interface.

**Problem solved:** Client code full of `if (node instanceof File) ... else if (node instanceof Folder) ...` for every operation (size, search, delete, render). With Composite, `node.size()` works on a file *or* a whole directory tree via recursion.

```mermaid
classDiagram
    class FileSystemNode {
        <<interface>>
        +getName() String
        +size() long
        +print(String indent) void
    }
    class File {
        -String name
        -long bytes
        +size() long
    }
    class Directory {
        -String name
        -List~FileSystemNode~ children
        +add(FileSystemNode n) void
        +remove(FileSystemNode n) void
        +size() long
    }
    FileSystemNode <|.. File
    FileSystemNode <|.. Directory
    Directory "1" o-- "*" FileSystemNode : contains
```

**❌ Bad**
```java
long totalSize(Object node) {
    if (node instanceof File f) return f.bytes();
    long sum = 0;
    for (Object child : ((Directory) node).children()) sum += totalSize(child);   // casts, type checks
    return sum;
}
```

**✅ Good**
```java
import java.util.ArrayList;
import java.util.List;

public interface FileSystemNode {
    String getName();
    long size();
    void print(String indent);
}

public class File implements FileSystemNode {
    private final String name;
    private final long bytes;
    public File(String name, long bytes) { this.name = name; this.bytes = bytes; }

    public String getName() { return name; }
    public long size()      { return bytes; }
    public void print(String indent) { System.out.println(indent + name + " (" + bytes + "B)"); }
}

public class Directory implements FileSystemNode {
    private final String name;
    private final List<FileSystemNode> children = new ArrayList<>();

    public Directory(String name) { this.name = name; }

    public void add(FileSystemNode node)    { children.add(node); }
    public void remove(FileSystemNode node) { children.remove(node); }

    public String getName() { return name; }

    public long size() {                                   // recursion does the work
        return children.stream().mapToLong(FileSystemNode::size).sum();
    }

    public void print(String indent) {
        System.out.println(indent + "[" + name + "] " + size() + "B");
        children.forEach(c -> c.print(indent + "  "));
    }
}

// Usage
Directory root = new Directory("root");
Directory src = new Directory("src");
src.add(new File("Main.java", 1200));
src.add(new File("Util.java", 800));
root.add(src);
root.add(new File("README.md", 300));
System.out.println(root.size());   // 2300, same call on file or directory
```

**Walkthrough:** The client holds a `FileSystemNode` and never asks "what are you?" `Directory.size()` delegates to children, which may themselves be directories (recursion terminates at leaves).

> [!info] Design choice: where do `add/remove` live?
> - **On the Composite only** (above): *type-safe*, leaves have no meaningless `add`. Clients needing to add must know it's a `Directory`.
> - **On the Component interface**: *transparent* uniformity, but leaves must throw `UnsupportedOperationException` (an [[Liskov Substitution Principle (LSP)]] smell).
> Prefer **safety** unless uniformity is critical.

**Other uses:** UI component trees, org charts (Employee → Manager with reports), menu/sub-menu, expression trees, permission groups, bill of materials.

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - Overly general component interfaces force leaves to implement irrelevant methods.
> - **Cycles** (a directory added into its own descendant) cause infinite recursion; validate on `add`.
> - Deep trees can **stack overflow**; very large trees need iterative traversal or the **Visitor** pattern for new operations without touching nodes.
> - `size()` recomputed recursively each call → cache it with invalidation if hot.

### FAANG Interview POV
- **Evaluated:** "Design a File System", "Design an Org Chart", "Design a Menu/Permission system".
- **Follow-ups:** *"Add `search(name)`, `delete`, `move`, `chmod`."* (More operations → Visitor, or new methods on the interface.) *"Concurrent edits to the same directory."* (`CopyOnWriteArrayList` for read-heavy, or `ReadWriteLock` per directory; discuss lock ordering for `move(a → b)` to avoid deadlock.)
- **Trap:** **Parent pointers** (needed for path/`pwd`) create bidirectional links to maintain on move; and `ConcurrentModificationException` when iterating while another thread adds.

---

## 5.6 Choosing Among Structural Patterns

```mermaid
flowchart TD
    A{"What is your goal?"} --> B["Incompatible interface from third party"]
    A --> C["Add features on top of an object at runtime"]
    A --> D["Hide a messy subsystem behind one simple API"]
    A --> E["Control, guard, or defer access to an object"]
    A --> F["Tree of parts and wholes"]
    B --> B1["Adapter"]
    C --> C1["Decorator"]
    D --> D1["Facade"]
    E --> E1["Proxy"]
    F --> F1["Composite"]
```

> [!tip] Interview Gold
> Be ready to **contrast** the wrapper patterns in one breath: *"Adapter translates the interface, Decorator adds behavior with the same interface, Proxy controls access with the same interface, Facade simplifies many interfaces into one."*

## 📌 Chapter 5 Cheat Sheet
- **Adapter:** translate vendor APIs → your interface (signature, units, errors).
- **Decorator:** stackable behavior with a shared interface; fights subclass explosion.
- **Facade:** one entry point; keeps orchestration/rollback in one place; don't turn it into a God class.
- **Proxy:** same interface, controlled access (lazy, auth, cache, remote).
- **Composite:** uniform handling of leaf and group; watch cycles and concurrency.

## 🧪 Self-Test
1. You must support 5 SMS vendors with different request formats. Sketch the classes.
2. Model a coffee shop: espresso base, optional milk/sugar/whip, size-based pricing. Why can't a decorator "remove whip"?
3. Where does rollback logic go when payment succeeds but shipping fails: facade, service, or saga?
4. Write a thread-safe caching proxy with TTL.
5. Add `findByExtension(".java")` to your file system without changing `File` and `Directory`. What pattern?

---

---

# Chapter 6 - Behavioral Design Patterns (Object Communication)

> [!abstract] Chapter Goals
> Behavioral patterns define **how objects collaborate and distribute responsibility**. They show up in nearly every LLD case study (Parking Lot → Strategy, Vending Machine → State, Logger → Chain, Editor → Command, Notifications → Observer). **This is the highest-yield chapter for interviews.**

> [!info] Pattern map
> | Pattern | Replaces | Core idea |
> |---|---|---|
> | [[Strategy Pattern]] | `if/else` choosing an algorithm | Interchangeable algorithms behind an interface |
> | [[Observer Pattern]] | Hard-wired callbacks / polling | One-to-many notification on change |
> | [[State Pattern]] | Giant `switch(state)` | Behavior changes with internal state |
> | [[Command Pattern]] | Direct method calls | Request as an object (undo, queue, log) |
> | [[Chain of Responsibility Pattern]] | Nested `if` handler ladders | Pipeline; each handler handles or passes on |
> | [[Template Method Pattern]] | Duplicated algorithm skeletons | Base class fixes steps; subclasses fill gaps |

---

## 6.1 Strategy Pattern

### Core Concept & The "Why"
Define a **family of algorithms**, encapsulate each behind a common interface, and make them **interchangeable at runtime**. The context *has a* strategy and delegates.

**Problem solved:** An algorithm that varies (pricing, routing, sorting, spot allocation, compression) hard-coded with `if/switch`. Every new variant edits the same method ([[Open/Closed Principle (OCP)]]), and the algorithm cannot be unit-tested in isolation. This is the direct payoff of [[Favor Composition over Inheritance]].

```mermaid
classDiagram
    class ParkingFeeCalculator {
        -PricingStrategy strategy
        +setStrategy(PricingStrategy s) void
        +fee(Duration d, VehicleType t) Money
    }
    class PricingStrategy {
        <<interface>>
        +calculate(Duration d, VehicleType t) Money
    }
    class HourlyPricing
    class FlatRatePricing
    class SurgePricing {
        -PricingStrategy base
        -double multiplier
    }
    ParkingFeeCalculator --> PricingStrategy
    PricingStrategy <|.. HourlyPricing
    PricingStrategy <|.. FlatRatePricing
    PricingStrategy <|.. SurgePricing
    SurgePricing --> PricingStrategy : wraps base
```

**❌ Bad**
```java
public Money fee(Duration d, VehicleType t, String mode) {
    if (mode.equals("HOURLY")) {
        return rateFor(t).multiply(BigDecimal.valueOf(Math.max(1, d.toHours())));
    } else if (mode.equals("FLAT")) {
        return new Money(new BigDecimal("100"), "INR");
    } else if (mode.equals("SURGE")) {
        return rateFor(t).multiply(BigDecimal.valueOf(Math.max(1, d.toHours()))).multiply(BigDecimal.valueOf(1.5));
    }
    throw new IllegalArgumentException();
}
```

**✅ Good**
```java
import java.math.BigDecimal;
import java.time.Duration;

public interface PricingStrategy {
    Money calculate(Duration parked, VehicleType type);
}

public class HourlyPricing implements PricingStrategy {
    private final Map<VehicleType, BigDecimal> hourlyRate;
    public HourlyPricing(Map<VehicleType, BigDecimal> hourlyRate) { this.hourlyRate = Map.copyOf(hourlyRate); }

    @Override
    public Money calculate(Duration parked, VehicleType type) {
        long hours = Math.max(1, (long) Math.ceil(parked.toMinutes() / 60.0));   // round up partial hour
        return new Money(hourlyRate.get(type).multiply(BigDecimal.valueOf(hours)), "INR");
    }
}

public class FlatRatePricing implements PricingStrategy {
    private final Money flat;
    public FlatRatePricing(Money flat) { this.flat = flat; }
    @Override public Money calculate(Duration parked, VehicleType type) { return flat; }
}

// Strategies compose too: Surge wraps another strategy (Decorator-like)
public class SurgePricing implements PricingStrategy {
    private final PricingStrategy base;
    private final BigDecimal multiplier;
    public SurgePricing(PricingStrategy base, BigDecimal multiplier) { this.base = base; this.multiplier = multiplier; }

    @Override
    public Money calculate(Duration parked, VehicleType type) {
        Money m = base.calculate(parked, type);
        return new Money(m.value().multiply(multiplier), m.currency());
    }
}

public class ParkingFeeCalculator {
    private volatile PricingStrategy strategy;                  // volatile: safe runtime swap
    public ParkingFeeCalculator(PricingStrategy strategy) { this.strategy = strategy; }
    public void setStrategy(PricingStrategy s) { this.strategy = s; }
    public Money fee(Duration d, VehicleType t) { return strategy.calculate(d, t); }
}

// Usage
var calc = new ParkingFeeCalculator(new HourlyPricing(rates));
calc.setStrategy(new SurgePricing(new HourlyPricing(rates), new BigDecimal("1.5")));  // runtime swap
```

**Walkthrough:** `ParkingFeeCalculator` never changes when a new pricing rule appears. Strategies are **stateless**, hence shareable across threads. In Java 8+ a single-method strategy can be a **lambda**: `PricingStrategy free = (d, t) -> Money.ZERO;`.

> [!info] Strategy vs State
> Both swap a delegate. **Strategy:** the *client* chooses the algorithm; strategies are unaware of each other. **State:** the *object itself* changes the delegate as it transitions; states know the next state.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Two stable branches (`if (isWeekend)`) don't need a Strategy. Many tiny strategy classes add navigation cost. If the algorithm needs lots of **context data**, passing it all into `calculate(...)` bloats the signature; pass a context object.

### FAANG Interview POV
- **Evaluated:** Probably the single most common pattern: parking spot allocation (nearest, cheapest, random), pricing, payment method, discount rules, sorting/matching (ride-hailing driver matching), eviction policy in caches.
- **Follow-ups:** *"Choose strategy per vehicle type/time of day."* (A strategy **selector**/factory, or rule engine.) *"Combine two discounts."* (Composite strategy or decorator.)
- **Trap:** Stateful strategies shared across threads (e.g., round-robin counter) need `AtomicInteger`. Strategy swapped mid-calculation → read the field **once** into a local.

---

## 6.2 Observer Pattern

### Core Concept & The "Why"
Define a **one-to-many dependency**: when the *subject* changes state, all registered *observers* are notified automatically, without the subject knowing what they do.

**Problem solved:** A change must trigger many reactions (send email, update UI, write audit log, update analytics). Hard-coding those calls in the subject couples it to every consumer, and adding a reaction edits the subject. Observers invert that: consumers **subscribe**.

```mermaid
classDiagram
    class EventPublisher~T~ {
        -List~EventListener~T~~ listeners
        +subscribe(EventListener~T~ l) void
        +unsubscribe(EventListener~T~ l) void
        +publish(T event) void
    }
    class EventListener~T~ {
        <<interface>>
        +onEvent(T event) void
    }
    class OrderPlacedEvent
    class EmailListener
    class InventoryListener
    class AnalyticsListener
    EventPublisher o-- EventListener
    EventListener <|.. EmailListener
    EventListener <|.. InventoryListener
    EventListener <|.. AnalyticsListener
    EventPublisher ..> OrderPlacedEvent : publishes
```

```mermaid
sequenceDiagram
    participant OS as OrderService
    participant P as EventPublisher
    participant E as EmailListener
    participant I as InventoryListener
    participant A as AnalyticsListener
    OS->>P: publish(OrderPlacedEvent)
    P->>E: onEvent(event)
    P->>I: onEvent(event)
    P->>A: onEvent(event)
```

**❌ Bad**
```java
public void placeOrder(Order o) {
    save(o);
    emailService.sendConfirmation(o);        // OrderService knows every consumer
    inventoryService.reduceStock(o);
    analytics.track("order", o);
    // adding "loyalty points" edits this method
}
```

**✅ Good: thread-safe publisher**
```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

public interface EventListener<T> {
    void onEvent(T event);
}

public class EventPublisher<T> {
    // COW list: iteration is safe while listeners subscribe/unsubscribe (read-heavy, write-rare)
    private final List<EventListener<T>> listeners = new CopyOnWriteArrayList<>();

    public void subscribe(EventListener<T> l)   { listeners.add(l); }
    public void unsubscribe(EventListener<T> l) { listeners.remove(l); }

    public void publish(T event) {
        for (EventListener<T> l : listeners) {
            try {
                l.onEvent(event);
            } catch (RuntimeException ex) {          // one bad listener must not stop the others
                System.err.println("Listener failed: " + ex.getMessage());
            }
        }
    }
}

public record OrderPlacedEvent(String orderId, String userEmail, Money total) { }

public class OrderService {
    private final EventPublisher<OrderPlacedEvent> publisher;
    public OrderService(EventPublisher<OrderPlacedEvent> publisher) { this.publisher = publisher; }

    public void placeOrder(Order o) {
        save(o);
        publisher.publish(new OrderPlacedEvent(o.id(), o.userEmail(), o.total()));
    }
}

// Wiring (composition root)
EventPublisher<OrderPlacedEvent> bus = new EventPublisher<>();
bus.subscribe(e -> emailService.sendConfirmation(e.userEmail()));
bus.subscribe(e -> inventory.reduceStock(e.orderId()));
bus.subscribe(e -> analytics.track("order", e.orderId()));
```

**Walkthrough**
1. `OrderService` depends only on the publisher; adding loyalty points = one more `subscribe`, zero edits.
2. `CopyOnWriteArrayList` avoids `ConcurrentModificationException` when a listener unsubscribes during notification.
3. Per-listener `try/catch` provides **failure isolation**.
4. Listeners are lambdas because `EventListener` is a functional interface.

> [!info] Push vs Pull, Sync vs Async
> - **Push:** event carries the data (above). **Pull:** listener queries the subject. Prefer push with immutable events.
> - **Synchronous** notification blocks the publisher (slow listener = slow order). For slow consumers, hand off to an `ExecutorService` or `BlockingQueue` (Chapter 7); that is the bridge to a message broker in HLD.
> - `java.util.Observable` is **deprecated**; use your own interface, `PropertyChangeListener`, or `Flow` API.

> [!quote] HLD Connection
> Observer in-process = **Pub/Sub** across services (Kafka/SNS/RabbitMQ). The same trade-offs reappear: ordering, retries, at-least-once delivery, idempotent consumers, dead-letter queues.

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - **Lapsed listener leak:** forgetting `unsubscribe` keeps objects alive (memory leak). Use weak references or explicit lifecycles.
> - **Hidden control flow:** hard to trace "who reacts to this?" and ordering is implicit.
> - **Cascading updates / cycles:** A's listener changes B, whose listener changes A → infinite loop.
> - Overkill when exactly one fixed consumer exists: call it directly.

### FAANG Interview POV
- **Evaluated:** Notification systems, stock price alerts, order-status updates, YouTube subscriptions, "notify on seat available" in booking systems, event buses.
- **Follow-ups:** *"Listeners differ per event type / per user."* (Topic-based map `Map<Topic, List<Listener>>`, or typed events.) *"Make notifications async and retry on failure."* (Executor + queue + backoff.) *"Guarantee ordering."* (Single-threaded executor per key.)
- **Trap:** Publishing **while holding a lock** → listener calls back into the subject → **deadlock**. Publish after releasing locks (collect events inside the lock, dispatch outside).

---

## 6.3 State Pattern

### Core Concept & The "Why"
Let an object **alter its behavior when its internal state changes**; it will appear to change its class. Each state is a class that implements the behavior valid **in that state**, and the context delegates to the current state object.

**Problem solved:** Methods full of `switch(state)` / nested `if`s: every operation re-checks state, new states touch *every* method, and illegal transitions slip through. (In Chapter 3 you used an enum transition table; State Pattern is the next step when **behavior** differs per state.)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney : insertCoin
    HasMoney --> HasMoney : insertCoin adds balance
    HasMoney --> Idle : cancel refunds
    HasMoney --> Dispensing : selectProduct [enough money and stock]
    Dispensing --> Idle : product delivered, change returned
    Dispensing --> OutOfStock : last item sold
    OutOfStock --> Idle : restock
```

```mermaid
classDiagram
    class VendingMachine {
        -VendingState state
        -int balance
        -Inventory inventory
        +insertCoin(int c) void
        +selectProduct(String code) void
        +cancel() void
        ~setState(VendingState s) void
    }
    class VendingState {
        <<interface>>
        +insertCoin(VendingMachine m, int c) void
        +selectProduct(VendingMachine m, String code) void
        +cancel(VendingMachine m) void
    }
    class IdleState
    class HasMoneyState
    class DispensingState
    VendingMachine --> VendingState
    VendingState <|.. IdleState
    VendingState <|.. HasMoneyState
    VendingState <|.. DispensingState
```

**❌ Bad**
```java
public void selectProduct(String code) {
    if (state == State.IDLE) {
        System.out.println("Insert money first");
    } else if (state == State.HAS_MONEY) {
        if (inventory.has(code) && balance >= inventory.price(code)) {
            state = State.DISPENSING; dispense(code); state = State.IDLE;
        } else { System.out.println("Insufficient"); }
    } else if (state == State.DISPENSING) {
        System.out.println("Please wait");
    }
}   // insertCoin, cancel, refund... all repeat this ladder
```

**✅ Good**
```java
public interface VendingState {
    void insertCoin(VendingMachine m, int coin);
    void selectProduct(VendingMachine m, String code);
    void cancel(VendingMachine m);
}

public class IdleState implements VendingState {
    @Override public void insertCoin(VendingMachine m, int coin) {
        m.addBalance(coin);
        m.setState(new HasMoneyState());
    }
    @Override public void selectProduct(VendingMachine m, String code) {
        throw new IllegalStateException("Insert money first");
    }
    @Override public void cancel(VendingMachine m) { /* nothing to cancel */ }
}

public class HasMoneyState implements VendingState {
    @Override public void insertCoin(VendingMachine m, int coin) { m.addBalance(coin); }

    @Override public void selectProduct(VendingMachine m, String code) {
        if (!m.inventory().has(code))                       throw new IllegalStateException("Sold out");
        if (m.balance() < m.inventory().price(code))        throw new IllegalStateException("Insufficient funds");
        m.setState(new DispensingState());
        m.state().selectProduct(m, code);                   // delegate to Dispensing
    }

    @Override public void cancel(VendingMachine m) {
        m.refund();
        m.setState(new IdleState());
    }
}

public class DispensingState implements VendingState {
    @Override public void insertCoin(VendingMachine m, int coin)    { throw new IllegalStateException("Dispensing, please wait"); }
    @Override public void cancel(VendingMachine m)                  { throw new IllegalStateException("Cannot cancel while dispensing"); }

    @Override public void selectProduct(VendingMachine m, String code) {
        m.dispense(code);                                   // deduct stock, return change
        m.setState(new IdleState());
    }
}

public class VendingMachine {
    private VendingState state = new IdleState();
    private int balance;
    private final Inventory inventory;

    public VendingMachine(Inventory inventory) { this.inventory = inventory; }

    // Public API simply DELEGATES. No if/switch.
    public synchronized void insertCoin(int c)          { state.insertCoin(this, c); }
    public synchronized void selectProduct(String code) { state.selectProduct(this, code); }
    public synchronized void cancel()                   { state.cancel(this); }

    // Package-private helpers for state classes
    void setState(VendingState s) { this.state = s; }
    VendingState state()          { return state; }
    void addBalance(int c)        { balance += c; }
    int balance()                 { return balance; }
    Inventory inventory()         { return inventory; }
    void refund()                 { balance = 0; }
    void dispense(String code)    { inventory.remove(code); balance -= inventory.price(code); /* return change */ }
}
```

**Walkthrough**
1. Each state class answers only **"what do I do in this state?"** Illegal actions are rejected *by that state*, impossible to forget.
2. The machine's public methods are one-liners that delegate (no state checks).
3. Transitions are explicit `setState(...)` calls inside states, so reading `HasMoneyState` shows its exits.
4. `synchronized` serializes user actions so state reads/changes are atomic.
5. Stateless states (no fields) can be **singletons/enum constants** to avoid allocating objects per transition.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> - 3 states with identical behavior except a flag → use an enum and a transition table.
> - **Class explosion** (n states × many operations). If most states share most behavior, use abstract base state with defaults throwing.
> - Transitions spread across classes make the global flow harder to see; keep the **state diagram** next to the code.

### FAANG Interview POV
- **Evaluated:** Vending Machine, ATM, Elevator, Traffic Light, Order/Booking/Document workflow, Media Player.
- **Follow-ups:** *"Add `MAINTENANCE` state."* (One new class + transitions; existing states mostly unchanged: OCP.) *"Add refunds/cancel after dispensing began."* (Discuss legal transitions in a diagram.)
- **Trap:** **Concurrent events** (coin inserted while selecting). Without serialization two threads could transition from the same state. Also the `new State()` per transition cost vs reusing singletons.

---

## 6.4 Command Pattern

### Core Concept & The "Why"
**Encapsulate a request as an object**, containing the action, its receiver and its parameters. Because a request is now a *thing*, you can **queue**, **log**, **schedule**, **retry**, **undo/redo** it, or pass it around.

**Problem solved:** The invoker (button, scheduler, API handler) is directly welded to the receiver's methods. You cannot undo, record history, queue for later, or build macros.

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute() void
        +undo() void
    }
    class TextEditor {
        -StringBuilder text
        +insert(int pos, String s) void
        +delete(int pos, int len) String
    }
    class InsertCommand {
        -TextEditor editor
        -int pos
        -String text
    }
    class DeleteCommand {
        -TextEditor editor
        -int pos
        -int len
        -String deleted
    }
    class CommandHistory {
        -Deque~Command~ undoStack
        -Deque~Command~ redoStack
        +run(Command c) void
        +undo() void
        +redo() void
    }
    Command <|.. InsertCommand
    Command <|.. DeleteCommand
    InsertCommand --> TextEditor : receiver
    DeleteCommand --> TextEditor : receiver
    CommandHistory o-- Command
```

```mermaid
sequenceDiagram
    participant U as User / UI
    participant H as CommandHistory
    participant C as InsertCommand
    participant E as TextEditor
    U->>H: run(new InsertCommand)
    H->>C: execute()
    C->>E: insert(pos, text)
    U->>H: undo()
    H->>C: undo()
    C->>E: delete(pos, len)
```

**❌ Bad**
```java
button.onClick(() -> editor.insert(5, "hello"));   // no history; how do we undo? what was deleted?
```

**✅ Good**
```java
import java.util.ArrayDeque;
import java.util.Deque;

public interface Command {
    void execute();
    void undo();
}

public class TextEditor {
    private final StringBuilder text = new StringBuilder();
    public void insert(int pos, String s) { text.insert(pos, s); }
    public String delete(int pos, int len) {
        String removed = text.substring(pos, pos + len);
        text.delete(pos, pos + len);
        return removed;
    }
    public String content() { return text.toString(); }
}

public class InsertCommand implements Command {
    private final TextEditor editor; private final int pos; private final String s;
    public InsertCommand(TextEditor e, int pos, String s) { this.editor = e; this.pos = pos; this.s = s; }
    @Override public void execute() { editor.insert(pos, s); }
    @Override public void undo()    { editor.delete(pos, s.length()); }
}

public class DeleteCommand implements Command {
    private final TextEditor editor; private final int pos, len;
    private String deleted;                                    // captured state needed for undo
    public DeleteCommand(TextEditor e, int pos, int len) { this.editor = e; this.pos = pos; this.len = len; }
    @Override public void execute() { deleted = editor.delete(pos, len); }
    @Override public void undo()    { editor.insert(pos, deleted); }
}

public class CommandHistory {
    private final Deque<Command> undoStack = new ArrayDeque<>();
    private final Deque<Command> redoStack = new ArrayDeque<>();

    public void run(Command c) {
        c.execute();
        undoStack.push(c);
        redoStack.clear();                                     // a new action invalidates redo
    }
    public void undo() {
        if (undoStack.isEmpty()) return;
        Command c = undoStack.pop();
        c.undo();
        redoStack.push(c);
    }
    public void redo() {
        if (redoStack.isEmpty()) return;
        Command c = redoStack.pop();
        c.execute();
        undoStack.push(c);
    }
}

// Usage
TextEditor ed = new TextEditor();
CommandHistory h = new CommandHistory();
h.run(new InsertCommand(ed, 0, "Hello"));
h.run(new InsertCommand(ed, 5, " World"));
h.undo();                       // "Hello"
h.redo();                       // "Hello World"
```

**Walkthrough:** Each command stores **enough to reverse itself** (`DeleteCommand` captures the deleted text at execute time). Two stacks implement undo/redo; `redoStack.clear()` on a new command mirrors real editors.

**Task-queue variant** (commands as units of work)
```java
BlockingQueue<Command> queue = new LinkedBlockingQueue<>();
// producers: queue.put(new SendEmailCommand(...));
// workers:   while (true) queue.take().execute();     // Chapter 7: decoupled producer/consumer
```

> [!info] Variants
> **Macro command** (composite of commands), **transactional/atomic command**, **memento-based undo** (snapshot whole state instead of inverse operations), **event sourcing** (the log of commands *is* the data).

### Trade-offs & Warnings
> [!warning] Over-Engineering
> One class per action = many tiny classes; with Java 8+ lambdas, simple fire-and-forget commands are just `Runnable`. Use the full pattern only when you need **undo, history, queueing, or serialization**. Memory grows with history: cap stack size.

### FAANG Interview POV
- **Evaluated:** Text editor undo/redo, remote control, task schedulers/job queues, transaction logs, "design a drawing app/Excel", smart-home controls.
- **Follow-ups:** *"Undo across a crash."* (Persist commands: serializable + log.) *"Batch operations as one undo step."* (Macro command.) *"Commands run concurrently."* (Executor; undo ordering issues.)
- **Trap:** Commands whose effects are **not reversible** (sending an email); declare `isUndoable()` or use compensating actions. Also stale receivers: command captured `pos` that no longer valid after other edits.

---

## 6.5 Chain of Responsibility Pattern

### Core Concept & The "Why"
Pass a request along a **chain of handlers**. Each handler decides to **process it, pass it on, or both**. The sender doesn't know which handler will act.

**Problem solved:** A long `if/else` ladder deciding who handles a request (approval levels, log levels, ATM denominations, validation steps, middleware). Adding or reordering handlers means editing the ladder, and the sender is coupled to all handlers.

```mermaid
classDiagram
    class ApprovalHandler {
        <<abstract>>
        -ApprovalHandler next
        +setNext(ApprovalHandler n) ApprovalHandler
        +handle(ExpenseRequest r) void
        #canApprove(ExpenseRequest r)* boolean
        #approve(ExpenseRequest r)* void
    }
    class TeamLead
    class Manager
    class Director
    ApprovalHandler <|-- TeamLead
    ApprovalHandler <|-- Manager
    ApprovalHandler <|-- Director
    ApprovalHandler --> ApprovalHandler : next
```

```mermaid
sequenceDiagram
    participant C as Client
    participant T as TeamLead (up to 1k)
    participant M as Manager (up to 10k)
    participant D as Director (up to 100k)
    C->>T: handle(expense 7500)
    T->>T: canApprove? no
    T->>M: handle(expense 7500)
    M->>M: canApprove? yes
    M-->>C: approved by Manager
```

**❌ Bad**
```java
if (amount <= 1_000)        teamLead.approve(r);
else if (amount <= 10_000)  manager.approve(r);
else if (amount <= 100_000) director.approve(r);
else                        reject(r);
```

**✅ Good (ATM dispenser: a classic)**
```java
public abstract class DispenseHandler {
    private DispenseHandler next;

    public DispenseHandler setNext(DispenseHandler next) { this.next = next; return next; }   // fluent chaining

    public final void dispense(int amount) {
        int remaining = amount;
        if (amount >= denomination()) {
            int count = amount / denomination();
            System.out.println(count + " x " + denomination());
            remaining = amount % denomination();
        }
        if (remaining > 0) {
            if (next == null) throw new IllegalStateException("Cannot dispense remaining " + remaining);
            next.dispense(remaining);
        }
    }
    protected abstract int denomination();
}

public class Note2000 extends DispenseHandler { protected int denomination() { return 2000; } }
public class Note500  extends DispenseHandler { protected int denomination() { return 500;  } }
public class Note100  extends DispenseHandler { protected int denomination() { return 100;  } }

// Build the chain once
DispenseHandler atm = new Note2000();
atm.setNext(new Note500()).setNext(new Note100());

atm.dispense(4700);     // 2 x 2000, 1 x 500, 2 x 100
```

**Logging variant (levels pass-through)**
```java
public abstract class LogHandler {
    protected LogHandler next;
    private final int level;                       // INFO=1, DEBUG=2, ERROR=3
    protected LogHandler(int level) { this.level = level; }
    public LogHandler setNext(LogHandler n) { this.next = n; return n; }

    public void log(int msgLevel, String msg) {
        if (msgLevel >= level) write(msg);         // handles AND may pass on (both allowed)
        if (next != null) next.log(msgLevel, msg);
    }
    protected abstract void write(String msg);
}
```

**Walkthrough:** `Note2000` knows nothing about `Note500`; the **chain order is configuration**. Adding a `Note200` = one class + one `setNext`. The same shape powers servlet filters, Spring Security filters, middleware stacks, exception handlers.

> [!info] Two flavors
> **Stop at first handler** (approval, exception handling) vs **all handlers participate** (logging, validation pipeline, servlet filters).

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - **No guarantee of handling:** request falls off the end; always define the terminal behavior (reject/default).
> - Long chains hurt debuggability and performance; order bugs are subtle.
> - Cyclic chains (A→B→A) cause infinite loops; build chains from a list instead of ad-hoc `setNext`.
> - For fixed, small logic a plain method with early returns is simpler.

### FAANG Interview POV
- **Evaluated:** ATM cash dispense, logging framework, approval workflows, support-ticket escalation, request validation/middleware, vending-machine coin handling.
- **Follow-ups:** *"Insert a rate-limit handler before auth."* (Reorder, no handler edits.) *"Must the amount be dispensable?"* (Greedy works for canonical denominations; discuss when it **fails**, requiring DP/coin-change.) *"Handlers run concurrently?"* (Handlers stateless; chain immutable after build.)
- **Trap:** ATM: **out of notes** of a denomination: handler must check *inventory* and pass on; state mutation across threads needs atomic updates.

---

## 6.6 Template Method Pattern

### Core Concept & The "Why"
Define the **skeleton of an algorithm in a base class**, deferring specific steps to subclasses. The base class controls the **order**; subclasses supply the **details** without changing the structure ("Hollywood Principle": *don't call us, we'll call you*).

**Problem solved:** Several classes implement nearly the same multi-step process with copy-pasted structure and small differences (data import for CSV/JSON/XML, report generation, game turns, test setup/teardown). Fixing the shared flow requires N edits.

```mermaid
classDiagram
    class DataImporter {
        <<abstract>>
        +importData(String path) void
        #readRaw(String path)* String
        #parse(String raw)* List~Record~
        #validate(Record r) boolean
        #hook() void
    }
    class CsvImporter
    class JsonImporter
    DataImporter <|-- CsvImporter
    DataImporter <|-- JsonImporter
```

**❌ Bad: duplicated flow**
```java
class CsvImporter {
    void importData(String p) { String raw = readFile(p); List<Record> rs = parseCsv(raw); validateAll(rs); save(rs); log("done"); }
}
class JsonImporter {
    void importData(String p) { String raw = readFile(p); List<Record> rs = parseJson(raw); /* forgot validation! */ save(rs); }
}
```

**✅ Good**
```java
import java.util.List;
import java.util.stream.Collectors;

public abstract class DataImporter {

    // TEMPLATE METHOD: final → subclasses cannot change the order of steps
    public final void importData(String path) {
        String raw = readRaw(path);
        List<Record> records = parse(raw);
        List<Record> valid = records.stream().filter(this::validate).collect(Collectors.toList());
        save(valid);
        afterImport(valid.size());          // hook
    }

    protected abstract String readRaw(String path);          // must implement
    protected abstract List<Record> parse(String raw);       // must implement

    protected boolean validate(Record r) { return r != null; }   // default, may override
    protected void afterImport(int count) { }                    // hook: optional no-op

    private void save(List<Record> records) { /* common persistence */ }
}

public class CsvImporter extends DataImporter {
    @Override protected String readRaw(String path)   { /* read file */ return ""; }
    @Override protected List<Record> parse(String raw) { /* split by comma */ return List.of(); }
}

public class JsonImporter extends DataImporter {
    @Override protected String readRaw(String path)   { /* read file or HTTP */ return ""; }
    @Override protected List<Record> parse(String raw) { /* Jackson */ return List.of(); }
    @Override protected void afterImport(int count)    { System.out.println("Imported " + count + " JSON rows"); }
}
```

**Walkthrough:** `importData` is `final` so the sequence **cannot be reordered or skipped**. Abstract steps are mandatory; **hooks** (`afterImport`) are optional extension points with empty defaults. Validation can no longer be "forgotten" by one subclass.

> [!info] Template Method vs Strategy
> **Template Method** uses **inheritance** (algorithm skeleton fixed at compile time; varying steps in subclasses). **Strategy** uses **composition** (swap the *whole* algorithm at runtime). Prefer Strategy for flexibility ([[Favor Composition over Inheritance]]); use Template when steps are tightly ordered and you control the hierarchy. JDK: `AbstractList`, `InputStream.read(byte[])`, `HttpServlet.service()`.

### Trade-offs & Warnings
> [!warning] Over-Engineering and pitfalls
> - **Fragile base class** coupling; subclasses depend on step ordering and base state.
> - Too many hooks makes the flow unreadable ("callback soup").
> - Calling overridable methods from a constructor → subclass fields not yet initialized.
> - Limited by single inheritance; if you need two varying axes, switch to Strategy.
> - Mark the template `final`; document hooks.

### FAANG Interview POV
- **Evaluated:** Game turn skeletons (`initialize → playTurn → checkWin → endGame`), beverage preparation (boil → brew → pour → add condiments), importers/exporters, build pipelines, payment processing flows (validate → authorize → capture → notify).
- **Follow-ups:** *"Now the brewing steps must vary per request at runtime."* (Refactor to Strategy.) *"Add logging around every step."* (Put it in the template, one place.)
- **Trap:** Subclass overriding a method that the template calls expecting invariants (e.g., `validate` returning `true` always), silently breaking guarantees.

---

## 6.7 Choosing the Right Behavioral Pattern

```mermaid
flowchart TD
    A{"What varies or what hurts?"} --> B["Swap algorithm at runtime"]
    A --> C["Notify many parties of a change"]
    A --> D["Behavior depends on internal state with legal transitions"]
    A --> E["Need undo, queue, log, or schedule of actions"]
    A --> F["Request passes through ordered handlers"]
    A --> G["Same steps, different details"]
    B --> B1["Strategy"]
    C --> C1["Observer"]
    D --> D1["State"]
    E --> E1["Command"]
    F --> F1["Chain of Responsibility"]
    G --> G1["Template Method"]
```

> [!tip] Interview Gold: Pattern-to-Problem Cheat Sheet
> | Case study | Likely patterns |
> |---|---|
> | Parking Lot | Strategy (allocation, pricing), Factory (vehicles/spots), Singleton/inject lot |
> | Vending Machine / ATM | State, Chain (denominations), Command |
> | Logging Framework | Chain, Strategy (appenders/formatters), Singleton, Decorator |
> | Notification System | Observer, Strategy (channel), Factory, Chain (retry/fallback) |
> | Text Editor | Command, Memento, Composite |
> | Ride Hailing | Strategy (matching, pricing), Observer (trip status), State |
> | BookMyShow | State (seat), Observer, Strategy (pricing) |

> [!bug] Concurrency / Edge-Case Trap
> Behavioral patterns are where **shared mutable state** hides: a strategy with a counter, an observer list modified during notification, a state machine hit by two events, a chain whose handlers cache data. Make collaborators **stateless or immutable**, use copy-on-write for listener lists, and **serialize transitions** per object (lock/actor/single-thread executor).

## 📌 Chapter 6 Cheat Sheet
- **Strategy:** swap algorithms via composition; stateless strategies; lambdas for tiny ones.
- **Observer:** subscribe/notify; COW listeners; isolate failures; don't publish under a lock; async for slow consumers.
- **State:** state classes own behavior + transitions; context delegates; serialize events.
- **Command:** request as object; undo via stored inverse or snapshot; queue/log/retry.
- **Chain of Responsibility:** ordered handlers; define terminal behavior; order is config.
- **Template Method:** `final` skeleton, abstract steps, optional hooks; switch to Strategy for runtime flexibility.

## 🧪 Self-Test
1. Replace a `switch` over shipping carriers with Strategy; how do you choose the strategy per order?
2. Why is publishing events while holding a lock dangerous? How do you fix it?
3. Model a traffic light with State; what changes when you add a "blinking yellow" night mode?
4. Implement undo/redo for a drawing app with shapes; what must each command capture?
5. Build a request pipeline (auth → rate limit → validation → handler) using Chain; how do you short-circuit?
6. When would you refactor a Template Method hierarchy into Strategy?

---

---

# Chapter 7 - Concurrency and Multithreading in Java (The Senior/FAANG Differentiator)

> [!abstract] Chapter Goals
> Most candidates produce a correct *single-threaded* design. Senior candidates make it **correct under concurrent access** and explain the trade-offs. By the end you should be able to: spot races instantly, pick the right primitive (`synchronized` vs `ReentrantLock` vs atomics vs concurrent collections), prevent deadlocks, and justify **pessimistic vs optimistic** locking.

> [!info] Mental model: three separate problems
> | Problem | Meaning | Fix |
> |---|---|---|
> | **Atomicity** | A multi-step operation gets interleaved | Locks, atomics, concurrent collection atomic ops |
> | **Visibility** | One thread's write is not seen by another | `volatile`, locks, `final`, safe publication |
> | **Ordering** | Compiler/CPU reorders instructions | `volatile`, locks, happens-before |
>
> Almost every concurrency bug is one of these three. Name which one you are fixing.

---

## 7.1 Race Conditions, Critical Sections and Visibility

### Core Concept & The "Why"
A **race condition** exists when correctness depends on the *timing* of threads. A **critical section** is a block of code that touches shared mutable state and must execute **atomically** (one thread at a time, or in a way that appears so). **Visibility** is the guarantee that a write by thread A becomes observable by thread B.

**Problem solved / why it matters in LLD:** Every shared entity in your design (a parking spot, a seat, an account, a cache entry, a counter) is a critical-section candidate. Interviewers add "now 1000 users hit it simultaneously" to every case study.

### The Three Classic Race Patterns

**1) Read-modify-write (lost update)**
```java
public class Counter {
    private int count = 0;
    public void increment() { count++; }   // NOT atomic: read, add, write (3 steps)
}
// Two threads x 100,000 increments => result is typically < 200,000
```

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant M as count (memory)
    participant T2 as Thread 2
    T1->>M: read count (5)
    T2->>M: read count (5)
    T1->>M: write 6
    T2->>M: write 6
    Note over T1,T2: Two increments, result 6 instead of 7 (lost update)
```

**2) Check-then-act**
```java
// Thread-unsafe: two threads can both see 'available == true'
if (spot.isAvailable()) {
    spot.assign(vehicle);        // second thread assigns the SAME spot
}
```

**3) Visibility (stale read)**
```java
public class Worker {
    private boolean running = true;           // not volatile
    public void run()  { while (running) { /* work */ } }   // JIT may hoist the read: loops forever
    public void stop() { running = false; }                 // write may never become visible
}
```

### Java Memory Model (JMM) in 60 seconds
- Each thread may cache variables in registers/CPU caches; the JIT and CPU may **reorder** independent instructions.
- The [[Java Memory Model]] defines **happens-before** edges. If A happens-before B, A's writes are visible to B. Key edges:
  - Unlock of a monitor → subsequent lock of the *same* monitor.
  - Write to a `volatile` field → subsequent read of that field.
  - `Thread.start()` → everything in the started thread; everything in a thread → `join()` returning.
  - Completion of `final` field constructor → publication (if `this` does not escape).
  - Putting an object into a `ConcurrentHashMap`/`BlockingQueue` → retrieving it from there.

> [!warning] Anti-Pattern: "It works on my machine"
> Races are probabilistic. A test that passes 1,000 times proves nothing. In interviews, **argue from the happens-before rules**, not from "I ran it and it worked."

### Safe Publication Rules (frequently missed)
```java
// UNSAFE: 'this' escapes during construction
public class Listener {
    public Listener(EventSource source) {
        source.register(e -> handle(e));    // another thread may call handle before fields set
        this.state = new State();
    }
}
// SAFE: construct fully, then register (static factory)
public static Listener create(EventSource source) {
    Listener l = new Listener();
    source.register(l::handle);
    return l;
}
```
Safe ways to publish an object: store in a `final` field of a properly constructed object, `volatile` field, `AtomicReference`, guarded by a lock, or hand over via a concurrent collection. **Immutable objects are always safe to share.**

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Do not add locks "everywhere just in case". Over-synchronization causes contention, deadlocks and throughput collapse. First ask: **can this state be made immutable, confined to one thread, or partitioned per key?** Those three beat any lock.

> [!tip] The concurrency design hierarchy (prefer top to bottom)
> 1. **Immutability** (records, `final`, defensive copies)
> 2. **Thread confinement** (state touched by one thread, e.g. a single-threaded executor per entity, `ThreadLocal`)
> 3. **Concurrent collections / atomics** (lock-free or fine-grained)
> 4. **Explicit locks** (`synchronized`, `ReentrantLock`) with the smallest critical section
> 5. **Global lock** (last resort)

### FAANG Interview POV
- **Evaluated:** Can you identify the shared mutable state in your own design *unprompted*? Do you protect an **invariant** (not just a variable)?
- **Follow-ups:** *"Two users book the same seat simultaneously."* *"Make this counter thread-safe without locks."* *"Why isn't `volatile` enough for `count++`?"* (It gives visibility, not atomicity.)
- **Trap:** Fixing the write with a lock but leaving the **read unsynchronized**: the reader can see stale or torn state. Guard **all** accesses with the **same** lock.

---

## 7.2 Synchronization Primitives

### 7.2.1 `synchronized`

**Core Concept:** Every Java object has an intrinsic **monitor lock**. `synchronized` gives **mutual exclusion + visibility (happens-before)**. It is reentrant (a thread already holding the lock can re-enter) and releases automatically even if an exception is thrown.

```java
public class SafeCounter {
    private int count;

    public synchronized void increment() { count++; }          // locks on 'this'
    public synchronized int get()        { return count; }     // reads must lock too (visibility)
}

public class Inventory {
    private final Object lock = new Object();                  // private lock object: callers cannot interfere
    private final Map<String, Integer> stock = new HashMap<>();

    public boolean reserve(String sku, int qty) {
        synchronized (lock) {                                  // smallest necessary critical section
            int available = stock.getOrDefault(sku, 0);
            if (available < qty) return false;
            stock.put(sku, available - qty);                   // check-then-act made atomic
            return true;
        }
    }
}
```

> [!warning] Best practices
> - Prefer a **private final lock object** over `synchronized(this)` (external code can lock `this` and cause deadlock/contention).
> - **Never synchronize on**: `String` literals, boxed `Integer`, or a field you reassign.
> - Do not call **alien methods** (callbacks, listeners, I/O) while holding a lock.
> - `static synchronized` locks the `Class` object (a global lock for that class).

### 7.2.2 `volatile`

**Core Concept:** `volatile` guarantees **visibility and ordering** for a single variable, but **not atomicity of compound actions**.

```java
public class Worker {
    private volatile boolean running = true;     // visibility fix for the stop flag
    public void run()  { while (running) { /* work */ } }
    public void stop() { running = false; }
}
```

| Use `volatile` for | Do NOT use it for |
|---|---|
| Status flags (`running`, `shutdown`) | `count++`, `balance += x` (use atomics or locks) |
| Publishing an immutable object reference | Invariants across **multiple** variables |
| DCL singleton field ([[Singleton Pattern]]) | Check-then-act |

### 7.2.3 `ReentrantLock` and `Condition`

**Core Concept:** An explicit lock with capabilities `synchronized` lacks: `tryLock()` (non-blocking / timed), interruptible waits, optional **fairness**, and **multiple `Condition`s** per lock.

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class BoundedBuffer<T> {
    private final Object[] items;
    private int head, tail, count;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull  = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public BoundedBuffer(int capacity) { this.items = new Object[capacity]; }

    public void put(T item) throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (count == items.length) notFull.await();        // ALWAYS loop: spurious wakeups
            items[tail] = item;
            tail = (tail + 1) % items.length;
            count++;
            notEmpty.signal();
        } finally {
            lock.unlock();                                         // ALWAYS in finally
        }
    }

    @SuppressWarnings("unchecked")
    public T take() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (count == 0) notEmpty.await();
            T item = (T) items[head];
            items[head] = null;
            head = (head + 1) % items.length;
            count--;
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

**Timed acquisition (deadlock avoidance, load shedding):**
```java
if (lock.tryLock(200, TimeUnit.MILLISECONDS)) {
    try { /* critical section */ } finally { lock.unlock(); }
} else {
    throw new SeatBusyException("Try again");     // fail fast instead of waiting forever
}
```

| Feature | `synchronized` | `ReentrantLock` |
|---|---|---|
| Auto-release on exception | Yes | No (**you** must use `finally`) |
| `tryLock` / timeout | No | Yes |
| Interruptible lock wait | No | Yes (`lockInterruptibly`) |
| Fairness option | No | Yes (`new ReentrantLock(true)`, slower) |
| Multiple wait-sets | No (one per monitor) | Yes (`Condition`) |
| Simplicity | High | Medium |

> [!tip] Interview Gold
> Default to `synchronized` for simple cases and say: *"I'd switch to `ReentrantLock` only if I need `tryLock` with timeout, interruptibility or separate conditions."* This shows you choose tools by need.

### 7.2.4 `ReadWriteLock` (and `StampedLock`)

**Core Concept:** Allows **many concurrent readers** *or* **one exclusive writer**. Ideal for **read-heavy** shared state (config, catalog, lookup tables).

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class ConfigStore {
    private final Map<String, String> data = new HashMap<>();
    private final ReentrantReadWriteLock rw = new ReentrantReadWriteLock();

    public String get(String key) {
        rw.readLock().lock();
        try { return data.get(key); } finally { rw.readLock().unlock(); }
    }

    public void put(String key, String value) {
        rw.writeLock().lock();
        try { data.put(key, value); } finally { rw.writeLock().unlock(); }
    }
}
```

> [!bug] Concurrency / Edge-Case Trap
> - **No upgrade:** you cannot acquire the write lock while holding the read lock (self-deadlock). You *can* downgrade (acquire read while holding write, then release write).
> - **Writer starvation** with many readers in non-fair mode.
> - A `ReadWriteLock` only wins when reads **dominate** and the critical section is non-trivial; otherwise the bookkeeping makes it **slower** than a plain lock.
> - An **LRU cache `get()` mutates recency order** so it is a *write*; a read lock is wrong there (Chapter 9).
> - `StampedLock` offers **optimistic reads** (`tryOptimisticRead` + `validate`) for even higher read throughput but is non-reentrant and more error-prone.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Coarse lock per application = simple but serializes everything. Fine-grained locks (per account/seat/key) = scalable but raise **deadlock risk** and complexity. Start coarse, measure, then partition (**lock striping**, per-key locks).

### FAANG Interview POV
- **Follow-ups:** *"Why is `ReentrantLock` unlock in `finally`?"* *"What does reentrant mean?"* *"Implement a blocking queue / bounded buffer."* *"When would a ReadWriteLock be slower?"*
- **Trap:** Using `if` instead of `while` around `await()`/`wait()` (spurious wakeups). Calling `signal()` without holding the lock (`IllegalMonitorStateException`).

---

## 7.3 Lock-Free Thread Safety: Atomics and CAS

### Core Concept & The "Why"
**Compare-And-Swap (CAS)** is a CPU instruction: *"set V to `new` only if V currently equals `expected`; report success."* Atomics (`AtomicInteger`, `AtomicLong`, `AtomicReference`, `AtomicBoolean`) expose CAS so you can update shared state **without blocking**.

**Problem solved:** Locks cost context switches and cause blocking, priority inversion and deadlocks. Under moderate contention, a CAS retry loop is cheaper and **cannot deadlock**.

```mermaid
stateDiagram-v2
    [*] --> ReadCurrent
    ReadCurrent --> ComputeNew : value = current
    ComputeNew --> TryCAS : next = f(value)
    TryCAS --> Done : CAS succeeded
    TryCAS --> ReadCurrent : CAS failed, someone else changed it, retry
    Done --> [*]
```

```java
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicReference;

public class RequestCounter {
    private final AtomicInteger count = new AtomicInteger();
    public int increment() { return count.incrementAndGet(); }          // atomic, lock-free
}

// What incrementAndGet does conceptually: a CAS loop
public int incrementManually(AtomicInteger a) {
    while (true) {
        int current = a.get();
        int next = current + 1;
        if (a.compareAndSet(current, next)) return next;               // retry if another thread won
    }
}
```

**Bounded counter (invariant: never exceed limit), the core of a rate limiter or seat counter:**
```java
public boolean tryAcquire(AtomicInteger permits) {
    while (true) {
        int cur = permits.get();
        if (cur <= 0) return false;
        if (permits.compareAndSet(cur, cur - 1)) return true;
    }
}
// Or: permits.updateAndGet(...) / accumulateAndGet(...) for pure functions
```

**`AtomicReference` with an immutable snapshot (update multiple fields atomically):**
```java
public record Stats(long requests, long errors) {
    Stats withRequest(boolean error) { return new Stats(requests + 1, errors + (error ? 1 : 0)); }
}

public class Metrics {
    private final AtomicReference<Stats> stats = new AtomicReference<>(new Stats(0, 0));

    public void record(boolean error) {
        stats.updateAndGet(s -> s.withRequest(error));     // function must be side-effect free (may retry)
    }
    public Stats snapshot() { return stats.get(); }         // consistent pair, never torn
}
```

### Under High Contention: `LongAdder`
`AtomicLong` makes all threads fight over one cell. `LongAdder` stripes the counter across cells and sums on read: **much higher throughput for write-heavy metrics**, but `sum()` is not an atomic snapshot and it cannot do compare-and-set.

### The ABA Problem
CAS only checks *value equality*. If a value goes **A → B → A**, a thread's CAS succeeds even though the state changed in between (dangerous in lock-free stacks/linked structures). Mitigation: `AtomicStampedReference` / `AtomicMarkableReference` (value + version stamp).

| Tool | Best for |
|---|---|
| `AtomicInteger/Long` | Counters, sequence generators, permit counts |
| `AtomicBoolean` | One-time init flags, `compareAndSet(false, true)` "first wins" |
| `AtomicReference<ImmutableSnapshot>` | Multi-field consistent updates |
| `LongAdder` | High-contention statistics |
| `AtomicStampedReference` | ABA-sensitive lock-free structures |

### Trade-offs & Warnings
> [!warning] Over-Engineering
> - Atomics protect **one variable**. An invariant over **two** variables (`balance` and `history`) still needs a lock or a single immutable snapshot in an `AtomicReference`.
> - Under heavy contention, CAS loops **spin** and burn CPU (livelock-like behavior).
> - Lock-free code is hard to reason about; do not hand-roll lock-free queues in an interview; use `ConcurrentLinkedQueue`.

### FAANG Interview POV
- **Evaluated:** Rate limiter token counters, ID generators, "first one wins" operations (`AtomicBoolean.compareAndSet`), seat status flips.
- **Follow-ups:** *"Explain CAS."* *"Implement `incrementAndGet` yourself."* *"What is the ABA problem?"* *"Atomics vs locks, which and why?"*
- **Trap:** Putting **side effects** inside `updateAndGet` lambdas (they can run multiple times). Using two atomics for one invariant (`available` and `reserved`) and assuming they stay consistent.

---

## 7.4 Java Concurrency Utilities

### 7.4.1 `ConcurrentHashMap`

**Core Concept:** A hash map allowing **concurrent reads and fine-grained concurrent writes** (CAS + per-bin locking; no global lock). Individual operations are atomic; **compound** operations must use its atomic methods.

```java
ConcurrentHashMap<String, Integer> hits = new ConcurrentHashMap<>();

// ❌ WRONG: check-then-act across two calls
if (!hits.containsKey(url)) hits.put(url, 0);
hits.put(url, hits.get(url) + 1);              // lost updates

// ✅ RIGHT: single atomic operations
hits.merge(url, 1, Integer::sum);              // atomic increment
hits.computeIfAbsent(userId, id -> new UserSession(id));        // atomic lazy init (once per key)
hits.compute(url, (k, v) -> v == null ? 1 : v + 1);             // atomic read-modify-write for a key
```

> [!bug] Concurrency / Edge-Case Trap
> - **No null keys/values** (unlike `HashMap`).
> - The compute functions run **while holding a lock on the bin**: keep them short, side-effect free, and **never touch the same map inside** them (can deadlock).
> - `size()` and iteration are **weakly consistent** (no `ConcurrentModificationException`, but may miss concurrent changes).
> - Atomic *per operation*, not across **multiple keys**: transferring between two entries still needs an external lock or a different design.

### 7.4.2 `BlockingQueue` and Producer-Consumer

**Core Concept:** A thread-safe queue whose `put()` blocks when full and `take()` blocks when empty, giving **back-pressure** and decoupling producers from consumers. The in-process version of a message broker.

| Implementation | Characteristics |
|---|---|
| `ArrayBlockingQueue` | Bounded, array-backed, single lock |
| `LinkedBlockingQueue` | Optionally bounded (**default is unbounded**: OOM risk) |
| `PriorityBlockingQueue` | Unbounded, ordered by priority |
| `DelayQueue` | Elements available after a delay (TTL, retries) |
| `SynchronousQueue` | Direct hand-off, no capacity |

```java
public class LogPipeline {
    private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(1000);   // bounded = back-pressure
    private final Thread consumer;
    private volatile boolean running = true;

    public LogPipeline() {
        consumer = new Thread(() -> {
            try {
                while (running || !queue.isEmpty()) {
                    String line = queue.poll(100, TimeUnit.MILLISECONDS);
                    if (line != null) writeToDisk(line);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();                  // restore interrupt flag
            }
        }, "log-writer");
        consumer.start();
    }

    public boolean submit(String line) { return queue.offer(line); } // non-blocking: false => queue full, drop/alert
    public void shutdown() throws InterruptedException { running = false; consumer.join(); }
    private void writeToDisk(String line) { /* IO */ }
}
```

```mermaid
sequenceDiagram
    participant P1 as Producer 1
    participant P2 as Producer 2
    participant Q as BlockingQueue (capacity 1000)
    participant C as Consumer thread
    P1->>Q: put(item)
    P2->>Q: put(item)
    Note over Q: if full, producers block (back-pressure)
    C->>Q: take()
    Q-->>C: item
    Note over C: if empty, consumer blocks (no busy waiting)
```

### 7.4.3 `ExecutorService` (Thread Pools)

**Core Concept:** Decouple **task submission** from **thread management**. Creating a thread per task is expensive (about 1 MB stack each) and unbounded.

```java
import java.util.concurrent.*;

ExecutorService pool = new ThreadPoolExecutor(
        4,                                      // corePoolSize
        8,                                      // maximumPoolSize
        60, TimeUnit.SECONDS,                   // keepAlive for threads above core
        new ArrayBlockingQueue<>(100),          // BOUNDED work queue
        new ThreadFactory() {                   // name threads: invaluable in thread dumps
            private final AtomicInteger n = new AtomicInteger();
            public Thread newThread(Runnable r) { return new Thread(r, "worker-" + n.incrementAndGet()); }
        },
        new ThreadPoolExecutor.CallerRunsPolicy() // back-pressure when saturated
);

Future<String> f = pool.submit(() -> callSlowService());
String result = f.get(2, TimeUnit.SECONDS);     // timeout: never wait forever

pool.shutdown();                                // stop accepting, finish queued
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) pool.shutdownNow();
```

**Sizing rules of thumb**
- **CPU-bound:** threads ≈ number of cores (+1).
- **I/O-bound:** threads ≈ cores × (1 + wait/compute ratio), or use **virtual threads** (Java 21).
- Use **separate pools** for separate workloads (bulkheads) so a slow dependency cannot starve everything.

> [!warning] Anti-Pattern
> `Executors.newFixedThreadPool(n)` uses an **unbounded** `LinkedBlockingQueue` and `newCachedThreadPool()` has an **unbounded thread count**: both can exhaust memory/CPU under load. Prefer an explicit `ThreadPoolExecutor` with a bounded queue and a rejection policy.

> [!tip] Java 21: Virtual Threads
> `Executors.newVirtualThreadPerTaskExecutor()` gives cheap, JVM-scheduled threads for **blocking I/O workloads**; you can write simple blocking code at huge concurrency. They do not speed up CPU-bound work, and holding a `synchronized` block while blocking can *pin* the carrier thread (prefer `ReentrantLock` in such code on older 21 releases).

### 7.4.4 `CompletableFuture`

**Core Concept:** Composable asynchronous pipelines: chain, combine and handle errors without blocking threads.

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture<Order> order = CompletableFuture.supplyAsync(() -> orderService.load(id), ioPool);
CompletableFuture<User> user   = CompletableFuture.supplyAsync(() -> userService.load(uid), ioPool);

CompletableFuture<Summary> summary = order
        .thenCombine(user, Summary::of)                          // both done → combine (parallel fetch)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> Summary.fallback())                 // error recovery
        .whenComplete((s, ex) -> metrics.record(ex == null));

// Fan-out many calls, wait for all:
List<CompletableFuture<Price>> futures = skus.stream()
        .map(sku -> CompletableFuture.supplyAsync(() -> pricing.price(sku), ioPool))
        .toList();
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
```

> [!bug] Concurrency / Edge-Case Trap
> - `supplyAsync` without an executor uses the **common ForkJoinPool**: one blocking call can starve the whole JVM. **Always pass your own executor for I/O.**
> - Swallowed exceptions: an unobserved failed future throws nothing. Always attach `exceptionally`/`handle`.
> - Calling `.get()`/`.join()` on every future immediately turns async back into sync.

### Other Handy Utilities
| Utility | Use |
|---|---|
| `CopyOnWriteArrayList` | Read-heavy lists (listeners). Writes copy the whole array |
| `ConcurrentLinkedQueue` / `ConcurrentLinkedDeque` | Lock-free unbounded queues |
| `ConcurrentSkipListMap` | Concurrent sorted map |
| `CountDownLatch` | Wait until N events happen (one-shot) |
| `CyclicBarrier` | N threads wait for each other repeatedly |
| `Semaphore` | Limit concurrent access to N permits (connection limits, parking spots) |
| `ScheduledExecutorService` | Delayed / periodic tasks (seat lock expiry, token refill) |
| `ThreadLocal` | Per-thread state (avoid with thread pools unless you `remove()`) |

```java
// Semaphore: classic capacity gate (a parking lot with N spots)
Semaphore spots = new Semaphore(100, true);
if (spots.tryAcquire()) { try { park(); } finally { /* on exit */ spots.release(); } }
```

### FAANG Interview POV
- **Evaluated:** Choosing the **right abstraction**: queue + worker pool for async notification, `ConcurrentHashMap.compute` for per-key counters, `ScheduledExecutorService` for expiry, `Semaphore` for capacity.
- **Follow-ups:** *"What happens when the queue is full?"* (Rejection policy, back-pressure, drop vs block.) *"How do you shut down gracefully?"* *"How many threads?"*
- **Trap:** Forgetting `shutdown()` (non-daemon pool threads keep the JVM alive); losing `InterruptedException` (swallowing instead of restoring the flag).

---

## 7.5 Deadlocks, Optimistic vs Pessimistic Locking

### 7.5.1 Deadlock

**Core Concept:** Two or more threads wait forever for locks held by each other. All four **Coffman conditions** must hold: **mutual exclusion**, **hold-and-wait**, **no preemption**, **circular wait**. Break any one and deadlock is impossible.

```mermaid
sequenceDiagram
    participant T1 as Thread 1: transfer(A to B)
    participant A as Account A lock
    participant B as Account B lock
    participant T2 as Thread 2: transfer(B to A)
    T1->>A: lock(A) ok
    T2->>B: lock(B) ok
    T1->>B: lock(B) WAITS for T2
    T2->>A: lock(A) WAITS for T1
    Note over T1,T2: Circular wait: DEADLOCK
```

**❌ Bad**
```java
public void transfer(Account from, Account to, BigDecimal amt) {
    synchronized (from) {
        synchronized (to) {                     // lock order depends on argument order
            from.debit(amt);
            to.credit(amt);
        }
    }
}
```

**✅ Fix 1: Global lock ordering (break circular wait)**
```java
public void transfer(Account from, Account to, BigDecimal amt) {
    Account first  = from.id().compareTo(to.id()) < 0 ? from : to;    // total order by unique id
    Account second = first == from ? to : from;
    synchronized (first) {
        synchronized (second) {
            if (from.balance().compareTo(amt) < 0) throw new InsufficientFundsException();
            from.debit(amt);
            to.credit(amt);
        }
    }
}
```
(For equal ids/self-transfer, reject early. For ids that may tie, use `System.identityHashCode` with a tie-breaker lock.)

**✅ Fix 2: `tryLock` with timeout and back-off (break hold-and-wait)**
```java
public boolean transfer(Account from, Account to, BigDecimal amt) throws InterruptedException {
    long deadline = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(500);
    while (System.nanoTime() < deadline) {
        if (from.lock().tryLock()) {
            try {
                if (to.lock().tryLock()) {
                    try { from.debit(amt); to.credit(amt); return true; }
                    finally { to.lock().unlock(); }
                }
            } finally { from.lock().unlock(); }
        }
        Thread.sleep(ThreadLocalRandom.current().nextInt(1, 10));   // random jitter avoids livelock
    }
    return false;                                                    // caller retries or reports busy
}
```

**Other cures:** acquire **all resources at once** (single coarse lock for the transaction); **lock-free design** (single owner thread per account via a per-account executor); **open calls** (don't call external code while holding locks).

**Diagnosing:** `jstack <pid>` or `ThreadMXBean.findDeadlockedThreads()` reports lock cycles.

> [!info] Related liveness failures
> **Livelock:** threads keep reacting to each other and make no progress (two people sidestepping in a corridor); fix with randomized back-off. **Starvation:** a thread never gets the lock (unfair lock, low priority); fix with fair locks or queueing.

### 7.5.2 Pessimistic vs Optimistic Locking (In Memory)

| | **Pessimistic** | **Optimistic** |
|---|---|---|
| Assumption | Conflicts are **likely** | Conflicts are **rare** |
| Mechanism | Acquire lock **before** work | Do work, then **validate/CAS at commit**; retry on conflict |
| Java tools | `synchronized`, `ReentrantLock` | `Atomic*`, `compareAndSet`, version field, `StampedLock.tryOptimisticRead` |
| Cost on conflict | Others **block** | Loser **retries** (wasted work) |
| Deadlock risk | Yes | No (but livelock under heavy contention) |
| Best for | High contention, long critical sections, side effects | Low contention, short pure computations |

**Optimistic: versioned entity with retry**
```java
public final class VersionedSeat {
    private record State(String holder, long version) { }
    private final AtomicReference<State> ref = new AtomicReference<>(new State(null, 0));

    public boolean tryReserve(String user) {
        while (true) {
            State cur = ref.get();
            if (cur.holder() != null) return false;                          // already taken
            State next = new State(user, cur.version() + 1);
            if (ref.compareAndSet(cur, next)) return true;                   // commit only if unchanged
            // else: someone changed it concurrently, re-read and re-validate
        }
    }
}
```

**Pessimistic: same behavior with a lock**
```java
public final class LockedSeat {
    private String holder;
    public synchronized boolean tryReserve(String user) {
        if (holder != null) return false;
        holder = user;
        return true;
    }
}
```

> [!tip] Interview Gold
> Say: *"For a **hot seat in a popular show** contention is high, so I'd use a short pessimistic lock per seat. For **profile edits**, conflicts are rare, so an optimistic version check is cheaper."* Mapping the strategy to contention shows judgment. Mention that databases do the same with `SELECT ... FOR UPDATE` vs a `version` column.

> [!quote] HLD Connection
> In-memory locks protect **one JVM**. With multiple instances you need **distributed** coordination: DB row locks / optimistic version columns, Redis locks with TTL + fencing tokens, or partition ownership (all requests for a seat routed to one node). Name this gap whenever a design says "lock" in a multi-server HLD.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Do not implement optimistic retries for operations with **side effects** (sending money, emails) inside the retry loop: they would repeat. Keep the retried section pure, apply effects **after** a successful commit.

### FAANG Interview POV
- **Evaluated:** Can you **construct** a deadlock, **explain** it, and **fix** it with a *named* technique? Bank transfer, dining philosophers, and "move file between directories" are classics.
- **Follow-ups:** *"What if account ids are not comparable?"* *"What if one lock is a remote service?"* *"How would you detect deadlocks in production?"* *"Why not just use one big lock?"* (Throughput.)
- **Trap:** Lock ordering fixed in one method but **another code path** acquires locks in the reverse order; or nested calls that re-acquire locks via callbacks.

---

## 7.6 Putting It Together: Decision Guide

```mermaid
flowchart TD
    A{"Shared mutable state?"} -->|No, immutable or confined| Z["No synchronization needed"]
    A -->|Yes| B{"Single variable?"}
    B -->|Yes, counter or flag| C{"Need atomic compound update?"}
    C -->|No, just visibility| V["volatile"]
    C -->|Yes| AT["AtomicInteger / AtomicReference / LongAdder"]
    B -->|No, invariant across fields| D{"Read-heavy?"}
    D -->|Yes| RW["ReadWriteLock or immutable snapshot in AtomicReference"]
    D -->|No| E{"Need tryLock, timeout, conditions?"}
    E -->|Yes| RL["ReentrantLock"]
    E -->|No| S["synchronized"]
    A -->|Key-value state| M["ConcurrentHashMap compute / merge / per-key lock"]
    A -->|Handoff work between threads| Q["BlockingQueue + ExecutorService"]
```

> [!bug] The 8-Point Concurrency Review (run this on every case study)
> 1. What is the **shared mutable state**? 2. What is the **invariant**? 3. Is every access (**reads too**) guarded by the **same** mechanism? 4. Any **check-then-act**? 5. Any **nested locks** (order)? 6. Any **external call under a lock**? 7. What happens on **exception** mid-update (partial state)? 8. Is the **granularity** right (global vs per-key)?

## 📌 Chapter 7 Cheat Sheet
- Races = atomicity + visibility + ordering. `volatile` = visibility only. Locks = all three.
- Prefer immutability and confinement → atomics/concurrent collections → locks.
- `ConcurrentHashMap`: use `compute/merge/computeIfAbsent`, never check-then-put.
- Thread pools: bounded queue, named threads, rejection policy, graceful shutdown.
- Deadlock cures: global lock order, `tryLock` + timeout, fewer/coarser locks, single-owner design.
- Optimistic for rare conflict, pessimistic for hot contention; both need a **retry/failure story**.

## 🧪 Self-Test
1. Why does `volatile int count; count++` still lose updates? Give two fixes.
2. Implement a thread-safe `Account.transfer` that cannot deadlock.
3. Why is `if (!map.containsKey(k)) map.put(k, v)` broken on a `ConcurrentHashMap`?
4. Design a `ThreadPoolExecutor` for an image-resize service; justify core size, queue and rejection policy.
5. When is a `ReadWriteLock` slower than `synchronized`?
6. Write the CAS loop for a "decrement but never below zero" permit counter.

---

---

# Chapter 8 - The FAANG LLD and Machine Coding Interview Framework

> [!abstract] Chapter Goals
> You now have the tools (OOP, SOLID, UML, patterns, concurrency). This chapter is the **operating procedure**: a repeatable 6-step framework, a time budget, a package layout, a way to absorb live requirement changes, and a fully worked example you can imitate under pressure.

> [!info] Two interview formats
> | Format | Typical length | Output | What is judged |
> |---|---|---|---|
> | **LLD / whiteboard (discussion)** | 45 to 60 min | Entities, class diagram, key code, patterns | Modeling, extensibility, reasoning |
> | **Machine coding (hands-on)** | 60 to 120 min | **Compilable, runnable** code + demo `main` | Working code, clean structure, edge cases, tests |
>
> Same framework; machine coding adds **"it must run"** and **"keep it simple enough to finish."**

---

## 8.1 The 6-Step Execution Framework

```mermaid
flowchart LR
    S1["1. Clarify requirements and scope"] --> S2["2. Identify core entities"]
    S2 --> S3["3. Define relationships"]
    S3 --> S4["4. Define interfaces and signatures"]
    S4 --> S5["5. Apply patterns intentionally"]
    S5 --> S6["6. Concurrency and edge cases"]
    S6 -.->|"requirement change"| S2
```

### Time Budget (90-minute machine coding round)

| Phase | Minutes | Deliverable |
|---|---|---|
| 1. Clarify | 5 to 8 | 5-line requirement list (in/out of scope) |
| 2-3. Entities + relationships | 8 to 10 | Rough class diagram |
| 4. Interfaces and signatures | 5 to 7 | Interfaces, method contracts |
| Code core flow | 35 to 40 | Models, services, 1-2 strategies |
| 5. Patterns (as you code) | (inline) | Only where justified |
| 6. Concurrency and edge cases | 10 | Locks, validations, exceptions |
| Demo `main` + tests | 8 to 10 | Runnable scenarios |
| Slack for change request | 5 to 10 | Absorb the twist |

> [!tip] Interview Gold
> **Working simple code beats half-finished elegant code.** Build the happy path end to end first (in-memory, single-thread), demo it, *then* layer patterns and concurrency. State this plan aloud at the start.

---

### Step 1: Clarify Requirements and Scope

**Why:** Ambiguity is deliberate. Wrong assumptions here cost you the whole round.

**Checklist: ask in these buckets**

| Bucket | Questions |
|---|---|
| **Actors** | Who uses it? (customer, admin, system) Roles/permissions? |
| **Core use cases** | The 3-5 flows that **must** work. What is the primary one? |
| **Rules / constraints** | Limits, fees, time windows, uniqueness, capacity |
| **Scale / concurrency** | Single machine or distributed? Many simultaneous users? |
| **Persistence** | In-memory is fine? (Almost always yes.) |
| **Out of scope** | UI, auth, payments, notifications? Confirm explicitly |
| **Extensibility hints** | "What is most likely to change?" (pricing? new types?) |

**Write it down (visible to the interviewer):**
```
FUNCTIONAL
- F1: Reserve a meeting room for [start, end)
- F2: Cancel a booking
- F3: Search available rooms for a time range + capacity
NON-FUNCTIONAL
- N1: Thread-safe: no double-booking
- N2: In-memory, single JVM
OUT OF SCOPE: auth, payments, UI, recurring meetings
```

> [!warning] Anti-Pattern
> Jumping to code at minute 2 ("Parking lot? Let me create `Car`..."). Also asking 20 questions with no direction; **ask in buckets, then summarize and confirm**.

### Step 2: Identify Core Entities
Apply Chapter 3's **noun/verb pass**. Aim for 5 to 10 classes. Separate **entities** (identity: `Room`, `Booking`), **value objects** (`TimeSlot`, `Money`, immutable), **enums** (`BookingStatus`), **services** (`BookingService`, orchestration), **policies/strategies** (varies).

### Step 3: Define Relationships
Mark **ownership** (composition), **references** (association), **cardinality**, and **who is the single source of truth** for each fact (avoid two-way references unless essential). Sketch a `classDiagram`.

### Step 4: Define Interfaces and Method Signatures
Write **contracts before bodies**: parameter types, return types, thrown exceptions, and *thread-safety expectations*. Interfaces appear **only at real seams** (storage, strategies, external systems).

```java
public interface BookingService {
    Booking book(String roomId, String userId, TimeSlot slot);      // throws RoomUnavailableException
    void cancel(String bookingId, String userId);                   // throws NotFoundException, ForbiddenException
    List<Room> findAvailable(TimeSlot slot, int minCapacity);
}
```

### Step 5: Apply Design Patterns Intentionally
Use a pattern **only when a stated requirement or likely change motivates it**, and say so:

| Signal in the requirements | Pattern |
|---|---|
| "Different ways to compute X" (price, allocation, eviction) | [[Strategy Pattern]] |
| "Behavior depends on status" with legal transitions | [[State Pattern]] / enum state machine |
| "Create object by type" | [[Factory Method Pattern]] |
| "Notify others when Y happens" | [[Observer Pattern]] |
| "Pipeline of checks/handlers" | [[Chain of Responsibility Pattern]] |
| "Undo/redo, queue, audit actions" | [[Command Pattern]] |
| "Many optional fields" | [[Builder Pattern]] |
| "Wrap third-party API" | [[Adapter Pattern]] |
| "One shared instance" | Single instance **injected** (not hidden `getInstance()`) |

> [!warning] Over-Engineering
> A pattern with no requirement behind it is a **negative signal**. Say "I'm not adding a factory yet since there's one type; I'd extract one when a second appears."

### Step 6: Handle Concurrency and Edge Cases
Run the **8-Point Concurrency Review** from Chapter 7, then a **validation sweep**:

| Edge-case family | Examples |
|---|---|
| **Null / empty / invalid input** | null ids, negative amount, empty list, end before start |
| **Boundaries** | capacity exactly full, interval touching at the boundary, time zero |
| **State violations** | cancel twice, pay a cancelled order, return unborrowed item |
| **Duplicates / idempotency** | same request retried, same event delivered twice |
| **Resource exhaustion** | full lot, empty inventory, queue full |
| **Failures mid-operation** | exception after step 2 of 4 (partial state, rollback) |
| **Time** | clock injection for testability, time zones, expiry races |

---

## 8.2 Structuring Packages and Files in 60 to 90 Minutes

### Package Layout (works for almost any case study)

```
com.interview.parkinglot
├── Main.java                      // demo / scenario runner
├── model/                         // entities and value objects (mostly data + invariants)
│   ├── Vehicle.java
│   ├── ParkingSpot.java
│   ├── Ticket.java
│   └── enums/ (VehicleType.java, SpotType.java, TicketStatus.java)
├── strategy/                      // varying algorithms behind interfaces
│   ├── SpotAllocationStrategy.java
│   ├── NearestSpotStrategy.java
│   └── PricingStrategy.java
├── service/                       // orchestration, business flow
│   ├── ParkingLotService.java
│   └── PaymentService.java
├── repository/                    // storage seam (in-memory implementations)
│   ├── TicketRepository.java
│   └── InMemoryTicketRepository.java
├── exception/                     // domain exceptions
│   └── LotFullException.java
└── util/                          // Clock provider, ID generator (keep tiny)
```

### Rules for Speed and Clarity
- **One public type per file** in a real project; in a time-limited round, small related classes may share a file **only if allowed**. Ask.
- **Start with `model` + one `service` + `Main`.** Add `strategy`/`repository` seams as you go.
- **Dependency direction:** `Main → service → (strategy, repository) → model`. Models never import services.
- **Inject** collaborators via constructors; `Main` is the **composition root**.
- Keep a **`Clock`** (or `Supplier<Instant>`) injectable so time-dependent behavior is testable.
- **Exceptions** are unchecked domain exceptions with clear messages.
- **No frameworks**; plain Java 17+ (records, enums, `Optional`, streams where clearer).

### Demo `Main` Template
```java
public class Main {
    public static void main(String[] args) {
        // 1. Wire dependencies (composition root)
        BookingRepository repo = new InMemoryBookingRepository();
        BookingService service = new DefaultBookingService(repo, new RoomCatalog(sampleRooms()), Clock.systemUTC());

        // 2. Happy path
        Booking b1 = service.book("R1", "alice", TimeSlot.of("2026-12-01T10:00:00Z", "2026-12-01T11:00:00Z"));
        System.out.println("Booked: " + b1);

        // 3. Edge cases: overlap, cancel twice, invalid slot
        try { service.book("R1", "bob", TimeSlot.of("2026-12-01T10:30:00Z", "2026-12-01T11:30:00Z")); }
        catch (RoomUnavailableException e) { System.out.println("Expected: " + e.getMessage()); }

        // 4. Concurrency: N threads race for the same slot, exactly one wins
        runConcurrentBookingDemo(service);
    }
}
```

> [!tip] Interview Gold
> A **demo that prints expected failures** (overlap, invalid input) and a **race demo with exactly one winner** convinces interviewers faster than any explanation. If time allows, 3 to 5 JUnit tests on core invariants.

---

## 8.3 Handling Live Requirement Changes Gracefully

### Core Concept & The "Why"
Mid-round the interviewer says: *"Now add X."* This is **the** test of extensibility: they are measuring **how much existing code you must touch**. A good design absorbs changes with **new classes**; a rigid one needs edits in many places.

```mermaid
flowchart TD
    A["Interviewer: 'What if we add X?'"] --> B["Pause. Restate the change in one sentence"]
    B --> C{"Which axis changes?"}
    C -->|"New variant of existing behavior"| D["Add a class behind an existing interface"]
    C -->|"New rule/constraint"| E["Add or extend a policy / validator"]
    C -->|"New entity or relationship"| F["Add entity, adjust ONE owning class"]
    C -->|"Changes core assumption"| G["Say what breaks, propose minimal refactor, confirm"]
    D --> H["Walk through blast radius: files touched"]
    E --> H
    F --> H
    G --> H
    H --> I["Implement smallest slice, then demo"]
```

### The 5-Step Response Script
1. **Pause and restate:** *"So a spot can now be reserved ahead of time, correct?"*
2. **Locate the axis of change:** variant? rule? new entity? broken assumption?
3. **Show blast radius** *before* coding: *"This adds `ReservationService` and a `RESERVED` spot state; `ParkingLot` and pricing are untouched."*
4. **Implement the smallest vertical slice**, then demo it.
5. **Name trade-offs / what you'd do next** (persistence, concurrency, distributed).

### Typical Twists and the Design Move that Absorbs Them

| Twist | Absorbing move | Pattern / principle |
|---|---|---|
| "Add a new vehicle / payment / notification type" | New implementation + registration | [[Open/Closed Principle (OCP)]], Factory |
| "Pricing differs by time / vehicle / membership" | Pluggable `PricingStrategy`, maybe composed | Strategy, Decorator |
| "Notify user when X happens" | Event + listeners | Observer |
| "Support undo / audit" | Actions as objects + log | Command |
| "Multiple floors / branches / regions" | Add a container level (composition) | Composite / aggregate root |
| "Handle 1,000 concurrent users" | Per-resource locks, atomic state flip, bounded executor | Chapter 7 |
| "Persist data" | Repository interface already exists, swap implementation | DIP |
| "Make it distributed" | Name what changes (ids, locks, consistency), do not rebuild | HLD connection |
| "Add priority / VIP" | Comparator / strategy in selection | Strategy |
| "Expire things after N minutes" | `ScheduledExecutorService` / lazy expiry check | Concurrency utilities |

> [!warning] Anti-Pattern
> Defensiveness ("that wasn't in the requirements") or a silent rewrite of everything. Treat the change as **new information**, not an attack. If your design is rigid, say so candidly and propose the smallest refactor (that candor scores well).

> [!bug] Concurrency / Edge-Case Trap
> A new requirement often **silently breaks an invariant** (e.g., adding "reserve" creates a third state, so your boolean `occupied` flag cannot represent it). After every change ask: *"Which invariant did this just touch, and is my locking still sufficient?"*

---

## 8.4 Worked Example: Meeting Room Booking (End to End)

### Step 1: Requirements
```
F1 Book a room for [start, end) | F2 Cancel booking (owner only)
F3 Find rooms free for a slot and min capacity
N1 No double booking under concurrency | N2 In-memory
OUT: auth, recurring meetings, notifications
```

### Steps 2-3: Entities and Relationships

| Noun | Kind |
|---|---|
| `Room` | Entity (id, capacity) |
| `TimeSlot` | Value object (start, end), owns the **overlap rule** |
| `Booking` | Entity (id, room, user, slot, status) |
| `BookingStatus` | Enum (`CONFIRMED`, `CANCELLED`) |
| `BookingService` | Orchestration |
| `BookingRepository` | Storage seam |

```mermaid
classDiagram
    direction LR
    class Room {
        -String id
        -int capacity
        +id() String
        +capacity() int
    }
    class TimeSlot {
        <<record>>
        +Instant start
        +Instant end
        +overlaps(TimeSlot o) boolean
    }
    class Booking {
        -String id
        -String roomId
        -String userId
        -TimeSlot slot
        -BookingStatus status
        +cancel() void
    }
    class BookingStatus {
        <<enumeration>>
        CONFIRMED
        CANCELLED
    }
    class BookingService {
        <<interface>>
        +book(String roomId, String userId, TimeSlot s) Booking
        +cancel(String bookingId, String userId) void
        +findAvailable(TimeSlot s, int minCap) List~Room~
    }
    class DefaultBookingService {
        -Map~String,ReentrantLock~ roomLocks
    }
    class BookingRepository {
        <<interface>>
        +save(Booking b) void
        +findActiveByRoom(String roomId) List~Booking~
        +findById(String id) Optional~Booking~
    }
    BookingService <|.. DefaultBookingService
    DefaultBookingService --> BookingRepository
    Booking --> TimeSlot
    Booking --> BookingStatus
    Booking ..> Room : roomId
```

### Steps 4-6: Implementation (Concurrency Chosen Deliberately)

**Why per-room lock:** The invariant is *"no two CONFIRMED bookings overlap in the same room."* The check (any overlap?) and act (save) must be atomic **per room**. Rooms are independent, so a **per-room lock** gives correctness *and* parallelism across rooms (not one global lock).

```java
// ---------- model ----------
public record TimeSlot(Instant start, Instant end) {
    public TimeSlot {
        Objects.requireNonNull(start); Objects.requireNonNull(end);
        if (!end.isAfter(start)) throw new IllegalArgumentException("end must be after start");
    }
    /** Half-open intervals [start, end): touching at the boundary is NOT an overlap. */
    public boolean overlaps(TimeSlot o) {
        return start.isBefore(o.end) && o.start.isBefore(end);
    }
}

public record Room(String id, int capacity) { }

public enum BookingStatus { CONFIRMED, CANCELLED }

public class Booking {
    private final String id, roomId, userId;
    private final TimeSlot slot;
    private volatile BookingStatus status = BookingStatus.CONFIRMED;

    public Booking(String id, String roomId, String userId, TimeSlot slot) {
        this.id = id; this.roomId = roomId; this.userId = userId; this.slot = slot;
    }
    public String id() { return id; }
    public String roomId() { return roomId; }
    public String userId() { return userId; }
    public TimeSlot slot() { return slot; }
    public BookingStatus status() { return status; }
    void cancel() { this.status = BookingStatus.CANCELLED; }     // package-private: only service flips state
}

// ---------- exceptions ----------
public class RoomUnavailableException extends RuntimeException {
    public RoomUnavailableException(String msg) { super(msg); }
}
public class NotFoundException  extends RuntimeException { public NotFoundException(String m)  { super(m); } }
public class ForbiddenException extends RuntimeException { public ForbiddenException(String m) { super(m); } }

// ---------- repository seam ----------
public interface BookingRepository {
    void save(Booking booking);
    Optional<Booking> findById(String id);
    List<Booking> findActiveByRoom(String roomId);
}

public class InMemoryBookingRepository implements BookingRepository {
    private final ConcurrentHashMap<String, Booking> byId = new ConcurrentHashMap<>();

    @Override public void save(Booking b) { byId.put(b.id(), b); }
    @Override public Optional<Booking> findById(String id) { return Optional.ofNullable(byId.get(id)); }
    @Override public List<Booking> findActiveByRoom(String roomId) {
        return byId.values().stream()
                .filter(b -> b.roomId().equals(roomId) && b.status() == BookingStatus.CONFIRMED)
                .toList();
    }
}

// ---------- service ----------
public class DefaultBookingService implements BookingService {
    private final BookingRepository repo;
    private final Map<String, Room> rooms;
    private final ConcurrentHashMap<String, ReentrantLock> roomLocks = new ConcurrentHashMap<>();

    public DefaultBookingService(BookingRepository repo, Collection<Room> roomList) {
        this.repo = repo;
        this.rooms = roomList.stream().collect(Collectors.toUnmodifiableMap(Room::id, r -> r));
    }

    private ReentrantLock lockFor(String roomId) {
        return roomLocks.computeIfAbsent(roomId, id -> new ReentrantLock());   // atomic lazy creation
    }

    @Override
    public Booking book(String roomId, String userId, TimeSlot slot) {
        if (!rooms.containsKey(roomId)) throw new NotFoundException("Unknown room " + roomId);
        ReentrantLock lock = lockFor(roomId);
        lock.lock();
        try {
            boolean clash = repo.findActiveByRoom(roomId).stream()
                    .anyMatch(b -> b.slot().overlaps(slot));                  // check ...
            if (clash) throw new RoomUnavailableException(roomId + " busy for " + slot);
            Booking booking = new Booking(UUID.randomUUID().toString(), roomId, userId, slot);
            repo.save(booking);                                               // ... then act, atomically per room
            return booking;
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void cancel(String bookingId, String userId) {
        Booking b = repo.findById(bookingId).orElseThrow(() -> new NotFoundException(bookingId));
        if (!b.userId().equals(userId)) throw new ForbiddenException("Only the owner can cancel");
        ReentrantLock lock = lockFor(b.roomId());
        lock.lock();
        try { b.cancel(); } finally { lock.unlock(); }                        // idempotent: cancelling twice is harmless
    }

    @Override
    public List<Room> findAvailable(TimeSlot slot, int minCapacity) {
        return rooms.values().stream()
                .filter(r -> r.capacity() >= minCapacity)
                .filter(r -> repo.findActiveByRoom(r.id()).stream().noneMatch(b -> b.slot().overlaps(slot)))
                .toList();   // a point-in-time snapshot; book() re-validates under the lock
    }
}
```

**Walkthrough (what you narrate)**
1. `TimeSlot` is an immutable **value object** that owns the overlap rule using **half-open intervals** (an 11:00 end and 11:00 start do not clash). One definition of "overlap" for the whole system (DRY).
2. `book` locks **per room**: bookings to different rooms never block each other.
3. The **check and the save are inside the same critical section**, which closes the check-then-act race.
4. `findAvailable` is a *hint*; the authoritative check is inside `book`. (Interviewers love hearing this: **search is eventually stale, booking is strongly consistent**.)
5. `cancel` is idempotent and ownership-checked; it takes the room lock so it cannot interleave with an in-flight `book` check.

**Race demo (put in `Main`)**
```java
ExecutorService pool = Executors.newFixedThreadPool(16);
TimeSlot slot = new TimeSlot(Instant.parse("2026-12-01T10:00:00Z"), Instant.parse("2026-12-01T11:00:00Z"));
AtomicInteger wins = new AtomicInteger();
CountDownLatch go = new CountDownLatch(1), done = new CountDownLatch(50);
for (int i = 0; i < 50; i++) {
    String user = "u" + i;
    pool.submit(() -> {
        try { go.await(); service.book("R1", user, slot); wins.incrementAndGet(); }
        catch (RoomUnavailableException ignored) { }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        finally { done.countDown(); }
    });
}
go.countDown(); done.await(); pool.shutdown();
System.out.println("Winners: " + wins.get());   // MUST print 1
```

### The Live Twist, Absorbed
> **Interviewer:** *"Add recurring weekly bookings and a waitlist for popular rooms."*

- **Blast radius:** `Booking` gains a `recurrence` value; `BookingService.book` expands recurrence into N `TimeSlot`s and books them **all-or-nothing** (acquire the room lock once, check all slots, then save all). `Waitlist` becomes a `Queue<WaitEntry>` per room + an **Observer** triggered from `cancel()`. Overlap rule, repository interface and locks stay unchanged.
- **Trade-off to name:** all-or-nothing across multiple *rooms* would need ordered multi-lock acquisition (Chapter 7 lock ordering).

---

## 8.5 Evaluation Rubric (How You Are Actually Scored)

| Dimension | Strong signal | Weak signal |
|---|---|---|
| **Requirements** | Clarifies, scopes, restates | Assumes silently |
| **Modeling** | 6-10 well-named classes, right owners | God class or 25 micro classes |
| **Abstraction** | Interfaces at real seams | Interface for everything, or none |
| **Extensibility** | New variant = new class | Edit `if/else` chains |
| **Correctness** | Invariants enforced, edge cases handled | Happy path only |
| **Concurrency** | Identifies shared state, picks fitting lock granularity | "I'll add synchronized everywhere" |
| **Code quality** | Naming, immutability, small methods, no magic strings | Public fields, giant methods |
| **Communication** | Narrates trade-offs, welcomes changes | Silent coding, defensive |
| **Working software** | Runs, has a demo | Does not compile / unfinished |

### Common Mistakes Checklist (scan before the round ends)
- [ ] Money as `double` (use `BigDecimal` / minor units as `long`)
- [ ] Magic strings instead of enums
- [ ] Mutable objects/collections leaked via getters
- [ ] Time via `new Date()` / `System.currentTimeMillis()` scattered (inject a `Clock`)
- [ ] Check-then-act without atomicity
- [ ] Singleton hidden in the code (`getInstance()` everywhere), untestable
- [ ] No unhappy-path demo
- [ ] Interface name `IFoo` + single `FooImpl` with no reason
- [ ] Swallowed exceptions / `catch (Exception e) {}`

## 📌 Chapter 8 Cheat Sheet
1. **Clarify** (buckets, written scope) → 2. **Entities** → 3. **Relationships** → 4. **Interfaces** → 5. **Patterns (justified)** → 6. **Concurrency + edge cases**.
- Build **happy path first**, then harden. Demo with failures and a race.
- Choose lock **granularity by invariant** (per room/seat/account), not global by default.
- On a twist: **restate → find the axis → show blast radius → smallest slice → trade-offs.**

## 🧪 Self-Test (timed practice)
Give yourself 60 minutes each; follow the framework and write the requirement list **first**:
1. Library management with reservations and late fees.
2. Tic-Tac-Toe with undo and pluggable AI.
3. A simple in-memory task scheduler with priorities and retries.
4. Then compare your design against the case studies in the next two chapters.

---

---

# Chapter 9 - Classic LLD Case Studies: Foundational and Stateful Systems

> [!abstract] How to Use These Case Studies
> Each study follows the **Chapter 8 framework**: requirements → entities → relationships → interfaces → patterns → concurrency/edge cases. Read the requirements, **close the note and attempt your own design for 20 minutes**, then compare. Code is plain Java 17+, in-memory, compilable in spirit (imports trimmed for readability).

> [!info] Study map
> | Study | Primary patterns | Concurrency lesson |
> |---|---|---|
> | [[Parking Lot]] | Strategy, Factory-ish, composition | Atomic claim of a spot via CAS, no global lock |
> | [[Vending Machine]] | State | Serialize events per machine |
> | [[Logging Framework]] | Chain, Strategy, Decorator, Singleton | Immutable config swap, async appender, back-pressure |
> | [[LRU / LFU Cache]] | Strategy (eviction), composition | A "read" that mutates order is a write; lock striping |

---

## 9.1 Design a Parking Lot

### Requirements (what you would confirm)
```
F1  Multi-floor lot; each floor has spots of sizes SMALL / MEDIUM / LARGE
F2  Vehicles: MOTORCYCLE, CAR, TRUCK. A vehicle fits any spot of its size or larger
F3  Entry: assign a spot, issue a Ticket.  Exit: calculate fee, free the spot
F4  Pricing varies (hourly by vehicle type; later: flat, surge)
F5  Spot allocation varies (nearest first; later: best fit, floor-balanced)
N1  Thread-safe: many entry/exit gates in parallel, never double-assign a spot
N2  A vehicle cannot hold two active tickets. In-memory. Out of scope: payments UI, ANPR
```

### Entities and Relationships

```mermaid
classDiagram
    direction LR
    class ParkingLotService {
        -List~ParkingFloor~ floors
        -SpotAllocationStrategy allocation
        -PricingStrategy pricing
        -Clock clock
        +park(Vehicle v) Ticket
        +unpark(String ticketId) Receipt
        +availableSpots() Map~SpotSize,Long~
    }
    class ParkingFloor {
        -int number
        -List~ParkingSpot~ spots
    }
    class ParkingSpot {
        -String id
        -SpotSize size
        -AtomicReference~Vehicle~ occupant
        +tryOccupy(Vehicle v) boolean
        +release() void
        +fits(VehicleType t) boolean
    }
    class Vehicle {
        <<record>>
        +String plate
        +VehicleType type
    }
    class Ticket {
        -String id
        -Vehicle vehicle
        -ParkingSpot spot
        -Instant entryTime
        -AtomicReference~TicketStatus~ status
        +tryClose() boolean
    }
    class SpotAllocationStrategy {
        <<interface>>
        +candidates(List~ParkingFloor~ floors, Vehicle v) Stream~ParkingSpot~
    }
    class PricingStrategy {
        <<interface>>
        +fee(Vehicle v, Duration d) Money
    }
    class NearestFirstStrategy
    class BestFitStrategy
    class HourlyPricing
    ParkingLotService "1" *-- "1..*" ParkingFloor
    ParkingFloor "1" *-- "1..*" ParkingSpot
    ParkingLotService --> SpotAllocationStrategy
    ParkingLotService --> PricingStrategy
    ParkingLotService ..> Ticket : issues
    Ticket --> ParkingSpot
    Ticket --> Vehicle
    SpotAllocationStrategy <|.. NearestFirstStrategy
    SpotAllocationStrategy <|.. BestFitStrategy
    PricingStrategy <|.. HourlyPricing
```

> [!tip] Interview Gold: Design decisions to say aloud
> - **Strategy** for allocation and pricing: both are named as "will vary" in requirements.
> - **Spot state is a single `AtomicReference<Vehicle>`**: occupied iff non-null. One variable means one CAS gives atomic claim with no lock.
> - **Strategies return candidates, the service claims**: the strategy is *advice* (stale by the time it is used); the CAS in `tryOccupy` is the *authority*. This separates policy from correctness.
> - `ParkingLot` itself is not a Singleton; one instance is created in `main` and injected.

### Implementation

```java
// ---------- enums & value objects ----------
public enum VehicleType {
    MOTORCYCLE(1), CAR(2), TRUCK(3);
    private final int size;
    VehicleType(int size) { this.size = size; }
    public int size() { return size; }
}

public enum SpotSize {
    SMALL(1), MEDIUM(2), LARGE(3);
    private final int rank;
    SpotSize(int rank) { this.rank = rank; }
    public boolean fits(VehicleType t) { return rank >= t.size(); }
    public int rank() { return rank; }
}

public record Vehicle(String plate, VehicleType type) {
    public Vehicle { Objects.requireNonNull(plate); Objects.requireNonNull(type); }
}

public record Money(BigDecimal amount, String currency) {
    public static Money of(String amt) { return new Money(new BigDecimal(amt), "INR"); }
}

// ---------- spot: lock-free claim ----------
public class ParkingSpot {
    private final String id;
    private final int floor;
    private final SpotSize size;
    private final AtomicReference<Vehicle> occupant = new AtomicReference<>();

    public ParkingSpot(String id, int floor, SpotSize size) { this.id = id; this.floor = floor; this.size = size; }

    public boolean fits(VehicleType t)  { return size.fits(t); }
    public boolean isFree()             { return occupant.get() == null; }

    /** Atomic claim: exactly one caller wins if several race for the same free spot. */
    public boolean tryOccupy(Vehicle v) { return size.fits(v.type()) && occupant.compareAndSet(null, v); }
    public void release()               { occupant.set(null); }

    public String id() { return id; }
    public int floor() { return floor; }
    public SpotSize size() { return size; }
}

public class ParkingFloor {
    private final int number;
    private final List<ParkingSpot> spots;
    public ParkingFloor(int number, List<ParkingSpot> spots) { this.number = number; this.spots = List.copyOf(spots); }
    public int number() { return number; }
    public List<ParkingSpot> spots() { return spots; }          // immutable: safe to share
}

// ---------- ticket: state flip is atomic so exit cannot happen twice ----------
public enum TicketStatus { ACTIVE, CLOSED }

public class Ticket {
    private final String id;
    private final Vehicle vehicle;
    private final ParkingSpot spot;
    private final Instant entryTime;
    private final AtomicReference<TicketStatus> status = new AtomicReference<>(TicketStatus.ACTIVE);

    public Ticket(String id, Vehicle vehicle, ParkingSpot spot, Instant entryTime) {
        this.id = id; this.vehicle = vehicle; this.spot = spot; this.entryTime = entryTime;
    }
    public boolean tryClose() { return status.compareAndSet(TicketStatus.ACTIVE, TicketStatus.CLOSED); }
    public String id() { return id; }
    public Vehicle vehicle() { return vehicle; }
    public ParkingSpot spot() { return spot; }
    public Instant entryTime() { return entryTime; }
}

public record Receipt(String ticketId, Duration parked, Money fee) { }

// ---------- strategies ----------
public interface SpotAllocationStrategy {
    /** Ordered candidate spots. Advice only: the caller must still win tryOccupy(). */
    Stream<ParkingSpot> candidates(List<ParkingFloor> floors, Vehicle v);
}

public class NearestFirstStrategy implements SpotAllocationStrategy {      // lowest floor, first free fitting spot
    @Override public Stream<ParkingSpot> candidates(List<ParkingFloor> floors, Vehicle v) {
        return floors.stream()
                .flatMap(f -> f.spots().stream())
                .filter(s -> s.isFree() && s.fits(v.type()));
    }
}

public class BestFitStrategy implements SpotAllocationStrategy {           // smallest spot that fits (keeps LARGE free)
    @Override public Stream<ParkingSpot> candidates(List<ParkingFloor> floors, Vehicle v) {
        return floors.stream()
                .flatMap(f -> f.spots().stream())
                .filter(s -> s.isFree() && s.fits(v.type()))
                .sorted(Comparator.comparingInt((ParkingSpot s) -> s.size().rank()).thenComparingInt(ParkingSpot::floor));
    }
}

public interface PricingStrategy { Money fee(Vehicle v, Duration parked); }

public class HourlyPricing implements PricingStrategy {
    private final Map<VehicleType, BigDecimal> ratePerHour;
    public HourlyPricing(Map<VehicleType, BigDecimal> rates) { this.ratePerHour = Map.copyOf(rates); }

    @Override public Money fee(Vehicle v, Duration parked) {
        long hours = Math.max(1, (parked.toMinutes() + 59) / 60);          // ceil, minimum 1 hour
        return new Money(ratePerHour.get(v.type()).multiply(BigDecimal.valueOf(hours)), "INR");
    }
}

// ---------- exceptions ----------
public class LotFullException extends RuntimeException { public LotFullException(String m) { super(m); } }
public class AlreadyParkedException extends RuntimeException { public AlreadyParkedException(String m) { super(m); } }
public class InvalidTicketException extends RuntimeException { public InvalidTicketException(String m) { super(m); } }

// ---------- service ----------
public class ParkingLotService {
    private final List<ParkingFloor> floors;
    private final SpotAllocationStrategy allocation;
    private final PricingStrategy pricing;
    private final Clock clock;

    private final ConcurrentHashMap<String, Ticket> ticketsById = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, Ticket> activeByPlate = new ConcurrentHashMap<>();

    public ParkingLotService(List<ParkingFloor> floors, SpotAllocationStrategy allocation,
                             PricingStrategy pricing, Clock clock) {
        this.floors = List.copyOf(floors); this.allocation = allocation; this.pricing = pricing; this.clock = clock;
    }

    public Ticket park(Vehicle v) {
        // computeIfAbsent is atomic per key: a plate can never get two active tickets, even under a race.
        // The mapping function only touches spot CAS (never this map), so no re-entrancy problem.
        boolean[] created = {false};
        Ticket t = activeByPlate.computeIfAbsent(v.plate(), plate -> {
            ParkingSpot spot = claimSpot(v);                               // throws LotFullException => nothing stored
            Ticket ticket = new Ticket(UUID.randomUUID().toString(), v, spot, clock.instant());
            created[0] = true;
            return ticket;
        });
        if (!created[0]) throw new AlreadyParkedException(v.plate() + " already parked");
        ticketsById.put(t.id(), t);
        return t;
    }

    private ParkingSpot claimSpot(Vehicle v) {
        // Iterating the strategy's stream, try each candidate. Losing a CAS race just moves on to the next.
        return allocation.candidates(floors, v)
                .filter(s -> s.tryOccupy(v))
                .findFirst()
                .orElseThrow(() -> new LotFullException("No spot for " + v.type()));
    }

    public Receipt unpark(String ticketId) {
        Ticket t = ticketsById.get(ticketId);
        if (t == null) throw new InvalidTicketException("Unknown ticket " + ticketId);
        if (!t.tryClose()) throw new InvalidTicketException("Ticket already used " + ticketId);  // double-exit guard
        Duration parked = Duration.between(t.entryTime(), clock.instant());
        Money fee = pricing.fee(t.vehicle(), parked);
        t.spot().release();                                                // free AFTER fee computed
        activeByPlate.remove(t.vehicle().plate(), t);
        return new Receipt(t.id(), parked, fee);
    }

    public Map<SpotSize, Long> availableSpots() {                         // weakly consistent snapshot (fine for display)
        return floors.stream().flatMap(f -> f.spots().stream()).filter(ParkingSpot::isFree)
                .collect(Collectors.groupingBy(ParkingSpot::size, () -> new EnumMap<>(SpotSize.class), Collectors.counting()));
    }
}
```

**Walkthrough**
1. **Allocation vs claim:** `candidates` is a lazy stream; `.filter(s -> s.tryOccupy(v)).findFirst()` stops at the first spot we *actually won*. If thread B snatches spot S1 first, our CAS fails and we naturally fall to S2.
2. **No global lock:** exits and entries on different spots proceed fully in parallel.
3. **`computeIfAbsent`** gives the "one active ticket per plate" invariant without extra locks. The `created` flag distinguishes "I created it" from "it already existed".
4. **`tryClose()`** is a one-time CAS: two exit gates scanning the same ticket cannot both release the spot or both charge.
5. **`Clock` injected**: tests can use `Clock.fixed(...)` or a mutable test clock to simulate 3 hours.

**Demo / test sketch**
```java
Clock clock = new MutableClock(Instant.parse("2026-12-01T09:00:00Z"));
var lot = new ParkingLotService(floors(), new BestFitStrategy(), new HourlyPricing(rates()), clock);
Ticket t = lot.park(new Vehicle("KA01AB1234", VehicleType.CAR));
clock.advance(Duration.ofMinutes(130));
System.out.println(lot.unpark(t.id()));          // 3 hours billed (ceil)

// Race: 100 threads, 10 spots => exactly 10 tickets, 90 LotFullException
```

### Trade-offs & Over-Engineering Warnings
> [!warning] Over-Engineering
> - No `Gate`, `Attendant`, `Admin`, `PaymentProcessor` classes unless asked; mention them as extensions.
> - Scanning all spots is O(spots) per park. Fine for hundreds; at scale keep **per-size free-spot queues** (`ConcurrentLinkedQueue<ParkingSpot>`) and *poll* instead of scanning (then CAS is replaced by queue ownership).
> - A `Spot` hierarchy (`CompactSpot extends Spot`, `LargeSpot extends Spot`) buys nothing over an enum; behavior is identical.

### FAANG Interview POV
- **Follow-ups ("What if...")**
  - *"Add EV charging spots / handicapped spots."* → `SpotFeature` set on a spot and a `Vehicle` requirement; strategy filters by features. No change to service.
  - *"Reserve a spot in advance."* → `RESERVED` state means `AtomicReference<Vehicle>` is no longer enough; introduce `AtomicReference<SpotState>` with `(status, holder, expiry)` immutable record + CAS.
  - *"Different prices at night / weekends."* → Strategy composition (`TimeOfDayPricing` decorating `HourlyPricing`).
  - *"Display board with live counts."* → Observer on spot state changes, or maintain a `LongAdder` per size.
  - *"Multiple lots / distributed."* → Lot id in ticket; per-lot ownership; mention HLD (sharding by lot).
- **Traps:** Two gates assigning the same spot (check-then-act); lost spot when `park` fails after claiming but before ticket creation (we avoid by claiming **inside** the computeIfAbsent, and releasing in a `catch` if later steps are added); fee computed with a non-injected `LocalDateTime.now()`.

---

## 9.2 Design a Vending Machine (State Pattern)

### Requirements
```
F1  Products in slots with price and quantity.  F2  Accept coins (5, 10, 25, 100 cents)
F3  Select a product: dispense if enough money and in stock, return change
F4  Cancel before dispensing: refund inserted money
F5  Admin can restock.   N1  Machine events (coins, button presses) arrive from different threads
OUT: card payments, networking
```

### State Machine First (Chapter 3 habit)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney : insertCoin
    HasMoney --> HasMoney : insertCoin adds to balance
    HasMoney --> Idle : cancel and refund
    HasMoney --> Dispensing : selectProduct [stock ok and balance enough]
    HasMoney --> HasMoney : selectProduct [rejected, message shown]
    Dispensing --> Idle : dispensed and change returned
    Idle --> Idle : selectProduct [rejected, insert money first]
```

```mermaid
classDiagram
    class VendingMachine {
        -VendingState state
        -int balanceCents
        -Inventory inventory
        +insertCoin(Coin c) void
        +selectProduct(String code) DispenseResult
        +cancel() int
        +restock(String code, int qty) void
    }
    class VendingState {
        <<interface>>
        +insertCoin(VendingMachine m, Coin c) void
        +selectProduct(VendingMachine m, String code) DispenseResult
        +cancel(VendingMachine m) int
    }
    class IdleState
    class HasMoneyState
    class DispensingState
    class Inventory {
        -Map~String,Slot~ slots
        +hasStock(String code) boolean
        +price(String code) int
        +take(String code) Product
    }
    class Coin {
        <<enumeration>>
        NICKEL
        DIME
        QUARTER
        DOLLAR
    }
    VendingMachine --> VendingState
    VendingMachine *-- Inventory
    VendingState <|.. IdleState
    VendingState <|.. HasMoneyState
    VendingState <|.. DispensingState
    VendingMachine ..> Coin
```

### Implementation

```java
public enum Coin {
    NICKEL(5), DIME(10), QUARTER(25), DOLLAR(100);
    private final int cents;
    Coin(int cents) { this.cents = cents; }
    public int cents() { return cents; }
}

public record Product(String code, String name, int priceCents) { }

public record DispenseResult(Product product, int changeCents) { }

public class Inventory {
    private static final class Slot {
        final Product product; int quantity;
        Slot(Product p, int q) { this.product = p; this.quantity = q; }
    }
    private final Map<String, Slot> slots = new HashMap<>();     // guarded by the machine's lock

    public void load(Product p, int qty) {
        slots.merge(p.code(), new Slot(p, qty), (old, neu) -> { old.quantity += qty; return old; });
    }
    public boolean exists(String code)   { return slots.containsKey(code); }
    public boolean hasStock(String code) { Slot s = slots.get(code); return s != null && s.quantity > 0; }
    public int price(String code)        { return slots.get(code).product.priceCents(); }
    public Product take(String code)     { Slot s = slots.get(code); s.quantity--; return s.product; }
}

public class VendingMachine {
    private VendingState state = new IdleState();
    private int balanceCents;
    private final Inventory inventory = new Inventory();

    // ---- public API: serialize all events; each one just delegates to the current state ----
    public synchronized void insertCoin(Coin c)                  { state.insertCoin(this, c); }
    public synchronized DispenseResult selectProduct(String code){ return state.selectProduct(this, code); }
    public synchronized int cancel()                             { return state.cancel(this); }
    public synchronized void restock(Product p, int qty)         { inventory.load(p, qty); }   // admin; allowed in any state

    // ---- package-private operations used by states ----
    void setState(VendingState s)  { this.state = s; }
    void addBalance(int cents)     { balanceCents += cents; }
    int balance()                  { return balanceCents; }
    int refundAll()                { int r = balanceCents; balanceCents = 0; return r; }
    Inventory inventory()          { return inventory; }
    void deduct(int cents)         { balanceCents -= cents; }
}

public interface VendingState {
    void insertCoin(VendingMachine m, Coin c);
    DispenseResult selectProduct(VendingMachine m, String code);
    int cancel(VendingMachine m);
}

final class IdleState implements VendingState {
    public void insertCoin(VendingMachine m, Coin c) {
        m.addBalance(c.cents());
        m.setState(new HasMoneyState());
    }
    public DispenseResult selectProduct(VendingMachine m, String code) {
        throw new IllegalStateException("Insert money first");
    }
    public int cancel(VendingMachine m) { return 0; }
}

final class HasMoneyState implements VendingState {
    public void insertCoin(VendingMachine m, Coin c) { m.addBalance(c.cents()); }

    public DispenseResult selectProduct(VendingMachine m, String code) {
        if (!m.inventory().exists(code))   throw new IllegalArgumentException("Unknown product " + code);
        if (!m.inventory().hasStock(code)) throw new IllegalStateException("Sold out: " + code);
        int price = m.inventory().price(code);
        if (m.balance() < price)           throw new IllegalStateException("Need " + (price - m.balance()) + " more cents");

        DispensingState dispensing = new DispensingState();
        m.setState(dispensing);                                    // transition BEFORE the physical action
        try {
            return dispensing.selectProduct(m, code);
        } catch (RuntimeException e) {
            m.setState(new HasMoneyState());                       // dispensing mechanism failed: keep the money
            throw e;
        }
    }

    public int cancel(VendingMachine m) {
        int refund = m.refundAll();
        m.setState(new IdleState());
        return refund;
    }
}

final class DispensingState implements VendingState {
    public void insertCoin(VendingMachine m, Coin c) { throw new IllegalStateException("Dispensing, please wait"); }
    public int cancel(VendingMachine m)              { throw new IllegalStateException("Cannot cancel while dispensing"); }

    public DispenseResult selectProduct(VendingMachine m, String code) {
        Product p = m.inventory().take(code);
        m.deduct(p.priceCents());
        int change = m.refundAll();                                // return the remainder as change
        m.setState(new IdleState());
        return new DispenseResult(p, change);
    }
}
```

**Walkthrough**
1. **Public methods contain zero `if (state == ...)`**; each state class answers *"what happens to this event, in this state?"* and owns the **next-state** decision.
2. `synchronized` on the machine serializes events: two threads (coin + select) cannot interleave mid-transition. A physical machine is single-user anyway; this protects the object against a buggy caller.
3. `HasMoneyState.selectProduct` sets `DispensingState` **before** the hardware action and **rolls back** on failure: an exception can never strand the machine in `Dispensing` or lose the customer's money.
4. **Why `selectProduct` never "silently fails":** invalid actions throw (or return an explicit result) so the UI/hardware layer always knows.
5. **Change-making simplification:** returns the remainder as a number. If the machine has limited coin stock, extend with a **Chain of Responsibility** of coin handlers (Chapter 6 ATM pattern) and an `OutOfChange` rule.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> 3 to 4 states with real behavioral differences justify the pattern. If it were only `idle`/`active`, an enum plus `if` is clearer. Also avoid allocating a new state object per transition in hot paths: stateless states can be **shared singletons** (`IdleState.INSTANCE`).

### FAANG Interview POV
- **Follow-ups:**
  - *"Add `OutOfService` state (maintenance/power)."* → one new class; existing states only add a transition into it (OCP in action).
  - *"Support card payment too."* → `PaymentMethod` strategy supplies `balance`; the state machine is unchanged.
  - *"Time out and refund after 60s of inactivity."* → `ScheduledExecutorService` posts a `cancel` **event through the same synchronized API** (never mutates state from the timer thread directly).
  - *"Exact change only / limited coins."* → Chain of Responsibility for change; reject selection pre-flight if change cannot be made.
- **Traps:** Leaving the machine in `Dispensing` after an exception; concurrent coin insertion while dispensing; refunding twice (`cancel` after dispense).

---

## 9.3 Design a Logging Framework

### Requirements
```
F1  Levels DEBUG < INFO < WARN < ERROR.  F2  Multiple destinations (console, file, ...)
F3  Pluggable formats (plain, JSON); cross-cutting enrichment (timestamp, thread, secret masking)
F4  Different thresholds route to different destinations (e.g. ERROR also to file)
F5  Optional async logging so slow I/O never blocks callers
N1  Thread-safe; low overhead when a level is disabled; reconfigurable at runtime
```

### Pattern Mapping (say this first)

| Need | Pattern | Why |
|---|---|---|
| Route a record through level-based handlers | **Chain of Responsibility** | Add/reorder handlers without touching callers |
| Where it is written (console/file/network) | **Strategy** (`Appender`) | Interchangeable destinations |
| How it is formatted | **Strategy** (`LogFormatter`) | Interchangeable formats |
| Add masking/prefix to any formatter | **Decorator** | Stackable cross-cutting behavior |
| Make any appender non-blocking | **Decorator** (`AsyncAppender`) | Wrap without modifying |
| One shared configuration | **Singleton** (enum) | One root config per JVM |

```mermaid
classDiagram
    direction LR
    class LogManager {
        <<enumeration>>
        INSTANCE
        -volatile LogHandler chain
        -ConcurrentHashMap loggers
        +configure(LogHandler head) void
        +getLogger(String name) Logger
        ~dispatch(LogRecord r) void
    }
    class Logger {
        -String name
        -LogLevel minLevel
        +debug(String msg) void
        +info(String msg) void
        +error(String msg, Throwable t) void
    }
    class LogHandler {
        <<abstract>>
        -LogLevel threshold
        -List~Appender~ appenders
        -LogHandler next
        +setNext(LogHandler n) LogHandler
        +handle(LogRecord r) void
    }
    class Appender {
        <<interface>>
        +append(LogRecord r) void
        +close() void
    }
    class ConsoleAppender
    class FileAppender
    class AsyncAppender {
        -Appender delegate
        -BlockingQueue queue
    }
    class LogFormatter {
        <<interface>>
        +format(LogRecord r) String
    }
    class PlainFormatter
    class JsonFormatter
    class MaskingFormatter {
        -LogFormatter inner
    }
    LogManager --> LogHandler : chain head
    LogManager ..> Logger : creates
    Logger ..> LogManager : dispatch
    LogHandler --> LogHandler : next
    LogHandler o-- Appender
    Appender <|.. ConsoleAppender
    Appender <|.. FileAppender
    Appender <|.. AsyncAppender
    AsyncAppender --> Appender : wraps
    ConsoleAppender --> LogFormatter
    FileAppender --> LogFormatter
    LogFormatter <|.. PlainFormatter
    LogFormatter <|.. JsonFormatter
    LogFormatter <|.. MaskingFormatter
    MaskingFormatter --> LogFormatter : wraps
```

```mermaid
sequenceDiagram
    participant App as Application code
    participant L as Logger
    participant M as LogManager
    participant H1 as Handler (INFO, console)
    participant H2 as Handler (ERROR, async file)
    App->>L: error("payment failed", ex)
    L->>L: isEnabled(ERROR)? (cheap check)
    L->>M: dispatch(LogRecord)
    M->>H1: handle(record)
    H1->>H1: ERROR >= INFO → append to console
    H1->>H2: next.handle(record)
    H2->>H2: ERROR >= ERROR → enqueue to AsyncAppender
```

### Implementation

```java
public enum LogLevel { DEBUG, INFO, WARN, ERROR;
    public boolean atLeast(LogLevel threshold) { return this.ordinal() >= threshold.ordinal(); }
}

/** Immutable: safe to hand across threads (e.g. to an async queue). */
public record LogRecord(Instant time, LogLevel level, String logger, String thread, String message, Throwable error) { }

// ---------- formatter strategy + decorator ----------
public interface LogFormatter { String format(LogRecord r); }

public class PlainFormatter implements LogFormatter {
    @Override public String format(LogRecord r) {
        String base = r.time() + " [" + r.thread() + "] " + r.level() + " " + r.logger() + " - " + r.message();
        return r.error() == null ? base : base + " | " + r.error();
    }
}

public class JsonFormatter implements LogFormatter {
    @Override public String format(LogRecord r) {
        return "{\"ts\":\"" + r.time() + "\",\"level\":\"" + r.level() + "\",\"logger\":\"" + r.logger()
             + "\",\"thread\":\"" + r.thread() + "\",\"msg\":\"" + escape(r.message()) + "\"}";
    }
    private static String escape(String s) { return s.replace("\\", "\\\\").replace("\"", "\\\""); }
}

/** Decorator: redacts secrets from whatever the wrapped formatter produced. */
public class MaskingFormatter implements LogFormatter {
    private static final Pattern SECRET = Pattern.compile("(password|token|secret)=\\S+", Pattern.CASE_INSENSITIVE);
    private final LogFormatter inner;
    public MaskingFormatter(LogFormatter inner) { this.inner = inner; }
    @Override public String format(LogRecord r) { return SECRET.matcher(inner.format(r)).replaceAll("$1=****"); }
}

// ---------- appender strategy + async decorator ----------
public interface Appender extends AutoCloseable {
    void append(LogRecord r);
    @Override default void close() { }
}

public class ConsoleAppender implements Appender {
    private final LogFormatter formatter;
    public ConsoleAppender(LogFormatter f) { this.formatter = f; }
    @Override public void append(LogRecord r) { System.out.println(formatter.format(r)); }   // println is internally synchronized
}

public class FileAppender implements Appender {
    private final LogFormatter formatter;
    private final BufferedWriter writer;
    public FileAppender(Path path, LogFormatter f) throws IOException {
        this.formatter = f;
        this.writer = Files.newBufferedWriter(path, StandardOpenOption.CREATE, StandardOpenOption.APPEND);
    }
    @Override public synchronized void append(LogRecord r) {          // one writer at a time: lines never interleave
        try { writer.write(formatter.format(r)); writer.newLine(); writer.flush(); }
        catch (IOException e) { System.err.println("log write failed: " + e.getMessage()); }   // logging must never throw into the app
    }
    @Override public synchronized void close() { try { writer.close(); } catch (IOException ignored) { } }
}

/** Decorator: makes ANY appender non-blocking. Bounded queue = back-pressure policy is explicit. */
public class AsyncAppender implements Appender {
    private final Appender delegate;
    private final BlockingQueue<LogRecord> queue;
    private final Thread worker;
    private final AtomicLong dropped = new AtomicLong();
    private volatile boolean running = true;

    public AsyncAppender(Appender delegate, int capacity) {
        this.delegate = delegate;
        this.queue = new ArrayBlockingQueue<>(capacity);
        this.worker = new Thread(this::drain, "log-async-writer");
        this.worker.setDaemon(true);
        this.worker.start();
    }

    @Override public void append(LogRecord r) {
        if (!queue.offer(r)) {                                         // full: drop (alternatives: block, drop oldest)
            if (r.level() == LogLevel.ERROR) { try { queue.put(r); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
            else dropped.incrementAndGet();                            // never block the app for DEBUG/INFO
        }
    }

    private void drain() {
        try {
            while (running || !queue.isEmpty()) {
                LogRecord r = queue.poll(100, TimeUnit.MILLISECONDS);
                if (r != null) delegate.append(r);
            }
        } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }

    @Override public void close() {
        running = false;
        try { worker.join(5000); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        delegate.close();
    }
    public long droppedCount() { return dropped.get(); }
}

// ---------- chain of responsibility ----------
public class LogHandler {
    private final LogLevel threshold;
    private final List<Appender> appenders;
    private LogHandler next;                                           // wired once, before publishing the chain

    public LogHandler(LogLevel threshold, Appender... appenders) {
        this.threshold = threshold; this.appenders = List.of(appenders);
    }
    public LogHandler setNext(LogHandler next) { this.next = next; return next; }

    public void handle(LogRecord r) {
        if (r.level().atLeast(threshold)) {
            for (Appender a : appenders) {
                try { a.append(r); } catch (RuntimeException e) { /* one failing appender must not break others */ }
            }
        }
        if (next != null) next.handle(r);                              // all handlers participate (not stop-at-first)
    }
}

// ---------- logger + singleton manager ----------
public class Logger {
    private final String name;
    private final LogManager manager;
    private final LogLevel minLevel;
    Logger(String name, LogManager manager, LogLevel minLevel) { this.name = name; this.manager = manager; this.minLevel = minLevel; }

    public boolean isEnabled(LogLevel l) { return l.atLeast(minLevel); }          // fast-path: no allocation when disabled

    public void debug(String m)               { log(LogLevel.DEBUG, m, null); }
    public void info(String m)                { log(LogLevel.INFO, m, null); }
    public void warn(String m)                { log(LogLevel.WARN, m, null); }
    public void error(String m, Throwable t)  { log(LogLevel.ERROR, m, t); }

    private void log(LogLevel level, String msg, Throwable t) {
        if (!isEnabled(level)) return;
        manager.dispatch(new LogRecord(Instant.now(), level, name, Thread.currentThread().getName(), msg, t));
    }
}

/** Enum singleton: one global config, reflection/serialization safe. */
public enum LogManager {
    INSTANCE;

    private volatile LogHandler chain;                                 // immutable once built; replaced atomically
    private volatile LogLevel globalMin = LogLevel.INFO;
    private final ConcurrentHashMap<String, Logger> loggers = new ConcurrentHashMap<>();

    public void configure(LogLevel globalMin, LogHandler head) {
        this.chain = head;                                             // volatile write: readers see a fully built chain
        this.globalMin = globalMin;
        loggers.clear();                                               // loggers recreated with new threshold
    }
    public Logger getLogger(String name) { return loggers.computeIfAbsent(name, n -> new Logger(n, this, globalMin)); }

    void dispatch(LogRecord r) {
        LogHandler head = chain;                                       // read once into a local
        if (head != null) head.handle(r);
    }
}
```

**Usage**
```java
Appender console = new ConsoleAppender(new MaskingFormatter(new PlainFormatter()));       // decorator stack
Appender file    = new AsyncAppender(new FileAppender(Path.of("app.log"), new JsonFormatter()), 10_000);

LogHandler infoHandler  = new LogHandler(LogLevel.INFO, console);
LogHandler errorHandler = new LogHandler(LogLevel.ERROR, file);
infoHandler.setNext(errorHandler);                                                          // build the chain
LogManager.INSTANCE.configure(LogLevel.DEBUG, infoHandler);

Logger log = LogManager.INSTANCE.getLogger("PaymentService");
log.info("charging card, token=abc123");        // console shows token=****
log.error("charge failed", new IllegalStateException("gateway down"));   // console + async file
```

**Walkthrough**
1. **Record is immutable** (`record`), so the async queue can hold it safely.
2. **Disabled-level fast path:** `isEnabled` avoids even building the `LogRecord`. This is why real frameworks expose `isDebugEnabled()`.
3. **Chain is built before publishing** and swapped via a `volatile` write; request threads read it once into a local. No locks on the hot path.
4. **Failure isolation:** logging must **never** throw into business code; appender exceptions are caught.
5. **AsyncAppender policy is explicit and bounded:** non-errors are dropped (counted) under pressure; errors block briefly. Say this trade-off out loud (**durability vs latency**).
6. Decorators compose freely: `new MaskingFormatter(new JsonFormatter())`; `new AsyncAppender(new FileAppender(...))`.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> A real project should use SLF4J + Logback/Log4j2. In an interview, implement the **core** (levels, appender, formatter, one chain) before extras (rolling files, MDC, structured fields). The enum singleton is justified by "one global configuration"; still keep `LogManager` swappable in tests via a package-private constructor if you can.

### FAANG Interview POV
- **Follow-ups:**
  - *"Rolling files by size/date."* → `RollingFileAppender` strategy (still an `Appender`).
  - *"Per-package log levels (`com.pay` DEBUG, others INFO)."* → Logger hierarchy with inherited thresholds (a tree: Composite-like).
  - *"Add request id to every line."* → `ThreadLocal` MDC read in `Logger.log` (and remember to `remove()` in pooled threads).
  - *"Logging is slowing the app."* → AsyncAppender, batching, disabled-level fast path, avoid string concatenation (supplier/lambda messages).
  - *"JVM shuts down; are logs lost?"* → shutdown hook calling `close()`, which drains the queue.
- **Traps:** Interleaved lines from multiple threads (need a lock or single writer); unbounded queue → OOM; logging an exception inside the logger's own failure path (infinite recursion).

---

## 9.4 Design a Thread-Safe LRU / LFU Cache

### Requirements
```
F1  get(key), put(key, value) in O(1) average time.  F2  Fixed capacity
F3  Evict by policy when full: LRU (least recently used) now, LFU (least frequently used) later
F4  Policy must be swappable without changing the cache API
N1  Thread-safe with good throughput under concurrent reads/writes
```

### Design: Cache Storage + Pluggable Eviction Policy

```mermaid
classDiagram
    class Cache~K,V~ {
        <<interface>>
        +get(K key) Optional~V~
        +put(K key, V value) void
        +size() int
    }
    class EvictionPolicy~K~ {
        <<interface>>
        +onAccess(K key) void
        +onInsert(K key) void
        +onRemove(K key) void
        +evictCandidate() K
    }
    class BoundedCache~K,V~ {
        -int capacity
        -Map~K,V~ store
        -EvictionPolicy~K~ policy
        -ReentrantLock lock
    }
    class ShardedCache~K,V~ {
        -List~Cache~K,V~~ shards
    }
    class LruPolicy~K~
    class LfuPolicy~K~
    Cache <|.. BoundedCache
    Cache <|.. ShardedCache
    BoundedCache --> EvictionPolicy
    ShardedCache o-- Cache : N shards
    EvictionPolicy <|.. LruPolicy
    EvictionPolicy <|.. LfuPolicy
```

> [!tip] Interview Gold: split concerns
> **`BoundedCache`** knows *capacity + storage + locking*. **`EvictionPolicy`** knows *ordering only* and holds **no values**. This is the [[Strategy Pattern]] and it makes LRU → LFU a one-line change.

### LRU Policy: HashMap + Doubly Linked List (the classic)

```java
public interface EvictionPolicy<K> {
    void onInsert(K key);
    void onAccess(K key);
    void onRemove(K key);
    K evictCandidate();                 // the key that should go next, or null if empty
}

public class LruPolicy<K> implements EvictionPolicy<K> {
    private static final class Node<K> { K key; Node<K> prev, next; Node(K k) { key = k; } }

    private final Map<K, Node<K>> nodes = new HashMap<>();
    private final Node<K> head = new Node<>(null), tail = new Node<>(null);   // sentinels: no null checks at ends

    public LruPolicy() { head.next = tail; tail.prev = head; }

    @Override public void onInsert(K key) { Node<K> n = new Node<>(key); nodes.put(key, n); addFirst(n); }
    @Override public void onAccess(K key) { Node<K> n = nodes.get(key); if (n != null) { unlink(n); addFirst(n); } }
    @Override public void onRemove(K key) { Node<K> n = nodes.remove(key); if (n != null) unlink(n); }
    @Override public K evictCandidate()   { return tail.prev == head ? null : tail.prev.key; }   // least recently used

    private void addFirst(Node<K> n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }
    private void unlink(Node<K> n)   { n.prev.next = n.next; n.next.prev = n.prev; }
}
```

### LFU Policy: O(1) with Frequency Buckets

```java
public class LfuPolicy<K> implements EvictionPolicy<K> {
    private final Map<K, Integer> freq = new HashMap<>();
    private final Map<Integer, LinkedHashSet<K>> buckets = new HashMap<>();   // freq -> keys in insertion order (LRU tie-break)
    private int minFreq = 0;

    @Override public void onInsert(K key) {
        freq.put(key, 1);
        buckets.computeIfAbsent(1, f -> new LinkedHashSet<>()).add(key);
        minFreq = 1;                                                           // a new key always has the lowest frequency
    }

    @Override public void onAccess(K key) {
        Integer f = freq.get(key);
        if (f == null) return;
        LinkedHashSet<K> set = buckets.get(f);
        set.remove(key);
        if (set.isEmpty()) { buckets.remove(f); if (minFreq == f) minFreq = f + 1; }
        freq.put(key, f + 1);
        buckets.computeIfAbsent(f + 1, x -> new LinkedHashSet<>()).add(key);
    }

    @Override public void onRemove(K key) {
        Integer f = freq.remove(key);
        if (f == null) return;
        LinkedHashSet<K> set = buckets.get(f);
        set.remove(key);
        if (set.isEmpty()) buckets.remove(f);
    }

    @Override public K evictCandidate() {
        LinkedHashSet<K> set = buckets.get(minFreq);
        return (set == null || set.isEmpty()) ? null : set.iterator().next();  // lowest freq, oldest within it
    }
}
```

### The Cache: Correct Locking

```java
public interface Cache<K, V> {
    Optional<V> get(K key);
    void put(K key, V value);
    int size();
}

public class BoundedCache<K, V> implements Cache<K, V> {
    private final int capacity;
    private final Map<K, V> store = new HashMap<>();
    private final EvictionPolicy<K> policy;
    private final ReentrantLock lock = new ReentrantLock();

    public BoundedCache(int capacity, EvictionPolicy<K> policy) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be positive");
        this.capacity = capacity; this.policy = policy;
    }

    @Override public Optional<V> get(K key) {
        lock.lock();                                    // get() MUTATES recency/frequency => it is a write
        try {
            V v = store.get(key);
            if (v == null) return Optional.empty();
            policy.onAccess(key);
            return Optional.of(v);
        } finally { lock.unlock(); }
    }

    @Override public void put(K key, V value) {
        Objects.requireNonNull(key); Objects.requireNonNull(value);
        lock.lock();
        try {
            if (store.containsKey(key)) {               // update existing: no eviction needed
                store.put(key, value);
                policy.onAccess(key);
                return;
            }
            if (store.size() >= capacity) {
                K victim = policy.evictCandidate();
                store.remove(victim);
                policy.onRemove(victim);
            }
            store.put(key, value);
            policy.onInsert(key);
        } finally { lock.unlock(); }
    }

    @Override public int size() { lock.lock(); try { return store.size(); } finally { lock.unlock(); } }
}
```

**Walkthrough**
1. **Sentinel head/tail** nodes remove every `if (node == null)` branch from linked-list surgery.
2. `get` and `put` are both O(1): HashMap lookup + constant pointer changes.
3. **The key insight:** in LRU/LFU a *read changes internal order*, so a `ReadWriteLock`'s **read lock would be wrong** (many threads mutating the list concurrently). Use an exclusive lock.
4. **Check-then-act on capacity** (`size >= capacity` then insert) is inside one critical section, so the cache never exceeds capacity.
5. `Optional` return avoids ambiguity between "absent" and "null value" (nulls are rejected on `put`).

### Scaling Throughput: Lock Striping (Sharding)

One global lock serializes all threads. Partition keys into **N independent shards**, each with its own lock, policy and capacity share:

```java
public class ShardedCache<K, V> implements Cache<K, V> {
    private final List<Cache<K, V>> shards;

    public ShardedCache(int shardCount, int totalCapacity, Supplier<EvictionPolicy<K>> policyFactory) {
        int perShard = Math.max(1, totalCapacity / shardCount);
        this.shards = IntStream.range(0, shardCount)
                .mapToObj(i -> (Cache<K, V>) new BoundedCache<K, V>(perShard, policyFactory.get()))
                .toList();
    }
    private Cache<K, V> shardFor(K key) { return shards.get(Math.floorMod(key.hashCode(), shards.size())); }

    @Override public Optional<V> get(K key)  { return shardFor(key).get(key); }
    @Override public void put(K key, V value){ shardFor(key).put(key, value); }
    @Override public int size()              { return shards.stream().mapToInt(Cache::size).sum(); }
}

// Usage
Cache<String, String> lru = new BoundedCache<>(1000, new LruPolicy<>());
Cache<String, String> fast = new ShardedCache<>(16, 16_000, LruPolicy::new);
```

> [!info] Trade-off of sharding
> Throughput scales roughly with shard count, but **eviction becomes approximate**: you evict the LRU *within a shard*, not globally. That is acceptable for caches and is exactly what production systems accept. Say it.

### Read-Heavy Alternatives (when a `ReadWriteLock` or `ConcurrentHashMap` does fit)

| Situation | Approach |
|---|---|
| **FIFO or TTL** eviction (reads do **not** reorder) | `ConcurrentHashMap` + `ReadWriteLock` only for the eviction pass; reads are lock-free |
| **Approximate LRU, very read-heavy** | `ConcurrentHashMap<K, Entry>` where `Entry.lastAccess` is a `volatile long`/`AtomicLong`; eviction **samples** a few random entries and removes the oldest (Redis-style) |
| **Production** | Use **Caffeine**: it records reads in lock-free ring buffers and applies policy updates **asynchronously in batches**, so `get()` never contends on the policy |

```java
// Per-key atomic load (avoid thundering herd on a miss) using ConcurrentHashMap
V v = map.computeIfAbsent(key, k -> loader.load(k));   // exactly one caller loads per key
```

### Trade-offs & Over-Engineering Warnings
> [!warning] Over-Engineering
> - Do not build both LRU and LFU unless asked: write the `EvictionPolicy` interface, implement LRU, and **describe** LFU. Implement it if time allows.
> - TTL, write-through, loaders, metrics: add only on request; mention hooks.
> - `LinkedHashMap(accessOrder=true)` + `removeEldestEntry` is a legitimate 10-line LRU in real code. **In an interview, implement the linked list yourself**, then mention the shortcut.

### FAANG Interview POV
- **Follow-ups:**
  - *"Add TTL per entry."* → Entry holds `expiresAt`; lazy expiry on `get` plus periodic sweep (`ScheduledExecutorService`); `DelayQueue` for precise expiry.
  - *"Add cache-aside loader with 1,000 threads missing on the same key."* → per-key in-flight futures (`ConcurrentHashMap<K, CompletableFuture<V>>`) so one load serves all waiters (single-flight).
  - *"Why not `ReadWriteLock`?"* → because `get()` writes recency. (This is the signature question: answer crisply.)
  - *"Distributed cache?"* → Consistent hashing across nodes (HLD), local L1 + remote L2, invalidation.
  - *"Memory-bounded (bytes) instead of count-bounded?"* → `weigh(value)` function; evict until under budget (loop in `put`).
- **Traps:** Updating an existing key but forgetting `onAccess`; evicting before checking whether the key already exists (evicts an unrelated item for a plain update); `hashCode()` negative → use `Math.floorMod`; `null` values making `get == null` ambiguous.

---

## 📌 Chapter 9 Cheat Sheet

| Study | Key idea to remember | Signature trap |
|---|---|---|
| Parking Lot | Strategy proposes, **CAS claims**; per-plate `computeIfAbsent`; `Ticket.tryClose` once | Check-then-act on spot availability |
| Vending Machine | State classes own behavior **and** next state; serialize events | Stranding the machine in a transient state |
| Logging Framework | Chain + Strategy + Decorator; immutable record; async with explicit drop policy | Blocking callers, interleaved lines, unbounded queue |
| LRU/LFU Cache | Policy separated from storage; reads mutate order; shard to scale | `ReadWriteLock` read-lock on a mutating `get` |

## 🧪 Self-Test
1. In the Parking Lot, a spot is claimed but `new Ticket(...)` throws. How do you avoid leaking the spot?
2. Add `RESERVED` spots with a 10-minute hold. What replaces `AtomicReference<Vehicle>`?
3. Vending Machine: implement the 60-second inactivity refund safely from a timer thread.
4. Logging: add per-logger-name thresholds (`com.pay.*` = DEBUG). What structure do you use?
5. Implement `LinkedHashMap`-based LRU in 8 lines and list two reasons an interviewer may still want the manual version.
6. Make the LRU cache single-flight for loads on a miss.

---

---

# Chapter 10 - Classic LLD Case Studies: Complex and Concurrency-Heavy Systems

> [!abstract] What Changes in This Chapter
> The Chapter 9 systems had one hot object each. These four have **contended shared resources, time, and multi-entity invariants**: seats that expire, balances that must sum to zero, elevators that move on their own, and counters under hostile load. Every design below states its **invariant first**, then picks the cheapest mechanism that protects it.

> [!info] Study map
> | Study | Invariant | Mechanism | Patterns |
> |---|---|---|---|
> | [[BookMyShow]] | A seat has at most one owner | Per-seat CAS on an immutable state + lazy expiry | State, Strategy, compensation |
> | [[Splitwise]] | Sum of all net balances = 0 | One lock per ledger, integer cents | Strategy (splits), greedy settle |
> | [[Elevator System]] | Each elevator has one driver of its state | Per-elevator lock + tick loop | Strategy (dispatch), State |
> | [[Rate Limiter]] | Never exceed N per window per key | Per-key lock or CAS on immutable state | Strategy (algorithms), Factory |

---

## 10.1 Design a Movie Ticket Booking System (BookMyShow)

### Requirements
```
F1  Search shows; each show = movie + screen + start time, with its own seat map
F2  User selects seats; system HOLDS them for a limited time (e.g. 5 min) while the user pays
F3  Payment success → seats become BOOKED, booking created.  Failure/timeout → seats released
F4  Multi-seat selection is ALL-OR-NOTHING
F5  Seat price varies by seat type (and later: surge / weekend)
N1  Never double-book a seat, under heavy concurrent contention for popular shows
N2  Holds expire automatically even if the user disappears
OUT: UI, seat-map rendering, real payment, theatre admin
```

### The Core Insight: Seat Lifecycle

> [!tip] Interview Gold
> The **hard part** is not CRUD; it is the **temporary lock with a timeout**. State it first: *"A seat is not boolean `booked`; it is a 3-state machine with an expiry, and the double-booking invariant lives on that state."*

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> LOCKED : hold by user U with expiry
    LOCKED --> LOCKED : same user re-holds (extends TTL)
    LOCKED --> AVAILABLE : user releases or hold expired
    LOCKED --> BOOKED : confirm by the SAME user before expiry
    BOOKED --> AVAILABLE : booking cancelled (optional)
    BOOKED --> [*]
```

### Relationships

```mermaid
classDiagram
    direction LR
    class Movie {
        -String id
        -String title
        -int durationMin
    }
    class Theatre {
        -String id
        -String name
        -String city
    }
    class Screen {
        -String id
        -List~Seat~ seats
    }
    class Seat {
        -String id
        -SeatType type
    }
    class Show {
        -String id
        -Movie movie
        -Screen screen
        -Instant startTime
        -Map~String,ShowSeat~ seats
    }
    class ShowSeat {
        -Seat seat
        -AtomicReference~SeatState~ state
        +tryHold(String user, Instant now, Duration ttl) boolean
        +confirm(String user, Instant now) boolean
        +release(String user) void
    }
    class SeatState {
        <<record>>
        +SeatStatus status
        +String holder
        +Instant expiresAt
    }
    class BookingService {
        -ShowCatalog catalog
        -PricingStrategy pricing
        -PaymentGateway gateway
        -Clock clock
        +hold(String showId, String user, Set~String~ seatIds) Hold
        +confirm(String holdId, String user, String paymentToken) Booking
        +release(String holdId, String user) void
    }
    class Hold {
        -String id
        -String showId
        -String user
        -List~String~ seatIds
        -Instant expiresAt
        -AtomicBoolean consumed
    }
    class Booking {
        -String id
        -String showId
        -String user
        -List~String~ seatIds
        -Money total
    }
    class PricingStrategy {
        <<interface>>
        +price(Show s, Seat seat) Money
    }
    class PaymentGateway {
        <<interface>>
        +charge(Money m, String token) PaymentResult
        +refund(String txnId) void
    }
    Theatre "1" *-- "1..*" Screen
    Screen "1" *-- "1..*" Seat
    Show "*" --> "1" Movie
    Show "*" --> "1" Screen
    Show "1" *-- "*" ShowSeat
    ShowSeat --> Seat
    ShowSeat --> SeatState
    BookingService ..> Hold : creates
    BookingService ..> Booking : creates
    BookingService --> PricingStrategy
    BookingService --> PaymentGateway
```

> [!info] Why `Seat` vs `ShowSeat`
> A physical `Seat` is the same for every show; its **availability is per show**. Mixing them (a `booked` flag on `Seat`) is the classic modeling bug: it makes a seat booked for *every* showtime.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as BookingService
    participant SS as ShowSeat (per seat, CAS)
    participant P as PaymentGateway
    U->>S: hold(show, [A1, A2])
    S->>SS: A1.tryHold(user, now, ttl)
    SS-->>S: true
    S->>SS: A2.tryHold(user, now, ttl)
    SS-->>S: true
    S-->>U: Hold(id, expiresAt)
    U->>S: confirm(holdId, paymentToken)
    S->>P: charge(total, token)  (no locks held)
    P-->>S: success
    S->>SS: A1.confirm(user), A2.confirm(user)
    S-->>U: Booking
    Note over S,SS: if any confirm fails (hold expired and seat taken) → refund + roll back
```

### Implementation

```java
public enum SeatType { REGULAR, PREMIUM, RECLINER }
public enum SeatStatus { AVAILABLE, LOCKED, BOOKED }

public record Seat(String id, SeatType type) { }

/** Immutable state: every transition is one atomic CAS from an old record to a new record. */
public record SeatState(SeatStatus status, String holder, Instant expiresAt) {
    static final SeatState AVAILABLE = new SeatState(SeatStatus.AVAILABLE, null, null);
}

public class ShowSeat {
    private final Seat seat;
    private final AtomicReference<SeatState> state = new AtomicReference<>(SeatState.AVAILABLE);

    public ShowSeat(Seat seat) { this.seat = seat; }
    public Seat seat() { return seat; }
    public String id() { return seat.id(); }
    public SeatState snapshot() { return state.get(); }

    /** Hold succeeds if the seat is free, its previous hold has expired, or the caller already owns the hold. */
    public boolean tryHold(String user, Instant now, Duration ttl) {
        while (true) {
            SeatState cur = state.get();
            boolean expired  = cur.status() == SeatStatus.LOCKED && !cur.expiresAt().isAfter(now);
            boolean free     = cur.status() == SeatStatus.AVAILABLE || expired;
            boolean mine     = cur.status() == SeatStatus.LOCKED && !expired && cur.holder().equals(user);
            if (!free && !mine) return false;                                   // BOOKED, or held live by someone else
            SeatState next = new SeatState(SeatStatus.LOCKED, user, now.plus(ttl));
            if (state.compareAndSet(cur, next)) return true;                    // lost the race? loop and re-evaluate
        }
    }

    /** LOCKED(by user, not expired) -> BOOKED. */
    public boolean confirm(String user, Instant now) {
        while (true) {
            SeatState cur = state.get();
            boolean validHold = cur.status() == SeatStatus.LOCKED
                    && cur.holder().equals(user) && cur.expiresAt().isAfter(now);
            if (!validHold) return false;
            if (state.compareAndSet(cur, new SeatState(SeatStatus.BOOKED, user, null))) return true;
        }
    }

    /** Release only if the caller still owns a LOCK (never touches BOOKED, never steals another user's hold). */
    public void release(String user) {
        while (true) {
            SeatState cur = state.get();
            if (cur.status() != SeatStatus.LOCKED || !cur.holder().equals(user)) return;
            if (state.compareAndSet(cur, SeatState.AVAILABLE)) return;
        }
    }

    /** Compensation path: undo a BOOKED we just made (payment refund flow). */
    void revertBooked(String user) {
        SeatState cur = state.get();
        if (cur.status() == SeatStatus.BOOKED && user.equals(cur.holder())) state.compareAndSet(cur, SeatState.AVAILABLE);
    }
}

public class Show {
    private final String id;
    private final Movie movie;
    private final Instant startTime;
    private final Map<String, ShowSeat> seats;                                  // fixed at creation: immutable map

    public Show(String id, Movie movie, Instant startTime, Collection<Seat> seatLayout) {
        this.id = id; this.movie = movie; this.startTime = startTime;
        this.seats = seatLayout.stream().collect(Collectors.toUnmodifiableMap(Seat::id, ShowSeat::new));
    }
    public String id() { return id; }
    public Instant startTime() { return startTime; }

    /** Sorted by id: deterministic order, reduces livelock between overlapping multi-seat requests. */
    public List<ShowSeat> resolve(Collection<String> seatIds) {
        return seatIds.stream().distinct().sorted().map(sid -> {
            ShowSeat s = seats.get(sid);
            if (s == null) throw new IllegalArgumentException("Unknown seat " + sid);
            return s;
        }).toList();
    }
    public long availableCount(Instant now) {
        return seats.values().stream().filter(s -> {
            SeatState st = s.snapshot();
            return st.status() == SeatStatus.AVAILABLE || (st.status() == SeatStatus.LOCKED && !st.expiresAt().isAfter(now));
        }).count();
    }
}

// Money (from Chapter 9) gains two helpers used below:
//   public static final Money ZERO = new Money(BigDecimal.ZERO, "INR");
//   public Money add(Money o) { return new Money(amount.add(o.amount), currency); }

public interface PricingStrategy { Money price(Show show, Seat seat); }

public class SeatTypePricing implements PricingStrategy {
    private final Map<SeatType, Money> table;
    public SeatTypePricing(Map<SeatType, Money> table) { this.table = Map.copyOf(table); }
    @Override public Money price(Show show, Seat seat) { return table.get(seat.type()); }
}

public interface PaymentGateway {
    PaymentResult charge(Money amount, String token);
    void refund(String transactionId);
}
public record PaymentResult(boolean success, String transactionId) { }

public class Hold {
    private final String id, showId, user;
    private final List<String> seatIds;
    private final Instant expiresAt;
    private final Money total;
    private final AtomicBoolean consumed = new AtomicBoolean(false);            // confirm/release at most once

    public Hold(String id, String showId, String user, List<String> seatIds, Instant expiresAt, Money total) {
        this.id = id; this.showId = showId; this.user = user; this.seatIds = List.copyOf(seatIds);
        this.expiresAt = expiresAt; this.total = total;
    }
    boolean consume() { return consumed.compareAndSet(false, true); }
    public String id() { return id; } public String showId() { return showId; } public String user() { return user; }
    public List<String> seatIds() { return seatIds; } public Instant expiresAt() { return expiresAt; } public Money total() { return total; }
}

public record Booking(String id, String showId, String user, List<String> seatIds, Money total) { }

public class SeatUnavailableException extends RuntimeException { public SeatUnavailableException(String m) { super(m); } }
public class HoldExpiredException extends RuntimeException { public HoldExpiredException(String m) { super(m); } }

public class BookingService {
    private static final int MAX_SEATS_PER_BOOKING = 6;
    private static final Duration HOLD_TTL = Duration.ofMinutes(5);

    private final Map<String, Show> shows;
    private final PricingStrategy pricing;
    private final PaymentGateway gateway;
    private final Clock clock;
    private final ConcurrentHashMap<String, Hold> holds = new ConcurrentHashMap<>();

    public BookingService(Map<String, Show> shows, PricingStrategy pricing, PaymentGateway gateway, Clock clock) {
        this.shows = Map.copyOf(shows); this.pricing = pricing; this.gateway = gateway; this.clock = clock;
    }

    /** ALL-OR-NOTHING hold. CAS never blocks, so there is no deadlock; failure rolls back what we took. */
    public Hold hold(String showId, String user, Set<String> seatIds) {
        if (seatIds.isEmpty() || seatIds.size() > MAX_SEATS_PER_BOOKING) throw new IllegalArgumentException("1.." + MAX_SEATS_PER_BOOKING + " seats");
        Show show = requireShow(showId);
        List<ShowSeat> seats = show.resolve(seatIds);
        Instant now = clock.instant();

        List<ShowSeat> acquired = new ArrayList<>();
        for (ShowSeat s : seats) {
            if (s.tryHold(user, now, HOLD_TTL)) acquired.add(s);
            else {
                acquired.forEach(a -> a.release(user));                         // roll back partial acquisition
                throw new SeatUnavailableException("Seat " + s.id() + " is not available");
            }
        }
        Money total = seats.stream().map(s -> pricing.price(show, s.seat())).reduce(Money.ZERO, Money::add);
        Hold hold = new Hold(UUID.randomUUID().toString(), showId, user, seats.stream().map(ShowSeat::id).toList(), now.plus(HOLD_TTL), total);
        holds.put(hold.id(), hold);
        return hold;
    }

    public Booking confirm(String holdId, String user, String paymentToken) {
        Hold hold = holds.get(holdId);
        if (hold == null || !hold.user().equals(user)) throw new IllegalArgumentException("Unknown hold");
        if (!clock.instant().isBefore(hold.expiresAt())) throw new HoldExpiredException("Hold expired");
        if (!hold.consume()) throw new IllegalStateException("Hold already used");   // idempotency / double-click guard

        PaymentResult pay = gateway.charge(hold.total(), paymentToken);              // external call: NO locks held
        Show show = requireShow(hold.showId());
        List<ShowSeat> seats = show.resolve(hold.seatIds());

        if (!pay.success()) {
            seats.forEach(s -> s.release(user));
            holds.remove(holdId);
            throw new IllegalStateException("Payment failed");
        }

        List<ShowSeat> confirmed = new ArrayList<>();
        Instant now = clock.instant();
        for (ShowSeat s : seats) {
            if (s.confirm(user, now)) confirmed.add(s);
            else {                                                                   // hold expired during payment AND someone grabbed it
                confirmed.forEach(c -> c.revertBooked(user));
                gateway.refund(pay.transactionId());                                // compensation
                holds.remove(holdId);
                throw new HoldExpiredException("Seat lost during payment; refunded");
            }
        }
        holds.remove(holdId);
        return new Booking(UUID.randomUUID().toString(), hold.showId(), user, hold.seatIds(), hold.total());
    }

    public void release(String holdId, String user) {
        Hold hold = holds.get(holdId);
        if (hold == null || !hold.user().equals(user) || !hold.consume()) return;
        requireShow(hold.showId()).resolve(hold.seatIds()).forEach(s -> s.release(user));
        holds.remove(holdId);
    }

    private Show requireShow(String id) {
        Show s = shows.get(id);
        if (s == null) throw new IllegalArgumentException("Unknown show " + id);
        return s;
    }
}
```

**Walkthrough**
1. **State is one immutable record in one `AtomicReference`** → every transition is a single CAS. No lock objects, no lock ordering, no deadlock. A `ShowSeat` is the unit of contention, so users picking *different* seats never interfere.
2. **Lazy expiry:** an expired `LOCKED` state is *treated as free* by `tryHold` using an injected clock. No timer is needed for **correctness** (timers drift, threads die). A background sweeper is only a **memory/metrics optimization**.
3. **All-or-nothing multi-seat hold:** acquire sequentially in sorted order; on the first failure, `release` what was acquired. Intermediate partial holds are briefly visible but never produce an *invalid* final state.
4. **Payment outside any lock:** a slow gateway (seconds) must not block the seat. The 5-minute TTL covers it; the **post-payment `confirm` re-validates**; if the hold expired and another user took the seat, **compensate (refund)**.
5. **`Hold.consume()`** makes confirm/release idempotent (a double-click or retried request cannot double-charge).

### Alternative: Per-Show Lock (simpler, lower throughput)
```java
// One ReentrantLock per show; hold() checks ALL seats then marks ALL under the lock.
// Pros: trivially all-or-nothing, easy to reason about.  Cons: every user of a popular show serializes.
```
> [!tip] Interview Gold
> Offer the **per-show lock first** if short on time (obviously correct), then say: *"for a blockbuster opening, I'd move to per-seat CAS to remove the show-level bottleneck."* Showing both and the trade-off is the senior signal.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Do not model `Theatre → Screen → Seat` CRUD, user accounts, cities, and search indexes unless asked. They are boring and eat your time. Mention them; implement **hold → pay → confirm**.

> [!quote] HLD Connection
> In-process CAS protects **one JVM**. In a real fleet, seat state lives in a DB/Redis: `UPDATE seats SET status='LOCKED', holder=?, expires_at=? WHERE id=? AND (status='AVAILABLE' OR expires_at < now())` returns affected-rows = your CAS. Redis `SET key NX EX` is the TTL lock. The **same state machine and compensation logic** carry over.

### FAANG Interview POV
- **Follow-ups:**
  - *"User A holds seats, closes the tab."* → Lazy expiry handles it; optional sweeper frees counts.
  - *"Payment is slow/unknown (timeout)."* → Hold TTL must exceed the payment timeout; use idempotency keys with the gateway; reconcile "unknown" outcomes asynchronously.
  - *"Show a live seat map to 100k users."* → Read-only snapshots/CDN with short caching; mutations through the service. Eventual consistency for display, strong for booking.
  - *"Dynamic/surge pricing."* → New `PricingStrategy` (decorator over base price) using remaining-seat ratio.
  - *"Cancel with partial refund."* → `Booking` state machine (`CONFIRMED → CANCELLED`), `RefundPolicy` strategy by time-to-show.
  - *"Bots hoarding seats."* → Per-user hold limit, rate limiter (10.4), captcha.
- **Traps:** Boolean `booked` on `Seat`; check-then-act (`isAvailable()` then `book()`); holding a lock across the payment call; no compensation when payment succeeds but the seat is lost; refunding twice.

---

## 10.2 Design an Expense Sharing App (Splitwise)

### Requirements
```
F1  Users add expenses paid by one user and shared among participants
F2  Split types: EQUAL, EXACT (amounts), PERCENTAGE
F3  Track who owes whom (balance sheet); show a user's balances
F4  Settle up (record a payment between two users)
F5  Simplify debts: minimize the number of transfers needed to settle a group
N1  Money must be exact (no floating-point error); concurrent expense additions stay consistent
OUT: UI, currencies conversion, recurring expenses, auth
```

### Modeling Decisions

> [!tip] Interview Gold: Three decisions to announce
> 1. **Money as `long` cents** (or `BigDecimal` with explicit rounding). Rounding is the hidden trap: ₹100 split 3 ways is 33.33 + 33.33 + 33.34, and the **sum must equal the total exactly**.
> 2. **Split is a Strategy** that returns concrete per-user amounts. Once computed, an `Expense` just stores `List<Split>` (the strategy is not needed again).
> 3. **Core invariant:** across all users, `sum(net balances) == 0` (every rupee owed is owed *to* someone). It is the property you test and the reason balance updates must be atomic.

```mermaid
classDiagram
    direction LR
    class User {
        <<record>>
        +String id
        +String name
    }
    class Expense {
        -String id
        -String paidBy
        -long totalCents
        -List~Split~ splits
        -String description
        -Instant createdAt
    }
    class Split {
        <<record>>
        +String userId
        +long cents
    }
    class SplitStrategy {
        <<interface>>
        +compute(long totalCents) List~Split~
    }
    class EqualSplit {
        -List~String~ participants
    }
    class ExactSplit {
        -Map~String,Long~ amounts
    }
    class PercentSplit {
        -Map~String,BigDecimal~ percents
    }
    class ExpenseService {
        -Ledger ledger
        +addExpense(String paidBy, long total, SplitStrategy s, String desc) Expense
        +settle(String from, String to, long cents) void
    }
    class Ledger {
        -Map~String,Map~String,Long~~ owes
        +record(Expense e) void
        +settle(String from, String to, long cents) void
        +balancesOf(String user) Map~String,Long~
        +simplify() List~Transfer~
    }
    class Transfer {
        <<record>>
        +String from
        +String to
        +long cents
    }
    SplitStrategy <|.. EqualSplit
    SplitStrategy <|.. ExactSplit
    SplitStrategy <|.. PercentSplit
    ExpenseService --> Ledger
    ExpenseService ..> SplitStrategy
    Expense "1" *-- "1..*" Split
    Ledger ..> Transfer : simplify
```

### Implementation: Split Strategies (with exact rounding)

```java
public record Split(String userId, long cents) { }

public interface SplitStrategy {
    /** Returns splits whose cents sum EXACTLY to totalCents, or throws. */
    List<Split> compute(long totalCents);
}

public class EqualSplit implements SplitStrategy {
    private final List<String> participants;
    public EqualSplit(List<String> participants) {
        if (participants.isEmpty()) throw new IllegalArgumentException("no participants");
        this.participants = List.copyOf(participants);
    }
    @Override public List<Split> compute(long total) {
        int n = participants.size();
        long base = total / n;
        long remainder = total % n;                                     // distribute leftover cents, one each
        List<Split> out = new ArrayList<>(n);
        for (int i = 0; i < n; i++) out.add(new Split(participants.get(i), base + (i < remainder ? 1 : 0)));
        return out;                                                     // 10000 / 3 -> 3334, 3333, 3333 (sums to 10000)
    }
}

public class ExactSplit implements SplitStrategy {
    private final Map<String, Long> amounts;
    public ExactSplit(Map<String, Long> amounts) { this.amounts = new LinkedHashMap<>(amounts); }
    @Override public List<Split> compute(long total) {
        long sum = amounts.values().stream().mapToLong(Long::longValue).sum();
        if (sum != total) throw new IllegalArgumentException("Exact amounts sum " + sum + " != total " + total);
        return amounts.entrySet().stream().map(e -> new Split(e.getKey(), e.getValue())).toList();
    }
}

public class PercentSplit implements SplitStrategy {
    private final Map<String, BigDecimal> percents;
    public PercentSplit(Map<String, BigDecimal> percents) { this.percents = new LinkedHashMap<>(percents); }
    @Override public List<Split> compute(long total) {
        BigDecimal sum = percents.values().stream().reduce(BigDecimal.ZERO, BigDecimal::add);
        if (sum.compareTo(BigDecimal.valueOf(100)) != 0) throw new IllegalArgumentException("Percentages must total 100, got " + sum);

        List<Split> out = new ArrayList<>();
        long assigned = 0;
        for (var e : percents.entrySet()) {
            long share = BigDecimal.valueOf(total).multiply(e.getValue())
                    .divide(BigDecimal.valueOf(100), 0, RoundingMode.DOWN).longValueExact();   // floor each share
            out.add(new Split(e.getKey(), share));
            assigned += share;
        }
        long leftover = total - assigned;                                // < number of users; hand out one cent each
        for (int i = 0; leftover > 0; i = (i + 1) % out.size(), leftover--) {
            Split s = out.get(i);
            out.set(i, new Split(s.userId(), s.cents() + 1));
        }
        return out;
    }
}
```

### Implementation: Ledger, Settlement and Debt Simplification

```java
public record Transfer(String from, String to, long cents) { }

public class Ledger {
    // owes[debtor][creditor] = cents the debtor owes the creditor (always > 0 when present)
    private final Map<String, Map<String, Long>> owes = new HashMap<>();
    private final ReentrantLock lock = new ReentrantLock();             // one lock: an expense touches MANY entries atomically

    public void record(Expense e) {
        lock.lock();
        try {
            for (Split s : e.splits()) {
                if (!s.userId().equals(e.paidBy()) && s.cents() > 0) addDebt(s.userId(), e.paidBy(), s.cents());
            }
        } finally { lock.unlock(); }
    }

    public void settle(String from, String to, long cents) {            // 'from' pays 'to': reduces what 'from' owes 'to'
        lock.lock();
        try {
            long current = owes.getOrDefault(from, Map.of()).getOrDefault(to, 0L);
            if (cents <= 0 || cents > current) throw new IllegalArgumentException("Invalid settlement, owed " + current);
            addDebt(to, from, cents);                                   // modeled as a reverse debt that nets against the original
        } finally { lock.unlock(); }
    }

    /** Add debt and NET it against any opposite debt, so only one direction ever exists per pair. */
    private void addDebt(String debtor, String creditor, long cents) {
        Map<String, Long> reverse = owes.get(creditor);
        long opposite = reverse == null ? 0 : reverse.getOrDefault(debtor, 0L);
        if (opposite >= cents) {
            put(creditor, debtor, opposite - cents);
        } else {
            put(creditor, debtor, 0);
            put(debtor, creditor, owes.getOrDefault(debtor, Map.of()).getOrDefault(creditor, 0L) + (cents - opposite));
        }
    }
    private void put(String debtor, String creditor, long cents) {
        if (cents == 0) { Map<String, Long> m = owes.get(debtor); if (m != null) { m.remove(creditor); if (m.isEmpty()) owes.remove(debtor); } }
        else owes.computeIfAbsent(debtor, d -> new HashMap<>()).put(creditor, cents);
    }

    /** Positive = they owe 'user'; negative = 'user' owes them. Snapshot taken under the lock. */
    public Map<String, Long> balancesOf(String user) {
        lock.lock();
        try {
            Map<String, Long> out = new HashMap<>();
            owes.getOrDefault(user, Map.of()).forEach((creditor, c) -> out.merge(creditor, -c, Long::sum));
            owes.forEach((debtor, m) -> { Long c = m.get(user); if (c != null) out.merge(debtor, c, Long::sum); });
            return out;
        } finally { lock.unlock(); }
    }

    /** Greedy settle-up: repeatedly match the biggest debtor with the biggest creditor. At most (n-1) transfers. */
    public List<Transfer> simplify() {
        Map<String, Long> net = new HashMap<>();                         // net > 0: is owed money; net < 0: owes money
        lock.lock();
        try {
            owes.forEach((debtor, m) -> m.forEach((creditor, c) -> {
                net.merge(debtor, -c, Long::sum);
                net.merge(creditor, c, Long::sum);
            }));
        } finally { lock.unlock(); }

        PriorityQueue<long[]> creditors = new PriorityQueue<>((a, b) -> Long.compare(b[1], a[1]));   // [idx, amount], max-heap
        PriorityQueue<long[]> debtors   = new PriorityQueue<>((a, b) -> Long.compare(b[1], a[1]));   // amount stored positive
        List<String> ids = new ArrayList<>(net.keySet());
        for (int i = 0; i < ids.size(); i++) {
            long v = net.get(ids.get(i));
            if (v > 0) creditors.add(new long[]{i, v});
            else if (v < 0) debtors.add(new long[]{i, -v});
        }
        List<Transfer> out = new ArrayList<>();
        while (!creditors.isEmpty() && !debtors.isEmpty()) {
            long[] c = creditors.poll(), d = debtors.poll();
            long amt = Math.min(c[1], d[1]);
            out.add(new Transfer(ids.get((int) d[0]), ids.get((int) c[0]), amt));
            if (c[1] > amt) { c[1] -= amt; creditors.add(c); }
            if (d[1] > amt) { d[1] -= amt; debtors.add(d); }
        }
        return out;
    }
}

public class ExpenseService {
    private final Ledger ledger;
    private final List<Expense> history = new CopyOnWriteArrayList<>();   // audit trail (append-only)

    public ExpenseService(Ledger ledger) { this.ledger = ledger; }

    public Expense addExpense(String paidBy, long totalCents, SplitStrategy strategy, String description) {
        if (totalCents <= 0) throw new IllegalArgumentException("amount must be positive");
        List<Split> splits = strategy.compute(totalCents);
        long sum = splits.stream().mapToLong(Split::cents).sum();
        if (sum != totalCents) throw new IllegalStateException("Splits " + sum + " != total " + totalCents);   // invariant guard
        Expense e = new Expense(UUID.randomUUID().toString(), paidBy, totalCents, splits, description, Instant.now());
        ledger.record(e);
        history.add(e);
        return e;
    }
    public void settle(String from, String to, long cents) { ledger.settle(from, to, cents); }
}
```

**Worked example**
```
A pays 300.00 dinner, EQUAL among A,B,C      → B owes A 100.00, C owes A 100.00
B pays 150.00 cab, EQUAL among B,C           → C owes B 75.00
net: A +200, B +100 - 100 + ... ⇒ A:+200, B:-25, C:-175
simplify():  C → A 175.00,  B → A 25.00         (2 transfers instead of 3 pairwise debts)
```

**Walkthrough**
1. **Integer cents + remainder distribution** make rounding deterministic and the sum exact; the service **re-checks** the sum (defense in depth).
2. **`addDebt` nets opposite directions** so the pairwise table never holds both A→B and B→A; balances stay readable.
3. **One ledger lock** protects the multi-entry update (an expense changes N rows that must change together; the invariant `sum(net)=0` spans all of them). Reads (`balancesOf`, `simplify`) take a **consistent snapshot** under the same lock.
4. **Simplification is greedy over net balances**, producing at most `n-1` transfers. Note the true *minimum* number of transactions is NP-hard (subset-sum partitioning); greedy is the accepted interview answer, and you should say so.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> One global lock per ledger/group is fine: expenses are infrequent human actions. Per-user locks or sharding would add deadlock risk (multi-user updates need ordered locking) for no real gain. If groups are independent (they are), use **one `Ledger` per group** and lock only that.

> [!info] Alternative: derive balances from an event log
> Store only the append-only `Expense` list and **compute** balances on demand (or maintain a cached projection). Easier audit, easy to fix mistakes (add a reversing expense), and naturally event-sourced. Mention it as the production approach.

### FAANG Interview POV
- **Follow-ups:**
  - *"Add a new split type (by shares: 2:1:1)."* → New `ShareSplit` strategy; nothing else changes (OCP).
  - *"Support groups and per-group balances."* → `Group` owns a `Ledger`; `ExpenseService` routes by group id.
  - *"Edit or delete an expense."* → Event approach: add a reversing entry, or recompute from history.
  - *"Multiple currencies."* → `Money(amount, currency)`; convert at a rate fixed **at expense time**; never mix currencies in one net.
  - *"Concurrent expense entry by 50 members."* → Ledger lock; or per-group single-writer queue.
  - *"Minimize transactions exactly?"* → NP-hard; discuss greedy bound and zero-sum-subset optimizations for small n.
- **Traps:** `double` money; shares summing to 99.99; forgetting the payer is also a participant (their own share is not a debt to themselves); updating balances for each participant in separate lock acquisitions (a reader could see a half-applied expense).

---

## 10.3 Design an Elevator System

### Requirements
```
F1  A building with N floors and M elevators
F2  Two request kinds: HALL calls (floor + UP/DOWN button) and CAB calls (destination floor pressed inside)
F3  A dispatcher chooses WHICH elevator serves a hall call
F4  Each elevator serves stops efficiently in its direction of travel (LOOK/SCAN), then reverses
F5  Doors open at a stop; maintenance mode removes an elevator from service
N1  Elevators move independently and concurrently; requests arrive from many threads
OUT: weight sensors, fire mode, express zones (mention as extensions)
```

### Two Separate Decisions (do not conflate them)

| Decision | Question | Our answer |
|---|---|---|
| **Dispatch (global)** | Which elevator takes a *new hall call*? | `ElevatorSelectionStrategy` (nearest-cost) |
| **Scheduling (local)** | In what order does *one elevator* visit its stops? | **LOOK**, served in direction, reverse at last stop |

> [!info] SCAN vs LOOK (interview classic, from disk scheduling)
> **SCAN** ("elevator algorithm"): go all the way to the top/bottom floor, then reverse, even with no requests beyond. **LOOK**: go only as far as the *last requested stop* in the current direction, then reverse. LOOK wastes no travel; real elevators behave like LOOK. **FCFS** (first-come-first-served) zigzags and is the baseline to beat.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> MOVING_UP : stop above
    IDLE --> MOVING_DOWN : stop below
    IDLE --> DOORS_OPEN : stop on current floor
    MOVING_UP --> DOORS_OPEN : arrived at a stop
    MOVING_DOWN --> DOORS_OPEN : arrived at a stop
    DOORS_OPEN --> MOVING_UP : doors closed, stops above remain
    DOORS_OPEN --> MOVING_DOWN : doors closed, stops below remain
    DOORS_OPEN --> IDLE : doors closed, no stops
    IDLE --> MAINTENANCE : admin
    MOVING_UP --> MAINTENANCE : admin (finish current stop first)
    MAINTENANCE --> IDLE : admin restore
```

```mermaid
classDiagram
    direction LR
    class ElevatorController {
        -List~Elevator~ elevators
        -ElevatorSelectionStrategy strategy
        -ScheduledExecutorService ticker
        +requestHall(int floor, Direction d) void
        +requestCab(int elevatorId, int floor) void
        +start() void
        +stop() void
    }
    class Elevator {
        -int id
        -int currentFloor
        -ElevatorState state
        -Direction direction
        -TreeSet~Integer~ stops
        -ReentrantLock lock
        +addStop(int floor) void
        +step() void
        +snapshot() ElevatorView
    }
    class ElevatorSelectionStrategy {
        <<interface>>
        +select(List~ElevatorView~ views, int floor, Direction d) int
    }
    class NearestCarStrategy
    class ElevatorView {
        <<record>>
        +int id
        +int floor
        +Direction direction
        +ElevatorState state
        +int pendingStops
    }
    class ElevatorState {
        <<enumeration>>
        IDLE
        MOVING
        DOORS_OPEN
        MAINTENANCE
    }
    class Direction {
        <<enumeration>>
        UP
        DOWN
        NONE
    }
    ElevatorController "1" o-- "1..*" Elevator
    ElevatorController --> ElevatorSelectionStrategy
    ElevatorSelectionStrategy <|.. NearestCarStrategy
    Elevator ..> ElevatorView : snapshot
    Elevator --> ElevatorState
    Elevator --> Direction
```

### Implementation

```java
public enum Direction { UP, DOWN, NONE }
public enum ElevatorState { IDLE, MOVING, DOORS_OPEN, MAINTENANCE }

/** Immutable snapshot: the dispatcher decides from a consistent view without holding elevator locks. */
public record ElevatorView(int id, int floor, Direction direction, ElevatorState state, int pendingStops) { }

public class Elevator {
    private static final int DOOR_OPEN_TICKS = 2;

    private final int id;
    private final int minFloor, maxFloor;
    private final TreeSet<Integer> stops = new TreeSet<>();             // sorted pending stops (cab + assigned hall calls)
    private final ReentrantLock lock = new ReentrantLock();

    private int currentFloor;
    private ElevatorState state = ElevatorState.IDLE;
    private Direction direction = Direction.NONE;
    private int doorTicksLeft;

    public Elevator(int id, int minFloor, int maxFloor, int startFloor) {
        this.id = id; this.minFloor = minFloor; this.maxFloor = maxFloor; this.currentFloor = startFloor;
    }

    public boolean addStop(int floor) {
        if (floor < minFloor || floor > maxFloor) throw new IllegalArgumentException("floor out of range " + floor);
        lock.lock();
        try {
            if (state == ElevatorState.MAINTENANCE) return false;        // dispatcher should have avoided us; reject safely
            if (floor == currentFloor && state != ElevatorState.MOVING) { openDoors(); return true; }
            stops.add(floor);                                            // TreeSet de-duplicates repeated presses
            return true;
        } finally { lock.unlock(); }
    }

    /** One simulation tick: advance by at most one floor OR progress the door timer. Never blocks. */
    public void step() {
        lock.lock();
        try {
            if (state == ElevatorState.MAINTENANCE) return;
            if (state == ElevatorState.DOORS_OPEN) {
                if (--doorTicksLeft > 0) return;                          // doors stay open for DOOR_OPEN_TICKS
                state = ElevatorState.IDLE;                               // doors closed; fall through to pick the next stop
            }
            Integer target = nextStop();
            if (target == null) { direction = Direction.NONE; state = ElevatorState.IDLE; return; }

            if (target == currentFloor) { stops.remove(target); openDoors(); return; }
            state = ElevatorState.MOVING;
            int delta = target > currentFloor ? 1 : -1;
            currentFloor += delta;                                       // move ONE floor
            direction = delta > 0 ? Direction.UP : Direction.DOWN;
            if (stops.contains(currentFloor)) { stops.remove(currentFloor); openDoors(); }   // stop on the way if requested (LOOK)
        } finally { lock.unlock(); }
    }

    /** LOOK: keep going in the current direction while stops exist ahead; otherwise reverse; if idle take the nearest. */
    private Integer nextStop() {
        if (stops.isEmpty()) return null;
        Integer above = stops.ceiling(currentFloor);
        Integer below = stops.floor(currentFloor);
        switch (direction) {
            case UP:   return above != null ? above : below;             // nothing above → reverse and serve below
            case DOWN: return below != null ? below : above;
            default:                                                     // NONE: nearest first
                if (above == null) return below;
                if (below == null) return above;
                return (above - currentFloor) <= (currentFloor - below) ? above : below;
        }
    }

    private void openDoors() { state = ElevatorState.DOORS_OPEN; doorTicksLeft = DOOR_OPEN_TICKS; }

    public void setMaintenance(boolean on) {
        lock.lock();
        try {
            if (on) { state = ElevatorState.MAINTENANCE; /* stops should be redistributed by the controller */ }
            else state = ElevatorState.IDLE;
        } finally { lock.unlock(); }
    }

    public Set<Integer> drainPendingStops() {                           // used by controller to reassign on maintenance
        lock.lock();
        try { Set<Integer> copy = new TreeSet<>(stops); stops.clear(); return copy; } finally { lock.unlock(); }
    }

    public ElevatorView snapshot() {
        lock.lock();
        try { return new ElevatorView(id, currentFloor, direction, state, stops.size()); } finally { lock.unlock(); }
    }
    public int id() { return id; }
}

public interface ElevatorSelectionStrategy {
    /** Returns the id of the chosen elevator, or -1 if none is in service. */
    int select(List<ElevatorView> views, int floor, Direction callDirection);
}

public class NearestCarStrategy implements ElevatorSelectionStrategy {
    private static final int WRONG_WAY_PENALTY = 50;
    private static final int LOAD_WEIGHT = 2;                            // prefer less busy elevators

    @Override public int select(List<ElevatorView> views, int floor, Direction callDir) {
        return views.stream()
                .filter(v -> v.state() != ElevatorState.MAINTENANCE)
                .min(Comparator.comparingInt(v -> cost(v, floor, callDir)))
                .map(ElevatorView::id).orElse(-1);
    }

    private int cost(ElevatorView v, int floor, Direction callDir) {
        int distance = Math.abs(v.floor() - floor);
        int base = distance + LOAD_WEIGHT * v.pendingStops();
        if (v.direction() == Direction.NONE) return base;                // idle cars are ideal candidates
        boolean headingToward = (v.direction() == Direction.UP && floor >= v.floor())
                             || (v.direction() == Direction.DOWN && floor <= v.floor());
        boolean sameWay = v.direction() == callDir;
        return (headingToward && sameWay) ? base : base + WRONG_WAY_PENALTY;    // would have to finish a sweep first
    }
}

public class ElevatorController {
    private final Map<Integer, Elevator> elevators;
    private final ElevatorSelectionStrategy strategy;
    private final ScheduledExecutorService ticker = Executors.newSingleThreadScheduledExecutor(r -> new Thread(r, "elevator-ticker"));

    public ElevatorController(List<Elevator> list, ElevatorSelectionStrategy strategy) {
        this.elevators = list.stream().collect(Collectors.toUnmodifiableMap(Elevator::id, e -> e));
        this.strategy = strategy;
    }

    public void start()  { ticker.scheduleWithFixedDelay(this::tickAll, 0, 500, TimeUnit.MILLISECONDS); }
    public void stop()   { ticker.shutdown(); }

    private void tickAll() {
        for (Elevator e : elevators.values()) {
            try { e.step(); } catch (RuntimeException ex) { /* one faulty elevator must not stop the others; log it */ }
        }
    }

    public void requestHall(int floor, Direction direction) {
        List<ElevatorView> views = elevators.values().stream().map(Elevator::snapshot).toList();
        int chosen = strategy.select(views, floor, direction);
        if (chosen < 0) throw new IllegalStateException("No elevator in service");
        if (!elevators.get(chosen).addStop(floor)) requestHall(floor, direction);   // elevator went to maintenance in between: re-dispatch
    }

    public void requestCab(int elevatorId, int floor) {
        Elevator e = elevators.get(elevatorId);
        if (e == null) throw new IllegalArgumentException("Unknown elevator " + elevatorId);
        e.addStop(floor);
    }

    public void takeOutOfService(int elevatorId) {
        Elevator e = elevators.get(elevatorId);
        e.setMaintenance(true);
        e.drainPendingStops().forEach(f -> requestHall(f, Direction.NONE));          // hand its stops to the others
    }
}
```

**Walkthrough**
1. **Single sorted set + direction = LOOK.** `ceiling`/`floor` on a `TreeSet` give "next stop above/below" in O(log n). The `UP` case prefers `above`; only when nothing remains above does it reverse to `below`.
2. **Tick-driven `step()`** (not `Thread.sleep` inside the elevator) keeps behavior **deterministic and unit-testable**: call `step()` 20 times and assert floors. In production a scheduler thread drives ticks (one ticker for M elevators, or one per elevator).
3. **Per-elevator lock** guards the multi-field state (`floor`, `direction`, `stops`, `state`). Elevators never contend with each other; only request threads and that elevator's own ticker do.
4. **Dispatch works on immutable snapshots** (`ElevatorView`): the strategy never holds a lock. The choice can be stale by a few ms; that is acceptable *advice*. `addStop` re-validates (maintenance check) and the controller **re-dispatches** if rejected.
5. **Separation of strategy and mechanism:** swapping `NearestCarStrategy` for `ZoneStrategy` or `LeastLoadedStrategy` changes nothing else ([[Strategy Pattern]]).

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Skip physical modeling (cables, sensors, weights) and per-passenger objects. The elegant core is: **stops set + direction + dispatcher cost function**. Also avoid one thread per elevator that `sleep`s inside the lock; it makes shutdown, testing and lock hold times painful.

> [!info] Known simplification (state it before they ask)
> Hall calls carry a **direction**, but here a hall stop is just a floor. A passenger wanting DOWN may board an UP-moving car stopping there. A fuller model stores `Stop(floor, Direction)` per pending hall call and only *serves* it when the car is traveling that way (or has no further stops beyond it).

### FAANG Interview POV
- **Follow-ups:**
  - *"Add priority (VIP/fire/maintenance floor)."* → Priority in the stop type and `PriorityQueue`/comparator in `nextStop`; fire mode overrides all.
  - *"Peak hours: everyone goes up from the lobby at 9am."* → Zoned or **destination dispatch** strategy (assign by destination floor group up front).
  - *"Add weight limit / overload."* → `Elevator.addPassengers(weight)`; reject floor presses and hold doors; state `OVERLOADED`.
  - *"Elevators must run on separate threads."* → One `ScheduledFuture` per elevator; lock design already supports it.
  - *"Starvation: a far-away floor never gets served."* → Aging (add waiting time to cost) so old requests eventually win.
  - *"Distributed / multiple banks."* → One controller per bank of elevators.
- **Traps:** Mutating shared elevator state from the request thread without the lock; dispatching based on a **stale mutable object** instead of a snapshot; busy-waiting loops; direction logic that oscillates when a stop appears behind the car; forgetting the current-floor request (`target == currentFloor`).

---

## 10.4 Design a Rate Limiter

### Requirements
```
F1  Allow at most N requests per time window per key (user id, API key, IP) per resource
F2  Return a decision: allowed or rejected, plus retry-after for rejected
F3  Pluggable algorithms: Token Bucket and Sliding Window now; others later
F4  Different limits per resource/endpoint (config-driven)
N1  Thread-safe with per-key granularity (one noisy user must not block others)
N2  Low latency (called on every request), bounded memory
OUT (mention): distributed enforcement across nodes
```

### Algorithms at a Glance

| Algorithm | Idea | Pros | Cons |
|---|---|---|---|
| **Fixed Window Counter** | Count per calendar window (e.g. per minute) | Trivial, O(1) memory | **Boundary burst**: 2N requests across a window edge |
| **Sliding Window Log** | Store each request timestamp; count those in the last W | Exact | O(N) memory per key |
| **Sliding Window Counter** | Weight previous + current window counts | O(1), smooth | Approximate |
| **Token Bucket** | Bucket of capacity C refills at rate R; each request takes a token | **Allows bursts**, O(1), simple | Needs refill math |
| **Leaky Bucket** | Queue drains at a constant rate | Smooth output | Delays/queue; less common for APIs |

```mermaid
stateDiagram-v2
    [*] --> Refill
    Refill --> HasTokens : add elapsed time x rate, capped at capacity
    HasTokens --> Allowed : at least 1 token, consume 1
    HasTokens --> Rejected : under 1 token, compute retry-after
    Allowed --> [*]
    Rejected --> [*]
```

```mermaid
classDiagram
    direction LR
    class RateLimiter {
        <<interface>>
        +tryAcquire(String key) Decision
    }
    class TokenBucketLimiter {
        -long capacity
        -double refillPerSecond
        -ConcurrentHashMap~String,Bucket~ buckets
    }
    class SlidingWindowLogLimiter {
        -int limit
        -Duration window
        -ConcurrentHashMap~String,Deque~ logs
    }
    class SlidingWindowCounterLimiter
    class Decision {
        <<record>>
        +boolean allowed
        +long retryAfterMillis
        +long remaining
    }
    class RateLimiterRegistry {
        -Map~String,RateLimiter~ byResource
        +check(String resource, String key) Decision
    }
    class RateLimitConfig {
        <<record>>
        +Algorithm algorithm
        +long limit
        +Duration window
    }
    class RateLimiterFactory {
        +create(RateLimitConfig c) RateLimiter
    }
    RateLimiter <|.. TokenBucketLimiter
    RateLimiter <|.. SlidingWindowLogLimiter
    RateLimiter <|.. SlidingWindowCounterLimiter
    RateLimiter ..> Decision
    RateLimiterRegistry o-- RateLimiter
    RateLimiterFactory ..> RateLimiter : creates
    RateLimiterFactory ..> RateLimitConfig
```

### Implementation

```java
public record Decision(boolean allowed, long retryAfterMillis, long remaining) {
    static Decision allow(long remaining)     { return new Decision(true, 0, remaining); }
    static Decision deny(long retryAfterMs)   { return new Decision(false, retryAfterMs, 0); }
}

public interface RateLimiter {
    Decision tryAcquire(String key);
}
```

**Token Bucket (lazy refill; no background thread needed)**
```java
public class TokenBucketLimiter implements RateLimiter {
    private static final class Bucket {
        private double tokens;
        private long lastRefillNanos;
        Bucket(double tokens, long now) { this.tokens = tokens; this.lastRefillNanos = now; }

        synchronized Decision tryConsume(long capacity, double refillPerNano, long now) {   // per-KEY lock: users are independent
            double elapsed = now - lastRefillNanos;
            tokens = Math.min(capacity, tokens + elapsed * refillPerNano);                  // lazy refill
            lastRefillNanos = now;
            if (tokens >= 1.0) { tokens -= 1.0; return Decision.allow((long) tokens); }
            long waitNanos = (long) Math.ceil((1.0 - tokens) / refillPerNano);              // time until one token exists
            return Decision.deny(TimeUnit.NANOSECONDS.toMillis(waitNanos) + 1);
        }
        synchronized boolean idleAndFull(long now, long capacity, double refillPerNano) {
            return tokens + (now - lastRefillNanos) * refillPerNano >= capacity;
        }
    }

    private final long capacity;
    private final double refillPerNano;
    private final LongSupplier nanoClock;                                                  // injected: deterministic tests
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();

    public TokenBucketLimiter(long capacity, double refillPerSecond, LongSupplier nanoClock) {
        this.capacity = capacity; this.refillPerNano = refillPerSecond / 1_000_000_000.0; this.nanoClock = nanoClock;
    }
    public TokenBucketLimiter(long capacity, double refillPerSecond) { this(capacity, refillPerSecond, System::nanoTime); }

    @Override public Decision tryAcquire(String key) {
        long now = nanoClock.getAsLong();
        Bucket b = buckets.computeIfAbsent(key, k -> new Bucket(capacity, now));           // new users start full
        return b.tryConsume(capacity, refillPerNano, now);
    }

    /** Memory bound: dropping an idle, FULL bucket is lossless (a fresh bucket would also be full). */
    public void evictIdle() {
        long now = nanoClock.getAsLong();
        buckets.entrySet().removeIf(e -> e.getValue().idleAndFull(now, capacity, refillPerNano));
    }
}
```

**Lock-free variant (immutable state + CAS), for when per-key contention is high**
```java
public class CasTokenBucket {
    private record State(double tokens, long lastNanos) { }
    private final AtomicReference<State> ref;
    private final long capacity; private final double refillPerNano;

    public CasTokenBucket(long capacity, double refillPerSecond, long nowNanos) {
        this.capacity = capacity; this.refillPerNano = refillPerSecond / 1e9;
        this.ref = new AtomicReference<>(new State(capacity, nowNanos));
    }
    public boolean tryConsume(long now) {
        while (true) {
            State cur = ref.get();
            double tokens = Math.min(capacity, cur.tokens() + (now - cur.lastNanos()) * refillPerNano);
            if (tokens < 1.0) return false;                                 // no side effects, safe to just return
            if (ref.compareAndSet(cur, new State(tokens - 1.0, now))) return true;
        }
    }
}
```

**Sliding Window Log (exact)**
```java
public class SlidingWindowLogLimiter implements RateLimiter {
    private final int limit;
    private final long windowNanos;
    private final LongSupplier nanoClock;
    private final ConcurrentHashMap<String, Deque<Long>> logs = new ConcurrentHashMap<>();

    public SlidingWindowLogLimiter(int limit, Duration window, LongSupplier nanoClock) {
        this.limit = limit; this.windowNanos = window.toNanos(); this.nanoClock = nanoClock;
    }

    @Override public Decision tryAcquire(String key) {
        long now = nanoClock.getAsLong();
        Deque<Long> log = logs.computeIfAbsent(key, k -> new ArrayDeque<>());
        synchronized (log) {                                                // per-key lock on that key's deque
            long cutoff = now - windowNanos;
            while (!log.isEmpty() && log.peekFirst() <= cutoff) log.pollFirst();   // drop expired timestamps
            if (log.size() < limit) { log.addLast(now); return Decision.allow(limit - log.size()); }
            long retryNanos = log.peekFirst() + windowNanos - now;          // when the oldest entry leaves the window
            return Decision.deny(TimeUnit.NANOSECONDS.toMillis(retryNanos) + 1);
        }
    }
}
```

**Sliding Window Counter (approximate, O(1) memory)**
```java
// estimate = prevWindowCount * (1 - fractionOfCurrentWindowElapsed) + currentWindowCount
// allow if estimate < limit; keep two counters per key and roll them when the window index changes.
```

**Config-driven wiring (Factory + registry per resource)**
```java
public enum Algorithm { TOKEN_BUCKET, SLIDING_WINDOW_LOG }
public record RateLimitConfig(Algorithm algorithm, long limit, Duration window) { }

public class RateLimiterFactory {
    public RateLimiter create(RateLimitConfig c) {
        return switch (c.algorithm()) {
            case TOKEN_BUCKET        -> new TokenBucketLimiter(c.limit(), c.limit() / (double) c.window().toSeconds());
            case SLIDING_WINDOW_LOG  -> new SlidingWindowLogLimiter((int) c.limit(), c.window(), System::nanoTime);
        };
    }
}

public class RateLimiterRegistry {
    private final Map<String, RateLimiter> byResource;
    public RateLimiterRegistry(Map<String, RateLimitConfig> configs, RateLimiterFactory factory) {
        this.byResource = configs.entrySet().stream()
                .collect(Collectors.toUnmodifiableMap(Map.Entry::getKey, e -> factory.create(e.getValue())));
    }
    public Decision check(String resource, String key) {
        RateLimiter l = byResource.get(resource);
        return l == null ? Decision.allow(Long.MAX_VALUE) : l.tryAcquire(key);          // unknown resource: policy decision (fail-open here)
    }
}

// Usage: 100 req/min on /search, 5 req/min on /login
var registry = new RateLimiterRegistry(Map.of(
        "/search", new RateLimitConfig(Algorithm.TOKEN_BUCKET, 100, Duration.ofMinutes(1)),
        "/login",  new RateLimitConfig(Algorithm.SLIDING_WINDOW_LOG, 5, Duration.ofMinutes(1))), new RateLimiterFactory());
Decision d = registry.check("/login", "user-42");
if (!d.allowed()) respond429(d.retryAfterMillis());          // Retry-After header
```

**Walkthrough**
1. **Per-key state objects, per-key locking.** `ConcurrentHashMap.computeIfAbsent` creates each key's state once; the state's own `synchronized` serializes *only that key*. A flood from one user never delays another.
2. **Lazy refill:** no timer thread; on each call we compute `elapsed × rate`. Zero background cost for idle keys.
3. **Retry-after** is computed from the math, so clients can back off intelligently (HTTP 429 + `Retry-After`).
4. **Injected clock** (`LongSupplier`) lets tests simulate time instantly: advance 10 seconds and assert 10 tokens returned, no `Thread.sleep`. Use **`nanoTime`** (monotonic), never wall-clock `currentTimeMillis` (clock adjustments break limits).
5. **`evictIdle` reasoning:** a bucket that is idle long enough is full again, so deleting it is **semantically lossless**. A concurrent user simply gets a fresh full bucket, identical to what refill would have produced.
6. **Strategy + Factory:** adding Leaky Bucket = one class + one enum case; the registry and callers are untouched.

### Fixed Window Boundary Burst (why it is rarely used alone)
```
limit 100/min:   ...... 100 requests at 12:00:59 | 100 requests at 12:01:00 ......
→ 200 requests in 2 seconds, yet each fixed window is "legal".
Sliding log / counter / token bucket prevent this.
```

### Distributed Rate Limiting (the HLD bridge)

> [!quote] HLD Connection
> In-memory limiters enforce **per instance**: 10 instances × 100/min = 1000/min globally. Options:
> - **Central store (Redis):** run the token-bucket math in a **Lua script** (atomic); or `INCR` + `EXPIRE` for fixed window. One network hop per request.
> - **Sticky routing:** hash `key` → node so each key has a single owner (no coordination, but skew + failover issues).
> - **Local + sync:** each node takes a *share* of tokens and periodically reconciles (approximate but fast).
> - Decide **fail-open vs fail-closed** when the store is down (availability vs protection).
> - Clock skew across nodes: use the store's clock (`TIME` in Redis) inside the script.

### Trade-offs & Warnings
> [!warning] Over-Engineering
> Start with **one algorithm behind the interface** (Token Bucket) and describe the others. Don't build distributed coordination unless asked; **name** it. Also avoid a global lock across all keys; it turns a limiter into a bottleneck.

### FAANG Interview POV
- **Follow-ups:**
  - *"Different limits for free vs premium users."* → Limit chosen per `(resource, tier)`; registry key becomes `resource:tier`.
  - *"Burst of 20 allowed but 5/sec sustained."* → That *is* Token Bucket: capacity = 20, refill = 5/s.
  - *"Memory blowup from millions of keys (IP attack)."* → Idle eviction (lossless as shown), LRU cap with fallback to a stricter global limit, or a Bloom/count-min approximation.
  - *"Make it distributed."* → Redis + Lua atomic script; discuss fail-open vs closed and skew.
  - *"Which algorithm and why?"* → Token Bucket for API gateways that tolerate bursts (Stripe/AWS style); Sliding Window Log when exactness matters and N is small (login attempts); Fixed Window only when approximate is OK.
  - *"Test it deterministically."* → Injected clock.
- **Traps:** Check-then-act on a plain `int` counter (`if (count < limit) count++`); using wall-clock time; a single global `synchronized`; never evicting idle keys; `double` drift (acceptable for rates, not for money); refilling by a background timer per key (thousands of timers).

---

## 📌 Chapter 10 Cheat Sheet

| Study | Invariant | Concurrency mechanism | Pattern | Signature interview question |
|---|---|---|---|---|
| BookMyShow | ≤ 1 owner per seat | CAS on immutable `SeatState`; lazy expiry; compensation | State, Strategy | "Hold, pay slowly, hold expires?" |
| Splitwise | Σ net = 0 | One ledger lock, integer cents | Strategy | "Simplify debts; rounding?" |
| Elevator | One writer per elevator | Per-elevator lock, tick loop, snapshot dispatch | Strategy, State | "SCAN vs LOOK; dispatch vs schedule" |
| Rate Limiter | ≤ N per window per key | Per-key lock or CAS; injected clock; lossless eviction | Strategy, Factory | "Burst vs sustained; distributed?" |

> [!bug] The Pattern Across All Four
> **(1)** Name the invariant. **(2)** Find the *smallest unit of contention* (seat, ledger, elevator, key). **(3)** Protect only that unit. **(4)** Treat selection/strategy output as advice and **re-validate at the commit point**. **(5)** Inject the clock. **(6)** Never hold a lock across an external call.

## 🧪 Self-Test
1. BookMyShow: Design the compensation if a user pays but the hold expired *and* the seat was sold to someone else. What does the user see?
2. BookMyShow: Replace per-seat CAS with a per-show lock. What gets simpler, and what breaks at 50,000 concurrent users on one show?
3. Splitwise: Prove (informally) that `simplify()` produces at most `n-1` transfers.
4. Splitwise: Add "split by shares" and "tax and tip added proportionally." Which classes change?
5. Elevator: Add `Stop(floor, direction)` hall-call semantics. What changes in `nextStop()`?
6. Rate Limiter: Write the Lua script for an atomic token bucket in Redis (state: tokens, last refill).
7. Rate Limiter: Why is dropping an idle, *full* bucket lossless but dropping a *drained* bucket is not?

---

---

# Appendix A - Master Cheat Sheets, Study Plan and Mock Interview Bank

> [!abstract] How to Use This Appendix
> Chapters taught the material; this appendix is for **revision and drilling**. Print the cheat sheets, follow the study plan, and use the mock bank with a timer.

---

## A.1 Master Pattern Index

| Pattern | Category | Problem it solves | Key collaborators | Typical case study |
|---|---|---|---|---|
| [[Singleton Pattern]] | Creational | Exactly one shared instance | Private ctor, static/enum holder | Logger manager, config |
| [[Factory Method Pattern]] | Creational | Choose a concrete class without `new` + `switch` | Creator, Product | Vehicle, payment, notification types |
| [[Abstract Factory Pattern]] | Creational | Create consistent families | Factory per family | Multi-cloud, UI themes |
| [[Builder Pattern]] | Creational | Many optional params, validation | Builder, immutable product | Requests, tickets, pizzas |
| [[Prototype Pattern]] | Creational | Cheap cloning of costly objects | Copy ctor, registry | Game units, templates |
| [[Adapter Pattern]] | Structural | Incompatible third-party API | Adapter, adaptee | Payment gateways |
| [[Decorator Pattern]] | Structural | Stackable behavior, no subclass explosion | Same-interface wrapper | Pizza toppings, formatters, async appender |
| [[Facade Pattern]] | Structural | Simplify a multi-step subsystem | Facade, subsystem classes | Order placement, ATM |
| [[Proxy Pattern]] | Structural | Controlled access (cache, auth, lazy) | Same-interface surrogate | Caching repository |
| [[Composite Pattern]] | Structural | Tree of parts and wholes | Component, leaf, composite | File system, org chart |
| [[Strategy Pattern]] | Behavioral | Swap algorithms | Context, strategy | Pricing, allocation, eviction, dispatch |
| [[Observer Pattern]] | Behavioral | One-to-many notifications | Subject, listeners | Notifications, event bus |
| [[State Pattern]] | Behavioral | Behavior per state, legal transitions | Context, state classes | Vending machine, order |
| [[Command Pattern]] | Behavioral | Request as object (undo/queue/log) | Command, invoker, receiver | Editor undo, task queue |
| [[Chain of Responsibility Pattern]] | Behavioral | Ordered handlers | Handler chain | Logging, ATM, middleware |
| [[Template Method Pattern]] | Behavioral | Fixed skeleton, varying steps | Abstract base, hooks | Importers, game turns |

## A.2 SOLID in One Glance

| Principle | Smell it removes | Fix | One-line interview phrasing |
|---|---|---|---|
| [[Single Responsibility Principle (SRP)]] | God class | Split by reason to change | "Pricing changes for different reasons than parking, so it's its own class." |
| [[Open/Closed Principle (OCP)]] | `if/switch` on type | Polymorphism, registry | "New vehicle = new class, no edits." |
| [[Liskov Substitution Principle (LSP)]] | Empty/throwing overrides | Split capabilities, composition | "A subtype must keep every promise of its parent." |
| [[Interface Segregation Principle (ISP)]] | Fat interfaces | Role interfaces | "Clients depend only on what they call." |
| [[Dependency Inversion Principle (DIP)]] | Hard-wired `new` | Constructor-injected interfaces | "`new` lives only at the composition root." |

## A.3 Concurrency Decision Cheat Sheet

| Situation | Reach for |
|---|---|
| Stop/flag visibility | `volatile` |
| Counter / sequence | `AtomicLong`, `LongAdder` under contention |
| One-time "first wins" | `AtomicBoolean.compareAndSet` |
| Multi-field consistent update | Lock, or immutable record in `AtomicReference` |
| Per-key state | `ConcurrentHashMap.compute/merge/computeIfAbsent` + per-key lock/CAS |
| Read-heavy, rare writes | `ReadWriteLock`, `CopyOnWriteArrayList`, immutable snapshot |
| Read that mutates order (LRU) | Exclusive lock, shard it |
| Capacity gate | `Semaphore` |
| Producer/consumer | `BlockingQueue` (bounded) + `ExecutorService` |
| Delayed / expiry | `ScheduledExecutorService`, `DelayQueue`, or **lazy expiry with injected clock** |
| Two locks needed | Global lock ordering, or `tryLock` + timeout + jitter |
| Slow external call | **Never under a lock**; compensate on failure |

## A.4 Frequent LLD Mistakes (Audit Your Own Code)

| Mistake | Fix |
|---|---|
| `double` for money | `BigDecimal` or `long` cents; define rounding |
| Magic strings for types/status | Enums + transition tables |
| Getters returning mutable collections | `List.copyOf`, unmodifiable views, defensive copies |
| `getInstance()` scattered everywhere | Inject once at the composition root |
| Check-then-act on shared state | Atomic operation, CAS, or lock the whole check+act |
| Locking only writes | Guard reads with the same mechanism |
| Lock held across I/O or callbacks | Move the call outside the critical section |
| Timer thread as the *only* expiry mechanism | Lazy expiry check; timer as optimization |
| `new Date()`, `System.currentTimeMillis()` inline | Injected `Clock` / `LongSupplier` |
| Interface per class "just because" | Interface at real seams only |
| Pattern name-dropping | Tie each pattern to a stated requirement |
| Only happy-path demo | Demo failures and a race with a single winner |

## A.5 Study Plan (3 Weeks, 1.5 to 2 Hours per Day)

| Week | Focus | Daily work |
|---|---|---|
| **1: Foundations** | Ch 1 to 3, then Ch 4 to 6 | Day 1-2: OOP + SOLID refactors (re-write each Bad→Good from memory). Day 3: UML drills (draw class/sequence/state for 3 prompts). Day 4-6: one pattern group per day, implement each pattern on a *new* example, not the guide's. Day 7: review + self-tests |
| **2: Concurrency + Framework** | Ch 7 to 8 | Day 1-3: write by hand: bounded buffer, thread-safe counter 3 ways, bank transfer without deadlock, producer-consumer. Day 4: read Ch 8, time-box a 60 min mock using the 6 steps. Day 5-6: two mock rounds (Meeting Room, Library). Day 7: review mistakes list |
| **3: Case Studies** | Ch 9 to 10 | One case study per 2 days: Day A attempt cold for 60 min, Day B compare with the guide, rewrite the weak parts, add 2 new requirements. Finish with 2 full mocks on unseen problems (Tic-Tac-Toe, Splitwise variants, Chess, Snake and Ladder, Food Delivery) |

> [!tip] Interview Gold: The deliberate-practice loop
> **Attempt cold → compare → find the *first wrong decision* (not just the final bug) → redo from that decision.** Most failures trace back to a bad Step 1-3 choice, not bad syntax.

## A.6 Mock Interview Bank

### Foundational and Stateful
1. Parking Lot with EV charging, reservations and a display board.
2. Vending Machine with card payments and limited coin change.
3. ATM (withdraw, deposit, balance, out-of-notes handling, PIN retries).
4. Library Management (reserve, borrow, return, late fee strategies).
5. Tic-Tac-Toe (N×N, undo, AI strategy, spectators via Observer).
6. Snake and Ladder (multiple dice, multiple players, special cells).
7. Chess (move validation per piece, check/checkmate, undo via Command).
8. Logging Framework with per-package levels and rolling files.
9. Thread-safe LRU/LFU/TTL cache with metrics and single-flight loads.
10. In-memory file system (`mkdir`, `ls`, `cd`, `find`, `rm`, permissions).

### Booking, Marketplace and Workflow
11. BookMyShow with coupons and partial cancellation refunds.
12. Hotel reservation (room types, date-range overlap, overbooking policy).
13. Food delivery (restaurant, cart, order state machine, driver assignment).
14. Ride-hailing (driver matching strategy, trip states, surge pricing).
15. Online shopping cart and checkout with inventory reservation.
16. Airline reservation with seat maps and multi-leg itineraries.
17. Meeting room scheduler with recurring events and waitlists.
18. Job scheduler (priorities, retries, cron-like triggers, dependencies between jobs).

### Finance, Messaging and Infrastructure
19. Splitwise with groups and simplified settlements.
20. Digital wallet (transfers, idempotency, ledger, no negative balance).
21. Rate limiter (per user/IP/API, multiple algorithms, config reload).
22. Notification service (channels, templates, preferences, retries, dedupe).
23. Pub/Sub message broker in memory (topics, consumer groups, offsets).
24. URL shortener (code generation strategy, expiry, analytics counter).
25. Elevator system with zones and peak-hour dispatch.
26. Stock exchange order book (limit/market orders, matching engine, price-time priority).
27. Key-value store with TTL and transactions.
28. Thread pool / task executor implemented from scratch.

### Rapid-Fire Concept Questions (2 minutes each)
- Composition vs inheritance: give a failure case of inheritance.
- Explain DIP vs Dependency Injection vs IoC.
- Why is DCL broken without `volatile`?
- `synchronized` vs `ReentrantLock`: when do you need the latter?
- Why can't `ReadWriteLock` speed up an LRU cache?
- What is the ABA problem and how do you mitigate it?
- Pessimistic vs optimistic locking: how do you choose?
- Strategy vs State vs Template Method: how do they differ?
- Decorator vs Proxy vs Adapter vs Facade: one line each.
- How do you test time-dependent logic?
- When is a Singleton acceptable? How do you keep it testable?
- Where do you put `@Transactional`-like boundaries in an LLD?

## A.7 Interview-Day Checklist

- [ ] Restate the problem; ask clarifying questions in **buckets**; write scope down.
- [ ] List entities; mark **enums, value objects, services, strategies**.
- [ ] Sketch class diagram; confirm with interviewer **before** coding.
- [ ] Write interfaces first; keep `new` out of services.
- [ ] Build **happy path end to end**, demo it.
- [ ] Name each invariant; protect the **smallest unit of contention**.
- [ ] Handle edge cases (null, boundary, duplicate, partial failure, exhaustion).
- [ ] Inject clock/ID generator; keep money exact.
- [ ] Demo: success, expected failures, one race with a single winner.
- [ ] Narrate trade-offs: "what I'd change at 10x scale / distributed."
- [ ] When the interviewer adds a twist: **restate, locate the axis, show blast radius, smallest slice**.

## A.8 Where to Go Next

- **HLD vault:** [[Microservices]], [[API Gateway]], [[Idempotency]], [[Consistent Hashing]], [[Message Queues]], [[Saga Pattern]], [[Distributed Locks]], [[Caching Strategies]].
- **DSA vault:** [[HashMap Internals]], [[Heap and Priority Queue]], [[Doubly Linked List]], [[Interval Problems]], [[Graph Traversals]] (shortest paths for routing/elevators), [[Trie]] (autocomplete, file systems).
- **Deepening Java:** [[Java Memory Model]], [[Virtual Threads]], [[Streams and Collectors]], [[JUnit and Mockito]] (test your invariants), [[Effective Java Items]].
- **Additional LLD problems to attempt cold:** Chess, Stock Exchange, Splitwise Groups, Food Delivery, Ride Hailing, Pub/Sub Broker, Task Scheduler.

---

*End of guide. Revisit the Dashboard at the top, tick off chapters, and keep adding your own worked examples under each chapter.*

---

<!-- NEXT_CHAPTER_HERE -->
