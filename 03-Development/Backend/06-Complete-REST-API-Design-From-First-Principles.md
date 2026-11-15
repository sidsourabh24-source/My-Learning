# 🌐 Backend Engineering Day 6 — Complete REST API Design from First Principles

> **Lecture Reference**: [11. Complete REST API Design](https://youtu.be/RG6q57DwV8Y)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles*  
> **Duration**: ~2h 03m | **Core Focus**: Designing production-grade REST APIs from scratch by understanding architectural constraints, resource modeling, idempotency engineering, cursor pagination, and enterprise best practices.

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │               THE REST ARCHITECTURE ENGINE              │
                   ├────────────────────────────┬────────────────────────────┤
                   │  PART 1: ARCHITECTURAL CORE│  PART 2: PRODUCTION SYSTEMS│
                   │  • Roy Fielding's 6 Rules  │  • Idempotency-Key Engine  │
                   │  • Richardson Maturity (0-3│  • Offset vs Cursor Paging │
                   │  • Nouns vs Verbs in URIs  │  • API Versioning Patterns │
                   │  • Sub-Resources & Nesting │  • RFC 7807 Error Standard │
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Focus |
|---|---------|------------|
| 1 | **What is REST Really? (First Principles)** | Architectural style vs Protocol. Roy Fielding's 6 foundational constraints. |
| 2 | **The Richardson Maturity Model (Levels 0–3)** | From RPC tunnels (POX) to Resources, Verbs, and Level 3 HATEOAS. |
| 3 | **Resource Modeling & URL Naming Rules** | Nouns over verbs, plural conventions, sub-resources, and non-CRUD actions. |
| 4 | **HTTP Methods, Safety & Idempotency** | Safe vs Idempotent operations, RFC semantics, and safe network retry rules. |
| 5 | **The Production Idempotency-Key Pattern** | Preventing double-charges in payments via distributed Redis lock & cache. |
| 6 | **Pagination Architecture: Offset vs Keyset** | Why `OFFSET` degrades at scale ($O(N)$ scan) vs Index-seek Cursor ($O(1)$). |
| 7 | **Filtering, Sorting & Partial Responses** | Designing scalable query parameters (`?sort=-created&fields=id,name`). |
| 8 | **API Versioning Strategies** | URI path (`/v1`) vs Header vs Query params. Breaking vs Non-breaking changes. |
| 9 | **Production Error Handling (RFC 7807)** | Eliminating arbitrary error formats with the `Problem Details` standard. |
| 10| **Hands-On Code: Production REST Engine** | Express + Redis Idempotency Guard + Cursor Pagination + RFC 7807. |
| 11| **Master Cheatsheet & System Design Rules** | Fast mental models and interview reference matrix. |

---

## 1️⃣ What is REST Really? (First Principles)

> 💡 **The Historical Truth**: REST is **NOT** a protocol, an RFC standard, a framework, or a library. It is an **Architectural Style** coined by **Dr. Roy Fielding in his 2000 Ph.D. Dissertation** (*"Architectural Styles and the Design of Network-based Software Architectures"*).

REST stands for **REpresentational State Transfer**:
- **Resource**: The fundamental data entity (e.g., a User, an Invoice, an Order).
- **Representation**: How that resource is formatted at a specific moment (e.g., JSON, XML, HTML).
- **State Transfer**: Clients transition server state by exchanging representations over standard HTTP verbs.

```
                         THE 6 ARCHITECTURAL CONSTRAINTS:

  1. Client-Server Separation  ──► Frontend UI and Backend storage evolve completely independently.
  2. Statelessness             ──► Every request contains 100% of the context required to process it.
  3. Cacheability              ──► Responses must explicitly declare if they are cacheable (Cache-Control).
  4. Layered System            ──► Client cannot tell if it is connected to origin server or a CDN/Proxy.
  5. Code on Demand (Optional) ──► Server can transfer executable code (e.g., JavaScript) to client.
  6. Uniform Interface        ──► The core pillar: Standardized URI resources, HTTP verbs, and self-descriptive messages.
```

---

## 2️⃣ The Richardson Maturity Model (Levels 0 to 3)

Leonard Richardson categorized web services into 4 progressive levels of REST maturity:

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                             THE RICHARDSON MATURITY MODEL                                   │
├─────────┬──────────────────────┬────────────────────────────────────────────────────────────┤
│ Level   │ Name                 │ Core Characteristics                                       │
├─────────┼──────────────────────┼────────────────────────────────────────────────────────────┤
│ **0**   │ **The Swamp of POX** │ Single URI endpoint (e.g., `/api`) using `POST` as a       │
│         │ (Plain Old XML/JSON) │ tunnel for RPC commands: `{ "action": "getUser", "id": 5 }`│
├─────────┼──────────────────────┼────────────────────────────────────────────────────────────┤
│ **1**   │ **Resources**        │ Introduces individual URIs for entities: `/users/5`,       │
│         │                      │ `/orders/99`. But still abuses verbs (e.g., `POST /orders/99/delete`)│
├─────────┼──────────────────────┼────────────────────────────────────────────────────────────┤
│ **2**   │ **HTTP Verbs**       │ Correctly uses HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) │
│         │                      │ and status codes (`200`, `201`, `204`, `404`). (Industry Standard)│
├─────────┼──────────────────────┼────────────────────────────────────────────────────────────┤
│ **3**   │ **HATEOAS**          │ Hypermedia As The Engine Of Application State. Responses   │
│         │ (True REST)          │ contain navigation links to all valid next state transitions│
└─────────┴──────────────────────┴────────────────────────────────────────────────────────────┘
```

```
                          LEVEL 3 HATEOAS RESPONSE EXAMPLE:

  GET /api/v1/orders/1042
  {
    "orderId": 1042,
    "status": "AWAITING_PAYMENT",
    "amount": 250.00,
    "_links": {
      "self":     { "href": "/api/v1/orders/1042", "method": "GET" },
      "pay":      { "href": "/api/v1/orders/1042/payments", "method": "POST" },
      "cancel":   { "href": "/api/v1/orders/1042/cancellation", "method": "POST" },
      "customer": { "href": "/api/v1/users/89", "method": "GET" }
    }
  }
```
*Why Level 3 is powerful*: Client ko hardcode nahi karna padta ki "agar status pending hai toh payment URL kya hoga". Backend response ke links dynamically guide karte hain!

---

## 3️⃣ Resource Modeling & URL Naming Rules

### 🧱 Rule 1: Use Nouns, NEVER Verbs in URIs
The HTTP verb already explains the action. Putting verbs in URLs is redundant RPC pollution!

```
┌──────────────────────────────────────────┬──────────────────────────────────────────┐
│ ❌ BAD (RPC / Verb Polluted)             │ ✅ GOOD (Clean REST Noun Model)          │
├──────────────────────────────────────────┼──────────────────────────────────────────┤
│ `GET  /getAllUsers`                      │ `GET  /users`                            │
│ `POST /createNewUser`                    │ `POST /users`                            │
│ `POST /updateUser?id=42`                 │ `PUT  /users/42` (or `PATCH /users/42`)  │
│ `POST /deleteOrderById/105`              │ `DELETE /orders/105`                     │
│ `GET  /getUserOrders?userId=42`          │ `GET  /users/42/orders`                  │
└──────────────────────────────────────────┴──────────────────────────────────────────┘
```

### 🧱 Rule 2: Plural Nouns for Collections
- Use `/users`, `/products`, `/orders` (plural represents the collection).
- `/users/42` represents a specific item inside that collection.

### 🧱 Rule 3: Sub-Resources for Relationships
Use nested paths to express native domain hierarchies:
```
  /departments/{deptId}/employees/{empId}
  /users/{userId}/orders/{orderId}/items
```
> ⚠️ **Pragmatic Rule**: Do not nest deeper than 2 levels! Deep nesting (`/authors/1/books/2/chapters/3/paragraphs/4`) makes URLs brittle. Flatten deep relationships: `/chapters/3/paragraphs/4`.

### 🧱 Rule 4: How to Handle Non-CRUD Actions?
What if an action is not a simple create/update (e.g., `cancel an order`, `transfer money`, `like a post`)?

```
  Approach A (Model as Sub-Resource State):
  POST /orders/1042/cancellations       <-- Creating a cancellation record!
  POST /posts/89/likes                  <-- Creating a like record!

  Approach B (State Transition via PATCH):
  PATCH /orders/1042
  Payload: { "status": "CANCELLED" }    <-- Mutating resource state directly!
```

---

## 4️⃣ HTTP Methods: Safety & Idempotency Engineering

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                           HTTP METHODS SPECIFICATION MATRIX                                 │
├─────────┬──────────────────────┬─────────────┬─────────────┬─────────────┬──────────────────┤
│ Method  │ Semantics            │ Safe? (Read)│ Idempotent? │ Cacheable?  │ Success Status   │
├─────────┼──────────────────────┼─────────────┼─────────────┼─────────────┼──────────────────┤
│ `GET`   │ Retrieve resource    │ ✅ Yes      │ ✅ Yes      │ ✅ Yes      │ `200 OK`         │
│ `HEAD`  │ Headers only         │ ✅ Yes      │ ✅ Yes      │ ✅ Yes      │ `200 OK`         │
│ `OPTIONS│ Discover allowed ops │ ✅ Yes      │ ✅ Yes      │ ❌ No       │ `204 No Content` │
│ `PUT`   │ Full state replace   │ ❌ No       │ ✅ Yes      │ ❌ No       │ `200` or `201`   │
│ `PATCH` │ Partial modification │ ❌ No       │ ⚠️ No (spec)│ ❌ No       │ `200 OK`         │
│ `DELETE`│ Remove resource      │ ❌ No       │ ✅ Yes      │ ❌ No       │ `200` or `204`   │
│ `POST`  │ Append / Process op  │ ❌ No       │ ❌ No       │ ⚠️ Conditional│ `201 Created`  │
└─────────┴──────────────────────┴─────────────┴─────────────┴─────────────┴──────────────────┘
```

- **Safe**: Reading without side-effects on the server.
- **Idempotent**: Executing an operation $N$ times has the exact same side-effect as executing it once:
  $$f(f(x)) = f(x)$$
  *Example*: `DELETE /users/42` 5 times leaves User 42 deleted.

---

## 5️⃣ The Production Idempotency-Key Pattern (Critical in Payments)

`POST` is **NOT idempotent**. If a client sends `POST /api/v1/payments` and the network drops right before the response arrives, the client does not know if the money was deducted!

If the client blindly retries $\rightarrow$ **Double Charge Disaster! 😱**

```
                     IDEMPOTENCY-KEY WORKFLOW (DISTRIBUTED LOCK):

  Client                                          Server                      Redis Cache
    │                                               │                              │
    │── 1. POST /payments ─────────────────────────►│                              │
    │      Header: Idempotency-Key: "uuid-abc-123"  │── 2. SETNX lock:uuid-abc ───►│ (Acquire Lock)
    │                                               │   If already processed:     │
    │                                               │   Return cached response! ◄──│
    │                                               │                              │
    │                                               │── 3. Process Payment ($100)  │
    │                                               │   (Calls Stripe / DB)        │
    │                                               │                              │
    │                                               │── 4. Cache Response ────────►│ Key: res:uuid-abc
    │                                               │      TTL: 24 Hours           │ Val: { txId: 99 }
    │◄── 5. 201 Created { txId: 99, status: OK } ───│                              │
    │                                               │                              │
    │   [ NETWORK TIMEOUT OCCURS / CLIENT RETRIES ] │                              │
    │── 6. RETRY: POST /payments ──────────────────►│                              │
    │      Header: Idempotency-Key: "uuid-abc-123"  │── 7. Check Redis ───────────►│
    │                                               │◄── 8. Found Cached Response! │
    │◄── 9. Return Cached 201 Created { txId: 99 } ─│                              │
    │      (ZERO Duplicate Charge!) ✅              │                              │
```

---

## 6️⃣ Pagination Architecture: Offset vs Keyset (Cursor)

Returning thousands of rows in a single API call causes memory spikes, network congestion, and database locks.

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                            PAGINATION STRATEGIES COMPARISON                                 │
├─────────────────────┬─────────────────────────────────┬─────────────────────────────────────┤
│ Dimension           │ Offset-Limit Pagination         │ Keyset / Cursor Pagination          │
├─────────────────────┼─────────────────────────────────┼─────────────────────────────────────┤
│ **URL Structure**   │ `?page=5&limit=20` (or `offset`)│ `?cursor=eyJpZCI6MTA0fQ&limit=20`   │
│ **SQL Query**       │ `LIMIT 20 OFFSET 80`            │ `WHERE id > 104 ORDER BY id LIMIT 20│
│ **DB Cost**         │ **$O(N)$ Scan & Discard**       │ **$O(1)$ B-Tree Index Seek**        │
│ **Data Mutation**   │ ❌ Prone to duplicate/missed rows│ ✅ Stable against concurrent inserts│
│ **Random Access**   │ ✅ Yes (Jump to page 50)        │ ❌ No (Sequential forward/backward) │
│ **Industry Use**    │ Admin tables, E-commerce search │ Infinite scroll, Twitter feeds, APIs│
└─────────────────────┴─────────────────────────────────┴─────────────────────────────────────┘
```

```
                          WHY OFFSET BREAKS ON MUTATION:

  Initial State: [Item 1, Item 2, Item 3, Item 4, Item 5]
  Page 1 (Limit 2, Offset 0): Returns [Item 1, Item 2]
  
  -- Event: New Item 0 is inserted at the top! --
  Database: [Item 0, Item 1, Item 2, Item 3, Item 4, Item 5]
  
  Page 2 (Limit 2, Offset 2): Returns [Item 2, Item 3]
  ❌ BUG: User saw "Item 2" TWICE because offset shifted!
  
  ✅ CURSOR SOLVES THIS:
  Page 1: Returns [Item 1, Item 2] -> Next Cursor: "Item 2"
  Page 2: `WHERE id > 'Item 2'` -> Always returns [Item 3, Item 4]!
```

---

## 7️⃣ Production Error Handling: The RFC 7807 Standard

Instead of each engineer inventing random JSON error formats (`{ "err": "bad" }`, `{ "message": "fail" }`), the IETF standardized **RFC 7807: Problem Details for HTTP APIs** (`Content-Type: application/problem+json`).

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient Account Balance",
  "status": 422,
  "detail": "Your balance of $40.00 is insufficient to process payment of $75.00.",
  "instance": "/api/v1/accounts/acc_9921/transfers",
  "invalidParams": [
    {
      "name": "amount",
      "reason": "Exceeds available balance ($40.00)"
    }
  ],
  "timestamp": "2026-11-15T16:30:00Z"
}
```

---

## 8️⃣ Hands-On Production REST Implementation

Enterprise-grade Node.js/Express implementation demonstrating:
1. RESTful resource routes.
2. In-memory distributed Idempotency Guard middleware.
3. Keyset (Cursor) pagination engine.
4. RFC 7807 Error Response formatting.

```typescript
/**
 * Production REST API Design Engine
 * Demonstrates: Clean Noun Routing, Idempotency Guard, Cursor Paging & RFC 7807
 */
import express, { Request, Response, NextFunction } from 'express';
import crypto from 'crypto';

const app = express();
app.use(express.json());

// ============================================================================
// 1. RFC 7807 PROBLEM DETAILS HELPER
// ============================================================================
interface ProblemDetails {
  type: string;
  title: string;
  status: number;
  detail: string;
  instance: string;
  invalidParams?: Array<{ name: string; reason: string }>;
}

const sendProblem = (res: Response, problem: ProblemDetails) => {
  res.setHeader('Content-Type', 'application/problem+json');
  return res.status(problem.status).json(problem);
};

// ============================================================================
// 2. IDEMPOTENCY MIDDLEWARE (Prevents Duplicate POST Side-Effects)
// ============================================================================
const idempotencyStore = new Map<string, { status: number; body: any }>();

const requireIdempotency = (req: Request, res: Response, next: NextFunction) => {
  const idempotencyKey = req.headers['idempotency-key'] as string;

  if (!idempotencyKey) {
    return sendProblem(res, {
      type: "https://api.myshop.com/errors/missing-header",
      title: "Missing Idempotency-Key",
      status: 400,
      detail: "POST requests modifying state require an 'Idempotency-Key' UUID header.",
      instance: req.originalUrl
    });
  }

  // If already processed, return cached response directly!
  if (idempotencyStore.has(idempotencyKey)) {
    const cached = idempotencyStore.get(idempotencyKey)!;
    res.setHeader('X-Cache-Lookup', 'HIT');
    return res.status(cached.status).json(cached.body);
  }

  // Intercept res.json to cache response
  const originalJson = res.json.bind(res);
  res.json = (body: any) => {
    idempotencyStore.set(idempotencyKey, { status: res.statusCode, body });
    return originalJson(body);
  };

  next();
};

// ============================================================================
// 3. SAMPLE DATA STORE FOR CURSOR PAGINATION
// ============================================================================
const ORDERS = Array.from({ length: 50 }, (_, i) => ({
  id: 1000 + i,
  total: (Math.random() * 200 + 10).toFixed(2),
  createdAt: new Date(Date.now() - (50 - i) * 3600000).toISOString()
}));

// ============================================================================
// 4. RESTFUL ROUTES (Nouns, Plural, Cursor-Paginated)
// ============================================================================

// GET /api/v1/orders?cursor=1010&limit=5 (Keyset Cursor Pagination)
app.get('/api/v1/orders', (req: Request, res: Response) => {
  const limit = Math.min(parseInt(req.query.limit as string) || 10, 50);
  const cursor = req.query.cursor ? parseInt(req.query.cursor as string) : 0;

  // Index seek: WHERE id > cursor LIMIT limit
  const filtered = ORDERS.filter(o => o.id > cursor);
  const items = filtered.slice(0, limit);
  const nextCursor = items.length > 0 ? items[items.length - 1].id : null;

  return res.status(200).json({
    data: items,
    pagination: {
      limit,
      nextCursor: nextCursor ? Buffer.from(String(nextCursor)).toString('base64url') : null,
      hasMore: filtered.length > limit
    }
  });
});

// POST /api/v1/orders (Protected by Idempotency Key)
app.post('/api/v1/orders', requireIdempotency, (req: Request, res: Response) => {
  const { amount, productId } = req.body;

  if (!amount || !productId) {
    return sendProblem(res, {
      type: "https://api.myshop.com/errors/invalid-payload",
      title: "Validation Error",
      status: 422,
      detail: "Product ID and amount are required fields.",
      instance: req.originalUrl,
      invalidParams: [
        { name: "productId", reason: "Cannot be empty" },
        { name: "amount", reason: "Must be a positive number" }
      ]
    });
  }

  // Create Order Entity
  const newOrder = {
    id: 1000 + ORDERS.length + 1,
    productId,
    amount,
    status: "CONFIRMED",
    createdAt: new Date().toISOString()
  };

  ORDERS.push(newOrder as any);

  // Set Location Header to newly created resource
  res.setHeader('Location', `/api/v1/orders/${newOrder.id}`);
  return res.status(201).json(newOrder);
});

// GET /api/v1/orders/:id (Retrieve Item)
app.get('/api/v1/orders/:id', (req: Request, res: Response) => {
  const orderId = parseInt(req.params.id);
  const order = ORDERS.find(o => o.id === orderId);

  if (!order) {
    return sendProblem(res, {
      type: "https://api.myshop.com/errors/not-found",
      title: "Resource Not Found",
      status: 404,
      detail: `Order with ID ${orderId} does not exist.`,
      instance: req.originalUrl
    });
  }

  return res.status(200).json(order);
});

app.listen(3000, () => console.log('🚀 REST API Server running on port 3000'));
```

---

## 🧠 Master Cheatsheet & System Design Decision Matrix

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                             REST API DESIGN GOLDEN RULES                                    │
├─────────────────────┬───────────────────────────────────────────────────────────────────────┤
│ Concept             │ Production Rule of Thumb                                              │
├─────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ **Naming**          │ Nouns only (`/users`, `/orders`). Never verbs (`/getUsers`).          │
│ **Pluralization**   │ Collections are plural (`/orders`). Specific entity: `/orders/10`.    │
│ **Hierarchy**       │ Max 2 levels deep (`/users/1/orders`). Flatten deeper relationships.  │
│ **Idempotency**     │ Enforce `Idempotency-Key` headers on non-idempotent `POST` payments.   │
│ **Pagination**      │ Use Keyset/Cursor for high scale & infinite scroll; Offset for Admin. │
│ **Errors**          │ Standardize on RFC 7807 (`application/problem+json`). Never 200 on err│
│ **Versioning**      │ Use URL Path (`/v1/...`) for simplicity and transparent CDN routing.  │
└─────────────────────┴───────────────────────────────────────────────────────────────────────┘
```

---

> **Next**: Backend Engineering Day 7 — Mastering PostgreSQL & Database Internals from First Principles 🚀
