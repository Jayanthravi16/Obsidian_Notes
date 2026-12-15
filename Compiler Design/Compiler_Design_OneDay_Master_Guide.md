---
title: "Compiler Design — Complete 1-Day End-Sem Mastery Guide (Modules 1–7)"
aliases: [Compiler Design Guide, CD 60-Mark Exam Prep]
tags: [compiler-design, lexical-analysis, first-follow, ll1, shift-reduce, operator-precedence, lr0, slr1, end-sem]
created: 2026-12-16
exam_target: "60 Marks (50 Problem-Solving + 10 Theory)"
status: complete
---

# Compiler Design — 1-Day 60-Mark Exam Mastery Guide

> [!abstract] Built for Tomorrow Morning's 60-Mark Written Exam (`~50 Marks Problems + ~10 Marks Theory`)
> All **7 Modules** are in this single navigable file — stripped of fluff, loaded with **2-minute memorizable rules, step-by-step solved numericals (`Easy -> Medium -> University Classic`), full trace tables, Mermaid parse trees & LR(0) DFAs, trap warnings, and rapid self-test keys.**

## Master Navigation Dashboard & 1-Day Exam Sprint Plan

| Module | Topic & Exam Weightage | Quick Jump Links | Sprint Time |
|---|---|---|---|
| **Module 1** | **Compiler Theory (`~10 Marks Guaranteed`)** — Compiler vs. Interpreter vs. Assembler, **6 Phases + `position = initial + rate * 60` trace**, Single/Multi-Pass, Front/Back-End, Cross-Compiler, **JIT**, 5 Tools, CFG, LMD/RMD, **Ambiguity**, Top-Down vs. Bottom-Up | [[#Module 1 - Compiler Theory (High-Yield 10-Mark Guarantee)\|Module 1]], [[#1.2 Phases of a Compiler (Full Diagram + Line Trace)\|6 Phases Trace]], [[#1.5 Ambiguous Grammar & Top-Down vs. Bottom-Up Parsing\|Ambiguity]] | **45 mins** |
| **Module 2** | **Lexical Analysis & Token Counting (`~6–8 Marks Guaranteed`)** — Lexeme vs. Token vs. Pattern, Input Buffering, **Exact C/C++ Counting Rules (`Maximal Munch`, Strings, Comments, `#include`)**, **5 Solved Snippets** | [[#Module 2 - Lexical Analysis & Token Counting\|Module 2]], [[#2.2 Exact C/C++ Token Counting Rules\|Counting Rules]], [[#2.3 5 Solved Token-Counting Problems\|5 Solved Problems]] | **35 mins** |
| **Module 3** | **Grammar Transforms, `FIRST` & `FOLLOW` (`~8–10 Marks`)** — Immediate/Indirect **Left Recursion**, **Left Factoring**, Nullable Chains, **4 Complete `FIRST`/`FOLLOW` Problems** | [[#Module 3 - Grammar Transformations, FIRST & FOLLOW\|Module 3]], [[#3.1 Eliminating Left Recursion (Immediate & Indirect)\|Left Recursion]], [[#3.2 Left Factoring\|Left Factoring]], [[#3.3 FIRST & FOLLOW Sets (4 Solved Examples)\|FIRST & FOLLOW]] | **60 mins** |
| **Module 4** | **`LL(1)` Predictive Parsing (`~10 Marks`)** — `LL(1)` Conditions, Parsing Table Construction, **3 Full Examples** (Expr `id + id * id`, Reject Trace, **Dangling-Else Conflict**) | [[#Module 4 - LL(1) Predictive Parsing\|Module 4]], [[#4.2 3 Complete Solved LL(1) Examples\|LL(1) Solved Tables]] | **60 mins** |
| **Module 5** | **Bottom-Up: Shift-Reduce & Operator Precedence (`~8–10 Marks`)** — Handles, Pruning, Viable Prefixes, **3 Shift-Reduce Traces**, `LEADING`/`TRAILING`, **Operator Precedence Table + Trace (`id + id * id`)** | [[#Module 5 - Bottom-Up Parsing: Shift-Reduce & Operator Precedence\|Module 5]], [[#5.2 Shift-Reduce Parsing (3 Solved Examples)\|Shift-Reduce]], [[#5.3 Operator Precedence Parsing (2 Complete Solved Examples)\|Operator Precedence]] | **55 mins** |
| **Module 6** | **`LR(0)` Canonical Collection & DFA (`~8–10 Marks`)** — Augmented Grammar, `CLOSURE`, `GOTO`, **3 Canonical Item Sets (`I0..Ik`) + Mermaid DFAs**, `LR(0)` Table & S/R + R/R Conflicts | [[#Module 6 - LR(0) Canonical Collection of Items & DFA\|Module 6]], [[#6.2 3 Complete Solved LR(0) Examples (+ Mermaid DFAs)\|LR(0) DFAs & Tables]] | **60 mins** |
| **Module 7** | **`SLR(1)` Parsing (`12–16 Marks Highest Weightage!`) + Cheat Sheet** — Fixing `LR(0)` with `FOLLOW`, **Expr Grammar (`12` States `I0..I11` + Table + Trace)**, **Non-SLR(1) Conflict Proof (`S -> L=R`)**, Master Comparison | [[#Module 7 - SLR(1) Parsing (Highest-Weightage Problem) & Cheat Sheet\|Module 7]], [[#Example 7.2: Classic Expression Grammar (The #1 14–16 Mark University Problem!)\|Expr SLR(1) (12 States)]], [[#7.3 Master Comparison Cheat Sheet & Exam-Hall Checklist\|Final Cheat Sheet]] | **75 mins** |

> [!tip] How to Finish Everything Today Without Panicking (`~6.5 Hours Focused`)
> - **Round 1 (`Modules 1 & 2` — `80 mins`):** Lock in the 6-phase trace and maximal-munch token counting (`free 16+ marks` in the exam!).
> - **Round 2 (`Modules 3 & 4` — `2 hrs`):** Write `FIRST/FOLLOW` and `LL(1)` tables by hand (`remember: LL(1) stack puts TOP on LEFT!`).
> - **Round 3 (`Modules 5, 6 & 7` — `3 hrs`):** Drill `Shift-Reduce`, `Operator Precedence`, `LR(0) CLOSURE/GOTO`, and especially **Module 7 Example 2 (`E -> E+T | T`)** twice (`Bottom-Up stack puts TOP on RIGHT!`).

---

# Module 1 - Compiler Theory (High-Yield 10-Mark Guarantee)

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

## 1.1 Compiler vs. Interpreter vs. Assembler

| Feature | **Compiler** | **Interpreter** | **Assembler** |
|---|---|---|---|
| **Input $\to$ Output** | High-Level Source (`.c`, `.cpp`) $\to$ **Machine Code** (`.exe`/binary) | High-Level Source (`.py`, `.js`) $\to$ **Direct Execution** (no standalone `.exe`) | **Assembly Mnemonics** (`MOV`, `ADD`) $\to$ **Machine Object Code** (`.obj`) |
| **Translation Unit** | Scans **ENTIRE program at once** before running | Translates & executes **line-by-line / statement-by-statement** | **1-to-1** mapping per assembly instruction (`passes: 1 or 2`) |
| **Error Reporting** | Lists **all syntax/semantic errors together** after scanning | **Halts immediately** at the very first error line | Reports invalid opcodes/undefined labels |
| **Execution Speed** | **Blazing fast** (native compiled binary) | **Slower** (re-parses/interprets every loop iteration!) | Native CPU speed |
| **Memory Overhead** | Minimal at runtime (compiler closes after build) | High (interpreter runtime stays in RAM during execution) | Minimal |
| **Examples** | `GCC`, `Clang`, `rustc` | `CPython`, older `PHP`, `Bash` | `NASM`, `MASM`, `GAS` |

---

## 1.2 Phases of a Compiler (Full Diagram + Line Trace)

```mermaid
flowchart TB
    SRC["Source Code: position = initial + rate * 60"] --> LEX["1. Lexical Analyzer<br>(Stream of Tokens)"]
    LEX --> SYN["2. Syntax Analyzer<br>(Parse Tree / AST)"]
    SYN --> SEM["3. Semantic Analyzer<br>(Type Checking + Coercion)"]
    SEM --> ICG["4. Intermediate Code Gen<br>(Three-Address Code)"]
    ICG --> OPT["5. Code Optimizer<br>(Constant Folding, Dead Code)"]
    OPT --> CG["6. Target Code Gen<br>(Assembly / Machine Code)"]
    SYM[("Symbol Table<br>(Shared Across All 6)")]
    ERR[("Error Handler<br>(Catches Errors at Every Phase)")]
    LEX <--> SYM
    SYN <--> SYM
    SEM <--> SYM
    ICG <--> SYM
    OPT <--> SYM
    CG <--> SYM
    LEX -.-> ERR
    SYN -.-> ERR
    SEM -.-> ERR
    ICG -.-> ERR
    OPT -.-> ERR
    CG -.-> ERR
```

**Groupings:** **Phases 1–3 (+ ICG)** = **Analysis (`Front-End`, machine-independent)**; **Phases 5–6** = **Synthesis (`Back-End`, target-CPU dependent)**.
- **Symbol Table:** Stores identifier names, data types (`float`, `int`), scope, and memory offsets; accessed by *every* phase.
- **Error Handler:** Reports lexical (`unclosed string`), syntax (`missing ;`), semantic (`string + int`), and target errors cleanly without crashing mid-compile.

> [!example] Complete 6-Phase Trace of `position = initial + rate * 60` (`position, initial, rate` are `float`)
> | Phase | Role / What Happens | Exact Output on `position = initial + rate * 60` |
> |---|---|---|
> | **1. Lexical Analysis** | Strips spaces/comments; groups characters into **`<token_name, attribute>`** pairs; enters variable names in Symbol Table (`id1=position`, `id2=initial`, `id3=rate`). | `<id, 1> <=> <id, 2> <+> <id, 3> <*> <60>` |
> | **2. Syntax Analysis** | Verifies grammar rules & operator precedence (`*` binds tighter than `+`!) to build a **Parse Tree / Syntax Tree (`AST`)**. | `=` with left child `id1` and right child `+(id2, *(id3, 60))` |
> | **3. Semantic Analysis** | Checks types & scope; spots **`rate` (`float`) × `60` (`int`)** mismatch and automatically inserts type coercion! | Inserts **`inttofloat(60)`** under right child of `*` |
> | **4. Intermediate Code Gen (`ICG`)** | Translates AST into **Three-Address Code (`TAC`)** (`at most 1 operator + 3 addresses per line`). | `t1 = inttofloat(60)`<br>`t2 = id3 * t1`<br>`t3 = id2 + t2`<br>`id1 = t3` |
> | **5. Code Optimization** | Shrinks TAC (`Constant Folding` evaluates `inttofloat(60)` at compile time to `#60.0`; `Copy Propagation` removes `t3`). | `t1 = id3 * 60.0`<br>`id1 = id2 + t1` |
> | **6. Code Generation** | Allocates CPU registers (`R1, R2`) and emits target **Assembly instructions**. | `LDF R2, id3`<br>`MULF R2, R2, #60.0`<br>`LDF R1, id2`<br>`ADDF R1, R1, R2`<br>`STF id1, R1` |

```mermaid
flowchart TD
    EQ["="] --> ID1["&lt;id, 1&gt; (position)"]
    EQ --> PLUS["+"]
    PLUS --> ID2["&lt;id, 2&gt; (initial)"]
    PLUS --> MUL["*"]
    MUL --> ID3["&lt;id, 3&gt; (rate)"]
    MUL --> CAST["inttofloat (Phase 3 Semantic)"]
    CAST --> NUM["60"]
```

---

## 1.3 Types of Compilers & Compiler Construction Tools

### A. Types of Compilers (Quick 2–4 Mark Comparisons)
1. **Single-Pass vs. Multi-Pass Compiler:**
   - **Single-Pass (`Pascal, early C`):** Scans source **once**, interleaving lexing, parsing, and codegen in lockstep. *Fast, tiny RAM, CANNOT handle forward calls (`calling funcB() before declaring it`) and performs weak optimization!*
   - **Multi-Pass (`GCC, LLVM`):** Reads intermediate representations multiple times (`Front-End -> IR -> Optimizer passes -> Back-End`). *Slower compilation, higher memory, produces super-fast machine code and solves forward declarations effortlessly!*
2. **Analysis (`Front-End`) vs. Synthesis (`Back-End`):** Front-end depends ONLY on the **source language** (`C, Rust, Go`); Back-end depends ONLY on the **target CPU** (`x86, ARM, RISC-V`). Connecting $N$ languages and $M$ CPUs via one shared IR needs only **$N + M$ components** instead of $N \times M$ compilers!
3. **Native Compiler vs. Cross-Compiler:** **Native** compiles on x86 Linux for x86 Linux. **Cross-Compiler** runs on Host machine `H` (`x86 Windows`) to generate executable binary for a different Target machine `T` (`ARM Raspberry Pi / Android`). *(Visualized using **T-Diagrams**: `Source -> Target` implemented in `Host` language!)*
4. **JIT (`Just-In-Time`) Compiler (`Java HotSpot JVM, V8 JS`):** Interprets bytecode first (`fast startup`), spots **"hot loops"** running frequently, and compiles *only those hot paths* directly to native CPU code at runtime!

### B. 5 Classic Compiler Construction Tools
1. **Lexical Analyzer Generators (`Lex / Flex`):** Converts Regular Expressions into fast deterministic finite automata (`DFA` scanners).
2. **Parser Generators (`Yacc / Bison`):** Converts Context-Free Grammar (`CFG`) rules + precedence into `LALR(1)` bottom-up parsers.
3. **Syntax-Directed Translation (`SDT`) Engines:** Walks Parse Trees to compute semantic attributes & emit Intermediate Code.
4. **Automatic Code Generators:** Matches Intermediate Representation (`IR`) tree patterns onto target CPU machine templates via table lookup.
5. **Data-Flow Analysis Engines:** Tracks how values flow across basic blocks (`live variables, reaching definitions`) to power global Code Optimization.

---

## 1.4 Essential Short Notes: CFG, Derivations & Parse Trees

- **Context-Free Grammar (`CFG`):** 4-tuple **$G = (V, T, P, S)$**, where **$V$** = Non-Terminals (variables like `E, T`), **$T$** = Terminals (`tokens` like `id, +, *`), **$P$** = Productions (`A -> α`), **$S \in V$** = Start Symbol.
- **Leftmost Derivation (`LMD`):** Always expand the **leftmost** remaining Non-Terminal first (`used by Top-Down LL parsers`).
- **Rightmost Derivation (`RMD` / Canonical):** Always expand the **rightmost** remaining Non-Terminal first (`Bottom-Up LR parsers trace RMD IN REVERSE!`).
- **Parse Tree vs. Syntax Tree (`AST`):** A **Parse Tree** draws every grammar symbol including helper non-terminals (`E', T'`) and parentheses `(`, `)`; an **Abstract Syntax Tree (`AST`)** keeps ONLY operators as internal nodes and operands as leaves!

---

## 1.5 Ambiguous Grammar & Top-Down vs. Bottom-Up Parsing

### What Is an Ambiguous Grammar?
A grammar $G$ is **ambiguous** if **at least ONE valid string** produces **two or more distinct Parse Trees** (equivalently: two distinct `LMD`s or two distinct `RMD`s)!
- **Why Dangerous?** Compiler doesn't know whether `2 + 3 * 4` means `(2+3)*4 = 20` or `2+(3*4) = 14`!

> [!example] Classic Exam Proofs of Ambiguity
> **1. Expression Grammar (`E -> E + E | E * E | id`) on `"id + id * id"`:** Produces **2 distinct Parse Trees** (`Tree 1` evaluates `+` higher = `*` first `(correct!)`, `Tree 2` evaluates `*` higher = `+` first `(wrong!)`). **Fix:** Introduce hierarchy levels (`E -> E + T | T`, `T -> T * F | F`, `F -> id`) forcing `*` deeper (higher precedence) and left-recursive (`+`, `*` associate left-to-right)!
>
> **2. Dangling-Else Grammar (`S -> if E then S | if E then S else S | a`) on `"if E1 then if E2 then a else a"`:** Does `else a` attach to inner `if E2` or outer `if E1`? Two parse trees! **Standard Fix Rule:** Always match `else` with the **closest preceding unmatched `then`** (`rewrite grammar separating Matched vs Open statements`).

```mermaid
flowchart TD
    subgraph T1["Parse Tree 1 (Correct: id + (id * id))"]
        E1["E"] --> L1["E (id)"]
        E1 --> P1["+"]
        E1 --> R1["E"]
        R1 --> M1L["E (id)"]
        R1 --> M1S["*"]
        R1 --> M1R["E (id)"]
    end
    subgraph T2["Parse Tree 2 (Wrong: (id + id) * id)"]
        E2["E"] --> L2["E"]
        L2 --> A2L["E (id)"]
        L2 --> A2P["+"]
        L2 --> A2R["E (id)"]
        E2 --> M2["*"]
        E2 --> R2["E (id)"]
    end
```

### Top-Down vs. Bottom-Up Parsing Comparison

| Feature | **Top-Down Parsing (`LL(1)`, Recursive Descent)** | **Bottom-Up Parsing (`Shift-Reduce`, `LR(0)`, `SLR(1)`, `LALR`)** |
|---|---|---|
| **Tree Direction** | Builds Parse Tree **Root (`S`) $\to$ Leaves (`string`)** | Builds Parse Tree **Leaves (`string`) $\to$ Root (`S`)** |
| **Derivation Simulated** | **Leftmost Derivation (`LMD`)** | **Reverse of Rightmost Derivation (`RMD`)** |
| **Main Decision Step** | Choosing *which production* expands the top Non-Terminal | Finding the **Handle** (`RHS`) and deciding **Shift** vs **Reduce** |
| **Left Recursion** | **DEADLY (Loops infinitely!)** — MUST eliminate first | **Handles Left Recursion natively & naturally!** |
| **Power (`Grammars Accepted`)** | Smaller class (`LL(1) \subset LR(1)`) | **Far more powerful** (`LR` parses almost all programming languages!) |

> [!warning] **Module 1 Common Exam Mistakes**
> 1. Swapping `Syntax` (`valid structure/precedence`) with `Semantic` (`type checking / inttofloat`) in the 6-phase trace.
> 2. Claiming Bottom-Up parsers trace RMD forward — they trace **RMD in REVERSE!**
> 3. Writing *"Top-Down parsing works with left-recursive grammars"* — **FALSE!** Top-Down crashes with infinite recursion.

### Quick Practice Set (Module 1)
1. **Q1.1:** Trace **`a = b + c * 2`** (`a, b, c` are `float`) across Semantic Analysis and Intermediate Code Gen (`TAC`).
2. **Q1.2:** Show two distinct Leftmost Derivations proving **`S -> S + S | S * S | a`** is ambiguous for **`a + a * a`**.
3. **Q1.3:** Which phase converts `int` `60` to `float`? Which tool builds a scanner from regex?

**Answer Key:** **Q1.1:** Semantic inserts `inttofloat(2)`; TAC = `t1 = inttofloat(2); t2 = c * t1; t3 = b + t2; a = t3`. **Q1.2:** `LMD1`: `S => S+S => a+S => a+S*S => a+a*S => a+a*a`; `LMD2`: `S => S*S => S+S*S => a+S*S => a+a*S => a+a*a`. **Q1.3:** Phase 3 (`Semantic Analyzer`); `Lex / Flex`.

---

# Module 2 - Lexical Analysis & Token Counting

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

## 2.1 Lexeme vs. Token vs. Pattern (+ Input Buffering)

| Concept | Plain-English Definition | C / Java Example (`int count = 42;`) |
|---|---|---|
| **Token** | Abstract category `(token_name, attr)` returned by the lexer (`building block`) | `KEYWORD`, `ID`, `ASSIGN_OP`, `NUMBER`, `SEMICOLON` |
| **Lexeme** | Exact raw character sequence in source code matching a token (`instance`) | `"int"`, `"count"`, `"="`, `"42"`, `";"` |
| **Pattern** | Formal rule (**Regex**) defining *all possible valid lexemes* for a token | Identifier rule: `[A-Za-z_][A-Za-z0-9_]*` |

- **Input Buffering (`Exam 2-Mark Note`):** Lexer uses **two N-byte memory buffers (`4096 B` each)** alternating reads with two pointers (**`lexemeBegin`** and **`forward`**) and a special **`EOF` Sentinel** at each buffer end so disk checks drop by half!

---

## 2.2 Exact C/C++ Token Counting Rules

### Step-by-Step 2-Minute Memorizable Rules
1. **Count These `6` Token Categories (`1` Token Each):**
   - **Keywords:** `int, float, char, void, if, else, for, while, return, struct...` *(Note: `else if` = **2 tokens**!)*
   - **Identifiers:** Variable names & function names (`main`, `printf`, `arr`, `sum`, `x`).
   - **Constants / Literals:** Integer/Float numbers (`10`, `3.14`), Char constants (`'a'`), and **ENTIRE String Literals (`"Hello %d\n"` = ONLY `1` TOKEN**, no matter how many spaces, `+`, or words live inside the double quotes!!).
   - **Operators:** Single-char (`+`, `-`, `=`, `*`, `&`, `<`, `>`, `!`) AND **Multi-char (`++`, `--`, `<=`, `>=`, `==`, `!=`, `+=`, `&&`, `||`, `->`) = `1` token each!**
   - **Special Symbols / Delimiters:** `(`, `)`, `{`, `}`, `[`, `]`, `;`, `,`, `?`, `:` (`1` token each!).
2. **IGNORE These `3` Things Completely (`0` Tokens!):**
   - **Comments:** `// single line` and `/* multi-line ... */` (`even if valid C code sits inside comments!` = **`0` tokens!**).
   - **Whitespace:** Spaces, Tabs, Newlines (`0` tokens).
   - **Preprocessor Directives:** `#include <stdio.h>`, `#define MAX 10` (`stripped by Preprocessor BEFORE the Lexical Analyzer ever sees the code` = **`0` tokens!**).
3. **Maximal Munch (`Longest Match`) Rule:** Whenever operators stack together like **`a+++b`**, the lexer greedily grabs the **longest valid token left-to-right** $\implies$ `a`, **`++`**, `+`, `b` (`4` tokens, NOT `a, +, ++, b`!).

---

## 2.3 5 Solved Token-Counting Problems

> [!example] Problem 2.1 (Easy): `int a = b + 10;`
> - Lexemes: `int` (Keyword) | `a` (ID) | `=` (Op) | `b` (ID) | `+` (Op) | `10` (Const) | `;` (Special)
> - **Total Tokens = `7`**.

> [!example] Problem 2.2 (Classic Tricky `printf`): `printf("a + b = %d\n", a + b);`
> | # | Lexeme | Token Type | Rule Applied |
> |---|---|---|---|
> | `1` | `printf` | Identifier | Library function name = identifier |
> | `2` | `(` | Special Symbol | Left paren |
> | **`3`** | **`"a + b = %d\n"`** | **String Constant** | **ENTIRE quoted string = `1` single token!** |
> | `4` | `,` | Special Symbol | Separator comma |
> | `5` | `a` | Identifier | Variable |
> | `6` | `+` | Operator | Addition |
> | `7` | `b` | Identifier | Variable |
> | `8` | `)` | Special Symbol | Right paren |
> | `9` | `;` | Special Symbol | Semicolon |
> - **Total Tokens = `9`** *(Trap: students counting inside `"a + b = %d\n"` wrongly say 13!)*.

> [!example] Problem 2.3 (Medium — `for` Loop + Operators): `for(i = 0; i < n; i++) sum += arr[i];`
> - Break cleanly token-by-token:
>   `for`(1), `(`(2), `i`(3), `=`(4), `0`(5), `;`(6), `i`(7), `<`(8), `n`(9), `;`(10), `i`(11), `++`(12), `)`(13), `sum`(14), `+=`(15), `arr`(16), `[`(17), `i`(18), `]`(19), `;`(20).
> - Note **`++`** = `1` token, **`+=`** = `1` token, **`[` & `]`** = `2` tokens!
> - **Total Tokens = `20`**.

> [!example] Problem 2.4 (Comments, `#include` & Pointers):
> ```c
> #include <stdio.h>
> /* swap two pointers */
> int *p = &x; // store address
> ```
> - `#include <stdio.h>` = **`0` tokens** (Preprocessor line ignored!).
> - `/* swap two pointers */` = **`0` tokens** (Comment ignored!).
> - `// store address` = **`0` tokens** (Comment ignored!).
> - Remaining line `int *p = &x;`: `int`(1) | `*`(2, Op) | `p`(3, ID) | `=`(4, Op) | `&`(5, Op) | `x`(6, ID) | `;`(7, Special).
> - **Total Tokens = `7`**.

> [!example] Problem 2.5 (Hard — Logical Ops + Maximal Munch `a+++b`):
> ```c
> if (x >= 10 && y != 0) max = a+++b;
> ```
> - `if`(1), `(`(2), `x`(3), `>=`(4), `10`(5), `&&`(6), `y`(7), `!=`(8), `0`(9), `)`(10), `max`(11), `=`(12), **`a`(13), `++`(14), `+`(15), `b`(16)**, `;`(17).
> - Maximal munch splits `a+++b` left-to-right into `a`, `++`, `+`, `b` (`NOT a + ++b`).
> - **Total Tokens = `17`**.

> [!warning] **Module 2 Common Exam Mistakes**
> 1. Counting symbols/spaces inside `"hello + world"` separately — **a whole string literal is ALWAYS `1` token!**
> 2. Counting `#include <stdio.h>` or `// int x = 5;` — **Preprocessor lines and comments yield `0` tokens!**
> 3. Splitting `<=`, `>=`, `++`, `+=`, `&&`, `->` into two separate tokens — each compound operator is **`1` token**.
> 4. Forgetting punctuation `(`, `)`, `{`, `}`, `[`, `]`, `,`, `;` — every bracket and separator counts!

### Quick Practice Set (Module 2)
Count exact tokens in:
1. **P2.1:** `int c = a+++b;`
2. **P2.2:** `while(count <= 5) { printf("Hi"); count++; }`
3. **P2.3:** `// return x;\nreturn (x * 2);`

**Answer Key:** **P2.1:** **`8`** (`int, c, =, a, ++, +, b, ;`) | **P2.2:** **`16`** (`while, (, count, <=, 5, ), {, printf, (, "Hi", ), ;, count, ++, ;, }`) | **P2.3:** **`7`** (comment ignored; `return, (, x, *, 2, ), ;`).

---

# Module 3 - Grammar Transformations, FIRST & FOLLOW

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

## 3.1 Eliminating Left Recursion (Immediate & Indirect)

**Why Required?** Top-down parsers (`LL(1)` / Recursive Descent) expand leftmost non-terminal first. If `E -> E + T`, expanding `E` recursively immediately calls `E` again **without consuming ANY input token $\implies$ Infinite Loop (`Stack Overflow`)!**

### 1. Immediate Left Recursion (`2-Second Formula`)
A grammar has **immediate left recursion** if `A -> A α | β` (`α` = recursive tail, `β` = non-left-recursive base case NOT starting with `A`):
$$\mathbf{A \to A\alpha_1 \mid A\alpha_2 \mid \dots \mid \beta_1 \mid \beta_2} \quad \Longrightarrow \quad \begin{cases} \mathbf{A \to \beta_1 A' \mid \beta_2 A'} \\ \mathbf{A' \to \alpha_1 A' \mid \alpha_2 A' \mid \varepsilon} \end{cases}$$

### 2. Indirect Left Recursion (`A =>+ Aα` through multiple steps)
1. Order all Non-Terminals cleanly: **$A_1, A_2, \dots, A_n$**.
2. Loop `i = 1 to n`: for each `j = 1 to i - 1`, replace every rule `A_i -> A_j γ` by substituting all `A_j`-productions (`A_i -> δ1 γ | δ2 γ | ...`).
3. Eliminate any **immediate** left recursion among `A_i` productions using the formula above!

> [!example] Solved Left Recursion Examples (Easy + Indirect Exam Classic!)
> **Example 3.1 — Classic Expression Grammar (`Immediate LR`):**
> `E -> E + T | T`, $\quad$ `T -> T * F | F`, $\quad$ `F -> (E) | id`
> - For **`E`:** $\alpha = +T$, $\beta = T$ $\implies$ **`E -> T E'`** and **`E' -> + T E' | ε`**.
> - For **`T`:** $\alpha = *F$, $\beta = F$ $\implies$ **`T -> F T'`** and **`T' -> * F T' | ε`**.
> - **`F`** has no left recursion (`F -> (E) | id` stays unchanged!).
>
> **Example 3.2 — Indirect Left Recursion (`S -> Aa | b`, `A -> Ac | Sd | ε`):**
> *(Notice `S => Aa => Sda` — hidden indirect left recursion!)*
> 1. Fix order: **$A_1 = S$, $A_2 = A$**.
> 2. At `i=1 (S)`: No `S -> S...` immediate LR $\implies$ `S -> Aa | b`.
> 3. At `i=2 (A)`: Substitute `S` (`= A_1`) inside `A -> Sd` using `S -> Aa | b`:
>    $$A \to Ac \mid \mathbf{Aad \mid bd} \mid \varepsilon$$
> 4. Now eliminate **immediate LR** on `A` ($\alpha_1 = c$, $\alpha_2 = ad$, $\beta_1 = bd$, $\beta_2 = \varepsilon$):
>    $$\mathbf{A \to bd A' \mid A'}, \qquad \mathbf{A' \to c A' \mid ad A' \mid \varepsilon}$$
>    Final LR-free grammar: `S -> Aa | b`, `A -> bdA' | A'`, `A' -> cA' | adA' | ε`!

---

## 3.2 Left Factoring

**Why Required?** When two rules for `A` share the exact same prefix `α` (`A -> α β1 | α β2`), a `1-token` lookahead parser cannot choose which branch to take without backtracking!

### 2-Second Formula
$$\mathbf{A \to \alpha \beta_1 \mid \alpha \beta_2 \mid \dots \mid \gamma} \quad \Longrightarrow \quad \begin{cases} \mathbf{A \to \alpha A' \mid \gamma} \\ \mathbf{A' \to \beta_1 \mid \beta_2 \mid \dots} \end{cases}$$
*(Always factor out the **longest common prefix** first; repeat if common prefixes remain!)*

> [!example] Solved Left Factoring Examples
> **Example 3.3 — Dangling-Else Statement Grammar:**
> `S -> iEtS | iEtSeS | a`, $\quad$ `E -> b`
> - Common prefix = **`iEtS`** ($\beta_1 = \varepsilon$ because `iEtS` ends cleanly, $\beta_2 = eS$, unrelated $\gamma = a$):
>   $$\mathbf{S \to iEtS S' \mid a}, \qquad \mathbf{S' \to eS \mid \varepsilon}, \qquad \mathbf{E \to b}$$
>
> **Example 3.4 — Cascaded Longest Common Prefix:**
> `A -> abC | abD | aE | f`
> - Step 1: Longest common prefix between `abC` & `abD` is **`ab`**:
>   `A -> abA' | aE | f`, $\quad$ `A' -> C | D`
> - Step 2: Notice `abA'` and `aE` STILL share prefix **`a`**! Factor again:
>   `A -> a A'' | f`, $\quad$ `A'' -> bA' | E`, $\quad$ `A' -> C | D`!

---

## 3.3 FIRST & FOLLOW Sets (4 Solved Examples)

### Exact 2-Minute Memorizable Rules

**Rules for `FIRST(X)` (`Terminals that can appear at the VERY START of strings from X`):**
1. If `X` is a **terminal**, `FIRST(X) = { X }`.
2. If `X -> ε` is a production, add **`ε`** to `FIRST(X)`.
3. If **`X -> Y1 Y2 ... Yk`**:
   - Add **`FIRST(Y1) - {ε}`** to `FIRST(X)`.
   - **ONLY if `ε ∈ FIRST(Y1)`**, also add **`FIRST(Y2) - {ε}`**... and keep chaining right!
   - Add **`ε`** to `FIRST(X)` **if and only if ALL of `Y1..Yk` derive `ε`**!

**Rules for `FOLLOW(A)` (`Terminals that can appear IMMEDIATELY AFTER Non-Terminal A`):**
1. Place **`$`** (`end-of-input marker`) in **`FOLLOW(Start Symbol)`**.
2. For any rule **`B -> α A β`** (`check EVERY rule RHS where A appears!`):
   - Add **`FIRST(β) - {ε}`** into `FOLLOW(A)`.
3. If **`B -> α A`** (`A` sits at very end) **OR** **`B -> α A β`** where **`ε ∈ FIRST(β)`** (`everything after A can vanish!`):
   - Add **`FOLLOW(B)`** (everything from the **LHS**!) into `FOLLOW(A)`.
4. **Repeat Steps 2–3 until NO set grows (`Fixed-Point`). NEVER put `ε` inside `FOLLOW`!**

> [!example] Solved FIRST & FOLLOW Example 3.5 — Classic Expression Grammar (`#1 Exam Problem!`)
> Grammar:
> - `E  -> T E'`
> - `E' -> + T E' | ε`
> - `T  -> F T'`
> - `T' -> * F T' | ε`
> - `F  -> ( E ) | id`
>
> **Step 1 — `FIRST` (Bottom-Up from `F` upward):**
> - **`FIRST(F)`** = **`{ (, id }`**
> - **`FIRST(T')`** = **`{ *, ε }`**
> - **`FIRST(T)`** = `FIRST(F)` (`since F cannot be ε`) = **`{ (, id }`**
> - **`FIRST(E')`** = **`{ +, ε }`**
> - **`FIRST(E)`** = `FIRST(T)` = **`{ (, id }`**
>
> **Step 2 — `FOLLOW` (Top-Down + Propagation):**
> - **`FOLLOW(E)`:** Start symbol gets **`$`**; from `F -> ( E )`, `E` precedes `)`. $\implies$ **`{ $, ) }`**
> - **`FOLLOW(E')`:** Appears at end of `E -> T E'` & `E' -> + T E'` $\implies$ copies `FOLLOW(E)` $\implies$ **`{ $, ) }`**
> - **`FOLLOW(T)`:** In `E -> T E'` & `E' -> + T E'`, `T` is followed by `E'`: add `FIRST(E') - {ε} = { + }`, PLUS since `E' =>* ε`, also copy `FOLLOW(E) = { $, ) }` $\implies$ **`{ +, ), $ }`**
> - **`FOLLOW(T')`:** Appears at end of `T -> F T'` & `T' -> * F T'` $\implies$ copies `FOLLOW(T)` $\implies$ **`{ +, ), $ }`**
> - **`FOLLOW(F)`:** Followed by `T'`: add `FIRST(T') - {ε} = { * }`, PLUS since `T' =>* ε`, copy `FOLLOW(T) = { +, ), $ }` $\implies$ **`{ *, +, ), $ }`**

> [!example] Solved FIRST & FOLLOW Example 3.6 — Full Nullable Chain (`ε` Propagation Test)
> `S -> A B C D E`, `A -> a | ε`, `B -> b | ε`, `C -> c`, `D -> d | ε`, `E -> e | ε` *(Notice `C` is NOT nullable!)*
>
> | Non-Terminal | `FIRST` | `FOLLOW` |
> |---|---|---|
> | **`S`** | `{ a, b, c }` *(stops at `C` since `C` has NO `ε`!)* | **`{ $ }`** |
> | **`A`** | `{ a, ε }` | Look after `A`: `B C D E`. Add `FIRST(B)-{ε}={b}`. Since `B=>*ε`, add `FIRST(C)={c}` and STOP! $\implies$ **`{ b, c }`** |
> | **`B`** | `{ b, ε }` | Look after `B`: `C` (`not nullable!`) $\implies$ **`{ c }`** |
> | **`C`** | `{ c }` | Look after `C`: `D E`. Add `FIRST(D)-{ε}={d}`; `D=>*ε` so add `FIRST(E)-{ε}={e}`; `E=>*ε` so add `FOLLOW(S)={$}` $\implies$ **`{ d, e, $ }`** |
> | **`D`** | `{ d, ε }` | `FIRST(E)-{ε} + FOLLOW(S)` $\implies$ **`{ e, $ }`** |
> | **`E`** | `{ e, ε }` | At end of `S` $\implies$ `FOLLOW(S)` $\implies$ **`{ $ }`** |

> [!example] Solved FIRST & FOLLOW Example 3.7 — Repeated Occurrences on Same RHS
> `S -> A a A b | B b B a`, $\quad$ `A -> ε`, $\quad$ `B -> ε`
> - **`FIRST(A)`** = `{ ε }`, **`FIRST(B)`** = `{ ε }`, **`FIRST(S)`** = `(FIRST(A)-{ε}) ∪ {a} ∪ (FIRST(B)-{ε}) ∪ {b}` = **`{ a, b }`**! *(Why `{a, b}` without `ε`? Because after `A` vanishes, terminal `a` MUST appear!)*
> - **`FOLLOW(S)`** = **`{ $ }`**
> - **`FOLLOW(A)`:** Appears TWICE in `A a A b`: `1st A` precedes `a`, `2nd A` precedes `b` $\implies$ **`{ a, b }`**!
> - **`FOLLOW(B)`:** Appears TWICE in `B b B a`: precedes `b` AND `a` $\implies$ **`{ a, b }`**!

> [!example] Solved FIRST & FOLLOW Example 3.8 — Classic Mixed University Grammar
> `S -> a B D h`, $\quad$ `B -> c C`, $\quad$ `C -> b C | ε`, $\quad$ `D -> E F`, $\quad$ `E -> g | ε`, $\quad$ `F -> f | ε`
>
> | Non-Terminal | `FIRST` | `FOLLOW` |
> |---|---|---|
> | **`S`** | `{ a }` | **`{ $ }`** |
> | **`B`** | `{ c }` | After `B` is `D h`. `FIRST(D)-{ε} = {g, f}`; since **`D =>* ε`** (`both E,F nullable!`), add `FIRST(h)={h}` $\implies$ **`{ g, f, h }`** |
> | **`C`** | `{ b, ε }` | Copies `FOLLOW(B)` $\implies$ **`{ g, f, h }`** |
> | **`D`** | `{ g, f, ε }` *(both `E` and `F` can vanish!)* | Followed by `h` $\implies$ **`{ h }`** |
> | **`E`** | `{ g, ε }` | Followed by `F` (`FIRST(F)-{ε}={f}` + `F=>*ε` so copy `FOLLOW(D)={h}`) $\implies$ **`{ f, h }`** |
> | **`F`** | `{ f, ε }` | At end of `D -> E F` $\implies$ `FOLLOW(D)` = **`{ h }`** |

> [!warning] **Module 3 Common Exam Mistakes**
> 1. Putting **`ε`** inside **`FOLLOW`** sets (`FOLLOW` contains ONLY terminals + `$`, NEVER `ε`!).
> 2. Forgetting **`$`** inside `FOLLOW(Start Symbol)`.
> 3. Stopping `FIRST`/`FOLLOW` early on nullable chains (`D -> E F` when BOTH `E, F` are nullable!) OR forgetting that a **non-nullable** symbol like `C` blocks `FOLLOW` from reaching `FOLLOW(LHS)`.
> 4. Scanning ONLY the first occurrence of `A` on an RHS (`S -> A a A b` has `a` AND `b`!).

### Quick Practice Set (Module 3)
Compute **`FIRST`** and **`FOLLOW`** for:
1. **P3.1:** `S -> a A b | c`, $\quad$ `A -> d A | ε`
2. **P3.2:** `S -> B b | C d`, $\quad$ `B -> a B | ε`, $\quad$ `C -> c C | ε`
3. **P3.3:** `S -> ( L ) | a`, $\quad$ `L -> S L'`, $\quad$ `L' -> , S L' | ε`

**Answer Key:**
- **P3.1:** `FIRST(S)={a, c}`, `FIRST(A)={d, ε}` | `FOLLOW(S)={$}`, `FOLLOW(A)={b}`.
- **P3.2:** `FIRST(B)={a, ε}`, `FIRST(C)={c, ε}`, `FIRST(S)={a, b, c, d}` | `FOLLOW(S)={$}`, `FOLLOW(B)={b}`, `FOLLOW(C)={d}`.
- **P3.3:** `FIRST(S)=FIRST(L)={(, a}`, `FIRST(L')={,, ε}` | `FOLLOW(S)={$, ), ,}`, `FOLLOW(L)=FOLLOW(L')={)}`.

---

# Module 4 - LL(1) Predictive Parsing

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

> [!important] Stack Convention Rule (NEVER Mix Top-Down vs. Bottom-Up!)
> - In **Top-Down `LL(1)`**, the **Stack Top sits on the LEFT** (`E $` pops `E` from the left end and pushes `T E'` in exact left-to-right RHS order $\to$ `T E' $`).
> - What does **`LL(1)`** stand for? **1st `L`** = Scan input Left-to-right • **2nd `L`** = Construct **Leftmost Derivation** • **`1`** = `1` lookahead token!

## 4.1 LL(1) Conditions & 2-Minute Table Algorithm

### Conditions for a Grammar $G$ to Be `LL(1)`
1. **$G$ must NOT be Left-Recursive** and **must NOT be Ambiguous**.
2. For EVERY Non-Terminal with multiple rules `A -> α | β`, the `SELECT` sets must be **completely disjoint** (`no cell in the table holds ≥ 2 entries!`):
   - **Rule A:** `FIRST(α) ∩ FIRST(β) = ∅`.
   - **Rule B:** If `ε ∈ FIRST(α)`, then **`FIRST(β) ∩ FOLLOW(A) = ∅`** (cannot also start `β` with anything allowed after `A`!).

### 2-Minute `LL(1)` Table Construction Algorithm
Build a grid: **Rows = Non-Terminals**, **Columns = Terminals + `$` (`NEVER put ε as a column!`)**.
For EVERY production **`A -> α`**:
1. For each terminal **`a ∈ FIRST(α)`** (`ignoring ε`): place `A -> α` in cell **`M[A, a]`**.
2. If **`ε ∈ FIRST(α)`**: for every terminal **`b ∈ FOLLOW(A)`** (`including $` if present!), place `A -> α` in cell **`M[A, b]`**.

---

## 4.2 3 Complete Solved LL(1) Examples

> [!example] Example 4.1 (University Classic) — Expression Grammar on `id + id * id`
> Using our verified `FIRST` & `FOLLOW` sets from Module 3 (`Example 3.5`):
> - `FIRST(E)=FIRST(T)=FIRST(F)={(, id}` | `FIRST(E')={+, ε}` | `FIRST(T')={*, ε}`
> - `FOLLOW(E)=FOLLOW(E')={$, )}` | `FOLLOW(T)=FOLLOW(T')={+, ), $}` | `FOLLOW(F)={*, +, ), $}`
>
> **Step 1 — `LL(1)` Parsing Table:** *(Every cell has $\le 1$ entry $\implies$ **Valid LL(1) Grammar!**)*
>
> | Non-Terminal | `id` | `+` | `*` | `(` | `)` | `$` |
> |---|---|---|---|---|---|---|
> | **`E`** | `E -> T E'` | — | — | `E -> T E'` | — | — |
> | **`E'`** | — | `E' -> + T E'` | — | — | `E' -> ε` | `E' -> ε` |
> | **`T`** | `T -> F T'` | — | — | `T -> F T'` | — | — |
> | **`T'`** | — | `T' -> ε` | `T' -> * F T'` | — | `T' -> ε` | `T' -> ε` |
> | **`F`** | `F -> id` | — | — | `F -> ( E )` | — | — |
>
> **Step 2 — Complete Parsing Trace on `id + id * id` (`Stack Top on LEFT`):**
>
> | Step | Stack (`Top = LEFT`) | Input Buffer | Action / Production Applied |
> |---|---|---|---|
> | `1` | `E $` | `id + id * id $` | Output `E -> T E'` |
> | `2` | `T E' $` | `id + id * id $` | Output `T -> F T'` |
> | `3` | `F T' E' $` | `id + id * id $` | Output `F -> id` |
> | `4` | `id T' E' $` | `id + id * id $` | **Match `id`** (pop stack & advance input) |
> | `5` | `T' E' $` | `+ id * id $` | Output `T' -> ε` (pop `T'`) |
> | `6` | `E' $` | `+ id * id $` | Output `E' -> + T E'` |
> | `7` | `+ T E' $` | `+ id * id $` | **Match `+`** |
> | `8` | `T E' $` | `id * id $` | Output `T -> F T'` |
> | `9` | `F T' E' $` | `id * id $` | Output `F -> id` |
> | `10` | `id T' E' $` | `id * id $` | **Match `id`** |
> | `11` | `T' E' $` | `* id $` | Output `T' -> * F T'` |
> | `12` | `* F T' E' $` | `* id $` | **Match `*`** |
> | `13` | `F T' E' $` | `id $` | Output `F -> id` |
> | `14` | `id T' E' $` | `id $` | **Match `id`** |
> | `15` | `T' E' $` | `$` | Output `T' -> ε` |
> | `16` | `E' $` | `$` | Output `E' -> ε` |
> | `17` | **`$`** | **`$`** | **`ACCEPT!`** |

```mermaid
flowchart TD
    E0["E"] --> T0["T"]
    E0 --> E1["E'"]
    T0 --> F0["F"]
    T0 --> T1["T'"]
    F0 --> ID0["id"]
    T1 --> EPS0["ε"]
    E1 --> PL["+"]
    E1 --> T2["T"]
    E1 --> E2["E'"]
    T2 --> F1["F"]
    T2 --> T3["T'"]
    F1 --> ID1["id"]
    T3 --> ST["*"]
    T3 --> F2["F"]
    T3 --> T4["T'"]
    F2 --> ID2["id"]
    T4 --> EPS1["ε"]
    E2 --> EPS2["ε"]
```

> [!example] Example 4.2 (Easy + Invalid String Rejection) — `S -> a B a`, `B -> b B | ε`
> **Step 1 — `FIRST` & `FOLLOW`:** `FIRST(S) = { a }`, `FIRST(B) = { b, ε }` | `FOLLOW(S) = { $ }`, `FOLLOW(B) = { a }`.
>
> **Step 2 — `LL(1)` Table:**
>
> | Non-Terminal | `a` | `b` | `$` |
> |---|---|---|---|
> | **`S`** | `S -> a B a` | — | — |
> | **`B`** | `B -> ε` *(from `FOLLOW(B)`)* | `B -> b B` | — |
>
> **Step 3A — Accept Trace on Valid String `"abba"` (`Top = LEFT`):**
>
> | Step | Stack (`Top = LEFT`) | Input | Action |
> |---|---|---|---|
> | `1` | `S $` | `a b b a $` | Output `S -> a B a` |
> | `2` | `a B a $` | `a b b a $` | Match `a` |
> | `3` | `B a $` | `b b a $` | Output `B -> b B` |
> | `4` | `b B a $` | `b b a $` | Match `b` |
> | `5` | `B a $` | `b a $` | Output `B -> b B` |
> | `6` | `b B a $` | `b a $` | Match `b` |
> | `7` | `B a $` | `a $` | Output `B -> ε` |
> | `8` | `a $` | `a $` | Match `a` |
> | `9` | **`$`** | **`$`** | **`ACCEPT!`** |
>
> **Step 3B — Reject Trace on Invalid String `"ab"`:**
>
> | Step | Stack (`Top = LEFT`) | Input | Action |
> |---|---|---|---|
> | `1` | `S $` | `a b $` | Output `S -> a B a` |
> | `2` | `a B a $` | `a b $` | Match `a` |
> | `3` | `B a $` | `b $` | Output `B -> b B` |
> | `4` | `b B a $` | `b $` | Match `b` |
> | `5` | **`B a $`** | **`$`** | **`ERROR!` Cell `M[B, $]` is empty — string rejected!** |

> [!example] Example 4.3 (LL(1) Conflict Proof) — Left-Factored Dangling-Else Grammar
> Grammar: `S -> i E t S S' | a`, $\quad$ `S' -> e S | ε`, $\quad$ `E -> b`
> - **`FIRST`:** `FIRST(S) = { i, a }`, `FIRST(S') = { e, ε }`, `FIRST(E) = { b }`.
> - **`FOLLOW`:**
>   - `FOLLOW(S)`: `$` from Start + `S -> i E t S S'` gives `FIRST(S')-{ε} = { e }`, and `S'=>*ε` propagates `FOLLOW(S)` + `S' -> e S` propagates `FOLLOW(S')` $\implies$ **`{ e, $ }`**.
>   - `FOLLOW(S')`: At end of `S` $\implies$ copies `FOLLOW(S)` = **`{ e, $ }`**.
>   - `FOLLOW(E)`: Precedes `t` $\implies$ **`{ t }`**.
>
> **`LL(1)` Parsing Table (Spot the Collision!):**
>
> | Non-Terminal | `a` | `b` | `e` | `i` | `t` | `$` |
> |---|---|---|---|---|---|---|
> | **`S`** | `S -> a` | — | — | `S -> i E t S S'` | — | — |
> | **`S'`** | — | — | **`S' -> e S` , `S' -> ε`** | — | — | `S' -> ε` |
> | **`E`** | — | `E -> b` | — | — | — | — |
>
> **Conclusion:** Cell **`M[S', e]`** holds **TWO competing productions** (`FIRST(eS)={e}` overlaps `FOLLOW(S')={e,$}`) $\implies$ **Grammar is NOT `LL(1)`** (matches ambiguous `if-then-else` conflict; resolved cleanly in practice by picking `S' -> e S`!).

> [!warning] **Module 4 Common Exam Mistakes**
> 1. Creating an `ε` column inside the `LL(1)` table! **`ε` is NEVER a column** — `A -> ε` goes under terminals of **`FOLLOW(A)`**!
> 2. Pushing RHS symbols onto the stack backwards when showing `Top = LEFT` (`E -> T E'` must appear as `T E' $`, NOT `E' T $`!).
> 3. Silently deleting one conflicting rule instead of **explicitly writing BOTH entries in the conflicting cell** (`M[S', e] = {S' -> eS, S' -> ε}`) to prove why a grammar is NOT `LL(1)`!

### Quick Practice Set (Module 4)
1. **P4.1:** Construct the `LL(1)` table for **`S -> ( L ) | a`**, **`L -> S L'`**, **`L' -> , S L' | ε`** and trace **`( a , a )`**. Is it `LL(1)`?
2. **P4.2:** Is `S -> a S b | S | ε` `LL(1)`? Why?

**Answer Key:** **P4.1:** Yes, **`LL(1)`** (`0` conflicts)! Table: `M[S,(]=S->(L)`, `M[S,a]=S->a`, `M[L,(]=M[L,a]=L->SL'`, `M[L',,]=L'->,SL'`, `M[L',)]=L'->ε`. Accepted in 12 trace steps. **P4.2:** **NO** — left-recursive (`S -> S`) AND `FIRST/FOLLOW` conflicts (`a` overlaps).

---

# Module 5 - Bottom-Up Parsing: Shift-Reduce & Operator Precedence

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

> [!important] Bottom-Up Stack Convention
> In ALL Bottom-Up parsers (**Shift-Reduce, Operator Precedence, LR(0), SLR(1)**), **`$` sits on the LEFT (`bottom`) and the Stack Top sits on the RIGHT!** E.g. `$ E + id` has **`id`** right on top ready to reduce!

## 5.1 Bottom-Up Theory: Handles, Pruning & Viable Prefixes

- **Rightmost Derivation (`RMD`) in Reverse:** Bottom-up parsing starts with the input string `id + id * id` and repeatedly replaces matching sub-patterns (**Handles**) with their LHS Non-Terminal until only the Start Symbol **`S`** remains!
- **Handle (Strict Definition):** A substring `β` matching the RHS of `A -> β` **at the exact position** where replacing `β` with `A` reverses the *last* step of a **Rightmost Derivation** (`never replace just any matching substring blindly — e.g. reducing E+E before evaluating E*E violates operator precedence!`).
- **Handle Pruning:** Stripping handles step-by-step back toward Start Symbol `S`.
- **Viable Prefix:** Any prefix of a right-sentential form that **does not extend past the right end of its handle** (`all strings allowed on a Bottom-Up stack without error!`).
- **2 Bottom-Up Conflicts:**
  1. **Shift-Reduce (`S/R`) Conflict:** Parser cannot decide whether to **Shift** the next lookahead symbol OR **Reduce** the current stack top into a Non-Terminal.
  2. **Reduce-Reduce (`R/R`) Conflict:** Parser sees a handle on top that matches **two different productions (`A -> β` vs `B -> β`)** and cannot tell which to pick!

---

## 5.2 Shift-Reduce Parsing (3 Solved Examples)

**The 4 Valid Actions:**
1. **`Shift`:** Push current input terminal onto stack top (`right`) and advance input pointer.
2. **`Reduce A -> β`:** Pop handle `β` from stack top (`right`) and push `A`.
3. **`Accept`:** Stack contains ONLY **`$ S`** and input points to **`$`**.
4. **`Error`:** No valid shift or accept/reduce exists $\implies$ syntax error!

> [!example] Example 5.1 — Arithmetic Expression (`E -> E + E | E * E | id`) on `id + id * id`
> | Step | Stack (`Top = RIGHT`) | Input Buffer | Action Taken |
> |---|---|---|---|
> | `1` | `$` | `id + id * id $` | **Shift `id`** |
> | `2` | `$ id` | `+ id * id $` | **Reduce** `E -> id` |
> | `3` | `$ E` | `+ id * id $` | **Shift `+`** |
> | `4` | `$ E +` | `id * id $` | **Shift `id`** |
> | `5` | `$ E + id` | `* id $` | **Reduce** `E -> id` |
> | `6` | **`$ E + E`** | **`* id $`** | **Shift `*`** *(Why NOT reduce `E+E`? Because `*` binds tighter than `+`!)* |
> | `7` | `$ E + E *` | `id $` | **Shift `id`** |
> | `8` | `$ E + E * id` | `$` | **Reduce** `E -> id` |
> | `9` | `$ E + E * E` | `$` | **Reduce** handle `E * E` (`E -> E * E`) |
> | `10` | `$ E + E` | `$` | **Reduce** handle `E + E` (`E -> E + E`) |
> | `11` | **`$ E`** | **`$`** | **`ACCEPT!`** |

> [!example] Example 5.2 — Nested Parentheses & Lists (`S -> ( L ) | a`, `L -> L , S | S`) on `( a , ( a , a ) )`
> | Step | Stack (`Top = RIGHT`) | Input | Action |
> |---|---|---|---|
> | `1` | `$` | `( a , ( a , a ) ) $` | Shift `(` |
> | `2` | `$ (` | `a , ( a , a ) ) $` | Shift `a` |
> | `3` | `$ ( a` | `, ( a , a ) ) $` | Reduce `S -> a` |
> | `4` | `$ ( S` | `, ( a , a ) ) $` | Reduce `L -> S` |
> | `5` | `$ ( L` | `, ( a , a ) ) $` | Shift `,` |
> | `6` | `$ ( L ,` | `( a , a ) ) $` | Shift `(` |
> | `7` | `$ ( L , (` | `a , a ) ) $` | Shift `a` |
> | `8` | `$ ( L , ( a` | `, a ) ) $` | Reduce `S -> a` |
> | `9` | `$ ( L , ( S` | `, a ) ) $` | Reduce `L -> S` |
> | `10` | `$ ( L , ( L` | `, a ) ) $` | Shift `,` |
> | `11` | `$ ( L , ( L ,` | `a ) ) $` | Shift `a` |
> | `12` | `$ ( L , ( L , a` | `) ) $` | Reduce `S -> a` |
> | `13` | `$ ( L , ( L , S` | `) ) $` | Reduce `L -> L , S` |
> | `14` | `$ ( L , ( L` | `) ) $` | Shift `)` |
> | `15` | `$ ( L , ( L )` | `) $` | Reduce `S -> ( L )` |
> | `16` | `$ ( L , S` | `) $` | Reduce `L -> L , S` |
> | `17` | `$ ( L` | `) $` | Shift `)` |
> | `18` | `$ ( L )` | `$` | Reduce `S -> ( L )` |
> | `19` | **`$ S`** | **`$`** | **`ACCEPT!`** |

> [!example] Example 5.3 — Shift-Reduce Conflict Demonstration (`Unambiguous Rules Missing!`)
> Using ambiguous grammar `E -> E + E | id` on **`id + id + id`**:
> - After `4` steps, **Stack = `$ E + E`**, **Input = `+ id $`**.
> - **Conflict!** Without associativity rules (`left vs right`), the Shift-Reduce parser faces TWO legal moves:
>   1. **Reduce `E -> E + E`** (`evaluates left-to-right: (id + id) + id`), OR
>   2. **Shift `+`** (`evaluates right-to-left: id + (id + id)`).
> - Neither move can be ruled wrong purely from the ambiguous CFG! *(Why precedence/associativity declarations or unambiguous `LR`/`Operator Precedence` tables are essential!)*

---

## 5.3 Operator Precedence Parsing (2 Complete Solved Examples)

### 1. Operator Grammar Requirements (`2 Strict Rules — Memorize!`)
A grammar is an **Operator Grammar** *if and only if*:
1. **NO `ε` (`null`) productions** exist anywhere.
2. **NO two Non-Terminals appear adjacent** on any RHS (`e.g. A -> B C` is FORBIDDEN!).

### 2. Three Precedence Relations (`a` = stack terminal, `b` = input terminal)
- **`a <. b`** (`a` **yields precedence** to `b` $\implies$ **SHIFT `b`**!)
- **`a =. b`** (`a` has **equal precedence** to `b`, e.g., matching `(` & `)` $\implies$ **SHIFT `b`**!)
- **`a .> b`** (`a` **takes precedence** over `b` $\implies$ **POP handle & REDUCE** back until the preceding `<.`!)

### 3. 2-Minute `LEADING(A)` & `TRAILING(A)` Rules
- **`LEADING(A)`** (`First terminal appearing anywhere at start of A`):
  1. For `A -> a...` or `A -> B a...`: terminal `a` belongs to **`LEADING(A)`**.
  2. For `A -> B...`: copy everything in **`LEADING(B)`** into **`LEADING(A)`**.
- **`TRAILING(A)`** (`Last terminal appearing anywhere at end of A`):
  1. For `A -> ...a` or `A -> ...a B`: terminal `a` belongs to **`TRAILING(A)`**.
  2. For `A -> ...B`: copy everything in **`TRAILING(B)`** into **`TRAILING(A)`**.

**How to Build the Operator Precedence Table From Grammar Rules:**
- Whenever `a b` or `a B b` appears on an RHS $\implies$ set **`a =. b`**.
- Whenever `a B` appears on an RHS $\implies$ for every $t \in \text{LEADING}(B)$, set **`a <. t`**.
- Whenever `B b` appears on an RHS $\implies$ for every $t \in \text{TRAILING}(B)$, set **`t .> b`**.
- Always add: **`$ <. t`** for $t \in \text{LEADING}(S)$ and **`t .> $`** for $t \in \text{TRAILING}(S)$!

> [!example] Example 5.4 (Classic Exam Problem) — Arithmetic Operator Precedence (`id + id * id`)
> Grammar: `E -> E + T | T`, $\quad$ `T -> T * F | F`, $\quad$ `F -> ( E ) | id`.
> *(Check: Any `ε`? No! Any adjacent Non-Terminals? No (`E + T` has `+` between them)! $\implies$ **Valid Operator Grammar!**)*
>
> **Step 1 — Compute `LEADING` & `TRAILING`:**
> - `F -> ( E ) | id` $\implies$ `LEADING(F) = { (, id }`, `TRAILING(F) = { ), id }`
> - `T -> T * F | F` $\implies$ adds `*` + `F`'s sets $\implies$ `LEADING(T) = { *, (, id }`, `TRAILING(T) = { *, ), id }`
> - `E -> E + T | T` $\implies$ adds `+` + `T`'s sets $\implies$ **`LEADING(E) = { +, *, (, id }`**, **`TRAILING(E) = { +, *, ), id }`**
>
> **Step 2 — Operator Precedence Relation Table:** *(Row = Stack Topmost Terminal `a`, Col = Lookahead `b`)*
> *(From `E -> E+T`: `TRAILING(E) .> +`, `+ <. LEADING(T)`; from `T -> T*F`: `TRAILING(T) .> *`, `* <. LEADING(F)`; from `F -> (E)`: `( =. )`, `( <. LEADING(E)`, `TRAILING(E) .> )`; plus `$` boundary!)*
>
> | `a \ b` | `id` | `+` | `*` | `(` | `)` | `$` |
> |---|---|---|---|---|---|---|
> | **`id`** | — | **`.>`** | **`.>`** | — | **`.>`** | **`.>`** |
> | **`+`** | **`<.`** | **`.>`** | **`<.`** | **`<.`** | **`.>`** | **`.>`** |
> | **`*`** | **`<.`** | **`.>`** | **`.>`** | **`<.`** | **`.>`** | **`.>`** |
> | **`(`** | **`<.`** | **`<.`** | **`<.`** | **`<.`** | **`=.`** | — |
> | **`)`** | — | **`.>`** | **`.>`** | — | **`.>`** | **`.>`** |
> | **`$`** | **`<.`** | **`<.`** | **`<.`** | **`<.`** | — | **`ACCEPT`** |
>
> **Step 3 — Parse Trace on `id + id * id` (`Top = RIGHT`):** *(Note: Operator precedence inspects ONLY relations between terminals!)*
>
> | Step | Stack (`Top = RIGHT`) | Rel (`Top ? Input`) | Input | Action |
> |---|---|---|---|---|
> | `1` | `$` | `$ <. id` | `id + id * id $` | **Shift** `id` |
> | `2` | `$ id` | `id .> +` | `+ id * id $` | **Reduce** handle `<. id .>` (`F->id, T->F, E->T`) |
> | `3` | `$ E` *(top term `$`)* | `$ <. +` | `+ id * id $` | **Shift** `+` |
> | `4` | `$ E +` | `+ <. id` | `id * id $` | **Shift** `id` |
> | `5` | `$ E + id` | `id .> *` | `* id $` | **Reduce** `id` (`F->id, T->F`) |
> | `6` | `$ E + T` *(top term `+`)* | `+ <. *` | `* id $` | **Shift** `*` |
> | `7` | `$ E + T *` | `* <. id` | `id $` | **Shift** `id` |
> | `8` | `$ E + T * id` | `id .> $` | `$` | **Reduce** `id` (`F->id`) |
> | `9` | `$ E + T * F` *(top term `*`)* | `* .> $` | `$` | **Reduce** `T * F` (`T -> T * F`) |
> | `10` | `$ E + T` *(top term `+`)* | `+ .> $` | `$` | **Reduce** `E + T` (`E -> E + T`) |
> | `11` | **`$ E`** *(top term `$`)* | **`$ = $`** | **`$`** | **`ACCEPT!`** |

> [!example] Example 5.5 — List & Caret Grammar (`S -> ( T ) | a | ^`, `T -> T , S | S`)
> **Step 1 — `LEADING` & `TRAILING`:**
> - `LEADING(S) = { (, a, ^ }`, `TRAILING(S) = { ), a, ^ }`
> - `LEADING(T) = { ,, (, a, ^ }`, `TRAILING(T) = { ,, ), a, ^ }`
>
> **Step 2 — Precedence Table:**
> - `( =. )`, `( <. LEADING(T)`, `TRAILING(T) .> )`, `TRAILING(T) .> ,`, `, <. LEADING(S)`, `$ <. LEADING(S)`, `TRAILING(S) .> $`:
>
> | `a \ b` | `a` | `^` | `(` | `)` | `,` | `$` |
> |---|---|---|---|---|---|---|
> | **`a`** | — | — | — | **`.>`** | **`.>`** | **`.>`** |
> | **`^`** | — | — | — | **`.>`** | **`.>`** | **`.>`** |
> | **`(`** | **`<.`** | **`<.`** | **`<.`** | **`=.`** | **`<.`** | — |
> | **`)`** | — | — | — | **`.>`** | **`.>`** | **`.>`** |
> | **`,`** | **`<.`** | **`<.`** | **`<.`** | **`.>`** | **`.>`** | — |
> | **`$`** | **`<.`** | **`<.`** | **`<.`** | — | — | **`ACCEPT`** |
>
> *(Notice: `(` with `,` has `( <. ,` because `,` is in `LEADING(T)` and `( =. )` matches balanced parentheses!)*

> [!warning] **Module 5 Common Exam Mistakes**
> 1. Putting Non-Terminals inside `LEADING`/`TRAILING` or inside the Operator Precedence Table — **ONLY TERMINALS + `$` exist in `LEADING`, `TRAILING`, and the table!**
> 2. Checking precedence against a Non-Terminal on top of the stack (`$ E + T`) — **ignore the Non-Terminal** and check the **topmost TERMINAL** (`+` vs `*`)!
> 3. Forgetting that **`ε` productions OR adjacent Non-Terminals (`A -> B C`)** automatically disqualify a grammar from being an Operator Grammar!

### Quick Practice Set (Module 5)
1. **P5.1:** Trace Shift-Reduce (`Stack | Input | Action`) on **`id * id`** using `E -> E * E | id`.
2. **P5.2:** Check whether **`S -> A B | c`, `A -> a`, `B -> b`** is a valid Operator Grammar. Compute `LEADING(S)` if `S -> a A b`, `A -> c A d | e`.

**Answer Key:** **P5.1:** `Shift id -> Red E->id -> Shift * -> Shift id -> Red E->id -> Red E->E*E -> ACCEPT` (`7` steps). **P5.2:** First grammar (`S -> A B`) is **NOT** an Operator Grammar (adjacent Non-Terminals `A B`!). Second grammar (`S -> aAb, A -> cAd | e`): `LEADING(S)={a}`, `LEADING(A)={c, e}`.

---

# Module 6 - LR(0) Canonical Collection of Items & DFA

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

> [!important] What Does **`LR(k)`** Mean & Why **Augmented Grammar**?
> - **`L`** = Scan input Left-to-right • **`R`** = Construct **Rightmost Derivation IN REVERSE** • **`k`** = `k` lookahead tokens (`LR(0)` uses **`0`** lookahead when reducing!).
> - **Why Augment (`S' -> S`)?** So the parser has **ONE single dedicated goal item (`S' -> S •`)** telling it strictly when to **`ACCEPT`** and halt!

## 6.1 LR(0) Items, `CLOSURE(I)` & `GOTO(I, X)` Made Dead Simple

- **What Is an `LR(0)` Item?** A production with **one dot (`•`)** anywhere on the RHS showing **"how much has already been seen on the stack vs. what we still expect next"**:
  - `A -> • X Y Z`: Nothing seen yet (`expecting X Y Z`).
  - `A -> X • Y Z`: Seen `X` on stack; expecting `Y Z` next.
  - `A -> X Y Z •`: **Complete / Final Item** (`entire handle seen on stack -> ready to REDUCE!`).
- **2-Minute `CLOSURE(I)` Rule (`Look IMMEDIATELY Right of the Dot!`):**
  1. Copy all starting items into `CLOSURE(I)`.
  2. If ANY item has **`•` directly before a Non-Terminal `B`** (`A -> α • B γ`), **add ALL `B -> • δ` rules** into the same set!
  3. Repeat until no new items appear! *(Note: If `•` precedes a **terminal** `a`, DO NOT expand anything!)*
- **2-Minute `GOTO(I, X)` Rule (`Advance the Dot Past X!`):**
  1. Grab all items in `I` where `•` sits immediately before symbol **`X`** (`terminal` OR `non-terminal`).
  2. Move `•` **one step right** past `X` (`A -> α • X β` becomes `A -> α X • β`).
  3. Take **`CLOSURE(...)`** of those shifted items!
- **`LR(0)` Table Filling Rules:**
  - If `[A -> α • a β]` is in `I_i` and `GOTO(I_i, a) = I_j` (`terminal a`): put **`sj`** (`shift j`) in **`ACTION[i, a]`**.
  - If `[A -> α • B β]` is in `I_i` and `GOTO(I_i, B) = I_j` (`non-terminal B`): put **`j`** in **`GOTO[i, B]`**.
  - If `[S' -> S •]` is in `I_i`: put **`acc`** in **`ACTION[i, $]`**.
  - If `[A -> α •]` (`A != S'`) is in `I_i`: put **`r_k`** (`reduce by rule k`) across **ALL TERMINAL COLUMNS (including `$`!)** in row `i`! *(This greedy whole-row reduction is why `LR(0)` suffers conflicts fixed by `SLR(1)`!)*

---

## 6.2 3 Complete Solved LR(0) Examples (+ Mermaid DFAs)

> [!example] Example 6.1 (Easy Conflict-Free `LR(0)`) — `1: S -> A A`, `2: A -> a A`, `3: A -> b`
> **Step 1 — Augment:** `(0) S' -> S`, `(1) S -> A A`, `(2) A -> a A`, `(3) A -> b`.
>
> **Step 2 — Canonical `LR(0)` Item Sets (`I0 .. I6`):**
> - **`I0 = CLOSURE({ S' -> • S })`:**
>   `S' -> • S` | `S -> • A A` | `A -> • a A` | `A -> • b`
> - **`I1 = GOTO(I0, A)`:** `S -> A • A`, `A -> • a A`, `A -> • b`
> - **`I2 = GOTO(I0, S)`:** `S' -> S •` *(Accept state!)*
> - **`I3 = GOTO(I0, a)`:** `A -> a • A`, `A -> • a A`, `A -> • b`
> - **`I4 = GOTO(I0, b)`:** `A -> b •` *(Reduce `r3`)*
> - **`I5 = GOTO(I1, A)`:** `S -> A A •` *(Reduce `r1`)*; Note `GOTO(I1, a) = I3`, `GOTO(I1, b) = I4`!
> - **`I6 = GOTO(I3, A)`:** `A -> a A •` *(Reduce `r2`)*; Note `GOTO(I3, a) = I3` *(self-loop!)*, `GOTO(I3, b) = I4`!
>
> **Step 3 — Complete `LR(0)` Parsing Table:** *(Max 1 entry per cell $\implies$ **Valid `LR(0)` Grammar!**)*
>
> | State | `ACTION: a` | `ACTION: b` | `ACTION: $` | `GOTO: A` | `GOTO: S` |
> |---|---|---|---|---|---|
> | **`0`** | `s3` | `s4` | — | `1` | `2` |
> | **`1`** | `s3` | `s4` | — | `5` | — |
> | **`2`** | — | — | **`acc`** | — | — |
> | **`3`** | `s3` | `s4` | — | `6` | — |
> | **`4`** | `r3` | `r3` | `r3` | — | — |
> | **`5`** | `r1` | `r1` | `r1` | — | — |
> | **`6`** | `r2` | `r2` | `r2` | — | — |

```mermaid
stateDiagram-v2
    I0 --> I1: A
    I0 --> I2: S
    I0 --> I3: a
    I0 --> I4: b
    I1 --> I5: A
    I1 --> I3: a
    I1 --> I4: b
    I3 --> I6: A
    I3 --> I3: a
    I3 --> I4: b
```

> [!example] Example 6.2 (Medium Conflict-Free `LR(0)`) — List Grammar `(1) S -> ( L )`, `(2) S -> a`, `(3) L -> L , S`, `(4) L -> S`
> **Step 1 — Canonical Item Sets (`I0 .. I8`):**
> - **`I0`:** `S' -> • S`, `S -> • ( L )`, `S -> • a`
> - **`I1 = GOTO(I0, S)`:** `S' -> S •`
> - **`I2 = GOTO(I0, '(')`:** `S -> ( • L )`, `L -> • L , S`, `L -> • S`, `S -> • ( L )`, `S -> • a`
> - **`I3 = GOTO(I0, 'a')`:** `S -> a •`
> - **`I4 = GOTO(I2, L)`:** `S -> ( L • )`, `L -> L • , S`
> - **`I5 = GOTO(I2, S)`:** `L -> S •`
> - *(Inside `I2`, `GOTO(I2, '(') = I2` self-loop, `GOTO(I2, 'a') = I3`!)*
> - **`I6 = GOTO(I4, ')')`:** `S -> ( L ) •`
> - **`I7 = GOTO(I4, ',')`:** `L -> L , • S`, `S -> • ( L )`, `S -> • a`
> - **`I8 = GOTO(I7, S)`:** `L -> L , S •`; *(Also `GOTO(I7, '(') = I2`, `GOTO(I7, 'a') = I3`!)*
>
> **Step 2 — Complete `LR(0)` Table (`9` States, Zero Conflicts $\implies$ Valid `LR(0)`):**
>
> | State | `(` | `)` | `,` | `a` | `$` | `L` | `S` |
> |---|---|---|---|---|---|---|---|
> | **`0`** | `s2` | — | — | `s3` | — | — | `1` |
> | **`1`** | — | — | — | — | **`acc`** | — | — |
> | **`2`** | `s2` | — | — | `s3` | — | `4` | `5` |
> | **`3`** | `r2` | `r2` | `r2` | `r2` | `r2` | — | — |
> | **`4`** | — | `s6` | `s7` | — | — | — | — |
> | **`5`** | `r4` | `r4` | `r4` | `r4` | `r4` | — | — |
> | **`6`** | `r1` | `r1` | `r1` | `r1` | `r1` | — | — |
> | **`7`** | `s2` | — | — | `s3` | — | — | `8` |
> | **`8`** | `r3` | `r3` | `r3` | `r3` | `r3` | — | — |

```mermaid
flowchart LR
    I0(["I0"]) -->|"S"| I1(["I1 (acc)"])
    I0 -->|"'(' "| I2(["I2"])
    I0 -->|"'a'"| I3(["I3 (r2)"])
    I2 -->|"L"| I4(["I4"])
    I2 -->|"S"| I5(["I5 (r4)"])
    I2 -->|"'(' (self)"| I2
    I2 -->|"'a'"| I3
    I4 -->|"')'"| I6(["I6 (r1)"])
    I4 -->|"','"| I7(["I7"])
    I7 -->|"S"| I8(["I8 (r3)"])
    I7 -->|"'(' "| I2
    I7 -->|"'a'"| I3
```

> [!example] Example 6.3 (`LR(0)` Shift-Reduce & Reduce-Reduce Conflicts)
> **Part A — Shift-Reduce (`S/R`) Conflict:** `(0) E' -> E`, `(1) E -> T + E`, `(2) E -> T`, `(3) T -> id`
> - **`I0`:** `E' -> • E`, `E -> • T + E`, `E -> • T`, `T -> • id`
> - **`I1 = GOTO(I0, E)`:** `E' -> E •`
> - **`I2 = GOTO(I0, T)`:** **`E -> T • + E`** AND **`E -> T •`** *(BOTH incomplete shift item AND complete reduce item in ONE state!)*
> - **`I3 = GOTO(I0, id)`:** `T -> id •`
> - **`I4 = GOTO(I2, '+')`:** `E -> T + • E`, `E -> • T + E`, `E -> • T`, `T -> • id`
> - **`I5 = GOTO(I4, E)`:** `E -> T + E •` (`GOTO(I4, T) = I2`, `GOTO(I4, id) = I3`)
>
> **Look at Row `2` in the `LR(0)` Table:**
>
> | State | `+` | `id` | `$` | `E` | `T` |
> |---|---|---|---|---|---|
> | **`0`** | — | `s3` | — | `1` | `2` |
> | **`1`** | — | — | `acc` | — | — |
> | **`2`** | **`s4 / r2`** | `r2` | `r2` | — | — |
> | **`3`** | `r3` | `r3` | `r3` | — | — |
> | **`4`** | — | `s3` | — | `5` | `2` |
> | **`5`** | `r1` | `r1` | `r1` | — | — |
>
> **Result:** Cell **`ACTION[2, +]` has Shift-Reduce Conflict (`s4 / r2`)** $\implies$ **NOT `LR(0)`!** *(Why? `LR(0)` puts `r2` blindly across `+` too, even though `FOLLOW(E) = {$}` ONLY — which `SLR(1)` immediately fixes!)*
>
> **Part B — Reduce-Reduce (`R/R`) Conflict:** `(0) S' -> S`, `(1) S -> A`, `(2) S -> B`, `(3) A -> a`, `(4) B -> a`
> - In `I4 = GOTO(I0, a)`: contains **`A -> a •` (`r3`)** AND **`B -> a •` (`r4`)** $\implies$ every terminal cell gets **`r3 / r4`** (**Reduce-Reduce Conflict**!).

> [!warning] **Module 6 Common Exam Mistakes**
> 1. Forgetting to write **`S' -> • S`** inside `I0` (`missing augmented grammar`).
> 2. Stopping **`CLOSURE`** after 1 level instead of expanding **recursively** (`E -> •T` pulls `T -> •F` which pulls `F -> •id`!).
> 3. Forgetting **self-loops** (`GOTO(I2, '(') = I2`!). Always verify transitions for **every symbol after `•` inside every state**, not just brand-new states!
> 4. Putting `reduce` ONLY in `FOLLOW` during an **`LR(0)`** problem — in strict **`LR(0)`**, reductions fill the **ENTIRE row**! (Restricting to `FOLLOW` is **`SLR(1)`**!)

### Quick Practice Set (Module 6)
1. **P6.1:** Compute all Canonical `LR(0)` Item Sets for `(1) S -> a S b`, `(2) S -> a b`. How many states exist?
2. **P6.2:** Does **`S -> a S | b S | ε`** have an `LR(0)` Shift-Reduce conflict? Show which state!

**Answer Key:** **P6.1:** **`6` states (`I0..I5`)**: `I0` (`•aSb, •ab`), `I1=GOTO(I0,S)` (`S'->S•`), `I2=GOTO(I0,a)` (`S->a•Sb, S->a•b, +closure`), `I3=GOTO(I2,S)` (`S->aS•b`), `I4=GOTO(I2,b)` (`S->ab•`), `I5=GOTO(I3,b)` (`S->aSb•`). **P6.2:** **YES!** `I0` already contains `[S -> • ε]` (`S -> •`!) alongside `[S -> • a S]` and `[S -> • b S]` $\implies$ S/R conflict on `a` & `b` in `I0`!

---

# Module 7 - SLR(1) Parsing (Highest-Weightage Problem) & Cheat Sheet

[[#Master Navigation Dashboard & 1-Day Exam Sprint Plan|⬆ Back to Dashboard]]

## 7.1 How SLR(1) Upgrades LR(0) (`4-Step Recipe`)

**Why `SLR(1)` (`Simple LR(1)`) Beats `LR(0)`:** Instead of putting `r_k` (`Reduce A -> β`) across **ALL** terminals in a state, `SLR(1)` peeks at the next **`1` lookahead token** and writes `r_k` **ONLY inside columns belonging to `FOLLOW(A)`**!

### Exact 4-Step Exam Recipe
1. **Number all productions** (`1..m`) and prepend `(0) S' -> S`.
2. **Compute `LR(0)` Canonical Item Sets (`I0 .. In`)** and **`GOTO`** transitions *(identical to Module 6!)*.
3. **Compute `FOLLOW(A)`** for every Non-Terminal `A` (`remember: NEVER ε in FOLLOW!`).
4. **Fill `ACTION` & `GOTO` Table:**
   - `A -> α • a β` in `I_i`, `GOTO(I_i, a) = I_j` $\implies$ `ACTION[i, a] = sj`
   - `A -> α • B β` in `I_i`, `GOTO(I_i, B) = I_j` $\implies$ `GOTO[i, B] = j`
   - `S' -> S •` in `I_i` $\implies$ `ACTION[i, $] = acc`
   - **`A -> α •` (`rule k`) in `I_i` $\implies$ put `rk` ONLY in `ACTION[i, b]` for every `b ∈ FOLLOW(A)`!**

---

## 7.2 3 Full Exam-Level Solved SLR(1) Examples

> [!example] Example 7.1 (Warmup Complete `SLR(1)`) — `(1) S -> C C`, `(2) C -> c C`, `(3) C -> d`
> **Step 1 — `FOLLOW` Sets:** `FOLLOW(S) = { $ }`, `FOLLOW(C) = { c, d, $ }` (`1st C` sees `FIRST(C)={c, d}`, `2nd C` inherits `FOLLOW(S)={$}`).
>
> **Step 2 — Canonical Item Sets (`I0 .. I6`):**
> - **`I0`:** `S' -> • S`, `S -> • C C`, `C -> • c C`, `C -> • d` (`C->I1, S->I2, c->I3, d->I4`)
> - **`I1`:** `S -> C • C`, `C -> • c C`, `C -> • d` (`C->I5, c->I3, d->I4`)
> - **`I2`:** `S' -> S •` (`acc` on `$`)
> - **`I3`:** `C -> c • C`, `C -> • c C`, `C -> • d` (`C->I6, c->I3, d->I4`)
> - **`I4`:** `C -> d •` (`r3` in `FOLLOW(C) = {c, d, $}`)
> - **`I5`:** `S -> C C •` (`r1` ONLY in `FOLLOW(S) = {$}`!)
> - **`I6`:** `C -> c C •` (`r2` in `FOLLOW(C) = {c, d, $}`)
>
> **Step 3 — `SLR(1)` Parsing Table (`Zero Conflicts!`):**
>
> | State | `c` | `d` | `$` | `C` | `S` |
> |---|---|---|---|---|---|
> | **`0`** | `s3` | `s4` | — | `1` | `2` |
> | **`1`** | `s3` | `s4` | — | `5` | — |
> | **`2`** | — | — | **`acc`** | — | — |
> | **`3`** | `s3` | `s4` | — | `6` | — |
> | **`4`** | `r3` | `r3` | `r3` | — | — |
> | **`5`** | — | — | **`r1`** | — | — |
> | **`6`** | `r2` | `r2` | `r2` | — | — |
>
> **Step 4 — Parse Trace on `"c c d d"` (`Stack Top = RIGHT`):**
>
> | Step | State Stack (`Top=R`) | Symbol Stack | Input | Action (`Pop |RHS| states, push LHS, consult GOTO!`) |
> |---|---|---|---|---|
> | `1` | `0` | `$` | `c c d d $` | `ACTION[0, c] = s3` $\to$ Shift `c`, push `3` |
> | `2` | `0 3` | `$ c` | `c d d $` | `ACTION[3, c] = s3` $\to$ Shift `c`, push `3` |
> | `3` | `0 3 3` | `$ c c` | `d d $` | `ACTION[3, d] = s4` $\to$ Shift `d`, push `4` |
> | `4` | `0 3 3 4` | `$ c c d` | `d $` | `ACTION[4, d] = r3` (`C->d`): pop 1, top state `3`, `GOTO[3, C]=6` |
> | `5` | `0 3 3 6` | `$ c c C` | `d $` | `ACTION[6, d] = r2` (`C->c C`): pop 2, top state `3`, `GOTO[3, C]=6` |
> | `6` | `0 3 6` | `$ c C` | `d $` | `ACTION[6, d] = r2` (`C->c C`): pop 2, top state `0`, `GOTO[0, C]=1` |
> | `7` | `0 1` | `$ C` | `d $` | `ACTION[1, d] = s4` $\to$ Shift `d`, push `4` |
> | `8` | `0 1 4` | `$ C d` | `$` | `ACTION[4, $] = r3` (`C->d`): pop 1, top state `1`, `GOTO[1, C]=5` |
> | `9` | `0 1 5` | `$ C C` | `$` | `ACTION[5, $] = r1` (`S->C C`): pop 2, top state `0`, `GOTO[0, S]=2` |
> | `10` | **`0 2`** | **`$ S`** | **`$`** | **`ACTION[2, $] = acc -> ACCEPT!`** |

---

### Example 7.2: Classic Expression Grammar (The #1 14–16 Mark University Problem!)

Grammar (numbered cleanly):
`(0) E' -> E` | `(1) E -> E + T` | `(2) E -> T` | `(3) T -> T * F` | `(4) T -> F` | `(5) F -> ( E )` | `(6) F -> id`

**Step 1 — `FOLLOW` Sets (`Essential for Reduce Columns!`):**
- **`FOLLOW(E)`** = **`{ +, ), $ }`**
- **`FOLLOW(T)`** = **`{ *, +, ), $ }`**
- **`FOLLOW(F)`** = **`{ *, +, ), $ }`**

**Step 2 — Complete `12` Canonical `LR(0)` Item Sets (`I0 .. I11`):**
- **`I0`:** `E' -> • E`, `E -> • E + T`, `E -> • T`, `T -> • T * F`, `T -> • F`, `F -> • ( E )`, `F -> • id`
  $\to$ Transitions: `E: I1`, `F: I2`, `T: I3`, `(: I4`, `id: I5`
- **`I1 = GOTO(I0, E)`:** `E' -> E •`, `E -> E • + T` (`+: I6`)
- **`I2 = GOTO(I0, F)`:** `T -> F •` (`Reduce r4`)
- **`I3 = GOTO(I0, T)`:** `E -> T •`, `T -> T • * F` (`*: I7`) *(LR(0) had S/R conflict here; `FOLLOW(E)` has `+ ) $` NOT `*`!)*
- **`I4 = GOTO(I0, '(')`:** `F -> ( • E )`, `E -> • E + T`, `E -> • T`, `T -> • T * F`, `T -> • F`, `F -> • ( E )`, `F -> • id`
  $\to$ Transitions: `E: I8`, `F: I2`, `T: I3`, `(: I4`, `id: I5`
- **`I5 = GOTO(I0, 'id')`:** `F -> id •` (`Reduce r6`)
- **`I6 = GOTO(I1, '+')`:** `E -> E + • T`, `T -> • T * F`, `T -> • F`, `F -> • ( E )`, `F -> • id`
  $\to$ Transitions: `F: I2`, `T: I9`, `(: I4`, `id: I5`
- **`I7 = GOTO(I3, '*')`:** `T -> T * • F`, `F -> • ( E )`, `F -> • id`
  $\to$ Transitions: `F: I10`, `(: I4`, `id: I5`
- **`I8 = GOTO(I4, E)`:** `F -> ( E • )`, `E -> E • + T` (`): I11`, `+: I6`)
- **`I9 = GOTO(I6, T)`:** `E -> E + T •`, `T -> T • * F` (`*: I7`)
- **`I10 = GOTO(I7, F)`:** `T -> T * F •` (`Reduce r3`)
- **`I11 = GOTO(I8, ')')`:** `F -> ( E ) •` (`Reduce r5`)

```mermaid
flowchart LR
    I0(["I0"]) -->|"E"| I1(["I1 (acc)"])
    I0 -->|"T"| I3(["I3"])
    I0 -->|"F"| I2(["I2 (r4)"])
    I0 -->|"'('"| I4(["I4"])
    I0 -->|"'id'"| I5(["I5 (r6)"])
    I1 -->|"'+' "| I6(["I6"])
    I3 -->|"'*'"| I7(["I7"])
    I4 -->|"E"| I8(["I8"])
    I4 -->|"T"| I3
    I4 -->|"F"| I2
    I4 -->|"'(' "| I4
    I4 -->|"'id'"| I5
    I6 -->|"T"| I9(["I9"])
    I6 -->|"F"| I2
    I6 -->|"'(' "| I4
    I6 -->|"'id'"| I5
    I7 -->|"F"| I10(["I10 (r3)"])
    I7 -->|"'(' "| I4
    I7 -->|"'id'"| I5
    I8 -->|"'+' "| I6
    I8 -->|"')'"| I11(["I11 (r5)"])
    I9 -->|"'*'"| I7
```

**Step 3 — Complete `SLR(1)` Parsing Table (`12 States × 9 Columns`, ZERO Conflicts!):**

| State | `id` | `+` | `*` | `(` | `)` | `$` | `E` | `T` | `F` |
|---|---|---|---|---|---|---|---|---|---|
| **`0`** | `s5` | — | — | `s4` | — | — | `1` | `3` | `2` |
| **`1`** | — | `s6` | — | — | — | **`acc`** | — | — | — |
| **`2`** | — | `r4` | `r4` | — | `r4` | `r4` | — | — | — |
| **`3`** | — | `r2` | **`s7`** | — | `r2` | `r2` | — | — | — |
| **`4`** | `s5` | — | — | `s4` | — | — | `8` | `3` | `2` |
| **`5`** | — | `r6` | `r6` | — | `r6` | `r6` | — | — | — |
| **`6`** | `s5` | — | — | `s4` | — | — | — | `9` | `2` |
| **`7`** | `s5` | — | — | `s4` | — | — | — | — | `10` |
| **`8`** | — | `s6` | — | — | `s11` | — | — | — | — |
| **`9`** | — | `r1` | **`s7`** | — | `r1` | `r1` | — | — | — |
| **`10`** | — | `r3` | `r3` | — | `r3` | `r3` | — | — | — |
| **`11`** | — | `r5` | `r5` | — | `r5` | `r5` | — | — | — |

**Step 4 — Complete Parse Trace on `id + id * id` (`Stack Top = RIGHT`):**

| Step | State Stack (`Top=R`) | Symbol Stack | Input | Action Taken |
|---|---|---|---|---|
| `1` | `0` | `$` | `id + id * id $` | `s5` (Shift `id`) |
| `2` | `0 5` | `$ id` | `+ id * id $` | `r6` (`F -> id`, `GOTO[0, F] = 2`) |
| `3` | `0 2` | `$ F` | `+ id * id $` | `r4` (`T -> F`, `GOTO[0, T] = 3`) |
| `4` | `0 3` | `$ T` | `+ id * id $` | `r2` (`E -> T`, `GOTO[0, E] = 1`) |
| `5` | `0 1` | `$ E` | `+ id * id $` | `s6` (Shift `+`) |
| `6` | `0 1 6` | `$ E +` | `id * id $` | `s5` (Shift `id`) |
| `7` | `0 1 6 5` | `$ E + id` | `* id $` | `r6` (`F -> id`, `GOTO[6, F] = 2`) |
| `8` | `0 1 6 2` | `$ E + F` | `* id $` | `r4` (`T -> F`, `GOTO[6, T] = 9`) |
| `9` | `0 1 6 9` | `$ E + T` | `* id $` | **`s7` (`Shift *` — `r1` is NOT under `*`!)** |
| `10` | `0 1 6 9 7` | `$ E + T *` | `id $` | `s5` (Shift `id`) |
| `11` | `0 1 6 9 7 5` | `$ E + T * id` | `$` | `r6` (`F -> id`, `GOTO[7, F] = 10`) |
| `12` | `0 1 6 9 7 10` | `$ E + T * F` | `$` | `r3` (`T -> T * F`, `GOTO[6, T] = 9`) |
| `13` | `0 1 6 9` | `$ E + T` | `$` | `r1` (`E -> E + T`, `GOTO[0, E] = 1`) |
| `14` | **`0 1`** | **`$ E`** | **`$`** | **`acc -> ACCEPT!`** |

---

> [!example] Example 7.3 (Dragon Book Classic — Valid Unambiguous CFG That Is NOT `SLR(1)`!)
> Grammar (`pointer-assignment`): `(0) S' -> S` | `(1) S -> L = R` | `(2) S -> R` | `(3) L -> * R` | `(4) L -> id` | `(5) R -> L`
>
> **Step 1 — `FOLLOW` Sets:**
> - `FOLLOW(S) = { $ }`
> - `FOLLOW(L) = { =, $ }` (`from S -> L = R` and `R -> L` copying `FOLLOW(R)`)
> - `FOLLOW(R) = { =, $ }` (`from S -> R` and `L -> * R` copying `FOLLOW(L)`)
>
> **Step 2 — Crucial Canonical `LR(0)` States (`I0 .. I9`):**
> - **`I0`:** `S' -> • S`, `S -> • L = R`, `S -> • R`, `L -> • * R`, `L -> • id`, `R -> • L` (`L: I1, R: I2, S: I3, *: I4, id: I5`)
> - **`I1 = GOTO(I0, L)`:** **`S -> L • = R`** AND **`R -> L •`** (`=: I6`)
> - **`I2 = GOTO(I0, R)`:** `S -> R •` (`r2`)
> - **`I3 = GOTO(I0, S)`:** `S' -> S •` (`acc`)
> - **`I4 = GOTO(I0, '*')`:** `L -> * • R`, `R -> • L`, `L -> • * R`, `L -> • id` (`L: I7, R: I8, *: I4, id: I5`)
> - **`I5 = GOTO(I0, 'id')`:** `L -> id •` (`r4`)
> - **`I6 = GOTO(I1, '=')`:** `S -> L = • R`, `R -> • L`, `L -> • * R`, `L -> • id` (`L: I7, R: I9, *: I4, id: I5`)
> - **`I7 = GOTO(I4, L)`:** `R -> L •` (`r5`)
> - **`I8 = GOTO(I4, R)`:** `L -> * R •` (`r3`)
> - **`I9 = GOTO(I6, R)`:** `S -> L = R •` (`r1`)
>
> **Step 3 — Spot the Conflict in `SLR(1)` Table:**
> Look inside **`I1`**:
> - `[S -> L • = R]` inserts **`s6`** in **`ACTION[1, =]`**.
> - `[R -> L •]` (`rule 5`) writes **`r5`** across `FOLLOW(R) = { =, $ }` — inserting **`r5`** into **`ACTION[1, =]`** as well!
> - **Conclusion:** **`ACTION[1, =] = s6 / r5`** (`Shift-Reduce Conflict!`) $\implies$ **Grammar is NOT `SLR(1)`!**
> *(Exam Bonus Explanation: Why isn't this really ambiguous? No valid sentence ever starts with `R = ...`, only `L = ...`! Because `SLR(1)` uses global `FOLLOW(R)` (`seeing = from *R = ...`), it panics; **LALR(1) / CLR(1)** lookahead tracks context cleanly and sees `=` ONLY follows `R` inside `*R =`, NOT at top-level `I1`, so it IS `LALR(1)`!)*

---

## 7.3 Master Comparison Cheat Sheet & Exam-Hall Checklist

| Parser | Direction & Derivation | Handles Left Rec? | Reduction Lookahead | Relative Power Hierarchy | Conflicts & Cost |
|---|---|---|---|---|---|
| **`LL(1)`** | Top-Down (**`LMD`**) | **NO** (Eliminate first!) | **`FIRST` / `FOLLOW`** | Weakest (`LL(1) ⊂ LR(1)`) | Smallest table (`NTs × Terms`) |
| **Op-Precedence** | Bottom-Up (`RMD` rev) | Yes | Pairwise `<., =., .>` | Only **Operator Grammars** (no `ε`, no `AB`) | Simple tiny terminal matrix |
| **`LR(0)`** | Bottom-Up (**`RMD` rev**) | Yes | **NONE (`0`)** — fills whole row! | Weak bottom-up | Frequent S/R conflicts |
| **`SLR(1)`** | Bottom-Up (**`RMD` rev**) | Yes | **`FOLLOW(A)`** (`global`) | **`LR(0) ⊂ SLR(1)`** | Same small state count as `LR(0)`! |
| **`LALR(1)`** | Bottom-Up (**`RMD` rev**) | Yes | Merged `LR(1)` lookaheads | **`SLR(1) ⊂ LALR(1)`** (`Yacc/Bison`) | Merges `LR(1)` states to match `LR(0)` size! |
| **`CLR(1)`** | Bottom-Up (**`RMD` rev**) | Yes | Exact per-item **`LR(1)` lookahead** | **Most Powerful (`LALR(1) ⊂ CLR(1)`)** | Giant state explosion (`hundreds of states!`) |

> [!quote] 60-Second Exam-Hall Checklist (Check Before Handing Over Your Paper!)
> 1. **Tokens (`Module 2`):** Strings `"a + b"` = **`1`** token; Comments & `#include` = **`0`** tokens; `a+++b` = `a, ++, +, b`.
> 2. **Left Recursion (`Module 3`):** `A -> Aα | β` $\implies$ `A -> βA'`, `A' -> αA' | ε`.
> 3. **`FIRST`/`FOLLOW` (`Module 3`):** Start gets `$`; **`ε` NEVER enters `FOLLOW`!**
> 4. **Stack Top Convention (`Modules 4–7`):** **`LL(1)` Top = LEFT**; **Shift-Reduce / Op-Prec / `LR(0)` / `SLR(1)` Top = RIGHT**!
> 5. **`LR(0)` vs. `SLR(1)` (`Modules 6–7`):** Always augment **`S' -> S`**; `LR(0)` puts `r_k` in **ALL terminals**, `SLR(1)` puts `r_k` **ONLY in `FOLLOW(LHS)`**!

### Quick Practice Set (Module 7)
1. **P7.1:** For `1: S -> a A`, `2: A -> b | ε`: construct `SLR(1)` states and `ACTION/GOTO` table. Is there any conflict?
2. **P7.2:** State the inclusion hierarchy ordering `LR(0)`, `CLR(1)`, `LL(1)`, `SLR(1)`, `LALR(1)`.

**Answer Key:** **P7.1:** Watch `A -> •` (`ε`-production inside `I2 = GOTO(I0, a)`: `S -> a • A`, `A -> • b`, `A -> •`)! `FOLLOW(A) = {$}` $\implies$ `ACTION[2, b] = s(b)`, `ACTION[2, $] = r2` (`no conflict -> Valid SLR(1)!`). **P7.2:** **`LL(1) ⊂ SLR(1) ⊂ LALR(1) ⊂ CLR(1)`** and **`LR(0) ⊂ SLR(1) ⊂ LALR(1) ⊂ CLR(1)`** *(note `LL(1)` and `LR(0)` are incomparable — e.g. `S -> a | ε` is `LL(1)` but NOT `LR(0)`, whereas `S -> S a | a` is `LR(0)` but NOT `LL(1)`!)*.
