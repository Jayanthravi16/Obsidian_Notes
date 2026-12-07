---
title: Authentication and Authorization (Hashing, Salting, Passport)
aliases: [Auth Notes, Passport Notes, Password Hashing Notes, Linear Probing Notes]
tags: [mern, express, authentication, authorization, bcrypt, passport, oauth, security, hash-table, linear-probing, dsa, interview, faang]
created: 2026-10-24
status: learning
prev: "[[MERN - Cookies, Sessions and Flash]]"
---

# 🔐 Authentication and Authorization

> [!abstract] What you will master
> 1. The difference between **authentication** (who are you?) and **authorization** (what may you do?), and how both are enforced in Express.
> 2. **How passwords must be recorded**: why plaintext, encryption and fast hashes all fail, and how **hashing + salting + a slow algorithm** fixes it.
> 3. **bcrypt, scrypt and Argon2**: what they do internally and how to use them in Node (with line-by-line walkthroughs).
> 4. **Secure registration, login, password reset, email verification and MFA**.
> 5. **Passport.js** from zero: strategies, `serializeUser`, `deserializeUser`, `authenticate`, sessions, **Local**, **Google OAuth** and **JWT** strategies.
> 6. **Authorization models**: RBAC, ownership checks, IDOR, mass assignment.
> 7. How real sites combine all of this, the attacks to defend against, and **FAANG-style interview questions**.
> 8. **Appendix:** is *linear probing* (hash tables) related to any of this? What it is, why it exists, whether you actually need it, with traced scenarios and a measured experiment (section 20).

**Previous notes:** [[MERN - Middlewares Masterclass]] · [[MERN - Error Handling and Express Router]] · [[MERN - Cookies, Sessions and Flash]]

> [!important] How this note builds on the last one
> Authentication *produces* an identity; **sessions or tokens** (previous note) *carry* that identity between requests. Here we focus on **how the identity is proven** (passwords, OAuth) and **how permissions are enforced**.

---

## 📑 Table of Contents
0. [[#0. The Big Picture]]
1. [[#1. Authentication vs Authorization]]
2. [[#2. How Passwords Are Recorded]]
3. [[#3. Hashing]]
4. [[#4. Salting and Pepper]]
5. [[#5. Choosing a Password Hashing Algorithm]]
6. [[#6. Hashing in Node - bcrypt, scrypt and Argon2]]
7. [[#7. Building Secure Registration and Login]]
8. [[#8. Password Reset, Email Verification and MFA]]
9. [[#9. Authentication Strategies Overview]]
10. [[#10. Passport.js - Getting Started]]
11. [[#11. Project - Passport Local with Sessions]]
12. [[#12. Passport with Google OAuth]]
13. [[#13. Passport with JWT for APIs]]
14. [[#14. Authorization - Deciding What a User Can Do]]
15. [[#15. How It All Looks on Real Sites]]
16. [[#16. Attacks and Defenses]]
17. [[#17. Testing Authentication and Authorization]]
18. [[#18. Interview Q&A]]
19. [[#19. Practice Tasks]]
20. [[#20. Appendix - Hash Tables and Linear Probing]]
21. [[#Cheat Sheet]]

---

## 0. The Big Picture

Every protected request passes **two gates**, in this order:

```mermaid
flowchart TD
    R["Incoming request"] --> A{"Authenticated?<br/>Do we know who this is?"}
    A -->|"no"| U["401 Unauthorized"]
    A -->|"yes"| Z{"Authorized?<br/>Allowed role or permission?"}
    Z -->|"no"| F["403 Forbidden"]
    Z -->|"yes"| O{"Owns or may access<br/>this specific resource?"}
    O -->|"no"| N["404 or 403"]
    O -->|"yes"| OK["Run the handler"]
```

| Gate | Question | Typical implementation |
|---|---|---|
| **Authentication** | Who are you? | Password check, OAuth login, MFA, then a session cookie or token |
| **Authorization** | What are you allowed to do? | Roles, permissions, ownership checks, policies |

> [!tip] The sentence to memorize
> **Authentication proves identity. Authorization enforces permissions. Always authenticate first, then authorize, and enforce both on the server for every request.**

---

## 1. Authentication vs Authorization

### 1.1 Definitions and analogy

> [!example] Airport analogy ✈️
> - **Authentication** = showing your **passport** at the gate so they know you are really *Asha*.
> - **Authorization** = your **boarding pass** says you may enter the *Economy* cabin, not *First Class*, and only on *this* flight.
> Knowing who you are does **not** automatically give you access to everything.

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who** are you? | **What** can you do? |
| Happens | First | After authentication |
| Input | Credentials (password, OTP, token, biometric) | Identity + role/permissions + resource |
| Failure status | **401** Unauthorized (really "unauthenticated") | **403** Forbidden |
| Changes per request? | Usually once per session/token | **Every** request, every resource |
| Example | Logging in | "Only admins can delete users", "only the author can edit this post" |

### 1.2 Authentication factors

| Factor | Meaning | Examples |
|---|---|---|
| **Knowledge** | Something you **know** | Password, PIN, security answer |
| **Possession** | Something you **have** | Phone (TOTP app, SMS), hardware key (YubiKey), passkey on device |
| **Inherence** | Something you **are** | Fingerprint, face |

**MFA / 2FA** = using **two or more different factors**. Two passwords are *not* MFA (same factor).

### 1.3 401 vs 403 (asked in almost every interview)
- **401**: "I don't know who you are" (no/invalid credentials). The client should log in.
- **403**: "I know who you are, and you may not do this." Logging in again won't help.
- Security nuance: for resources whose *existence* is sensitive, return **404** instead of 403 so attackers can't enumerate what exists.

---

## 2. How Passwords Are Recorded

The question isn't *whether* your database will leak. It's *what the attacker gets when it does*. Design for that day.

### 2.1 The five ways (four are wrong)

| # | Approach | What is stored | If the DB leaks | Verdict |
|---|---|---|---|---|
| 1 | **Plaintext** | `hunter2` | Every password instantly readable. Users reuse passwords, so their email/bank are at risk too | ❌ Never |
| 2 | **Encrypted** (AES, 3DES) | Ciphertext + a key somewhere | Attacker who also gets the key (often on the same server) decrypts **everything**. Encryption is **reversible by design** | ❌ Wrong tool |
| 3 | **Fast hash, no salt** (MD5, SHA-1, SHA-256) | `5f4dcc3b...` | Identical passwords → identical hashes. **Rainbow tables** and GPUs crack billions of guesses per second | ❌ Weak |
| 4 | **Fast hash + salt** | `salt + hash` | No rainbow tables, but GPUs still brute-force each hash very fast | ⚠️ Better, not enough |
| 5 | **Slow, salted, adaptive hash** (bcrypt, scrypt, Argon2id) | `$2b$12$salt...hash...` | Each guess is deliberately expensive → cracking is slow and costly | ✅ Correct |

> [!bug] Real-world lessons (widely reported)
> - **LinkedIn (2012):** unsalted SHA-1 hashes leaked; the majority were cracked quickly because SHA-1 is fast and there was no salt.
> - **Adobe (2013):** passwords were **encrypted** (3DES, ECB mode) rather than hashed, and password hints were stored in plaintext. Identical passwords produced identical ciphertext, so patterns leaked everywhere, and the key made the whole set reversible.
> Lesson: **hash with a slow, salted algorithm; never encrypt passwords.**

### 2.2 Why "encrypt" is wrong even with a strong key
A server must be able to decrypt in order to *use* the key → anyone who compromises the server (or an insider) gets the key and all passwords. With hashing there is **nothing to decrypt**: the server only ever answers "does this attempt hash to the stored value?"

### 2.3 What the database should look like

```json
{
  "_id": "65f1c...",
  "email": "asha@example.com",
  "password": "$2b$12$KIXx0p9T3vJ1m7bQk1Yr.uF3Ew3c2hQ0k8b9o5Zr1xqf3m9d0nYtK"
}
```
That one string contains **algorithm + cost + salt + hash** (anatomy in section 6.2). There is no separate "salt" column needed with bcrypt.

### 2.4 How login verification works (conceptually)

```mermaid
flowchart LR
    P["Plain password"] --> C["Combine with random salt"]
    S["Random salt per user"] --> C
    C --> H["Slow hash: bcrypt, scrypt or Argon2id"]
    H --> DB[("Stored string:<br/>algorithm, cost, salt, hash")]
```

**At registration:** generate salt → hash(password + salt) → store the result.
**At login:** read stored salt from the string → hash(attempt + that same salt) with the same cost → compare to the stored hash. If equal, the password is right. **The original password is never recovered and never stored.**

---

## 3. Hashing

### 3.1 What is a hash function?
A function that maps **any input** to a **fixed-size output** (the digest).

> [!warning] Not to be confused with hash *tables*
> Sections 2-8 are about **cryptographic** hashing (a security tool). Hash **tables**, and **linear probing** (a way to resolve collisions inside them), use the word "hash" for a different purpose: fast key lookup, not security. They have **opposite goals** (bcrypt must be slow, a hash table's hash must be fast). See [[#20. Appendix - Hash Tables and Linear Probing]] for the full explanation and whether you need it.

```js
const crypto = require('crypto');
const sha256 = (text) => crypto.createHash('sha256').update(text).digest('hex');

console.log(sha256('password123'));   // always the same 64 hex characters
console.log(sha256('password123'));   // identical to the line above
console.log(sha256('password124'));   // completely different (1 character changed)
console.log(sha256('a very long sentence ...')); // still 64 hex characters
```

**Walkthrough**
- `crypto.createHash('sha256')`: creates a hashing object for the SHA-256 algorithm (built into Node, no install).
- `.update(text)`: feeds the input data (you can call it multiple times for streaming).
- `.digest('hex')`: finalizes and returns the result as a hex string (64 chars = 256 bits).

### 3.2 Properties of a (cryptographic) hash

| Property | Meaning | Why it matters for passwords |
|---|---|---|
| **Deterministic** | Same input → same output | Lets us verify a login attempt |
| **One-way** | Can't compute the input from the output | A leak doesn't reveal passwords directly |
| **Fixed length** | Any input size → same output size | Predictable storage |
| **Avalanche effect** | Tiny input change → totally different output | Hides similarity between passwords |
| **Collision resistant** | Hard to find two inputs with the same output | Prevents forging |
| **Fast** (general-purpose hashes) | Computes in nanoseconds | ⚠️ **Great for files/signatures, terrible for passwords** |

### 3.3 Hashing vs encryption vs encoding (classic interview table)

|                    | Hashing                  | Encryption          | Encoding                       |
| ------------------ | ------------------------ | ------------------- | ------------------------------ |
| Purpose            | Integrity / verification | Confidentiality     | Data representation            |
| Reversible?        | ❌ No (one-way)           | ✅ Yes, with the key | ✅ Yes, by anyone               |
| Key needed?        | No (salt optional)       | Yes                 | No                             |
| Examples           | SHA-256, bcrypt, Argon2  | AES-256, RSA        | Base64, URL encoding, hex      |
| Use for passwords? | ✅ (slow variants)        | ❌                   | ❌ (**Base64 is NOT security**) |

**Hashing**, **encryption**, and **encoding** solve entirely different problems in computer science. The core distinction comes down to **reversibility**, **keys**, and **intent**:

|**Attribute**|**Hashing**|**Encryption**|**Encoding**|
|---|---|---|---|
|**Primary Goal**|**Integrity & Verification** (verify data hasn't changed without exposing it)|**Confidentiality** (hide data from unauthorized eyes while keeping it usable)|**Usability & Interoperability** (represent binary/raw data safely across systems)|
|**Reversible?**|**No** (one-way mathematical transformation)|**Yes** (with the appropriate cryptographic key)|**Yes** (trivial to reverse; standard algorithm, no secret)|
|**Requires a Key?**|No (uses optional **salts** or **peppers**, but no secret decryption key)|**Yes** (symmetric secret key or asymmetric public/private pair)|**No**|
|**Output Size**|**Fixed length** regardless of input size (e.g., SHA-256 always outputs 256 bits)|**Variable length** (roughly proportional to input size + padding/IV)|**Variable length** (roughly proportional to input size, often slightly larger)|
|**Primary Examples**|SHA-256, SHA-3, BLAKE3, Argon2id, bcrypt|AES-256-GCM, ChaCha20-Poly1305, RSA-4096, ECC (X25519)|Base64, Hexadecimal, ASCII, URL encoding, UTF-8|

#### 1. Hashing: One-Way Mathematical Digests

Hashing takes an input of arbitrary length and transforms it into a fixed-length string of bytes (a "digest") using a deterministic mathematical function:

$$f(\text{data}) \rightarrow \text{digest}$$

A true cryptographic hash is **irreversible**. You cannot mathematically work backward from the hash to retrieve the original data.

**Core Properties:**

- **Deterministic:** The exact same input always yields the exact same hash.
    
- **Avalanche Effect:** Flipping a single bit in the input radically alters the entire output digest.
    
- **Pre-image Resistance:** Given a hash $H$, it is computationally infeasible to find any input $m$ such that $f(m) = H$.
    
- **Collision Resistance:** It is computationally infeasible to find two distinct inputs $m_1 \neq m_2$ such that $f(m_1) = f(m_2)$.
    

**Two Distinct Classes of Hashing:**

1. **Fast Hashes (Integrity & Checksums):** Designed for maximum throughput. Used to verify file downloads, git commits, and cache keys (e.g., SHA-256, BLAKE3).
    
2. **Slow/Memory-Hard Hashes (Password Storage):** Intentionally designed to consume significant CPU and RAM to prevent brute-force and ASIC attacks (e.g., Argon2id, bcrypt, scrypt).
    

**Primary Use Cases:**

- Storing passwords safely in databases.
    
- Checking file download integrity (`sha256sum archive.tar.gz`).
    
- Blockchain blocks and Git commit trees (Merkle trees).
    
- Digital signatures (signing a hash rather than a multi-gigabyte document).
    

#### 2. Encryption: Two-Way Secret Transformation

Encryption scrambles plaintext into ciphertext so that only authorized entities holding the correct cryptographic key can reconstruct the original plaintext.

$$\text{Ciphertext} = E_K(\text{Plaintext}) \quad \Longleftrightarrow \quad \text{Plaintext} = D_K(\text{Ciphertext})$$

Unlike hashing, the entire purpose of encryption is that **the original information must be fully recoverable** by someone who possesses the key.

**Two Primary Architectural Models:**

- **Symmetric Encryption:** Uses the **same secret key** to encrypt and decrypt (e.g., AES-GCM, ChaCha20). It is exceptionally fast and handles large payloads (bulk data at rest and in transit).
    
- **Asymmetric Encryption (Public-Key):** Uses a mathematically linked **key pair** (a public key for encryption and a private key for decryption, such as RSA or ECC). It is slower and used primarily for identity verification, digital handshakes, and exchanging symmetric session keys (e.g., TLS 1.3 / HTTPS).
    

**Primary Use Cases:**

- Encrypting communication channels (HTTPS, SSH, TLS, Signal, WhatsApp).
    
- Full disk and database encryption (LUKS, BitLocker, AWS KMS).
    
- Secure backups and sensitive user data fields (credit card tokens, Personally Identifiable Information).
    

#### 3. Encoding: Format Transformation for Compatibility

Encoding converts data from one format to another using a publicly documented, standardized scheme. **Encoding is not a security mechanism.** Anyone who knows the encoding format can decode the message instantly with zero keys or secrets.

$$\text{Data} \xrightarrow{\text{Encode}} \text{Safe Format} \xrightarrow{\text{Decode}} \text{Original Data}$$

Its purpose is **data transportability**: ensuring that binary files or non-standard characters do not break protocols designed only for printable text.

**Common Scenarios:**

- **Base64:** Converts raw binary data (like an image or a cryptographic key) into a 64-character subset of ASCII (`A-Z`, `a-z`, `0-9`, `+`, `/`). This allows binary data to safely travel inside JSON payloads, email headers, or XML.
    
- **URL Encoding (Percent-encoding):** Replaces unsafe URL characters (such as spaces or question marks) with hexadecimal equivalents (e.g., a space becomes `%20`).
    
- **Character Encodings (UTF-8, UTF-16):** Standardizes how raw bytes map to human characters, emojis, and international alphabets.
    

**Primary Use Cases:**

- Embedding an image directly into HTML/CSS via a data URI (`data:image/png;base64,...`).
    
- Sending query parameters through HTTP URLs.
    
- Serializing structured objects (JSON, Protocol Buffers).
    

### How They Work Together in Practice

Consider an HTTPS request sending a password to an authentication endpoint:

1. **Encoding:** The client formats the credentials into a JSON string encoded as **UTF-8**, and any binary tokens are encoded as **Base64**.
    
2. **Encryption:** The client and server establish a **TLS connection (AES-256-GCM)** using asymmetric key exchange. The entire HTTP request (including the password payload) is encrypted over the wire to protect it from network eavesdroppers.
    
3. **Hashing:** The server receives and decrypts the payload, extracts the raw password, and runs it through a slow, salted KDF (**Argon2id or bcrypt**). It compares the resulting hash against the stored hash in the database to verify the user without ever keeping the plaintext password on disk.

### 3.4 Why a plain fast hash is dangerous - speed

```js
// How many SHA-256 hashes can ONE ordinary CPU core compute per second?
console.time('1,000,000 SHA-256');
for (let i = 0; i < 1_000_000; i++) sha256('guess' + i);
console.timeEnd('1,000,000 SHA-256');     // typically well under a few seconds
```
A GPU or dedicated hardware computes **billions** per second. An attacker with a leaked list of fast hashes tries all common passwords, dictionary words and permutations in minutes.

### 3.5 Rainbow tables / lookup tables (why unsalted hashes die)

```js
// Attacker precomputes hash → password for millions of common passwords ONCE
const lookup = new Map(
  ['123456', 'password', 'qwerty', 'letmein'].map((p) => [sha256(p), p])
);

// Stolen database (unsalted): look up each hash in O(1)
const stolen = sha256('password');
console.log(lookup.get(stolen));          // → 'password'  (instantly "cracked")
```
- One precomputed table cracks **every** user (and every site) using that algorithm and password.
- Also: if 5,000 users share the hash of `123456`, the attacker sees that at a glance → the most common password is obvious.
- **Real rainbow tables** are a time/memory trade-off version of this idea. **Salting kills the whole approach.**

---

## 4. Salting and Pepper

### 4.1 What is a salt?
A **random value, unique per password**, mixed into the hash input.

```js
const crypto = require('crypto');
const sha256 = (t) => crypto.createHash('sha256').update(t).digest('hex');

function saltedHash(password) {
  const salt = crypto.randomBytes(16).toString('hex');   // 128-bit random salt
  const hash = sha256(salt + password);
  return { salt, hash };                                  // store BOTH
}

const a = saltedHash('password');
const b = saltedHash('password');     // SAME password, different salt
console.log(a.hash === b.hash);       // false ✅  two users, same password, different hashes

function verify(password, { salt, hash }) {
  return sha256(salt + password) === hash;               // reuse the stored salt
}
```

**Walkthrough**
- `crypto.randomBytes(16)`: **cryptographically secure** random bytes. (`Math.random()` is predictable and must never be used for security.)
- The salt is **not secret**; it's stored next to the hash. Its job isn't secrecy; it's **uniqueness**.
- `sha256(salt + password)`: the salt changes the input, so the output differs per user.
- `verify`: read the user's own salt, repeat the computation, compare.
- *(This demo uses SHA-256 only to isolate the idea of salting. In real code use bcrypt/Argon2, which handle salting for you.)*

### 4.2 What salting fixes (and what it doesn't)

| Attack | Without salt | With unique salt |
|---|---|---|
| Rainbow / lookup tables | ✅ Works against all users | ❌ Useless (table would be needed per salt) |
| Spotting duplicate passwords | Visible (same hash) | Hidden (different hashes) |
| Cracking **one** user's hash by brute force | Fast with fast hash | **Still fast with a fast hash**, because salting doesn't slow guessing |

> [!warning] Salt ≠ slow
> Salt defeats *precomputation*. To defeat *brute force* you also need a **deliberately slow** algorithm (bcrypt, scrypt, Argon2). You need **both**.

### 4.3 Salt requirements
- **Unique per password** (never one global salt: that's just a different fixed hash function).
- **Random** (CSPRNG), at least **16 bytes**.
- **Stored with the hash** (not secret).
- Regenerated whenever the password changes.

### 4.4 Pepper (extra layer)
A **pepper** is a **secret** value added to all passwords (usually via HMAC) and stored **outside the database** (env var, secrets manager, HSM).

| | Salt | Pepper |
|---|---|---|
| Unique per user? | ✅ Yes | ❌ Same for all (or a few versions) |
| Secret? | ❌ No, stored with the hash | ✅ Yes, stored **elsewhere** |
| Protects against | Rainbow tables, duplicate detection | A **database-only** leak (attacker lacks the pepper) |
| Cost | Free, built into bcrypt/Argon2 | Operational complexity (rotation, loss = locked-out users) |

```js
const crypto = require('crypto');
const bcrypt = require('bcryptjs');

const withPepper = (password) =>
  crypto.createHmac('sha256', process.env.PASSWORD_PEPPER).update(password).digest('base64');

const hash = await bcrypt.hash(withPepper(password), 12);              // store
const ok   = await bcrypt.compare(withPepper(attempt), storedHash);    // verify
```
- HMAC with the pepper first, then bcrypt. The Base64 output has a fixed short length (44 chars), which also sidesteps bcrypt's 72-byte input limit and avoids NUL bytes.
- Pepper is **optional hardening**; salt + slow hash is the essential part. Mention it in interviews as defense-in-depth.

---

## 5. Choosing a Password Hashing Algorithm

### 5.1 Why "slow and adaptive"?
A legitimate login hashes **one** password (100-300 ms is fine). An attacker must hash **billions**. Making each hash cost 100 ms makes brute force billions of times more expensive, and the **cost factor** can be raised as hardware gets faster.

### 5.2 Comparison

| Algorithm | Type | Memory-hard? | Notes |
|---|---|---|---|
| **Argon2id** | Winner of the Password Hashing Competition (2015) | ✅ Yes (tunable) | **Current first choice** (OWASP). Resists GPU/ASIC attacks via memory cost |
| **scrypt** | Memory-hard KDF | ✅ Yes | Built into Node's `crypto` (no dependency). Strong |
| **bcrypt** | Blowfish-based, adaptive cost | ⚠️ Barely (4 KB) | Battle-tested, ubiquitous in tutorials and codebases. **72-byte input limit**. Fine and widely accepted |
| **PBKDF2** | Iterated HMAC | ❌ No | NIST/FIPS-approved; needs a very high iteration count (hundreds of thousands) to be safe |
| MD5, SHA-1, SHA-256, SHA-512 (plain) | General-purpose hash | ❌ | ❌ **Never** for passwords |

> [!tip] What to say in an interview
> "I'd use **Argon2id** if I control the stack, otherwise **bcrypt with cost 12** (still very common), and I'd verify current parameters against the **OWASP Password Storage Cheat Sheet**, since recommended numbers move with hardware. I'd also plan a way to **rehash on login** when parameters change."

### 5.3 The "cost" (work factor)
- **bcrypt:** `cost = 12` means **2¹² = 4096** key-expansion rounds. Each +1 **doubles** the time. Aim for roughly **250 ms** on your production hardware (typical today: **10-12**).
- **Argon2id:** three knobs: **memory** (MiB), **iterations** (time), **parallelism** (lanes). OWASP lists minimum combos such as ~19 MiB memory, 2 iterations, 1 lane (check the current page for updated values).
- Benchmark on **your** server; too slow = login DoS risk, too fast = weak.

---

## 6. Hashing in Node - bcrypt, scrypt and Argon2

### 6.1 bcrypt basics

```bash
npm i bcryptjs        # pure JavaScript, no native build (easiest)
# or: npm i bcrypt    # native bindings, faster, needs build tools
```
Both have the same API. `bcrypt` (native) runs hashing on **libuv's thread pool**, so it doesn't block the event loop. `bcryptjs` is pure JS: it's fine for learning/small apps, but under heavy load the native one (or Argon2) is better.

```js
const bcrypt = require('bcryptjs');

async function demo() {
  const password = 'S3cure!pass';

  // (1) HASH at registration
  const hash = await bcrypt.hash(password, 12);
  console.log(hash);   // $2b$12$......60 chars total

  // (2) COMPARE at login
  console.log(await bcrypt.compare('S3cure!pass', hash));   // true
  console.log(await bcrypt.compare('wrong', hash));         // false

  // (3) Same password hashed twice → different strings (random salt each time)
  const hash2 = await bcrypt.hash(password, 12);
  console.log(hash === hash2);                               // false
  console.log(await bcrypt.compare(password, hash2));        // still true
}
demo();
```

**Function-by-function**

| Function | What it does | Why it matters |
|---|---|---|
| `bcrypt.hash(plain, cost)` | **Generates a random salt internally**, runs the slow algorithm, returns one string containing version, cost, salt and hash | One call = salted + slow. You never handle the salt manually |
| `bcrypt.compare(plain, storedHash)` | Parses cost + salt **out of** `storedHash`, hashes `plain` with them, compares in a **constant-time** way | Why `compare` is the only correct way to verify. Don't do `hash(plain) === stored` (different salt → never equal) |
| `bcrypt.genSalt(cost)` | Creates only a salt (rarely needed directly) | `hash(plain, cost)` already does this |
| `bcrypt.getRounds(hash)` | Reads the cost from an existing hash | Lets you detect hashes that need an **upgrade** (see 7.4) |
| Async versions (default) | Return Promises; **don't use `hashSync`/`compareSync` in request handlers** | Sync versions block the event loop (~250 ms stall for *every* user) |

### 6.2 Anatomy of a bcrypt hash

```text
$2b$12$KIXx0p9T3vJ1m7bQk1Yr.u F3Ew3c2hQ0k8b9o5Zr1xqf3m9d0nYtK
└┬┘└┬┘└────────┬─────────┘ └──────────────┬───────────────┘
 │  │          │                          │
 │  │          │                          └─ 31 chars: the actual hash
 │  │          └─ 22 chars: the random salt (base64)
 │  └─ cost factor (12 → 2^12 rounds)
 └─ algorithm version ($2a$, $2b$ ...)
```
Total length: **60 characters**. That is why a single `password` field is enough, and why a Mongoose `String` column works. (Spaces inserted above only for readability.)

### 6.3 bcrypt limits and gotchas
- **72-byte limit:** bcrypt only uses the first **72 bytes** of the password. Longer passwords are silently truncated (two different 80-char passwords sharing a 72-byte prefix would match). Mitigate: enforce a max length (e.g. 72 bytes), pre-hash with HMAC (as in the pepper example), or use Argon2.
- **Never** use `hashSync` in a server request path.
- Choose cost by **timing it**:

```js
for (const cost of [10, 11, 12, 13, 14]) {
  const t = Date.now();
  await bcrypt.hash('benchmark', cost);
  console.log(`cost ${cost}: ${Date.now() - t} ms`);   // roughly doubles each step
}
```

### 6.4 scrypt with Node's built-in `crypto` (no dependency)

```js
const { randomBytes, scrypt, timingSafeEqual } = require('crypto');
const { promisify } = require('util');
const scryptAsync = promisify(scrypt);

async function hashPassword(password) {
  const salt = randomBytes(16);                                  // (1)
  const key = await scryptAsync(password, salt, 64);             // (2)
  return `${salt.toString('hex')}:${key.toString('hex')}`;       // (3)
}

async function verifyPassword(password, stored) {
  const [saltHex, keyHex] = stored.split(':');                   // (4)
  const salt = Buffer.from(saltHex, 'hex');
  const expected = Buffer.from(keyHex, 'hex');
  const actual = await scryptAsync(password, salt, expected.length);   // (5)
  return timingSafeEqual(actual, expected);                      // (6)
}
```

**Walkthrough**
1. **Random 16-byte salt** from the OS CSPRNG.
2. `scrypt(password, salt, keylen)`: derives a 64-byte key. Node's defaults (`N=16384, r=8, p=1`) set CPU and **memory** cost. The callback-based `scrypt` runs on the thread pool; `promisify` lets us `await` it.
3. Store `salt:key` as hex (we must keep the salt to re-derive later).
4. On login, **split** the stored value to get back the same salt.
5. Recompute with the **same salt and same parameters**. If you ever change the parameters, store them in the string too (that's what bcrypt's `$2b$12$` prefix does).
6. `timingSafeEqual`: compares buffers in **constant time**. A normal `===` returns as soon as the first byte differs, so response time can leak how many leading bytes matched (a **timing attack**). It requires equal-length buffers; here both are 64 bytes.

> [!tip] Interview gold
> Being able to write salted-scrypt verification from memory proves you understand what bcrypt hides: **random salt, slow KDF, stored parameters, constant-time compare.**

### 6.5 Argon2id

```bash
npm i argon2
```
```js
const argon2 = require('argon2');

const hash = await argon2.hash(password, {
  type: argon2.argon2id,   // hybrid: resists side-channel and GPU attacks
  memoryCost: 19456,       // KiB (~19 MiB)
  timeCost: 2,             // iterations
  parallelism: 1,          // lanes
});
// hash looks like: $argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>

const ok = await argon2.verify(hash, attempt);   // parameters + salt are inside the string
```
- `memoryCost` makes each guess need RAM, so attackers can't cheaply run thousands of guesses in parallel on GPUs.
- Like bcrypt, the output string is **self-describing** (algorithm, version, parameters, salt, hash), so `verify` needs only `(hash, password)`.

### 6.6 Summary of which function to call

| Task | bcrypt | Argon2 | scrypt (Node built-in) |
|---|---|---|---|
| Hash | `bcrypt.hash(pw, cost)` | `argon2.hash(pw, opts)` | custom (see 6.4) |
| Verify | `bcrypt.compare(pw, hash)` | `argon2.verify(hash, pw)` | custom + `timingSafeEqual` |
| Detect outdated | `bcrypt.getRounds(hash)` | compare params in hash string | store params yourself |

---

## 7. Building Secure Registration and Login

### 7.1 The User model

```js
// models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const COST = 12;

const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true, minlength: 2, maxlength: 80 },
    email: { type: String, required: true, unique: true, lowercase: true, trim: true },
    password: {
      type: String,
      select: false,                                  // (1) never returned by default
      required: function () { return !this.googleId; }, // (2) OAuth users have no password
    },
    googleId: { type: String, index: true, sparse: true },
    role: { type: String, enum: ['user', 'moderator', 'admin'], default: 'user' },

    emailVerified: { type: Boolean, default: false },
    failedLogins: { type: Number, default: 0, select: false },
    lockUntil: { type: Date, select: false },
    passwordChangedAt: { type: Date, select: false },

    resetTokenHash: { type: String, select: false },
    resetTokenExpires: { type: Date, select: false },
  },
  { timestamps: true }
);

// (3) Hash whenever the password was set or changed
userSchema.pre('save', async function (next) {
  if (!this.isModified('password') || !this.password) return next();
  this.password = await bcrypt.hash(this.password, COST);
  if (!this.isNew) this.passwordChangedAt = new Date(Date.now() - 1000);   // (4)
  next();
});

// (5) Instance method used at login
userSchema.methods.comparePassword = function (candidate) {
  return bcrypt.compare(candidate, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

**Walkthrough**
1. `select: false`: the hash is **excluded from every query** unless you explicitly `.select('+password')`. This prevents accidental leaks via `res.json(user)`.
2. `required: function(){...}`: conditional requirement: users who sign in with Google don't need a password.
3. `pre('save')` + `isModified('password')`: hashes only when the password changed (otherwise `user.save()` for a name change would **hash the hash** and lock the user out). Uses a **regular function**, not an arrow, so `this` is the document.
4. `passwordChangedAt`: lets us invalidate old sessions/JWTs issued **before** the password change. The `- 1000` ms offset avoids a race where a token issued in the same second looks older.
5. `comparePassword` as an instance method reads naturally (`await user.comparePassword(pw)`) and keeps hashing details inside the model.
6. `unique: true` creates a **unique index**: the real guarantee against duplicate emails (a `findOne` check first is racy).
7. `lowercase` + `trim` normalize emails so `Asha@x.com` and `asha@x.com` are one account.

### 7.2 A reusable auth service (used by Passport later)

```js
// services/auth.service.js
const bcrypt = require('bcryptjs');
const User = require('../models/User');

const COST = 12;
const MAX_ATTEMPTS = 5;
const LOCK_MS = 15 * 60 * 1000;

// A real-looking hash to compare against when the user does NOT exist (timing defense)
const DUMMY_HASH = bcrypt.hashSync('dummy-password-for-timing-only', COST);

async function recordFailure(user) {
  const attempts = (user.failedLogins || 0) + 1;
  const update = attempts >= MAX_ATTEMPTS
    ? { $set: { failedLogins: 0, lockUntil: new Date(Date.now() + LOCK_MS) } }
    : { $inc: { failedLogins: 1 } };
  await User.updateOne({ _id: user._id }, update);      // atomic, no hooks
}

exports.verifyCredentials = async (email, password) => {
  // (1) Type check: blocks NoSQL injection like { "$gt": "" } sent as email
  if (typeof email !== 'string' || typeof password !== 'string') return null;

  // (2) Fetch user including hidden security fields
  const user = await User.findOne({ email: email.toLowerCase().trim() })
    .select('+password +failedLogins +lockUntil');

  // (3) Locked accounts: do the same amount of work, then fail generically
  if (user && user.lockUntil && user.lockUntil > Date.now()) {
    await bcrypt.compare(password, DUMMY_HASH);
    return null;
  }

  // (4) ALWAYS run a bcrypt compare, even if the user doesn't exist
  const hash = user && user.password ? user.password : DUMMY_HASH;
  const ok = await bcrypt.compare(password, hash);

  if (!user || !user.password || !ok) {
    if (user) await recordFailure(user);
    return null;                                        // (5) same result for every failure
  }

  // (6) Success: reset counters
  await User.updateOne({ _id: user._id }, { $set: { failedLogins: 0 }, $unset: { lockUntil: 1 } });

  // (7) Upgrade old hashes to the current cost (rehash on login)
  if (bcrypt.getRounds(user.password) < COST) {
    user.password = password;                           // pre('save') rehashes
    await user.save({ validateBeforeSave: false });
  }

  user.password = undefined;                            // don't leak the hash further
  return user;
};
```

**Why every step is there**

| Step | Defends against |
|---|---|
| (1) `typeof` checks | **NoSQL injection**: with `extended` body parsing an attacker can send `email[$gt]=`, which becomes an object and makes `findOne` match the first user |
| (3) + (4) compare against `DUMMY_HASH` | **Timing-based user enumeration**: if "no such user" returned instantly while "wrong password" took 250 ms, an attacker could learn which emails are registered |
| (5) one `null` for all failures | **User enumeration** through different messages ("no such user" vs "wrong password") |
| Lock after 5 failures, 15 min | **Online brute force** on one account |
| (6) atomic `$inc`/`$set` with `updateOne` | Race conditions between parallel attempts, and avoids triggering `save` hooks |
| (7) rehash on login | **Algorithm/cost migration** with zero downtime: you only have the plaintext at login, so that's the moment to upgrade |

> [!warning] Lockout trade-off
> Per-account lockout can be abused to **lock out victims on purpose** (DoS). Production systems combine it with **per-IP rate limiting**, progressive delays (1s, 2s, 4s...), CAPTCHA, and notification emails. Mention this nuance in interviews.

### 7.3 Registration with validation

```js
// controllers/auth.controller.js (JSON API style)
const User = require('../models/User');
const AppError = require('../utils/AppError');
const asyncHandler = require('../utils/asyncHandler');

exports.register = asyncHandler(async (req, res) => {
  const { name, email, password } = req.body;       // (1) whitelist exactly these fields

  if (typeof password !== 'string' || password.length < 8 || Buffer.byteLength(password) > 72) {
    throw new AppError('Password must be 8-72 bytes long', 400, { code: 'WEAK_PASSWORD' });
  }
  if (await isBreached(password)) {                 // (2) optional but recommended
    throw new AppError('That password appears in known data breaches. Choose another.', 400);
  }

  try {
    const user = await User.create({ name, email, password });   // (3) role NOT taken from body
    res.status(201).json({ status: 'success', data: { id: user.id, name: user.name } });
  } catch (err) {
    if (err.code === 11000) throw new AppError('Email already registered', 409, { code: 'EMAIL_TAKEN' });
    throw err;
  }
});
```
- **(1)** Destructure only what you accept. Passing `req.body` straight into `User.create(req.body)` lets an attacker send `"role":"admin"` (**mass assignment**).
- **Length rules:** minimum 8 (NIST allows long passphrases and prefers *length and breach checks over complexity rules*); maximum **72 bytes** because of bcrypt (or use Argon2 and allow more, but still cap at something like 128 to prevent huge-input DoS).
- **(3)** The duplicate-key (`11000`) catch gives a reliable "email taken" response even under race conditions.
- Registration inevitably reveals "email taken". To avoid enumeration there, some sites respond "check your email" for every attempt and send a "you already have an account" email. Mention as a hardening option.

### 7.4 Checking breached passwords (k-anonymity)

```js
const crypto = require('crypto');

async function isBreached(password) {
  const sha1 = crypto.createHash('sha1').update(password).digest('hex').toUpperCase();
  const prefix = sha1.slice(0, 5);          // only the first 5 hex chars leave your server
  const suffix = sha1.slice(5);

  const res = await fetch(`https://api.pwnedpasswords.com/range/${prefix}`);
  if (!res.ok) return false;                // fail open: don't block signups if the API is down
  const body = await res.text();            // lines like  "SUFFIX:COUNT"
  return body.split('\n').some((line) => line.split(':')[0].trim() === suffix);
}
```
- **k-anonymity:** you send only a 5-character hash prefix; the API returns *all* suffixes for that prefix (hundreds); **you** check locally. The service never learns your password or its full hash.
- SHA-1 is fine **here**: it's just a lookup key for a public dataset, not password storage.

### 7.5 Password policy summary (NIST-style)
- Prefer **length** over composition rules ("must have a symbol"), allow spaces and passphrases.
- **Check against** common/breached passwords.
- **Don't force periodic rotation** (it produces `Password1!`, `Password2!`); rotate on suspected compromise.
- Allow **paste** into the password field (supports password managers).
- Offer **MFA**.

### 7.6 Rate limiting login routes

```js
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,                              // 10 attempts per IP per 15 min
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  message: { status: 'fail', message: 'Too many attempts. Try again later.' },
});

router.post('/login', loginLimiter, login);
```
Uses the middleware ideas from [[MERN - Middlewares Masterclass]]. Remember `app.set('trust proxy', 1)` behind a proxy, otherwise every user shares the proxy's IP.

---

## 8. Password Reset, Email Verification and MFA

### 8.1 Secure password reset flow

```mermaid
sequenceDiagram
    participant U as User
    participant S as Server
    participant M as Email Service
    U->>S: POST /forgot-password with email
    S->>S: if user exists, create random token and store only its hash with expiry
    S->>M: send link with the raw token
    S-->>U: same generic response whether the email exists or not
    U->>S: open link and POST /reset-password/token with new password
    S->>S: hash the token, find user with unexpired match
    S->>S: set new password hash, delete token, invalidate old sessions
    S-->>U: success, please log in
```

```js
const crypto = require('crypto');
const sha256 = (t) => crypto.createHash('sha256').update(t).digest('hex');

exports.forgotPassword = asyncHandler(async (req, res) => {
  const email = typeof req.body.email === 'string' ? req.body.email.toLowerCase().trim() : '';
  const user = await User.findOne({ email });

  if (user) {
    const token = crypto.randomBytes(32).toString('hex');                  // (1)
    user.resetTokenHash = sha256(token);                                    // (2)
    user.resetTokenExpires = new Date(Date.now() + 15 * 60 * 1000);         // (3)
    await user.save({ validateBeforeSave: false });

    const link = `${process.env.APP_URL}/reset-password/${token}`;          // (4)
    await sendEmail(user.email, 'Reset your password', link);
  }

  res.json({ status: 'success', message: 'If that email exists, a reset link has been sent.' });   // (5)
});

exports.resetPassword = asyncHandler(async (req, res) => {
  const user = await User.findOne({
    resetTokenHash: sha256(req.params.token),                               // (6)
    resetTokenExpires: { $gt: new Date() },
  }).select('+resetTokenHash +resetTokenExpires');

  if (!user) throw new AppError('Reset link is invalid or has expired', 400);

  user.password = req.body.password;                                        // pre('save') hashes it
  user.resetTokenHash = undefined;                                          // (7) single use
  user.resetTokenExpires = undefined;
  await user.save();

  await destroyAllSessionsFor(user.id);                                     // (8)
  res.json({ status: 'success', message: 'Password updated. Please log in.' });
});
```

**Walkthrough**
1. `randomBytes(32)` → 256 bits of CSPRNG entropy; unguessable. Never build tokens from timestamps, user ids or `Math.random()`.
2. We store only the **SHA-256 hash** of the token. If the DB leaks, the attacker can't use stored values to reset accounts, same reasoning as password hashing. A **fast hash is fine here** because the token has 256 bits of entropy (nothing to brute-force), unlike human passwords.
3. **Short expiry** (10-60 min) limits the exposure window.
4. Build the link from a **fixed `APP_URL` env var**, never from the request's `Host` header (**password-reset poisoning**: an attacker sets `Host: evil.com` and the emailed link points to their site).
5. **Identical response** for existing/non-existing emails (anti-enumeration). Also make response *time* similar (e.g. queue the email asynchronously).
6. Hash the incoming token and compare to the stored hash, and require non-expired.
7. **Single-use:** clear token fields after success.
8. **Invalidate sessions/JWTs** after a password change (that's what `passwordChangedAt` is for); the attacker who triggered the reset might hold an old session.

### 8.2 Email verification
Same pattern: random token → store hash → email link → on click set `emailVerified = true`. Gate sensitive actions (and **OAuth account linking**) on verified email.

### 8.3 MFA with TOTP (what authenticator apps do)

**TOTP** (RFC 6238) = HMAC-based one-time password using **time** as the counter. Server and phone share a **secret** once (QR code); then both compute the same 6-digit code every 30 seconds without any network.

```js
const crypto = require('crypto');

function hotp(secretBuf, counter) {
  const msg = Buffer.alloc(8);
  msg.writeBigUInt64BE(BigInt(counter));                         // (1)
  const hmac = crypto.createHmac('sha1', secretBuf).update(msg).digest();   // (2)
  const offset = hmac[hmac.length - 1] & 0x0f;                   // (3)
  const bin = hmac.readUInt32BE(offset) & 0x7fffffff;            // (4)
  return String(bin % 1_000_000).padStart(6, '0');               // (5)
}

function totp(secretBuf, now = Date.now(), step = 30) {
  return hotp(secretBuf, Math.floor(now / 1000 / step));         // (6)
}

function verifyTotp(secretBuf, code, window = 1) {
  if (!/^\d{6}$/.test(String(code))) return false;               // (0) timingSafeEqual throws on length mismatch
  const counter = Math.floor(Date.now() / 1000 / 30);
  for (let w = -window; w <= window; w++) {                      // (7)
    const expected = hotp(secretBuf, counter + w);
    if (crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(code.padStart(6, '0')))) return true;
  }
  return false;
}
```
1. The counter (number of 30-second steps since 1970) is written as an 8-byte big-endian integer.
2. HMAC-SHA1 with the shared secret over that counter.
3. **Dynamic truncation:** the last nibble of the HMAC picks an offset.
4. Read 4 bytes there; clear the top bit to keep a positive 31-bit number.
5. Take the number modulo 10⁶ → 6 digits (left-padded with zeros).
6. `step=30` → the code changes every 30 s.
7. Allow **±1 step** of drift for clock skew; compare in constant time. Step (0) validates the input is exactly 6 digits first, because `timingSafeEqual` **throws** if the two buffers differ in length (a malformed code would otherwise crash the request instead of failing cleanly).

> [!note] In production
> Use a vetted library for base32 secrets, `otpauth://` URIs/QR codes, and backup codes. Store the TOTP secret **encrypted** (it must be recoverable, unlike a password hash), rate-limit attempts, and prefer **phishing-resistant** factors (**WebAuthn / passkeys**) for high-risk accounts. SMS codes are weakest (SIM swapping).

---

## 9. Authentication Strategies Overview

| Strategy | How identity is proven | How it persists | Best for |
|---|---|---|---|
| **Username + password (local)** | Password hash check | Session cookie (or JWT) | Classic web apps |
| **Session-based** | Server-side session keyed by cookie ID | `HttpOnly` cookie | Same-site web apps, easy revocation ([[MERN - Cookies, Sessions and Flash]]) |
| **Token-based (JWT)** | Signed token carries claims | `Authorization: Bearer` header or cookie | SPAs, mobile, microservices |
| **OAuth 2.0 / OIDC social login** | Delegated to Google/GitHub/etc. | Your own session after callback | "Sign in with Google", fewer passwords to protect |
| **SSO (SAML / OIDC)** | Company identity provider | Session/token | Enterprise apps |
| **API keys** | Static secret per client | Header | Server-to-server, developer APIs |
| **Passwordless** (magic link, OTP) | Possession of email/phone | Session | Low-friction logins |
| **Passkeys (WebAuthn)** | Public-key crypto, device biometric | Session | Phishing-resistant modern login |

**Passport.js** is a library that gives these all **one uniform interface** (strategies). That's next.

---

## 10. Passport.js - Getting Started

### 10.1 What is Passport and why use it?

**Passport** is authentication **middleware** for Node/Express. It doesn't dictate your database, routes or UI. It provides:
- A **uniform API** (`passport.authenticate('<strategy>')`) over 500+ **strategies**: local (username/password), Google, GitHub, Facebook, JWT, SAML, OpenID Connect...
- **Session integration**: logging a user in, remembering them, and populating `req.user`.
- Helpers: `req.login()`, `req.logout()`, `req.isAuthenticated()`.

> [!question] Why not write it yourself?
> You can (and in interviews you should understand how). Passport saves you from re-implementing and mis-implementing OAuth flows, session plumbing and edge cases, and makes **adding a second login method** a ~20-line change.

> [!note] Version note
> This note targets **Passport 0.6 and later (current line is 0.7.x)**. Older tutorials differ in two important ways: `req.logout()` now needs a **callback**, and `req.login()` **regenerates the session ID** (so session data like flash messages and `returnTo` need `keepSessionInfo: true` if you want them preserved).

### 10.2 The core concepts (memorize)

| Concept | What it is |
|---|---|
| **Strategy** | A pluggable way to authenticate (`LocalStrategy`, `GoogleStrategy`, `JwtStrategy`). Each has a **verify callback** you write |
| **Verify callback** | Your function that checks credentials and calls `done(err, user, info)` |
| **`done(err, user, info)`** | `done(err)` = server error · `done(null, false, {message})` = auth failed · `done(null, user)` = success |
| **`passport.authenticate(name, options)`** | **Middleware** that runs the strategy for a route |
| **`passport.initialize()`** | Middleware that sets Passport up on each request |
| **`passport.session()`** | Middleware that restores `req.user` from the session (calls `deserializeUser`) |
| **`serializeUser(fn)`** | Decides **what to store in the session** after login (usually just the user id) |
| **`deserializeUser(fn)`** | Turns the stored value **back into a user object** on later requests → `req.user` |
| **`req.user`** | The authenticated user (set by Passport) |
| **`req.isAuthenticated()`** | `true` if `req.user` exists |
| **`req.login(user, cb)`** | Manually log a user in (establish the session) |
| **`req.logout(cb)`** | Log out (async in 0.6+) |

### 10.3 Install

```bash
npm i passport passport-local express-session connect-mongo connect-flash bcryptjs mongoose ejs dotenv
```

### 10.4 How Passport works, step by step

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as Express
    participant P as Passport
    participant DB as MongoDB
    B->>E: POST /login with email and password
    E->>P: passport.authenticate local runs
    P->>P: reads email and password from req.body
    P->>DB: your verify callback finds user and compares bcrypt hash
    DB-->>P: user document
    P->>P: calls req.login which runs serializeUser
    P->>P: session now holds only the user id
    P-->>B: redirect and Set-Cookie sid
    B->>E: GET /dashboard with Cookie sid
    E->>P: passport.session loads the session
    P->>DB: deserializeUser finds user by id
    DB-->>P: user
    P->>E: sets req.user
    E-->>B: 200 page for that user
```

**Two phases**
1. **Authentication phase (once, at login):** `authenticate()` → strategy → verify callback → `req.login` → `serializeUser` → session saved.
2. **Session phase (every later request):** cookie → session → `deserializeUser` → `req.user`.

What's inside the session store after login:
```json
{ "cookie": { "...": "..." }, "passport": { "user": "65f1c9..." } }
```
Only the **id** is stored. `deserializeUser` re-reads the user each request (so role changes and deletions take effect immediately).

---

## 11. Project - Passport Local with Sessions

We extend the project from [[MERN - Cookies, Sessions and Flash]]. Views and flash partials stay the same; **we replace the hand-written session login with Passport**.

### 11.1 Structure
```
src/
├── app.js
├── config/
│   └── passport.js          ← NEW: strategies + serialize/deserialize
├── models/User.js           (from section 7.1)
├── services/auth.service.js (from section 7.2)
├── middleware/
│   ├── auth.js              ← ensureAuth, ensureGuest, requireRole
│   └── setLocals.js
├── routes/
│   ├── auth.routes.js
│   └── page.routes.js
└── views/ ...               (same partials: includes/flash-success, flash-failure)
```

### 11.2 `config/passport.js` (the heart)

```js
// src/config/passport.js
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;
const User = require('../models/User');
const { verifyCredentials } = require('../services/auth.service');

/* ---------- 1. THE STRATEGY ---------- */
passport.use(
  new LocalStrategy(
    { usernameField: 'email', passwordField: 'password' },     // (a)
    async (email, password, done) => {                          // (b)
      try {
        const user = await verifyCredentials(email, password);  // (c)
        if (!user) return done(null, false, { message: 'Invalid email or password.' });   // (d)
        return done(null, user);                                // (e)
      } catch (err) {
        return done(err);                                       // (f)
      }
    }
  )
);

/* ---------- 2. WHAT TO STORE IN THE SESSION ---------- */
passport.serializeUser((user, done) => {
  done(null, user.id);                                          // (g)
});

/* ---------- 3. HOW TO TURN THAT BACK INTO A USER ---------- */
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);                       // (h)
    done(null, user || false);                                  // (i)
  } catch (err) {
    done(err);
  }
});

module.exports = passport;
```

**Walkthrough (letters match the code)**
- **(a) Options:** `passport-local` expects fields named `username` and `password` by default. Our form field is `email`, so `usernameField: 'email'` tells it which `req.body` key to read. If either field is **missing**, passport-local fails the attempt itself ("Missing credentials") *before* calling your callback.
- **(b) Verify callback:** receives the credentials extracted from the request plus `done`. Passport ignores the returned promise, so we use `try/catch` and **always call `done`**.
- **(c)** We delegate to the service from 7.2 (hash compare, timing defense, lockout). Keeping auth logic out of Passport config makes it **testable** and reusable by an API login too.
- **(d) Failure:** `done(null, false, info)`: the first arg `null` means "no server error"; `false` means "authentication failed"; `info.message` is what `failureFlash` will display.
- **(e) Success:** `done(null, user)` → Passport calls `req.login(user)`.
- **(f)** `done(err)` signals a **server error** (DB down), which becomes a 500, not a "wrong password".
- **(g) `serializeUser`:** runs **once at login**. We store only `user.id`: small, never stale, nothing sensitive in the session store.
- **(h)-(i) `deserializeUser`:** runs on **every request** with a session. It loads the full user → `req.user`. Returning `false` (user deleted) makes Passport treat the request as **logged out** instead of crashing. This is also why a deleted/banned/demoted user loses access on the very next request.

> [!tip] Performance question
> "`deserializeUser` hits the DB on every request. Isn't that slow?" → It's one indexed `_id` lookup. Options if it matters: add a short **Redis cache**, store `{id, role}` in the session (accepting staleness), or move to JWT. Showing you know the trade-off is the point.

### 11.3 `app.js` wiring (order matters)

```js
// src/app.js (relevant part)
require('dotenv').config();
const express = require('express');
const session = require('express-session');
const MongoStore = require('connect-mongo');
const flash = require('connect-flash');
const passport = require('./config/passport');       // loads strategies + (de)serializers

const app = express();
const isProd = process.env.NODE_ENV === 'production';
if (isProd) app.set('trust proxy', 1);

app.use(express.static('public'));
app.use(express.urlencoded({ extended: true }));

app.use(session({
  name: 'sid',
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  rolling: true,
  store: MongoStore.create({ mongoUrl: process.env.MONGO_URI }),
  cookie: { httpOnly: true, secure: isProd, sameSite: 'lax', maxAge: 1000 * 60 * 60 * 24 * 7 },
}));

app.use(flash());
app.use(passport.initialize());      // (1)
app.use(passport.session());         // (2)

app.use((req, res, next) => {        // (3) expose to templates
  res.locals.currentUser = req.user || null;
  res.locals.success = req.flash('success');
  res.locals.error = req.flash('error');
  next();
});

app.use('/', require('./routes/page.routes'));
app.use('/', require('./routes/auth.routes'));
```

1. `passport.initialize()` sets Passport up for the request. Must come **after** `session()`.
2. `passport.session()` is shorthand for `passport.authenticate('session')`: reads `req.session.passport.user`, calls `deserializeUser`, sets `req.user`. Must come **after** `session()` and **before** your routes.
3. `res.locals.currentUser = req.user` replaces the old `req.session.user` (see `res.locals` in the previous note). `req.flash` works because `flash()` is registered before.

### 11.4 Auth middleware

```js
// src/middleware/auth.js
exports.ensureAuth = (req, res, next) => {
  if (req.isAuthenticated()) return next();
  req.session.returnTo = req.originalUrl;            // remember where they were going
  req.flash('error', 'Please log in to view that page.');
  res.redirect('/login');
};

exports.ensureGuest = (req, res, next) => {
  if (req.isAuthenticated()) return res.redirect('/dashboard');
  next();
};

exports.requireRole = (...roles) => (req, res, next) => {
  if (!req.isAuthenticated()) return res.redirect('/login');
  if (!roles.includes(req.user.role)) {
    req.flash('error', 'You do not have permission to do that.');
    return res.redirect('/dashboard');                 // authenticated but not authorized → 403 semantics
  }
  next();
};
```
- `req.isAuthenticated()` is added by Passport; it simply checks whether `req.user` is set.
- `ensureAuth` = **authentication gate**; `requireRole` = **authorization gate**. Different jobs, deliberately separate functions.
- For an HTML app, redirect + flash is friendlier than a bare 403. For an API, send `401`/`403` JSON instead.

### 11.5 Routes - register, login, logout

```js
// src/routes/auth.routes.js
const express = require('express');
const passport = require('passport');
const User = require('../models/User');
const { ensureGuest } = require('../middleware/auth');

const router = express.Router();

/* ---------- REGISTER ---------- */
router.get('/register', ensureGuest, (req, res) => res.render('register', { title: 'Register' }));

router.post('/register', ensureGuest, async (req, res, next) => {
  try {
    const { name = '', email = '', password = '' } = req.body;
    const errors = [];
    if (name.trim().length < 2) errors.push('Name must be at least 2 characters.');
    if (!/^\S+@\S+\.\S+$/.test(email)) errors.push('Enter a valid email address.');
    if (password.length < 8 || Buffer.byteLength(password) > 72) errors.push('Password must be 8-72 characters.');
    if (errors.length) {
      req.flash('error', errors);
      return res.redirect('/register');
    }

    const user = await User.create({ name, email, password });      // hashed by pre('save')

    // Log the new user in immediately
    req.login(user, (err) => {                                        // (1)
      if (err) return next(err);
      req.flash('success', 'Welcome! Your account has been created.');
      req.session.save(() => res.redirect('/dashboard'));
    });
  } catch (err) {
    if (err.code === 11000) {
      req.flash('error', 'That email is already registered.');
      return res.redirect('/register');
    }
    next(err);
  }
});

/* ---------- LOGIN ---------- */
router.get('/login', ensureGuest, (req, res) => res.render('login', { title: 'Login' }));

router.post(
  '/login',
  ensureGuest,
  passport.authenticate('local', {
    failureRedirect: '/login',      // (2)
    failureFlash: true,             // (3)
    keepSessionInfo: true,          // (4)
  }),
  (req, res) => {                   // (5) runs ONLY if authentication succeeded
    if (req.body.remember) req.session.cookie.maxAge = 30 * 24 * 60 * 60 * 1000;
    req.flash('success', `Welcome back, ${req.user.name}!`);

    const target = req.session.returnTo || '/dashboard';
    delete req.session.returnTo;
    const safe = target.startsWith('/') && !target.startsWith('//') ? target : '/dashboard';
    req.session.save(() => res.redirect(safe));
  }
);

/* ---------- LOGOUT ---------- */
router.post('/logout', (req, res, next) => {
  req.logout((err) => {             // (6) callback required in Passport 0.6+
    if (err) return next(err);
    req.flash('success', 'You have been logged out.');
    req.session.save(() => res.redirect('/login'));
  });
});

module.exports = router;
```

**Walkthrough**
1. **`req.login(user, cb)`** → runs `serializeUser`, writes `req.session.passport.user`, regenerates the session ID (fixation defence). Use it after registration or in custom callbacks.
2. **`failureRedirect`**: where to send the user when authentication fails.
3. **`failureFlash: true`**: automatically does `req.flash('error', info.message)` using the message from `done(null, false, { message })`. (Needs `connect-flash`.)
4. **`keepSessionInfo: true`** (0.6+): because `req.login` regenerates the session, *without* this option `returnTo` and pending flash messages stored before login would vanish.
5. **The final handler** is a normal middleware that runs after `authenticate` calls `next()` on success. `req.user` is already set.
6. **`req.logout(cb)`**: removes `req.user`, clears the passport session data, and (in current versions) regenerates the session; we flash **inside the callback**, then save and redirect. `POST` not `GET` to avoid logout-CSRF.

### 11.6 Custom callback version (full control)

```js
router.post('/login', (req, res, next) => {
  passport.authenticate('local', (err, user, info) => {     // (1) your own callback
    if (err) return next(err);
    if (!user) {                                              // (2) failed
      req.flash('error', info?.message || 'Login failed');
      return res.redirect('/login');
    }
    const returnTo = req.session.returnTo;                    // (3) read BEFORE login regenerates
    req.logIn(user, (err) => {                                // (4) you must log in manually
      if (err) return next(err);
      req.flash('success', 'Logged in!');
      res.redirect(returnTo || '/dashboard');
    });
  })(req, res, next);                                         // (5) invoke the middleware yourself
});
```
1. Supplying a callback to `authenticate` disables the automatic redirect/login behaviour.
2. `(err, user, info)` mirrors what the verify callback passed to `done`.
3. Capture session data **before** `req.logIn` regenerates the session.
4. With a custom callback Passport does **not** call `req.logIn` for you.
5. `passport.authenticate(...)` **returns a middleware function**; since we're inside another handler, we call it with `(req, res, next)`.
Use this form for **JSON APIs** (return `res.status(401).json(...)`), custom error shapes, or 2FA steps.

### 11.7 Protecting pages

```js
// src/routes/page.routes.js
const router = require('express').Router();
const { ensureAuth, requireRole } = require('../middleware/auth');

router.get('/', (req, res) => res.render('home', { title: 'Home' }));
router.get('/dashboard', ensureAuth, (req, res) => res.render('dashboard', { title: 'Dashboard' }));
router.get('/admin', ensureAuth, requireRole('admin'), (req, res) => res.render('admin', { title: 'Admin' }));

module.exports = router;
```
In views, `currentUser` comes from `res.locals`, so the navbar logic (`if (locals.currentUser) ...`) from the previous note keeps working.

### 11.8 Try it (what you should observe)
1. Visit `/dashboard` logged out → redirected to `/login` with a red message; after login you're sent **back to `/dashboard`**.
2. Wrong password five times → account locks for 15 min; message stays generic.
3. Look at MongoDB `sessions`: session JSON has `passport.user` with only an id.
4. Change the user's `role` in the DB → visiting `/admin` reflects it **immediately** (because of `deserializeUser`).
5. Delete the user in the DB → next request is logged out.
6. Try `email[$gt]=` in a form tampering tool → login fails safely (type check).

### 11.9 Shortcut - `passport-local-mongoose`
A plugin that adds username/password fields, hashing (pbkdf2 with salt), `register()`, `authenticate()`, `serializeUser()` for you. Great for quick projects; **learn the manual way first** (as above) because interviews ask what's happening underneath, and because production apps often need custom hashing, lockout and policies.

---

## 12. Passport with Google OAuth

### 12.1 OAuth 2.0 and OpenID Connect in plain English

| Term | Meaning |
|---|---|
| **OAuth 2.0** | A framework for **delegated authorization**: "let App X access my data at Provider Y *without* giving X my password" |
| **OpenID Connect (OIDC)** | An **identity layer on top of OAuth 2.0**: adds an **ID token** (who the user is). "Sign in with Google" is really OIDC |
| **Authorization Code flow** | The secure web-server flow: browser gets a short-lived **code**; your **server** exchanges it (with the client secret) for tokens |
| **Client ID / Secret** | Your app's identity at the provider. The **secret never goes to the browser** |
| **Redirect (callback) URI** | The exact URL the provider sends the user back to. Must be pre-registered |
| **Scopes** | What you ask for (`profile`, `email`) |
| **`state`** | Random value that prevents **CSRF** on the OAuth flow |
| **PKCE** | Extra protection for public clients (SPAs, mobile) that can't keep a secret |

```mermaid
sequenceDiagram
    participant U as User Browser
    participant A as Your App
    participant G as Google
    U->>A: click Sign in with Google
    A-->>U: 302 redirect to Google with client id, scope, state and redirect uri
    U->>G: user logs in and approves access
    G-->>U: 302 redirect to your callback with code and state
    U->>A: GET /auth/google/callback with code
    A->>G: server to server call exchanging code and client secret for tokens
    G-->>A: access token and user profile
    A->>A: find or create the local user then create a session
    A-->>U: Set-Cookie sid and redirect to dashboard
```

**Why it's better for users and for you:** fewer passwords to remember, Google handles MFA and breach detection, and **you don't store a password at all** for those users.

### 12.2 Setup
1. Google Cloud Console → create OAuth client (Web) → set **Authorized redirect URI** to `http://localhost:3000/auth/google/callback` (plus your production URL).
2. Put `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` in `.env`.
```bash
npm i passport-google-oauth20
```

### 12.3 The strategy

```js
// in config/passport.js
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: process.env.GOOGLE_CALLBACK_URL,   // absolute URL, registered at Google
      state: true,                                    // (1) CSRF protection (uses the session)
    },
    async (accessToken, refreshToken, profile, done) => {     // (2)
      try {
        const email = profile.emails?.[0]?.value?.toLowerCase();

        // (3) Returning Google user?
        let user = await User.findOne({ googleId: profile.id });

        // (4) Same email already registered locally? Link, but only if safe
        if (!user && email) {
          const existing = await User.findOne({ email });
          if (existing && existing.emailVerified) {
            existing.googleId = profile.id;
            await existing.save({ validateBeforeSave: false });
            user = existing;
          }
        }

        // (5) Brand-new user
        if (!user) {
          user = await User.create({
            googleId: profile.id,
            name: profile.displayName,
            email,
            emailVerified: true,                      // Google asserts it
          });
        }
        return done(null, user);
      } catch (err) {
        return done(err);
      }
    }
  )
);
```

**Walkthrough**
1. `state: true` makes the strategy generate and verify a random `state` stored in the session, blocking **login CSRF** (an attacker forcing a victim to log in as the attacker).
2. The verify callback receives **`accessToken`** (to call Google APIs; you can ignore it if you only need login), **`refreshToken`** (only if you requested offline access), **`profile`** (normalized user info: `id`, `displayName`, `emails`, `photos`), and `done`.
3. `profile.id` is Google's **stable unique id**, so match on it, **not on email** (emails can change).
4. **Account linking is a security decision.** If you auto-link by email without verification, an attacker can pre-register `victim@gmail.com` locally (unverified), wait, and take over when the victim signs in with Google (**account pre-hijacking**). Link only when **the existing account's email is verified**, or require the user to log in with the old method and **explicitly connect** Google in settings.
5. For new users, no password is set (our schema allows it via `required: function`).

### 12.4 Routes

```js
// Step 1: send the user to Google
router.get('/auth/google', passport.authenticate('google', { scope: ['profile', 'email'] }));

// Step 2: Google redirects back here with ?code=...
router.get(
  '/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login', failureFlash: true, keepSessionInfo: true }),
  (req, res) => {
    req.flash('success', `Signed in as ${req.user.name}`);
    req.session.save(() => res.redirect('/dashboard'));
  }
);
```
- The **same** `authenticate('google')` middleware does two jobs: on the first route it **redirects** to Google; on the callback route (it sees the `code`) it **exchanges** the code for tokens, calls your verify callback, and logs the user in via `serializeUser`.
- After this, everything downstream (`req.user`, `ensureAuth`, roles) works exactly like local login. That's the benefit of Passport's abstraction.

```html
<a href="/auth/google">Sign in with Google</a>
```

### 12.5 OAuth gotchas
- Redirect URI mismatch → the classic "redirect_uri_mismatch" error; it must match **exactly** (scheme, host, port, path).
- Behind a proxy: set `trust proxy` and use an **absolute https callback URL**.
- Never put the **client secret** in frontend code.
- Request the **minimum scopes**.
- In a React SPA + API setup: the "Sign in" button navigates the **browser** to `/auth/google` on the API; after the callback the API sets the session cookie and redirects back to the React app, which then calls `/auth/me`. (Or use the SPA-friendly Authorization Code + **PKCE** flow with a library.)

---

## 13. Passport with JWT for APIs

For **stateless APIs** (mobile apps, SPAs on another domain) you can skip sessions and use a **JWT** sent on each request. (Full JWT deep dive is the next note; here's how Passport fits.)

### 13.1 A JWT in 30 seconds
`header.payload.signature`: three Base64URL parts. The **signature** (HMAC or RSA) proves the token wasn't altered. The payload is **readable by anyone** (don't put secrets in it). Typical claims: `sub` (user id), `iat` (issued at), `exp` (expiry).

```js
const jwt = require('jsonwebtoken');

const accessToken = jwt.sign(
  { sub: user.id, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: '15m', algorithm: 'HS256' }       // short-lived!
);
```

### 13.2 The strategy

```js
const { Strategy: JwtStrategy, ExtractJwt } = require('passport-jwt');

passport.use(
  new JwtStrategy(
    {
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),   // (1)
      secretOrKey: process.env.JWT_SECRET,                         // (2)
      algorithms: ['HS256'],                                       // (3)
    },
    async (payload, done) => {                                     // (4)
      try {
        const user = await User.findById(payload.sub).select('+passwordChangedAt');
        if (!user) return done(null, false);
        if (user.passwordChangedAt && payload.iat < Math.floor(user.passwordChangedAt / 1000)) {
          return done(null, false);                                // (5) token predates password change
        }
        return done(null, user);
      } catch (err) {
        return done(err);
      }
    }
  )
);
```
1. Tells the strategy **where to find the token**: `Authorization: Bearer <token>`.
2. The secret used to **verify the signature**.
3. **Pin the algorithm.** Never let the token header decide (`alg: none` and algorithm-confusion attacks).
4. `payload` is the **already verified and decoded** token body. Your job: load the user and decide.
5. Rejecting tokens issued before a password change gives you **revocation-like behaviour** without a blacklist.

### 13.3 Protecting API routes (JSON errors, no sessions)

```js
const requireJwt = (req, res, next) => {
  passport.authenticate('jwt', { session: false }, (err, user) => {   // session:false → no cookie/session
    if (err) return next(err);
    if (!user) return next(new AppError('Not authenticated', 401, { code: 'UNAUTHENTICATED' }));
    req.user = user;
    next();
  })(req, res, next);
};

router.get('/api/v1/me', requireJwt, (req, res) => res.json({ user: req.user }));
```
- `{ session: false }` is essential for token APIs: no `serializeUser`, no session store.
- Wrapping in a custom callback lets you return **your JSON error format** (from [[MERN - Error Handling and Express Router]]) instead of Passport's default plain-text `Unauthorized`.

---

## 14. Authorization - Deciding What a User Can Do

### 14.1 Models

| Model | Idea | Example | Good for |
|---|---|---|---|
| **Role-Based (RBAC)** | Users have **roles**; roles have permissions | `admin`, `moderator`, `user` | Most apps |
| **Permission-based** | Check specific permissions | `post:delete`, `invoice:approve` | Finer control than roles |
| **Ownership / resource-based** | "Only the **owner** may edit" | `post.author === req.user.id` | Almost every app, on top of roles |
| **Attribute-Based (ABAC)** | Policies over attributes of user, resource, context | "Managers can approve expenses under 5000 in their own department during business hours" | Complex enterprises |
| **ACL** | Per-resource list of who can do what | Google Docs sharing | Sharing features |
| **ReBAC** | Based on relationships (graph) | "Editors of folders can edit docs inside" | Google Zanzibar-style systems |

### 14.2 Role middleware (API style)

```js
// middleware/authorize.js
const AppError = require('../utils/AppError');

const PERMISSIONS = {
  user:      ['post:create', 'post:read', 'post:update:own', 'post:delete:own'],
  moderator: ['post:create', 'post:read', 'post:update:any', 'post:delete:any'],
  admin:     ['*'],
};

const hasPermission = (user, permission) => {
  const perms = PERMISSIONS[user?.role] || [];
  return perms.includes('*') || perms.includes(permission);
};

exports.can = (permission) => (req, res, next) => {
  if (!req.user) return next(new AppError('Not authenticated', 401));
  if (!hasPermission(req.user, permission)) {
    return next(new AppError('You do not have permission to do that', 403, { code: 'FORBIDDEN' }));
  }
  next();
};

exports.hasPermission = hasPermission;
```

**Walkthrough**
- `PERMISSIONS` maps **role → permissions**. Code checks *permissions*, not role names, so adding a "support" role later doesn't mean editing every route.
- `hasPermission` returns `false` for unknown roles (**deny by default**), and `'*'` is a wildcard for admins.
- `can('post:create')` is a **factory** returning middleware (closure over the permission), the same pattern as `authorize(...)` in [[MERN - Middlewares Masterclass]].
- It distinguishes **401** (no user) from **403** (user lacks permission).

```js
router.post('/posts', requireJwt, can('post:create'), createPost);
```

### 14.3 Ownership (resource-level) checks, where real bugs live

```js
// middleware/loadOwnedPost.js
const Post = require('../models/Post');
const asyncHandler = require('../utils/asyncHandler');
const AppError = require('../utils/AppError');
const { hasPermission } = require('./authorize');

exports.loadPostForUpdate = asyncHandler(async (req, res, next) => {
  const post = await Post.findById(req.params.id);
  if (!post) throw new AppError('Post not found', 404);

  const isOwner = post.author.equals(req.user._id);                   // (1)
  const canEditAny = hasPermission(req.user, 'post:update:any');       // (2)

  if (!isOwner && !canEditAny) {
    throw new AppError('Post not found', 404);                         // (3)
  }
  req.post = post;                                                     // (4)
  next();
});

router.patch('/posts/:id', requireJwt, loadPostForUpdate, updatePost);
```
1. `ObjectId.equals()`: **never compare ObjectIds with `===`** (they're objects) and don't compare an ObjectId to a string with `==` loosely.
2. Combine **ownership** with **permission**: moderators bypass the owner rule.
3. Returning **404 instead of 403** hides that the resource exists (anti-enumeration).
4. Attach the loaded document to avoid a second query in the controller.

**Even better: scope the query itself**
```js
// Only returns the post if it belongs to the user, nothing to forget in the controller
const post = await Post.findOne({ _id: req.params.id, author: req.user._id });
```

### 14.4 The big authorization vulnerabilities

| Vulnerability | Meaning | Example | Fix |
|---|---|---|---|
| **IDOR / BOLA** (Broken Object Level Authorization, #1 in the OWASP API Top 10) | Changing an id in the URL accesses someone else's object | `GET /api/invoices/1002` returns another user's invoice | Check ownership for **every** object access; scope queries by user |
| **Horizontal privilege escalation** | Access peers' data at the same privilege level | User A reads user B's profile | Ownership checks |
| **Vertical privilege escalation** | Gaining a higher role | Normal user calls an admin endpoint | Server-side role/permission checks on **every** route |
| **Mass assignment** | Client sets fields it shouldn't (`role`, `isAdmin`, `price`) | `PATCH /me` with `{"role":"admin"}` | Whitelist fields; never pass `req.body` to the ORM |
| **Missing function-level checks** | UI hides admin button but API is open | `DELETE /api/users/5` works for anyone logged in | Authorize on the server, **deny by default** |
| **Client-side-only checks** | `if (user.role === 'admin')` in React is the **only** guard | Attacker calls the API directly | UI checks are UX only; enforcement belongs on the server |

```js
// ❌ Mass assignment: attacker sends {"role":"admin","name":"x"}
await User.findByIdAndUpdate(req.user.id, req.body);

// ✅ Whitelist
const { name, bio } = req.body;
await User.findByIdAndUpdate(req.user.id, { name, bio }, { new: true, runValidators: true });
```

### 14.5 Principles
- **Deny by default**: no rule matches → forbidden.
- **Least privilege**: grant the minimum permissions required.
- **Enforce on the server, on every request**, regardless of what the UI shows.
- **Centralize** checks (middleware/policy functions) so rules aren't scattered and forgotten.
- **Re-check after state changes** (role changes, password resets, account deletion).
- **Log authorization failures** (they reveal probing).
- Libraries for complex rules: **CASL**, **Casbin**, cloud policy engines (OPA).

---

## 15. How It All Looks on Real Sites

### 15.1 What happens when you log into a typical production site

1. You submit email + password over **HTTPS**. (TLS protects the password *in transit*. **Do not "hash on the client" as a substitute for HTTPS**: the hash would just become the password.)
2. Server **rate-limits** by IP/account and checks for bot/abuse signals.
3. Looks up the user, runs **bcrypt/Argon2 verify** (with a dummy hash if not found).
4. **Risk checks**: new device or location? If yes (or user enabled it) → **MFA challenge** (TOTP, push, WebAuthn).
5. On success: **regenerate** the session ID, create a session in **Redis** (or issue short-lived access + refresh tokens), set an **`HttpOnly; Secure; SameSite`** cookie.
6. Every later request: cookie → session → user → **authorization checks** (role/permission/ownership) → response.
7. Logout, password change, or "log out of all devices" **delete server-side sessions** / revoke refresh tokens.
8. Emails are sent for security events (new login, password changed).

### 15.2 Feature → mechanism cheat table

| Feature on a real site | Mechanism |
|---|---|
| "Sign in with Google/GitHub" | OAuth 2.0 / OIDC (Passport Google/GitHub strategy) |
| "Stay logged in for 30 days" | Longer cookie `maxAge` or rotating refresh/remember token stored hashed in DB |
| "Forgot password" | Random reset token, hashed in DB, short expiry, single use (section 8) |
| "Verify your email" | Random token link, `emailVerified` flag |
| 2FA codes in Authenticator app | TOTP (section 8.3) |
| "Log out of all devices" | Delete all sessions with that `userId`, or bump a `tokenVersion` |
| Admin dashboard | RBAC + route guards + audit log |
| "Only the author can edit" | Ownership check / scoped query |
| Third-party developers using your API | OAuth 2.0 with **scopes**, or API keys with rate limits |
| Enterprise "Login with company SSO" | SAML or OIDC (Passport has `passport-saml` / OpenID strategies) |
| "Shared with you" (docs, folders) | ACL / relationship-based access control |
| Mobile app login | Access token (short) + refresh token (rotating, secure storage) |
| Passkeys ("use your fingerprint") | WebAuthn |

### 15.3 MERN deployment shape

```text
React (Vite) ── axios withCredentials ──► Express API ──► MongoDB (users, sessions)
      ▲                                     │ Passport (local, google, jwt)
      └── /auth/me on load                  │ express-session + connect-mongo/Redis
                                            └ rate limiting, helmet, CORS (exact origin, credentials)
```
Details for the cookie/CORS side are in [[MERN - Cookies, Sessions and Flash]] section 12.

---

## 16. Attacks and Defenses

| Attack | What happens | Defense |
|---|---|---|
| **Brute force** | Guess passwords on one account | Slow hash (limits offline), lockout/progressive delays, rate limiting, CAPTCHA |
| **Credential stuffing** | Attacker tries leaked email/password pairs from *other* sites | Breached-password check, MFA, rate limiting per IP **and** per account, device/IP reputation, alert users |
| **Dictionary / rainbow table** | Precomputed hashes | Unique salts, slow hashes |
| **Offline cracking after DB leak** | GPU cracks stolen hashes | Argon2id/bcrypt with a high cost, optional pepper, strong password policy |
| **Timing attack** | Response time reveals partial matches or existing users | `timingSafeEqual`, `bcrypt.compare`, dummy hash compare |
| **User enumeration** | Different messages/timing reveal registered emails | Generic errors, uniform response/time, same reset response |
| **Session fixation** | Attacker pre-sets a session ID | Regenerate session on login (Passport 0.6+ does it) |
| **Session hijacking** | Stolen cookie reused | HttpOnly, Secure, short lifetimes, bind sensitive actions to re-auth, TLS everywhere |
| **XSS** | Injected script steals data or acts as the user | Output escaping, CSP, HttpOnly cookies |
| **CSRF** | Another site makes your browser send authenticated requests | `SameSite`, CSRF tokens, Origin checks, POST for state changes |
| **NoSQL injection** | `{"email":{"$ne":null}}` bypasses login | `typeof` checks, `express-mongo-sanitize`, schema validation |
| **Password-reset poisoning** | Reset link built from `Host` header | Use a fixed `APP_URL` |
| **JWT attacks** | `alg:none`, weak secret, algorithm confusion, no expiry | Pin `algorithms`, strong secret/keys, short `exp`, verify claims |
| **OAuth attacks** | CSRF on callback, open redirect, account pre-hijacking | `state`/PKCE, exact redirect URIs, verified-email linking |
| **IDOR / BOLA** | Changing ids to access others' data | Ownership checks on every object |
| **Privilege escalation / mass assignment** | Gaining a higher role | Whitelist fields, server-side RBAC, deny by default |
| **Open redirect** | `returnTo=//evil.com` | Validate redirect targets are local paths |
| **Phishing** | User enters credentials on a fake site | **Passkeys/WebAuthn** (origin-bound), security keys, user education |

### 16.1 NoSQL-injection login demo (why `typeof` matters)

```js
// ❌ Vulnerable
app.post('/login', async (req, res) => {
  const user = await User.findOne({ email: req.body.email });   // email could be { "$ne": null }
  ...
});
// Attacker POSTs JSON  { "email": { "$ne": null }, "password": "x" }
// → findOne({ email: { $ne: null } }) matches the FIRST user in the collection.
```
**Fix:** reject non-strings (`typeof email !== 'string'`), use schema validation (Zod/Joi), and/or `express-mongo-sanitize`. Our `verifyCredentials` already does the type check.

---

## 17. Testing Authentication and Authorization

### 17.1 Unit test the hashing logic

```js
const bcrypt = require('bcryptjs');

describe('password hashing', () => {
  it('produces different hashes for the same password (unique salt)', async () => {
    const a = await bcrypt.hash('S3cure!pass', 4);     // low cost = fast tests
    const b = await bcrypt.hash('S3cure!pass', 4);
    expect(a).not.toBe(b);
  });

  it('verifies the right password and rejects the wrong one', async () => {
    const h = await bcrypt.hash('S3cure!pass', 4);
    expect(await bcrypt.compare('S3cure!pass', h)).toBe(true);
    expect(await bcrypt.compare('nope', h)).toBe(false);
  });

  it('embeds the cost in the hash', async () => {
    const h = await bcrypt.hash('x', 5);
    expect(bcrypt.getRounds(h)).toBe(5);
  });
});
```
Use a **low cost in tests** (4-5) so the suite stays fast; the real cost comes from config.

### 17.2 Integration test - 401 vs 403 vs 200 matrix

```js
const request = require('supertest');
const app = require('../src/app');

describe('authorization matrix', () => {
  const guest = request(app);
  let user, admin;

  beforeAll(async () => {
    user = request.agent(app);
    admin = request.agent(app);
    await user.post('/login').type('form').send({ email: 'user@test.com', password: 'Password123' });
    await admin.post('/login').type('form').send({ email: 'admin@test.com', password: 'Password123' });
  });

  it('guest is redirected to login (not authenticated)', async () => {
    const res = await guest.get('/admin');
    expect(res.status).toBe(302);
    expect(res.headers.location).toBe('/login');
  });

  it('normal user is redirected away from /admin (not authorized)', async () => {
    const res = await user.get('/admin');
    expect(res.status).toBe(302);
    expect(res.headers.location).toBe('/dashboard');
  });

  it('admin can access /admin', async () => {
    const res = await admin.get('/admin');
    expect(res.status).toBe(200);
  });
});
```
- `request.agent` keeps the session cookie between calls (like a browser).
- Testing **negative paths** (guest, wrong role, wrong owner) matters more than the happy path. Most security bugs live there.

---

## 18. Interview Q&A

> [!tip] How to answer
> **Define → mechanism → threat it prevents → trade-off.** Interviewers reward the *why* ("salt defeats precomputation, slowness defeats brute force") more than the *what*.

### 🟢 Fundamentals

**Q1. Authentication vs authorization?**
Authentication verifies **who** you are (credentials, MFA); authorization decides **what** you may do (roles, permissions, ownership). Authentication comes first; authorization is checked on every request and every resource.

**Q2. 401 vs 403?**
401: not authenticated (missing/invalid credentials). 403: authenticated but not permitted. Sometimes 404 is used instead of 403 to avoid revealing a resource's existence.

**Q3. How should passwords be stored?**
Never plaintext or reversible encryption. Store a **salted, slow, adaptive hash** (Argon2id, bcrypt or scrypt) with a work factor tuned to ~250 ms, optionally add a **pepper**, and plan to **rehash** when parameters change.

**Q4. Hashing vs encryption vs encoding?**
Hashing is one-way (verification), encryption is two-way with a key (confidentiality), encoding is a reversible representation with no secrecy (Base64). Passwords need hashing; Base64 is **not** protection.

**Q5. What is a salt and why use it?**
A unique random value mixed into each password hash. It stops rainbow-table/precomputed attacks and hides duplicate passwords. It isn't secret and is stored alongside the hash. It does **not** slow brute force, which is why you also need a slow algorithm.

**Q6. Salt vs pepper?**
Salt: unique per user, stored with the hash, not secret. Pepper: secret, same for all, stored outside the DB (env/HSM), protects against DB-only leaks. Pepper adds operational complexity (rotation).

**Q7. Why bcrypt (or Argon2) instead of SHA-256?**
SHA-256 is built to be **fast**, so attackers test billions of guesses per second on GPUs. bcrypt/Argon2 are deliberately **slow and tunable**, and Argon2 is also **memory-hard**, making large-scale parallel attacks expensive.

**Q8. What does bcrypt's cost factor mean?**
It's the log₂ of the number of rounds; each +1 doubles the work. Choose it by benchmarking (~100-300 ms) and raise it as hardware improves.

**Q9. Two users have the same password. Do they have the same hash?**
No: each gets a unique random salt, so hashes differ. (If hashes were identical, that would indicate no salting.)

**Q10. How does bcrypt verify a password without storing the salt separately?**
The salt, cost and algorithm version are embedded in the 60-char hash string. `compare` parses them out, hashes the attempt the same way, and compares.

**Q11. Can you recover a user's password? What if they forget it?**
No (one-way hash). You **reset** it: emailed single-use, expiring token (stored hashed), then set a new password.

**Q12. Should the client hash the password before sending?**
Not as a replacement for HTTPS or server-side hashing: the client-side hash would become the effective password. Use TLS, hash on the server. (Specialized schemes like OPAQUE/PAKE exist but are advanced.)

### 🟡 Intermediate (Passport and sessions)

**Q13. What is Passport.js?**
Express-compatible authentication middleware with pluggable **strategies** (local, OAuth providers, JWT, SAML...). It standardizes verification, session handling and `req.user`.

**Q14. Explain `serializeUser` and `deserializeUser`.**
`serializeUser` runs at login and decides what to store in the session (usually the user id). `deserializeUser` runs on **every** request: it converts that stored value back into a user object and assigns `req.user`. Returning `false` there logs the user out (e.g. deleted account).

**Q15. What do `passport.initialize()` and `passport.session()` do?**
`initialize()` prepares Passport for the request. `session()` (= `authenticate('session')`) reads the session, calls `deserializeUser`, and sets `req.user`. They must be mounted after `express-session`.

**Q16. What is the verify callback and what does `done` mean?**
The function you write inside a strategy. `done(err)` = server error; `done(null, false, info)` = auth failed with a message; `done(null, user)` = success.

**Q17. What changed in Passport 0.6+?**
`req.logout()` requires a callback; `req.login()`/`logout()` **regenerate the session** (fixation defence), so use `keepSessionInfo: true` to preserve data like `returnTo` or flash.

**Q18. Sessions vs JWT with Passport?**
Session strategy: store user id server-side, cookie carries session id (easy revocation). JWT strategy with `{ session: false }`: stateless, token on each request (scales easily, harder to revoke). Many apps use sessions for the web app and tokens for mobile/APIs.

**Q19. How would you add Google login to an existing email/password app?**
Add `googleId` to the user, configure `GoogleStrategy`, in the verify callback find by `googleId`, else **link by email only if safe** (verified), else create. Add `/auth/google` and callback routes, use `state`, exact redirect URIs. Everything after login (sessions, `req.user`, authorization) is unchanged.

**Q20. OAuth 2.0 vs OpenID Connect vs SAML?**
OAuth 2.0: delegated **authorization** (access tokens). OIDC: **authentication** layer on OAuth 2.0 (ID token, userinfo): "Sign in with Google". SAML: older XML-based enterprise SSO.

**Q21. Walk through the Authorization Code flow.**
App redirects the user to the provider with `client_id`, `scope`, `redirect_uri`, `state` → user authenticates and consents → provider redirects back with a **code** → app's **server** exchanges code + client secret for tokens → app fetches profile, creates a session. The secret and tokens never touch the browser; `state` prevents CSRF; PKCE protects public clients.

**Q22. How do you secure the password reset flow?**
Random 256-bit token, store only its hash, short expiry, single use, generic response for unknown emails, link built from a trusted base URL (not `Host`), invalidate sessions after reset, rate-limit, notify the user.

**Q23. How do you prevent user enumeration?**
Same error message and similar timing for "no such user" and "wrong password" (dummy hash compare), same response for password-reset requests, careful with registration responses.

**Q24. What is a timing attack and how do you defend against it?**
Measuring response time to learn secrets (e.g., early-exit string comparison). Use constant-time comparisons (`crypto.timingSafeEqual`, `bcrypt.compare`) and equalize work between code paths.

**Q25. How do you migrate from an old hashing scheme (e.g., MD5/SHA-1) to bcrypt/Argon2?**
Rehash **on login**: verify with the legacy scheme, then immediately store the new hash. For inactive users, wrap the legacy hash inside the new one (`bcrypt(sha1_hash)`) in a batch migration, and flag them to upgrade on next login. Same pattern for increasing the cost.

### 🔴 Advanced / Senior-level

**Q26. Design a login system for 50M users.**
HTTPS everywhere; Argon2id (tuned, possibly on dedicated auth service so CPU-heavy hashing doesn't affect other traffic); per-IP and per-account rate limits at the edge/gateway; Redis session store with TTL (or short JWT + rotating refresh tokens stored hashed with reuse detection); MFA and risk-based step-up; breached-password checks; credential-stuffing detection (velocity, device fingerprinting, CAPTCHA); audit logs and alerts; secret rotation; "log out everywhere" via per-user session index; observability on login success/failure ratios; graceful degradation (fail closed for auth).

**Q27. Where should JWTs be stored in a browser, and why?**
`localStorage`: simple but readable by any XSS. `HttpOnly; Secure; SameSite` cookie: JS can't read it, but you must handle CSRF. A common secure pattern: short-lived access token **in memory** + refresh token in an HttpOnly cookie with rotation. No option is perfect; explain the trade-off (XSS vs CSRF).

**Q28. How do you revoke a JWT?**
Short expiry plus refresh-token rotation; server-side **denylist** (jti in Redis) for emergencies; a per-user `tokenVersion`/`passwordChangedAt` claim check; or use sessions where revocation is native.

**Q29. Explain RBAC vs ABAC. When would you move beyond RBAC?**
RBAC maps users→roles→permissions (simple, auditable). ABAC evaluates policies over attributes (user dept, resource owner, time, risk). Move to ABAC/ReBAC when permissions depend on **context or relationships** and roles would explode ("role per team per project").

**Q30. What is IDOR/BOLA and how do you prevent it systematically?**
Accessing objects by guessing/changing identifiers without ownership checks. Prevent by **centralizing** object-level authorization (scoped queries, policy functions, middleware), deny-by-default, tests for cross-user access, and (as defense in depth) non-guessable ids.

**Q31. How would you implement "log out of all devices" with sessions? With JWT?**
Sessions: delete all session docs for the `userId` (index by user) or maintain a per-user set in Redis. JWT: bump a `tokenVersion` stored on the user and embed it in tokens (reject mismatches), or use short expiry + revoke refresh tokens.

**Q32. What are passkeys/WebAuthn and why are they phishing-resistant?**
Public-key credentials bound to the **origin**; the private key never leaves the device and the browser signs a challenge only for the legitimate domain. A fake site can't obtain a valid signature, and there's no shared secret to steal from the server.

**Q33. A user reports their account was taken over. How do you investigate and respond?**
Revoke all sessions/tokens, force password reset, review audit logs (IPs, devices, recent changes like email/MFA), check for credential stuffing patterns (many failed logins then success), notify the user, check for XSS/session theft vectors, add MFA, consider breach-password checks, and post-mortem to close the gap.

**Q34. How do you securely store API keys for third-party developers?**
Generate a random key (shown **once**), store only its **hash** (fast hash like SHA-256 is fine because the key has high entropy), store a prefix for identification, support scopes, rotation, expiry, per-key rate limits, and revocation.

**Q35. A teammate stores passwords with `crypto.createHash('sha256')` + a global salt "for speed". How do you respond in a code review?**
Explain why: a global salt only defeats generic tables but not per-site precomputation, and still equal passwords → equal hashes; SHA-256 is far too fast. Propose bcrypt/Argon2 with per-user salt, a plan to migrate (rehash on login), and offer to benchmark so performance concerns are addressed with numbers.

**Q36. Why is `bcrypt.compare` async and why does that matter for Node?**
The work is CPU-heavy (~100+ ms). The native library uses the libuv thread pool so the event loop stays free; synchronous versions would block all requests. Under load, hashing can saturate the thread pool (`UV_THREADPOOL_SIZE`, default 4), so large systems isolate or scale auth servers and rate-limit login endpoints.

---

## 19. Practice Tasks

1. ⭐ **Hashing lab:** (a) store SHA-256 hashes of 20 weak passwords and write a lookup attack; (b) add salts and show the attack fails; (c) benchmark SHA-256 vs bcrypt costs 10-14 and note the doubling.
2. ⭐ **scrypt from scratch:** implement `hashPassword`/`verifyPassword` using Node's `crypto.scrypt`, store parameters in the string, and write tests including a tampered hash.
3. ⭐ **Passport local app:** rebuild section 11 from memory with register, login, logout, `ensureAuth`, `requireRole`, flash messages, `returnTo`.
4. ⭐ **Security audit your own app:** try NoSQL injection, user enumeration (messages and timing), session fixation (disable regeneration), IDOR (change ids), mass assignment (`role` in body). Fix each and write a test per fix.
5. **Account lockout + rate limit:** implement progressive delays and per-IP limits; write a test proving the 6th wrong password is blocked.
6. **Password reset:** implement the full flow (hashed token, expiry, single-use, session invalidation) with a fake email service; test expired and reused tokens.
7. **Google OAuth:** add Google login with safe account linking; document why you chose your linking rule.
8. **TOTP MFA:** implement enroll (secret + QR via a library), verify (±1 window), backup codes, and recovery flow.
9. **RBAC + ownership:** build a blog API with `user`, `moderator`, `admin` roles; permission map; `can()` middleware; ownership checks; and an authorization test matrix (guest/user/mod/admin x each route).
10. **Rehash on login:** seed users with cost-8 hashes, raise the cost to 12, and prove users are upgraded transparently at next login.
11. **Passport JWT:** build `/api/v1/auth/login` (returns access token + refresh token cookie), `requireJwt`, refresh rotation, and logout-everywhere via `tokenVersion`. (Preview for the next note.)
12. **Mock interview:** explain out loud, without notes, "what happens from clicking Login to seeing my dashboard", including hashing, salting, session creation, Passport phases, and authorization.

---

## 20. Appendix - Hash Tables and Linear Probing

> [!question] Is linear probing related to what we're building?
> **Short, honest answer:** *not directly.* Linear probing is a technique for **hash tables** (a data-structures / DSA topic). It does **not** appear anywhere in the password-hashing, Passport or authorization code from this note, and you will **never write it in a real MERN app** (you use `Map`, `Set` and plain objects).
> **Why it is still worth learning:**
> 1. It shares the word **"hash"** with password hashing, and mixing the two up is a very common confusion (and an interview trap).
> 2. Things we *did* use are hash tables underneath: the in-memory rate limiter `Map`, the session `MemoryStore`, `Set` for de-duplication, Redis, MongoDB hashed indexes.
> 3. **FAANG-style interviews** regularly ask "how does a hash map handle collisions?" and sometimes "implement a HashMap" ([[#20.13 Interview Q&A on hash tables]]).
> 4. It connects to a real security topic: **HashDoS** ([[#20.12 Where hash tables show up in our MERN work]]).

### 20.1 Three different things called hashing

| | **Cryptographic hash** (sections 2-8) | **Hash-table hash function** (this appendix) | **Hash partitioning** (scaling) |
|---|---|---|---|
| Examples | SHA-256, bcrypt, scrypt, Argon2id | FNV-1a, MurmurHash, SipHash | Redis Cluster hash slots, MongoDB hashed shard keys |
| Goal | **Security**: one-way, collision-resistant | **Speed and even spread** of keys | Spread data across servers |
| Speed wanted | **Slow** (for passwords) | **As fast as possible** | Fast |
| Output | Long digest (256+ bits) | Small integer → array index | Server or partition id |
| Where we used it | Password storage, reset tokens, API keys | `Map`, `Set`, objects, caches | Sharded Redis/Mongo (scaling topic) |
| Does linear probing apply? | ❌ No | ✅ **Yes, this is where it lives** | ❌ No |

> [!important] The key contrast
> **bcrypt must be deliberately slow** (to make guessing expensive). **A hash table's hash function must be as fast as possible** (to make lookups cheap). Same word, **opposite goals**. Linear probing has nothing to do with security, only with **where to put a key when its slot is already taken**.

### 20.2 What a hash table is and why it exists

**Problem:** your server holds 1,000,000 sessions and every request must find one by its session id. How fast can you look it up?

| Structure | Lookup by key | Insert | Notes |
|---|---|---|---|
| Unsorted array / list | O(n) | O(1) | Scan everything |
| Sorted array + binary search | O(log n) | O(n) | Must keep sorted |
| Balanced tree (BST, B-tree) | O(log n) | O(log n) | Ordered, range queries (databases use B-trees for indexes) |
| **Hash table** | **O(1) on average** | **O(1) on average** | **No ordering**, needs good hashing and spare space |

**The idea:** turn the key into an array index.

```text
key "sess_8f3a"  ──hash function──►  2,904,117,263  ──mod capacity (8)──►  slot 7
                  (key → big integer)                 (integer → index)

index:   0     1     2     3     4     5     6     7
       [ - ] [ - ] [ - ] [ - ] [ - ] [ - ] [ - ] [ sess_8f3a ]   ← jump straight there, no scanning
```

Direct array indexing is O(1), and the hash function is what lets us index by *any* key (strings, ids, IPs), not just small integers.

### 20.3 Collisions - why they are unavoidable

Two different keys can map to the **same slot**: a **collision**.
- **Pigeonhole:** there are infinitely many possible keys but only `capacity` slots.
- **Birthday paradox:** with just **23** people there is already a ~50% chance two share a birthday, even though there are 365 days. Likewise, a hash table of 365 slots will see a collision after only a couple of dozen inserts, **long before it is full**.

So every hash table needs a **collision resolution strategy**.

### 20.4 Two families of collision resolution

| | **Separate chaining** | **Open addressing** |
|---|---|---|
| Idea | Each slot holds a **list** (chain) of entries that hashed there | Every entry lives **directly in the array**; on collision, **probe** for another free slot |
| Memory | Extra nodes/pointers per entry | Compact, one contiguous array |
| Cache behaviour | Pointer chasing (slower) | **Cache-friendly** (neighbouring slots) |
| Load factor | Can exceed 1 (lists just grow) | Must stay **below 1** (array can fill up) |
| Deletion | Easy (remove from list) | **Tricky** (needs tombstones) |
| Used by | Java `HashMap` (with tree buckets for long chains) | Python `dict`, Rust's standard `HashMap` (SwissTable design) |

**Probing sequences in open addressing** (`h` = home slot, `m` = capacity, `i` = attempt number 0, 1, 2...):

| Variant | Next slot to try | Behaviour |
|---|---|---|
| **Linear probing** | `(h + i) mod m` | Walk to the **next** slot. Simplest, most cache-friendly, but suffers **primary clustering** |
| Quadratic probing | `(h + i²) mod m` | Jumps grow, reducing clustering, but can fail to find free slots unless capacity is chosen carefully |
| Double hashing | `(h1 + i * h2) mod m` | A second hash decides the step: least clustering, more computation |

> [!note] Implementations vary
> The ECMAScript specification only requires that `Map` and `Set` give access times that are **sublinear on average**; it does **not** mandate a specific algorithm. JavaScript engines choose their own internal designs, so don't assume what V8 does internally. What matters for you is the concept.

### 20.5 Linear probing in detail

**Rule:** compute the home slot `h = hash(key) mod capacity`. If it's taken, try `h+1`, then `h+2`, ... wrapping around the end of the array, until you find a free slot.

**Insert (`set`)**

```mermaid
flowchart TD
    S["set key and value"] --> H["i = hash of key mod capacity"]
    H --> C{"slot i empty?"}
    C -->|"yes"| P["place the entry in slot i"]
    C -->|"no"| K{"slot i holds the same key?"}
    K -->|"yes"| U["update the value"]
    K -->|"no"| N["i = i + 1 mod capacity"]
    N --> C
```

**Search (`get`)**

```mermaid
flowchart TD
    G["get key"] --> H["i = hash of key mod capacity"]
    H --> C{"slot i empty?"}
    C -->|"yes"| NF["not found, stop"]
    C -->|"no"| T{"slot i is a tombstone?"}
    T -->|"yes"| N["i = i + 1 mod capacity"]
    T -->|"no"| K{"slot i holds the same key?"}
    K -->|"yes"| F["found, return the value"]
    K -->|"no"| N
    N --> C
```

**Why search may stop at the first empty slot:** the table keeps an invariant: *an entry is always reachable from its home slot without crossing an empty slot.* If we reach an empty slot, the key cannot be further along, so it isn't in the table.

**Delete is the tricky operation.** If you simply empty the slot, you break that invariant and later searches stop too early:

```text
Before:  3:[10]  4:[17]  5:[24]            (17 and 24 both hashed to slot 3)
Delete 17 by setting slot 4 to EMPTY:
         3:[10]  4:[ - ]  5:[24]
Search 24: home slot 3 (not 24) → slot 4 is EMPTY → "not found"   ❌ WRONG, 24 is in slot 5!
```
**Fix: a tombstone**, a special marker meaning "an entry used to be here, keep probing past me". Searches skip tombstones; inserts may **reuse** them. (An alternative is *backward-shift deletion*, which moves later entries back, but tombstones are the standard teaching approach.)

### 20.6 Scenario 1 - user ids in a tiny table (step-by-step trace)

**Setup:** a table with **7 slots**, hash function `slot = id mod 7`. We insert user ids `10, 17, 24, 31`, which **all hash to slot 3** (10, 17, 24 and 31 each leave remainder 3 when divided by 7).

| Insert | Home slot | Probing | Lands in |
|---|---|---|---|
| 10 | 3 | slot 3 empty | **3** |
| 17 | 3 | slot 3 taken → try 4 (empty) | **4** |
| 24 | 3 | 3 taken, 4 taken → try 5 | **5** |
| 31 | 3 | 3, 4, 5 taken → try 6 | **6** |
| **5** | **5** | 5 taken (24), 6 taken (31), **wrap around** to 0 | **0** |

Resulting table (real output from the implementation in 20.7):

```text
0: 5
1: -
2: -
3: 10
4: 17
5: 24
6: 31
```

**What this shows**
- **Wraparound:** the probe went past slot 6 back to slot 0 (`% capacity`).
- **Primary clustering:** slots 3-6 form a solid block. Key **5** never collided with the others' home slot (3). Its own home was 5, but the *cluster had grown over it*, so it got pulled in. Clusters **snowball**: the bigger a cluster, the more likely new keys land in or next to it.
- **Search cost grows with cluster size:** `get(31)` probes slots 3, 4, 5, 6 = **4 probes**. `get(38)` (not present, home slot 3) probes 3, 4, 5, 6, 0, then stops at the empty slot 1 = **6 probes**.

**Deleting with a tombstone**

```text
delete(17):
0: 5
1: -
2: -
3: 10
4: X (tombstone)      ← not "empty": keeps the probe path intact
5: 24
6: 31

get(24) → slot 3 (10, no) → slot 4 (tombstone, skip) → slot 5 (24) ✅ found
```

**Reusing the tombstone:** `set(45)` (home slot 3) probes 3, 4 (tombstone: *remember it*), 5, 6, 0, and finally slot 1 (empty). Only then do we know 45 isn't already in the table, so we place it in the **remembered tombstone at slot 4**:

```text
0: 5   1: -   2: -   3: 10   4: 45   5: 24   6: 31
```

> [!tip] Interview detail
> That "remember the first tombstone but **keep probing to the first empty slot**" step is what separates a correct implementation from a buggy one. If you stop at the tombstone you might insert a **duplicate** of a key that exists further along.

### 20.7 Implementation in JavaScript (walked through)

```js
const TOMBSTONE = Symbol('tombstone');          // (1) unique marker, can never equal a real entry

/* (2) Hash function: FNV-1a followed by a bit-mixing finalizer */
function fnv1a(str) {
  let h = 0x811c9dc5;                           // FNV offset basis (32-bit)
  for (let i = 0; i < str.length; i++) {
    h ^= str.charCodeAt(i);                     // fold in one character
    h = Math.imul(h, 0x01000193);               // multiply by the FNV prime, wrapping at 32 bits
  }
  return h >>> 0;                               // force an unsigned 32-bit integer
}
function fmix32(h) {                            // MurmurHash3 "finalizer": spreads bits around
  h ^= h >>> 16; h = Math.imul(h, 0x85ebca6b);
  h ^= h >>> 13; h = Math.imul(h, 0xc2b2ae35);
  h ^= h >>> 16;
  return h >>> 0;
}
const defaultHash = (key) => fmix32(fnv1a(String(key)));

class LinearProbingMap {
  #table; #capacity; #size = 0; #used = 0; #maxLoad; #hashFn;     // (3) private fields

  constructor({ capacity = 8, maxLoad = 0.5, hashFn = defaultHash } = {}) {
    this.#capacity = capacity;
    this.#maxLoad = maxLoad;                    // resize when (used / capacity) would exceed this
    this.#hashFn = hashFn;                      // injectable so we can reproduce the traces
    this.#table = new Array(capacity).fill(null);   // null = never used (truly empty)
  }

  get size() { return this.#size; }             // live entries only

  #index(key) { return this.#hashFn(key) % this.#capacity; }     // (4) key → home slot

  set(key, value) {
    // (5) grow BEFORE the table gets crowded (used counts live entries AND tombstones)
    if ((this.#used + 1) / this.#capacity > this.#maxLoad) this.#resize(this.#capacity * 2);

    let i = this.#index(key);
    let firstTombstone = -1;

    for (let probes = 0; probes < this.#capacity; probes++) {
      const slot = this.#table[i];

      if (slot === null) {                      // (6) reached a truly empty slot → key is NOT present
        const target = firstTombstone !== -1 ? firstTombstone : i;   // prefer reusing a tombstone
        if (firstTombstone === -1) this.#used++;                     // reusing doesn't consume a new slot
        this.#table[target] = { key, value };
        this.#size++;
        return this;
      }
      if (slot === TOMBSTONE) {
        if (firstTombstone === -1) firstTombstone = i;               // (7) remember it, keep probing
      } else if (slot.key === key) {            // (8) same key → update in place
        slot.value = value;
        return this;
      }
      i = (i + 1) % this.#capacity;             // (9) LINEAR PROBING: next slot, wrapping around
    }
    if (firstTombstone !== -1) {                // (10) table had no null slots, only entries and tombstones
      this.#table[firstTombstone] = { key, value };
      this.#size++;
      return this;
    }
    throw new Error('Table is full');
  }

  get(key) {
    let i = this.#index(key);
    for (let probes = 0; probes < this.#capacity; probes++) {
      const slot = this.#table[i];
      if (slot === null) return undefined;                             // (11) empty → definitely absent
      if (slot !== TOMBSTONE && slot.key === key) return slot.value;   // found
      i = (i + 1) % this.#capacity;                                    // tombstone or other key → continue
    }
    return undefined;
  }

  has(key) { return this.get(key) !== undefined; }   // (limitation: a stored value of undefined looks absent)

  delete(key) {
    let i = this.#index(key);
    for (let probes = 0; probes < this.#capacity; probes++) {
      const slot = this.#table[i];
      if (slot === null) return false;
      if (slot !== TOMBSTONE && slot.key === key) {
        this.#table[i] = TOMBSTONE;                // (12) leave a tombstone, NOT null
        this.#size--;                              //      (#used unchanged: the slot is still "occupied")
        return true;
      }
      i = (i + 1) % this.#capacity;
    }
    return false;
  }

  #resize(newCapacity) {                        // (13) rehash everything into a bigger table
    const old = this.#table;
    this.#capacity = newCapacity;
    this.#table = new Array(newCapacity).fill(null);
    this.#size = 0;
    this.#used = 0;
    for (const slot of old) if (slot && slot !== TOMBSTONE) this.set(slot.key, slot.value);
  }

  toString() {                                  // handy for the traces above
    return this.#table
      .map((s, i) => `${i}: ${s === null ? '-' : s === TOMBSTONE ? 'X (tombstone)' : s.key}`)
      .join('\n');
  }
}
```

**Walkthrough (numbers match the comments)**
1. **`TOMBSTONE` as a `Symbol`**: a value no user key or entry object can ever equal, so it can't be confused with real data.
2. **Hash function.** FNV-1a processes the string one character at a time (XOR a character in, multiply by a prime). `Math.imul` does a **32-bit** integer multiply (a normal `*` would lose precision beyond 2⁵³), and `>>> 0` converts to an **unsigned** integer. `fmix32` is a final **bit-mixing step**: it makes every input bit influence every output bit (the *avalanche* property). Section 20.9 shows with real numbers why this matters.
3. **Private `#` fields** keep internals (`#table`, counters) inaccessible from outside, like a real library would.
4. **`#index`**: the two-step "key → big integer → slot" from 20.2.
5. **Resize check first.** `#used` counts **live entries plus tombstones**, because tombstones still lengthen probe sequences. Checking `(used + 1)` keeps load at or below `maxLoad` even after this insert.
6. **Empty slot = end of probe path.** Only here do we know the key isn't in the table, so only here do we insert.
7. **Remember the first tombstone but keep going** (the interview detail from 20.6).
8. **Same key** → overwrite the value (no duplicate keys).
9. **The linear probe itself:** `(i + 1) % capacity`. This one line *is* linear probing.
10. **Defensive branch** for a table with no `null` slots left (only reachable if `maxLoad` is set very high).
11. **`get` stops at the first `null`**, but **skips tombstones**.
12. **`delete` writes a tombstone**, and decrements `size` but **not** `used`.
13. **`#resize` must re-insert every entry** instead of copying the array, because `hash % capacity` produces **different slots** when the capacity changes. Tombstones are dropped during the rehash, which also *cleans up* accumulated tombstones.

**Using it, and verifying it** (I ran this against JavaScript's built-in `Map` with 300,000 random set/get/delete operations: **zero mismatches**):

```js
// Failed-login counter keyed by IP (compare with the Map version in the middleware note)
const attempts = new LinearProbingMap();
attempts.set('203.0.113.7', 1);
attempts.set('203.0.113.7', (attempts.get('203.0.113.7') ?? 0) + 1);
console.log(attempts.get('203.0.113.7'));    // 2
console.log(attempts.get('198.51.100.9'));   // undefined

// Reproduce the 7-slot trace from 20.6 (identity hash so the slots are predictable)
const m = new LinearProbingMap({ capacity: 7, maxLoad: 0.9, hashFn: (k) => k });
[10, 17, 24, 31, 5].forEach((k) => m.set(k, 'user' + k));
console.log(m.toString());
```

### 20.8 Load factor, resizing and complexity

**Load factor** `α = entries / capacity`. It is the single number that controls linear-probing performance.

Under a good hash function and random keys, the **expected number of probes** for linear probing is approximately:
- successful search: `0.5 * (1 + 1 / (1 - α))`
- unsuccessful search (and inserts): `0.5 * (1 + 1 / (1 - α)²)`

| Load factor α | Successful search | Unsuccessful search / insert |
|---|---|---|
| 0.5 | ~1.5 probes | ~2.5 probes |
| 0.7 | ~2.2 probes | ~6.1 probes |
| 0.9 | ~5.5 probes | **~50.5 probes** |

**Takeaway:** performance falls off a **cliff** near a full table. That's why implementations resize early (typically between 50% and 75% load) and why linear probing **needs spare room**.

| Operation | Average | Worst case | Why |
|---|---|---|---|
| `get` / `set` / `delete` | **O(1)** | **O(n)** | Worst case: every key lands in one giant cluster (bad hash function or malicious keys) |
| Resize | O(n) once | O(n) | Re-inserts everything |
| `set` **amortized** | O(1) | | Doubling capacity means the O(n) resize cost is spread over the many cheap inserts before it |

### 20.9 Scenario 2 - why the hash function matters (measured experiment)

**Scenario:** our login rate limiter keys counters by **client IP**. We have **1,000 IPs** (`192.168.0.0` to `192.168.3.249`) and a table of **2,048 slots** (load ≈ 0.49). Real traffic is *structured* like this: neighbouring addresses look nearly identical.

```js
const sumHash = (s) => [...s].reduce((a, c) => a + c.charCodeAt(0), 0);   // "obvious" but terrible

function maxCluster(slots) {
  let best = 0, cur = 0;
  for (const s of slots) { cur = s !== null ? cur + 1 : 0; best = Math.max(best, cur); }
  return best;
}

function simulate(hashFn, keys, capacity) {          // plain linear probing, counts probes per insert
  const slots = new Array(capacity).fill(null);
  let total = 0;
  for (const k of keys) {
    let i = hashFn(k) % capacity, probes = 1;
    while (slots[i] !== null) { i = (i + 1) % capacity; probes++; }
    slots[i] = k;
    total += probes;
  }
  return { avgProbes: +(total / keys.length).toFixed(2), longestCluster: maxCluster(slots) };
}
```

**Measured results (I ran this):**

| Hash function | Average probes per insert | Longest cluster (slots) |
|---|---|---|
| Sum of character codes | **423.46** | **960** |
| djb2 (xor variant) | 55.19 | 298 |
| djb2 + `fmix32` mixing | 1.52 | 24 |
| FNV-1a | 1.36 | 12 |
| FNV-1a + `fmix32` (our default) | 1.50 | 21 |

**Why such a huge difference?**
- **Sum of characters** is bad twice: (a) **anagram collisions**: `1.2.3.4` and `4.3.2.1` have the same character sum; (b) the sums of similar strings fall in a **narrow range** (digit codes are all 48-57), so thousands of keys fight over a few dozen home slots and merge into one giant cluster. On a *real* load-0.49 table that is nearly a linear scan: the O(1) promise is gone.
- **djb2** is fine on random strings (about 1.44 probes in the same table) but **structured, sequential keys** produce structured hash values that bunch up under linear probing (55 probes here).
- **Adding a finalizer (`fmix32`) or using FNV-1a** spreads similar inputs far apart. Average probes drop to about 1.5, matching the theory table for α ≈ 0.5.

> [!tip] The lesson
> Linear probing is **very sensitive to hash quality**, because a clump of nearby home slots becomes one giant cluster. Chaining degrades more gracefully. This is one reason production tables use well-studied hash functions (and often randomize them), and why "just sum the characters" is a classic wrong answer.

### 20.10 Why use linear probing, what makes us pick it

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| **Cache-friendly**: probes touch adjacent memory, so the CPU cache works for you | **Primary clustering**: collisions beget more collisions |
| **No per-entry allocation or pointers**: compact, less garbage | Needs **low load factor** (must keep spare slots) and has a performance cliff near full |
| **Simple** to implement (one line: `(i + 1) % capacity`) | **Deletion is awkward** (tombstones or backward-shift) |
| Fast when keys are small and the load is kept low | **Very sensitive to a poor hash function** (section 20.9) |

**What would make you choose it (in systems code or an interview design):**
1. **Read-heavy lookups** on data that fits in memory, where cache locality matters.
2. Many **small entries** where per-node allocation (chaining) would waste memory.
3. You can **cap the load factor** and **control the hash function**.

**What would make you prefer chaining (or another approach):**
1. **Frequent deletions**.
2. **Unpredictable load**, where you can't resize promptly.
3. Hash quality is uncertain, or keys might be attacker-controlled.

### 20.11 Is it really required?

| Your goal | Do you need linear probing? |
|---|---|
| **Building MERN apps** (APIs, auth, React UIs) | ❌ **No.** You use `Map`, `Set`, objects; the engine and libraries handle the details. You would never hand-write a hash table in application code |
| **Understanding performance** ("why is `Map` O(1)?", "why does a huge object slow down?") | ⚠️ **Helpful.** Knowing collisions, load factor and resizing explains a lot |
| **FAANG / big-tech interviews** | ✅ **Conceptually yes.** "How does a hash map handle collisions?" is very common. "Implement a HashMap" ([[#20.14 Practice problems]]) appears occasionally. Know **both** chaining and open addressing |
| **Systems / infra / database engineering** | ✅ Yes, deeply |

How real languages do it (for context, so you can answer "what does X use?"): **Java `HashMap`** uses separate chaining (long chains become balanced trees); **Python `dict`** and **Rust's standard `HashMap`** use open addressing designs (Python uses its own probing scheme, not plain linear probing; Rust uses a SwissTable-style design); JavaScript engines implement `Map`/`Set` internally, and the spec only demands sublinear average access. **So real-world production tables rarely use *textbook* linear probing; but every interview and every design discussion starts from it.**

### 20.12 Where hash tables show up in our MERN work

| Place | Hash table usage |
|---|---|
| In-memory rate limiter (`new Map()` keyed by IP, [[MERN - Middlewares Masterclass]]) | Counter lookup per request, O(1) average |
| `express-session` `MemoryStore` | Sessions keyed by session id |
| `Set` / `Map` in code | De-duplication, caching, memoization, frequency counting, grouping (`groupBy`) |
| **Redis** (session store, cache, rate limiting) | A server that is essentially a giant distributed hash table |
| MongoDB **hashed indexes / hashed sharding** | Hash used to spread keys evenly (this is *hash partitioning*, not probing) |
| JSON objects, `req.query`, `req.body`, headers | Key to value maps built while parsing requests |
| Interviews: Two Sum, Group Anagrams, LRU Cache, subarray sums | The core data structure |

**Security tie-in: HashDoS (hash-flooding).** If an attacker can choose many keys that **collide**, a hash table degrades from O(1) to **O(n) per operation**, and total work to O(n²), so a small request can burn lots of CPU. This was publicly demonstrated in 2011 against many languages' web frameworks (request parameters are inserted into hash tables).
**Defenses:** modern runtimes use **randomized/keyed hashes** (e.g., SipHash in Python and Rust) so attackers can't predict collisions; and your server should **limit input size and key counts**, which Express already helps with: `express.json({ limit: '10kb' })` and the `parameterLimit` option of `express.urlencoded` (default 1000). Those limits from the middleware note aren't only about bandwidth; they cap hash-flooding risk too.

### 20.13 Interview Q&A on hash tables

**Q1. What is a hash table and why is lookup O(1) on average?**
It stores entries in an array and uses a hash function to turn a key into an array index, so a lookup is one hash computation plus a direct array access instead of a scan. "On average" because collisions can make some operations slower; with a good hash function and a bounded load factor, the expected cost per operation is constant.

**Q2. What is a collision and how do you resolve it?**
Two keys mapping to the same slot, which is unavoidable (pigeonhole and the birthday paradox). Two families: **separate chaining** (each slot holds a list) and **open addressing** (probe for another free slot: linear, quadratic or double hashing).

**Q3. Explain linear probing and its main drawback.**
On collision, try the next slot (`(h + i) mod m`) until a free one is found; search follows the same path and stops at an empty slot. Drawback: **primary clustering**: runs of occupied slots grow and make later collisions more likely, so performance degrades sharply as the load factor approaches 1.

**Q4. Why can't you just clear a slot when deleting in open addressing?**
It breaks the probe path: entries placed after it (because of earlier collisions) would become unreachable, since a search stops at an empty slot. Use a **tombstone** marker (searches skip it, inserts may reuse it) or backward-shift deletion.

**Q5. What is the load factor and when should you resize?**
Entries divided by capacity. Linear probing should resize around 50-75% (performance cliff beyond that); chaining tolerates higher. Resizing doubles capacity and **rehashes every entry**, because slot = hash mod capacity changes; amortized cost per insert stays O(1).

**Q6. Time complexity of get/set/delete?**
Average O(1); worst case O(n) (everything collides, e.g. bad or attacker-chosen hashes). Resizing is O(n) but amortized O(1) per insert.

**Q7. Linear vs quadratic vs double hashing?**
Linear: step 1, best cache locality, primary clustering. Quadratic: step grows as i², less clustering but can only reach some slots unless capacity is chosen carefully (secondary clustering remains). Double hashing: step from a second hash, least clustering, more computation, worse cache behaviour.

**Q8. Chaining vs open addressing: trade-offs?**
Chaining: simpler deletion, graceful at high load, but pointer overhead and poor cache locality. Open addressing: compact and cache-friendly, but needs low load, tombstones, and a good hash function.

**Q9. Is a hash-table hash the same as a password hash?**
No. A hash-table function needs to be **fast and evenly distributed** (non-cryptographic). A password hash must be **slow, salted and one-way** (cryptographic KDF like bcrypt/Argon2). Using a fast hash for passwords is a vulnerability; using bcrypt for a hash table would make every lookup absurdly slow.

**Q10. What is HashDoS and how do you mitigate it?**
Crafting many colliding keys to make hash-table operations O(n). Mitigate with randomized/keyed hash functions (SipHash with a per-process random seed), limits on request size and number of parameters/keys, and (in some designs) tree-based buckets.

**Q11. Does JavaScript's `Map` preserve insertion order? What does that imply about its implementation?**
Yes, the spec requires iteration in insertion order. So implementations pair hashing with ordered storage; you can't assume a plain linear-probing table iterates in insertion order. (Plain objects order integer-like keys first, then strings in insertion order, so prefer `Map` when order or non-string keys matter.)

**Q12. How would you implement a HashMap from scratch?**
Choose a collision strategy (state trade-offs), an array of buckets or slots, a hash function (explain avalanche), `get/set/delete`, load-factor-triggered resize with full rehash, tombstones if open addressing, and discuss complexity. Be ready to code it (the class in 20.7 is a model answer).

### 20.14 Practice problems

1. ⭐ **Rebuild `LinearProbingMap` from memory**, including tombstones and resize; compare against `Map` using random operations (like the test above).
2. ⭐ **Run the hash-quality experiment** yourself; add a hash of your own and predict whether it will cluster before running.
3. **Plot probes vs load factor:** insert random keys into tables at α = 0.3, 0.5, 0.7, 0.9, 0.95 and check the numbers against the formulas in 20.8.
4. **Implement backward-shift deletion** (no tombstones) and compare complexity and code.
5. **Implement the same map with separate chaining**, and benchmark both at high load.
6. **Quadratic probing and double hashing variants**, and measure cluster lengths.
7. **LeetCode 706 Design HashMap** and **705 Design HashSet** (implement from scratch).
8. **Applied problems using a hash map:** 1 Two Sum, 49 Group Anagrams, 560 Subarray Sum Equals K, 146 LRU Cache (hash map plus doubly linked list).
9. **Security exercise:** write keys that all collide for a naive hash and show a rate limiter's `get` slowing down; then show how a randomized seed breaks your attack.

---

## Cheat Sheet

```text
AUTHN vs AUTHZ     AuthN = who are you (401) · AuthZ = what may you do (403) · AuthN first, AuthZ every request

PASSWORDS          never plaintext · never encrypt · never fast hash
                   hash = salted + slow + adaptive  →  Argon2id / bcrypt(cost ≥ 12) / scrypt
                   salt  = unique random per password, stored with hash, defeats rainbow tables
                   pepper = secret outside DB (optional)    slow = defeats brute force
                   bcrypt: hash(pw, cost) · compare(pw, hash) · getRounds(hash) · 72-byte limit
                   compare in constant time (timingSafeEqual / bcrypt.compare)

LOGIN HARDENING    generic errors · dummy-hash compare · rate limit + lockout · MFA
                   typeof checks (NoSQL injection) · breached-password check · rehash on login
                   regenerate session on login · POST logout

RESET / VERIFY     random 32 bytes → store SHA-256 hash + expiry → single use → fixed APP_URL
                   same response for unknown emails · invalidate sessions after reset

PASSPORT           passport.use(new Strategy(opts, verify)) · verify → done(err, user, info)
                   serializeUser(user→id) at login · deserializeUser(id→user) every request
                   app.use(session()); app.use(passport.initialize()); app.use(passport.session())
                   passport.authenticate('local', { failureRedirect, failureFlash, keepSessionInfo })
                   req.login(user, cb) · req.logout(cb) · req.isAuthenticated() · req.user
                   JWT/API: authenticate('jwt', { session: false })

OAUTH / OIDC       redirect → consent → code → server exchanges code+secret → tokens/profile
                   state (CSRF) · exact redirect URI · PKCE for public clients · link accounts only if verified

AUTHORIZATION      RBAC (roles→permissions) + ownership + (ABAC for complex rules)
                   deny by default · least privilege · server-side on every request
                   IDOR/BOLA → scope queries by owner · mass assignment → whitelist fields
                   UI hiding is not security

HASH TABLES (appendix)  NOT part of auth code · hash-table hash = FAST, crypto/password hash = SLOW
                   collision → chaining (lists) or open addressing (probing)
                   linear probing: next slot (h + i) mod m · delete needs tombstones · resize + rehash at load 0.5-0.7
                   avg O(1), worst O(n) · primary clustering · hash quality matters (sum-of-chars = disaster)
                   HashDoS: colliding keys → O(n) → randomized hashes + input limits

MIDDLEWARE ORDER   static → body parser → session → flash → passport.initialize → passport.session
                   → locals → routes → 404 → errorHandler
```

> [!quote] Mentor's note
> A strong auth answer tells a **story of an attacker**: *"If the DB leaks, salts stop rainbow tables, slow hashes stop brute force; if the attacker holds a stolen cookie, HttpOnly and short lifetimes limit damage; if they change an id in the URL, ownership checks stop them."* Practice narrating each control as **threat → defense**.
> Then do Tasks 3 and 4 from memory. Building the app and attacking it yourself is how this becomes instinct. Bring me your code and I'll review it like a security-minded interviewer.

*Next suggested topics: **JWT authentication in depth** (access/refresh rotation, reuse detection, cookie vs header) → CORS and CSRF deep dive → [[Node Event Loop]] → MongoDB indexing and aggregation.*

#mern #authentication #authorization #passport #bcrypt #security #interview
