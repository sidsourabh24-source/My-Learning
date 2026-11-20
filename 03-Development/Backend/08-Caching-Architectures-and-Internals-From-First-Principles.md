# ⚡ Backend Engineering Day 8 — Caching Architectures & Internals from First Principles

> **Lecture Reference**: [13. Caching, the secret behind it all](https://youtu.be/estH64OkwxU)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles*  
> **Duration**: ~1h 04m | **Core Focus**: Demystifying caching from hardware to distributed application layers. Latency arithmetic, Cache-Aside vs Write-Through, Invalidation race conditions, Thundering Herd, Avalanche, Penetration, and HTTP Cache-Control.

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │             THE DISTRIBUTED CACHING ENGINE              │
                   ├────────────────────────────┬────────────────────────────┤
                   │  PART 1: THE CACHING CORE  │  PART 2: PRODUCTION HAZARDS│
                   │  • Latency Numbers (Dean)  │  • Delete, Do Not Update!  │
                   │  • Hit Ratio Arithmetic    │  • The Ordering Problem    │
                   │  • 6-Tier Cache Hierarchy  │  • Thundering Herd/Stampede│
                   │  • What NEVER to Cache     │  • Avalanche & Jitter      │
                   │  • Cache-Aside vs Write-Thru│ • Penetration & Null Cache│
                   │  • Write-Behind & Stale-WR │  • Eviction (LRU vs LFU)   │
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Takeaway |
|---|---------|---------------|
| 1 | **The Core Problem: The Query That Runs 1M Times** | Why disk and networks are slow. Jeff Dean’s latency numbers every engineer must memorize. |
| 2 | **The Arithmetic of Hit Ratio** | Why a 95% hit ratio can still destroy your database at high throughput. |
| 3 | **The End-to-End Caching Hierarchy** | Hardware (L1/L2/L3), OS Page Cache, DNS, CDN/Edge, App Cache (Redis), and DB Buffer. |
| 4 | **What Must NEVER Be Cached** | High-churn data, volatile financial balances, single-use tokens, and zero-reuse reads. |
| 5 | **Caching Strategies (The 5 Patterns)** | Cache-Aside (Lazy), Read-Through, Write-Through, Write-Behind (Async), and Refresh-Ahead. |
| 6 | **Invalidation: The Hard Problem** | Why TTL is the honest answer. **Golden Rule: Delete, Do Not Update!** The Ordering race. |
| 7 | **Cache Key Design & Multi-Tenant Hazards** | Namespace design (`service:tenant:entity:id`) and preventing cross-user data leaks. |
| 8 | **The 4 Production Cache Catastrophes** | Cache Stampede (Thundering Herd), Avalanche, Penetration, and Hot-Key saturation. |
| 9 | **Eviction Algorithms (When Memory Fills)** | LRU (Time-based), LFU (Frequency-based), FIFO, and Random drop policies. |
| 10| **HTTP Caching Directives (Browser & CDN)** | `no-cache` vs `no-store`, `max-age` vs `s-maxage`, `ETag` (304 Not Modified), and SWR. |
| 11| **Master Cheatsheet & System Design Matrix** | Quick-reference rules of thumb and interview decision tree. |

---

## 1️⃣ The Core Problem: The Query That Runs a Million Times

> 💡 **First Principle**: *Caching is trading memory space for compute time and network bandwidth.* It stores a subset of primary data in ultra-fast storage (RAM) based on access probability.

### ⏱️ Latency Numbers Every Backend Engineer Must Memorize:

```
┌──────────────────────────────────────┬──────────────────────┬──────────────────────────────┐
│ Operation                            │ Real Latency         │ Human Scale (Normalized)     │
├──────────────────────────────────────┼──────────────────────┼──────────────────────────────┤
│ **CPU L1 Cache Reference**           │ `0.5 ns`             │ 1 heartbeat (0.5 sec)        │
│ **CPU L2/L3 Cache Reference**        │ `7 - 14 ns`          │ 14 seconds                   │
│ **Main Memory (RAM) Access**         │ `100 ns`             │ 1.5 minutes                  │
│ **Read 1MB sequentially from SSD**   │ `50,000 ns (50 µs)`  │ 9 hours                      │
│ **Postgres Query (Indexed on Disk)** │ `5,000,000 ns (5 ms)`│ 1.5 months                   │
│ **Cross-Country Network Packet**     │ `100,000,000 ns (100ms)` 2.5 years                  │
└──────────────────────────────────────┴──────────────────────┴──────────────────────────────┘
```
- Reading from Redis RAM is **10,000x to 50,000x faster** than spinning disk or complex SQL joins!

---

## 2️⃣ The Arithmetic of Hit Ratio: The Deceptive 95%

Engineers often brag: *"Our cache hit ratio is 95%, our database is totally safe!"*  
Let's look at the mathematical reality:

$$\text{Cache Hit Ratio} = \frac{\text{Hits}}{\text{Hits} + \text{Misses}}$$

```
                      HIT RATIO ARITHMETIC AT HIGH SCALE:

  Traffic Volume: 100,000 Requests/sec to your Backend
  
  • At 90% Hit Ratio: 10% miss = 10,000 Queries/sec hitting your PostgreSQL Database! 💥
  • At 95% Hit Ratio:  5% miss =  5,000 Queries/sec hitting your PostgreSQL Database! ⚠️
  • At 99% Hit Ratio:  1% miss =  1,000 Queries/sec hitting your PostgreSQL Database! ✅
```

> ⚠️ **Key Takeaway**: At scale, a 4% drop in hit ratio (from 99% to 95%) represents a **500% increase in database traffic**!

---

## 3️⃣ The End-to-End Caching Hierarchy

Caching exists at every single layer of the computing stack:

```
  [ Client Browser ]    ──► 1. Browser HTTP Cache (`Cache-Control`, Memory/Disk)
         │
         ▼
  [ Network / DNS ]     ──► 2. DNS Cache (Local Resolver, ISP, Cloudflare)
         │
         ▼
  [ Edge / CDN ]        ──► 3. CDN PoP Edge (Static assets, full HTML pages, Cloudflare/CloudFront)
         │
         ▼
  [ Reverse Proxy ]     ──► 4. Nginx / Varnish (Micro-caching API payloads)
         │
         ▼
  [ Application Node ]  ──► 5. Process Memory (L1 LRU in Node/Go heap) + Redis (L2 Distributed Shared)
         │
         ▼
  [ Database Engine ]   ──► 6. DB Buffer Pool & OS Page Cache (Dirty pages in RAM before disk)
```

---

## 4️⃣ What Must NEVER Be Cached

Caching the wrong data causes financial disasters, security breaches, and bugs that take weeks to isolate:

```
┌──────────────────────────────────────┬──────────────────────────────────────────────────────┐
│ What NEVER To Cache                  │ First-Principles Reason                              │
├──────────────────────────────────────┼──────────────────────────────────────────────────────┤
│ **1. Financial / Wallet Balances**   │ Double-spending risk. Balances must read from the    │
│                                      │ single source of truth under strict transactions.    │
├──────────────────────────────────────┼──────────────────────────────────────────────────────┤
│ **2. One-Time Passwords (OTPs)**     │ Single-use credentials. Caching them creates replay  │
│                                      │ attack surfaces and security holes.                  │
├──────────────────────────────────────┼──────────────────────────────────────────────────────┤
│ **3. Rapidly Churning Low-Read Data**│ Data that updates 50 times/sec but is read once an   │
│                                      │ hour. You burn CPU & RAM caching useless writes!     │
├──────────────────────────────────────┼──────────────────────────────────────────────────────┤
│ **4. Sensitive PII / Passwords**     │ Unencrypted memory dumps or Redis leaks expose data. │
└──────────────────────────────────────┴──────────────────────────────────────────────────────┘
```

---

## 5️⃣ Caching Strategies: The 5 Fundamental Patterns

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 THE 5 CACHING STRATEGIES                                    │
├──────────────────┬─────────────────────────────┬────────────────────────┬───────────────────┤
│ Pattern          │ Read Path                   │ Write Path             │ Best Used For     │
├──────────────────┼─────────────────────────────┼────────────────────────┼───────────────────┤
│ **Cache-Aside**  │ Check Cache ➔ Miss ➔ Read DB│ App writes DB, then    │ **Default Choice**│
│ *(Lazy Loading)* │ ➔ Populate Cache            │ *invalidates* Cache    │ General REST APIs │
├──────────────────┼─────────────────────────────┼────────────────────────┼───────────────────┤
│ **Read-Through** │ App queries Cache only;     │ Same as Cache-Aside    │ Clean abstraction │
│                  │ Cache library fetches DB    │                        │ libraries         │
├──────────────────┼─────────────────────────────┼────────────────────────┼───────────────────┤
│ **Write-Through**│ Read from Cache             │ App writes Cache, Cache│ Critical data that│
│                  │                             │ synchronously writes DB│ can't tolerate lag│
├──────────────────┼─────────────────────────────┼────────────────────────┼───────────────────┤
│ **Write-Behind** │ Read from Cache             │ App writes Cache; Async│ Ultra-high write  │
│ *(Write-Back)*   │                             │ worker flushes to DB   │ loads (Gaming/IoT)│
├──────────────────┼─────────────────────────────┼────────────────────────┼───────────────────┤
│ **Refresh-Ahead**│ Background job re-warms key │ Normal writes          │ Predictable hot   │
│                  │ *before* TTL expires        │                        │ keys (Trending)   │
└──────────────────┴─────────────────────────────┴────────────────────────┴───────────────────┘
```

```
                          CACHE-ASIDE (LAZY LOADING) WORKFLOW:

  [ Client ] ──1. GET /users/42──► [ Backend Server ] ──2. GET user:42──► [ Redis Cache ]
                                           │                                     │
                                    (Cache Miss!)                         (Returns NULL)
                                           │
                                           ├──3. SELECT * FROM users WHERE id=42──► [ PostgreSQL ]
                                           │◄──4. Returns User Row Data────────────┘
                                           │
                                           ├──5. SETEX user:42 3600 <Data>────────► [ Redis Cache ]
                                           │
                                           └──6. Returns 200 OK to Client ✅
```

---

## 6️⃣ Invalidation: The Hard Problem

> 🗣️ *"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

### 🛑 Golden Rule: DELETE, DO NOT UPDATE!
Jab database me koi record update ho, toh cache me naya value kabhi `SET` mat karo! **Hamesha cache key ko `DEL` karo.**

```
                      WHY "UPDATE CACHE" CRASHES (THE ORDERING BUG):

  Time ──►  Tx 1 (Sourabh updates name to "Sourabh S")     Tx 2 (Admin updates name to "Sourabh Sharma")
  
  T1:       Tx 1 writes DB: "Sourabh S"
  T2:                                                  Tx 2 writes DB: "Sourabh Sharma"
  T3:                                                  Tx 2 writes Cache: "Sourabh Sharma"
  T4:       Tx 1 writes Cache: "Sourabh S"  (Delayed network packet arrives out-of-order!)
  
  💥 CATASTROPHE:
  Database has: "Sourabh Sharma" (Correct)
  Cache has:    "Sourabh S"      (PERMANENTLY CORRUPTED STALE DATA!)
  
  ✅ FIRST-PRINCIPLES FIX: Just DEL the key!
  Next read will fetch truth from the database cleanly via Cache-Aside.
```

---

## 7️⃣ Cache Key Design: The Day You Leak Another User's Data

Never use lazy keys like `userData` or `profile`.

### 🧱 Production Key Namespacing Schema:
$$\text{service} : \text{tenant\_id} : \text{entity} : \text{identifier}$$

```
  ✅ GOOD KEYS:
  shop:tenant_89:user:1042           <-- Isolates tenants & entities
  auth:session:sess_a89f21           <-- Short-lived session key
  catalog:product:sku_991:v2         <-- Includes version tag for instant invalidation

  ❌ DISASTROUS KEY:
  user:orders                        <-- Missing User ID! User B will see User A's private orders!
```

---

## 8️⃣ The 4 Classic Production Cache Catastrophes

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                           THE 4 CACHE DISASTERS & PRODUCTION FIXES                          │
├─────────────────────┬─────────────────────────────────┬─────────────────────────────────────┤
│ Disaster            │ What Happens                    │ First-Principles Defense            │
├─────────────────────┼─────────────────────────────────┼─────────────────────────────────────┤
│ **1. Cache Stampede │ A hot key expires under heavy   │ **Mutex Lock** (Only 1 worker hits  │
│ *(Thundering Herd)* │ traffic; 1,000 concurrent reqs  │ DB to rebuild cache; others wait)   │
│                     │ miss & hammer DB at once!       │ OR **Probabilistic Early Refresh**. │
├─────────────────────┼─────────────────────────────────┼─────────────────────────────────────┤
│ **2. Cache Avalanche│ Thousands of keys set with same │ **TTL Jitter**: Add random variance │
│                     │ TTL expire at the exact same sec│ to every key:                       │
│                     │ $\rightarrow$ massive DB wave.  │ `TTL = 3600 + random(-300, +300)`   │
├─────────────────────┼─────────────────────────────────┼─────────────────────────────────────┤
│ **3. Cache          │ Attacker queries non-existent   │ **1. Cache the Null** (with 60s TTL)│
│    Penetration**    │ keys (`id = -9999`) repeatedly; │ **2. Bloom Filter** at the gateway  │
│                     │ misses cache & reaches DB.      │ (instantly rejects missing keys).   │
├─────────────────────┼─────────────────────────────────┼─────────────────────────────────────┤
│ **4. Hot-Key        │ 1 super-popular key gets 500k   │ **Local In-Memory L1 Cache** (LRU   │
│    Saturation**     │ req/s $\rightarrow$ saturates   │ inside Node.js RAM) + Redis Read    │
│                     │ single Redis CPU core.          │ Replicas with key sharding.         │
└─────────────────────┴─────────────────────────────────┴─────────────────────────────────────┘
```

```
                          AVALANCHE DEFENSE (TTL JITTER):

  Without Jitter:
  Key 1, Key 2, Key 3 ... Key 50,000 all set with `TTL = 3600` (1 Hour)
  At Second 3600: ALL 50,000 KEYS EXPIRE SIMULTANEOUSLY! ──► Database Crash! 💥

  With Jitter (One Line of Code):
  const jitter = Math.floor(Math.random() * 300); // ± 5 minutes
  await redis.set(key, value, 'EX', 3600 + jitter);
  At Second 3600: Expirations are smoothly distributed across 10 minutes! ✅
```

---

## 9️⃣ Eviction Algorithms: What to Drop When Memory Fills

When Redis reaches `maxmemory`, it must discard keys to accept new writes:

```
┌──────────────┬──────────────────────────────┬───────────────────────────────────────────────┐
│ Algorithm    │ Criteria                     │ Real-World Behavior                           │
├──────────────┼──────────────────────────────┼───────────────────────────────────────────────┤
│ **LRU**      │ Least Recently Used          │ Evicts keys that haven't been accessed for the│
│ *(Default)*  │ (Time of last access)        │ longest time. Best for recency-biased traffic.│
├──────────────┼──────────────────────────────┼───────────────────────────────────────────────┤
│ **LFU**      │ Least Frequently Used        │ Evicts keys with the lowest hit counter.      │
│              │ (Count of accesses)          │ Protects popular items even if idle briefly.  │
├──────────────┼──────────────────────────────┼───────────────────────────────────────────────┤
│ **FIFO**     │ First In, First Out          │ Evicts oldest inserted key regardless of use. │
│ **Random**   │ Random selection             │ Low CPU overhead; good for uniform data.      │
└──────────────┴──────────────────────────────┴───────────────────────────────────────────────┘
```

---

## 🔟 HTTP Caching Directives (Browser & CDN Edge)

```
┌─────────────────────────────────┬───────────────────────────────────────────────────────────┐
│ Header Directive                │ What It Actually Means                                    │
├─────────────────────────────────┼───────────────────────────────────────────────────────────┤
│ `Cache-Control: public`         │ Can be cached by anyone (Browser, CDN, Corporate Proxy).  │
│ `Cache-Control: private`        │ Can ONLY be cached by the end user's Browser (No CDN).    │
│ `Cache-Control: no-cache`       │ ⚠️ **Misleading Name!** It DOES cache, but forces client │
│                                 │ to revalidate with server (`ETag`) before serving it.     │
│ `Cache-Control: no-store`       │ **Zero caching allowed!** Never save to disk or memory.   │
│ `max-age=3600`                  │ Browser cache TTL (1 hour).                               │
│ `s-maxage=86400`                │ Shared / CDN cache TTL (24 hours); overrides `max-age`.   │
│ `stale-while-revalidate=60`     │ Serve stale cached content instantly while fetching the   │
│                                 │ fresh copy in the background!                             │
└─────────────────────────────────┴───────────────────────────────────────────────────────────┘
```

### 🏷️ `ETag` & Conditional Requests (Bandwidth Saver):
1. Server sends: `ETag: "hash_9a8f2"` with `200 OK`.
2. Next request, Browser sends: `If-None-Match: "hash_9a8f2"`.
3. If data hasn't changed $\rightarrow$ Server returns **`304 Not Modified`** with **zero response body**!

---

## 🧠 Master Cheatsheet & System Design Rules of Thumb

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                             CACHING PRODUCTION RELIABILITY RULES                            │
├─────────────────────┬───────────────────────────────────────────────────────────────────────┤
│ Challenge           │ Golden Rule                                                           │
├─────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ **Default Pattern** │ Use **Cache-Aside** for 90% of web backend workloads.                 │
│ **Mutations**       │ **Delete, do not update** cached keys when database state changes.    │
│ **TTL Expirations** │ Always add **random jitter** to prevent Cache Avalanche.             │
│ **Missing Data**    │ Always **cache null responses** for 60s to prevent Cache Penetration. │
│ **Multi-Tenancy**   │ Always namespace keys: `service:tenant:entity:id`.                    │
│ **High Concurrency**│ Use distributed locks on cache rebuild to stop Thundering Herd.       │
│ **Edge Caching**    │ Use `s-maxage` for CDNs and `max-age` for browsers.                  │
└─────────────────────┴───────────────────────────────────────────────────────────────────────┘
```

---

> **Next**: Backend Engineering Day 9 — Task Queues, Asynchronous Background Jobs & Message Brokers 🚀
