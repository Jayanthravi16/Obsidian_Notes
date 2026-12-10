---
title: "Quantitative Aptitude End-Term Mastery: P&C, Probability & Data Interpretation"
aliases: [Aptitude End-Term Guide, PnC and Probability Notes]
tags: [aptitude, permutations, combinations, probability, data-interpretation, mcq, exam-prep]
created: 2026-12-09
status: complete
format: obsidian-mcq-guide
---

# Quantitative Aptitude End-Term Mastery Guide

> [!abstract] Exam Readiness Strategy (Read First!)
> This guide is designed specifically for **MCQ-based end-term aptitude exams** covering **[[#Module 1 - Permutations and Combinations|Permutations & Combinations]]**, **[[#Module 2 - Probability (All Methods and Cases)|Probability]]**, and **[[#Module 3 - Data Interpretation (DI) Speed Toolkit|Data Interpretation]]**, followed by a **[[#Module 4 - 40-Question Timed MCQ Practice Bank|40-Question Unsolved MCQ Bank]]** and **[[#Module 5 - Complete Answer Key and Step-by-Step Solutions|Full Worked Solutions]]** at the end.

## Dashboard & Quick Navigation

| Module | Topic Coverage | Key Decision Rules & Formulas | Jump Link |
|---|---|---|---|
| **Module 1** | **Permutations & Combinations** | P vs. C flowchart, Word rank, Gap vs. Block method, Digits with 0-trap, Circular, Geometry, Stars & Bars, Groups, Derangements | [[#Module 1 - Permutations and Combinations\|Go to Module 1]] |
| **Module 2** | **Probability** | Complement trick, Conditional, Bayes' Theorem, Odds, Binomial trials, Coins, 2-Dice Sum Triangle, 52 Cards, Urns & Transfers, Truth/Target, Leap Year, Alternating Games | [[#Module 2 - Probability (All Methods and Cases)\|Go to Module 2]] |
| **Module 3** | **Data Interpretation (DI)** | Fraction-to-% table, % Change vs. % Points, Pie angle conversion, Cross-multiply ratio trick + Solved 5-MCQ Table Set | [[#Module 3 - Data Interpretation (DI) Speed Toolkit\|Go to Module 3]] |
| **Module 4** | **Timed MCQ Practice Bank** | 40 exam-grade MCQs (15 P&C + 20 Probability + 5 DI) covering every variation — solve before checking solutions | [[#Module 4 - 40-Question Timed MCQ Practice Bank\|Go to Practice Bank]] |
| **Module 5** | **Answer Key & Solutions** | Quick Answer Table + step-by-step derivations & trap alerts for all 40 questions | [[#Module 5 - Complete Answer Key and Step-by-Step Solutions\|Go to Solutions]] |
| **Module 6** | **Overcounting Trap & "At Least" Deep-Dive** | Why `7C3 + 10C2` AND `7C3 * 10C2` fail (`756` vs `80`/`1575`), exact duplicate proof + 8 bonus solved questions | [[#Module 6 - Doubt Deep-Dive Why "Pick Minimum First, Rest Later" Overcounts\|Go to Module 6]] |

---

# Module 1 - Permutations and Combinations

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]]

## 1.1 The Core Question: When to Use Permutations vs. Combinations?

In 80% of aptitude mistakes, the arithmetic is easy—the trap is choosing $^nP_r$ instead of $^nC_r$ (or multiplying when you should add).

```mermaid
flowchart TD
    Q["Need to count ways to handle n items taking r at a time"] --> D1{"Does the ORDER / POSITION / ROLE of chosen items change the outcome?"}
    D1 -- "YES (A-B != B-A)" --> P1["Use PERMUTATION (Selection + Arrangement)"]
    D1 -- "NO (A-B == B-A)" --> C1["Use COMBINATION (Pure Selection Only)"]
    P1 --> P2{"How many stages?"}
    P2 --> P3["Single Formula: nPr = nCr * r!"]
    C1 --> C2["Formula: nCr = n! / (r! * (n-r)!)"]
```

> [!info] Trigger-Word Decoder: Permutation vs. Combination
> | Ask Yourself… | Use **Permutation (`nPr` / Arrangement)** | Use **Combination (`nCr` / Selection)** |
> |---|---|---|
> | **Classic Mental Check** | Does swapping two chosen items create a **different** outcome? (**YES**) | Does swapping them give the **exact same** result? (**YES**) |
> | **Exam Trigger Words** | **Arrange**, word/anagram formation, **number/PIN/password**, seat in a row/circle, **rank/position** (1st/2nd/3rd prize), **President/VP/Secretary**, **queue** | **Select**, **choose**, pick, form a **team/committee/delegation**, hand of **cards**, subset, draw balls simultaneously, **handshakes**, triangles/lines |
> | **Same Scenario Contrast** | *"Choose a President, VP, and Treasurer from 10 people"* → $^{10}P_3 = 720$ (Alice as Pres != Bob as Pres) | *"Choose a 3-member committee from 10 people"* → $^{10}C_3 = 120$ ($\{\text{Alice, Bob, Carol}\}$ is 1 set) |

### Master Formula Card (Memorize Cold)

1. **Fundamental Counting Principle:**
   - **`AND` (Sequential / Both happen):** **Multiply** ($\times$) — e.g., $m$ shirts AND $n$ pants $\implies m \times n$ outfits.
   - **`OR` (Mutually Exclusive Cases / Either happens):** **Add** ($+$) — e.g., Case 1 (3 boys, 2 girls) OR Case 2 (4 boys, 1 girl) $\implies \text{Case 1} + \text{Case 2}$.
2. **Factorial Values (Save Exam Seconds):**
   $0! = 1$, $1! = 1$, $2! = 2$, $3! = 6$, $4! = 24$, $5! = 120$, $6! = 720$, $7! = 5040$, $8! = 40320$.
3. **Permutations (Ordered):**
   $$^nP_r = \frac{n!}{(n - r)!}, \qquad ^nP_n = n!, \qquad ^nP_0 = 1$$
4. **Combinations (Unordered):**
   $$^nC_r = \binom{n}{r} = \frac{n!}{r!(n - r)!} = \frac{^nP_r}{r!}$$
5. **High-Speed MCQ Identities:**
   - **Symmetry:** $^nC_r = {}^nC_{n-r}$ *(always compute $^{20}C_{18}$ as $^{20}C_2 = \frac{20 \times 19}{2} = 190$!)*
   - **Equality Rule:** If $^nC_x = {}^nC_y$, then either $x = y$ OR $x + y = n$.
   - **Subsets of $n$ distinct items:** Total subsets = $^nC_0 + {}^nC_1 + \dots + {}^nC_n = 2^n$; **Non-empty selections** ("at least 1") = **$2^n - 1$**.
   - **Subsets with repetition allowed ($p$ identical of type 1, $q$ of type 2, $r$ of type 3):** Number of ways to select **at least 1** item = $(p+1)(q+1)(r+1) - 1$.
   - **Pascal's Identity:** $^nC_r + {}^nC_{r-1} = {}^{n+1}C_r$.

---

## 1.2 Variation 1 — Repetition, Word Formation & Dictionary Rank

### Case A: Distinct Letters vs. Repeated Letters
- **$n$ distinct letters:** $n!$ words.
- **Repeated letters** where letter 1 appears $p$ times, letter 2 appears $q$ times, etc.:
  $$\text{Total arrangements} = \frac{n!}{p! \, q! \, r!}$$

> [!example] Solved Example 1.1 (Repeated Letters)
> **Problem:** How many distinct words (with or without meaning) can be formed using all letters of `MISSISSIPPI`?
> **Solution:**
> Total letters = $11$. Frequencies: $M = 1$, $I = 4$, $S = 4$, $P = 2$.
> $$\frac{11!}{4! \, 4! \, 2!} = \frac{39,916,800}{24 \times 24 \times 2} = \mathbf{34,650}$$

### Case B: Dictionary Rank of a Word (Super High-Yield Shortcut!)
To find the position of a word in an alphabetically sorted dictionary of all its permutations:
1. Write the word vertically or horizontally; list the distinct letters alphabetically.
2. For each position $i$ from left to right:
   - Count how many remaining **unused letters strictly smaller alphabetically** than `word[i]` exist to the right.
   - Multiply by `(remaining length - 1)!` (and **divide by factorials of remaining repeats**, including repeats of the *fixed smaller letter*!).
3. Add **$+1$** at the very end for the target word itself.

> [!example] Solved Example 1.2 (Dictionary Rank — No Repeats & With Repeats!)
> **Problem A (Distinct Letters): Find the dictionary rank of `MOTHER`.**
> Alphabetical order of letters: `E, H, M, O, R, T`.
> - Position 1 (`M`): Remaining letters `{E, H, M, O, R, T}`. Letters `< M` are `E, H` (**2** letters) $\times 5! = 2 \times 120 = 240$. Lock `M`.
> - Position 2 (`O`): Remaining `{E, H, O, R, T}`. Letters `< O` are `E, H` (**2**) $\times 4! = 2 \times 24 = 48$. Lock `O`.
> - Position 3 (`T`): Remaining `{E, H, R, T}`. Letters `< T` are `E, H, R` (**3**) $\times 3! = 3 \times 6 = 18$. Lock `T`.
> - Position 4 (`H`): Remaining `{E, H, R}`. Letters `< H` is `E` (**1**) $\times 2! = 1 \times 2 = 2$. Lock `H`.
> - Position 5 (`E`): Remaining `{E, R}`. Letters `< E` is **0** $\times 1! = 0$.
> - Position 6 (`R`): Remaining `{R}` $\implies 0 \times 0! = 0$.
> **Rank of `MOTHER`** = $240 + 48 + 18 + 2 + 0 + 0 + 1 = \mathbf{309}$.
>
> **Problem B (Repeated Letters — Trap!): Find the dictionary rank of `INDIA`.**
> Remaining multiset: `{A, D, I, I, N}` (note `I` repeats twice!).
> - Pos 1 (`I`): Letters `< I` are `A` and `D`.
>   - Fix `A` at pos 1: remaining `{D, I, I, N}` $\implies \frac{4!}{2!} = 12$.
>   - Fix `D` at pos 1: remaining `{A, I, I, N}` $\implies \frac{4!}{2!} = 12$.
>   Subtotal = $24$. Lock `I`. Remaining pool: `{A, D, I, N}` (all distinct now!).
> - Pos 2 (`N`): `< N` in `{A, D, I, N}` are `A, D, I` (3) $\times 3! = 18$. Lock `N`.
> - Pos 3 (`D`): `< D` in `{A, D, I}` is `A` (1) $\times 2! = 2$. Lock `D`.
> - Pos 4 (`I`): `< I` in `{A, I}` is `A` (1) $\times 1! = 1$. Lock `I`.
> - Pos 5 (`A`): `0`.
> **Rank of `INDIA`** = $24 + 18 + 2 + 1 + 0 + 1 = \mathbf{46}$.

---

## 1.3 Variation 2 — "Together" (Block Method) vs. "Never Together" (Gap Method!)

> [!warning] The #1 Most Fatal P&C Trap on Exams!
> Students often memorize: `Never Together = Total - Together`.
> **THIS FAILS COMPLETELY WHEN 3 OR MORE ITEMS MUST ALL STAY SEPARATED!**
> - Why? Suppose 3 vowels `A, E, I` cannot be adjacent. `Total - (all 3 tied together)` still counts arrangements like `A E b c I`, where **`A` and `E` ARE sitting together!**
> - **Rule:**
>   - For **2 items** (`A` and `B` never together): `Total - Together` **works** (since 2 items are either together or separated).
>   - For **$\ge 2$ items ("NO two vowels together")**: **ALWAYS use the Gap Method!**

### Step-by-Step Comparison: `ARRANGE` (7 letters: `A, A, R, R, N, G, E`)

> [!example] Solved Example 1.3 (Block Method vs. Gap Method vs. Subtraction Trap)
> Total words from `ARRANGE`: $\frac{7!}{2! \, 2!} = \mathbf{1,260}$ (`A` twice, `R` twice).
>
> **Sub-case 1: All vowels (`A, A, E`) MUST sit together (Block / String Method):**
> - Tie `(AAE)` as **1 single super-letter**. Remaining units: `(AAE), R, R, N, G` = **5 units** (with `R` repeated twice).
> - Arrange the 5 units: $\frac{5!}{2!} = 60$.
> - Arrange vowels *inside* the tied block `(AAE)`: $\frac{3!}{2!} = 3$.
> - Total = $60 \times 3 = \mathbf{180}$.
>
> **Sub-case 2: NO two vowels sit together (Gap Method — TRUE "Never Adjacent"):**
> - First arrange the 4 consonants (`R, R, N, G`): $\frac{4!}{2!} = 12$ ways.
> - This creates **5 gaps** (`_ C _ C _ C _ C _`): choosing **3 gaps** out of 5 guarantees no two vowels touch!
> - Select 3 gaps and arrange `A, A, E` inside them: $^5C_3 \times \frac{3!}{2!} = 10 \times 3 = 30$.
> - Total = $12 \times 30 = \mathbf{360}$.
>
> **Sub-case 3: Notice why `Total - Together` ($1260 - 180 = 1080$) is DIFFERENT!**
> `1,080` counts words where *all 3* aren't together simultaneously (e.g., `AARRNGE` counts in `1080`, even though `AA` are adjacent!). Read the phrasing carefully:
> - *"Vowels never occur **all together**"* $\implies \text{Total} - \text{All Together} = 1080$.
> - *"No two vowels sit together"* $\implies \text{Gap Method} = 360$.

---

## 1.4 Variation 3 — Number & Digit Formation (Leading Zero & Divisibility Rules)

Always fill the **most constrained digit box FIRST** (usually the **units place** for even/odd/divisible-by-5, OR the **first digit** for "greater than X" and avoiding leading `0`).

> [!warning] Leading Zero Split Rule
> When `0` is in the available digit pool AND the question constrains the **last digit** (e.g., even number or divisible by 5):
> **ALWAYS split into two mutually exclusive cases (`Last digit = 0` vs. `Last digit != 0`)!** Why? Because if `0` is already placed at the end (without repetition), the first digit can use *all* remaining digits; if another even digit (`2, 4, ...`) is at the end, `0` is still leftover and **forbidden from the first position!**

> [!example] Solved Example 1.4 (4-Digit Even Numbers with Zero Trap)
> **Problem:** How many 4-digit **even** numbers can be formed from digits `{0, 1, 2, 3, 4, 5}` **without repetition**?
> **Solution:** Even $\implies$ last digit $\in \{0, 2, 4\}$. Split because `0` affects the leading position:
> - **Case 1 (Ends in `0`):** `[ _ ] [ _ ] [ _ ] [ 0 ]`
>   Last digit: $1$ choice (`0`). Remaining 5 non-zero digits fill 3 spots: $5 \times 4 \times 3 = \mathbf{60}$.
> - **Case 2 (Ends in `2` or `4`):** `[ _ ] [ _ ] [ _ ] [ 2/4 ]`
>   - Last digit: $2$ choices (`2` or `4`).
>   - First digit (cannot be `0` AND cannot repeat the last digit): $6 - 2 = \mathbf{4}$ choices.
>   - Middle two digits (`0` IS now legal here!): $4 \times 3 = 12$ choices.
>   - Case 2 subtotal = $4 \times 4 \times 3 \times 2 = \mathbf{96}$.
> - **Total (`Case 1 OR Case 2`):** $60 + 96 = \mathbf{156}$.
>
> *(Bonus: If **repetition WERE allowed**, First = $5$ [`1..5`], Middle two = $6 \times 6$, Last = $3$ [`0,2,4`] $\implies 5 \times 6 \times 6 \times 3 = \mathbf{540}$! No split needed when repetition is allowed!)*

### Quick Divisibility Digit Rules for MCQs
- **Divisible by 2:** Last digit even (`0, 2, 4, 6, 8`).
- **Divisible by 3:** Sum of all digits divisible by $3$ (pick digit combinations first whose sum $\equiv 0 \pmod 3$, then permute!).
- **Divisible by 4:** Last **2-digit block** divisible by $4$ (e.g., `12, 24, 32, 52...`) — fix the last 2 positions first!
- **Divisible by 5:** Last digit $\in \{0, 5\}$ (split if `0` is in the pool and no repetition!).
- **Divisible by 6:** Must satisfy **both** Even AND Sum $\equiv 0 \pmod 3$.
- **Divisible by 25:** Last **2 digits** $\in \{00, 25, 50, 75\}$.

---

## 1.5 Variation 4 — Circular Permutations (Round Table vs. Necklace)

In a circle there is no "seat #1" until one object acts as a fixed reference anchor:
1. **Linear row of $n$ items:** $n!$
2. **Circular arrangement where clockwise $\neq$ counter-clockwise** (e.g., people seated around a dining table): **$(n - 1)!$**
3. **Circular where flip/reflection looks identical** (beads on a necklace / flowers in a garland): **$\frac{(n - 1)!}{2}$** *(for $n \ge 3$)*.

> [!example] Solved Example 1.5 (Alternating Round Table)
> **Problem:** In how many ways can 5 men and 5 women sit around a round table so that no two women sit next to each other (i.e., strictly alternating)?
> **Solution:**
> 1. Seat the 5 men around the circle first: $(5 - 1)! = 4! = 24$ ways.
> 2. This creates **5 distinct fixed gaps** between the men (no longer circular symmetry once the men are seated!).
> 3. Seat the 5 women in those 5 gaps: $5! = 120$ ways.
> 4. **Total:** $4! \times 5! = 24 \times 120 = \mathbf{2,880}$. *(Contrast this with a straight line: $2 \times 5! \times 5! = 28,800$, because in a line either M or W can start!)*

---

## 1.6 Variation 5 — Restricted Committees & Selections (`at least`, `at most`, `rivals`)

- **Always Include $k$ particular items:** Put them in the committee first, then choose $r - k$ from remaining $n - k$: $^{n-k}C_{r-k}$.
- **Always Exclude $k$ particular items:** Drop them completely, choose $r$ from $n - k$: $^{n-k}C_r$.
- **"At least $k$" / "At most $k$":** Split into valid cases and **ADD**, OR compute `Unrestricted Total - Forbidden Cases`.

> [!example] Solved Example 1.6 (Committee with Rivals)
> **Problem:** Form a 4-person committee from 5 men and 4 women containing **at least 2 women**, with the condition that Mr. $A$ and Ms. $B$ refuse to serve together.
> **Solution:**
> First find all committees with $\ge 2$ women (ignoring the rivalry):
> - `(2W, 2M)`: $^4C_2 \times {}^5C_2 = 6 \times 10 = 60$
> - `(3W, 1M)`: $^4C_3 \times {}^5C_1 = 4 \times 5 = 20$
> - `(4W, 0M)`: $^4C_4 \times {}^5C_0 = 1 \times 1 = 1$
> Unrestricted subtotal = $81$.
> Now subtract invalid committees where **BOTH $A$ (man) and $B$ (woman) ARE together** AND total women $\ge 2$:
> Since $A$ and $B$ occupy 1 man + 1 woman slot, we need 2 more people with **at least 1 more woman** from the remaining 4 men & 3 women:
> - `(1 more W, 1 more M)`: $^3C_1 \times {}^4C_1 = 3 \times 4 = 12$
> - `(2 more W, 0 more M)`: $^3C_2 = 3$
> Forbidden committees = $12 + 3 = 15$.
> **Valid Committees:** $81 - 15 = \mathbf{66}$.

---

## 1.7 Variation 6 — Geometric Combinatorics & Chessboard Formulas

| Geometric Question ($n$-sided polygon or $n$ points with $m$ collinear) | Formula | Example Proof |
|---|---|---|
| **Handshakes / Round-robin matches** among $n$ | $^nC_2 = \frac{n(n-1)}{2}$ | $n = 10 \implies 45$ matches |
| **Knockout tournament matches** to crown 1 winner | **$n - 1$** *(every match eliminates 1 team!)* | $64$ teams $\implies 63$ matches |
| **Diagonals of an $n$-sided convex polygon** | $^nC_2 - n = \mathbf{\frac{n(n-3)}{2}}$ | Pentagon ($n=5$): $5$ diagonals; Decagon ($n=10$): $35$ |
| **Distinct straight lines** through $n$ points ($m$ collinear) | **$^nC_2 - {}^mC_2 + 1$** *(don't forget $+1$ for the collinear line itself!)* | $10$ pts, $4$ collinear: $45 - 6 + 1 = 40$ |
| **Distinct triangles** from $n$ points ($m$ collinear) | **$^nC_3 - {}^mC_3$** *(collinear points make 0 triangles!)* | $10$ pts, $4$ collinear: $120 - 4 = 116$ |
| **Rectangles on an $R \times C$ chessboard** | $^{R+1}C_2 \times {}^{C+1}C_2$ *(choose 2 horizontal & 2 vertical grid lines)* | Standard $8 \times 8$: $^9C_2 \times {}^9C_2 = 36^2 = \mathbf{1,296}$ |
| **Squares on an $N \times N$ chessboard** | $\sum_{k=1}^N k^2 = \frac{N(N+1)(2N+1)}{6}$ | Standard $8 \times 8$: $1^2 + \dots + 8^2 = \mathbf{204}$ *(so non-square rectangles = $1296 - 204 = 1092$!)* |

---

## 1.8 Variation 7 — Distribution of Identical & Distinct Objects ("Beggar's Method" / Stars & Bars)

This is the single biggest separator between average and top scorers on MCQ exams! Check whether the **objects** and **boxes** are identical or distinct:

| Problem Type | Formula | Intuition / Example |
|---|---|---|
| **$n$ IDENTICAL objects into $r$ distinct boxes** (boxes CAN be empty: $x_1 + \dots + x_r = n, \; x_i \ge 0$) | **$^{n+r-1}C_{r-1}$** | 10 identical coins to 4 boys (0 allowed): $^{13}C_3 = 286$ |
| **$n$ IDENTICAL objects into $r$ distinct boxes** (every box gets **at least 1**: $x_i \ge 1$) | **$^{n-1}C_{r-1}$** | Place $r-1$ dividers in the $n-1$ gaps between $n$ coins! (10 coins, 4 boys $\ge 1$: $^9C_3 = 84$) |
| **General Lower Bound ($x_1 \ge a, \; x_2 \ge b, \dots$)** | Pre-give $a, b, \dots$ first, then apply $\ge 0$ formula to remaining $n' = n - (a+b+\dots)$! | Distribute 15 candies to 3 kids so kid 1 gets $\ge 2$, kid 2 $\ge 3$: give 5 first $\implies$ 10 left, $\ge 0$: $^{10+3-1}C_2 = {}^{12}C_2 = 66$ |
| **Equation with Inequality ($x_1 + x_2 + x_3 \le n$)** | Add a dummy slack variable $x_4 \ge 0$ so $x_1+x_2+x_3+x_4 = n$: **$^{n+r}C_r$** | Non-negative solutions $x + y + z \le 7$: $^{7+3}C_3 = {}^{10}C_3 = 120$ |
| **$n$ DISTINCT objects into $r$ DISTINCT boxes** (empty allowed) | **$r^n$** *(each object independently chooses 1 of $r$ boxes!)* | 5 different letters into 3 postboxes = $3^5 = 243$ *(NOT $5^3$! Letters go into boxes!)* |
| **Dividing $m+n+p$ DISTINCT items into 3 LABELED groups** of sizes $m, n, p$ | $\frac{(m+n+p)!}{m! \, n! \, p!}$ | 9 books divided among Ram (3), Shyam (3), Mohan (3): $\frac{9!}{(3!)^3} = 1,680$ |
| **Dividing $k \cdot m$ DISTINCT items into $k$ UNLABELED / IDENTICAL packs** of equal size $m$ | **$\frac{(km)!}{(m!)^k \, k!}$** *(divide by $k!$ to remove pack labels!)* | Split 9 books into 3 unlabeled bundles of 3: $\frac{9!}{(3!)^3 \cdot 3!} = 280$ |

---

## 1.9 Variation 8 — Derangements ($D_n$ — None in Right Place)

If $n$ numbered letters are put into $n$ numbered envelopes, the number of ways **NO letter enters its matching envelope** is:
$$D_n = n! \left(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + \frac{(-1)^n}{n!}\right) = (n - 1)(D_{n-1} + D_{n-2})$$

**Memorize $D_1$ to $D_6$ (Appears Verbatim in MCQs!):**
$$D_1 = \mathbf{0}, \quad D_2 = \mathbf{1}, \quad D_3 = \mathbf{2}, \quad D_4 = \mathbf{9}, \quad D_5 = \mathbf{44}, \quad D_6 = \mathbf{265}$$
> [!tip] Partial Derangement Trick ("Exactly $k$ letters in the RIGHT envelope")
> Choose which $k$ letters go into their correct envelopes ($^nC_k$), then derange the remaining $n - k$ letters ($D_{n-k}$): **$^nC_k \times D_{n-k}$**.
> *Example:* Out of 5 letters, ways **exactly 2** are in right envelopes = $^5C_2 \times D_3 = 10 \times 2 = \mathbf{20}$.
> Ways **at least 4** are right out of 5? Either **4** right ($^5C_4 \cdot D_1 = 0$! Wait — if 4 are right, the 5th MUST also be right!) or all **5** right ($1$) $\implies$ Total = **1**! (Classic MCQ trick question!)

---

# Module 2 - Probability (All Methods and Cases)

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]]

## 2.1 Master Method Selector Flowchart

```mermaid
flowchart TD
    S["Probability MCQ Problem"] --> M1{"Single experiment / equally likely outcomes?"}
    M1 -- "YES" --> C1["Classical Counting: P(E) = n(E) / n(S) (use nCr / nPr)"]
    S --> M2{"Contains 'at least one' / 'at most k'?"}
    M2 -- "YES" --> C2["Complement Rule: 1 - P(NONE) or 1 - P(opposite)"]
    S --> M3{"Asks P(A OR B)?"}
    M3 -- "YES" --> C3["Addition Rule: P(A) + P(B) - P(A and B)"]
    S --> M4{"Repeated identical trials (n tosses / n shots)?"}
    M4 -- "YES" --> C4["Binomial Distribution: nCr * p^r * q^(n-r)"]
    S --> M5{"Multiple sequential steps (with or without replacement)?"}
    M5 -- "YES" --> C5["Multiplication Rule: P(A) * P(B given A)"]
    S --> M6{"Output is KNOWN - asks for reverse cause probability?"}
    M6 -- "YES" --> C6["Bayes Theorem / Tree Diagram"]
```

---

## 2.2 Core Theorems, Odds & Fundamental Laws

### 1. Classical Definition & Range
$$0 \le P(E) \le 1, \qquad P(E) = \frac{\text{Favourable Outcomes } n(E)}{\text{Total Sample Space } n(S)}, \qquad P(E) + P(\bar{E}) = 1$$

### 2. Addition Rule & Inclusion–Exclusion ("OR" $\implies \cup$)
- **Mutually Exclusive** (cannot happen together, $P(A \cap B) = 0$):
  $$P(A \cup B) = P(A) + P(B)$$
- **General Non-Mutually Exclusive** (overlap exists):
  $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
- **3-Event Union:**
  $$P(A \cup B \cup C) = P(A)+P(B)+P(C) - P(A\cap B) - P(B\cap C) - P(C\cap A) + P(A\cap B\cap C)$$
- **Exact De Morgan Shortcut ("Neither $A$ nor $B$"):**
  $$P(\bar{A} \cap \bar{B}) = 1 - P(A \cup B)$$

### 3. Multiplication Rule ("AND" $\implies \cap$)
| Condition | Formula | When It Applies |
|---|---|---|
| **Independent Events** | $P(A \cap B) = P(A) \cdot P(B)$ | Coin flips, dice rolls, draws **WITH replacement**, separate shooters/solvers |
| **Dependent Events** | $P(A \cap B) = P(A) \cdot P(B \mid A)$ | Draws **WITHOUT replacement** (remaining denominator drops by 1!), sequential stages |
| **"At least one happens"** ($n$ independent tries) | $P(\ge 1) = 1 - P(\bar{A}_1)\cdot P(\bar{A}_2)\cdots P(\bar{A}_n)$ | Always compute `"1 minus all fail"`! |

> [!warning] Mutually Exclusive vs. Independent — Do NOT Confuse!
> - **Mutually Exclusive** ($A \cap B = \emptyset$): If $A$ happens, $B$ **cannot** happen ($P(A \cap B) = 0$). E.g., rolling an Even number vs. Odd number on one die.
> - **Independent**: Knowing $A$ happened gives **zero clue** about $B$ ($P(A \cap B) = P(A)P(B)$). Two non-zero probability events CANNOT be both mutually exclusive and independent ($P(A)P(B) \neq 0$)!

### 4. Odds in Favour vs. Odds Against (Frequent MCQ Trap!)
If probability of success is $P(E)$ and failure is $P(\bar{E})$:
- **Odds in favour** = $a : b = P(E) : P(\bar{E}) \implies \mathbf{P(E) = \frac{a}{a + b}}$
- **Odds AGAINST** = $a : b = P(\bar{E}) : P(E) \implies \mathbf{P(E) = \frac{b}{a + b}}$ *(Note the numerator flips to $b$!)*

---

## 2.3 Conditional Probability, Total Probability & Bayes' Theorem

### 1. Conditional Probability
Given that event $B$ has **already occurred** (shrinking the universe from $S$ to $B$):
$$P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{n(A \cap B)}{n(B)}$$

> [!example] Solved Example 2.1 (Two-Children Conditional Paradox)
> A family has 2 children (`BB, BG, GB, GG`, equally likely).
> - **Q1:** If **the elder child** is a boy (`BB, BG`), probability both are boys = **$\frac{1}{2}$**.
> - **Q2:** If **at least one child** is a boy (`BB, BG, GB`), probability both are boys = **$\frac{1}{3}$**! *(Read "elder/first" vs. "at least one" carefully!)*

### 2. Law of Total Probability & Bayes' Theorem (Reverse Cause!)
If mutually exclusive causes $E_1, E_2, \dots, E_k$ partition the sample space and result $A$ occurs:
$$P(A) = \sum_{i=1}^k P(E_i) \, P(A \mid E_i), \qquad \mathbf{P(E_j \mid A) = \frac{P(E_j) \, P(A \mid E_j)}{\sum_{i=1}^k P(E_i) \, P(A \mid E_i)}}$$

> [!tip] Fast Exam Bayes Recipe (No Formula Memorization Needed!)
> Always draw a quick 2-branch tree multiplying `(Branch Prob) × (Outcome Prob)`. Put the **desired branch** on top, and **sum of all matching branches** on bottom!

> [!example] Solved Example 2.2 (Two-Bag Ball Transfer — Bayes Classic)
> **Problem:** Bag 1 has `4 Red, 3 Black` balls; Bag 2 has `2 Red, 5 Black` balls. One ball is drawn randomly from Bag 1 and placed into Bag 2. Then a ball drawn from Bag 2 turns out to be **Red**. Find the probability that the **transferred ball was Red**.
> **Solution:**
> - Branch $R_1$ (Transferred Red): $P(R_1) = \frac{4}{7}$. Bag 2 now has `3 Red, 5 Black` (8 total) $\implies P(R_2 \mid R_1) = \frac{3}{8}$. Weight = $\frac{4}{7} \times \frac{3}{8} = \frac{12}{56}$.
> - Branch $B_1$ (Transferred Black): $P(B_1) = \frac{3}{7}$. Bag 2 now has `2 Red, 6 Black` (8 total) $\implies P(R_2 \mid B_1) = \frac{2}{8}$. Weight = $\frac{3}{7} \times \frac{2}{8} = \frac{6}{56}$.
> - **Bayes Answer:**
> $$P(R_1 \mid R_2) = \frac{12/56}{12/56 + 6/56} = \frac{12}{18} = \mathbf{\frac{2}{3}}$$

> [!example] Solved Example 2.3 (3-Bag Equal Selection — Bayes Theorem)
> **Problem:** Three bags contain: Bag 1 (`3R, 2W`), Bag 2 (`2R, 4W`), Bag 3 (`4R, 5W`). One bag is picked at random and a ball drawn is **White**. Find probability it came from **Bag 2**.
> **Solution:** Each bag has $P(B_i) = \frac{1}{3}$ (cancels cleanly!).
> - $P(W \mid B_1) = \frac{2}{5}$, $P(W \mid B_2) = \frac{4}{6} = \frac{2}{3}$, $P(W \mid B_3) = \frac{5}{9}$.
> - $P(B_2 \mid W) = \frac{2/3}{2/5 + 2/3 + 5/9} = \frac{30/45}{(18 + 30 + 25)/45} = \mathbf{\frac{30}{73}}$.

---

## 2.4 All 7 Standard Aptitude Probability Cases (With Solved Variations)

### Case 1: Coins & Bernoulli / Binomial Trials
- **$n$ fair coin tosses:** Sample space $n(S) = 2^n$ (2 coins $\to 4$, 3 coins $\to 8$, 4 coins $\to 16$, 5 coins $\to 32$, 6 coins $\to 64$).
- **Exact $r$ successes in $n$ independent trials** (where success prob $= p$, failure $= q = 1 - p$):
  $$P(X = r) = {}^nC_r \, p^r \, q^{n-r}$$

> [!example] Solved Example 2.4 (Binomial Coin Tosses)
> **Problem:** A fair coin is tossed 6 times. Find probability of getting **at least 4 heads**.
> **Solution:** $n = 6$, $p = q = \frac{1}{2}$, total $= 2^6 = 64$. Favourable = $4H + 5H + 6H$:
> $$P(X \ge 4) = \frac{^6C_4 + {}^6C_5 + {}^6C_6}{64} = \frac{15 + 6 + 1}{64} = \frac{22}{64} = \mathbf{\frac{11}{32}}$$

---

### Case 2: Dice Problems (1, 2, 3 Dice) & The Instant Sum Triangle
- **1 Die:** $n(S) = 6$.
- **2 Dice:** $n(S) = 36$. Never list all 36 pairs! Memorize the symmetric **Sum Triangle (2 to 12):**

| Sum of 2 Dice | 2 | 3 | 4 | 5 | 6 | **7** | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Number of Ways** | **1** | **2** | **3** | **4** | **5** | **6** | **5** | **4** | **3** | **2** | **1** |

- **3 Dice:** $n(S) = 216$.

> [!example] Solved Example 2.5 (Multiple 2-Dice & 3-Dice Shortcuts)
> 1. **Sum $\ge 9$ on 2 dice:** Read sums $9,10,11,12$ from triangle $\implies 4+3+2+1 = 10 \implies \frac{10}{36} = \mathbf{\frac{5}{18}}$.
> 2. **Prime sum on 2 dice (`2, 3, 5, 7, 11`):** $1 + 2 + 4 + 6 + 2 = 15 \implies \frac{15}{36} = \mathbf{\frac{5}{12}}$.
> 3. **Product of 2 dice is EVEN:** Use Complement! Product is odd ONLY when **both** dice are odd (`3 * 3 = 9` ways). $P(\text{even}) = 1 - \frac{9}{36} = \mathbf{\frac{3}{4}}$.
> 4. **All 3 dice show DIFFERENT numbers:** $\frac{6 \times 5 \times 4}{216} = \frac{120}{216} = \mathbf{\frac{5}{9}}$.

---

### Case 3: Standard 52-Card Playing Deck

| Deck Breakdown (52 Total) | Black (`26`) | Red (`26`) | Count per Deck |
|---|---|---|---|
| **4 Suits (13 each)** | Spades (`♠`), Clubs (`♣`) | Hearts (`♥`), Diamonds (`♦`) | $13 \times 4 = 52$ |
| **13 Ranks per Suit** | `A, 2, 3, 4, 5, 6, 7, 8, 9, 10, J, Q, K` | — | $4$ of each rank |
| **Face / Court Cards** | `J, Q, K` (3 per suit) | — | **$12$ total** (6 Black, 6 Red) |
| **Honour Cards** | `A, K, Q, J` (4 per suit) | — | **$16$ total** *(trap: Ace is NOT a face card!)* |

> [!example] Solved Example 2.6 (Card Draws — With & Without Replacement)
> 1. **Draw 2 cards (simultaneous / without replacement) from 52: both are same suit?**
>    Choose 1 of 4 suits ($^4C_1$), then choose 2 of its 13 cards ($^{13}C_2$):
>    $$\frac{4 \times {}^{13}C_2}{^{52}C_2} = \frac{4 \times 78}{1326} = \mathbf{\frac{4}{17}}$$
>    *(Instant conditional check: 1st card picks any suit `52/52`; 2nd card must match one of the remaining `12` of that suit out of `51` $\implies \frac{12}{51} = \mathbf{\frac{4}{17}}$!)*
> 2. **Draw 2 cards without replacement: 1 King and 1 Queen?**
>    Order does NOT matter in $^{52}C_2$: $\frac{^4C_1 \times {}^4C_1}{^{52}C_2} = \frac{16}{1326} = \mathbf{\frac{8}{663}}$.
>    *(Notice sequentially: `K then Q` OR `Q then K` = $2 \times \frac{4}{52} \times \frac{4}{51} = \mathbf{\frac{8}{663}}$ — matches!)*

---

### Case 4: Balls / Marbles / Urns (With vs. Without Replacement)
For **simultaneous** or **without replacement** unordered draws, `$^nC_r$` is almost always faster:

> [!example] Solved Example 2.7 (Urn Mixed-Color & Complement)
> **Problem:** A bag has `5 Red, 4 Blue, 3 Green` balls (12 total). Three balls are drawn at random.
> - **Q1: Probability all 3 have different colors (`1R, 1B, 1G`)?**
>   $$\frac{^5C_1 \times {}^4C_1 \times {}^3C_1}{^{12}C_3} = \frac{60}{220} = \mathbf{\frac{3}{11}}$$
> - **Q2: Draw 2 balls — probability at least one is Red?**
>   Use Complement ($1 - \text{neither Red}$, using the $4 + 3 = 7$ non-red balls):
>   $$1 - \frac{^7C_2}{^{12}C_2} = 1 - \frac{21}{66} = \frac{45}{66} = \mathbf{\frac{15}{22}}$$

---

### Case 5: Words, Arrangements, Round Tables & Derangement Probabilities
Simply compute $\frac{\text{Favourable P\&C Ways}}{\text{Total P\&C Ways}}$ (or place the constrained items sequentially!):

> [!example] Solved Example 2.8 (Word & Circular Probability)
> 1. **Letters of `ARRANGE` arranged randomly: probability both `R`s are together?**
>    Total words $= \frac{7!}{2!\,2!} = 1260$. Tie `(RR)` as 1 block $\implies 6$ units (`A, A` repeat) $\implies \frac{6!}{2!} = 360$.
>    $$P = \frac{360}{1260} = \mathbf{\frac{2}{7}}$$
>    *(Super shortcut when treating 2 identical items: any 2 items in a row of $n$ can occupy $n-1$ adjacent slots out of $^nC_2$ pairs $\implies \frac{n-1}{n(n-1)/2} = \mathbf{\frac{2}{n}}$! For $n=7$: $\frac{2}{7}$ instantly!)*
> 2. **6 people sit around a round table: probability 2 friends sit together?**
>    Total circular $= (6-1)! = 120$. Tie friends $= (5-1)! \times 2! = 48$.
>    $$P = \frac{48}{120} = \mathbf{\frac{2}{5}}$$
>    *(Instant circle neighbor shortcut: fix friend A in seat #1; friend B picks from remaining $n-1$ seats, **2** of which are adjacent $\implies \mathbf{\frac{2}{n-1}}$! For $n=6$: $\frac{2}{5}$!)*

---

### Case 6: Independent Shooters / Problem Solvers & Speak-Truth (Contradict) Problems
Suppose independent events have probabilities $P(A)$ and $P(B)$:
- **Contradict Each Other** = `(A speaks Truth AND B Lies)` **OR** `(A Lies AND B speaks Truth)`:
  $$P(\text{Contradict}) = P(A) \cdot (1 - P(B)) + (1 - P(A)) \cdot P(B)$$
- **Agree With Each Other** = `Both Truth` OR `Both Lie` = $1 - P(\text{Contradict})$.
- **Problem Solved / Target Hit by at least one** = $1 - P(\text{ALL miss})$.

> [!example] Solved Example 2.9 (Truth/Contradict & Independent Hit Probabilities)
> 1. **$A$ speaks truth 75% of the time, $B$ 80% of the time. Probability they contradict each other on the same fact?**
>    $P(A) = \frac{3}{4}, \; P(B) = \frac{4}{5}$.
>    $$P(\text{Contradict}) = \left(\frac{3}{4} \times \frac{1}{5}\right) + \left(\frac{1}{4} \times \frac{4}{5}\right) = \frac{3 + 4}{20} = \mathbf{\frac{7}{20}} \text{ (or } 35\%\text{)}$$
> 2. **Target hit probabilities of $A, B, C$ are $\frac{1}{2}, \frac{1}{3}, \frac{1}{4}$. Find (a) at least one hits, (b) EXACTLY one hits:**
>    - **(a) At least one hits:** $1 - \left(\frac{1}{2} \times \frac{2}{3} \times \frac{3}{4}\right) = 1 - \frac{1}{4} = \mathbf{\frac{3}{4}}$.
>    - **(b) Exactly one hits:** `(A only) + (B only) + (C only)`:
>      $$\left(\frac{1}{2}\cdot\frac{2}{3}\cdot\frac{3}{4}\right) + \left(\frac{1}{2}\cdot\frac{1}{3}\cdot\frac{3}{4}\right) + \left(\frac{1}{2}\cdot\frac{2}{3}\cdot\frac{1}{4}\right) = \frac{6 + 3 + 2}{24} = \mathbf{\frac{11}{24}}$$

---

### Case 7: Calendar (53 Sundays), Birthday Sharing & Infinite Alternating Games

| Classic Edge Case | Exact Logic | Answer |
|---|---|---|
| **Non-Leap Year (365 days): 53 Sundays** | $365 = 52 \times 7 + 1$ extra day $\in \{\text{Sun, Mon, ..., Sat}\}$ | **$\frac{1}{7}$** |
| **Leap Year (366 days): 53 Sundays** | $366 = 52 \times 7 + 2$ consecutive extra days (7 pairs: `(Sun,Mon)`, `(Sat,Sun)`, etc.; 2 contain Sun) | **$\frac{2}{7}$** |
| **Leap Year: BOTH 53 Sundays AND 53 Mondays** | Only `(Sun, Mon)` gives both out of 7 consecutive day pairs! | **$\frac{1}{7}$** |
| **Leap Year: 53 Sundays OR 53 Mondays** | `{(Sat,Sun), (Sun,Mon), (Mon,Tue)}` = 3 of 7 pairs (`2/7 + 2/7 - 1/7`) | **$\frac{3}{7}$** |
| **3 People: At least two share a birthday** | $1 - P(\text{all 3 different}) = 1 - \frac{365 \times 364 \times 363}{365^3}$ | $1 - \frac{364 \times 363}{365^2}$ |
| **Infinite Alternating Game ($A$ starts, win prob per turn $= p$, fail $= q = 1-p$)** | $P(A) = p + q^2 p + q^4 p + \dots = \frac{p}{1 - q^2} = \mathbf{\frac{1}{2 - p}}$ | Die `6` ($p=1/6$): **$P(A) = \frac{6}{11}, P(B) = \frac{5}{11}$**; Coin ($p=1/2$): **$P(A) = \frac{2}{3}, P(B) = \frac{1}{3}$** |

---

# Module 3 - Data Interpretation (DI) Speed Toolkit

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]]

Even without external chart workbooks, **95% of DI MCQ mistakes** happen because of slow arithmetic or base-value traps rather than reading the chart! Master these speed rules before tomorrow's exam.

## 3.1 Fraction $\leftrightarrow$ Percentage Conversion Table (Save 60% Time!)

| Fraction | Exact % | Decimal Shortcut | Fraction | Exact % | Decimal Shortcut |
|---|---|---|---|---|---|
| $1/2$ | $50\%$ | $0.50$ | $1/9$ | **$11.11\%$** | $1/11 = \mathbf{9.09\%}$ |
| $1/3$ | $33.33\%$ | $2/3 = 66.67\%$ | $1/12$ | **$8.33\%$** | $5/12 = 41.67\%$ |
| $1/4$ | $25\%$ | $3/4 = 75\%$ | $1/13$ | $7.69\%$ | — |
| $1/5$ | $20\%$ | $3/5 = 60\%$ | $1/14$ | $7.14\%$ | $3/14 \approx 21.4\%$ |
| $1/6$ | **$16.67\%$** | $5/6 = 83.33\%$ | $1/15$ | $6.67\%$ | $4/15 = 26.67\%$ |
| $1/7$ | **$14.28\%$** | Multiples rotate `142857` | $1/16$ | $6.25\%$ | $3/16 = 18.75\%$ |
| $1/8$ | **$12.5\%$** | $3/8 = 37.5\%, \; 5/8 = 62.5\%$ | $1/20$ | $5\%$ | $1/25 = 4\%$ |

## 3.2 The 5 Essential DI MCQ Formulas & Traps

1. **"% More Than" vs. "% Less Than" Base Trap:**
   - *"A is what % **more** than B?"* $\implies \frac{A - B}{\mathbf{B}} \times 100$ *(Notice `B` — the word after `"than"` — ALWAYS goes in the denominator!)*
   - *"B is what % **less** than A?"* $\implies \frac{A - B}{\mathbf{A}} \times 100$.
   - *Rule:* If $A$ is $25\%$ ($\frac{1}{4}$) more than $B$, $B$ is $\frac{1}{4+1} = \frac{1}{5} = \mathbf{20\%}$ less than $A$!
2. **Percentage Change vs. Percentage Points:**
   - Jumping from $20\%$ market share to $25\%$ market share is a **5 percentage-point** rise, **NOT** a $5\%$ increase! The **percentage increase** is $\frac{25 - 20}{20} \times 100 = \mathbf{25\%}$!
3. **Pie Chart Degree $\leftrightarrow$ Percentage Bridge:**
   $$100\% = 360^\circ \implies \mathbf{1\% = 3.6^\circ} \qquad \text{and} \qquad \text{Central Angle} = \frac{\text{Part Value}}{\text{Total Value}} \times 360^\circ$$
4. **Fraction Comparison Without Division (Cross-Multiply!):**
   To check which growth is larger between $\frac{45}{180}$ and $\frac{54}{162}$ without calculating exact percentages: compare $45 \times 162$ vs. $54 \times 180$! Or use **Benchmark Approximation** ($\frac{45}{180} = \frac{1}{4} = 25\%$ vs. $\frac{54}{162} = \frac{1}{3} = 33.33\%$).
5. **Weighted Average vs. Simple Average Trap:**
   Never average percentages from two years/branches with *different denominators* unless both totals are equal! Always compute $\frac{\text{Sum of Actual Values}}{\text{Sum of Base Totals}}$.

## 3.3 Solved DI Mini-Set (Table Interpretation)

Annual Sales (in Units) of 4 Companies from 2022 to 2025:

| Company | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|
| **A** | 120 | 150 | 180 | 225 |
| **B** | 200 | 220 | 264 | 330 |
| **C** | 150 | 180 | 162 | 216 |
| **D** | 130 | 170 | 194 | 229 |
| **Total** | **600** | **720** | **800** | **1000** |

> [!example] Solved DI Questions (All 5 Core Question Archetypes)
> 1. **Overall % Increase (2022 to 2025):**
>    $\frac{1000 - 600}{600} \times 100 = \frac{400}{600} \times 100 = \frac{2}{3} \times 100 = \mathbf{66.67\%}$.
> 2. **Pie Chart Angle of Company B in 2025:**
>    Share $= \frac{330}{1000} = 33\%$. Angle $= 33 \times 3.6^\circ = \mathbf{118.8^\circ}$.
> 3. **Which Company Had the Highest % Growth in 2025 over 2024?**
>    - A: $\frac{45}{180} = \frac{1}{4} = 25\%$
>    - B: $\frac{66}{264} = \frac{1}{4} = 25\%$
>    - C: $\frac{54}{162} = \frac{1}{3} = \mathbf{33.33\%}$ *(Winner! Notice D is $\frac{35}{194} < 20\%$!)*
> 4. **Ratio of Total Sales of C to Total Sales of A across all 4 years:**
>    $C_{\text{total}} = 150 + 180 + 162 + 216 = 708$; $A_{\text{total}} = 120 + 150 + 180 + 225 = 675$.
>    Divide by 3: $\mathbf{236 : 225}$.
> 5. **Difference between Average Sales per Company in 2025 and 2023:**
>    Instead of computing averages separately, do $\frac{\text{Total}_{2025} - \text{Total}_{2023}}{4} = \frac{1000 - 720}{4} = \frac{280}{4} = \mathbf{70\text{ units}}$.

---

# Module 4 - 40-Question Timed MCQ Practice Bank

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]] • [[#Module 5 - Complete Answer Key and Step-by-Step Solutions|Jump to Answer Key]]

> [!tip] Exam Simulation Rules
> Set a **45-minute timer**. Solve every question on paper BEFORE checking **[[#Module 5 - Complete Answer Key and Step-by-Step Solutions|Module 5]]**. Watch closely for **Gap vs. Block traps**, **Leading Zero traps**, **Odds Against**, and **With vs. Without Replacement**.

## Part A: Permutations & Combinations (Q1–Q15)

**Q1.** In how many ways can 5 boys and 4 girls sit in a single row such that **all 4 girls sit together**?
- A) $12,000$
- B) $14,400$
- C) $17,280$
- D) $21,600$

**Q2.** In how many ways can 5 boys and 4 girls sit in a row such that **no two girls sit next to each other**?
- A) $14,400$
- B) $43,200$
- C) $345,600$
- D) $362,880$

**Q3.** How many distinct arrangements can be formed using all the letters of the word `ENGINEERING`?
- A) $277,200$
- B) $554,400$
- C) $1,663,200$
- D) $138,600$

**Q4.** A committee of 5 members is to be formed from 6 men and 5 women. In how many ways can it be formed so that there are **at least 3 women**?
- A) $150$
- B) $180$
- C) $181$
- D) $211$

**Q5.** How many 3-digit numbers **greater than 500** can be formed using the digits `{2, 3, 5, 7, 8}` **without repetition**?
- A) $24$
- B) $36$
- C) $48$
- D) $60$

**Q6.** How many 3-digit **odd** numbers can be formed using the digits `{0, 1, 2, 3, 4, 5}` if **repetition IS allowed**?
- A) $72$
- B) $90$
- C) $108$
- D) $180$

**Q7.** In how many ways can 8 people be seated around a circular table such that **two particular persons never sit together**?
- A) $3,600$
- B) $4,320$
- C) $5,040$
- D) $1,440$

**Q8.** A convex polygon has **54 diagonals**. How many sides does the polygon have?
- A) $9$
- B) $10$
- C) $12$
- D) $15$

**Q9.** Out of 12 points in a plane, 5 points are collinear and no other three are collinear. How many distinct **triangles** can be formed using these points as vertices?
- A) $220$
- B) $210$
- C) $211$
- D) $195$

**Q10.** How many **positive integer** solutions satisfy the equation $x + y + z + w = 12$?
- A) $165$
- B) $220$
- C) $455$
- D) $495$

**Q11.** If all distinct permutations of the letters of the word `SMART` are arranged as in an English dictionary, what is the **rank** of `SMART`?
- A) $77$
- B) $78$
- C) $79$
- D) $80$

**Q12.** In how many ways can 4 distinct letters be placed into 4 corresponding addressed envelopes so that **NO letter goes into its correct envelope**?
- A) $6$
- B) $8$
- C) $9$
- D) $12$

**Q13.** In how many ways can 9 distinct books be divided equally into **3 unlabeled / identical bundles** of 3 books each?
- A) $280$
- B) $560$
- C) $1,680$
- D) $84$

**Q14.** At a party of 10 delegates, every person shakes hands with every other person **exactly once**. What is the total number of handshakes?
- A) $45$
- B) $90$
- C) $55$
- D) $100$

**Q15.** How many 4-digit numbers **divisible by 5** can be formed using the digits `{0, 2, 3, 5, 7}` **without repetition**?
- A) $36$
- B) $40$
- C) $42$
- D) $48$

---

## Part B: Probability (Q16–Q35)

**Q16.** A fair coin is tossed 4 times. What is the probability of getting **at least 2 heads**?
- A) $5/16$
- B) $3/8$
- C) $11/16$
- D) $3/4$

**Q17.** Two fair six-sided dice are rolled simultaneously. What is the probability that the sum of the two faces is a **multiple of 3 OR a multiple of 4**?
- A) $1/2$
- B) $5/9$
- C) $7/12$
- D) $2/3$

**Q18.** Three fair dice are rolled together. What is the probability that **all three dice show different numbers**?
- A) $4/9$
- B) $5/9$
- C) $1/2$
- D) $5/12$

**Q19.** A bag contains 5 red, 4 blue, and 3 green balls. Three balls are drawn at random **without replacement**. What is the probability that **all three are of different colors**?
- A) $3/11$
- B) $6/11$
- C) $5/22$
- D) $9/22$

**Q20.** Using the same bag (5 red, 4 blue, 3 green balls), 2 balls are drawn randomly. What is the probability that **at least one ball is red**?
- A) $7/22$
- B) $15/22$
- C) $10/33$
- D) $17/22$

**Q21.** Two cards are drawn at random from a standard deck of 52 cards **without replacement**. What is the probability that one is an **Ace** and the other is a **King**?
- A) $4/663$
- B) $8/663$
- C) $1/221$
- D) $16/663$

**Q22.** A single card is drawn at random from a 52-card deck. What is the probability that it is either a **Heart OR a Queen**?
- A) $17/52$
- B) $4/13$
- C) $15/52$
- D) $5/13$

**Q23.** The **odds in favour** of student $A$ solving a problem are $2 : 3$, and the **odds against** student $B$ solving the same problem are $3 : 4$. If both attempt independently, what is the probability that the **problem gets solved**?
- A) $26/35$
- B) $19/35$
- C) $9/35$
- D) $23/35$

**Q24.** A fair die is rolled. **Given that the outcome is an even number**, what is the conditional probability that the number is **prime**?
- A) $1/2$
- B) $1/3$
- C) $1/6$
- D) $2/3$

**Q25.** In a class, $40\%$ of students study Mathematics, $30\%$ study Physics, and $10\%$ study both subjects. A student chosen at random studies Mathematics. What is the probability that the student **also studies Physics**?
- A) $1/3$
- B) $1/4$
- C) $3/10$
- D) $2/5$

**Q26.** Factory Machine A produces $60\%$ of total bolts with a $3\%$ defect rate; Machine B produces $40\%$ with a $5\%$ defect rate. A randomly selected bolt is found to be **defective**. What is the probability that it was manufactured by **Machine B**?
- A) $9/19$
- B) $10/19$
- C) $5/19$
- D) $2/5$

**Q27.** Bag A contains `3 White, 2 Black` balls, and Bag B contains `4 White, 5 Black` balls. One ball is randomly transferred from Bag A to Bag B, and then one ball drawn from Bag B is found to be **White**. What is the probability that the **transferred ball was Black**?
- A) $8/23$
- B) $15/23$
- C) $4/9$
- D) $2/5$

**Q28.** $X$ speaks the truth in $60\%$ of cases, and $Y$ speaks the truth in $90\%$ of cases. In what percentage of cases are they likely to **contradict each other** while stating the same fact?
- A) $30\%$
- B) $42\%$
- C) $48\%$
- D) $58\%$

**Q29.** A fair die is thrown 5 times. If getting an **odd number** is considered a success, what is the probability of getting **at least 4 successes**?
- A) $5/32$
- B) $3/16$
- C) $1/4$
- D) $7/32$

**Q30.** What is the probability that a **leap year** selected at random contains **BOTH 53 Sundays AND 53 Mondays**?
- A) $2/7$
- B) $3/7$
- C) $1/7$
- D) $1/49$

**Q31.** The letters of the word `MATHEMATICS` are arranged at random. What is the probability that **all vowels appear together**?
- A) $2/165$
- B) $4/165$
- C) $8/165$
- D) $1/33$

**Q32.** 5 boys and 5 girls are seated randomly around a circular table. What is the probability that **no two girls sit adjacent to each other**?
- A) $1/126$
- B) $1/252$
- C) $1/63$
- D) $5/126$

**Q33.** An integer is chosen at random from $1$ to $100$ (inclusive). What is the probability that it is **divisible by 4 OR divisible by 6**?
- A) $41/100$
- B) $33/100$
- C) $37/100$
- D) $31/100$

**Q34.** A 4-digit number is formed using `{1, 2, 3, 4, 5}` **without repetition**. What is the probability that the number is **divisible by 4**?
- A) $1/4$
- B) $1/5$
- C) $3/20$
- D) $4/25$

**Q35.** Three shooters $A, B, C$ hit a target independently with probabilities $2/3$, $3/4$, and $1/5$ respectively. If each shoots once simultaneously, what is the probability that **EXACTLY TWO of them hit the target**?
- A) $29/60$
- B) $11/60$
- C) $19/60$
- D) $31/60$

---

## Part C: Data Interpretation Practice Set (Q36–Q40)

Quarterly Revenue (in **$\text{Rs. Crore}$**) of 4 Tech Divisions over Q1 to Q4:

| Division | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| **Cloud** | 80 | 100 | 125 | 150 |
| **AI** | 50 | 60 | 90 | 120 |
| **Mobile** | 120 | 110 | 105 | 135 |
| **FinTech** | 150 | 130 | 180 | 195 |

**Q36.** What is the **percentage increase** in total quarterly revenue across all 4 divisions from **Q1 to Q4**?
- A) $33.33\%$
- B) $40\%$
- C) $50\%$
- D) $66.67\%$

**Q37.** If Q4 revenue is represented on a pie chart, what is the **central angle (in degrees)** corresponding to the **AI division**?
- A) $60^\circ$
- B) $72^\circ$
- C) $84^\circ$
- D) $90^\circ$

**Q38.** What is the percentage growth of the **AI division** from **Q1 to Q4**?
- A) $70\%$
- B) $120\%$
- C) $140\%$
- D) $150\%$

**Q39.** What is the ratio of the **total 4-quarter revenue of Cloud** to the **total 4-quarter revenue of FinTech**?
- A) $91 : 131$
- B) $89 : 131$
- C) $91 : 129$
- D) $13 : 19$

**Q40.** By how much (in $\text{Rs. Crore}$) does the **average division revenue in Q3** exceed the **average division revenue in Q1**?
- A) $20$
- B) $25$
- C) $30$
- D) $100$

---

# Module 5 - Complete Answer Key and Step-by-Step Solutions

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]] • [[#Module 4 - 40-Question Timed MCQ Practice Bank|⬆ Back to Practice Questions]]

## 5.1 Quick Answer Grid

| Q# | Ans | Q# | Ans | Q# | Ans | Q# | Ans |
|---|---|---|---|---|---|---|---|
| **Q1** | **C** | **Q11** | **C** | **Q21** | **B** | **Q31** | **B** |
| **Q2** | **B** | **Q12** | **C** | **Q22** | **B** | **Q32** | **A** |
| **Q3** | **A** | **Q13** | **A** | **Q23** | **A** | **Q33** | **B** |
| **Q4** | **C** | **Q14** | **A** | **Q24** | **B** | **Q34** | **B** |
| **Q5** | **B** | **Q15** | **C** | **Q25** | **B** | **Q35** | **A** |
| **Q6** | **B** | **Q16** | **C** | **Q26** | **B** | **Q36** | **C** |
| **Q7** | **A** | **Q17** | **B** | **Q27** | **A** | **Q37** | **B** |
| **Q8** | **C** | **Q18** | **B** | **Q28** | **B** | **Q38** | **C** |
| **Q9** | **B** | **Q19** | **A** | **Q29** | **B** | **Q39** | **A** |
| **Q10** | **A** | **Q20** | **B** | **Q30** | **C** | **Q40** | **B** |

---

## 5.2 Step-by-Step Solutions (P&C: Q1–Q15)

- **Q1 → C ($17,280$):** Tie the 4 girls into 1 block. Now arrange $5 \text{ boys} + 1 \text{ block} = 6$ units in $6! = 720$ ways, and permute the 4 girls internally in $4! = 24$ ways. Total $= 720 \times 24 = \mathbf{17,280}$. *(Trap B $14,400$ omits 1 boy factor or mixes $5! \times 5!$.)*
- **Q2 → B ($43,200$):** Use **Gap Method** (4 items never adjacent $\implies$ subtraction fails!). Arrange 5 boys in $5! = 120$ ways, creating **6 gaps** (`_ B _ B _ B _ B _ B _`). Place 4 girls in 6 gaps: $^6P_4 = 6 \times 5 \times 4 \times 3 = 360$. Total $= 120 \times 360 = \mathbf{43,200}$. *(Trap C $345,600$ is wrong `Total - Together = 9! - 17,280`!)*
- **Q3 → A ($277,200$):** `ENGINEERING` has 11 letters: `E` (3), `N` (3), `G` (2), `I` (2), `R` (1).
  $$\frac{11!}{3! \, 3! \, 2! \, 2!} = \frac{39,916,800}{6 \times 6 \times 2 \times 2} = \frac{39,916,800}{144} = \mathbf{277,200}$$
- **Q4 → C ($181$):** "At least 3 women" = `(3W, 2M) + (4W, 1M) + (5W, 0M)`:
  $$^5C_3 \cdot {}^6C_2 + {}^5C_4 \cdot {}^6C_1 + {}^5C_5 \cdot {}^6C_0 = (10 \times 15) + (5 \times 6) + (1 \times 1) = 150 + 30 + 1 = \mathbf{181}$$
- **Q5 → B ($36$):** First digit must be $> 5$ or $\ge 5$ to exceed $500$ here, i.e., $\in \{5, 7, 8\}$ (3 choices, since no `0` or decimal follows `5` $\to$ smallest is $523 > 500$). Remaining 2 positions use $4 \times 3 = 12$ ways without repetition. Total $= 3 \times 12 = \mathbf{36}$.
- **Q6 → B ($90$):** Repetition allowed + 3-digit odd from `{0,1,2,3,4,5}`:
  - Units digit (odd): `{1, 3, 5}` $\implies 3$ choices.
  - Hundreds digit (non-zero): `{1, 2, 3, 4, 5}` $\implies 5$ choices.
  - Tens digit (any): `6` choices. Total $= 5 \times 6 \times 3 = \mathbf{90}$.
- **Q7 → A ($3,600$):** Total circular ways for 8 people $= (8 - 1)! = 7! = 5,040$. Ways the 2 particular persons **sit together** $= (7 - 1)! \times 2! = 720 \times 2 = 1,440$. For **2 items**, `Total - Together` is valid: $5,040 - 1,440 = \mathbf{3,600}$. *(Also direct Gap/anchor check: fix person 1; person 2 has 5 non-adjacent seats out of 7 $\implies 5 \times 6! = 5 \times 720 = 3,600$!)*
- **Q8 → C ($12$):** $\frac{n(n - 3)}{2} = 54 \implies n(n - 3) = 108 = 12 \times 9 \implies \mathbf{n = 12}$.
- **Q9 → B ($210$):** Triangles $= {}^{12}C_3 - {}^5C_3 = 220 - 10 = \mathbf{210}$. *(Note trap C $211$ wrongly adds $+1$, which is only for **straight lines**, NOT triangles!)*
- **Q10 → A ($165$):** Positive integers ($x_i \ge 1$): $^{12 - 1}C_{4 - 1} = {}^{11}C_3 = \frac{11 \times 10 \times 9}{6} = \mathbf{165}$. *(Trap C $455 = {}^{15}C_3$ is for non-negative $x_i \ge 0$!)*
- **Q11 → C ($79$):** Letters of `SMART` sorted: `A, M, R, S, T`.
  - Pos 1 (`S`): Letters `< S` = `A, M, R` ($3 \times 4! = 72$). Lock `S`.
  - Pos 2 (`M`): Remaining `{A, M, R, T}`, `< M` = `A` ($1 \times 3! = 6$). Lock `M`.
  - Pos 3 (`A`): Remaining `{A, R, T}`, `< A` = $0$. Lock `A`.
  - Pos 4 (`R`): Remaining `{R, T}`, `< R` = $0$. Lock `R`.
  - Pos 5 (`T`): $0$.
  Rank $= 72 + 6 + 1 = \mathbf{79}$.
- **Q12 → C ($9$):** $D_4 = 4! \left(1 - 1 + \frac{1}{2} - \frac{1}{6} + \frac{1}{24}\right) = 12 - 4 + 1 = \mathbf{9}$.
- **Q13 → A ($280$):** Since the 3 bundles of 3 books are **unlabeled / identical**, divide by $3!$: $\frac{9!}{(3!)^3 \cdot 3!} = \frac{362,880}{216 \times 6} = \frac{1,680}{6} = \mathbf{280}$. *(Option C $1,680$ applies only when the 3 groups are assigned to 3 distinct students!)*
- **Q14 → A ($45$):** Each pair of 2 people defines 1 handshake: $^{10}C_2 = \frac{10 \times 9}{2} = \mathbf{45}$.
- **Q15 → C ($42$):** Split by units digit (`0` vs `5`):
  - Ends in `0`: First 3 digits chosen from `{2, 3, 5, 7}` in $4 \times 3 \times 2 = 24$ ways.
  - Ends in `5`: First digit cannot be `0` or `5` $\implies 3$ choices (`2, 3, 7`), second digit $3$ choices (`0` now allowed!), third digit $2$ choices $\implies 3 \times 3 \times 2 = 18$ ways.
  Total $= 24 + 18 = \mathbf{42}$.

---

## 5.3 Step-by-Step Solutions (Probability: Q16–Q35)

- **Q16 → C ($11/16$):** $n(S) = 2^4 = 16$. Complement: fewer than 2 heads means $0H$ ($^4C_0 = 1$) or $1H$ ($^4C_1 = 4$). $P(\ge 2H) = 1 - \frac{1 + 4}{16} = \mathbf{\frac{11}{16}}$.
- **Q17 → B ($5/9$):** Using the Sum Triangle (`2..12` $\leftrightarrow$ `1,2,3,4,5,6,5,4,3,2,1`):
  - Multiple of 3 (`3, 6, 9, 12`): $2 + 5 + 4 + 1 = 12$ ways.
  - Multiple of 4 (`4, 8, 12`): $3 + 5 + 1 = 9$ ways.
  - Both (`12`): $1$ way.
  Favourable $= 12 + 9 - 1 = 20 \implies \frac{20}{36} = \mathbf{\frac{5}{9}}$.
- **Q18 → B ($5/9$):** First die anything (`6/6`), 2nd different (`5/6`), 3rd different (`4/6`): $1 \times \frac{5}{6} \times \frac{4}{6} = \frac{20}{36} = \mathbf{\frac{5}{9}}$.
- **Q19 → A ($3/11$):** Total balls $= 5 + 4 + 3 = 12$. $\frac{^5C_1 \cdot {}^4C_1 \cdot {}^3C_1}{^{12}C_3} = \frac{60}{220} = \mathbf{\frac{3}{11}}$.
- **Q20 → B ($15/22$):** Complement (neither is Red, chosen from $4B + 3G = 7$ non-red balls): $1 - \frac{^7C_2}{^{12}C_2} = 1 - \frac{21}{66} = \frac{45}{66} = \mathbf{\frac{15}{22}}$.
- **Q21 → B ($8/663$):** $\frac{^4C_1 \times {}^4C_1}{^{52}C_2} = \frac{16}{1326} = \mathbf{\frac{8}{663}}$. *(Trap A $4/663$ forgets that Ace-then-King OR King-then-Ace can happen in 2 orders!)*
- **Q22 → B ($4/13$):** $P(\text{Heart}) + P(\text{Queen}) - P(\text{Queen of Hearts}) = \frac{13}{52} + \frac{4}{52} - \frac{1}{52} = \frac{16}{52} = \mathbf{\frac{4}{13}}$.
- **Q23 → A ($26/35$):** Odds **in favour** of $A$ are $2:3 \implies P(A) = \frac{2}{5}$. Odds **against** $B$ are $3:4 \implies P(B) = \frac{4}{7}$!
  $P(\text{solved}) = 1 - P(\bar{A})P(\bar{B}) = 1 - \left(\frac{3}{5} \times \frac{3}{7}\right) = 1 - \frac{9}{35} = \mathbf{\frac{26}{35}}$.
- **Q24 → B ($1/3$):** Given outcome is even, reduced sample space is $\{2, 4, 6\}$ (3 outcomes). Only `2` is prime $\implies \mathbf{\frac{1}{3}}$.
- **Q25 → B ($1/4$):** $P(\text{Physics} \mid \text{Math}) = \frac{P(\text{Both})}{P(\text{Math})} = \frac{0.10}{0.40} = \mathbf{\frac{1}{4}}$.
- **Q26 → B ($10/19$):** By Bayes' Theorem:
  $$P(B \mid \text{Defective}) = \frac{0.40 \times 0.05}{(0.60 \times 0.03) + (0.40 \times 0.05)} = \frac{0.020}{0.018 + 0.020} = \frac{20}{38} = \mathbf{\frac{10}{19}}$$
- **Q27 → A ($8/23$):**
  - Transfer White (`3/5`): Bag B becomes `(5W, 5B)` $\implies P(W_2 \mid W_1) = \frac{5}{10}$. Branch weight $= \frac{3}{5} \times \frac{5}{10} = \frac{15}{50}$.
  - Transfer Black (`2/5`): Bag B becomes `(4W, 6B)` $\implies P(W_2 \mid B_1) = \frac{4}{10}$. Branch weight $= \frac{2}{5} \times \frac{4}{10} = \frac{8}{50}$.
  - Bayes: $P(B_1 \mid W_2) = \frac{8/50}{15/50 + 8/50} = \mathbf{\frac{8}{23}}$.
- **Q28 → B ($42\%$):** $P(\text{Contradict}) = P(X)P(\bar{Y}) + P(\bar{X})P(Y) = (0.60)(0.10) + (0.40)(0.90) = 0.06 + 0.36 = 0.42 = \mathbf{42\%}$.
- **Q29 → B ($3/16$):** Getting odd (`1, 3, 5`) has $p = \frac{1}{2}, \; q = \frac{1}{2}$ across $n = 5$ throws.
  $P(X \ge 4) = (^5C_4 + {}^5C_5) \cdot \left(\frac{1}{2}\right)^5 = \frac{5 + 1}{32} = \frac{6}{32} = \mathbf{\frac{3}{16}}$.
- **Q30 → C ($1/7$):** A leap year has 52 full weeks + **2 consecutive extra days**, giving 7 equally likely pairs: `(Sun,Mon), (Mon,Tue), (Tue,Wed), (Wed,Thu), (Thu,Fri), (Fri,Sat), (Sat,Sun)`. Only **1** pair `(Sun, Mon)` gives BOTH 53 Sundays and 53 Mondays $\implies \mathbf{\frac{1}{7}}$. *(Do NOT multiply $2/7 \times 2/7$ — they are NOT independent!)*
- **Q31 → B ($4/165$):** `MATHEMATICS` (11 letters): `M=2, A=2, T=2`. Total arrangements $= \frac{11!}{2!2!2!}$.
  Tie the 4 vowels `(AAEI)` together (`4!/2!` inside) + 7 consonants (`M=2, T=2`) = 8 blocks $\implies \frac{8!}{2!2!} \times \frac{4!}{2!}$.
  $$P = \frac{(8! / 4) \times (24 / 2)}{11! / 8} = \frac{8! \times 12 \times 2}{11 \times 10 \times 9 \times 8!} = \frac{24}{990} = \mathbf{\frac{4}{165}}$$
- **Q32 → A ($1/126$):** Total circular ways of 10 people $= 9!$.
  Seat 5 boys in $(5-1)! = 4!$ ways; seat 5 girls in the 5 between-boy gaps in $5!$ ways.
  $$P = \frac{4! \times 5!}{9!} = \frac{24}{9 \times 8 \times 7 \times 6} = \mathbf{\frac{1}{126}}$$
- **Q33 → B ($33/100$):** Multiples of $4$ in `1..100` $= \lfloor 100/4 \rfloor = 25$. Multiples of $6 = \lfloor 100/6 \rfloor = 16$. Overlap (`LCM(4,6) = 12`) $= \lfloor 100/12 \rfloor = 8$. Total $= 25 + 16 - 8 = 33 \implies \mathbf{\frac{33}{100}}$.
- **Q34 → B ($1/5$):** A number is divisible by $4$ iff its **last 2-digit block** is divisible by $4$. Out of all $^5P_2 = 20$ possible last 2-digit pairs from `{1,2,3,4,5}` (no repetition), only `4` pairs (`12, 24, 32, 52`) are multiples of 4! Since each valid 2-digit ending allows equally many $3 \times 2 = 6$ prefixes, $P = \frac{4}{20} = \mathbf{\frac{1}{5}}$.
- **Q35 → A ($29/60$):** Exactly two hit = `(A, B hit & C miss) + (A, C hit & B miss) + (B, C hit & A miss)`:
  $$\left(\frac{2}{3}\cdot\frac{3}{4}\cdot\frac{4}{5}\right) + \left(\frac{2}{3}\cdot\frac{1}{4}\cdot\frac{1}{5}\right) + \left(\frac{1}{3}\cdot\frac{3}{4}\cdot\frac{1}{5}\right) = \frac{24 + 2 + 3}{60} = \mathbf{\frac{29}{60}}$$

---

## 5.4 Step-by-Step Solutions (Data Interpretation: Q36–Q40)

- **Q36 → C ($50\%$):** Total Q1 $= 80 + 50 + 120 + 150 = 400$. Total Q4 $= 150 + 120 + 135 + 195 = 600$.
  $\%$ Increase $= \frac{600 - 400}{400} \times 100 = \frac{1}{2} \times 100 = \mathbf{50\%}$.
- **Q37 → B ($72^\circ$):** AI Q4 $= 120$, Total Q4 $= 600 \implies \frac{120}{600} \times 360^\circ = \frac{1}{5} \times 360^\circ = \mathbf{72^\circ}$.
- **Q38 → C ($140\%$):** AI Q1 $= 50$, AI Q4 $= 120 \implies \frac{120 - 50}{50} \times 100 = \frac{70}{50} \times 100 = \mathbf{140\%}$.
- **Q39 → A ($91 : 131$):** Cloud total $= 80 + 100 + 125 + 150 = 455$. FinTech total $= 150 + 130 + 180 + 195 = 655$.
  Divide both by $5$: $455 / 5 = 91$, $655 / 5 = 131 \implies \mathbf{91 : 131}$.
- **Q40 → B ($25$):** Total Q3 $= 125 + 90 + 105 + 180 = 500$. Total Q1 $= 400$.
  Difference in average $= \frac{500 - 400}{4} = \frac{100}{4} = \mathbf{25\text{ Rs. Crore}}$. *(Trap D $100$ is the difference of TOTALS, forgetting to divide by 4 divisions!)*

---

> [!success] Best of Luck on Tomorrow's Exam!
> Before walking into the exam hall, do one final 5-minute check on the big 5 traps:
> 1. **Never Together ($\ge 3$ items):** Use **Gap Method**, NOT `Total - Together`.
> 2. **Digit Problems with `0`:** Split into **Ends in `0`** vs. **Ends in Non-Zero**.
> 3. **Odds AGAINST `a:b`:** $P(E) = \frac{b}{a+b}$ (don't put $a$ on top!).
> 4. **Leap Year (`53 Sun & 53 Mon`):** $\frac{1}{7}$, NOT $\frac{2}{7} \times \frac{2}{7}$.
> 5. **"% More Than B":** Divide by **B** (the value after *"than"*).

---

# Module 6 - Doubt Deep-Dive Why "Pick Minimum First, Rest Later" Overcounts

[[#Dashboard & Quick Navigation|⬆ Back to Dashboard]] • [[#Module 1 - Permutations and Combinations|⬆ Back to P&C Notes]]

## 6.1 Your Exact Question Analyzed: 7 Men, 6 Women $\to$ 5-Person Committee (At Least 3 Men)

> [!question] Student Doubt
> **"We have 7 men and 6 women, and must form a 5-person committee with at least 3 men. Is `^7C_3 + ^{10}C_2` valid?"**
>
> **Verdict: NO — BOTH `^7C_3 + ^{10}C_2` AND even `^7C_3 × ^{10}C_2` are mathematically INVALID!**
> The exact correct answer is **$\mathbf{756}$**.

### Why It Breaks — Two Fatal Errors Exposed

#### Error 1: Adding (`+`) Instead of Multiplying (`×`)
- **Rule:** You use `$+$` only when two cases are **alternative complete outcomes (`OR`)**. Picking 3 men (`^7C_3 = 35`) leaves you with an incomplete 3-person group; picking 2 remaining people (`^{10}C_2 = 45`) only picks 2 people.
- Adding them gives `35 + 45 = 80`, which doesn't even build a 5-person committee!

#### Error 2 (The Famous Exam Trap!): Why Even `^7C_3 × ^{10}C_2 = 1,575` Is WRONG!
Wait — why can't you multiply `^7C_3` (to guarantee 3 men) $\times$ `^{10}C_2` (pick the leftover 2 spots freely from the remaining $4 \text{ men} + 6 \text{ women} = 10$ people)?
**Because picking from the SAME pool in two stages creates artificial labels ("chosen in stage 1" vs. "chosen in stage 2") and massively OVERCOUNTS!**

Look at ONE single real 4-man committee: **$\{M_1, M_2, M_3, M_4, W_1\}$**.
Under `^7C_3 × ^{10}C_2`, that **exact same** committee gets counted **4 SEPARATE TIMES**:
1. Stage 1 picks `{M1, M2, M3}`, Stage 2 picks `{M4, W1}` $\implies$ `{M1, M2, M3, M4, W1}`
2. Stage 1 picks `{M1, M2, M4}`, Stage 2 picks `{M3, W1}` $\implies$ `{M1, M2, M3, M4, W1}`
3. Stage 1 picks `{M1, M3, M4}`, Stage 2 picks `{M2, W1}` $\implies$ `{M1, M2, M3, M4, W1}`
4. Stage 1 picks `{M2, M3, M4}`, Stage 2 picks `{M1, W1}` $\implies$ `{M1, M2, M3, M4, W1}`

Even worse, every **5-man committee** `{M1, M2, M3, M4, M5}` gets counted **$^5C_3 = 10$ TIMES**!

| Composition | True Unique Ways | How Many Times `7C3 × 10C2` Counts Each | Inflated Naive Count |
|---|---|---|---|
| **3 Men, 2 Women** | $^7C_3 \times {}^6C_2 = \mathbf{525}$ | $\binom{3}{3} = 1\times$ | $525$ |
| **4 Men, 1 Woman** | $^7C_4 \times {}^6C_1 = \mathbf{210}$ | $\binom{4}{3} = \mathbf{4\times}$ | $840$ |
| **5 Men, 0 Women** | $^7C_5 \times {}^6C_0 = \mathbf{21}$ | $\binom{5}{3} = \mathbf{10\times}$ | $210$ |
| **TOTAL** | **$\mathbf{756}$ (Exact!)** | — | **$1,575$** (`35 × 45`, more than double!) |

```mermaid
flowchart LR
    U["Pool: 7 Men, 6 Women (Need 5, >= 3 Men)"] --> W["WRONG: Pick 3M then 2 from left 10 (7C3 * 10C2 = 1575)"]
    W -->|"Duplicate subsets! 4M counted 4x, 5M counted 10x"| FAIL["Invalid: Double Counting"]
    U --> R1["RIGHT Method 1: Disjoint Exact Cases (3M+2W) OR (4M+1W) OR (5M+0W)"]
    U --> R2["RIGHT Method 2: Complement (All 13C5) - (0M, 1M, 2M)"]
    R1 --> OK["756 Unique Committees"]
    R2 --> OK
```

### The Right Approaches (Two 100% Bulletproof Methods)

#### Method 1: Split Into Mutually Exclusive ("Exact Count") Cases
Notice that `"at least 3 men"` means **exactly 3 men OR exactly 4 men OR exactly 5 men** — zero overlap!
- **Case 1 (3 Men, 2 Women):** $^7C_3 \times {}^6C_2 = 35 \times 15 = 525$
- **Case 2 (4 Men, 1 Woman):** $^7C_4 \times {}^6C_1 = 35 \times 6 = 210$
- **Case 3 (5 Men, 0 Women):** $^7C_5 \times {}^6C_0 = 21 \times 1 = 21$
$$\text{Total} = 525 + 210 + 21 = \mathbf{756}$$

#### Method 2: Complement Rule (`Total - Fewer Than 3 Men`)
- **Unrestricted 5-person committees from 13:** $^{13}C_5 = 1,287$.
- **Invalid cases (`0M+5W`, `1M+4W`, `2M+3W`):**
  $$(^7C_0 \cdot {}^6C_5) + (^7C_1 \cdot {}^6C_4) + (^7C_2 \cdot {}^6C_3) = (1 \times 6) + (7 \times 15) + (21 \times 20) = 6 + 105 + 420 = 531$$
- **Valid Committees:** $1,287 - 531 = \mathbf{756}$. *(Matches Method 1!)*

> [!warning] Golden Rule — When Does "Fix First, Pick Rest Later" ACTUALLY Work?
> - It **FAILS** whenever Stage 1 *chooses* anonymous items from a larger pool (`"at least 3 men from 7"`, `"at least 1 Ace from 4"`).
> - It **WORKS** ONLY when Stage 1 places a **specific named individual** (`"Mr. Rajesh MUST be on the committee"`) — because there is only **1** choice for Rajesh (`^1C_1 = 1`), so remaining people `{other 12}` cannot sneak into Stage 1 and swap places!

---

## 6.2 8 More "At Least / Overcounting Trap" Questions (Solved in Full)

Test yourself by pausing after each question before reading its solution!

**BQ1 (Dual Lower-Bound Constraints):** From 7 men and 6 women, form a 5-person committee with **at least 3 men AND at least 1 woman**.
> **Solution:** Notice `"at least 1 woman"` removes the all-men `(5M, 0W)` case from our `756` result!
> Valid disjoint cases: `(3M, 2W) + (4M, 1W) = 525 + 210 =` **$\mathbf{735}$**. *(Trap: naive `7C3 * 6C1 * 9C1 = 1,890` massively overcounts!)*

**BQ2 (Complement Beats Cases — Cards & Exam Questions):**
- **(a)** An exam paper has 10 questions. In how many ways can a student answer **at least 4 questions**?
- **(b)** From a 52-card deck, how many 4-card hands contain **at least 1 Ace**?
> **Solution:**
> - **(a)** Rather than summing $^{10}C_4 + \dots + {}^{10}C_{10}$ (7 terms!), subtract `0, 1, 2, 3` questions from $2^{10} = 1,024$:
>   $$1,024 - (^{10}C_0 + {}^{10}C_1 + {}^{10}C_2 + {}^{10}C_3) = 1,024 - (1 + 10 + 45 + 120) = 1,024 - 176 = \mathbf{848}$$
> - **(b)** **TRAP ALERT:** Doing `^4C_1 × ^{51}C_3 = 83,300` is **WRONG** (double/triple/quadruple counts 2-, 3-, and 4-Ace hands!). Use Complement (`Total 4-card hands - Hands with NO Aces`):
>   $$^{52}C_4 - {}^{48}C_4 = 270,725 - 194,580 = \mathbf{76,145}$$

**BQ3 ("At Least 2 Aces" in a 5-Card Poker Hand):** How many 5-card hands from 52 cards contain **at least 2 Aces**?
> **Solution:** Naive `^4C_2 × ^{50}C_3 = 6 × 19,600 = 117,600` is WRONG! Split into disjoint exact-Ace counts:
> - **2 Aces + 3 Non-Aces:** $^4C_2 \times {}^{48}C_3 = 6 \times 17,296 = 103,776$
> - **3 Aces + 2 Non-Aces:** $^4C_3 \times {}^{48}C_2 = 4 \times 1,128 = 4,512$
> - **4 Aces + 1 Non-Ace:** $^4C_4 \times {}^{48}C_1 = 1 \times 48 = 48$
> **Total = $103,776 + 4,512 + 48 = \mathbf{108,336}$**.

**BQ4 (Strict Majority Committee):** Form a 5-person committee from 6 boys and 4 girls so that **boys are always in the majority**.
> **Solution:** Majority of 5 means $\ge 3$ boys (`3B+2G`, `4B+1G`, `5B+0G`):
> $$(^6C_3 \cdot {}^4C_2) + (^6C_4 \cdot {}^4C_1) + (^6C_5 \cdot {}^4C_0) = (20 \times 6) + (15 \times 4) + (6 \times 1) = 120 + 60 + 6 = \mathbf{186}$$

**BQ5 (Named Couple Constraint — Both Together OR Neither):** From 8 men and 5 women ($13$ people total), form a 5-person committee if Mr. $A$ and Ms. $B$ refuse to split — either **both** are selected or **neither** is selected.
> **Solution:** Because $A$ and $B$ are **specific named individuals**, split into 2 disjoint cases around the remaining $11$ people:
> - **Case 1 (Both $A$ and $B$ included):** Choose remaining 3 from 11: $^{11}C_3 = 165$.
> - **Case 2 (Neither $A$ nor $B$ included):** Choose all 5 from 11: $^{11}C_5 = 462$.
> **Total = $165 + 462 = \mathbf{627}$**.

**BQ6 (Two-Section Question Paper Constraint):** A test has Part I (5 questions) and Part II (6 questions). A student must answer 6 questions, selecting **at least 2 from each part**. How many valid combinations exist?
> **Solution:** Disjoint `(Part I, Part II)` pairs summing to 6 with both $\ge 2$:
> - `(2, 4)`: $^5C_2 \times {}^6C_4 = 10 \times 15 = 150$
> - `(3, 3)`: $^5C_3 \times {}^6C_3 = 10 \times 20 = 200$
> - `(4, 2)`: $^5C_4 \times {}^6C_2 = 5 \times 15 = 75$
> **Total = $150 + 200 + 75 = \mathbf{425}$**.

**BQ7 (Probability Version of Your Question!):** From 7 men and 6 women, 5 people are picked randomly for a committee. What is the **probability** that the committee has **at least 3 men**?
> **Solution:** Using our exact valid count `756` from Section 6.1 and total sample space $^{13}C_5 = 1,287$:
> $$P = \frac{756}{1,287} = \mathbf{\frac{84}{143}}$$
> *(Sanity check: $84 / 143 \approx 0.587 \le 1$. Notice how naive `1,575 / 1,287 = 1.22 > 1` instantly proves the overcounting mistake!)*

**BQ8 ("Probability $> 1$" Sanity Check Killer):** From 5 boys and 4 girls, 4 students are chosen at random. What is the probability of selecting **at least 1 boy AND at least 1 girl**?
> **Solution:**
> - **Trap Check:** If someone tries naive `^5C_1 × ^4C_1 × ^7C_2 = 5 × 4 × 21 = 420` divided by $^9C_4 = 126$, they get **$\frac{420}{126} = 3.33 > 1$** (impossible probability!).
> - **True Complement Method:** All combinations of 4 students are valid EXCEPT `All 4 Boys` ($^5C_4 = 5$) and `All 4 Girls` ($^4C_4 = 1$):
>   $$P = 1 - \frac{^5C_4 + {}^4C_4}{^9C_4} = 1 - \frac{5 + 1}{126} = 1 - \frac{6}{126} = \mathbf{\frac{20}{21}}$$

