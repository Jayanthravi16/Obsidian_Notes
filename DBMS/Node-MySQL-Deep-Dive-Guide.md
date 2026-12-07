---
title: "Node.js + MySQL Deep Dive — Faker, mysql2, CLI, and SDE Interview Prep"
tags: [nodejs, mysql, sql, backend, interview-prep, faang, web-development]
created: 2026-09-24
---

# 🟢 Node.js + MySQL — Full Backend Deep Dive

> Third guide in the series. Guide 1 = DBMS theory. Guide 2 = SQL deep dive. This one = **wiring SQL into a real Node.js backend**, generating realistic fake data with Faker, using the MySQL CLI like a professional, and framing all of it for **SDE interviews at FAANG/MAANG-tier companies**.

## 📑 Table of Contents
1. [[#1. Project Setup]]
2. [[#2. MySQL CLI Essentials Every Web Dev Should Know]]
3. [[#3. Connecting Node to MySQL — mysql2 Deep Dive]]
4. [[#4. Connection Pooling — Why It's Non-Negotiable in Production]]
5. [[#5. Environment Variables & Config]]
6. [[#6. CRUD in Node — Full Explained Code]]
7. [[#7. Seeding Realistic Data with Faker.js]]
8. [[#8. Transactions in Node.js]]
9. [[#9. Building a REST API on Top of This (Express)]]
10. [[#10. Preventing SQL Injection in Node — Practical Patterns]]
11. [[#11. Solving N+1 in a Real Express App]]
12. [[#12. Error Handling & Async Patterns]]
13. [[#13. Raw SQL vs ORM — Making the Call]]
14. [[#14. Testing Database Code]]
15. [[#15. SDE Interview Prep — FAANG/MAANG Angle]]
16. [[#16. Mini Project — Employee-Orders API]]
17. [[#17. Cheat Sheet]]

---

## 1. Project Setup

```bash
mkdir node-mysql-app && cd node-mysql-app
npm init -y
npm install mysql2 dotenv express
npm install --save-dev @faker-js/faker nodemon
```

| Package | Purpose |
|---|---|
| `mysql2` | Modern MySQL driver for Node — supports Promises, prepared statements, and is faster than the legacy `mysql` package |
| `dotenv` | Loads config (DB host, password, etc.) from a `.env` file instead of hardcoding secrets |
| `express` | Minimal web framework — used here to expose SQL data over HTTP |
| `@faker-js/faker` | Generates realistic fake data (names, emails, addresses) for seeding |
| `nodemon` | Auto-restarts your server on file changes during development |

> **Why `mysql2` and not `mysql`?** The original `mysql` npm package is in maintenance mode. `mysql2` is a drop-in replacement with native Promise support (`.execute()` returns a Promise, no need for `util.promisify`), prepared statements out of the box, and better performance. Always default to `mysql2` for new projects.

Folder structure we'll build toward:
```
node-mysql-app/
├── .env
├── db.js              -- connection pool setup
├── seed.js            -- Faker-based data seeding script
├── routes/
│   └── employees.js
├── server.js
└── package.json
```

---

## 2. MySQL CLI Essentials Every Web Dev Should Know

Before writing Node code, you need CLI fluency — for debugging, deployment, and demonstrating comfort with the database directly (interviewers notice this).

```bash
# Connect to a local server
mysql -u root -p

# Connect to a specific database directly
mysql -u root -p sql_practice

# Connect to a remote server (common in real jobs — connecting to staging/prod)
mysql -h db.example.com -u appuser -p -P 3306 database_name

# Run a .sql file directly from the shell (no need to open the mysql prompt)
mysql -u root -p sql_practice < schema.sql

# Export (dump) a database to a file — critical for backups and migrations
mysqldump -u root -p sql_practice > backup.sql

# Export just the schema (structure), no data
mysqldump -u root -p --no-data sql_practice > schema_only.sql

# Import a dump back in
mysql -u root -p sql_practice < backup.sql

# Show all databases / switch database / show tables — from inside the mysql prompt
SHOW DATABASES;
USE sql_practice;
SHOW TABLES;
DESCRIBE employees;         -- shows column names, types, keys, nullability
SHOW CREATE TABLE employees; -- shows the exact CREATE statement, incl. constraints

# Exit
EXIT;
```

**Why this matters for web dev specifically:**
- `mysqldump` is how you back up a production database before a risky migration.
- Running `.sql` files via CLI (`mysql ... < file.sql`) is exactly how CI/CD pipelines and Docker init scripts set up a fresh database automatically.
- `DESCRIBE table_name` is your fastest sanity check when debugging "why isn't my Node insert working" — confirm the actual column names/types match what your code assumes.

> 💡 **Interview angle:** "How would you back up a production MySQL database before running a migration?" → `mysqldump`, ideally to an S3 bucket or similar, plus testing the restore process (a backup you've never restored is not a real backup).

---

## 3. Connecting Node to MySQL — mysql2 Deep Dive

### The two APIs: callback vs Promise
```js
// Callback style (older, avoid for new code — leads to callback hell)
const mysql = require('mysql2');
const connection = mysql.createConnection({ host: 'localhost', user: 'root', password: '...', database: 'sql_practice' });

connection.query('SELECT * FROM employees', (err, results) => {
  if (err) throw err;
  console.log(results);
});
```

```js
// Promise style (USE THIS — works cleanly with async/await)
const mysql = require('mysql2/promise');

async function main() {
  const connection = await mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'yourpassword',
    database: 'sql_practice'
  });

  const [rows, fields] = await connection.query('SELECT * FROM employees');
  console.log(rows);   // the actual data — an array of row objects
  // 'fields' contains metadata (column names/types) — rarely needed directly

  await connection.end(); // close the connection when done
}

main();
```
**Why `mysql2/promise` specifically:** requiring `mysql2/promise` instead of plain `mysql2` gives you a Promise-based API automatically — every method (`.query()`, `.execute()`) returns a Promise instead of taking a callback, which is what lets you use clean `async/await` syntax instead of nested callbacks.

### `.query()` vs `.execute()` — the difference that matters for security
```js
// .query() — builds the full SQL string client-side, then sends it (vulnerable if you concatenate input!)
const [rows] = await connection.query('SELECT * FROM employees WHERE department_id = ?', [2]);
// mysql2's ? placeholder substitution in .query() DOES escape values safely — this is fine

// .execute() — uses a TRUE prepared statement: sends the query structure and values SEPARATELY to the server
const [rows2] = await connection.execute('SELECT * FROM employees WHERE department_id = ?', [2]);
```
**Practical difference:** both are safe against injection *when you use `?` placeholders* — the real danger is only when you skip placeholders and manually concatenate strings (see [[#10. Preventing SQL Injection in Node — Practical Patterns]]). `.execute()` uses real server-side prepared statements, which MySQL can cache and reuse — slightly faster for queries run repeatedly with different values (e.g., inside a loop or a hot API endpoint). Default to `.execute()` for parameterized queries in production code; `.query()` is fine for one-off scripts or queries with no user input.

---

## 4. Connection Pooling — Why It's Non-Negotiable in Production

**The problem with `createConnection`:** opening a new TCP connection to MySQL is *slow* (handshake, authentication) — doing it per HTTP request would make every API call sluggish and could exhaust MySQL's `max_connections` limit under real traffic.

**The fix: a pool** — a set of already-open connections that get reused across requests.

```js
// db.js
const mysql = require('mysql2/promise');
require('dotenv').config();

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,   // if all connections are busy, queue the request instead of erroring
  connectionLimit: 10,        // max simultaneous connections in the pool
  queueLimit: 0               // 0 = unlimited queued requests waiting for a free connection
});

module.exports = pool;
```

**How it works under the hood:**
1. On startup, the pool doesn't necessarily open all 10 connections immediately — it opens them lazily as needed, up to `connectionLimit`.
2. When your code calls `pool.execute(...)`, the pool hands out a free connection, runs the query, then **returns the connection to the pool** automatically (you don't manually release it when using `pool.execute()` directly — that's the point).
3. If all 10 are busy and `waitForConnections: true`, the 11th request waits in a queue rather than failing outright.

```js
// Using the pool — same query syntax as a single connection
const pool = require('./db');

async function getEmployees() {
  const [rows] = await pool.execute('SELECT * FROM employees WHERE department_id = ?', [2]);
  return rows;
}
```

### Choosing `connectionLimit`
Not "bigger is always better" — MySQL server has its own `max_connections` limit (default often 151), shared across *all* app instances hitting it. If you run 5 instances of your Node app each with `connectionLimit: 10`, that's already 50 connections consumed. Size this deliberately based on expected concurrent app instances, not arbitrarily.

> 💡 **Interview angle:** "Why use a connection pool instead of opening a new connection per request?" is asked in nearly every backend interview. Answer: connection setup (TCP handshake + auth) is expensive; a pool amortizes that cost by reusing already-established connections, and prevents exhausting the database's max connection limit under concurrent load.

---

## 5. Environment Variables & Config

```bash
# .env  (never commit this file — add it to .gitignore)
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=sql_practice
DB_PORT=3306
```
```js
require('dotenv').config(); // loads .env into process.env — call this once, at the very top of your entry file
console.log(process.env.DB_HOST); // 'localhost'
```
**Why this matters:** hardcoding credentials in source code means they end up in git history (a major, extremely common real-world security incident). `.env` keeps secrets out of version control, and lets you use *different* credentials in dev, staging, and production without changing code — just swap the `.env` file (or set real environment variables in your hosting platform).

```bash
# .gitignore
node_modules/
.env
```

---

## 6. CRUD in Node — Full Explained Code

Using the `pool` from [[#4. Connection Pooling — Why It's Non-Negotiable in Production]] and the schema from the SQL Deep Dive guide.

### CREATE
```js
async function createEmployee({ firstName, lastName, email, salary, departmentId }) {
  const [result] = await pool.execute(
    `INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date)
     VALUES (?, ?, ?, ?, ?, CURDATE())`,
    [firstName, lastName, email, salary, departmentId]
  );
  // 'result' contains metadata about the insert — most useful field: insertId
  return result.insertId; // the auto-generated primary key of the new row
}
```
**Why `result.insertId` matters:** after an `INSERT`, you almost always need the new row's ID immediately (e.g., to return `201 Created` with a `Location` header, or to insert related rows right after). `mysql2` gives you this without a second query.

### READ
```js
async function getEmployeeById(id) {
  const [rows] = await pool.execute('SELECT * FROM employees WHERE id = ?', [id]);
  return rows[0] || null; // rows is always an array — take the first match, or null if none
}

async function getEmployeesByDepartment(departmentId) {
  const [rows] = await pool.execute('SELECT * FROM employees WHERE department_id = ?', [departmentId]);
  return rows;
}
```

### UPDATE
```js
async function updateSalary(id, newSalary) {
  const [result] = await pool.execute(
    'UPDATE employees SET salary = ? WHERE id = ?',
    [newSalary, id]
  );
  return result.affectedRows; // how many rows were actually changed — 0 means the id didn't exist
}
```
**Why check `affectedRows`:** an `UPDATE` with a `WHERE` clause that matches nothing doesn't throw an error — it just silently updates zero rows. Checking `affectedRows === 0` is how you detect "that ID doesn't exist" and return a proper `404` instead of a false `200 OK`.

### DELETE
```js
async function deleteEmployee(id) {
  const [result] = await pool.execute('DELETE FROM employees WHERE id = ?', [id]);
  return result.affectedRows > 0; // true if a row was actually deleted
}
```

---

## 7. Seeding Realistic Data with Faker.js

**Why Faker instead of hand-typed rows:** real query performance, pagination, and search behavior only reveal themselves with realistic *volume* and *variety* of data. Ten hand-typed rows can't expose a missing index or a slow query the way 10,000 realistic rows can.

```js
// seed.js
const { faker } = require('@faker-js/faker');
const pool = require('./db');

async function seedEmployees(count = 100) {
  const departmentIds = [1, 2, 3, 4]; // assumes departments table already seeded

  for (let i = 0; i < count; i++) {
    const firstName = faker.person.firstName();
    const lastName = faker.person.lastName();
    const email = faker.internet.email({ firstName, lastName }).toLowerCase();
    const salary = faker.number.int({ min: 40000, max: 150000 });
    const departmentId = faker.helpers.arrayElement(departmentIds);
    const hireDate = faker.date.past({ years: 5 }).toISOString().split('T')[0]; // format: YYYY-MM-DD

    await pool.execute(
      `INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date)
       VALUES (?, ?, ?, ?, ?, ?)`,
      [firstName, lastName, email, salary, departmentId, hireDate]
    );
  }
  console.log(`Seeded ${count} employees.`);
}

seedEmployees(100).then(() => process.exit());
```

### Common Faker methods you'll actually use
```js
faker.person.fullName();                 // 'Diya Kapoor'
faker.person.firstName();
faker.person.jobTitle();                 // 'Senior Backend Engineer'
faker.internet.email();                  // random email
faker.internet.userName();
faker.internet.password();
faker.phone.number();
faker.location.city();
faker.location.streetAddress();
faker.company.name();
faker.commerce.productName();            // useful for e-commerce seed data
faker.commerce.price({ min: 10, max: 500 });
faker.date.past({ years: 3 });
faker.date.recent({ days: 30 });
faker.number.int({ min: 1, max: 100 });
faker.datatype.boolean();
faker.helpers.arrayElement(['A', 'B', 'C']); // pick one random value from a list
faker.string.uuid();
```

### Batch inserting efficiently (important — don't do 10,000 separate round-trips)
```js
async function seedEmployeesFast(count = 10000) {
  const rows = [];
  for (let i = 0; i < count; i++) {
    rows.push([
      faker.person.firstName(),
      faker.person.lastName(),
      faker.internet.email().toLowerCase(),
      faker.number.int({ min: 40000, max: 150000 }),
      faker.helpers.arrayElement([1, 2, 3, 4]),
      faker.date.past({ years: 5 }).toISOString().split('T')[0]
    ]);
  }

  // A single multi-row INSERT instead of 10,000 separate ones
  await pool.query(
    `INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date) VALUES ?`,
    [rows] // mysql2 expands this array-of-arrays into (v1,v2,...), (v1,v2,...), ...
  );
}
```
**Why this matters — this IS the N+1 problem applied to seeding:** looping 10,000 times and `await`-ing an individual `INSERT` each time means 10,000 network round-trips. A single multi-row `INSERT` (note: this uses `.query()` with the special `VALUES ?` syntax, not `.execute()`) does it in one round-trip. This is a very realistic thing to be asked to optimize in an interview or a real codebase.

---

## 8. Transactions in Node.js

Any time you need **multiple writes to succeed or fail together**, wrap them in a transaction — e.g., "transfer money" or "place an order" (insert order row + decrement stock).

```js
async function placeOrder(employeeId, customer, amount) {
  const connection = await pool.getConnection(); // borrow ONE dedicated connection from the pool
  try {
    await connection.beginTransaction();

    const [orderResult] = await connection.execute(
      'INSERT INTO orders (employee_id, customer, amount, order_date) VALUES (?, ?, ?, CURDATE())',
      [employeeId, customer, amount]
    );

    // Example second step that must succeed together with the insert above
    await connection.execute(
      'UPDATE employees SET salary = salary + ? WHERE id = ?',
      [amount * 0.01, employeeId] // e.g., a 1% commission bump
    );

    await connection.commit();
    return orderResult.insertId;

  } catch (err) {
    await connection.rollback(); // undo BOTH statements if either one failed
    throw err;

  } finally {
    connection.release(); // CRITICAL: always return the connection to the pool, success or failure
  }
}
```

**Why `pool.getConnection()` instead of `pool.execute()` here:** a transaction must run on **one single, dedicated connection** for its entire duration — MySQL transactions are tied to the connection/session that opened them. If you used `pool.execute()` for each statement, the pool could hand you a *different* connection for each call, and your `BEGIN`/`COMMIT` would be meaningless across them.

**Why `connection.release()` in `finally`:** if you forget to release a connection you manually borrowed via `getConnection()`, it never goes back into the pool — do this enough times and you'll exhaust `connectionLimit`, silently hanging every future request. This is a very common real bug.

> 💡 **Interview angle:** "Walk me through how you'd implement a money transfer between two accounts safely." Expected answer: wrap both the debit and credit updates in a transaction on a single connection, with rollback on any failure, ideally at `SERIALIZABLE` or `REPEATABLE READ` isolation to avoid race conditions from concurrent transfers.

---

## 9. Building a REST API on Top of This (Express)

```js
// server.js
const express = require('express');
const pool = require('./db');
const app = express();
app.use(express.json()); // parses incoming JSON request bodies

// GET /employees?department=2
app.get('/employees', async (req, res) => {
  try {
    const { department } = req.query;
    let query = 'SELECT * FROM employees';
    let params = [];

    if (department) {
      query += ' WHERE department_id = ?';
      params.push(department);
    }

    const [rows] = await pool.execute(query, params);
    res.json(rows);
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Internal server error' });
  }
});

// GET /employees/:id
app.get('/employees/:id', async (req, res) => {
  try {
    const [rows] = await pool.execute('SELECT * FROM employees WHERE id = ?', [req.params.id]);
    if (rows.length === 0) return res.status(404).json({ error: 'Employee not found' });
    res.json(rows[0]);
  } catch (err) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// POST /employees
app.post('/employees', async (req, res) => {
  try {
    const { firstName, lastName, email, salary, departmentId } = req.body;
    const [result] = await pool.execute(
      `INSERT INTO employees (first_name, last_name, email, salary, department_id, hire_date)
       VALUES (?, ?, ?, ?, ?, CURDATE())`,
      [firstName, lastName, email, salary, departmentId]
    );
    res.status(201).json({ id: result.insertId });
  } catch (err) {
    if (err.code === 'ER_DUP_ENTRY') {
      return res.status(409).json({ error: 'Email already exists' });
    }
    res.status(500).json({ error: 'Internal server error' });
  }
});

// PUT /employees/:id
app.put('/employees/:id', async (req, res) => {
  try {
    const { salary } = req.body;
    const [result] = await pool.execute('UPDATE employees SET salary = ? WHERE id = ?', [salary, req.params.id]);
    if (result.affectedRows === 0) return res.status(404).json({ error: 'Employee not found' });
    res.json({ updated: true });
  } catch (err) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// DELETE /employees/:id
app.delete('/employees/:id', async (req, res) => {
  try {
    const [result] = await pool.execute('DELETE FROM employees WHERE id = ?', [req.params.id]);
    if (result.affectedRows === 0) return res.status(404).json({ error: 'Employee not found' });
    res.status(204).send();
  } catch (err) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
```

**Notice the pattern repeated in every handler:**
1. `try/catch` around every DB call — a dropped connection or bad query should never crash your whole server.
2. Correct HTTP status codes tied to actual DB outcomes (`404` from `affectedRows === 0`, `409` from a caught duplicate-key error, `201` with the new ID on create).
3. Every single query uses `?` placeholders — **never** template literals with `req.body`/`req.params` values inside SQL.

`package.json` script for dev:
```json
"scripts": {
  "dev": "nodemon server.js"
}
```

---

## 10. Preventing SQL Injection in Node — Practical Patterns

```js
// ❌ VULNERABLE — never build queries with string interpolation
app.get('/employees', async (req, res) => {
  const dept = req.query.department;
  const [rows] = await pool.query(`SELECT * FROM employees WHERE department_id = ${dept}`);
  res.json(rows);
});
// Attacker request: GET /employees?department=1 OR 1=1
// Resulting query: SELECT * FROM employees WHERE department_id = 1 OR 1=1
// → returns EVERY employee, bypassing the intended filter entirely

// ✅ SAFE — parameterized
app.get('/employees', async (req, res) => {
  const dept = req.query.department;
  const [rows] = await pool.execute('SELECT * FROM employees WHERE department_id = ?', [dept]);
  res.json(rows);
});
```

### Dynamic column/table names — the one case `?` placeholders can't handle
`?` placeholders only work for **values**, not identifiers (table/column names). If you ever need a dynamic column name (e.g., "sort by any column the user picks"), you must **whitelist** it manually:
```js
// ❌ Still vulnerable even with a placeholder, because column names can't be parameterized
app.get('/employees', async (req, res) => {
  const sortBy = req.query.sortBy; // e.g., could be "salary; DROP TABLE employees; --"
  const [rows] = await pool.query(`SELECT * FROM employees ORDER BY ${sortBy}`);
});

// ✅ SAFE — validate against an explicit whitelist before ever touching the query string
const ALLOWED_SORT_COLUMNS = ['first_name', 'last_name', 'salary', 'hire_date'];

app.get('/employees', async (req, res) => {
  const sortBy = ALLOWED_SORT_COLUMNS.includes(req.query.sortBy) ? req.query.sortBy : 'id';
  const [rows] = await pool.query(`SELECT * FROM employees ORDER BY ${sortBy}`);
  res.json(rows);
});
```
> 💡 **Interview angle:** this whitelist pattern is a great answer to "are placeholders enough to fully prevent SQL injection?" — the nuanced answer is "for values, yes; for dynamic identifiers like column/table names, you need explicit whitelisting since those can't be parameterized."

---

## 11. Solving N+1 in a Real Express App

```js
// ❌ N+1 — one query for employees, then one MORE query per employee inside the loop
app.get('/employees-with-orders', async (req, res) => {
  const [employees] = await pool.execute('SELECT * FROM employees');
  for (const emp of employees) {
    const [orders] = await pool.execute('SELECT * FROM orders WHERE employee_id = ?', [emp.id]);
    emp.orders = orders;
  }
  res.json(employees);
});

// ✅ Fixed — one query total using a JOIN, reassembled in application code
app.get('/employees-with-orders', async (req, res) => {
  const [rows] = await pool.execute(`
    SELECT e.id AS emp_id, e.first_name, e.last_name,
           o.id AS order_id, o.customer, o.amount, o.order_date
    FROM employees e
    LEFT JOIN orders o ON o.employee_id = e.id
  `);

  // Reassemble flat JOIN rows into a nested structure
  const employeeMap = {};
  for (const row of rows) {
    if (!employeeMap[row.emp_id]) {
      employeeMap[row.emp_id] = {
        id: row.emp_id,
        first_name: row.first_name,
        last_name: row.last_name,
        orders: []
      };
    }
    if (row.order_id) { // LEFT JOIN means this can be null if the employee has no orders
      employeeMap[row.emp_id].orders.push({
        id: row.order_id, customer: row.customer, amount: row.amount, order_date: row.order_date
      });
    }
  }
  res.json(Object.values(employeeMap));
});
```
This JOIN-and-reassemble pattern is exactly what ORMs' "eager loading" (`include`, `populate`, `prefetch_related`) do automatically under the hood — knowing how to hand-roll it shows real understanding, not just ORM syntax memorization, which is exactly what FAANG-style interviews probe for.

---

## 12. Error Handling & Async Patterns

```js
// Centralized error-handling middleware — avoids repeating try/catch boilerplate everywhere
function asyncHandler(fn) {
  return (req, res, next) => fn(req, res, next).catch(next);
}

app.get('/employees/:id', asyncHandler(async (req, res) => {
  const [rows] = await pool.execute('SELECT * FROM employees WHERE id = ?', [req.params.id]);
  if (rows.length === 0) return res.status(404).json({ error: 'Not found' });
  res.json(rows[0]);
}));

// Express error-handling middleware — MUST be defined last, with 4 arguments
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal server error' });
});
```

**Common MySQL error codes worth handling explicitly:**
| Code | Meaning | Typical response |
|---|---|---|
| `ER_DUP_ENTRY` | Unique constraint violated (e.g., duplicate email) | `409 Conflict` |
| `ER_NO_REFERENCED_ROW_2` | Foreign key points to a non-existent row | `400 Bad Request` |
| `ECONNREFUSED` | Can't reach the DB server at all | `503 Service Unavailable` |
| `PROTOCOL_CONNECTION_LOST` | Connection dropped mid-query | retry logic / `503` |

---

## 13. Raw SQL vs ORM — Making the Call

| | Raw SQL + mysql2 | ORM (Prisma/Sequelize/TypeORM) |
|---|---|---|
| Learning value | Forces you to actually understand SQL — great for interviews | Abstracts SQL away — faster to ship, easier to forget what's happening underneath |
| Complex reporting queries | Full control, easiest to optimize | Often awkward — frequently drop to raw SQL anyway |
| Standard CRUD | More boilerplate | Much faster to write |
| Migrations | Manual (write your own `.sql` files, or use a migration tool separately) | Usually built in |
| Type safety | None by default (results are plain objects) | Strong with TypeScript-first ORMs like Prisma |

**Practical recommendation for interview prep specifically:** learn raw SQL + `mysql2` deeply first (this guide), because interviewers will ask you to write real SQL on a whiteboard — an ORM won't save you there. Once you're confident, adopt an ORM for day-to-day production work where velocity matters more than manually writing every query.

---

## 14. Testing Database Code

```js
// Using a separate TEST database — never test against production or even your main dev DB
// .env.test
DB_NAME=sql_practice_test
```
```js
// Example with Jest
const pool = require('../db');

beforeEach(async () => {
  await pool.execute('DELETE FROM employees'); // reset state between tests
});

afterAll(async () => {
  await pool.end(); // close the pool so Jest can exit cleanly
});

test('createEmployee inserts a new row', async () => {
  const id = await createEmployee({ firstName: 'Test', lastName: 'User', email: 'test@test.com', salary: 50000, departmentId: 1 });
  const employee = await getEmployeeById(id);
  expect(employee.first_name).toBe('Test');
});
```
**Key practice:** use a dedicated test database (seeded fresh, or wrapped in a rolled-back transaction per test) so tests never pollute real data and can run repeatably in CI.

---

## 15. SDE Interview Prep — FAANG/MAANG Angle

Backend SDE interviews at this tier rarely ask "write a SELECT statement" in isolation — they test whether you understand **trade-offs** and can reason about a system under load. Structure your prep around these buckets:

### a) Core SQL fluency (expected baseline, must be fast and correct)
- Joins, subqueries, window functions, CTEs — practice on LeetCode's SQL 50 / HackerRank until you can write them without hesitation (see previous guide's practice drills).
- Be able to explain **query execution order** and **why** an index would or wouldn't help a specific query.

### b) Backend system design questions where DB choice is the crux
- "Design a URL shortener" → relational for the mapping table (needs uniqueness constraint), discuss read-heavy caching (Redis) in front of it.
- "Design a rate limiter" → typically Redis (key-value, TTL-based), not SQL — know *why* SQL would be the wrong tool here (too slow for the sub-millisecond check-and-increment pattern needed).
- "Design an e-commerce order system" → relational, ACID transactions for stock decrement + order creation, discuss how you'd shard by `user_id` or `region` at scale.
- "Design a news feed / social graph" → discuss when you'd reach for a graph DB vs a relational "followers" table with heavy caching.

**Framework to use in any DB-related system design answer:**
1. **Access pattern first** — what queries will actually run most often? (reads vs writes, point lookups vs range scans vs full-text search)
2. **Consistency requirement** — does this need ACID (money, inventory) or is eventual consistency fine (likes, view counts)?
3. **Scale estimate** — rough back-of-envelope: requests/sec, data volume — this decides whether you even need sharding/replicas, or whether a single well-indexed Postgres instance is genuinely enough (often it is, longer than people assume).
4. **Propose, then justify trade-offs** — say what you'd pick AND what you're giving up.

### c) Practical coding — a very common round format
"Here's some broken/inefficient code, fix it" — almost always one of:
- An **N+1 query loop** (fix: JOIN or batch `IN`, see [[#11. Solving N+1 in a Real Express App]])
- A **SQL injection vulnerability** (fix: parameterize, see [[#10. Preventing SQL Injection in Node — Practical Patterns]])
- A **missing transaction** around multi-step writes (fix: wrap in `BEGIN`/`COMMIT`, see [[#8. Transactions in Node.js]])
- A **connection leak** (forgot `connection.release()` in a `finally` block)
- Missing error handling around `await` calls (unhandled promise rejection crashing the process)

Practice explicitly writing the *broken* version and the *fixed* version of each of these five from memory — this exact "spot the bug" format is extremely common at this interview tier.

### d) Behavioral/technical hybrid questions
- "Tell me about a time you optimized a slow query." Have a real (or realistic mini-project) story ready: identify via `EXPLAIN ANALYZE`, found missing index or N+1, fixed it, quantify the improvement if you can (even from your own mini-project).
- "How would you handle a database migration with zero downtime?" → additive changes first (add nullable column, backfill, then make required in a later deploy), avoid locking large tables during peak traffic, feature-flag the code that depends on the new schema.

### e) Concrete practice checklist
- [ ] Rebuild the Employee-Orders API in this guide from scratch, unaided
- [ ] Solve 15-20 SQL problems on LeetCode's "Top SQL 50"
- [ ] Time yourself writing a transaction + rollback from memory
- [ ] Explain connection pooling out loud, unscripted, in under 60 seconds
- [ ] Write the injection-vulnerable version AND the fixed version of a query from memory
- [ ] Do one full mock system-design answer using the 4-step framework above on "design an inventory system"

---

## 16. Mini Project — Employee-Orders API

Extends the Library Management mini-project from Guide 1, now as a real running Node service.

**Build these endpoints, in order of difficulty:**
1. `GET /departments` — simple SELECT
2. `GET /employees?department=2` — filtered SELECT using a placeholder
3. `POST /employees` — INSERT with duplicate-email (`ER_DUP_ENTRY`) handling
4. `GET /employees/:id/orders` — JOIN, not N+1
5. `POST /orders` — wrapped in a transaction (insert order + bump commission on employees, as in [[#8. Transactions in Node.js]])
6. `GET /employees/top-earners?department=2&limit=3` — uses a window function (`RANK() OVER`) inside the SQL, called from Node
7. `POST /seed` (dev-only route!) — triggers the Faker seeding script to repopulate test data on demand
8. Add centralized error handling (`asyncHandler` wrapper + error middleware) across all routes
9. **Bonus:** add a `/employees?sortBy=salary` endpoint using the whitelist pattern from [[#10. Preventing SQL Injection in Node — Practical Patterns]]

Doing all 9 end-to-end — including deliberately breaking then fixing an N+1 query and a raw-string injection bug yourself — will put you in genuinely strong shape for both the practical coding round and the SQL round of an SDE interview.

---

## 17. Cheat Sheet

```js
// Setup
const mysql = require('mysql2/promise');
const pool = mysql.createPool({ host, user, password, database, connectionLimit: 10 });

// Basic query
const [rows] = await pool.execute('SELECT * FROM t WHERE col = ?', [value]);

// Insert
const [result] = await pool.execute('INSERT INTO t (a,b) VALUES (?,?)', [a, b]);
result.insertId;

// Update / Delete
const [result] = await pool.execute('UPDATE t SET a=? WHERE id=?', [a, id]);
result.affectedRows;

// Transaction
const conn = await pool.getConnection();
try {
  await conn.beginTransaction();
  await conn.execute(...);
  await conn.execute(...);
  await conn.commit();
} catch (e) {
  await conn.rollback();
  throw e;
} finally {
  conn.release();
}

// Faker essentials
faker.person.fullName();
faker.internet.email();
faker.number.int({ min, max });
faker.date.past({ years: 5 });
faker.helpers.arrayElement([...]);
```

```bash
# CLI essentials
mysql -u root -p dbname < file.sql       # run a script
mysqldump -u root -p dbname > backup.sql  # backup
mysql -u root -p dbname < backup.sql      # restore
```

---
*Third in the series — pairs with the DBMS Complete Guide (theory) and the SQL Deep Dive Guide (query mastery). This one is the "make it real in a backend app" layer.*
