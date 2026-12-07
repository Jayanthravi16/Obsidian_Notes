
### What is port 3306?

MySQL runs as a background process (a **daemon**, called `mysqld`) that sits and listens for incoming connections on a **TCP port** — by default, **3306**. Think of it like this:

- Your Node app (or Workbench, or the CLI) is a **client**
- `mysqld` is the **server** — a long-running process, always waiting
- The port is the "door" the client knocks on to start talking to the server

```
Node app  --TCP connection to 127.0.0.1:3306-->  mysqld process
```

When you write this in your `.env`:

```
DB_HOST=localhost
DB_PORT=3306
```

you're telling the driver _where_ to send the connection request. If nothing is listening on that port, you get `ECONNREFUSED`.

#### Why 3306 specifically?

No deep technical reason — it's just the port MySQL's creators registered with IANA decades ago as MySQL's "official" default, the same way HTTP defaults to 80 and HTTPS to 443. Every MySQL install uses it unless someone explicitly changes it.

#### Can you check/change it?

sql

```sql
-- From inside the mysql CLI
SHOW VARIABLES LIKE 'port';
```

bash

```bash
# From the OS — see if something's actually listening on 3306
sudo lsof -i :3306
# or
sudo netstat -tulnp | grep 3306
```

To change it, you'd edit `/etc/mysql/mysql.conf.d/mysqld.cnf` (Ubuntu path) and set `port = <new_port>`, then restart the service. People sometimes do this when running **multiple MySQL instances** on one machine (e.g., testing two different MySQL versions) — each instance needs its own port since only one process can bind to a given port at a time.

#### A classic gotcha: `localhost` vs `127.0.0.1`

On Linux, MySQL treats these _differently_, even though they seem like the same thing:

- `localhost` → tries to connect via a **Unix socket file** (a local file-based connection, no TCP/port involved at all)
- `127.0.0.1` → forces an actual **TCP connection** through port 3306

This is why sometimes `mysql -h localhost` behaves differently from `mysql -h 127.0.0.1` — if you ever get a confusing "can't connect" error, try switching between the two.

---

### How the server actually works (the bigger picture)

```
                    ┌─────────────────────────────┐
                    │      mysqld (one process)     │
                    │                                │
  Client A ───┐     │  ┌──────────┐  ┌───────────┐  │
  Client B ───┼────►│  │ Thread/  │  │  Storage   │  │
  Client C ───┘     │  │Connection│─►│  Engine    │──┼──► Disk (data files)
  (your app,        │  │ Handler  │  │ (InnoDB)   │  │
   Workbench, CLI)  │  └──────────┘  └───────────┘  │
                    │                                │
                    │   Shared: buffer pool (RAM      │
                    │   cache), query cache, locks    │
                    └─────────────────────────────┘
```

- **One `mysqld` process** serves _all_ clients and _all_ databases on that server. It's not "one process per database."
- Each incoming connection gets its own **thread** (or is queued if `max_connections` is hit — this ties back to why connection pooling matters, from the last guide).
- All databases on that server **share the same underlying resources**: RAM (the InnoDB buffer pool caches hot data/indexes), CPU, disk I/O, and the connection limit itself.
- The **storage engine** (InnoDB by default) is what actually reads/writes rows to disk, handles transactions, locking, and crash recovery — MySQL-the-process delegates the actual storage mechanics to it.

sql

```sql
SHOW VARIABLES LIKE 'max_connections';   -- how many simultaneous connections the server allows, server-wide
SHOW PROCESSLIST;                        -- see every currently active connection/query right now
```

---

### Why have multiple databases on one server?

This is a genuinely good question because it's easy to assume "1 server = 1 database" — but that's rarely how it works in practice.

**The hierarchy is:**

```
MySQL Server (one mysqld process, one port)
 └── Database 1 (e.g., "blog_app")
      ├── Table: users
      └── Table: posts
 └── Database 2 (e.g., "inventory_app")
      ├── Table: products
      └── Table: warehouses
 └── Database 3 (e.g., "sql_practice" — your learning DB)
```

**Common reasons to run multiple databases on one server:**

1. **Multiple unrelated apps sharing one machine** — cheaper than spinning up a separate server for every small project. A side project's blog DB and your practice DB can coexist fine.
2. **Environment separation** — `myapp_dev`, `myapp_test`, `myapp_staging` often live on the same local/dev server, kept fully isolated from each other by name.
3. **Multi-tenancy** (one very real production pattern) — a SaaS company might give each customer their **own database** on a shared server (`tenant_123`, `tenant_456`), rather than one giant shared database with a `tenant_id` column on every table. Trade-off: strong data isolation per customer, but harder to scale to thousands of tenants (thousands of databases gets unwieldy) and harder to run cross-tenant analytics.
4. **Microservices, each owning their own database** — even if multiple services temporarily share one physical MySQL server (common in smaller companies to save cost), each service still gets its _own_ database and its own dedicated DB user, so no service can accidentally query another's tables.
5. **Logical organization** — even within one app, some teams split "core app data" from "logging/audit data" into separate databases on the same server, just to keep concerns cleanly separated.

**What you get "for free" by using separate databases rather than separate servers:**

- Shared connection pool capacity, shared RAM cache — more efficient use of hardware for small-to-medium workloads
- One backup/monitoring setup to maintain instead of many
- Each database can still have **its own users and permissions**:

sql

```sql
  CREATE USER 'blog_user'@'localhost' IDENTIFIED BY 'pass1';
  GRANT ALL PRIVILEGES ON blog_app.* TO 'blog_user'@'localhost';

  CREATE USER 'inventory_user'@'localhost' IDENTIFIED BY 'pass2';
  GRANT ALL PRIVILEGES ON inventory_app.* TO 'inventory_user'@'localhost';
  -- blog_user has ZERO access to inventory_app, even though they're on the same server
```

**When you'd instead reach for separate servers (or separate cloud instances) per database:**

- One app's traffic is heavy enough that it would starve the others of CPU/RAM/connections
- Different databases need different scaling, backup schedules, or geographic locations
- Strict compliance requirements demand physical/network isolation, not just logical (permission-based) isolation

> 💡 **Interview-relevant framing:** "One database per microservice" is considered a best practice specifically to prevent services from becoming tightly coupled through shared tables — even when, for cost reasons, those databases temporarily live on the same physical server early on.