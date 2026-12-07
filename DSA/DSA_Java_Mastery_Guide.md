---
title: "DSA Mastery in Java — FAANG Interview Guide"
aliases: [DSA Dashboard, DSA Index]
tags: [dsa, java, interview-prep, faang, algorithms, index]
created: 2026-11-18
status: complete
level: beginner-to-advanced
language: java
jdk: "17+"
cssclasses: [dsa-guide]
---

# DSA Mastery in Java - The Pattern-First Guide

> [!quote] Philosophy
> Interviews do not test whether you *memorised* 500 problems. They test whether you can **map an unseen problem onto one of ~25 patterns** in under 2 minutes. This guide is organised around *recognition first, code second*.

---

## Dashboard

| #   | Chapter                                                                                                         | Core Patterns                                                                                                                                                                                                                                                               | Status |
| --- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| 0   | [[#Chapter 0 - Foundations and Pattern Recognition\|Chapter 0 - Foundations & Pattern Recognition]]             | Complexity, constraint→algorithm map, interview protocol                                                                                                                                                                                                                    | - [ ]  |
| 1   | [[#Chapter 1 - Array Fundamentals and The Core Patterns\|Chapter 1 - Arrays & Core Patterns]]                   | [[#1.1 Prefix Sum Pattern\|Prefix Sum]], [[#1.2 Sliding Window Pattern\|Sliding Window]], [[#1.3 Two Pointers Pattern\|Two Pointers]], [[#1.4 Bonus - Kadane's Algorithm\|Kadane's Algorithm]]                                                                              | - [ ]  |
| 2   | [[#Chapter 2 - Strings, Hashing and Math\|Chapter 2 - Strings, Hashing & Math]]                                 | [[#2.2 Hashing - HashMap and HashSet Under the Hood\|HashMap]], [[#2.3 LRU Cache with LinkedHashMap (and from scratch)\|LRU Cache]], [[#2.5 Bit Manipulation\|Bit Manipulation]], [[#2.4 Math - GCD, Sieve, Fast Power\|Sieve of Eratosthenes]]                             | - [ ]  |
| 3   | [[#Chapter 3 - Linear Structures - Linked Lists, Stacks and Queues\|Chapter 3 - Linked Lists, Stacks & Queues]] | [[#3.1 Linked Lists\|Fast and Slow Pointers]], [[#3.3 Monotonic Stack\|Monotonic Stack]], [[#3.4 Queues (FIFO) and Deque Applications\|Monotonic Deque]]                                                                                                                    | - [ ]  |
| 4   | [[#Chapter 4 - Deep Dive - Trees and Binary Search Trees\|Chapter 4 - Trees & BST]]                             | Traversals, [[#4.3 Morris Traversal (O(1) Space)\|Morris Traversal]], [[#4.4 Serialization Deserialization and Lowest Common Ancestor\|Lowest Common Ancestor]], Serialization                                                                                              | - [ ]  |
| 5   | [[#Chapter 5 - Deep Dive - Tries and Specialized Trees\|Chapter 5 - Tries & Specialized Trees]]                 | [[#5.1 The Trie (Prefix Tree)\|Trie]], [[#5.4 Segment Trees and Fenwick Trees\|Segment Tree]], [[#5.4 Segment Trees and Fenwick Trees\|Fenwick Tree]]                                                                                                                       | - [ ]  |
| 6   | [[#Chapter 6 - Priority Queues, Heaps and Greedy Algorithms\|Chapter 6 - Heaps & Greedy]]                       | [[#6.1 PriorityQueue - Min-Heap, Max-Heap, Custom Comparators\|Top K Elements]], [[#6.2 Two Heaps - Median of a Data Stream\|Two Heaps]], [[#6.3 Greedy Algorithms and Interval Scheduling\|Interval Scheduling]]                                                           | - [ ]  |
| 7   | [[#Chapter 7 - Deep Dive - Graphs (Traversals and Shortest Paths)\|Chapter 7 - Graphs Part 1]]                  | [[#7.2 BFS - Shortest Path in Unweighted Graphs and Multi-Source BFS\|BFS]], [[#7.3 DFS - Components, Cycles, Bipartite\|DFS]], [[#7.4 Topological Sort (Kahn's BFS and DFS)\|Topological Sort]], [[#7.5 Shortest Paths - Dijkstra and Bellman-Ford\|Dijkstra's Algorithm]] | - [ ]  |
| 8   | [[#Chapter 8 - Deep Dive - Advanced Graphs\|Chapter 8 - Advanced Graphs]]                                       | [[#8.1 Disjoint Set Union (Union-Find)\|Union Find]], [[#8.2 Minimum Spanning Tree - Kruskal vs Prim\|Minimum Spanning Tree]], SCC, Floyd-Warshall                                                                                                                          | - [ ]  |
| 9   | [[#Chapter 9 - Backtracking and Combinatorics\|Chapter 9 - Backtracking]]                                       | Subsets, Permutations, N-Queens                                                                                                                                                                                                                                             | - [ ]  |
| 10  | [[#Chapter 10 - Deep Dive - Dynamic Programming (Part 1)\|Chapter 10 - Dynamic Programming Part 1]]             | 1D/2D DP, Knapsack, LIS                                                                                                                                                                                                                                                     | - [ ]  |
| 11  | [[#Chapter 11 - Deep Dive - Advanced Dynamic Programming (Part 2)\|Chapter 11 - Dynamic Programming Part 2]]    | String DP, Tree DP, MCM, [[#11.4 Bitmask DP - Subsets as Integers\|Bitmask DP]]                                                                                                                                                                                             | - [ ]  |
| 12  | [[#Chapter 12 - Binary Search and Sorting (Added Chapter)\|Chapter 12 - Binary Search & Sorting]]               | ⭐ *Added:* [[#12.2 Binary Search on Answer\|Binary Search on Answer]], sorting internals                                                                                                                                                                                    | - [ ]  |
| 13  | [[#Chapter 13 - Interview Playbook and Master Cheatsheet\|Chapter 13 - Interview Playbook & Master Cheatsheet]] | ⭐ *Added:* communication, templates, final pattern map                                                                                                                                                                                                                      | - [ ]  |

> [!info] How to use this in Obsidian
> 1. Drop this file into your vault. Use the **Outline** pane to jump between chapters.
> 2. Every chapter and pattern link in this dashboard (and the pattern names throughout the text) jumps to its section inside this file. Each chapter also has a **Back to Dashboard** link under its title.
> 3. Tick the checkboxes above as you complete each chapter (checkboxes in tables render in Reading view only; copy to a task list if you prefer).
> 4. Use the **spaced repetition** plugin or the "Revisit" protocol in Chapter 13.

### Learning Roadmap

```mermaid
flowchart LR
    A["Ch0 Foundations"] --> B["Ch1 Arrays + Core Patterns"]
    B --> C["Ch2 Strings / Hashing / Math"]
    C --> D["Ch3 Lists / Stacks / Queues"]
    D --> E["Ch4 Trees & BST"]
    E --> F["Ch5 Tries / Seg / BIT"]
    E --> G["Ch6 Heaps & Greedy"]
    C --> M["Ch12 Binary Search & Sorting"]
    M --> G
    G --> H["Ch7 Graphs I"]
    E --> H
    H --> I["Ch8 Graphs II"]
    D --> J["Ch9 Backtracking"]
    J --> K["Ch10 DP I"]
    K --> L["Ch11 DP II"]
    I --> N["Ch13 Playbook"]
    L --> N
    F --> N
```

### Pattern Frequency in FAANG Interviews (approximate)

```mermaid
pie showData
    title "Where interview problems come from (rough share)"
    "Arrays / Strings / Hashing" : 28
    "Trees / Graphs (BFS, DFS)" : 24
    "Dynamic Programming" : 14
    "Linked List / Stack / Queue" : 10
    "Heap / Greedy / Intervals" : 9
    "Binary Search" : 6
    "Backtracking" : 5
    "Design (LRU, Trie, etc.)" : 4
```

> [!note]
> The percentages are a *study-weighting heuristic* based on commonly reported question distributions, not official statistics.

---

# Chapter 0 - Foundations and Pattern Recognition

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] Goal of this chapter
> Before any data structure: learn to (1) estimate **Big-O from constraints**, (2) read a problem statement like a detective, (3) follow a repeatable **interview protocol**.

## 0.1 Big-O Cheat Table

| Complexity | Name | Example | Max `n` (≈1 sec, Java) |
|-----------|------|---------|-----------|
| O(1) | Constant | Array index, `HashMap.get` (avg) | any |
| O(log n) | Logarithmic | Binary search, heap push | 10^18 |
| O(n) | Linear | Single pass, [[#1.2 Sliding Window Pattern\|Sliding Window]] | 10^7–10^8 |
| O(n log n) | Linearithmic | Sort, heap-based [[#6.1 PriorityQueue - Min-Heap, Max-Heap, Custom Comparators\|Top K Elements]] | 10^6 |
| O(n²) | Quadratic | Nested loops, 2D DP | 5·10^3 |
| O(n³) | Cubic | Floyd–Warshall, MCM DP | 400–500 |
| O(2ⁿ) | Exponential | Subsets, [[#11.4 Bitmask DP - Subsets as Integers\|Bitmask DP]] | 20–25 |
| O(n!) | Factorial | Permutations | 10–11 |

![Asymptotic Time Complexity Growth Hierarchy (Increasing Order)](assets/big_o_time_complexity_chart.png)

> [!info] Strictly Increasing Growth Hierarchy ($\text{Fastest} \to \text{Slowest}$)
> $$O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(n^3) < O(2^n) < O(n!)$$
> Observe on the log-log panel how fast the **$10^8$ ops (~1 sec Java TLE wall)** is crossed: factorial ($n \approx 11$), exponential ($n \approx 26$), cubic ($n \approx 464$), and quadratic ($n = 10^4$), whereas $O(n \log n)$ and below handle millions cleanly.

## 0.2 The Constraint Algorithm Decoder

> [!tip] Pattern Match (the single most useful table in this guide)
> Look at the **constraint on n** *first*. It tells you the intended complexity, which narrows the algorithm family before you read the story.

| Constraint on `n` | Intended complexity | Think about…                                                                                                                            |
| ----------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| n ≤ 10            | O(n!)               | Permutations, brute-force [[#9.1 The Backtracking Template\|Backtracking]]                                                              |
| n ≤ 20–25         | O(2ⁿ · n)           | Subsets, [[#11.4 Bitmask DP - Subsets as Integers\|Bitmask DP]], meet-in-the-middle                                                     |
| n ≤ 100           | O(n⁴) / O(n³)       | Floyd–Warshall, interval/MCM DP                                                                                                         |
| n ≤ 1,000–5,000   | O(n²)               | 2D DP, LCS, edit distance, all-pairs                                                                                                    |
| n ≤ 10⁵           | O(n log n)          | Sort, heap, binary search, [[#5.4 Segment Trees and Fenwick Trees\|Segment Tree]], [[#8.1 Disjoint Set Union (Union-Find)\|Union Find]] |
| n ≤ 10⁶–10⁷       | O(n)                | Hash map, two pointers, prefix sum, [[#2.4 Math - GCD, Sieve, Fast Power\|Sieve of Eratosthenes]]                                       |
| n ≤ 10¹⁸          | O(log n)            | Math, binary search on answer, fast exponentiation                                                                                      |

## 0.3 Keyword Pattern Detector

```mermaid
flowchart TD
    S["Read the problem"] --> Q1{"Sorted array<br/>or sortable?"}
    Q1 -- "yes, find pair/triplet" --> TP["Two Pointers"]
    Q1 -- "yes, find value / min-max feasibility" --> BS["Binary Search"]
    S --> Q2{"Contiguous subarray<br/>or substring?"}
    Q2 -- "sum / count / longest / shortest" --> Q2a{"All values positive<br/>or window rule monotone?"}
    Q2a -- yes --> SW["Sliding Window"]
    Q2a -- "no (negatives)" --> PS["Prefix Sum + HashMap"]
    S --> Q3{"Top K / Kth largest /<br/>stream median?"}
    Q3 --> HP["Heap"]
    S --> Q4{"All combinations /<br/>permutations / subsets?"}
    Q4 --> BT["Backtracking"]
    Q4 -- "count or optimum only,<br/>overlapping subproblems" --> DP["Dynamic Programming"]
    S --> Q5{"Graph / grid /<br/>dependencies / connectivity?"}
    Q5 -- "shortest unweighted" --> BFS["BFS"]
    Q5 -- "weighted non-negative" --> DJ["Dijkstra"]
    Q5 -- "ordering / prerequisites" --> TS["Topological Sort"]
    Q5 -- "dynamic connectivity / groups" --> UF["Union Find"]
    S --> Q6{"Next greater / smaller /<br/>span / histogram?"}
    Q6 --> MS["Monotonic Stack"]
    S --> Q7{"Prefix search /<br/>autocomplete / word dictionary?"}
    Q7 --> TR["Trie"]
    S --> Q8{"Cycle in list /<br/>middle / k-th from end?"}
    Q8 --> FS["Fast & Slow Pointers"]
```

| Phrase in problem                               | Reach for                                                                                             |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| "subarray sum equals k" (with negatives)        | [[#1.1 Prefix Sum Pattern\|Prefix Sum]] + `HashMap`                                                   |
| "longest substring with at most k…"             | Dynamic [[#1.2 Sliding Window Pattern\|Sliding Window]]                                               |
| "minimum window containing…"                    | Dynamic [[#1.2 Sliding Window Pattern\|Sliding Window]] + frequency map                               |
| "kth largest / smallest / most frequent"        | [[#6.1 PriorityQueue - Min-Heap, Max-Heap, Custom Comparators\|Top K Elements]] (heap) or Quickselect |
| "minimum number of steps / moves"               | [[#7.2 BFS - Shortest Path in Unweighted Graphs and Multi-Source BFS\|BFS]]                           |
| "number of ways / count paths"                  | DP                                                                                                    |
| "return all possible…"                          | [[#9.1 The Backtracking Template\|Backtracking]]                                                      |
| "next greater element", "daily temperatures"    | [[#3.3 Monotonic Stack\|Monotonic Stack]]                                                             |
| "in-place, O(1) extra space, sorted"            | [[#1.3 Two Pointers Pattern\|Two Pointers]]                                                           |
| "prerequisites", "build order", "dependencies"  | [[#7.4 Topological Sort (Kahn's BFS and DFS)\|Topological Sort]]                                      |
| "connected", "merge accounts", "redundant edge" | [[#8.1 Disjoint Set Union (Union-Find)\|Union Find]]                                                  |
| "minimise the maximum" / "maximise the minimum" | [[#12.2 Binary Search on Answer\|Binary Search on Answer]]                                            |
| "design a cache / O(1) get and put"             | `HashMap` + doubly linked list ([[#2.3 LRU Cache with LinkedHashMap (and from scratch)\|LRU Cache]])  |
| "median of a stream"                            | [[#6.2 Two Heaps - Median of a Data Stream\|Two Heaps]]                                               |
| "intervals", "meeting rooms", "overlap"         | Sort + greedy / sweep line                                                                            |

## 0.4 The 6-Step Interview Protocol (use every time)

```mermaid
flowchart LR
    A["1 Clarify<br/>inputs, edge cases, constraints"] --> B["2 Brute force<br/>state it + its Big-O"]
    B --> C["3 Spot the bottleneck<br/>and map to a pattern"]
    C --> D["4 Optimise<br/>and say the new Big-O"]
    D --> E["5 Code<br/>clean, named variables"]
    E --> F["6 Test<br/>dry-run + edge cases"]
```

> [!warning] Common Candidate Mistakes
> - Jumping to code in the first 60 seconds.
> - Not asking about **duplicates, negatives, empty input, integer overflow**.
> - Silent coding. Narrate your reasoning; the interviewer grades *communication* too.
> - Not dry-running with a tiny example before saying "done".

## 0.5 Java Toolbox You Must Know Cold

> [!info] Java API quick reference
> ```java
> // Primitive arrays vs collections
> int[] a = new int[n];                    // contiguous, 0-initialised
> List<Integer> list = new ArrayList<>();  // boxed, resizes by 1.5x
> Map<Integer,Integer> map = new HashMap<>();
> Deque<Integer> stack = new ArrayDeque<>();   // use for Stack AND Queue
> PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[0], y[0]));
>
> // Sorting
> Arrays.sort(a);                                      // dual-pivot quicksort (primitives)
> Arrays.sort(objs, Comparator.comparingInt(o -> o.x)); // TimSort (objects, stable)
>
> // Safe midpoint & overflow
> int mid = lo + (hi - lo) / 2;      // NOT (lo + hi) / 2
> long big = (long) a * b;           // cast BEFORE multiply
> ```

> [!bug] Classic Java Traps — Expanded Reference Matrix & JVM Root Causes
> Keep the original 7 pitfalls (#1–#7) plus the high-frequency FAANG JVM/collections traps (#8–#14) in one table:
>
> | # | Trap / Buggy Pattern | What Actually Happens Under the Hood (Root Cause) | Interview Consequence | Safe Production Fix |
> |---|---|---|---|---|
> | **1** | `Integer a = 1000, b = 1000; a == b` | JLS caches autoboxed `Integer` instances ONLY for **-128..127** (`IntegerCache`); `1000` allocates two distinct heap objects, and `==` compares **heap addresses** | Works on small tests (`[1, 2]`), silently returns **`false`** on values $\ge 128$ (`TLE`/`WA` in Two-Sum/Maps) | Use **`Objects.equals(a, b)`**, `a.equals(b)`, or unbox with `.intValue()` |
> | **2** | `(a, b) -> a - b` in Comparator | Signed 32-bit two's-complement wraparound: `(-2_000_000_000) - 2_000_000_000 = +294_967_296 > 0`! Breaks antisymmetry & transitivity | Wrong sort order, corrupted heap, or **`IllegalArgumentException: Comparison method violates its general contract`** in TimSort | Use **`Integer.compare(a, b)`** or `Comparator.comparingInt(...)` |
> | **3** | `Arrays.asList(new int[]{1,2})` | Java generics cannot hold primitive `int`; compiler treats the entire `int[]` as a single `T` argument → **`List<int[]>` of size 1** (also fixed-size backed by array!) | Type compile error or iterating length 1; calling `.add()` throws **`UnsupportedOperationException`** | Use `Arrays.stream(a).boxed().toList()` (Java 16+) or loop into `new ArrayList<>()` |
> | **4** | `new Stack<>()` or `LinkedList` queue | `Stack` extends JDK 1.0 `Vector`: every `push/pop/peek` acquires a **`synchronized` monitor lock** & leaks `.get(i)`. `LinkedList` allocates a ~24B `Node` object per item | Lock overhead + random heap pointer chasing destroys CPU L1/L2 cache locality | Use **`Deque<T> dq = new ArrayDeque<>()`** (unsynchronized circular array) |
> | **5** | `ArrayDeque` `null` or unboxing `poll()` | `ArrayDeque` uses `null` internally to signal an empty slot; `int x = q.poll()` triggers silent auto-unboxing `(Integer) null -> .intValue()` | **`NullPointerException`** on `offer(null)` OR unboxing `poll()`/`peek()` on empty queue/map | Never insert `null` into `ArrayDeque`; check `peek() != null` before unboxing |
> | **6** | `list.remove(x)` inside `for-each` | Mutating outside the active iterator desynchronizes `modCount != expectedModCount` inside `Itr.next()` | Immediate fail-fast **`ConcurrentModificationException`** | Use `Iterator.remove()`, **`list.removeIf(...)`**, or collect removals separately |
> | **7** | `s += ch` (`String` `+` loop) | `String` is immutable (`final byte[]`); iteration `i` copies `i` existing bytes → $\sum_{i=1}^N i = \Theta(N^2)$ copies + $N$ GC objects | $N = 10^5$ does ~$5 \times 10^9$ byte copies (**TLE** + heavy GC pause) | Use **`StringBuilder sb = new StringBuilder(n)`** ($O(N)$ amortized) |
> | **8** | Mutable keys or missing `equals/hashCode` | `HashMap` computes bucket index from `hashCode()` at `put()` time; mutating a key field changes its hash while leaving it stranded in the old bucket; missing `hashCode()` falls back to memory address equality | `map.containsKey(key)` returns **`false`** even though the key is inside the map! | Make map keys **immutable** (e.g., Java `record`) and always pair `equals` + `hashCode` |
> | **9** | `res.add(path)` / `Arrays.fill(dp2d, row)` | Stores references pointing to the **exact same mutable heap list/array** rather than copies | Final result holds `[[], [], ...]` after backtracking unchooses; changing `dp[0][c]` mutates every row `dp[r][c]`! | Snapshot with **`new ArrayList<>(path)`**; fill 2D rows with a `for` loop |
> | **10** | `(lo + hi) / 2`, negative `%`, `a * b` | Signed `int` overflow above $2^{31}-1$ (`2_147_483_647`); Java `%` preserves dividend **negative sign** (`-3 % 2 == -1`); multiplying before casting overflows inside `int` first | Negative `mid` crash (`ArrayIndexOutOfBoundsException`), invalid hash/DP bucket index `-1` | Write **`lo + (hi - lo) / 2`** (or `(lo + hi) >>> 1`), **`((x % M) + M) % M`**, `(long) a * b` |
> | **11** | Iterating `PriorityQueue` / `pq.remove(obj)` | `PriorityQueue` only guarantees heap-property (`parent <= children`), **not** sorted array order; `remove(obj)` scans linearly | Iterating produces unsorted order; calling `pq.remove(val)` in a loop degrades $O(N \log N) \to \Theta(N^2)$ **TLE** | Always drain via `while (!pq.isEmpty()) pq.poll()`; use **lazy deletion** (`Map`) or `TreeSet` |
> | **12** | `List<Integer>.remove(i)` ambiguity | Overloaded `remove(int index)` beats `remove(Object o)` when given primitive `int` | Deletes the element AT index `i` (or throws `IndexOutOfBoundsException`) instead of value `i` | Call **`list.remove(Integer.valueOf(i))`** to remove by value |
> | **13** | Recursive DFS depth $\sim 10^5$ | HotSpot JVM defaults thread call stack to ~512 KB–1 MB (~10k–20k frames max) | Sudden **`StackOverflowError`** on skewed trees or path chains | Convert deep DFS to iterative **`ArrayDeque`** (`O(H)` on heap, bounded only by RAM) |
> | **14** | Naive `double` compare (`==`, `a - b`) | IEEE-754 binary floating-point rounding (`0.1 + 0.2 = 0.30000000000000004`), `+0.0` vs `-0.0`, `NaN` comparisons return `false` | Broken Binary Search loop, wrong collinearity checks, TimSort `NaN` contract violations | Compare with **`Double.compare(a, b)`**, tolerance `Math.abs(a - b) < 1e-9`, or cross-product `long` math |
>
> **Deep-Dive: Code Proofs Showing *Why* the Top JVM Traps Break**
> ```java
> // Trap #1 & #2: Boxing cache + Overflow in comparators
> Integer x = 127, y = 127;   // x == y is TRUE  (both point to cached IntegerCache.cache[127 + 128])
> Integer p = 128, q = 128;   // p == q is FALSE (2 distinct heap objects! Always use p.equals(q))
> int a = -2_000_000_000, b = 1_000_000_000;
> // BAD:  a - b == +1_294_967_296 (> 0!) -> falsely claims a > b!
> // GOOD: Integer.compare(a, b) == -1   -> overflow-proof three-way branch.
>
> // Trap #9: Aliasing bugs in 2D arrays & backtracking
> int[][] bad = new int[3][4];
> Arrays.fill(bad, new int[4]);          // WRONG! bad[0] == bad[1] == bad[2] (same object!)
> for (int[] row : bad) Arrays.fill(row, -1); // CORRECT! Each row keeps its distinct heap array.
>
> // Trap #10: Negative modulo wraparound in Rolling Hash / Prefix Remainder LC 974
> int modBucket = ((-3 % 5) + 5) % 5;    // -> 2 (plain -3 % 5 gives -3 -> array crash!)
>
> // Trap #12: List<Integer> overload trap
> List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
> nums.remove(1);                        // removes INDEX 1 (value 20), NOT value 1!
> nums.remove(Integer.valueOf(10));      // removes VALUE 10 safely.
> ```

---

# Chapter 1 - Array Fundamentals and The Core Patterns

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> Memory layout of arrays • [[#1.1 Prefix Sum Pattern|Prefix Sum]] & Difference Arrays • [[#1.2 Sliding Window Pattern|Sliding Window]] (fixed & dynamic) • [[#1.3 Two Pointers Pattern|Two Pointers]] • ⭐ bonus: [[#1.4 Bonus - Kadane's Algorithm|Kadane's Algorithm]] & Dutch National Flag

## 1.0 Memory Layout of Arrays in Java

### Core Concept and Analogy
An array is a **row of numbered lockers of identical size, built side-by-side in one block**. Because every locker is the same size and they are adjacent, the address of locker `i` is computed instantly:

`address(i) = base + i × elementSize` → **O(1) random access**.

### JVM Memory Picture

```mermaid
flowchart LR
    subgraph STACK["Stack frame"]
        R["int[] arr<br/>reference (4 B compressed / 8 B)"]
    end
    subgraph HEAP["Heap — one contiguous block"]
        H["Object header<br/>12 B"] --> L["length<br/>4 B"] --> E0["arr[0]<br/>4 B"] --> E1["arr[1]<br/>4 B"] --> E2["arr[2]<br/>4 B"] --> E3["arr[3]<br/>4 B"]
    end
    R --> H
```

**`int[]` vs `Integer[]` vs `ArrayList<Integer>`**

```mermaid
flowchart TB
    subgraph P["int[4] — ~32 bytes total"]
        p0["1"] --- p1["2"] --- p2["3"] --- p3["4"]
    end
    subgraph B["Integer[4] — ~16 B array + 4 x 16 B objects = ~80 B"]
        b0["ref"] --> o0["Integer 1"]
        b1["ref"] --> o1["Integer 2"]
        b2["ref"] --> o2["Integer 3"]
        b3["ref"] --> o3["Integer 4"]
    end
```

| Aspect | `int[]` | `Integer[]` / `ArrayList<Integer>` |
|---|---|---|
| Storage | values inline | references → separate heap objects |
| Size per element | 4 B | 4 B ref + 16 B `Integer` object (compressed oops) |
| CPU cache locality | ✅ excellent (prefetcher friendly) | ❌ pointer chasing |
| GC pressure | none | high (many small objects) |
| Default value | `0` | `null` (unboxing `null` → `NullPointerException`) |

> [!tip] Why this matters in interviews
> Iterating a 2D array **row-by-row** is much faster than column-by-column because rows are contiguous in memory. A Java `int[][]` is an *array of references to row arrays* (not one flat block), so rows are contiguous individually but not with each other.

> [!info] Java API — `Arrays` utility
> | Method | Purpose | Complexity |
> |---|---|---|
> | `Arrays.sort(int[])` | Dual-Pivot Quicksort | O(n log n) avg, O(n²) worst (rare) |
> | `Arrays.sort(T[], cmp)` | TimSort, **stable** | O(n log n) worst |
> | `Arrays.fill(a, v)` | Fill | O(n) |
> | `Arrays.copyOf / copyOfRange` | Copy (O(n)) | O(n) |
> | `Arrays.binarySearch(a, key)` | Needs sorted input; returns `-(insertionPoint)-1` if absent | O(log n) |
> | `Arrays.equals / deepEquals` | Content equality (`==` compares references!) | O(n) |
> | `Arrays.toString / deepToString` | Debug printing | O(n) |
> | `Arrays.stream(a).sum()/max()` | Streams over primitives | O(n) |

```java
import java.util.Arrays;

public class ArrayBasics {
    public static void main(String[] args) {
        int[] a = {5, 2, 9, 1};
        int[][] grid = new int[3][4];          // 3 rows, each a separate int[4]
        int[][] jagged = new int[3][];         // rows can differ in length
        jagged[0] = new int[]{1};
        jagged[1] = new int[]{1, 2};

        int[] copy = Arrays.copyOf(a, a.length);   // independent copy
        int[] alias = a;                           // SAME object (alias)
        alias[0] = 99;
        System.out.println(a[0] + " " + copy[0]);  // 99 5

        // 2D arrays: deep copy needs per-row copy
        int[][] deep = new int[grid.length][];
        for (int i = 0; i < grid.length; i++) deep[i] = grid[i].clone();

        // Sort array of intervals by start, then end (SAFE comparator)
        int[][] intervals = {{3, 5}, {1, 9}, {1, 2}};
        Arrays.sort(intervals, (x, y) -> x[0] != y[0]
                ? Integer.compare(x[0], y[0])
                : Integer.compare(x[1], y[1]));
        System.out.println(Arrays.deepToString(intervals)); // [[1, 2], [1, 9], [3, 5]]
    }
}
```

**Walkthrough**
- `new int[3][4]` allocates 1 outer array of 3 references plus 3 inner arrays. This is why `grid[i].clone()` per row is needed for a real deep copy.
- `alias = a` copies the **reference**; both names point at one heap object.
- The comparator uses `Integer.compare` instead of subtraction to avoid overflow. Sorting `int[][]` uses TimSort (objects) → stable.

### Complexity
| Operation | Time |
|---|---|
| Access / update by index | O(1) |
| Search unsorted / sorted | O(n) / O(log n) |
| Insert / delete at middle | O(n) (shifting) |
| Append to `ArrayList` | amortised O(1), worst O(n) on resize |

> [!info] Evolutionary Leap: Static Array → Dynamic Array (`ArrayList`) & Amortized $O(1)$ Proof
> **The Bottleneck of Static Arrays (`int[]`):** You must commit to a fixed capacity upfront. Too small causes buffer overflow; too large wastes contiguous RAM.
>
> **How `ArrayList<E>` Solves It (`newCap = oldCap + (oldCap >> 1)` = 1.5× Growth in HotSpot JDK):**
> - **Why not grow by `+1` or `+C` (fixed chunk)?** Appending $N$ elements while resizing every $C$ steps copies $C + 2C + 3C + \dots + N \approx \frac{N^2}{2C} = \Theta(N^2)$ total elements → $\Theta(N)$ amortized per `add()`!
> - **Why multiply by $1.5\times$ (geometric growth)?** Resizing occurs at sizes $c, 1.5c, 1.5^2 c, \dots, N$. Total elements copied across *all* resizes sum to a geometric series: $\sum_{k=0}^{\log_{1.5} N} 1.5^k = \frac{1.5N - 1}{1.5 - 1} \le 3N$. Dividing $3N$ copy operations across $N$ insertions costs at most **3 copies per element → $O(1)$ amortized**.
> - **Why $1.5\times$ instead of $2\times$ in Java?** $1.5\times$ wastes at most $33\%$ unused tail memory vs. $50\%$, and frees previous chunks that can eventually coalesce to hold the next allocation block. Note also JVM cost: `int[]` takes 4 bytes/element densely packed in L1/L2 cache, whereas `ArrayList<Integer>` stores an array of 4-byte references pointing to heap-allocated `Integer` objects (16 bytes each = ~20 bytes total + pointer chasing).

---

## 1.1 Prefix Sum Pattern

### 0. The Evolutionary Journey: From $O(N^2)$ Brute Force to $O(N)$ Array Patterns
Before reaching `[[#1.1 Prefix Sum Pattern|Prefix Sum]]`, `[[#1.2 Sliding Window Pattern|Sliding Window]]`, or `[[#1.3 Two Pointers Pattern|Two Pointers]]`, every subarray or pair problem starts with a naive nested loop inspecting all $\binom{N}{2}$ ranges or pairs.

```mermaid
flowchart LR
    BF["Brute Force Nested Loops O(N^2)"] -->|"Bottleneck: Recomputes overlapping sums"| PS["Prefix Sum + HashMap O(N) - Exact Sum / Negatives Allowed"]
    BF -->|"Bottleneck: Fixed window / monotone window sum"| SW["Sliding Window O(N) - Positive/Monotone Constraint Only"]
    BF -->|"Bottleneck: Unordered pair scan"| TP["Two Pointers O(N) - Sorted Pairs / Partitioning"]
    PS -->|"Bottleneck: Mutable elements break static prefix O(N) rebuild"| BIT["Fenwick / Segment Tree O(log N) Update + Query"]
```

> [!info] Evolutionary Leap & Bottleneck Analysis
> 1. **Nested Loops ($O(N^2)$ / $O(N \cdot Q)$):** Summing `nums[l..r]` inside every query rescans overlapping elements repeatedly.
> 2. **[[#1.1 Prefix Sum Pattern|Prefix Sum]] ($O(N)$ build, $O(1)$ query):** Precomputes cumulative sums so `sum(l..r) = pref[r+1] - pref[l]`. Combined with a `HashMap`, it counts subarrays with sum $K$ even when elements are **negative** (where Sliding Window breaks!).
> 3. **Static Prefix Sum Bottleneck:** If elements mutate dynamically between queries, rebuilding `pref[]` costs $O(N)$ per write—motivating `[[#5.4 Segment Trees and Fenwick Trees|Fenwick & Segment Trees]]` ($O(\log N)$ write & query).

### 0.1 Side-by-Side Comparison Matrix: Array Pattern Selection (Prefix Sum vs. Sliding Window vs. Two Pointers)
| Dimension | Nested Brute Force | [[#1.1 Prefix Sum Pattern\|Prefix Sum (+ HashMap)]] | [[#1.2 Sliding Window Pattern\|Sliding Window]] | [[#1.3 Two Pointers Pattern\|Two Pointers]] |
|---|---|---|---|---|
| **Time / Query** | $O(N^2)$ / $O(N)$ per query | $O(N)$ build, $O(1)$ per query | $O(N)$ single pass (each idx $\le 2\times$) | $O(N)$ after optional $O(N \log N)$ sort |
| **Extra Space** | $O(1)$ | $O(N)$ (`pref[]` / `HashMap`) | $O(1)$ to $O(K)$ (freq array/map) | $O(1)$ |
| **Handles Negative Numbers?** | Yes | **Yes** (`prefixSum - k` still unique) | **No** for sum constraints (non-monotonic!) | Only for fixed target on sorted data |
| **Static vs. Dynamic Array** | Static / Dynamic | **Static** (no mid-stream mutations) | Static stream / single scan | Static / In-place mutation |
| **Core Winning Signal** | $N \le 2000$ fallback | Subarray sum = $K$ with negatives, 2D matrix sum, immutable range queries | Contiguous subarray/substring, positive/count monotone constraint | Pair sum on sorted array, palindrome, in-place dedup/partition, trapped water |

### 0.2 Code Evolution: $O(N^2)$ Brute Force → Prefix Sum + Map (vs. Where Sliding Window Breaks)
```java
// Stage 1: Brute Force — O(N^2) time, O(1) space
// Bottleneck: Recomputes overlapping slices nums[i..j] from scratch on every start index.
int countBrute(int[] nums, int k) {
    int count = 0;
    for (int i = 0; i < nums.length; i++) {
        int sum = 0;
        for (int j = i; j < nums.length; j++) {
            sum += nums[j];
            if (sum == k) count++;
        }
    }
    return count;
}

// Stage 2: Sliding Window — O(N) ONLY when all nums[i] >= 0!
// WHY IT FAILS WITH NEGATIVES: Suppose nums = [2, -1, 2], k = 3.
// Window [2, -1] has sum 1 < 3; adding 2 gives 3 (valid). Even worse: for [3, 4, -7, 3, 1], k = 3,
// once sum > k shrinking left assumes sum drops — FALSE if nums[left] is negative (-7 increases sum!).

// Stage 3: Prefix Sum + HashMap — O(N) time, O(N) space (Negatives Allowed!)
// Insight: sum(l..r) == k  <=>  pref[r] - pref[l-1] == k  <=>  count prior pref == pref[r] - k.
int countPrefixMap(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    freq.put(0, 1);                             // empty prefix sum = 0 before index 0
    int pref = 0, count = 0;
    for (int x : nums) {
        pref += x;
        count += freq.getOrDefault(pref - k, 0); // O(1) lookup replaces inner loop
        freq.put(pref, freq.getOrDefault(pref, 0) + 1);
    }
    return count;
}
```

### 1. Core Concept and Real-World Analogy
A [[#1.1 Prefix Sum Pattern|Prefix Sum]] array stores the **running total** up to each index.

> 🛣️ **Highway mile-markers:** if you know the odometer reading at each exit, the distance between exit 3 and exit 7 is just `reading[7] − reading[3]`. You never re-drive the road.

```
index:      0   1   2   3   4   5
nums:       3   1   4   1   5   9
prefix[i+1]: 0   3   4   8   9  14  23     (prefix has n+1 slots, prefix[0] = 0)

sum(l..r) = prefix[r+1] - prefix[l]
```

```mermaid
flowchart LR
    P0["P0 = 0"] --> P1["P1 = 3"] --> P2["P2 = 4"] --> P3["P3 = 8"] --> P4["P4 = 9"] --> P5["P5 = 14"] --> P6["P6 = 23"]
    P6 -. "sum(2..4) = P5 - P2 = 14 - 4 = 10" .-> P2
```

### 2. Pattern Recognition
> [!tip] Pattern Match — use Prefix Sum when you see
> - "**sum of subarray / range**" asked **many times** (queries) on a static array
> - "**number of subarrays with sum equal to k**" — especially with **negative numbers** (window won't work)
> - "**divisible by k**", "**equal number of 0s and 1s**" (map 0→-1, then sum = 0)
> - "**product of array except self**" (prefix & suffix products)
> - "**range update, one read at the end**" (e.g., bookings, car pooling) → **Difference Array**
> - Equal-prefix-sum tricks → "**pivot index**", "**split array**"

> [!warning] Prefix Sum vs Sliding Window
> If the array has **negative numbers** and asks for a *target sum*, [[#1.2 Sliding Window Pattern|Sliding Window]] **fails** (shrinking doesn't monotonically reduce the sum). Use Prefix Sum + `HashMap`.

### 3. Java Implementation and Methods
- **Standard:** `long[] prefix = new long[n + 1];` (use `long` — sums overflow `int` quickly).
- **Custom hash map form:** `Map<Long, Integer> seen` of `prefixValue → count` for "subarray sum = k".
- **Memory:** `long[]` is 8 B/element, contiguous. A `HashMap<Long,Integer>` costs ≈ 48–64 B per entry (Node 32 B + boxed Long 16 B + boxed Integer 16 B). For huge n prefer sorting / coordinate compression if allowed.

### 4. Clean Code and Walkthrough

```java
import java.util.*;

/** Immutable range-sum queries in O(1) after O(n) build. LC 303 */
class NumArray {
    private final long[] prefix;

    public NumArray(int[] nums) {
        prefix = new long[nums.length + 1];           // prefix[0] = 0 sentinel
        for (int i = 0; i < nums.length; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }

    /** inclusive [left, right] */
    public int sumRange(int left, int right) {
        return (int) (prefix[right + 1] - prefix[left]);
    }
}

/** Subarray Sum Equals K — works with negatives. LC 560 */
class SubarraySum {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        freq.put(0, 1);                    // empty prefix: handles subarrays starting at index 0
        int running = 0, count = 0;
        for (int x : nums) {
            running += x;
            // if (running - k) was seen before, each occurrence is a subarray ending here with sum k
            count += freq.getOrDefault(running - k, 0);
            freq.merge(running, 1, Integer::sum);
        }
        return count;
    }
}

/** 2D prefix sum. LC 304 */
class NumMatrix {
    private final int[][] p;
    public NumMatrix(int[][] m) {
        int R = m.length, C = m[0].length;
        p = new int[R + 1][C + 1];
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++)
                p[r + 1][c + 1] = m[r][c] + p[r][c + 1] + p[r + 1][c] - p[r][c]; // inclusion-exclusion
    }
    public int sumRegion(int r1, int c1, int r2, int c2) {
        return p[r2 + 1][c2 + 1] - p[r1][c2 + 1] - p[r2 + 1][c1] + p[r1][c1];
    }
}

/** Difference Array: add `val` to range [l, r] in O(1); rebuild at end. LC 1109 */
class DifferenceArray {
    public int[] corpFlightBookings(int[][] bookings, int n) {
        int[] diff = new int[n + 2];
        for (int[] b : bookings) {
            diff[b[0]] += b[2];            // start adding at b[0]
            diff[b[1] + 1] -= b[2];        // stop adding after b[1]
        }
        int[] res = new int[n];
        int run = 0;
        for (int i = 1; i <= n; i++) {
            run += diff[i];
            res[i - 1] = run;
        }
        return res;
    }
}
```

**Line-by-line logic**
- `prefix[0] = 0` is the *sentinel* so `sumRange(0, r)` doesn't need a special case.
- **Subarray Sum = K:** if `prefix[j] − prefix[i] = k` then `prefix[i] = prefix[j] − k`. So at each `j` we ask "how many earlier prefixes equal `running − k`?" `freq.put(0,1)` represents the empty prefix.
- **2D prefix:** add top and left rectangles, subtract the doubly counted overlap `p[r][c]`. Query is the reverse: subtract the top and left strips, add back the corner.
- **Difference array:** it's the "inverse" of prefix sum. Marking `+v` at `l` and `-v` at `r+1`, then prefix-summing, applies `+v` to exactly `[l, r]`.

```mermaid
flowchart LR
    subgraph Diff["diff after booking (2..4, +10) on n=6"]
        d1["0"] --- d2["+10"] --- d3["0"] --- d4["0"] --- d5["-10"] --- d6["0"]
    end
    Diff -->|"prefix sum"| Res["0, 10, 10, 10, 0, 0"]
```

### 5. Complexity Analysis
| Variant | Build | Query | Space |
|---|---|---|---|
| 1D prefix | O(n) | O(1) | O(n) |
| 2D prefix | O(RC) | O(1) | O(RC) |
| Subarray sum = k (hash) | O(n) | — | O(n) |
| Difference array | O(n + q) | — | O(n) |

**Optimise:** product-except-self can use O(1) extra space (excluding output) by storing prefix products in the result array and sweeping a suffix product from the right.

### 6. Problem Bank

| Difficulty | Problem (LeetCode) | Key idea |
|---|---|---|
| 🟢 Easy | Running Sum of 1d Array (1480) | Basic prefix |
| 🟢 Easy | Range Sum Query - Immutable (303) | Prefix with sentinel |
| 🟢 Easy | Find Pivot Index (724) | total − left − current == left |
| 🟡 Medium | Subarray Sum Equals K (560) | Prefix + HashMap |
| 🟡 Medium | Product of Array Except Self (238) | Prefix × suffix |
| 🟡 Medium | Contiguous Array (525) | 0→−1, first-seen index map |
| 🟡 Medium | Continuous Subarray Sum (523) | Prefix mod k, gap ≥ 2 |
| 🟡 Medium | Car Pooling (1094) / Corporate Flight Bookings (1109) | Difference array |
| 🔴 Hard | Count of Range Sum (327) | Prefix + merge sort / BIT |
| 🔴 Hard | Maximum Sum of 3 Non-Overlapping Subarrays (689) | Prefix + best-left/best-right DP |

> [!warning] Traps & Edge Cases
> - **Forgetting `freq.put(0, 1)`** → misses subarrays starting at index 0.
> - **Mod with negatives:** `((sum % k) + k) % k` in Java, since `%` can be negative.
> - **`int` overflow** on large sums → use `long`.
> - **Continuous Subarray Sum:** store the *first index* of each remainder, require length ≥ 2; seed `map.put(0, -1)`.
> - **Using sliding window for Subarray Sum = K with negatives** → wrong answers.

---

## 1.2 Sliding Window Pattern

### 0. The Evolutionary Journey: Why Sliding Window Exists & Where It Breaks
- **Predecessor Bottleneck:** Checking every contiguous subarray `nums[i..j]` recomputes overlapping window totals ($O(N \cdot K)$ for fixed window, $O(N^2)$ for variable window).
- **The Evolutionary Insight:** Moving `[left, right]` one step right only adds `nums[right]` and removes `nums[left]`. When shrinking `left` **monotonically improves or restores validity** (e.g., all elements $\ge 0$ so shrinking strictly reduces window sum, or character frequency violations only decrease as `left` advances), neither `left` nor `right` ever moves backward → strictly $O(2N) = O(N)$ time and $O(1)$ / $O(\Sigma)$ space.
- **Hard Boundary (When It Breaks!):** If negative numbers appear in a `"subarray sum <= K"` or `"subarray sum == K"` problem, shrinking `left` might **increase** the sum! That destroys monotonicity and forces you back to **[[#1.1 Prefix Sum Pattern|Prefix Sum + HashMap]]** (exact match) or **Prefix Sum + Monotonic Deque** (shortest subarray with sum $\ge K$ and negatives, LC 862).

### 1. Core Concept and Real-World Analogy
A [[#1.2 Sliding Window Pattern|Sliding Window]] maintains a **contiguous range `[left, right]`** and updates its aggregate incrementally as the window moves, so each element is added once and removed once → O(n).

> 🚂 **Train window seat:** as the train moves, one new scene enters on the right and one old scene leaves on the left. You never re-look at the whole landscape.

```mermaid
flowchart LR
    subgraph W0["Step 1"]
        a0["[2"] --- a1["1"] --- a2["5]"] --- a3["1"] --- a4["3"] --- a5["2"]
    end
    subgraph W1["Step 2: add 1, drop 2"]
        b0["2"] --- b1["[1"] --- b2["5"] --- b3["1]"] --- b4["3"] --- b5["2"]
    end
    W0 --> W1
```

**Two flavours**

```mermaid
flowchart TD
    SW["Sliding Window"] --> F["Fixed size k"]
    SW --> D["Dynamic size"]
    D --> L["Longest valid window<br/>expand always, shrink while INVALID"]
    D --> S["Shortest valid window<br/>expand always, shrink while VALID"]
    D --> AM["Exactly K = atMost(K) - atMost(K-1)"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match — use Sliding Window when you see
> - "**longest / shortest / maximum / minimum** **substring or subarray** such that…"
> - "**contiguous**", "**window of size k**", "**at most k distinct**", "**no repeating**"
> - The constraint is **monotone**: *adding* an element can only make the window "more constrained", *removing* only less (so shrinking from the left is meaningful). Typically **non-negative** numbers or character counts.
> - "**Permutation / anagram in string**" → fixed window with frequency arrays.
> - "**Maximum of each window**" → window + [[#3.4 Queues (FIFO) and Deque Applications|Monotonic Deque]].

### 3. Java Implementation and Methods
- Counts for lowercase letters: `int[26]`; ASCII: `int[128]`/`int[256]` (faster and lighter than `HashMap<Character,Integer>`; no boxing).
- For arbitrary keys: `HashMap<K,Integer>` + `getOrDefault`, `merge`, and **remove the key when count hits 0** (so `map.size()` equals the distinct count).
- Window max/min: `ArrayDeque<Integer>` of **indices** with monotone values.
- **Memory:** `int[128]` ≈ 528 B total; a `HashMap<Character,Integer>` with 50 keys ≈ 3+ KB with boxed objects.

### 4. Clean Code and Walkthrough

**Template A — Fixed window**
```java
/** Max average of subarray of length k. LC 643 */
public double findMaxAverage(int[] nums, int k) {
    long windowSum = 0;
    for (int i = 0; i < k; i++) windowSum += nums[i];   // build first window
    long best = windowSum;
    for (int i = k; i < nums.length; i++) {
        windowSum += nums[i] - nums[i - k];             // slide: add right, drop left
        best = Math.max(best, windowSum);
    }
    return (double) best / k;
}
```

**Template B — Dynamic, LONGEST valid (shrink while invalid)**
```java
/** Longest Substring Without Repeating Characters. LC 3 */
public int lengthOfLongestSubstring(String s) {
    int[] lastSeen = new int[128];            // stores (index + 1); 0 means never seen
    int best = 0, left = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        left = Math.max(left, lastSeen[c]);   // jump left past previous occurrence
        best = Math.max(best, right - left + 1);
        lastSeen[c] = right + 1;
    }
    return best;
}

/** Longest Substring with At Most K Distinct (generic template). LC 340 */
public int longestKDistinct(String s, int k) {
    Map<Character, Integer> cnt = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        cnt.merge(s.charAt(right), 1, Integer::sum);         // EXPAND
        while (cnt.size() > k) {                             // INVALID -> SHRINK
            char out = s.charAt(left++);
            if (cnt.merge(out, -1, Integer::sum) == 0) cnt.remove(out);
        }
        best = Math.max(best, right - left + 1);             // window is valid here
    }
    return best;
}
```

**Template C — Dynamic, SHORTEST valid (shrink while valid)**
```java
/** Minimum Size Subarray Sum (positives only). LC 209 */
public int minSubArrayLen(int target, int[] nums) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < nums.length; right++) {
        sum += nums[right];
        while (sum >= target) {                 // VALID -> try to shrink
            best = Math.min(best, right - left + 1);
            sum -= nums[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}

/** Minimum Window Substring. LC 76 */
public String minWindow(String s, String t) {
    if (t.length() > s.length()) return "";
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length();                   // how many required chars are still missing
    int left = 0, bestLen = Integer.MAX_VALUE, bestStart = 0;
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)]-- > 0) missing--;   // this char was actually needed
        while (missing == 0) {                         // window contains all of t
            if (right - left + 1 < bestLen) { bestLen = right - left + 1; bestStart = left; }
            if (++need[s.charAt(left++)] > 0) missing++;  // dropped a needed char
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

**Template D — Exactly K via atMost**
```java
/** Subarrays with K Different Integers. LC 992 */
public int subarraysWithKDistinct(int[] nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}
private int atMost(int[] nums, int k) {
    Map<Integer, Integer> cnt = new HashMap<>();
    int left = 0, res = 0;
    for (int right = 0; right < nums.length; right++) {
        cnt.merge(nums[right], 1, Integer::sum);
        while (cnt.size() > k) {
            if (cnt.merge(nums[left], -1, Integer::sum) == 0) cnt.remove(nums[left]);
            left++;
        }
        res += right - left + 1;     // every window ending at `right` with start in [left, right] is valid
    }
    return res;
}
```

**Template E — Window maximum with a monotonic deque**
```java
/** Sliding Window Maximum. LC 239 */
public int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();      // indices, values strictly decreasing
    for (int i = 0; i < n; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();     // out of window
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast(); // dominated
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
```

**Walkthrough highlights**
- **Longest vs shortest:** for *longest*, record the answer **after** restoring validity; for *shortest*, record the answer **inside** the shrink loop while still valid.
- `lastSeen[c] = right + 1` stores index+1 so `0` can mean "never seen" and `Math.max(left, …)` prevents `left` from moving backwards.
- **Min Window** uses a single `need[]` that goes negative for surplus characters; `missing` counts only unmet requirements, giving O(1) validity checks.
- **atMost trick:** `right - left + 1` counts all valid windows ending at `right`. Exactly-K is a difference of two monotone counts.
- **Deque** stores *indices* so we can test expiry; popping smaller tail values is safe because they can never be the max while a bigger, newer element is in the window.

### 5. Complexity Analysis
| Template | Time | Space |
|---|---|---|
| Fixed window | O(n) | O(1) |
| Dynamic (hash/array counts) | O(n) — each pointer moves ≤ n | O(Σ) alphabet or O(k) |
| Monotonic deque | O(n) amortised | O(k) |

**Optimise:** replace `HashMap` with `int[128]`; avoid `substring` in loops (store start & length); avoid recomputing `map.size()`-like aggregates by maintaining counters.

### 6. Problem Bank

| Difficulty | Problem (LeetCode) | Variant |
|---|---|---|
| 🟢 Easy | Maximum Average Subarray I (643) | Fixed |
| 🟢 Easy | Contains Duplicate II (219) | Fixed + set |
| 🟡 Medium | Longest Substring Without Repeating Characters (3) | Dynamic longest |
| 🟡 Medium | Longest Repeating Character Replacement (424) | Dynamic, `len − maxFreq ≤ k` |
| 🟡 Medium | Fruit Into Baskets (904) | At most 2 distinct |
| 🟡 Medium | Minimum Size Subarray Sum (209) | Dynamic shortest |
| 🟡 Medium | Permutation in String (567) / Find All Anagrams (438) | Fixed + frequency |
| 🔴 Hard | Minimum Window Substring (76) | Dynamic shortest + need map |
| 🔴 Hard | Sliding Window Maximum (239) | Deque |
| 🔴 Hard | Subarrays with K Different Integers (992) | atMost trick |

> [!warning] Traps & Edge Cases
> - **Negatives break shrink logic** (Min Size Subarray Sum with negatives → use [[#1.1 Prefix Sum Pattern|Prefix Sum]] + monotonic deque, LC 862).
> - Forgetting to **remove zero-count keys** → `map.size()` lies.
> - **Longest Repeating Character Replacement:** `maxFreq` need not decrease when shrinking — it only matters when it *increases*; the window never shrinks below its best size.
> - `k > n` for fixed windows; empty strings; `k = 0`.
> - Using `if` instead of `while` for the shrink step.

---

## 1.3 Two Pointers Pattern

### 0. The Evolutionary Journey: Pruning $O(N^2)$ Search Spaces to $O(N)$
- **Predecessor Bottleneck (`Brute Force` vs. `HashSet` vs. `Binary Search`):**
  - Unsorted brute force checks all $\binom{N}{2}$ pairs in $O(N^2)$ time.
  - `HashSet<Integer>` solves unsorted Two-Sum in $O(N)$ time, **but costs $O(N)$ heap memory** (`HashMap$Node` ~32B each + boxing).
  - Binary Search on sorted arrays checks `target - nums[i]` in $O(N \log N)$ time, still touching $\log N$ random cache lines per element.
- **The Evolutionary Leap (Opposite-Ends Two Pointers):** When the array is sorted (or symmetric around a pivot/water level), comparing `nums[l] + nums[r]` against `target` eliminates an *entire row or column* of the candidate matrix in $O(1)$, yielding $O(N)$ sequential cache-friendly scan with **$O(1)$ extra space** — and generalizing directly to 3Sum ($O(N^2)$ time, $O(1)$ aux space).

### 1. Core Concept and Real-World Analogy
Use **two indices** to scan so that each step *discards a whole class of candidates*, turning O(n²) into O(n).

> 🧑‍🤝‍🧑 **Two people searching a sorted bookshelf from opposite ends** for two books whose prices total exactly ₹500: if the sum is too high, the right person steps left (cheaper); too low, the left person steps right.

```mermaid
flowchart LR
    subgraph Opp["Opposite direction"]
        l1["L ➜"] --- m1["..."] --- r1["⬅ R"]
    end
    subgraph Same["Same direction (read/write)"]
        w["write ➜"] --- r["read ➜"]
    end
    subgraph SF["Slow / Fast"]
        s["slow +1"] --- f["fast +2"]
    end
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Variant | Trigger phrases |
> |---|---|
> | **Opposite ends** | "sorted array", "pair/triplet with sum", "palindrome", "container / area", "reverse in place" |
> | **Read/Write (same direction)** | "remove duplicates / elements **in-place**", "move zeroes", "partition", "O(1) extra space" |
> | **Fast/Slow** | "cycle", "middle of list", "k-th from end" (full treatment in Chapter 3 → [[#3.1 Linked Lists\|Fast and Slow Pointers]]) |
> | **Partition (3-way)** | "sort colors", "Dutch flag", values in a tiny range {0,1,2} |
> | **Merge-like** | "merge two sorted arrays/lists", "intersection of sorted arrays" |

### 3. Java Implementation and Methods
- Works on `int[]`, `char[]` (via `s.toCharArray()`, O(n) copy), and `List`.
- **Sorting first** costs O(n log n) but enables the technique; mention it. If original indices are needed (Two Sum I), sort an index array with a custom `Comparator` or use a `HashMap` instead.
- `char[]` reversal in place is cheaper than building new Strings.

### 4. Clean Code and Walkthrough

```java
import java.util.*;

public class TwoPointersPatterns {

    /** Two Sum II (sorted). LC 167 */
    public int[] twoSumSorted(int[] a, int target) {
        int l = 0, r = a.length - 1;
        while (l < r) {
            int sum = a[l] + a[r];
            if (sum == target) return new int[]{l + 1, r + 1};
            if (sum < target) l++;     // need bigger -> move left pointer up
            else r--;                  // need smaller -> move right pointer down
        }
        return new int[]{-1, -1};
    }

    /** 3Sum with duplicate skipping. LC 15 */
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> res = new ArrayList<>();
        for (int i = 0; i < nums.length - 2; i++) {
            if (nums[i] > 0) break;                              // smallest > 0, no solution possible
            if (i > 0 && nums[i] == nums[i - 1]) continue;       // skip duplicate anchors
            int l = i + 1, r = nums.length - 1;
            while (l < r) {
                int s = nums[i] + nums[l] + nums[r];
                if (s < 0) l++;
                else if (s > 0) r--;
                else {
                    res.add(Arrays.asList(nums[i], nums[l], nums[r]));
                    l++; r--;
                    while (l < r && nums[l] == nums[l - 1]) l++;     // skip dup left
                    while (l < r && nums[r] == nums[r + 1]) r--;     // skip dup right
                }
            }
        }
        return res;
    }

    /** Container With Most Water. LC 11 — greedy: move the shorter wall */
    public int maxArea(int[] h) {
        int l = 0, r = h.length - 1, best = 0;
        while (l < r) {
            best = Math.max(best, Math.min(h[l], h[r]) * (r - l));
            if (h[l] < h[r]) l++; else r--;
        }
        return best;
    }

    /** Trapping Rain Water — O(1) space two-pointer. LC 42 */
    public int trap(int[] h) {
        int l = 0, r = h.length - 1, leftMax = 0, rightMax = 0, water = 0;
        while (l < r) {
            if (h[l] < h[r]) {
                leftMax = Math.max(leftMax, h[l]);
                water += leftMax - h[l++];      // bounded by leftMax because right side is taller
            } else {
                rightMax = Math.max(rightMax, h[r]);
                water += rightMax - h[r--];
            }
        }
        return water;
    }

    /** Remove Duplicates from Sorted Array — read/write pointers. LC 26 */
    public int removeDuplicates(int[] a) {
        if (a.length == 0) return 0;
        int write = 1;
        for (int read = 1; read < a.length; read++) {
            if (a[read] != a[write - 1]) a[write++] = a[read];
        }
        return write;
    }

    /** Move Zeroes — stable, minimal writes. LC 283 */
    public void moveZeroes(int[] a) {
        int write = 0;
        for (int read = 0; read < a.length; read++) {
            if (a[read] != 0) {
                int tmp = a[write]; a[write++] = a[read]; a[read] = tmp;
            }
        }
    }

    /** Sort Colors — Dutch National Flag, one pass. LC 75 */
    public void sortColors(int[] a) {
        int lo = 0, mid = 0, hi = a.length - 1;
        while (mid <= hi) {
            if (a[mid] == 0)      swap(a, lo++, mid++);
            else if (a[mid] == 2) swap(a, mid, hi--);   // do NOT advance mid: swapped value unseen
            else                  mid++;
        }
    }
    private void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    /** Valid Palindrome (ignore non-alphanumerics). LC 125 */
    public boolean isPalindrome(String s) {
        int l = 0, r = s.length() - 1;
        while (l < r) {
            while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;
            while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
            if (Character.toLowerCase(s.charAt(l++)) != Character.toLowerCase(s.charAt(r--))) return false;
        }
        return true;
    }
}
```

**Why it works (proofs interviewers love)**
- **Two Sum II:** when `a[l]+a[r] < target`, `a[l]` can't pair with *any* index ≤ r (they're all ≤ `a[r]`), so discarding `l` loses nothing. Symmetric for `r`.
- **Container:** area = `min(h) × width`. Moving the **taller** wall can't help (width shrinks, min can't exceed the shorter wall). So move the shorter one.
- **Trap:** water above `i` = `min(maxLeft, maxRight) − h[i]`. If `h[l] < h[r]`, then `maxRight ≥ h[r] > h[l]`, so `leftMax` is the true limiting side.
- **Dutch flag invariants:** `[0,lo)=0`, `[lo,mid)=1`, `(hi,end]=2`, `[mid,hi]` unknown.

```mermaid
flowchart LR
    A["0 0 0"] --- B["1 1 1"] --- C["unknown ?? ?? ??"] --- D["2 2 2"]
    A -.-> lo(("lo"))
    B -.-> mid(("mid"))
    D -.-> hi(("hi"))
```

### 5. Complexity Analysis
| Problem | Time | Space |
|---|---|---|
| Two Sum II / Container / Trap | O(n) | O(1) |
| 3Sum | O(n²) (sort O(n log n) dominated) | O(1) extra (O(log n) sort stack) |
| 4Sum | O(n³) | O(1) |
| Read/Write partition | O(n) | O(1) |

**Optimise:** for k-Sum, reduce to (k−1)-Sum recursively with a base case of two-pointer; early-exit on min/max bounds.

### 6. Problem Bank

| Difficulty | Problem (LeetCode) | Variant |
|---|---|---|
| 🟢 Easy | Two Sum II – Input Array Is Sorted (167) | Opposite |
| 🟢 Easy | Valid Palindrome (125) | Opposite |
| 🟢 Easy | Move Zeroes (283) / Remove Duplicates (26) | Read/Write |
| 🟡 Medium | 3Sum (15) / 3Sum Closest (16) | Sort + opposite |
| 🟡 Medium | Container With Most Water (11) | Greedy opposite |
| 🟡 Medium | Sort Colors (75) | 3-way partition |
| 🟡 Medium | Boats to Save People (881) | Sort + greedy pair |
| 🔴 Hard | Trapping Rain Water (42) | Opposite + running max |
| 🔴 Hard | 4Sum (18) / Minimum Window Subsequence (727) | Generalised |

> [!warning] Traps & Edge Cases
> - **Duplicate triplets:** skip duplicates for the anchor *and* after finding a match.
> - **Integer overflow** in `a[l] + a[r]` for 4Sum → cast to `long`.
> - **Dutch flag:** don't increment `mid` after swapping with `hi`.
> - **Moving the wrong pointer** in Container (move the shorter, not the taller).
> - Empty array or single element; all equal elements.

---

## 1.4 Bonus - Kadane's Algorithm

### 0. The Evolutionary Journey: From $O(N^3)$ Triple Loops to $O(N)$ State Compression
| Stage | Approach | Time | Space | Bottleneck / Breakthrough |
|---|---|---|---|---|
| **1. Brute Force Subarrays** | Try all `(i, j)` pairs, loop `k` from `i..j` to sum | $O(N^3)$ | $O(1)$ | Re-sums identical subarrays repeatedly; fails at $N \ge 500$ |
| **2. Prefix Sum / Carry Forward** | Keep `curSum += nums[j]` in inner loop | $O(N^2)$ | $O(1)$ | Eliminates `k` loop, **but still restarts `i` from 0..N-1** ($10^5$ → $10^{10}$ ops TLE) |
| **3. Divide & Conquer** | Split mid, take max(left, right, cross-mid) | $O(N \log N)$ | $O(\log N)$ | Better asymptotically, yet still pays $\log N$ recursion overhead |
| **4. Kadane's 1D DP** | At each `i`: extend `cur + nums[i]` OR reset `nums[i]` | **$O(N)$** | **$O(1)$** | Optimal subarray ending at `i` depends ONLY on `i-1`: any negative prefix hurts all suffixes |

```java
// Stage 2 (O(N^2)): Still tests every subarray start i -> TLE at N = 10^5
int maxSubArrayQuadratic(int[] nums) {
    int best = Integer.MIN_VALUE;
    for (int i = 0; i < nums.length; i++) {
        int sum = 0;
        for (int j = i; j < nums.length; j++) { sum += nums[j]; best = Math.max(best, sum); }
    }
    return best;
}
// Stage 4 (Kadane O(N), O(1)): Drop cur whenever cur < 0 because cur + nums[i] < nums[i]!
```

### 1. Concept and Analogy
[[#1.4 Bonus - Kadane's Algorithm|Kadane's Algorithm]] finds the **maximum-sum contiguous subarray** in O(n). At each index decide: *extend the previous subarray, or start fresh here?*

> 💰 **Profit streak:** if your running profit becomes negative, it only drags future days down. Drop it and restart.

### 2. Pattern Recognition
> [!tip] Pattern Match
> "maximum sum **subarray**", "best time to buy and sell stock (single transaction)", "maximum product subarray" (track min *and* max), "maximum sum **circular** subarray" (total − min subarray), 1D DP where `dp[i]` depends only on `dp[i-1]`.

### 3-4. Code and Walkthrough
```java
/** Maximum Subarray. LC 53 */
public int maxSubArray(int[] nums) {
    int best = nums[0], cur = nums[0];
    for (int i = 1; i < nums.length; i++) {
        cur = Math.max(nums[i], cur + nums[i]);   // extend or restart
        best = Math.max(best, cur);
    }
    return best;
}

/** Maximum Product Subarray — negatives flip max/min. LC 152 */
public int maxProduct(int[] nums) {
    int curMax = nums[0], curMin = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        int x = nums[i];
        int a = curMax * x, b = curMin * x;
        curMax = Math.max(x, Math.max(a, b));
        curMin = Math.min(x, Math.min(a, b));
        best = Math.max(best, curMax);
    }
    return best;
}

/** Maximum Sum Circular Subarray. LC 918 */
public int maxSubarraySumCircular(int[] nums) {
    int total = 0, curMax = 0, curMin = 0, maxSum = nums[0], minSum = nums[0];
    for (int x : nums) {
        curMax = Math.max(x, curMax + x); maxSum = Math.max(maxSum, curMax);
        curMin = Math.min(x, curMin + x); minSum = Math.min(minSum, curMin);
        total += x;
    }
    return maxSum > 0 ? Math.max(maxSum, total - minSum) : maxSum; // all-negative guard
}
```

### 5. Complexity
Time O(n), Space O(1).

### 6. Problem Bank
🟢 Best Time to Buy and Sell Stock (121) • 🟡 Maximum Subarray (53) • 🟡 Maximum Product Subarray (152) • 🟡 Maximum Sum Circular Subarray (918) • 🔴 Maximum Sum Rectangle in a 2D Matrix (compress rows + Kadane; LC 363 variant)

> [!warning] Traps
> All-negative arrays (don't initialise `best = 0`); circular case when everything is negative (`total − minSum` would be 0 = empty subarray).

---

## Chapter 1 Self-Test Checklist
- [ ] I can explain why `Integer[]` is slower than `int[]` in memory *and* cache terms.
- [ ] I can derive `sum(l..r)` from a prefix array and explain the sentinel.
- [ ] I know when sliding window **fails** (negatives) and what replaces it.
- [ ] I can write the longest vs shortest window templates from memory.
- [ ] I can prove why moving the shorter wall in Container With Most Water is safe.

---

# Chapter 2 - Strings, Hashing and Math

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> String internals • `StringBuilder` • [[#2.2 Hashing - HashMap and HashSet Under the Hood|HashMap]] internals (collisions, load factor, treeification) • [[#2.3 LRU Cache with LinkedHashMap (and from scratch)|LRU Cache]] with `LinkedHashMap` • GCD • [[#2.4 Math - GCD, Sieve, Fast Power|Sieve of Eratosthenes]] • [[#2.5 Bit Manipulation|Bit Manipulation]]

## 2.1 Java Strings - Immutability, StringBuilder, StringTokenizer

### 1. Core Concept and Analogy
A `String` is **an engraved stone tablet**: to change one letter you carve an entirely new tablet. A `StringBuilder` is a **whiteboard**: erase and rewrite freely.

```mermaid
flowchart TB
    subgraph Pool["String Pool (heap)"]
        P1["'hello'"]
    end
    s1["String s1 = 'hello'"] --> P1
    s2["String s2 = 'hello'"] --> P1
    s3["new String('hello')"] --> H["separate heap object"]
    s4["s1 + ' world'"] --> N["NEW object 'hello world'"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "build a string from many pieces", "reverse words", "compress / encode" → **`StringBuilder`**
> - "anagram", "group by letters" → frequency `int[26]` or sorted key / count-signature key
> - "palindrome" → two pointers / expand around center / DP
> - "parse numbers/tokens/expressions" → `split`, `StringTokenizer`, or manual index scan with a stack
> - "substring search" → sliding window / KMP / Rabin–Karp (rolling hash)
> - "lexicographically smallest/largest" → greedy + monotonic stack, or custom `Comparator`

### 3. Java Implementation and Methods

> [!info] Evolutionary Leap: Why `String +` in a Loop is $O(N^2)$ and How `StringBuilder` Fixes It
> Because `java.lang.String` is immutable (JDK 9+ compact `private final byte[] value`), executing `s += ch` inside a loop of length $N$ allocates a brand-new `String` and copies $1 + 2 + 3 + \dots + N = \frac{N(N+1)}{2} = \Theta(N^2)$ bytes while creating $N$ short-lived garbage objects for GC! `StringBuilder` wraps a **mutable, geometrically resized `byte[]`** (doubling growth `newCap = (oldCap << 1) + 2`), reducing $N$ appends to **$O(N)$ amortized time**. For known output length (e.g., in-place reversals/partitions), preallocating `char[]` eliminates resizing completely.

| Class | Mutable | Thread-safe | Loop Append (N chars) | Cache & Alloc Cost | Use |
|---|---|---|---|---|---|
| `String` | No | Yes (immutable) | $O(N^2)$ copies | Allocates $N$ objects | Keys, constants |
| `StringBuilder` | Yes | No | **$O(N)$ amortized** | Single resizable `byte[]` | **Default for algorithms** |
| `StringBuffer` | Yes | Yes (synchronized, slow) | $O(N)$ + monitor locks | Lock contention per call | Legacy; avoid |
| `char[]` | Yes | No | $O(N)$ zero resize | Contiguous 2B chars, fixed cap | In-place two pointers / Trie keys |
| `StringTokenizer` | n/a | n/a | Single scan $O(N)$ | Zero regex compilation | Fast legacy splitter, no regex |

```java
// Why String += in a loop takes O(N^2) vs StringBuilder O(N):
// N = 100,000 appends -> '+' copies 1 + 2 + ... + 100,000 = ~5 * 10^9 chars (~10 GB garbage!).
String slowBuild(int n) {
    String s = "";
    for (int i = 0; i < n; i++) s += 'a';          // allocates new String + byte[] EVERY iteration
    return s;
}
String fastBuild(int n) {
    StringBuilder sb = new StringBuilder(n);        // 1 contiguous byte[n], zero resizes
    for (int i = 0; i < n; i++) sb.append('a');     // O(1) amortized write per char -> O(N) total
    return sb.toString();
}
```

> [!info] Java API
> | Method | Cost |
> |---|---|
> | `s.charAt(i)` | O(1) |
> | `s.length()` | O(1) |
> | `s.substring(a,b)` | **O(b−a)** copy (since Java 7u6; used to be O(1) sharing) |
> | `s.indexOf(t)` | O(n·m) worst |
> | `s.equals / compareTo` | O(min len) |
> | `s.toCharArray()` | O(n) copy |
> | `s.hashCode()` | O(n) first time, then **cached** |
> | `sb.append(x)` | amortised O(1) |
> | `sb.insert(0,x)`, `sb.deleteCharAt(i)` | O(n) |
> | `sb.reverse()` | O(n) |
> | `sb.setLength(len)` | Fast truncate (great in backtracking) |
> | `String.join(",", list)` | O(total) |
> | `String.valueOf(char[])` / `new String(char[])` | O(n) |

**Memory:** since Java 9 "Compact Strings": Latin-1 strings use `byte[]` (1 B/char); others use UTF-16 (2 B/char). An empty `String` object ≈ 24 B + array header 16 B. `HashMap<String,…>` keys are expensive; consider `char[]`/`int[26]` signatures.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class StringPatterns {

    /** Group Anagrams — signature key. LC 49 */
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        for (String s : strs) {
            int[] cnt = new int[26];
            for (char c : s.toCharArray()) cnt[c - 'a']++;
            StringBuilder key = new StringBuilder();
            for (int x : cnt) key.append('#').append(x);          // '#' separator avoids "1,11" vs "11,1" ambiguity
            groups.computeIfAbsent(key.toString(), k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(groups.values());
    }

    /** Longest Palindromic Substring — expand around center. LC 5 */
    public String longestPalindrome(String s) {
        int start = 0, maxLen = 1;
        for (int c = 0; c < s.length(); c++) {
            for (int w = 0; w < 2; w++) {                          // w=0 odd length, w=1 even length
                int l = c, r = c + w;
                while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
                int len = r - l - 1;
                if (len > maxLen) { maxLen = len; start = l + 1; }
            }
        }
        return s.substring(start, start + maxLen);
    }

    /** String Compression in place. LC 443 */
    public int compress(char[] chars) {
        int write = 0, i = 0;
        while (i < chars.length) {
            char ch = chars[i];
            int j = i;
            while (j < chars.length && chars[j] == ch) j++;
            chars[write++] = ch;
            if (j - i > 1)
                for (char d : String.valueOf(j - i).toCharArray()) chars[write++] = d;
            i = j;
        }
        return write;
    }

    /** Largest Number — custom Comparator on concatenation. LC 179 */
    public String largestNumber(int[] nums) {
        String[] s = new String[nums.length];
        for (int i = 0; i < nums.length; i++) s[i] = String.valueOf(nums[i]);
        Arrays.sort(s, (a, b) -> (b + a).compareTo(a + b));   // which order yields the bigger concatenation?
        if (s[0].equals("0")) return "0";                      // all zeros
        return String.join("", s);
    }

    /** Reverse Words in a String — O(n) tokenization. LC 151 */
    public String reverseWords(String s) {
        String[] parts = s.trim().split("\\s+");
        StringBuilder sb = new StringBuilder();
        for (int i = parts.length - 1; i >= 0; i--) {
            sb.append(parts[i]);
            if (i > 0) sb.append(' ');
        }
        return sb.toString();
    }

    /** Rabin-Karp rolling hash: first occurrence of needle. LC 28 (alternative to indexOf) */
    public int strStr(String hay, String needle) {
        int n = hay.length(), m = needle.length();
        if (m == 0) return 0;
        if (m > n) return -1;
        final long MOD = 1_000_000_007L, BASE = 256;
        long pow = 1, hn = 0, hh = 0;
        for (int i = 0; i < m - 1; i++) pow = pow * BASE % MOD;      // BASE^(m-1)
        for (int i = 0; i < m; i++) {
            hn = (hn * BASE + needle.charAt(i)) % MOD;
            hh = (hh * BASE + hay.charAt(i)) % MOD;
        }
        for (int i = 0; ; i++) {
            if (hn == hh && hay.startsWith(needle, i)) return i;     // verify to rule out collisions
            if (i + m >= n) break;
            hh = ((hh - hay.charAt(i) * pow % MOD + MOD) * BASE + hay.charAt(i + m)) % MOD;
        }
        return -1;
    }
}
```

**Walkthrough highlights**
- **Anagram key:** `int[26]` signature costs O(L) per word vs O(L log L) for sorting.
- **Palindrome expand:** 2n−1 centers, each expands O(n) → O(n²). Manacher gets O(n) but is rarely required.
- **Largest Number:** comparator `(b+a).compareTo(a+b)` is a valid total order (transitive) → safe to sort with.
- **Rolling hash:** remove leading char, shift, add trailing char in O(1). Always **verify** on hash match.

### 5. Complexity
| Task | Time | Space |
|---|---|---|
| Anagram group | O(N·L) | O(N·L) |
| Palindromic substring (expand) | O(n²) | O(1) |
| Rabin–Karp | O(n+m) avg | O(1) |
| Naive concat in loop | O(n²) | — (**avoid**) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Valid Anagram (242) • Valid Palindrome (125) • Isomorphic Strings (205) • Longest Common Prefix (14) |
| 🟡 | Group Anagrams (49) • Longest Palindromic Substring (5) • Decode String (394) • Encode and Decode Strings (271) • Basic Calculator II (227) |
| 🔴 | Minimum Window Substring (76) • Text Justification (68) • Regular Expression Matching (10, DP) • Shortest Palindrome (214, KMP) |

> [!warning] Traps & Edge Cases
> - `==` on Strings compares references; use `.equals`.
> - `s.split(",")` drops trailing empty strings; use `split(",", -1)` to keep them.
> - `char` arithmetic: `'a' + 1` is `int`; cast back to `char`.
> - Unicode / surrogate pairs: `length()` counts UTF-16 units, not code points.
> - Parsing: leading `+/-`, whitespace, overflow (`long` accumulate then clamp — LC 8).

---

## 2.2 Hashing - HashMap and HashSet Under the Hood

### 0. The Evolutionary Journey: From $O(N)$ Linear Scan to $O(1)$ Hash Lookup
```mermaid
flowchart LR
    LS["Linear Scan Array O(N)"] -->|"Bottleneck: Checks every item sequentially"| BS["Binary Search Sorted Array O(log N)"]
    BS -->|"Bottleneck: Static array - insert/delete shifts O(N)"| BST["Balanced BST TreeMap O(log N) Dynamic + Ordered"]
    BST -->|"Bottleneck: Tree rotations & log N pointer hops when ordering is NOT needed"| HM["HashMap / HashSet O(1) Avg via Direct Address Function"]
```

> [!info] Evolutionary Leap & Bottleneck Analysis
> 1. **Unsorted Array (`O(N)`):** Scanning sequentially handles dynamic appends in $O(1)$, but every membership test touches up to $N$ elements.
> 2. **Sorted Array + Binary Search (`O(log N)` query, `O(N)` insert):** Cuts search to logarithmic steps, **but inserting a new key forces shifting $O(N)$ contiguous elements**.
> 3. **Balanced BST / `TreeMap` (`O(log N)` dynamic):** Eliminates contiguous shifts via tree pointers while keeping keys sorted—yet every lookup chases $\sim \log_2 N$ random heap pointers.
> 4. **`HashMap` / `HashSet` (`O(1)` amortized exact match):** Surrenders key ordering so a **hash function maps a key directly to its bucket array index in $O(1)$**, bypassing binary comparisons entirely for exact-equality lookups.

### 0.1 Side-by-Side Comparison Matrix: Dictionary & Lookup Structures
| Data Structure | Search (Avg / Worst) | Insert / Delete | Ordered / Range Queries? | Extra Overhead & Cache Locality | Exact Winning Scenario |
|---|---|---|---|---|---|
| Unsorted Array / `ArrayList` | $O(N)$ / $O(N)$ | $O(1)$ end / $O(N)$ mid | No | Minimal; sequential L1 cache | Tiny collections ($N \le 32$) |
| Sorted Array + Binary Search | $O(\log N)$ / $O(\log N)$ | $O(N)$ (shift) | **Yes** | Best cache locality for reads | Read-heavy static dictionary |
| `TreeSet` / `TreeMap` (Red-Black) | $O(\log N)$ / $O(\log N)$ | $O(\log N)$ | **Yes** (`floor`/`ceiling`/`subMap`) | ~40B `Entry` node, pointer chasing | Range queries, dynamic predecessor/successor |
| **`HashSet` / `HashMap` (JDK 8+)** | **$O(1)$** / $O(\log N)$* | **$O(1)$** amort. | **No** (arbitrary order) | Array + ~32B `Node`s + boxing (`Integer`) | Exact match (`containsKey`, frequency, Two-Sum) |

### 1. Core Concept and Analogy
A hash table is a **library with a smart librarian**: instead of scanning every shelf, the librarian runs your book title through a formula (hash) that points to a shelf number (bucket). Two titles on the same shelf = **collision**.

```mermaid
flowchart LR
    K["key 'apple'"] -->|"hashCode()"| H["h = 93029210"]
    H -->|"spread: h ^ (h >>> 16)"| S["spread hash"]
    S -->|"index = (n-1) & hash"| I["bucket 5"]
    subgraph Table["Node[16] table"]
        B0["0: null"]
        B5["5: Node(apple)"] --> N2["Node(grape)"] --> N3["Node(...)"]
        B9["9: Node(kiwi)"]
    end
    I --> B5
```

### 2. Pattern Recognition
> [!tip] Pattern Match — reach for a hash map/set when you see
> - "**two sum**", "**find pair**", "has a complement" (complement lookup, O(1))
> - "**duplicate**", "**seen before**", "**unique**", "**first non-repeating**"
> - "**frequency / count / majority element / top k frequent**"
> - "**group by** property" (anagrams, shifted strings)
> - "**longest consecutive sequence**" in O(n) (set + only start at sequence heads)
> - "**subarray sum = k**" → [[#1.1 Prefix Sum Pattern|Prefix Sum]] + map
> - "**cache**, O(1) get/put" → [[#2.3 LRU Cache with LinkedHashMap (and from scratch)|LRU Cache]]
> - "**clone graph / copy list with random pointer**" → old→new map

### 3. Java Implementation and Methods

**How `HashMap` works (Java 8+)**
1. `hash = key.hashCode() ^ (hashCode >>> 16)` mixes high bits into low bits.
2. Index = `(table.length − 1) & hash` (table length is always a **power of two**).
3. Collisions chain in a **linked list**; when a chain reaches **8** nodes and table length ≥ **64**, it **treeifies** into a red-black tree (worst-case lookup O(log n)). Untreeifies at 6.
4. **Load factor 0.75:** when `size > capacity × 0.75`, table **doubles** and entries are redistributed (each node stays or moves by `+oldCap`). Resizing is O(n) but amortised O(1).

> [!info] Collision Resolution Deep Dive: Separate Chaining vs. Open Addressing
> Why are there two completely different schools of Hash Table design?
>
> | Mechanism | How Collisions Resolve | Load Factor ($\alpha$) Limit | Strengths & Cache Behavior | Key Weaknesses |
> |---|---|---|---|---|
> | **Separate Chaining** (Java `HashMap`) | Each bucket stores a linked list (or RB-tree at $\ge 8$ in JDK 8+) | $\alpha \le 0.75$ (graceful above 1.0) | Simple `remove()`, handles arbitrary collisions, worst-case $O(\log N)$ in JDK 8+ | Extra `Node` object allocation (~32B) & pointer chasing hurts CPU cache |
> | **Open Addressing — Linear Probing** `(h + i) % M` | Probes next slot sequentially until empty slot | Keep $\alpha \le 0.5\text{--}0.65$ | **Best CPU L1/L2 cache line locality** (flat array, zero node allocs) | **Primary Clustering:** occupied runs merge into long contiguous blocks; `delete()` requires **tombstone** (`DELETED`) markers |
> | **Open Addressing — Quadratic Probing** `(h + c1*i + c2*i^2) % M` | Spreads probes quadratically across buckets | $\alpha \le 0.5$ | Breaks up primary clustering | **Secondary Clustering:** keys hashing to the *same* initial bucket follow the exact same probe sequence |
> | **Open Addressing — Double Hashing** `(h1 + i*h2) % M` | Second hash chooses key-specific stride (`h2 != 0`) | $\alpha \le 0.7$ | Eliminates both primary & secondary clustering | Computes 2 hashes; loses sequential cache prefetching |
>
> **Why Java `HashMap` chose Separate Chaining + Treeification:** In JVM languages, storing generic `Object` keys/values already involves object references (`Node<K,V>` stores cached `final int hash`, avoiding recomputing `equals()`/`hashCode()` across long probe chains), deletion happens freely without tombstone accumulation, and JDK 8 treeification defeats hash-flooding DoS attacks by guaranteeing $O(\log N)$ worst-case lookup. Note Java's own `ThreadLocalMap` actually *does* use **Linear Probing (Open Addressing)** because it stores a small thread-local table needing minimal allocation footprint.

```java
// Code Comparison: Lookup Evolution (O(N) -> O(log N) -> O(1)) & Open Addressing Probe Mechanics
// 1. Unsorted Array O(N):       for (int x : arr) if (x == target) return true;
// 2. Sorted BinarySearch O(log N): Arrays.binarySearch(sorted, target) >= 0;   // shifts O(N) on insert!
// 3. TreeSet O(log N) dynamic:  treeSet.contains(target);                      // ~40B node, keeps order
// 4. HashSet O(1) avg unordered: hashSet.contains(target);                     // hash direct bucket jump

// How Open Addressing (Linear Probing + Tombstones) differs from Java's Chained Node[] buckets:
class LinearProbingSet {
    private static final int EMPTY = Integer.MIN_VALUE, TOMBSTONE = Integer.MIN_VALUE + 1;
    private final int[] table = new int[16];
    LinearProbingSet() { Arrays.fill(table, EMPTY); }
    boolean contains(int key) {
        int i = (key & 0x7fffffff) % table.length;
        while (table[i] != EMPTY) {                 // MUST NOT stop at TOMBSTONE (breaks probe chain!)
            if (table[i] == key) return true;
            i = (i + 1) % table.length;             // Linear probe: great CPU cache, risks primary clustering
        }
        return false;
    }
}
```

```mermaid
flowchart LR
    A["capacity 16<br/>threshold 12"] -->|"13th insert"| B["capacity 32<br/>threshold 24"] -->|"25th insert"| C["capacity 64<br/>threshold 48"]
```

| Structure | Order | Null | Cost | Backed by |
|---|---|---|---|---|
| `HashMap` | none | 1 null key | O(1) avg | array + list/tree |
| `LinkedHashMap` | insertion (or **access**) | yes | O(1) | HashMap + doubly linked list |
| `TreeMap` | sorted by key | no null key | O(log n) | red-black tree |
| `HashSet` / `LinkedHashSet` / `TreeSet` | same as maps | | | wrappers over maps |
| `ConcurrentHashMap` | none | no nulls | O(1) | lock-striped / CAS |

> [!info] Java API (must-know)
> `put`, `get`, `getOrDefault`, `containsKey`, `remove`, `putIfAbsent`, **`merge(k, 1, Integer::sum)`**, **`computeIfAbsent(k, x -> new ArrayList<>()).add(v)`**, `entrySet()`, `keySet()`, `values()`.
> TreeMap extras: `floorKey`, `ceilingKey`, `firstKey`, `lastKey`, `headMap`, `tailMap`, `pollFirstEntry`.

**Memory (compressed oops):** each `HashMap.Node` ≈ 32 B (header 12, hash 4, key ref 4, value ref 4, next ref 4, padding) + boxed key/value (16 B each) → **≈ 64 B per `<Integer,Integer>` entry**, plus 4 B per bucket slot. A `HashMap` with 1M entries ≈ 70+ MB. Use `int[]` counting arrays when keys are small ranges.

> [!bug] Custom keys
> If you use your own class as a key you **must** override both `equals()` and `hashCode()` consistently, and keep the key **immutable** (mutating a key after insertion loses it). Records do this automatically: `record Point(int x, int y) {}`.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class HashingPatterns {

    /** Two Sum. LC 1 — one pass, complement lookup */
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> idx = new HashMap<>();          // value -> index
        for (int i = 0; i < nums.length; i++) {
            Integer j = idx.get(target - nums[i]);
            if (j != null) return new int[]{j, i};
            idx.put(nums[i], i);                              // insert AFTER check (no self-pair)
        }
        throw new IllegalArgumentException("no solution");
    }

    /** Longest Consecutive Sequence — O(n). LC 128 */
    public int longestConsecutive(int[] nums) {
        Set<Integer> set = new HashSet<>();
        for (int x : nums) set.add(x);
        int best = 0;
        for (int x : set) {
            if (!set.contains(x - 1)) {                      // only start at sequence head
                int cur = x, len = 1;
                while (set.contains(cur + 1)) { cur++; len++; }
                best = Math.max(best, len);
            }
        }
        return best;
    }

    /** Top K Frequent Elements — bucket sort, O(n). LC 347 */
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int x : nums) freq.merge(x, 1, Integer::sum);
        List<Integer>[] bucket = new List[nums.length + 1];   // index = frequency
        for (var e : freq.entrySet()) {
            if (bucket[e.getValue()] == null) bucket[e.getValue()] = new ArrayList<>();
            bucket[e.getValue()].add(e.getKey());
        }
        int[] res = new int[k];
        int p = 0;
        for (int f = bucket.length - 1; f >= 0 && p < k; f--)
            if (bucket[f] != null)
                for (int x : bucket[f]) { if (p < k) res[p++] = x; }
        return res;
    }

    /** Copy List with Random Pointer. LC 138 — old->new map */
    static class Node { int val; Node next, random; Node(int v){val=v;} }
    public Node copyRandomList(Node head) {
        Map<Node, Node> map = new HashMap<>();
        for (Node c = head; c != null; c = c.next) map.put(c, new Node(c.val));
        for (Node c = head; c != null; c = c.next) {
            map.get(c).next = map.get(c.next);               // map.get(null) -> null
            map.get(c).random = map.get(c.random);
        }
        return map.get(head);
    }
}
```

**Walkthrough highlights**
- *Two Sum* inserts **after** querying so an element never pairs with itself.
- *Consecutive sequence:* each number is visited at most twice (as head scanner or as part of a run) → O(n), despite the inner `while`.
- *Top K frequent:* frequencies are bounded by n, so bucket by frequency instead of heap-sorting (O(n) vs O(n log k)).

### 5. Complexity
| Op | Average | Worst |
|---|---|---|
| `get/put/remove` | O(1) | O(log n) (treeified; O(n) pre-Java 8) |
| Iteration | O(capacity + size) | |
| Space | O(n) | |

**Optimise:** pre-size `new HashMap<>(expected / 0.75f + 1)` to avoid rehashing; replace with arrays for small domains; use `HashSet<Long>` encoded coordinates (`x * M + y`) instead of `HashSet<List<Integer>>`.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Two Sum (1) • Contains Duplicate (217) • Intersection of Two Arrays (349) • Happy Number (202) |
| 🟡 | Group Anagrams (49) • Top K Frequent Elements (347) • Longest Consecutive Sequence (128) • 4Sum II (454) • Subarray Sum Equals K (560) |
| 🔴 | LRU Cache (146) • LFU Cache (460) • Max Points on a Line (149) • Substring with Concatenation of All Words (30) |

> [!warning] Traps & Edge Cases
> - **Mutating keys / forgetting `hashCode`.**
> - `Map<Integer,Integer>` + `map.get(x) == map.get(y)` compares **references** for values outside -128..127 → use `.equals`.
> - HashMap iteration order is **unspecified** — don't depend on it (use `LinkedHashMap` / `TreeMap`).
> - Hash flooding / anti-hash tests on some judges — Java's treeification mitigates it for `Comparable` keys.
> - Removing during iteration → use `Iterator.remove()` or `removeIf`.

---

## 2.3 LRU Cache with LinkedHashMap (and from scratch)

### 0. The Evolutionary Journey: Why One Structure Alone Fails $O(1)$ LRU
| Approach | `get(key)` | `put(key, val)` + Evict LRU | Exact Bottleneck / Why It Breaks |
|---|---|---|---|
| **Array / `ArrayList` + Timestamp** | $O(N)$ | $O(N)$ scan for oldest | Finding either the key OR minimum timestamp requires scanning all $N$ entries |
| **`HashMap` alone** | **$O(1)$** | $O(N)$ (scan map for oldest time) | O(1) lookup, **but loses insertion/access order** → cannot evict LRU in $O(1)$ |
| **`Queue` / `Doubly LinkedList` alone** | $O(N)$ search | $O(1)$ once node found | Maintains recency order at ends, **but finding `key` to promote requires $O(N)$ traversal** |
| **TreeSet ordered by `(lastUsed, key)` + HashMap** | $O(\log N)$ | $O(\log N)$ | Supports `remove` + re-insert by timestamp, **but pays redundant $O(\log N)$ tree rotations** |
| **`HashMap<K, Node>` + Doubly Linked List** | **$O(1)$** | **$O(1)$** | Map gives instant reference to `Node`; `prev`/`next` pointers unlink & promote to `head` in $O(1)$! |

### 1. Concept and Analogy
A desk with limited space: you keep the **most recently used** documents on top; when the desk is full, the **bottom** (least recently used) goes to the shredder.

```mermaid
flowchart LR
    HEAD["HEAD (dummy)"] <--> A["key=3 MRU"] <--> B["key=1"] <--> C["key=7"] <--> D["key=2 LRU"] <--> TAIL["TAIL (dummy)"]
    MAP["HashMap key -> Node"] -.-> A
    MAP -.-> B
    MAP -.-> C
    MAP -.-> D
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**O(1) get and put**", "**evict least recently used**", "**cache with capacity**", "design a data structure that supports … in O(1)". Two structures cooperating: a **map for lookup** + **ordering structure for eviction**.

### 3. Java Implementation
- **Shortcut:** `LinkedHashMap(capacity, 0.75f, true)` (**accessOrder = true**) + override `removeEldestEntry`.
- **Interview version:** `HashMap<Integer, Node>` + custom **doubly linked list** with sentinel head/tail. Expect to be asked to write this (the shortcut may be disallowed).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

/** Version 1: LinkedHashMap shortcut */
class LRUCacheLHM<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LRUCacheLHM(int capacity) {
        super(capacity, 0.75f, true);              // true => access order (get() moves entry to end)
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;                  // called after every put
    }
}

/** Version 2: from scratch — what interviewers expect. LC 146 */
class LRUCache {
    private static final class Node {
        int key, val; Node prev, next;
        Node(int k, int v) { key = k; val = v; }
    }
    private final int cap;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0), tail = new Node(0, 0);   // sentinels

    LRUCache(int capacity) {
        cap = capacity;
        head.next = tail; tail.prev = head;
    }
    public int get(int key) {
        Node n = map.get(key);
        if (n == null) return -1;
        unlink(n); addFirst(n);                     // mark most recently used
        return n.val;
    }
    public void put(int key, int value) {
        Node n = map.get(key);
        if (n != null) { n.val = value; unlink(n); addFirst(n); return; }
        if (map.size() == cap) {                    // evict LRU = node before tail
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);                    // that's why Node stores its key
        }
        n = new Node(key, value);
        map.put(key, n);
        addFirst(n);
    }
    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFirst(Node n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}
```

**Walkthrough**
- Sentinels `head`/`tail` remove all null checks at the ends.
- Node stores `key` so eviction can delete it from the map in O(1).
- `get` and `put` of existing keys both **promote** the node to the front.

### 5. Complexity
`get` / `put`: **O(1)**, Space: **O(capacity)**. For thread-safety wrap with `Collections.synchronizedMap` or use a lock.

### 6. Problem Bank
🟡 LRU Cache (146) • 🟡 Design HashMap (706) • 🟡 Insert Delete GetRandom O(1) (380) • 🔴 LFU Cache (460) • 🔴 All O`one Data Structure (432) • 🔴 Time Based Key-Value Store (981, TreeMap/binary search)

> [!warning] Traps
> Capacity 0; updating an existing key must not evict; forgetting to remove from the map on eviction; getting pointer order wrong in `unlink`.

---

## 2.4 Math - GCD, Sieve, Fast Power

> [!info] Evolutionary Progression: Number-Theoretic Brute Force → Logarithmic / Sieve Jumps
> | Problem | Naive Approach | Optimal Algorithm | Key Structural Leap |
> |---|---|---|---|
> | **GCD `(a, b)`** | Loop `d = min(a,b)` down to `1`: **$O(\min(a,b))$** | **Euclid's `gcd(b, a % b)`:** **$O(\log \min(a,b))$** | Remainder shrinks the larger operand by $\ge 50\%$ every $2$ steps (worst case: consecutive Fibonacci numbers) |
> | **$a^n \bmod M$** | Multiply `base` $n$ times: **$O(n)$** (`TLE` for $n=10^9$) | **Binary Exponentiation:** **$O(\log n)$** | Decomposes `n` into powers of $2$: square `base` & halve `n` ($30$ ops for $n = 10^9$!) |
> | **Primes $< N$** | Trial divide each `x` up to $\sqrt{x}$: **$O(N\sqrt{N})$** | **Sieve of Eratosthenes:** **$O(N \log \log N)$** | Crosses multiples forward (`j = i*i; j += i`) in array instead of factoring repeatedly ($\sum \frac{N}{p} \approx N \ln \ln N$) |

```java
// Brute force O(min(a,b)) vs Euclid O(log min(a,b)): for (10^9, 10^9-1), brute = 10^9 ops; Euclid = 2 steps!
int gcdBrute(int a, int b) { for (int d = Math.min(a, b); d >= 1; d--) if (a % d == 0 && b % d == 0) return d; return 1; }
```

### GCD LCM - Euclid
> 🍰 **Cutting a cake into the largest equal square tiles:** repeatedly cut off the biggest multiple of the smaller side; what's left defines the next smaller tile.

```mermaid
flowchart LR
    A["gcd(48, 18)"] --> B["gcd(18, 12)"] --> C["gcd(12, 6)"] --> D["gcd(6, 0) = 6"]
```

> [!tip] Pattern Match
> "**greatest common divisor**", "**simplify a fraction**", "**cut into equal pieces**", "LCM / cycle sync", "water jug problem" (reachable iff `target % gcd == 0`), "**coprime**".

```java
public static int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }          // O(log min(a,b))
public static long lcm(long a, long b) { return a / gcd((int) a, (int) b) * b; }     // divide first to dodge overflow

/** Fast exponentiation (binary exponentiation) with modulus. LC 50 / 372 style */
public static long power(long base, long exp, long mod) {
    long result = 1; base %= mod;
    while (exp > 0) {
        if ((exp & 1) == 1) result = result * base % mod;   // use this bit
        base = base * base % mod;                           // square for next bit
        exp >>= 1;
    }
    return result;
}
```
Time O(log exp). Modular inverse (prime mod): `power(a, mod - 2, mod)`.

### Sieve of Eratosthenes
> 🧹 **Crossing off numbers on a board:** circle 2, cross out all its multiples; circle the next uncrossed (3), cross out its multiples; repeat. Survivors are primes.

```mermaid
flowchart LR
    S0["2..30 all candidates"] --> S1["cross multiples of 2"] --> S2["cross multiples of 3"] --> S3["cross multiples of 5"] --> S4["survivors: 2 3 5 7 11 13 17 19 23 29"]
```

> [!tip] Pattern Match
> "**count primes less than n**", "primes in range up to 10⁶–10⁷", "**prime factorisation of many numbers**" (smallest-prime-factor sieve).

```java
/** Count Primes. LC 204 */
public int countPrimes(int n) {
    if (n < 3) return 0;
    boolean[] composite = new boolean[n];
    int count = 0;
    for (int i = 2; i < n; i++) {
        if (!composite[i]) {
            count++;
            if ((long) i * i < n)                       // cast: i*i overflows int
                for (int j = i * i; j < n; j += i) composite[j] = true;   // start at i^2 (smaller multiples already crossed)
        }
    }
    return count;
}

/** Smallest-prime-factor sieve: factorise any x ≤ N in O(log x) */
static int[] buildSpf(int N) {
    int[] spf = new int[N + 1];
    for (int i = 2; i <= N; i++) if (spf[i] == 0)
        for (int j = i; j <= N; j += i) if (spf[j] == 0) spf[j] = i;
    return spf;
}
```
Time **O(n log log n)**, Space O(n). Optimise with `BitSet`, odd-only sieve, or segmented sieve for ranges up to ~10¹².

> [!warning] Traps
> `i * i` overflow • `n ≤ 2` • 1 is not prime • single-number primality via trial division to `√n` (O(√n)) is fine when only one check is needed • `gcd(0,0)=0`.

**Problem Bank (Math):** 🟢 Happy Number (202), Power of Two (231), Fizz Buzz (412) • 🟡 Count Primes (204), Pow(x, n) (50), Integer to Roman (12), Water and Jug Problem (365), Ugly Number II (264) • 🔴 Max Points on a Line (149), Largest Component Size by Common Factor (952), Super Pow (372)

---

## 2.5 Bit Manipulation

> [!info] Evolutionary Comparison: Replacing Heap Collections with Hardware Bit Registers
> When representing a subset over $\le 32$ (or $\le 64$) boolean flags:
> | Representation | Space per Set (Java) | Union (`A ∪ B`) / Intersect | Membership Check | Cache & GC Impact |
> |---|---|---|---|---|
> | `HashSet<Integer>` ($N$ items) | ~32B/entry + 16B `Integer` $\approx$ **1.5 KB+** | $O(N)$ loop | $O(1)$ + hash/pointer | Heavy heap allocation & GC churn |
> | `boolean[32]` array | 16B header + 32B = **48B** | $O(32)$ loop | $O(1)$ bounds check | 1 array ref + heap indirection |
> | **`int` 32-bit Bitmask** | **4 bytes** (stack/register!) | **1 CPU cycle** (bitwise OR / AND) | **1 cycle** (`(m >> i) & 1`) | **Zero heap alloc**, usable directly as `dp[mask]` array index! |

### 1. Core Concept and Analogy
Integers are **rows of light switches** (bits). Bitwise operators flip, test, and combine switches in a single CPU instruction.

```mermaid
flowchart LR
    subgraph N5["5 = 0101"]
        a3["0"] --- a2["1"] --- a1["0"] --- a0["1"]
    end
    subgraph N3["3 = 0011"]
        b3["0"] --- b2["0"] --- b1["1"] --- b0["1"]
    end
    N5 -->|"5 & 3 = 0001"| AND["1"]
    N5 -->|"5 | 3 = 0111"| OR["7"]
    N5 -->|"5 ^ 3 = 0110"| XOR["6"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**every element appears twice except one**" → **XOR** all (x^x=0, x^0=x)
> - "**power of two**", "count set bits", "Hamming distance"
> - "**subsets** of n ≤ 20 items" → bitmask enumeration / [[#11.4 Bitmask DP - Subsets as Integers|Bitmask DP]]
> - "**without using + / ×**", "swap without temp"
> - "**maximum XOR**" → bitwise [[#5.1 The Trie (Prefix Tree)|Trie]] (Chapter 5)
> - "**O(1) extra space** and numbers in a bounded range" → encode state in bits
> - "flags / permissions / visited sets for tiny n"

### 3. Java Implementation and Methods
| Operator | Meaning | Note |
|---|---|---|
| `&` `\|` `^` `~` | AND, OR, XOR, NOT | |
| `<<` | left shift (×2ⁿ) | `1 << 31` is `Integer.MIN_VALUE` |
| `>>` | **arithmetic** right shift (sign-extending) | keeps sign |
| `>>>` | **logical** right shift (zero-fill) | use for unsigned semantics |

> [!info] Java API
> `Integer.bitCount(x)`, `Integer.highestOneBit(x)`, `Integer.lowestOneBit(x)`, `Integer.numberOfTrailingZeros(x)`, `Integer.numberOfLeadingZeros(x)`, `Integer.toBinaryString(x)`, `Integer.reverse(x)`, `Long.bitCount(x)`, `BitSet` class.

**Essential idioms**
| Goal | Expression |
|---|---|
| Test bit i | `(x >> i) & 1` |
| Set bit i | `x \| (1 << i)` |
| Clear bit i | `x & ~(1 << i)` |
| Toggle bit i | `x ^ (1 << i)` |
| Lowest set bit | `x & -x` |
| Clear lowest set bit | `x & (x - 1)` |
| Power of two (x>0) | `(x & (x - 1)) == 0` |
| Is odd | `(x & 1) == 1` |
| Mask of lowest k bits | `(1 << k) - 1` |

### 4. Clean Code and Walkthrough
```java
public class BitTricks {

    /** Single Number — XOR cancels pairs. LC 136 */
    public int singleNumber(int[] nums) {
        int x = 0;
        for (int n : nums) x ^= n;
        return x;
    }

    /** Single Number III (two singles). LC 260 */
    public int[] singleNumberIII(int[] nums) {
        int xor = 0;
        for (int n : nums) xor ^= n;                 // = a ^ b
        int diffBit = xor & -xor;                    // a bit where a and b differ
        int a = 0;
        for (int n : nums) if ((n & diffBit) != 0) a ^= n;   // partitions into two groups
        return new int[]{a, xor ^ a};
    }

    /** Number of 1 Bits — Brian Kernighan, loops once per set bit. LC 191 */
    public int hammingWeight(int n) {
        int c = 0;
        while (n != 0) { n &= n - 1; c++; }
        return c;
    }

    /** Counting Bits — DP on bits. LC 338 */
    public int[] countBits(int n) {
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) dp[i] = dp[i >> 1] + (i & 1);
        return dp;
    }

    /** Missing Number — XOR with indices. LC 268 */
    public int missingNumber(int[] nums) {
        int x = nums.length;
        for (int i = 0; i < nums.length; i++) x ^= i ^ nums[i];
        return x;
    }

    /** Subsets via bitmask (n ≤ ~20). LC 78 */
    public java.util.List<java.util.List<Integer>> subsets(int[] nums) {
        int n = nums.length;
        java.util.List<java.util.List<Integer>> res = new java.util.ArrayList<>();
        for (int mask = 0; mask < (1 << n); mask++) {
            java.util.List<Integer> cur = new java.util.ArrayList<>();
            for (int i = 0; i < n; i++) if ((mask & (1 << i)) != 0) cur.add(nums[i]);
            res.add(cur);
        }
        return res;
    }

    /** Reverse Bits — unsigned treatment. LC 190 */
    public int reverseBits(int n) {
        int r = 0;
        for (int i = 0; i < 32; i++) { r = (r << 1) | (n & 1); n >>>= 1; }   // >>> not >>
        return r;
    }

    /** Sum of Two Integers without + . LC 371 */
    public int getSum(int a, int b) {
        while (b != 0) {
            int carry = (a & b) << 1;
            a ^= b;                                   // sum without carry
            b = carry;
        }
        return a;
    }
}
```

**Walkthrough highlights**
- `x & (x-1)` clears the lowest set bit → loop iterations = number of 1 bits.
- `x & -x` isolates the lowest set bit (two's complement: `-x = ~x + 1`).
- Single Number III: the XOR of the two uniques has at least one 1; split everything by that bit → two groups, each containing one unique + cancelling pairs.

### 5. Complexity
Most bit tricks are **O(1)** for 32/64-bit values or **O(n)** over arrays, with **O(1)** space. Bitmask enumeration is O(2ⁿ·n).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Single Number (136) • Number of 1 Bits (191) • Power of Two (231) • Missing Number (268) • Counting Bits (338) |
| 🟡 | Single Number II (137) • Single Number III (260) • Subsets (78) • Bitwise AND of Numbers Range (201) • Sum of Two Integers (371) |
| 🔴 | Maximum XOR of Two Numbers (421, Trie) • Maximum Product of Word Lengths (318) • Shortest Path Visiting All Nodes (847, bitmask BFS) |

> [!warning] Traps & Edge Cases
> - `>>` vs `>>>` on negatives (infinite loops with `while (n != 0) n >>= 1`).
> - `1 << 32` in Java wraps (shift distance masked to 5 bits for `int`) → use `1L << 32`.
> - `Math.abs(Integer.MIN_VALUE)` is still negative.
> - `-x` for `MIN_VALUE` overflows to itself.
> - Operator precedence: `==` binds tighter than `&` → write `(x & 1) == 1` with parentheses.

---

## Chapter 2 Self-Test
- [ ] Explain why `HashMap` capacity is a power of two and how the index is computed.
- [ ] What triggers treeification, and what is the lookup cost afterwards?
- [ ] Write an LRU cache from scratch in under 10 minutes.
- [ ] Derive `x & (x-1)` and `x & -x`.
- [ ] Why does the sieve start inner loops at `i*i`?

---

# Chapter 3 - Linear Structures - Linked Lists, Stacks and Queues

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> Dummy nodes • [[#3.1 Linked Lists|Fast and Slow Pointers]] • Cycle detection (Floyd) • Reversal (iterative + recursive) • Stack with `ArrayDeque` • [[#3.3 Monotonic Stack|Monotonic Stack]] • Queue & [[#3.4 Queues (FIFO) and Deque Applications|Monotonic Deque]]

## 3.1 Linked Lists

### 0. The Evolutionary Journey: Array vs. Singly vs. Doubly Linked List
```mermaid
flowchart LR
    SA["Static Array O(1) index"] -->|"Bottleneck: Fixed capacity"| AL["ArrayList O(1) index + O(1) amort append"]
    AL -->|"Bottleneck: O(N) mid-insert / shift & huge contiguous resize"| SLL["Singly Linked List O(1) head insert/splice"]
    SLL -->|"Bottleneck: Cannot remove arbitrary known node without prev pointer"| DLL["Doubly Linked List O(1) arbitrary remove / tail pop"]
```

| Dimension | `int[]` / `ArrayList<E>` | Singly Linked List (`Node`) | Doubly Linked List (`prev` + `next`) |
|---|---|---|---|
| **Random Access `get(i)`** | **$O(1)$** | $O(N)$ | $O(N)$ ($O(\min(i, N-i))$) |
| **Insert / Remove at Head** | $O(N)$ (shift) | **$O(1)$** | **$O(1)$** |
| **Delete Given `Node` Ref** | $O(N)$ | $O(N)$ (need `prev`) | **$O(1)$** (`node.prev.next = node.next`) |
| **JVM Memory Overhead** | 4B/int or ~4B ref/slot (16B if boxed) | ~24B/node + element | **~32B/node** + element |
| **CPU Cache Locality** | **Excellent (contiguous)** | Poor (random heap nodes) | Poor (random heap nodes) |
| **Winning Interview Pattern** | Default sequence, binary search, sort | Fast/slow pointers, cycle detection, merge $K$ lists | **LRU / LFU Cache** (`HashMap` + `DLL`), Browser history |

```java
// Why Arrays lose at head/middle splice vs Linked Lists — and why Singly loses at known-node delete:
// 1. ArrayList.add(0, x): System.arraycopy shifts all N elements right -> O(N) per insert!
// 2. Singly Node prepend: n.next = head; head = n; -> O(1), BUT deleting a middle ref 'target' needs prev!
// 3. Doubly Node delete(target) given direct ref (e.g. from HashMap in LRU): O(1) with ZERO traversal:
void removeKnownNode(DNode target) {
    target.prev.next = target.next;
    target.next.prev = target.prev;
}
```

### 1. Core Concept and Analogy
A linked list is a **scavenger hunt**: each clue (node) holds a value and tells you where the next clue is. No index jumping — you must follow the trail.

```mermaid
flowchart LR
    H["head"] --> A["1"] --> B["2"] --> C["3"] --> D["4"] --> N["null"]
```

Doubly linked (what `java.util.LinkedList` is):

```mermaid
flowchart LR
    X1["1"] <--> X2["2"] <--> X3["3"] <--> X4["4"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Phrase | Technique |
> |---|---|
> | "head may be removed/changed", "merge", "partition", "remove nth" | **Dummy node** |
> | "detect cycle", "find cycle start", "find duplicate number in array [1..n]" | **Floyd fast/slow** |
> | "middle of list", "palindrome list" | Fast/slow, then reverse second half |
> | "k-th node from the end" | Two pointers with gap k |
> | "reverse (part of / in groups of k)" | Iterative 3-pointer reversal |
> | "intersection of two lists" | Two pointers switching heads (length equalisation) |
> | "O(1) insert/delete given node reference", "LRU" | Doubly linked list |
> | "merge k sorted lists" | Heap (Chapter 6) or divide & conquer |

### 3. Java Implementation and Methods
- **Custom node:** `class ListNode { int val; ListNode next; }` (interviews use this; `java.util.LinkedList` is rarely allowed for list problems).
- **JCF `LinkedList<E>`:** doubly linked, implements `List` *and* `Deque`; `addFirst/addLast/removeFirst/removeLast/peekFirst/…` are O(1); `get(i)` is **O(n)**.
- **Memory:** each `LinkedList.Node` ≈ 24 B (header 12 + item/next/prev refs 12) + boxed item 16 B. An `ArrayList<Integer>` costs ≈ 4 B ref + 16 B boxed. Linked lists have **poor cache locality** (pointer chasing) — in practice `ArrayList`/`ArrayDeque` win for most workloads.

| Operation | Singly | Doubly | Array |
|---|---|---|---|
| Access by index | O(n) | O(n) | O(1) |
| Insert/delete at head | O(1) | O(1) | O(n) |
| Insert/delete after a *given node* | O(1) | O(1) | O(n) |
| Delete a *given node* (no prev) | O(n) (O(1) trick: copy next's value) | O(1) | O(n) |
| Search | O(n) | O(n) | O(n) / O(log n) sorted |

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class LinkedListPatterns {
    static class ListNode {
        int val; ListNode next;
        ListNode(int v) { val = v; }
        ListNode(int v, ListNode n) { val = v; next = n; }
    }

    /** Reverse (iterative). LC 206 */
    public ListNode reverseIterative(ListNode head) {
        ListNode prev = null, cur = head;
        while (cur != null) {
            ListNode nxt = cur.next;     // 1. save
            cur.next = prev;             // 2. flip
            prev = cur;                  // 3. advance prev
            cur = nxt;                   // 4. advance cur
        }
        return prev;
    }

    /** Reverse (recursive). Uses O(n) call stack. */
    public ListNode reverseRecursive(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode newHead = reverseRecursive(head.next);
        head.next.next = head;           // the node after head now points back to head
        head.next = null;                // head becomes the tail
        return newHead;
    }

    /** Merge Two Sorted Lists — dummy node. LC 21 */
    public ListNode mergeTwoLists(ListNode a, ListNode b) {
        ListNode dummy = new ListNode(0), tail = dummy;
        while (a != null && b != null) {
            if (a.val <= b.val) { tail.next = a; a = a.next; }
            else                { tail.next = b; b = b.next; }
            tail = tail.next;
        }
        tail.next = (a != null) ? a : b;
        return dummy.next;
    }

    /** Remove Nth Node From End — gap pointers + dummy. LC 19 */
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head), fast = dummy, slow = dummy;
        for (int i = 0; i < n; i++) fast = fast.next;       // create gap of n
        while (fast.next != null) { fast = fast.next; slow = slow.next; }
        slow.next = slow.next.next;                         // slow is just before the target
        return dummy.next;
    }

    /** Linked List Cycle II — Floyd. LC 142 */
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {                  // meeting point inside the cycle
                ListNode p = head;
                while (p != slow) { p = p.next; slow = slow.next; }   // both move 1 step -> meet at cycle start
                return p;
            }
        }
        return null;
    }

    /** Middle of the Linked List. LC 876 (returns 2nd middle for even length) */
    public ListNode middleNode(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
        return slow;
    }

    /** Palindrome Linked List — O(1) space. LC 234 */
    public boolean isPalindrome(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
        ListNode second = reverseIterative(slow);
        for (ListNode a = head, b = second; b != null; a = a.next, b = b.next)
            if (a.val != b.val) return false;
        return true;                              // (restore list if mutation is disallowed)
    }

    /** Reverse Nodes in k-Group. LC 25 */
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0, head), groupPrev = dummy;
        while (true) {
            ListNode kth = groupPrev;
            for (int i = 0; i < k && kth != null; i++) kth = kth.next;
            if (kth == null) break;                         // fewer than k nodes remain
            ListNode groupNext = kth.next, prev = groupNext, cur = groupPrev.next;
            while (cur != groupNext) {                       // reverse within the group
                ListNode nxt = cur.next; cur.next = prev; prev = cur; cur = nxt;
            }
            ListNode oldStart = groupPrev.next;              // becomes group tail
            groupPrev.next = kth;                            // kth is new group head
            groupPrev = oldStart;
        }
        return dummy.next;
    }

    /** Find the Duplicate Number — Floyd on an implicit list. LC 287 */
    public int findDuplicate(int[] nums) {
        int slow = nums[0], fast = nums[0];
        do { slow = nums[slow]; fast = nums[nums[fast]]; } while (slow != fast);
        slow = nums[0];
        while (slow != fast) { slow = nums[slow]; fast = nums[fast]; }
        return slow;
    }
}
```

**Floyd's cycle proof (the part interviewers probe)**
Let `a` = distance head→cycle start, `b` = distance cycle start→meeting point, `c` = cycle length. When they meet, slow travelled `a + b`, fast `2(a + b)`. Fast has done extra full loops: `2(a+b) − (a+b) = a + b = k·c`. So `a = k·c − b`: walking `a` steps from the meeting point lands on the cycle start. Hence resetting one pointer to the head and stepping both by 1 meets at the start.

```mermaid
flowchart LR
    H["head"] -->|"a"| S["cycle start"]
    S -->|"b"| M["meeting point"]
    M -->|"c - b"| S
```

**Reversal visual**
```mermaid
flowchart LR
    subgraph Before
        p0["null"]:::n --- c1["1"] --> c2["2"] --> c3["3"]
    end
    subgraph After
        r3["3"] --> r2["2"] --> r1["1"] --> rn["null"]
    end
    Before ==> After
    classDef n fill:#eee,stroke:#999
```

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| Reverse (iter/recursive) | O(n) | O(1) / O(n) stack |
| Cycle detect, middle, nth-from-end | O(n) | O(1) |
| Merge two lists | O(n+m) | O(1) |
| Merge sort a list | O(n log n) | O(log n) |

**Optimise:** prefer iterative to avoid `StackOverflowError` at ~10⁴–10⁵ depth; use dummy nodes to delete branching logic.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Reverse Linked List (206) • Merge Two Sorted Lists (21) • Linked List Cycle (141) • Middle of the Linked List (876) • Palindrome Linked List (234) • Intersection of Two Linked Lists (160) |
| 🟡 | Remove Nth Node From End (19) • Linked List Cycle II (142) • Add Two Numbers (2) • Reorder List (143) • Sort List (148) • Copy List with Random Pointer (138) |
| 🔴 | Reverse Nodes in k-Group (25) • Merge k Sorted Lists (23) • LFU Cache (460) |

> [!warning] Traps & Edge Cases
> - **Null / single-node lists**; `k` larger than length; `n` equals length (removing the head — dummy node saves you).
> - `fast != null && fast.next != null` (order matters!).
> - Losing the `next` pointer before reassigning.
> - Cycle problems: the list can be modified incorrectly if you break the cycle.
> - **Palindrome list** mutates input; mention you'd restore it.
> - Recursion depth on long lists.

---

## 3.2 Stacks (LIFO) with ArrayDeque

### 0. The Evolutionary Journey: From Fixed Stack Arrays & Synchronized `Vector` to `ArrayDeque`
| Implementation | Thread Lock Overhead? | Cache & Memory Footprint | Dynamic Growth? | Verdict |
|---|---|---|---|---|
| **Raw `int[]` + `top` index** | None | **4B / primitive** (best L1 locality) | Fixed size | Fastest inside tight hot loops (`N` known) |
| **`java.util.Stack<E>` (Legacy)** | **Yes (every call locked)** | `Vector` + boxed `Object`s | Yes ($2\times$) | **Avoid**: slow monitor locks + breaks LIFO via `get(i)` |
| **`LinkedList<E>` as `Deque`** | None | **~24B `Node` alloc per push** | Yes | Wastes GC cycles & misses CPU cache lines |
| **`ArrayDeque<E>` (Recommended)** | None | Circular contiguous `Object[]` | **Yes ($2\times$)** | **Optimal JCF stack/queue** ($O(1)$ amortized, cache friendly) |

> [!info] Why Min-Stack Evolves Beyond Naive $O(N)$ `getMin()`
> Scanning the stack whenever `getMin()` is called takes $O(N)$. Storing a parallel `(value, runningMinSoFar)` tuple on every push records history *monotonically* with zero extra passes → **$O(1)$ `push`, `pop`, `top`, and `getMin`**.

### 1. Core Concept and Analogy
A **stack of plates**: you can only add or remove from the top. Last In, First Out.

```mermaid
flowchart TB
    subgraph Stack["ArrayDeque used as stack"]
        T["top ⬅ push / pop / peek here"]
        S2["..."]
        S1["bottom"]
    end
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**valid parentheses**", "balanced brackets", "nested structures", "decode string"
> - "**undo / backtrack / most recent unmatched**"
> - "evaluate expression", "**reverse Polish notation**", "calculator"
> - "simulate **recursion** iteratively" (DFS, inorder traversal)
> - "**remove adjacent duplicates**", "remove k digits"
> - "**next greater / smaller**" → [[#3.3 Monotonic Stack|Monotonic Stack]] (next section)
> - "**min stack**: get min in O(1)"

### 3. Java Implementation and Methods

> [!warning] Never Use Legacy `java.util.Stack<E>`
> 1. `Stack` extends `Vector` (JDK 1.0): **every single method (`push`, `pop`, `peek`) acquires a `synchronized` monitor lock**, adding pointless overhead in single-threaded DSA code.
> 2. **Broken Encapsulation:** Extending `Vector` leaks `stack.get(i)` and `stack.add(idx, val)`, violating strict LIFO semantics.
> 3. **Why `ArrayDeque` beats `LinkedList`:** `ArrayDeque` stores elements in a contiguous circular array (power-of-two capacity, amortized $O(1)$ grow) with **zero `Node` wrapper allocations** and vastly better CPU cache locality. Only choose `LinkedList` if you explicitly need `null` elements or $O(1)$ `Iterator.remove()`.

> [!info] Use `Deque<Integer> stack = new ArrayDeque<>();`
> | Stack op | Method | Notes |
> |---|---|---|
> | push | `push(x)` = `addFirst` | throws on `null` |
> | pop | `pop()` = `removeFirst` | throws `NoSuchElementException` if empty |
> | peek | `peek()` = `peekFirst` | returns `null` if empty |
> | empty? | `isEmpty()` | |
>
> **Why not `java.util.Stack`?** It extends `Vector` (every method `synchronized`), allows index access that breaks LIFO discipline. `ArrayDeque` is a **resizable circular array** → faster, less memory (no node objects).

**Custom stack via array:** `int[] data; int top = -1;` — O(1) push/pop with zero boxing.

```mermaid
flowchart LR
    subgraph Circular["ArrayDeque circular buffer"]
        i0["[0]"] --- i1["[1] head"] --- i2["[2]"] --- i3["[3]"] --- i4["[4] tail"] --- i5["[5]"]
    end
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class StackPatterns {

    /** Valid Parentheses. LC 20 */
    public boolean isValid(String s) {
        Deque<Character> st = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            switch (c) {
                case '(' -> st.push(')');       // push the EXPECTED closer
                case '[' -> st.push(']');
                case '{' -> st.push('}');
                default -> { if (st.isEmpty() || st.pop() != c) return false; }
            }
        }
        return st.isEmpty();
    }

    /** Min Stack — O(1) getMin. LC 155 */
    static class MinStack {
        private final Deque<int[]> st = new ArrayDeque<>();   // {value, minSoFar}
        public void push(int x) {
            int min = st.isEmpty() ? x : Math.min(x, st.peek()[1]);
            st.push(new int[]{x, min});
        }
        public void pop() { st.pop(); }
        public int top() { return st.peek()[0]; }
        public int getMin() { return st.peek()[1]; }
    }

    /** Evaluate Reverse Polish Notation. LC 150 */
    public int evalRPN(String[] tokens) {
        Deque<Integer> st = new ArrayDeque<>();
        for (String t : tokens) {
            switch (t) {
                case "+" -> st.push(st.pop() + st.pop());
                case "*" -> st.push(st.pop() * st.pop());
                case "-" -> { int b = st.pop(), a = st.pop(); st.push(a - b); }   // order matters
                case "/" -> { int b = st.pop(), a = st.pop(); st.push(a / b); }
                default  -> st.push(Integer.parseInt(t));
            }
        }
        return st.pop();
    }

    /** Decode String "3[a2[c]]" -> "accaccacc". LC 394 */
    public String decodeString(String s) {
        Deque<Integer> counts = new ArrayDeque<>();
        Deque<StringBuilder> parts = new ArrayDeque<>();
        StringBuilder cur = new StringBuilder();
        int k = 0;
        for (char c : s.toCharArray()) {
            if (Character.isDigit(c)) k = k * 10 + (c - '0');
            else if (c == '[') { counts.push(k); parts.push(cur); cur = new StringBuilder(); k = 0; }
            else if (c == ']') {
                StringBuilder prev = parts.pop();
                prev.append(String.valueOf(cur).repeat(counts.pop()));
                cur = prev;
            } else cur.append(c);
        }
        return cur.toString();
    }

    /** Remove K Digits — greedy monotonic stack. LC 402 */
    public String removeKdigits(String num, int k) {
        StringBuilder st = new StringBuilder();             // used as a stack
        for (char c : num.toCharArray()) {
            while (k > 0 && st.length() > 0 && st.charAt(st.length() - 1) > c) {
                st.setLength(st.length() - 1); k--;
            }
            st.append(c);
        }
        st.setLength(st.length() - k);                       // if k remains, drop from the end
        int i = 0;
        while (i < st.length() && st.charAt(i) == '0') i++;   // strip leading zeros
        String res = st.substring(i);
        return res.isEmpty() ? "0" : res;
    }
}
```

### 5. Complexity
All stack ops O(1); the above algorithms are **O(n)** time, **O(n)** space (Min Stack O(1) per op).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Valid Parentheses (20) • Min Stack (155) • Implement Queue using Stacks (232) • Baseball Game (682) |
| 🟡 | Evaluate Reverse Polish Notation (150) • Decode String (394) • Basic Calculator II (227) • Remove K Digits (402) • Simplify Path (71) |
| 🔴 | Basic Calculator (224) • Longest Valid Parentheses (32) • Largest Rectangle in Histogram (84) |

> [!warning] Traps
> `pop()` on empty → exception • operand order for `-` and `/` • multi-digit numbers • negative numbers/unary minus in calculators • integer division toward zero.

---

## 3.3 Monotonic Stack

### 0. The Evolutionary Journey: From $O(N^2)$ Forward Scan to $O(N)$ Dominated Pruning
| Approach (Next Greater Element) | Time | Space | Bottleneck / Why Evolve? |
|---|---|---|---|
| **Brute Force Nested Loop** | $O(N^2)$ | $O(1)$ | For every index `i`, repeatedly walks past smaller intermediate bars (`j = i+1..n`) |
| **BST / `TreeSet` of Waiting Indices** | $O(N \log N)$ | $O(N)$ | Resolves waiting elements `< curr` without re-scanning, **but pays $O(\log N)$ per insert/pop** |
| **Monotonic Stack (`ArrayDeque`)** | **$O(N)$** | $O(N)$ | Waiting unresolved elements are *automatically* sorted monotonically on the stack! Each element enters once and pops at most once → $2N$ operations total |

```java
// Stage 1 (Brute Force O(N^2)): Re-scans already-eliminated smaller bars for EVERY i.
int[] nextGreaterBrute(int[] nums) {
    int[] ans = new int[nums.length]; Arrays.fill(ans, -1);
    for (int i = 0; i < nums.length; i++)
        for (int j = i + 1; j < nums.length; j++)
            if (nums[j] > nums[i]) { ans[i] = nums[j]; break; }
    return ans;
}

// Stage 2 (Monotonic Stack O(N)): Each index is pushed ONCE and popped AT MOST ONCE -> <= 2N ops total!
int[] nextGreaterMonotonic(int[] nums) {
    int[] ans = new int[nums.length]; Arrays.fill(ans, -1);
    Deque<Integer> st = new ArrayDeque<>();       // holds indices awaiting a strictly greater element
    for (int i = 0; i < nums.length; i++) {
        while (!st.isEmpty() && nums[st.peek()] < nums[i]) ans[st.pop()] = nums[i];
        st.push(i);
    }
    return ans;
}
```

### 1. Core Concept and Analogy
> 🎤 **A crowd photo from the side:** people standing in a line; each person can only see the first *taller* person ahead. As you walk along, anyone shorter than the newcomer is "dominated" and will never be the answer again — remove them. What's left in the stack is always monotone.

```mermaid
flowchart LR
    subgraph S1["i=0 push 2"]
        a["2"]
    end
    subgraph S2["i=1 val 1 → push"]
        b["2, 1"]
    end
    subgraph S3["i=2 val 3 → pop 1 and 2 (their next greater = 3)"]
        c["3"]
    end
    S1 --> S2 --> S3
```

### 2. Pattern Recognition
> [!tip] Pattern Match — this is a FAANG favourite
> - "**next greater element**", "**next smaller**", "previous greater/smaller"
> - "**daily temperatures**", "stock **span**", "how many days until warmer"
> - "**largest rectangle in histogram**", "maximal rectangle"
> - "**trapping rain water**" (alt solution), "sum of subarray minimums"
> - "**remove k digits / smallest subsequence / remove duplicate letters**" (lexicographic greedy)
> - Brute force is "for each i, scan right until X" → O(n²) → *each element is popped once* → O(n)

| Want | Stack keeps | Pop while |
|---|---|---|
| Next **Greater** | decreasing values | `stack.top < cur` |
| Next **Smaller** | increasing values | `stack.top > cur` |
| Previous greater/smaller | scan left→right, answer = stack top **before** push | same conditions |

**Rule:** store **indices**, not values, so you can compute distances/widths.

### 3. Java Implementation
`Deque<Integer> st = new ArrayDeque<>();` (indices). Circular arrays: iterate `0 … 2n−1` using `i % n`. Use a strict vs non-strict comparison deliberately — **it controls how duplicates are handled**.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class MonotonicStackPatterns {

    /** Next Greater Element (circular). LC 503 */
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] res = new int[n];
        Arrays.fill(res, -1);
        Deque<Integer> st = new ArrayDeque<>();
        for (int i = 0; i < 2 * n; i++) {
            int cur = nums[i % n];
            while (!st.isEmpty() && nums[st.peek()] < cur) res[st.pop()] = cur;   // cur is the answer for popped indices
            if (i < n) st.push(i);
        }
        return res;
    }

    /** Daily Temperatures. LC 739 */
    public int[] dailyTemperatures(int[] t) {
        int[] ans = new int[t.length];
        Deque<Integer> st = new ArrayDeque<>();               // indices with decreasing temps
        for (int i = 0; i < t.length; i++) {
            while (!st.isEmpty() && t[st.peek()] < t[i]) {
                int j = st.pop();
                ans[j] = i - j;
            }
            st.push(i);
        }
        return ans;
    }

    /** Largest Rectangle in Histogram. LC 84 */
    public int largestRectangleArea(int[] h) {
        int n = h.length, best = 0;
        Deque<Integer> st = new ArrayDeque<>();               // increasing heights
        for (int i = 0; i <= n; i++) {
            int cur = (i == n) ? 0 : h[i];                     // sentinel 0 flushes the stack
            while (!st.isEmpty() && h[st.peek()] >= cur) {
                int height = h[st.pop()];
                int left = st.isEmpty() ? -1 : st.peek();      // previous smaller index
                best = Math.max(best, height * (i - left - 1)); // i is next smaller index
            }
            st.push(i);
        }
        return best;
    }

    /** Sum of Subarray Minimums — contribution technique. LC 907 */
    public int sumSubarrayMins(int[] a) {
        final int MOD = 1_000_000_007;
        int n = a.length;
        int[] left = new int[n], right = new int[n];
        Deque<Integer> st = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {                           // previous STRICTLY smaller
            while (!st.isEmpty() && a[st.peek()] > a[i]) st.pop();
            left[i] = st.isEmpty() ? -1 : st.peek();
            st.push(i);
        }
        st.clear();
        for (int i = n - 1; i >= 0; i--) {                      // next smaller-or-equal (tie-break!)
            while (!st.isEmpty() && a[st.peek()] >= a[i]) st.pop();
            right[i] = st.isEmpty() ? n : st.peek();
            st.push(i);
        }
        long total = 0;
        for (int i = 0; i < n; i++)
            total = (total + (long) a[i] * (i - left[i]) % MOD * (right[i] - i)) % MOD;
        return (int) total;
    }

    /** Trapping Rain Water — stack version. LC 42 */
    public int trap(int[] h) {
        Deque<Integer> st = new ArrayDeque<>();
        int water = 0;
        for (int i = 0; i < h.length; i++) {
            while (!st.isEmpty() && h[st.peek()] < h[i]) {
                int bottom = h[st.pop()];
                if (st.isEmpty()) break;
                int width = i - st.peek() - 1;
                water += width * (Math.min(h[st.peek()], h[i]) - bottom);
            }
            st.push(i);
        }
        return water;
    }
}
```

**Walkthrough (Histogram)**
For each bar popped, the stack guarantees: the new top is the **previous smaller** bar, and the current `i` is the **next smaller** bar. Thus the popped bar's max rectangle spans `(left+1 … i−1)`. A trailing `0` sentinel pops everything.

> [!tip] Contribution technique
> For min/max-of-all-subarrays problems, count for each element **how many subarrays it is the min of**: `(i − prevSmaller) × (nextSmaller − i)`. Break ties asymmetrically (one side strict, other non-strict) to avoid double counting.

### 5. Complexity
**O(n)** time (each index pushed/popped once), **O(n)** space.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Next Greater Element I (496) • Final Prices With a Special Discount (1475) |
| 🟡 | Daily Temperatures (739) • Next Greater Element II (503) • Online Stock Span (901) • Remove Duplicate Letters (316) • Asteroid Collision (735) • Sum of Subarray Minimums (907) |
| 🔴 | Largest Rectangle in Histogram (84) • Maximal Rectangle (85) • Trapping Rain Water (42) • Car Fleet II (1776) |

> [!warning] Traps
> Strict vs non-strict comparisons with duplicates • forgetting the sentinel flush • storing values instead of indices • circular arrays need two passes • overflow in area/contribution (use `long`).

---

## 3.4 Queues (FIFO) and Deque Applications

### 0. The Evolutionary Journey: Sliding Window Maximum (`O(N*K)` → `O(N log K)` → `O(N)` Monotonic Deque)
```mermaid
flowchart LR
    BF["1. Scan Every Window of Size K: O(N * K)"] -->|"Bottleneck: Recomputes overlapping K-1 items every step"| PQ["2. Max-Heap / TreeMap: O(N log K)"]
    PQ -->|"Bottleneck: Pays O(log K) heapify & keeps stale/dominated elements"| MD["3. Monotonic Deque: O(N) - Discards dominated & out-of-window elements immediately"]
```

| Strategy (LC 239 Sliding Window Max) | Time | Space | Bottleneck / Why Evolve? |
|---|---|---|---|
| **Brute Force Window Scan** | $O(N \cdot K)$ | $O(1)$ | For $N=10^5, K=5\times 10^4$, performs $2.5 \times 10^9$ comparisons (TLE) |
| **Max-Heap (Lazy Deletion) / `TreeMap`** | $O(N \log K)$ | $O(N)$ / $O(K)$ | Logarithmic tree/heap updates; heap accumulates stale expired elements |
| **Monotonic Decreasing `ArrayDeque`** | **$O(N)$** | $O(K)$ | Any older smaller element behind a newcomer can **never** win any future window — evict from `back`! |

```java
// Monotonic Deque breakthrough: stores INDICES in decreasing value order so front == window max!
int[] maxSlidingWindowOpt(int[] nums, int k) {
    int[] res = new int[nums.length - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < nums.length; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();       // 1. evict expired left idx
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast(); // 2. evict dominated tails
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
```

### 1. Core Concept and Analogy
A **ticket line**: first person in is first served. A **deque** is a line you can join or leave from both ends (like a shared hallway).

```mermaid
flowchart LR
    IN["offer / add ➜"] --> Q1["1"] --> Q2["2"] --> Q3["3"] --> OUT["➜ poll / remove"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**level by level**", "**minimum steps**", shortest path in unweighted graph/grid → [[#7.2 BFS - Shortest Path in Unweighted Graphs and Multi-Source BFS|BFS]] (queue)
> - "**sliding window max/min**" → [[#3.4 Queues (FIFO) and Deque Applications|Monotonic Deque]]
> - "process in arrival order", "task scheduler", "hit counter", "recent calls" → queue with time expiry
> - "**implement queue using stacks / stack using queues**"
> - "**circular buffer / ring**", "design circular queue"
> - "**0-1 BFS**" (edge weights 0 or 1) → deque: push 0-weight to front, 1-weight to back

### 3. Java Implementation and Methods
| Interface | Class | Notes |
|---|---|---|
| `Queue<E>` | **`ArrayDeque`** (preferred), `LinkedList`, `PriorityQueue` | |
| `Deque<E>` | **`ArrayDeque`**, `LinkedList` | |

> [!info] Queue API (two families)
> | | Throws exception | Returns special value |
> |---|---|---|
> | Insert | `add(e)` | **`offer(e)`** |
> | Remove | `remove()` | **`poll()`** (null if empty) |
> | Examine | `element()` | **`peek()`** |
>
> Deque adds `offerFirst/offerLast/pollFirst/pollLast/peekFirst/peekLast`.

Use the **`offer/poll/peek`** family in algorithms (no exceptions). `ArrayDeque` is backed by a **circular array** (doubles on full); amortised O(1) at both ends; no nulls.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class QueuePatterns {

    /** Queue using two stacks — amortised O(1). LC 232 */
    static class MyQueue {
        private final Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
        public void push(int x) { in.push(x); }
        public int pop() { shift(); return out.pop(); }
        public int peek() { shift(); return out.peek(); }
        public boolean empty() { return in.isEmpty() && out.isEmpty(); }
        private void shift() { if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop()); }  // only when out is empty
    }

    /** Number of Recent Calls — expiring queue. LC 933 */
    static class RecentCounter {
        private final Queue<Integer> q = new ArrayDeque<>();
        public int ping(int t) {
            q.offer(t);
            while (q.peek() < t - 3000) q.poll();
            return q.size();
        }
    }

    /** Design Circular Queue — fixed array. LC 622 */
    static class MyCircularQueue {
        private final int[] a; private int head = 0, size = 0;
        MyCircularQueue(int k) { a = new int[k]; }
        public boolean enQueue(int v) { if (isFull()) return false; a[(head + size++) % a.length] = v; return true; }
        public boolean deQueue() { if (isEmpty()) return false; head = (head + 1) % a.length; size--; return true; }
        public int Front() { return isEmpty() ? -1 : a[head]; }
        public int Rear() { return isEmpty() ? -1 : a[(head + size - 1) % a.length]; }
        public boolean isEmpty() { return size == 0; }
        public boolean isFull() { return size == a.length; }
    }

    /** Shortest subarray with sum ≥ K, allows negatives — prefix + MONOTONIC DEQUE. LC 862 */
    public int shortestSubarray(int[] nums, int k) {
        int n = nums.length;
        long[] p = new long[n + 1];
        for (int i = 0; i < n; i++) p[i + 1] = p[i] + nums[i];
        Deque<Integer> dq = new ArrayDeque<>();                 // indices with increasing prefix values
        int best = Integer.MAX_VALUE;
        for (int i = 0; i <= n; i++) {
            while (!dq.isEmpty() && p[i] - p[dq.peekFirst()] >= k) best = Math.min(best, i - dq.pollFirst());
            while (!dq.isEmpty() && p[dq.peekLast()] >= p[i]) dq.pollLast();   // can never be a better start
            dq.offerLast(i);
        }
        return best == Integer.MAX_VALUE ? -1 : best;
    }

    /** Rotten oranges preview — multi-source BFS (full treatment: Chapter 7). LC 994 */
    public int orangesRotting(int[][] g) {
        int R = g.length, C = g[0].length, fresh = 0, minutes = 0;
        Queue<int[]> q = new ArrayDeque<>();
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) {
                if (g[r][c] == 2) q.offer(new int[]{r, c});
                else if (g[r][c] == 1) fresh++;
            }
        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!q.isEmpty() && fresh > 0) {
            for (int sz = q.size(); sz > 0; sz--) {            // process one whole level
                int[] cur = q.poll();
                for (int[] d : dirs) {
                    int nr = cur[0] + d[0], nc = cur[1] + d[1];
                    if (nr >= 0 && nc >= 0 && nr < R && nc < C && g[nr][nc] == 1) {
                        g[nr][nc] = 2; fresh--; q.offer(new int[]{nr, nc});
                    }
                }
            }
            minutes++;
        }
        return fresh == 0 ? minutes : -1;
    }
}
```

**Walkthrough highlights**
- *Two-stack queue:* each element moves `in → out` at most once → amortised O(1).
- *Circular queue:* `(head + size) % cap` gives the tail slot; no shifting needed.
- *Shortest subarray ≥ K:* the deque is monotonic in prefix values; front-pops answer queries, back-pops discard dominated starts. Each index enters/leaves once → O(n).
- *BFS level loop:* capture `q.size()` first to process one level at a time (counts minutes/steps).

### 5. Complexity
| Structure | Insert/Remove ends | Search |
|---|---|---|
| `ArrayDeque` | amortised O(1) | O(n) |
| `LinkedList` as Deque | O(1) | O(n) |
| `PriorityQueue` | O(log n) | O(n) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Implement Queue using Stacks (232) • Implement Stack using Queues (225) • Number of Recent Calls (933) |
| 🟡 | Design Circular Queue (622) • Rotting Oranges (994) • Task Scheduler (621) • Moving Average from Data Stream (346) • Walls and Gates (286) |
| 🔴 | Sliding Window Maximum (239) • Shortest Subarray with Sum at Least K (862) • Constrained Subsequence Sum (1425) |

> [!warning] Traps
> `Queue<int[]>` with `offer(new int[]{…})` allocates; reuse encoding `r * C + c` for speed • `ArrayDeque` throws on `null` • using `LinkedList.remove(int)` accidentally (index vs object overload!) — `list.remove(Integer.valueOf(x))` • not capturing `size()` before the level loop.

---

## Chapter 3 Self-Test
- [ ] Prove Floyd's cycle start formula from scratch.
- [ ] Write reverse-linked-list iteratively & recursively, and explain call-stack usage.
- [ ] Explain why a monotonic stack is O(n) despite the nested `while`.
- [ ] Solve Largest Rectangle in Histogram and explain the sentinel.
- [ ] Explain why `ArrayDeque` beats `Stack` and `LinkedList`.

---

# Chapter 4 - Deep Dive - Trees and Binary Search Trees

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> Tree properties • 4 traversals (recursive + iterative) • Views (top/bottom/left/right/vertical) • [[#4.3 Morris Traversal (O(1) Space)|Morris Traversal]] • Serialization • [[#4.4 Serialization Deserialization and Lowest Common Ancestor|Lowest Common Ancestor]] • BST validation, successor/predecessor • Red-Black tree concept (`TreeMap`)

## 4.1 Core Properties and Traversals

### 0. The Evolutionary Journey: From Linear Chains to Hierarchical Trees & Iterative Stacks
```mermaid
flowchart LR
    LL["Linear Array / List: O(N) search or O(N) insert"] -->|"Need fast dynamic hierarchy"| BT["Binary Tree + Recursive DFS: Clean, O(H) JVM stack"]
    BT -->|"Bottleneck: Skewed tree H = 10^5 causes StackOverflowError"| IT["Iterative Stack DFS (ArrayDeque): Heap stack handles H = 10^5"]
    IT -->|"Want shortest depth / level grouping?"| BFS["Level-Order BFS: O(W) queue"]
    IT -->|"Need O(1) extra space?"| MOR["Morris Traversal: O(1) pointer threading"]
```

| Traversal Engine | Extra Space | Max Safe Depth ($H$) | Ordering & Heap Cost | When to Choose |
|---|---|---|---|---|
| **Recursive DFS** | $O(H)$ JVM call stack | ~$10^4$ (`StackOverflowError` above!) | Minimal code, zero explicit objects | Balanced trees, LeetCode $N \le 10^4$ |
| **Iterative `ArrayDeque` DFS** | $O(H)$ heap deque | Unlimited (bounded by RAM) | Small contiguous array | Production code / deep skewed trees |
| **Level-Order `ArrayDeque` BFS** | $O(W)$ (up to $N/2$) | Unlimited | Level-by-level grouping | Minimum depth, right/top views, shortest hops |
| **Morris Threaded Traversal** | **$O(1)$** | Unlimited | Mutates & restores `right` pointers | Strict $O(1)$ extra memory follow-up |

### 1. Core Concept and Analogy
A tree is a **company org chart**: one CEO (root), each manager (node) has direct reports (children), no loops. A **binary** tree allows ≤ 2 children. Recursion is the natural fit because every subtree is itself a tree.

```mermaid
flowchart TB
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

| Term | Meaning |
|---|---|
| Depth of node | edges from root |
| Height of node | edges to deepest leaf (leaf = 0, or 1 in some books — **state your convention**) |
| Complete tree | all levels full except last, filled left→right (heaps) |
| Perfect tree | all levels full: `2^(h+1) − 1` nodes |
| Balanced | heights of left/right differ ≤ 1 at every node |
| Skewed | degenerate to a linked list → height n |
| BST | left < node < right (for every node, not just parent) |

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Phrase | Approach |
> |---|---|
> | "depth / height / diameter / balanced / symmetric / same tree / path sum" | **DFS recursion (post-order: combine children's results)** |
> | "level order / minimum depth / right side view / zigzag / by level" | **BFS with level loop** |
> | "sorted order of BST / kth smallest / validate BST" | **Inorder** |
> | "copy / serialize / construct from traversal" | **Preorder** (root first) |
> | "delete tree / evaluate expression tree / need children's answers first" | **Postorder** |
> | "path between two nodes / ancestor" | **LCA** |
> | "vertical / top / bottom view" | **BFS with column index** (or DFS with row+col) |
> | "O(1) space traversal" | **Morris** |

### 3. Java Implementation and Methods
```java
public class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int v) { val = v; }
}
```
- **Memory:** `TreeNode` ≈ 12 header + 4 val + 4 left + 4 right = 24 B (compressed oops). A million-node tree ≈ 24 MB, scattered on the heap (poor locality compared to array-based heaps).
- **Recursion limit:** Java default stack ≈ 10–20k frames. A skewed tree of 10⁵ nodes → `StackOverflowError` ⇒ use **iterative** traversal or run in a `new Thread(null, runnable, "t", 1<<26)`.
- Queue for BFS: `ArrayDeque<TreeNode>` (no `null`s! Check children before `offer`).

**The 4 traversals at a glance** (for the tree above)

```mermaid
flowchart LR
    P["Preorder: root, L, R → 1 2 4 5 3 6 7"]
    I["Inorder: L, root, R → 4 2 5 1 6 3 7"]
    Q["Postorder: L, R, root → 4 5 2 6 7 3 1"]
    L["Level order → 1 | 2 3 | 4 5 6 7"]
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class TreeTraversals {

    // ---------- Recursive ----------
    void preorder(TreeNode n, List<Integer> out) {
        if (n == null) return;
        out.add(n.val); preorder(n.left, out); preorder(n.right, out);
    }
    void inorder(TreeNode n, List<Integer> out) {
        if (n == null) return;
        inorder(n.left, out); out.add(n.val); inorder(n.right, out);
    }
    void postorder(TreeNode n, List<Integer> out) {
        if (n == null) return;
        postorder(n.left, out); postorder(n.right, out); out.add(n.val);
    }

    // ---------- Iterative ----------
    /** Inorder — "go left as far as possible, visit, go right". LC 94 */
    public List<Integer> inorderIter(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Deque<TreeNode> st = new ArrayDeque<>();
        TreeNode cur = root;
        while (cur != null || !st.isEmpty()) {
            while (cur != null) { st.push(cur); cur = cur.left; }
            cur = st.pop();
            res.add(cur.val);
            cur = cur.right;
        }
        return res;
    }

    /** Preorder iterative. LC 144 — push right first so left pops first */
    public List<Integer> preorderIter(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        Deque<TreeNode> st = new ArrayDeque<>();
        st.push(root);
        while (!st.isEmpty()) {
            TreeNode n = st.pop();
            res.add(n.val);
            if (n.right != null) st.push(n.right);
            if (n.left != null) st.push(n.left);
        }
        return res;
    }

    /** Postorder iterative trick: modified preorder (root,R,L) then reverse. LC 145 */
    public List<Integer> postorderIter(TreeNode root) {
        LinkedList<Integer> res = new LinkedList<>();
        if (root == null) return res;
        Deque<TreeNode> st = new ArrayDeque<>();
        st.push(root);
        while (!st.isEmpty()) {
            TreeNode n = st.pop();
            res.addFirst(n.val);                       // prepend == reverse at the end
            if (n.left != null) st.push(n.left);
            if (n.right != null) st.push(n.right);
        }
        return res;
    }

    /** Level order — the "size snapshot" pattern. LC 102 */
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        if (root == null) return res;
        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);
        while (!q.isEmpty()) {
            int size = q.size();                        // nodes in this level
            List<Integer> level = new ArrayList<>(size);
            for (int i = 0; i < size; i++) {
                TreeNode n = q.poll();
                level.add(n.val);
                if (n.left != null) q.offer(n.left);
                if (n.right != null) q.offer(n.right);
            }
            res.add(level);
        }
        return res;
    }

    // ---------- DFS "return info upward" templates ----------
    /** Max depth. LC 104 */
    public int maxDepth(TreeNode n) { return n == null ? 0 : 1 + Math.max(maxDepth(n.left), maxDepth(n.right)); }

    /** Diameter — global variable + height return. LC 543 */
    private int diameter;
    public int diameterOfBinaryTree(TreeNode root) { diameter = 0; height(root); return diameter; }
    private int height(TreeNode n) {
        if (n == null) return 0;
        int l = height(n.left), r = height(n.right);
        diameter = Math.max(diameter, l + r);           // path THROUGH this node
        return 1 + Math.max(l, r);                      // path going UP (single branch)
    }

    /** Balanced? O(n) — return -1 as "unbalanced" sentinel. LC 110 */
    public boolean isBalanced(TreeNode root) { return check(root) != -1; }
    private int check(TreeNode n) {
        if (n == null) return 0;
        int l = check(n.left); if (l == -1) return -1;
        int r = check(n.right); if (r == -1) return -1;
        return Math.abs(l - r) > 1 ? -1 : 1 + Math.max(l, r);
    }

    /** Maximum Path Sum — clamp negatives to 0. LC 124 */
    private int maxPath;
    public int maxPathSum(TreeNode root) { maxPath = Integer.MIN_VALUE; gain(root); return maxPath; }
    private int gain(TreeNode n) {
        if (n == null) return 0;
        int l = Math.max(0, gain(n.left)), r = Math.max(0, gain(n.right));
        maxPath = Math.max(maxPath, n.val + l + r);
        return n.val + Math.max(l, r);
    }
}
```

**Walkthrough highlights**
- **Iterative inorder:** the inner `while` dives left; popping visits the node; then we pivot into the right subtree. The stack always holds the "ancestors still waiting for their turn".
- **Level order:** `size = q.size()` snapshots the level boundary — essential for "by level" outputs, right-side view (last in level), zigzag (reverse alternate lists), min depth (first leaf level).
- **Diameter / Max path sum** use the "**two answers**" pattern: the value *returned up* (single branch) differs from the value *recorded globally* (both branches).

### 5. Complexity
| Traversal | Time | Space |
|---|---|---|
| DFS recursive | O(n) | O(h) call stack (h = n worst, log n balanced) |
| DFS iterative | O(n) | O(h) |
| BFS | O(n) | O(w) w = max width (up to n/2) |
| Morris | O(n) | **O(1)** |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Maximum Depth (104) • Invert Binary Tree (226) • Symmetric Tree (101) • Same Tree (100) • Path Sum (112) • Diameter of Binary Tree (543) • Balanced Binary Tree (110) |
| 🟡 | Binary Tree Level Order Traversal (102) • Zigzag Level Order (103) • Right Side View (199) • Construct from Preorder & Inorder (105) • Path Sum II (113) • Flatten Binary Tree to Linked List (114) • Populating Next Right Pointers (116) |
| 🔴 | Binary Tree Maximum Path Sum (124) • Binary Tree Cameras (968) • Vertical Order Traversal (987) • Recover BST (99) |

> [!warning] Traps & Edge Cases
> - `null` root, single node, skewed tree (stack overflow).
> - **Height conventions** (nodes vs edges) change the diameter formula by ±1.
> - **Path sum with negative values:** can't prune early when current sum exceeds target.
> - `Integer.MIN_VALUE` as initial max when node values can equal it → use `Long` or `null`.
> - BFS using `ArrayDeque.offer(null)` throws NPE.

---

## 4.2 Tree Views and Layouts

### 0. The Evolutionary Journey: From `O(N log N)` DFS Sorting to `O(N)` BFS Column Bucketing
| Approach | Time | Why Evolve? |
|---|---|---|
| **DFS + Full Node Sort (`(col, row, val)`)** | $O(N \log N)$ | DFS can reach a deep `(row=5, col=0)` node *before* shallow `(row=1, col=0)`, forcing extra sorting |
| **BFS + `TreeMap<col, List>`** | $O(N \log C)$ | BFS guarantees shallow-to-deep row order natively; `TreeMap` sorts $C$ columns automatically |
| **BFS + `HashMap<col, List>` + `minCol..maxCol`** | **$O(N)$** | Tracking `minCol`/`maxCol` bounds removes `TreeMap` $\log C$ comparisons completely! |

### 1. Core Concept and Analogy
Imagine **photographing the tree** from different sides: from the top (what's visible looking down), bottom, left, right. Assign each node a **horizontal distance (HD)** from the root: left child = `HD − 1`, right child = `HD + 1`.

```mermaid
flowchart TB
    R(("1<br/>hd=0")) --> A(("2<br/>hd=-1"))
    R --> B(("3<br/>hd=+1"))
    A --> C(("4<br/>hd=-2"))
    A --> D(("5<br/>hd=0"))
    B --> E(("6<br/>hd=0"))
    B --> F(("7<br/>hd=+2"))
```
Columns: `-2:[4]  -1:[2]  0:[1,5,6]  +1:[3]  +2:[7]`
Top view = first node per column (by level) → `4 2 1 3 7`. Bottom view = last node per column → `4 2 6 3 7`.

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**top view / bottom view**" → BFS + `TreeMap<hd, node>` (first-seen vs overwrite)
> - "**vertical order**" → group by column; ties sorted by (row, value) (LC 987)
> - "**left / right side view**" → BFS first/last of each level (or DFS with depth check)
> - "**boundary traversal**" → left boundary + leaves + reversed right boundary
> - "**diagonal traversal**" → group by `hd` where only left moves change it

### 3. Java Implementation and Methods
- `TreeMap<Integer, ...>` keeps columns ordered automatically (O(log c) per op). Or track `minCol/maxCol` and use a `HashMap` → O(n) overall.
- Queue holds a **pair** (node, hd): use `Queue<Object[]>`, a tiny `record Pair(TreeNode node, int col)`, or two parallel queues.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class TreeViews {
    record Entry(TreeNode node, int col) {}

    /** Top view (GfG) — BFS, first node seen in each column */
    public List<Integer> topView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        Map<Integer, Integer> firstInCol = new TreeMap<>();
        Queue<Entry> q = new ArrayDeque<>();
        q.offer(new Entry(root, 0));
        while (!q.isEmpty()) {
            Entry e = q.poll();
            firstInCol.putIfAbsent(e.col(), e.node().val);          // BFS => shallowest first
            if (e.node().left != null)  q.offer(new Entry(e.node().left,  e.col() - 1));
            if (e.node().right != null) q.offer(new Entry(e.node().right, e.col() + 1));
        }
        return new ArrayList<>(firstInCol.values());
    }

    /** Bottom view — same traversal but OVERWRITE */
    public List<Integer> bottomView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        Map<Integer, Integer> lastInCol = new TreeMap<>();
        Queue<Entry> q = new ArrayDeque<>();
        q.offer(new Entry(root, 0));
        while (!q.isEmpty()) {
            Entry e = q.poll();
            lastInCol.put(e.col(), e.node().val);                   // later (deeper/right) overwrites
            if (e.node().left != null)  q.offer(new Entry(e.node().left,  e.col() - 1));
            if (e.node().right != null) q.offer(new Entry(e.node().right, e.col() + 1));
        }
        return new ArrayList<>(lastInCol.values());
    }

    /** Right Side View — last node of each level. LC 199 */
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);
        while (!q.isEmpty()) {
            for (int i = q.size(); i > 0; i--) {
                TreeNode n = q.poll();
                if (i == 1) res.add(n.val);                          // last of the level
                if (n.left != null) q.offer(n.left);
                if (n.right != null) q.offer(n.right);
            }
        }
        return res;                                                  // left view: i == q.size() snapshot's first
    }

    /** Vertical Order Traversal — sort by (col, row, value). LC 987 */
    public List<List<Integer>> verticalTraversal(TreeNode root) {
        List<int[]> nodes = new ArrayList<>();                       // {col, row, val}
        dfs(root, 0, 0, nodes);
        nodes.sort((a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0])
                           : a[1] != b[1] ? Integer.compare(a[1], b[1])
                           : Integer.compare(a[2], b[2]));
        List<List<Integer>> res = new ArrayList<>();
        int prevCol = Integer.MIN_VALUE;
        for (int[] n : nodes) {
            if (n[0] != prevCol) { res.add(new ArrayList<>()); prevCol = n[0]; }
            res.get(res.size() - 1).add(n[2]);
        }
        return res;
    }
    private void dfs(TreeNode n, int row, int col, List<int[]> out) {
        if (n == null) return;
        out.add(new int[]{col, row, n.val});
        dfs(n.left, row + 1, col - 1, out);
        dfs(n.right, row + 1, col + 1, out);
    }

    /** Boundary Traversal (anti-clockwise). Left boundary + leaves + right boundary reversed */
    public List<Integer> boundary(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        if (!isLeaf(root)) res.add(root.val);
        for (TreeNode n = root.left; n != null; n = (n.left != null) ? n.left : n.right)
            if (!isLeaf(n)) res.add(n.val);
        addLeaves(root, res);
        Deque<Integer> tmp = new ArrayDeque<>();
        for (TreeNode n = root.right; n != null; n = (n.right != null) ? n.right : n.left)
            if (!isLeaf(n)) tmp.push(n.val);
        res.addAll(tmp);                                             // stack reverses order
        return res;
    }
    private boolean isLeaf(TreeNode n) { return n.left == null && n.right == null; }
    private void addLeaves(TreeNode n, List<Integer> res) {
        if (n == null) return;
        if (isLeaf(n)) { res.add(n.val); return; }
        addLeaves(n.left, res); addLeaves(n.right, res);
    }
}
```

**Walkthrough**
- Top vs bottom differ by only `putIfAbsent` vs `put`. BFS guarantees level-order so "first seen" = highest, and for same-level ties left-to-right order gives the correct bottom/right-most.
- LC 987 needs tie-breaking by value for nodes sharing (row, col) → full sort.
- Boundary: avoid double-adding leaves/root (`isLeaf` guard).

### 5. Complexity
BFS views: **O(n log c)** with `TreeMap`, **O(n)** with min/max-col array; Space **O(n)**. Vertical order with sort: **O(n log n)**.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Left Leaves Sum (404) • Binary Tree Paths (257) |
| 🟡 | Binary Tree Right Side View (199) • Binary Tree Zigzag Level Order (103) • Top View / Bottom View (GfG classics) • Diagonal Traversal (GfG) • Average of Levels (637) |
| 🔴 | Vertical Order Traversal of a Binary Tree (987) • Boundary of Binary Tree (545) • Binary Tree Cameras (968) |

> [!warning] Traps
> Same (row, col) ties in LC 987 • DFS gives wrong top view (needs depth tracking) • off-by-one in boundary duplicates • null child pushing into `ArrayDeque`.

---

## 4.3 Morris Traversal (O(1) Space)

### 0. The Evolutionary Journey: Cutting Traversal Space from $O(H)$ to $O(1)$
| Approach | Time | Extra Space | Bottleneck / Why Evolve? |
|---|---|---|---|
| **Recursive DFS** | $O(N)$ | $O(H)$ call stack | Worst-case skewed tree ($H = N$) causes **JVM `StackOverflowError`** (~1MB default stack) |
| **Iterative DFS (`ArrayDeque`)** | $O(N)$ | $O(H)$ heap deque | Avoids `StackOverflowError`, **but still allocates $O(N)$ heap memory** on skewed trees |
| **Morris Threaded Traversal** | $O(N)$ (each edge visited $\le 3\times$) | **$O(1)$** (reuses null `right` pointers) | Temporarily borrows empty `predecessor.right` slots as return addresses, then restores tree intact |

```java
// How Iterative Stack O(H) evolves into Morris O(1): replace explicit Deque backtrack with predecessor.right!
// Iterative (O(H) heap):  while (cur != null) { st.push(cur); cur = cur.left; } cur = st.pop(); visit(cur); cur = cur.right;
// Morris (O(1) space):    find pred = cur.left..rightmost;
//                         if (pred.right == null) { pred.right = cur; cur = cur.left; } // push return link
//                         else { pred.right = null; visit(cur); cur = cur.right; }      // pop & restore
```

### 1. Core Concept and Analogy
Instead of a stack to remember where to return, **temporarily thread a bread-crumb**: the inorder predecessor's right pointer (normally `null`) is pointed back at the current node. Then, after finishing the left subtree, you follow the crumb home — and remove it (tree restored).

```mermaid
flowchart TB
    subgraph T1["Before threading"]
        r1((4)) --> l1((2))
        r1 --> rr1((5))
        l1 --> a1((1))
        l1 --> b1((3))
    end
    subgraph T2["Thread: predecessor(4)=3 → 3.right = 4"]
        r2((4)) --> l2((2))
        r2 --> rr2((5))
        l2 --> a2((1))
        l2 --> b2((3))
        b2 -. "thread" .-> r2
    end
    T1 --> T2
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "traverse **without recursion and without a stack**", "**O(1) extra space**" tree traversal, "recover BST in O(1) space" (LC 99 follow-up), "kth smallest in BST with constant space".

### 3. Java Implementation
No extra collections: two node pointers. **Temporarily mutates** the tree (not thread-safe; restores before finishing — but an exception mid-way can leave threads).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class MorrisTraversal {
    /** Inorder in O(1) space. */
    public List<Integer> inorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        TreeNode cur = root;
        while (cur != null) {
            if (cur.left == null) {                 // no left subtree: visit and go right (maybe a thread)
                res.add(cur.val);
                cur = cur.right;
            } else {
                TreeNode pred = cur.left;           // find inorder predecessor
                while (pred.right != null && pred.right != cur) pred = pred.right;
                if (pred.right == null) {           // 1st time: create thread, go left
                    pred.right = cur;
                    cur = cur.left;
                } else {                            // 2nd time: left subtree done; remove thread, visit, go right
                    pred.right = null;
                    res.add(cur.val);
                    cur = cur.right;
                }
            }
        }
        return res;
    }

    /** Preorder: identical, but visit when CREATING the thread */
    public List<Integer> preorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        TreeNode cur = root;
        while (cur != null) {
            if (cur.left == null) { res.add(cur.val); cur = cur.right; }
            else {
                TreeNode pred = cur.left;
                while (pred.right != null && pred.right != cur) pred = pred.right;
                if (pred.right == null) { res.add(cur.val); pred.right = cur; cur = cur.left; }
                else { pred.right = null; cur = cur.right; }
            }
        }
        return res;
    }
}
```

**Why O(n)?** Each edge on the "right spine of a left subtree" is walked at most twice (once to create the thread, once to find/remove it) → total ≤ 2n steps.

### 5. Complexity
Time **O(n)**, Space **O(1)**.

### 6. Problem Bank
🟢 Binary Tree Inorder Traversal (94) • 🟡 Binary Tree Preorder Traversal (144) • 🟡 Kth Smallest Element in a BST (230, O(1) follow-up) • 🔴 Recover Binary Search Tree (99, O(1) space) • 🔴 Flatten Binary Tree to Linked List (114, Morris-like O(1))

> [!warning] Traps
> Must restore the tree (`pred.right = null`) • infinite loop if the `pred.right != cur` guard is omitted • postorder Morris is much trickier (reverse-edge technique) — rarely asked.

---

## 4.4 Serialization Deserialization and Lowest Common Ancestor

> [!info] Evolutionary Progression: Serialization & Lowest Common Ancestor (LCA)
> | Problem | Stage 1 (Brute / Extra RAM) | Stage 2 (Optimized Structural Pass) | Multi-Query / BST Escalation |
> |---|---|---|---|
> | **Serialize Tree** | Store Preorder + Inorder ($O(N)$, breaks if duplicates exist!) | **Preorder + `#` null markers ($O(N)$):** handles arbitrary duplicates uniquely | Level-order BFS (same $O(N)$) |
> | **Single LCA Query** | Store root-to-`p` and root-to-`q` `List<TreeNode>` ($O(H)$ heap lists) | **Single-pass Postorder DFS ($O(H)$ stack, $O(1)$ aux):** bubble matched node upward | **BST LCA ($O(1)$ space iterative):** split where `p < node < q` |
> | **$Q$ LCA Queries ($Q=10^5$)** | Run DFS per query ($O(Q \cdot N)$ TLE) | Build `parent` map once + ancestor set | **Binary Lifting (`up[u][k]`):** $O(N \log N)$ build, **$O(\log N)$ per query** |

```java
// LCA Evolution: Path-Lists (allocates two lists) -> Single-Pass Postorder (O(1) aux) -> BST Iterative (O(1) space!)
TreeNode lcaGeneral(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode l = lcaGeneral(root.left, p, q), r = lcaGeneral(root.right, p, q);
    return (l != null && r != null) ? root : (l != null ? l : r);
}
TreeNode lcaBSTIterative(TreeNode cur, TreeNode p, TreeNode q) {  // O(H) time, ZERO recursion stack!
    while (cur != null) {
        if (p.val < cur.val && q.val < cur.val) cur = cur.left;
        else if (p.val > cur.val && q.val > cur.val) cur = cur.right;
        else return cur;
    }
    return null;
}
```

### Serialization - Concept and Analogy
> 📦 **Flat-pack furniture:** turn a 3D structure into a flat list with enough instructions (null markers) to rebuild it exactly.

> [!tip] Pattern Match
> "**serialize / deserialize**", "encode tree to string", "**construct tree from traversals**", "**subtree of another tree**" (compare serializations), "**duplicate subtrees**" (serialize subtree → hash map).

```java
import java.util.*;

/** Codec — preorder with null markers. LC 297 */
public class Codec {
    private static final String NULL = "#", SEP = ",";

    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        ser(root, sb);
        return sb.toString();
    }
    private void ser(TreeNode n, StringBuilder sb) {
        if (n == null) { sb.append(NULL).append(SEP); return; }
        sb.append(n.val).append(SEP);
        ser(n.left, sb); ser(n.right, sb);
    }

    public TreeNode deserialize(String data) {
        Deque<String> tokens = new ArrayDeque<>(Arrays.asList(data.split(SEP)));
        return des(tokens);
    }
    private TreeNode des(Deque<String> q) {
        String t = q.poll();
        if (t.equals(NULL)) return null;
        TreeNode n = new TreeNode(Integer.parseInt(t));
        n.left = des(q);        // order of consumption mirrors order of production
        n.right = des(q);
        return n;
    }

    /** Find Duplicate Subtrees — serialize each subtree, count in a map. LC 652 */
    public List<TreeNode> findDuplicateSubtrees(TreeNode root) {
        Map<String, Integer> seen = new HashMap<>();
        List<TreeNode> res = new ArrayList<>();
        collect(root, seen, res);
        return res;
    }
    private String collect(TreeNode n, Map<String, Integer> seen, List<TreeNode> res) {
        if (n == null) return "#";
        String key = n.val + "," + collect(n.left, seen, res) + "," + collect(n.right, seen, res);
        if (seen.merge(key, 1, Integer::sum) == 2) res.add(n);       // add exactly once
        return key;
    }
}
```
Preorder + null markers uniquely identifies a binary tree (without markers you need **two** traversals, one of them inorder). **Time O(n), Space O(n).** Pitfalls: negative numbers & multi-digit (use a delimiter), `StackOverflow` on skewed trees (use BFS serialization).

```mermaid
flowchart LR
    T["1 / (2) (3 / (4) (5))"] -->|"preorder + #"| S["1,2,#,#,3,4,#,#,5,#,#"]
    S -->|"consume tokens recursively"| T2["same tree"]
```

### Lowest Common Ancestor (LCA)
> 🧬 **Family tree:** the closest shared ancestor of two cousins.

> [!tip] Pattern Match
> "**lowest common ancestor**", "closest common parent", "distance between two nodes" (`depth(p)+depth(q)−2·depth(lca)`), "path between nodes". **BST version:** use ordering to descend in O(h). **Binary tree:** postorder — if left and right both report a hit, current node is the LCA.

```java
/** LCA of a Binary Tree. LC 236 — O(n), O(h) */
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    if (left != null && right != null) return root;      // p and q are in different subtrees
    return left != null ? left : right;                   // both in one subtree (or one is the ancestor)
}

/** LCA of a BST. LC 235 — O(h), iterative O(1) space */
public TreeNode lcaBST(TreeNode root, TreeNode p, TreeNode q) {
    while (root != null) {
        if (p.val < root.val && q.val < root.val) root = root.left;
        else if (p.val > root.val && q.val > root.val) root = root.right;
        else return root;                                   // split point
    }
    return null;
}
```
For **many LCA queries**: Euler tour + sparse table (O(1) query) or **binary lifting** (`up[k][v]`, O(log n)). Mention these as follow-ups.

```mermaid
flowchart TB
    A((3)) --> B((5))
    A --> C((1))
    B --> D((6))
    B --> E((2))
    E --> F((7))
    E --> G((4))
    C --> H((0))
    C --> I((8))
    style A fill:#ffd,stroke:#c90
```
LCA(5, 1) = 3 • LCA(5, 4) = 5 (a node can be its own ancestor).

### Problem Bank (Serialization + LCA + Construction)
| Difficulty | Problem |
|---|---|
| 🟢 | Lowest Common Ancestor of a BST (235) • Subtree of Another Tree (572) |
| 🟡 | Lowest Common Ancestor of a Binary Tree (236) • Construct Binary Tree from Preorder and Inorder (105) • Find Duplicate Subtrees (652) • Serialize and Deserialize BST (449) • All Nodes Distance K in Binary Tree (863) |
| 🔴 | Serialize and Deserialize Binary Tree (297) • Lowest Common Ancestor of Deepest Leaves (1123) • Count Good Nodes / Binary Tree Cameras |

> [!warning] Traps
> Assuming both `p` and `q` exist in the tree (LC 1644 changes that) • comparing nodes by `val` vs reference • LC 105: use a `HashMap<val, inorderIndex>` for O(n) instead of O(n²) `indexOf` • null markers consumed in wrong order.

---

## 4.5 BST Properties, Validation, Successor Predecessor, Balanced Trees

### 0. The Evolutionary Journey: From Static Binary Search to Self-Balancing Trees
```mermaid
flowchart LR
    SA["Sorted Array + Binary Search"] -->|"Bottleneck: Insert/Delete shifts O(N)"| BST["Naive BST"]
    BST -->|"Bottleneck: Sorted inserts degenerate height to O(N)"| AVL["AVL Tree (Strict Height <= 1.44 log N)"]
    AVL -->|"Bottleneck: Up to O(log N) cascading rotations on delete"| RB["Red-Black Tree / Java TreeMap (Max 2-3 Rotations)"]
    RB -->|"Need O(1) exact match without order?"| HM["HashMap (O(1) unordered)"]
```

| Structure | Search | Insert / Delete | Worst-Case Height | Rotations / Rebalance | Ordering & Range Ops |
|---|---|---|---|---|---|
| Sorted Array | $O(\log N)$ | $O(N)$ (shift) | Static | None | Binary search / slice |
| Unbalanced BST | $O(H)$ | $O(H)$ | **$O(N)$ skewed!** | None | Inorder sorted, degrades linearly |
| **AVL Tree** | $O(\log N)$ | $O(\log N)$ | **$\le 1.44 \log_2 N$** (fastest lookup) | Insert $\le 2$; **Delete up to $O(\log N)$** | Strict height difference $\le 1$ |
| **Red-Black (`TreeMap`)** | $O(\log N)$ | **$O(\log N)$** | $\le 2 \log_2(N+1)$ | **Insert $\le 2$, Delete $\le 3$ rotations** | `floorKey`, `ceilingKey`, `subMap` |
| `HashMap` / `HashSet` | $O(1)$ avg | $O(1)$ amort. | N/A (buckets) | Rehash $O(N)$ at $\alpha=0.75$ | **None** |

### 1. Core Concept and Analogy
A BST is a **phone book with a built-in binary search**: at each node, everything left is smaller, everything right is larger, so each comparison halves the search space (if balanced).

```mermaid
flowchart TB
    A((8)) --> B((3))
    A --> C((10))
    B --> D((1))
    B --> E((6))
    E --> F((4))
    E --> G((7))
    C --> H((14))
    H --> I((13))
```
**Inorder of a BST = sorted order** → many problems reduce to this fact.

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**binary search tree**", "kth smallest/largest", "**validate BST**", "inorder successor/predecessor", "range sum in BST", "closest value", "convert sorted array/list to BST", "**insert/delete in BST**", "two sum in BST".
> If the tree is a BST, *always ask*: can I prune using ordering? Can I use inorder = sorted?

### 3. Java Implementation and Methods
- **Custom:** `TreeNode` with BST ops (below).
- **JCF:** `TreeMap` / `TreeSet` are **Red-Black trees** (self-balancing). 
  > [!info] `TreeMap` API
  > `put/get/remove` **O(log n)** • `firstKey/lastKey` • `floorKey(k)` (≤k) • `ceilingKey(k)` (≥k) • `lowerKey` (<k) • `higherKey` (>k) • `headMap/tailMap/subMap` views • `pollFirstEntry` • `descendingMap`. Use for "**closest / predecessor / successor / sliding order statistics**" in O(log n).

**Self-balancing concepts**

```mermaid
flowchart LR
    U["Unbalanced insert 1,2,3<br/>(skewed, height 3)"] -->|"rotate left at 1"| B["Balanced: 2 with children 1 and 3"]
```

| Tree | Balance rule | Height | Used in |
|---|---|---|---|
| AVL | heights differ ≤ 1 | ≤ 1.44 log n (stricter → faster lookup) | read-heavy |
| **Red-Black** | colours: root black, no red-red parent/child, equal black-height on all paths | ≤ 2 log(n+1) | `TreeMap`, `TreeSet`, `HashMap` buckets, Linux scheduler |
| B-Tree / B+ | multi-way nodes | log_m n | DBs, filesystems |

> [!quote] Interview Trade-off: Why Did Java's `TreeMap` Choose Red-Black Over AVL?
> Both give $O(\log N)$ lookup, insert, and delete. **AVL** maintains stricter balance ($\lvert h_L - h_R \rvert \le 1$), making lookups ~20–30% shallower—ideal for read-heavy in-memory indexes. **Red-Black** relaxes height to $2\log_2(N+1)$ in exchange for **at most 2 rotations on insert and 3 on delete** ($O(1)$ structural mutations vs. $O(\log N)$ upward rotation cascades on AVL deletion), which wins in general-purpose write-intensive workloads like `TreeMap`, `HashMap` JDK 8 buckets, and the Linux CFS scheduler. Choose `TreeMap` over `HashMap` ONLY when you need sorted iteration or $O(\log N)$ range/neighbor queries (`floorKey`, `ceilingKey`, `subMap`).

```java
// Where TreeMap wins cleanly over HashMap in O(log N) — operations HashMap needs O(N) to answer:
TreeMap<Integer, String> calendar = new TreeMap<>();
calendar.put(10, "Standup"); calendar.put(20, "Design Review");
Integer prevMeeting = calendar.floorKey(15);   // O(log N) -> 10! (HashMap requires scanning all keys!)
var windowMeetings = calendar.subMap(10, true, 20, false); // O(log N) range view
```

**Rotations** fix imbalance in O(1) while preserving BST ordering:
```mermaid
flowchart LR
    subgraph L["Left rotation at x"]
        x((x)) --> a["A"]
        x --> y((y))
        y --> b["B"]
        y --> c["C"]
    end
    subgraph R["Result"]
        y2((y)) --> x2((x))
        y2 --> c2["C"]
        x2 --> a2["A"]
        x2 --> b2["B"]
    end
    L --> R
```
**Memory in `TreeMap`:** each `Entry` ≈ 40 B (key, value, left, right, parent, color) + boxed key/value. Heavier than `HashMap`; choose it only when you need ordering.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class BSTPatterns {

    /** Validate BST — pass (min, max) bounds down. LC 98 */
    public boolean isValidBST(TreeNode root) { return valid(root, null, null); }
    private boolean valid(TreeNode n, Integer lo, Integer hi) {      // boxed bounds avoid MIN_VALUE trap
        if (n == null) return true;
        if ((lo != null && n.val <= lo) || (hi != null && n.val >= hi)) return false;
        return valid(n.left, lo, n.val) && valid(n.right, n.val, hi);
    }

    /** Validate via inorder (strictly increasing). O(h) space iterative */
    public boolean isValidBSTInorder(TreeNode root) {
        Deque<TreeNode> st = new ArrayDeque<>();
        TreeNode cur = root; Long prev = null;
        while (cur != null || !st.isEmpty()) {
            while (cur != null) { st.push(cur); cur = cur.left; }
            cur = st.pop();
            if (prev != null && cur.val <= prev) return false;
            prev = (long) cur.val;
            cur = cur.right;
        }
        return true;
    }

    /** Search / Insert (iterative). LC 700 / 701 */
    public TreeNode search(TreeNode root, int val) {
        while (root != null && root.val != val) root = val < root.val ? root.left : root.right;
        return root;
    }
    public TreeNode insert(TreeNode root, int val) {
        if (root == null) return new TreeNode(val);
        if (val < root.val) root.left = insert(root.left, val);
        else root.right = insert(root.right, val);
        return root;
    }

    /** Delete node — 3 cases. LC 450 */
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) return null;
        if (key < root.val) root.left = deleteNode(root.left, key);
        else if (key > root.val) root.right = deleteNode(root.right, key);
        else {
            if (root.left == null) return root.right;               // 0 or 1 child
            if (root.right == null) return root.left;
            TreeNode succ = root.right;                              // 2 children: inorder successor
            while (succ.left != null) succ = succ.left;
            root.val = succ.val;
            root.right = deleteNode(root.right, succ.val);
        }
        return root;
    }

    /** Inorder Successor in BST — O(h), no parent pointers. LC 285 */
    public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
        TreeNode succ = null;
        while (root != null) {
            if (p.val < root.val) { succ = root; root = root.left; }  // candidate: could be the answer
            else root = root.right;
        }
        return succ;
    }
    /** Inorder Predecessor — mirror image */
    public TreeNode inorderPredecessor(TreeNode root, TreeNode p) {
        TreeNode pred = null;
        while (root != null) {
            if (p.val > root.val) { pred = root; root = root.right; }
            else root = root.left;
        }
        return pred;
    }

    /** Kth Smallest — early-exit iterative inorder. LC 230 */
    public int kthSmallest(TreeNode root, int k) {
        Deque<TreeNode> st = new ArrayDeque<>();
        TreeNode cur = root;
        while (cur != null || !st.isEmpty()) {
            while (cur != null) { st.push(cur); cur = cur.left; }
            cur = st.pop();
            if (--k == 0) return cur.val;
            cur = cur.right;
        }
        throw new IllegalArgumentException();
    }

    /** Sorted Array -> Height-Balanced BST. LC 108 */
    public TreeNode sortedArrayToBST(int[] a) { return build(a, 0, a.length - 1); }
    private TreeNode build(int[] a, int lo, int hi) {
        if (lo > hi) return null;
        int mid = lo + (hi - lo) / 2;
        TreeNode n = new TreeNode(a[mid]);
        n.left = build(a, lo, mid - 1);
        n.right = build(a, mid + 1, hi);
        return n;
    }

    /** Recover BST (two swapped nodes) — inorder with prev pointer. LC 99 */
    private TreeNode first, second, prev;
    public void recoverTree(TreeNode root) {
        first = second = prev = null;
        inorderFix(root);
        int t = first.val; first.val = second.val; second.val = t;
    }
    private void inorderFix(TreeNode n) {
        if (n == null) return;
        inorderFix(n.left);
        if (prev != null && prev.val > n.val) {
            if (first == null) first = prev;                         // first violation: prev is the bad one
            second = n;                                              // second violation (or adjacent swap): n
        }
        prev = n;
        inorderFix(n.right);
    }

    /** TreeMap use: Contains Duplicate III style — nearest value within range */
    public boolean containsNearbyAlmostDuplicate(int[] nums, int indexDiff, int valueDiff) {
        TreeSet<Long> window = new TreeSet<>();
        for (int i = 0; i < nums.length; i++) {
            Long floor = window.floor((long) nums[i] + valueDiff);   // largest ≤ x+t
            if (floor != null && floor >= (long) nums[i] - valueDiff) return true;
            window.add((long) nums[i]);
            if (i >= indexDiff) window.remove((long) nums[i - indexDiff]);
        }
        return false;
    }
}
```

**Walkthrough highlights**
- **Validate BST** must compare to *all ancestors*, not just the parent → carry `(lo, hi)`. Using `int` sentinels fails when a node equals `Integer.MIN_VALUE`/`MAX_VALUE` → use boxed `Integer`/`Long`.
- **Delete:** 0 children → remove; 1 child → splice; 2 children → replace value by **inorder successor** (min of right subtree) then delete that node.
- **Successor without parent pointer:** every time we go **left**, current node becomes the candidate.
- **Recover BST:** in a sorted sequence two swapped elements create either one descent (adjacent swap) or two descents (non-adjacent). First violation's `prev`, last violation's `cur` are the culprits.

### 5. Complexity
| Operation | Balanced | Skewed |
|---|---|---|
| Search/Insert/Delete | O(log n) | O(n) |
| Inorder traversal | O(n) | O(n) |
| `TreeMap` ops | O(log n) guaranteed | — |

**Optimise:** build from sorted input using the *midpoint* method (not repeated insertion) to avoid skew; use `TreeMap` when you need guaranteed balance.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Search in a BST (700) • Range Sum of BST (938) • Minimum Absolute Difference in BST (530) • Convert Sorted Array to BST (108) |
| 🟡 | Validate Binary Search Tree (98) • Kth Smallest Element in a BST (230) • Insert into a BST (701) • Delete Node in a BST (450) • Inorder Successor in BST (285) • BST Iterator (173) • Convert BST to Greater Tree (538) |
| 🔴 | Recover Binary Search Tree (99) • Count of Smaller Numbers After Self (315) • Contains Duplicate III (220) • Closest Binary Search Tree Value II (272) |

> [!warning] Traps & Edge Cases
> - Validating by comparing only with parent → classic wrong answer.
> - Duplicates: clarify whether `≤` or `<` (LC 98: strictly less).
> - `Integer.MIN_VALUE`/`MAX_VALUE` node values.
> - Deleting the root; deleting a node with two children.
> - BST degenerating to a list when inserting sorted input.
> - `TreeMap.get(null)` throws; `floorKey` returns `null` when none exists.

---

## Chapter 4 Self-Test
- [ ] Write all 4 traversals iteratively without notes.
- [ ] Explain the "return up vs record globally" trick (diameter, max path sum).
- [ ] Draw how Morris threading works and why it is O(n).
- [ ] State LCA algorithms for BST and general trees, plus the binary-lifting follow-up.
- [ ] Why does `TreeMap` guarantee O(log n) and what are red-black rules?

---

# Chapter 5 - Deep Dive - Tries and Specialized Trees

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> [[#5.1 The Trie (Prefix Tree)|Trie]] (array vs map nodes) • Bitwise Trie (Max XOR) • Suffix trie/tree concepts • Word Search II (Trie + backtracking) • [[#5.4 Segment Trees and Fenwick Trees|Segment Tree]] • [[#5.4 Segment Trees and Fenwick Trees|Fenwick Tree]]

## 5.1 The Trie (Prefix Tree)

### 0. The Evolutionary Journey: Why We Invented the Trie (`O(N*L)` → `O(L)`)
Suppose you have $N = 10^6$ words of average length $L = 20$ and need **autocomplete (`startsWith("app")`)**, lexicographic traversal, and dynamic insertions. Watch how every predecessor structure hits a structural wall:

```mermaid
flowchart LR
    LS["1. Linear Search O(N * L)"] -->|"Bottleneck: Scans all N strings per query"| BS["2. Sorted Array + Binary Search O(L log N)"]
    BS -->|"Bottleneck: Static array - dynamic insert shifts O(N)"| TS["3. Balanced BST TreeSet O(L log N) Dynamic"]
    TS -->|"Bottleneck: Still compares O(log N) full strings per hop; wastes common prefix chars"| HS["4. HashSet O(L) Average Exact Match"]
    HS -->|"Bottleneck: Hashing scrambles prefixes - startsWith() degrades to O(N * L)"| TR["5. Trie Prefix Tree O(L) Independent of N + Prefix Sharing"]
```

> [!info] Evolutionary Leap & Bottleneck Analysis
> 1. **Linear Search on `String[]` ($O(N \cdot L)$):** Checks `word.startsWith(prefix)` on every string—completely unusable at scale ($2 \times 10^7$ comparisons per keystroke).
> 2. **Binary Search on Sorted `String[]` ($O(L \log N)$):** Cuts comparisons logarithmically using `Arrays.binarySearch`, **but any dynamic `insert` shifts $O(N)$ elements** and each comparison still compares prefixes from index `0`.
> 3. **`TreeSet<String>` / Balanced BST ($O(L \log N)$):** Supports dynamic inserts and ordered `ceiling("app")` range scans, **yet pays $\log N$ string comparisons at tree levels and stores duplicate copies of `"app..."` across every node**.
> 4. **`HashSet<String>` ($O(L)$ exact lookup):** Optimal for `contains(word)` because hashing takes $O(L)$ to hash the string once + $O(1)$ bucket lookup. **Fatal flaw:** hashing destroys character ordering! Asking `"give all words starting with pre"` forces scanning all $N$ keys ($O(N \cdot L)$) unless you materialize all $L$ prefixes separately ($O(N \cdot L^2)$ RAM!).
> 5. **[[#5.1 The Trie (Prefix Tree)|The Trie]] ($O(L)$ independent of $N$!):** Factors shared prefixes into tree edges (`c -> a -> t` and `c -> a -> r` share `c -> a`). Both `search(word)` and `startsWith(prefix)` take **$O(L)$ time regardless of whether the dictionary has $10^2$ or $10^7$ words**, eliminating hash collisions and ordering prefixes natively!

### 0.1 Side-by-Side Comparison Matrix: String Dictionary & Prefix Structures
| Data Structure | Exact Lookup | `startsWith(prefix)` | Dynamic Insert | Shared Prefix Compression | Memory & JVM Notes | Winning Scenario |
|---|---|---|---|---|---|---|
| Unsorted `List<String>` | $O(N \cdot L)$ | $O(N \cdot L)$ | $O(1)$ | None | Minimal per-item overhead | Tiny word lists ($N \le 20$) |
| Sorted `String[]` + Binary Search | $O(L \log N)$ | $O(L \log N)$ (lower bound) | $O(N)$ shift | None | Best cache locality | Static immutable dictionaries |
| `TreeSet<String>` (Red-Black) | $O(L \log N)$ | $O(L \log N)$ (`subSet`) | $O(L \log N)$ | None | ~40B `Entry` + full `String` copies | Sorted dynamic iteration |
| `HashSet<String>` | **$O(L)$** avg | **$O(N \cdot L)$** broken! | $O(L)$ amort. | None (or $O(NL^2)$ pre-hashed) | ~32B `Node` + full `String`s | Pure exact lookup (Word Ladder, 2Sum) |
| **Trie (`TrieNode[26]`)** | **$O(L)$** worst | **$O(L)$** worst | **$O(L)$** | **Yes (merges shared prefixes)** | ~120B per node (`26` refs = 104B + header); use `Map` for Unicode | **Autocomplete, spellcheck, Word Search II, Bitwise XOR Max** |

### 0.2 Code Evolution & Numerical Cost Breakdown ($N = 10^6$ words, avg length $L = 20$)
Compare how each structure answers `startsWith("app")` + `insert("apple")`:

```java
// 1. Linear Search on List<String> — ~20,000,000 char compares per keystroke!
boolean startsWithLinear(List<String> dict, String prefix) {
    for (String w : dict) if (w.startsWith(prefix)) return true;   // O(N * L)
    return false;
}

// 2. Binary Search on Sorted String[] — ~400 char compares static, BUT insert("apple") shifts 500K items!
boolean startsWithBinarySearch(String[] sorted, String prefix) {
    int idx = Arrays.binarySearch(sorted, prefix);
    if (idx < 0) idx = -(idx + 1);                                 // first string >= prefix in O(L log N)
    return idx < sorted.length && sorted[idx].startsWith(prefix);
}

// 3. TreeSet<String> — O(L log N) dynamic, ~40B node + NO prefix sharing across "apple"/"apply"/"application"
boolean startsWithTreeSet(TreeSet<String> set, String prefix) {
    String ceil = set.ceiling(prefix);                             // ~20 log2(10^6) ≈ 400 comparisons
    return ceil != null && ceil.startsWith(prefix);
}

// 4. HashSet<String> — O(L) = 20 steps for EXACT search(), BUT CANNOT do startsWith() without O(N*L) scan!
// Pre-storing all L prefixes into HashSet bloats RAM by 20x (O(N * L^2)) just to mimic Trie!

// 5. Trie — O(L) = <= 20 array jumps REGARDLESS of whether N = 100 or N = 10^7!
boolean startsWithTrie(TrieNode root, String prefix) {
    TrieNode cur = root;
    for (int i = 0; i < prefix.length(); i++) {
        cur = cur.children[prefix.charAt(i) - 'a'];
        if (cur == null) return false;                             // fails on 1st mismatched char!
    }
    return true;
}
```
> [!abstract] JVM Memory Anatomy: `TrieNode[26]` vs. `HashMap<Character, TrieNode>`
> - Each `new TrieNode()` with `TrieNode[26]` takes ~16B object header + 16B array header + $26 \times 4\text{B}$ compressed oops = **~136 bytes per node**, even if a deep node only has 1 non-null child (`z -> e -> b -> r -> a` allocates 25 null pointers per level!).
> - Switching deep or Unicode alphabets to `Map<Character, Node>` eliminates wasted empty slots at the cost of ~32B per `HashMap$Node` + `Character` boxing and slower hashing vs. a $O(1)$ array offset `ch - 'a'`. Production Tries solve both using a **Radix Tree (Compressed Trie)** that collapses single-child chains (`"ebr"` into 1 edge).

### 1. Core Concept and Analogy
A trie is a **dictionary tabbed by letters**: to look up "cat", open tab `c`, then sub-tab `a`, then `t`. Words that share prefixes **share** tabs, so prefix queries are instant.

```mermaid
flowchart TB
    root(("root")) --> c(("c"))
    root --> d(("d"))
    c --> a(("a"))
    a --> t(("t ✔ cat"))
    a --> r(("r ✔ car"))
    r --> d2(("d ✔ card"))
    d --> o(("o"))
    o --> g(("g ✔ dog"))
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**prefix**", "**starts with**", "autocomplete", "**word dictionary**", "spell checker"
> - "**add and search word with wildcard `.`**"
> - "**longest common prefix**" (many strings)
> - "**find all words from a board / list**" → Trie + DFS (Word Search II)
> - "**replace words with root**", "**word squares**", "**stream of characters**" (reverse trie)
> - "**maximum XOR**" → **bitwise trie** (each node has 0/1 children)
> - Many string lookups with shared prefixes where a `HashSet` can't answer prefix queries.

### 3. Java Implementation and Methods

| Node style | Structure | Memory per node | Speed | Best for |
|---|---|---|---|---|
| **Array** `TrieNode[26]` | fixed children | 12 + 16 + 26×4 ≈ **~130 B** (even if empty) | fastest (index) | lowercase a–z, dense |
| **HashMap** `Map<Character,TrieNode>` | sparse children | ≈ 48 B empty + ≈ 64 B per child entry | slower (hashing, boxing) | Unicode, sparse tries |
| **Compressed (radix)** | edges hold substrings | fewer nodes | complex | production (e.g., routing tables) |

**Memory warning:** a trie of 10⁵ words with 10 chars each can create up to 10⁶ nodes ≈ **130 MB with arrays** — consider the map-based or compressed variant, or `int[][]` flattened array tries for competitive speed.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

/** Array-based Trie — LC 208 */
class Trie {
    private static final class Node {
        final Node[] next = new Node[26];
        boolean end;
        int passCount;                        // how many words pass through (prefix counting)
    }
    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int c = word.charAt(i) - 'a';
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
            cur.passCount++;
        }
        cur.end = true;
    }
    public boolean search(String word) {
        Node n = find(word);
        return n != null && n.end;
    }
    public boolean startsWith(String prefix) { return find(prefix) != null; }
    public int countWordsWithPrefix(String prefix) {
        Node n = find(prefix);
        return n == null ? 0 : n.passCount;
    }
    private Node find(String s) {
        Node cur = root;
        for (int i = 0; i < s.length(); i++) {
            cur = cur.next[s.charAt(i) - 'a'];
            if (cur == null) return null;
        }
        return cur;
    }
}

/** HashMap-based Trie with '.' wildcard — LC 211 */
class WordDictionary {
    private static final class Node {
        final Map<Character, Node> kids = new HashMap<>();
        boolean end;
    }
    private final Node root = new Node();
    public void addWord(String w) {
        Node cur = root;
        for (char ch : w.toCharArray()) cur = cur.kids.computeIfAbsent(ch, k -> new Node());
        cur.end = true;
    }
    public boolean search(String w) { return dfs(w, 0, root); }
    private boolean dfs(String w, int i, Node n) {
        if (i == w.length()) return n.end;
        char ch = w.charAt(i);
        if (ch == '.') {
            for (Node child : n.kids.values()) if (dfs(w, i + 1, child)) return true;
            return false;
        }
        Node child = n.kids.get(ch);
        return child != null && dfs(w, i + 1, child);
    }
}
```

**Walkthrough:** insertion walks/creates one node per character → O(L). `end` distinguishes "app" (prefix only) from "app" (a word). `passCount` supports "how many words start with…" in O(L). The wildcard branches over all children → worst case O(26^L) but bounded by stored words.

### 5. Complexity
| Operation | Time | Space |
|---|---|---|
| insert / search / startsWith | **O(L)** | O(1) extra per op |
| Whole trie | — | O(ALPHABET × N × L) worst, array-based |

Compared to `HashSet<String>`: same O(L) lookup (hash computing is O(L)) but trie answers **prefix** and **lexicographic** queries, and shares prefix storage.

**Optimise:** delete leaf-only branches to reclaim memory • radix/compressed trie • flatten to `int[][] nxt = new int[maxNodes][26]` with an index counter (no object overhead).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Implement Trie (208) • Longest Common Prefix (14) |
| 🟡 | Design Add and Search Words Data Structure (211) • Replace Words (648) • Map Sum Pairs (677) • Search Suggestions System (1268) • Longest Word in Dictionary (720) |
| 🔴 | Word Search II (212) • Maximum XOR of Two Numbers in an Array (421) • Stream of Characters (1032) • Word Squares (425) |

> [!warning] Traps
> Forgetting the `end` flag (prefix vs word) • non-lowercase input crashes the `[26]` index • memory blow-up with arrays • `null` for empty-string insert.

---

## 5.2 Bitwise Trie and Suffix Tries

> [!info] Evolutionary Leap: Why Bitwise Trie Beats Both Nested Loops ($O(N^2)$) & HashSet Prefixes
> | Approach (Maximum XOR) | Time | Space | Bottleneck / Unique Advantage |
> |---|---|---|---|
> | **Brute Pairwise Loop (`nums[i] ^ nums[j]`)** | $O(N^2)$ | $O(1)$ | $10^5$ numbers $\implies 5 \times 10^9$ pairs (TLE) |
> | **Greedy Prefix `HashSet` (MSB $\to$ LSB)** | $O(32N)$ | $O(N)$ (`HashSet` per bit) | Works well for static max XOR (LC 421), **but fails when queries require `nums[j] <= limit`!** |
> | **0/1 Bitwise Trie (`Node[2]`)** | **$O(32N)$** | $O(32N)$ | Traverses MSB $\to$ LSB preferring `bit ^ 1`; easily handles **offline queries** (LC 1707), XOR $\le K$ counts (LC 1803), and dynamic deletes! |

### Bitwise Trie - Maximum XOR of Two Numbers
> 🏁 **Greedy racer:** to maximise `a ^ b`, for each number try to pick a partner whose bit is the *opposite* at the highest bit first. A binary trie over the 31/32 bits lets you walk "opposite child if it exists".

```mermaid
flowchart TB
    r(("root")) -->|0| a(("0"))
    r -->|1| b(("1"))
    a -->|1| c(("01 .. 5=0101"))
    b -->|0| d(("10 .. 10=1010"))
    b -->|1| e(("11 .. 14=1110"))
```

> [!tip] Pattern Match
> "**maximum XOR**", "XOR of subarray ≥ / ≤ k" (prefix XOR + trie), "maximum XOR with element from query list" (offline + trie), "minimum XOR pair".

```java
/** Maximum XOR of Two Numbers — LC 421 */
class MaxXor {
    private static final class Node { Node[] ch = new Node[2]; }
    public int findMaximumXOR(int[] nums) {
        Node root = new Node();
        for (int x : nums) {                                   // insert (31 bits suffice for non-negatives)
            Node cur = root;
            for (int b = 30; b >= 0; b--) {
                int bit = (x >> b) & 1;
                if (cur.ch[bit] == null) cur.ch[bit] = new Node();
                cur = cur.ch[bit];
            }
        }
        int best = 0;
        for (int x : nums) {                                    // query greedily for opposite bit
            Node cur = root; int val = 0;
            for (int b = 30; b >= 0; b--) {
                int bit = (x >> b) & 1, want = bit ^ 1;
                if (cur.ch[want] != null) { val |= (1 << b); cur = cur.ch[want]; }
                else cur = cur.ch[bit];
            }
            best = Math.max(best, val);
        }
        return best;
    }
}
```
**Complexity:** **O(32·n)** time, **O(32·n)** space. Alternative: HashSet prefix technique (also O(32n)) — mention it. Subarray variant: insert **prefix XORs** and query each prefix XOR against earlier ones.

### Suffix Trie Suffix Tree Suffix Array (concepts)
- **Suffix trie:** insert every suffix of a string into a trie → O(n²) nodes. Answers "is P a substring of S?" in O(|P|).
- **Suffix tree:** compressed suffix trie; built in **O(n)** (Ukkonen) — O(n) nodes. Usage: longest repeated substring, longest common substring, pattern counts.
- **Suffix array + LCP:** sorted suffix indices; simpler to code, O(n log n)/O(n log² n); **interview-friendly alternative**. 
- **Aho–Corasick:** trie + failure links to match **many patterns** in one pass (O(text + matches)).

```mermaid
flowchart TB
    r(("root")) --> b(("b"))
    r --> a(("a"))
    r --> n(("n"))
    b --> b1(("a")) --> b2(("n")) --> b3(("a")) --> b4(("n")) --> b5(("a $"))
    a --> a1(("n")) --> a2(("a")) --> a3(("n")) --> a4(("a $"))
    n --> n1(("a")) --> n2(("n")) --> n3(("a $"))
```
*(suffix trie of "banana" — truncated for illustration)*

Problem Bank: 🟡 Longest Duplicate Substring (1044, binary search + rolling hash / suffix array) • 🔴 Longest Common Substring-style (suffix automaton) • 🔴 Shortest Palindrome (214, KMP) • 🔴 Maximum XOR With an Element From Array (1707) • 🟡 Count Pairs With XOR in a Range (1803)

---

## 5.3 Trie + DFS Backtracking - Word Search II

> [!info] Evolutionary Leap: Per-Word DFS (`LC 79 × W`) vs. Single Trie-Guided Board DFS + Leaf Pruning
> - **Naive Predecessor (`for (word : words) exist(board, word)`):** Runs full grid DFS $W$ separate times ($O(W \cdot R \cdot C \cdot 4^L)$). If 10,000 dictionary words share `"oath..."`, naive DFS re-explores `"oath"` cells 10,000 times!
> - **Shared Trie Breakthrough:** Traverses the board **once** using a moving `TrieNode` pointer ($O(R \cdot C \cdot 4^L)$ shared), immediately pruning prefixes absent from the entire dictionary. Setting `cur.word = null` avoids `HashSet` deduplication, and decrementing child counts (**leaf pruning**) trims exhausted branches so found words are never re-walked.

### 1. Concept and Analogy
Searching each word separately on the board repeats work. Instead, **walk the board once while walking the trie**: you only continue along a path if it is a prefix of *some* word. The trie acts as a *radar* that prunes dead branches.

```mermaid
flowchart LR
    Board["Board DFS at (r,c)"] -->|"char matches trie child?"| T["move trie pointer"]
    T -->|"node.word != null"| Found["record word"]
    T -->|"no child"| Prune["backtrack (prune)"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**find all words** in a grid from a dictionary", "boggle", multiple targets with shared prefixes + DFS/backtracking. If only **one** word → plain DFS (LC 79).

### 3-4. Code and Walkthrough
```java
import java.util.*;

/** Word Search II — LC 212 */
public class WordSearchII {
    private static final class Node {
        Node[] next = new Node[26];
        String word;                                  // store the whole word at its end node
    }
    private final List<String> res = new ArrayList<>();

    public List<String> findWords(char[][] board, String[] words) {
        Node root = new Node();
        for (String w : words) {
            Node cur = root;
            for (char ch : w.toCharArray()) {
                int i = ch - 'a';
                if (cur.next[i] == null) cur.next[i] = new Node();
                cur = cur.next[i];
            }
            cur.word = w;
        }
        for (int r = 0; r < board.length; r++)
            for (int c = 0; c < board[0].length; c++)
                dfs(board, r, c, root);
        return res;
    }

    private void dfs(char[][] b, int r, int c, Node parent) {
        if (r < 0 || c < 0 || r >= b.length || c >= b[0].length) return;
        char ch = b[r][c];
        if (ch == '#') return;                         // visited on current path
        Node node = parent.next[ch - 'a'];
        if (node == null) return;                      // not a prefix of any word -> prune

        if (node.word != null) { res.add(node.word); node.word = null; }  // dedupe: found once

        b[r][c] = '#';                                 // choose
        dfs(b, r + 1, c, node); dfs(b, r - 1, c, node);
        dfs(b, r, c + 1, node); dfs(b, r, c - 1, node);
        b[r][c] = ch;                                  // un-choose

        if (isEmpty(node)) parent.next[ch - 'a'] = null;   // prune exhausted branches (big speedup)
    }
    private boolean isEmpty(Node n) {
        if (n.word != null) return false;
        for (Node x : n.next) if (x != null) return false;
        return true;
    }
}
```

**Walkthrough**
1. Build a trie of all words; store the **entire word** at its terminal node (no need to rebuild strings).
2. DFS from each cell with the trie pointer; mark visited by overwriting the cell with `#` and restoring afterward (backtracking).
3. Setting `node.word = null` after discovery prevents duplicate answers; deleting empty leaf nodes keeps later searches fast.

### 5. Complexity
Time **O(R·C·4·3^(L−1))** worst-case (L = max word length) but heavily pruned; Space **O(total chars)** for trie + O(L) recursion.

### 6. Problem Bank
🟡 Word Search (79) • 🔴 Word Search II (212) • 🔴 Boggle-style Word Break variants • 🟡 Concatenated Words (472, trie/DP) • 🔴 Word Squares (425)

> [!warning] Traps
> Duplicates in the result • not restoring the cell • trie pruning (without it you TLE on large dictionaries) • passing the *parent* vs *child* pointer inconsistently.

---

## 5.4 Segment Trees and Fenwick Trees

### 0. The Evolutionary Journey: Range Query & Dynamic Update Structures
```mermaid
flowchart LR
    NA["Naive Loop: O(1) update / O(N) query"] -->|"Bottleneck: Queries too slow"| PS["Prefix Sum: O(1) query / O(N) update"]
    PS -->|"Bottleneck: Rebuilds entire prefix array on mutation"| SQ["Sqrt Decomposition: O(sqrt N) update & query"]
    SQ -->|"Bottleneck: Still polynomial O(sqrt N)"| BIT["Fenwick Tree (BIT): O(log N) invertible ops (sum/xor)"]
    BIT -->|"Bottleneck: Cannot invert min / max / gcd"| ST["Segment Tree: O(log N) ANY associative op"]
    ST -->|"Bottleneck: Range updates l..r take O(N)"| LP["Segment Tree + Lazy Propagation: O(log N) range update & query"]
```

```java
// Why Fenwick (BIT) cannot do Range Min/Max, forcing Segment Tree:
// Prefix/Fenwick relies on INVERSE subtraction: sum(l..r) = pref(r) - pref(l - 1).
// min(3, 5, 2) = 2 and min(3, 5, 2, 8) = 2 -> you CANNOT subtract prefixes to isolate min([8])!
// Segment Tree stores associative internal summaries cleanly without needing subtraction:
void updateSeg(int node, int l, int r, int idx, int val, int[] tree) {
    if (l == r) { tree[node] = val; return; }
    int mid = (l + r) >>> 1;
    if (idx <= mid) updateSeg(2 * node, l, mid, idx, val, tree);
    else            updateSeg(2 * node + 1, mid + 1, r, idx, val, tree);
    tree[node] = Math.min(tree[2 * node], tree[2 * node + 1]);   // works for ANY associative op!
}
```

### 1. Core Concept and Analogy
> 🏢 **A corporate reporting hierarchy:** each manager stores the **total** for their team. To get the total for any range of employees you combine a few managers' totals instead of asking every employee. If one employee's number changes, only their chain of managers updates (log n).

```mermaid
flowchart TB
    r["[0..7] sum=36"] --> a["[0..3] sum=10"]
    r --> b["[4..7] sum=26"]
    a --> c["[0..1] =3"]
    a --> d["[2..3] =7"]
    b --> e["[4..5] =11"]
    b --> f["[6..7] =15"]
    c --> g["a0=1"]
    c --> h["a1=2"]
    d --> i["a2=3"]
    d --> j["a3=4"]
    e --> k["a4=5"]
    e --> l["a5=6"]
    f --> m["a6=7"]
    f --> n["a7=8"]
```

### 2. Pattern Recognition - which tool
> [!tip] Pattern Match
> Dynamic array + **many range queries + many updates** ⇒ Segment Tree / Fenwick.
> | Need | Prefix Sum | Fenwick (BIT) | Segment Tree |
> |---|---|---|---|
> | Static array, range sum | ✅ O(1) | overkill | overkill |
> | Point update + range sum | ❌ O(n) rebuild | ✅ simple, O(log n) | ✅ O(log n) |
> | Range min/max/gcd (non-invertible ops) | sparse table (static) | ❌ (prefix-only) | ✅ |
> | **Range update** + range query | difference array (offline) | two BITs trick | ✅ **lazy propagation** |
> | Counting inversions / smaller after self | — | ✅ (coordinate compress) | ✅ |
> | Kth element / order statistics | — | ✅ (binary lift on BIT) | ✅ |
>
> Keywords: "**range sum query – mutable**", "**update element then query range**", "**count of smaller elements to the right**", "**skyline / rectangle area union**", "range minimum with updates".

### 3. Java Implementation and Methods
- **Array-based iterative (bottom-up) segment tree:** `int[] tree = new int[2*n]`; leaves at `[n, 2n)`. Compact and fast, supports any associative op.
- **Recursive (top-down) tree:** `int[] tree = new int[4*n]` (safe bound), needed for **lazy propagation**.
- **Fenwick:** `int[] bit = new int[n+1]` (1-indexed!). Uses `i & -i` (lowest set bit) to jump.
- **Memory:** both are plain primitive arrays (O(n) with tiny constant) — far lighter than pointer-based trees.

```mermaid
flowchart LR
    subgraph BIT["Fenwick: bit[i] covers (i - lowbit(i), i]"]
        b1["bit[1]=a1"] --- b2["bit[2]=a1..a2"] --- b3["bit[3]=a3"] --- b4["bit[4]=a1..a4"] --- b5["bit[5]=a5"] --- b6["bit[6]=a5..a6"] --- b7["bit[7]=a7"] --- b8["bit[8]=a1..a8"]
    end
```
Query(7): `bit[7] + bit[6] + bit[4]` (7 → 6 → 4 → 0 via `i -= i & -i`). Update(5): `bit[5], bit[6], bit[8]` (via `i += i & -i`).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

/** Fenwick Tree (BIT) — point update, prefix/range sum. LC 307 core */
class FenwickTree {
    private final long[] bit;
    private final int n;
    FenwickTree(int n) { this.n = n; bit = new long[n + 1]; }

    /** add delta at index i (1-indexed) */
    void add(int i, long delta) {
        for (; i <= n; i += i & -i) bit[i] += delta;
    }
    /** prefix sum [1..i] */
    long prefix(int i) {
        long s = 0;
        for (; i > 0; i -= i & -i) s += bit[i];
        return s;
    }
    long range(int l, int r) { return prefix(r) - prefix(l - 1); }

    /** O(n) build */
    static FenwickTree fromArray(int[] a) {
        FenwickTree f = new FenwickTree(a.length);
        for (int i = 1; i <= a.length; i++) {
            f.bit[i] += a[i - 1];
            int parent = i + (i & -i);
            if (parent <= a.length) f.bit[parent] += f.bit[i];
        }
        return f;
    }
}

/** Iterative Segment Tree (sum). Swap op for min/max/gcd. */
class SegmentTree {
    private final int n;
    private final int[] t;
    SegmentTree(int[] a) {
        n = a.length;
        t = new int[2 * n];
        System.arraycopy(a, 0, t, n, n);                        // leaves
        for (int i = n - 1; i > 0; i--) t[i] = t[2 * i] + t[2 * i + 1];
    }
    void update(int pos, int val) {
        pos += n; t[pos] = val;
        for (pos >>= 1; pos >= 1; pos >>= 1) t[pos] = t[2 * pos] + t[2 * pos + 1];
    }
    /** inclusive [l, r] */
    int query(int l, int r) {
        int res = 0;
        for (l += n, r += n + 1; l < r; l >>= 1, r >>= 1) {     // half-open [l, r)
            if ((l & 1) == 1) res += t[l++];
            if ((r & 1) == 1) res += t[--r];
        }
        return res;
    }
}

/** Recursive Segment Tree with LAZY propagation — range add, range sum */
class LazySegmentTree {
    private final long[] sum, lazy;
    private final int n;
    LazySegmentTree(int[] a) {
        n = a.length; sum = new long[4 * n]; lazy = new long[4 * n];
        build(a, 1, 0, n - 1);
    }
    private void build(int[] a, int node, int l, int r) {
        if (l == r) { sum[node] = a[l]; return; }
        int m = (l + r) >>> 1;
        build(a, 2 * node, l, m); build(a, 2 * node + 1, m + 1, r);
        sum[node] = sum[2 * node] + sum[2 * node + 1];
    }
    private void push(int node, int l, int r) {                  // apply pending add to children
        if (lazy[node] == 0) return;
        int m = (l + r) >>> 1;
        apply(2 * node, l, m, lazy[node]);
        apply(2 * node + 1, m + 1, r, lazy[node]);
        lazy[node] = 0;
    }
    private void apply(int node, int l, int r, long v) { sum[node] += v * (r - l + 1); lazy[node] += v; }

    void rangeAdd(int ql, int qr, long v) { rangeAdd(1, 0, n - 1, ql, qr, v); }
    private void rangeAdd(int node, int l, int r, int ql, int qr, long v) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) { apply(node, l, r, v); return; }
        push(node, l, r);
        int m = (l + r) >>> 1;
        rangeAdd(2 * node, l, m, ql, qr, v); rangeAdd(2 * node + 1, m + 1, r, ql, qr, v);
        sum[node] = sum[2 * node] + sum[2 * node + 1];
    }
    long query(int ql, int qr) { return query(1, 0, n - 1, ql, qr); }
    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sum[node];
        push(node, l, r);
        int m = (l + r) >>> 1;
        return query(2 * node, l, m, ql, qr) + query(2 * node + 1, m + 1, r, ql, qr);
    }
}

/** Count of Smaller Numbers After Self — BIT + coordinate compression. LC 315 */
class CountSmaller {
    public List<Integer> countSmaller(int[] nums) {
        int n = nums.length;
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        FenwickTree bit = new FenwickTree(n);
        Integer[] ans = new Integer[n];
        for (int i = n - 1; i >= 0; i--) {
            int rank = Arrays.binarySearch(sorted, nums[i]) + 1;     // for duplicates use lower bound!
            ans[i] = (int) bit.prefix(rank - 1);                     // count of values strictly smaller seen so far
            bit.add(rank, 1);
        }
        return Arrays.asList(ans);
    }
}
```

**Walkthrough highlights**
- **Fenwick:** `i & -i` extracts the size of the block `bit[i]` is responsible for. Query climbs *down* by clearing the lowest bit; update climbs *up* by adding it.
- **Iterative segtree:** leaves at `[n, 2n)`; parents at `i/2`. The query loop walks both boundaries up, picking nodes that are *right children on the left boundary* or *left children on the right boundary*.
- **Lazy propagation:** "I owe my children an update `v`; I'll pay it only when someone descends through me" → both range updates and queries are O(log n).

> [!bug] Duplicate-values caveat in `CountSmaller`
> `Arrays.binarySearch` can return *any* index among equals; for robust code, compress with a `TreeMap`/`HashMap` of sorted *distinct* values, or implement a lower-bound function.

### 5. Complexity
| Structure | Build | Point update | Range query | Range update | Space |
|---|---|---|---|---|---|
| Fenwick | O(n) | O(log n) | O(log n) | O(log n) with 2 BITs | O(n) |
| Segment tree | O(n) | O(log n) | O(log n) | O(log n) lazy | O(n) / 4n |
| Sparse table (static) | O(n log n) | — | **O(1)** (idempotent ops) | — | O(n log n) |
| Sqrt decomposition | O(n) | O(1)/O(√n) | O(√n) | O(√n) | O(n) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Range Sum Query - Immutable (303, prefix) — baseline for comparison |
| 🟡 | Range Sum Query - Mutable (307) • Count of Smaller Numbers After Self (315) • My Calendar I/II/III (729/731/732) • Range Sum Query 2D – Mutable (308) |
| 🔴 | Count of Range Sum (327) • Reverse Pairs (493) • The Skyline Problem (218) • Rectangle Area II (850) • Falling Squares (699) |

> [!warning] Traps & Edge Cases
> - **Fenwick is 1-indexed** — index 0 loops forever (`0 & -0 = 0`).
> - Segment-tree array size **4n** for recursive version.
> - Using **`int`** when sums overflow → `long`.
> - Forgetting to **push lazy** before recursing; or forgetting to recompute parent after children update.
> - Coordinate compression with duplicates.
> - Choosing a segment tree when a [[#1.1 Prefix Sum Pattern|Prefix Sum]] suffices (no updates).

---

## Chapter 5 Self-Test
- [ ] Insert/search/prefix in a trie in under 5 minutes, and justify array vs HashMap nodes by memory.
- [ ] Implement Max XOR with a bitwise trie.
- [ ] Explain why Word Search II needs trie pruning.
- [ ] Explain when to pick prefix sum vs Fenwick vs segment tree.
- [ ] Explain lazy propagation in two sentences.

---

# Chapter 6 - Priority Queues, Heaps and Greedy Algorithms

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> Java `PriorityQueue` internals • custom `Comparator`s • [[#6.1 PriorityQueue - Min-Heap, Max-Heap, Custom Comparators|Top K Elements]] • Merge K Sorted Lists • [[#6.2 Two Heaps - Median of a Data Stream|Two Heaps]] (median of stream) • Greedy & [[#6.3 Greedy Algorithms and Interval Scheduling|Interval Scheduling]]

## 6.1 PriorityQueue - Min-Heap, Max-Heap, Custom Comparators

### 0. The Evolutionary Journey: Finding the Running Minimum Fast
When processing streaming tasks or shortest paths (`"always give me the current smallest/largest element"`), maintaining *full* sorted order is wasteful—we only need the extreme element at the root!

```mermaid
flowchart LR
    UA["Unsorted Array: O(1) push / O(N) pop-min"] -->|"Bottleneck: Pop scans every item"| SA["Sorted Array: O(N) push / O(1) pop-min"]
    SA -->|"Bottleneck: Maintains FULL total order via O(N) shifts"| BST["Balanced BST TreeSet: O(log N) push & pop"]
    BST -->|"Bottleneck: Total order overkill + 40B nodes + poor cache"| HEAP["Binary Heap PriorityQueue: Contiguous Array O(1) peek, O(log N) push/pop, O(N) heapify"]
```

| Structure | `peekMin()` | `push(x)` | `pollMin()` | Build from $N$ items | Cache & Memory | Exact Winning Scenario |
|---|---|---|---|---|---|---|
| Unsorted `ArrayList` | $O(N)$ | $O(1)$ amort. | $O(N)$ | $O(N)$ | Contiguous | Push-only batches with $1$ final min |
| Sorted Array | $O(1)$ | $O(N)$ (shift) | $O(1)$ (from end) | $O(N \log N)$ | Contiguous | Static stream, zero mid-inserts |
| `TreeSet` / `TreeMap` | $O(\log N)$ ($O(1)$ cached) | $O(\log N)$ | $O(\log N)$ | $O(N \log N)$ | ~40B nodes, pointer chasing | **Need BOTH min AND max** (double-ended), or $O(\log N)$ arbitrary delete |
| **`PriorityQueue` (Binary Heap)** | **$O(1)$** (`queue[0]`) | **$O(\log N)$** | **$O(\log N)$** | **$O(N)$ Floyd Heapify!** | **Flat array `Object[]`**, compact | Top-K, Merge K Lists, Dijkstra, Median Stream (note: arbitrary `remove(o)` is $O(N)$!) |

> [!info] Why Bottom-Up Heapify is $O(N)$, Not $O(N \log N)$
> Calling `pq.offer(x)` $N$ times inserts leaves that sift *up* up to depth $\log N$, costing $\Theta(N \log N)$. Passing a collection into `new PriorityQueue<>(list)` runs Floyd's bottom-up **sift-down** from internal nodes $\lfloor N/2 \rfloor \dots 0$: half the nodes sit at depth $h-1$ (0 swaps), a quarter sift down at most 1 level, etc. $\sum_{k=1}^{\log N} k \cdot \frac{N}{2^{k+1}} \le N = \Theta(N)$.

```java
// Top-K Evolution (N = 10^7 stream, K = 10):
// 1. Full Sort:    Arrays.sort(a); return a[n - k]; -> O(N log N) time + O(N) RAM (fails infinite stream!)
// 2. Bounded Min-Heap of size K -> O(N log K) time, ONLY O(K) RAM (beats sort 3x–10x + streams safely!):
int topKLargest(int[] nums, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>(k + 1);
    for (int x : nums) { pq.offer(x); if (pq.size() > k) pq.poll(); } // evicts smaller values
    return pq.peek();
}
// 3. Offline array only (K large, mutation OK): Quickselect -> O(N) expected, O(1) space.
```

### 1. Core Concept and Analogy
> 🏥 **Emergency-room triage:** patients are not served in arrival order but by urgency. The nurse only needs to know *who is most urgent right now*, not a fully sorted list. A heap gives exactly that: O(1) peek of the best, O(log n) to add/remove.

A binary heap is a **complete binary tree stored in an array**: for index `i`, parent = `(i-1)/2`, children = `2i+1`, `2i+2`.

```mermaid
flowchart TB
    subgraph TreeView["Min-heap as a tree"]
        a((1)) --> b((3))
        a --> c((2))
        b --> d((7))
        b --> e((5))
        c --> f((4))
    end
    subgraph ArrayView["Same heap in an array"]
        arr["[ 1 | 3 | 2 | 7 | 5 | 4 ]<br/>idx 0 1 2 3 4 5"]
    end
```

**Sift-up (insert) / sift-down (poll)**
```mermaid
flowchart LR
    I["offer(x): put at end"] --> U["sift UP while x < parent"]
    P["poll(): take root, move last to root"] --> D["sift DOWN with smaller child"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**k-th largest / smallest**", "**top K frequent**", "K closest points" → heap of size K
> - "**merge K sorted** lists/arrays", "smallest range covering K lists" → min-heap of heads
> - "**median of a stream**" → two heaps
> - "**always process the smallest/largest next**" with dynamic insertions (Dijkstra, task scheduling, Huffman, meeting rooms II, reorganize string)
> - "**running best candidate** with expiry" → heap + lazy deletion
> - If you only need **one** k-th element from a static array → **Quickselect** O(n) avg.

### 3. Java Implementation and Methods
> [!info] `PriorityQueue<E>` API
> | Method | Cost |
> |---|---|
> | `offer(e)` / `add(e)` | O(log n) |
> | `poll()` / `remove()` | O(log n) |
> | `peek()` / `element()` | **O(1)** |
> | `remove(Object)` | **O(n)** (search + sift) |
> | `contains(Object)` | O(n) |
> | `new PriorityQueue<>(collection)` | **O(n)** heapify |
> | `size()`, `isEmpty()` | O(1) |
> - Default is a **min-heap** (natural ordering). **No** `null`s. Iteration order is **not sorted** (array order).
> - Not thread-safe (`PriorityBlockingQueue` is).
> - **Backed by `Object[]`** that grows ×2 (if < 64) else ×1.5. Elements are references → boxed `Integer` overhead; for primitives in tight loops consider a hand-rolled `int[]` heap.

**Comparator toolbox**
```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
PriorityQueue<int[]> byFirst   = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));   // safe
PriorityQueue<int[]> multiKey  = new PriorityQueue<>(
        Comparator.<int[]>comparingInt(a -> a[0])          // ascending by [0]
                  .thenComparing(a -> a[1], Comparator.reverseOrder()));   // then descending by [1]
PriorityQueue<Map.Entry<String,Integer>> byFreq =
        new PriorityQueue<>((x, y) -> y.getValue() != x.getValue().intValue()
                ? Integer.compare(y.getValue(), x.getValue())
                : x.getKey().compareTo(y.getKey()));
```
> [!bug] Comparator traps
> - `(a, b) -> a - b` **overflows** for extreme values → use `Integer.compare`.
> - Comparing boxed `Integer`s with `==` or `!=` compares references.
> - A comparator must be **consistent** (transitive); otherwise heap order is corrupted silently.
> - Mutating an element's priority **after insertion** does *not* re-heapify. Remove + re-add, or use **lazy deletion** (push new entry, ignore stale ones when polled).

### 4. Clean Code and Walkthrough - Top K pattern
```java
import java.util.*;

public class HeapPatterns {

    /** Kth Largest Element in an Array — min-heap of size k. LC 215 */
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> heap = new PriorityQueue<>(k + 1);   // MIN-heap keeps the k largest
        for (int x : nums) {
            heap.offer(x);
            if (heap.size() > k) heap.poll();                        // evict the smallest of the top-k
        }
        return heap.peek();                                          // k-th largest = smallest in the heap
    }

    /** Top K Frequent Words — tie-break lexicographically. LC 692 */
    public List<String> topKFrequent(String[] words, int k) {
        Map<String, Integer> cnt = new HashMap<>();
        for (String w : words) cnt.merge(w, 1, Integer::sum);
        // WORST candidate at the top: low freq first, and for ties the lexicographically LARGER word first
        PriorityQueue<String> heap = new PriorityQueue<>((a, b) ->
                cnt.get(a).equals(cnt.get(b)) ? b.compareTo(a) : Integer.compare(cnt.get(a), cnt.get(b)));
        for (String w : cnt.keySet()) {
            heap.offer(w);
            if (heap.size() > k) heap.poll();
        }
        LinkedList<String> res = new LinkedList<>();
        while (!heap.isEmpty()) res.addFirst(heap.poll());           // reverse to best-first
        return res;
    }

    /** K Closest Points to Origin — max-heap by distance. LC 973 */
    public int[][] kClosest(int[][] pts, int k) {
        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Long.compare(dist(b), dist(a)));  // farthest on top
        for (int[] p : pts) {
            heap.offer(p);
            if (heap.size() > k) heap.poll();
        }
        return heap.toArray(new int[0][]);
    }
    private long dist(int[] p) { return (long) p[0] * p[0] + (long) p[1] * p[1]; }   // no sqrt needed

    /** Merge K Sorted Lists. LC 23 */
    static class ListNode { int val; ListNode next; ListNode(int v) { val = v; } }
    public ListNode mergeKLists(ListNode[] lists) {
        PriorityQueue<ListNode> heap = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
        for (ListNode h : lists) if (h != null) heap.offer(h);
        ListNode dummy = new ListNode(0), tail = dummy;
        while (!heap.isEmpty()) {
            ListNode n = heap.poll();
            tail.next = n; tail = n;
            if (n.next != null) heap.offer(n.next);                  // refill from the same list
        }
        return dummy.next;
    }

    /** Task Scheduler — greedy with a max-heap + cooldown queue. LC 621 */
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;
        PriorityQueue<Integer> ready = new PriorityQueue<>(Collections.reverseOrder());
        for (int f : freq) if (f > 0) ready.offer(f);
        Queue<int[]> cooling = new ArrayDeque<>();                   // {remainingCount, timeAvailable}
        int time = 0;
        while (!ready.isEmpty() || !cooling.isEmpty()) {
            time++;
            if (!ready.isEmpty()) {
                int left = ready.poll() - 1;
                if (left > 0) cooling.offer(new int[]{left, time + n});
            }
            if (!cooling.isEmpty() && cooling.peek()[1] == time) ready.offer(cooling.poll()[0]);
        }
        return time;
    }

    /** Reorganize String — most frequent char first, never adjacent. LC 767 */
    public String reorganizeString(String s) {
        int[] freq = new int[26];
        for (char c : s.toCharArray()) freq[c - 'a']++;
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> b[1] - a[1]);   // safe: counts ≥ 0, small
        for (int i = 0; i < 26; i++) if (freq[i] > 0) pq.offer(new int[]{i, freq[i]});
        StringBuilder sb = new StringBuilder();
        int[] prev = null;                                           // char waiting one round
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            sb.append((char) ('a' + cur[0]));
            if (prev != null && prev[1] > 0) pq.offer(prev);
            cur[1]--;
            prev = cur;
        }
        return sb.length() == s.length() ? sb.toString() : "";
    }
}
```

**Walkthrough highlights**
- **Top-K uses the *opposite* heap:** K largest ⇒ **min**-heap of size K (the root is the weakest of the elite — the one to evict). K smallest ⇒ **max**-heap.
- **Merge K lists:** heap holds exactly one candidate per list → heap size ≤ K → O(N log K).
- **Task scheduler:** `ready` = tasks available now (highest remaining count first), `cooling` = tasks serving their cooldown.

### 5. Complexity Analysis
| Problem | Time | Space |
|---|---|---|
| Build heap from array | **O(n)** | O(n) |
| Top-K via heap | O(n log k) | O(k) |
| Top-K via Quickselect | O(n) avg, O(n²) worst | O(1) |
| Sort-based Top-K | O(n log n) | O(1)–O(n) |
| Merge K sorted lists | O(N log K) | O(K) |
| Heapsort | O(n log n) | O(1) in place |

**Optimise:** if values have a small range → counting/bucket sort O(n); for streaming data → heap is the only O(k)-memory option.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Kth Largest Element in a Stream (703) • Last Stone Weight (1046) |
| 🟡 | Kth Largest Element in an Array (215) • Top K Frequent Elements (347) • K Closest Points to Origin (973) • Task Scheduler (621) • Reorganize String (767) • Meeting Rooms II (253) • Find K Pairs with Smallest Sums (373) |
| 🔴 | Merge k Sorted Lists (23) • Smallest Range Covering Elements from K Lists (632) • IPO (502) • Kth Smallest Element in a Sorted Matrix (378) |

> [!warning] Traps & Edge Cases
> `k > n` • duplicates • wrong heap direction • comparator overflow • stale entries after priority change • `PriorityQueue.remove(obj)` is O(n) — don't use in loops • iterating the PQ for "sorted output" (it's not sorted).

---

## 6.2 Two Heaps - Median of a Data Stream

### 0. The Evolutionary Journey: From $O(N^2 \log N)$ Stream Sorting to $O(\log N)$ Two Heaps
| Approach (Dynamic Stream Median) | `addNum(x)` | `findMedian()` | $N=5\times 10^4$ Total Cost | Bottleneck / Breakthrough |
|---|---|---|---|---|
| **Append + Full `Collections.sort`** | $O(1)$ | $O(N \log N)$ | $\sim 10^{10}$ ops (TLE) | Re-sorts entire array per median query |
| **Maintain Sorted `ArrayList` (Binary Search + `add(idx, x)`)** | $O(N)$ (shift!) | **$O(1)$** | $\sim 1.25 \times 10^9$ shifts | Contiguous `arraycopy` shifts half the list on average |
| **Two Complementary Heaps (`low` MaxHeap + `high` MinHeap)** | **$O(\log N)$** | **$O(1)$** | **$\sim 8 \times 10^5$ ops** | We only ever care about the two **middle boundary elements**, never sorted interiors! |

### 1. Core Concept and Analogy
> ⚖️ **A see-saw with two piles:** keep the *smaller half* of the numbers in a max-heap (its top is the largest of the small ones) and the *larger half* in a min-heap (its top is the smallest of the large ones). The median sits at the boundary — always one or two peeks away.

```mermaid
flowchart LR
    subgraph Low["MAX-heap: lower half"]
        l1["top = 5"]
        l2["3"] 
        l3["1"]
    end
    subgraph High["MIN-heap: upper half"]
        h1["top = 8"]
        h2["9"]
        h3["12"]
    end
    Low -->|"median = (5 + 8) / 2 when sizes equal"| High
```
**Invariant:** `low.size() == high.size()` or `low.size() == high.size() + 1`, and `low.peek() ≤ high.peek()`.

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**median of a stream**", "sliding window median", "IPO / maximise capital" (two heaps with different keys), "balance two halves", "**schedule: tasks by deadline vs cost**". Any time you need the **middle** or a **split point** while elements keep arriving.

### 3-4. Code and Walkthrough
```java
import java.util.*;

/** Find Median from Data Stream. LC 295 */
class MedianFinder {
    private final PriorityQueue<Integer> low = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
    private final PriorityQueue<Integer> high = new PriorityQueue<>();                          // min-heap

    public void addNum(int num) {
        low.offer(num);                         // 1. always insert into low
        high.offer(low.poll());                 // 2. move low's max to high (keeps ordering invariant)
        if (high.size() > low.size())           // 3. rebalance so low has the extra element
            low.offer(high.poll());
    }
    public double findMedian() {
        if (low.size() > high.size()) return low.peek();
        return ((long) low.peek() + high.peek()) / 2.0;      // long cast avoids int overflow
    }
}

/** IPO — two heaps with different priorities. LC 502 */
class IPO {
    public int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
        int n = profits.length;
        Integer[] idx = new Integer[n];
        for (int i = 0; i < n; i++) idx[i] = i;
        Arrays.sort(idx, (a, b) -> Integer.compare(capital[a], capital[b]));   // by capital needed
        PriorityQueue<Integer> affordable = new PriorityQueue<>(Collections.reverseOrder());   // by profit
        int p = 0;
        for (int i = 0; i < k; i++) {
            while (p < n && capital[idx[p]] <= w) affordable.offer(profits[idx[p++]]);
            if (affordable.isEmpty()) break;
            w += affordable.poll();                  // take the most profitable affordable project
        }
        return w;
    }
}
```
**Walkthrough:** the 3-step insertion (push low → pop to high → rebalance) guarantees every element of `low` ≤ every element of `high` without extra comparisons.

### 5. Complexity
`addNum` **O(log n)**, `findMedian` **O(1)**, Space O(n). **Optimise:** if values lie in a small range (0..100), use a **counting array**; for sliding window median use `TreeMap`/two multisets with lazy deletion (LC 480).

### 6. Problem Bank
🟡 Find Median from Data Stream (295) • 🟡 Kth Largest Element in a Stream (703) • 🔴 Sliding Window Median (480) • 🔴 IPO (502) • 🔴 Minimum Cost to Hire K Workers (857)

> [!warning] Traps
> Even vs odd handling • `int` overflow when averaging • keep the heaps' roles straight (max-heap low / min-heap high) • lazy deletion needed for sliding-window variants.

---

## 6.3 Greedy Algorithms and Interval Scheduling

### 0. The Evolutionary Journey: Greedy vs. Divide & Conquer vs. Dynamic Programming
```mermaid
flowchart LR
    BF["Exhaustive Search / Backtracking O(2^N)"] -->|"Overlapping subproblems exist"| DP["Dynamic Programming: Solves ALL choices & caches"]
    BF -->|"Independent disjoint subproblems"| DC["Divide and Conquer (MergeSort / QuickSort)"]
    DP -->|"Wait: One local best choice strictly dominates all others (Greedy Choice Property)"| GR["Greedy Algorithm: O(N log N) or O(N), O(1) state"]
```

| Paradigm | Subproblem Dependency | Reconsiders Past Choices? | Typical Time / Space | When It Fails → Next Leap |
|---|---|---|---|---|
| **Greedy** | Commits to **1** locally best subproblem | **No** (irrevocable choice) | **$O(N \log N)$ / $O(1)\text{--}O(N)$** | Fails when local optimum blocks global optimum → upgrade to **DP** |
| **Divide & Conquer** | **Independent, non-overlapping** subproblems | No (combines disjoint results) | $O(N \log N)$ / $O(\log N)$ | Repeats identical work if subproblems overlap → add **Memoization** |
| **Dynamic Programming** | **Overlapping** subproblems explored across *all* choices | Evaluates all transitions mathematically | $O(N^2)$ or $O(N \cdot W)$ / $O(N\text{--}NW)$ | Too slow if choices aren't constrained → prune via **Backtracking / Branch & Bound** |

> [!warning] Classic Counter-Example: Why Greedy Fails 0/1 Knapsack & Arbitrary Coin Change
> Consider coins `[1, 3, 4]` and `target = 6`:
> - **Greedy (largest coin first):** Picks `4`, leaving `2`, then picks `1 + 1` → **3 coins** (`4+1+1`). Wrong!
> - **Optimal (`DP`):** `3 + 3` → **2 coins**.
> Greedy works ONLY when you can prove the **Exchange Argument** (replacing an arbitrary step in an optimal solution with the greedy choice never worsens the answer — e.g., *earliest end time* in Interval Scheduling, canonical coins `[1, 5, 10, 25]`, Huffman trees, Kruskal/Prim MST).

```java
// Why Greedy sort key matters: Activity Selection for [1,100], [2,3], [4,5]
// Sorting by start[0] -> picks [1,100], blocks both [2,3] & [4,5] (count = 1 -> WRONG!).
// Sorting by end[1]   -> picks [2,3] then [4,5] (count = 2 -> PROVEN OPTIMAL via Exchange Argument!).
```

### 1. Core Concept and Analogy
> 🎒 **Packing at the last minute:** at every step take the locally best-looking choice and never reconsider. It works only when **local optimum ⇒ global optimum**.

Greedy requires two properties:
1. **Greedy-choice property** — a locally optimal choice can be extended to a global optimum.
2. **Optimal substructure** — remaining problem is a smaller instance of the same problem.

**Proof technique (what interviewers expect): exchange argument** — assume an optimal solution that differs from the greedy one; show you can swap in the greedy choice without making it worse.

```mermaid
flowchart TD
    A["Problem looks like optimisation"] --> B{"Can I sort by some key<br/>and decide locally?"}
    B -- yes --> C["Try greedy + small counter-example search"]
    C --> D{"Counter-example found?"}
    D -- yes --> E["Use DP / backtracking instead"]
    D -- no --> F["Prove with exchange argument"]
    B -- no --> E
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**merge overlapping intervals**", "insert interval", "**minimum number of meeting rooms**", "**non-overlapping intervals** (remove minimum)", "**minimum arrows to burst balloons**", "can attend all meetings"
> - "**maximum number of activities / tasks**" (sort by **end time**)
> - "**jump game**" (furthest reachable), "gas station", "**candy**" (two passes), "partition labels"
> - "**minimum number of coins**" with canonical coin systems (but **DP** if arbitrary!)
> - "**assign cookies / boats / pair largest with smallest**" → sort + two pointers
> - "**Huffman / merge cost**" → heap-based greedy
> - "**lexicographically smallest** after removing k" → greedy + stack

### 3. Java Implementation and Methods
- Sort `int[][]` with `Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]))`. For objects use `Comparator.comparingInt(...)`.
- **Which key to sort by?**
  | Goal | Sort by |
  |---|---|
  | Merge overlapping intervals | **start** |
  | Max non-overlapping activities / min removals / min arrows | **end** |
  | Min rooms | start (+ min-heap of ends) or separate sorted start/end arrays |
  | Deadline scheduling | deadline (+ heap of durations) |

```mermaid
gantt
    title Interval scheduling: pick earliest-finishing activity
    dateFormat  HH:mm
    axisFormat %H:%M
    section All activities
    A (09:00-10:30) :a1, 09:00, 90m
    B (09:30-10:00) :b1, 09:30, 30m
    C (10:00-11:00) :c1, 10:00, 60m
    D (10:30-12:00) :d1, 10:30, 90m
    section Greedy picks (by end time)
    B :crit, 09:30, 30m
    C :crit, 10:00, 60m
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class GreedyPatterns {

    /** Merge Intervals — sort by start. LC 56 */
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        List<int[]> merged = new ArrayList<>();
        for (int[] cur : intervals) {
            if (merged.isEmpty() || merged.get(merged.size() - 1)[1] < cur[0])
                merged.add(cur);                                           // gap: new interval
            else
                merged.get(merged.size() - 1)[1] = Math.max(merged.get(merged.size() - 1)[1], cur[1]);  // overlap
        }
        return merged.toArray(new int[0][]);
    }

    /** Insert Interval — three phases, O(n). LC 57 */
    public int[][] insert(int[][] intervals, int[] nw) {
        List<int[]> res = new ArrayList<>();
        int i = 0, n = intervals.length;
        while (i < n && intervals[i][1] < nw[0]) res.add(intervals[i++]);          // entirely before
        while (i < n && intervals[i][0] <= nw[1]) {                                // overlapping: absorb
            nw[0] = Math.min(nw[0], intervals[i][0]);
            nw[1] = Math.max(nw[1], intervals[i][1]);
            i++;
        }
        res.add(nw);
        while (i < n) res.add(intervals[i++]);                                      // entirely after
        return res.toArray(new int[0][]);
    }

    /** Non-overlapping Intervals — keep max compatible, sort by END. LC 435 */
    public int eraseOverlapIntervals(int[][] iv) {
        Arrays.sort(iv, (a, b) -> Integer.compare(a[1], b[1]));
        int kept = 0, lastEnd = Integer.MIN_VALUE;
        for (int[] x : iv) {
            if (x[0] >= lastEnd) { kept++; lastEnd = x[1]; }                       // compatible: take it
        }
        return iv.length - kept;
    }

    /** Minimum Number of Arrows to Burst Balloons. LC 452 (compare with Integer.compare, not a-b!) */
    public int findMinArrowShots(int[][] pts) {
        Arrays.sort(pts, (a, b) -> Integer.compare(a[1], b[1]));
        int arrows = 1; long end = pts[0][1];
        for (int i = 1; i < pts.length; i++)
            if (pts[i][0] > end) { arrows++; end = pts[i][1]; }
        return arrows;
    }

    /** Meeting Rooms II — sweep with sorted start/end arrays. LC 253 */
    public int minMeetingRooms(int[][] iv) {
        int n = iv.length;
        int[] s = new int[n], e = new int[n];
        for (int i = 0; i < n; i++) { s[i] = iv[i][0]; e[i] = iv[i][1]; }
        Arrays.sort(s); Arrays.sort(e);
        int rooms = 0, endPtr = 0;
        for (int i = 0; i < n; i++) {
            if (s[i] < e[endPtr]) rooms++;          // no room freed yet -> need a new one
            else endPtr++;                           // a room freed up: reuse it
        }
        return rooms;
    }

    /** Meeting Rooms II — min-heap of end times (alternative). */
    public int minMeetingRoomsHeap(int[][] iv) {
        Arrays.sort(iv, (a, b) -> Integer.compare(a[0], b[0]));
        PriorityQueue<Integer> ends = new PriorityQueue<>();
        for (int[] m : iv) {
            if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();   // earliest-ending room is free
            ends.offer(m[1]);
        }
        return ends.size();
    }

    /** Jump Game — furthest reach. LC 55 */
    public boolean canJump(int[] nums) {
        int far = 0;
        for (int i = 0; i < nums.length; i++) {
            if (i > far) return false;
            far = Math.max(far, i + nums[i]);
        }
        return true;
    }

    /** Jump Game II — BFS-by-levels greedy. LC 45 */
    public int jump(int[] nums) {
        int jumps = 0, curEnd = 0, far = 0;
        for (int i = 0; i < nums.length - 1; i++) {
            far = Math.max(far, i + nums[i]);
            if (i == curEnd) { jumps++; curEnd = far; }     // must jump now
        }
        return jumps;
    }

    /** Gas Station. LC 134 */
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int total = 0, tank = 0, start = 0;
        for (int i = 0; i < gas.length; i++) {
            int diff = gas[i] - cost[i];
            total += diff; tank += diff;
            if (tank < 0) { start = i + 1; tank = 0; }      // cannot start anywhere in [start..i]
        }
        return total >= 0 ? start : -1;
    }

    /** Partition Labels. LC 763 */
    public List<Integer> partitionLabels(String s) {
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) last[s.charAt(i) - 'a'] = i;
        List<Integer> res = new ArrayList<>();
        int start = 0, end = 0;
        for (int i = 0; i < s.length(); i++) {
            end = Math.max(end, last[s.charAt(i) - 'a']);
            if (i == end) { res.add(end - start + 1); start = i + 1; }
        }
        return res;
    }

    /** Candy — two passes. LC 135 */
    public int candy(int[] r) {
        int n = r.length; int[] c = new int[n];
        Arrays.fill(c, 1);
        for (int i = 1; i < n; i++) if (r[i] > r[i - 1]) c[i] = c[i - 1] + 1;
        for (int i = n - 2; i >= 0; i--) if (r[i] > r[i + 1]) c[i] = Math.max(c[i], c[i + 1] + 1);
        int sum = 0; for (int x : c) sum += x;
        return sum;
    }
}
```

**Why sort by end time for scheduling? (Exchange argument)**
Choosing the activity that **finishes earliest** leaves the maximum remaining time. If an optimal solution starts with a different activity `X` that ends no earlier, replace `X` by the greedy pick — it ends no later, so every later activity is still compatible → no loss.

**Counter-example: greedy fails**
Coins `{1, 3, 4}`, amount `6`: greedy picks `4+1+1` (3 coins) but optimum is `3+3` (2 coins) ⇒ need [[#10.1 DP Foundations - Overlapping Subproblems, Optimal Substructure|Dynamic Programming]] (Chapter 10).

### 5. Complexity
Sorting dominates: **O(n log n)** time. After sorting, scans are **O(n)**. Space O(1)–O(n). Heap variants O(n log n).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Assign Cookies (455) • Can Attend Meetings (252) • Best Time to Buy and Sell Stock II (122) • Lemonade Change (860) |
| 🟡 | Merge Intervals (56) • Insert Interval (57) • Non-overlapping Intervals (435) • Minimum Arrows to Burst Balloons (452) • Jump Game (55) / II (45) • Gas Station (134) • Partition Labels (763) • Meeting Rooms II (253) |
| 🔴 | Candy (135) • Course Schedule III (630) • Minimum Number of Refueling Stops (871) • Employee Free Time (759) • Video Stitching (1024) |

> [!warning] Traps & Edge Cases
> - Sort-by-start vs sort-by-end confusion.
> - **Touching intervals** `[1,2],[2,3]`: merge? Clarify (`<` vs `<=`).
> - `a[0] - b[0]` overflow in comparators with extreme values.
> - Using greedy on **0/1 knapsack** or arbitrary coin systems → incorrect (need DP).
> - Empty input; single interval; fully nested intervals (use `Math.max` for end).

---

## Chapter 6 Self-Test
- [ ] Why does Top-K *largest* use a **min**-heap?
- [ ] Write `MedianFinder` and state its invariant.
- [ ] Explain the exchange argument for earliest-end-time scheduling.
- [ ] Give a counter-example where greedy fails.
- [ ] Heap vs Quickselect vs sort for Top-K: when each?

---

# Chapter 7 - Deep Dive - Graphs (Traversals and Shortest Paths)

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> Representations • [[#7.2 BFS - Shortest Path in Unweighted Graphs and Multi-Source BFS|BFS]] (shortest path, multi-source, grids) • [[#7.3 DFS - Components, Cycles, Bipartite|DFS]] (components, cycles, bipartite) • [[#7.4 Topological Sort (Kahn's BFS and DFS)|Topological Sort]] (Kahn + DFS) • [[#7.5 Shortest Paths - Dijkstra and Bellman-Ford|Dijkstra's Algorithm]] • Bellman-Ford • 0-1 BFS

## 7.1 Graph Representation

> [!info] Evolutionary Leap: Choosing Graph Storage by Edge Density ($E$ vs. $V^2$)
> - **Adjacency Matrix Bottleneck:** Allocates `int[V][V]` ($\Theta(V^2)$ space). At $V = 10^5$ sparse road intersections ($E \approx 2 \times 10^5$), a matrix demands **40 GB of RAM** (instant `OutOfMemoryError`) and iterating neighbors wastes $O(V)$ scanning zeroes.
> - **Evolution to Adjacency List:** Stores only *existing* edges in $O(V + E)$ space (~10 MB for $10^5$ vertices), turning neighbor traversal from $O(V)$ to $O(\deg(u))$. Keep Matrix only for dense $V \le 500$ graphs (Floyd-Warshall) or $O(1)$ edge existence checks; use **Edge List** when sorting global edges (Kruskal) or relaxing all edges uniformly (Bellman-Ford).

### 1. Core Concept and Analogy
> 🗺️ **A road map:** cities are *vertices*, roads are *edges* (one-way = directed, with tolls = weighted).

```mermaid
flowchart LR
    A((0)) --- B((1))
    A --- C((2))
    B --- D((3))
    C --- D
    D --- E((4))
```

| Representation | Space | Edge check `(u,v)` | Iterate neighbours | Best for |
|---|---|---|---|---|
| **Adjacency List** | O(V+E) | O(deg) | **O(deg)** | **sparse graphs — default** |
| **Adjacency Matrix** | O(V²) | **O(1)** | O(V) | dense graphs, Floyd–Warshall, V ≤ ~2000 |
| Edge List | O(E) | O(E) | O(E) | Kruskal, Bellman-Ford |
| Implicit (grid / state) | O(1) extra | O(1) | O(#moves) | matrices, word ladder, puzzles |

### 2. Pattern Recognition
> [!tip] Pattern Match — "this is a graph problem" even when it isn't labelled
> - Grid with **neighbours** (up/down/left/right) → implicit graph
> - "**connected / islands / regions / provinces / friends circles**"
> - "**dependencies / prerequisites / order / build / compile**" → DAG + topological sort
> - "**minimum steps/moves/transformations**" (word ladder, lock combos, knight moves) → BFS over *states*
> - "**shortest path with weights/costs/time**" → Dijkstra; "**with at most K stops**" → Bellman-Ford/BFS by layers
> - "**two-colourable / split into two groups / no adjacent same**" → bipartite check
> - "**is there a cycle / valid tree**" → DFS or Union-Find
> - "**clone / copy structure with cross-references**" → DFS/BFS + old→new map

### 3. Java Implementation and Methods
```java
// Adjacency list (array of lists is fastest; List<List<Integer>> is flexible)
List<List<Integer>> g = new ArrayList<>();
for (int i = 0; i < n; i++) g.add(new ArrayList<>());
for (int[] e : edges) { g.get(e[0]).add(e[1]); g.get(e[1]).add(e[0]); }   // undirected: add both

// Weighted: store {neighbor, weight}
List<int[]>[] wg = new List[n];
for (int i = 0; i < n; i++) wg[i] = new ArrayList<>();
wg[u].add(new int[]{v, w});

// Adjacency matrix
int[][] mat = new int[n][n];

// Primitive "forward-star" arrays (zero object overhead; competitive speed)
int[] head = new int[n], nxt = new int[2 * m], to = new int[2 * m];
```
**Memory:** `List<List<Integer>>` with E edges ≈ 16 B per boxed Integer + list overhead. For large E use `int[][]` adjacency built via counting degrees or forward-star arrays.

**Grid helper**
```java
static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};          // add diagonals for 8-neighbours
boolean inBounds(int r, int c, int R, int C) { return r >= 0 && c >= 0 && r < R && c < C; }
```

### 4. Clean Code - Building graphs
```java
/** Build from edge list (directed/undirected) */
static List<List<Integer>> build(int n, int[][] edges, boolean directed) {
    List<List<Integer>> g = new ArrayList<>(n);
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (int[] e : edges) {
        g.get(e[0]).add(e[1]);
        if (!directed) g.get(e[1]).add(e[0]);
    }
    return g;
}
```
Walkthrough: one list per vertex; for undirected graphs each edge is inserted twice; total build time **O(V+E)**.

### 5. Complexity
Adjacency list traversal: **O(V+E)**. Matrix traversal: **O(V²)**.

### 6. Problem Bank
🟢 Find if Path Exists in Graph (1971) • 🟡 Clone Graph (133) • 🟡 Find the Town Judge (997) • 🟡 Number of Provinces (547) • 🔴 Reconstruct Itinerary (332)

> [!warning] Traps
> Forgetting both directions for undirected • self-loops & multi-edges • 0- vs 1-indexed vertices • disconnected graphs (loop over all start nodes).

---

## 7.2 BFS - Shortest Path in Unweighted Graphs and Multi-Source BFS

### 0. The Evolutionary Journey: DFS vs. $K\times$ Single-Source BFS vs. Multi-Source BFS
| Approach (Nearest Zero / Fire Spread on $R\times C$ Grid) | Time | Space | Bottleneck / Breakthrough |
|---|---|---|---|
| **DFS** | $O(R \cdot C)$ visit, exponential paths! | $O(R \cdot C)$ | Explores deep winding detours first; first hit is **not** shortest path |
| **$K$ Separate BFSs (from every zero/fire cell)** | **$O(K \cdot R \cdot C)$** | $O(R \cdot C)$ | On $1000\times 1000$ grid with $5\times 10^5$ sources, does $5\times 10^{11}$ ops (**TLE**) |
| **Multi-Source BFS (Seed ALL $K$ sources at `dist = 0`)** | **$O(R \cdot C)$** | $O(R \cdot C)$ | Imagine a super-root connecting to all $K$ sources: wave front hits every cell **at most once**! |

### 1. Core Concept and Analogy
> 🌊 **A ripple from a dropped stone:** the wave reaches all nodes at distance 1, then distance 2, … The first time a ripple touches a node is the shortest distance.

```mermaid
flowchart LR
    S(("S dist0")) --> A(("A d1"))
    S --> B(("B d1"))
    A --> C(("C d2"))
    B --> C
    B --> D(("D d2"))
    C --> T(("T d3"))
```

**Multi-source BFS:** seed the queue with *all* sources at distance 0 — a ripple from many stones simultaneously (rotting oranges, walls & gates, 01 matrix).

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**shortest path / fewest steps / minimum moves / minimum number of operations**" with **unit cost**; "**level by level**"; "**nearest X for every cell**" (multi-source); "**word ladder**"; "spread / infect / burn / flood in rounds"; "**minimum depth**"; "snakes and ladders"; state-space puzzles (sliding puzzle, open the lock).

### 3. Java Implementation and Methods
`Queue<int[]> q = new ArrayDeque<>();` + `boolean[] visited` (mark **when enqueuing**, not when dequeuing → avoids duplicates). For state-space BFS, `Set<String>` visited or encode states into `int/long`.

**BFS template**
```mermaid
flowchart TD
    A["enqueue sources, mark visited"] --> B{"queue empty?"}
    B -- no --> C["size = q.size()"]
    C --> D["repeat size times: poll u, for each neighbour v not visited: mark, enqueue"]
    D --> E["steps++"]
    E --> B
    B -- yes --> F["done"]
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class BFSPatterns {

    /** Shortest path in an unweighted graph (returns dist[] from src) */
    public int[] bfsDistances(List<List<Integer>> g, int src) {
        int[] dist = new int[g.size()];
        Arrays.fill(dist, -1);
        Queue<Integer> q = new ArrayDeque<>();
        dist[src] = 0; q.offer(src);
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : g.get(u)) {
                if (dist[v] == -1) {                    // visited marker doubles as distance
                    dist[v] = dist[u] + 1;
                    q.offer(v);
                }
            }
        }
        return dist;
    }

    /** Shortest Path in Binary Matrix (8-directional). LC 1091 */
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;
        if (grid[0][0] == 1 || grid[n - 1][n - 1] == 1) return -1;
        Queue<int[]> q = new ArrayDeque<>();
        q.offer(new int[]{0, 0});
        grid[0][0] = 1;                                  // reuse grid as visited
        int steps = 1;
        while (!q.isEmpty()) {
            for (int sz = q.size(); sz > 0; sz--) {
                int[] cur = q.poll();
                if (cur[0] == n - 1 && cur[1] == n - 1) return steps;
                for (int dr = -1; dr <= 1; dr++)
                    for (int dc = -1; dc <= 1; dc++) {
                        int nr = cur[0] + dr, nc = cur[1] + dc;
                        if (nr >= 0 && nc >= 0 && nr < n && nc < n && grid[nr][nc] == 0) {
                            grid[nr][nc] = 1;
                            q.offer(new int[]{nr, nc});
                        }
                    }
            }
            steps++;
        }
        return -1;
    }

    /** Rotting Oranges — multi-source BFS. LC 994 */
    public int orangesRotting(int[][] g) {
        int R = g.length, C = g[0].length, fresh = 0;
        Queue<int[]> q = new ArrayDeque<>();
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) {
                if (g[r][c] == 2) q.offer(new int[]{r, c});
                else if (g[r][c] == 1) fresh++;
            }
        int minutes = 0;
        int[][] d = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!q.isEmpty() && fresh > 0) {
            minutes++;
            for (int sz = q.size(); sz > 0; sz--) {
                int[] cur = q.poll();
                for (int[] x : d) {
                    int nr = cur[0] + x[0], nc = cur[1] + x[1];
                    if (nr < 0 || nc < 0 || nr >= R || nc >= C || g[nr][nc] != 1) continue;
                    g[nr][nc] = 2; fresh--;
                    q.offer(new int[]{nr, nc});
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }

    /** 01 Matrix — distance to nearest 0, multi-source. LC 542 */
    public int[][] updateMatrix(int[][] mat) {
        int R = mat.length, C = mat[0].length;
        int[][] dist = new int[R][C];
        Queue<int[]> q = new ArrayDeque<>();
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) {
                if (mat[r][c] == 0) q.offer(new int[]{r, c});
                else dist[r][c] = -1;
            }
        int[][] d = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!q.isEmpty()) {
            int[] cur = q.poll();
            for (int[] x : d) {
                int nr = cur[0] + x[0], nc = cur[1] + x[1];
                if (nr >= 0 && nc >= 0 && nr < R && nc < C && dist[nr][nc] == -1) {
                    dist[nr][nc] = dist[cur[0]][cur[1]] + 1;
                    q.offer(new int[]{nr, nc});
                }
            }
        }
        return dist;
    }

    /** Word Ladder — BFS over implicit word graph. LC 127 */
    public int ladderLength(String begin, String end, List<String> wordList) {
        Set<String> dict = new HashSet<>(wordList);
        if (!dict.contains(end)) return 0;
        Queue<String> q = new ArrayDeque<>();
        q.offer(begin);
        dict.remove(begin);
        int steps = 1;
        while (!q.isEmpty()) {
            for (int sz = q.size(); sz > 0; sz--) {
                char[] w = q.poll().toCharArray();
                for (int i = 0; i < w.length; i++) {
                    char old = w[i];
                    for (char c = 'a'; c <= 'z'; c++) {
                        w[i] = c;
                        String nxt = new String(w);
                        if (dict.remove(nxt)) {                 // remove == visited (true if it was present)
                            if (nxt.equals(end)) return steps + 1;
                            q.offer(nxt);
                        }
                    }
                    w[i] = old;
                }
            }
            steps++;
        }
        return 0;
    }

    /** Open the Lock — BFS on 4-digit states. LC 752 */
    public int openLock(String[] deadends, String target) {
        Set<String> seen = new HashSet<>(Arrays.asList(deadends));
        if (seen.contains("0000")) return -1;
        Queue<String> q = new ArrayDeque<>();
        q.offer("0000"); seen.add("0000");
        for (int steps = 0; !q.isEmpty(); steps++) {
            for (int sz = q.size(); sz > 0; sz--) {
                String cur = q.poll();
                if (cur.equals(target)) return steps;
                for (int i = 0; i < 4; i++)
                    for (int delta : new int[]{1, 9}) {                 // +1 or -1 (mod 10)
                        char[] ch = cur.toCharArray();
                        ch[i] = (char) ('0' + (ch[i] - '0' + delta) % 10);
                        String nxt = new String(ch);
                        if (seen.add(nxt)) q.offer(nxt);
                    }
            }
        }
        return -1;
    }

    /** 0-1 BFS: edge weights are 0 or 1 -> Deque instead of Dijkstra, O(V+E) */
    public int[] zeroOneBFS(List<int[]>[] g, int src) {
        int[] dist = new int[g.length];
        Arrays.fill(dist, Integer.MAX_VALUE);
        Deque<Integer> dq = new ArrayDeque<>();
        dist[src] = 0; dq.offerFirst(src);
        while (!dq.isEmpty()) {
            int u = dq.pollFirst();
            for (int[] e : g[u]) {
                int v = e[0], w = e[1];
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    if (w == 0) dq.offerFirst(v); else dq.offerLast(v);
                }
            }
        }
        return dist;
    }
}
```

**Walkthrough highlights**
- **Mark visited at enqueue time.** Marking at dequeue lets the same node enter the queue many times → exponential blow-ups in dense graphs.
- **Level loop** `for (sz = q.size(); sz > 0; sz--)` counts distance without storing it per node.
- **Multi-source** = push every source before the loop; the first arrival to any cell is the nearest source.
- **Word ladder** removing from the dictionary is both `visited` and O(1). For long words, **bidirectional BFS** shrinks the search from `b^d` to `2·b^(d/2)`.

```mermaid
flowchart LR
    subgraph Single["Single-source BFS"]
        s1(("S")) --> r1["wave"] --> t1(("T"))
    end
    subgraph Bi["Bidirectional BFS"]
        s2(("S")) --> m["waves meet in the middle"] --> t2(("T"))
        t2 -.-> m
    end
```

### 5. Complexity
BFS: **O(V+E)** time, **O(V)** space. Grid: **O(R·C)**. Word ladder: **O(N·L·26)** (N words, length L, with `substring` costs ≈ L² factor).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Flood Fill (733) • Find if Path Exists (1971) • Minimum Depth of Binary Tree (111) |
| 🟡 | Rotting Oranges (994) • 01 Matrix (542) • Shortest Path in Binary Matrix (1091) • Open the Lock (752) • Walls and Gates (286) • Snakes and Ladders (909) • Pacific Atlantic Water Flow (417, multi-source reverse) |
| 🔴 | Word Ladder (127) / II (126) • Shortest Path to Get All Keys (864) • Sliding Puzzle (773) • Cut Off Trees for Golf Event (675) |

> [!warning] Traps
> Marking visited late • BFS for **weighted** graphs (wrong; use Dijkstra) • start == target • blocked start/end cells • diagonal moves • state encoding collisions • not counting "levels" correctly (off-by-one on steps).

---

## 7.3 DFS - Components, Cycles, Bipartite

### 0. The Evolutionary Journey: Why Undirected `visited` Fails Directed Cycle Detection
```java
// Directed Diamond DAG: 0 -> 1 -> 2 and 0 -> 2 (NO cycle!).
// - If you reuse undirected `if (visited[v]) return true;` logic: reaching `2` a 2nd time from `0 -> 2`
//   or `1 -> 2` FALSELY triggers "cycle found!" because `2` was visited along a finished sibling branch.
// - Evolution to 3-State Coloring:
//   0 (White) = unseen | 1 (Gray) = ACTIVE on current call stack | 2 (Black) = finished subtree (safe cross-edge!)
//   A directed cycle exists IFF we see an edge to a GRAY (1) ancestor still on the active recursion stack!
```

| Problem Type | Undirected Graph Best Tool | Directed Graph Best Tool | Key Structural Difference |
|---|---|---|---|
| **Connected Components** | DFS / BFS / DSU $O(V+E)$ | Weakly connected (treat undirected) or **Tarjan SCC** | Directed reachability is asymmetric (`u -> v` $\not\Rightarrow$ `v -> u`) |
| **Cycle Detection** | `visited` + `v != parent` OR **Union-Find** | **3-Color DFS** (`state == 1`) or **Kahn's `topoCount < V`** | Cross-edges (`state == 2`) are valid in DAGs; **DSU fails directed cycles!** |

### 1. Core Concept and Analogy
> 🧭 **Exploring a maze with a ball of string:** go as deep as you can, and when stuck, rewind to the last junction with unexplored passages.

```mermaid
flowchart TD
    A((A)) --> B((B))
    A --> C((C))
    B --> D((D))
    B --> E((E))
    C --> F((F))
    style A fill:#fdd
```
Visit order (preorder): `A B D E C F`.

**Three-colour DFS** (essential for cycle detection in directed graphs)
```mermaid
stateDiagram-v2
    [*] --> White: not visited
    White --> Gray: enter node (on recursion stack)
    Gray --> Black: all neighbours done
    Gray --> Gray: edge to GRAY node = CYCLE
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**number of islands / connected components / provinces / closed islands / max area of island**" → DFS/BFS flood fill
> - "**detect cycle**" (directed: 3 colours; undirected: parent check or Union-Find)
> - "**can finish all courses**" → directed cycle detection
> - "**is it bipartite / can split into two groups / possible bipartition**" → 2-colouring
> - "**all paths from source to target**", "**path exists**", "**clone graph**" (DFS + map)
> - "**surrounded regions**" → DFS from the border (reverse thinking)
> - "**bridges / articulation points / SCC**" → low-link DFS (Chapter 8)

### 3. Java Implementation and Methods
- Recursion depth: grids up to 300×300 = 90k frames → risk of `StackOverflowError` ⇒ use explicit `ArrayDeque` stack or a bigger thread stack.
- State arrays: `boolean[] visited`, or `int[] state` (0=unvisited, 1=visiting, 2=done).
- Grid visited trick: mutate the grid (`'1' → '0'`) when allowed; otherwise a `boolean[][]`.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class DFSPatterns {

    /** Number of Islands — flood fill. LC 200 */
    public int numIslands(char[][] grid) {
        int R = grid.length, C = grid[0].length, count = 0;
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++)
                if (grid[r][c] == '1') { count++; sink(grid, r, c); }
        return count;
    }
    private void sink(char[][] g, int r, int c) {
        if (r < 0 || c < 0 || r >= g.length || c >= g[0].length || g[r][c] != '1') return;
        g[r][c] = '0';
        sink(g, r + 1, c); sink(g, r - 1, c); sink(g, r, c + 1); sink(g, r, c - 1);
    }

    /** Iterative DFS (avoid StackOverflow on big grids) */
    private void sinkIter(char[][] g, int sr, int sc) {
        Deque<int[]> st = new ArrayDeque<>();
        st.push(new int[]{sr, sc}); g[sr][sc] = '0';
        int[][] d = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!st.isEmpty()) {
            int[] cur = st.pop();
            for (int[] x : d) {
                int nr = cur[0] + x[0], nc = cur[1] + x[1];
                if (nr >= 0 && nc >= 0 && nr < g.length && nc < g[0].length && g[nr][nc] == '1') {
                    g[nr][nc] = '0'; st.push(new int[]{nr, nc});
                }
            }
        }
    }

    /** Max Area of Island — DFS returns size. LC 695 */
    public int maxAreaOfIsland(int[][] g) {
        int best = 0;
        for (int r = 0; r < g.length; r++)
            for (int c = 0; c < g[0].length; c++)
                best = Math.max(best, area(g, r, c));
        return best;
    }
    private int area(int[][] g, int r, int c) {
        if (r < 0 || c < 0 || r >= g.length || c >= g[0].length || g[r][c] != 1) return 0;
        g[r][c] = 0;
        return 1 + area(g, r + 1, c) + area(g, r - 1, c) + area(g, r, c + 1) + area(g, r, c - 1);
    }

    /** Cycle detection in a DIRECTED graph — 3-colour DFS. (Course Schedule core) */
    public boolean hasCycleDirected(List<List<Integer>> g) {
        int n = g.size();
        int[] state = new int[n];                        // 0 white, 1 gray, 2 black
        for (int i = 0; i < n; i++)
            if (state[i] == 0 && dfsCycle(g, i, state)) return true;
        return false;
    }
    private boolean dfsCycle(List<List<Integer>> g, int u, int[] state) {
        state[u] = 1;
        for (int v : g.get(u)) {
            if (state[v] == 1) return true;              // back edge to ancestor => cycle
            if (state[v] == 0 && dfsCycle(g, v, state)) return true;
        }
        state[u] = 2;
        return false;
    }

    /** Cycle detection in an UNDIRECTED graph — parent tracking */
    public boolean hasCycleUndirected(List<List<Integer>> g) {
        boolean[] vis = new boolean[g.size()];
        for (int i = 0; i < g.size(); i++)
            if (!vis[i] && dfsU(g, i, -1, vis)) return true;
        return false;
    }
    private boolean dfsU(List<List<Integer>> g, int u, int parent, boolean[] vis) {
        vis[u] = true;
        for (int v : g.get(u)) {
            if (!vis[v]) { if (dfsU(g, v, u, vis)) return true; }
            else if (v != parent) return true;            // visited non-parent neighbour => cycle
        }
        return false;
    }

    /** Is Graph Bipartite? — 2-colouring DFS (BFS works as well). LC 785 */
    public boolean isBipartite(int[][] graph) {
        int n = graph.length;
        int[] color = new int[n];                         // 0 uncoloured, 1 / -1 colours
        for (int i = 0; i < n; i++)
            if (color[i] == 0 && !paint(graph, i, 1, color)) return false;
        return true;
    }
    private boolean paint(int[][] g, int u, int c, int[] color) {
        color[u] = c;
        for (int v : g[u]) {
            if (color[v] == c) return false;               // neighbour has the SAME colour
            if (color[v] == 0 && !paint(g, v, -c, color)) return false;
        }
        return true;
    }

    /** Clone Graph — DFS + map. LC 133 */
    static class Node { int val; List<Node> neighbors = new ArrayList<>(); Node(int v){val=v;} }
    public Node cloneGraph(Node node) { return clone(node, new HashMap<>()); }
    private Node clone(Node n, Map<Node, Node> map) {
        if (n == null) return null;
        if (map.containsKey(n)) return map.get(n);         // handles cycles
        Node copy = new Node(n.val);
        map.put(n, copy);                                   // register BEFORE recursing
        for (Node nb : n.neighbors) copy.neighbors.add(clone(nb, map));
        return copy;
    }

    /** Surrounded Regions — DFS from borders (reverse thinking). LC 130 */
    public void solve(char[][] b) {
        int R = b.length, C = b[0].length;
        for (int r = 0; r < R; r++) { mark(b, r, 0); mark(b, r, C - 1); }
        for (int c = 0; c < C; c++) { mark(b, 0, c); mark(b, R - 1, c); }
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++)
                b[r][c] = b[r][c] == 'S' ? 'O' : 'X';      // safe -> O, rest captured
    }
    private void mark(char[][] b, int r, int c) {
        if (r < 0 || c < 0 || r >= b.length || c >= b[0].length || b[r][c] != 'O') return;
        b[r][c] = 'S';
        mark(b, r + 1, c); mark(b, r - 1, c); mark(b, r, c + 1); mark(b, r, c - 1);
    }
}
```

**Walkthrough highlights**
- **Directed cycle:** a *gray* neighbour is an ancestor on the current path ⇒ cycle. A *black* neighbour is fully explored (cross/forward edge) ⇒ harmless. Using a single `visited` boolean misses this distinction and gives false positives.
- **Undirected cycle:** any visited neighbour other than the immediate parent closes a cycle (watch out for multi-edges).
- **Bipartite:** an odd cycle ⇔ non-bipartite. Process **every component** (outer loop).
- **Clone Graph:** put the copy into the map *before* recursing, or cycles recurse forever.

### 5. Complexity
DFS: **O(V+E)** time; **O(V)** space (recursion/stack + visited). Grid: **O(R·C)**.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Flood Fill (733) • Island Perimeter (463) • Find the Town Judge (997) |
| 🟡 | Number of Islands (200) • Max Area of Island (695) • Is Graph Bipartite? (785) • Possible Bipartition (886) • Clone Graph (133) • Surrounded Regions (130) • Course Schedule (207) • All Paths From Source to Target (797) |
| 🔴 | Number of Distinct Islands (694) • Making A Large Island (827) • Critical Connections in a Network (1192) • Longest Increasing Path in a Matrix (329, DFS + memo) |

> [!warning] Traps
> Undirected "parent" check with parallel edges • recursion depth • forgetting multiple components • modifying input when not allowed • directed vs undirected cycle detection mix-up • 4- vs 8-directional connectivity.

---

## 7.4 Topological Sort (Kahn's BFS and DFS)

### 0. The Evolutionary Journey: $O(V^2)$ Indegree Scan vs. Kahn's BFS ($O(V + E)$) vs. Postorder DFS
- **Naive Algorithm ($O(V^2)$):** Repeat $V$ times: scan all $V$ vertices to find any unvisited node with 0 remaining prerequisites, emit it, decrement neighbors. Scanning the whole vertex array each step costs $V \cdot V = \Theta(V^2)$ even on sparse DAGs ($V = 10^5 \implies$ TLE).
- **Kahn's Queue Leap ($O(V + E)$):** Precompute `indegree[v]`, seed zero-indegree nodes **once** into an `ArrayDeque` (or `PriorityQueue` for lexicographically smallest order!), and enqueue neighbors immediately when their indegree hits 0. Note: **Kahn's also replaces explicit recursion**, effortlessly tracks minimum **parallel semesters** via level loops, and detects cycles if `count < V` without needing 3 colors!

### 1. Core Concept and Analogy
> 🧥 **Getting dressed:** socks before shoes, shirt before jacket. A topological order lists tasks so that every prerequisite comes **before** the task that needs it. Exists **iff** the graph is a **DAG** (no cycles).

```mermaid
flowchart LR
    A["Algebra"] --> C["Calculus"]
    A --> S["Statistics"]
    C --> M["ML"]
    S --> M
    P["Programming"] --> M
```
One valid order: `Algebra, Programming, Calculus, Statistics, ML`.

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**prerequisites**", "**course schedule**", "**build order / compile order**", "dependencies between tasks / packages", "**alien dictionary**", "**order of characters**", "sequence reconstruction", "**is it possible to finish**", "**minimum time/semesters** to finish (longest path in DAG, layered Kahn)", "parallel courses".

### 3. Java Implementation and Methods
**Kahn's algorithm (BFS):** compute `indegree[]`; start with all nodes of indegree 0; pop, append to order, decrement neighbours' indegree; push new zeros. If `order.size() < n` ⇒ **cycle**.

```mermaid
flowchart TD
    I["compute indegrees"] --> Q["queue all indegree-0 nodes"]
    Q --> P["poll u, add to order"]
    P --> R["for each v: indegree[v]--, if 0 enqueue"]
    R --> C{"queue empty?"}
    C -- no --> P
    C -- yes --> D{"order.size == n?"}
    D -- yes --> OK["valid topological order"]
    D -- no --> BAD["cycle exists"]
```
**DFS approach:** post-order push onto a stack, reverse at the end (three-colour to detect cycles).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class TopoSort {

    /** Course Schedule II — Kahn. LC 210 */
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) g.add(new ArrayList<>());
        int[] indeg = new int[numCourses];
        for (int[] p : prerequisites) {                   // p = {course, prereq}  edge: prereq -> course
            g.get(p[1]).add(p[0]);
            indeg[p[0]]++;
        }
        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < numCourses; i++) if (indeg[i] == 0) q.offer(i);
        int[] order = new int[numCourses];
        int idx = 0;
        while (!q.isEmpty()) {
            int u = q.poll();
            order[idx++] = u;
            for (int v : g.get(u)) if (--indeg[v] == 0) q.offer(v);
        }
        return idx == numCourses ? order : new int[0];     // fewer than n => cycle
    }

    /** DFS-based topological sort (3-colour) */
    public int[] findOrderDFS(int n, int[][] pre) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        for (int[] p : pre) g.get(p[1]).add(p[0]);
        int[] state = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();
        for (int i = 0; i < n; i++)
            if (state[i] == 0 && !dfs(g, i, state, stack)) return new int[0];
        int[] res = new int[n];
        for (int i = 0; i < n; i++) res[i] = stack.pop();  // reverse post-order
        return res;
    }
    private boolean dfs(List<List<Integer>> g, int u, int[] state, Deque<Integer> stack) {
        state[u] = 1;
        for (int v : g.get(u)) {
            if (state[v] == 1) return false;                // cycle
            if (state[v] == 0 && !dfs(g, v, state, stack)) return false;
        }
        state[u] = 2;
        stack.push(u);                                      // after all descendants
        return true;
    }

    /** Alien Dictionary — build graph from adjacent words, then topo sort. LC 269 */
    public String alienOrder(String[] words) {
        Map<Character, Set<Character>> g = new HashMap<>();
        Map<Character, Integer> indeg = new HashMap<>();
        for (String w : words) for (char c : w.toCharArray()) { g.putIfAbsent(c, new HashSet<>()); indeg.putIfAbsent(c, 0); }
        for (int i = 0; i + 1 < words.length; i++) {
            String a = words[i], b = words[i + 1];
            if (a.length() > b.length() && a.startsWith(b)) return "";     // invalid: "abc" before "ab"
            for (int j = 0; j < Math.min(a.length(), b.length()); j++) {
                if (a.charAt(j) != b.charAt(j)) {
                    if (g.get(a.charAt(j)).add(b.charAt(j)))                 // avoid duplicate edges
                        indeg.merge(b.charAt(j), 1, Integer::sum);
                    break;                                                   // only first difference matters
                }
            }
        }
        Queue<Character> q = new ArrayDeque<>();
        for (var e : indeg.entrySet()) if (e.getValue() == 0) q.offer(e.getKey());
        StringBuilder sb = new StringBuilder();
        while (!q.isEmpty()) {
            char u = q.poll(); sb.append(u);
            for (char v : g.get(u)) if (indeg.merge(v, -1, Integer::sum) == 0) q.offer(v);
        }
        return sb.length() == indeg.size() ? sb.toString() : "";
    }

    /** Parallel Courses (min semesters) — layered Kahn = longest path. LC 1136 */
    public int minimumSemesters(int n, int[][] relations) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i <= n; i++) g.add(new ArrayList<>());
        int[] indeg = new int[n + 1];
        for (int[] r : relations) { g.get(r[0]).add(r[1]); indeg[r[1]]++; }
        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 1; i <= n; i++) if (indeg[i] == 0) q.offer(i);
        int semesters = 0, done = 0;
        while (!q.isEmpty()) {
            semesters++;
            for (int sz = q.size(); sz > 0; sz--) {
                int u = q.poll(); done++;
                for (int v : g.get(u)) if (--indeg[v] == 0) q.offer(v);
            }
        }
        return done == n ? semesters : -1;
    }
}
```

**Walkthrough**
- **Edge direction:** `prereq → course`. Getting this backwards reverses the order.
- Kahn detects cycles for free (`order.size() < n`).
- Alien dictionary: only the **first differing character** between adjacent words yields an edge; handle the prefix trap (`"abc"` before `"ab"` is invalid); deduplicate edges to keep indegrees correct.
- **Unique order?** If the queue ever holds >1 node, multiple valid orders exist (Sequence Reconstruction, LC 444).

### 5. Complexity
**O(V+E)** time, **O(V+E)** space.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Course Schedule (207) / II (210) • Find Eventual Safe States (802) • Minimum Height Trees (310, peeling leaves ≈ Kahn) • Parallel Courses (1136) • Sort Items by Groups Respecting Dependencies (1203) |
| 🔴 | Alien Dictionary (269) • Sequence Reconstruction (444) • Longest Increasing Path in a Matrix (329, DAG DP) • Largest Color Value in a Directed Graph (1857) |

> [!warning] Traps
> Edge direction • duplicate edges inflating indegree • isolated nodes must still appear • prefix trap in alien dictionary • returning partial order when a cycle exists.

---

## 7.5 Shortest Paths - Dijkstra and Bellman-Ford

### 0. The Evolutionary Journey: From Unweighted BFS to Negative-Weight Shortest Paths
Each shortest-path algorithm relaxes an assumption that the previous faster algorithm relied upon:

```mermaid
flowchart LR
    DFS["DFS: Finds A path, NOT shortest"] -->|"Bottleneck: Arbitrary depth order"| BFS["BFS: Shortest path for weight = 1 (O(V + E))"]
    BFS -->|"Weights become 0 or 1"| ZO["0-1 BFS (ArrayDeque): O(V + E)"]
    ZO -->|"Arbitrary positive weights w >= 0"| DJ["Dijkstra (Min-Heap): O((V + E) log V)"]
    DJ -->|"Fatal flaw: Greedy finalization breaks with w < 0"| BF["Bellman-Ford / SPFA: O(V * E) handles negative edges + cycle detect"]
    BF -->|"Need ALL pairs i -> j (V <= 400)?"| FW["Floyd-Warshall: O(V^3) DP"]
```

### 0.1 Side-by-Side Comparison Matrix: Single-Source Shortest Path Algorithms
| Algorithm | Weight Constraint | Edge / Queue Mechanic | Time Complexity | Negative Cycle Detect? | Exact Winning Scenario |
|---|---|---|---|---|---|
| **Standard BFS** | All edges weight $= 1$ | FIFO `ArrayDeque` | **$O(V + E)$** | N/A | Grids, Word Ladder, unweighted hop counts |
| **0-1 BFS** | Weights $\in \{0, 1\}$ | `ArrayDeque` (`addFirst(0)`, `addLast(1)`) | **$O(V + E)$** | N/A | Minimum obstacle flips / toll gates (0 cost vs 1 cost) |
| **Dijkstra** | **Non-negative ($w \ge 0$)** | `PriorityQueue` (Min-Heap) | **$O((V + E) \log V)$** | **No** (infinite loop / wrong) | Road maps, network latency, constrained states (non-negative) |
| **DAG Shortest Path** | **Any ($w < 0$ OK), no cycles** | Topological order relaxation | **$O(V + E)$** | Acyclic by def | Project scheduling / Longest path in DAG |
| **Bellman-Ford** | **Any ($w < 0$ allowed)** | $V-1$ passes over Edge List | **$O(V \cdot E)$** | **Yes** (pass $V$ checks) | Negative tolls, **$K$-stops constraint** (LC 787), arbitrage |

```java
// Counter-example proving WHY BFS fails weighted graphs & Dijkstra fails negative edges:
// Graph edges: 0 -> 2 (cost 5), 0 -> 1 (cost 6), 1 -> 2 (cost -4)
// - BFS (unweighted): returns 0 -> 2 (1 hop, ignoring cost 5 vs 2 = WRONG!).
// - Dijkstra (greedy min-heap): pops node 2 with dist = 5 FIRST, locks it final, skips 0 -> 1 -> 2 = 6 + (-4) = 2!
// - Bellman-Ford: relaxes all edges V-1 = 2 times, updating dist[2] from 5 -> 2 on pass 2 (plus pass 3 detects neg cycles).
```

### 1. Core Concept and Analogy
> 🚗 **GPS routing:** always expand the *closest unexplored intersection first*. Once an intersection is the closest remaining, no later route can be shorter (because roads have non-negative length) — so its distance is final.

```mermaid
flowchart LR
    A((A)) -- 4 --> B((B))
    A -- 1 --> C((C))
    C -- 2 --> B
    B -- 5 --> D((D))
    C -- 8 --> D
```
Shortest A→D: `A→C→B→D = 1+2+5 = 8` (not `A→B→D = 9`).

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Signal | Algorithm |
> |---|---|
> | weighted graph, **non-negative** weights, single source | **Dijkstra** |
> | "**network delay time**", "cheapest path", "minimum effort path", "path with minimum maximum edge" (modified Dijkstra) | Dijkstra |
> | weights are **0/1** | 0-1 BFS |
> | **negative edges**, "**at most K edges/stops**", detect negative cycle / arbitrage | **Bellman-Ford** |
> | all-pairs, n ≤ ~400 | Floyd–Warshall (Chapter 8) |
> | DAG weighted shortest/longest | Topological order + relax |
> | unweighted | BFS |

### 3. Java Implementation and Methods
- `PriorityQueue<int[]>` ordered by distance: entries `{dist, node}` (or `{node, dist}`).
- **Lazy deletion:** Java's `PriorityQueue` has no decrease-key (remove is O(n)), so we push a new `{newDist, v}` and *skip stale entries* on poll: `if (d > dist[u]) continue;`.
- Use `long` distances when `weight × edges` can exceed `2³¹`; use `Long.MAX_VALUE / 2` as ∞ to avoid overflow when adding.
- **Memory:** heap can hold up to `E` entries (not V) due to duplicates.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class ShortestPaths {

    /** Dijkstra from src — O((V+E) log V). */
    public long[] dijkstra(List<int[]>[] g, int src) {
        int n = g.length;
        long[] dist = new long[n];
        Arrays.fill(dist, Long.MAX_VALUE);
        dist[src] = 0;
        PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));  // {dist, node}
        pq.offer(new long[]{0, src});
        while (!pq.isEmpty()) {
            long[] top = pq.poll();
            long d = top[0]; int u = (int) top[1];
            if (d > dist[u]) continue;                         // stale entry (lazy deletion)
            for (int[] e : g[u]) {
                int v = e[0]; long nd = d + e[1];
                if (nd < dist[v]) {                            // relax
                    dist[v] = nd;
                    pq.offer(new long[]{nd, v});
                }
            }
        }
        return dist;
    }

    /** Network Delay Time. LC 743 */
    public int networkDelayTime(int[][] times, int n, int k) {
        List<int[]>[] g = new List[n + 1];
        for (int i = 0; i <= n; i++) g[i] = new ArrayList<>();
        for (int[] t : times) g[t[0]].add(new int[]{t[1], t[2]});
        long[] dist = dijkstra(g, k);
        long ans = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == Long.MAX_VALUE) return -1;
            ans = Math.max(ans, dist[i]);
        }
        return (int) ans;
    }

    /** Path With Minimum Effort — Dijkstra on a grid with "max edge" cost. LC 1631 */
    public int minimumEffortPath(int[][] h) {
        int R = h.length, C = h[0].length;
        int[][] eff = new int[R][C];
        for (int[] row : eff) Arrays.fill(row, Integer.MAX_VALUE);
        eff[0][0] = 0;
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));   // {effort, r, c}
        pq.offer(new int[]{0, 0, 0});
        int[][] d = {{1,0},{-1,0},{0,1},{0,-1}};
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            if (cur[0] > eff[cur[1]][cur[2]]) continue;
            if (cur[1] == R - 1 && cur[2] == C - 1) return cur[0];
            for (int[] x : d) {
                int nr = cur[1] + x[0], nc = cur[2] + x[1];
                if (nr < 0 || nc < 0 || nr >= R || nc >= C) continue;
                int ne = Math.max(cur[0], Math.abs(h[nr][nc] - h[cur[1]][cur[2]]));   // path cost = MAX edge
                if (ne < eff[nr][nc]) { eff[nr][nc] = ne; pq.offer(new int[]{ne, nr, nc}); }
            }
        }
        return 0;
    }

    /** Bellman-Ford — handles negative edges, detects negative cycle. O(V·E) */
    public long[] bellmanFord(int n, int[][] edges, int src) {            // edges: {u, v, w}
        long INF = Long.MAX_VALUE / 2;
        long[] dist = new long[n];
        Arrays.fill(dist, INF);
        dist[src] = 0;
        for (int i = 0; i < n - 1; i++) {                                  // V-1 rounds
            boolean changed = false;
            for (int[] e : edges)
                if (dist[e[0]] != INF && dist[e[0]] + e[2] < dist[e[1]]) {
                    dist[e[1]] = dist[e[0]] + e[2]; changed = true;
                }
            if (!changed) break;                                           // early exit
        }
        for (int[] e : edges)                                              // V-th round: any relaxation => negative cycle
            if (dist[e[0]] != INF && dist[e[0]] + e[2] < dist[e[1]])
                throw new IllegalStateException("negative cycle");
        return dist;
    }

    /** Cheapest Flights Within K Stops — Bellman-Ford with layer copy. LC 787 */
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int INF = Integer.MAX_VALUE / 2;
        int[] dist = new int[n];
        Arrays.fill(dist, INF);
        dist[src] = 0;
        for (int i = 0; i <= k; i++) {                                     // at most k+1 edges
            int[] next = dist.clone();                                     // use ONLY last round's values
            for (int[] f : flights)
                if (dist[f[0]] != INF && dist[f[0]] + f[2] < next[f[1]])
                    next[f[1]] = dist[f[0]] + f[2];
            dist = next;
        }
        return dist[dst] >= INF ? -1 : dist[dst];
    }
}
```

**Walkthrough highlights**
- **Why Dijkstra fails with negative edges:** it finalises a node when popped, assuming no later path can be shorter — a negative edge can break that.
- `if (d > dist[u]) continue;` is the heart of lazy deletion; without it you re-expand nodes and degrade toward O(V·E).
- **Min effort path** shows Dijkstra generalises to any *monotone* path cost (here `max` instead of `+`).
- **Cheapest flights:** the **clone per round** prevents using more than one new edge per iteration (otherwise stops constraint breaks). Alternative: Dijkstra with state `(node, stopsUsed)`.

```mermaid
flowchart LR
    subgraph Round0["round 0: dist"]
        a0["A=0"] --- b0["B=∞"] --- c0["C=∞"]
    end
    subgraph Round1["round 1: edges from A"]
        a1["A=0"] --- b1["B=100"] --- c1["C=∞"]
    end
    subgraph Round2["round 2: edges from B"]
        a2["A=0"] --- b2["B=100"] --- c2["C=200"]
    end
    Round0 --> Round1 --> Round2
```

### 5. Complexity
| Algorithm | Time | Space | Negative edges? |
|---|---|---|---|
| BFS | O(V+E) | O(V) | no (unweighted) |
| 0-1 BFS | O(V+E) | O(V) | weights 0/1 |
| **Dijkstra (binary heap)** | **O((V+E) log V)** | O(V+E) | ❌ |
| Dijkstra (array, dense) | O(V²) | O(V) | ❌ |
| **Bellman-Ford** | **O(V·E)** | O(V) | ✅ detects negative cycles |
| SPFA (queue-based BF) | avg ~O(E), worst O(V·E) | O(V) | ✅ |
| DAG relax in topo order | O(V+E) | O(V) | ✅ |

**Optimise:** A* (admissible heuristic) for single target; bidirectional Dijkstra; early exit when popping the target.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Network Delay Time (743) • Path With Minimum Effort (1631) • Cheapest Flights Within K Stops (787) • Path with Maximum Probability (1514) • Swim in Rising Water (778) • Find the City With the Smallest Number of Neighbors (1334, Floyd) |
| 🔴 | Minimum Cost to Make at Least One Valid Path (1368, 0-1 BFS) • Shortest Path Visiting All Nodes (847) • Reachable Nodes in Subdivided Graph (882) • Minimum Cost to Reach Destination in Time (1928) |

> [!warning] Traps & Edge Cases
> - **Negative weights** → Dijkstra is wrong; use Bellman-Ford.
> - `int` overflow in `dist + w` with `Integer.MAX_VALUE` as ∞ → use `long` / `MAX/2`.
> - Missing stale-entry check.
> - Unreachable nodes (return `-1` / `INF`).
> - Directed vs undirected edge insertion.
> - Cheapest Flights: forgetting the per-round clone.
> - Multiple edges between same pair; self loops.

---

## Chapter 7 Self-Test
- [ ] Draw the 3-colour state machine and apply it to cycle detection.
- [ ] Explain why BFS marks visited on **enqueue**.
- [ ] Explain Kahn's algorithm and how it detects cycles.
- [ ] Why can't Dijkstra handle negative edges? Which algorithm do you use instead?
- [ ] Convert "at most K stops" to Bellman-Ford and explain the array clone.

---

# Chapter 8 - Deep Dive - Advanced Graphs

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> [[#8.1 Disjoint Set Union (Union-Find)|Union Find]] (path compression + union by rank) • [[#8.2 Minimum Spanning Tree - Kruskal vs Prim|Minimum Spanning Tree]] (Kruskal & Prim) • SCC (Tarjan & Kosaraju) • Bridges & articulation points (bonus) • Floyd–Warshall • Eulerian paths (Hierholzer)

## 8.1 Disjoint Set Union (Union-Find)

### 0. The Evolutionary Journey: From $O(V + E)$ Connectivity Queries to $O(\alpha(N))$ DSU
Suppose edges arrive dynamically one by one (`union(u, v)`) interleaved with connectivity checks (`connected(u, v)`):

```mermaid
flowchart LR
    GDFS["1. Repeated BFS / DFS per Query: O(V + E) each"] -->|"Bottleneck: Re-traverses entire component on every query"| QF["2. Quick-Find (id[] array): O(1) find, O(N) union"]
    QF -->|"Bottleneck: Rewrites O(N) IDs on merge"| QU["3. Quick-Union (parent tree): Lazy merge"]
    QU -->|"Bottleneck: Skewed chain depth O(N)"| UR["4. Union by Rank/Size: Bounded height O(log N)"]
    UR -->|"Bonus: Flatten lookup paths on read"| DSU["5. Path Compression + Rank DSU: O(alpha(N)) approx O(1) Amortized"]
```

| Implementation | `connected(u,v)` / `find(x)` | `union(u, v)` | Space | Key Bottleneck / Breakthrough |
|---|---|---|---|---|
| **BFS / DFS per Query** | $O(V + E)$ | $O(1)$ (append edge) | $O(V + E)$ | Completely recomputes connectivity graph each time |
| **Quick-Find (`compId[x]`)** | **$O(1)$** | $O(N)$ (scan whole array) | $O(N)$ | Updating component IDs for $N$ unions costs $\Theta(N^2)$ |
| **Quick-Union (naive tree)** | $O(N)$ worst | $O(N)$ worst | $O(N)$ | Trees degenerate into linked lists of depth $N$ |
| **Union by Rank / Size only** | $O(\log N)$ | $O(\log N)$ | $O(N)$ | Smaller tree under larger caps height $\le \log_2 N$ (needed for **Rollback DSU**) |
| **Rank + Path Compression** | **$O(\alpha(N)) \le 4$** | **$O(\alpha(N)) \le 4$** | **$O(N)$** (`int[]`) | Flattens every traversed node directly to root; near-constant time for any $N \le 10^{80}$ |

```java
// Code Evolution: Quick-Find (O(N) per union) -> Path-Compressed Rank DSU (O(alpha(N)) ~ O(1))
// Quick-Find union(u, v): int oldId = id[u], newId = id[v];
//                         for (int i = 0; i < n; i++) if (id[i] == oldId) id[i] = newId; // O(N) scan EVERY merge!
// DSU Path Compression:   return parent[x] == x ? x : (parent[x] = find(parent[x]));     // rewires tree to flat star!
```

### 1. Core Concept and Analogy
> 🤝 **Friend groups at a party:** every group has one *leader*. "Are A and B in the same group?" → compare leaders. "Merge A's group with B's" → make one leader report to the other.

```mermaid
flowchart TB
    subgraph Before["Before union(1, 5)"]
        a1((1)) --> a0((0))
        a2((2)) --> a0
        b5((5)) --> b4((4))
    end
    subgraph After["After union by rank"]
        c1((1)) --> c0((0))
        c2((2)) --> c0
        c4((4)) --> c0
        c5((5)) --> c4
    end
    Before --> After
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**connected components**" that **change over time** (edges added incrementally) → DSU beats DFS
> - "**are X and Y connected?**" repeated queries
> - "**redundant connection**", "valid tree" (n−1 edges & no cycle), "graph valid tree"
> - "**accounts merge**", "similar strings groups", "**friend circles**", "**number of islands II**" (online)
> - "**Kruskal / minimum spanning tree**", "min cost to connect all points"
> - "**equations / equality constraints** (a==b, a!=b)", "satisfiability of equality equations"
> - Offline "**minimum bottleneck path** queries" (sort edges, union as you go)

### 3. Java Implementation and Methods
- Arrays `int[] parent`, `int[] rank` (or `size`) — tiny memory (8 B per element) and cache-friendly.
- **Path compression:** during `find`, repoint nodes directly to the root.
- **Union by rank/size:** attach the shorter/smaller tree under the taller/larger to keep trees shallow.
- Together: amortised **O(α(n))** per op, where α is the inverse Ackermann function (< 5 for any practical n).
- For non-integer keys: map elements to ids with a `HashMap<K,Integer>` first.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

/** Production-grade Union-Find */
class UnionFind {
    private final int[] parent, rank;
    private int components;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;      // each node is its own root
    }

    /** iterative find with path compression (no recursion → no stack overflow) */
    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) {                     // 2nd pass: compress path
            int next = parent[x];
            parent[x] = root;
            x = next;
        }
        return root;
    }

    /** returns true if a merge happened (false => already connected => this edge forms a cycle) */
    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (rank[ra] < rank[rb]) { int t = ra; ra = rb; rb = t; }   // ensure ra has higher rank
        parent[rb] = ra;
        if (rank[ra] == rank[rb]) rank[ra]++;
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int count() { return components; }
}

public class UnionFindProblems {

    /** Redundant Connection — first edge that closes a cycle. LC 684 */
    public int[] findRedundantConnection(int[][] edges) {
        UnionFind uf = new UnionFind(edges.length + 1);
        for (int[] e : edges)
            if (!uf.union(e[0], e[1])) return e;
        return new int[0];
    }

    /** Number of Provinces. LC 547 */
    public int findCircleNum(int[][] isConnected) {
        int n = isConnected.length;
        UnionFind uf = new UnionFind(n);
        for (int i = 0; i < n; i++)
            for (int j = i + 1; j < n; j++)
                if (isConnected[i][j] == 1) uf.union(i, j);
        return uf.count();
    }

    /** Graph Valid Tree — exactly n-1 edges and fully connected. LC 261 */
    public boolean validTree(int n, int[][] edges) {
        if (edges.length != n - 1) return false;
        UnionFind uf = new UnionFind(n);
        for (int[] e : edges) if (!uf.union(e[0], e[1])) return false;
        return true;
    }

    /** Accounts Merge — union emails, then group. LC 721 */
    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        Map<String, Integer> emailToId = new HashMap<>();
        Map<String, String> emailToName = new HashMap<>();
        int id = 0;
        for (List<String> acc : accounts)
            for (int i = 1; i < acc.size(); i++)
                if (emailToId.putIfAbsent(acc.get(i), id) == null) { emailToName.put(acc.get(i), acc.get(0)); id++; }
        UnionFind uf = new UnionFind(id);
        for (List<String> acc : accounts) {
            int first = emailToId.get(acc.get(1));
            for (int i = 2; i < acc.size(); i++) uf.union(first, emailToId.get(acc.get(i)));
        }
        Map<Integer, TreeSet<String>> groups = new HashMap<>();   // TreeSet => sorted emails
        for (String email : emailToId.keySet())
            groups.computeIfAbsent(uf.find(emailToId.get(email)), k -> new TreeSet<>()).add(email);
        List<List<String>> res = new ArrayList<>();
        for (TreeSet<String> emails : groups.values()) {
            List<String> row = new ArrayList<>();
            row.add(emailToName.get(emails.first()));
            row.addAll(emails);
            res.add(row);
        }
        return res;
    }

    /** Satisfiability of Equality Equations — union '==' first, then check '!='. LC 990 */
    public boolean equationsPossible(String[] eq) {
        UnionFind uf = new UnionFind(26);
        for (String e : eq) if (e.charAt(1) == '=') uf.union(e.charAt(0) - 'a', e.charAt(3) - 'a');
        for (String e : eq) if (e.charAt(1) == '!' && uf.connected(e.charAt(0) - 'a', e.charAt(3) - 'a')) return false;
        return true;
    }

    /** Number of Islands II — online DSU on a grid. LC 305 */
    public List<Integer> numIslands2(int m, int n, int[][] positions) {
        UnionFind uf = new UnionFind(m * n);
        boolean[] land = new boolean[m * n];
        int islands = 0;
        List<Integer> res = new ArrayList<>();
        int[][] d = {{1,0},{-1,0},{0,1},{0,-1}};
        for (int[] p : positions) {
            int id = p[0] * n + p[1];
            if (!land[id]) {
                land[id] = true; islands++;
                for (int[] x : d) {
                    int nr = p[0] + x[0], nc = p[1] + x[1], nid = nr * n + nc;
                    if (nr >= 0 && nc >= 0 && nr < m && nc < n && land[nid] && uf.union(id, nid)) islands--;
                }
            }
            res.add(islands);
        }
        return res;
    }
}
```

**Walkthrough highlights**
- `union` returns `boolean`: **false ⇒ cycle detected** — the one-liner behind Redundant Connection and Kruskal.
- Path compression only reshapes trees on `find`; rank is *not* updated by compression (it becomes an upper bound — fine).
- Equality equations: process all `==` first, then verify every `!=` (order matters).

### 5. Complexity
| Op | Naive | Compression only | **Both heuristics** |
|---|---|---|---|
| find/union | O(n) | O(log n) amortised | **O(α(n)) ≈ O(1)** |
| Space | O(n) | O(n) | O(n) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Find if Path Exists in Graph (1971) • Find Center of Star Graph (1791) |
| 🟡 | Number of Provinces (547) • Redundant Connection (684) • Graph Valid Tree (261) • Accounts Merge (721) • Satisfiability of Equality Equations (990) • Most Stones Removed (947) • Evaluate Division (399) |
| 🔴 | Redundant Connection II (685, directed) • Number of Islands II (305) • Swim in Rising Water (778) • Making A Large Island (827) • Optimize Water Distribution (1168) |

> [!warning] Traps
> Forgetting to `find()` before comparing • off-by-one when nodes are 1-indexed • directed graphs need different logic (685) • union by rank without path compression gives O(log n), not O(α(n)) • recursive `find` can overflow the stack on a degenerate chain.

---

## 8.2 Minimum Spanning Tree - Kruskal vs Prim

> [!info] Evolutionary Leap: Choosing Between Edge-Centric Kruskal & Vertex-Centric Prim
> - **Predecessor / Brute Force:** Enumerating spanning trees is exponential ($N^{N-2}$ via Cayley's formula).
> - **Kruskal's Bottleneck on Dense Graphs:** If the graph is complete ($E = \binom{V}{2} \approx V^2$, e.g., connecting $1000$ 2D points), generating and sorting $\approx 5 \times 10^5$ edges takes $O(V^2 \log V)$ time & memory.
> - **Evolution to Dense Prim ($O(V^2)$):** Maintains a `minDist[V]` array without even storing an explicit edge list or heap, dropping space to $O(V)$ and time to $O(V^2)$. Use **Kruskal** for sparse/given edge lists (`int[][] edges`); use **Prim** ($O(E \log V)$ or dense $O(V^2)$) for adjacency graphs/complete metric graphs.

### 1. Core Concept and Analogy
> 🌉 **Connecting islands with the cheapest bridges:** you want every island reachable, using total bridge cost as small as possible, with **no redundant loops**. An MST on V vertices has exactly **V − 1** edges.

```mermaid
flowchart LR
    A((A)) -- 1 --- B((B))
    A -- 4 --- C((C))
    B -- 2 --- C
    B -- 6 --- D((D))
    C -- 3 --- D
    linkStyle 0 stroke:#0a0,stroke-width:3px
    linkStyle 2 stroke:#0a0,stroke-width:3px
    linkStyle 4 stroke:#0a0,stroke-width:3px
```
MST = `A–B (1)`, `B–C (2)`, `C–D (3)` → total **6** (green edges).

**Key properties**
- **Cut property:** the lightest edge crossing *any* cut belongs to some MST.
- **Cycle property:** the heaviest edge on any cycle is not in the MST (if unique).
- If all edge weights are distinct, the MST is **unique**.

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**connect all points/cities/houses with minimum total cost**", "minimum cost to **lay cables / pipes / roads**", "min cost to connect all", "**critical and pseudo-critical edges**", "maximum bottleneck / minimax path" (the MST path minimises the maximum edge), "**cluster into K groups** (stop Kruskal at K components)".
> **Kruskal vs Prim:** sparse graph / edge list given → **Kruskal**; dense graph / adjacency matrix / implicit complete graph → **Prim**.

### 3. Java Implementation and Methods
| | **Kruskal** | **Prim** |
|---|---|---|
| Idea | sort edges, add if it doesn't form a cycle | grow one tree by cheapest crossing edge |
| Data structures | sort + [[#8.1 Disjoint Set Union (Union-Find)\|Union Find]] | `PriorityQueue` (or array for dense) |
| Time | **O(E log E)** | **O(E log V)** heap; **O(V²)** array |
| Best for | sparse, edge list | dense, complete graphs |

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class MST {

    /** Kruskal — returns MST weight or -1 if disconnected */
    public long kruskal(int n, int[][] edges) {                 // edges: {u, v, w}
        int[][] sorted = edges.clone();
        Arrays.sort(sorted, (a, b) -> Integer.compare(a[2], b[2]));
        UnionFind uf = new UnionFind(n);
        long total = 0; int used = 0;
        for (int[] e : sorted) {
            if (uf.union(e[0], e[1])) {                         // joins two different components
                total += e[2];
                if (++used == n - 1) break;                      // early exit
            }
        }
        return used == n - 1 ? total : -1;
    }

    /** Prim with PriorityQueue — O(E log V) */
    public long prim(int n, List<int[]>[] g) {                  // g[u] = {v, w}
        boolean[] inTree = new boolean[n];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));   // {node, edgeWeight}
        pq.offer(new int[]{0, 0});
        long total = 0; int picked = 0;
        while (!pq.isEmpty() && picked < n) {
            int[] cur = pq.poll();
            int u = cur[0];
            if (inTree[u]) continue;                             // stale
            inTree[u] = true; total += cur[1]; picked++;
            for (int[] e : g[u]) if (!inTree[e[0]]) pq.offer(new int[]{e[0], e[1]});
        }
        return picked == n ? total : -1;
    }

    /** Min Cost to Connect All Points (complete graph) — dense Prim O(n²), no heap. LC 1584 */
    public int minCostConnectPoints(int[][] pts) {
        int n = pts.length;
        int[] minDist = new int[n];
        Arrays.fill(minDist, Integer.MAX_VALUE);
        boolean[] used = new boolean[n];
        minDist[0] = 0;
        int total = 0;
        for (int it = 0; it < n; it++) {
            int u = -1;
            for (int v = 0; v < n; v++)
                if (!used[v] && (u == -1 || minDist[v] < minDist[u])) u = v;   // closest outside the tree
            used[u] = true; total += minDist[u];
            for (int v = 0; v < n; v++)
                if (!used[v]) {
                    int d = Math.abs(pts[u][0] - pts[v][0]) + Math.abs(pts[u][1] - pts[v][1]);
                    if (d < minDist[v]) minDist[v] = d;
                }
        }
        return total;
    }

    /** Optimize Water Distribution — virtual node 0 with well costs. LC 1168 */
    public int minCostToSupplyWater(int n, int[] wells, int[][] pipes) {
        List<int[]> edges = new ArrayList<>();
        for (int i = 0; i < n; i++) edges.add(new int[]{0, i + 1, wells[i]});     // well = edge to virtual source
        for (int[] p : pipes) edges.add(p);
        edges.sort((a, b) -> Integer.compare(a[2], b[2]));
        UnionFind uf = new UnionFind(n + 1);
        int cost = 0;
        for (int[] e : edges) if (uf.union(e[0], e[1])) cost += e[2];
        return cost;
    }
}
```

**Walkthrough**
- **Kruskal:** the `union` boolean *is* the cycle test. Stop after `V−1` edges. If fewer were used → graph disconnected.
- **Prim:** `inTree` + stale-entry skip is the lazy-deletion pattern from Dijkstra; the only difference is the key (**edge weight**, not **path distance**).
- **Dense Prim:** for complete graphs with n ≤ ~3000, O(n²) with plain arrays beats building a heap of n² edges.
- **Virtual node trick:** convert "vertex cost" into an edge to a super-source → standard MST.

```mermaid
flowchart LR
    subgraph K["Kruskal: edges sorted globally"]
        k1["1"] --> k2["2"] --> k3["3"] --> k4["4 (skip: cycle)"] --> k5["6 (skip)"]
    end
    subgraph P["Prim: grow from node A"]
        p1["A"] --> p2["A,B"] --> p3["A,B,C"] --> p4["A,B,C,D"]
    end
```

### 5. Complexity
Kruskal **O(E log E)** time, O(V) space (excluding edges); Prim **O(E log V)**; dense Prim **O(V²)**.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Min Cost to Connect All Points (1584) • Connecting Cities With Minimum Cost (1135) • Optimize Water Distribution in a Village (1168) • Path With Minimum Effort (1631, Kruskal alternative) |
| 🔴 | Find Critical and Pseudo-Critical Edges in MST (1489) • Minimize Malware Spread (924) • Checking Existence of Edge Length Limited Paths (1697, offline DSU) |

> [!warning] Traps
> MST applies to **undirected** graphs (directed → Chu-Liu/Edmonds, rare) • disconnected → minimum spanning *forest* • duplicate/negative weights are OK • don't confuse MST with shortest path (a MST doesn't give shortest paths between nodes).

---

## 8.3 Strongly Connected Components - Tarjan and Kosaraju

> [!info] Evolutionary Leap: Two-Pass Transpose (Kosaraju) → Single-Pass Low-Link (Tarjan)
> - **Naive Baseline:** Checking `reach(u, v) && reach(v, u)` per pair costs $O(V(V + E))$ (cubic in dense graphs).
> - **Kosaraju ($O(V+E)$):** Proved mutual reachability equals reverse-postorder DFS + transposed graph $G^T$, **but requires building an inverted adjacency list ($2\times$ edge RAM) and running two full traversals**.
> - **Tarjan ($O(V+E)$ single-pass):** Tracks DFS discovery time `disc[u]` and earliest back-edge ancestor `low[u]` on one active recursion stack, finding SCCs in **one cache-friendly traversal with zero graph transpose** (and directly generalizes to undirected **Bridges & Articulation Points**!).

### 1. Core Concept and Analogy
> 🏙️ **One-way city streets:** an SCC is a neighbourhood where you can drive from *any* intersection to *any other* and back. Collapse every neighbourhood into a single super-node and the map becomes a **DAG**.

```mermaid
flowchart LR
    subgraph SCC1["SCC 1"]
        a((0)) --> b((1)) --> c((2)) --> a
    end
    subgraph SCC2["SCC 2"]
        d((3)) --> e((4)) --> d
    end
    subgraph SCC3["SCC 3"]
        f((5))
    end
    c --> d
    e --> f
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**strongly connected**", "groups where everyone can reach everyone", "**mutually reachable**", "**minimum edges to make graph strongly connected**", "**2-SAT**", "condensation DAG", "**critical connections** (bridges, undirected)", "number of **cycles groups**", "minimum number of source nodes to reach all nodes" (count SCCs with indegree 0).

### 3. Java Implementation and Methods
| | **Tarjan** | **Kosaraju** |
|---|---|---|
| Passes | 1 DFS | 2 DFS (+ transpose graph) |
| Extra state | `disc[]`, `low[]`, stack | finish-order stack, reversed graph |
| Time | O(V+E) | O(V+E) |
| Output order | reverse topological of condensation | topological of condensation (in 2nd pass reversed) |

**Tarjan intuition:** `low[u]` = smallest discovery time reachable from `u`'s DFS subtree using at most one back edge to a node *still on the stack*. If `low[u] == disc[u]`, `u` is the **root** of an SCC → pop the stack until `u`.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class SCC {

    // ---------- Tarjan ----------
    private int timer;
    private int[] disc, low;
    private boolean[] onStack;
    private Deque<Integer> stack;
    private List<List<Integer>> sccs;

    public List<List<Integer>> tarjan(List<List<Integer>> g) {
        int n = g.size();
        disc = new int[n]; low = new int[n];
        Arrays.fill(disc, -1);
        onStack = new boolean[n];
        stack = new ArrayDeque<>();
        sccs = new ArrayList<>();
        timer = 0;
        for (int i = 0; i < n; i++) if (disc[i] == -1) dfs(g, i);
        return sccs;
    }
    private void dfs(List<List<Integer>> g, int u) {
        disc[u] = low[u] = timer++;
        stack.push(u); onStack[u] = true;
        for (int v : g.get(u)) {
            if (disc[v] == -1) {                      // tree edge
                dfs(g, v);
                low[u] = Math.min(low[u], low[v]);
            } else if (onStack[v]) {                   // back edge to a node in the current SCC candidate
                low[u] = Math.min(low[u], disc[v]);
            }                                          // else: cross edge to a finished SCC -> ignore
        }
        if (low[u] == disc[u]) {                       // u is the root of an SCC
            List<Integer> comp = new ArrayList<>();
            int w;
            do { w = stack.pop(); onStack[w] = false; comp.add(w); } while (w != u);
            sccs.add(comp);
        }
    }

    // ---------- Kosaraju ----------
    public List<List<Integer>> kosaraju(List<List<Integer>> g) {
        int n = g.size();
        boolean[] vis = new boolean[n];
        Deque<Integer> order = new ArrayDeque<>();
        for (int i = 0; i < n; i++) if (!vis[i]) fill(g, i, vis, order);     // pass 1: finishing order

        List<List<Integer>> rev = new ArrayList<>();                            // transpose graph
        for (int i = 0; i < n; i++) rev.add(new ArrayList<>());
        for (int u = 0; u < n; u++) for (int v : g.get(u)) rev.get(v).add(u);

        Arrays.fill(vis, false);
        List<List<Integer>> res = new ArrayList<>();
        while (!order.isEmpty()) {                                              // pass 2: in decreasing finish time
            int u = order.pop();
            if (!vis[u]) { List<Integer> comp = new ArrayList<>(); collect(rev, u, vis, comp); res.add(comp); }
        }
        return res;
    }
    private void fill(List<List<Integer>> g, int u, boolean[] vis, Deque<Integer> order) {
        vis[u] = true;
        for (int v : g.get(u)) if (!vis[v]) fill(g, v, vis, order);
        order.push(u);                                                          // push AFTER exploring children
    }
    private void collect(List<List<Integer>> g, int u, boolean[] vis, List<Integer> comp) {
        vis[u] = true; comp.add(u);
        for (int v : g.get(u)) if (!vis[v]) collect(g, v, vis, comp);
    }

    // ---------- Bonus: Bridges (Critical Connections) — Tarjan on undirected graph. LC 1192 ----------
    private int bt;
    public List<List<Integer>> criticalConnections(int n, List<List<Integer>> connections) {
        List<List<Integer>> g = new ArrayList<>();
        for (int i = 0; i < n; i++) g.add(new ArrayList<>());
        for (List<Integer> c : connections) { g.get(c.get(0)).add(c.get(1)); g.get(c.get(1)).add(c.get(0)); }
        int[] d = new int[n], l = new int[n];
        Arrays.fill(d, -1);
        List<List<Integer>> bridges = new ArrayList<>();
        bt = 0;
        bridgeDfs(g, 0, -1, d, l, bridges);
        return bridges;
    }
    private void bridgeDfs(List<List<Integer>> g, int u, int parent, int[] d, int[] l, List<List<Integer>> out) {
        d[u] = l[u] = bt++;
        for (int v : g.get(u)) {
            if (v == parent) continue;
            if (d[v] == -1) {
                bridgeDfs(g, v, u, d, l, out);
                l[u] = Math.min(l[u], l[v]);
                if (l[v] > d[u]) out.add(Arrays.asList(u, v));     // v's subtree cannot reach u or above => bridge
            } else l[u] = Math.min(l[u], d[v]);
        }
    }
}
```

**Why Kosaraju works:** In pass 1, the node with the highest finish time lies in a **source SCC** of the condensation DAG. In the **transposed** graph that SCC becomes a sink — a DFS from it can't escape, so it collects exactly one SCC. Repeat in decreasing finish order.

**Bridge condition:** edge `(u,v)` is a bridge iff `low[v] > disc[u]`. **Articulation point** (non-root): `low[v] >= disc[u]`; root: ≥ 2 DFS children.

```mermaid
flowchart TB
    subgraph T["Tarjan stack evolution"]
        s1["push 0,1,2"] --> s2["low[2]=disc[0]=0 via back edge"] --> s3["low[0]==disc[0] → pop 2,1,0 as SCC"]
    end
```

### 5. Complexity
Both **O(V+E)** time, **O(V)** space. Recursion depth up to V → for V ~ 10⁵ convert to iterative or enlarge the thread stack.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Critical Connections in a Network (1192) • Find the Town Judge (997, warm-up) • Minimum Number of Vertices to Reach All Nodes (1557) |
| 🔴 | Strongly Connected Components (GfG/CSES classics) • Minimum Edges to Make Graph Strongly Connected (condense + degrees) • Course Schedule IV (1462) • Largest Component Size by Common Factor (952, DSU alt) • Satisfiability / 2-SAT problems |

> [!warning] Traps
> Using `visited` instead of `onStack` in Tarjan (merges SCCs wrongly) • undirected graph SCC = connected component (don't overuse Tarjan) • parent-edge skipping with multi-edges in bridge finding • recursion depth.

---

## 8.4 Floyd-Warshall - All-Pairs Shortest Path

> [!info] Evolutionary Comparison: All-Pairs Shortest Path ($V \times$ Dijkstra vs. Floyd-Warshall vs. $V \times$ Bellman-Ford)
> | Approach | Time Complexity | Negative Weights? | Dense vs. Sparse Winner |
> |---|---|---|---|
> | **$V \times$ Dijkstra** | $O(V(V + E)\log V)$ | **No** | Best for **sparse positive graphs** ($V \le 5000, E \approx V$) |
> | **Floyd-Warshall (DP over $k$)** | $O(V^3)$ | **Yes** (detects neg cycles via `dist[i][i] < 0`) | **Winner for dense graphs or $V \le 400$** (tiny constant factor, simple 3 nested loops, contiguous `int[][]`) |
> | **$V \times$ Bellman-Ford** | $O(V^2 E)$ | Yes | Strictly worse than Floyd-Warshall whenever $E \ge V$ ($O(V^2 E) \ge O(V^3)$) |

### 1. Core Concept and Analogy
> ✈️ **Airline hubs:** can the trip `i → j` be shortened by routing through hub `k`? Try every city as a possible layover, one at a time. After considering hubs `0..k`, `dist[i][j]` is the best path using only those hubs as intermediates.

```mermaid
flowchart LR
    I((i)) -- "dist[i][j]" --> J((j))
    I -- "dist[i][k]" --> K((k))
    K -- "dist[k][j]" --> J
```
`dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])`

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**shortest path between ALL pairs**", "**n ≤ 400**" (cubic OK), "city with smallest number of reachable neighbours within threshold", "**transitive closure**" (can i reach j?), "detect negative cycle (`dist[i][i] < 0`)", "currency arbitrage", "evaluate division with many queries".

### 3-4. Java Implementation and Code
- **The loop order is `k` outermost** (intermediate vertex) — a classic bug source.
- In-place update is safe (uses row/col `k`, which don't change during iteration `k` if no negative cycles).
- Use `INF = Integer.MAX_VALUE / 2` (or `long`) so `INF + INF` doesn't overflow.
- To reconstruct paths store `next[i][j]`.

```java
import java.util.*;

public class FloydWarshall {
    static final int INF = Integer.MAX_VALUE / 2;

    public int[][] allPairs(int n, int[][] edges, boolean directed) {
        int[][] dist = new int[n][n];
        for (int[] row : dist) Arrays.fill(row, INF);
        for (int i = 0; i < n; i++) dist[i][i] = 0;
        for (int[] e : edges) {
            dist[e[0]][e[1]] = Math.min(dist[e[0]][e[1]], e[2]);    // keep the lightest parallel edge
            if (!directed) dist[e[1]][e[0]] = Math.min(dist[e[1]][e[0]], e[2]);
        }
        for (int k = 0; k < n; k++)                                  // intermediate vertex OUTERMOST
            for (int i = 0; i < n; i++) {
                if (dist[i][k] == INF) continue;                     // pruning
                for (int j = 0; j < n; j++)
                    if (dist[i][k] + dist[k][j] < dist[i][j])
                        dist[i][j] = dist[i][k] + dist[k][j];
            }
        return dist;                                                 // dist[i][i] < 0  <=> negative cycle through i
    }

    /** Find the City With the Smallest Number of Neighbors at a Threshold Distance. LC 1334 */
    public int findTheCity(int n, int[][] edges, int threshold) {
        int[][] d = allPairs(n, edges, false);
        int best = -1, bestCnt = Integer.MAX_VALUE;
        for (int i = 0; i < n; i++) {
            int cnt = 0;
            for (int j = 0; j < n; j++) if (i != j && d[i][j] <= threshold) cnt++;
            if (cnt <= bestCnt) { bestCnt = cnt; best = i; }          // ties -> greater index
        }
        return best;
    }

    /** Transitive closure (Warshall): boolean reachability */
    public boolean[][] closure(int n, int[][] edges) {
        boolean[][] r = new boolean[n][n];
        for (int i = 0; i < n; i++) r[i][i] = true;
        for (int[] e : edges) r[e[0]][e[1]] = true;
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++)
                if (r[i][k]) for (int j = 0; j < n; j++) r[i][j] |= r[k][j];
        return r;
    }
}
```

### 5. Complexity
Time **O(V³)**, Space **O(V²)**. When graph is sparse and non-negative: **V × Dijkstra = O(V·E log V)** is faster. With negative edges and sparse: **Johnson's algorithm** (Bellman-Ford reweighting + V Dijkstras).

### 6. Problem Bank
🟡 Find the City With the Smallest Number of Neighbors (1334) • 🟡 Course Schedule IV (1462) • 🟡 Evaluate Division (399) • 🔴 Network Delay Time (743, FW alternative) • 🔴 Minimum Cost to Convert String I/II (2976/2977) • 🔴 Shortest Path Visiting All Nodes (847)

> [!warning] Traps
> Loop-order error • `INF + INF` overflow • parallel edges (keep the min) • negative cycles invalidate everything • tie-breaking rule in the problem statement.

---

## 8.5 Eulerian Paths and Circuits

### 0. The Evolutionary Journey: Naive Backtracking DFS ($O(E^2)$ / Stuck Bridges) → Hierholzer ($O(E)$ Postorder)
- **Why Naive Greedy DFS Fails (`JFK -> KUL`, `JFK -> NRT -> JFK`):** If DFS visits lexicographically smallest `"JFK" -> "KUL"` first, `"KUL"` is a dead end before traversing the `"JFK <-> NRT"` cycle — leaving unused tickets! Checking whether removing an edge disconnects remaining edges (**Fleury's Algorithm**) takes $O(E \cdot (V+E)) = O(E^2)$ bridge checks.
- **Hierholzer's Breakthrough ($O(E)$):** Keep walking unused edges blindly. Whenever a vertex hits a dead end, it **must** be the final suffix remaining after all cycles from earlier vertices finish — so prepend it in **postorder (`route.addFirst(u)`)**, automatically splicing intermediate cycles cleanly in one pass!

### 1. Core Concept and Analogy
> 🚶 **The mailman who walks every street exactly once:** an *Eulerian path* uses every **edge** exactly once (contrast: *Hamiltonian* path visits every **vertex** once — NP-hard).

| Graph | Eulerian **circuit** (start = end) | Eulerian **path** |
|---|---|---|
| Undirected | all degrees even, connected edges | exactly 0 or 2 odd-degree vertices |
| Directed | in = out for every vertex | one vertex with out−in = 1 (start), one with in−out = 1 (end), others balanced |

```mermaid
flowchart LR
    A((A)) --> B((B))
    B --> C((C))
    C --> A
    C --> D((D))
    D --> B
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**use every edge/ticket/domino/road exactly once**", "**reconstruct itinerary**", "**valid arrangement of pairs**", "**cracking the safe** (de Bruijn sequence)", "mail route / snow plough".

### 3-4. Hierholzer's Algorithm
Idea: DFS, **consume edges** as you go, and add a vertex to the answer **when stuck (post-order)**; reverse at the end.

```java
import java.util.*;

public class Eulerian {

    /** Reconstruct Itinerary — lexicographically smallest Eulerian path. LC 332 */
    public List<String> findItinerary(List<List<String>> tickets) {
        Map<String, PriorityQueue<String>> g = new HashMap<>();
        for (List<String> t : tickets)
            g.computeIfAbsent(t.get(0), k -> new PriorityQueue<>()).add(t.get(1));   // PQ => smallest first
        LinkedList<String> route = new LinkedList<>();
        dfs("JFK", g, route);
        return route;
    }
    private void dfs(String u, Map<String, PriorityQueue<String>> g, LinkedList<String> route) {
        PriorityQueue<String> pq = g.get(u);
        while (pq != null && !pq.isEmpty()) dfs(pq.poll(), g, route);   // consume edge, then recurse
        route.addFirst(u);                                              // post-order, built reversed
    }

    /** Valid Arrangement of Pairs — directed Euler path, iterative Hierholzer. LC 2097 */
    public int[][] validArrangement(int[][] pairs) {
        Map<Integer, Deque<Integer>> adj = new HashMap<>();
        Map<Integer, Integer> deg = new HashMap<>();                    // out - in
        for (int[] p : pairs) {
            adj.computeIfAbsent(p[0], k -> new ArrayDeque<>()).push(p[1]);
            deg.merge(p[0], 1, Integer::sum);
            deg.merge(p[1], -1, Integer::sum);
        }
        int start = pairs[0][0];
        for (var e : deg.entrySet()) if (e.getValue() == 1) { start = e.getKey(); break; }   // path start
        Deque<Integer> stack = new ArrayDeque<>();
        List<Integer> path = new ArrayList<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int u = stack.peek();
            Deque<Integer> nb = adj.get(u);
            if (nb != null && !nb.isEmpty()) stack.push(nb.pop());      // walk along an unused edge
            else path.add(stack.pop());                                  // stuck: finalise vertex
        }
        Collections.reverse(path);
        int[][] res = new int[path.size() - 1][2];
        for (int i = 0; i + 1 < path.size(); i++) res[i] = new int[]{path.get(i), path.get(i + 1)};
        return res;
    }
}
```
**Why post-order?** A vertex gets finalised only after *all* its outgoing edges are used and every detour from it is completed, which stitches sub-cycles into the main path correctly.

### 5. Complexity
**O(E)** time (plus `log` for the lexicographic PQ), **O(V+E)** space.

### 6. Problem Bank
🔴 Reconstruct Itinerary (332) • 🔴 Valid Arrangement of Pairs (2097) • 🔴 Cracking the Safe (753) • 🟡 Find if Path Exists (warm-up for graph structure)

> [!warning] Traps
> Verify degree conditions first • pick the correct start vertex • the path is produced **reversed** • multiple tickets between the same airports (use a multiset/PQ with duplicates).

---

## Chapter 8 Self-Test
- [ ] Implement DSU with path compression + union by rank from memory.
- [ ] Explain cut and cycle properties and why Kruskal is correct.
- [ ] When do you choose Prim over Kruskal?
- [ ] Explain Tarjan's `low-link` and the bridge condition `low[v] > disc[u]`.
- [ ] Why is Floyd–Warshall's `k` loop outermost?

---

# Chapter 9 - Backtracking and Combinatorics

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> The **choose → explore → un-choose** template • Subsets, Permutations, Combinations (with duplicates) • Pruning & memoization • N-Queens, Sudoku, Word Break II

## 9.1 The Backtracking Template

### 0. The Evolutionary Journey: From Brute Force Enumeration to Pruned Search & DP
```mermaid
flowchart LR
    NL["Fixed Nested Loops: Hardcodes depth K"] -->|"Bottleneck: Depth varies dynamically (subsets/N-Queens)"| BF["Naive Recursion: Generates full leaves, filters at end"]
    BF -->|"Bottleneck: Wastes time exploring dead prefixes (col conflict at row 2)"| BT["Backtracking: Prunes invalid partial branches at step k"]
    BT -->|"Overlapping identical (idx, remainingState)?"| BTM["Backtracking + Memoization / Bitmask DP"]
```

| Strategy | When Invalid State Is Pruned | Explores Duplicate Substates? | Classic Use Case |
|---|---|---|---|
| **Naive Enumeration** | Only at leaf (`depth == N`) | Yes | Small $N \le 8$ without pruning constraints |
| **Backtracking (`choose -> explore -> unchoose`)** | **Immediately at constraint violation** | Yes (assumes tree paths differ) | Permutations, N-Queens, Sudoku, Combinations |
| **Backtracking + Memo / Bitmask DP** | Immediately + cached on `(idx, state)` | **No** (caches overlapping states) | Word Break II ($O(N^2)$ substrings), Partition $K$ Equal Subsets |

### 1. Core Concept and Analogy
> 🧩 **Solving a maze with chalk:** at each junction pick a path, mark it, explore; if you hit a dead end, erase the mark and try the next option. Backtracking = **DFS over the decision tree** of a problem, abandoning (pruning) partial solutions that cannot succeed.

```mermaid
flowchart TB
    R["[]"] --> A["[1]"]
    R --> B["[2]"]
    R --> C["[3]"]
    A --> A2["[1,2]"]
    A --> A3["[1,3]"]
    B --> B3["[2,3]"]
    A2 --> A23["[1,2,3]"]
    style R fill:#eef
```
(Subsets of `{1,2,3}` — every node is a valid answer.)

**Three questions to define any backtracking solution**
| Question | Subsets | Permutations | N-Queens |
|---|---|---|---|
| **Choices** at each step | elements after the last chosen | any unused element | any column in this row |
| **Constraints** (what's illegal) | none (dedupe duplicates) | already used | same column / diagonal attacked |
| **Goal** (when to record) | every node | length == n | all rows filled |

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**return all** possible / all subsets / all permutations / all combinations / all valid parentheses"
> - "**generate every** arrangement/partition/path"
> - "**n ≤ ~10–20**" (exponential acceptable)
> - "**place N things such that constraints hold**" (N-Queens, Sudoku, word search)
> - "**partition string into palindromes / words**"
> - "**find any one solution** if exists" (can early-exit)
> - If only *count* or *optimal value* is asked and subproblems overlap → try [[#10.1 DP Foundations - Overlapping Subproblems, Optimal Substructure|Dynamic Programming]] instead.

### 3. Java Implementation and Methods
- Use a **mutable path** (`List<Integer>` / `StringBuilder` / array) and **undo** after recursion — avoids copying at every step. Copy only when recording: `new ArrayList<>(path)`.
- `StringBuilder.setLength(len)` / `deleteCharAt(last)` for un-choosing in string problems.
- `boolean[] used` for permutations; `Set<Integer>` or bit masks for N-Queens columns/diagonals.
- Sort first + `if (i > start && a[i] == a[i-1]) continue;` to skip duplicates.
- **Stack depth** is the decision depth (≤ n) → safe for small n.

**Universal template**
```java
void backtrack(State state, List<Result> out) {
    if (isGoal(state)) { out.add(copy(state)); return; }       // 1. goal
    for (Choice c : choices(state)) {                           // 2. iterate choices
        if (!isValid(state, c)) continue;                       // 3. prune
        apply(state, c);                                        // 4. choose
        backtrack(state, out);                                  // 5. explore
        undo(state, c);                                         // 6. un-choose
    }
}
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class BacktrackingPatterns {

    /** Subsets. LC 78 — record at every node */
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        dfsSubsets(nums, 0, new ArrayList<>(), res);
        return res;
    }
    private void dfsSubsets(int[] a, int start, List<Integer> path, List<List<Integer>> res) {
        res.add(new ArrayList<>(path));                        // every partial path is a subset
        for (int i = start; i < a.length; i++) {
            path.add(a[i]);                                     // choose
            dfsSubsets(a, i + 1, path, res);                    // explore (only later elements => no reordering dupes)
            path.remove(path.size() - 1);                       // un-choose
        }
    }

    /** Subsets II (duplicates). LC 90 — sort + skip same value at the same depth */
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> res = new ArrayList<>();
        dfsDup(nums, 0, new ArrayList<>(), res);
        return res;
    }
    private void dfsDup(int[] a, int start, List<Integer> path, List<List<Integer>> res) {
        res.add(new ArrayList<>(path));
        for (int i = start; i < a.length; i++) {
            if (i > start && a[i] == a[i - 1]) continue;       // same value already tried at this level
            path.add(a[i]);
            dfsDup(a, i + 1, path, res);
            path.remove(path.size() - 1);
        }
    }

    /** Permutations. LC 46 — used[] flags */
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        dfsPerm(nums, new boolean[nums.length], new ArrayList<>(), res);
        return res;
    }
    private void dfsPerm(int[] a, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == a.length) { res.add(new ArrayList<>(path)); return; }
        for (int i = 0; i < a.length; i++) {
            if (used[i]) continue;
            used[i] = true; path.add(a[i]);
            dfsPerm(a, used, path, res);
            path.remove(path.size() - 1); used[i] = false;
        }
    }

    /** Permutations II (duplicates). LC 47 — skip if previous equal element is not used in the current path */
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> res = new ArrayList<>();
        dfsPermU(nums, new boolean[nums.length], new ArrayList<>(), res);
        return res;
    }
    private void dfsPermU(int[] a, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == a.length) { res.add(new ArrayList<>(path)); return; }
        for (int i = 0; i < a.length; i++) {
            if (used[i]) continue;
            if (i > 0 && a[i] == a[i - 1] && !used[i - 1]) continue;   // enforce left-to-right usage of equal values
            used[i] = true; path.add(a[i]);
            dfsPermU(a, used, path, res);
            path.remove(path.size() - 1); used[i] = false;
        }
    }

    /** Combinations C(n,k). LC 77 — with pruning on remaining elements */
    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> res = new ArrayList<>();
        dfsComb(n, k, 1, new ArrayList<>(), res);
        return res;
    }
    private void dfsComb(int n, int k, int start, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == k) { res.add(new ArrayList<>(path)); return; }
        int need = k - path.size();
        for (int i = start; i <= n - need + 1; i++) {          // PRUNE: not enough numbers left otherwise
            path.add(i);
            dfsComb(n, k, i + 1, path, res);
            path.remove(path.size() - 1);
        }
    }

    /** Combination Sum (unlimited reuse). LC 39 */
    public List<List<Integer>> combinationSum(int[] cand, int target) {
        Arrays.sort(cand);
        List<List<Integer>> res = new ArrayList<>();
        dfsSum(cand, target, 0, new ArrayList<>(), res);
        return res;
    }
    private void dfsSum(int[] c, int remain, int start, List<Integer> path, List<List<Integer>> res) {
        if (remain == 0) { res.add(new ArrayList<>(path)); return; }
        for (int i = start; i < c.length; i++) {
            if (c[i] > remain) break;                           // sorted => prune the rest
            path.add(c[i]);
            dfsSum(c, remain - c[i], i, path, res);             // pass i (not i+1): reuse allowed
            path.remove(path.size() - 1);
        }
    }

    /** Combination Sum II (each used once, duplicates in input). LC 40 */
    public List<List<Integer>> combinationSum2(int[] c, int target) {
        Arrays.sort(c);
        List<List<Integer>> res = new ArrayList<>();
        dfsSum2(c, target, 0, new ArrayList<>(), res);
        return res;
    }
    private void dfsSum2(int[] c, int remain, int start, List<Integer> path, List<List<Integer>> res) {
        if (remain == 0) { res.add(new ArrayList<>(path)); return; }
        for (int i = start; i < c.length; i++) {
            if (c[i] > remain) break;
            if (i > start && c[i] == c[i - 1]) continue;
            path.add(c[i]);
            dfsSum2(c, remain - c[i], i + 1, path, res);
            path.remove(path.size() - 1);
        }
    }

    /** Generate Parentheses. LC 22 — constraints encoded as counts */
    public List<String> generateParenthesis(int n) {
        List<String> res = new ArrayList<>();
        gen(n, 0, 0, new StringBuilder(), res);
        return res;
    }
    private void gen(int n, int open, int close, StringBuilder sb, List<String> res) {
        if (sb.length() == 2 * n) { res.add(sb.toString()); return; }
        if (open < n) { sb.append('('); gen(n, open + 1, close, sb, res); sb.setLength(sb.length() - 1); }
        if (close < open) { sb.append(')'); gen(n, open, close + 1, sb, res); sb.setLength(sb.length() - 1); }
    }

    /** Palindrome Partitioning. LC 131 */
    public List<List<String>> partition(String s) {
        List<List<String>> res = new ArrayList<>();
        dfsPal(s, 0, new ArrayList<>(), res);
        return res;
    }
    private void dfsPal(String s, int start, List<String> path, List<List<String>> res) {
        if (start == s.length()) { res.add(new ArrayList<>(path)); return; }
        for (int end = start; end < s.length(); end++) {
            if (!isPal(s, start, end)) continue;                // prune non-palindromes
            path.add(s.substring(start, end + 1));
            dfsPal(s, end + 1, path, res);
            path.remove(path.size() - 1);
        }
    }
    private boolean isPal(String s, int l, int r) {
        while (l < r) if (s.charAt(l++) != s.charAt(r--)) return false;
        return true;
    }

    /** Word Search (single word). LC 79 */
    public boolean exist(char[][] b, String word) {
        for (int r = 0; r < b.length; r++)
            for (int c = 0; c < b[0].length; c++)
                if (dfsWord(b, word, 0, r, c)) return true;
        return false;
    }
    private boolean dfsWord(char[][] b, String w, int i, int r, int c) {
        if (i == w.length()) return true;
        if (r < 0 || c < 0 || r >= b.length || c >= b[0].length || b[r][c] != w.charAt(i)) return false;
        char tmp = b[r][c];
        b[r][c] = '#';                                          // choose (mark visited)
        boolean found = dfsWord(b, w, i + 1, r + 1, c) || dfsWord(b, w, i + 1, r - 1, c)
                     || dfsWord(b, w, i + 1, r, c + 1) || dfsWord(b, w, i + 1, r, c - 1);
        b[r][c] = tmp;                                          // un-choose
        return found;
    }
}
```

**Walkthrough highlights**
- **Subsets vs Permutations:** subsets use a `start` index (order irrelevant → only move forward); permutations scan all indices with `used[]` (order matters).
- **Duplicate skipping:** `i > start && a[i] == a[i-1]` means "same value already chosen at **this depth**". For permutations, `!used[i-1]` enforces a canonical order among equal values.
- **Pruning by bounds:** `n - need + 1` in combinations; `c[i] > remain → break` in combination sum.
- **Constraint-driven generation:** parentheses are generated directly as valid strings (never create invalid ones) rather than generate-and-filter.

```mermaid
flowchart TB
    S["(( ... )"] --> O{"open < n ?"}
    O -- yes --> A["append '('"]
    S --> C{"close < open ?"}
    C -- yes --> B["append ')'"]
```

### 5. Complexity
| Problem | Count of results | Time | Space |
|---|---|---|---|
| Subsets | 2ⁿ | O(n·2ⁿ) | O(n) recursion |
| Permutations | n! | O(n·n!) | O(n) |
| Combinations C(n,k) | C(n,k) | O(k·C(n,k)) | O(k) |
| Generate Parentheses | Catalan(n) ≈ 4ⁿ/(n^1.5) | O(4ⁿ/√n) | O(n) |
| Word Search | — | O(R·C·3^L) | O(L) |

**Optimise:** sort + prune • bitmasks for visited/columns • memoize overlapping subproblems (next section).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Subsets (78) • Letter Case Permutation (784) • Binary Watch (401) |
| 🟡 | Permutations (46) / II (47) • Combinations (77) • Combination Sum (39) / II (40) • Subsets II (90) • Generate Parentheses (22) • Palindrome Partitioning (131) • Letter Combinations of a Phone Number (17) • Word Search (79) • Restore IP Addresses (93) |
| 🔴 | N-Queens (51) • Sudoku Solver (37) • Word Break II (140) • Expression Add Operators (282) • Partition to K Equal Sum Subsets (698) • Remove Invalid Parentheses (301) |

> [!warning] Traps & Edge Cases
> - Adding `path` instead of `new ArrayList<>(path)` → all results alias one list.
> - Forgetting to undo state (`used[i] = false`, board restore).
> - Duplicate-handling off-by-one: `i > start` vs `i > 0`.
> - Not sorting before duplicate skipping.
> - `i` vs `i + 1` in recursion (reuse vs no reuse).
> - Empty input should still return `[[]]` for subsets.
> - Stack depth for large strings.

---

## 9.2 State-Space Pruning and Memoization - N-Queens, Sudoku, Word Break II

### 0. The Evolutionary Journey: Pruning Exponential Search & Caching Overlapping Suffixes
| Problem | Unpruned / Uncached Bottleneck | Evolutionary Optimization | Practical Speedup |
|---|---|---|---|
| **N-Queens** | Place all $N$ queens freely, validate board at leaf ($O(N^N \cdot N^2)$) | Row-by-row placement + $O(1)$ `cols/d1/d2` boolean arrays (or 3 bitmasks!) | Cuts $N=10$ from $10^{10}$ states down to $\sim 3.5 \times 10^4$ branches |
| **Sudoku** | Fixed row-major scan tries cells with 9 options first | **MRV Heuristic:** pick empty cell with *fewest* valid candidates + 9-bit masks | Collapses deep constraint branching near-instantly |
| **Word Break II** | Pure backtracking on `"aaaa...a"` re-explores suffix `s[idx..]` for every prefix split ($O(2^N)$) | Cache `memo.put(startIdx, resultList)` (**Backtracking + Memoization / Top-Down DP**) | Eliminates duplicate suffix subtrees across identical indices |

```java
// Why Word Break II (LC 140) needs Memoization on `start`:
// Input s = "aaaa...a", dict = {"a", "aa", "aaa"}: reaching index 5 via "a|aa|aa" or "aa|a|aa" or "aaa|aa"
// arrives at the IDENTICAL remaining problem s[5..N]! Caching `memo[5]` collapses redundant recursion trees.
```

### 1. Core Concept and Analogy
> 🧭 **A chess coach who says "stop!" early:** the earlier you reject a doomed branch, the more of the exponential tree you skip. **Memoization** adds a notebook: if you've solved "what can the suffix starting at index 5 become?" before, reuse it.

```mermaid
flowchart LR
    A["Raw search tree: huge"] --> B["Constraint pruning (valid only)"] --> C["Bound pruning (can't beat best)"] --> D["Memoization (remember suffix answers)"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**place N** pieces / digits so that **no two conflict**" → backtracking with O(1) conflict tests (column/diagonal sets, row/col/box masks)
> - "**fill the grid** following rules (Sudoku)" → choose the **most constrained** cell first (MRV heuristic)
> - "**break a string into dictionary words — return all**" → backtracking + **memo on start index** (`Map<Integer, List<String>>`)
> - Same recursive state `(index, remainingSomething)` appearing repeatedly ⇒ add memo ⇒ it's really DP.

### 3. Java Implementation and Methods
- **N-Queens conflicts in O(1):** `cols[c]`, `diag1[r + c]` (↗ diagonals share `r + c`), `diag2[r - c + n - 1]` (↘ share `r − c`). Or use **bitmasks** (`int cols, d1, d2`) with `Integer.numberOfTrailingZeros` — the fastest approach.
- **Sudoku:** `rows[9][10]`, `cols[9][10]`, `boxes[9][10]` booleans (box index = `(r/3)*3 + c/3`), or 9-bit masks.
- **Memo key:** index (or index + extra state). Use `HashMap<Integer, List<String>>` or `List<String>[]`.
- Mark "impossible" results in memo (empty list) to avoid recomputation.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class AdvancedBacktracking {

    /** N-Queens — LC 51. Row-by-row placement with O(1) conflict checks. */
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> res = new ArrayList<>();
        int[] queenCol = new int[n];                         // queenCol[r] = column of queen in row r
        dfsQ(0, n, new boolean[n], new boolean[2 * n - 1], new boolean[2 * n - 1], queenCol, res);
        return res;
    }
    private void dfsQ(int r, int n, boolean[] cols, boolean[] d1, boolean[] d2, int[] qc, List<List<String>> res) {
        if (r == n) { res.add(render(qc, n)); return; }
        for (int c = 0; c < n; c++) {
            int a = r + c, b = r - c + n - 1;
            if (cols[c] || d1[a] || d2[b]) continue;         // attacked => prune
            cols[c] = d1[a] = d2[b] = true; qc[r] = c;       // choose
            dfsQ(r + 1, n, cols, d1, d2, qc, res);           // explore
            cols[c] = d1[a] = d2[b] = false;                 // un-choose
        }
    }
    private List<String> render(int[] qc, int n) {
        List<String> board = new ArrayList<>();
        for (int r = 0; r < n; r++) {
            char[] row = new char[n]; Arrays.fill(row, '.'); row[qc[r]] = 'Q';
            board.add(new String(row));
        }
        return board;
    }

    /** N-Queens II (count only) — bitmask version, very fast. LC 52 */
    public int totalNQueens(int n) { return countBits(n, 0, 0, 0, 0); }
    private int countBits(int n, int row, int cols, int d1, int d2) {
        if (row == n) return 1;
        int count = 0;
        int avail = ((1 << n) - 1) & ~(cols | d1 | d2);          // free columns in this row
        while (avail != 0) {
            int bit = avail & -avail;                             // lowest free column
            avail &= avail - 1;
            count += countBits(n, row + 1, cols | bit, (d1 | bit) << 1, (d2 | bit) >> 1);
        }
        return count;
    }

    /** Sudoku Solver — LC 37. Bitmasks + choose the cell with fewest candidates (MRV). */
    private int[] rowMask = new int[9], colMask = new int[9], boxMask = new int[9];
    public void solveSudoku(char[][] b) {
        for (int r = 0; r < 9; r++)
            for (int c = 0; c < 9; c++)
                if (b[r][c] != '.') set(r, c, b[r][c] - '1', true);
        solve(b);
    }
    private void set(int r, int c, int d, boolean on) {
        int bit = 1 << d;
        if (on) { rowMask[r] |= bit; colMask[c] |= bit; boxMask[(r / 3) * 3 + c / 3] |= bit; }
        else    { rowMask[r] &= ~bit; colMask[c] &= ~bit; boxMask[(r / 3) * 3 + c / 3] &= ~bit; }
    }
    private boolean solve(char[][] b) {
        int br = -1, bc = -1, bestCnt = 10, bestMask = 0;
        for (int r = 0; r < 9; r++)
            for (int c = 0; c < 9; c++) {
                if (b[r][c] != '.') continue;
                int mask = ~(rowMask[r] | colMask[c] | boxMask[(r / 3) * 3 + c / 3]) & 0x1FF;
                int cnt = Integer.bitCount(mask);
                if (cnt == 0) return false;                       // dead end: prune immediately
                if (cnt < bestCnt) { bestCnt = cnt; br = r; bc = c; bestMask = mask; }
            }
        if (br == -1) return true;                                // no empty cell: solved
        while (bestMask != 0) {
            int bit = bestMask & -bestMask; bestMask &= bestMask - 1;
            int d = Integer.numberOfTrailingZeros(bit);
            b[br][bc] = (char) ('1' + d); set(br, bc, d, true);   // choose
            if (solve(b)) return true;                            // explore
            set(br, bc, d, false); b[br][bc] = '.';               // un-choose
        }
        return false;
    }

    /** Word Break II — backtracking + memoization on start index. LC 140 */
    public List<String> wordBreak(String s, List<String> wordDict) {
        return breakFrom(s, 0, new HashSet<>(wordDict), new HashMap<>());
    }
    private List<String> breakFrom(String s, int start, Set<String> dict, Map<Integer, List<String>> memo) {
        if (memo.containsKey(start)) return memo.get(start);
        List<String> res = new ArrayList<>();
        if (start == s.length()) { res.add(""); return res; }     // one way to break the empty suffix
        for (int end = start + 1; end <= s.length(); end++) {
            String word = s.substring(start, end);
            if (!dict.contains(word)) continue;                   // prune
            for (String rest : breakFrom(s, end, dict, memo))
                res.add(rest.isEmpty() ? word : word + " " + rest);
        }
        memo.put(start, res);                                      // cache (even if empty!)
        return res;
    }

    /** Partition to K Equal Sum Subsets — bucket filling with pruning. LC 698 */
    public boolean canPartitionKSubsets(int[] nums, int k) {
        int sum = 0; for (int x : nums) sum += x;
        if (sum % k != 0) return false;
        Arrays.sort(nums);
        int target = sum / k;
        if (nums[nums.length - 1] > target) return false;
        return fill(nums, nums.length - 1, new int[k], target);   // place largest first (fail fast)
    }
    private boolean fill(int[] a, int i, int[] buckets, int target) {
        if (i < 0) return true;
        Set<Integer> triedSums = new HashSet<>();                  // skip symmetric buckets with equal fill
        for (int b = 0; b < buckets.length; b++) {
            if (buckets[b] + a[i] > target || !triedSums.add(buckets[b])) continue;
            buckets[b] += a[i];
            if (fill(a, i - 1, buckets, target)) return true;
            buckets[b] -= a[i];
        }
        return false;
    }
}
```

**Walkthrough highlights**
- **N-Queens diagonals:** all cells on a `↗` diagonal share `r + c`; on a `↘` diagonal share `r − c` (shifted by `n−1` to be non-negative). Check = O(1) instead of O(n).
- **Bitmask N-Queens:** `d1` shifts left, `d2` shifts right each row — diagonals "move" one column per row.
- **Sudoku MRV:** picking the most constrained cell often cuts the branching factor to 1–2, turning an exponential search into milliseconds.
- **Word Break II memo:** caching *results per suffix* transforms exponential recomputation into polynomial (output size can still be exponential — e.g., `"aaaa…"` with dict `{a, aa, aaa…}`).
- **K-subsets pruning:** place large numbers first; skip buckets with identical current sums (symmetry breaking).

```mermaid
flowchart TB
    subgraph NQ["4-Queens search tree (pruned)"]
        r0["row0: col1"] --> r1["row1: col3"] --> r2["row2: col0"] --> r3["row3: col2 ✔"]
        r0 --> x1["row1: col0,1,2 ✗ attacked"]
    end
```

### 5. Complexity
| Problem | Time (worst) | Notes |
|---|---|---|
| N-Queens | O(n!) bounded by pruning (~O(n^n) naive) | n=14 solves in < 1 s with bitmasks |
| Sudoku | O(9^(empty cells)) worst, tiny with MRV | |
| Word Break II | O(n · 2ⁿ) output-sensitive | memo avoids recomputation |
| K-Subsets | O(k^n) naive → heavily pruned | bitmask DP O(n·2ⁿ) alternative |

**Optimise:** bitmask DP for k-subsets (Chapter 11), constraint propagation (naked singles) for Sudoku, **meet-in-the-middle** to turn 2ⁿ into 2^(n/2).

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Word Break (139, DP) • Combination Sum IV (377, DP) • Beautiful Arrangement (526) |
| 🔴 | N-Queens (51) / II (52) • Sudoku Solver (37) • Word Break II (140) • Partition to K Equal Sum Subsets (698) • Remove Invalid Parentheses (301) • Expression Add Operators (282) • Matchsticks to Square (473) • Android Unlock Patterns (351) |

> [!warning] Traps
> Memoizing without including *all* state that influences the result • not caching empty (failure) results • exponential output size means you can't beat the output bound • in Sudoku, mutate then **un-mutate**; return `true` immediately to stop exploring • symmetric duplicates blow up search (sort + skip identical states).

---

## Chapter 9 Self-Test
- [ ] Write the generic backtracking template and fill it for Subsets & Permutations.
- [ ] Explain `i > start` duplicate skipping and why sorting is required.
- [ ] Encode N-Queens conflicts in O(1) (both array and bitmask forms).
- [ ] When does backtracking + memo become DP?
- [ ] Name three pruning strategies.

---

# Chapter 10 - Deep Dive - Dynamic Programming (Part 1)

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> DP foundations (top-down vs bottom-up) • 1D DP (Climbing Stairs, House Robber, LIS in O(n log n)) • 2D grid DP • Knapsack family (0/1, unbounded, subset sum)

## 10.1 DP Foundations - Overlapping Subproblems, Optimal Substructure

### 0. The Evolutionary Journey: Cutting Exponential Trees down to $O(1)$-Space Loops
Every DP optimization follows the exact same four-stage evolution whenever brute-force recursion keeps solving identical states repeatedly:

```mermaid
flowchart LR
    REC["1. Pure Recursion O(2^N) time"] -->|"Bottleneck: Solves identical states exponentially often"| MEM["2. Top-Down Memoization O(N) time / O(N) stack + heap"]
    MEM -->|"Bottleneck: StackOverflow risk + recursion / Map overhead"| TAB["3. Bottom-Up Tabulation O(N) time / O(N) array"]
    TAB -->|"Bottleneck: Only reads last 1-2 rows/elements"| OPT["4. Rolling Variable / 1D Row Compression O(1) or O(W) space"]
```

### 1. Core Concept and Analogy
> 📓 **A student with a notebook:** when asked "what's fib(30)?", a naive student recomputes fib(29) and fib(28) from scratch — both of which recompute fib(27)... The smart student writes each answer down the first time and looks it up afterwards.

DP applies when a problem has:
1. **Overlapping subproblems** — the same smaller question is asked many times.
2. **Optimal substructure** — the best answer is built from best answers to smaller questions.

```mermaid
flowchart TB
    f5["fib(5)"] --> f4["fib(4)"]
    f5 --> f3a["fib(3)"]
    f4 --> f3b["fib(3) ♻"]
    f4 --> f2a["fib(2)"]
    f3a --> f2b["fib(2) ♻"]
    f3a --> f1a["fib(1)"]
    f3b --> f2c["fib(2) ♻"]
    f3b --> f1b["fib(1)"]
    style f3b fill:#fdd
    style f2b fill:#fdd
    style f2c fill:#fdd
```
(Red nodes = repeated work. Naive: O(2ⁿ). With a memo: O(n).)

| | **Top-down (Memoization)** | **Bottom-up (Tabulation)** |
|---|---|---|
| Style | recursion + cache | loops filling a table |
| Computes | only reachable states | all states |
| Stack risk | yes (depth n) | none |
| Space optimisation | harder | easy (rolling arrays) |
| Easier to write | usually first | after you know the recurrence |

### The 5-Step DP Framework (use in every interview)
```mermaid
flowchart LR
    A["1 STATE<br/>what does dp[i] mean?"] --> B["2 TRANSITION<br/>dp[i] = f(smaller states)"]
    B --> C["3 BASE CASES"]
    C --> D["4 ORDER<br/>which direction to fill"]
    D --> E["5 ANSWER<br/>dp[n]? max over dp?"]
    E --> F["6 OPTIMISE SPACE (optional)"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match — DP smells
> - "**minimum / maximum** cost / profit / length / steps…"
> - "**number of ways** to …" (count distinct)
> - "**is it possible** to … (true/false)" with choices at each step
> - "**longest / shortest** subsequence / path"
> - Brute force is recursion that **branches** (take / skip, left / right) and repeats states
> - Constraints around **n ≤ 1000–5000** (O(n²)) or `n·W ≤ 10⁷` (knapsack)
>
> **DP vs Greedy:** greedy can't be justified (counter-example exists) → DP. **DP vs Backtracking:** need *count/best*, not *all lists* → DP.

| Family | Typical state | Examples |
|---|---|---|
| Linear (1D) | `dp[i]` best for prefix `i` | stairs, robber, LIS, decode ways |
| Grid (2D) | `dp[r][c]` | unique paths, min path sum |
| Knapsack | `dp[i][w]` / `dp[w]` | subset sum, coin change, partition |
| Strings (2 seq) | `dp[i][j]` | LCS, edit distance (Ch 11) |
| Interval | `dp[l][r]` | burst balloons, MCM (Ch 11) |
| Tree | `dp[node][state]` | house robber III (Ch 11) |
| Bitmask | `dp[mask][last]` | TSP (Ch 11) |

### 3. Java Implementation and Methods
- Use primitive arrays: `int[] dp`, `long[] dp` (counts overflow quickly — read whether the answer is modulo 10⁹+7).
- Memo with `int[] memo` filled with `-1`; `Integer[] memo` (null = unseen) when `-1` is a valid value; `HashMap` for sparse/multi-dimensional states encoded into a `long` key.
- `Arrays.fill(dp, INF)` with `INF = Integer.MAX_VALUE / 2` (avoids overflow on `+ 1`).
- **Memory:** 2D `int[5000][5000]` = 100 MB → compress to two rows or one row.
- Recursion depth > ~10⁴ → use bottom-up.

### 4. Clean Code and Walkthrough - Fibonacci in 4 flavours
```java
import java.util.*;

public class DPFoundations {

    /** 1. Naive recursion O(2^n) */
    int fibNaive(int n) { return n < 2 ? n : fibNaive(n - 1) + fibNaive(n - 2); }

    /** 2. Top-down memoization O(n) time, O(n) space (+ stack) */
    long[] memo = new long[100];
    long fibMemo(int n) {
        if (n < 2) return n;
        if (memo[n] != 0) return memo[n];
        return memo[n] = fibMemo(n - 1) + fibMemo(n - 2);
    }

    /** 3. Bottom-up tabulation O(n), O(n) */
    long fibTab(int n) {
        if (n < 2) return n;
        long[] dp = new long[n + 1];
        dp[1] = 1;
        for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
        return dp[n];
    }

    /** 4. Space-optimised O(n) time, O(1) space — only the last two states matter */
    long fibOpt(int n) {
        if (n < 2) return n;
        long a = 0, b = 1;
        for (int i = 2; i <= n; i++) { long c = a + b; a = b; b = c; }
        return b;
    }
}
```
**Walkthrough:** the table stores answers to subproblems; `dp[i]` depends only on `dp[i-1]` and `dp[i-2]`, so two variables replace the array ("**rolling array**").

### 5. Complexity Analysis
General rule: **time = (#states) × (work per transition)**; **space = #states** (often compressible to the dependency width).

### 6. Problem Bank
🟢 Fibonacci Number (509) • Climbing Stairs (70) • Min Cost Climbing Stairs (746) • N-th Tribonacci (1137) • 🟡 Decode Ways (91) • 🟡 Perfect Squares (279) • 🔴 Distinct Subsequences (115)

> [!warning] Traps
> Defining the state ambiguously • forgetting base cases • memo key missing a parameter (**wrong answers silently**) • modulo handling `(a + b) % MOD` — avoid negative values • int overflow in counting DPs.

---

## 10.2 1D DP - Climbing Stairs, House Robber, LIS

### 0. Evolutionary Leap Inside 1D DP: Longest Increasing Subsequence (`O(2^N)` → `O(N^2)` → `O(N log N)`)
Why can LIS break past the classic quadratic DP barrier?
- **Stage 1 — Pick/Skip Subsets ($O(2^N)$):** Checks every subsequence.
- **Stage 2 — Standard 1D DP ($O(N^2)$ time, $O(N)$ space):** For each `i`, scans all `j < i` (`dp[i] = 1 + max(dp[j])` where `nums[j] < nums[i]`). **Bottleneck:** Inner loop rescans $O(N)$ previous states per item even when smaller tails already beat larger tails of equal length.
- **Stage 3 — Patience Sorting + Binary Search ($O(N \log N)$ time, $O(N)$ space):** Store `tails[k]` = the **smallest ending value** among all increasing subsequences of length `k + 1`. Because `tails[]` stays strictly increasing, `Arrays.binarySearch` finds the leftmost slot $\ge \text{nums}[i]$ in **$O(\log N)$**, replacing $O(N)$ scanning! *(Caution: `tails[]` holds the correct length, NOT the actual sequence — to reconstruct elements, retain `parent[]` indices).*

```java
// LIS Evolution Side-by-Side:
// 1. Standard DP O(N^2):
//    for (int i = 0; i < n; i++) for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
// 2. Patience Sorting Binary Search O(N log N): replace inner `j` loop with binary search over sorted `tails[]`!
int lengthOfLISBinarySearch(int[] nums) {
    int[] tails = new int[nums.length]; int size = 0;
    for (int x : nums) {
        int lo = 0, hi = size;
        while (lo < hi) { int m = (lo + hi) >>> 1; if (tails[m] < x) lo = m + 1; else hi = m; }
        tails[lo] = x;
        if (lo == size) size++;
    }
    return size;
}
```

### 1. Core Concept and Analogy
> 🪜 **Counting ways up a staircase / robbing a street:** your best at step `i` depends only on a couple of previous steps — a *chain* of decisions.

```mermaid
flowchart LR
    s0["dp[0]=1"] --> s1["dp[1]=1"] --> s2["dp[2]=2"] --> s3["dp[3]=3"] --> s4["dp[4]=5"]
    s1 -.-> s3
    s2 -.-> s4
```

**House Robber:** cannot rob adjacent houses → `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` ("skip" or "rob").

```mermaid
flowchart LR
    H1["2"] --- H2["7"] --- H3["9"] --- H4["3"] --- H5["1"]
    H1 -. rob .-> H3 -. rob .-> H5
```
Best = 2 + 9 + 1 = **12**.

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**ways to reach n-th** step / **climb** with 1 or 2 steps" → Fibonacci-like
> - "**can't pick adjacent**", "**non-adjacent elements max sum**", "circular street" → House Robber
> - "**decode ways**", "**number of ways to tile / partition**" → `dp[i] = dp[i-1] + dp[i-2]` with validity conditions
> - "**longest increasing subsequence**", "**russian doll envelopes**", "**longest chain**", "minimum deletions to make sorted" → LIS
> - "**max subarray**" (Kadane — Chapter 1) is 1D DP too.

### 3. Java Implementation and Methods
**LIS two ways**
| Approach | State | Time | Space |
|---|---|---|---|
| Classic DP | `dp[i]` = LIS ending at `i`; `dp[i] = 1 + max(dp[j])` for `j < i, a[j] < a[i]` | **O(n²)** | O(n) |
| **Patience sorting / `tails[]`** | `tails[len]` = smallest possible tail of an increasing subsequence of length `len+1` | **O(n log n)** | O(n) |

`Arrays.binarySearch` returns `-(insertionPoint) - 1` when absent → decode with `if (pos < 0) pos = -(pos + 1)`. Or write a manual **lower-bound** (first index with `tails[idx] >= x` for *strict* LIS).

```mermaid
flowchart LR
    subgraph T["tails[] while scanning 10 9 2 5 3 7 101 18"]
        t1["[10]"] --> t2["[9]"] --> t3["[2]"] --> t4["[2,5]"] --> t5["[2,3]"] --> t6["[2,3,7]"] --> t7["[2,3,7,101]"] --> t8["[2,3,7,18]"]
    end
```
LIS length = 4. Note `tails` is **not** an actual subsequence — only its **length** is meaningful.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class OneDimDP {

    /** Climbing Stairs. LC 70 */
    public int climbStairs(int n) {
        if (n <= 2) return n;
        int a = 1, b = 2;
        for (int i = 3; i <= n; i++) { int c = a + b; a = b; b = c; }
        return b;
    }

    /** Min Cost Climbing Stairs. LC 746 */
    public int minCostClimbingStairs(int[] cost) {
        int a = 0, b = 0;                                   // cost to stand on step i-2, i-1
        for (int i = 2; i <= cost.length; i++) {
            int c = Math.min(b + cost[i - 1], a + cost[i - 2]);
            a = b; b = c;
        }
        return b;
    }

    /** House Robber. LC 198 */
    public int rob(int[] nums) {
        int prev2 = 0, prev1 = 0;                           // best up to i-2 and i-1
        for (int x : nums) {
            int cur = Math.max(prev1, prev2 + x);            // skip vs rob
            prev2 = prev1; prev1 = cur;
        }
        return prev1;
    }

    /** House Robber II (circular). LC 213 — rob(0..n-2) vs rob(1..n-1) */
    public int robCircular(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];
        return Math.max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1));
    }
    private int robRange(int[] a, int lo, int hi) {
        int p2 = 0, p1 = 0;
        for (int i = lo; i <= hi; i++) { int c = Math.max(p1, p2 + a[i]); p2 = p1; p1 = c; }
        return p1;
    }

    /** Decode Ways. LC 91 */
    public int numDecodings(String s) {
        int n = s.length();
        int prev2 = 1, prev1 = s.charAt(0) == '0' ? 0 : 1;   // dp[0]=1 (empty), dp[1]
        for (int i = 2; i <= n; i++) {
            int cur = 0;
            if (s.charAt(i - 1) != '0') cur += prev1;                         // single digit 1..9
            int two = Integer.parseInt(s.substring(i - 2, i));
            if (two >= 10 && two <= 26) cur += prev2;                         // two digits 10..26
            prev2 = prev1; prev1 = cur;
        }
        return prev1;
    }

    /** LIS — O(n^2) DP. LC 300 */
    public int lisQuadratic(int[] a) {
        int n = a.length, best = 1;
        int[] dp = new int[n];
        Arrays.fill(dp, 1);
        for (int i = 1; i < n; i++)
            for (int j = 0; j < i; j++)
                if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        for (int x : dp) best = Math.max(best, x);
        return best;
    }

    /** LIS — O(n log n) with tails[] and lower-bound binary search. LC 300 */
    public int lengthOfLIS(int[] nums) {
        int[] tails = new int[nums.length];
        int size = 0;
        for (int x : nums) {
            int lo = 0, hi = size;                            // lower bound: first tails[i] >= x
            while (lo < hi) {
                int mid = lo + (hi - lo) / 2;
                if (tails[mid] < x) lo = mid + 1; else hi = mid;
            }
            tails[lo] = x;                                    // replace or append
            if (lo == size) size++;
        }
        return size;
    }

    /** Russian Doll Envelopes — sort width asc, height DESC then LIS on heights. LC 354 */
    public int maxEnvelopes(int[][] env) {
        Arrays.sort(env, (a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(b[1], a[1]));
        int[] tails = new int[env.length];
        int size = 0;
        for (int[] e : env) {
            int lo = 0, hi = size, h = e[1];
            while (lo < hi) { int mid = (lo + hi) >>> 1; if (tails[mid] < h) lo = mid + 1; else hi = mid; }
            tails[lo] = h;
            if (lo == size) size++;
        }
        return size;
    }

    /** Maximum Product Subarray, Longest Turbulent Subarray etc. also fit 1D DP "end at i" states */

    /** Word Break (boolean DP). LC 139 */
    public boolean wordBreak(String s, List<String> dict) {
        Set<String> set = new HashSet<>(dict);
        boolean[] dp = new boolean[s.length() + 1];
        dp[0] = true;                                          // empty prefix
        for (int i = 1; i <= s.length(); i++)
            for (int j = 0; j < i; j++)
                if (dp[j] && set.contains(s.substring(j, i))) { dp[i] = true; break; }
        return dp[s.length()];
    }

    /** Coin Change (min coins) — unbounded knapsack flavour. LC 322 */
    public int coinChange(int[] coins, int amount) {
        int INF = amount + 1;
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, INF);
        dp[0] = 0;
        for (int a = 1; a <= amount; a++)
            for (int c : coins)
                if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
        return dp[amount] >= INF ? -1 : dp[amount];
    }
}
```

**Walkthrough highlights**
- **Space optimisation:** `climbStairs`, `rob`, `numDecodings` depend only on the last two states → O(1) space.
- **Decode ways:** two independent contributions — one-digit (`1–9`) uses `dp[i-1]`; two-digit (`10–26`) uses `dp[i-2]`. Leading zeros (`"06"`) invalidate.
- **LIS tails logic:** for each `x`, find the first tail ≥ x and replace it — that keeps tails as *small as possible*, maximising future extension. Lower bound gives **strictly** increasing; use upper bound for non-decreasing.
- **Russian Doll:** sorting heights **descending** for equal widths prevents two envelopes of the same width from chaining.

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| Stairs / Robber / Decode | O(n) | O(1) |
| LIS DP | O(n²) | O(n) |
| **LIS tails** | **O(n log n)** | O(n) |
| Word Break | O(n²·L) (substring cost) | O(n) |
| Coin Change | O(amount · #coins) | O(amount) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Climbing Stairs (70) • Min Cost Climbing Stairs (746) • Best Time to Buy and Sell Stock (121) |
| 🟡 | House Robber (198) / II (213) • Decode Ways (91) • Longest Increasing Subsequence (300) • Coin Change (322) • Word Break (139) • Maximum Product Subarray (152) • Jump Game II (45) |
| 🔴 | Russian Doll Envelopes (354) • Number of Longest Increasing Subsequence (673) • Best Time to Buy and Sell Stock IV (188) • Minimum Difficulty of a Job Schedule (1335) |

> [!warning] Traps & Edge Cases
> - House Robber II: circular ⇒ two linear runs; `n == 1` special case.
> - Decode Ways: `"0"`, `"30"`, `"100"`, `"06"`.
> - LIS `tails[]` isn't the subsequence; reconstruct with parent pointers if needed.
> - Strict vs non-strict increasing (lower vs upper bound).
> - Coin Change `INF` overflow; amount = 0 → 0.

---

## 10.3 2D DP and Grids - Unique Paths, Minimum Path Sum

### 0. The Evolutionary Journey: From $O(2^{R+C})$ Recursion to $O(R \cdot C)$ Table & $O(C)$ Rolling Row
| Stage | Approach | Time | Space | Bottleneck / Breakthrough |
|---|---|---|---|---|
| **1. Brute Recursion** | Branch `(r+1, c)` and `(r, c+1)` from `(0,0)` | $O(2^{R+C})$ | $O(R + C)$ | Visits shared cell `(2, 2)` via multiple paths (`DDRR`, `DRDR`, `RRDD`...) |
| **2. Memo / 2D Tabulation** | Store `dp[r][c]` for each `(r, c)` once | $O(R \cdot C)$ | $O(R \cdot C)$ | Eliminates duplicate visits, **but keeps all $R$ past rows in RAM** |
| **3. 1D Rolling Row** | Reuse 1D `dp[C]`: old `dp[c]` = top, new `dp[c-1]` = left | **$O(R \cdot C)$** | **$O(\min(R, C))$** | Cuts memory by factor $R$ (`dp[c] += dp[c-1]`) while boosting L1 cache hits! |

### 1. Core Concept and Analogy
> 🏙️ **Manhattan taxi:** to reach an intersection you must have come from the one above or the one to the left. So the number of ways / cheapest cost to reach `(r,c)` is built from those two neighbours.

```mermaid
flowchart LR
    subgraph G["Unique paths 3x4"]
        direction LR
        a1["1"] --- a2["1"] --- a3["1"] --- a4["1"]
        b1["1"] --- b2["2"] --- b3["3"] --- b4["4"]
        c1["1"] --- c2["3"] --- c3["6"] --- c4["10"]
    end
```
`dp[r][c] = dp[r-1][c] + dp[r][c-1]`

### 2. Pattern Recognition
> [!tip] Pattern Match
> "grid / matrix", "move **only right and down**", "**number of paths**", "**minimum path sum / cost**", "obstacles", "**maximal square**", "**dungeon game** (work backwards)", "triangle", "cherry pickup" (two walkers), "**falling path sum**".
> Choose the **direction of the DP** by what the answer depends on: forward from start; backward from end when the *requirement* depends on the future (Dungeon Game).

### 3. Java Implementation and Methods
- `int[][] dp = new int[R][C]` → rolling **single row** `int[] dp = new int[C]` (since `dp[r][c]` only needs the cell above (old `dp[c]`) and the one to the left (`dp[c-1]` already updated)).
- Use the **input grid in place** when mutation is allowed (O(1) extra space).
- Pad borders with sentinels (extra row/col of INF) to remove boundary `if`s.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class GridDP {

    /** Unique Paths — combinatorial DP, rolling row. LC 62 */
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];
        Arrays.fill(dp, 1);                                    // first row: 1 way each
        for (int r = 1; r < m; r++)
            for (int c = 1; c < n; c++)
                dp[c] += dp[c - 1];                             // above (old dp[c]) + left (new dp[c-1])
        return dp[n - 1];
    }
    /** Closed form: C(m+n-2, m-1) — compute iteratively with long to avoid overflow */

    /** Unique Paths II (obstacles). LC 63 */
    public int uniquePathsWithObstacles(int[][] g) {
        int R = g.length, C = g[0].length;
        int[] dp = new int[C];
        dp[0] = g[0][0] == 1 ? 0 : 1;
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) {
                if (g[r][c] == 1) dp[c] = 0;                    // blocked: zero ways
                else if (c > 0) dp[c] += dp[c - 1];
            }
        return dp[C - 1];
    }

    /** Minimum Path Sum. LC 64 */
    public int minPathSum(int[][] g) {
        int R = g.length, C = g[0].length;
        int[] dp = new int[C];
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) {
                if (r == 0 && c == 0) dp[c] = g[0][0];
                else if (r == 0) dp[c] = dp[c - 1] + g[r][c];
                else if (c == 0) dp[c] = dp[c] + g[r][c];
                else dp[c] = Math.min(dp[c], dp[c - 1]) + g[r][c];
            }
        return dp[C - 1];
    }

    /** Triangle — bottom-up in O(n) space. LC 120 */
    public int minimumTotal(List<List<Integer>> tri) {
        int n = tri.size();
        int[] dp = new int[n + 1];                              // dp[n]=0 virtual row
        for (int r = n - 1; r >= 0; r--)
            for (int c = 0; c <= r; c++)
                dp[c] = Math.min(dp[c], dp[c + 1]) + tri.get(r).get(c);
        return dp[0];
    }

    /** Maximal Square — dp = side of largest square ENDING at (r,c). LC 221 */
    public int maximalSquare(char[][] m) {
        int R = m.length, C = m[0].length, best = 0;
        int[][] dp = new int[R + 1][C + 1];                     // 1-based padding removes edge cases
        for (int r = 1; r <= R; r++)
            for (int c = 1; c <= C; c++)
                if (m[r - 1][c - 1] == '1') {
                    dp[r][c] = 1 + Math.min(dp[r - 1][c - 1], Math.min(dp[r - 1][c], dp[r][c - 1]));
                    best = Math.max(best, dp[r][c]);
                }
        return best * best;
    }

    /** Dungeon Game — work BACKWARDS from the princess. LC 174 */
    public int calculateMinimumHP(int[][] d) {
        int R = d.length, C = d[0].length;
        int[][] dp = new int[R + 1][C + 1];
        for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE);
        dp[R][C - 1] = dp[R - 1][C] = 1;                        // need at least 1 HP after the last cell
        for (int r = R - 1; r >= 0; r--)
            for (int c = C - 1; c >= 0; c--) {
                int need = Math.min(dp[r + 1][c], dp[r][c + 1]) - d[r][c];
                dp[r][c] = Math.max(1, need);                    // HP must never drop below 1
            }
        return dp[0][0];
    }

    /** Longest Increasing Path in a Matrix — DFS + memo (DP on a DAG). LC 329 */
    private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};
    public int longestIncreasingPath(int[][] m) {
        int R = m.length, C = m[0].length, best = 0;
        int[][] memo = new int[R][C];
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++) best = Math.max(best, dfs(m, r, c, memo));
        return best;
    }
    private int dfs(int[][] m, int r, int c, int[][] memo) {
        if (memo[r][c] != 0) return memo[r][c];
        int best = 1;
        for (int[] d : DIRS) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nc >= 0 && nr < m.length && nc < m[0].length && m[nr][nc] > m[r][c])
                best = Math.max(best, 1 + dfs(m, nr, nc, memo));
        }
        return memo[r][c] = best;                                // strictly increasing => no cycles => memo is safe
    }
}
```

**Walkthrough highlights**
- **Rolling row:** when processing row `r`, `dp[c]` still holds row `r−1`'s value ("above"), and `dp[c-1]` is already row `r`'s ("left").
- **Maximal Square:** a square of side `k` ending at `(r,c)` needs squares of side `k−1` ending at the three neighbours; the **min** of them bounds the growth.
- **Dungeon Game:** forward DP fails because the *minimum prefix* matters, not the total — reverse thinking: "what's the least HP I need entering this cell?".
- **Matrix longest path:** DFS with memo works because "strictly increasing" guarantees no cycles (a DAG).

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| Unique paths, min path sum | O(R·C) | O(C) rolling |
| Maximal square | O(R·C) | O(C) possible |
| Longest increasing path | O(R·C) | O(R·C) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Unique Paths (62) / II (63) • Minimum Path Sum (64) • Triangle (120) • Maximal Square (221) • Minimum Falling Path Sum (931) • Longest Increasing Path in a Matrix (329) |
| 🔴 | Dungeon Game (174) • Cherry Pickup (741) • Maximal Rectangle (85) • Number of Paths With Max Score (1301) |

> [!warning] Traps
> Obstacles on start/end • rolling-array direction mistakes (`for c` must go **forward** when using left value) • Dungeon Game: min HP is ≥ 1 • `long` for combinatorial counts (LC 62 up to 2·10⁹) • grid DP with moves in 4 directions is **not** DP-able unless acyclic (use Dijkstra/BFS).

---

## 10.4 Knapsack Patterns - 0 1, Unbounded, Subset Sum

### 0. The Evolutionary Journey: $O(2^N)$ Subsets → $O(N \cdot W)$ 2D DP → Why 1D Loop Direction Changes Everything
| Stage | Time | Space | Key Insight |
|---|---|---|---|
| **1. Backtracking Pick/Skip** | $O(2^N)$ | $O(N)$ | Recomputes identical remaining `(idx, remWeight)` states repeatedly |
| **2. 2D Table `dp[i][w]`** | $O(N \cdot W)$ | $O(N \cdot W)$ | Caches every `(itemIdx, weight)` state explicitly |
| **3. 1D Rolling Array `dp[w]`** | $O(N \cdot W)$ | **$O(W)$** | **Loop direction = item reuse!** `w = W..wt` (backward) reads **previous item's** `dp[w - wt]` → **0/1 Knapsack**; `w = wt..W` (forward) reads **updated current-item** `dp[w - wt]` → **Unbounded Knapsack**! |

### 1. Core Concept and Analogy
> 🎒 **Packing a backpack with limited capacity:** each item has a *weight* and a *value*. For every item you decide: **take it** or **leave it** (0/1), or take as many copies as you like (unbounded).

```mermaid
flowchart TB
    subgraph K["dp[i][w] = best value using first i items with capacity w"]
        direction LR
        skip["skip item i → dp[i-1][w]"]
        take["take item i → dp[i-1][w - wt] + val"]
    end
    K --> best["dp[i][w] = max(skip, take)"]
```

**The one-line difference** (1D optimised):
```mermaid
flowchart LR
    A["0/1 knapsack<br/>for each item<br/>for w = W down to wt"] --- B["Unbounded knapsack<br/>for each item<br/>for w = wt up to W"]
```
Iterating **capacity downward** guarantees each item is used at most once (dp[w − wt] still holds the *previous* item's row); iterating **upward** lets the same item be reused.

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Phrase | Variant |
> |---|---|
> | "**partition into two equal-sum subsets**", "**subset with sum = target**", "can we pick some numbers to sum to X" | **0/1 – feasibility (boolean)** |
> | "**target sum with + / − signs**" (LC 494) | 0/1 – counting (transform to subset sum: `(sum+target)/2`) |
> | "**maximum value with weight limit**", "ones and zeroes" (2D capacity), "last stone weight II" | 0/1 – optimisation |
> | "**coin change**: fewest coins / number of ways, **unlimited** supply" | **Unbounded** |
> | "**combination sum IV**" (**order matters** → permutations) | Unbounded – loop **amount outside**, items inside |
> | "rod cutting", "perfect squares", "integer break" | Unbounded |
> | "**multiple choice per group**" | Group knapsack |
>
> **Combinations vs permutations (counting ways):**
> - Count **combinations** (order ignored): `for coin: for amount` (coin outer)
> - Count **permutations** (order matters): `for amount: for coin` (amount outer)

### 3. Java Implementation and Methods
- `boolean[] dp` for feasibility; `int[]`/`long[]` for counts and values.
- Counts can overflow → use `long` or modulo as the statement says.
- Space: 2D `dp[n+1][W+1]` → 1D `dp[W+1]` with correct iteration direction.
- `Arrays.stream(nums).sum()` for totals; parity check before DP (`sum % 2 != 0` ⇒ false).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class KnapsackPatterns {

    /** Classic 0/1 knapsack — 2D table for understanding */
    public int knapsack2D(int[] wt, int[] val, int W) {
        int n = wt.length;
        int[][] dp = new int[n + 1][W + 1];
        for (int i = 1; i <= n; i++)
            for (int w = 0; w <= W; w++) {
                dp[i][w] = dp[i - 1][w];                                    // skip
                if (wt[i - 1] <= w)
                    dp[i][w] = Math.max(dp[i][w], dp[i - 1][w - wt[i - 1]] + val[i - 1]);   // take
            }
        return dp[n][W];
    }

    /** 0/1 knapsack — 1D optimised (capacity iterates DOWNWARD) */
    public int knapsack1D(int[] wt, int[] val, int W) {
        int[] dp = new int[W + 1];
        for (int i = 0; i < wt.length; i++)
            for (int w = W; w >= wt[i]; w--)
                dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
        return dp[W];
    }

    /** Partition Equal Subset Sum — boolean 0/1. LC 416 */
    public boolean canPartition(int[] nums) {
        int sum = 0; for (int x : nums) sum += x;
        if ((sum & 1) == 1) return false;
        int target = sum / 2;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;                                                        // empty subset sums to 0
        for (int x : nums)
            for (int s = target; s >= x; s--)
                dp[s] |= dp[s - x];
        return dp[target];
    }

    /** Bitset trick: shift-or on BigInteger/BitSet or long[] for speed (conceptual):
     *  bits |= bits << x   — all reachable sums in O(n * target / 64) */
    public boolean canPartitionBitset(int[] nums) {
        int sum = Arrays.stream(nums).sum();
        if ((sum & 1) == 1) return false;
        int target = sum / 2;
        java.math.BigInteger bits = java.math.BigInteger.ONE;
        for (int x : nums) bits = bits.or(bits.shiftLeft(x));
        return bits.testBit(target);
    }

    /** Target Sum (+/-) — count ways via subset-sum transformation. LC 494
     *  P - N = target, P + N = sum  =>  P = (sum + target) / 2 */
    public int findTargetSumWays(int[] nums, int target) {
        int sum = 0; for (int x : nums) sum += x;
        if (Math.abs(target) > sum || ((sum + target) & 1) == 1) return 0;
        int s = (sum + target) / 2;
        int[] dp = new int[s + 1];
        dp[0] = 1;
        for (int x : nums)
            for (int j = s; j >= x; j--) dp[j] += dp[j - x];                 // count subsets
        return dp[s];
    }

    /** Last Stone Weight II — minimise |S1 - S2| => subset closest to sum/2. LC 1049 */
    public int lastStoneWeightII(int[] stones) {
        int sum = Arrays.stream(stones).sum(), half = sum / 2;
        boolean[] dp = new boolean[half + 1];
        dp[0] = true;
        for (int s : stones)
            for (int j = half; j >= s; j--) dp[j] |= dp[j - s];
        for (int j = half; j >= 0; j--) if (dp[j]) return sum - 2 * j;
        return 0;
    }

    /** Ones and Zeroes — 2-dimensional capacity 0/1 knapsack. LC 474 */
    public int findMaxForm(String[] strs, int m, int n) {
        int[][] dp = new int[m + 1][n + 1];
        for (String s : strs) {
            int zeros = 0, ones = 0;
            for (char c : s.toCharArray()) if (c == '0') zeros++; else ones++;
            for (int i = m; i >= zeros; i--)
                for (int j = n; j >= ones; j--)
                    dp[i][j] = Math.max(dp[i][j], dp[i - zeros][j - ones] + 1);
        }
        return dp[m][n];
    }

    /** Coin Change II — number of COMBINATIONS (unbounded, coin outer). LC 518 */
    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int c : coins)
            for (int a = c; a <= amount; a++) dp[a] += dp[a - c];            // upward => reuse allowed
        return dp[amount];
    }

    /** Combination Sum IV — number of PERMUTATIONS (amount outer). LC 377 */
    public int combinationSum4(int[] nums, int target) {
        int[] dp = new int[target + 1];
        dp[0] = 1;
        for (int t = 1; t <= target; t++)
            for (int x : nums)
                if (x <= t) dp[t] += dp[t - x];                              // (overflow behaviour as per problem)
        return dp[target];
    }

    /** Unbounded knapsack — max value */
    public int unboundedKnapsack(int[] wt, int[] val, int W) {
        int[] dp = new int[W + 1];
        for (int i = 0; i < wt.length; i++)
            for (int w = wt[i]; w <= W; w++)
                dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
        return dp[W];
    }

    /** Perfect Squares — unbounded knapsack on squares. LC 279 */
    public int numSquares(int n) {
        int[] dp = new int[n + 1];
        Arrays.fill(dp, Integer.MAX_VALUE);
        dp[0] = 0;
        for (int i = 1; i * i <= n; i++) {
            int sq = i * i;
            for (int a = sq; a <= n; a++)
                if (dp[a - sq] != Integer.MAX_VALUE) dp[a] = Math.min(dp[a], dp[a - sq] + 1);
        }
        return dp[n];
    }
}
```

**Walkthrough highlights**
- **Downward vs upward loops** is *the* knapsack interview question. Downward: `dp[w - wt]` hasn't yet been touched by *this* item → used once. Upward: it already includes this item → reusable.
- **Subset-sum reduction:** many problems (target sum, partition, last stone) reduce to "pick a subset summing to S".
- **Coin Change II vs Combination Sum IV:** the *only* difference is loop nesting — coin-outer counts each multiset once; amount-outer counts each ordering.
- **Bitset trick:** `bits |= bits << x` encodes all reachable sums in one shift.

```mermaid
flowchart LR
    subgraph Down["0/1: w descending"]
        d1["dp[7]"] --> d2["dp[6]"] --> d3["dp[5]"]
    end
    subgraph Up["Unbounded: w ascending"]
        u1["dp[5]"] --> u2["dp[6]"] --> u3["dp[7]"]
    end
```

### 5. Complexity
| Variant | Time | Space (optimised) |
|---|---|---|
| 0/1 knapsack | O(n·W) | O(W) |
| Unbounded | O(n·W) | O(W) |
| Subset sum (boolean) | O(n·S) | O(S) |
| Bitset subset sum | O(n·S/64) | O(S/64) |

> [!note] Pseudo-polynomial
> `O(n·W)` is polynomial in the **value** of W, not its bit length — knapsack is NP-hard in general. Mention this to impress interviewers.

**Optimise:** bitset • meet-in-the-middle for large W but small n (n ≤ 40) • sort + prune • value-indexed DP when values are small but weights huge.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Climbing Stairs as unbounded (70) • Min Cost Climbing Stairs (746) |
| 🟡 | Partition Equal Subset Sum (416) • Target Sum (494) • Coin Change (322) / II (518) • Combination Sum IV (377) • Perfect Squares (279) • Last Stone Weight II (1049) • Ones and Zeroes (474) |
| 🔴 | Profitable Schemes (879) • Number of Dice Rolls With Target Sum (1155) • Tallest Billboard (956) • Shopping Offers (638) • Minimum Cost For Tickets (983) |

> [!warning] Traps & Edge Cases
> Loop direction • coin-vs-amount nesting • `dp[0]` initialisation (1 for counting, 0 for min, true for feasibility) • negative targets (shift or use map) • overflow in counts • `INF + 1` overflow • duplicates in input are fine for DP (unlike backtracking).

---

## Chapter 10 Self-Test
- [ ] State the 5-step DP framework and apply it to House Robber.
- [ ] Explain top-down vs bottom-up and when each is preferable.
- [ ] Derive LIS in O(n log n) and explain why `tails` isn't the subsequence.
- [ ] Why does 0/1 knapsack iterate capacity **downward** in 1D?
- [ ] Coin Change II vs Combination Sum IV — what differs?

---

# Chapter 11 - Deep Dive - Advanced Dynamic Programming (Part 2)

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] What you'll master
> String DP (LCS, Edit Distance, LPS) • Tree DP (Max Path Sum, House Robber III) • Interval DP / [[#11.3 Interval DP - Matrix Chain Multiplication Pattern|Matrix Chain Multiplication]] (Burst Balloons, Palindrome Partitioning) • [[#11.4 Bitmask DP - Subsets as Integers|Bitmask DP]] (TSP-style)

## 11.1 DP on Strings - LCS, Edit Distance, Longest Palindromic Subsequence

### 0. The Evolutionary Journey: From $O(3^{M+N})$ Branching Recursion to $O(\min(M,N))$ Space DP
| Stage (Edit Distance / LCS) | Time | Space | Bottleneck / Breakthrough |
|---|---|---|---|
| **1. Brute Recursion** | $O(3^{M+N})$ | $O(M+N)$ stack | Branches 3 ways (`ins/del/rep`) on mismatch; explodes at $M=15$ |
| **2. 2D DP Table `dp[M+1][N+1]`** | **$O(M \cdot N)$** | $O(M \cdot N)$ | Each `(i, j)` suffix aligned once |
| **3. 1D Rolling Row + `prevDiag`** | **$O(M \cdot N)$** | **$O(\min(M,N))$** | Row `i` reads only `dp[j]` (top), `dp[j-1]` (left), and 1 scalar `prevDiag` (`dp[i-1][j-1]`) |

### 1. Core Concept and Analogy
> 📝 **Comparing two drafts of an essay:** align them character by character. At each pair of positions, either they match (move both forward) or you must delete/insert/replace to reconcile. The 2D table `dp[i][j]` records the best result for the first `i` chars of A and first `j` chars of B.

```mermaid
flowchart LR
    subgraph T["LCS table of 'ACE' vs 'ABCDE'"]
        direction TB
        r0["  ∅ A B C D E<br/>∅ 0 0 0 0 0 0"]
        r1["A 0 1 1 1 1 1"]
        r2["C 0 1 1 2 2 2"]
        r3["E 0 1 1 2 2 3"]
    end
```
LCS length = **3** ("ACE").

**Dependency pattern**
```mermaid
flowchart LR
    D["dp[i-1][j-1]"] --> X["dp[i][j]"]
    U["dp[i-1][j]"] --> X
    L["dp[i][j-1]"] --> X
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Phrase | Technique |
> |---|---|
> | "**longest common subsequence**", "minimum deletions to make two strings equal", "shortest common supersequence" | **LCS** |
> | "**minimum operations** (insert / delete / replace) to convert A to B" | **Edit Distance (Levenshtein)** |
> | "**longest palindromic subsequence**", "minimum insertions to make palindrome" | LPS = LCS(s, reverse(s)) |
> | "**is B a subsequence of A**" | two pointers (no DP) |
> | "**interleaving string**", "**wildcard / regex matching**", "**distinct subsequences**" | 2D string DP |
> | Two strings / sequences + "**match**" | `dp[i][j]` over prefixes |
> | **Substring** (contiguous) instead of subsequence | `dp[i][j] = match ? dp[i-1][j-1] + 1 : 0`, track max |

### 3. Java Implementation and Methods
- `dp = new int[m + 1][n + 1]` with a **1-based padding** row/column for the empty prefix (`dp[0][*] = dp[*][0] = base`).
- Compare `a.charAt(i - 1)` vs `b.charAt(j - 1)` (shift by one).
- Space → keep two rows (`prev`, `cur`) or one row + `diag` temp.
- **Path reconstruction:** walk back from `dp[m][n]` choosing the branch that produced the value.
- Palindromic substring DP uses `boolean[n][n]`; fill by *increasing length* or from bottom row up.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class StringDP {

    /** Longest Common Subsequence. LC 1143 */
    public int longestCommonSubsequence(String a, String b) {
        int m = a.length(), n = b.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1)
                        ? dp[i - 1][j - 1] + 1                         // chars match: extend diagonal
                        : Math.max(dp[i - 1][j], dp[i][j - 1]);        // skip a char from either string
        return dp[m][n];
    }

    /** LCS with O(min(m,n)) space (two rows) */
    public int lcsTwoRows(String a, String b) {
        if (a.length() < b.length()) { String t = a; a = b; b = t; }   // make b the shorter
        int n = b.length();
        int[] prev = new int[n + 1], cur = new int[n + 1];
        for (int i = 1; i <= a.length(); i++) {
            for (int j = 1; j <= n; j++)
                cur[j] = a.charAt(i - 1) == b.charAt(j - 1) ? prev[j - 1] + 1 : Math.max(prev[j], cur[j - 1]);
            int[] t = prev; prev = cur; cur = t;
        }
        return prev[n];
    }

    /** Reconstruct an actual LCS string */
    public String lcsString(String a, String b) {
        int m = a.length(), n = b.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1) ? dp[i - 1][j - 1] + 1 : Math.max(dp[i - 1][j], dp[i][j - 1]);
        StringBuilder sb = new StringBuilder();
        int i = m, j = n;
        while (i > 0 && j > 0) {
            if (a.charAt(i - 1) == b.charAt(j - 1)) { sb.append(a.charAt(i - 1)); i--; j--; }
            else if (dp[i - 1][j] >= dp[i][j - 1]) i--;
            else j--;
        }
        return sb.reverse().toString();
    }

    /** Edit Distance. LC 72 */
    public int minDistance(String w1, String w2) {
        int m = w1.length(), n = w2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i <= m; i++) dp[i][0] = i;                      // delete all i chars
        for (int j = 0; j <= n; j++) dp[0][j] = j;                      // insert all j chars
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (w1.charAt(i - 1) == w2.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1];
                else dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],           // replace
                                    Math.min(dp[i - 1][j],               // delete from w1
                                             dp[i][j - 1]));             // insert into w1
            }
        return dp[m][n];
    }

    /** Longest Palindromic Subsequence — interval DP. LC 516 */
    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        int[][] dp = new int[n][n];
        for (int i = n - 1; i >= 0; i--) {
            dp[i][i] = 1;
            for (int j = i + 1; j < n; j++)
                dp[i][j] = s.charAt(i) == s.charAt(j)
                        ? dp[i + 1][j - 1] + 2                          // ends match: wrap inner palindrome
                        : Math.max(dp[i + 1][j], dp[i][j - 1]);
        }
        return dp[0][n - 1];
    }

    /** Minimum Insertion Steps to Make a String Palindrome = n - LPS. LC 1312 */
    public int minInsertions(String s) { return s.length() - longestPalindromeSubseq(s); }

    /** Longest Common Substring (contiguous) */
    public int longestCommonSubstring(String a, String b) {
        int best = 0;
        int[][] dp = new int[a.length() + 1][b.length() + 1];
        for (int i = 1; i <= a.length(); i++)
            for (int j = 1; j <= b.length(); j++)
                if (a.charAt(i - 1) == b.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                    best = Math.max(best, dp[i][j]);
                }                                                       // mismatch => 0 (default)
        return best;
    }

    /** Distinct Subsequences — count ways s contains t. LC 115 */
    public int numDistinct(String s, String t) {
        int m = s.length(), n = t.length();
        long[][] dp = new long[m + 1][n + 1];
        for (int i = 0; i <= m; i++) dp[i][0] = 1;                      // empty t: exactly one way
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                dp[i][j] = dp[i - 1][j];                                 // skip s[i-1]
                if (s.charAt(i - 1) == t.charAt(j - 1)) dp[i][j] += dp[i - 1][j - 1];   // use it
            }
        return (int) dp[m][n];
    }

    /** Wildcard Matching ('?' and '*'). LC 44 */
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 1; j <= n; j++) if (p.charAt(j - 1) == '*') dp[0][j] = dp[0][j - 1];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                char pc = p.charAt(j - 1);
                if (pc == '*') dp[i][j] = dp[i][j - 1] || dp[i - 1][j];  // '*' matches empty OR one more char
                else if (pc == '?' || pc == s.charAt(i - 1)) dp[i][j] = dp[i - 1][j - 1];
            }
        return dp[m][n];
    }

    /** Interleaving String. LC 97 */
    public boolean isInterleave(String s1, String s2, String s3) {
        int m = s1.length(), n = s2.length();
        if (m + n != s3.length()) return false;
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int i = 0; i <= m; i++)
            for (int j = 0; j <= n; j++) {
                if (i > 0 && s1.charAt(i - 1) == s3.charAt(i + j - 1)) dp[i][j] |= dp[i - 1][j];
                if (j > 0 && s2.charAt(j - 1) == s3.charAt(i + j - 1)) dp[i][j] |= dp[i][j - 1];
            }
        return dp[m][n];
    }
}
```

**Walkthrough highlights**
- **LCS:** match → extend the diagonal; mismatch → best of dropping a char from either string. Complexity is `m × n` states × O(1).
- **Edit distance:** three moves map to three neighbours — replace (↖), delete (↑), insert (←). Base rows: converting to/from the empty string costs the length.
- **LPS:** interval DP on `[i, j]`; iterate `i` **downward** so `dp[i+1][*]` is ready.
- **Palindrome relation:** `LPS(s) = LCS(s, reverse(s))` — a handy shortcut.
- **Substring vs subsequence:** the substring version resets to 0 on mismatch and tracks a global maximum.

```mermaid
flowchart TB
    ED["edit(i,j)"] --> M{"a[i]==b[j]?"}
    M -- yes --> D1["edit(i-1,j-1)"]
    M -- no --> R["1 + min of"]
    R --> Rep["replace: edit(i-1,j-1)"]
    R --> Del["delete: edit(i-1,j)"]
    R --> Ins["insert: edit(i,j-1)"]
```

### 5. Complexity
| Problem | Time | Space | Optimised space |
|---|---|---|---|
| LCS / Edit distance | O(m·n) | O(m·n) | O(min(m,n)) (but needs the full table for path reconstruction, or Hirschberg's algorithm in O(m+n)) |
| LPS | O(n²) | O(n²) | O(n) |
| Wildcard / regex | O(m·n) | O(m·n) | O(n) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Is Subsequence (392) • Longest Common Prefix (14) |
| 🟡 | Longest Common Subsequence (1143) • Edit Distance (72) • Longest Palindromic Subsequence (516) • Longest Palindromic Substring (5) • Palindromic Substrings (647) • Delete Operation for Two Strings (583) • Interleaving String (97) • Minimum ASCII Delete Sum (712) |
| 🔴 | Distinct Subsequences (115) • Regular Expression Matching (10) • Wildcard Matching (44) • Shortest Common Supersequence (1092) • Longest Valid Parentheses (32) |

> [!warning] Traps & Edge Cases
> Off-by-one between `dp[i]` and `charAt(i-1)` • base rows for edit distance • regex `*` semantic differs from wildcard `*` • counting DP overflow (use `long`/mod) • empty strings • reconstructing the path when ties exist.

---

## 11.2 DP on Trees - Max Path Sum and House Robber III

### 0. The Evolutionary Journey: Exponential Grandchildren Re-Calls $\to$ `HashMap` $\to$ Postorder `int[]{rob, skip}`
```java
// Stage 1 (Exponential Recursion without Memo): calls rob() on root's grandchildren AND children -> overlaps!
// Stage 2 (HashMap<TreeNode, Integer> memo): caches each node in O(N) time, O(N) map overhead + hashing.
// Stage 3 (Tree DP Tuple Return O(N) time, ZERO Map): return {withRoot, withoutRoot} cleanly from postorder!
int[] robPair(TreeNode root) {
    if (root == null) return new int[]{0, 0};
    int[] l = robPair(root.left), r = robPair(root.right);
    return new int[]{root.val + l[1] + r[1], Math.max(l[0], l[1]) + Math.max(r[0], r[1])};
}
```

### 1. Core Concept and Analogy
> 🌳 **Reporting up the org chart:** each manager gathers reports from their direct subordinates, decides what to do locally, and **returns a small summary** to their own boss. Tree DP = **post-order DFS that returns multiple states per node**.

```mermaid
flowchart TB
    R((3)) --> A((2))
    R --> B((3))
    A --> C((3))
    B --> D((1))
```
House Robber III: each node returns `[bestIfRobbed, bestIfSkipped]`.

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**binary tree** + maximise / minimise something subject to a **parent–child constraint**" (can't rob adjacent, cameras covering, colouring)
> - "**path sum**" where the path may **turn at a node** (max path sum, diameter, longest univalue path)
> - "**return two values from recursion**" (rob/not-rob, covered/has-camera/needs-camera)
> - "**count/choose subset of nodes** with constraints" (independent set), "binary tree cameras", "**distribute coins**".

### 3. Java Implementation and Methods
- Return an `int[]{a, b}` (two states) or a tiny record. Avoid global mutable state when two values are needed—but for *"best path through node vs path going up"* a field/array holds the global max.
- **Depth** may reach n → iterative post-order or increase stack for skewed inputs.
- Memory: O(h) stack.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class TreeDP {
    static class TreeNode { int val; TreeNode left, right; TreeNode(int v) { val = v; } }

    /** House Robber III — returns {rob, skip}. LC 337 */
    public int rob(TreeNode root) {
        int[] r = dfs(root);
        return Math.max(r[0], r[1]);
    }
    private int[] dfs(TreeNode n) {
        if (n == null) return new int[]{0, 0};
        int[] L = dfs(n.left), R = dfs(n.right);
        int rob  = n.val + L[1] + R[1];                       // rob me => children must be skipped
        int skip = Math.max(L[0], L[1]) + Math.max(R[0], R[1]);// skip me => children free to choose best
        return new int[]{rob, skip};
    }

    /** Binary Tree Maximum Path Sum. LC 124 — gain from each side, negatives clamped */
    private int best;
    public int maxPathSum(TreeNode root) {
        best = Integer.MIN_VALUE;
        gain(root);
        return best;
    }
    private int gain(TreeNode n) {
        if (n == null) return 0;
        int l = Math.max(0, gain(n.left)), r = Math.max(0, gain(n.right));
        best = Math.max(best, n.val + l + r);                   // path bending at n
        return n.val + Math.max(l, r);                          // extend ONE side upward
    }

    /** Longest Univalue Path. LC 687 */
    private int longest;
    public int longestUnivaluePath(TreeNode root) { longest = 0; arrow(root); return longest; }
    private int arrow(TreeNode n) {
        if (n == null) return 0;
        int l = arrow(n.left), r = arrow(n.right);
        int al = (n.left != null && n.left.val == n.val) ? l + 1 : 0;
        int ar = (n.right != null && n.right.val == n.val) ? r + 1 : 0;
        longest = Math.max(longest, al + ar);
        return Math.max(al, ar);
    }

    /** Binary Tree Cameras — 3 states: 0 needs cover, 1 has camera, 2 covered. LC 968 */
    private int cameras;
    public int minCameraCover(TreeNode root) {
        cameras = 0;
        return (cover(root) == 0 ? 1 : 0) + cameras;           // root might still need a camera
    }
    private int cover(TreeNode n) {
        if (n == null) return 2;                                // null counts as covered
        int l = cover(n.left), r = cover(n.right);
        if (l == 0 || r == 0) { cameras++; return 1; }          // a child is unprotected: place camera here
        if (l == 1 || r == 1) return 2;                         // a child has a camera: I'm covered
        return 0;                                               // children covered but no camera: I need cover
    }

    /** Diameter, Distribute Coins in Binary Tree (LC 979) share the "return surplus up" idea */
    private int moves;
    public int distributeCoins(TreeNode root) { moves = 0; excess(root); return moves; }
    private int excess(TreeNode n) {
        if (n == null) return 0;
        int l = excess(n.left), r = excess(n.right);
        moves += Math.abs(l) + Math.abs(r);                      // coins crossing the edges to children
        return n.val + l + r - 1;                                // surplus (+) or deficit (-) passed to parent
    }
}
```

**Walkthrough highlights**
- **House Robber III:** the pair `{rob, skip}` lets the parent decide without re-traversing. Naive recursion without memo is O(2^h)-ish; returning a pair is O(n).
- **Max Path Sum:** *record* the bent path globally, *return* a straight path upward — the "two answers" pattern from Chapter 4.
- **Cameras (greedy+DP hybrid):** state encoding from the leaves up; placing cameras at *parents of leaves* is optimal.

```mermaid
flowchart BT
    L["leaf: state 0 (needs cover)"] --> P["parent: place camera → state 1"]
    P --> G["grandparent: covered → state 2"]
```

### 5. Complexity
All **O(n)** time, **O(h)** space.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Diameter of Binary Tree (543) • Longest Univalue Path (687) |
| 🟡 | House Robber III (337) • Binary Tree Maximum Path Sum (124) • Distribute Coins in Binary Tree (979) • Longest ZigZag Path in a Binary Tree (1372) • Maximum Average Subtree (1120) |
| 🔴 | Binary Tree Cameras (968) • Sum of Distances in Tree (834, rerooting) • Maximum Sum BST in Binary Tree (1373) • Count Paths With the Given XOR |

> [!warning] Traps
> Negative node values (clamp gains to 0 only for *extending*, not for the node itself) • returning the bent path upward (invalid path) • forgetting the root might still need a camera • `Integer.MIN_VALUE` initialisation.

---

## 11.3 Interval DP - Matrix Chain Multiplication Pattern

### 0. The Evolutionary Journey: From $O(N!)$ Orderings to $O(N^3)$ "Burst LAST" Decoupling
- **Why Naive Backtracking ($O(N!)$) Explodes:** Trying every permutation of $N=300$ balloon pops tries $300!$ states.
- **Why Splitting on FIRST Action Fails DP:** If balloon `k` bursts *first*, `nums[k-1]` and `nums[k+1]` become adjacent — the left `[i..k-1]` and right `[k+1..j]` intervals stop being independent!
- **Last-Action Breakthrough ($O(N^3)$):** Fixing `k` as the **LAST** balloon in `(i, j)` means `nums[i]` and `nums[j]` are GUARANTEED to be its neighbors when it pops, decomposing `[i..j]` cleanly into independent intervals `[i..k]` and `[k..j]` across $O(N^2)$ states $\times$ $O(N)$ split candidates!

### 1. Core Concept and Analogy
> 🎈 **Popping balloons / splitting a rope:** the cost of handling a segment `[i, j]` depends on **where you make the final (or first) split `k`**. Solve all small segments first, then combine them into bigger ones.

```mermaid
flowchart TB
    subgraph Interval["dp[i][j] = best cost for the segment i..j"]
        S["try every split k in [i, j)"] --> C["cost = dp[i][k] + dp[k+1][j] + merge(i,k,j)"]
    end
```
Fill order: **increasing segment length** (len = 1, 2, …, n).

```mermaid
flowchart LR
    A["len 1: diagonal"] --> B["len 2"] --> C["len 3"] --> D["...len n: dp[0][n-1] ← answer"]
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**matrix chain multiplication** / minimum multiplications", "**parenthesise** an expression to minimise/maximise"
> - "**burst balloons**", "**remove boxes**", "**strange printer**" (last action thinking)
> - "**palindrome partitioning II** (min cuts)", "**minimum cost to merge stones / cut a stick**"
> - "**optimal binary search tree**", "**stone game**" (two-player over a range)
> - "**split the array/string into pieces, the cost depends on the interval's content**".
> - Brute force is "**try every split point, recurse on both halves**" → O(2ⁿ) → DP O(n³).
>
> **Key mental trick:** think about the **LAST** action in the interval (last balloon to burst, last cut) → the two sides become independent.

### 3. Java Implementation and Methods
- `int[][] dp = new int[n][n]` (or `n+2` with sentinels for balloons). Loop: `for len, for i, j = i + len - 1, for k`.
- Pad arrays with **sentinel 1s** (Burst Balloons) to avoid boundary conditions.
- Memory O(n²), time O(n³) → n ≤ ~500.
- Use `long` if products overflow.
- Optimisations: Knuth's optimisation (O(n²)) when quadrangle inequality holds; prefix sums for O(1) range costs (merge stones).

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class IntervalDP {

    /** Matrix Chain Multiplication: dims[i-1] x dims[i] is matrix i. Returns min scalar multiplications */
    public int matrixChain(int[] dims) {
        int n = dims.length - 1;                                  // number of matrices
        int[][] dp = new int[n][n];                               // dp[i][i] = 0
        for (int len = 2; len <= n; len++)
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                for (int k = i; k < j; k++) {                     // split between k and k+1
                    int cost = dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1];
                    dp[i][j] = Math.min(dp[i][j], cost);
                }
            }
        return dp[0][n - 1];
    }

    /** Burst Balloons — k is the LAST balloon burst in (i, j). LC 312 */
    public int maxCoins(int[] nums) {
        int n = nums.length;
        int[] a = new int[n + 2];
        a[0] = a[n + 1] = 1;                                      // virtual balloons
        for (int i = 0; i < n; i++) a[i + 1] = nums[i];
        int[][] dp = new int[n + 2][n + 2];                       // dp[i][j]: best for balloons strictly between i and j
        for (int len = 2; len <= n + 1; len++)
            for (int i = 0; i + len <= n + 1; i++) {
                int j = i + len;
                for (int k = i + 1; k < j; k++)
                    dp[i][j] = Math.max(dp[i][j], dp[i][k] + a[i] * a[k] * a[j] + dp[k][j]);
            }
        return dp[0][n + 1];
    }

    /** Palindrome Partitioning II — min cuts. LC 132 (O(n²) with palindrome table) */
    public int minCut(String s) {
        int n = s.length();
        boolean[][] pal = new boolean[n][n];
        for (int i = n - 1; i >= 0; i--)
            for (int j = i; j < n; j++)
                pal[i][j] = s.charAt(i) == s.charAt(j) && (j - i < 2 || pal[i + 1][j - 1]);
        int[] cuts = new int[n];                                   // min cuts for prefix s[0..i]
        for (int i = 0; i < n; i++) {
            if (pal[0][i]) { cuts[i] = 0; continue; }
            cuts[i] = i;                                           // worst: cut between every char
            for (int j = 1; j <= i; j++)
                if (pal[j][i]) cuts[i] = Math.min(cuts[i], cuts[j - 1] + 1);
        }
        return cuts[n - 1];
    }

    /** Minimum Cost to Cut a Stick. LC 1547 */
    public int minCost(int n, int[] cuts) {
        int m = cuts.length;
        int[] c = new int[m + 2];
        System.arraycopy(cuts, 0, c, 1, m);
        c[m + 1] = n;
        Arrays.sort(c);
        int[][] dp = new int[m + 2][m + 2];
        for (int len = 2; len <= m + 1; len++)
            for (int i = 0; i + len <= m + 1; i++) {
                int j = i + len;
                dp[i][j] = Integer.MAX_VALUE;
                for (int k = i + 1; k < j; k++)                    // k = FIRST cut in segment (c[i], c[j])
                    dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k][j] + c[j] - c[i]);
            }
        return dp[0][m + 1];
    }

    /** Stone Game (range game) — minimax interval DP: dp[i][j] = best score difference for current player. LC 877 */
    public boolean stoneGame(int[] piles) {
        int n = piles.length;
        int[][] dp = new int[n][n];
        for (int i = 0; i < n; i++) dp[i][i] = piles[i];
        for (int len = 2; len <= n; len++)
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                dp[i][j] = Math.max(piles[i] - dp[i + 1][j], piles[j] - dp[i][j - 1]);
            }
        return dp[0][n - 1] > 0;
    }

    /** Minimum Score Triangulation of Polygon. LC 1039 */
    public int minScoreTriangulation(int[] v) {
        int n = v.length;
        int[][] dp = new int[n][n];
        for (int len = 3; len <= n; len++)
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                for (int k = i + 1; k < j; k++)
                    dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k][j] + v[i] * v[k] * v[j]);
            }
        return dp[0][n - 1];
    }
}
```

**Walkthrough highlights**
- **Burst balloons — why "last"?** If `k` is the *first* balloon burst, neighbours change and subproblems depend on each other. If `k` is the **last** one in `(i, j)`, its neighbours at that time are exactly `a[i]` and `a[j]`, and left/right sides are independent.
- **MCM:** splitting between `k` and `k+1` costs `dims[i] × dims[k+1] × dims[j+1]` to multiply the two resulting matrices.
- **Order:** dp over *length* ensures `dp[i][k]` and `dp[k+1][j]` (shorter) are ready.
- **Stone game:** store *score difference* so the opponent's best reply is subtracted (minimax in one table).

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| MCM / Burst Balloons / Cut Stick | **O(n³)** | O(n²) |
| Palindrome Partitioning II | O(n²) | O(n²) |
| Stone Game | O(n²) | O(n²) |
| With Knuth optimisation | O(n²) | O(n²) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Palindrome Partitioning II (132) • Stone Game (877) • Unique Binary Search Trees (96, Catalan) • Minimum Score Triangulation of Polygon (1039) |
| 🔴 | Burst Balloons (312) • Minimum Cost to Cut a Stick (1547) • Strange Printer (664) • Remove Boxes (546) • Minimum Cost to Merge Stones (1000) • Predict the Winner (486) |

> [!warning] Traps
> Choosing *first* instead of *last* action (dependent subproblems) • sentinels • loop order (length outermost) • int overflow in products • O(n³) at n > 500 → TLE.

---

## 11.4 Bitmask DP - Subsets as Integers

### 0. The Evolutionary Journey: Compressing Subset State from $O(N!)$ to `int` Bitmask
| Representation for Visited Subset | Time / Transition Cost | Cache Key Cost | Max Feasible $N$ |
|---|---|---|---|
| **Naive Path DFS / Permutations** | $O(N!)$ (re-explores identical suffixes) | Recursion stack | $N \le 10$ |
| **`Set<Integer>` + `Map<Set, Integer>`** | $O(2^N \cdot N)$ transitions, **huge constant** | Allocates `HashSet` + boxed `Integer`s per state! | $N \le 14$ |
| **`boolean[]` + `Arrays.toString()` key** | $O(2^N \cdot N^2)$ | Allocates strings + hashing on every call | $N \le 15$ |
| **32-bit `int` Bitmask `dp[mask][last]`** | **$O(2^N \cdot N)$** (1-cycle bitwise OR transition) | **Zero GC!** Direct primitive array lookup | **$N \le 20\text{--}22$** |

```java
// Transition comparison for Subset TSP:
// Naive:   visited.add(nxt); ans = ...; visited.remove(nxt); // Set hashing + boxing on EVERY transition!
// Bitmask: if ((mask & (1 << nxt)) == 0) dp[mask | (1 << nxt)][nxt] = Math.min(...); // 1 array lookup!
```

### 1. Core Concept and Analogy
> 💡 **A row of light switches = a subset.** An `n`-bit integer encodes which of `n` items are "on" (visited/used/assigned). DP over these masks lets you solve *"best ordering / assignment of ≤ 20 things"* in `O(2ⁿ·n)` instead of `O(n!)`.

```mermaid
flowchart LR
    m0["000 = {}"] --> m1["001 = {A}"]
    m0 --> m2["010 = {B}"]
    m0 --> m3["100 = {C}"]
    m1 --> m5["011 = {A,B}"]
    m1 --> m6["101 = {A,C}"]
    m2 --> m5
    m2 --> m7["110 = {B,C}"]
    m3 --> m6
    m3 --> m7
    m5 --> m8["111 = {A,B,C}"]
    m6 --> m8
    m7 --> m8
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**n ≤ 20**" (or up to ~23) with "**visit every node once**" → **Traveling Salesperson / Hamiltonian**
> - "**assign n tasks/people** to n slots with costs", "**minimum cost matching**"
> - "**partition into k groups** with equal sum" (n ≤ 16), "**fair distribution of cookies**", "**can I win** (game with choosing numbers without replacement)"
> - "**shortest path visiting all nodes**" (BFS over `(node, mask)`), "**smallest sufficient team**" (skills as bits)
> - "**count subsets with property**", "**maximum compatible set**", "**profile DP** on broken grids (tiling)"
> - The state needs "**which items are already used**".

### 3. Java Implementation and Methods
- State: `dp[mask][last]` (TSP) or `dp[mask]` (assignment). Memory `2ⁿ × n` ints: n=20 → 20M ints ≈ **80 MB** (use `int`, or compress to `dp[mask]` when `last` isn't needed).
- Iterate masks increasing (submasks are smaller numerically).
- **Bit idioms:** test `(mask >> i) & 1`, add `mask | (1 << i)`, remove `mask & ~(1 << i)`, popcount `Integer.bitCount(mask)`, lowest bit `mask & -mask`.
- **Submask enumeration:** `for (int sub = mask; sub > 0; sub = (sub - 1) & mask)` → total `3ⁿ` over all masks.
- Use `1 << n` with `n ≤ 30` (for `int`) else `1L << n`.

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class BitmaskDP {

    /** Traveling Salesperson — shortest tour visiting all cities exactly once, return to 0.
     *  dp[mask][i] = min cost having visited `mask`, currently at city i. O(2^n * n^2) */
    public int tsp(int[][] dist) {
        int n = dist.length, INF = Integer.MAX_VALUE / 2;
        int[][] dp = new int[1 << n][n];
        for (int[] row : dp) Arrays.fill(row, INF);
        dp[1][0] = 0;                                               // start at city 0 with only city 0 visited
        for (int mask = 1; mask < (1 << n); mask++) {
            if ((mask & 1) == 0) continue;                           // tours always include city 0
            for (int last = 0; last < n; last++) {
                if ((mask & (1 << last)) == 0 || dp[mask][last] >= INF) continue;
                for (int next = 0; next < n; next++) {
                    if ((mask & (1 << next)) != 0) continue;         // already visited
                    int nm = mask | (1 << next);
                    dp[nm][next] = Math.min(dp[nm][next], dp[mask][last] + dist[last][next]);
                }
            }
        }
        int full = (1 << n) - 1, best = INF;
        for (int last = 1; last < n; last++)
            best = Math.min(best, dp[full][last] + dist[last][0]);   // return home
        return best;
    }

    /** Shortest Path Visiting All Nodes — BFS on (node, mask). LC 847 */
    public int shortestPathLength(int[][] graph) {
        int n = graph.length, full = (1 << n) - 1;
        boolean[][] seen = new boolean[n][1 << n];
        Queue<int[]> q = new ArrayDeque<>();
        for (int i = 0; i < n; i++) { q.offer(new int[]{i, 1 << i}); seen[i][1 << i] = true; }  // multi-source
        int steps = 0;
        while (!q.isEmpty()) {
            for (int sz = q.size(); sz > 0; sz--) {
                int[] cur = q.poll();
                if (cur[1] == full) return steps;
                for (int nb : graph[cur[0]]) {
                    int nm = cur[1] | (1 << nb);
                    if (!seen[nb][nm]) { seen[nb][nm] = true; q.offer(new int[]{nb, nm}); }
                }
            }
            steps++;
        }
        return -1;
    }

    /** Partition to K Equal Sum Subsets — dp[mask] = sum in the current (partial) bucket. LC 698 */
    public boolean canPartitionKSubsets(int[] nums, int k) {
        int sum = Arrays.stream(nums).sum();
        if (sum % k != 0) return false;
        int target = sum / k, n = nums.length;
        int[] dp = new int[1 << n];                                  // remaining/current fill of the unfinished bucket, -1 = unreachable
        Arrays.fill(dp, -1);
        dp[0] = 0;
        for (int mask = 0; mask < (1 << n); mask++) {
            if (dp[mask] == -1) continue;
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) != 0 || dp[mask] + nums[i] > target) continue;
                dp[mask | (1 << i)] = (dp[mask] + nums[i]) % target;   // wrap to 0 when a bucket completes
            }
        }
        return dp[(1 << n) - 1] == 0;
    }

    /** Minimum Cost Assignment: assign person i (processed in popcount order) to a distinct job. O(2^n * n) */
    public int assignmentMinCost(int[][] cost) {
        int n = cost.length, INF = Integer.MAX_VALUE / 2;
        int[] dp = new int[1 << n];
        Arrays.fill(dp, INF);
        dp[0] = 0;
        for (int mask = 0; mask < (1 << n); mask++) {
            int person = Integer.bitCount(mask);                      // next person to assign
            if (person >= n || dp[mask] >= INF) continue;
            for (int job = 0; job < n; job++)
                if ((mask & (1 << job)) == 0)
                    dp[mask | (1 << job)] = Math.min(dp[mask | (1 << job)], dp[mask] + cost[person][job]);
        }
        return dp[(1 << n) - 1];
    }

    /** Can I Win — game state = set of chosen numbers. LC 464 */
    private Boolean[] memo;
    public boolean canIWin(int maxChoosable, int desiredTotal) {
        if (desiredTotal <= 0) return true;
        if (maxChoosable * (maxChoosable + 1) / 2 < desiredTotal) return false;
        memo = new Boolean[1 << maxChoosable];
        return win(maxChoosable, desiredTotal, 0);
    }
    private boolean win(int max, int remain, int used) {
        if (memo[used] != null) return memo[used];
        for (int i = 1; i <= max; i++) {
            int bit = 1 << (i - 1);
            if ((used & bit) != 0) continue;
            if (i >= remain || !win(max, remain - i, used | bit)) return memo[used] = true;   // win now or force opponent to lose
        }
        return memo[used] = false;
    }

    /** Smallest Sufficient Team — skills as bits. LC 1125 */
    public int[] smallestSufficientTeam(String[] req, List<List<String>> people) {
        int n = req.length, full = (1 << n) - 1;
        Map<String, Integer> idx = new HashMap<>();
        for (int i = 0; i < n; i++) idx.put(req[i], i);
        int[] pm = new int[people.size()];
        for (int i = 0; i < pm.length; i++) for (String s : people.get(i)) pm[i] |= 1 << idx.get(s);
        long[] dp = new long[1 << n];                                 // bitmask of chosen people (≤ 60 people for long)
        int[] size = new int[1 << n];
        Arrays.fill(size, Integer.MAX_VALUE);
        size[0] = 0;
        for (int mask = 0; mask <= full; mask++) {
            if (size[mask] == Integer.MAX_VALUE) continue;
            for (int p = 0; p < pm.length; p++) {
                int nm = mask | pm[p];
                if (size[mask] + 1 < size[nm]) { size[nm] = size[mask] + 1; dp[nm] = dp[mask] | (1L << p); }
            }
        }
        long team = dp[full];
        int[] res = new int[size[full]]; int c = 0;
        for (int i = 0; i < pm.length; i++) if ((team >> i & 1) == 1) res[c++] = i;
        return res;
    }

    /** Submask enumeration demo: count subsets of `mask` — total work over all masks is 3^n */
    public void enumerateSubmasks(int mask) {
        for (int sub = mask; sub > 0; sub = (sub - 1) & mask) { /* process sub */ }
        /* don't forget sub = 0 (empty subset) if needed */
    }
}
```

**Walkthrough highlights**
- **TSP:** state = `(visited set, current city)`. Transition = move to an unvisited city. `O(2ⁿ · n²)` vs `O(n!)` — for n = 20, 4·10⁸ vs 2.4·10¹⁸.
- **Assignment:** `popcount(mask)` tells you which person to assign next → no extra dimension.
- **K-subsets:** `dp[mask] = current fill (mod target)` elegantly handles "start new bucket when full".
- **Can I Win:** the `used` bitmask fully determines the game state (since `remain` = desired − sum(used)).
- **Submask enumeration:** `(sub − 1) & mask` walks every subset in decreasing order.

```mermaid
flowchart TB
    S0["dp[0001][0] = 0 (at city 0)"] --> S1["visit 2 → dp[0101][2] = d(0,2)"]
    S0 --> S2["visit 1 → dp[0011][1] = d(0,1)"]
    S1 --> S3["visit 1 → dp[0111][1]"]
    S2 --> S3
```

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| TSP (Held–Karp) | O(2ⁿ·n²) | O(2ⁿ·n) |
| Assignment DP | O(2ⁿ·n) | O(2ⁿ) |
| Subset partitions with submasks | O(3ⁿ) | O(2ⁿ) |
| BFS `(node, mask)` | O(2ⁿ·n·deg) | O(2ⁿ·n) |

Limits: n ≤ 20–22 in 1 s (memory ~ 2ⁿ ints). For n up to ~40, consider **meet-in-the-middle**.

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟡 | Maximum Product of Word Lengths (318) • Subsets (78, bitmask) • Can I Win (464) • Partition to K Equal Sum Subsets (698) |
| 🔴 | Shortest Path Visiting All Nodes (847) • Smallest Sufficient Team (1125) • Minimum Number of Work Sessions to Finish the Tasks (1986) • Find Minimum Time to Finish All Jobs (1723) • Number of Ways to Wear Different Hats (1434) • Fair Distribution of Cookies (2305) • Parallel Courses II (1494) • Distribute Repeating Integers (1655) |

> [!warning] Traps & Edge Cases
> `1 << n` overflow beyond 30 → `1L` • memory: `2ⁿ × n` ints • forgetting to include the *return trip* in TSP • iterating masks in the wrong order • forgetting `sub = 0` when enumerating submasks • memoising with `Integer[]` vs `Boolean[]` null semantics.

---

## Chapter 11 Self-Test
- [ ] Derive LCS and edit-distance recurrences from scratch.
- [ ] Why do we think about the **last** balloon in Burst Balloons?
- [ ] Solve House Robber III returning `[rob, skip]`.
- [ ] Explain TSP's state and why it's `O(2ⁿ·n²)`.
- [ ] Which DP families apply to each: `n ≤ 20`, `n ≤ 500`, `n ≤ 5000`, `n ≤ 10⁵`?

---

# Chapter 12 - Binary Search and Sorting (Added Chapter)

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] Why this chapter was added
> Your syllabus covered almost every major pattern except the one that appears in **~6–10 % of interviews**: [[#12.1 Binary Search - Templates and Variants|Binary Search]] — especially [[#12.2 Binary Search on Answer|Binary Search on Answer]] — plus sorting internals and Quickselect. Several earlier chapters (Top-K, intervals, LIS) already lean on it.

## 12.1 Binary Search - Templates and Variants

### 0. The Evolutionary Journey: Linear Scan → Index Binary Search → Binary Search on Answer
```mermaid
flowchart LR
    LS["Linear Search O(N)"] -->|"Sorted input array"| IBS["Index Binary Search O(log N)"]
    IBS -->|"Generalized to ANY monotone F..F..T..T predicate"| BSA["Binary Search on Answer Space O(N log(hi - lo))"]
```
- **Stage 1 (`O(N)` Linear Scan):** Checks every candidate sequentially without exploiting order.
- **Stage 2 (`O(log N)` Index Binary Search):** Halves a concrete sorted array (`lowerBound` / `upperBound` / rotated sorted array).
- **Stage 3 (`O(N log(Range))` Binary Search on Answer):** Even when **no sorted array exists in the input** (e.g., Koko Eating Bananas, Split Array Largest Sum), the **output answer space** `[minAns, maxAns]` is monotone (`isFeasible(x)` transitions monotonically `false -> true`), letting Binary Search binary-search the *answer* while a greedy linear helper checks feasibility!

### 1. Core Concept and Analogy
> 📖 **Finding a word in a dictionary:** open the middle; if your word comes earlier, discard the right half, else the left. Each step halves the search space → `log₂ n` steps (a billion items need ≈ 30 steps).

The real generalisation: binary search works on **any monotone predicate** `f(x)` that is `false … false true … true`. You are finding the **first `true`** (or last `false`).

```mermaid
flowchart LR
    subgraph Predicate["monotone predicate over the search space"]
        f1["F"] --- f2["F"] --- f3["F"] --- f4["F"] --- t1["T"] --- t2["T"] --- t3["T"]
    end
    f4 -. "lo moves here" .-> t1
    t1 -. "answer = first T" .-> t1
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> | Signal | Technique |
> |---|---|
> | "**sorted array**", "find target", "insert position", "first/last occurrence", "count occurrences" | Classic / lower-bound / upper-bound |
> | "**rotated sorted array**", "find minimum in rotated", "peak element", "mountain array" | Binary search with a **half-sorted** check |
> | "**minimise the maximum** / **maximise the minimum**", "**smallest/largest value such that** a condition holds" | **[[#12.2 Binary Search on Answer\|Binary Search on Answer]]** |
> | "**minimum capacity / speed / days / time**" (ship packages, Koko bananas, split array largest sum) | Search on answer + greedy feasibility check |
> | "**kth smallest** in sorted matrix / multiplication table / pair distances" | Search on value + count ≤ mid |
> | "**sqrt(x)**, **nth root**, floating point answers with tolerance" | Binary search on real numbers (fixed iterations) |
> | n ≤ 10⁵–10⁹ and brute-force check is O(n) | O(n log range) |

### 3. Java Implementation and Methods
> [!info] Java API
> - `Arrays.binarySearch(int[] a, int key)` → index if found, else `-(insertionPoint) - 1`. With **duplicates**, returns *any* matching index.
> - `Collections.binarySearch(list, key)` — same semantics (O(log n) only for `RandomAccess` lists such as `ArrayList`).
> - `TreeMap.floorKey / ceilingKey / lowerKey / higherKey` — O(log n) order queries.

**Two bullet-proof templates** (memorise these; mixing styles causes off-by-one bugs):

```mermaid
flowchart TD
    A["Template A: first index where pred(i) is true"] --> B["lo = 0, hi = n  (hi is one past the end)"]
    B --> C{"lo < hi"}
    C -- yes --> D["mid = lo + (hi - lo) / 2"]
    D --> E{"pred(mid)?"}
    E -- true --> F["hi = mid"]
    E -- false --> G["lo = mid + 1"]
    F --> C
    G --> C
    C -- no --> H["answer = lo (may equal n = not found)"]
```

### 4. Clean Code and Walkthrough
```java
import java.util.*;

public class BinarySearchPatterns {

    /** Lower bound: first index with a[i] >= target (n if none). The workhorse. */
    public int lowerBound(int[] a, int target) {
        int lo = 0, hi = a.length;                        // half-open [lo, hi)
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;                 // overflow-safe
            if (a[mid] >= target) hi = mid;               // mid could be the answer: keep it
            else lo = mid + 1;                            // mid is too small: discard it
        }
        return lo;
    }
    /** Upper bound: first index with a[i] > target */
    public int upperBound(int[] a, int target) {
        int lo = 0, hi = a.length;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] > target) hi = mid; else lo = mid + 1;
        }
        return lo;
    }

    /** Find First and Last Position of Element. LC 34 */
    public int[] searchRange(int[] nums, int target) {
        int first = lowerBound(nums, target);
        if (first == nums.length || nums[first] != target) return new int[]{-1, -1};
        return new int[]{first, upperBound(nums, target) - 1};
    }

    /** Classic exact search (closed interval template). LC 704 */
    public int search(int[] a, int target) {
        int lo = 0, hi = a.length - 1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] == target) return mid;
            if (a[mid] < target) lo = mid + 1; else hi = mid - 1;
        }
        return -1;
    }

    /** Search in Rotated Sorted Array (distinct). LC 33 — one half is always sorted */
    public int searchRotated(int[] a, int target) {
        int lo = 0, hi = a.length - 1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] == target) return mid;
            if (a[lo] <= a[mid]) {                                         // left half sorted
                if (a[lo] <= target && target < a[mid]) hi = mid - 1; else lo = mid + 1;
            } else {                                                       // right half sorted
                if (a[mid] < target && target <= a[hi]) lo = mid + 1; else hi = mid - 1;
            }
        }
        return -1;
    }

    /** Find Minimum in Rotated Sorted Array. LC 153 — compare mid with the right end */
    public int findMin(int[] a) {
        int lo = 0, hi = a.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] > a[hi]) lo = mid + 1;                              // min is to the right
            else hi = mid;                                                 // mid may be the min
        }
        return a[lo];
    }

    /** Find Peak Element. LC 162 — follow the uphill slope */
    public int findPeakElement(int[] a) {
        int lo = 0, hi = a.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] < a[mid + 1]) lo = mid + 1; else hi = mid;
        }
        return lo;
    }

    /** Median of Two Sorted Arrays — O(log(min(m,n))) partition search. LC 4 */
    public double findMedianSortedArrays(int[] A, int[] B) {
        if (A.length > B.length) return findMedianSortedArrays(B, A);       // binary search the shorter
        int m = A.length, n = B.length, half = (m + n + 1) / 2;
        int lo = 0, hi = m;
        while (lo <= hi) {
            int i = lo + (hi - lo) / 2, j = half - i;                        // i from A, j from B on the left side
            int aL = i == 0 ? Integer.MIN_VALUE : A[i - 1], aR = i == m ? Integer.MAX_VALUE : A[i];
            int bL = j == 0 ? Integer.MIN_VALUE : B[j - 1], bR = j == n ? Integer.MAX_VALUE : B[j];
            if (aL <= bR && bL <= aR) {                                      // correct partition
                if (((m + n) & 1) == 1) return Math.max(aL, bL);
                return (Math.max(aL, bL) + (long) Math.min(aR, bR)) / 2.0;
            }
            if (aL > bR) hi = i - 1; else lo = i + 1;
        }
        throw new IllegalArgumentException();
    }

    /** Sqrt(x) — integer binary search with long to avoid overflow. LC 69 */
    public int mySqrt(int x) {
        long lo = 0, hi = x;
        while (lo < hi) {
            long mid = lo + (hi - lo + 1) / 2;                               // UPPER mid when moving lo = mid
            if (mid * mid <= x) lo = mid; else hi = mid - 1;
        }
        return (int) lo;
    }
}
```

**Walkthrough highlights**
- **Half-open `[lo, hi)` + `hi = mid`** is the lower-bound template; always converges because `mid < hi`. If you ever write `lo = mid`, use **upper mid** (`lo + (hi - lo + 1) / 2`) or you loop forever (see `mySqrt`).
- **Rotated array:** at least one half `[lo..mid]` or `[mid..hi]` is sorted; test whether the target lies in the sorted half.
- **Find min:** compare `a[mid]` to `a[hi]`, not `a[lo]` (robust for non-rotated arrays).
- **Median of two arrays:** binary search the *partition* of the smaller array; validity ⇔ `aL ≤ bR` and `bL ≤ aR`.

---

## 12.2 Binary Search on Answer

### 0. The Evolutionary Journey: Linear Answer Search $O(N \cdot R)$ vs. Monotonic Binary Probe $O(N \log R)$
- **Naive Guess Scan ($O(N \cdot R)$):** Testing `for (int cap = maxWeight; cap <= totalWeight; cap++) if (canShip(cap)) return cap;` works for tiny weights ($R \le 10^3$), **but fails completely when capacities reach $10^9$** ($10^5 \times 10^9 = 10^{14}$ operations).
- **Binary Search Leap ($O(N \log R)$):** Because `canShip(x)` stays monotonically `false, false, ..., true, true`, replacing the linear sweep over `[lo, hi]` with Binary Search drops $10^9$ guesses down to **$\le 30$ calls** of the linear feasibility checker!

### 1. Core Concept and Analogy
> 🚢 **"What's the smallest ship capacity that moves all packages in D days?"** You can't compute it directly, but you *can* test any guess: "Does capacity 20 work?" (a greedy simulation). Feasibility is **monotone** (if 20 works, 21 works) → binary search the capacity itself.

```mermaid
flowchart LR
    G["guess x"] --> C{"feasible(x)? (greedy O(n))"}
    C -- yes --> L["try smaller: hi = x"]
    C -- no --> R["need bigger: lo = x + 1"]
    L --> G
    R --> G
```

### 2. Pattern Recognition
> [!tip] Pattern Match
> "**minimum possible maximum**" (split array largest sum, painters partition), "**minimum speed / capacity / time** to finish within a limit", "**maximum possible minimum distance**" (aggressive cows, magnetic force), "**smallest divisor given threshold**", "**kth smallest** via counting ≤ x", "**allocate books / pages**". The answer is a number in a known `[lo, hi]` range and a **feasibility check is easy**.

**Setting the range:** `lo` = smallest conceivable answer (e.g., `max(weights)`), `hi` = largest (e.g., `sum(weights)`).

### 3-4. Code and Walkthrough
```java
import java.util.*;

public class BinarySearchOnAnswer {

    /** Capacity To Ship Packages Within D Days. LC 1011 */
    public int shipWithinDays(int[] weights, int days) {
        int lo = 0, hi = 0;
        for (int w : weights) { lo = Math.max(lo, w); hi += w; }             // [max single, total]
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (canShip(weights, days, mid)) hi = mid; else lo = mid + 1;     // minimise => feasible goes left
        }
        return lo;
    }
    private boolean canShip(int[] w, int days, int cap) {
        int need = 1, load = 0;
        for (int x : w) {
            if (load + x > cap) { need++; load = 0; }                          // start a new day
            load += x;
        }
        return need <= days;
    }

    /** Koko Eating Bananas. LC 875 */
    public int minEatingSpeed(int[] piles, int h) {
        int lo = 1, hi = Arrays.stream(piles).max().getAsInt();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long hours = 0;
            for (int p : piles) hours += (p + mid - 1) / mid;                  // ceil(p / mid) without floating point
            if (hours <= h) hi = mid; else lo = mid + 1;
        }
        return lo;
    }

    /** Split Array Largest Sum. LC 410 — minimise the maximum subarray sum */
    public int splitArray(int[] nums, int k) {
        int lo = 0, hi = 0;
        for (int x : nums) { lo = Math.max(lo, x); hi += x; }
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            int parts = 1, sum = 0;
            for (int x : nums) { if (sum + x > mid) { parts++; sum = 0; } sum += x; }
            if (parts <= k) hi = mid; else lo = mid + 1;
        }
        return lo;
    }

    /** Magnetic Force Between Two Balls / Aggressive Cows. LC 1552 — MAXIMISE the minimum */
    public int maxDistance(int[] position, int m) {
        Arrays.sort(position);
        int lo = 1, hi = position[position.length - 1] - position[0];
        while (lo < hi) {
            int mid = lo + (hi - lo + 1) / 2;                                   // upper mid since lo = mid
            if (canPlace(position, m, mid)) lo = mid; else hi = mid - 1;
        }
        return lo;
    }
    private boolean canPlace(int[] pos, int m, int gap) {
        int count = 1, last = pos[0];
        for (int i = 1; i < pos.length; i++)
            if (pos[i] - last >= gap) { count++; last = pos[i]; }
        return count >= m;
    }

    /** Kth Smallest Element in a Sorted Matrix — binary search on VALUE. LC 378 */
    public int kthSmallest(int[][] matrix, int k) {
        int n = matrix.length, lo = matrix[0][0], hi = matrix[n - 1][n - 1];
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (countLE(matrix, mid) >= k) hi = mid; else lo = mid + 1;
        }
        return lo;
    }
    private int countLE(int[][] m, int x) {                                     // staircase walk O(n)
        int n = m.length, r = n - 1, c = 0, cnt = 0;
        while (r >= 0 && c < n) {
            if (m[r][c] <= x) { cnt += r + 1; c++; } else r--;
        }
        return cnt;
    }

    /** Find the Smallest Divisor Given a Threshold. LC 1283 */
    public int smallestDivisor(int[] nums, int threshold) {
        int lo = 1, hi = Arrays.stream(nums).max().getAsInt();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long sum = 0;
            for (int x : nums) sum += (x + mid - 1) / mid;
            if (sum <= threshold) hi = mid; else lo = mid + 1;
        }
        return lo;
    }

    /** Real-valued search: sqrt with precision (fixed iteration count avoids epsilon traps) */
    public double sqrt(double x) {
        double lo = 0, hi = Math.max(1, x);
        for (int i = 0; i < 100; i++) {
            double mid = (lo + hi) / 2;
            if (mid * mid <= x) lo = mid; else hi = mid;
        }
        return lo;
    }
}
```

**Walkthrough highlights**
- **Template choice:** *minimise* → feasible side is the right side of the predicate → `hi = mid` (lower mid). *Maximise* → `lo = mid` with **upper mid**.
- The feasibility function is usually a **greedy O(n)** → total **O(n log(range))**.
- `ceil(p / mid)` as `(p + mid - 1) / mid` avoids floating point and is exact for positive ints.
- For the sorted matrix, the search space is **values**, not indices; `countLE` counts elements ≤ `mid`.

```mermaid
flowchart LR
    subgraph minimise["Minimise the maximum"]
        a1["too small: infeasible"] --> a2["...first feasible = ANSWER"] --> a3["larger: feasible"]
    end
    subgraph maximise["Maximise the minimum"]
        b1["small: feasible"] --> b2["LAST feasible = ANSWER"] --> b3["larger: infeasible"]
    end
```

### 5. Complexity
| Problem | Time | Space |
|---|---|---|
| Classic / lower bound | O(log n) | O(1) |
| Search on answer | **O(n · log(range))** | O(1) |
| Median of two arrays | O(log min(m,n)) | O(1) |
| Kth in sorted matrix (value search) | O(n · log(range)) | O(1) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Binary Search (704) • Search Insert Position (35) • Sqrt(x) (69) • First Bad Version (278) • Valid Perfect Square (367) |
| 🟡 | Find First and Last Position (34) • Search in Rotated Sorted Array (33) • Find Minimum in Rotated Sorted Array (153) • Find Peak Element (162) • Koko Eating Bananas (875) • Capacity To Ship Packages (1011) • Search a 2D Matrix (74) • Time Based Key-Value Store (981) • Kth Smallest in a Sorted Matrix (378) |
| 🔴 | Median of Two Sorted Arrays (4) • Split Array Largest Sum (410) • Find K-th Smallest Pair Distance (719) • Minimize Max Distance to Gas Station (774) • Search in Rotated Sorted Array II (81, duplicates) • Magnetic Force Between Two Balls (1552) |

> [!warning] Traps & Edge Cases
> - `(lo + hi) / 2` overflow → `lo + (hi - lo) / 2`.
> - Infinite loop: `lo = mid` with lower mid.
> - Off-by-one between `<` / `<=` and `hi = n` vs `n - 1` (pick **one** template).
> - Rotated arrays with **duplicates** degrade to O(n) worst-case (`a[lo] == a[mid] == a[hi]` → shrink both ends).
> - Search-on-answer: wrong bounds (`lo` too high eliminates the true answer) or non-monotone predicate.
> - Floating-point: use a **fixed number of iterations** instead of `while (hi - lo > eps)`.

---

## 12.3 Sorting Internals and Quickselect

### 0. The Evolutionary Journey: Breaking Past $O(N^2)$ and Escaping the $\Omega(N \log N)$ Wall
```mermaid
flowchart LR
    QS["Quadratic Sorts: Insertion / Selection O(N^2)"] -->|"Bottleneck: Swaps/compares adjacent pairs only"| CS["Comparison Sorts: MergeSort / Dual-Pivot QuickSort / TimSort O(N log N)"]
    CS -->|"Mathematical Proof: Comparison decision tree >= log2(N!) = Omega(N log N)"| NCS["Non-Comparison Sorts: Counting / Radix O(N + K) on bounded keys"]
    CS -->|"Only need Kth element instead of full sort?"| QSEL["Quickselect: 1-sided partition O(N) expected"]
```
- **Why Insertion Sort still matters inside TimSort & Dual-Pivot QuickSort:** Despite $\Theta(N^2)$ asymptotics, Insertion Sort executes tight branch-predicted inner loops on contiguous L1 cache and runs in **$O(N)$ on nearly sorted inputs**, beating $O(N \log N)$ overhead for tiny subarrays ($N \le 32\text{--}44$).
- **Why Comparison Sorts Hit $\Omega(N \log N)$:** Every pairwise comparison yields 1 bit of information to distinguish $N!$ permutations, requiring at least $\log_2(N!) \approx N \log_2 N$ comparisons. Only by inspecting digit/value structure (**Counting / Radix / Bucket Sort**) or solving for only one side (**Quickselect**) can you achieve $O(N)$.
- **Why JDK Split `Arrays.sort` into Two Engines:** Primitive arrays (`int[]`) cannot distinguish equal integers visually, so stability isn't needed → **Dual-Pivot Quicksort** sorts in-place (`O(1)` aux space), switches to **Insertion Sort** below $N < 44$ for branchless L1 cache speed, and falls back to **HeapSort** if recursion depth grows unhealthy (preventing adversarial $O(N^2)$). Object arrays (`T[]`) *need* stability for multi-key sorts → **TimSort** merges natural ascending/descending runs, achieving **$O(N)$** on nearly sorted real-world data!

### 1. Core Concept and Analogy
> 🗂️ **Sorting a deck of cards:** *Insertion* (pick up one by one, slot into place), *Merge* (split the pile, sort halves, interleave), *Quick* (pick a pivot card, everything smaller left, larger right, recurse).

```mermaid
flowchart TB
    subgraph MS["Merge sort"]
        m1["[5 2 4 1]"] --> m2["[5 2]"] & m3["[4 1]"]
        m2 --> m4["[5]"] & m5["[2]"]
        m3 --> m6["[4]"] & m7["[1]"]
        m4 & m5 --> m8["[2 5]"]
        m6 & m7 --> m9["[1 4]"]
        m8 & m9 --> m10["[1 2 4 5]"]
    end
```

| Algorithm | Best | Average | Worst | Space | Stable | Notes |
|---|---|---|---|---|---|---|
| Insertion | n | n² | n² | 1 | ✅ | great for tiny / nearly-sorted arrays |
| Merge | n log n | n log n | n log n | n | ✅ | linked lists, counting inversions, external sort |
| Quick | n log n | n log n | n² | log n | ❌ | fastest in practice; randomise pivot |
| Heap | n log n | n log n | n log n | 1 | ❌ | in-place, worst-case guarantee |
| Counting / Radix / Bucket | n + k | n + k | n + k | k | ✅ | when keys are small ints / bounded |

> [!info] What Java actually does
> - `Arrays.sort(int[]/long[]/char[]...)` → **Dual-Pivot Quicksort** (O(n log n) typical; O(n²) adversarial worst case is guarded against in recent JDKs by falling back to heap sort).
> - `Arrays.sort(Object[]/T[], cmp)` and `Collections.sort` → **TimSort** (merge + insertion hybrid): **stable**, O(n) on already-sorted runs, worst-case O(n log n).
> - `Arrays.parallelSort` → fork/join merge sort for large arrays.
> - Stability matters when sorting by multiple keys in passes or sorting objects with equal keys.

### 2. Pattern Recognition
> [!tip] Pattern Match
> - "**kth largest/smallest** in an unsorted array, expected O(n)" → **Quickselect**
> - "**count inversions / reverse pairs / smaller elements to the right**" → **merge sort** with counting (or BIT)
> - "**sort colours / values in {0,1,2}**" → Dutch flag; "**small integer range**" → counting sort
> - "**sort linked list in O(n log n), O(1) space**" → bottom-up merge sort
> - "**custom ordering**" (largest number, meeting times) → `Comparator`
> - "**nearly sorted** array / k-sorted" → heap of size k+1 or insertion sort
> - Sorting as a **preprocessing step** that enables [[#1.3 Two Pointers Pattern|Two Pointers]], greedy, or binary search.

### 3-4. Code and Walkthrough
```java
import java.util.*;

public class SortingPatterns {

    /** Merge sort that also counts inversions (pairs i<j with a[i] > a[j]). O(n log n) */
    public long countInversions(int[] a) {
        return sortCount(a, new int[a.length], 0, a.length - 1);
    }
    private long sortCount(int[] a, int[] tmp, int lo, int hi) {
        if (lo >= hi) return 0;
        int mid = lo + (hi - lo) / 2;
        long inv = sortCount(a, tmp, lo, mid) + sortCount(a, tmp, mid + 1, hi);
        int i = lo, j = mid + 1, k = lo;
        while (i <= mid && j <= hi) {
            if (a[i] <= a[j]) tmp[k++] = a[i++];
            else { tmp[k++] = a[j++]; inv += mid - i + 1; }          // a[i..mid] are ALL greater than a[j]
        }
        while (i <= mid) tmp[k++] = a[i++];
        while (j <= hi) tmp[k++] = a[j++];
        System.arraycopy(tmp, lo, a, lo, hi - lo + 1);
        return inv;
    }

    /** Quickselect — k-th largest in expected O(n). LC 215. Lomuto partition + random pivot */
    private final Random rng = new Random();
    public int findKthLargest(int[] nums, int k) {
        int target = nums.length - k;                                  // index in ascending order
        int lo = 0, hi = nums.length - 1;
        while (lo < hi) {
            int p = partition(nums, lo, hi);
            if (p == target) return nums[p];
            if (p < target) lo = p + 1; else hi = p - 1;               // only recurse into ONE side
        }
        return nums[lo];
    }
    private int partition(int[] a, int lo, int hi) {
        swap(a, lo + rng.nextInt(hi - lo + 1), hi);                    // random pivot defeats adversarial input
        int pivot = a[hi], store = lo;
        for (int i = lo; i < hi; i++) if (a[i] < pivot) swap(a, i, store++);
        swap(a, store, hi);
        return store;                                                  // pivot's final sorted position
    }
    private void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    /** Counting sort for small non-negative ints. O(n + k) */
    public int[] countingSort(int[] a, int maxVal) {
        int[] cnt = new int[maxVal + 1];
        for (int x : a) cnt[x]++;
        int idx = 0;
        for (int v = 0; v <= maxVal; v++) while (cnt[v]-- > 0) a[idx++] = v;
        return a;
    }

    /** Sort List — bottom-up merge sort, O(1) extra space. LC 148 (top-down shown for brevity) */
    static class ListNode { int val; ListNode next; ListNode(int v) { val = v; } }
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode slow = head, fast = head.next;
        while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
        ListNode right = slow.next; slow.next = null;                   // split
        return merge(sortList(head), sortList(right));
    }
    private ListNode merge(ListNode a, ListNode b) {
        ListNode dummy = new ListNode(0), t = dummy;
        while (a != null && b != null) {
            if (a.val <= b.val) { t.next = a; a = a.next; } else { t.next = b; b = b.next; }
            t = t.next;
        }
        t.next = a != null ? a : b;
        return dummy.next;
    }

    /** Reverse Pairs (i<j, a[i] > 2*a[j]) — merge sort with a two-pointer count BEFORE merging. LC 493 */
    public int reversePairs(int[] nums) { return rp(nums, 0, nums.length - 1); }
    private int rp(int[] a, int lo, int hi) {
        if (lo >= hi) return 0;
        int mid = lo + (hi - lo) / 2, cnt = rp(a, lo, mid) + rp(a, mid + 1, hi);
        for (int i = lo, j = mid + 1; i <= mid; i++) {
            while (j <= hi && (long) a[i] > 2L * a[j]) j++;            // j only moves forward => O(n)
            cnt += j - (mid + 1);
        }
        Arrays.sort(a, lo, hi + 1);                                     // simple merge step (n log n per level -> n log² n)
        return cnt;
    }

    /** Sorting with Comparator chains — multi-key sort */
    public void multiKeyDemo(String[][] people) {                       // sort by age desc, then name asc
        Arrays.sort(people, Comparator
                .<String[]>comparingInt(p -> -Integer.parseInt(p[1]))
                .thenComparing(p -> p[0]));
    }
}
```

**Walkthrough highlights**
- **Inversion counting:** when `a[j] < a[i]`, *every* remaining element in the left half (`a[i..mid]`) is also greater than `a[j]` (left half is sorted) → add `mid - i + 1` at once.
- **Quickselect:** like quicksort but **recurse into only one side** → expected `n + n/2 + n/4 … = 2n` = O(n); random pivot prevents the O(n²) worst case on sorted input.
- **Reverse pairs:** count *before* merging, using a monotone two-pointer over the two sorted halves.

### 5. Complexity
| Task | Time | Space |
|---|---|---|
| Sort (comparison-based) | O(n log n) lower bound | varies |
| Quickselect | **O(n) avg**, O(n²) worst | O(1) |
| Median of medians (BFPRT) | O(n) worst | O(1) |
| Inversion count (merge sort) | O(n log n) | O(n) |
| Counting sort | O(n + k) | O(k) |

### 6. Problem Bank
| Difficulty | Problem |
|---|---|
| 🟢 | Merge Sorted Array (88) • Sort Array By Parity (905) • Relative Sort Array (1122) |
| 🟡 | Sort Colors (75) • Kth Largest Element (215) • Sort an Array (912) • Top K Frequent (347) • Largest Number (179) • Sort List (148) • Wiggle Sort II (324) |
| 🔴 | Count of Smaller Numbers After Self (315) • Reverse Pairs (493) • Count of Range Sum (327) • Maximum Gap (164, bucket/radix) |

> [!warning] Traps
> Comparator subtraction overflow • sorting `int[]` descending needs boxing (`Arrays.sort(Integer[], reverseOrder())`) or negation • quicksort worst case on sorted input without a random pivot • `Arrays.sort(String[])` uses lexicographic order (`"10" < "2"`) • stability assumptions.

---

## Chapter 12 Self-Test
- [ ] Write lower-bound and upper-bound from memory; explain `hi = n` vs `hi = n-1`.
- [ ] Explain "minimise the maximum" → binary search on answer, and write the feasibility check for Ship Packages.
- [ ] Why does `lo = mid` need **upper mid**?
- [ ] Explain Quickselect's O(n) expected cost.
- [ ] Which sort does Java use for `int[]` vs `Integer[]`, and why does stability matter?

---

# Chapter 13 - Interview Playbook and Master Cheatsheet

[[#Dashboard|⬆ Back to Dashboard]]

> [!abstract] Goal
> Convert everything above into a **fast recall system**: one-page pattern map, communication scripts, a study schedule, a spaced-repetition protocol, and a curated problem ladder.

## 13.1 The Master Pattern Map

```mermaid
mindmap
  root((DSA Patterns))
    Arrays
      Prefix Sum
      Sliding Window
      Two Pointers
      Kadane
      Binary Search
    Hashing
      Frequency Map
      Complement Lookup
      LRU Cache
    Linear
      Fast and Slow
      Reverse List
      Monotonic Stack
      Monotonic Deque
    Trees
      DFS Postorder Return Info
      BFS Level Order
      LCA
      BST Inorder
      Trie
      Segment Tree and BIT
    Graphs
      BFS Shortest Path
      DFS Components Cycles
      Topological Sort
      Dijkstra
      Union Find
      MST
    Search Space
      Backtracking
      DP Memo Tabulation
      Bitmask
      Binary Search on Answer
    Greedy
      Intervals
      Heap Scheduling
      Top K
```

### One-Page Cheat Table

| If the problem says… | Pattern | Complexity target | Chapter |
|---|---|---|---|
| contiguous subarray, sum/len, positives | Sliding Window | O(n) | 1 |
| subarray sum = k with negatives | Prefix Sum + HashMap | O(n) | 1 |
| sorted + pair/triplet | Two Pointers | O(n) / O(n²) | 1 |
| max subarray / best streak | Kadane | O(n) | 1 |
| duplicates / complement / frequency / group | HashMap / HashSet | O(n) | 2 |
| O(1) get/put with eviction | HashMap + DLL (LRU) | O(1) | 2 |
| unique element among pairs | XOR | O(n) | 2 |
| cycle / middle / kth-from-end in list | Fast & Slow | O(n) | 3 |
| balanced brackets / nested / undo | Stack | O(n) | 3 |
| next greater/smaller, histogram | Monotonic Stack | O(n) | 3 |
| window max/min | Monotonic Deque | O(n) | 1, 3 |
| tree height/diameter/path/balance | DFS (post-order, return info) | O(n) | 4 |
| tree by levels / min depth | BFS | O(n) | 4 |
| BST: sorted / kth / validate | Inorder | O(n) / O(h) | 4 |
| prefix / autocomplete / word grid | Trie | O(L) | 5 |
| range query + point update | BIT / Segment Tree | O(log n) | 5 |
| kth largest / top K / merge K | Heap | O(n log k) | 6 |
| median of stream | Two Heaps | O(log n) | 6 |
| intervals: merge / rooms / min removals | Sort + Greedy / Heap | O(n log n) | 6 |
| grid regions / connected components | DFS/BFS flood fill | O(RC) | 7 |
| min steps (unweighted) | BFS | O(V+E) | 7 |
| prerequisites / order | Topological Sort | O(V+E) | 7 |
| weighted shortest path (≥ 0) | Dijkstra | O((V+E) log V) | 7 |
| negative edges / ≤ K stops | Bellman-Ford | O(VE) | 7 |
| dynamic connectivity / redundant edge | Union-Find | ~O(1) | 8 |
| connect all at min cost | MST (Kruskal/Prim) | O(E log E) | 8 |
| mutually reachable groups, bridges | SCC / Tarjan | O(V+E) | 8 |
| all-pairs, n ≤ 400 | Floyd–Warshall | O(V³) | 8 |
| use every edge once | Eulerian / Hierholzer | O(E) | 8 |
| all subsets / permutations / placements | Backtracking | O(n·2ⁿ) / O(n·n!) | 9 |
| count/optimise with overlapping subproblems | DP | O(states × transitions) | 10–11 |
| take/leave with capacity | Knapsack | O(nW) | 10 |
| two strings, edit/match | 2D String DP | O(mn) | 11 |
| split interval at k | Interval DP | O(n³) | 11 |
| n ≤ 20 with "used set" | Bitmask DP | O(2ⁿ·n) | 11 |
| sorted/monotone, "min of max" | Binary Search (on answer) | O(n log R) | 12 |
| kth element, unsorted, O(n) | Quickselect | O(n) avg | 12 |

## 13.2 Complexity and Memory Reference

| Java structure | get/contains | add | remove | Notes |
|---|---|---|---|---|
| `int[]` | O(1) | — | — | contiguous, 4 B/elem |
| `ArrayList` | O(1) | O(1) amort. | O(n) | 1.5× growth, boxed |
| `LinkedList` | O(n) | O(1) ends | O(1) ends | ~24 B/node + boxed |
| `ArrayDeque` | O(n) | O(1) ends | O(1) ends | circular array, no null |
| `HashMap/HashSet` | O(1) | O(1) | O(1) | ~64 B/entry (boxed) |
| `LinkedHashMap` | O(1) | O(1) | O(1) | + DLL; LRU via accessOrder |
| `TreeMap/TreeSet` | O(log n) | O(log n) | O(log n) | red-black, ~40 B/entry |
| `PriorityQueue` | peek O(1) | O(log n) | poll O(log n), remove(obj) O(n) | binary heap in `Object[]` |
| `BitSet` | O(1) | O(1) | O(1) | 1 bit/element |

**Space for recursion:** each Java frame ≈ 50–100 B; default stack (512 KB–1 MB) ≈ 10–20k frames.

## 13.3 Communication Scripts (what to say out loud)

> [!example] Opening (first 2 minutes)
> "Let me restate the problem to make sure I understand: … Inputs are …, output is … Can I assume the input is non-empty / sorted / within int range? Are duplicates allowed? What should I return if no answer exists? Let me walk through a small example first."

> [!example] Brute force → optimisation
> "The brute-force approach is … which is **O(n²)** time and **O(1)** space. The bottleneck is the repeated work of … This looks like a **[sliding window / prefix-sum / heap]** pattern because the problem asks for … With that, we can get **O(n)** time with **O(k)** extra space."

> [!example] Before coding
> "I'll use a `HashMap<Integer,Integer>` from value to index. Plan: (1) … (2) … (3) … Edge cases I'll handle: empty input, single element, negatives, overflow."

> [!example] After coding
> "Let me dry-run with `[2,7,11,15]`, target `9`: i=0 → map empty, store 2→0; i=1 → need 2, found at 0 → return [0,1]. For the empty array we return … Time O(n), space O(n). If memory were tight, we could sort + two pointers for O(1) space at the cost of losing original indices."

> [!tip] When stuck
> 1. Solve a **smaller / specific** example by hand. 2. State the brute force. 3. Ask "what work is repeated?" 4. Try a **different representation** (sort it, hash it, graph it, DP over prefix). 5. Ask the interviewer for a hint *after* showing you tried — hints are normal, silence isn't.

## 13.4 Debugging Checklist (Java-specific)

```mermaid
flowchart TD
    A["Wrong answer"] --> B{"Off-by-one?"}
    B --> B1["loop bounds, lo/hi, i vs i-1, inclusive vs exclusive"]
    A --> C{"Overflow?"}
    C --> C1["int sum/product, mid=(lo+hi)/2, a-b comparator, abs(MIN_VALUE)"]
    A --> D{"Aliasing?"}
    D --> D1["adding path instead of new ArrayList(path), shared int[] rows, Arrays.asList(int[])"]
    A --> E{"State not restored?"}
    E --> E1["backtracking undo, visited reset, board restore"]
    A --> F{"Equality?"}
    F --> F1["Integer == Integer, String ==, record vs mutable key"]
    A --> G{"Empty/edge?"}
    G --> G1["null, empty, single, all same, negatives, duplicates, cycle"]
```

## 13.5 12-Week Study Plan

| Week | Focus | Chapters | Target problems (approx.) |
|---|---|---|---|
| 1 | Arrays core patterns | 0, 1 | 20 (prefix, window, two pointers) |
| 2 | Hashing, strings, math, bits | 2 | 20 |
| 3 | Linked list, stack, queue, monotonic | 3 | 20 |
| 4 | Binary search, sorting | 12 | 15 |
| 5 | Trees & BST | 4 | 25 |
| 6 | Heap, greedy, intervals; Trie | 6, 5 | 20 |
| 7 | Graph BFS/DFS/topo | 7 | 20 |
| 8 | Dijkstra, DSU, MST, advanced graph | 7, 8 | 15 |
| 9 | Backtracking | 9 | 15 |
| 10 | DP: 1D, grid, knapsack | 10 | 25 |
| 11 | DP: strings, tree, interval, bitmask | 11 | 20 |
| 12 | Mock interviews + mixed review | 13 | 15 timed, 2 mocks/week |

**Daily routine (≈ 2 h):** 10 min review yesterday's pattern → 45 min new problem(s) without hints → 15 min write the **pattern note** (see below) → 30 min deliberate re-solve of an older problem from memory → 20 min read one editorial.

## 13.6 Pattern Note Template (Obsidian)

Create one note per problem so your graph view builds a pattern network:

```markdown
---
title: "LC 560 Subarray Sum Equals K"
tags: [dsa, medium, prefix-sum, hashmap]
difficulty: medium
pattern: "[[Prefix Sum]]"
status: solved
attempts: 2
last_reviewed: 2026-11-21
next_review: 2026-11-28
---
## Trigger phrase
"subarray sum equals k" + negatives allowed.
## Core idea (1 sentence)
count of earlier prefix == running - k.
## Trap
seed map with {0:1}; sliding window FAILS (negatives).
## Complexity
O(n) / O(n)
## Related
[[Sliding Window]] · [[Subarray Sum Divisible by K]] · [[Contiguous Array]]
```

**Spaced repetition schedule:** re-solve unseen from memory after **1 day → 3 days → 7 days → 21 days**. Anything you fail resets to day 1. Use Obsidian's *Spaced Repetition* or *Dataview* query:

```dataview
TABLE pattern, difficulty, next_review
FROM #dsa
WHERE next_review <= date(today)
SORT next_review ASC
```

## 13.7 The Curated Problem Ladder ( 100 problems, by pattern)

> [!tip] Rule of thumb
> Do **all Easy-marked starters** for a pattern first, then Mediums until you can solve in ≤ 25 min, then 1–2 Hards for stretch.

| Pattern | Starter (Easy) | Core (Medium) | Stretch (Hard) |
|---|---|---|---|
| Prefix Sum | 303, 724 | 560, 238, 525, 523 | 327, 689 |
| Sliding Window | 643, 219 | 3, 424, 904, 209, 567 | 76, 239, 992 |
| Two Pointers | 167, 125, 283 | 15, 11, 75, 881 | 42, 18 |
| Hashing | 1, 217, 242 | 49, 347, 128, 454 | 146, 460, 149 |
| Bit / Math | 136, 191, 231 | 137, 260, 78, 50 | 421, 952 |
| Linked List | 206, 21, 141, 876 | 19, 142, 2, 143, 148 | 25, 23 |
| Stack / Monotonic | 20, 155, 496 | 739, 150, 394, 503, 901 | 84, 85, 42 |
| Queue / Deque | 232, 933 | 622, 994, 621 | 239, 862 |
| Trees | 104, 226, 101, 543 | 102, 199, 236, 105, 98, 230 | 124, 297, 968 |
| Trie / Seg / BIT | 208 | 211, 648, 307, 315 | 212, 421, 327 |
| Heap / Greedy | 703, 1046, 455 | 215, 347, 973, 56, 435, 253, 55 | 23, 295, 502, 135 |
| Graph BFS/DFS | 733, 1971 | 200, 994, 133, 785, 207, 210, 417 | 127, 269, 864 |
| Shortest path / DSU / MST | — | 743, 1631, 787, 684, 721, 1584 | 1192, 1489, 332 |
| Backtracking | 78, 784 | 46, 47, 39, 40, 90, 22, 131, 79 | 51, 37, 140, 301 |
| DP 1D / Grid / Knapsack | 70, 746, 121 | 198, 213, 91, 300, 322, 62, 64, 416, 494, 518 | 354, 174, 741, 879 |
| DP Strings / Tree / Interval / Mask | — | 1143, 72, 516, 337, 132 | 312, 124, 10, 847, 1125, 1547 |
| Binary Search | 704, 35, 69 | 34, 33, 153, 875, 1011, 74, 378 | 4, 410, 719 |

## 13.8 Final Mental Model - The 5 Questions

```mermaid
flowchart TD
    Q1["1. What are the input constraints?<br/>(n, value range, sorted?, negatives?)"] --> Q2["2. What exactly is asked?<br/>(count / best / exists / all lists / order)"]
    Q2 --> Q3["3. What structure is hiding?<br/>(array window, graph, tree, intervals, string pairs, subsets)"]
    Q3 --> Q4["4. What's repeated in brute force?<br/>(subarray sums, sorted order, same state, same lookups)"]
    Q4 --> Q5["5. Which tool removes that repetition?<br/>(prefix, hash, heap, stack, DP, binary search, DSU)"]
```

| Question asked | Typical tool |
|---|---|
| "**Exists?**" | HashSet, BFS/DFS, DP boolean, binary search |
| "**Count?**" | DP, prefix + map, combinatorics, counting sort |
| "**Best / min / max?**" | DP, greedy + heap, binary search on answer, Dijkstra |
| "**All of them?**" | Backtracking (exponential output is expected) |
| "**Order / schedule?**" | Topological sort, sort + greedy, heap |
| "**Closest / next / range?**" | Binary search, TreeMap, monotonic stack, segment tree |
| "**Group / connect?**" | Union-Find, DFS components, HashMap grouping |

## 13.9 Common Trap Questions - Rapid Fire

> [!question] Practise answering these aloud
> 1. Why is `HashMap` lookup O(1) *average* but not guaranteed? (collisions; treeified buckets → O(log n))
> 2. Why `ArrayDeque` over `Stack`/`LinkedList`? (no sync, contiguous, no node allocation)
> 3. Why does `PriorityQueue.remove(Object)` cost O(n)? (linear search, then sift)
> 4. Why can't Dijkstra handle negative edges, and what do you use instead? (finalised-on-pop assumption → Bellman-Ford)
> 5. Why is building a heap O(n), not O(n log n)? (most nodes are near the bottom: Σ h·n/2^(h+1) = O(n))
> 6. Recursion vs iteration for DFS on 10⁵ nodes in Java? (stack overflow risk → explicit stack)
> 7. What happens if `compareTo`/`Comparator` is inconsistent? (TimSort may throw "Comparison method violates its general contract"; heap order corrupts silently)
> 8. `HashMap` key mutability? (must be immutable w.r.t. `equals/hashCode`)
> 9. Why do we mark BFS nodes visited at **enqueue**? (avoid duplicates in the queue)
> 10. Why is a sliding window invalid with negative numbers? (shrinking doesn't monotonically reduce the aggregate)
> 11. Stable vs unstable sort — when does it matter? (multi-key sorting, preserving prior order of equal keys)
> 12. Quickselect expected vs worst case? (O(n) vs O(n²); randomise or use median-of-medians)
> 13. Amortised O(1) of `ArrayList.add`? (doubling/1.5× growth spreads copy cost)
> 14. Difference between `==` and `.equals` for `Integer` caches? (-128..127 cached)
> 15. Why is Floyd's cycle start formula valid? (a = kc − b)

## 13.10 What to Do After This Guide

1. **Create your own notes:** make one note per problem using the Pattern Note Template below, and link back to the pattern sections of this guide (for example `[[DSA_Java_Mastery_Guide#1.1 Prefix Sum Pattern|Prefix Sum]]`, using whatever name you give this file).
2. **Build your personal "trap log":** one line per bug you hit (e.g., "forgot to undo `used[i]` in permutations").
3. **Timed practice:** 45-minute mocks, camera on, talk out loud. Review recordings for silence and unclear explanations.
4. **System design is separate** — after ~Week 8, add 1 session per week (LRU, rate limiter, URL shortener build on Chapters 2, 3, 5, 6).
5. **Keep a "pattern > problem" mindset:** after each problem write *which signal* in the statement should have told you the pattern.

> [!success] You've completed the guide
> You now have: a recognition system (Ch 0 + 13), the complete toolbox (Ch 1–12), Java-specific performance knowledge, 600+ curated problem references, and a repeatable study loop. **Consistency beats intensity — 90 focused minutes daily for 12 weeks outperforms weekend marathons.**

---

*End of guide. Suggested next additions if you want to extend the vault:* **Advanced Topics** (Sparse Table, Sqrt Decomposition, Mo's Algorithm, KMP/Z-algorithm, Manacher, Aho–Corasick, Sweep Line, Reservoir Sampling, Randomized algorithms) and **Design Patterns for Interviews** (LFU, Rate Limiter, Twitter Feed, Autocomplete System).

---

## Appendix - Time Complexity Visual Graph (Increasing Order)

[[#0.1 Big-O Cheat Table|⬆ Jump to Big-O Cheat Table]] • [[#13.2 Complexity and Memory Reference|⬆ Jump to Complexity Reference]]

![Asymptotic Time Complexity Growth Hierarchy (Increasing Order)](assets/big_o_time_complexity_chart.png)

**Increasing Time Complexity Order (Fastest $\to$ Slowest):**
`O(1)` (Constant) `<` `O(log n)` (Logarithmic) `<` `O(n)` (Linear) `<` `O(n log n)` (Linearithmic) `<` `O(n²)` (Quadratic) `<` `O(n³)` (Cubic) `<` `O(2ⁿ)` (Exponential) `<` `O(n!)` (Factorial)
