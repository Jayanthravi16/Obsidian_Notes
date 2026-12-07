---
title: High-Level System Design Mastery Guide
syllabus_version: 2
aliases: [HLD Guide, System Design Master Guide]
tags: [system-design, hld, dashboard, interview-prep, faang]
created: 2026-11-16
status: complete
chapters_total: 8
chapters_completed: 8
target: Meta | Amazon | Netflix | Google | Apple
---

# High-Level System Design (HLD) Mastery Dashboard

> [!quote] Mission
> Go from **zero knowledge** to **FAANG-ready** in High-Level System Design. Every topic follows the same four-part template so your notes stay consistent and easy to revise.

## The 4-Part Template (used for every topic)

| # | Section | What you get |
|---|---------|--------------|
| 1 | **Core Concept and the "Why"** | What it is, the exact problem it solves, how it handles scale |
| 2 | **Mermaid Diagrams** | Visual architecture / flow |
| 3 | **Trade-offs** | Pros, cons, and what you give up |
| 4 | **FAANG Interview POV** | How it's tested, gotchas, back-of-the-envelope numbers |

---

## Roadmap

```mermaid
flowchart LR
    C1["Ch 1: Blueprint of Scaling and APIs"] --> C2["Ch 2: Gateways, Routing and Security"]
    C2 --> C3["Ch 3: Databases and Blob Storage"]
    C3 --> C4["Ch 4: Caching, Queues, Search"]
    C4 --> C5["Ch 5: Resiliency and Metrics"]
    C5 --> C6["Ch 6: Interview Framework"]
    C6 --> C7["Ch 7: Case Studies - Read Heavy"]
    C7 --> C8["Ch 8: Case Studies - Write Heavy and Crawler"]
```

## Progress Tracker

- [x] [Chapter 1 - The Blueprint of Scaling and APIs](<#Chapter 1 The Blueprint of Scaling and APIs>)
- [x] [Chapter 2 - Gateways, Routing and Security (Auth and JWT)](<#Chapter 2 Gateways, Routing and Security>)
- [x] [Chapter 3 - The Data Layer: Databases and Blob Storage](<#Chapter 3 The Data Layer - Databases and Blob Storage>)
- [x] [Chapter 4 - Speed, Decoupling and Search (Caching, Queues, Elastic)](<#Chapter 4 Speed, Decoupling and Search>)
- [x] [Chapter 5 - Resiliency, Distributed Coordination and Metrics](<#Chapter 5 Resiliency, Distributed Coordination and Metrics>)
- [x] [Chapter 6 - The FAANG System Design Interview Framework](<#Chapter 6 The FAANG System Design Interview Framework>)
- [x] [Chapter 7 - Case Studies: Social and Media (Read-Heavy)](<#Chapter 7 Case Studies - Social and Media (Read-Heavy Systems)>)
- [x] [Chapter 8 - Case Studies: Utility, Real-Time and Crawler (Write-Heavy)](<#Chapter 8 Case Studies - Utility and Real-Time (Write-Heavy Systems)>)

---

## Chapter Map

| Chapter | Theme | Key Notes (wikilinks) |
|---------|-------|-----------------------|
| 1 | [Blueprint of Scaling and APIs](<#Chapter 1 The Blueprint of Scaling and APIs>) | [[Vertical Scaling]], [[Horizontal Scaling]], [[DNS]], [[TCP vs UDP]], [[REST]], [[GraphQL]], [[gRPC]], [[Short Polling]], [[Long Polling]], [[Server-Sent Events]], [[WebSockets]] |
| 2 | [Gateways, Routing and Security](<#Chapter 2 Gateways, Routing and Security>) | [[Load Balancers]], [[Consistent Hashing]], [[API Gateway]], [[Authentication]], [[Authorization]], [[JWT]], [[OAuth 2.0]], [[OpenID Connect]], [[SSO]], [[Rate Limiting]], [[CDN]], [[Reverse Proxy]] |
| 3 | [Databases and Blob Storage](<#Chapter 3 The Data Layer - Databases and Blob Storage>) | [[ACID]], [[BASE]], [[Blob Storage]], [[Block Storage]], [[CAP Theorem]], [[PACELC Theorem]], [[Replication]], [[Sharding]], [[Snowflake ID]], [[Saga Pattern]] |
| 4 | [Caching, Queues, Search](<#Chapter 4 Speed, Decoupling and Search>) | [[Caching Strategies]], [[Cache Eviction]], [[Cache Stampede]], [[Message Queue]], [[Pub/Sub]], [[Apache Kafka]], [[RabbitMQ]], [[Elasticsearch]], [[Inverted Index]], [[Cache-Aside]], [[LRU]], [[Bloom Filter]], [[Idempotency]] |
| 5 | [Resiliency and Metrics](<#Chapter 5 Resiliency, Distributed Coordination and Metrics>) | [[Microservices]], [[Circuit Breaker]], [[Exponential Backoff]], [[Dead Letter Queue]], [[ZooKeeper]], [[etcd]], [[Back-of-the-Envelope Estimation]], [[Raft]], [[Observability]] |
| 6 | [Interview Framework](<#Chapter 6 The FAANG System Design Interview Framework>) | [[4-Step Framework]] |
| 7 | [Read-Heavy Cases](<#Chapter 7 Case Studies - Social and Media (Read-Heavy Systems)>) | [[Design YouTube]], [[Design Instagram]], [[Design Spotify]], [[Design Twitch]] |
| 8 | [Write-Heavy Cases](<#Chapter 8 Case Studies - Utility and Real-Time (Write-Heavy Systems)>) | [[Design Uber]], [[Design WhatsApp]], [[Design Ticketmaster]], [[Design a Web Crawler]], [[Geohash]], [[Quadtree]], [[XMPP]] |

> [!tip] Obsidian Workflow
> 1. This guide is **one note**. Chapter, topic and "Back to Dashboard" links are standard heading links, so they jump within this note and never create new files.
> 2. Terms in `[[Double Brackets]]` (for example `[[Sharding]]`) are **concept stubs**: clicking one creates an empty note with that name, where you can write your own summary.
> 3. Use the **Outline** pane (right sidebar) as a live table of contents.
> 4. Open **Graph View** (Ctrl/Cmd + G) once you have created some concept notes.
> 5. If you split a chapter into its own note (right-click heading, **Extract this heading**), update that chapter's dashboard link to point to the new note.

---

## Master Cheat Sheet: Numbers to Memorize (grows each chapter)

| Metric | Value | Introduced |
|--------|-------|------------|
| Seconds per day | ~86,400 (use 100,000 for easy math) | Ch 1 |
| 1M requests/day | ~12 QPS | Ch 1 |
| Peak QPS multiplier | 2x to 5x average | Ch 1 |
| Same-datacenter RTT | ~0.5 ms | Ch 1 |
| CDN edge latency | ~10 to 50 ms (vs 100 to 300 ms distant origin) | Ch 2 |
| CDN hit ratio target | 90 to 99 percent | Ch 2 |
| Software L7 LB | ~10k to 50k+ RPS per node | Ch 2 |
| Redis | ~100k+ ops/sec per node | Ch 2 |
| WebSocket server | ~100k to 1M idle connections, ~10 to 50 KB each | Ch 1 |
| JWT size / verify cost | ~0.5 to 1 KB / tens of microseconds | Ch 2 |
| S3 durability | 99.999999999 percent (11 nines) | Ch 3 |
| Availability | 99.9 = 8.76 h/yr, 99.99 = 52.6 min/yr, 99.999 = 5.26 min/yr | Ch 3 |
| Snowflake ID | 41+10+12 bits, ~4M IDs/s per node, 69 years | Ch 3 |
| Replication factor 3 | physical storage = 3 x logical | Ch 3 |
| Cache avg latency | hit% x t_cache + miss% x (t_cache + t_db); 95% hit = DB load / 20 | Ch 4 |
| Kafka partition | ~10 MB/s planning figure; storage = MB/s x retention x RF | Ch 4 |
| Bloom filter | ~10 bits per element for ~1% false positives | Ch 4 |
| Elasticsearch shard | ~10 to 50 GB per shard, refresh ~1 s | Ch 4 |
| Quorum | N = 2f+1 tolerates f failures (3 nodes: 1, 5 nodes: 2) | Ch 5 |
| Error budget | 99.9% = 43.2 min/month, 99.99% = 4.3 min/month | Ch 5 |
| Latency ladder | RAM 100 ns, SSD ~100 us, DC RTT 0.5 ms, HDD seek ~5 ms, cross-continent ~150 ms | Ch 5 |
| Geohash 6 / 7 | ~1.2 km x 0.6 km / ~153 m | Ch 8 |
| Crawler throughput | pages/s = pages per month / 2.6M | Ch 8 |
| Cross-continent RTT | ~100 to 150 ms | Ch 1 |

---

## Spaced Repetition Schedule

> [!info] Suggested cadence
> Revisit each chapter at **Day 1, Day 3, Day 7, Day 21**. After each review, redraw one diagram from memory on paper.

---

# Chapter 1 The Blueprint of Scaling and APIs

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> Understand **why systems break as users grow**, the two fundamental ways to fix that, how a request actually travels across the internet, and how services talk to each other.

**Topics**
1. [Vertical vs Horizontal Scaling](<#1. Vertical vs Horizontal Scaling>)
2. [From Single Server to Distributed System](<#2. From Single Server to Distributed System>)
3. [Networking Basics - IP, TCP and UDP, DNS](<#3. Networking Basics - IP, TCP and UDP, DNS>)
4. [APIs - REST vs GraphQL vs gRPC](<#4. APIs - REST vs GraphQL vs gRPC>)
5. [Client-Server Communication - Polling, Long Polling, SSE, WebSockets](<#5. Client-Server Communication - Polling, Long Polling, SSE, WebSockets>)

---

# 1. Vertical vs Horizontal Scaling

## 1.1 Core Concept and the "Why"

**Scalability** is a system's ability to handle growing load (more users, more data, more requests) without a drop in performance or a rewrite.

When one machine hits its limits in CPU, RAM, disk I/O or network bandwidth, you have two options:

- **[[Vertical Scaling]] (Scale-Up):** Buy a *bigger* machine. More cores, more RAM, faster disks.
- **[[Horizontal Scaling]] (Scale-Out):** Add *more* machines and spread the work across them.

**The problem each solves:** A single server has a hard ceiling and is a [[Single Point of Failure]] (SPOF). Vertical scaling pushes the ceiling higher. Horizontal scaling removes the ceiling (in theory) and also removes the SPOF, because losing one of N machines is survivable.

> [!tip] Analogy
> A restaurant gets busy. **Vertical:** hire one superhuman chef with 8 arms. **Horizontal:** hire 10 normal chefs and a head waiter who distributes orders (that waiter is a [[Load Balancers]], covered in Chapter 2).

## 1.2 Diagrams

```mermaid
flowchart TB
    subgraph V["Vertical Scaling - Scale Up"]
        direction TB
        S1["Server: 4 CPU, 16 GB RAM"] -->|"upgrade"| S2["Server: 64 CPU, 512 GB RAM"]
    end
    subgraph H["Horizontal Scaling - Scale Out"]
        direction TB
        LB["Load Balancer"] --> N1["Server 1"]
        LB --> N2["Server 2"]
        LB --> N3["Server 3"]
        LB -.->|"add more"| N4["Server N"]
    end
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Vertical vs Horizontal
>
> | Dimension | Vertical (Scale-Up) | Horizontal (Scale-Out) |
> |-----------|---------------------|------------------------|
> | Complexity | Low: no code changes | High: needs [[Load Balancers]], data partitioning, distributed state |
> | Failure tolerance | Poor: SPOF | Good: redundancy built in |
> | Upper limit | Hard ceiling (hardware) | Practically unbounded |
> | Cost curve | Super-linear (big boxes get disproportionately expensive) | Roughly linear (commodity hardware) |
> | Downtime to scale | Often needs restart or migration | Zero downtime (add nodes live) |
> | Inter-node communication | None (in-process, fast) | Network calls (slower, can fail) |
> | Data consistency | Easy: one machine | Hard: see [[CAP Theorem]] |

> [!warning] Hidden cost of horizontal scaling
> The moment you have 2+ servers, you inherit **distributed-systems problems**: partial failures, network partitions, clock skew, and consistency. This is the entire reason the rest of this syllabus exists.

## 1.4 FAANG Interview POV

**How it's tested**
- "How would you scale this?" is the opener for almost every question. The expected answer is *start simple, find the bottleneck, then scale the right layer*.
- Interviewers want to hear you name **which layer** scales which way.

**Rule of thumb that impresses**
- **Stateless tier (web/app servers):** scale horizontally. Easy, because any server can handle any request.
- **Stateful tier (databases):** scale vertically first (cheap, simple), then add [[Replication]] for reads, then [[Sharding]] for writes. Horizontal scaling of state is the hard part.

**Common gotchas**
- Saying "just add more servers" without addressing **session state**. If user sessions live in server memory, a [[Load Balancers]] sending the next request to a different server logs the user out. Fix: externalize state to a shared store (e.g., Redis) or use signed tokens like JWT. This is the idea of **[[Stateless Architecture]]**.
- Ignoring that vertical scaling is often the *correct first answer* for a small system. Over-engineering is penalized.

**Back-of-the-envelope**
- Modern cloud instances reach hundreds of vCPUs and multiple TB of RAM, so vertical scaling carries a surprisingly long way for a database before sharding is needed.
- A single well-tuned web server handles roughly **1,000 to 10,000 requests/sec** for simple workloads; heavy business logic may drop that to 100 to 500 QPS.
- Servers needed = Peak QPS / QPS per server, then add headroom (target about 50 to 70 percent utilization).

---

# 2. From Single Server to Distributed System

## 2.1 Core Concept and the "Why"

Every large system started as one box. Understanding the **evolution** teaches you *why* each component exists. In interviews, narrating this journey demonstrates that you add complexity only when a specific bottleneck demands it.

**Stage 0: Single server.** Web app, database and static files all live on one machine. Users reach it through a [[DNS]] lookup.

**Stage 1: Separate the tiers.** Move the database to its own machine. Now web and DB scale independently, and each can be tuned for its workload (CPU-heavy vs disk/RAM-heavy).

**Stage 2: Load balancer plus multiple web servers.** Web tier becomes horizontally scalable and redundant. Servers must be [[Stateless Architecture]].

**Stage 3: Database replication.** One **primary** takes writes; **replicas** serve reads. Fixes read-heavy load and gives failover. See [[Replication]].

**Stage 4: Caching and CDN.** Put a [[Cache]] in front of the DB for hot data and a [[CDN]] in front of the web tier for static assets. This cuts latency and DB load dramatically.

**Stage 5: Async processing.** Slow work (emails, video encoding) goes to a [[Message Queue]] processed by background workers, decoupling producers from consumers.

**Stage 6: Sharding and multi-region.** When a single primary can't handle write volume or data size, split data with [[Sharding]]. Deploy across regions for latency and disaster recovery.

## 2.2 Diagrams

**Stage 0 to Stage 1: the required diagram**

```mermaid
flowchart TB
    subgraph S0["Stage 0 - Single Server Setup"]
        U0["User"] -->|"1. DNS lookup"| D0["DNS"]
        U0 -->|"2. HTTP request"| ALL["ONE SERVER: Web App + Database + Static Files"]
    end

    subgraph S1["Stage 1 - Separated Web and DB Tiers"]
        U1["User"] -->|"HTTP request"| W1["Web Server - Application Tier"]
        W1 -->|"SQL queries"| DB1[("Database Server - Data Tier")]
    end

    ALL ==>|"Evolves into"| W1
```

**Full evolution to a distributed system**

```mermaid
flowchart LR
    User["Users"] --> DNS["DNS"]
    User --> CDN["CDN - static assets"]
    DNS --> LB["Load Balancer"]
    LB --> W1["Web Server 1"]
    LB --> W2["Web Server 2"]
    LB --> W3["Web Server N"]

    W1 --> Cache[("Cache - Redis")]
    W2 --> Cache
    W3 --> Cache

    W1 --> Primary[("DB Primary - writes")]
    W2 --> Primary
    W3 --> Primary
    Primary -->|"replication"| R1[("Read Replica 1")]
    Primary -->|"replication"| R2[("Read Replica 2")]
    W1 -.->|"reads"| R1
    W2 -.->|"reads"| R2

    W1 --> MQ["Message Queue"]
    MQ --> Worker["Background Workers"]
    Worker --> Primary
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Each Stage of Evolution
>
> | Step | You gain | You pay |
> |------|----------|---------|
> | Separate DB tier | Independent scaling, security isolation | Network latency per query, 2 things to operate |
> | Load balancer + N servers | Throughput, redundancy | LB itself is a new SPOF (so you run LBs in pairs), stateless requirement |
> | Read replicas | Read scalability, failover | **Replication lag**: reads may be stale (eventual consistency) |
> | Cache | Low latency, DB protection | Cache invalidation complexity, stale data |
> | Message queue | Decoupling, burst absorption | Eventual consistency, operational overhead |
> | Sharding | Write and storage scalability | Cross-shard queries and transactions become hard |

> [!warning] Rule
> **Never add a component without being able to say what bottleneck it removes.** Interviewers penalize "résumé-driven architecture".

## 2.4 FAANG Interview POV

**How it's tested**
- Almost every design starts with "draw the simplest thing that works", then "now 100x the traffic". They watch whether you **find bottlenecks in order** (usually DB reads first, then DB writes, then hot keys).

**Common gotchas**
- Jumping straight to microservices, Kafka and sharding for a system with 1,000 users.
- Forgetting that the **load balancer and the database primary are SPOFs** and not stating how you remove them (redundant LB pairs, automatic failover).
- Forgetting **availability zones**: put replicas in different AZs, not just different machines.

**Back-of-the-envelope**
- **Read:write ratio** decides the design. Social feeds are ~100:1 or more (replicas and cache win). Chat and ride tracking are write-heavy (sharding and queues win).
- A single relational DB primary comfortably handles on the order of **a few thousand writes/sec** (hardware- and schema-dependent); beyond that, think sharding.
- Cache hit ratio target: **90 to 99 percent**. At 95 percent, only 5 percent of reads touch the DB, a 20x reduction.

---

# 3. Networking Basics - IP, TCP and UDP, DNS

## 3.1 Core Concept and the "Why"

You cannot design distributed systems without knowing how machines find and talk to each other.

### 3.1.1 IP Addresses

An **[[IP Address]]** is the network address of a machine.
- **IPv4:** 32-bit, e.g. `203.0.113.10` (about 4.3 billion addresses, exhausted).
- **IPv6:** 128-bit, e.g. `2001:db8::1` (effectively unlimited).
- **Public vs private IPs:** Private ranges (`10.0.0.0/8`, `192.168.0.0/16`) are used inside a data center or VPC and are not reachable directly from the internet.
- **Ports** identify which application on a machine (HTTP 80, HTTPS 443, Postgres 5432, Redis 6379).

> [!info] Why it matters
> Servers are addressed by IP, but humans use names. Servers also change IPs as they scale or fail. This gap is solved by [[DNS]].

### 3.1.2 TCP vs UDP

Both are **transport layer** protocols (Layer 4 of the [[OSI Model]]).

| | **[[TCP]]** | **[[UDP]]** |
|--|-----|-----|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, ordering, retransmission | None: packets may be lost or reordered |
| Overhead | Higher | Minimal |
| Flow/congestion control | Yes | No |
| Latency | Higher | Lower |
| Use cases | Web (HTTP/1.1, HTTP/2), databases, file transfer, email | Live video/voice, gaming, DNS queries, [[QUIC]] / HTTP/3 |

> [!tip] Mental model
> **TCP = registered mail with signature** (slow, certain). **UDP = shouting across a room** (fast, some words lost).

### 3.1.3 DNS Resolution: How the Internet Finds Your Server

**[[DNS]]** (Domain Name System) is the internet's distributed phone book mapping `www.example.com` to an IP.

Key record types:
- **A / AAAA:** name to IPv4 / IPv6
- **CNAME:** alias to another name
- **NS:** which nameservers are authoritative
- **MX:** mail servers
- **TTL:** how long the answer may be cached

**Hierarchy:** Root servers (`.`) then TLD servers (`.com`) then Authoritative servers (`example.com`).

**Why DNS matters for scaling:** DNS can return **multiple IPs** (round-robin DNS) or return the **nearest** data center (GeoDNS), making it the very first layer of [[Load Balancers|load balancing]] and traffic steering. It is also how you do **regional failover**.

## 3.2 Diagrams

**DNS resolution flow**

```mermaid
sequenceDiagram
    participant B as Browser
    participant OS as OS and Browser Cache
    participant R as Recursive Resolver - ISP or 8.8.8.8
    participant Root as Root Server
    participant TLD as TLD Server - .com
    participant Auth as Authoritative NS - example.com

    B->>OS: Where is www.example.com?
    OS-->>B: Cache miss
    B->>R: Resolve www.example.com
    R->>Root: Who handles .com?
    Root-->>R: TLD server address
    R->>TLD: Who handles example.com?
    TLD-->>R: Authoritative NS address
    R->>Auth: A record for www.example.com?
    Auth-->>R: 203.0.113.10 with TTL 300
    R-->>B: 203.0.113.10 - cached for TTL
    B->>B: Open TCP connection to 203.0.113.10
```

**TCP 3-way handshake and the cost of a new HTTPS connection**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S-->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: 1 RTT spent - connection established
    C->>S: TLS ClientHello
    S-->>C: TLS ServerHello and certificate
    Note over C,S: TLS 1.3 adds about 1 more RTT
    C->>S: HTTP GET /
    S-->>C: 200 OK
```

**TCP vs UDP at a glance**

```mermaid
flowchart LR
    A["Need every byte, in order?"] -->|"Yes"| T["Use TCP: web, DB, payments"]
    A -->|"No, speed matters more than perfection"| U["Use UDP: video calls, games, DNS, QUIC"]
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Networking Choices
>
> **TCP vs UDP**
> - TCP: reliable and ordered, but handshake latency and head-of-line blocking (one lost packet stalls everything behind it).
> - UDP: low latency, but the application must handle loss itself (this is exactly why [[QUIC]] builds reliability on top of UDP).
>
> **DNS TTL**
> - **Low TTL (30 to 60 s):** fast failover and traffic shifting, but more DNS queries and slightly higher latency.
> - **High TTL (hours):** fewer lookups and cheaper, but slow to react when an IP changes or a data center dies.
>
> **Round-robin DNS**
> - Simple and free, but it has **no health checks** (may hand out a dead IP) and clients cache answers, giving uneven distribution.

## 3.4 FAANG Interview POV

**How it's tested**
- "What happens when you type google.com in the browser?" is a classic. Cover: DNS resolution, TCP handshake, TLS handshake, HTTP request, load balancer, server, response, rendering.
- "Why would you choose UDP?" Expect: live streaming, gaming, VoIP. Be ready to mention [[QUIC]].
- "How do you route users to the nearest data center?" Answer: GeoDNS or Anycast, then regional [[Load Balancers]].

**Common gotchas**
- Forgetting **DNS caching**: after you change an A record, clients keep the old IP for up to the TTL. Plan failovers accordingly (pre-lower the TTL before a migration).
- Treating DNS as instant load balancing. It is **coarse-grained and cached**; fine-grained balancing happens at the LB.
- Saying a design uses TCP everywhere, then proposing video chat. Match the protocol to the requirement.

**Back-of-the-envelope latency numbers (memorize)**

| Operation | Approx. latency |
|-----------|-----------------|
| Round trip within same datacenter | ~0.5 ms |
| Round trip, same region different AZ | ~1 to 2 ms |
| Round trip US East to US West | ~60 to 70 ms |
| Round trip US to Europe | ~80 to 100 ms |
| Round trip US to Asia/India | ~150 to 250 ms |
| DNS lookup (uncached) | ~20 to 120 ms |
| New TCP connection | 1 RTT |
| New HTTPS connection (TCP + TLS 1.3) | ~2 RTT (reduced by keep-alive and connection pooling) |

> [!tip] Interview move
> Mention **connection pooling and keep-alive**: reusing TCP/TLS connections avoids paying the handshake cost on every request. This is a small detail that signals real experience.

---

# 4. APIs - REST vs GraphQL vs gRPC

## 4.1 Core Concept and the "Why"

An **[[API]]** (Application Programming Interface) is the contract that defines how clients and services communicate. In HLD you must choose the *style* of API for **client-to-server** (external) and **service-to-service** (internal) traffic, because it affects latency, payload size, evolvability and developer productivity.

### REST
**[[REST]]** (Representational State Transfer) models everything as **resources** addressed by URLs and manipulated with HTTP verbs.
- `GET /users/42` reads, `POST /users` creates, `PUT/PATCH /users/42` updates, `DELETE /users/42` deletes.
- Typically JSON over HTTP/1.1 or HTTP/2. Stateless, cacheable (GET), universally supported.
- Key concepts: **idempotency** (PUT and DELETE safe to retry; POST is not by default), **pagination**, **versioning** (`/v1/`).

**Problem it solves:** a simple, uniform, widely understood interface with excellent tooling and HTTP caching.
**Problem it has:** **over-fetching** (getting fields you don't need) and **under-fetching** (needing multiple round trips to assemble one screen).

### GraphQL
**[[GraphQL]]** exposes a **single endpoint** where the client specifies exactly the fields it wants in a query.
- Invented at Facebook to fix mobile over/under-fetching.
- Strongly typed schema; the client shapes the response.

**Problem it solves:** one request fetches nested data from many resources, with no wasted bytes. Great for varied clients (iOS, Android, web) with different data needs.
**Problem it has:** HTTP caching is harder (everything is POST to one URL), the **N+1 query problem** on the server, query-complexity attacks (clients can request huge nested queries), and more server complexity.

### gRPC / RPC
**[[gRPC]]** (Google's Remote Procedure Call framework) lets you call a function on another service as if it were local.
- Uses **Protocol Buffers** (compact binary) over **HTTP/2**.
- Supports **streaming** (server, client, bidirectional), strict contracts via `.proto` files, and code generation in many languages.

**Problem it solves:** high-performance, low-latency, strongly typed **internal** service-to-service communication.
**Problem it has:** not human-readable, poor native browser support (needs gRPC-Web), harder to debug with plain curl, tighter coupling to schemas.

## 4.2 Diagrams

**Where each API style fits**

```mermaid
flowchart LR
    subgraph Clients
        Web["Web App"]
        Mobile["Mobile App"]
        Partner["3rd Party Developers"]
    end

    GW["API Gateway"]

    subgraph Internal["Internal Services - gRPC"]
        Users["User Service"]
        Orders["Order Service"]
        Pay["Payment Service"]
    end

    Partner -->|"REST / JSON"| GW
    Web -->|"GraphQL"| GW
    Mobile -->|"GraphQL"| GW
    GW -->|"gRPC"| Users
    GW -->|"gRPC"| Orders
    Orders -->|"gRPC"| Pay
```

**Over-fetching vs one precise query**

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant REST as REST API
    participant GQL as GraphQL API

    Note over App,REST: REST - 3 round trips and extra fields
    App->>REST: GET /users/42
    REST-->>App: full user object
    App->>REST: GET /users/42/posts
    REST-->>App: full post objects
    App->>REST: GET /users/42/followers
    REST-->>App: full follower objects

    Note over App,GQL: GraphQL - 1 round trip, exact fields
    App->>GQL: query user 42 name, posts title, followers count
    GQL-->>App: exactly those fields
```

**Decision flow**

```mermaid
flowchart TD
    Q["What are you building?"] --> A{"Public API or 3rd party consumers?"}
    A -->|"Yes"| REST["REST - simple, cacheable, universal"]
    A -->|"No"| B{"Internal service-to-service?"}
    B -->|"Yes"| GRPC["gRPC - fast, typed, streaming"]
    B -->|"No: many client types with different data needs"| GQL["GraphQL - flexible queries"]
```

## 4.3 Trade-offs

> [!quote] Trade-offs: REST vs GraphQL vs gRPC
>
> | Dimension | REST | GraphQL | gRPC |
> |-----------|------|---------|------|
> | Payload format | JSON (text) | JSON (text) | Protobuf (binary, ~3 to 10x smaller) |
> | Transport | HTTP/1.1 or 2 | HTTP (usually POST) | HTTP/2 only |
> | Latency / throughput | Good | Good (fewer round trips) | **Best** |
> | Over/under-fetching | Common problem | **Solved** | N/A (defined by RPC messages) |
> | HTTP caching | **Excellent** (GET, CDN) | Hard | Not applicable |
> | Browser support | **Native** | Native | Needs gRPC-Web proxy |
> | Streaming | Limited (SSE / WebSockets separate) | Subscriptions | **Native bidirectional** |
> | Schema / contract | Optional (OpenAPI) | **Strict, introspectable** | **Strict (.proto)** |
> | Learning curve | Low | Medium | Medium |
> | Best for | Public APIs, CRUD | Rich client UIs, aggregation | Internal microservices, low latency |

> [!info] Related: real-time options
> For server push (chat, live scores), REST alone is not enough. Options: **long polling**, **Server-Sent Events**, **[[WebSockets]]**. These are covered in depth in Chapters 7 and 8.

## 4.4 FAANG Interview POV

**How it's tested**
- In nearly every design you'll be asked to **define the API** (endpoints, request/response, pagination). Write 3 to 5 core endpoints early, e.g. for a URL shortener: `POST /v1/urls` and `GET /{shortCode}`.
- "Why gRPC between internal services but REST externally?" Expected answer: performance and typed contracts internally; ubiquity and cacheability externally. Often combined behind an [[API Gateway]].

**Common gotchas**
- Using **offset pagination** (`?page=1000`) at scale: slow and inconsistent on changing data. Prefer **cursor/keyset pagination** (`?after=<id>`).
- Forgetting **idempotency keys** for payments and order creation. If a client retries a timed-out `POST /payments`, you must not charge twice.
- Choosing GraphQL for everything and forgetting the **N+1 problem** (solve with batching, e.g. DataLoader) and query-depth limits.
- Not **versioning** APIs, so one change breaks mobile apps that cannot be force-updated.

**Back-of-the-envelope**
- JSON vs Protobuf: Protobuf messages are typically **3 to 10x smaller** and faster to serialize, which matters at 100k+ internal calls/sec.
- A fan-out of 10 sequential internal calls at 5 ms each adds **50 ms**. Parallelize or aggregate (GraphQL or a backend-for-frontend).
- Average payload: 1 to 5 KB for typical JSON API responses. At 10,000 QPS x 2 KB, that is about 20 MB/s (160 Mbps) of egress.

---

# 5. Client-Server Communication - Polling, Long Polling, SSE, WebSockets

## 5.1 Core Concept and the "Why"

Plain HTTP is **request-response**: the client asks, the server answers, and the server **cannot start a conversation**. Yet many features need the server to push data the moment it exists: chat messages, notifications, live scores, stock tickers, driver location, collaborative editing.

The four techniques below are different answers to the same question: **"How does the client learn about new data quickly?"**

| | **[[Short Polling]]** | **[[Long Polling]]** | **[[Server-Sent Events]] (SSE)** | **[[WebSockets]]** |
|--|--|--|--|--|
| Idea | Client asks on a timer | Client asks, server **holds** the request until data arrives | One long-lived HTTP response; server streams events | Persistent **full-duplex** TCP channel after an HTTP upgrade |
| Direction | Client to server (pull) | Pull (simulated push) | **Server to client only** | **Both directions** |
| Latency | Up to the poll interval | Near real-time | Real-time | Real-time (lowest) |
| Wasted requests | Very high (most return empty) | Low | None | None |
| Protocol | Plain HTTP | Plain HTTP | HTTP (`text/event-stream`) | `ws://` / `wss://` after `101 Switching Protocols` |
| Auto-reconnect | You build it | You build it | **Built in** (`Last-Event-ID`) | You build it (heartbeats, backoff) |
| Works through proxies and LBs | Perfectly | Mostly | Mostly | Needs WebSocket-aware LB, may be blocked by old proxies |
| Server cost | Many short requests | Many held requests | One connection per client | One connection per client |
| Typical use | Job status, low-frequency checks | Legacy chat, fallback transport | Feeds, notifications, live dashboards, LLM token streaming | Chat, multiplayer games, collaborative docs, trading |

**Why it matters for scaling:** polling scales **request volume** with users x frequency, regardless of whether anything changed. Persistent connections scale **connection count** instead, which makes memory and file descriptors your bottleneck, and makes servers **stateful** (a connection lives on one specific server).

> [!tip] One-line mental models
> **Short polling** = "Are we there yet?" every 5 seconds. **Long polling** = "Tell me when we get there", then ask again. **SSE** = a radio broadcast you can only listen to. **WebSocket** = a phone call.

## 5.2 Diagrams

**Polling and long polling**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Short polling - fixed timer
    C->>S: GET /updates
    S-->>C: 200 empty
    Note over C: wait 5 s
    C->>S: GET /updates
    S-->>C: 200 new data
    Note over C,S: Long polling - server holds the request
    C->>S: GET /updates
    Note over S: holds until data or timeout of about 30 s
    S-->>C: 200 new data
    C->>S: GET /updates again immediately
```

**SSE and WebSocket**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: SSE - one way stream over HTTP
    C->>S: GET /stream Accept text/event-stream
    S-->>C: event 1
    S-->>C: event 2
    Note over C,S: browser auto reconnects with Last-Event-ID
    Note over C,S: WebSocket - full duplex
    C->>S: GET / Upgrade websocket
    S-->>C: 101 Switching Protocols
    C->>S: message
    S-->>C: message
    S-->>C: message
```

**Which one should I use?**

```mermaid
flowchart TD
    Q["Does the server need to push data?"] -->|"No"| REQ["Plain request and response"]
    Q -->|"Yes, updates are rare and delay is fine"| SP["Short Polling"]
    Q -->|"Yes, near real-time"| B{"Does the client also send frequent messages?"}
    B -->|"Yes: chat, games, collaboration"| WS["WebSockets"]
    B -->|"No: feeds, notifications, dashboards"| C{"Can you keep connections open?"}
    C -->|"Yes"| SSE["Server-Sent Events"]
    C -->|"No: restrictive proxies"| LP["Long Polling"]
```

**Scaling WebSockets: connections are sticky, so servers need a way to talk to each other**

```mermaid
flowchart LR
    UA["User A"] <--> WS1["WS Server 1"]
    UB["User B"] <--> WS2["WS Server 2"]
    WS1 <--> PS[("Pub/Sub - Redis or Kafka")]
    WS2 <--> PS
    WS1 --> REG[("Connection registry - user to server")]
    WS2 --> REG
    LB["L4 or L7 LB with WebSocket support"] --> WS1
    LB --> WS2
```

## 5.3 Trade-offs

> [!quote] Trade-offs: Real-time Communication
>
> | Technique | Pros | Cons |
> |-----------|------|------|
> | **Short polling** | Trivial, stateless, cache- and proxy-friendly | Wasteful, delay up to the interval, hammers servers at scale |
> | **Long polling** | Near real-time on plain HTTP, works everywhere | Each message costs a new request and headers; many held connections; ordering and duplicate handling needed |
> | **SSE** | Simple, built-in reconnect and event IDs, plays well with HTTP/2 | One-way only; text only; limited concurrent connections per browser on HTTP/1.1 (about 6 per domain) |
> | **WebSocket** | Lowest latency, bidirectional, minimal per-message overhead | Stateful servers, harder to load balance and deploy (draining connections), you handle heartbeats, auth and reconnect yourself |

> [!warning] The hidden cost of persistent connections
> A deploy or crash drops **every** connection on that server, and all clients reconnect at once (a **reconnect storm**). Always use **exponential backoff with jitter** on the client and **connection draining** on the server.

## 5.4 FAANG Interview POV

**How it's tested**
- Any chat, notification, live-feed, or location-tracking design (WhatsApp, Uber, Twitch chat) hinges on this choice. State it explicitly: *"For chat I'll use WebSockets; for the notification bell, SSE or long polling is enough."*
- "How do you scale WebSocket servers?" Expected answer: a **connection registry** (user to server mapping) plus a **[[Pub/Sub]] backplane** so a message arriving at Server 1 reaches a user connected to Server 2.
- "What if the user is offline?" Persist messages, push notification (APNs/FCM), sync on reconnect using a **last-seen cursor or sequence number**.

**Common gotchas**
- Choosing WebSockets when SSE suffices (over-engineering), or choosing polling for chat at scale.
- Forgetting **heartbeats/pings**: idle connections get silently killed by NATs and LBs (often after 60 s). Send pings every 20 to 30 s.
- Forgetting **authentication on the upgrade request** and **re-auth on token expiry**.
- Assuming the LB spreads connections evenly: long-lived connections need **Least Connections** and draining (see Chapter 2).

**Back-of-the-envelope**
- Polling cost: 1M users polling every 5 s = **200,000 QPS**, almost all empty responses.
- One tuned WebSocket server can hold **roughly 100k to 1M idle connections** (limited by memory and file descriptors); budget **~10 to 50 KB per connection**. At 100k per server, **10M concurrent users = about 100 servers** (plus headroom).
- Message fan-out cost: a group chat of 500 members means each message triggers 500 deliveries. Estimate **messages/sec x average fan-out**, not just messages/sec.

---

# Chapter 1 Summary

```mermaid
mindmap
  root((Blueprint of Scaling))
    Scaling
      Vertical: bigger box
      Horizontal: more boxes
      Stateless web tier
    Evolution
      Single server
      Separate DB tier
      LB plus replicas
      Cache and CDN
      Queues
      Sharding
    Networking
      IP and ports
      TCP reliable
      UDP fast
      DNS hierarchy and TTL
    APIs
      REST public CRUD
      GraphQL flexible clients
      gRPC internal fast
    Real-time
      Short polling
      Long polling
      SSE one way
      WebSockets two way
```

> [!tip] Ten-second recall
> - Scale **stateless tiers out**, **stateful tiers up first**, then out with replication and sharding.
> - Add components **only to remove a named bottleneck**.
> - DNS resolves names, **TCP guarantees**, **UDP is fast**; every new connection costs RTTs.
> - **REST** outside, **gRPC** inside, **GraphQL** when clients need flexible data shapes.
> - Real-time: **polling** (simple, wasteful), **long polling** (fallback), **SSE** (one-way push), **WebSockets** (two-way, stateful, needs a pub/sub backplane).

## Back-of-the-Envelope Starter Kit

```text
Seconds/day              ~ 86,400  (round to 10^5)
1M requests/day          ~ 12 QPS
100M requests/day        ~ 1,200 QPS  (peak ~ 2-5x = 2,500-6,000 QPS)
Servers needed           = Peak QPS / QPS-per-server, then +30-50% headroom

Example: 10M DAU, 20 requests/user/day
 -> 200M req/day -> ~2,300 QPS avg -> ~7,000 QPS peak (3x)
 -> at 1,000 QPS/server -> ~7 servers, plan ~10 for headroom and AZ redundancy
```

## Self-Test Questions

1. Why is the web tier easier to scale horizontally than the database tier?
2. Walk through what happens between typing a URL and seeing a page. Where can latency hide?
3. Your DNS record has a 24-hour TTL and your server just died. What went wrong in the design?
4. When would you pick UDP over TCP? Which modern protocol builds on that idea?
5. Design the API for a ride-booking app: which style for mobile clients and which between internal services?
6. A user's cart disappears after refreshing behind a load balancer. Diagnose and fix.
7. Estimate servers needed for 50M DAU at 10 requests/user/day with 2 KB average response. What is the egress bandwidth?
8. A notification bell must update within 2 seconds for 5M users. Compare polling, SSE and WebSockets on cost and complexity.
9. Your WebSocket servers restart during a deploy and 2M clients reconnect at once. What goes wrong and how do you prevent it?

> [!example]- Answer to #7
> 500M req/day / 86,400 = about 5,800 QPS average, about 17,000 QPS at 3x peak. At ~1,000 QPS/server that is about 17 servers, so plan ~25. Egress at peak: 17,000 x 2 KB = about 34 MB/s (about 270 Mbps).

---

---

# Chapter 2 Gateways, Routing and Security

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> In Chapter 1 you learned to scale out by adding servers. Now you learn **how traffic is steered to those servers**, protected, and accelerated before it ever reaches your application code.

**Topics**
1. [Load Balancers](<#1. Load Balancers>) (including Consistent Hashing)
2. [API Gateway and Rate Limiting](<#2. API Gateway and Rate Limiting>)
3. [Authentication and Authorization - Sessions vs JWT](<#3. Authentication and Authorization - Sessions vs JWT>)
4. [OAuth 2.0 and Single Sign-On](<#4. OAuth 2.0 and Single Sign-On>)
5. [CDN Content Delivery Networks](<#5. CDN Content Delivery Networks>)
6. [Reverse Proxy vs Forward Proxy](<#6. Reverse Proxy vs Forward Proxy>)

```mermaid
flowchart LR
    U["User"] --> DNS["DNS - GeoDNS"]
    U --> CDN["CDN Edge"]
    CDN -->|"cache miss"| GW["API Gateway"]
    GW --> LB["Load Balancer"]
    LB --> S1["Service Instance 1"]
    LB --> S2["Service Instance 2"]
    LB --> S3["Service Instance N"]
```

---

# 1. Load Balancers

## 1.1 Core Concept and the "Why"

A **[[Load Balancers|Load Balancer]]** (LB) sits in front of a pool of servers and distributes incoming requests across them.

**Problems it solves**
- **Throughput:** one server can't handle all traffic, so spread it (this is what makes [[Horizontal Scaling]] usable).
- **Availability:** the LB runs **health checks** and stops sending traffic to dead servers, removing the server-level [[Single Point of Failure]].
- **Elasticity:** servers can be added or drained with zero client-visible change; the client only knows the LB's address.
- **Hidden topology:** clients never see private server IPs.

### Layer 4 vs Layer 7

Layers refer to the [[OSI Model]].

| | **L4 Load Balancer** | **L7 Load Balancer** |
|--|----------------------|----------------------|
| Operates on | IP + port ([[TCP]] / [[UDP]]) | Full HTTP request (URL, headers, cookies, body) |
| Decision based on | Connection tuple only | Content: path, host, header, cookie |
| Speed | Very fast, minimal CPU | Slower (parses the request, often terminates TLS) |
| Smart features | Basic | Path routing, A/B testing, canary releases, sticky sessions via cookie, compression, auth |
| Connection handling | Passes the connection through | Terminates the client connection and opens a new one to the backend |
| Examples | AWS NLB, HAProxy (TCP mode), LVS | AWS ALB, Nginx, Envoy, HAProxy (HTTP mode) |

> [!tip] Rule of thumb
> **L4 = fast and dumb.** **L7 = smart and slower.** Big systems usually chain them: **L4 at the edge** (absorbs raw traffic) then **L7 behind it** (routes by content).

### Routing (Balancing) Algorithms

| Algorithm | How it works | Best for | Weakness |
|-----------|--------------|----------|----------|
| **Round Robin** | Rotate through servers in order | Uniform servers and uniform requests | Ignores server load and request cost |
| **Weighted Round Robin** | Bigger servers get more turns | Heterogeneous hardware | Static weights |
| **Least Connections** | Send to server with fewest active connections | Long-lived or uneven requests (WebSockets, uploads) | Needs live connection tracking |
| **Weighted Least Connections** | Least connections adjusted by capacity | Mixed fleets with uneven requests | More state |
| **Least Response Time** | Pick the fastest-responding server | Latency-sensitive apps | Needs continuous measurement |
| **IP Hash** | `hash(client IP) mod N` picks server | Simple stickiness | Reshuffles heavily when N changes (see [[Consistent Hashing]]) |
| **Consistent Hashing** | Hash ring; minimal remapping on changes | Cache servers, stateful backends | Possible uneven load without virtual nodes |
| **Random with Two Choices** | Pick 2 at random, send to the less loaded | Large fleets, low coordination | Slightly approximate |

### Sticky Sessions (Session Affinity)
Routes the same user to the same server (via cookie or IP hash). It is a **band-aid for stateful servers**. Prefer [[Stateless Architecture]] with shared session storage.

### Making the LB itself highly available
The LB is a new SPOF. Fix it with:
- **Active-Passive pair** sharing a **Virtual IP (VIP)** with failover (e.g., keepalived/VRRP).
- **Active-Active** with several LBs behind **DNS round-robin** or **Anycast**.
- **Managed cloud LBs** (internally redundant across AZs).

## 1.2 Diagrams

**L4 vs L7 decision**

```mermaid
flowchart TB
    subgraph L4["Layer 4 - sees IP and port only"]
        C4["Client"] --> LB4["L4 LB"]
        LB4 --> A4["Server A"]
        LB4 --> B4["Server B"]
    end

    subgraph L7["Layer 7 - sees the HTTP request"]
        C7["Client"] --> LB7["L7 LB"]
        LB7 -->|"path /api/*"| API["API Servers"]
        LB7 -->|"path /images/*"| IMG["Image Servers"]
        LB7 -->|"header X-Beta: true"| BETA["Canary Servers"]
    end
```

**Highly available load balancer**

```mermaid
flowchart TB
    DNS["DNS / Anycast"] --> VIP["Virtual IP"]
    VIP --> LBA["LB Active"]
    VIP -.->|"failover"| LBP["LB Passive"]
    LBA <-->|"heartbeat"| LBP
    LBA --> S1["Server 1"]
    LBA --> S2["Server 2"]
    LBA --> S3["Server 3"]
    LBA -.->|"health check"| S1
    LBA -.->|"health check"| S2
    LBA -.->|"health check - FAILED"| S3
```

**Round Robin vs Least Connections**

```mermaid
sequenceDiagram
    participant C as Clients
    participant LB as Load Balancer
    participant A as Server A - 2 active conns
    participant B as Server B - 9 active conns
    Note over LB: Least Connections chooses A
    C->>LB: new request
    LB->>A: forward - fewest connections
    Note over LB: Round Robin would blindly alternate even if B is overloaded
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Load Balancers
>
> | Choice | Pros | Cons |
> |--------|------|------|
> | **L4** | Very high throughput, low latency, protocol-agnostic | No content-based routing |
> | **L7** | Smart routing, TLS termination, caching, WAF integration | More CPU, higher latency, can be a bottleneck |
> | **Hardware LB** (F5) | Extreme performance, ASIC offload | Expensive, vendor lock-in |
> | **Software LB** (Nginx, HAProxy, Envoy) | Cheap, programmable, cloud-native | You manage scaling and HA |
> | **Sticky sessions** | Easy for legacy stateful apps | Uneven load, lost sessions on server failure, hurts scaling |
> | **Client-side LB** (gRPC, service mesh) | No extra hop, no central bottleneck | Logic duplicated in every client, harder to update |

> [!warning] Gotcha
> A single LB adds **latency (~sub-ms to a few ms)** and is itself a capacity limit. At extreme scale, you add **tiers of LBs** (DNS or Anycast, then L4, then L7).

## 1.4 FAANG Interview POV

**How it's tested**
- "Where would you put load balancers in this design?" Answer: between clients and web tier, and **between internal tiers** (web to app, app to DB replicas / cache).
- "L4 or L7 here?" WebSockets/gaming/raw TCP lean L4; path-based microservice routing leans L7.
- "How do you avoid the LB being a SPOF?" (active-passive, VIP, multi-AZ, Anycast).
- "What if one server is slow but not dead?" Health checks only catch dead; use **least response time**, **outlier detection**, and timeouts with [[Circuit Breaker]] (Chapter 5).

**Common gotchas**
- Using Round Robin with **long-lived connections** (WebSockets): connections pile up unevenly; prefer Least Connections.
- Forgetting **connection draining** on deploys (let in-flight requests finish before removing a server).
- Using `hash mod N` for cache routing: adding one node remaps almost everything. Name [[Consistent Hashing]] (Chapter 3).

**Back-of-the-envelope**
- A software L7 LB (Nginx/Envoy) on a modern machine: roughly **10k to 50k+ HTTP requests/sec**; L4 LBs reach **millions of concurrent connections** and tens of Gbps.
- Health check interval 5 to 10 s with 2 to 3 failures means **~10 to 30 s** to detect a dead node. State this when discussing failure recovery.
- LB count: for 100k peak QPS at 25k QPS per L7 LB, you need ~4 active plus 1 to 2 spare, across AZs.

---

## 1.5 Deep Dive - Consistent Hashing

### Core Concept and the "Why"

The naive way to map a key (user ID, cache key, session) to one of N servers is `server = hash(key) mod N`. It works until **N changes**. Add or remove one server and almost every key maps somewhere else: caches go cold all at once, and a database shard layout is destroyed.

**[[Consistent Hashing]]** fixes this. Both servers and keys are hashed onto the same circular space (the **hash ring**, e.g., 0 to 2^32 - 1). A key is stored on the **first server found walking clockwise** from the key's position.

- **Add a server:** it takes over only the keys between itself and its predecessor, about **K/N keys move** (K = total keys).
- **Remove or lose a server:** only its keys move, to the next server clockwise.
- **Virtual nodes (vnodes):** each physical server is placed on the ring **100 to 256 times** under different hashes, so load spreads evenly and a failed server's keys scatter across many survivors instead of crushing one neighbour.
- **Replication:** store each key on the next **R distinct servers** clockwise (Dynamo, Cassandra style).

> [!info] Where it shows up
> Distributed caches (Memcached clients), load balancers needing cache affinity, DynamoDB and Cassandra partitioning, CDN request routing, and [[Sharding]] in Chapter 3.

### Diagrams

```mermaid
flowchart LR
    subgraph RING["Hash ring - walk clockwise to the first server"]
        A(("Server A")) --> B(("Server B")) --> C(("Server C")) --> A
    end
    K1["key1"] -.->|"clockwise"| B
    K2["key2"] -.->|"clockwise"| C
    K3["key3"] -.->|"clockwise"| A
```

```mermaid
flowchart TB
    subgraph MOD["hash mod N - add 1 server"]
        M1["N=4 to N=5"] --> M2["About 80 percent of keys remap - cache goes cold"]
    end
    subgraph CH["Consistent hashing - add 1 server"]
        C1["N=4 to N=5"] --> C2["About 1/5 = 20 percent of keys move - the rest stay put"]
    end
```

### Trade-offs

> [!quote] Trade-offs: Consistent Hashing
>
> | Pros | Cons |
> |------|------|
> | Minimal key movement on scale-out or failure | More complex than `mod N` (ring, vnode map, lookup structure) |
> | Natural fit for replication and elastic clusters | Without vnodes, load is uneven; **hot keys** still overload one node |
> | No central lookup table needed | Membership changes must be propagated (gossip or a coordinator such as [[ZooKeeper]]) |
>
> **Alternatives:** **Rendezvous (HRW) hashing** (simpler, no ring, O(N) lookup), **jump consistent hash** (very fast, but servers can only be added or removed at the end), and **bounded-load consistent hashing** (caps load per node).

### FAANG Interview POV

- **Classic question:** "Why not `hash(key) % N`?" Answer: remapping on resize. Then draw the ring and mention **vnodes**.
- **Follow-ups:** "What if one key is extremely hot?" (consistent hashing doesn't fix hot keys: replicate the key, cache locally, or split it, see Chapter 3.) "How do clients learn the ring?" (gossip, coordinator, or a smart client library.)
- **Numbers:** with 100 to 200 vnodes per node, load imbalance typically falls to a few percent. Adding the 10th node to a 9-node cluster moves **~10 percent** of data.


---

# 2. API Gateway and Rate Limiting

## 2.1 Core Concept and the "Why"

An **[[API Gateway]]** is the **single entry point** for client requests into a backend of many services (especially [[Microservices]]). It handles **cross-cutting concerns** so individual services don't each reimplement them.

**Problem it solves:** with 50 microservices, clients would need 50 addresses, and every service would duplicate auth, rate limiting, logging and TLS. The gateway centralizes these.

**Core responsibilities**
- **Routing / request mapping:** `/orders/*` goes to Order Service, `/users/*` to User Service.
- **Authentication and authorization:** validate API keys, JWT, OAuth2 tokens once at the edge.
- **[[Rate Limiting]]:** protect backends from abuse and overload.
- **SSL/TLS termination:** decrypt HTTPS at the gateway; internal traffic can use plain HTTP or mTLS.
- **Request/response transformation:** protocol translation (REST to gRPC), aggregation.
- **Caching, compression, logging, metrics, tracing.**
- **Circuit breaking, retries, canary routing.**

> [!info] API Gateway vs Load Balancer
> An LB spreads traffic across **identical instances of one service**. A gateway routes across **different services** and applies policy. In practice: `Client -> Gateway -> LB -> service instances`.

### Rate Limiting Algorithms (a very common interview deep dive)

| Algorithm | Idea | Pros | Cons |
|-----------|------|------|------|
| **Token Bucket** | Bucket refills at rate r, holds up to b tokens; each request takes one | Allows bursts, memory-light, widely used (AWS, Stripe) | Two params to tune |
| **Leaky Bucket** | Requests enter a queue drained at a fixed rate | Smooth, constant outflow | Bursts get queued or dropped; stale requests can starve new ones |
| **Fixed Window Counter** | Count per fixed interval (e.g., per minute) | Trivial and cheap | **Boundary burst**: 2x limit across a window edge |
| **Sliding Window Log** | Store each request timestamp | Exact | Memory-heavy |
| **Sliding Window Counter** | Weighted blend of current and previous window | Good accuracy, low memory | Approximate |

**Where counters live:** in a shared fast store such as Redis (with atomic ops or Lua scripts) so limits hold across many gateway nodes. Limit by **user ID, API key, or IP**; respond with **HTTP 429 Too Many Requests** and a `Retry-After` header.

### SSL Termination
The gateway or LB holds the certificate and performs the TLS handshake, then forwards plain HTTP (or re-encrypts with mTLS) to backends. This offloads expensive crypto from app servers and centralizes certificate management.

## 2.2 Diagrams

**Gateway as single entry point**

```mermaid
flowchart LR
    Web["Web"] --> GW
    Mob["Mobile"] --> GW
    Ext["Partner API"] --> GW

    subgraph GWBOX["API Gateway"]
        GW["Routing"] --> TLS["TLS Termination"]
        TLS --> AUTH["AuthN / AuthZ"]
        AUTH --> RL["Rate Limiter"]
        RL --> LOG["Logging and Metrics"]
    end

    LOG --> U["User Service"]
    LOG --> O["Order Service"]
    LOG --> P["Payment Service"]
    RL <--> R[("Redis - counters")]
```

**Token bucket rate limiting flow**

```mermaid
flowchart TD
    REQ["Incoming request"] --> REFILL["Refill tokens based on elapsed time"]
    REFILL --> CHK{"Tokens available?"}
    CHK -->|"Yes"| CONSUME["Consume 1 token"] --> OK["Forward to service"]
    CHK -->|"No"| REJ["Reject: HTTP 429 with Retry-After"]
```

**Fixed window boundary problem**

```mermaid
sequenceDiagram
    participant C as Client
    participant RL as Fixed Window Limiter - 100 per minute
    Note over RL: Window 1 ends at 12:00:59 - Window 2 starts 12:01:00
    C->>RL: 100 requests at 12:00:58 - allowed
    C->>RL: 100 requests at 12:01:01 - allowed
    Note over RL: 200 requests in about 3 seconds - double the intended limit
```

## 2.3 Trade-offs

> [!quote] Trade-offs: API Gateway
>
> | Pros | Cons |
> |------|------|
> | One entry point simplifies clients | **Potential SPOF and bottleneck** (must be scaled and made redundant) |
> | Centralized security, throttling, observability | Extra network hop adds latency (typically a few ms) |
> | Services stay lean | Risk of the gateway becoming a "god component" with business logic |
> | Enables protocol translation and aggregation | More operational complexity and cost |
> | Easier canary / versioning | Config changes affect all traffic: blast radius is large |

> [!quote] Trade-offs: Rate limiting placement
> - **At the gateway:** protects everything uniformly, but is coarse.
> - **In each service:** fine-grained and aware of business context, but duplicated.
> - **Distributed counters (Redis):** accurate across nodes, but add latency and a dependency. **Local in-memory limits** are faster but approximate (each node sees only its share).
> - **Fail-open vs fail-closed:** if the limiter store is down, allow traffic (availability) or block (safety)? State your choice.

## 2.4 FAANG Interview POV

**How it's tested**
- "Design a rate limiter" is a **standalone classic question**. Cover algorithm choice, distributed counters, race conditions (atomic Redis ops), per-user vs per-IP, and response codes.
- "Where does authentication happen?" Typically at the gateway (token validation), with services doing authorization for fine-grained rules.
- "Gateway vs service mesh?" The gateway handles **north-south** traffic (client to cluster); a mesh handles **east-west** (service to service).

**Common gotchas**
- Forgetting the **race condition** on read-then-write counters across nodes. Use atomic `INCR` or a Lua script.
- Putting business logic in the gateway.
- Forgetting the gateway itself must be **horizontally scaled behind an LB**.
- Rate limiting by IP only: users behind a corporate NAT share one IP; mobile IPs change. Combine with user/API key.

**Back-of-the-envelope**
- Redis can handle roughly **100k+ simple ops/sec per node**, so a token bucket costing 1 to 2 ops/request supports tens of thousands of limited requests/sec per shard.
- Token bucket memory: ~ tens of bytes per user. For **10M users x 50 bytes = 500 MB**: easily fits in a Redis cluster.
- Gateway overhead budget: **1 to 5 ms** added latency; validate JWTs locally (public key) instead of calling an auth service on every request.

---

# 3. Authentication and Authorization - Sessions vs JWT

## 3.1 Core Concept and the "Why"

- **[[Authentication]] (AuthN):** *Who are you?* Proving identity (password, MFA, biometrics, token).
- **[[Authorization]] (AuthZ):** *What are you allowed to do?* Permissions, checked **after** identity is known.
  - **RBAC** (role-based): user has roles (admin, editor), roles have permissions.
  - **ABAC** (attribute-based): rules over attributes (department, region, time).
  - **ACL**: per-resource lists of who may do what (e.g., Google Drive sharing).

HTTP is **stateless**: the server forgets you between requests. So after login, every request must carry **proof** of who you are. There are two main designs.

### Session-based (stateful) authentication
1. User logs in with credentials.
2. Server creates a **session** record (user ID, roles, expiry) in a **session store** (usually [[Redis]]) and returns a random **session ID** in a cookie.
3. Every request sends the cookie; the server **looks up** the session.

**Solves:** simple, immediate revocation (delete the session). **Scaling issue:** every request hits a shared store, and that store is on the critical path (see [[Stateless Architecture]]).

### Token-based authentication with JWT (stateless)
A **[[JWT]]** (JSON Web Token) is a signed, self-contained token: `header.payload.signature` (each part base64url-encoded).

- **Header:** algorithm (`HS256` shared secret, `RS256`/`ES256` private/public key) and token type.
- **Payload (claims):** `sub` (user ID), `iat`, `exp`, `iss`, `aud`, roles/scopes.
- **Signature:** proves the token wasn't altered. **It is signed, not encrypted: anyone can read the payload**, so never put secrets in it.

Any service holding the **public key** can verify a JWT **without calling the auth server or a database**. This is why JWT fits [[Microservices]] and gateways.

**The revocation problem:** a valid JWT works until it expires, even if the user logs out or is banned. Standard fixes:
- **Short-lived access token** (5 to 15 min) **+ long-lived refresh token** (days, stored server-side and revocable).
- A **denylist** of revoked token IDs (`jti`) in Redis (re-introduces a lookup, but only needs to hold unexpired revoked tokens).
- Rotate refresh tokens on every use and detect reuse.

**Where to store tokens in browsers**
| Storage | Protects against | Vulnerable to |
|---------|------------------|---------------|
| `HttpOnly; Secure; SameSite` cookie | XSS token theft | CSRF (mitigate with `SameSite` and CSRF tokens) |
| `localStorage` | CSRF | **XSS** (any injected script can read it) |

## 3.2 Diagrams

**Session-based flow**

```mermaid
sequenceDiagram
    participant U as User Browser
    participant S as App Server
    participant R as Session Store - Redis
    U->>S: POST /login with credentials
    S->>R: SET session:abc123 to user 42 with TTL
    S-->>U: Set-Cookie sessionId=abc123
    U->>S: GET /orders with cookie abc123
    S->>R: GET session:abc123
    R-->>S: user 42, roles
    S-->>U: 200 orders
    U->>S: POST /logout
    S->>R: DEL session:abc123
```

**JWT flow validated at the gateway**

```mermaid
sequenceDiagram
    participant U as Client
    participant A as Auth Service
    participant G as API Gateway
    participant O as Order Service
    U->>A: POST /login
    A-->>U: access token 15 min and refresh token 7 days
    U->>G: GET /orders with Bearer access token
    Note over G: verify signature and exp locally using the public key
    G->>O: forward request with user id and roles headers
    O-->>G: 200
    G-->>U: 200
    Note over U,A: when the access token expires
    U->>A: POST /refresh with refresh token
    A-->>U: new access token and rotated refresh token
```

**Anatomy of a JWT**

```mermaid
flowchart LR
    H["Header: alg RS256, typ JWT"] --- P["Payload: sub 42, role admin, exp 1760000000"] --- SG["Signature: sign over header.payload with private key"]
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Session vs JWT
>
> | Dimension | **Session (server-side)** | **JWT (stateless token)** |
> |-----------|---------------------------|---------------------------|
> | State | Server stores state | Client carries state |
> | Per-request cost | Store lookup (about 1 ms Redis) | Signature check (microseconds, no network) |
> | Revocation / logout | **Instant** | Hard until expiry (needs denylist or short TTL) |
> | Scaling | Needs shared, highly available session store | Scales trivially across services and regions |
> | Size on the wire | Tiny cookie (about 32 bytes) | Large (**about 500 B to 1 KB or more**), sent on every request |
> | Stale permissions | Always current | Stale until token refresh |
> | Best for | Monolith web apps, strict revocation needs | Microservices, mobile APIs, cross-domain and cross-service auth |

> [!warning] Common JWT security mistakes
> Accepting `alg: none`; using a weak `HS256` secret; not validating `exp`, `iss`, `aud`; storing tokens in `localStorage`; putting sensitive data in the payload; very long-lived access tokens.

> [!tip] Passwords
> Never store plaintext or fast hashes. Use a slow salted hash (**bcrypt, scrypt, Argon2**), add rate limiting on login and offer MFA.

## 3.4 FAANG Interview POV

**How it's tested**
- "How does login work in your design?" Give the concrete flow: credentials, token issuance, where validation happens (gateway), how refresh and logout work.
- "How do you log a user out with JWT?" Short TTL + revocable refresh token + optional `jti` denylist.
- "Session vs JWT?" Present the trade-off, then pick based on the system (**JWT for microservices/mobile; sessions when instant revocation matters**). Mention that many large systems use **opaque tokens + introspection** or hybrid designs.

**Common gotchas**
- Claiming JWT is "always better because stateless" without discussing revocation.
- Forgetting that **permission changes lag** until the token refreshes.
- Authorizing only at the gateway: services still need **fine-grained authorization** (can *this* user edit *this* document?).
- Forgetting **key rotation** (publish keys via a JWKS endpoint, use `kid`).

**Back-of-the-envelope**
- RS256 verification costs on the order of **tens to a hundred microseconds** per token; a single core can verify **10k+ tokens/sec**.
- Session store sizing: **10M active sessions x 200 bytes = 2 GB**, easily one Redis node (replicate for HA).
- Token overhead: a 1 KB JWT at **50k QPS = 50 MB/s (400 Mbps)** of extra request bandwidth. Keep claims lean.

---

# 4. OAuth 2.0 and Single Sign-On

## 4.1 Core Concept and the "Why"

**The problem:** "Let this photo-printing app read my Google Photos" must not require giving the app your Google password. And "log in once, access many company apps" shouldn't mean 30 separate passwords.

### [[OAuth 2.0]] (delegated authorization)
OAuth 2.0 lets a user **grant a third-party app limited access** to their resources **without sharing credentials**, by issuing **scoped, time-limited access tokens**.

**Four roles**
- **Resource Owner:** the user.
- **Client:** the app wanting access.
- **Authorization Server:** authenticates the user and issues tokens (e.g., Google accounts).
- **Resource Server:** the API holding the data (e.g., Google Photos API).

**Common grant types**
| Grant | Use |
|-------|-----|
| **Authorization Code + PKCE** | Web, mobile and SPA user logins. The modern default. |
| **Client Credentials** | Service-to-service (machine, no user). |
| **Refresh Token** | Obtain new access tokens without re-login. |
| ~~Implicit~~ and ~~Password~~ | **Deprecated** (insecure); avoid. |

### [[OpenID Connect]] (OIDC): authentication on top of OAuth
OAuth 2.0 alone answers "what can this app access?", **not** "who is this user?". OIDC adds an **ID token** (a JWT containing the user's identity) and a `/userinfo` endpoint. "Sign in with Google" is OIDC.

### [[SSO]] (Single Sign-On)
One central **Identity Provider (IdP)** (Okta, Azure AD, Google) authenticates the user once; many **Service Providers (SPs)** trust the IdP's assertions. Protocols: **SAML 2.0** (XML, enterprise legacy) and **OIDC** (JSON/JWT, modern). Benefits: one place for MFA, one off-boarding switch, fewer passwords.

## 4.2 Diagrams

**Authorization Code flow with PKCE**

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client App
    participant AS as Authorization Server
    participant RS as Resource Server
    U->>C: Click Sign in with Google
    C->>AS: Redirect with client_id, scope, state, code_challenge
    AS->>U: Login and consent screen
    U->>AS: Approve
    AS-->>C: Redirect back with authorization code and state
    C->>AS: Exchange code with code_verifier
    AS-->>C: access token, refresh token, ID token
    C->>RS: API call with Bearer access token
    RS-->>C: Protected data
```

**SSO across applications**

```mermaid
flowchart TB
    U["Employee"] -->|"1. visits app"| APP1["App 1 - Service Provider"]
    APP1 -->|"2. redirect, not logged in"| IDP["Identity Provider - Okta or Azure AD"]
    U -->|"3. logs in once with MFA"| IDP
    IDP -->|"4. signed assertion or ID token"| APP1
    U -->|"5. visits app 2"| APP2["App 2 - Service Provider"]
    APP2 -->|"6. redirect"| IDP
    IDP -->|"7. already logged in: instant token"| APP2
```

## 4.3 Trade-offs

> [!quote] Trade-offs: OAuth 2.0 / SSO
>
> | Pros | Cons |
> |------|------|
> | Users never share passwords with third parties | Complex flows; many ways to misconfigure |
> | Scoped, revocable, time-limited access | Dependence on the IdP: **IdP outage = nobody logs in** |
> | Centralized MFA, audit, off-boarding (SSO) | Token theft risk; redirect URI and CSRF (`state`) pitfalls |
> | Standard protocols, wide ecosystem | SAML is heavy; OAuth alone is not authentication |

## 4.4 FAANG Interview POV

**How it's tested**
- "Design login with Google" or "let third-party developers access our API": walk the **authorization code flow** and name the roles.
- "OAuth vs OIDC?" OAuth = authorization (access tokens); OIDC = authentication (ID token) built on OAuth.
- "Service-to-service auth?" **Client Credentials** or **mTLS** (also used in [[Microservices]] meshes).

**Common gotchas**
- Saying "OAuth is for authentication" (a classic red flag).
- Forgetting **PKCE** for mobile/SPA, the **`state`** parameter (CSRF), and strict **redirect URI** matching.
- Using the access token as proof of identity instead of the ID token.

**Back-of-the-envelope**
- Typical access-token TTL: **minutes to 1 hour**; refresh tokens: **days to months**.
- Auth-server load: **login QPS is far lower than API QPS** (users log in rarely, call APIs constantly), but refresh-token traffic spikes when many short-lived tokens expire together, so add jitter to expiries.

---

# 5. CDN Content Delivery Networks

## 3.1 Core Concept and the "Why"

A **[[CDN]]** is a globally distributed network of **edge servers (Points of Presence, PoPs)** that cache content close to users.

**Problem it solves:** physics. A user in Mumbai fetching from a server in Virginia pays ~200 ms RTT per round trip, repeatedly, plus congestion. A CDN serves cached copies from a nearby PoP (~10 to 30 ms) and **offloads the origin**, so your servers see only a small fraction of traffic.

**What gets cached:** static assets (images, JS, CSS, fonts, video segments), downloads, and increasingly cacheable API responses. Dynamic or personalized content usually isn't cached (though CDNs still speed it up through persistent connections and optimized routes).

### How edge caching works
1. Browser resolves the domain via [[DNS]]; the CDN returns the **nearest PoP** (GeoDNS or Anycast).
2. Edge checks its cache: **HIT** returns immediately; **MISS** fetches from origin (or a mid-tier cache), stores the copy, then serves it.
3. Objects expire based on **TTL** from `Cache-Control` headers (`max-age`, `s-maxage`, `stale-while-revalidate`).

### Push vs Pull CDN

| | **Pull CDN** | **Push CDN** |
|--|--------------|--------------|
| Who loads content | CDN fetches from origin **on first request** (lazy) | **You upload** content to the CDN proactively |
| First-request latency | Slower (cache miss pays origin trip) | Fast from the start |
| Origin load | Spikes on cold cache | Low |
| Management effort | **Low**: just set cache headers | Higher: you manage uploads and invalidation |
| Storage use | Only popular content cached | Everything you push, even if never requested |
| Best for | Large sites with many assets and varied popularity | Small, rarely-changing catalogs; large known releases (game patch, new episode, software download) |

> [!tip] Interview framing
> **Pull** is the default for most websites. **Push** shines for **predictable big launches** (Netflix pre-positions a new season on edge caches overnight).

### Cache invalidation and versioning
- **TTL expiry:** simplest.
- **Purge/invalidate** by URL or tag: works but slow and sometimes costly.
- **Versioned/fingerprinted filenames** (`app.8f3a2c.js`): the best practice. Cache forever (`max-age=31536000, immutable`); a new deploy uses a new URL, so no purge needed.

### Other CDN features
- **Origin shield / tiered caching:** a mid-tier cache that collapses misses from many PoPs into one origin fetch, preventing a [[Cache Stampede]] on the origin.
- **TLS termination at the edge**, DDoS absorption, WAF, image optimization, edge compute (Lambda@Edge, Workers).

## 3.2 Diagrams

**Request flow: hit vs miss**

```mermaid
sequenceDiagram
    participant U as User - Mumbai
    participant E as Edge PoP - Mumbai
    participant S as Origin Shield
    participant O as Origin - Virginia

    U->>E: GET /logo.png
    alt Cache HIT
        E-->>U: 200 from cache - about 20 ms
    else Cache MISS
        E->>S: fetch /logo.png
        alt Shield HIT
            S-->>E: object
        else Shield MISS
            S->>O: fetch /logo.png
            O-->>S: object with Cache-Control
            S-->>E: object
        end
        E-->>U: 200 and stored in cache
    end
```

**Push vs Pull**

```mermaid
flowchart LR
    subgraph PULL["Pull CDN - lazy"]
        UP["User"] --> EP["Edge"]
        EP -->|"miss: fetch on demand"| OP["Origin"]
    end
    subgraph PUSH["Push CDN - proactive"]
        OPU["Origin / Publisher"] -->|"upload ahead of time"| EPU["Edge"]
        UPU["User"] --> EPU
    end
```

**CDN in the architecture**

```mermaid
flowchart TB
    U1["User - Asia"] --> E1["Edge Asia"]
    U2["User - Europe"] --> E2["Edge Europe"]
    U3["User - US"] --> E3["Edge US"]
    E1 --> SH["Origin Shield"]
    E2 --> SH
    E3 --> SH
    SH --> ORIG["Origin: App + Object Storage"]
```

## 3.3 Trade-offs

> [!quote] Trade-offs: CDN
>
> | Pros | Cons |
> |------|------|
> | Large latency reduction for global users | **Stale content** if invalidation is poor |
> | Offloads origin (often 90 to 99 percent of static traffic) | Cost: per-GB egress and per-request fees |
> | Absorbs traffic spikes and DDoS | Cache invalidation is slow and hard |
> | Improves availability (serve stale if origin is down) | Adds a dependency; debugging "which layer served this?" is harder |
> | Cheaper than scaling the origin for static assets | Not helpful for highly personalized or uncacheable data |

> [!quote] Trade-offs: TTL length
> **Long TTL** gives high hit ratio and low cost but staleness risk. **Short TTL** gives freshness but more origin load. Mitigate with **fingerprinted URLs** (long TTL, no staleness) and `stale-while-revalidate`.

> [!warning] Security gotcha
> Never cache **personalized or authenticated responses** in a shared cache (e.g., `Cache-Control: private` or `no-store`). Leaking one user's data to another is a classic bug.

## 3.4 FAANG Interview POV

**How it's tested**
- Appears in almost every **read-heavy** design (YouTube, Netflix, Instagram, news sites). Mention it **proactively** for images and video.
- "How do you update a cached asset immediately?" Answer: versioned URLs (preferred) or an invalidation API.
- "Push or pull for Netflix?" Mostly **push/pre-position** during off-peak hours for popular titles (Netflix's own CDN, **Open Connect**), pull for the long tail.

**Common gotchas**
- Putting **video streaming through your app servers** instead of the CDN.
- Ignoring the **cache hit ratio**: the metric that determines whether your origin survives. Target **>90 percent** for static content.
- Forgetting **cache key design** (query strings, headers like `Accept-Language`, cookies can fragment the cache).
- Thundering herd on a popular object after expiry: use origin shield and request coalescing.

**Back-of-the-envelope**
- Edge latency: **~10 to 50 ms** vs 100 to 300 ms from a distant origin.
- Origin offload: with a 95 percent hit ratio, origin traffic drops **20x**. Example: 100 Gbps of user traffic, so only **~5 Gbps** reaches the origin.
- Bandwidth sizing: 1M concurrent streams x 5 Mbps = **5 Tbps**. This is impossible from one origin, so it must be CDN-served.
- Rough cost intuition: CDN egress is priced per GB, so egress cost often dominates media-system bills. Mention it.

---

# 6. Reverse Proxy vs Forward Proxy

## 4.1 Core Concept and the "Why"

A **proxy** is an intermediary that forwards requests on behalf of someone else. The key question is **whose behalf**.

### Forward Proxy: acts on behalf of the **client**
Sits in front of clients and forwards their outbound requests to the internet. The destination server sees the proxy's IP, not the client's.

**Problems it solves / uses**
- **Anonymity and privacy** (hide client IP), VPN-like behavior.
- **Access control and content filtering** (corporate networks, schools).
- **Caching** shared downloads for many clients.
- **Bypassing geo-restrictions** and egress logging or auditing.

### Reverse Proxy: acts on behalf of the **server**
Sits in front of servers and receives client requests, then forwards them to the right backend. Clients see only the proxy.

**Problems it solves / uses**
- **[[Load Balancers|Load balancing]]** across backends.
- **TLS termination**, compression, **caching** (e.g., Nginx, Varnish).
- **Security:** hides backend topology, WAF, DDoS shielding, request filtering.
- **Single entry point** and routing (basis for API gateways and CDNs).

> [!info] The big insight
> **Load Balancer, API Gateway and CDN edge are all specialized reverse proxies.** A reverse proxy is the general building block. The difference is the feature set and where they sit.

| | **Forward Proxy** | **Reverse Proxy** |
|--|-------------------|-------------------|
| Represents | Client(s) | Server(s) |
| Hides | Client identity from the server | Server identity from the client |
| Who configures it | Client or client's network | Server owner |
| Typical use | Filtering, anonymity, egress control | LB, TLS termination, caching, security |
| Examples | Squid, corporate proxy, VPN | Nginx, HAProxy, Envoy, Cloudflare |

*Also know:* a **transparent proxy** intercepts traffic without client configuration, and a **service mesh sidecar** (Envoy) is a reverse/forward proxy pair per service.

## 4.2 Diagrams

```mermaid
flowchart LR
    subgraph FWD["Forward Proxy - protects and represents clients"]
        C1["Client A"] --> FP["Forward Proxy"]
        C2["Client B"] --> FP
        FP --> WEB1["Internet Server 1"]
        FP --> WEB2["Internet Server 2"]
    end
```

```mermaid
flowchart LR
    subgraph REV["Reverse Proxy - protects and represents servers"]
        IC1["Client A"] --> RP["Reverse Proxy"]
        IC2["Client B"] --> RP
        RP --> B1["Backend 1"]
        RP --> B2["Backend 2"]
        RP --> B3["Backend 3"]
    end
```

**Where the pieces sit together**

```mermaid
flowchart LR
    Client --> FP["Forward Proxy - optional, corporate"]
    FP --> Net(("Internet"))
    Net --> CDN["CDN Edge - reverse proxy"]
    CDN --> GW["API Gateway - reverse proxy"]
    GW --> LB["Load Balancer - reverse proxy"]
    LB --> SVC["Services"]
```

## 4.3 Trade-offs

> [!quote] Trade-offs: Reverse Proxy
>
> | Pros | Cons |
> |------|------|
> | Centralizes TLS, caching, security | Additional hop and latency |
> | Hides and protects backends | Potential SPOF or bottleneck (needs redundancy) |
> | Enables zero-downtime deploys and routing | Misconfiguration affects all traffic |
> | Offloads work from app servers | Another component to monitor and scale |

> [!quote] Trade-offs: Forward Proxy
> Gives control and privacy for clients, but adds a central choke point, can break end-to-end TLS (if inspecting traffic) and raises trust and privacy concerns for whoever runs it.

## 4.4 FAANG Interview POV

**How it's tested**
- Usually a **conceptual check**: "What's the difference between a forward and a reverse proxy?" The crisp answer: *"A forward proxy hides the client; a reverse proxy hides the server."*
- Follow-up: "Is a load balancer a reverse proxy?" Yes, a reverse proxy specialized for distribution.
- Used in system design to justify **TLS termination, caching layers, and hiding internal services**.

**Common gotchas**
- Confusing the two because both are "in the middle". Anchor on **who it protects**.
- Forgetting the proxy's **real-client-IP** issue: the backend sees the proxy's IP. Use `X-Forwarded-For` / `Forwarded` headers (and trust them only from your own proxies).
- Forgetting proxy **timeouts and max body size** limits causing mysterious 502/504 errors.

**Back-of-the-envelope**
- An Nginx reverse proxy typically adds **<1 ms** and can serve tens of thousands of req/sec per core-set; cached responses can reach **100k+ req/sec** on good hardware.
- Cacheable responses at the proxy (e.g., Varnish) can reduce backend load by **50 to 90 percent** for read-heavy pages.

---

# Chapter 2 Summary

```mermaid
mindmap
  root((Traffic Routing))
    Load Balancer
      L4 fast, IP and port
      L7 smart, HTTP aware
      Round Robin
      Least Connections
      Consistent Hashing
      HA via VIP and Anycast
    API Gateway
      Single entry point
      AuthN and AuthZ
      Rate limiting
      TLS termination
    CDN
      Edge PoPs
      Pull lazy
      Push proactive
      Fingerprinted URLs
      Origin shield
    Security
      Session vs JWT
      OAuth2 and OIDC
      SSO
    Proxies
      Forward hides client
      Reverse hides server
```

> [!tip] Ten-second recall
> - **L4 = speed, L7 = intelligence**; chain them. **Least Connections** for long-lived connections.
> - **Gateway** = auth + rate limit + TLS + routing; counters live in **Redis**; **token bucket** is the go-to.
> - **CDN**: pull by default, push for predictable launches; **fingerprint URLs** instead of purging.
> - **Forward proxy hides the client, reverse proxy hides the server**; LB, gateway and CDN are all reverse proxies.
> - **Consistent hashing** moves only ~K/N keys on resize; use **vnodes** to even out load.
> - **Session** = server state, easy revocation. **JWT** = stateless, scales, hard to revoke (short TTL + refresh token).
> - **OAuth 2.0** = delegated authorization; **OIDC** = authentication on top; **SSO** = one IdP, many apps.

## Back-of-the-Envelope Additions

```text
Edge (CDN) latency       ~ 10-50 ms      vs distant origin 100-300 ms
CDN hit ratio target     ~ 90-99 %       origin traffic = (1 - hit ratio) x total
Software L7 LB           ~ 10k-50k+ RPS per node
L4 LB                    ~ millions of concurrent connections
Redis                    ~ 100k+ ops/sec per node
Health-check detection   ~ interval x failures = 10-30 s

Example: 2M concurrent video viewers x 4 Mbps = 8 Tbps -> only feasible via CDN
         95% hit ratio -> origin sees 0.4 Tbps
```

## Self-Test Questions

1. Why might you chain an L4 LB in front of L7 LBs?
2. WebSocket chat servers become unbalanced under Round Robin. Why, and what do you change?
3. Design a rate limiter for 100 req/min per user across 20 gateway nodes. Which algorithm, where is state stored, what if Redis goes down?
4. Explain the fixed-window boundary problem and one fix.
5. A CSS file was updated but users still see the old design. Diagnose the cache layers and give the best-practice fix.
6. Push or pull CDN for a streaming service releasing a new season tomorrow? Justify.
7. How is an API gateway different from a load balancer and from a reverse proxy?
8. Your backend logs show every request from one IP. What happened and how do you fix it?
9. Why does `hash(key) mod N` fail when you add a server, and how does a hash ring fix it? What are vnodes for?
10. Compare session cookies and JWT for a microservices app. How do you log a user out of a JWT system?
11. Walk through the OAuth 2.0 authorization code flow with PKCE. What does OIDC add?
12. Why is "OAuth is authentication" wrong?

> [!example]- Answers to #3 and #8
> **#3:** Token bucket or sliding window counter; counters in a Redis cluster using atomic Lua/INCR keyed by `user_id`; return 429 + `Retry-After`; on Redis failure choose **fail-open** for availability (with a coarse local in-memory fallback limit) unless it is a security-critical endpoint.
> **#8:** The backend sees the reverse proxy/LB IP. Configure the proxy to pass `X-Forwarded-For`, and have the app trust that header only from known proxy IPs.

---

# Chapter 3 The Data Layer - Databases and Blob Storage

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> Almost every system design is, at its heart, a **data design**. This chapter teaches you what to store where, how to keep it correct, how to keep it available, and how to split it when one machine is not enough.

**Topics**
1. [SQL vs NoSQL Databases](<#1. SQL vs NoSQL Databases>)
2. [Storage Types - Blob, Block and File](<#2. Storage Types - Blob, Block and File>)
3. [CAP and PACELC Theorems](<#3. CAP and PACELC Theorems>)
4. [Database Replication](<#4. Database Replication>)
5. [Partitioning and Sharding](<#5. Partitioning and Sharding>)
6. [Distributed ID Generation](<#6. Distributed ID Generation>)

```mermaid
flowchart LR
    APP["App Servers"] --> CACHE[("Cache")]
    APP --> ROUTER["Shard Router"]
    ROUTER --> S1[("Shard 1 Primary")]
    ROUTER --> S2[("Shard 2 Primary")]
    S1 -->|"replication"| S1R[("Shard 1 Replicas")]
    S2 -->|"replication"| S2R[("Shard 2 Replicas")]
    APP --> BLOB[("Blob Storage - S3")]
```

---

# 1. SQL vs NoSQL Databases

## 1.1 Core Concept and the "Why"

### Relational (SQL) databases
Data lives in **tables** (rows and columns) with a fixed **schema**; tables relate via **foreign keys**; you query with **SQL** including **joins**. Examples: PostgreSQL, MySQL, Oracle, SQL Server.

Their superpower is **[[ACID]] transactions**:
- **Atomicity:** all steps of a transaction happen or none do.
- **Consistency:** the database moves from one valid state to another (constraints hold).
- **Isolation:** concurrent transactions don't see each other's half-finished work.
- **Durability:** once committed, data survives crashes (via the write-ahead log).

**Problem it solves:** correctness for structured, related data (payments, orders, inventory, accounts). **Scaling limit:** joins and strong transactions are hard to spread across many machines, so SQL scales **vertically and via read replicas first**, then [[Sharding]].

**Isolation levels (know the names)**

| Level | Prevents | Still allows |
|-------|----------|--------------|
| Read Committed | Dirty reads | Non-repeatable reads, phantoms |
| Repeatable Read | + Non-repeatable reads | Phantoms (DB-dependent) |
| Serializable | Everything: acts as if transactions ran one at a time | Lowest throughput |

### Non-relational (NoSQL) databases
A family built for **horizontal scale, flexible schema, and specific access patterns**, usually trading joins and multi-row transactions for scale and speed. Most follow **[[BASE]]**: *Basically Available, Soft state, Eventually consistent.*

| Type | Data model | Examples | Best for | Weak at |
|------|-----------|----------|----------|---------|
| **Key-Value** | `key -> opaque value` | Redis, DynamoDB, Memcached | Sessions, caching, carts, feature flags, counters | Querying by value, relationships |
| **Document** | `key -> JSON document` | MongoDB, Firestore, Couchbase | Catalogs, user profiles, CMS, varied schemas | Many-to-many relations, multi-document transactions (improving) |
| **Wide-Column** | Rows with dynamic column families, sorted by key | Cassandra, HBase, Bigtable | Huge write throughput, time-series, messaging, IoT | Ad-hoc queries, joins; you must design tables per query |
| **Graph** | Nodes and edges | Neo4j, Amazon Neptune | Social graphs, recommendations, fraud rings, knowledge graphs | Bulk analytics, horizontal sharding |

*Also know:* **Search engines** (Elasticsearch, Chapter 4), **time-series DBs** (InfluxDB, Prometheus), **NewSQL** (Spanner, CockroachDB: SQL + ACID + horizontal scale), and **data warehouses** (Snowflake, BigQuery) for analytics (OLAP vs OLTP).

### How databases store data: B-Tree vs LSM-Tree (a favorite deep dive)

- **B-Tree** (Postgres, MySQL InnoDB): data in sorted pages updated in place. **Fast reads**, moderate writes (random I/O).
- **LSM-Tree** (Cassandra, RocksDB, HBase): writes go to a **write-ahead log + in-memory memtable**, flushed as immutable sorted **SSTables**, merged by background **compaction**. **Very fast writes** (sequential I/O), reads may check several files (helped by **Bloom filters**).

**Indexes:** a secondary structure that makes lookups fast at the cost of **slower writes and more storage**. Index what you filter and sort on; every extra index taxes every write.

**Normalization vs denormalization:** normalize (no duplication, many joins) for correctness; **denormalize** (duplicate data, fewer joins) for read speed, which is the usual move in NoSQL and at scale.

## 1.2 Diagrams

```mermaid
flowchart TB
    NOSQL["NoSQL families"] --> KV["Key-Value - Redis, DynamoDB"]
    NOSQL --> DOC["Document - MongoDB, Firestore"]
    NOSQL --> COL["Wide-Column - Cassandra, HBase, Bigtable"]
    NOSQL --> GR["Graph - Neo4j, Neptune"]
```

**LSM-Tree write and read path**

```mermaid
flowchart LR
    W["Write"] --> WAL["WAL on disk - durability"]
    W --> MEM["Memtable in RAM"]
    MEM -->|"flush when full"| L0["SSTable L0 - immutable"]
    L0 -->|"background compaction"| L1["SSTables L1 and deeper"]
    R["Read"] --> MEM
    R --> BF["Bloom filter - skip files that cannot match"]
    BF --> L0
    BF --> L1
```

**Choosing a database**

```mermaid
flowchart TD
    Q["What does the data look like?"] --> A{"Need multi-row ACID transactions and joins?"}
    A -->|"Yes"| SQL["SQL - Postgres or MySQL"]
    A -->|"No"| B{"Main access pattern?"}
    B -->|"Lookup by key, very low latency"| KV["Key-Value"]
    B -->|"Flexible nested objects"| DOC["Document"]
    B -->|"Massive writes, time-ordered, scale-out"| WC["Wide-Column"]
    B -->|"Relationships are the query"| G["Graph"]
```

## 1.3 Trade-offs

> [!quote] Trade-offs: SQL vs NoSQL
>
> | Dimension | **SQL** | **NoSQL** |
> |-----------|---------|-----------|
> | Schema | Rigid, enforced | Flexible, enforced by the app |
> | Transactions and joins | **Strong** | Limited or none (varies) |
> | Horizontal scaling | Hard (needs sharding) | **Designed for it** |
> | Consistency | Strong by default | Often eventual (tunable) |
> | Query flexibility | **Ad-hoc queries** | Query-by-design; hard to add new access patterns later |
> | Write throughput | Good (single primary limit) | **Excellent** (especially LSM-based) |
> | Maturity and tooling | Decades | Varies |

> [!tip] The honest answer in interviews
> **"Default to SQL unless a specific requirement pushes you away."** Reasons to leave SQL: massive write volume, flexible or evolving schema, simple key-based access at huge scale, geo-distributed low-latency writes. Real systems use **[[Polyglot Persistence]]**: SQL for payments, Redis for sessions, Cassandra for messages, Elasticsearch for search, S3 for media.

## 1.4 FAANG Interview POV

**How it's tested**
- Every design requires you to **justify the database choice from the access patterns** (read/write ratio, query types, consistency needs, data size), not from brand loyalty.
- "Why not just use MongoDB / Postgres for everything?" Be ready to argue both sides.

**Common gotchas**
- Claiming "NoSQL scales, SQL doesn't." SQL scales very far with replicas, caching and sharding (Instagram and Shopify ran huge sharded MySQL/Postgres).
- Using NoSQL for **money or inventory** without a plan for transactions.
- Over-indexing, or designing a Cassandra schema without knowing the queries first.
- Forgetting that **eventual consistency leaks into the UX** ("I posted but can't see it").

**Back-of-the-envelope**
- A well-tuned single relational node: roughly **thousands to tens of thousands of simple queries/sec** and **hundreds to a few thousand writes/sec**, with data sizes up to **low TBs** before sharding discussions begin.
- Redis: **100k+ ops/sec per node**, sub-millisecond latency, data limited by RAM.
- Cassandra: **tens of thousands of writes/sec per node**; scales linearly by adding nodes.
- Row-size math: **1 billion rows x 1 KB = 1 TB** (before indexes and replication factor of 3, so plan ~3 TB+).

---

# 2. Storage Types - Blob, Block and File

## 2.1 Core Concept and the "Why"

Databases are bad at storing big binary files (videos, images, backups): rows bloat, backups slow down, and per-GB cost is high. Systems therefore use dedicated **storage types**.

| | **[[Block Storage]]** | **File Storage** | **[[Blob Storage]] / Object Storage** |
|--|--|--|--|
| Abstraction | Raw fixed-size blocks, like a disk | Hierarchy of files and folders (POSIX) | Flat namespace of **objects** (data + metadata) addressed by key |
| Access | Mounted by one VM as a disk; OS formats it | Network share (NFS, SMB) shared by many | **HTTP API** (`PUT/GET`), no mounting |
| Latency | **Lowest** (sub-ms to ms) | Low to medium | Higher (tens of ms) |
| Scalability | Limited per volume | Limited | **Practically unlimited** |
| Mutability | In-place edits | In-place edits | **Immutable objects** (replace whole object) |
| Cost per GB | Highest | Medium | **Lowest** |
| Examples | AWS EBS, GCP Persistent Disk | AWS EFS, NFS, Azure Files | **AWS S3, Google Cloud Storage, Azure Blob** |
| Best for | Database volumes, boot disks, low-latency I/O | Shared content, home directories, legacy apps | Images, video, backups, logs, data lakes, static sites |

### How object storage works (S3)
- **Buckets** hold **objects**; each has a key, bytes, and metadata. Typical max object size is **5 TB**; use **multipart upload** (parallel chunks, resumable) for anything large.
- **Durability of 11 nines (99.999999999%)** achieved by **replicating or erasure-coding across multiple AZs**. Standard availability is about 99.99%.
- **Storage classes** trade retrieval cost and speed for price: Standard, Infrequent Access, Glacier/Archive. **Lifecycle rules** move old data automatically.
- **Metadata separation:** keep searchable metadata (owner, size, tags, S3 key) in a **database**, and the heavy bytes in blob storage. Store only the **key/URL** in your DB.
- **Pre-signed URLs:** the server generates a time-limited URL so the **client uploads or downloads directly to/from S3**. App servers never carry the bytes.
- Pair with a [[CDN]] for downloads.

## 2.2 Diagrams

```mermaid
flowchart LR
    subgraph BLOCK["Block Storage"]
        VM1["One VM"] --- VOL[("Volume - disk")]
    end
    subgraph FILE["File Storage"]
        VMA["VM A"] --- NFS[("Shared file system")]
        VMB["VM B"] --- NFS
        VMC["VM C"] --- NFS
    end
    subgraph OBJ["Object Storage"]
        CL["Any client over HTTP"] --- BKT[("Bucket: key to object")]
    end
```

**Direct-to-S3 upload with a pre-signed URL**

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App Server
    participant S as Blob Storage - S3
    participant D as Metadata DB
    C->>A: Request upload for photo.jpg
    A->>D: Insert metadata with status pending
    A-->>C: Pre-signed PUT URL valid 15 min
    C->>S: PUT bytes directly to the URL
    S-->>A: Upload-complete event
    A->>D: Update status to ready
    C->>A: Get photo
    A-->>C: CDN URL of the object
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Storage Types
> - **Block:** best performance, but tied to one machine, you manage the filesystem and capacity, and it costs the most per GB.
> - **File:** shared access and familiar semantics, but poor scaling and complex locking/performance tuning.
> - **Object:** limitless, cheap, durable, and HTTP-native, but **no in-place edits**, higher latency, and eventual-consistency quirks in some systems (S3 is now strongly consistent for reads after writes).
> - **Storing blobs in the database** is simple and transactional, but bloats the DB, slows backups and replication, and costs far more.

## 2.4 FAANG Interview POV

**How it's tested**
- Any design with images, video, files or backups (YouTube, Instagram, Dropbox, Drive): *"Media goes to object storage, metadata goes to the DB, delivery through a CDN."* Saying this early signals competence.
- "How would you upload a 5 GB video reliably?" Chunked **multipart upload**, resumable, pre-signed URLs, checksum per part, then a processing pipeline (Chapter 7).

**Common gotchas**
- Streaming uploads **through app servers** (wastes bandwidth and CPU).
- Forgetting **access control** (public bucket leaks, pre-signed URL expiry) and **lifecycle/cost management**.
- Using a DB or a file server as the main store for user media at scale.
- Not de-duplicating: **content hashing** (SHA-256) can detect duplicate files (Dropbox-style).

**Back-of-the-envelope**
- Photo app: **500M users x 1 photo/day x 2 MB = 1 PB/day**. Say it aloud, then discuss tiering and compression.
- 1 PB with 11-nines durability typically means **~1.5 to 3x raw storage** from erasure coding or replication.
- Storage unit cheat sheet: 1 KB = 10^3 B, 1 MB = 10^6, 1 GB = 10^9, 1 TB = 10^12, 1 PB = 10^15.
- Object storage is roughly an order of magnitude cheaper per GB than block storage (order of magnitude, verify current pricing).

---

# 3. CAP and PACELC Theorems

## 3.1 Core Concept and the "Why"

When data is **replicated across multiple machines**, networks can fail and you must choose what to give up.

### [[CAP Theorem]]
A distributed data store can guarantee **at most two of three** properties, and since **network partitions are unavoidable**, the real choice is between C and A *during a partition*:

- **C: Consistency.** Every read sees the **most recent write** (linearizability). *Not* the same as the "C" in ACID.
- **A: Availability.** Every request to a **non-failing node** gets a (non-error) response, though it may not be the latest data.
- **P: Partition tolerance.** The system keeps working even if messages between nodes are dropped.

| Choice (during a partition) | Behavior | Typical systems |
|----|----|----|
| **CP** | Refuses or blocks some requests to stay correct | HBase, MongoDB (majority writes), etcd, ZooKeeper, Spanner |
| **AP** | Always answers, maybe with stale or conflicting data, reconciled later | Cassandra, DynamoDB, Riak, CouchDB |
| **CA** | Only possible when there are **no partitions**: a single node or single-site RDBMS | Traditional single-node SQL |

> [!warning] Common misreading
> CAP is **not** "pick any 2 always." It says that **when a partition happens**, you choose between consistency and availability. When there is no partition, you can have both.

### [[PACELC Theorem]] (the more useful extension)
CAP says nothing about the normal case. **PACELC:**

> If there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse (normal operation), choose **L**atency or **C**onsistency.

Even without failures, keeping replicas strongly consistent costs **latency** (waiting for acknowledgements across nodes or regions). So:

| System | During partition (PAC) | Else (ELC) | Meaning |
|--------|-----------------------|------------|---------|
| DynamoDB, Cassandra, Riak | **PA** | **EL** | Always available and fast; eventually consistent (tunable) |
| MongoDB (defaults) | PA | EC | Prefers availability in partitions, consistency otherwise |
| HBase, Bigtable, Spanner | **PC** | **EC** | Consistency first, always |
| PNUTS (Yahoo) | PC | EL | Rare combination |

### Consistency models (from strongest to weakest)
**Linearizable (strong)** > **Sequential** > **Causal** > **Read-your-writes / session** > **Eventual**. Most real systems offer a **tunable** level (e.g., Cassandra `QUORUM` vs `ONE`).

## 3.2 Diagrams

```mermaid
flowchart TD
    S["Replicated data store"] --> P{"Network partition happening?"}
    P -->|"Yes"| PC{"Choose"}
    PC -->|"Availability"| PA["PA - answer from any reachable node, may be stale"]
    PC -->|"Consistency"| PCC["PC - reject or wait until quorum is reachable"]
    P -->|"No - normal operation"| E{"Choose"}
    E -->|"Latency"| EL["EL - answer from nearest replica, fast, may be stale"]
    E -->|"Consistency"| EC["EC - wait for replicas, slower, always fresh"]
```

```mermaid
sequenceDiagram
    participant C as Client
    participant N1 as Node 1 - side A
    participant N2 as Node 2 - side B
    Note over N1,N2: Network partition - nodes cannot talk
    C->>N1: WRITE x = 5
    N1-->>C: OK
    C->>N2: READ x
    alt AP system
        N2-->>C: returns old value x = 3 - available but stale
    else CP system
        N2-->>C: error or timeout - consistent but unavailable
    end
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Consistency vs Availability vs Latency
> - **Strong consistency** gives simple reasoning and is mandatory for money, inventory, seat booking and leader election, but costs **latency** (cross-node or cross-region round trips) and **availability** under partitions.
> - **Eventual consistency** gives high availability, low latency and easy scale-out, and fits likes, view counts, feeds and recommendations, but you must tolerate **stale reads and conflicts**, and design conflict resolution (last-write-wins, vector clocks, CRDTs).
> - **Quorums** let you tune per query. With **N replicas, W write acks and R read acks**, **W + R > N** gives strongly consistent reads.

> [!tip] Choose per feature, not per company
> Within one product: **payments = CP**, **timeline likes counter = AP**, **user profile = read-your-writes**.

## 3.4 FAANG Interview POV

**How it's tested**
- "Is your design CP or AP?" Always answer **per component** and tie it to the business requirement. Mention PACELC to stand out.
- Follow-ups: "What happens to your seat-booking system during a partition?" (refuse writes on the minority side), "How do you resolve conflicting writes?"

**Common gotchas**
- Saying a system is "CA" in a distributed context.
- Confusing ACID's C with CAP's C.
- Declaring the whole system "eventually consistent" and ignoring the user-visible anomalies (read-your-writes, monotonic reads).
- Forgetting that cross-region strong consistency costs **100+ ms** per write.

**Back-of-the-envelope**
- Quorum example: **N = 3, W = 2, R = 2** tolerates 1 node failure with strong reads (2 + 2 > 3).
- Cross-region strongly consistent write adds at least **one inter-region RTT (about 60 to 150 ms)**.
- Availability: **99.9% = 8.76 h downtime/year; 99.99% = 52.6 min; 99.999% = 5.26 min.**

---

# 4. Database Replication

## 4.1 Core Concept and the "Why"

**[[Replication]]** keeps copies of the same data on multiple nodes.

**Problems it solves**
- **Availability / fault tolerance:** survive node or AZ loss (failover).
- **Read scalability:** serve reads from many copies.
- **Latency:** put copies near users (multi-region).
- **Durability and backups:** a copy exists elsewhere.

### Leader-Follower (Master-Slave / Primary-Replica)
One **leader** accepts all **writes** and streams changes (via the **replication log / WAL / binlog**) to **followers**, which serve **reads**. Followers are called **read replicas**.

- **Synchronous replication:** leader waits for follower ack before confirming. **No data loss, higher write latency, availability depends on followers.**
- **Asynchronous replication:** leader confirms immediately. **Fast, but a leader crash can lose the last writes, and followers lag.**
- **Semi-synchronous:** wait for **one** follower. A common compromise.

**Replication lag consequences** (the real interview material):
- **Read-your-writes violation:** you post a comment, refresh, hit a lagging replica, and it's gone. *Fix:* read your own recent writes from the leader, or pin the user to the leader for N seconds, or use version/timestamp tracking.
- **Monotonic reads violation:** you see newer data, then older data from a different replica. *Fix:* pin a user to one replica.

**Failover:** detect leader failure (heartbeats), **elect a new leader** (promote the most up-to-date follower), reroute clients. Dangers: **split brain** (two leaders), lost async writes, wrong timeout tuning. Use a coordination service (Chapter 5: ZooKeeper, etcd, Raft).

### Multi-Leader (Multi-Master)
Several nodes accept writes (typically **one leader per region**), replicating to each other.
**Solves:** low-latency local writes in every region, survives a region outage.
**Costs:** **write conflicts** (the same row edited in two regions), which need conflict resolution (last-write-wins, merge functions, CRDTs, app-level resolution). Examples: Google Docs-style collaboration, multi-region MySQL/Postgres setups, CouchDB.

### Leaderless (Dynamo-style)
Any replica accepts reads and writes; clients/coordinators write to **W** and read from **R** of **N** replicas using **quorums**, with **read repair** and **anti-entropy** to heal stale replicas, plus **hinted handoff** for temporarily down nodes. Examples: Cassandra, DynamoDB, Riak.

## 4.2 Diagrams

**Leader-follower with read replicas**

```mermaid
flowchart LR
    APP["Application"] -->|"writes"| L[("Leader")]
    APP -.->|"reads"| F1[("Follower 1")]
    APP -.->|"reads"| F2[("Follower 2")]
    L -->|"replication log - async"| F1
    L -->|"replication log - async"| F2
    L -->|"sync or semi-sync"| F3[("Follower 3 - sync standby for failover")]
```

**Read-your-writes problem**

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant F as Follower - lagging
    U->>L: POST comment
    L-->>U: 201 Created
    L-->>F: replicate - delayed
    U->>F: GET comments
    F-->>U: old list - new comment missing
    Note over U,F: Fix - read recent writes from the leader or track a version
```

**Multi-leader across regions and leaderless quorum**

```mermaid
flowchart TB
    subgraph MULTI["Multi-leader - one leader per region"]
        US[("US Leader")] <-->|"async, conflict resolution"| EU[("EU Leader")]
        EU <--> AS[("Asia Leader")]
        AS <--> US
    end
    subgraph LEADERLESS["Leaderless quorum - N=3, W=2, R=2"]
        CO["Coordinator"] --> R1[("Replica 1")]
        CO --> R2[("Replica 2")]
        CO --> R3[("Replica 3")]
    end
```

## 4.3 Trade-offs

> [!quote] Trade-offs: Replication Models
>
> | Model | Pros | Cons | Use when |
> |-------|------|------|----------|
> | **Leader-follower** | Simple, no write conflicts, easy read scaling | Single write bottleneck, failover complexity, replica lag | Most OLTP apps; read-heavy workloads |
> | **Multi-leader** | Local writes in each region, tolerates region loss | **Write conflicts**, complex semantics | Multi-region active-active, offline-capable clients |
> | **Leaderless** | Highest availability, no failover step, tunable consistency | Stale reads, conflict handling, repair overhead | Massive scale, AP workloads (shopping carts, feeds, messaging) |
> | **Sync replication** | Zero data loss | Slower writes, stalls if the replica is down | Financial data |
> | **Async replication** | Fast writes, resilient | Possible data loss on failover, lag | Most web apps |

> [!warning] Replication is not a backup
> A bad `DELETE` or corrupt write **replicates instantly**. You still need **point-in-time-recovery backups**.

## 4.4 FAANG Interview POV

**How it's tested**
- The standard scaling step: *"The read:write ratio is 100:1, so I'll add read replicas and a cache, keeping one primary for writes."* Then expect: "What about replication lag? What if the primary dies?"
- "How do you handle failover without split brain?" (quorum-based election, fencing tokens, STONITH, consensus).

**Common gotchas**
- Adding replicas to fix a **write-bound** problem. They don't help; you need [[Sharding]].
- Forgetting replication lag in **user-visible flows** (profile edits, posts, payments, "order placed" pages).
- Ignoring **cross-region replication latency** (60 to 150+ ms).
- Treating failover as instant: detection plus election usually takes **seconds to tens of seconds**.

**Back-of-the-envelope**
- Typical async replication lag: **milliseconds** normally, **seconds or more** under load or long transactions.
- Read replica capacity: if one replica serves ~5k reads/sec and you need 40k reads/sec, you need ~8 replicas (before caching).
- Storage cost multiplies: **replication factor 3 x data size** (e.g., 10 TB logical = 30 TB physical).

---

# 5. Partitioning and Sharding

## 5.1 Core Concept and the "Why"

When **data volume or write throughput** exceeds one primary, replication isn't enough: every replica holds *everything*. **Partitioning** splits the dataset into **shards**; each shard lives on a different node(s). **[[Sharding]]** is horizontal partitioning across machines (vertical partitioning splits *columns/tables* instead).

**Problem it solves:** scales **writes and storage** linearly (add shards), spreads load, and limits blast radius. Each shard is usually itself replicated.

### Choosing a shard key and strategy

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| **Range-based** | Key ranges (A-F, G-M, or ID 0-1M) | Efficient range scans; simple | **Hotspots** (sequential keys, timestamps all hit the newest shard); uneven sizes |
| **Hash-based** | `hash(key) mod N` or hash ranges | **Even distribution** | Range queries become scatter-gather; `mod N` makes resharding painful |
| **Consistent hashing** | Keys and nodes on a ring (see Chapter 2) | **Minimal movement** when adding/removing nodes | More complex; hot keys remain |
| **Directory / lookup-based** | A lookup service maps key to shard | Maximum flexibility (move any tenant anywhere) | Lookup service is a SPOF/bottleneck; extra hop (cache it) |
| **Geo-based** | By user region | Data locality, compliance (GDPR), low latency | Uneven regional sizes; cross-region users |

**Shard key rules of thumb:** high **cardinality**, **even distribution**, **matches the main query pattern** (so most queries hit one shard), and **doesn't change**.

### What sharding breaks (and the fixes)
- **Cross-shard joins:** denormalize, or join in the application, or avoid by choosing the key well.
- **Cross-shard transactions:** avoid, or use **[[Saga Pattern]]** (a chain of local transactions with compensations) or **two-phase commit** (2PC, slow and blocking).
- **Secondary indexes:** either **local** (each shard indexes its own data, so queries must scatter-gather) or **global** (separate index service, harder to keep in sync).
- **Auto-increment IDs:** no longer unique across shards: see [Distributed ID Generation](<#6. Distributed ID Generation>).
- **Resharding:** moving data live is the hardest operational task. Pre-split into **many logical shards (e.g., 1,024) mapped to fewer physical nodes** so you can move whole logical shards without rehashing keys.

### The Hotspot / Celebrity Problem
Even with a perfect hash, **one key can be wildly hotter than others**: a celebrity account with 100M followers, a viral post, a flash-sale product, or the "current minute" counter. That one shard melts.

**Mitigations**
- **Cache** the hot item aggressively (in-process cache + [[Redis]] + CDN), because most hot keys are **read** hot.
- **Replicate hot data** onto extra read replicas, or serve from many cache nodes (**key replication**: `key#1`, `key#2`, ... `key#k`, reading a random one).
- **Write hot keys: salting / key splitting.** Append a random suffix (`post123#0..9`) to spread writes over 10 shards and **aggregate on read** (or periodically merge). Great for counters (likes, views).
- **Batching and async aggregation:** buffer increments in memory or a queue and flush periodically.
- **Treat celebrities differently:** hybrid designs (e.g., **fan-out on read for celebrities, fan-out on write for normal users** in feeds, see Chapter 7).
- **Isolate whales:** dedicate shards to big tenants. **Adaptive splitting** of hot ranges.

## 5.2 Diagrams

```mermaid
flowchart LR
    APP["App Servers"] --> RT["Shard Router - hash or lookup"]
    RT -->|"user_id 0 to 33M"| S1[("Shard 1")]
    RT -->|"user_id 33M to 66M"| S2[("Shard 2")]
    RT -->|"user_id 66M to 100M"| S3[("Shard 3")]
    S1 --> S1R[("Replica")]
    S2 --> S2R[("Replica")]
    S3 --> S3R[("Replica")]
```

**Range vs hash sharding**

```mermaid
flowchart TB
    subgraph RANGE["Range sharding by timestamp"]
        NEW["New writes - all today"] --> RS3[("Latest shard - HOT")]
        RS1[("Old shard - idle")]
        RS2[("Old shard - idle")]
    end
    subgraph HASH["Hash sharding by user_id"]
        HW["New writes"] --> HS1[("Shard 1")]
        HW --> HS2[("Shard 2")]
        HW --> HS3[("Shard 3")]
    end
```

**Hot key mitigation by salting**

```mermaid
flowchart LR
    W["Writes for hot key post123"] --> SALT["Append random suffix 0 to 9"]
    SALT --> K0[("post123#0 - shard A")]
    SALT --> K1[("post123#1 - shard B")]
    SALT --> K9[("post123#9 - shard J")]
    RD["Read total"] --> AGG["Scatter-gather and sum"]
    K0 --> AGG
    K1 --> AGG
    K9 --> AGG
```

**Logical-to-physical shard mapping (easy resharding)**

```mermaid
flowchart LR
    K["key"] -->|"hash mod 1024"| L["Logical shard 0 to 1023"]
    L --> M["Mapping table"]
    M --> P1[("Physical node 1 - shards 0 to 340")]
    M --> P2[("Physical node 2 - shards 341 to 680")]
    M --> P3[("Physical node 3 - shards 681 to 1023")]
```

## 5.3 Trade-offs

> [!quote] Trade-offs: Sharding
>
> | Pros | Cons |
> |------|------|
> | Linear scaling of writes and storage | **Major complexity**: routing, resharding, rebalancing |
> | Smaller indexes, faster queries per shard | Cross-shard joins/transactions become hard or impossible |
> | Fault isolation: one shard down does not mean everything down | Hotspots and skew need active management |
> | Parallel queries across shards | Operational overhead: backups, schema migrations x N shards |

> [!warning] Shard last
> **Sharding is a one-way door.** Exhaust cheaper options first: better indexes and queries, caching, read replicas, vertical scaling, archiving old data. Shard when a single primary can't handle writes or the dataset no longer fits.

## 5.4 FAANG Interview POV

**How it's tested**
- "How would you shard the data? What is your shard key?" You must justify against **query patterns** and **skew**. e.g., for chat: shard by `conversation_id` (all messages of a chat together); for a social graph: by `user_id`.
- "What if one shard becomes hot?" Walk through the hotspot toolbox above, especially the **celebrity** scenario.
- "How do you add a shard without downtime?" Logical shards, consistent hashing, **dual writes + backfill + cutover**.

**Common gotchas**
- Sharding by **timestamp** or **auto-increment ID** (all new writes hit one shard).
- Sharding by `country` (very uneven), or by a low-cardinality field.
- Ignoring queries that **don't include the shard key** (scatter-gather to all shards).
- Forgetting **rebalancing** and **monitoring skew**.

**Back-of-the-envelope**
- Number of shards = **max(data size / capacity per shard, peak write QPS / write QPS per shard)**. Example: 100 TB with ~2 TB/node = **50 shards**; plus x3 replication = **150 nodes**.
- Pre-split to **1,024 logical shards** so growth up to 1,024 nodes needs no rehash.
- Scatter-gather latency is the **slowest shard** (tail latency): with 100 shards each having a 1% chance of being slow, ~63% of queries hit at least one slow shard (1 - 0.99^100).

---

# 6. Distributed ID Generation

## 6.1 Core Concept and the "Why"

Every record needs a **unique ID**. On a single database, `AUTO_INCREMENT` is trivial. Across **sharded or multi-region systems with thousands of writers**, you need IDs that are:

- **Unique** globally, with no coordination bottleneck;
- **Fast** to generate (no DB round trip per ID, ideally);
- **Roughly time-sortable** (great for pagination, feeds and indexing: new rows append to the end of a B-Tree instead of fragmenting it);
- **Compact** (64-bit ideal: fits a `BIGINT`, smaller indexes);
- **Highly available** (the generator must not be a SPOF).

### The options

| Approach | How | Pros | Cons |
|----------|-----|------|------|
| **DB auto-increment** | Sequence in one DB | Simple, ordered, small | Single point of failure and bottleneck; leaks business volume; breaks with sharding |
| **Multi-master auto-increment** | Node *k* of *N* generates k, k+N, k+2N... | Removes SPOF | Hard to add nodes; IDs not time-ordered globally |
| **UUID v4** (128-bit random) | Generated locally | **No coordination**, collision-proof in practice | 128 bits (big), **not sortable**, random inserts hurt B-Tree index locality |
| **UUID v7 / ULID** | Timestamp prefix + randomness | No coordination, **time-sortable** | Still 128 bits |
| **Ticket server** (Flickr) | Central DB hands out ID ranges/blocks; app caches a block | Simple, small IDs | Central dependency (run 2+ with odd/even), blocks are lost on crash |
| **[[Snowflake ID]]** (Twitter) | 64-bit: timestamp + machine ID + sequence | **Local, fast, sortable, 64-bit, highly available** | Needs unique machine IDs and **reasonably synced clocks**; clock rollback risk |

### Snowflake layout (memorize)

```
| 1 bit  | 41 bits              | 10 bits            | 12 bits         |
| unused | timestamp (ms since  | machine ID         | sequence number |
| (sign) | custom epoch)        | (5 DC + 5 worker)  | per ms per node |
```

- **41-bit timestamp** = 2^41 ms = **about 69 years** from a custom epoch.
- **10-bit machine ID** = **1,024 nodes**.
- **12-bit sequence** = **4,096 IDs per millisecond per node** (about **4 million IDs/sec/node**).
- If the sequence overflows within one millisecond, **wait for the next millisecond**.
- **Clock going backwards (NTP adjustment):** refuse to generate (or wait) until the clock catches up. Never reuse a timestamp.
- Machine IDs are assigned at startup via a coordinator such as [[ZooKeeper]] or etcd, or from config.

## 6.2 Diagrams

```mermaid
flowchart LR
    subgraph ID["64-bit Snowflake ID"]
        direction LR
        A["1 bit - sign unused"] --> B["41 bits - timestamp in ms"] --> C["10 bits - machine ID"] --> D["12 bits - sequence"]
    end
```

**Snowflake generation algorithm**

```mermaid
flowchart TD
    REQ["Need a new ID"] --> NOW["Read current time in ms"]
    NOW --> CK{"now less than last timestamp?"}
    CK -->|"Yes - clock went back"| ERR["Wait or reject - never reuse time"]
    CK -->|"No"| SAME{"now equals last timestamp?"}
    SAME -->|"Yes"| SEQ["sequence plus 1"]
    SEQ --> OV{"sequence overflow past 4095?"}
    OV -->|"Yes"| SPIN["Wait until next millisecond"] --> NOW
    OV -->|"No"| BUILD
    SAME -->|"No - new ms"| RESET["sequence = 0"] --> BUILD["ID = timestamp, machine ID, sequence"]
```

**Architecture options**

```mermaid
flowchart TB
    subgraph LOCAL["Embedded generator - Snowflake or UUID"]
        S1["Service A - own generator"]
        S2["Service B - own generator"]
    end
    subgraph TICKET["Ticket server"]
        S3["Service C"] -->|"give me a block of 1000 IDs"| TS[("Ticket DB 1 - odd")]
        S3 --> TS2[("Ticket DB 2 - even")]
    end
```

## 6.3 Trade-offs

> [!quote] Trade-offs: ID Strategies
>
> | Need | Best fit | Why |
> |------|----------|-----|
> | Simplest, single DB | Auto-increment | No complexity |
> | No coordination, don't care about order or size | UUID v4 | Fully decentralized |
> | Sortable and decentralized | **UUID v7 / ULID / Snowflake** | Time-ordered, good for indexes |
> | 64-bit, high throughput, ordered | **Snowflake** | Compact, fast, ~4M/s per node |
> | Strict gap-free sequences (invoices) | Dedicated DB sequence | Gaps are unacceptable; accept lower throughput |

> [!warning] Ordering caveat
> Snowflake IDs are **roughly (k-sortable) time-ordered**, not strictly ordered across machines (clock skew of a few ms). Do **not** rely on them for strict causality; use logical clocks or a sequencer if you need that.

> [!info] Security caveat
> Sequential IDs are **guessable** (enumeration attacks) and leak volume (e.g., "orders per day"). Expose **opaque/random public IDs** for sensitive resources.

## 6.4 FAANG Interview POV

**How it's tested**
- Directly: "Design a unique ID generator" (a classic standalone question). Indirectly: every URL shortener, chat, order or feed design needs IDs. Mention your ID strategy when you define the data model.
- Expect: "What if the clock moves backward?", "How do nodes get unique machine IDs?", "Why not UUIDs?", "How do you keep IDs sortable?"

**Common gotchas**
- Using **UUID v4 as a clustered primary key** in a big MySQL/Postgres table (random inserts cause page splits and a cold index).
- Ignoring **clock skew** and **NTP** in a Snowflake design.
- Forgetting a **short URL** needs a *short* ID: for a URL shortener use a **base62-encoded counter** (7 chars gives **62^7 = about 3.5 trillion** codes), not a 128-bit UUID.
- Giving every generator the same machine ID after cloning a container image.

**Back-of-the-envelope**
- Snowflake: **~4,096 IDs/ms/node = ~4.1M IDs/sec/node**; a 1,024-node fleet could mint over **4 billion IDs/sec**, so the limit is never throughput.
- 41 bits of milliseconds = **2^41 / (1000 x 86400 x 365) = about 69.7 years**.
- Size impact: 1 billion rows x (16 B UUID vs 8 B BIGINT) = **8 GB** extra in the primary key alone, **multiplied across every secondary index**.
- Base62 length: 6 chars = 56.8 billion, 7 chars = 3.5 trillion, 8 chars = 218 trillion codes.

---

# Chapter 3 Summary

```mermaid
mindmap
  root((Data Layer))
    SQL vs NoSQL
      ACID vs BASE
      Key-Value
      Document
      Wide-Column
      Graph
      B-Tree vs LSM
    Storage
      Block - low latency disks
      File - shared
      Object - S3 cheap and durable
      Pre-signed URLs
    CAP and PACELC
      CP vs AP during partition
      Latency vs consistency otherwise
      Quorum W plus R greater than N
    Replication
      Leader-follower
      Multi-leader
      Leaderless
      Replication lag
    Sharding
      Range
      Hash
      Consistent hashing
      Directory
      Hot keys and celebrities
    ID Generation
      Auto-increment
      UUID
      Ticket server
      Snowflake 64-bit
```

> [!tip] Ten-second recall
> - **Default to SQL**; pick NoSQL for scale, schema flexibility or access-pattern fit. Real systems are **polyglot**.
> - **Blobs in S3, metadata in the DB, delivery via CDN, uploads via pre-signed URLs.**
> - **Partition happens, so choose C or A; otherwise choose L or C (PACELC).** Quorum: **W + R > N**.
> - **Replicas scale reads; shards scale writes and storage.** Replication lag breaks read-your-writes.
> - **Shard key = high cardinality + query-aligned + stable.** Hot keys need caching, salting, or special handling.
> - **Snowflake = 1 + 41 + 10 + 12 bits; ~4M IDs/s per node; beware clock rollback.**

## Back-of-the-Envelope Additions

```text
Relational node          ~ 1k-10k+ simple queries/s ; 100s-1000s writes/s
Redis                    ~ 100k+ ops/s ; Cassandra ~ 10k+ writes/s per node
S3 durability            = 99.999999999% (11 nines) ; availability ~99.99%
Replication factor 3     -> physical storage = 3 x logical
Availability             99.9% = 8.76 h/yr ; 99.99% = 52.6 min/yr ; 99.999% = 5.26 min/yr
Cross-region sync write  >= 1 inter-region RTT = ~60-150 ms
Snowflake                ~ 4M IDs/s per node ; 69 years of timestamp ; 1,024 nodes
Base62 7 chars           ~ 3.5 trillion codes

Example: 500M users x 1 photo/day x 2 MB = 1 PB/day
         -> 365 PB/year raw, ~2x with erasure coding, tier cold data to archive
Example: 100 TB database at 2 TB per node = 50 shards, x3 replicas = 150 nodes
```

## Self-Test Questions

1. Why is "NoSQL scales, SQL doesn't" an oversimplification? Name a system that scaled SQL massively.
2. Design the storage for a photo-sharing app: where do bytes, metadata and thumbnails live?
3. Explain CAP in one minute, then explain why PACELC is more useful day-to-day.
4. With N = 5, what W and R give strong reads? What W and R maximize write availability?
5. A user edits their profile and sees the old data on refresh. Diagnose and give two fixes.
6. Primary dies with async replication. What can go wrong, and how do you prevent split brain?
7. Your sharded chat database is hot on one shard. What shard key did you probably pick, and how do you fix it?
8. A celebrity's tweet gets 50M likes in 10 minutes. How do you store and display the counter?
9. Compare UUID v4, auto-increment, and Snowflake. What happens when the clock moves backward?
10. Estimate shards needed for 500 TB of data at 5 TB/node with replication factor 3.

> [!example]- Answers to #4, #8 and #10
> **#4:** Strong reads: W + R > 5, e.g., **W = 3, R = 3** (or W = 5, R = 1 for fast reads; W = 1, R = 5 for fast writes). Max write availability: **W = 1** (and R = 5 if you still want strong reads, at the cost of read availability).
> **#8:** Don't update one row per like. Buffer increments (in-memory or queue), **salt the counter across multiple keys** (`post#0..N`), aggregate periodically, and serve the displayed count from cache as an **approximate, eventually consistent** number. Use an idempotent store of "who liked" separately.
> **#10:** 500 TB / 5 TB = **100 shards**; x3 replication = **300 nodes**. Add headroom (target ~60 to 70% disk usage), so plan about **150 shards-worth, roughly 450 nodes**, or fewer if using larger nodes.

---

# Chapter 4 Speed, Decoupling and Search

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> Databases are slow relative to memory, and synchronous call chains are fragile. This chapter gives you the three tools that fix both: **caches** (speed), **queues and streams** (decoupling), and **search engines** (a different query model).

**Topics**
1. [Caching Strategies](<#1. Caching Strategies>)
2. [Cache Eviction and Cache Failure Modes](<#2. Cache Eviction and Cache Failure Modes>)
3. [Message Queues and Event Streaming](<#3. Message Queues and Event Streaming>)
4. [RabbitMQ vs Kafka Deep Dive](<#4. RabbitMQ vs Kafka Deep Dive>)
5. [Search Infrastructure - Elasticsearch and Inverted Indexes](<#5. Search Infrastructure - Elasticsearch and Inverted Indexes>)

```mermaid
flowchart LR
    C["Client"] --> API["Service"]
    API --> CACHE[("Cache - Redis")]
    API --> DB[("Database")]
    API -->|"publish event"| K["Kafka or Queue"]
    K --> W1["Worker - email"]
    K --> W2["Worker - analytics"]
    K --> IDX["Indexer"]
    IDX --> ES[("Elasticsearch")]
    API -->|"search"| ES
```

---

# 1. Caching Strategies

## 1.1 Core Concept and the "Why"

A **[[Cache]]** is a small, fast store (usually RAM) holding copies of data that are **expensive to compute or fetch**, so repeat requests skip the slow path.

**Why it works:** access patterns are skewed (**Pareto: ~20 percent of data serves ~80 percent of reads**) and RAM is ~100,000x faster than disk seeks for random reads.

**Problems it solves:** DB overload (it shields the primary), high read latency, and expensive repeated computation.

### Where caches live (layers)
**Browser** then **[[CDN]]** then **API gateway / reverse proxy** then **application (in-process, e.g., Caffeine, Guava)** then **distributed cache (Redis, Memcached)** then **DB buffer pool**. Cache as close to the user as correctness allows.

### The Five Caching Patterns

| Pattern | Read path | Write path | Consistency | Notes |
|---------|-----------|-----------|-------------|-------|
| **[[Cache-Aside]]** (Lazy Loading) | App checks cache, on miss reads DB and **populates cache** | App writes DB, then **invalidates (deletes)** the cache key | Eventual; small stale window | **Most common**. App owns the logic. Resilient: cache down means DB still works |
| **Read-Through** | App asks cache only; **cache itself loads from DB on miss** | Usually paired with write-through | Same as above | Simpler app code; needs a cache provider that supports loaders |
| **Write-Through** | Reads served from cache | App writes to cache; **cache synchronously writes to DB** | **Strong** (cache and DB agree) | Slower writes (two hops); cache holds data that may never be read |
| **Write-Back (Write-Behind)** | Reads from cache | App writes to cache only; cache **flushes to DB asynchronously** in batches | Weak: **data loss if cache dies before flush** | Fastest writes; great for write-heavy counters, metrics |
| **Write-Around** | Reads use cache-aside | Writes go **straight to DB**, bypassing cache | Cache fills only on read | Avoids polluting the cache with write-once data (logs, uploads) |
| *Refresh-Ahead* | Cache **proactively refreshes** hot keys before TTL expiry | n/a | Fresher | Needs good prediction of what is hot |

> [!tip] Cache-aside: delete, don't update
> On a write, **delete** the cached key rather than updating it. Updating can race (two writers, last-writer-wins on the cache differs from the DB). Delete-then-reload on next read is simpler and safer.

### Invalidation: "the two hard things in computer science"
- **TTL:** every entry expires. Simple, bounded staleness.
- **Explicit invalidation** on write (delete key or publish an invalidation event).
- **Versioned keys** (`user:42:v7`): never invalidate, just change the key.
- **Event-driven:** DB change stream (CDC) invalidates caches (Chapter 5, Kafka).

### Redis vs Memcached

| | **[[Redis]]** | **Memcached** |
|--|--|--|
| Data types | Strings, hashes, lists, sets, **sorted sets**, streams, geo, HyperLogLog | Strings only |
| Persistence | Optional (RDB, AOF) | None |
| Replication / clustering | Yes (replicas, Redis Cluster) | Client-side sharding only |
| Threading | Mostly single-threaded command execution (I/O threads in newer versions) | Multi-threaded |
| Use for | Cache, sessions, leaderboards, rate limiters, locks, pub/sub, queues | Pure, simple, huge key-value cache |

## 1.2 Diagrams

**Cache-aside**

```mermaid
sequenceDiagram
    participant A as App
    participant C as Cache
    participant D as Database
    A->>C: GET user:42
    alt Cache hit
        C-->>A: value
    else Cache miss
        C-->>A: null
        A->>D: SELECT user 42
        D-->>A: row
        A->>C: SET user:42 with TTL 300 s
    end
    Note over A,D: On write - update the DB, then DELETE user:42 from the cache
```

**Write-through vs write-back**

```mermaid
flowchart LR
    subgraph WT["Write-Through - sync"]
        A1["App"] -->|"1. write"| C1[("Cache")]
        C1 -->|"2. sync write"| D1[("DB")]
        D1 -.->|"3. ack"| A1
    end
    subgraph WB["Write-Back - async"]
        A2["App"] -->|"1. write and ack"| C2[("Cache")]
        C2 -.->|"2. batched async flush"| D2[("DB")]
    end
```

**Layered caching**

```mermaid
flowchart LR
    U["User"] --> BC["Browser cache"] --> CDN["CDN"] --> GW["Gateway cache"] --> LC["Local in-process cache"] --> RC[("Redis cluster")] --> DB[("Database")]
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Caching
>
> | Choice | Gain | Cost |
> |--------|------|------|
> | Caching in general | Latency down, DB load down, throughput up | **Staleness, invalidation complexity**, extra infra, cold-start problems |
> | Cache-aside | Resilient, flexible, simple | Miss penalty, stale window, app logic everywhere |
> | Write-through | Consistent cache and DB | Higher write latency, caches never-read data |
> | Write-back | Lowest write latency, batching | **Data loss risk**, complexity |
> | Long TTL | High hit ratio | More stale data |
> | Local cache | No network hop (~100 ns) | Each node has its own copy: inconsistent across nodes, memory duplicated |
> | Distributed cache | Shared, consistent view | Network hop (~0.5 to 1 ms), a dependency to keep alive |

> [!warning] A cache is not a source of truth
> Design so that **losing the entire cache is survivable** (slow, not broken). If the DB cannot survive cache-miss traffic, the cache is a hidden single point of failure.

## 1.4 FAANG Interview POV

**How it's tested**
- Proactively add a cache after you identify a **read-heavy** path, and state: *what* you cache, the **pattern**, the **key**, the **TTL**, the **eviction policy**, and **how it is invalidated**.
- "What happens if the cache and DB disagree?" and "What if Redis dies?"

**Common gotchas**
- Caching **personalized or per-user** data in a shared cache with the wrong key.
- Race: *read miss, read old DB value, concurrent write + delete, then write old value into cache* (stale forever). Mitigate with TTLs, versioning, or delayed double-delete.
- Caching everything (low hit ratio wastes RAM).
- Forgetting **cache warm-up** after a deploy or restart.

**Back-of-the-envelope**
- Average latency = **hit% x cache latency + miss% x (cache + DB latency)**. At 95 percent hit, 1 ms cache, 10 ms DB: `0.95 x 1 + 0.05 x 11 = 1.5 ms` vs 10 ms uncached.
- A 95 percent hit ratio cuts DB load **20x** (only 5 percent of reads reach it).
- **Sizing:** cache about **20 percent of the daily hot data**. Example: 100M DAU x 1 KB profile = 100 GB, so cache ~20 GB (fits one big Redis node, or 3 shards for HA).
- Redis: **100k+ ops/sec per node**, sub-millisecond; scale with Redis Cluster (16,384 hash slots).

---

# 2. Cache Eviction and Cache Failure Modes

## 2.1 Core Concept and the "Why"

RAM is finite. When the cache is full, an **eviction policy** decides what to remove.

| Policy | Evicts | Strength | Weakness |
|--------|--------|----------|----------|
| **[[LRU]]** (Least Recently Used) | Entry not touched for the longest time | Great general default; adapts to shifting hot sets | A one-time scan of many items flushes the hot set |
| **[[LFU]]** (Least Frequently Used) | Entry with the fewest accesses | Keeps truly popular items | Old popular items linger; needs frequency decay |
| **FIFO** | Oldest inserted | Trivial | Ignores usage |
| **Random** | Random entry | Very cheap | Unpredictable |
| **TTL-based** | Expired entries | Bounds staleness | Not a capacity policy by itself |
| **TinyLFU / W-TinyLFU** (Caffeine) | Frequency sketch + admission filter | Best hit ratio in practice | More complex |

**LRU implementation (classic interview coding question):** a **hash map** (key to node) + a **doubly linked list** (most recent at head). `get`: move node to head. `put`: insert at head; if over capacity, **remove the tail**. Both operations are **O(1)**. Redis uses **approximated LRU** (samples a few keys) for speed.

### Cache failure modes (the part interviewers love)

| Problem | What happens | Fixes |
|---------|--------------|-------|
| **[[Cache Stampede]]** (thundering herd / dog-piling) | A **hot key expires**; thousands of concurrent requests all miss and hit the DB at once | **Single-flight / mutex lock** (only one request rebuilds), **stale-while-revalidate**, **probabilistic early refresh**, background refresh of hot keys |
| **Cache Avalanche** | **Many keys expire simultaneously** (same TTL) or the **cache cluster dies**; DB is flooded | **TTL jitter** (add random seconds), staggered warm-up, replicas and HA, circuit breakers and load shedding |
| **Cache Penetration** | Requests for **keys that never exist** always miss and hit the DB (attack or bug) | **Cache negative results** (short TTL null), **[[Bloom Filter]]** in front, input validation |
| **Hot Key** | One key gets disproportionate traffic and melts one cache node | Local in-process cache, replicate key across nodes (`key#1..k`), request coalescing |
| **Big Key** | Huge values block the single-threaded Redis and saturate the network | Split values, compress, avoid huge collections |
| **Inconsistency** | Cache and DB drift | TTL, delete-on-write, CDC-based invalidation |

## 2.2 Diagrams

**LRU structure**

```mermaid
flowchart LR
    subgraph MAP["Hash map: key to node"]
        K1["A"] --> N1
        K2["B"] --> N2
        K3["C"] --> N3
    end
    subgraph LIST["Doubly linked list - most recent to least recent"]
        H["HEAD"] <--> N1["A"] <--> N2["B"] <--> N3["C"] <--> T["TAIL - evict here"]
    end
```

**Cache stampede and the single-flight fix**

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant R3 as Request 3
    participant C as Cache
    participant L as Lock
    participant D as Database
    Note over C: hot key just expired
    R1->>C: GET hot - miss
    R2->>C: GET hot - miss
    R3->>C: GET hot - miss
    R1->>L: acquire lock for hot
    L-->>R1: granted
    R2->>L: acquire lock
    L-->>R2: denied - wait and retry or serve stale
    R1->>D: rebuild value
    D-->>R1: value
    R1->>C: SET hot with TTL plus jitter
    R2->>C: GET hot - hit
    R3->>C: GET hot - hit
```

**Penetration protection**

```mermaid
flowchart LR
    Q["Request for key"] --> BF{"Bloom filter says key may exist?"}
    BF -->|"Definitely not"| REJ["Return not found - no DB hit"]
    BF -->|"Maybe"| C{"In cache?"}
    C -->|"Hit"| OK["Return"]
    C -->|"Miss"| DB[("DB")]
    DB -->|"found"| FILL["Fill cache"]
    DB -->|"not found"| NEG["Cache null with short TTL"]
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Eviction and Protection
> - **LRU vs LFU:** LRU adapts quickly to change but is vulnerable to scans; LFU protects stable hot items but adapts slowly. **W-TinyLFU** combines both at higher complexity.
> - **Mutex per key vs stale-while-revalidate:** locking guarantees one DB hit but adds waiting latency; serving stale data is instant but briefly outdated.
> - **Bloom filter:** tiny memory, **no false negatives, small false positive rate**, but cannot delete items (use counting Bloom filters) and must be rebuilt as data grows.
> - **Negative caching:** shields the DB from missing keys but can delay visibility of newly created items (use short TTLs).

## 2.4 FAANG Interview POV

**How it's tested**
- "Implement an LRU cache" (coding) and "What if a celebrity's profile key expires?" (stampede). Be ready for: *"How would you prevent a thundering herd on the home page?"*
- "Redis went down, what happens?" Expected: the DB gets flooded (avalanche), so you need **replicas + automatic failover, load shedding, circuit breakers (Chapter 5), and request coalescing**.

**Common gotchas**
- Same TTL for everything (synchronized expiry).
- Treating the cache as durable.
- Not distinguishing **stampede (one hot key)**, **avalanche (many keys)**, and **penetration (nonexistent keys)**. Naming all three precisely stands out.

**Back-of-the-envelope**
- Bloom filter: ~**10 bits per element gives about 1 percent false positives**. For 1B keys: ~1.25 GB.
- TTL jitter: base 300 s plus random 0 to 60 s spreads expiry across a minute.
- If a hot key serves 50k QPS and the rebuild takes 100 ms, an uncoordinated expiry produces **~5,000 simultaneous DB queries**. With single-flight: **1**.

---

# 3. Message Queues and Event Streaming

## 3.1 Core Concept and the "Why"

In a **synchronous** call chain (`API -> email -> billing -> analytics`) the slowest or failed step slows or fails everything, and traffic spikes crush downstream services. **Asynchronous messaging** puts a durable buffer between **producers** and **consumers**.

A **[[Message Queue]]** accepts messages from producers, stores them, and delivers them to consumers who process at their own pace.

**Problems it solves**
- **Decoupling:** producer doesn't know or wait for consumers.
- **Load leveling / buffering:** absorb bursts, protect slow downstreams (**backpressure**).
- **Reliability:** work survives crashes (messages persisted, retried).
- **Scalability:** add consumers to drain faster.
- **Fan-out:** one event, many independent reactions.

### Two messaging models

| | **Point-to-point (Queue)** | **[[Pub/Sub]] (Topic)** |
|--|--|--|
| Delivery | Each message processed by **exactly one** consumer in the group (competing consumers) | Each message delivered to **every** subscriber |
| Use | Task distribution (resize image, send email, charge card) | Event notification (OrderPlaced to billing, inventory, analytics, email) |

### Queue vs Event Stream (log)
- **Traditional queue (RabbitMQ, SQS):** messages are **removed once acknowledged**. Great for **tasks**.
- **Event stream / log (Kafka, Kinesis, Pulsar):** an **append-only, replayable, retained log**; consumers track their own **offset**. Great for **events, analytics, event sourcing, CDC, and rebuilding state**.

### Delivery semantics (always state which you need)

| Semantics | Meaning | How |
|-----------|---------|-----|
| **At-most-once** | May lose messages, never duplicates | Ack before processing / fire-and-forget |
| **At-least-once** | **Never lose, may duplicate** | Ack after processing; retry on failure (**default for most systems**) |
| **Exactly-once** | Processed once | Hard; in practice **at-least-once + [[Idempotency]]** (dedupe key) or transactional protocols (Kafka transactions) |

> [!tip] The practical rule
> **Assume at-least-once and make consumers idempotent.** Use an idempotency key (order ID, message ID) and a unique constraint or a processed-IDs store.

### Key patterns and issues
- **Ordering:** global ordering doesn't scale. Guarantee **per-key ordering** (same key goes to same partition/queue).
- **[[Dead Letter Queue]] (DLQ):** poison messages that keep failing are moved aside after N retries (Chapter 5).
- **Transactional Outbox:** write the business row and the event to the **same DB transaction**, then a relay publishes to the broker. Solves the "DB commit succeeded but publish failed" dual-write problem.
- **Consumer lag:** how far behind consumers are; the key health metric and autoscaling signal.
- **Backpressure:** bounded queues, rate limiting producers, or scaling consumers.

## 3.2 Diagrams

```mermaid
flowchart LR
    subgraph SYNC["Synchronous - tightly coupled"]
        A1["Order API"] --> B1["Email"] --> C1["Billing"] --> D1["Analytics"]
    end
    subgraph ASYNC["Asynchronous - decoupled"]
        A2["Order API"] -->|"OrderPlaced event"| Q["Broker"]
        Q --> B2["Email"]
        Q --> C2["Billing"]
        Q --> D2["Analytics"]
    end
```

**Queue vs Pub/Sub**

```mermaid
flowchart TB
    subgraph PTP["Queue - competing consumers"]
        P1["Producer"] --> QQ[("Queue")]
        QQ -->|"msg 1"| W1["Worker 1"]
        QQ -->|"msg 2"| W2["Worker 2"]
        QQ -->|"msg 3"| W3["Worker 3"]
    end
    subgraph PS["Pub/Sub - every subscriber gets every message"]
        P2["Publisher"] --> T[("Topic")]
        T -->|"copy"| S1["Billing"]
        T -->|"copy"| S2["Inventory"]
        T -->|"copy"| S3["Email"]
    end
```

**Transactional outbox**

```mermaid
sequenceDiagram
    participant S as Order Service
    participant DB as Database
    participant R as Outbox Relay
    participant K as Broker
    S->>DB: BEGIN - insert order and insert outbox event - COMMIT
    R->>DB: poll or tail outbox
    R->>K: publish OrderPlaced
    K-->>R: ack
    R->>DB: mark event sent
    Note over S,K: Either both order and event exist or neither - no lost events
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Async Messaging
>
> | Gain | Cost |
> |------|------|
> | Decoupling, resilience, burst absorption | **Eventual consistency**: user doesn't see the result immediately |
> | Independent scaling of consumers | Harder debugging and tracing across async hops |
> | Replay and fan-out (streams) | **Duplicates, reordering, poison messages** must be handled |
> | Retries and durability | Added latency (ms to seconds) and one more system to operate |
> | Load leveling | Unbounded queue growth hides overload until it is too late |

> [!info] When NOT to use a queue
> When the user needs an **immediate, consistent answer** (checking a balance, validating a login), use a synchronous call. Use a queue for work that can be **deferred**: notifications, thumbnails, indexing, analytics, emails, reports.

## 3.4 FAANG Interview POV

**How it's tested**
- Used to decouple almost any heavy or non-critical step: video encoding, notification fan-out, feed fan-out, order pipelines, indexing. Say *"I'll push this onto a queue and process it asynchronously"* and then **specify guarantees** (at-least-once, idempotent consumers, DLQ, ordering key).
- "How do you guarantee a payment isn't processed twice?" Idempotency key + atomic check.

**Common gotchas**
- Using a queue where the user needs a synchronous response.
- Ignoring **duplicates** and **ordering**.
- No **DLQ**, so one poison message blocks a partition forever.
- Unbounded queues and no **lag alerts**.
- The dual-write bug (DB write succeeds, publish fails): use the **outbox**.

**Back-of-the-envelope**
- Queue depth tolerance = **buffer time x arrival rate**. 10k msg/s burst for 60 s with 2k msg/s consumers builds a backlog of **(10k - 2k) x 60 = 480k messages**, drained in 480k / 2k = **240 s** after the burst.
- Consumers needed = **peak msg/s / msg/s per consumer** (plus headroom).
- Message size matters: 1 KB x 100k msg/s = **100 MB/s**, so size brokers for bandwidth, not just counts.

---

# 4. RabbitMQ vs Kafka Deep Dive

## 4.1 Core Concept and the "Why"

### [[RabbitMQ]]: a smart broker, a traditional message queue
- Implements **AMQP**. **Producers publish to an exchange**, which **routes** to queues via bindings (**direct, topic, fanout, headers** exchanges). Consumers read from queues.
- **Push-based**, per-message **ack/nack**, retries, TTLs, **priority queues**, and **dead-letter exchanges**.
- Messages are **deleted after acknowledgement**. The broker tracks per-message state ("smart broker, dumb consumer").
- **Best for:** task queues, complex routing, request/reply, low-to-moderate volume with rich per-message semantics.

### [[Apache Kafka]]: a dumb broker, a distributed commit log
- A **topic** is split into **partitions**; each partition is an **ordered, append-only, immutable log** stored on disk and replicated.
- **Producers** pick the partition by **key hash** (same key, same partition, so **per-key ordering**).
- **Consumers** are **pull-based** and track their **offset**. A **consumer group** shares a topic: **each partition is read by exactly one consumer in the group**, so parallelism is bounded by the partition count. Different groups read independently (**pub/sub for free**).
- **Retention:** keep data by **time or size** (days, weeks, forever), **not** by consumption. Consumers can **replay**. **Log compaction** keeps the latest value per key.
- **Durability and HA:** each partition has a **leader and follower replicas (ISR: in-sync replicas)**. `acks=all` + `min.insync.replicas=2` + replication factor 3 survives a broker loss with no data loss.
- **Speed secrets:** sequential disk I/O, OS page cache, **zero-copy** sends, batching, compression.
- **Exactly-once:** idempotent producers + transactions (within Kafka).
- Coordination now by **KRaft** (built-in Raft), replacing ZooKeeper.
- **Best for:** high-throughput event streaming, log aggregation, **CDC**, event sourcing, stream processing, feeding many downstream systems, analytics pipelines.

### Side by side

| Dimension | **RabbitMQ** | **Kafka** |
|-----------|--------------|-----------|
| Model | Message **queue** (broker routes) | Distributed **log** (consumers pull by offset) |
| After consumption | **Message deleted** | **Retained** (time/size based), replayable |
| Throughput | Tens of thousands msg/s per node | **Hundreds of thousands to millions msg/s per cluster** |
| Ordering | Per queue (breaks with competing consumers/retries) | **Per partition** (strong, by key) |
| Routing | **Rich** (exchanges, bindings, wildcards) | Simple (topic + partition key) |
| Consumer scaling | Add consumers to a queue freely | **Limited by partition count** |
| Latency | Very low per message | Low (ms) with batching |
| Replay / reprocess | No | **Yes** (reset offset) |
| Priority, per-message TTL | **Yes** | No |
| Ops complexity | Lower | Higher (partitions, brokers, rebalancing, retention) |
| Typical use | Jobs, emails, RPC, workflows | Event backbone, CDC, analytics, activity streams |

*Cloud equivalents:* **Amazon SQS** (queue) / **SNS** (pub/sub) / **Kinesis** (stream), **Google Pub/Sub**, **Azure Service Bus / Event Hubs**, **Apache Pulsar**.

## 4.2 Diagrams

**RabbitMQ routing**

```mermaid
flowchart LR
    P["Producer"] --> EX{"Exchange - topic type"}
    EX -->|"order.created"| Q1[("Queue: billing")]
    EX -->|"order.*"| Q2[("Queue: audit")]
    EX -->|"order.created"| Q3[("Queue: email")]
    Q1 --> C1["Billing consumer"]
    Q2 --> C2["Audit consumer"]
    Q3 --> C3["Email consumer"]
    Q1 -.->|"failed too many times"| DLX[("Dead letter exchange and queue")]
```

**Kafka topic, partitions and consumer groups**

```mermaid
flowchart LR
    PR["Producers - key = user_id"] --> P0["Partition 0 - offsets 0..n"]
    PR --> P1["Partition 1"]
    PR --> P2["Partition 2"]
    subgraph G1["Consumer group A - billing"]
        A1["Consumer A1"]
        A2["Consumer A2"]
    end
    subgraph G2["Consumer group B - analytics"]
        B1["Consumer B1"]
    end
    P0 --> A1
    P1 --> A1
    P2 --> A2
    P0 --> B1
    P1 --> B1
    P2 --> B1
```

**Kafka replication**

```mermaid
flowchart TB
    PROD["Producer acks=all"] --> L["Broker 1 - Leader of partition 0"]
    L -->|"replicate"| F1["Broker 2 - Follower in ISR"]
    L -->|"replicate"| F2["Broker 3 - Follower in ISR"]
    L -.->|"leader dies: a follower in ISR is elected"| F1
```

## 4.3 Trade-offs

> [!quote] Trade-offs: RabbitMQ vs Kafka
> - **Choose RabbitMQ** when you need flexible routing, per-message acks, priorities, delays and request/reply, and throughput is moderate.
> - **Choose Kafka** when you need very high throughput, **replay**, many independent consumers, strict per-key ordering, stream processing, or an **event backbone / CDC pipeline**.
> - **Kafka cost:** more operational complexity, partition count is hard to change later (changing it **breaks key-to-partition ordering**), and rebalancing pauses consumers.
> - **RabbitMQ cost:** doesn't scale to Kafka volumes, no replay, and deep queues degrade performance.
> - **Partition count trade-off:** more partitions give more parallelism but more open files, longer leader elections and more end-to-end latency.

## 4.4 FAANG Interview POV

**How it's tested**
- "Why Kafka here?" Your answer should include **retention/replay, consumer groups, ordering by key, throughput, and decoupling multiple consumers.**
- "How do you scale consumers?" Add consumers up to the partition count; plan partitions for the **target peak** upfront.
- "How do you keep order?" Partition by the entity key (`user_id`, `chat_id`, `order_id`).
- "How do you avoid duplicates and data loss?" `acks=all`, replication factor 3, idempotent consumers, commit offsets **after** processing.

**Common gotchas**
- Choosing Kafka for a simple background-job queue (over-engineering) or RabbitMQ for a 1M msg/s event backbone.
- **Hot partitions** from a skewed key (celebrity user ID). Fix: composite or salted keys.
- Committing offsets **before** processing (data loss on crash) or never (reprocessing storms).
- Assuming **global ordering** across partitions.

**Back-of-the-envelope**
- Rule of thumb: **~10 MB/s per partition** is a safe planning figure. For 500 MB/s you want **50+ partitions** (with headroom, e.g., 100).
- Storage = **throughput x retention x replication factor**. 100 MB/s x 7 days (604,800 s) x 3 = **~181 TB**.
- Typical broker handles **hundreds of MB/s**; a modest 3 to 6 broker cluster serves **hundreds of thousands of msgs/sec**.
- RabbitMQ node: ~**20 to 50k msgs/s** for persistent messages (varies a lot).

---

# 5. Search Infrastructure - Elasticsearch and Inverted Indexes

## 5.1 Core Concept and the "Why"

SQL `LIKE '%word%'` scans every row and cannot rank results, handle typos, or match word variants. **Full-text search** needs a data structure built for it: the **[[Inverted Index]]**.

### The Inverted Index
Instead of `document -> words`, store `word -> list of documents (postings list)`.

Build pipeline per document (**analysis**): **tokenize** (split into words), **lowercase**, remove **stop words**, **stem/lemmatize** (running to run), optionally **synonyms** and **n-grams**. Store for each term: doc IDs, term frequency, positions.

**Query:** analyze the query the same way, **look up each term's postings list**, **intersect/union** them, then **rank** by relevance (**TF-IDF**, modern default **BM25**: rewards rare terms, saturates term frequency, normalizes by document length). Add signals (popularity, recency, personalization).

### [[Elasticsearch]] (built on Apache Lucene; alternatives: OpenSearch, Solr)
- **Index** (like a table) is divided into **primary shards**; each shard is a Lucene index with **immutable segments** merged in the background. Each primary has **replicas** (HA + read throughput).
- A document goes to shard `hash(_id) mod primary_shards`. A search is **scatter-gather**: coordinator fans out to all shards (or one replica of each), each returns top-K, coordinator merges.
- **Near-real-time:** new docs become searchable after a **refresh (default ~1 second)**. A **translog** provides durability between flushes.
- Features: fuzzy matching, phrase queries, **aggregations/facets** (filters by category/price), geo queries, highlighting, autocomplete (edge n-grams, completion suggester).

> [!warning] Elasticsearch is a **search index, not your primary database**
> It is eventually consistent, not ACID, and shard counts are fixed per index at creation (reindexing needed to change). Keep the **source of truth in a DB** and feed the search index from it.

### Typical search architecture
1. Writes go to the **primary DB**.
2. Changes stream out via **CDC (change data capture) or an outbox into Kafka**.
3. An **indexer** consumes events and **updates Elasticsearch** (idempotently, by document ID/version).
4. A **search service** queries ES, often adds a **cache** for hot queries, then **hydrates** results from the DB/cache for fresh details.

### Autocomplete / typeahead (frequent follow-up)
- **Trie** of prefixes with top-K suggestions stored at each node (precomputed by a periodic offline job from query logs).
- Or ES **edge n-gram / completion suggester**.
- Heavy **caching** (CDN/Redis), debounce on the client, personalization layered on top.

## 5.2 Diagrams

**Inverted index**

```mermaid
flowchart LR
    subgraph DOCS["Documents"]
        D1["Doc 1: red running shoes"]
        D2["Doc 2: blue running jacket"]
        D3["Doc 3: red jacket"]
    end
    subgraph INDEX["Inverted index - term to postings list"]
        T1["red : Doc1, Doc3"]
        T2["running : Doc1, Doc2"]
        T3["jacket : Doc2, Doc3"]
        T4["shoes : Doc1"]
        T5["blue : Doc2"]
    end
    D1 --> T1
    D1 --> T2
    D1 --> T4
    D2 --> T2
    D2 --> T3
    D2 --> T5
    D3 --> T1
    D3 --> T3
```

**Search architecture with CDC**

```mermaid
flowchart LR
    APP["App"] -->|"write"| DB[("Primary DB - source of truth")]
    DB -->|"CDC or outbox"| K["Kafka"]
    K --> IDX["Indexer workers"]
    IDX --> ES[("Elasticsearch cluster")]
    U["User"] -->|"search query"| SS["Search Service"]
    SS --> RC[("Cache - hot queries")]
    SS --> ES
    SS -->|"hydrate details"| DB
```

**Scatter-gather query**

```mermaid
sequenceDiagram
    participant C as Client
    participant CO as Coordinating Node
    participant S1 as Shard 1
    participant S2 as Shard 2
    participant S3 as Shard 3
    C->>CO: search running shoes
    par scatter
        CO->>S1: query top 10
        CO->>S2: query top 10
        CO->>S3: query top 10
    end
    S1-->>CO: 10 hits with scores
    S2-->>CO: 10 hits with scores
    S3-->>CO: 10 hits with scores
    CO->>CO: merge and re-rank to global top 10
    CO-->>C: results
```

## 5.3 Trade-offs

> [!quote] Trade-offs: Search Engines
>
> | Pros | Cons |
> |------|------|
> | Fast full-text, ranking, fuzzy, facets | **Eventually consistent** (about 1 s refresh plus pipeline lag) |
> | Horizontally scalable via shards | **Not a primary store**; no real transactions |
> | Rich relevance tuning | Shard count fixed at creation; reindexing is expensive |
> | Aggregations for filtering UIs | Memory-hungry; deep pagination is costly (use `search_after`) |
> | | Extra pipeline (CDC, indexer) to build, monitor and reconcile |

> [!info] DB full-text vs a dedicated search engine
> Postgres/MySQL full-text search is fine for small datasets and simple needs (no extra infra). Move to Elasticsearch for **scale, relevance tuning, faceting, typo tolerance and complex queries**.

## 5.4 FAANG Interview POV

**How it's tested**
- "Design search for an e-commerce site / tweets / a document store." Draw **DB -> CDC -> Kafka -> indexer -> ES** and explain **why not query the DB**.
- Follow-ups: "How do you keep the index in sync?" "How do you handle updates and deletes?" "How do you rank?" "How do you shard the index?" "How do you do autocomplete?"

**Common gotchas**
- Treating Elasticsearch as the **only** copy of data.
- Forgetting **reindexing** strategy (alias swap with a new index for zero downtime).
- Dual-writing to DB and ES from the app (drift). Prefer **CDC/outbox**.
- Hot shards from a **skewed routing key** (e.g., custom routing by tenant).
- Offset pagination 10,000 results deep.

**Back-of-the-envelope**
- Shard sizing: aim for **10 to 50 GB per shard**. 5 TB of searchable data means ~100 to 500 primary shards (before replicas).
- Index size is often **1x to 1.5x of raw text**; replicas multiply it.
- A shard serves **tens to hundreds of queries/sec**; add **replicas** for read throughput.
- Freshness budget: **~1 s refresh + CDC/indexer lag (seconds)**, so say "searchable within a few seconds."

---

# Chapter 4 Summary

```mermaid
mindmap
  root((Speed and Decoupling))
    Caching
      Cache-aside - default
      Read-through
      Write-through
      Write-back
      Write-around
      Redis vs Memcached
    Eviction
      LRU hash map plus linked list
      LFU
      TinyLFU
    Failure modes
      Stampede - hot key
      Avalanche - many keys
      Penetration - missing keys
    Queues
      Point-to-point
      Pub/Sub
      At-least-once plus idempotency
      DLQ
      Outbox
    RabbitMQ vs Kafka
      Queue vs log
      Partitions and consumer groups
      Replay and retention
    Search
      Inverted index
      BM25
      Elasticsearch shards
      CDC pipeline
```

> [!tip] Ten-second recall
> - **Cache-aside + delete on write + TTL with jitter** is the safe default; know **stampede vs avalanche vs penetration**.
> - **LRU = hash map + doubly linked list, O(1).**
> - **Assume at-least-once; make consumers idempotent; use an outbox; keep a DLQ.**
> - **RabbitMQ = smart routing, deleted after ack. Kafka = replayable partitioned log, per-key order, massive throughput.**
> - **Search = inverted index; DB is the source of truth; feed ES with CDC.**

## Back-of-the-Envelope Additions

```text
Avg latency with cache   = hit% x t_cache + miss% x (t_cache + t_db)
95% hit ratio            -> DB load / 20
Cache sizing             ~ 20% of daily hot data (80/20 rule)
Bloom filter             ~ 10 bits/element for ~1% false positives
Kafka partition          ~ 10 MB/s planning figure
Kafka storage            = MB/s x retention seconds x replication factor
RabbitMQ node            ~ 20-50k msgs/s
Backlog drain time       = backlog / (consume rate - arrival rate after burst)
Elasticsearch shard      ~ 10-50 GB ; refresh ~1 s

Example: 100 MB/s x 7 days x RF3 = ~181 TB
Example: burst 10k/s for 60s, consumers 2k/s -> 480k backlog -> 240 s to drain
```

## Self-Test Questions

1. Walk through cache-aside on read and on write. Why delete instead of update?
2. Compare write-through, write-back and write-around. Which risks data loss?
3. A celebrity profile expires and your DB spikes. Name the problem and 3 fixes.
4. Distinguish cache stampede, avalanche and penetration.
5. Implement an LRU cache with O(1) get and put. What changes for LFU?
6. How would you guarantee a payment event is processed exactly once?
7. Explain the transactional outbox. What bug does it prevent?
8. When would you pick RabbitMQ over Kafka and vice versa?
9. You have 12 partitions and 20 consumers in one group. What happens?
10. Design product search: how does a price change in the DB reach the search index? What is the freshness SLA?
11. How would you build typeahead for 100M daily searches?

> [!example]- Answers to #3, #9 and #10
> **#3:** Cache stampede on a hot key. Fixes: single-flight mutex, stale-while-revalidate, probabilistic early refresh/background refresh, TTL jitter, local cache of hot keys.
> **#9:** Only 12 consumers get a partition; **8 sit idle**. Parallelism is capped at the partition count: plan partitions for peak consumer count.
> **#10:** DB commit -> CDC/outbox -> Kafka -> indexer (idempotent upsert by doc ID and version) -> Elasticsearch refresh (~1 s). Freshness SLA: **a few seconds** (eventual). For critical fields such as price, **hydrate from the DB or cache at read time**.

---

# Chapter 5 Resiliency, Distributed Coordination and Metrics

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> At scale, **something is always failing**. This chapter teaches how to structure services, survive partial failure, coordinate machines that disagree about reality, measure the system, and do the math that justifies your design.

**Topics**
1. [Microservices vs Monoliths](<#1. Microservices vs Monoliths>)
2. [Failure Handling - Timeouts, Retries, Circuit Breakers, DLQ](<#2. Failure Handling - Timeouts, Retries, Circuit Breakers, DLQ>)
3. [Distributed Coordination - Consensus, ZooKeeper, etcd](<#3. Distributed Coordination - Consensus, ZooKeeper, etcd>)
4. [Observability and Metrics](<#4. Observability and Metrics>)
5. [Back-of-the-Envelope Estimation](<#5. Back-of-the-Envelope Estimation>)

---

# 1. Microservices vs Monoliths

## 1.1 Core Concept and the "Why"

### Monolith
**One deployable unit** containing all features (UI, business logic, data access), usually one database.

**Strengths:** simple to build, test, debug, deploy; in-process calls (nanoseconds, no network failure); easy transactions (one DB).
**Pain at scale:** one bug can crash everything; must scale the **whole app** even if one module is hot; large teams step on each other; slow builds and risky deploys; one tech stack.

### [[Microservices]]
The system is split into **small, independently deployable services**, each owning **one business capability and its own data**, communicating over the network (REST, gRPC, events).

**Problems it solves:** **independent scaling** (scale only Search), **independent deployment** (many teams ship daily), **fault isolation**, **technology freedom**, and **team autonomy** (Conway's Law: architecture mirrors org structure).

**New problems it creates (the real cost):**
- **Network is unreliable:** latency, timeouts, partial failures (see next section).
- **Distributed data:** no cross-service joins or ACID transactions, so you need [[Saga Pattern]]s and eventual consistency.
- **Operational overhead:** service discovery, deployment pipelines, monitoring, tracing, versioning of APIs.
- **Testing and debugging** across many services is harder.

### Essential microservice patterns
| Pattern | Purpose |
|---------|---------|
| **Database per service** | Loose coupling; no shared schema |
| **[[API Gateway]]** | Single client entry point (Chapter 2) |
| **Service discovery** (Consul, Eureka, Kubernetes DNS) | Services find each other as instances come and go |
| **Saga** | Distributed transaction as a sequence of local transactions with compensating actions |
| **API composition / BFF** (Backend-for-Frontend) | Aggregate data from many services for a client |
| **CQRS** | Separate **write model** from optimized **read models** |
| **Event Sourcing** | Store state as an immutable sequence of events |
| **Service mesh** (Istio, Linkerd, Envoy sidecars) | mTLS, retries, timeouts, metrics between services, outside app code |
| **Strangler Fig** | Migrate monolith to services incrementally by routing features one at a time |

**Saga example (order):** `Create Order -> Reserve Inventory -> Charge Payment -> Ship`. If payment fails, run compensations: **release inventory, cancel order**. Two styles: **choreography** (services react to each other's events) and **orchestration** (a central coordinator drives the steps).

## 1.2 Diagrams

```mermaid
flowchart LR
    subgraph MONO["Monolith"]
        M["One deployable: Users + Orders + Payments + Search"] --> MDB[("One DB")]
    end
    subgraph MICRO["Microservices"]
        GW["API Gateway"] --> US["User Service"] --> UDB[("Users DB")]
        GW --> OS["Order Service"] --> ODB[("Orders DB")]
        GW --> PS["Payment Service"] --> PDB[("Payments DB")]
        GW --> SS["Search Service"] --> ES[("Search Index")]
    end
```

**Saga with compensation**

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant I as Inventory
    participant P as Payment
    participant S as Shipping
    O->>I: reserve items
    I-->>O: reserved
    O->>P: charge card
    P-->>O: payment FAILED
    Note over O: run compensations in reverse order
    O->>I: release items
    I-->>O: released
    O->>O: mark order cancelled
```

**Strangler fig migration**

```mermaid
flowchart LR
    C["Clients"] --> FAC["Routing facade"]
    FAC -->|"new feature"| NEW["New microservice"]
    FAC -->|"everything else"| OLD["Legacy monolith"]
    NEW -.->|"over time features move out"| OLD
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Monolith vs Microservices
>
> | Dimension | **Monolith** | **Microservices** |
> |-----------|--------------|-------------------|
> | Start-up speed | **Fast** | Slow (infrastructure first) |
> | Team size fit | Small teams | Many teams |
> | Deployment | All-or-nothing | Independent, frequent |
> | Scaling | Whole app | Per service |
> | Fault isolation | Weak | Strong (if resilience patterns are used) |
> | Data consistency | **ACID** easy | Eventual, sagas |
> | Latency | In-process calls | Network hops add up |
> | Operational complexity | Low | **High** |
> | Debugging | Stack trace | Distributed tracing needed |

> [!tip] Honest advice
> **Start with a well-structured (modular) monolith. Split into services when team size, scaling needs, or deployment friction demands it.** Microservices solve organizational scaling as much as technical scaling. "Distributed monolith" (services that must deploy together and share a DB) is the worst of both worlds.

## 1.4 FAANG Interview POV

**How it's tested**
- In a design you'll usually draw services. Justify boundaries (**by business capability / bounded context**), data ownership, and how services communicate (**sync for queries, async events for state changes**).
- "How do you handle a transaction across Order and Payment?" Saga with compensations and idempotent steps.
- "When would you NOT use microservices?" Small team, early product, unclear domain boundaries.

**Common gotchas**
- Too fine-grained services ("nano-services") causing chatty network calls.
- Shared database between services (hidden coupling).
- Long **synchronous call chains**: availability multiplies down. Five services at 99.9 percent each gives **0.999^5 = 99.5 percent** end-to-end.
- No timeout/retry policy; no tracing.

**Back-of-the-envelope**
- Each extra hop adds roughly **1 to 5 ms** (same datacenter) plus serialization; 10 sequential calls = **10 to 50 ms**. Parallelize.
- Composite availability: **multiply** for serial dependencies; for redundant parallel components `1 - (1 - a)^n`. Two 99 percent replicas give **99.99 percent**.
- Rough sanity check: Netflix runs **hundreds to thousands** of microservices, a startup should have **a handful**.

---

# 2. Failure Handling - Timeouts, Retries, Circuit Breakers, DLQ

## 2.1 Core Concept and the "Why"

In a distributed system **partial failure** is normal: a service is slow, a node is down, the network drops packets. Without protection, one slow dependency causes **cascading failure**: threads pile up waiting, upstreams exhaust resources, and everything collapses.

### The resilience toolkit

**1. Timeouts (always).** Never wait forever. Set timeouts on **every** network call, shorter than the caller's own timeout (**deadline propagation**), so the total budget holds.

**2. Retries with [[Exponential Backoff]] and Jitter.**
Retry **transient** failures only (timeouts, 503, connection reset), **not** client errors (400/404).
- **Backoff:** wait `base x 2^attempt` (100 ms, 200, 400, 800...), capped.
- **Jitter:** randomize the wait so thousands of clients don't retry in lockstep (**retry storm / thundering herd**).
- **Max attempts + retry budget** (e.g., retries <= 10 percent of traffic) to avoid amplifying an outage.
- Requires **[[Idempotency]]**: retrying a non-idempotent `POST /charge` can double-charge. Use **idempotency keys**.

**3. [[Circuit Breaker]].** Stops calling a failing dependency so it can recover and you fail fast.
- **Closed:** normal; count failures.
- **Open:** failure threshold exceeded, **calls fail immediately** (or use a fallback) for a cooldown period.
- **Half-open:** after the cooldown, allow a few **trial** requests; success closes the circuit, failure reopens it.

**4. Bulkhead.** Isolate resources (separate thread/connection pools per dependency) so one slow dependency can't consume everything, like watertight ship compartments.

**5. Fallbacks and graceful degradation.** Serve cached or default data, hide a non-critical widget, show "recommendations unavailable" instead of failing the page.

**6. Load shedding and rate limiting.** Under overload, **reject excess low-priority requests early** (HTTP 429/503) to keep serving the rest. **Backpressure** signals upstream to slow down.

**7. Health checks and timeouts for removal.** Liveness (restart if dead) and readiness (don't route traffic until ready) probes; LBs eject unhealthy nodes.

**8. [[Dead Letter Queue]] (DLQ).** For async processing: after N failed attempts a message is moved to a **DLQ** so it doesn't block the queue (**poison message**). Alert on DLQ depth, inspect, fix the bug, then **redrive** messages.

**9. Hedged requests.** Send a duplicate request to another replica if the first is slow (cuts tail latency, costs extra load).

**10. Redundancy and multi-AZ/region.** Remove single points of failure, then test with **chaos engineering** (Netflix Chaos Monkey).

## 2.2 Diagrams

**Circuit breaker state machine**

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures exceed threshold
    Open --> HalfOpen: cooldown timer expires
    HalfOpen --> Closed: trial requests succeed
    HalfOpen --> Open: trial request fails
```

**Retries with exponential backoff and jitter**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service - struggling
    C->>S: attempt 1
    S-->>C: 503
    Note over C: wait about 100 ms plus random jitter
    C->>S: attempt 2
    S-->>C: 503
    Note over C: wait about 200 ms plus jitter
    C->>S: attempt 3
    S-->>C: 503
    Note over C: wait about 400 ms plus jitter
    C->>S: attempt 4
    S-->>C: 200 OK
```

**Cascading failure vs bulkhead**

```mermaid
flowchart LR
    subgraph BAD["No isolation"]
        A1["API threads - one shared pool"] --> SLOW1["Slow Recommendation Service"]
        A1 --> OK1["Payment Service"]
        A1 -.->|"pool exhausted by slow calls: payments also fail"| X1["Total outage"]
    end
    subgraph GOOD["Bulkheads and breaker"]
        A2["API"] --> P1["Pool A: 20 threads"] --> SLOW2["Slow Recommendation Service - breaker open"]
        A2 --> P2["Pool B: 50 threads"] --> OK2["Payment Service - healthy"]
    end
```

**DLQ flow**

```mermaid
flowchart LR
    Q[("Main queue")] --> W["Worker"]
    W -->|"success: ack"| DONE["Done"]
    W -->|"fail: retry with backoff"| Q
    W -->|"fail after N attempts"| DLQ[("Dead Letter Queue")]
    DLQ --> ALERT["Alert and inspect"]
    ALERT -->|"fix bug then redrive"| Q
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Resiliency Patterns
>
> | Pattern | Benefit | Cost / Risk |
> |---------|---------|-------------|
> | Retries | Masks transient errors | **Amplifies overload** (retry storms), duplicates without idempotency, increases latency |
> | Circuit breaker | Fail fast, protect dependency | Tuning thresholds is tricky; may reject healthy requests briefly |
> | Timeouts | Frees resources | Too short: false failures; too long: resource exhaustion |
> | Bulkheads | Fault containment | Lower resource utilization (reserved capacity) |
> | Fallback/degradation | Better UX during failure | Stale or reduced functionality; extra code paths to test |
> | Load shedding | Protects core service | Some users get errors |
> | DLQ | Unblocks pipeline | Needs monitoring and a redrive process, or messages rot |

> [!warning] The retry multiplication trap
> If each of 3 layers retries 3 times, one failing call becomes **3 x 3 x 3 = 27 calls** at the bottom. **Retry at one layer only**, use budgets, and prefer circuit breakers.

## 2.4 FAANG Interview POV

**How it's tested**
- "What happens if service X is down or slow?" is asked about **every** dependency in your diagram. Respond with: **timeout, bounded retry with backoff + jitter, circuit breaker, fallback, and what the user sees.**
- "How do you make this payment API safe to retry?" Idempotency key stored with the result.
- "How do you prevent a retry storm after an outage?" Jitter, retry budgets, circuit breakers, load shedding, gradual traffic ramp-up.

**Common gotchas**
- Retrying **non-idempotent** operations; retrying on **every** error type; **no jitter**.
- Retrying at every layer (multiplicative amplification).
- No fallback story ("the page just errors").
- Forgetting that **timeouts must be shorter downstream than upstream**.

**Back-of-the-envelope**
- Backoff sequence from 100 ms, cap 10 s, 5 attempts: 0.1 + 0.2 + 0.4 + 0.8 + 1.6 = **~3.1 s** worst-case extra wait. Check this against your latency SLO.
- Circuit breaker typical config: open after **~50 percent failures over 20+ requests in 10 s**, cooldown **~30 s**.
- Retry budget: if retries may add at most **10 percent** extra load, a 10k QPS service sees <= 1k QPS of retries.

---

# 3. Distributed Coordination - Consensus, ZooKeeper, etcd

## 3.1 Core Concept and the "Why"

Multiple machines must sometimes **agree**: who is the leader, which config is current, who holds the lock, which nodes are alive. With unreliable networks and no shared clock, agreement is a hard problem solved by **consensus algorithms**.

### Typical coordination needs
- **Leader election:** one primary DB, one scheduler, one Kafka controller.
- **Distributed locks / mutual exclusion:** only one worker processes a job.
- **Service discovery and membership:** who is alive and where.
- **Configuration management and feature flags** with change notification.
- **Barriers and queues** across machines.

### Consensus: Paxos and Raft
**[[Raft]]** (designed to be understandable) elects a **leader** via randomized election timeouts; the leader appends client commands to a **replicated log**, and an entry is **committed once a majority (quorum) of nodes** has stored it. If the leader fails, followers elect a new one. **Paxos** solves the same problem (more complex). **ZAB** is ZooKeeper's variant.

**Quorum math:** a cluster of **N = 2f + 1** nodes tolerates **f** failures: 3 nodes tolerate 1, **5 nodes tolerate 2**. Use **odd** sizes (4 nodes tolerate no more than 3 do). Writes need a **majority**, so writes get **slower and less available** as N grows. Typically **3 or 5** nodes, never more than 7.

### Coordination services
| | **[[ZooKeeper]]** | **[[etcd]]** |
|--|--|--|
| Protocol | ZAB | Raft |
| Data model | Hierarchical **znodes** (like a filesystem), **ephemeral** and sequential nodes, **watches** | Flat key-value store with **leases (TTL)**, **watch** streams, transactions |
| Used by | Hadoop, **Kafka (legacy)**, HBase, many older systems | **Kubernetes** (all cluster state), CoreDNS, cloud-native tools |
| Also see | **Consul** (service discovery + KV), cloud managed equivalents | |

They are **small, strongly consistent (CP), low-throughput stores for metadata**, not for application data.

### Leader election recipe (ephemeral node / lease)
Each candidate tries to create the same **ephemeral** key (ZooKeeper) or acquire a **lease** key (etcd). The winner is leader; if it dies, its session or lease expires, the key disappears, and watchers **race to take over**.

### Distributed locks and the fencing token problem
A lock with a TTL can **expire while the holder is paused** (GC pause, network stall). The old holder wakes up believing it still has the lock and corrupts data. **Fix: fencing tokens.** The lock service issues a **monotonically increasing token** with every grant; the **resource (DB/storage) rejects writes carrying an older token**.

> [!warning] Redis locks (Redlock) controversy
> A Redis `SET key value NX PX ttl` lock is fine for **efficiency** (avoiding duplicate work). For **correctness** (money, inventory) use a consensus-backed lock with **fencing tokens**, or better, use **database transactions / optimistic concurrency** and avoid distributed locks altogether.

### Other coordination mechanisms
- **Gossip protocols** (Cassandra, Dynamo, Consul/Serf): nodes periodically exchange state with random peers; **scalable, eventually consistent membership** and failure detection.
- **Heartbeats + failure detectors** (phi accrual).
- **Logical clocks:** **Lamport clocks** and **vector clocks** order events without synchronized wall clocks. **Hybrid logical clocks (HLC)** and Google **TrueTime** (Spanner) bound clock uncertainty.
- **Split brain:** two nodes both believe they are leader. Prevented by **quorum**, **fencing**, and **STONITH**.

## 3.2 Diagrams

**Raft in one picture**

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: write x = 5
    L->>L: append to log
    par replicate
        L->>F1: AppendEntries
        L->>F2: AppendEntries
    end
    F1-->>L: ack
    Note over L: majority 2 of 3 reached - entry committed
    L-->>C: OK
    F2-->>L: ack later
```

**Leader election with ephemeral node**

```mermaid
flowchart TB
    subgraph ZK["ZooKeeper or etcd cluster - 3 or 5 nodes"]
        Z[("key: /election/leader")]
    end
    N1["Node 1 - wins and becomes leader"] -->|"create ephemeral key"| Z
    N2["Node 2 - follower"] -.->|"watch key"| Z
    N3["Node 3 - follower"] -.->|"watch key"| Z
    N1 -.->|"crashes: session expires, key deleted"| Z
    Z -.->|"notify watchers"| N2
    N2 -->|"retry create - becomes new leader"| Z
```

**Fencing token**

```mermaid
sequenceDiagram
    participant A as Client A
    participant LS as Lock Service
    participant R as Storage
    participant B as Client B
    A->>LS: acquire lock
    LS-->>A: granted with token 33
    Note over A: long GC pause - lock expires
    B->>LS: acquire lock
    LS-->>B: granted with token 34
    B->>R: write with token 34
    R-->>B: accepted
    A->>R: write with token 33
    R-->>A: REJECTED - token 33 is older than 34
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Coordination
>
> | Choice | Gain | Cost |
> |--------|------|------|
> | Consensus (Raft/ZAB) | Strong consistency, safe leader election | Needs majority; **write latency** ~ round trip to a majority; unavailable on the minority side of a partition (CP) |
> | Bigger cluster | Tolerates more failures | Slower writes, more network chatter |
> | Gossip | Highly scalable, always available | Eventual convergence only |
> | Lease/TTL locks | Auto-release if holder dies | **Clock/pause hazards**, need fencing |
> | Avoiding coordination (idempotency, optimistic concurrency, partitioning work by key) | Simplest, most scalable | Needs careful data-model design |

> [!tip] Best practice
> **Coordination is expensive and fragile; design to avoid it.** Partition work by key (each key has one owner), use idempotent operations and optimistic concurrency (`UPDATE ... WHERE version = ?`), and reserve consensus for the small control plane (leader, config, membership).

## 3.4 FAANG Interview POV

**How it's tested**
- "How do you ensure only one instance runs this cron job?" Leader election or a lease/lock; mention TTL, heartbeats, fencing.
- "How does your DB failover pick a new primary without split brain?" Quorum-based consensus.
- "Design a distributed lock service / leader election" appears as a standalone problem. Also ticket booking and inventory ("prevent double-booking", Chapter 8).

**Common gotchas**
- A lock **without expiry** (a crashed holder blocks forever) or **with expiry but no fencing**.
- Using ZooKeeper/etcd as a **general-purpose database** (they are for small metadata, KBs not GBs).
- Even-sized clusters; clusters spanning high-latency regions (slow commits).
- Believing wall-clock timestamps from different machines are trustworthy for ordering.

**Back-of-the-envelope**
- 3-node cluster: tolerates **1** failure; 5-node: tolerates **2**. Commit latency = **intra-DC RTT (~1 to 2 ms)** to a majority; cross-region adds **tens to 100+ ms**.
- etcd/ZooKeeper handle on the order of **thousands to tens of thousands of writes/sec**, with a recommended data size of **~8 GB or less** (etcd default quota is 2 GB).
- Leader election after failure: typically **seconds** (election timeout 150 to 300 ms in Raft plus detection time; session timeout ~ seconds in ZooKeeper).

---

# 4. Observability and Metrics

## 4.1 Core Concept and the "Why"

You can't fix or scale what you can't see. **[[Observability]]** is the ability to understand internal state from external outputs, via three pillars:

| Pillar | What | Tools |
|--------|------|-------|
| **Metrics** | Numeric time series (QPS, latency percentiles, CPU, queue depth) | Prometheus, Grafana, Datadog, CloudWatch |
| **Logs** | Discrete event records (structured JSON with request ID) | ELK/OpenSearch, Loki, Splunk |
| **Traces** | The path of **one request across services** with timing per hop | Jaeger, Zipkin, OpenTelemetry, X-Ray |

### Key metric frameworks
- **The Four Golden Signals (Google SRE):** **Latency, Traffic, Errors, Saturation.**
- **RED** (for services): **R**ate, **E**rrors, **D**uration. **USE** (for resources): **U**tilization, **S**aturation, **E**rrors.
- **Percentiles, not averages:** track **p50, p95, p99, p99.9**. Averages hide the slow tail that real users feel. **Tail latency amplifies with fan-out:** a request touching 100 backends with 1 percent slow each is slow **63 percent** of the time.

### SLI, SLO, SLA, error budget
- **SLI (Indicator):** a measured value (e.g., fraction of requests under 300 ms and non-5xx).
- **SLO (Objective):** the internal target (e.g., **99.9 percent** over 30 days).
- **SLA (Agreement):** the contractual promise with penalties (looser than the SLO).
- **Error budget:** `1 - SLO` = allowed unreliability. 99.9 percent leaves **43.2 min/month**. Burn it down by shipping risk; if exhausted, freeze features and fix reliability.

### Alerting principles
Alert on **symptoms users feel** (error rate, latency SLO burn rate), not every cause (CPU 80 percent). Every alert should be **actionable** and linked to a **runbook**. Use **distributed tracing with a correlation/request ID** propagated through every service and queue.

## 4.2 Diagrams

```mermaid
flowchart LR
    subgraph SVC["Services"]
        A["Service A"]
        B["Service B"]
        C["Service C"]
    end
    A -->|"metrics"| PROM[("Prometheus - TSDB")]
    B -->|"metrics"| PROM
    C -->|"metrics"| PROM
    A -->|"structured logs"| LOG[("Log pipeline - Kafka to Elasticsearch")]
    B -->|"structured logs"| LOG
    C -->|"structured logs"| LOG
    A -->|"spans"| TR[("Tracing backend - Jaeger")]
    B -->|"spans"| TR
    C -->|"spans"| TR
    PROM --> GRAF["Grafana dashboards"]
    PROM --> AM["Alertmanager - pager"]
    LOG --> GRAF
    TR --> GRAF
```

**Distributed trace**

```mermaid
sequenceDiagram
    participant G as Gateway - trace id abc123
    participant O as Order Service
    participant I as Inventory
    participant P as Payment
    G->>O: POST /orders with trace id abc123
    O->>I: reserve - span 40 ms
    I-->>O: ok
    O->>P: charge - span 220 ms - slowest
    P-->>O: ok
    O-->>G: 201 total 290 ms
    Note over G,P: One trace id shows where the time went
```

## 4.3 Trade-offs

> [!quote] Trade-offs: Observability
> - **Detail vs cost:** high-cardinality metrics (per user/URL labels) and verbose logs explode storage and cost. **Sample traces** (head-based 1 percent, or tail-based for errors/slow requests).
> - **Averages vs percentiles:** averages are cheap but misleading; histograms cost more but show the truth.
> - **Tight SLOs vs velocity:** each extra nine costs disproportionately more (engineering, redundancy). Pick the SLO users actually need.
> - **Push vs pull metrics:** pull (Prometheus) simplifies discovery and health; push suits short-lived jobs.

## 4.4 FAANG Interview POV

**How it's tested**
- Close your design with **monitoring**: "I'd track p99 latency, error rate, queue lag, cache hit ratio, replication lag, and alert on SLO burn." Also: "How would you debug increased latency?" (follow a trace; check dependencies, saturation, recent deploys, cache hit ratio, GC, slow queries).
- Define **SLOs** for the system you designed (e.g., "99.99 percent availability for reads, p99 < 200 ms").

**Common gotchas**
- Using **average latency** as the headline metric.
- Alerting on causes instead of symptoms (alert fatigue).
- No correlation IDs across async boundaries.
- Forgetting **business metrics** (orders/min, streams started) alongside system metrics.

**Back-of-the-envelope**
- Error budget: 99.9 percent = **43.2 min/month** (**8.76 h/year**); 99.99 percent = **4.3 min/month**; 99.999 percent = **26 s/month**.
- Monitoring data volume: 1,000 hosts x 500 metrics x 1 point/10 s = **50k points/s = ~4.3B points/day**; at ~2 bytes/point compressed (Prometheus-like) that is **~8.6 GB/day**. Plan retention tiers (high resolution for days, downsampled for months).
- Logs: 10k req/s x 1 KB/log line x 5 lines = **50 MB/s = ~4.3 TB/day**: sample or filter.

---

# 5. Back-of-the-Envelope Estimation

## 5.1 Core Concept and the "Why"

Estimation shows **whether a design is feasible** and **which component will break first**, before you commit to it. In interviews it justifies choices like "we need sharding" or "a single Redis is enough". **Round aggressively**, state assumptions, and focus on the **order of magnitude**.

### Powers of two and data units

| Power | Approx. | Name |
|-------|---------|------|
| 2^10 | 1 thousand | 1 KB |
| 2^20 | 1 million | 1 MB |
| 2^30 | 1 billion | 1 GB |
| 2^40 | 1 trillion | 1 TB |
| 2^50 | 1 quadrillion | 1 PB |

### Latency Numbers Every Programmer Should Know (approximate, modern hardware)

| Operation | Latency |
|-----------|---------|
| L1 cache reference | ~1 ns |
| Branch mispredict | ~3 ns |
| L2 cache reference | ~4 ns |
| Mutex lock/unlock | ~17 ns |
| Main memory (RAM) reference | ~100 ns |
| Compress 1 KB (fast codec) | ~2 to 3 microseconds |
| Send 1 KB over 1 Gbps network | ~10 microseconds |
| Read 4 KB randomly from **SSD** | ~16 to 100 microseconds |
| Read 1 MB sequentially from RAM | ~3 to 10 microseconds |
| **Round trip within same datacenter** | **~0.5 ms** |
| Read 1 MB sequentially from SSD | ~50 to 200 microseconds (about 1 ms in older figures) |
| **HDD seek** | **~2 to 10 ms** |
| Read 1 MB sequentially from HDD | ~1 to 5 ms (older figures cite ~20 ms) |
| **Cross-continent round trip (e.g., US to Europe)** | **~100 to 150 ms** |

> [!tip] Ratios to remember
> **Memory is ~1,000x faster than SSD, ~100,000x faster than HDD seeks, and ~1,000,000x faster than a cross-continent round trip.** Network hops dominate: **minimize round trips, batch, cache, compress, keep data close to compute.**

### The estimation toolkit

**Time shortcuts:** 1 day = **86,400 s** (use **~10^5**); 1 month = ~2.5M s; 1 year = ~31.5M s (**~3 x 10^7**).

**Traffic (QPS):**
`QPS = (DAU x actions per user per day) / 86,400`; **Peak QPS = 2x to 5x average** (use 3x if unsure).
Shortcut: **1M requests/day = ~12 QPS**; **100M/day = ~1,200 QPS**; **1B/day = ~12k QPS**.

**Storage:** `records/day x bytes/record x 365 x years x replication factor` (plus indexes ~ +20 to 50 percent, and growth).

**Bandwidth:** `QPS x average payload size`. Ingress and egress separately; convert bytes to bits (x8).

**Memory (cache):** `~20 percent of daily hot data`.

**Servers:** `peak QPS / QPS per server`, then add **30 to 50 percent headroom** and redundancy across AZs.

**Availability math:** 99.9 percent = 8.76 h/yr; 99.99 percent = 52.6 min/yr; 99.999 percent = 5.26 min/yr.

### Reference capacity numbers (order of magnitude)
- Web/app server: **1k to 10k simple req/s** (hundreds if heavy).
- Relational DB node: **thousands to tens of thousands of reads/s**, **hundreds to a few thousand writes/s**.
- Redis node: **100k+ ops/s**. Kafka partition: **~10 MB/s**. Cassandra node: **10k+ writes/s**.
- Typical object sizes: tweet text **~300 B** (about 1 KB with metadata), profile **~1 KB**, photo **~200 KB to 3 MB**, 1 min of 1080p video **~10 to 100 MB** depending on bitrate, audio song **~3 to 5 MB**.

## 5.2 Diagrams

**Estimation workflow**

```mermaid
flowchart TD
    A["State assumptions: users, DAU, actions per user"] --> B["Compute average QPS and peak QPS"]
    B --> C["Compute storage per day, per year, with replication"]
    C --> D["Compute bandwidth in and out"]
    D --> E["Size cache memory: 20 percent of hot data"]
    E --> F["Servers needed = peak QPS / capacity, plus headroom"]
    F --> G["Identify the bottleneck and design for it"]
```

**Worked example: Twitter-like service**

```mermaid
flowchart LR
    U["300M MAU, 100M DAU"] --> W["Writes: 100M x 2 tweets/day = 200M/day = 2.3k QPS avg, 7k peak"]
    U --> R["Reads: 100M x 100 views/day = 10B/day = 116k QPS avg, 350k peak"]
    W --> S["Storage: 200M x 300 B = 60 GB/day = 22 TB/year text only"]
    R --> N["Egress: 350k QPS x 1 KB = 350 MB/s = 2.8 Gbps peak"]
```

## 5.3 Trade-offs

> [!quote] Trade-offs: Estimation
> - **Precision vs speed:** interviews reward **orders of magnitude, clear assumptions and sanity checks**, not exact digits. Round 86,400 to 100,000.
> - **Averages vs peaks:** designing for the average fails; designing for an extreme peak wastes money. Use 2 to 5x, and plan autoscaling for events.
> - **Over-provisioning vs cost:** headroom (30 to 50 percent) buys resilience and growth but costs money.
> - **Read vs write skew:** estimates must be split by read and write because the architecture differs for each.

## 5.4 FAANG Interview POV

**How it's tested**
- Step 2 of every interview (Chapter 6). The interviewer wants to see: **assumptions stated, math visible, a conclusion drawn** ("write QPS is small, reads are huge, so cache and replicas matter; storage is 20 TB/year, so sharding is a later problem").
- They may nudge numbers to see if your design adapts ("now 10x users").

**Common gotchas**
- Mixing **bits and bytes**, or MB and Mb.
- Forgetting **peak factor, replication factor, or metadata/index overhead**.
- Estimating without **using** the result in the design.
- Spending 15 minutes on arithmetic. **Budget about 5 minutes.**
- Not separating **hot vs cold** data.

**Worked example: URL shortener**
```text
Assumptions: 100M new URLs/month, read:write = 100:1, keep 5 years, 500 B per record
Write QPS        = 100M / (30 x 86,400) = ~40 writes/s ; peak ~120
Read QPS         = 40 x 100 = 4,000 reads/s ; peak ~12,000
Records (5 yrs)  = 100M x 12 x 5 = 6 billion
Storage          = 6B x 500 B = 3 TB (x3 replication = ~9 TB) -> fits a small sharded cluster
Short code length: 62^7 = 3.5 trillion > 6 billion -> 7 characters suffice
Cache            : 20% of daily reads' data ; 4,000 x 86,400 = 345M reads/day x 500 B = 172 GB/day -> cache ~35 GB
Bandwidth        : 4,000 x 500 B = 2 MB/s -> trivial
Conclusion       : read-heavy, small data; Redis cache + a few DB replicas, shard later
```

**Worked example: video platform storage**
```text
Assumptions: 500 hours of video uploaded per minute (YouTube-scale), avg 1 GB per raw hour,
             stored in ~5 renditions (total ~3x raw after compression)
Per day          = 500 x 60 x 24 = 720,000 hours/day
Raw storage      = 720,000 GB = ~720 TB/day ; with renditions ~2 PB/day
Per year         = ~730 PB/year -> object storage + tiering + CDN are mandatory
```

---

# Chapter 5 Summary

```mermaid
mindmap
  root((Resiliency and Metrics))
    Microservices
      Bounded contexts
      DB per service
      Saga
      Service mesh
      Start with modular monolith
    Failure handling
      Timeouts
      Retries plus backoff plus jitter
      Circuit breaker
      Bulkhead
      Load shedding
      DLQ
      Idempotency
    Coordination
      Raft and Paxos
      ZooKeeper and etcd
      Leader election
      Fencing tokens
      Gossip
    Observability
      Metrics logs traces
      Golden signals
      SLI SLO SLA
      Percentiles
    Estimation
      Latency numbers
      QPS storage bandwidth
      Peak 2-5x
```

> [!tip] Ten-second recall
> - **Microservices trade simplicity for independence**; availability multiplies down a call chain.
> - **Every remote call: timeout + bounded retry (backoff + jitter, idempotent) + circuit breaker + fallback.**
> - **Retry at one layer only**; protect with bulkheads and load shedding; poison messages go to a **DLQ**.
> - **Consensus needs a majority (N = 2f+1)**; locks need **fencing tokens**; avoid coordination when possible.
> - **Percentiles over averages; alert on symptoms and SLO burn.**
> - **Estimate: QPS = DAU x actions / 86,400; peak 2-5x; storage x replication; always conclude with a design decision.**

## Back-of-the-Envelope Additions

```text
Seconds/day ~ 10^5 ; seconds/year ~ 3 x 10^7
1M req/day = 12 QPS ; 1B req/day = 12k QPS
Memory 100 ns | SSD random 16-100 us | HDD seek 2-10 ms | DC RTT 0.5 ms | Cross-continent 100-150 ms
Serial availability     = a1 x a2 x ... ; parallel redundancy = 1 - (1-a)^n
Error budget 99.9%      = 43.2 min/month ; 99.99% = 4.3 min/month ; 99.999% = 26 s/month
Quorum                  : N = 2f+1 tolerates f failures (3->1, 5->2)
Fan-out tail latency    : P(slow) = 1 - (1-p)^n   (100 backends at 1% slow -> 63%)
```

## Self-Test Questions

1. When would you split a monolith? What is a "distributed monolith"?
2. Five services in series each have 99.9 percent availability. What is the total? How do you improve it?
3. Describe retries with exponential backoff and jitter. Why is jitter needed?
4. Explain the three circuit breaker states.
5. Why can retrying a payment API be dangerous, and how do you make it safe?
6. A downstream service is slow and your whole API is timing out. What patterns apply?
7. How does Raft elect a leader and commit a write? How many failures does a 5-node cluster tolerate?
8. Explain how a fencing token prevents a stale lock holder from corrupting data.
9. Name the four golden signals. Why p99 and not the average?
10. Estimate QPS, storage and bandwidth for a service with 50M DAU where each user uploads 2 photos of 1 MB per day and views 50 photos.

> [!example]- Answers to #2 and #10
> **#2:** 0.999^5 = **~99.5 percent** (about 44 hours/year downtime). Improve with redundancy (parallel replicas), async decoupling (queues instead of sync calls), caching and fallbacks to reduce hard dependencies.
> **#10:** Uploads: 100M photos/day = 1,160/s avg (~3.5k peak). Views: 2.5B/day = 29k/s avg (~87k peak). Storage: 100M x 1 MB = **100 TB/day**, **~36 PB/year** raw (x replication/ erasure coding ~1.5 to 3x). Egress: 87k x ~200 KB thumbnail/medium = **~17 GB/s peak** (~140 Gbps), so a **CDN is mandatory**.

---

# Chapter 6 The FAANG System Design Interview Framework

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] Chapter Goal
> Knowing the components is half the battle. The interview is a **structured conversation** judged on how you **scope, reason, prioritize and communicate**. This chapter gives you a repeatable playbook for the 45 to 60 minutes.

**Topics**
1. [The 4-Step Framework](<#1. The 4-Step Framework>)
2. [Driving the Interview and Communicating Trade-offs](<#2. Driving the Interview and Communicating Trade-offs>)
3. [Building Block Cheat Sheet and Question Archetypes](<#3. Building Block Cheat Sheet and Question Archetypes>)
4. [Full Worked Example - Pastebin](<#4. Full Worked Example - Pastebin>)

---

# 1. The 4-Step Framework

## 1.1 Core Concept and the "Why"

System design questions are **deliberately vague** ("Design Instagram"). There is no single right answer. Interviewers evaluate **how you think**: do you clarify before building, quantify before choosing, communicate trade-offs, and find bottlenecks? A framework prevents the two classic failures: **jumping into boxes and arrows with no requirements** and **running out of time before the deep dive**.

### Time budget (45-minute interview)

| Step | Time | Goal |
|------|------|------|
| **1. Understand the Goal and Scope** | ~5 to 7 min | Requirements, constraints, scope |
| **2. Estimations** | ~3 to 5 min | Scale, which decides the architecture |
| **3. High-Level Design** | ~10 to 15 min | API, data model, core components, end-to-end flows |
| **4. Deep Dives and Bottlenecks** | ~15 to 20 min | Scaling, failures, trade-offs on the hardest parts |
| Wrap-up | ~2 to 3 min | Summary, monitoring, extensions |

```mermaid
flowchart LR
    S1["1. Understand goal and scope - 5-7 min"] --> S2["2. Estimations - 3-5 min"]
    S2 --> S3["3. High-level design - 10-15 min"]
    S3 --> S4["4. Deep dives and bottlenecks - 15-20 min"]
    S4 --> S5["Wrap up - 2-3 min"]
    S4 -.->|"interviewer redirects"| S3
```

### Step 1: Understand the Goal and Scope
**Never start designing before asking questions.** Aim for 4 to 8 sharp ones.

- **Functional requirements** (what the system does): list 3 to 5 core features and **explicitly cut the rest**. ("Post, follow, view feed. Out of scope: DMs, ads, stories.")
- **Non-functional requirements (NFRs):** the real drivers of design.
  - **Scale:** users, DAU, read/write ratio, data size, growth.
  - **Availability vs consistency** ([[CAP Theorem]]): can feeds be stale? Can money be?
  - **Latency:** p99 targets (feed < 200 ms, video start < 2 s).
  - **Durability, security/privacy, compliance** (GDPR), **geography** (multi-region?).
  - **Extensibility and cost.**
- **Constraints and clarifications:** mobile vs web, existing infrastructure, real-time or batch.

> [!tip] Say it out loud
> *"Before I design, I want to confirm scope. I'll focus on X, Y, Z and treat A, B as out of scope. For non-functional, I'll assume 100M DAU, read-heavy, eventual consistency for the feed but strong consistency for payments. Does that sound right?"*

### Step 2: Estimations
Use [[Back-of-the-Envelope Estimation]] from Chapter 5: **QPS (avg and peak), storage (with replication), bandwidth, cache size.** Finish with a **conclusion that shapes the design**: "Reads dominate at ~100k QPS, so cache and replicas; storage ~1 PB/year, so object storage plus a CDN."

### Step 3: High-Level Design
1. **API design** (3 to 6 core endpoints; REST by default, name idempotency and pagination).
2. **Data model** (key entities, relationships, **choice of database and why**, shard key).
3. **Draw the architecture:** clients, [[CDN]], [[Load Balancers]], [[API Gateway]], services, caches, databases, queues, blob storage.
4. **Walk the main flows end to end** (write path, read path) with a concrete request.
5. Keep it **simple first**: the version that works at small scale, then evolve.

### Step 4: Deep Dives and Bottlenecks
Pick the **hardest 2 to 3 parts** (let the interviewer steer) and go deep:
- **Scale the bottleneck:** sharding, caching, replication, fan-out strategy, hot keys.
- **Reliability:** SPOFs, failure of each component, multi-region, data loss, [[Circuit Breaker]], retries, DLQ.
- **Consistency and correctness:** race conditions, idempotency, double-booking, ordering.
- **Performance and cost:** latency budget, CDN, compression, batching, tiered storage.
- **Operational:** monitoring, SLOs, deployments, rollbacks, security and abuse.
- **Evolution:** "what changes at 10x?"

## 1.2 Diagrams

**What a high-level design diagram usually contains**

```mermaid
flowchart TB
    CL["Clients - web and mobile"] --> CDN["CDN"]
    CL --> DNS["DNS and GeoDNS"]
    DNS --> LB["Load Balancer"]
    LB --> GW["API Gateway - auth, rate limit"]
    GW --> S1["Service A"]
    GW --> S2["Service B"]
    S1 --> CA[("Cache - Redis")]
    S1 --> DB[("Primary DB plus replicas, sharded")]
    S2 --> Q["Queue or Kafka"]
    Q --> W["Async workers"]
    W --> BL[("Blob storage")]
    W --> ES[("Search index")]
    S1 --> OBS["Metrics, logs, traces"]
```

**How a good interview flows**

```mermaid
sequenceDiagram
    participant Y as You
    participant I as Interviewer
    Y->>I: clarify functional and non-functional requirements
    I-->>Y: confirms or adjusts scope
    Y->>I: estimates - concludes read heavy, 100k QPS
    Y->>I: API, data model, high-level diagram
    I-->>Y: probes - how would you scale the feed
    Y->>I: deep dive with trade-offs
    I-->>Y: injects failure or 10x traffic
    Y->>I: adapts design, names trade-offs
    Y->>I: summary, bottlenecks, monitoring, next steps
```

## 1.3 Trade-offs

> [!quote] Trade-offs: How to spend your time
> - **Breadth vs depth:** cover all components at a high level first (breadth), then go deep where it matters. Going deep too early means never finishing the design; staying shallow means no "senior" signal.
> - **Structure vs flexibility:** follow the framework, but **let the interviewer redirect you**. If they dive into something, follow them, since they're telling you what they're testing.
> - **Simplicity vs completeness:** start with the simplest design that meets requirements, then add complexity **only to remove a named bottleneck**.
> - **Accuracy vs speed in math:** round aggressively.

## 1.4 FAANG Interview POV

**What interviewers score (typical rubric)**
1. **Problem exploration:** clarifying questions, scoping, prioritization.
2. **Technical breadth:** knows the building blocks and when to use them.
3. **Technical depth:** can go 2 to 3 levels deeper on any chosen component.
4. **Trade-off reasoning:** explains why, with alternatives and costs.
5. **Quantitative thinking:** estimations drive decisions.
6. **Communication and collaboration:** structured, signposted, receptive to hints.
7. **Practicality and ownership:** failure modes, monitoring, operability, cost.

**What changes with level (general pattern)**
- **Mid-level:** a working design with solid components; interviewer drives much of the depth.
- **Senior:** you **drive the conversation**, identify bottlenecks yourself, and justify trade-offs.
- **Staff+:** you challenge requirements, reason about **org, cost, migration, multi-year evolution**, and handle ambiguity and cross-system impact.

**Company flavors (tendencies, not rules)**
- **Meta:** product-flavored, scale (feeds, messaging), fast pace, data models and fan-out.
- **Amazon:** emphasis on **operational excellence, cost, failure handling**, and Leadership Principles woven in.
- **Google:** scale, distributed systems fundamentals, clean reasoning, data structures behind systems.
- **Netflix:** **resilience, streaming, CDN, microservices at scale**, senior ownership.
- **Apple:** product quality, **privacy and security**, reliability and integration across devices.

**Common gotchas (red flags)**
- Starting with the architecture before requirements.
- **Buzzword soup** (Kafka, Cassandra, Kubernetes everywhere) without justification.
- No numbers or numbers never used.
- Treating every component as infinitely reliable.
- Silence for long stretches; not thinking aloud.
- Ignoring hints or fighting the interviewer's redirect.
- Designing for Google scale when the requirements say 10k users.

**Back-of-the-envelope reminders for the 5-minute estimate**
- DAU x actions / 100,000 = QPS (then x3 for peak).
- Bytes per record x records/day x 365 x years x 3 (replication).
- Always end with: **"So the system is read-heavy / write-heavy / storage-heavy / bandwidth-heavy, which means..."**

---

# 2. Driving the Interview and Communicating Trade-offs

## 2.1 Core Concept and the "Why"

A system design interview is a **collaborative working session**, not an exam. The interviewer is simulating a **design review with a colleague**. You are expected to **lead**, but also to **listen**.

### How to drive
- **Signpost the plan:** "I'll clarify requirements, estimate scale, sketch the high-level design, then deep-dive into the feed generation and storage. Does that work?"
- **Announce transitions:** "I think I have enough on requirements; let me estimate scale."
- **Offer options, then decide:** "We could fan out on write or on read. Let me compare them and pick one."
- **Check in, don't wait for permission:** "Should I go deeper here or move on to the data model?"
- **Park topics:** "Authentication matters, but I'll treat it as handled by the gateway and return if time permits."
- **Use the whiteboard well:** left to right flow, label arrows with protocols/data, number the steps, keep a legend of key numbers in a corner.
- **Handle hints:** a hint ("What if the user has 50M followers?") means *you missed something important*; acknowledge it and adapt.
- **Recover from mistakes:** state the issue, fix it, move on. ("That would create a hot partition; let me change the key.")

### How to communicate trade-offs (the highest-signal skill)
Every decision has a cost. A senior answer **names the alternative, the criteria, the choice, and the downside you accept**.

**Template:** *"Option A gives X but costs Y. Option B gives Z but costs W. Given **our requirement** of R, I choose A, and I'd mitigate its downside with M."*

**Example phrases**
- "I'm choosing **eventual consistency** for likes because losing strict accuracy for a few seconds is acceptable and it buys availability and low latency. For payments I'd choose strong consistency."
- "A **cache** improves read latency and protects the DB, but introduces staleness; I'll use **cache-aside with a 5-minute TTL and delete-on-write**."
- "**Fan-out on write** makes reads fast but is expensive for celebrities, so I'll use a **hybrid**."
- "This adds operational complexity; at the stated scale a single Postgres with replicas is enough, so **I'd defer sharding** until we cross ~X writes/s."

### The trade-off dimensions to always have ready
Consistency vs availability vs latency ([[CAP Theorem]], PACELC) · Read vs write optimization · Latency vs throughput · Cost vs performance · Simplicity vs flexibility · Push vs pull · Sync vs async · Precompute vs compute on demand · Storage vs compute · Strong vs eventual · Build vs buy.

### A reusable bottleneck checklist (run it on every design)
1. **Single points of failure?** (LB, DB primary, gateway, queue, cache)
2. **What breaks at 10x traffic?** (DB writes? one hot key? bandwidth?)
3. **What happens when each dependency fails or slows?**
4. **Hot spots / skew?** (celebrity, viral item, time-based key)
5. **Data consistency anomalies?** (duplicates, double-booking, stale reads)
6. **Cost drivers?** (egress, storage tiers, over-provisioning)
7. **Security and abuse?** (auth, rate limiting, PII, DDoS)
8. **Observability?** (SLIs, alerts, tracing)

## 2.2 Diagrams

**Decision narration loop**

```mermaid
flowchart LR
    R["State the requirement"] --> O["List 2-3 options"]
    O --> C["Compare against the requirement"]
    C --> D["Decide"]
    D --> A["Acknowledge the downside and mitigation"]
    A --> N["Move to next decision"]
```

**Evolving the design under questioning**

```mermaid
flowchart TB
    V1["V1: single server plus DB"] -->|"bottleneck: CPU and availability"| V2["V2: LB plus stateless app servers"]
    V2 -->|"bottleneck: DB reads"| V3["V3: cache plus read replicas"]
    V3 -->|"bottleneck: DB writes and size"| V4["V4: shard the DB"]
    V4 -->|"bottleneck: slow synchronous work"| V5["V5: queues and async workers"]
    V5 -->|"bottleneck: global latency"| V6["V6: CDN and multi-region"]
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Interview behavior
> - **Confidence vs humility:** be decisive, but when you don't know something, say *"I haven't used X in production; conceptually it works like Y, and I'd validate Z."* Bluffing is penalized more than a gap.
> - **Speed vs rigor:** state your assumptions quickly instead of agonizing; they can be corrected.
> - **Novelty vs proven tech:** prefer boring, proven components; justify exotic ones.
> - **Talking vs listening:** pause for the interviewer's cues at every major decision.

## 2.4 FAANG Interview POV

**How it's tested**
- Interviewers deliberately **change requirements midstream** ("now it needs to work offline", "now 100x traffic", "now the cache cluster just died") to test **adaptability and principled reasoning**.
- They watch for **tradeoff language** without prompting.

**Common gotchas**
- Defending a flawed design instead of adapting.
- Saying "it depends" without then deciding.
- Listing technologies instead of explaining **why**.
- Leaving no time for a summary: always finish with **a 60-second recap** of the design, key trade-offs, known limitations and next steps.

**Practice plan (turn this into skill)**
- Do **2 to 3 timed mock designs per week**, out loud, with a whiteboard/Excalidraw.
- After each: write down **numbers, key decisions, trade-offs, mistakes**.
- Re-do the same question one week later without notes.
- Practice **one-sentence justifications** for each major component.

---

# 3. Building Block Cheat Sheet and Question Archetypes

## 3.1 Core Concept and the "Why"

Most questions are **combinations of a small set of patterns**. Recognizing the archetype tells you which building blocks to reach for first.

### Requirement to component mapping

| If you hear... | Reach for... | Chapter |
|----------------|--------------|---------|
| Global users, static/media content | [[CDN]], object storage | 2, 3 |
| Read-heavy | Cache, read replicas, CDN, denormalization | 3, 4 |
| Write-heavy | Sharding, LSM-based store (Cassandra), queues, batching | 3, 4 |
| Spiky or slow work | [[Message Queue]], workers, backpressure | 4 |
| Real-time updates | [[WebSockets]] / SSE, pub/sub, connection registry | 1, 8 |
| Search | Inverted index, [[Elasticsearch]], CDC | 4 |
| Unique IDs | Snowflake, UUIDv7, ticket server | 3 |
| Hot keys / celebrities | Hybrid fan-out, key salting, local caches | 3, 7 |
| Never double-process / double-book | Idempotency keys, DB constraints, locks, fencing | 4, 5, 8 |
| High availability | Replication, multi-AZ, health checks, circuit breakers | 3, 5 |
| Leader / lock / config | ZooKeeper / etcd / Raft | 5 |
| Rate limiting / abuse | Token bucket at the gateway | 2 |
| Analytics / metrics | Kafka, stream processing, columnar warehouse | 4 |
| Geospatial | Geohash, quadtree, S2 | 8 |
| Large file transfer | Chunking, multipart upload, pre-signed URLs | 3, 7 |

### Question archetypes

| Archetype | Examples | Defining challenge |
|-----------|----------|--------------------|
| **Read-heavy content** | YouTube, Netflix, Instagram, Twitter, Spotify | Delivery, caching, feed generation, storage tiers |
| **Real-time communication** | WhatsApp, Discord, Twitch chat, Uber tracking | Persistent connections, presence, ordering, fan-out |
| **Transactional / concurrency** | Ticketmaster, payments, inventory | Consistency, locking, idempotency |
| **Data-intensive pipelines** | Web crawler, log analytics, ad click aggregation | Throughput, scheduling, deduplication, exactly-once |
| **Infrastructure components** | Rate limiter, URL shortener, distributed cache, key-value store, unique ID generator, notification service | Algorithms, consistency, failure modes |
| **Geo / matching** | Uber, Yelp, Tinder | Spatial indexing, matching, location updates |

## 3.2 Diagrams

```mermaid
flowchart TD
    Q["New problem"] --> A{"Dominant pattern?"}
    A -->|"Read heavy"| R["CDN + cache + replicas + denormalized read model"]
    A -->|"Write heavy"| W["Sharding + queues + LSM store + batching"]
    A -->|"Real time"| RT["WebSockets + pub/sub + presence + connection registry"]
    A -->|"Correctness critical"| C["Strong consistency + idempotency + locks"]
    A -->|"Pipeline"| P["Kafka + workers + dedupe + checkpointing"]
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Using templates
> Patterns speed you up and ensure coverage, but **don't recite memorized architectures**. Interviewers vary constraints so memorized solutions break. Use patterns as **starting points** and adapt to the stated requirements.

## 3.4 FAANG Interview POV

- Naming the **archetype** early ("this is a read-heavy fan-out problem") shows pattern recognition.
- Be ready to switch: after your base design, interviewers often **flip the dominant constraint** (read-heavy becomes write-heavy).
- **Common gotcha:** over-indexing on one pattern (e.g., always adding Kafka) instead of fitting the need.
- **Estimation anchor:** most designs end up needing **cache + CDN + replicas** (reads) or **sharding + queues** (writes), so state which side you're on.

---

# 4. Full Worked Example - Pastebin

A compact end-to-end run of the framework so you can see the **shape** of a strong answer.

**Prompt:** "Design Pastebin."

### Step 1: Scope
- **Functional:** create a paste (text, optional expiry, optional custom alias), read a paste by URL, delete. **Out of scope:** accounts, syntax highlighting, analytics (mention as extensions).
- **Non-functional:** **highly available reads**, low latency (p99 < 100 ms read), durable, **eventual consistency acceptable** for reads after creation within ~1 s, 10M new pastes/day, **read:write = 5:1**, max size 1 MB, pastes expire by default after 1 year.

### Step 2: Estimates
```text
Writes: 10M/day / 86,400 = ~115 QPS ; peak ~350
Reads : 5x -> ~580 QPS ; peak ~1,750
Storage/day: 10M x 10 KB avg = 100 GB/day -> 36 TB/year ; 5 years = ~180 TB (x3 replication = ~550 TB)
Key space: 10M x 365 x 5 = 18B pastes -> base62, 7 chars (3.5T) suffices
Bandwidth: 1,750 x 10 KB = 17.5 MB/s -> small
Conclusion: low QPS, large and growing storage -> object storage for content, small metadata DB, cache for popular pastes.
```

### Step 3: High-level design
**API**
```text
POST   /v1/pastes        body: {content, expiresInSeconds?, alias?}  ->  201 {url, id}   (Idempotency-Key header)
GET    /v1/pastes/{id}                                               ->  200 {content, createdAt, expiresAt}
DELETE /v1/pastes/{id}                                               ->  204
```
**Data model:** `paste(id PK, object_key, size, created_at, expires_at, owner_id?)`. Content stored in **object storage**; metadata in a **key-value or SQL store** (shard by `id` hash when needed). `id` = **pre-generated 7-char base62 key** from a **Key Generation Service (KGS)** that hands out unused keys in batches (avoids collisions and hot ID counters).

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN"]
    C --> LB["Load Balancer"]
    LB --> API["Paste API - stateless"]
    API -->|"get key batch"| KGS["Key Generation Service"]
    KGS --> KDB[("Key DB - unused and used keys")]
    API -->|"write metadata"| MDB[("Metadata DB - sharded by id")]
    API -->|"put content"| OBJ[("Object storage - S3")]
    API <--> CACHE[("Redis - hot pastes")]
    CLEAN["Expiry cleanup worker"] --> MDB
    CLEAN --> OBJ
```

**Write flow:** API validates size, takes a key from KGS, uploads content to S3, writes metadata, returns the URL. **Read flow:** check cache, on miss read metadata (check expiry), fetch content from S3 (or via CDN), fill cache.

### Step 4: Deep dives
1. **Key generation:** random 7-char base62 can collide (check-and-retry costs a DB read). The **KGS** pre-generates and marks keys used, with two replicas and **per-app-server key batches** (a server crash wastes at most a batch, which is fine with 3.5T keys).
2. **Hot pastes (viral link):** cache + **CDN for immutable content** (pastes don't change), so popularity scales for free. Use **cache-aside** with TTL.
3. **Expiry:** lazy deletion (check `expires_at` on read) + **background sweeper** that deletes expired metadata and objects in batches; S3 **lifecycle rules** as a backstop.
4. **Availability and durability:** metadata DB with replicas across AZs; S3 gives 11 nines; **multi-region read replicas** if global.
5. **Abuse:** rate limit per IP/user at the gateway, max size, malware/PII scanning pipeline via queue.
6. **Trade-offs to state:** KGS adds a component but removes collision handling and hot counters; **S3 for content** avoids bloating the DB at the cost of an extra hop (mitigated by CDN); eventual consistency across replicas is fine for reads.
7. **Monitoring:** p99 read latency, cache hit ratio (>90%), error rate, S3/DB latency, KGS key-pool size alert.

### Wrap-up (the 60-second recap)
*"We built a read-optimized, highly available service: stateless API behind a load balancer, content in object storage behind a CDN, metadata in a sharded store with a cache, keys from a pre-generation service. Main trade-offs: eventual consistency for reads and added KGS complexity. At 10x, I'd shard metadata, add regional deployments and tiered storage. I'd monitor p99 latency, cache hit ratio and key-pool depletion."*

---

# Chapter 6 Summary

```mermaid
mindmap
  root((Interview Framework))
    4 steps
      Understand scope
      Estimate
      High level design
      Deep dive
    Drive the interview
      Signpost
      Check in
      Park topics
      Take hints
    Trade-offs
      Option compare decide mitigate
      CAP and latency vs consistency
      Simplicity vs scale
    Patterns
      Read heavy
      Write heavy
      Real time
      Correctness critical
      Pipelines
    Always
      Numbers drive decisions
      Bottleneck checklist
      Monitoring
      60 second recap
```

> [!tip] Ten-second recall
> - **Clarify, estimate, design, deep-dive**, in that order, about **5 / 4 / 13 / 18 / 3 minutes**.
> - **Requirements drive the architecture; numbers drive the components; trade-offs justify the choices.**
> - **Start simple, then evolve by naming a bottleneck at each step.**
> - **Every decision: option A vs B, criterion, choice, accepted downside, mitigation.**
> - **End with a recap, failure modes and monitoring.**

## Pre-Interview Checklist

- [ ] Did I confirm functional scope and **explicitly cut** features?
- [ ] Did I capture **NFRs**: scale, latency, availability, consistency, durability?
- [ ] Did my estimate end in a **design conclusion**?
- [ ] Did I define **API, data model, DB choice, shard key**?
- [ ] Is there **a cache/CDN, async path, and blob storage where appropriate**?
- [ ] Did I cover **SPOFs, hot keys, failure modes, idempotency, security**?
- [ ] Did I state **trade-offs** and **what changes at 10x**?
- [ ] Did I close with **monitoring and a recap**?

## Self-Test Questions

1. Why shouldn't you start by drawing the architecture?
2. List 6 non-functional requirements to ask about for any system.
3. How do you handle an interviewer who suddenly says "now the traffic is 100x"?
4. State a trade-off for each: cache, queue, SQL vs NoSQL, microservices, replication.
5. Time yourself: do the full Pastebin walkthrough in 40 minutes out loud.
6. Apply the bottleneck checklist to a design you made earlier. What did you miss?

---

# Chapter 7 Case Studies - Social and Media (Read-Heavy Systems)

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] How to read these case studies
> Each one follows the Chapter 6 framework: **requirements, estimates, API and data model, architecture, deep dives**, then **trade-offs** and **interview POV**. The goal is to see *which building blocks from Chapters 1 to 5 get used and why*, not to memorize a diagram.

**Topics**
1. [Design YouTube and Netflix](<#1. Design YouTube and Netflix>)
2. [Design Instagram and Twitter](<#2. Design Instagram and Twitter>)
3. [Design Spotify](<#3. Design Spotify>)
4. [Design Live Streaming - Twitch](<#4. Design Live Streaming - Twitch>)

---

# 1. Design YouTube and Netflix

## 1.1 Core Concept and the "Why"

**Requirements**
- **Functional:** upload videos, **stream** them smoothly on any device and network, search and browse, metadata (title, likes, comments, views).
- **Non-functional:** very **high availability** for playback, **low start-up time (< 2 s)**, **no buffering**, durable storage of uploads, global audience, **cost efficiency** (bandwidth dominates the bill). Upload processing can be eventually consistent (minutes).

**Estimates (state assumptions)**
```text
500M DAU x 5 videos/day x 5 min = 12.5B watch-minutes/day
Avg concurrent streams = 12.5B / 1,440 = ~8.7M ; peak (3x) = ~26M
Egress at peak = 26M x 3 Mbps = ~78 Tbps  -> impossible without a CDN
Uploads: 500 hours/min = 720k hours/day ; ~1 GB raw/hour -> 720 TB/day raw, ~2 PB/day with all renditions
```
Conclusion: **bandwidth and storage dominate; metadata QPS is modest.** The design is about the **media pipeline and CDN**.

### The key insight: separate three planes
1. **Upload and processing pipeline** (write path, async, heavy compute).
2. **Delivery** (read path: blob storage plus [[CDN]], adaptive streaming).
3. **Metadata and engagement** (video info, counts, comments, search, recommendations).

### Upload and processing
1. Client requests an upload; server returns a **pre-signed URL**; client does a **chunked, resumable multipart upload directly to [[Blob Storage]]** (raw bucket).
2. Upload-complete event goes onto a **queue/[[Apache Kafka]]**.
3. A **transcoding pipeline (a DAG of tasks)** runs on a worker fleet:
   - **Split** video into **chunks / GOPs** (a few seconds each), so chunks transcode **in parallel** on many machines.
   - **Transcode** each chunk into a **ladder of renditions**: resolutions (240p to 4K) x bitrates x **codecs** (H.264 for compatibility, VP9/AV1/HEVC for efficiency).
   - Extract **audio tracks**, generate **thumbnails**, subtitles/captions, **content moderation and copyright (Content ID) checks**, optional **DRM** encryption.
   - **Package** into **HLS (.m3u8) / MPEG-DASH (.mpd)** segments plus a **manifest** listing available renditions.
4. Segments and manifests are written to the **processed bucket**; metadata DB marked `READY`; notification to the uploader.

### Playback: Adaptive Bitrate Streaming (ABR)
The video is cut into **2 to 10 second segments** per rendition. The player downloads the **manifest**, picks a rendition based on measured bandwidth and buffer level, and **switches quality segment by segment**. Streaming runs over **plain HTTP**, so it is **CDN-cacheable** and firewall-friendly.

### CDN strategy
- **YouTube (Google):** a global edge network with **pull-through caching** for the long tail, with popularity-based placement.
- **Netflix:** its own CDN, **Open Connect appliances placed inside ISPs and IXPs**; the catalog is much smaller, so it **pushes (pre-positions) popular titles overnight** during off-peak hours and fills the rest on demand. Control plane (login, browse, recommendations) runs on AWS; **video bytes never touch it**.
- **Tiered cache:** edge, then regional, then origin shield, then blob storage.

### Metadata, counters and search
- **Video/user metadata:** relational or wide-column store **sharded by `video_id`** (YouTube famously scaled MySQL with Vitess); aggressive caching.
- **View/like counters:** don't write per view. **Buffer in Kafka/Redis, aggregate, flush** periodically; counts are **approximate and eventually consistent** (sharded counters for viral videos).
- **Comments:** write-heavy and append-mostly, so wide-column (Cassandra/Bigtable) keyed by `video_id`, paginated by cursor.
- **Search:** [[Elasticsearch]] fed by CDC. **Recommendations:** offline ML pipelines (Chapter 4 streaming) feeding precomputed per-user lists.

## 1.2 Diagrams

**End-to-end architecture**

```mermaid
flowchart TB
    subgraph UP["Upload and processing"]
        U["Uploader"] -->|"1. resumable chunked upload via pre-signed URL"| RAW[("Raw video bucket")]
        RAW -->|"2. event"| K["Kafka"]
        K --> ORCH["Workflow orchestrator - DAG"]
        ORCH --> SPLIT["Splitter - GOP chunks"]
        SPLIT --> T1["Transcode workers - many parallel"]
        T1 --> PKG["Packager - HLS and DASH plus manifest"]
        ORCH --> THUMB["Thumbnails, captions, moderation, DRM"]
        PKG --> PROC[("Processed bucket")]
        PKG --> META[("Metadata DB - sharded")]
    end
    subgraph PLAY["Playback"]
        V["Viewer player"] -->|"get manifest and metadata"| API["API servers"]
        API --> META
        API --> RC[("Redis cache")]
        V -->|"fetch segments over HTTP"| CDN["CDN edge"]
        CDN -->|"miss"| SHIELD["Regional cache and origin shield"]
        SHIELD --> PROC
    end
```

**Parallel transcoding DAG**

```mermaid
flowchart LR
    RAWV["Raw video"] --> SP["Split into chunks"]
    SP --> C1["Chunk 1"] --> E1["Encode 240p 480p 720p 1080p 4K"]
    SP --> C2["Chunk 2"] --> E2["Encode ladder"]
    SP --> C3["Chunk N"] --> E3["Encode ladder"]
    E1 --> MERGE["Package into segments and manifest"]
    E2 --> MERGE
    E3 --> MERGE
    SP --> AUD["Audio and subtitles"] --> MERGE
    MERGE --> OUT[("Processed bucket")]
```

**Adaptive bitrate playback**

```mermaid
sequenceDiagram
    participant P as Player
    participant C as CDN Edge
    P->>C: GET manifest.m3u8
    C-->>P: renditions 360p 720p 1080p
    P->>C: GET seg1 at 720p
    C-->>P: segment - measured 8 Mbps
    P->>C: GET seg2 at 1080p - bandwidth is good
    C-->>P: segment
    Note over P: network drops
    P->>C: GET seg3 at 360p - buffer protection
    C-->>P: segment
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Video Platform
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **Transcode into many renditions** | Smooth playback on every device and network | Large compute and storage cost; mitigate by encoding **rare videos with fewer renditions** and popular ones with more (and per-title encoding) |
> | **Chunked parallel transcoding** | Minutes instead of hours | Orchestration complexity, chunk-boundary quality care |
> | **HTTP-based ABR (HLS/DASH)** | CDN-cacheable, simple scaling | Segment-length latency (matters for live, see Twitch) |
> | **Push (pre-position) vs pull CDN** | Push: fast first play, less origin load; pull: no waste | Push needs popularity prediction; pull has cold-start misses |
> | **Approximate view counts** | Massive write savings | Counts lag and are not exact in real time |
> | **Newer codecs (AV1)** | 30 to 50% bandwidth savings | Heavy encoding cost, limited device decode support |
> | **Own CDN (Netflix)** | Cost, control, ISP-embedded locality | Huge capital and ops investment |

## 1.4 FAANG Interview POV

**How it's tested**
- "Walk me through what happens after a user uploads a 1 GB video." Expect: **resumable upload, event, DAG transcoding, renditions, manifest, CDN**.
- "How do you serve 100 million concurrent viewers?" **CDN, ABR, caching hierarchy, ISP-embedded caches, pre-positioning.**
- "How do you count views accurately?" Discuss **dedup, bot filtering, approximate counters, batch aggregation**.

**Common gotchas**
- Serving video from app servers or storing it in the DB.
- Forgetting **adaptive bitrate**, or treating a video as one big file.
- Ignoring **cost** (egress is the dominant bill) and **copyright / moderation**.
- Updating a counter row per view (hot row).

**Back-of-the-envelope**
- **1 hour at ~3 Mbps ~ 1.35 GB**; 1080p is ~5 Mbps, 4K ~15 to 25 Mbps.
- CDN hit ratio for video: **> 95%** at the edge for popular content; origin sees only the long tail.
- Transcoding speed-up: a 1-hour video split into 360 chunks of 10 s can finish in **minutes** with parallel workers.
- Metadata QPS is small compared to bandwidth: 26M peak concurrent viewers fetching a segment every ~4 s is **~6.5M segment requests/s** at the CDN, but only thousands/s at the origin.

---

# 2. Design Instagram and Twitter

## 2.1 Core Concept and the "Why"

**Requirements**
- **Functional:** create a post (text/photo/video), **follow/unfollow**, **home feed** (posts from people you follow), user profile timeline, like/comment.
- **Non-functional:** feed loads **fast (< 200 ms)**, **highly available**, **eventual consistency is fine** (a post may take seconds to appear), media delivered globally, must handle **celebrity accounts**.

**Estimates**
```text
300M DAU ; each opens the feed ~10x/day -> 3B feed reads/day = ~35k QPS avg, ~100k peak
100M new posts/day = ~1.2k writes/s ; read:write ~ 30:1 -> read-heavy
Average follower count 200 -> naive push fan-out: 100M x 200 = 20B feed inserts/day = ~230k writes/s
Photos: 100M x 2 MB = 200 TB/day (+ resized variants) -> object storage + CDN
```
Conclusion: reads dominate, but **write amplification from fan-out** is the real design problem.

### The core problem: generating the home feed

**Option A: Fan-out on write (push model)**
When a user posts, **immediately write the post ID into every follower's precomputed feed** (a capped list in Redis, e.g., last ~800 IDs, per user).
- **Read:** O(1): fetch the feed list, hydrate post IDs (batch get from cache/DB).
- **Pros:** extremely fast reads, simple read path.
- **Cons:** **write amplification**; a user with 100M followers triggers 100M writes (the **Justin Bieber / celebrity problem**); wasted work for inactive followers.

**Option B: Fan-out on read (pull model)**
Nothing precomputed. At read time, fetch recent posts from **everyone you follow** and **merge-sort** by time.
- **Pros:** cheap writes, no celebrity explosion, always fresh.
- **Cons:** **slow reads** (a user following 1,000 accounts needs 1,000 lookups); heavy load at read time.

**Option C: Hybrid (what real systems do)**
- **Normal users: push** into followers' feeds (only to **active** followers, others rebuilt lazily on login).
- **Celebrities (e.g., > 100k followers): pull.** Their posts are **not** pushed; at read time the feed service **merges** the precomputed feed with recent posts from the few celebrities the user follows.
- Feed ranking: **candidate generation, then ML ranking, then blending (ads, suggestions)**, returning **cursor-paginated** results.

### Data model and storage
| Data | Store | Notes |
|------|-------|-------|
| Users, profiles | Sharded SQL/NoSQL | Cached heavily |
| **Follow graph** | Sharded by `user_id`, stored both directions (`followers_of`, `following`) | Graph store or adjacency lists |
| **Posts** | Wide-column (Cassandra) or sharded MySQL, key `post_id` ([[Snowflake ID]], time-sortable) | Time-ordered IDs make "latest N" cheap |
| **Feed cache** | Redis sorted set / list per user | Capped; rebuilt on miss |
| **Media** | [[Blob Storage]] plus [[CDN]]; multiple resized variants and thumbnails generated async via queue | |
| **Likes / counts** | Sharded counters, async aggregation | Hot posts need counter splitting |
| Search | Elasticsearch; trending via stream processing | |
| **Notifications** | Queue to push/email workers | |

### Auth at scale: JWT
Millions of requests/sec cannot each hit an auth database. The **[[API Gateway]] validates a signed [[JWT]] locally** (public key), forwards `user_id` and roles downstream, and services never call an auth service per request. Use **short-lived access tokens + refresh tokens** (revocable), key rotation via JWKS, and a small **denylist** for emergency revocation (Chapter 2).

## 2.2 Diagrams

**Posting flow (write path)**

```mermaid
flowchart LR
    U["User"] --> GW["API Gateway - JWT check and rate limit"]
    GW --> PS["Post Service"]
    PS --> PDB[("Posts DB - Cassandra")]
    PS -->|"media"| OBJ[("Object storage")]
    OBJ --> IMG["Async image resize workers"] --> CDN["CDN"]
    PS -->|"PostCreated event"| K["Kafka"]
    K --> FO["Fan-out workers"]
    FO --> FG[("Follow graph - who follows author")]
    FO -->|"push post id to active followers"| FC[("Feed cache - Redis per user")]
    K --> NOTIF["Notification workers"]
    K --> IDX["Search indexer"]
```

**Reading the feed (hybrid)**

```mermaid
sequenceDiagram
    participant U as User
    participant FS as Feed Service
    participant FC as Feed Cache
    participant CE as Celebrity posts cache
    participant PC as Post cache and DB
    U->>FS: GET /feed with cursor
    FS->>FC: get precomputed feed ids - pushed posts
    FS->>CE: get recent posts of followed celebrities - pull
    FS->>FS: merge by time and rank
    FS->>PC: batch hydrate post ids to full posts
    PC-->>FS: post objects
    FS-->>U: page of 20 posts and next cursor
```

**Push vs pull**

```mermaid
flowchart TB
    subgraph PUSH["Fan-out on write"]
        A1["Alice posts"] --> W1["Write id into every follower feed"]
        W1 --> F1[("Bob feed")]
        W1 --> F2[("Carol feed")]
        W1 --> F3[("Dan feed")]
    end
    subgraph PULL["Fan-out on read"]
        B1["Bob opens app"] --> R1["Fetch recent posts from each followee and merge"]
        R1 --> X1["Alice posts"]
        R1 --> X2["Eve posts"]
        R1 --> X3["Frank posts"]
    end
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Feed Generation
>
> | Approach | Read latency | Write cost | Freshness | Best for |
> |----------|--------------|-----------|-----------|----------|
> | Push | **Fastest** | **High** (amplified by followers) | Slight delay | Normal users |
> | Pull | Slow | **Low** | Real-time | Celebrities, inactive users |
> | **Hybrid** | Fast | Bounded | Good | **Production systems** |
>
> - **Precomputed feeds** cost RAM: 300M users x 800 IDs x 8 B = **~2 TB** (fits a Redis cluster), but you only keep active users hot.
> - **Chronological vs ranked feed:** ranking boosts engagement but needs an ML pipeline and feature store; adds latency and complexity.
> - **Strong vs eventual consistency:** posts appearing seconds late is acceptable; **deleted or blocked content must disappear quickly** (filter at read time).

## 2.4 FAANG Interview POV

**How it's tested**
- The **core** of the question is fan-out. State push vs pull vs hybrid and **justify the celebrity threshold**.
- "What happens when a celebrity with 100M followers posts?" **No push; pulled at read time or push only to a sampled/active subset; rate-limit and batch fan-out workers.**
- "How do you paginate the feed?" **Cursor/keyset** (post ID or timestamp), not offset.
- Follow-ups: ranking, hot posts (likes counters), media pipeline, privacy filtering, deleting a post (invalidate feeds lazily).

**Common gotchas**
- Pushing to all followers regardless of size.
- Computing the feed with a **giant SQL join** on every request.
- Forgetting **inactive users** (don't waste fan-out), **deletes/blocks**, and **pagination stability** under new inserts.
- Storing images in the DB or serving them without a CDN.

**Back-of-the-envelope**
- Feed cache: 500M users x 800 posts x 8 B = **3.2 TB**; limit to active users and TTL.
- Fan-out cost: **avg followers x posts/s**: 200 x 1.2k = **~240k feed inserts/s** (parallelizable via Kafka consumers; a celebrity with 50M followers would need ~50M inserts, hence pull).
- Feed read: 100k peak QPS served from Redis at 100k+ ops/s per node, so a **handful of cache shards** with replicas.

---

# 3. Design Spotify

## 3.1 Core Concept and the "Why"

**Requirements**
- **Functional:** **stream songs/podcasts** on demand, search the catalog, create/share **playlists**, library, **recommendations** (Discover Weekly, Daily Mix), offline downloads, **play logging for royalties**.
- **Non-functional:** **instant playback (< 300 ms start)**, **continuous playback** across flaky mobile networks, high availability, **regional licensing**, accurate play counts (money depends on them).

**Estimates**
```text
100M DAU x 25 songs x ~4 MB = 10 PB/day egress = ~115 GB/s avg = ~1 Tbps avg (peak 2-3x)
Catalog: 100M tracks x ~5 encodings (formats/bitrates) x ~4 MB = ~2 PB total -> SMALL
Metadata QPS: 100M x ~100 API calls/day = 10B/day = ~115k QPS
Play events: 100M x 25 = 2.5B/day = ~29k events/s -> Kafka
```
**Key insight:** unlike video, the **entire audio catalog is small (~PBs) and extremely skewed** (top ~1 to 5% of tracks account for most plays), so **caching on the edge works superbly**.

### Audio delivery
- Tracks are **encoded into multiple bitrates** (e.g., ~96/160/320 kbps) and **chunked into small segments**; stored in blob storage and delivered via **CDN** (historically a hybrid of own servers, CDN, and peer-to-peer).
- **Client-side caching and prefetching:** the client buffers upcoming tracks in a playlist and **pre-fetches the next song** while the current plays; **offline mode** stores encrypted files locally.
- **Edge caching:** popular tracks pinned at edge nodes; long-tail tracks pulled on demand. Per-region cache warming ahead of releases (**push** for big album drops).
- Adaptive bitrate based on network; **gapless playback** via prefetch.
- **DRM and licensing:** tracks are encrypted; a **license/availability service** checks region and subscription tier.

### Services and data
| Component | Store / tech |
|-----------|--------------|
| **Catalog metadata** (tracks, albums, artists) | Read-heavy, rarely changing: replicated SQL or Cassandra + heavy caching |
| **Search** | [[Elasticsearch]] with typo-tolerance, popularity boost, personalization |
| **User library & playlists** | Sharded by `user_id`; **collaborative playlists** need conflict resolution (**OT/CRDT**, or last-writer-wins on operations with versioning) |
| **Playback state** (what I'm playing, cross-device) | Low-latency key-value store + WebSocket/pub-sub for device handoff (Spotify Connect) |
| **Play events** | Client logs to **Kafka**; a track counts as a **stream after ~30 s**; dedup and fraud filtering; feeds royalties, charts, recommendations |

### Recommendation data pipeline
1. **Collect** events (plays, skips, saves, searches) to **Kafka**.
2. **Store** in a **data lake** (object storage / HDFS) and a warehouse.
3. **Batch processing** (Spark): build **user and track embeddings**, collaborative filtering (users who like X also like Y), content-based audio features (tempo, energy), NLP on playlists/blogs.
4. **Candidate generation** (thousands of tracks) then **ranking model** then **diversity/business rules** then precomputed lists written to a **key-value serving store** (e.g., Discover Weekly is generated **weekly offline** for every user).
5. **Real-time layer:** streaming (Flink/Kafka Streams) updates recent-listening features so "Daily Mix" and "Up next" react within minutes.
6. **Experimentation:** A/B testing platform measures skip rate, retention.

## 3.2 Diagrams

```mermaid
flowchart TB
    APP["Mobile and desktop client"] -->|"API: browse, search, library"| GW["API Gateway"]
    GW --> CAT["Catalog Service"] --> CATDB[("Catalog DB plus cache")]
    GW --> SRCH["Search Service"] --> ES[("Elasticsearch")]
    GW --> PL["Playlist Service"] --> PLDB[("Playlists - sharded by user")]
    GW --> LIC["Licensing and entitlement"]
    APP -->|"stream audio segments"| CDN["CDN edge - popular tracks cached"]
    CDN -->|"miss"| ORIG[("Audio blob storage - multiple bitrates")]
    APP -->|"play events"| K["Kafka"]
```

**Recommendation pipeline**

```mermaid
flowchart LR
    EV["Play, skip, save events"] --> K["Kafka"]
    K --> LAKE[("Data lake - S3 or HDFS")]
    K --> STR["Stream processing - recent features"]
    LAKE --> BATCH["Batch jobs - Spark: embeddings and collaborative filtering"]
    BATCH --> CAND["Candidate generation"]
    STR --> RANK
    CAND --> RANK["Ranking model"]
    RANK --> KV[("Serving store - precomputed per-user lists")]
    KV --> API["Recommendation API"] --> APP["Home, Discover Weekly, Daily Mix"]
    K --> ROY["Royalty and charts pipeline"]
```

**Playback with prefetch and edge cache**

```mermaid
sequenceDiagram
    participant P as Player
    participant E as Edge cache
    participant O as Origin blob store
    P->>E: GET track A segment 1
    E-->>P: hit - popular track
    P->>E: prefetch track B first 10 seconds
    E->>O: miss for long tail track B
    O-->>E: segments
    E-->>P: segments
    Note over P: track A ends - track B starts instantly
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Audio Streaming and Recommendations
> - **Edge caching vs storage:** the catalog is small enough to **replicate widely**, trading storage cost for latency and egress cost.
> - **Prefetch vs data usage:** prefetching gives gapless playback but wastes data if the user skips; tune by predicted skip probability.
> - **Batch vs real-time recommendations:** batch (weekly) is cheap and high-quality but stale; streaming features add freshness at higher infra complexity. Hybrid is standard.
> - **Exactly-once stream counts vs throughput:** royalty accuracy needs dedup and idempotent processing (at-least-once + dedupe keys), costing complexity.
> - **Collaborative playlists:** CRDT/OT gives convergence without locks, but is complex; last-writer-wins is simple but loses edits.
> - **Regional licensing:** correct per-region catalogs add metadata complexity and cache-key variation.

## 3.4 FAANG Interview POV

**How it's tested**
- "How do you start playback in under 300 ms?" **Edge cache, small first segment, client prefetch, persistent connections.**
- "How do you count plays for royalties?" **Event pipeline, dedup, 30-second rule, idempotent aggregation, auditability.**
- "How would you build Discover Weekly?" Walk the **batch recommendation pipeline** and explain **precompute + serve from KV**.
- "Where do you cache songs?" Emphasize **skewed popularity** and **small catalog**.

**Common gotchas**
- Treating audio like video (over-engineering ABR) or ignoring the small, skewed catalog.
- Computing recommendations **online per request** from the raw data.
- Losing play events (no buffering/retry on the client, no dedup).
- Forgetting **offline mode, DRM, and regional availability**.

**Back-of-the-envelope**
- 1 song ~ 3.5 min x 160 kbps = **~4.2 MB** (320 kbps ~8.4 MB).
- Peak egress 100M DAU: ~1 Tbps avg, **2 to 3 Tbps peak**, absorbed by CDN.
- 29k play events/s x 200 B = **~6 MB/s**, trivial for Kafka, so the challenge is **correctness**, not throughput.

---

# 4. Design Live Streaming - Twitch

## 4.1 Core Concept and the "Why"

**Requirements**
- **Functional:** streamers **broadcast live video**; viewers **watch in near real time**; **live chat**; follow channels, notifications when a streamer goes live; **VOD recording** of past broadcasts; viewer counts.
- **Non-functional:** **low latency** (seconds, not minutes), **reliable ingest** from home internet, **scale to millions of concurrent viewers on one channel**, chat with massive fan-out, high availability during big events.

**Estimates**
```text
100k concurrent streams x 6 Mbps ingest = 600 Gbps ingest
Each stream transcoded into ~4-6 renditions in REAL TIME -> heavy GPU/CPU fleet
5M concurrent viewers x ~4 Mbps = ~20 Tbps egress at peak (CDN)
Top channel: 1M concurrent viewers -> chat could be 10k-100k msgs/s
```

**What makes live different from VOD:** there is **no time to pre-process**. Transcoding, packaging and delivery all happen **in real time**, and every second of **latency** is a trade against **buffering risk**.

### Live video pipeline
1. **Ingest:** the streamer's encoder (OBS) pushes video over **RTMP** (a TCP-based protocol; newer options: **SRT**, **WebRTC/WHIP**) to the **nearest ingest PoP** (found via GeoDNS/Anycast), then over the provider's backbone to a **processing region**.
2. **Transcode in real time:** into a **bitrate ladder** (1080p60, 720p, 480p, 360p, audio-only), keyframes aligned across renditions.
3. **Package:** cut into short **segments (1 to 6 s)** and generate **HLS/DASH playlists** (continuously updated live manifests). **Low-Latency HLS / CMAF chunked transfer** publishes **partial segments** as they are produced.
4. **Origin and CDN:** segments land on an origin; the **[[CDN]]** (with **origin shield**) fans out to viewers. Popular streams are cached everywhere within a segment duration.
5. **Playback:** the player fetches the live playlist, **downloads the newest segments**, adapts bitrate (ABR), and stays a few segments behind the live edge.
6. **Recording:** segments are also written to **blob storage** to create the **VOD**.

### Latency options
| Technology | Typical latency | Scale | Notes |
|-----------|-----------------|-------|-------|
| Standard HLS/DASH | **10 to 30 s** | **Huge (CDN)** | Longer segments = more stable |
| **Low-Latency HLS / LL-DASH (CMAF)** | **~2 to 5 s** | Huge (CDN) | What most large platforms use for "low latency" mode |
| **WebRTC** | **< 1 s** | Hard (stateful, UDP, SFU servers) | For interactive use (auctions, betting, video calls) |

### Live chat (the real-time fan-out problem)
- Clients keep **[[WebSockets]]** open (Twitch chat historically speaks **IRC** over WebSockets).
- **Chat servers are sharded by channel**; a user joining a channel connects to a server hosting it. Messages flow through **pub/sub (Redis/Kafka)** so servers hosting the same channel stay in sync.
- **Massive channels (1M viewers):** the fan-out is huge, so use **tiered fan-out** (chat edge servers subscribe to one upstream stream and deliver to their local connections), **rate limiting, slow mode, sub-only mode**, **message batching and sampling** (show a subset at extreme rates), **moderation pipeline** (spam/automod via queue), and **backpressure**.
- **Persistence:** recent history in memory/Redis; full logs to Kafka then cold storage.

### Other pieces
- **"Is the streamer live?" and viewer counts:** heartbeat from ingest to a **presence/state store (Redis)**; counts are **approximate** (sampled, aggregated every few seconds).
- **Notifications:** go-live event goes to Kafka then **fan-out workers** to followers (push/email), with throttling for popular streamers.
- **Failover:** redundant ingest; if the transcoder dies, **another worker picks up the stream** from the ingest buffer; the player retries and rebuffers gracefully.

## 4.2 Diagrams

```mermaid
flowchart LR
    ST["Streamer - OBS"] -->|"RTMP, SRT or WebRTC"| ING["Ingest PoP - nearest"]
    ING --> TR["Real-time transcoders - bitrate ladder"]
    TR --> PK["Packager - LL-HLS segments and live manifest"]
    PK --> OR[("Origin")]
    PK --> VOD[("Blob storage - VOD recording")]
    OR --> SH["Origin shield"] --> CDN["CDN edges"]
    CDN --> V1["Viewer 1"]
    CDN --> V2["Viewer 2"]
    CDN --> VN["Viewer N"]
```

**Chat architecture**

```mermaid
flowchart TB
    V["Viewers - WebSockets"] --> CE1["Chat edge server 1"]
    V --> CE2["Chat edge server 2"]
    CE1 -->|"publish message"| PS[("Pub/Sub - Redis or Kafka - topic per channel")]
    CE2 --> PS
    PS -->|"fan out to subscribed edges"| CE1
    PS --> CE2
    PS --> MOD["Moderation and AutoMod workers"]
    PS --> LOG[("Chat log storage")]
    CE1 --> RL["Rate limiter - slow mode"]
```

**Latency vs segment size**

```mermaid
sequenceDiagram
    participant S as Streamer
    participant P as Packager
    participant C as CDN
    participant V as Viewer
    S->>P: video frames continuously
    Note over P: standard HLS - wait for a full 6 s segment
    P->>C: segment 1 ready after 6 s
    V->>C: request segment 1 - playback about 15-25 s behind live
    Note over P: LL-HLS - publish 200 ms parts
    P->>C: part 1, part 2, part 3 ...
    V->>C: request parts as produced - playback about 2-5 s behind live
```

## 4.3 Trade-offs

> [!quote] Trade-offs: Live Streaming
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **Shorter segments / LL-HLS** | Lower latency | More requests, more CDN load, **higher rebuffering risk**, stricter encoder alignment |
> | **Longer segments** | Stable, cheap, CDN-friendly | 10 to 30 s delay: chat feels out of sync |
> | **WebRTC** | Sub-second | Doesn't scale like CDN; stateful SFU infrastructure; costly |
> | **RTMP ingest** | Universal encoder support | Aging, TCP head-of-line blocking; SRT/WebRTC better on lossy links |
> | **Transcoding all renditions for all streams** | Great viewer experience | Expensive real-time compute; mitigate by **transcoding only popular streams fully** (others get source quality) |
> | **Chat: show every message** | Complete | Impossible at 100k msgs/s; **sampling/slow mode** needed |
> | **Approximate viewer counts** | Cheap | Not exact |

## 4.4 FAANG Interview POV

**How it's tested**
- "Why can't we just use HLS with 10-second segments?" Latency vs interactivity (chat). Discuss **LL-HLS/WebRTC** trade-offs.
- "How does chat scale to a channel with a million viewers?" **Sharding by channel, pub/sub backplane, tiered fan-out, rate limiting, sampling.**
- "What if the ingest or transcoder fails mid-stream?" **Redundant ingest, stateless workers, resume from buffer, client retry.**
- "How do you handle a sudden surge (a big event starts)?" **Pre-scale, CDN capacity planning, origin shield, load shedding for non-critical features.**

**Common gotchas**
- Using WebSockets or WebRTC to deliver video to millions (doesn't scale cheaply).
- Treating chat and video as the same pipeline.
- Forgetting **ingest locality**, **keyframe alignment**, and **VOD recording**.
- Not planning for **origin protection** (a viral stream without an origin shield melts the origin).

**Back-of-the-envelope**
- Egress: viewers x bitrate (**1M viewers x 5 Mbps = 5 Tbps for a single channel**).
- Chat fan-out: **messages/s x viewers per channel**; 5k msgs/s x 1M viewers = 5B deliveries/s, which is impossible, so you **sample, batch and rate-limit** (target a readable ~20 to 50 msgs/s per viewer).
- WebSocket servers: ~100k connections each, so **1M viewers = 10+ chat edge servers** per big channel plus headroom.

---

# Chapter 7 Summary

```mermaid
mindmap
  root((Read-Heavy Systems))
    YouTube and Netflix
      Resumable upload to blob
      DAG transcoding in parallel
      ABR HLS DASH
      CDN push and pull
      Approximate counters
    Instagram and Twitter
      Fan-out on write
      Fan-out on read
      Hybrid for celebrities
      Feed cache in Redis
      JWT at gateway
    Spotify
      Small skewed catalog
      Edge caching and prefetch
      Play events via Kafka
      Batch plus streaming recs
    Twitch
      RTMP ingest
      Real-time transcode
      LL-HLS vs WebRTC
      Chat sharded by channel
      Tiered fan-out
```

> [!tip] Ten-second recall
> - **Video = blob storage + parallel transcoding + ABR segments + CDN.** Bandwidth is the bill.
> - **Feed = hybrid fan-out:** push for normal users, pull for celebrities, cursor pagination, cached feed lists.
> - **Audio = small, skewed catalog, so cache at the edge and prefetch;** recommendations = events to Kafka to lake to batch to KV.
> - **Live = latency vs stability trade-off;** video over CDN (LL-HLS), chat over WebSockets with pub/sub and tiered fan-out.

## Self-Test Questions

1. Walk through what happens from clicking upload to a viewer watching in 4K.
2. Why chunk videos before transcoding? Why not just one big file?
3. Netflix pre-positions content; YouTube mostly pulls. Why the difference?
4. Compare fan-out on write vs read. How do you handle a celebrity post?
5. Your feed Redis cluster loses a node. What is the impact and recovery?
6. How do you count video views at 1M views/second without a hot row?
7. Why is audio easier to cache than video? What does the skew imply for CDN design?
8. Design the Discover Weekly pipeline. What is precomputed and what is real time?
9. Pick between HLS, LL-HLS and WebRTC for (a) a game stream with chat, (b) a live auction, (c) a town-hall broadcast to 5M people.
10. 3M viewers are in one channel. Design chat so clients and servers survive.

> [!example]- Answers to #6, #9 and #10
> **#6:** Emit view events to Kafka, aggregate in stream processing (windowed counts), write batched increments to **sharded counters** (`video:id#0..N`) and serve cached approximate totals; dedup and bot-filter offline for the "official" count.
> **#9:** (a) **LL-HLS** (2 to 5 s, scales via CDN). (b) **WebRTC** (sub-second interactivity, smaller audience). (c) Standard **HLS** or LL-HLS (stability and scale matter more than latency).
> **#10:** Shard chat by channel with an **edge tier** subscribing to a per-channel pub/sub topic; each edge fans out to its ~100k connections; apply **slow mode, rate limits, sampling/batching**, async moderation; recent history in Redis; backpressure and load shedding when overloaded.

---

# Chapter 8 Case Studies - Utility and Real-Time (Write-Heavy Systems)

Back to [Dashboard](<#High-Level System Design (HLD) Mastery Dashboard>)

> [!info] What changes versus Chapter 7
> These systems are dominated by **writes, persistent connections, concurrency and correctness**: millions of location pings, billions of messages, thousands of people fighting for the same seat, billions of pages to fetch. Caching helps less; **sharding, queues, ordering, locking and idempotency** matter more.

**Topics**
1. [Design Uber and Grab](<#1. Design Uber and Grab>)
2. [Design WhatsApp and Discord](<#2. Design WhatsApp and Discord>)
3. [Design Ticketmaster and BookMyShow](<#3. Design Ticketmaster and BookMyShow>)
4. [Design a Web Crawler and Search Engine](<#4. Design a Web Crawler and Search Engine>)

---

# 1. Design Uber and Grab

## 1.1 Core Concept and the "Why"

**Requirements**
- **Functional:** riders request a ride; **see nearby drivers**; the system **matches** a driver; live **tracking**, **ETA** and **fare/surge pricing**; trip lifecycle; payments and ratings.
- **Non-functional:** **low-latency matching (seconds)**, **high availability**, **location data is ephemeral but extremely high volume**, **a driver must never be assigned to two riders**, regional isolation (a city outage shouldn't take down the world).

**Estimates**
```text
5M drivers online at peak, location update every 4 s -> ~1.25M writes/s (round to ~1M)
Each update ~100 B -> ~100 MB/s : small in bytes, huge in QPS
Rides: 20M/day = ~230 rides/s : tiny. The dominant load is LOCATION UPDATES, not trips.
Driver "latest location" state: 5M x 100 B = 500 MB -> fits in memory
```
Conclusion: a **write-heavy, in-memory geospatial indexing** problem plus a **small, strongly-consistent trip/matching core**.

### Geospatial indexing: how to find "drivers near me"
A SQL `WHERE lat BETWEEN ... AND lon BETWEEN ...` over millions of moving points is too slow. Use a **spatial index**:

**[[Geohash]]:** encodes lat/lon into a **base-32 string**; **shared prefix = nearby** (a rectangular cell). Longer string = smaller cell.

| Precision | Cell size (approx.) |
|-----------|---------------------|
| 4 | 39 km x 20 km |
| 5 | ~4.9 km x 4.9 km |
| 6 | ~1.2 km x 0.6 km |
| 7 | ~153 m x 153 m |

Index drivers by their geohash (e.g., Redis `GEOADD`, or key `geohash6 -> set of driver_ids`). To find nearby drivers, query the **user's cell plus its 8 neighbors** (needed because two close points can sit in adjacent cells with different prefixes, the **boundary problem**), then **filter by exact distance**.

**[[Quadtree]]:** recursively splits a map into 4 quadrants **only where density demands** (split a node when it holds more than N points, e.g., 100). Dense downtown gets deep, small cells; deserts stay coarse. Great for **non-uniform density**; usually kept **in memory** and rebuilt/updated as drivers move.

**S2 (Google) / H3 (Uber)**: hierarchical cell systems (S2 on the sphere with Hilbert curve ordering; **H3 uses hexagons**, which have uniform neighbor distances). Production systems often use these.

| | Geohash | Quadtree | H3 / S2 |
|--|--|--|--|
| Structure | Fixed grid by string prefix | Adaptive tree | Hierarchical cells |
| Density handling | Uniform cells (hot cells in cities) | **Adaptive** | Multi-resolution |
| Updates | **Cheap** (move between keys) | Tree rebalance cost | Cheap |
| Storage | **Easy in a KV store / Redis** | In-memory tree | KV store |
| Pitfall | Edge/boundary neighbors | Complexity, concurrency | Learning curve |

### Core services
1. **Location Service:** drivers stream GPS every ~4 s (over WebSocket/gRPC, or UDP-like lightweight protocol). Keep **only the latest position** in an **in-memory geo index sharded by region/cell** (consistent hashing; Uber used **Ringpop**), and push the **stream to Kafka** for history, analytics, surge, fraud and ETA model training (cold store in object storage). **Don't write every ping to a relational DB.**
2. **Matching / Dispatch Service:**
   - Rider requests; find **candidate drivers** in the cell and **expand the radius** ring by ring if few.
   - Rank by **ETA over the road network** (routing engine, not straight-line distance), driver rating, vehicle type, acceptance rate. A **batched global matching** window (e.g., 1 to 3 s, solve an **assignment problem** across many riders and drivers) beats greedy "nearest driver" in dense cities.
   - **Offer** to the driver (push notification/WebSocket) with a **timeout (~10 to 15 s)**; if declined or timed out, go to the next candidate.
   - **Atomically mark the driver `BUSY`** (conditional update / short **lease**) so one driver can't be offered to or accepted by two trips.
3. **Trip Service:** a **state machine** stored in a **strongly consistent, sharded DB (by trip_id / city)**: `REQUESTED -> DRIVER_ASSIGNED -> DRIVER_ARRIVING -> IN_PROGRESS -> COMPLETED -> PAID` (plus `CANCELLED`). Transitions are **idempotent and versioned**.
4. **ETA & Maps Service:** road graph, live traffic, **contraction hierarchies / A\*** routing, ML-corrected ETAs.
5. **Pricing / Surge:** stream-process supply vs demand **per cell (e.g., H3)** every minute; publish multipliers to a cache.
6. **Payments:** async, **idempotent** calls to a payment processor (idempotency key = trip_id); retry with backoff; ledger.
7. **Notifications:** APNs/FCM and in-app WebSocket events.

> [!tip] Regional partitioning
> Shard **everything by city/region**: a rider in Mumbai never needs data from Chicago, so each region is an independent cell with its own location index, matching and trip store. This **bounds blast radius** and keeps data local.

## 1.2 Diagrams

```mermaid
flowchart TB
    DRV["Driver app"] -->|"GPS every 4 s - WebSocket or gRPC"| LS["Location Service - sharded by region and cell"]
    LS --> GEO[("In-memory geo index - latest position per driver")]
    LS --> K["Kafka - location stream"]
    K --> LAKE[("History in object storage")]
    K --> SURGE["Surge pricing stream job"]
    RID["Rider app"] -->|"request ride"| GW["API Gateway"]
    GW --> TS["Trip Service"]
    TS --> TDB[("Trip DB - sharded by trip or city, strongly consistent")]
    TS --> MS["Matching Service"]
    MS -->|"nearby drivers"| GEO
    MS --> ETA["ETA and routing service"]
    MS -->|"offer ride"| NOTIF["Push or WebSocket gateway"] --> DRV
    TS --> PAY["Payment Service - idempotent"]
    SURGE --> PRICE[("Surge multipliers cache")]
    GW --> PRICE
```

**Matching sequence**

```mermaid
sequenceDiagram
    participant R as Rider
    participant T as Trip Service
    participant M as Matching Service
    participant G as Geo Index
    participant D1 as Driver 1
    participant D2 as Driver 2
    R->>T: request ride
    T->>M: find driver for pickup location
    M->>G: drivers in cell and 8 neighbors
    G-->>M: candidate list
    M->>M: rank by ETA and rating
    M->>D1: offer - 15 s timeout
    D1--xM: no response
    M->>D2: offer
    D2-->>M: accept
    M->>M: atomically set D2 to BUSY - conditional update
    M->>T: assign D2 to trip
    T-->>R: driver D2 is on the way
```

**Trip state machine**

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> DRIVER_ASSIGNED: driver accepts
    REQUESTED --> CANCELLED: no driver or rider cancels
    DRIVER_ASSIGNED --> DRIVER_ARRIVING
    DRIVER_ASSIGNED --> CANCELLED: cancel
    DRIVER_ARRIVING --> IN_PROGRESS: pickup
    IN_PROGRESS --> COMPLETED: dropoff
    COMPLETED --> PAID: payment captured
    PAID --> [*]
    CANCELLED --> [*]
```

**Geohash neighbors vs quadtree**

```mermaid
flowchart LR
    subgraph GH["Geohash: query own cell plus 8 neighbors"]
        N1["NW"] --- N2["N"] --- N3["NE"]
        W["W"] --- ME["Rider cell"] --- E["E"]
        S1["SW"] --- S2["S"] --- S3["SE"]
    end
    subgraph QT["Quadtree: dense areas split deeper"]
        ROOT["City"] --> Q1["Suburb - coarse"]
        ROOT --> Q2["Downtown"]
        Q2 --> Q21["Block A"]
        Q2 --> Q22["Block B - split again"]
    end
```

## 1.3 Trade-offs

> [!quote] Trade-offs: Ride-hailing
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **In-memory latest-location index** | Fast reads/writes at ~1M updates/s | Volatile: rebuilt from live pings after a crash (fine, data refreshes in seconds) |
> | **Geohash** | Simple, KV-friendly | Boundary handling, uneven cell density |
> | **Quadtree** | Adaptive to density | In-memory complexity, harder to distribute |
> | **Update frequency (4 s)** | Accurate positions | Battery/bandwidth/QPS; adaptive rate (slower when idle) helps |
> | **Nearest-driver greedy** | Simple and fast | Locally optimal, globally suboptimal |
> | **Batched global matching** | Better overall ETA and utilization | Adds small matching delay and compute |
> | **Strong consistency for trips, eventual for locations** | Correct assignment, scalable tracking | Two storage models to operate |
> | **Offer to one driver at a time** | No double assignment | Slower than offering to many (which risks conflicts) |

## 1.4 FAANG Interview POV

**How it's tested**
- "How do you find nearby drivers efficiently?" **Geohash/quadtree/S2/H3**, neighbor cells, radius expansion.
- "How do you handle 1M location updates per second?" **Don't hit a DB per ping**: in-memory geo index sharded by region, Kafka for history.
- "How do you prevent assigning one driver to two riders?" **Atomic conditional update or lease** on driver state; idempotent accept.
- "What if the matching service crashes mid-assignment?" **Trip state machine + idempotent steps + timeouts** that revert to `REQUESTED`.

**Common gotchas**
- Storing every ping in SQL; computing distance across all drivers (O(N)).
- Using **straight-line distance** instead of **road ETA**.
- Forgetting **surge**, **cancellations/timeouts**, and **driver offline** handling.
- Ignoring **regional sharding** (global single cluster).

**Back-of-the-envelope**
- **Location write QPS** = active drivers / update interval (5M / 4 s = **1.25M/s**); bandwidth ~100 MB/s.
- Geo index memory: 5M x ~100 B = **~500 MB** (trivially in RAM; shard for throughput, not size).
- Candidate search: a precision-6 geohash cell (~1 km) in a dense city may hold **hundreds** of drivers, so filtering is cheap.
- Rides are only **~230/s**: the **trip DB is not the bottleneck**; location ingestion is.

---

# 2. Design WhatsApp and Discord

## 2.1 Core Concept and the "Why"

**Requirements**
- **Functional:** **1:1 chat**, **group chat**, **delivery status** (sent, delivered, read), **online presence / last seen**, media sharing, **offline delivery**, multi-device, optional **end-to-end encryption (E2EE)**; Discord adds **servers (guilds) with huge channels, voice, persistent history, roles**.
- **Non-functional:** **low latency (< 500 ms)** delivery, **never lose a message**, **per-conversation ordering**, massive concurrent connections, high availability.

**Estimates**
```text
2B users, 500M+ concurrently connected ; 100B messages/day = ~1.2M msgs/s avg (peak 2-3x)
Connections: 500M / ~1M per tuned server (WhatsApp famously hit ~1-2M per Erlang server) = hundreds of servers; with safety margin at 100k each = ~5,000
Message ~100 B-1 KB : 100B/day x 200 B = 20 TB/day (WhatsApp deletes after delivery; Discord/Slack retain history -> petabytes)
Media (images/videos) goes via blob storage + CDN, not through the chat path
```

### Connection layer: persistent connections
Clients hold a **[[WebSockets]]** (or a custom persistent TCP protocol, e.g., WhatsApp's **FunXMPP**, a binary-optimized XMPP) to a **Chat Gateway** server. **[[XMPP]]** is an XML-based open protocol (presence, rosters, messaging); it is extensible and federated but verbose, which is why large systems use **binary or custom framing** (also **MQTT** for lightweight mobile). Gateways are **stateful** (they own live sockets) and **horizontally scaled** behind an L4 LB.

A **Connection Registry/Session Store (Redis)** maps `user_id (device) -> gateway_id`, so any service can route a message to the right gateway.

### 1:1 message flow (store-and-forward with acks)
1. Sender's client sends the message with a **client-generated message ID** (idempotency/dedup) to its gateway.
2. **Chat Service** validates, assigns a **server timestamp and per-conversation sequence number** (or a [[Snowflake ID]]) for **ordering**, and **persists** the message (durability first).
3. **ACK #1 (sent / single tick)** returns to the sender.
4. Chat Service looks up the **recipient's gateway** in the registry:
   - **Online:** forward via that gateway, then the recipient's device ACKs and the server sends **ACK #2 (delivered / double tick)** to the sender.
   - **Offline:** message stays in the recipient's **offline queue/inbox**; send a **push notification (APNs/FCM)**; on reconnect, the client **syncs from its last sequence number** and then ACKs.
5. When the recipient opens the chat, a **read receipt** flows back the same way.

### Group chat
- Store **group membership** (group_id to members). A message is persisted **once** (partition key `group_id`), then **fanned out**: for small groups (up to a few hundred), **fan-out on write** to each member's inbox/gateway via **pub/sub**. Receipts are aggregated per member.
- **Discord-style large guilds (up to millions of members):** per-channel **pub/sub topics**; gateways subscribe once per guild for their connected users; **fan-out is done at the edge** (a guild session process per server on Erlang/Elixir), **rate limits, message coalescing**, lazy member-list loading, and **only deliver to users currently viewing the channel** (others get unread counters).

### Message storage
- **Access pattern:** "latest N messages in a conversation, scroll back." Partition by **`conversation_id` (+ time bucket)**, cluster by **message_id descending** (time-sortable Snowflake). Fits **wide-column stores (Cassandra / ScyllaDB / HBase)**. **Time-bucketing** the partition key (e.g., per 10 days) prevents unbounded partitions; Discord hit **hot partitions** (a busy channel) and addressed them with request coalescing, a faster store, and bucket design.
- WhatsApp's design: messages are transient on the server (deleted after delivery), history lives **on devices** (encrypted backups optional).

### Presence (online / last seen / typing)
- Client **heartbeats** every ~5 to 30 s to the gateway; presence store (**Redis with TTL**) holds `user -> last_seen / status`; expiry = offline.
- **Fan-out is the trap:** a user with 1,000 contacts changing status would update everyone. Instead: **publish presence only to users who are subscribed/watching** (open chat or visible contact list), **throttle/debounce**, and use **pull (fetch on demand)** for large lists. **Typing indicators** are ephemeral, never persisted, and go only to the open conversation.

### Media
Upload via **pre-signed URL** to blob storage (encrypted client-side in WhatsApp); the message carries a **reference + decryption key**; recipients download through a **[[CDN]]**. Generate thumbnails async.

### E2EE (WhatsApp, Signal protocol, high level)
Each device has **identity and pre-keys** published to a **key server**; sessions use the **Double Ratchet** (forward secrecy). The **server only relays ciphertext**, so it cannot read content (and cannot do server-side search). **Group** messages use **sender keys**. **Multi-device** requires per-device encryption.

### Ordering, dedupe, reliability
- **Per-conversation ordering** with a monotonically increasing sequence assigned by the **partition owner** (single writer per conversation shard), not global ordering.
- **At-least-once delivery + client-side dedup** via message ID.
- **Retries** on gateway failure, **resumable sync** from last seen sequence.

## 2.2 Diagrams

```mermaid
flowchart TB
    A["User A app"] <-->|"persistent WebSocket"| G1["Chat Gateway 1"]
    B["User B app"] <-->|"persistent WebSocket"| G2["Chat Gateway 2"]
    G1 --> CS["Chat Service"]
    CS --> MS[("Message store - Cassandra, partition by conversation")]
    CS --> REG[("Connection registry - Redis: user to gateway")]
    CS -->|"route to recipient gateway"| G2
    CS -->|"recipient offline"| OFF[("Offline inbox")]
    CS --> PUSH["Push service - APNs and FCM"]
    G1 --> PRES["Presence service - heartbeats in Redis with TTL"]
    A -->|"media upload via pre-signed URL"| BLOB[("Blob storage")] --> CDN["CDN"]
```

**Message delivery with receipts**

```mermaid
sequenceDiagram
    participant A as Alice
    participant G1 as Gateway 1
    participant CS as Chat Service
    participant DB as Message Store
    participant G2 as Gateway 2
    participant B as Bob
    A->>G1: send msg id m1 to Bob
    G1->>CS: forward
    CS->>DB: persist with sequence number
    CS-->>A: ACK sent - one tick
    CS->>G2: deliver to Bob via registry lookup
    G2->>B: message m1
    B-->>G2: device ACK
    G2-->>CS: delivered
    CS-->>A: delivered - two ticks
    B->>G2: opens chat - read
    G2-->>A: read receipt - blue ticks
```

**Bob offline then reconnects**

```mermaid
sequenceDiagram
    participant CS as Chat Service
    participant OFF as Offline inbox
    participant P as Push service
    participant B as Bob device
    CS->>OFF: store message for Bob
    CS->>P: send push notification
    P-->>B: wake up notification
    B->>CS: connect and sync from last sequence 4120
    CS->>OFF: fetch messages after 4120
    OFF-->>B: messages 4121 to 4130
    B-->>CS: ACK 4130
```

**Large guild fan-out (Discord style)**

```mermaid
flowchart LR
    M["Message to guild channel"] --> PUB[("Pub/Sub topic per guild")]
    PUB --> E1["Guild session on edge node 1"]
    PUB --> E2["Guild session on edge node 2"]
    PUB --> E3["Guild session on edge node N"]
    E1 --> U1["Connected viewers on node 1"]
    E2 --> U2["Connected viewers on node 2"]
    E3 --> U3["Connected viewers on node N"]
    PUB --> STORE[("Message store")]
    Note1["Offline or not viewing: unread counter only"] -.-> PUB
```

## 2.3 Trade-offs

> [!quote] Trade-offs: Messaging
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **Persistent connections** | Instant push, low overhead per message | Stateful gateways, reconnect storms, registry needed |
> | **WebSockets vs custom TCP/MQTT** | WS: browser friendly; custom: efficient on mobile | Protocol work, fewer tools |
> | **Store-and-forward + ACKs** | No message loss | Duplicates possible (dedupe by ID), more state |
> | **Per-conversation ordering (not global)** | Scalable sharding | Cross-conversation ordering undefined (usually fine) |
> | **Fan-out on write for groups** | Fast delivery | Expensive for huge groups: switch to pub/sub per channel and lazy delivery |
> | **Presence with fan-out** | Real-time status | Explosive for big contact lists: throttle, subscribe-only, pull |
> | **E2EE** | Privacy | No server-side search/moderation/spam analysis, complex multi-device and group keys, no server-side history restore |
> | **Delete after delivery (WhatsApp) vs retain (Discord)** | Tiny storage vs rich history/search | Retention costs petabytes, and needs hot-partition management |

## 2.4 FAANG Interview POV

**How it's tested**
- "How does a message get from A to B if B is on a different server?" **Registry lookup, gateway routing, pub/sub.**
- "What if B is offline?" **Persist, push notification, sync by sequence on reconnect.**
- "How do you guarantee ordering and no duplicates?" **Per-conversation sequence + client message IDs (idempotency).**
- "Design presence" and "How do you handle a group with 1M members?" are standard follow-ups.
- "How do you scale connections?" **Tuned servers (100k to 1M sockets), L4 LB, stateless services behind stateful gateways.**

**Common gotchas**
- Using HTTP polling for chat.
- Routing messages without a **connection registry**.
- Forgetting **offline users**, **receipts**, **dedupe**, and **multi-device**.
- Naive presence fan-out (N^2 traffic).
- A single partition for a very busy channel (hot partition).

**Back-of-the-envelope**
- **Messages/s** = DAU x messages per user / 86,400: 500M x 40 / 86,400 = **~230k/s avg** (peak ~700k/s).
- **Connection memory** ~ 10 to 50 KB each: 1M connections ~ **10 to 50 GB per server** (a tuned server can carry that).
- **Group fan-out** = msgs/s x avg group size; keep large-group delivery on pub/sub with edge fan-out.
- Message storage (retained): 100B msgs/day x 200 B x 3 replicas = **~60 TB/day**, so bucket and tier it.

---

# 3. Design Ticketmaster and BookMyShow

## 3.1 Core Concept and the "Why"

**Requirements**
- **Functional:** browse events/shows, see the **seat map and availability**, **select seats**, **temporarily hold** them, **pay**, receive confirmation and ticket.
- **Non-functional:** **correctness above all: never sell the same seat twice**; handle **extreme flash-sale spikes** (millions of users for tens of thousands of seats); fairness; high availability of browsing; payment failures must **release** held seats.

**Estimates**
```text
Big on-sale: 10M users hit at the same minute for 50k seats
Browsing/seat-map reads: millions of QPS spike -> CDN + cache + waiting room
Actual successful bookings: 50k total -> the WRITE volume is tiny; the problem is CONTENTION and FAIRNESS
```
This is the opposite of most designs: **volume is not the issue, correctness under contention is.**

### Core idea: seat state machine with a temporary hold
`AVAILABLE -> HELD (with expiry, e.g., 5 to 10 min) -> BOOKED` (or back to `AVAILABLE` on expiry/payment failure).

### Preventing double-booking (concurrency control options)

**1. Pessimistic row locking (SQL):**
`BEGIN; SELECT * FROM seats WHERE id=? FOR UPDATE; ... UPDATE ...; COMMIT;` correct and simple; holds locks, so throughput drops under contention and long transactions are risky. Never hold DB locks while waiting for the user to pay.

**2. Optimistic / atomic conditional update (preferred for holds):**
```sql
UPDATE seats
SET status = 'HELD', held_by = :user, hold_expires_at = now() + interval '10 minutes', version = version + 1
WHERE event_id = :e AND seat_id = :s
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- rows affected = 1  -> you got the seat ; 0 -> someone else did
```
**Atomic, lock-free in application code, and the DB serializes concurrent attempts.** Exactly one winner.

**3. Distributed lock (Redis `SET key NX PX ttl`) per seat for the hold:**
Fast and offloads the DB, with a **TTL equal to the hold time**; the lock auto-expires if the user leaves. Keep the **DB as the source of truth** with a **unique constraint** `UNIQUE(event_id, seat_id)` on the `bookings` table as the **final safety net**, and use **fencing/version checks**, because a lock alone can fail on expiry or failover (Chapter 5).

**4. Counter-based inventory** for **general admission** (no seat numbers): atomic `DECR` / `UPDATE ... SET remaining = remaining - 1 WHERE remaining > 0`.

### Booking flow (a saga)
1. **Select seats:** attempt holds atomically (all seats or none: a multi-seat hold is a **single transaction**).
2. **Payment:** initiated with an **idempotency key**; the user has N minutes.
3. **On payment success:** convert `HELD -> BOOKED`, create the booking row and **issue tickets** (idempotent). **On failure/timeout:** release the hold.
4. **Hold expiry:** enforced by (a) the `hold_expires_at` check in conditional updates (**lazy**), plus (b) a **background sweeper / TTL event** that frees seats and **notifies the UI**.
5. Handle the **"payment succeeded but hold expired"** race: re-check hold ownership **inside the confirm transaction**; if the seat was lost, **refund automatically**.

### Surviving the flash sale
- **Virtual waiting room / queue:** users who arrive get a **queue token and position**; the system **admits a controlled number per second** to the booking flow (**admission control / load shedding**). Fair (FIFO or randomized lottery), protects the backend, avoids a stampede. Tokens are signed and time-limited.
- **Separate read and write paths:** the **seat map is served from CDN/cache** and updated via **short-TTL snapshots or SSE/WebSocket pushes**; availability shown may be **slightly stale** (eventually consistent), but the **hold attempt hits the authoritative store**.
- **Rate limiting, CAPTCHA, bot detection**, per-user/device ticket limits.
- **Shard inventory by `event_id` (and section)** to spread load; **per-seat rows** avoid a single hot row (contention only among people wanting the *same* seat).
- **Pre-warm and scale ahead**; queue-based async order processing; **graceful degradation** (disable non-essential features).
- **Idempotent APIs** and **payment gateway timeouts** with reconciliation jobs.

## 3.2 Diagrams

```mermaid
flowchart TB
    U["Millions of users"] --> CDN["CDN - event pages and static seat map"]
    U --> WR["Virtual waiting room - queue tokens, admit N per second"]
    WR --> GW["API Gateway - rate limit and bot checks"]
    GW --> BS["Booking Service"]
    BS --> SEATS[("Seat inventory DB - sharded by event, per-seat rows")]
    BS --> LOCK[("Redis - hold TTL keys")]
    BS --> PAY["Payment Service - idempotent"]
    PAY --> BS
    BS --> Q["Kafka - booking events"]
    Q --> TICKET["Ticket issuing and email"]
    Q --> SWEEP["Hold expiry sweeper"]
    SWEEP --> SEATS
    GW --> AV["Availability service - cached seat map plus SSE updates"]
    AV --> SEATS
```

**Seat state machine**

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: atomic conditional update succeeds
    HELD --> BOOKED: payment confirmed within hold time
    HELD --> AVAILABLE: hold expires or payment fails or user cancels
    BOOKED --> [*]
```

**Two users race for the same seat**

```mermaid
sequenceDiagram
    participant A as User A
    participant B as User B
    participant S as Booking Service
    participant DB as Seat DB
    A->>S: hold seat 12C
    B->>S: hold seat 12C
    S->>DB: UPDATE seat 12C to HELD where status AVAILABLE - from A
    S->>DB: UPDATE seat 12C to HELD where status AVAILABLE - from B
    DB-->>S: 1 row affected for A
    DB-->>S: 0 rows affected for B
    S-->>A: held for 10 minutes
    S-->>B: seat taken - choose another
```

**Booking saga**

```mermaid
sequenceDiagram
    participant U as User
    participant BS as Booking Service
    participant DB as Seat DB
    participant P as Payment
    U->>BS: select seats 12C and 12D
    BS->>DB: hold both seats in one transaction
    DB-->>BS: held until T plus 10 min
    BS-->>U: proceed to pay
    U->>P: pay with idempotency key
    alt payment succeeds in time
        P-->>BS: success
        BS->>DB: HELD to BOOKED - recheck ownership in same transaction
        BS-->>U: tickets issued
    else payment fails or times out
        BS->>DB: release hold
        BS-->>U: hold expired
    end
```

## 3.3 Trade-offs

> [!quote] Trade-offs: Ticketing
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **Strong consistency for inventory** | No double-booking | Lower throughput than eventual models; single-primary per shard |
> | **Pessimistic locks** | Simple correctness | Lock contention, deadlocks, long holds hurt |
> | **Optimistic conditional update** | High throughput, no app locks | Losers must retry/choose again |
> | **Redis lock for holds** | Fast, TTL auto-release | Lock loss on failover; needs DB constraint as the truth |
> | **Hold with expiry** | Fair checkout time | Seats locked while users dawdle (tune the TTL: 5 to 10 min) |
> | **Waiting room** | Protects the system, fairness | Users wait; infrastructure to build and secure |
> | **Cached seat map (eventually consistent)** | Handles the read spike | Users may click an already-taken seat (graceful error) |
> | **Overbooking (airlines)** | Higher utilization | Not acceptable for concerts; requires compensation policy |

## 3.4 FAANG Interview POV

**How it's tested**
- "How do you prevent double-booking?" **Atomic conditional update / unique constraint / locking**, explained with the race scenario.
- "What if the user holds a seat and never pays?" **TTL hold + sweeper + release**.
- "What happens when 10M people hit at once?" **Waiting room, CDN, rate limiting, read/write separation.**
- "Payment succeeded but the hold expired?" **Re-validate inside the confirm transaction, refund if lost.**
- Often paired with "distributed lock" discussions: mention **fencing tokens**.

**Common gotchas**
- **Check-then-act** race (`SELECT` available, then `UPDATE`) without atomicity.
- Holding **database locks during payment**.
- Treating the Redis lock as the source of truth.
- Forgetting **idempotency** (double-click, retries) and **hold expiry cleanup**.
- Serving the seat map straight from the primary DB during a spike.

**Back-of-the-envelope**
- 10M users, admit **5k/s** to booking = **~33 minutes** to drain; queue only needs a token store (small).
- 50k seats x 10 min hold: worst case all seats held at once; **hold-attempt QPS** only needs thousands/s on a sharded DB, while the **read spike** (10M refreshes) is absorbed by CDN/cache.
- Per-seat rows: 50k rows is tiny; shard by event to isolate blast radius.

---

# 4. Design a Web Crawler and Search Engine

## 4.1 Core Concept and the "Why"

**Requirements**
- **Functional:** starting from **seed URLs**, **discover and download web pages**, **extract links**, store content for **indexing** (search engines), optionally detect duplicates and re-crawl for **freshness**.
- **Non-functional:** **scalable** (billions of pages), **polite** (respect `robots.txt` and rate limits, never DDoS a site), **robust** (malformed HTML, slow servers, **spider traps**), **extensible** (new content types), **efficient** (no duplicate fetching), **fault tolerant** (resume after crashes).

**Estimates**
```text
5B pages/month = 5B / 2.6M s = ~1,900 pages/s (design for ~3k/s peak)
Avg HTML page ~100 KB -> ~190 MB/s = ~1.5 Gbps download
Raw storage: 5B x 100 KB = 500 TB/month (compress ~3-5x -> ~100-150 TB/month)
URL-seen set: 5B URLs x ~10 bits Bloom filter = ~6 GB (vs ~500 GB as raw strings)
Fetchers: if each fetch takes ~0.5 s with 100 concurrent connections per worker -> ~200 pages/s/worker -> ~15 workers minimum; plan 50-100 for DNS/politeness/slow sites
```

### Core architecture (Mercator-style)
1. **Seed URLs** go into the **URL Frontier**.
2. **URL Frontier:** decides **what to crawl next** (the brain, below).
3. **Fetcher workers** (distributed): resolve DNS (**custom DNS cache**, since DNS is a classic bottleneck), check the cached **`robots.txt`**, download the page over HTTP(S) with timeouts, handle redirects, retries and size limits.
4. **Content store:** raw pages to **blob storage / HDFS**; metadata (URL, fetch time, hash, status) in a DB.
5. **Parser / link extractor:** parse HTML (tolerant parser), extract text and outgoing links; for JS-heavy pages a **headless-browser renderer** (expensive, used selectively).
6. **Content deduplication:** compute a **fingerprint** (exact: **SHA-256/MD5**; near-duplicate: **SimHash/MinHash**) and skip already-seen content (mirrors, syndicated copies).
7. **URL filter and normalizer:** canonicalize (lowercase host, strip fragments/tracking params, resolve relative links, honor `rel=canonical`), drop blocked/unsupported types, enforce depth/length limits.
8. **URL deduplication ("URL seen?"):** a **Bloom filter** (fast, tiny, false positives only: occasionally skips a new URL) backed by a **persistent store**; new URLs go to the **frontier**.
9. **Downstream:** indexer builds the **[[Inverted Index]]** (Chapter 4), **link graph** feeds **PageRank**, and a **scheduler** drives re-crawls.

### The URL Frontier: priority + politeness (Mercator design)
- **Front queues (priority):** F queues, each a priority level (by PageRank/importance, freshness need, site quality). A **prioritizer** assigns URLs; a selector pulls more often from high-priority queues.
- **Back queues (politeness):** B queues, **each containing URLs from exactly one host**, with a **heap keyed by "next allowed fetch time"** per host. A worker takes the next host whose delay has elapsed, so **a host is never hit concurrently and respects the crawl delay (typically >= 1 s)**.
- **Mapping table:** host to back queue. Hash hosts across crawler nodes (**consistent hashing**) so **one node owns a host** (politeness is local, no coordination).
- **BFS vs DFS:** use **priority-aware BFS** (DFS gets lost in deep sites and traps).
- **Persistence:** the frontier is huge: **disk-backed queues** with in-memory buffers (e.g., Kafka topics partitioned by host hash, or RocksDB), so a crash can resume.

### Hard problems
- **Politeness:** `robots.txt` (cache it, per-host), `Crawl-delay`, **one connection per host**, adaptive throttling on slow responses or 429/503.
- **Spider traps:** infinite calendars, session-ID URLs, dynamically generated link loops. Mitigate with **max depth, max URL length, per-domain page budgets, URL pattern detection**, and content-fingerprint repetition checks.
- **Freshness / re-crawling:** pages change at different rates. Estimate **change frequency** per page (and importance), re-crawl hot sites often (news every minutes, static sites monthly), use **conditional GET (`ETag`, `If-Modified-Since`)**, **sitemaps**, and feeds.
- **Duplicates:** exact via hash; near-duplicate via **SimHash** (Hamming distance threshold).
- **DNS bottleneck:** local DNS cache/resolver cluster, batch resolution.
- **Failures:** timeouts, retries with backoff, **dead-letter** for chronically failing URLs, **checkpointing** of frontier state, **idempotent** processing.
- **Malicious/low-quality content:** size caps, content-type checks, sandboxing the parser, spam detection.

### From crawler to search engine
Crawler output feeds: **parsing and tokenization**, **inverted index build** (batch MapReduce/Spark or incremental), **PageRank / link analysis** (iterative graph computation on the link graph), a **ranking pipeline** (BM25 + hundreds of signals + ML), **index sharding** (by document, replicated for QPS), and **query serving** with caching and **scatter-gather** (Chapter 4).

## 4.2 Diagrams

```mermaid
flowchart TB
    SEED["Seed URLs"] --> FR["URL Frontier - priority and politeness"]
    FR --> FW["Distributed Fetcher workers"]
    FW <--> DNS["DNS cache"]
    FW <--> ROB[("robots.txt cache")]
    FW -->|"HTTP GET"| WEB(("The Web"))
    FW --> RAW[("Raw page store - blob or HDFS")]
    FW --> PARSE["Parser and link extractor"]
    PARSE --> DEDC{"Content seen? fingerprint"}
    DEDC -->|"duplicate"| DROP["Discard"]
    DEDC -->|"new"| IDX["Indexing pipeline"]
    PARSE --> NORM["URL normalizer and filter"]
    NORM --> DEDU{"URL seen? Bloom filter plus store"}
    DEDU -->|"seen"| DROP2["Skip"]
    DEDU -->|"new"| FR
    IDX --> II[("Inverted index - sharded")]
    PARSE --> LG[("Link graph")] --> PR["PageRank batch job"]
```

**URL Frontier internals**

```mermaid
flowchart LR
    IN["New URLs"] --> PRI["Prioritizer"]
    PRI --> F1["Front queue 1 - high priority"]
    PRI --> F2["Front queue 2"]
    PRI --> F3["Front queue 3 - low priority"]
    F1 --> SEL["Queue selector - weighted by priority"]
    F2 --> SEL
    F3 --> SEL
    SEL --> RT["Router: host to back queue mapping"]
    RT --> B1["Back queue - host A only"]
    RT --> B2["Back queue - host B only"]
    RT --> B3["Back queue - host C only"]
    B1 --> HP["Heap: next allowed fetch time per host"]
    B2 --> HP
    B3 --> HP
    HP --> W["Fetcher thread takes the next ready host"]
```

**Politeness in action**

```mermaid
sequenceDiagram
    participant F as Frontier
    participant W as Fetcher
    participant H as example.com
    W->>H: GET /robots.txt - cached afterwards
    H-->>W: Crawl-delay 1 and disallow rules
    F->>W: example.com/a
    W->>H: GET /a
    H-->>W: 200
    Note over F,W: host example.com locked for 1 second
    F->>W: other host while waiting
    F->>W: example.com/b after delay
    W->>H: GET /b
```

## 4.3 Trade-offs

> [!quote] Trade-offs: Crawling
>
> | Decision | Benefit | Cost |
> |----------|---------|------|
> | **Bloom filter for URL-seen** | Tiny memory, O(1) | Rare false positives (skips a few new URLs), no deletes |
> | **Strict politeness** | Good citizen, avoids bans | Slower crawl of big sites (parallelize across many hosts) |
> | **Aggressive re-crawl** | Fresh index | Bandwidth, cost, load on sites; prioritize by change rate and importance |
> | **JS rendering** | Captures SPA content | 10 to 100x costlier than plain fetch; use selectively |
> | **SimHash near-dup detection** | Saves storage and index size | Computation, tuning thresholds, rare false matches |
> | **Host-partitioned crawlers** | Local politeness, no coordination | Hot hosts (huge sites) bottleneck a node; split by host+path or limit by budget |
> | **Disk-backed frontier** | Survives crashes, unlimited size | Slower than memory; buffer hot parts in RAM |
> | **BFS (prioritized)** | Broad coverage, avoids traps | May reach deep content later |

## 4.4 FAANG Interview POV

**How it's tested**
- "Design a web crawler" is a classic. Hit: **frontier (priority + politeness), distributed fetchers, dedup (URL and content), robots.txt, traps, freshness, scale numbers.**
- Follow-ups: "How do you avoid crawling the same URL twice?" (**normalize + Bloom filter + store**), "How do you handle a site with a billion URLs?" (**budgets, priorities, traps detection**), "How do you keep the index fresh?" (**adaptive recrawl, conditional GET, sitemaps**), "How would you shard the crawler?" (**by host hash**), "What if a fetcher crashes?" (**frontier persistence, at-least-once, idempotent processing**).

**Common gotchas**
- No **politeness**: one worker hammers a host.
- Using **DFS**, or an in-memory-only frontier.
- Storing visited URLs as raw strings in RAM (use Bloom filter + disk store).
- Ignoring **DNS** latency, **spider traps**, **robots.txt**, and **content dedup**.
- Forgetting that **link extraction produces ~10x to 100x more URLs** than pages fetched (frontier growth).

**Back-of-the-envelope**
- Pages/s = pages per month / 2.6M: **5B/month ~ 1,900/s**; at 100 KB avg = **~190 MB/s (1.5 Gbps)**.
- Workers = target pages/s / pages/s per worker (e.g., 3,000 / 100 = **30 workers** minimum, 2 to 3x for headroom and politeness waits).
- Bloom filter: **~10 bits/URL for ~1% false positives**: 5B URLs = **~6 GB**; for 100B URLs ~125 GB (sharded).
- Storage per month raw 500 TB; **keep compressed**, retain only latest versions plus a few historical snapshots for freshness analysis.

---

# Chapter 8 Summary

```mermaid
mindmap
  root((Write-Heavy Systems))
    Uber and Grab
      Location writes dominate
      Geohash quadtree H3
      In-memory geo index by region
      Atomic driver assignment
      Trip state machine
    WhatsApp and Discord
      Persistent sockets
      Connection registry
      Store and forward with ACKs
      Per-conversation ordering
      Presence throttling
      Guild fan-out at edge
    Ticketmaster
      Seat state machine
      Atomic conditional update
      Hold TTL
      Waiting room
      Idempotent payment saga
    Web Crawler
      URL frontier
      Politeness queues
      Bloom filter and SimHash
      Traps and freshness
      Host-hash sharding
```

> [!tip] Ten-second recall
> - **Uber:** location ingestion (~1M/s) in an **in-memory geo index** (geohash/quadtree/H3), **atomic assignment**, **trip state machine**, shard by region.
> - **Chat:** persistent sockets, **connection registry**, **persist then deliver**, ACKs, **per-conversation sequence + client IDs**, sync by sequence, throttled presence.
> - **Ticketing:** **atomic conditional update + unique constraint**, **hold with TTL**, **waiting room**, **idempotent payment saga**.
> - **Crawler:** **frontier = priority + politeness**, **Bloom filter + SimHash**, **host-hash sharding**, **conditional GET** for freshness.

## Back-of-the-Envelope Additions

```text
Uber location writes   = active drivers / update interval  (5M / 4s = 1.25M/s)
Geohash 5/6/7          ~ 4.9 km / 1.2 km x 0.6 km / 153 m
Chat messages/s        = DAU x msgs per user / 86,400
Chat connections       : 100k-1M per tuned server ; ~10-50 KB each
Ticket waiting room    : queue size / admit rate = drain time (10M / 5k/s = ~33 min)
Crawler pages/s        = pages per month / 2.6M ; bandwidth = pages/s x page size
Bloom filter           ~ 10 bits per element -> ~1% false positives
```

## Self-Test Questions

1. Why is Uber's bottleneck location updates and not trips? How do you ingest 1M updates/s?
2. Compare geohash, quadtree and H3. How do you handle the boundary problem?
3. How do you prevent one driver from receiving two rides?
4. Walk through sending a message from Alice to an offline Bob, until both ticks turn blue.
5. How do you keep messages ordered and deduplicated?
6. Design presence for 1B users without N^2 fan-out.
7. Two users click seat 12C at the same instant. Describe exactly what happens in the database.
8. The user paid but the hold expired. What should happen?
9. 10M people arrive for 50k tickets. Draw the system protecting the booking service.
10. Design the URL frontier. How do you guarantee politeness and priority together?
11. How do you avoid crawling duplicates and spider traps? How do you keep pages fresh?

> [!example]- Answers to #3, #7 and #8
> **#3:** Make driver assignment an **atomic conditional update** (`UPDATE driver SET status='BUSY' WHERE id=? AND status='AVAILABLE'`) or acquire a short **lease**; offers go to **one driver at a time** with a timeout; the accept call is **idempotent** and re-validates state.
> **#7:** Both issue `UPDATE ... SET status='HELD' WHERE seat='12C' AND status='AVAILABLE'`. The DB serializes row updates: the first affects 1 row (wins), the second affects 0 (loses and is told the seat is taken). A `UNIQUE(event_id, seat_id)` on bookings is the final guard.
> **#8:** Re-check hold ownership inside the confirm transaction. If the seat is still free and unclaimed, confirm it; if someone else took it, **refund automatically** (payment reversal via an idempotent saga step) and tell the user clearly.

---

# Appendix A Master Revision Checklist

> [!tip] How to use
> Tick each box only when you can **explain it aloud in 60 seconds and draw it from memory**.

## Foundations
- [ ] Vertical vs horizontal scaling; stateless tier; evolution from single server to distributed system
- [ ] DNS resolution, TCP vs UDP, REST vs GraphQL vs gRPC, polling vs SSE vs WebSockets

## Traffic, Security and Edge
- [ ] L4 vs L7 load balancers, routing algorithms, consistent hashing with vnodes
- [ ] API gateway duties, rate-limiting algorithms (token bucket first), CDN push vs pull
- [ ] Sessions vs JWT, refresh tokens, OAuth 2.0 + PKCE, OIDC, SSO

## Data
- [ ] SQL vs NoSQL (4 types), ACID vs BASE, B-Tree vs LSM, blob vs block vs file
- [ ] CAP and PACELC, quorums (W + R > N), replication models and lag, sharding strategies and hot keys
- [ ] Snowflake ID layout and clock-rollback handling

## Speed and Decoupling
- [ ] Five cache patterns, LRU implementation, stampede vs avalanche vs penetration
- [ ] At-least-once + idempotency, outbox, DLQ, RabbitMQ vs Kafka, inverted index and CDC to Elasticsearch

## Resilience and Math
- [ ] Timeouts, retries with backoff + jitter, circuit breaker, bulkhead, load shedding
- [ ] Raft, leader election, fencing tokens, golden signals, SLI/SLO, estimation workflow

## Interview Execution
- [ ] 4-step framework with time budget, trade-off narration template, bottleneck checklist, 60-second recap

## Case Studies (draw each from memory)
- [ ] YouTube/Netflix  - [ ] Instagram/Twitter  - [ ] Spotify  - [ ] Twitch
- [ ] Uber  - [ ] WhatsApp/Discord  - [ ] Ticketmaster  - [ ] Web Crawler

# Appendix B Next Practice Designs (apply the framework yourself)

URL shortener · Rate limiter · Distributed cache · Key-value store · Notification service · Dropbox/Google Drive · Google Docs (collaborative editing) · Typeahead/autocomplete · News feed ranking · Payment system · Ad click aggregation · Stock exchange · Food delivery · Hotel booking · Metrics/monitoring system · Distributed job scheduler
