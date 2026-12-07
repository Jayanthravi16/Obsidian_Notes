---
title: "SQL Deep Dive — Functions, Subqueries, Window Functions, Injection & N+1 Explained"
tags: [sql, interview-prep, web-development, deep-dive]
created: 2026-09-24
---

# 🔍 SQL Deep Dive Guide

> Companion to your DBMS & SQL Complete Guide — this one goes **deep** into SQL itself: every clause explained (not just listed), why you'd reach for it, common mistakes, and interview framing. Every section has runnable code against one consistent seed dataset so you can follow along in Workbench.

## 📑 Table of Contents
1. [[#1. Seed Dataset — Set This Up First]]
2. [[#2. How SQL Actually Executes Your Query]]
3. [[#3. Filtering Deep Dive — WHERE, NULL, Logical Operators]]
4. [[#4. Aggregate Functions Explained One by One]]
5. [[#5. GROUP BY and HAVING — Why Two Filtering Clauses Exist]]
6. [[#6. Subqueries — Every Type Explained]]
7. [[#7. Common Table Expressions (CTEs)]]
8. [[#8. Window Functions — The Deep Dive]]
9. [[#9. String, Date, Numeric & Conditional Functions]]
10. [[#10. SQL Injection — How It Works & How to Prevent It]]
11. [[#11. The N+1 Query Problem — Explained in Full]]
12. [[#12. Interview Q&A — SQL-Specific]]
13. [[#13. Practice Drills]]

---

## 1. Seed Dataset — Set This Up First

Every example below uses this same schema. **Why seed data matters:** you can't learn what a query *does* by staring at syntax — you need real rows to see rows appear, disappear, or group differently as you change a query. Run this once in Workbench (or the CLI) before following along.

```sql
CREATE DATABASE IF NOT EXISTS sql_practice;
USE sql_practice;

CREATE TABLE departments (
    id   INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    id            INT PRIMARY KEY AUTO_INCREMENT,
    first_name    VARCHAR(50) NOT NULL,
    last_name     VARCHAR(50) NOT NULL,
    email         VARCHAR(100) UNIQUE,
    salary        DECIMAL(10,2),
    department_id INT,
    manager_id    INT,               -- self-referencing, for hierarchy examples
    hire_date     DATE,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

CREATE TABLE orders (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT,                 -- sales rep who closed the order
    customer    VARCHAR(100),
    amount      DECIMAL(10,2),
    order_date  DATE,
    FOREIGN KEY (employee_id) REFERENCES employees(id)
);

-- Seed departments
INSERT INTO departments (name) VALUES ('Engineering'), ('Sales'), ('HR'), ('Marketing');

-- Seed employees (note: some have NULL manager_id — they're the top of the chain)
INSERT INTO employees (first_name, last_name, email, salary, department_id, manager_id, hire_date) VALUES
('Aarav',  'Mehta',  'aarav@co.com',  95000, 1, NULL, '2019-01-10'),
('Diya',   'Kapoor', 'diya@co.com',   72000, 1, 1,    '2020-03-15'),
('Rohan',  'Singh',  'rohan@co.com',  68000, 1, 1,    '2021-07-01'),
('Ananya', 'Iyer',   'ananya@co.com', 88000, 2, NULL, '2018-11-20'),
('Kabir',  'Nair',   'kabir@co.com',  54000, 2, 4,    '2022-02-14'),
('Meera',  'Rao',    'meera@co.com',  60000, 2, 4,    '2021-09-05'),
('Vihaan', 'Shah',   'vihaan@co.com', 47000, 3, NULL, '2023-01-30'),
('Ishita', 'Joshi',  'ishita@co.com', 51000, 4, NULL, '2022-06-18'),
('Aditya', 'Gupta',  NULL,            NULL,  NULL, NULL, '2024-01-01'); -- intentionally incomplete row for NULL demos

-- Seed orders
INSERT INTO orders (employee_id, customer, amount, order_date) VALUES
(4, 'Tata Motors',    120000, '2024-01-15'),
(4, 'Infosys',         85000, '2024-02-10'),
(5, 'Wipro',           45000, '2024-01-20'),
(5, 'HCL',             30000, '2024-03-05'),
(6, 'TCS',             99000, '2024-02-25'),
(6, 'Reliance',        67000, '2024-03-18'),
(4, 'Adani Group',    150000, '2024-04-01');
```

**Why this schema:** it has everything needed to demonstrate real concepts — a self-join hierarchy (`manager_id`), a one-to-many relationship (`employees → orders`), and intentional `NULL` values (Aditya's row) because NULL handling trips up almost everyone at first.

---

## 2. How SQL Actually Executes Your Query

This is rarely taught but **explains 90% of confusing SQL errors** (like "why can't I use a column alias in WHERE?").

You *write* SQL in this order:
```sql
SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT ...
```

But the database *executes* it in a completely different logical order:

```
1. FROM       — figure out which table(s) we're reading
2. WHERE      — filter individual rows
3. GROUP BY   — bucket remaining rows into groups
4. HAVING     — filter entire groups
5. SELECT     — compute the actual output columns/aliases
6. ORDER BY   — sort the result
7. LIMIT      — cut down to N rows
```

**Why this matters practically:**
- You **can't** use a `SELECT` alias inside `WHERE` (WHERE runs before SELECT computes it) — but you **can** use it in `ORDER BY` (which runs after).
  ```sql
  -- ❌ Fails: alias not available yet
  SELECT salary * 12 AS annual_salary FROM employees WHERE annual_salary > 600000;

  -- ✅ Works: repeat the expression, or wrap in a subquery/CTE
  SELECT salary * 12 AS annual_salary FROM employees WHERE salary * 12 > 600000;

  -- ✅ Also works fine — ORDER BY runs after SELECT
  SELECT salary * 12 AS annual_salary FROM employees ORDER BY annual_salary;
  ```
- This is also *why* `WHERE` can't filter on aggregate functions (`WHERE COUNT(*) > 5` fails) — aggregates aren't computed until `GROUP BY`/`SELECT` runs, which is *after* `WHERE`. That's exactly why `HAVING` exists (see [[#5. GROUP BY and HAVING — Why Two Filtering Clauses Exist]]).

> 💡 **Interview angle:** "Explain the logical order of execution of a SQL query" is a genuinely common question that separates people who memorized syntax from people who understand SQL.

---

## 3. Filtering Deep Dive — WHERE, NULL, Logical Operators

```sql
-- Comparison operators
SELECT * FROM employees WHERE salary > 60000;
SELECT * FROM employees WHERE salary >= 60000 AND salary <= 90000;
SELECT * FROM employees WHERE department_id != 3;   -- or <>

-- Logical combination
SELECT * FROM employees WHERE department_id = 1 AND salary > 70000;
SELECT * FROM employees WHERE department_id = 1 OR department_id = 2;

-- Range shorthand
SELECT * FROM employees WHERE salary BETWEEN 50000 AND 80000; -- inclusive both ends

-- Set membership shorthand
SELECT * FROM employees WHERE department_id IN (1, 2);
-- equivalent to: WHERE department_id = 1 OR department_id = 2, but cleaner for many values

-- Pattern matching
SELECT * FROM employees WHERE first_name LIKE 'A%';   -- starts with A
SELECT * FROM employees WHERE first_name LIKE '%a';   -- ends with a
SELECT * FROM employees WHERE first_name LIKE '_i%';  -- 2nd letter is 'i' (_ = exactly one char)
-- % = zero or more of any character, _ = exactly one character
```

### NULL handling — the #1 source of beginner bugs
`NULL` means "unknown/absent" — it is **not** equal to anything, not even itself.
```sql
-- ❌ WRONG — this returns ZERO rows even though Aditya's email IS null
SELECT * FROM employees WHERE email = NULL;

-- ✅ CORRECT
SELECT * FROM employees WHERE email IS NULL;
SELECT * FROM employees WHERE email IS NOT NULL;
```
**Why:** `NULL = NULL` evaluates to `NULL` (not `TRUE`), and `WHERE` only keeps rows where the condition is `TRUE` — so `= NULL` silently matches nothing. This is a classic interview gotcha.

`COALESCE` gives you a fallback value when something is NULL:
```sql
SELECT first_name, COALESCE(email, 'no-email-provided') AS email FROM employees;
SELECT first_name, COALESCE(salary, 0) AS salary FROM employees; -- useful before doing math
```

---

## 4. Aggregate Functions Explained One by One

Aggregate functions collapse **many rows into one value**. Here's each one, why you'd use it, and what it does with NULLs.

```sql
SELECT COUNT(*) FROM employees;
-- Counts ALL rows, including ones with NULL columns. Use when you just want row count.

SELECT COUNT(email) FROM employees;
-- Counts only rows where email IS NOT NULL. Aditya (NULL email) is excluded.
-- Use this to answer "how many employees actually have an email on file?"

SELECT COUNT(DISTINCT department_id) FROM employees;
-- Counts unique, non-null values. Answers "how many different departments have employees?"

SELECT SUM(salary) FROM employees;
-- Adds up all non-null salaries. NULLs are simply skipped (not treated as 0).

SELECT AVG(salary) FROM employees;
-- Average of non-null salaries. IMPORTANT: NULLs are excluded from both the sum AND the count
-- — so AVG is NOT the same as SUM(salary)/COUNT(*) if any salary is NULL.
SELECT SUM(salary) / COUNT(*) AS wrong_avg, AVG(salary) AS correct_avg FROM employees;
-- Run this and compare — you'll see they differ because of Aditya's NULL salary.

SELECT MAX(salary), MIN(salary) FROM employees;
-- Highest / lowest non-null value. Works on dates and strings too (alphabetical/chronological).

SELECT MAX(hire_date) FROM employees; -- most recent hire
SELECT MIN(hire_date) FROM employees; -- earliest hire
```

> 💡 **Interview angle:** "Does COUNT(*) count NULL rows?" — yes, `COUNT(*)` counts rows regardless of NULLs; `COUNT(column)` only counts non-null values in that column. This distinction gets asked a lot.

---

## 5. GROUP BY and HAVING — Why Two Filtering Clauses Exist

`GROUP BY` buckets rows sharing a value, then aggregate functions run **per bucket**, not across the whole table.

```sql
-- Total salary cost and headcount per department
SELECT department_id, COUNT(*) AS headcount, SUM(salary) AS total_payroll, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;
```
**What's happening step by step:**
1. All employee rows get grouped by `department_id` → dept 1 has 3 rows, dept 2 has 3 rows, etc.
2. `COUNT(*)`, `SUM()`, `AVG()` are computed **within each group**, not across the whole table.
3. One output row per unique `department_id`.

**Rule:** every column in `SELECT` that is *not* wrapped in an aggregate function **must** appear in `GROUP BY` — otherwise SQL doesn't know which row's value to show for that column within the group (MySQL is lenient about this by default; Postgres enforces it strictly and will error).

### Why HAVING and not WHERE?
```sql
-- ❌ This FAILS — you cannot use an aggregate function in WHERE
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
WHERE AVG(salary) > 60000
GROUP BY department_id;

-- ✅ This WORKS
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 60000;
```
**Why:** per the execution order in [[#2. How SQL Actually Executes Your Query]], `WHERE` runs *before* grouping happens — so at that point, there's no "average of the group" to compare against yet, because groups don't exist yet. `HAVING` runs *after* `GROUP BY`, once aggregates are computed, so it can filter on them.

**You can combine both** — `WHERE` to cheaply cut rows early (fast, uses indexes), `HAVING` to filter the resulting groups:
```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
WHERE hire_date > '2019-01-01'   -- filter rows first (cheap)
GROUP BY department_id
HAVING AVG(salary) > 60000;      -- then filter groups (only after aggregation)
```

---

## 6. Subqueries — Every Type Explained

A subquery is a `SELECT` nested inside another query. Four flavors, each with a different purpose.

### a) Scalar subquery — returns exactly ONE value
Used anywhere a single value is expected (comparisons, SELECT list).
```sql
-- Find employees earning above the company-wide average
SELECT first_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
**Why use it instead of hardcoding a number:** the threshold updates automatically as data changes — no magic numbers in your code.

### b) Multi-row subquery — returns a LIST of values
Used with `IN`, `ANY`, `ALL`, `NOT IN`.
```sql
-- Employees who work in departments that have made at least one order over 100000
SELECT first_name FROM employees
WHERE department_id IN (
    SELECT department_id FROM employees e
    JOIN orders o ON o.employee_id = e.id
    WHERE o.amount > 100000
);

-- ANY: true if the condition holds for at least one row in the subquery
SELECT first_name, salary FROM employees
WHERE salary > ANY (SELECT salary FROM employees WHERE department_id = 3);
-- "earns more than AT LEAST ONE person in dept 3" (i.e., more than the minimum there)

-- ALL: true if the condition holds for every row in the subquery
SELECT first_name, salary FROM employees
WHERE salary > ALL (SELECT salary FROM employees WHERE department_id = 3);
-- "earns more than EVERY person in dept 3" (i.e., more than the maximum there)
```
⚠️ **NOT IN + NULL trap:** if the subquery can return a `NULL`, `NOT IN` silently returns **zero rows** for the entire query (because `x <> NULL` is unknown, not true). Always use `NOT EXISTS` instead when NULLs might be present:
```sql
-- ❌ Risky if department_id can be NULL anywhere in the subquery result
SELECT first_name FROM employees WHERE department_id NOT IN (SELECT department_id FROM departments);

-- ✅ Safe
SELECT e.first_name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM departments d WHERE d.id = e.department_id);
```

### c) Correlated subquery — references the OUTER query, runs once per outer row
```sql
-- Employees earning more than their OWN department's average (not the company average)
SELECT e.first_name, e.salary, e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id   -- <- references outer query's "e"
);
```
**Why it's called "correlated":** the inner query can't run independently — it needs `e.department_id` from the outer row currently being checked. Conceptually, the DB re-runs the inner query once per outer row (though real optimizers are smarter than literally doing this).

**EXISTS** — a correlated subquery used purely to check "does at least one matching row exist?" (faster than `IN` for this purpose in many engines, and NULL-safe):
```sql
-- Employees who have placed at least one order
SELECT e.first_name FROM employees e
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.id);

-- Employees who have NEVER placed an order
SELECT e.first_name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.employee_id = e.id);
```
`SELECT 1` is a convention — `EXISTS` only cares whether *any row* comes back, not what's in it, so we select a cheap constant instead of real columns.

### d) Derived table — a subquery used in FROM (acts like a temporary table)
```sql
SELECT dept_stats.department_id, dept_stats.avg_salary
FROM (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) AS dept_stats
WHERE dept_stats.avg_salary > 60000;
```
This is functionally identical to using a CTE (next section) — CTEs are just a more readable way to write the same thing.

> 💡 **Interview angle:** be ready to explain the difference between a correlated and non-correlated subquery, and why `NOT EXISTS` is often preferred over `NOT IN`.

---

## 7. Common Table Expressions (CTEs)

A CTE is a **named, temporary result set** defined with `WITH`, usable like a table for the rest of that single query. It's syntactic sugar over a derived table — but far more readable, especially when chaining multiple steps.

```sql
WITH dept_avg AS (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
)
SELECT e.first_name, e.salary, d.avg_salary
FROM employees e
JOIN dept_avg d ON e.department_id = d.department_id
WHERE e.salary > d.avg_salary;
```
**Why prefer a CTE over a nested subquery:** once queries get 2-3 levels of nested subqueries deep, they become unreadable. A CTE lets you name each logical step top-to-bottom, like defining variables before using them.

### Chaining multiple CTEs
```sql
WITH dept_totals AS (
    SELECT department_id, SUM(salary) AS total_payroll
    FROM employees
    GROUP BY department_id
),
company_total AS (
    SELECT SUM(total_payroll) AS grand_total FROM dept_totals
)
SELECT dt.department_id, dt.total_payroll,
       ROUND(dt.total_payroll / ct.grand_total * 100, 2) AS pct_of_total
FROM dept_totals dt, company_total ct;
```

### Recursive CTE — for hierarchical data (org charts, category trees, folder structures)
```sql
WITH RECURSIVE org_chart AS (
    -- Anchor: top-level employees (no manager)
    SELECT id, first_name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: find employees whose manager_id matches someone already in org_chart
    SELECT e.id, e.first_name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart ORDER BY level, first_name;
```
**How it works, conceptually:**
1. The **anchor** query runs once, producing the starting rows (level 1 — people with no manager).
2. The **recursive** query then runs repeatedly, each time joining against the *previous round's* results, adding one more level each pass.
3. It stops automatically when a pass produces zero new rows (no more employees left to find).

> 💡 **Interview angle:** recursive CTEs are a strong signal of SQL maturity — practice writing one for an org chart or a category-tree ("find all subcategories of Electronics") since it comes up in both interviews and real e-commerce/CMS schemas.

---

## 8. Window Functions — The Deep Dive

**The core idea:** unlike `GROUP BY` (which collapses rows into one row per group), a window function computes an aggregate/ranking **without collapsing rows** — every original row stays, with an extra calculated column added alongside it.

```sql
-- Compare: GROUP BY collapses...
SELECT department_id, AVG(salary) FROM employees GROUP BY department_id;
-- Returns 4 rows (one per department) — you LOSE the individual employee rows

-- ...while a window function keeps every row AND adds the group's average next to it
SELECT first_name, department_id, salary,
       AVG(salary) OVER (PARTITION BY department_id) AS dept_avg
FROM employees;
-- Returns 9 rows (one per employee) — each employee also sees their department's average
```

### Anatomy of `OVER (...)`
```sql
FUNCTION() OVER (
    PARTITION BY column   -- optional: restart the calculation for each group (like GROUP BY, but non-collapsing)
    ORDER BY column        -- optional: defines the order rows are processed in (needed for ranking/running totals)
    ROWS BETWEEN ...       -- optional: defines exactly which rows are included in the "window" (frame)
)
```

### Ranking functions
```sql
SELECT first_name, department_id, salary,
    ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS row_num,
    RANK()       OVER (PARTITION BY department_id ORDER BY salary DESC) AS rank_val,
    DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dense_rank_val
FROM employees;
```
| Function | Behavior on ties | Example (salaries: 90k, 90k, 80k) |
|---|---|---|
| `ROW_NUMBER()` | Always unique, arbitrary tiebreak | 1, 2, 3 |
| `RANK()` | Ties share rank, **skips** the next number | 1, 1, 3 |
| `DENSE_RANK()` | Ties share rank, **no skip** | 1, 1, 2 |

**When to use which:** `ROW_NUMBER()` for "give me exactly the top N rows, ties broken arbitrarily" (e.g., pagination); `RANK()`/`DENSE_RANK()` when ties genuinely matter (e.g., "1st, 1st, 3rd place" in a leaderboard vs "1st, 1st, 2nd place").

### Getting the "top N per group" (extremely common real task and interview question)
```sql
WITH ranked AS (
    SELECT first_name, department_id, salary,
           RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk <= 2;  -- top 2 earners per department
```
> ⚠️ You **cannot** put a window function directly in `WHERE` (window functions run *after* WHERE in execution order — same reasoning as aggregates and HAVING). That's exactly why we wrap it in a CTE/subquery first, then filter the outer query.

### LAG and LEAD — look at a previous/next row without a self-join
```sql
-- Compare each order to the customer's previous order
SELECT customer, order_date, amount,
       LAG(amount) OVER (PARTITION BY customer ORDER BY order_date) AS previous_order_amount,
       amount - LAG(amount) OVER (PARTITION BY customer ORDER BY order_date) AS change_from_last
FROM orders;

-- LEAD looks forward instead of backward
SELECT customer, order_date, amount,
       LEAD(order_date) OVER (PARTITION BY customer ORDER BY order_date) AS next_order_date
FROM orders;
```
**Why this matters:** before window functions existed, "compare this row to the previous row" required a painful self-join. `LAG`/`LEAD` do it in one line.

### Running totals & moving calculations
```sql
-- Running total of sales, ordered by date
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

-- Running total PER employee
SELECT employee_id, order_date, amount,
       SUM(amount) OVER (PARTITION BY employee_id ORDER BY order_date) AS emp_running_total
FROM orders;

-- 3-row moving average (explicit frame)
SELECT order_date, amount,
       AVG(amount) OVER (ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg_3
FROM orders;
```

### FIRST_VALUE / LAST_VALUE
```sql
SELECT employee_id, order_date, amount,
       FIRST_VALUE(amount) OVER (PARTITION BY employee_id ORDER BY order_date) AS first_order_amount
FROM orders;
```
Returns each employee's very first order amount, repeated alongside every one of their rows — useful for "compare current value to the baseline."

> 💡 **Interview angle:** window functions are one of the clearest signals of intermediate→senior SQL skill. Practice: "2nd highest salary per department," "running total of daily revenue," and "difference between this month's and last month's sales" until you can write them without looking anything up.

---

## 9. String, Date, Numeric & Conditional Functions

### String functions
```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;
SELECT UPPER(first_name), LOWER(last_name) FROM employees;
SELECT LENGTH(first_name) FROM employees;              -- character count
SELECT SUBSTRING(email, 1, 5) FROM employees;           -- first 5 characters
SELECT TRIM('  hello  ');                                -- removes leading/trailing spaces
SELECT REPLACE(email, '@co.com', '@newdomain.com') FROM employees;
```

### Date functions
```sql
SELECT NOW();                                   -- current date + time
SELECT CURDATE();                                -- current date only (MySQL); CURRENT_DATE in Postgres
SELECT DATEDIFF(CURDATE(), hire_date) AS days_employed FROM employees;  -- MySQL syntax
SELECT YEAR(hire_date), MONTH(hire_date) FROM employees;
SELECT DATE_ADD(hire_date, INTERVAL 1 YEAR) AS first_anniversary FROM employees; -- MySQL
-- Postgres equivalent: hire_date + INTERVAL '1 year'
```

### Numeric functions
```sql
SELECT ROUND(salary / 12, 2) AS monthly_salary FROM employees;  -- round to 2 decimals
SELECT CEIL(47.2), FLOOR(47.8);   -- round up / round down
SELECT ABS(-500);                  -- absolute value
SELECT MOD(10, 3);                 -- remainder (also: 10 % 3)
```

### Conditional expressions
```sql
-- CASE: SQL's if/else
SELECT first_name, salary,
    CASE
        WHEN salary >= 80000 THEN 'Senior'
        WHEN salary >= 60000 THEN 'Mid'
        WHEN salary IS NULL THEN 'Unknown'
        ELSE 'Junior'
    END AS level
FROM employees;

-- COALESCE: first non-null value from a list — great for fallback defaults
SELECT first_name, COALESCE(email, 'N/A') AS email FROM employees;

-- NULLIF: returns NULL if two values are equal (useful to avoid divide-by-zero)
SELECT amount / NULLIF(order_count, 0) AS avg_per_order FROM some_summary_table;
-- if order_count is 0, NULLIF turns it into NULL, so the division returns NULL instead of erroring
```

---

## 10. SQL Injection — How It Works & How to Prevent It

**What it is:** SQL injection happens when user input is inserted directly into a SQL string, letting an attacker "break out" of the intended query and inject their own SQL logic.

### The vulnerable pattern
```js
// A login check — DO NOT DO THIS
const email = req.body.email;       // e.g. attacker sends: ' OR '1'='1
const password = req.body.password;
const query = `SELECT * FROM users WHERE email = '${email}' AND password = '${password}'`;
db.query(query);
```
If the attacker submits `email = ' OR '1'='1' --`, the final query becomes:
```sql
SELECT * FROM users WHERE email = '' OR '1'='1' --' AND password = '...'
```
- `'1'='1'` is always true → the `WHERE` clause matches **every row**
- `--` comments out the rest of the query (the password check), so it's never even evaluated
- Result: the attacker logs in as the first user in the table — often an admin — **without knowing any password**.

More destructive example (never run this against a real DB):
```sql
SELECT * FROM users WHERE id = '1'; DROP TABLE users; --'
```
Some drivers block multi-statement injection like this by default, but the underlying flaw (unescaped user input in a query string) is the same root cause behind both examples.

### The fix: parameterized queries / prepared statements
```js
// SAFE — the driver treats user input as DATA, never as executable SQL
const query = 'SELECT * FROM users WHERE email = ? AND password = ?'; // MySQL-style placeholder
db.query(query, [email, password]);

// Postgres-style (node-postgres)
const query = 'SELECT * FROM users WHERE email = $1 AND password = $2';
db.query(query, [email, password]);
```
**Why this actually works (not just "best practice" folklore):** the query structure is sent to the database *first* and compiled/parsed, and only *then* are your values substituted in as pure data — never as part of the SQL grammar. Even if someone submits `' OR '1'='1`, it's inserted as a literal string value to compare against, not as SQL syntax, so it can't alter the query's logic.

### Other injection defenses (defense in depth)
- **ORMs** (Prisma, Sequelize, TypeORM, SQLAlchemy) parameterize queries for you automatically for standard methods — but raw/`.raw()` query escapes can reopen the hole if you concatenate user input into them.
- **Least privilege:** your app's DB user shouldn't have `DROP`/`ALTER` rights if it only ever needs `SELECT`/`INSERT`/`UPDATE`.
- **Input validation** is a secondary layer, not a substitute for parameterized queries (attackers can bypass client-side validation trivially).
- **Never trust "it's just an internal tool"** — injection bugs in admin panels are a very common real-world breach vector.

> 💡 **Interview angle:** you should be able to (1) write a vulnerable query, (2) explain exactly why the injected input changes the query's logic, and (3) show the parameterized fix — from memory, on a whiteboard.

---

## 11. The N+1 Query Problem — Explained in Full

**The problem, step by step:** say you want each employee along with their orders.

```js
// Query 1: get all employees
const employees = await db.query('SELECT * FROM employees');  // 1 query

// Then loop and fetch orders PER employee
for (const emp of employees) {
  emp.orders = await db.query('SELECT * FROM orders WHERE employee_id = ?', [emp.id]); // N queries
}
```
If there are 9 employees, that's **1 query + 9 queries = 10 total** ("N+1"). With 10,000 employees, that's 10,001 round-trips to the database — each with its own network latency — even though the actual data needed could be fetched in one or two efficient queries. This is one of the most common real-world performance bugs in web apps, especially with ORMs used carelessly.

### Fix 1 — a single JOIN
```sql
SELECT e.first_name, e.id AS emp_id, o.customer, o.amount, o.order_date
FROM employees e
LEFT JOIN orders o ON o.employee_id = e.id
ORDER BY e.id;
```
One query, no loop. Trade-off: employee data (name, etc.) is repeated once per order row — you reassemble it into a nested structure in your application code.

### Fix 2 — batch fetch with `IN`
```js
const employees = await db.query('SELECT * FROM employees');
const ids = employees.map(e => e.id);

const orders = await db.query('SELECT * FROM orders WHERE employee_id IN (?)', [ids]); // 1 query for ALL orders

// group orders by employee_id in application code (fast, in-memory)
const ordersByEmp = {};
for (const o of orders) {
  (ordersByEmp[o.employee_id] ??= []).push(o);
}
employees.forEach(e => e.orders = ordersByEmp[e.id] || []);
```
Now it's **2 queries total**, regardless of how many employees there are.

### How ORMs solve this — "eager loading"
```js
// Prisma
const employees = await prisma.employee.findMany({ include: { orders: true } });

// Sequelize
const employees = await Employee.findAll({ include: Order });

// Django ORM (Python)
employees = Employee.objects.prefetch_related('orders')

// SQLAlchemy
employees = session.query(Employee).options(joinedload(Employee.orders)).all()
```
Each of these tells the ORM "fetch the related data up front in one/two efficient queries," instead of lazily firing a query every time `.orders` is accessed inside a loop (which is exactly how the N+1 bug sneaks into ORM-based codebases — it *looks* like simple, innocent code).

### How to detect it in practice
- Turn on query logging in dev (`db.on('query', ...)`, Prisma's `log: ['query']`, Django Debug Toolbar, Rails' `bullet` gem) and watch for a suspiciously large, repeating number of near-identical queries.
- Most APM tools (New Relic, Datadog) flag N+1 patterns automatically in production traces.

> 💡 **Interview angle:** N+1 is one of the most commonly asked *practical* backend interview questions — "here's some ORM code, what's wrong with it, how do you fix it?" Be ready to point at the loop and explain both the JOIN and the batch-`IN` fix.

---

## 12. Interview Q&A — SQL-Specific

**Q: What's the logical order of execution of a SQL query?**
A: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`. (See [[#2. How SQL Actually Executes Your Query]] for why this explains several "weird" SQL rules.)

**Q: Difference between `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`?**
A: `ROW_NUMBER()` gives every row a unique sequential number regardless of ties. `RANK()` gives tied rows the same rank but skips the next number(s). `DENSE_RANK()` gives tied rows the same rank with no gap.

**Q: Difference between `WHERE` and `HAVING`?**
A: `WHERE` filters individual rows before grouping; `HAVING` filters groups after aggregation — needed because aggregate values don't exist yet when `WHERE` runs.

**Q: Why does `WHERE column = NULL` never match anything?**
A: `NULL` represents "unknown," so any comparison to it (including `=`) evaluates to `NULL`/unknown, not `TRUE`. Use `IS NULL` instead.

**Q: What's a correlated subquery, and how is it different from a regular subquery?**
A: A correlated subquery references a column from the outer query, so it conceptually runs once per outer row, whereas a normal (non-correlated) subquery can run independently, once, on its own.

**Q: Why prefer `NOT EXISTS` over `NOT IN`?**
A: `NOT IN` returns zero rows for the whole query if the subquery's result set contains even one `NULL` — a subtle, dangerous bug. `NOT EXISTS` doesn't have this problem.

**Q: What is a window function, and how is it different from GROUP BY?**
A: A window function computes an aggregate/ranking value per row *without collapsing rows* — every original row is preserved, with the computed value attached alongside it. `GROUP BY` collapses multiple rows into one summary row per group.

**Q: How do you find the Nth highest value without LIMIT/OFFSET?**
A:
```sql
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 2; -- 2nd highest, ties handled correctly via DENSE_RANK
```

**Q: What's the N+1 query problem and how do you avoid it?**
A: See [[#11. The N+1 Query Problem — Explained in Full]] — in short: a loop firing one query per row instead of a single JOIN or batched `IN` query. Fixed via joins, batch fetching, or ORM eager-loading.

**Q: How do you prevent SQL injection?**
A: Always use parameterized queries / prepared statements so user input is passed as data, never concatenated into the SQL string itself — see [[#10. SQL Injection — How It Works & How to Prevent It]].

**Q: What does a recursive CTE do and when would you use one?**
A: It repeatedly joins its own result against itself to walk a hierarchy (org charts, category trees, folder structures) until no new rows are produced. An "anchor" query defines the starting point; the recursive part builds outward from it level by level.

---

## 13. Practice Drills

Run these against the seed dataset from [[#1. Seed Dataset — Set This Up First]]. Try writing each yourself before checking any reference — this is where retention actually happens.

1. List every employee along with their department's *name* (not just the ID) — requires a JOIN.
2. Find the average salary **per department**, but only show departments with more than 2 employees.
3. Find employees who earn more than their own department's average salary (correlated subquery).
4. Find employees who have never placed an order (`NOT EXISTS`).
5. Rank employees by salary within their department using `DENSE_RANK()`.
6. Find each employee's most recent order date using a window function (`MAX() OVER` or `FIRST_VALUE`).
7. Write a query showing the running total of order `amount`, ordered by `order_date`, for the whole company.
8. Find the 2nd highest salary company-wide, without using `LIMIT`.
9. Write a recursive CTE that lists every employee under Aarav Mehta (directly or indirectly) — his full reporting chain.
10. Identify and fix an N+1 pattern: write pseudo-code (any language) that fetches all employees, then loops to fetch each one's orders — then rewrite it as a single JOIN query.

---
*Pairs with your DBMS & SQL Complete Guide — that one covers database theory, types, and scaling; this one goes deep on SQL syntax and reasoning itself.*
