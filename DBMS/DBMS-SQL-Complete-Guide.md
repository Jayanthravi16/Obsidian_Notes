---
title: "DBMS & SQL — Complete Guide"
tags: [dbms, sql, databases, interview-prep, web-development]
created: 2026-09-23
---

# 🗄️ DBMS & SQL — The Complete Guide

> A single reference covering database theory, SQL from zero to advanced, a mini-project, and both **interview** and **web-development** angles. Structured for Obsidian — use the headers as your outline/graph view.

## 📑 Table of Contents
1. [[#1. What is a DBMS]]
2. [[#2. Types of Databases]]
3. [[#3. ACID vs BASE Properties]]
4. [[#4. CAP Theorem]]
5. [[#5. Choosing the Right Database]]
6. [[#6. Scaling Databases]]
7. [[#7. SQL Fundamentals]]
8. [[#8. SQL Commands with Examples]]
9. [[#9. Joins Deep Dive]]
10. [[#10. Advanced SQL]]
11. [[#11. Normalization & Schema Design]]
12. [[#12. Indexes & Performance]]
13. [[#13. Transactions & Concurrency]]
14. [[#14. Mini Project — Library Management System]]
15. [[#15. Interview Question Bank]]
16. [[#16. Web Development Perspective]]
17. [[#17. Cheat Sheet]]

---

## 1. What is a DBMS

A **DBMS (Database Management System)** is software that lets you create, read, update, and delete (CRUD) data, while handling:
- **Data integrity** — enforcing rules (constraints) so data stays valid
- **Concurrency control** — multiple users/apps reading/writing safely at once
- **Security** — access control, authentication
- **Recovery** — surviving crashes without losing committed data
- **Query optimization** — turning your SQL into an efficient execution plan

**RDBMS** (Relational DBMS) = DBMS + the **relational model** (data in tables/rows/columns, related via keys). Examples: PostgreSQL, MySQL, SQL Server, Oracle, SQLite.

> 💡 **Interview angle:** "DBMS vs RDBMS" is a classic question. Answer: DBMS is the general concept (even flat files/hierarchical systems count); RDBMS specifically stores data in tables with relationships enforced via keys and supports SQL + normalization.

---

## 2. Types of Databases

### 2.1 Relational (SQL) Databases
Data in tables with fixed schema, related via foreign keys.
- **Examples:** PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, SQLite
- **Best for:** structured data, complex relationships, strong consistency needs (banking, ERP, e-commerce orders)
- **Drawbacks:** rigid schema (migrations needed for changes), harder to horizontally scale writes, can struggle with massive unstructured data

### 2.2 NoSQL Databases
Umbrella term for non-relational stores. Four major sub-types:

#### a) Document Stores
Store JSON/BSON-like documents. Schema-flexible.
- **Examples:** MongoDB, CouchDB, Firestore
- **Best for:** content management, catalogs, rapidly evolving schemas, nested/hierarchical data
- **Drawbacks:** weaker multi-document transactions (improving in modern versions), data duplication, harder complex joins

#### b) Key-Value Stores
Simplest model: key → value blob. Extremely fast.
- **Examples:** Redis, DynamoDB (also has doc features), Memcached
- **Best for:** caching, session storage, real-time leaderboards, rate limiting
- **Drawbacks:** no query flexibility beyond the key, not for complex relationships

#### c) Column-Family / Wide-Column Stores
Data stored by column families, optimized for huge write throughput and sparse data.
- **Examples:** Cassandra, HBase, ScyllaDB
- **Best for:** time-series data, IoT sensor data, write-heavy analytics at massive scale
- **Drawbacks:** eventual consistency by default, no joins, query patterns must be designed upfront (query-first modeling)

#### d) Graph Databases
Nodes + edges, optimized for traversing relationships.
- **Examples:** Neo4j, Amazon Neptune, ArangoDB
- **Best for:** social networks, recommendation engines, fraud detection, knowledge graphs
- **Drawbacks:** not ideal for simple tabular reporting, steeper learning curve (Cypher/Gremlin query languages)

### 2.3 Other Specialized Types
| Type | Example | Use Case |
|---|---|---|
| Time-Series DB | InfluxDB, TimescaleDB | Metrics, monitoring, IoT |
| Search Engine | Elasticsearch, OpenSearch | Full-text search, log analytics |
| Vector DB | Pinecone, Weaviate, pgvector | AI embeddings / semantic search |
| In-memory DB | Redis, Memcached | Sub-millisecond caching |
| NewSQL | CockroachDB, TiDB, Google Spanner | SQL semantics + horizontal scale |

### 2.4 Quick Comparison Table

| Feature | Relational (SQL) | Document (MongoDB) | Key-Value (Redis) | Wide-Column (Cassandra) | Graph (Neo4j) |
|---|---|---|---|---|---|
| Schema | Fixed/strict | Flexible | None | Flexible per row | Flexible |
| Consistency | Strong (ACID) | Tunable | Strong (single ops) | Eventual (tunable) | Strong (usually) |
| Scaling | Mostly vertical, hard to shard | Horizontal (sharding built-in) | Horizontal, very easy | Horizontal, excellent | Harder to scale horizontally |
| Query power | Very high (joins, aggregations) | Medium | Very low | Low-medium | Very high for relationships |
| Best for | Transactions, structured data | Flexible content, catalogs | Caching, sessions | Massive write throughput | Relationship-heavy data |

---

## 3. ACID vs BASE Properties

### 3.1 ACID (traditional RDBMS guarantee)
| Property | Meaning |
|---|---|
| **A**tomicity | A transaction is all-or-nothing. If one part fails, everything rolls back. |
| **C**onsistency | A transaction takes the DB from one valid state to another — all constraints/rules hold. |
| **I**solation | Concurrent transactions don't interfere with each other (as if run sequentially). |
| **D**urability | Once committed, data survives crashes (written to disk/WAL). |

**Why it matters:** Banking — transferring money must be atomic (debit + credit both happen or neither does) and durable (a crash right after commit must not lose the transfer).

### 3.2 BASE (typical NoSQL guarantee)
| Property | Meaning |
|---|---|
| **B**asically **A**vailable | System guarantees availability (responds to every request) |
| **S**oft state | State may change over time even without input (due to eventual consistency) |
| **E**ventual consistency | Given enough time without new updates, all replicas converge to the same value |

**Why it matters:** A social media "like count" doesn't need to be instantly perfectly consistent across every server — eventual consistency is an acceptable trade-off for massive availability and speed.

### 3.3 ACID vs BASE — Side by Side

| Aspect | ACID | BASE |
|---|---|---|
| Priority | Consistency & correctness | Availability & speed |
| Typical systems | PostgreSQL, MySQL, Oracle | Cassandra, DynamoDB, MongoDB (default) |
| Consistency timing | Immediate | Eventual |
| Use case fit | Financial transactions, inventory | Social feeds, analytics, caching |

> 💡 **Interview angle:** Be ready to explain this with a concrete example: "Would you use ACID or BASE for a bank ledger? For a Twitter like-counter?" — Bank ledger = ACID (money can't be 'eventually correct'). Like counter = BASE is fine.

---

## 4. CAP Theorem

In a **distributed** system, you can only fully guarantee **2 of 3**:
- **C**onsistency — every read gets the latest write
- **A**vailability — every request gets a (non-error) response
- **P**artition Tolerance — system keeps working despite network failures between nodes

Since network partitions *will* happen in real distributed systems, the real-world choice is between **CP** (consistency over availability during a partition) and **AP** (availability over consistency during a partition).

| System | Typical Choice |
|---|---|
| PostgreSQL (single node) | CA (not partition-tolerant by nature — it's not distributed by default) |
| MongoDB | CP-leaning (configurable) |
| Cassandra | AP-leaning (tunable consistency) |
| DynamoDB | AP by default, tunable |
| Google Spanner / CockroachDB | CP with very high availability (NewSQL) |

> 💡 CAP is about behavior **during a network partition** — not a permanent trade-off. Most modern databases let you tune this per-operation.

---

## 5. Choosing the Right Database

| Scenario | Recommended Type | Why |
|---|---|---|
| E-commerce orders, payments | Relational (Postgres/MySQL) | Need ACID transactions, relationships (orders↔users↔products) |
| Product catalog with varying attributes | Document (MongoDB) | Schema flexibility per product type |
| Session storage / caching | Key-Value (Redis) | Sub-ms latency, simple TTL expiry |
| IoT sensor / metrics ingestion | Time-Series / Wide-Column (InfluxDB/Cassandra) | Massive write throughput, time-ordered |
| Social network "friends of friends" | Graph (Neo4j) | Relationship traversal is the core query pattern |
| Full-text search on articles | Search engine (Elasticsearch) | Inverted index, relevance ranking |
| Real-time analytics dashboard | Column-store / OLAP (ClickHouse, BigQuery) | Fast aggregate scans over huge datasets |
| AI semantic search / RAG | Vector DB (pgvector, Pinecone) | Nearest-neighbor embedding search |
| Startup MVP, general CRUD app | Relational (Postgres) | Predictable, well-understood, "good enough" scale for 95% of apps, flexible via JSONB columns too |

**Rule of thumb:** Start relational unless you have a *specific* reason not to (proven scale need, clearly document-shaped data, etc.). Postgres with JSONB columns often gives you "best of both worlds" for a long time.

---

## 6. Scaling Databases

### 6.1 Vertical Scaling ("scale up")
Add more CPU/RAM/disk to a single server.
- ✅ Simple, no application changes
- ❌ Has a hardware ceiling, single point of failure, downtime for upgrades, expensive at the high end

### 6.2 Horizontal Scaling ("scale out")
Add more servers, distribute data/load across them.
- ✅ Near-limitless scale, better fault tolerance
- ❌ Complex — needs sharding logic, distributed transactions become hard, eventual consistency trade-offs

### 6.3 Key Scaling Techniques

**Replication** — copy data across multiple servers.
- *Master-Replica (Primary-Secondary):* writes go to primary, reads can be distributed to replicas → scales **read** throughput
- *Multi-Master:* multiple nodes accept writes → higher availability but conflict resolution needed

**Sharding (Partitioning)** — split data across servers by a shard key (e.g., `user_id % N`, or geographic region).
- Scales **write** throughput and storage
- Hard part: cross-shard joins/transactions, choosing a good shard key (avoid "hot shards")

**Indexing** — speeds up reads without adding hardware (see [[#12. Indexes & Performance]])

**Caching layer** — put Redis/Memcached in front of the DB for hot reads, reducing DB load

**Connection pooling** — reuse DB connections (PgBouncer, etc.) instead of opening a new one per request — critical in web apps

**Read/Write splitting** — application routes SELECTs to replicas, writes to primary

**Denormalization** — intentionally duplicate data to avoid expensive joins at scale (common in NoSQL, sometimes in SQL too)

**Vertical partitioning** — split a wide table into smaller tables by column groups (e.g., separate rarely-used "profile bio" columns from frequently-queried "user auth" columns)

**CQRS (Command Query Responsibility Segregation)** — separate the write-model DB from read-optimized DB(s), often paired with event sourcing

### 6.4 Scaling Comparison
| Technique | Solves | Trade-off |
|---|---|---|
| Vertical scale | Everything, temporarily | Cost, hard ceiling |
| Read replicas | Read-heavy load | Replication lag (stale reads) |
| Sharding | Write-heavy load, storage limits | Complex queries across shards |
| Caching | Repeated read latency | Cache invalidation complexity |
| Indexing | Query speed | Slower writes, extra storage |

---

## 7. SQL Fundamentals

SQL (Structured Query Language) commands are grouped into sub-languages:

| Category | Full Form | Commands |
|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query Language | `SELECT` |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

> All examples below use standard SQL (PostgreSQL/MySQL-compatible syntax noted where they differ).

---

## 8. SQL Commands with Examples

### 8.1 Creating a Database & Table
```sql
CREATE DATABASE company_db;

USE company_db; -- MySQL. In Postgres, connect to the DB instead: \c company_db

CREATE TABLE employees (
    id            SERIAL PRIMARY KEY,          -- SERIAL is Postgres; MySQL: INT AUTO_INCREMENT
    first_name    VARCHAR(50) NOT NULL,
    last_name     VARCHAR(50) NOT NULL,
    email         VARCHAR(100) UNIQUE NOT NULL,
    salary        DECIMAL(10,2) DEFAULT 0,
    department_id INT,
    hire_date     DATE NOT NULL,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);
```

### 8.2 Constraints Reference
| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row, auto-implies `NOT NULL` + `UNIQUE` |
| `FOREIGN KEY` | Enforces a valid reference to another table's key |
| `NOT NULL` | Column must always have a value |
| `UNIQUE` | No duplicate values allowed |
| `DEFAULT` | Auto-fills a value if none given |
| `CHECK` | Custom validation rule, e.g. `CHECK (salary > 0)` |

### 8.3 INSERT
```sql
INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date)
VALUES ('Priya', 'Sharma', 'priya@company.com', 65000, 2, '2023-06-01');

-- Multiple rows at once
INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date)
VALUES
    ('Rahul', 'Verma', 'rahul@company.com', 58000, 1, '2022-11-15'),
    ('Ananya', 'Iyer', 'ananya@company.com', 72000, 2, '2021-03-20');
```

### 8.4 SELECT — the workhorse
```sql
SELECT * FROM employees;

SELECT first_name, last_name, salary FROM employees;

-- Filtering
SELECT * FROM employees WHERE salary > 60000;

-- Multiple conditions
SELECT * FROM employees
WHERE department_id = 2 AND salary > 60000;

-- Pattern matching
SELECT * FROM employees WHERE email LIKE '%@company.com';

-- Range
SELECT * FROM employees WHERE salary BETWEEN 50000 AND 70000;

-- Set membership
SELECT * FROM employees WHERE department_id IN (1, 2, 3);

-- Sorting
SELECT * FROM employees ORDER BY salary DESC;

-- Limiting results
SELECT * FROM employees ORDER BY salary DESC LIMIT 5;

-- Distinct values
SELECT DISTINCT department_id FROM employees;
```

### 8.5 UPDATE
```sql
UPDATE employees
SET salary = salary * 1.10
WHERE department_id = 2;
```
⚠️ **Always use a WHERE clause with UPDATE/DELETE**, or you'll affect every row.

### 8.6 DELETE
```sql
DELETE FROM employees WHERE id = 5;
```

### 8.7 ALTER TABLE
```sql
ALTER TABLE employees ADD COLUMN phone VARCHAR(15);
ALTER TABLE employees DROP COLUMN phone;
ALTER TABLE employees RENAME COLUMN first_name TO fname;
ALTER TABLE employees ALTER COLUMN salary SET DEFAULT 30000; -- Postgres
```

### 8.8 DROP vs TRUNCATE vs DELETE
| Command | Removes | Rolls back? | Resets auto-increment? | Speed |
|---|---|---|---|---|
| `DELETE FROM t WHERE ...` | Specific rows | Yes (in a transaction) | No | Slower (row-by-row logging) |
| `TRUNCATE TABLE t` | All rows | Usually no | Yes | Fast |
| `DROP TABLE t` | Entire table (structure + data) | No | N/A | Fast |

### 8.9 Aggregate Functions & GROUP BY
```sql
SELECT COUNT(*) FROM employees;
SELECT AVG(salary), MAX(salary), MIN(salary), SUM(salary) FROM employees;

-- Group by department
SELECT department_id, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;

-- Filter groups with HAVING (WHERE can't filter on aggregates)
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 60000;
```
> **WHERE vs HAVING:** `WHERE` filters rows *before* grouping; `HAVING` filters groups *after* aggregation.

---

## 9. Joins Deep Dive

Given `employees(department_id)` and `departments(id, name)`:

```sql
-- INNER JOIN — only matching rows in both tables
SELECT e.first_name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- LEFT JOIN — all employees, even if department is null/unmatched
SELECT e.first_name, d.name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- RIGHT JOIN — all departments, even if no employees
SELECT e.first_name, d.name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- FULL OUTER JOIN — everything from both sides (not supported directly in MySQL; emulate with UNION)
SELECT e.first_name, d.name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;

-- SELF JOIN — e.g., find employees who share a manager
SELECT a.first_name AS employee, b.first_name AS colleague
FROM employees a
JOIN employees b ON a.department_id = b.department_id AND a.id <> b.id;

-- CROSS JOIN — cartesian product (every row × every row) — use sparingly
SELECT e.first_name, d.name
FROM employees e
CROSS JOIN departments d;
```

**Visual summary:**
```
INNER JOIN   → ∩ (intersection only)
LEFT JOIN    → all of Left + matching Right
RIGHT JOIN   → all of Right + matching Left
FULL JOIN    → everything, matched where possible
```

> 💡 **Interview angle:** "What's the difference between INNER JOIN and LEFT JOIN?" is asked constantly. Also know: a `WHERE` clause on the right table after a `LEFT JOIN` can accidentally turn it into an `INNER JOIN` if not written carefully (filter in the `ON` clause instead when you want to keep unmatched left rows).

---

## 10. Advanced SQL

### 10.1 Subqueries
```sql
-- Subquery in WHERE
SELECT first_name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery in FROM (derived table)
SELECT dept_avg.department_id, dept_avg.avg_sal
FROM (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department_id
) AS dept_avg
WHERE dept_avg.avg_sal > 60000;

-- Correlated subquery (runs once per outer row)
SELECT e.first_name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary) FROM employees e2 WHERE e2.department_id = e.department_id
);
```

### 10.2 Common Table Expressions (CTEs) — more readable than nested subqueries
```sql
WITH dept_avg AS (
    SELECT department_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department_id
)
SELECT e.first_name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON e.department_id = d.department_id
WHERE e.salary > d.avg_sal;

-- Recursive CTE (e.g., organization hierarchy)
WITH RECURSIVE org_chart AS (
    SELECT id, first_name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.first_name, e.manager_id, oc.level + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart;
```

### 10.3 Window Functions — aggregate without collapsing rows
```sql
-- Rank employees by salary within each department
SELECT first_name, department_id, salary,
       RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_rank
FROM employees;

-- Running total
SELECT first_name, hire_date, salary,
       SUM(salary) OVER (ORDER BY hire_date) AS running_total
FROM employees;

-- ROW_NUMBER, LEAD, LAG
SELECT first_name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
       LAG(salary) OVER (ORDER BY hire_date) AS prev_employee_salary,
       LEAD(salary) OVER (ORDER BY hire_date) AS next_employee_salary
FROM employees;
```
> 💡 Window functions are a top differentiator between junior and mid/senior SQL skill — worth mastering `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`, and running aggregates.

### 10.4 CASE Expressions
```sql
SELECT first_name, salary,
    CASE
        WHEN salary >= 70000 THEN 'Senior'
        WHEN salary >= 50000 THEN 'Mid'
        ELSE 'Junior'
    END AS level
FROM employees;
```

### 10.5 Views
```sql
CREATE VIEW high_earners AS
SELECT first_name, last_name, salary
FROM employees
WHERE salary > 70000;

SELECT * FROM high_earners; -- query like a normal table
```

### 10.6 Stored Procedures & Triggers (concept + example — PostgreSQL syntax)
```sql
-- Stored procedure: reusable logic saved in the DB
CREATE OR REPLACE FUNCTION give_raise(emp_id INT, percent NUMERIC)
RETURNS VOID AS $$
BEGIN
    UPDATE employees SET salary = salary * (1 + percent/100) WHERE id = emp_id;
END;
$$ LANGUAGE plpgsql;

CALL give_raise(3, 10); -- or SELECT give_raise(3, 10); depending on DB

-- Trigger: auto-run logic on an event
CREATE OR REPLACE FUNCTION log_salary_change() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO salary_audit(employee_id, old_salary, new_salary, changed_at)
    VALUES (OLD.id, OLD.salary, NEW.salary, NOW());
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_salary_audit
AFTER UPDATE OF salary ON employees
FOR EACH ROW EXECUTE FUNCTION log_salary_change();
```

### 10.7 Set Operations
```sql
SELECT email FROM employees
UNION
SELECT email FROM job_applicants; -- removes duplicates

SELECT email FROM employees
UNION ALL
SELECT email FROM job_applicants; -- keeps duplicates, faster

SELECT email FROM employees
INTERSECT
SELECT email FROM newsletter_subscribers;

SELECT email FROM employees
EXCEPT -- MySQL doesn't support EXCEPT; use NOT IN / LEFT JOIN instead
SELECT email FROM newsletter_subscribers;
```

---

## 11. Normalization & Schema Design

Normalization = organizing tables to reduce redundancy and avoid update anomalies.

| Form | Rule | Fixes |
|---|---|---|
| **1NF** | Atomic values only, no repeating groups | "Multiple phone numbers in one cell" problem |
| **2NF** | 1NF + no partial dependency on part of a composite key | Redundancy when a non-key column depends on only *part* of the key |
| **3NF** | 2NF + no transitive dependency (non-key depending on another non-key) | e.g., storing "department name" in the employees table when it depends on `department_id`, not on employee `id` |
| **BCNF** | Stricter 3NF — every determinant is a candidate key | Edge cases 3NF misses |

**Example of fixing 3NF violation:**
```sql
-- BAD: department_name depends on department_id, not employee id (transitive dependency)
employees(id, name, department_id, department_name)

-- GOOD: split into two tables
employees(id, name, department_id)
departments(id, department_name)
```

**When to denormalize anyway:** read-heavy reporting tables, caching layers, or when joins become a proven performance bottleneck. Normalize first, denormalize deliberately with evidence.

---

## 12. Indexes & Performance

An **index** is a data structure (usually a B-Tree) that lets the DB find rows without scanning the whole table.

```sql
CREATE INDEX idx_employees_department ON employees(department_id);
CREATE UNIQUE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_employees_dept_salary ON employees(department_id, salary); -- composite index

-- Check query performance
EXPLAIN ANALYZE SELECT * FROM employees WHERE department_id = 2;
```

**When indexes help:** columns frequently used in `WHERE`, `JOIN ON`, `ORDER BY`.
**When they hurt:** every index slows down `INSERT`/`UPDATE`/`DELETE` (index must be maintained) and takes storage. Don't over-index.

**Index types:**
- **B-Tree** (default) — good for equality & range queries
- **Hash** — fast equality lookups only
- **Full-text** — for text search
- **GIN/GiST** (Postgres) — for JSONB, arrays, geo data

---

## 13. Transactions & Concurrency

```sql
BEGIN; -- or START TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT; -- or ROLLBACK; if something went wrong
```

```sql
-- Savepoints let you roll back part of a transaction
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
SAVEPOINT before_credit;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
-- if something's wrong with the credit step:
ROLLBACK TO before_credit;
COMMIT;
```

### Isolation Levels (trade correctness for concurrency speed)
| Level | Prevents | Allows |
|---|---|---|
| Read Uncommitted | Nothing much | Dirty reads |
| Read Committed (default in Postgres) | Dirty reads | Non-repeatable reads, phantom reads |
| Repeatable Read | Dirty + non-repeatable reads | Phantom reads (mostly) |
| Serializable | Everything | Nothing — fully isolated, slowest |

**Common concurrency problems:**
- **Dirty read** — reading uncommitted data from another transaction
- **Non-repeatable read** — re-reading a row gives a different value mid-transaction
- **Phantom read** — a repeated query returns new/missing rows due to concurrent inserts/deletes

---

## 14. Mini Project — Library Management System

Build this yourself to cement everything above. Goal: design, populate, query.

### Step 1 — Design the schema
```sql
CREATE TABLE authors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    author_id INT REFERENCES authors(id),
    genre VARCHAR(50),
    total_copies INT NOT NULL DEFAULT 1,
    available_copies INT NOT NULL DEFAULT 1
);

CREATE TABLE members (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    joined_date DATE DEFAULT CURRENT_DATE
);

CREATE TABLE loans (
    id SERIAL PRIMARY KEY,
    book_id INT REFERENCES books(id),
    member_id INT REFERENCES members(id),
    loan_date DATE DEFAULT CURRENT_DATE,
    return_date DATE,
    due_date DATE NOT NULL
);
```

### Step 2 — Seed some data
```sql
INSERT INTO authors (name) VALUES ('R.K. Narayan'), ('Chetan Bhagat'), ('Agatha Christie');

INSERT INTO books (title, author_id, genre, total_copies, available_copies) VALUES
('Malgudi Days', 1, 'Fiction', 3, 3),
('Five Point Someone', 2, 'Fiction', 2, 2),
('Murder on the Orient Express', 3, 'Mystery', 4, 4);

INSERT INTO members (name, email) VALUES
('Aarav Mehta', 'aarav@mail.com'),
('Diya Kapoor', 'diya@mail.com');
```

### Step 3 — Tasks to complete yourself (in increasing difficulty)
1. **Borrow a book:** insert into `loans` and decrement `available_copies` — do this inside a **transaction** so both succeed or fail together.
2. **List all currently borrowed books** with member name and due date (JOIN across 3 tables).
3. **Find overdue loans**: `return_date IS NULL AND due_date < CURRENT_DATE`.
4. **Most popular genre**: `GROUP BY genre` + `COUNT`, ordered descending.
5. **Members who never borrowed a book**: use a `LEFT JOIN` + `WHERE loans.id IS NULL`, or `NOT IN` subquery.
6. **Rank books by number of times borrowed** using a window function (`RANK() OVER (ORDER BY COUNT(*) DESC)`).
7. **Add a trigger** that automatically increments `available_copies` when a `return_date` is set on a loan.
8. **Add an index** on `loans(member_id)` and `loans(book_id)` — explain (to yourself) why these help.
9. **Bonus (web-dev tie-in):** build a tiny Node.js/Express or Python/Flask API on top of this schema with endpoints: `POST /borrow`, `POST /return`, `GET /overdue`. This forces you to think about SQL injection prevention and connection pooling (see [[#16. Web Development Perspective]]).

> Doing these 9 tasks yourself — even messily — will teach you more than reading another 10 pages of theory.

---

## 15. Interview Question Bank

### Conceptual
- What is the difference between DBMS and RDBMS?
- Explain ACID properties with a real example.
- What is normalization? Walk through 1NF → 2NF → 3NF with an example.
- What's the difference between `WHERE` and `HAVING`?
- Explain the CAP theorem and give an example of a CP vs AP system.
- What's the difference between clustered and non-clustered indexes?
  - *Clustered:* table data is physically sorted by this key (one per table — usually the primary key).
  - *Non-clustered:* a separate structure pointing back to the row (many allowed per table).
- What is a deadlock, and how can it be avoided?
  - *Answer:* Two transactions waiting on locks held by each other. Avoid via consistent lock ordering, shorter transactions, timeouts, or the DB's built-in deadlock detector rolling one back.
- Difference between `DELETE`, `TRUNCATE`, `DROP`.
- What is denormalization, and when would you use it?
- Difference between horizontal and vertical scaling.

### SQL Writing Questions (practice these!)
- Find the 2nd highest salary without `LIMIT`/`OFFSET` (use subquery or `DENSE_RANK`).
  ```sql
  SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);
  ```
- Find duplicate emails in a table.
  ```sql
  SELECT email, COUNT(*) FROM employees GROUP BY email HAVING COUNT(*) > 1;
  ```
- Delete duplicate rows keeping only one.
  ```sql
  DELETE FROM employees a USING employees b
  WHERE a.id < b.id AND a.email = b.email;
  ```
- Find employees earning more than their manager (self join).
- Write a query using a window function to get the top 3 highest-paid employees per department.
- Explain what an execution plan (`EXPLAIN`) tells you and how you'd use it to optimize a slow query.

### System-Design-Adjacent (senior-leaning)
- How would you design a database schema for a URL shortener? For an e-commerce cart?
- How do you handle schema migrations on a live production database with zero downtime?
- How would you shard a multi-tenant SaaS database?
- What is the N+1 query problem and how do you fix it? (see next section)

---

## 16. Web Development Perspective

### 16.1 ORMs vs Raw SQL
| | ORM (Prisma, Sequelize, TypeORM, SQLAlchemy, Django ORM) | Raw SQL / Query Builder (Knex) |
|---|---|---|
| Pros | Faster dev, less boilerplate, type-safety, migrations built-in | Full control, often faster for complex queries, no "magic" |
| Cons | Can generate inefficient queries, "leaky abstraction" for complex joins | More boilerplate, manual migration handling |

**Practical rule:** use an ORM for standard CRUD, drop to raw SQL for complex reporting/analytics queries.

### 16.2 The N+1 Query Problem
Classic web-dev bug: fetching a list, then looping and querying again per item.
```js
// BAD — N+1 queries
const users = await db.query('SELECT * FROM users');
for (const user of users) {
  user.posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [user.id]);
}

// GOOD — one query with a JOIN, or a single "WHERE user_id IN (...)" batch query
const usersWithPosts = await db.query(`
  SELECT u.*, p.*
  FROM users u
  LEFT JOIN posts p ON p.user_id = u.id
`);
```
Most ORMs solve this with "eager loading" (`.include()`, `.populate()`, `select_related()`, etc.) — know how to invoke it in whichever ORM you use.

### 16.3 SQL Injection — the #1 security issue to know cold
```js
// VULNERABLE — never concatenate user input into SQL
const query = `SELECT * FROM users WHERE email = '${userInput}'`;

// SAFE — always use parameterized queries / prepared statements
const query = 'SELECT * FROM users WHERE email = $1';
db.query(query, [userInput]);
```
Every mainstream driver/ORM supports parameterized queries — there's rarely an excuse to string-concatenate user input into SQL.

### 16.4 Connection Pooling
Opening a new DB connection per HTTP request is slow and can exhaust the DB's connection limit under load. Use a pool (e.g., `pg-pool`, Prisma's built-in pool, PgBouncer in front of Postgres) that reuses a fixed set of connections across requests.

### 16.5 Migrations
Never hand-edit production schema. Use migration tools (Prisma Migrate, Knex migrations, Alembic, Django migrations, Flyway) so schema changes are versioned, reviewable, and repeatable across environments.

### 16.6 Practical Web-Dev Checklist
- [ ] Always parameterize queries (never string-concat user input)
- [ ] Index columns used in `WHERE`/`JOIN` on your hot endpoints
- [ ] Watch for N+1 queries — use eager loading or batch fetching
- [ ] Use connection pooling in production
- [ ] Wrap multi-step writes (e.g., "place order" = insert order + decrement stock) in a **transaction**
- [ ] Use migrations, never manual schema edits in prod
- [ ] Add `created_at`/`updated_at` timestamp columns to every table — you'll thank yourself later
- [ ] Soft-delete (`deleted_at` column) instead of hard `DELETE` when you might need the data back
- [ ] Cache expensive read queries (Redis) rather than hitting the DB every time
- [ ] Set up read replicas before you *need* them if you expect scale

---

## 17. Cheat Sheet

```sql
-- STRUCTURE
CREATE TABLE t (id SERIAL PRIMARY KEY, col TYPE CONSTRAINTS);
ALTER TABLE t ADD/DROP/RENAME COLUMN ...;
DROP TABLE t;

-- DATA
INSERT INTO t (col1, col2) VALUES (v1, v2);
UPDATE t SET col = val WHERE condition;
DELETE FROM t WHERE condition;

-- QUERY
SELECT col1, col2 FROM t
WHERE condition
GROUP BY col
HAVING agg_condition
ORDER BY col [ASC|DESC]
LIMIT n OFFSET m;

-- JOINS
SELECT * FROM a JOIN b ON a.id = b.a_id;         -- INNER
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id;    -- LEFT
SELECT * FROM a RIGHT JOIN b ON a.id = b.a_id;   -- RIGHT
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.a_id;

-- AGGREGATES
COUNT(*), SUM(col), AVG(col), MIN(col), MAX(col)

-- WINDOW FUNCTIONS
ROW_NUMBER() OVER (PARTITION BY x ORDER BY y)
RANK() / DENSE_RANK() OVER (...)
LAG(col) / LEAD(col) OVER (...)

-- TRANSACTIONS
BEGIN; ... COMMIT; / ROLLBACK;

-- INDEX
CREATE INDEX idx_name ON t(col);
```

---

## 📚 Suggested Next Steps
1. Install **PostgreSQL** locally (or use [SQLite](https://sqlite.org) / [db-fiddle.com](https://www.db-fiddle.com) to practice instantly in-browser).
2. Complete the [[#14. Mini Project — Library Management System]] fully — including the bonus API step.
3. Practice on **[LeetCode Database](https://leetcode.com/studyplan/top-sql-50/)** or **HackerRank SQL** for interview-style problems.
4. Read your actual production DB's `EXPLAIN ANALYZE` output on a real query at least once — theory clicks fast once you see it live.
5. Once comfortable, explore one NoSQL database hands-on (MongoDB is the easiest on-ramp) to *feel* the ACID vs BASE trade-off rather than just read about it.

---
*Guide generated for personal study — feel free to extend each section with your own notes/links as you learn.*


