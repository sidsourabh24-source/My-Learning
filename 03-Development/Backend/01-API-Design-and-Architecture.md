# 🌐 Backend Engineering Day 1 — API Design, Architecture Styles & RESTful Standards
> **Video Resource**: [API Design and Architecture - Backend Engineering Intro](https://youtu.be/XvFmUE-36Kc) | **Instructor**: Caleb Curry | **Series**: Backend Engineering Mastery

---

## 🗂️ Table of Contents

| # | Section | Key Concepts |
|---|---------|--------------|
| 1 | **What is an API & The Client-Server Model** | Frontend vs Backend Decoupling, APIs as Contracts, Abstraction Layer |
| 2 | **API Architecture Styles Comparison** | REST vs SOAP vs GraphQL vs gRPC vs WebSockets (In-depth Matrix) |
| 3 | **JSON Data Modeling & Payloads** | Data Types, Nested Objects, Arrays, Normalization, Schema Integrity |
| 4 | **The 6 REST Architectural Constraints** | Statelessness, Client-Server, Cacheability, Uniform Interface, Layered System |
| 5 | **Resource-Oriented URI Design** | Nouns vs Verbs, Plural naming, Sub-resources, Anti-patterns to avoid |
| 6 | **HTTP Methods & Semantic Actions** | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` |
| 7 | **Safety & Idempotency Deep-Dive** | Mathematical definition, Network Retry Safety, Idempotency Keys |
| 8 | **Query Parameters: Filtering, Sorting & Pagination** | Offset vs Keyset/Cursor-based pagination, Complex search filters |
| 9 | **Hands-On Code: Production-Ready REST API** | Express.js / Node.js implementation adhering to all design principles |
| 10| **Industry Cheatsheet & Interview Takeaways** | High-level mental models and system design interview guidelines |

---

## 1️⃣ What is an API & The Client-Server Model

> 💡 **Core Definition**: An **API (Application Programming Interface)** is a formalized, secure contract that enables two separate software systems to exchange data and trigger actions without knowing each other's internal implementation details.

```
                      THE CLIENT-SERVER ABSTRACTION BARRIER:

  ┌─────────────────────────────────┐               ┌──────────────────────────────────┐
  │         CLIENT APPS             │               │         BACKEND SERVICES         │
  │ • React / Next.js Web App       │    HTTP /     │ • Business Logic (Node / Go / Py)│
  │ • Flutter / Swift Mobile App    │  JSON Request │ • PostgreSQL / Redis Databases   │
  │ • Third-Party Microservices     │ ────────────► │ • Payment Gateway / Third-party  │
  │                                 │ ◄──────────── │                                  │
  │ (Knows NOTHING about Database   │  JSON Response│ (Knows NOTHING about Client UI   │
  │  credentials or server setup)   │               │  components or screen size)      │
  └─────────────────────────────────┘               └──────────────────────────────────┘
```

### 🌟 Why Backend Architecture Relies on APIs:
1. **Decoupling (Alag-Alag Kaam)**: Frontend teams can switch from React to iOS Swift without altering a single line of backend database code.
2. **Security Gateway**: Client ko direct Database (`postgres://...`) ka connection kabhi nahi diya jaata. API authentication, rate limiting, aur input sanitization enforce karti hai.
3. **Multi-Platform Support**: Ek hi backend API simultaneously Web, Android, iOS, aur Smart TVs ko serve karti hai.

---

## 2️⃣ API Architecture Styles Comparison

Different problems require different protocols. Industry me 5 major API architecture styles use hote hain:

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                               MODERN API ARCHITECTURE COMPARISON MATRIX                                 │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────────────────┬───────────────────┤
│ Style        │ Protocol     │ Data Format  │ Transport    │ Best Use Case           │ Trade-offs        │
├──────────────┼──────────────┼──────────────┼──────────────┼─────────────────────────┼───────────────────┤
│ **REST**     │ HTTP/1.1, 2  │ JSON, XML    │ Request/Resp │ Public Web APIs, CRUD   │ Over/under-fetch  │
│ **GraphQL**  │ HTTP (POST)  │ JSON         │ Request/Resp │ Complex UIs, Mobile apps│ Complex caching   │
│ **gRPC**     │ HTTP/2       │ Protobuf     │ RPC / Stream │ Microservice-to-Microservice | Not browser native│
│ **WebSocket**│ WS / WSS     │ Text / Binary│ Full Duplex  │ Chat, Stock Tickers, Games | Stateful connection│
│ **SOAP**     │ HTTP / SMTP  │ Strict XML   │ Request/Resp │ Legacy Banking, Enterprise | Heavy, Verbose   │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────────────────┴───────────────────┘
```

### 🔍 Quick Dive into Each Style:
- **REST (Representational State Transfer)**: Resource-based URLs (`/api/v1/orders`), standard HTTP verbs, universal compatibility.
- **SOAP (Simple Object Access Protocol)**: Heavily typed XML contracts (WSDL), built-in ACID compliance, used in banking/defense.
- **GraphQL**: Client specifies exactly what fields it wants in a single request. Solves over-fetching (`name`, `age` without downloading 50 other fields).
- **gRPC**: Google's binary protocol using Protocol Buffers over HTTP/2. 7x to 10x faster than REST JSON — ideal for internal microservice communication.
- **WebSockets**: Persistent two-way TCP pipe for real-time bi-directional messaging.

---

## 3️⃣ JSON Data Modeling & Payloads

> 💡 **JSON (JavaScript Object Notation)** is the undisputed global lingua franca of REST APIs.

### 📐 Structural Primitives in JSON:
- **Scalar Primitives**: `string`, `number`, `boolean`, `null`.
- **Complex Collections**:
  - **Object `{}`**: Key-Value mapping (represents a single entity).
  - **Array `[]`**: Ordered list of homogeneous or heterogeneous items.

```json
{
  "id": "usr_98124",
  "fullName": "Sourabh Sharma",
  "isVerified": true,
  "role": "SOFTWARE_ENGINEER",
  "contact": {
    "email": "sourabh@example.com",
    "phone": "+91-9876543210"
  },
  "skills": ["PostgreSQL", "System Design", "Node.js", "Docker"],
  "stats": {
    "projectsCompleted": 12,
    "reputationScore": 4.95
  }
}
```

> ⚠️ **Best Practice Tip**: Hamesha boolean flags me positive phrasing use karo (`isActive`, `isVerified` instead of `isNotDisabled`). Nullable fields ko explicitly `null` return karo ya schema documentation me mention karo.

---

## 4️⃣ The 6 REST Architectural Constraints

Roy Fielding ne 2000 me REST architecture define ki thi. Ek API tabhi true **RESTful** kehlati hai jab wo in 6 rules ko follow kare:

```
                          THE 6 CORE REST CONSTRAINTS:

    1. Client-Server Separation  ──► UI concerns separated from data storage.
    2. Statelessness             ──► Server stores NO client session state between requests.
    3. Cacheability              ──► Responses must define themselves as cacheable or not.
    4. Layered System            ──► Client cannot tell if connected to proxy, LB or origin.
    5. Uniform Interface         ──► Standardized URIs, HTTP verbs & representations.
    6. Code on Demand (Optional) ──► Server can temporarily extend client via scripts (JS/WASM).
```

### 🧠 The Crucial Constraint: Statelessness (`Statelessness`)
- Har request ke paas apna pura authentication context (JWT token, API Key) hona chahiye.
- Server ki memory me "logged in user state" store nahi hoti. Agar Request 1 Server A pe gayi aur Request 2 Server B pe gayi, toh Server B bina kisi session sharing ke request process kar sakta hai.
- **Benefit**: Infinite horizontal scaling! 🚀

---

## 5️⃣ Resource-Oriented URI Design

> 🌟 **The Golden Rule**: REST URIs must represent **Nouns (Resources)**, NOT Verbs (Actions). The HTTP Verb (`GET`, `POST`, etc.) already defines the action!

```
     ❌ BAD URI DESIGN (RPC / Verb-based Anti-Patterns):
     POST /getAllUsers
     POST /getUserById?id=5
     POST /createNewOrder
     POST /deleteUser_final?id=5
     POST /updateAccountBalance

     ✅ GOOD RESTFUL URI DESIGN (Resource-based Standard):
     GET    /api/v1/users              ──► Fetch list of users
     GET    /api/v1/users/5            ──► Fetch specific user with ID 5
     POST   /api/v1/users              ──► Create a new user
     PUT    /api/v1/users/5            ──► Completely replace user 5
     PATCH  /api/v1/users/5            ──► Partially update user 5
     DELETE /api/v1/users/5            ──► Delete user 5
```

---

### 🌲 Hierarchical Sub-Resources (Parent-Child Relationships)
Jab ek resource dusre resource ke context me exist karta hai (e.g. User ke Orders):

```text
GET    /api/v1/users/42/orders          ➔ User 42 ke saare orders
POST   /api/v1/users/42/orders          ➔ User 42 ke liye naya order create karo
GET    /api/v1/users/42/orders/1001     ➔ User 42 ka specific order #1001
DELETE /api/v1/users/42/orders/1001     ➔ User 42 ka order #1001 cancel/delete karo
```

> ⚠️ **Rule of Thumb on Nesting**: Max **2 levels** of nesting (`/parents/{id}/children/{childId}`). Isse zyada nesting (`/orgs/1/departments/2/teams/3/members/4/tasks/5`) API ko clumsy bana deti hai. Deep resources ke liye direct root path use karo: `/api/v1/tasks/5`.

---

## 6️⃣ HTTP Methods & Semantic Actions

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                             HTTP METHODS TAXONOMY & CHARACTERISTICS                            │
├─────────┬──────────────────────┬──────────┬─────────────┬─────────────────┬────────────────────┤
│ Method  │ Semantic Purpose     │ Has Body?│ Safe (Read)?│ Idempotent?     │ Typical Response   │
├─────────┼──────────────────────┼──────────┼─────────────┼─────────────────┼────────────────────┤
│ `GET`   │ Retrieve a resource  │ ❌ No    │ ✅ Yes      │ ✅ Yes          │ 200 OK             │
│ `POST`  │ Create resource / Op │ ✅ Yes   │ ❌ No       │ ❌ No           │ 201 Created        │
│ `PUT`   │ Full Replacement     │ ✅ Yes   │ ❌ No       │ ✅ Yes          │ 200 OK / 204 No Cont│
│ `PATCH` │ Partial Modification │ ✅ Yes   │ ❌ No       │ ⚠️ No (by spec) │ 200 OK             │
│ `DELETE`│ Remove a resource    │ ❌ Rare  │ ❌ No       │ ✅ Yes          │ 204 No Content     │
│ `HEAD`  │ GET without body     │ ❌ No    │ ✅ Yes      │ ✅ Yes          │ 200 OK (headers)   │
│ `OPTIONS`| CORS Preflight check│ ❌ No    │ ✅ Yes      │ ✅ Yes          │ 204 No Content     │
└─────────┴──────────────────────┴──────────┴─────────────┴─────────────────┴────────────────────┘
```

---

### 🆚 PUT vs PATCH: The Precision Difference

Maan lo ek user object hai:
```json
{ "id": 5, "name": "Sourabh", "city": "Delhi", "role": "Developer" }
```

#### Agar `PUT /users/5` kiya payload ke sath:
```json
{ "city": "Bangalore" }
```
- **PUT Rule**: Entire resource replace hoga.
- **Naya State**: `{ "id": 5, "city": "Bangalore", "name": null, "role": null }` (Missing fields reset ho jayengi!).

#### Agar `PATCH /users/5` kiya payload ke sath:
```json
{ "city": "Bangalore" }
```
- **PATCH Rule**: Sirf specified field modify hogi.
- **Naya State**: `{ "id": 5, "name": "Sourabh", "city": "Bangalore", "role": "Developer" }` ✅.

---

## 7️⃣ Safety & Idempotency Deep-Dive

Interviewers love asking this topic! Do fundamental concepts:

### 🛡️ 1. Safe Methods (Read-Only)
- Ek HTTP method **Safe** hoti hai agar wo server state ko mutate (modify) na kare.
- `GET`, `HEAD`, `OPTIONS` safe hain. Inhe call karne se database me koi naya record create ya delete nahi hota.

### 🔁 2. Idempotent Methods (Replay Safety)
- Ek HTTP method **Idempotent** hoti hai agar usko **1 baar run karo ya 100 baar run karo**, server ka final state exact same rehta hai:
  $$f(f(x)) = f(x)$$

```
                        IDEMPOTENCY IN REAL LIFE:

  • PUT /users/5 { "status": "active" }
    - Call 1: User active ban gaya.
    - Call 2: User abhi bhi active hai.
    - Call 100: User abhi bhi active hai. (IDEMPOTENT ✅)

  • DELETE /users/5
    - Call 1: User delete ho gaya (204 No Content).
    - Call 2: User pehle se deleted hai (404 Not Found).
    - Final server state: User exist nahi karta. (IDEMPOTENT ✅)

  • POST /orders { "item": "MacBook", "amount": 100000 }
    - Call 1: 1 MacBook order create hua, account se 1 Lakh cut gaya.
    - Call 2 (Network timeout retry): Dusra MacBook order create ho gaya! 2 Lakh cut gaye! ❌
    - NON-IDEMPOTENT ❌
```

> 🔥 **Production Solution for POST**: **Idempotency Keys (`Idempotency-Key: uuid-v4`)**! Stripe, Razorpay, aur UPI systems headers me UUID check karte hain. Agar same key 1 minute me dubara aayi, toh wo naya order create nahi karte balki cached response return karte hain.

---

## 8️⃣ Query Parameters: Filtering, Sorting & Pagination

Large datasets ko kabhi bhi ek single array me dump nahi kiya jaata. Query parameters standard provide karte hain:

```text
GET /api/v1/products?category=electronics&minPrice=1000&sort=-createdAt&page=2&limit=20
```

### 1. Filtering & Sorting:
- `category=electronics`: Exact match filter.
- `minPrice=1000&maxPrice=5000`: Range filtering.
- `sort=-price`: Minus sign `-` usually indicates `DESC` (high to low), bina minus `ASC`.

---

### 2. Pagination: Offset vs Cursor/Keyset

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       OFFSET vs CURSOR PAGINATION MATRIX                    │
├──────────────────────────┬──────────────────────┬───────────────────────────┤
│ Metric                   │ 📄 Offset Pagination │ ⚡ Cursor / Keyset        │
├──────────────────────────┼──────────────────────┼───────────────────────────┤
│ **Query Parameters**     │ `?page=500&limit=20` │ `?cursor=eyJpZCI6OTg0Mn0` │
│ **SQL Query**            │ `OFFSET 10000 LIMIT 20` | `WHERE id > 9842 LIMIT 20`│
│ **Speed at Scale**       │ 🐌 Slow on page 1000+│ ⚡ Constant $O(1)$ indexed│
│ **Duplicate Data Risk**  │ ⚠️ High (if row added│ 🛡️ Zero duplicates       │
│                          │  while paginating)   │ on infinite scroll        │
│ **Best For**             │ Admin Dashboards     │ Twitter/Instagram feeds   │
└──────────────────────────┴──────────────────────┴───────────────────────────┘
```

---

## 9️⃣ Hands-On Code: Production-Ready REST API (Node.js & Express)

```javascript
/**
 * Production-Grade RESTful API Example adhering to RFC standards.
 * Run: npm install express
 */
const express = require('express');
const app = express();
app.use(express.json());

// In-Memory Database
let courses = [
  { id: 1, title: 'System Design Mastery', category: 'Architecture', price: 4999 },
  { id: 2, title: 'PostgreSQL Deep Dive',   category: 'Database',     price: 2999 },
  { id: 3, title: 'Docker & Kubernetes',   category: 'DevOps',       price: 3499 },
];

// 1. GET ALL (with Filtering, Sorting & Pagination)
// Example: GET /api/v1/courses?category=Database&limit=10&page=1
app.get('/api/v1/courses', (req, res) => {
  const { category, sort, page = 1, limit = 10 } = req.query;
  let results = [...courses];

  // Filtering
  if (category) {
    results = results.filter(c => c.category.toLowerCase() === category.toLowerCase());
  }

  // Sorting
  if (sort === 'price_desc') {
    results.sort((a, b) => b.price - a.price);
  } else if (sort === 'price_asc') {
    results.sort((a, b) => a.price - b.price);
  }

  // Pagination Window
  const startIndex = (page - 1) * limit;
  const paginated = results.slice(startIndex, startIndex + Number(limit));

  return res.status(200).json({
    status: 'success',
    count: paginated.length,
    totalRecords: results.length,
    currentPage: Number(page),
    data: paginated
  });
});

// 2. GET ONE BY ID
app.get('/api/v1/courses/:id', (req, res) => {
  const courseId = parseInt(req.params.id, 10);
  const course = courses.find(c => c.id === courseId);

  if (!course) {
    return res.status(404).json({
      status: 'fail',
      error: { code: 'NOT_FOUND', message: `Course with ID ${courseId} not found.` }
    });
  }

  return res.status(200).json({ status: 'success', data: course });
});

// 3. POST (Create New Resource)
app.post('/api/v1/courses', (req, res) => {
  const { title, category, price } = req.body;

  // Input Validation
  if (!title || !category || typeof price !== 'number') {
    return res.status(400).json({
      status: 'fail',
      error: { code: 'BAD_REQUEST', message: 'title, category, and valid price are required fields.' }
    });
  }

  const newCourse = {
    id: courses.length > 0 ? courses[courses.length - 1].id + 1 : 1,
    title,
    category,
    price
  };

  courses.push(newCourse);

  // Return 201 Created with Location header
  res.setHeader('Location', `/api/v1/courses/${newCourse.id}`);
  return res.status(201).json({ status: 'success', data: newCourse });
});

// 4. PATCH (Partial Update)
app.patch('/api/v1/courses/:id', (req, res) => {
  const courseId = parseInt(req.params.id, 10);
  const index = courses.findIndex(c => c.id === courseId);

  if (index === -1) {
    return res.status(404).json({ status: 'fail', error: { message: 'Course not found' } });
  }

  courses[index] = { ...courses[index], ...req.body };
  return res.status(200).json({ status: 'success', data: courses[index] });
});

// 5. DELETE
app.delete('/api/v1/courses/:id', (req, res) => {
  const courseId = parseInt(req.params.id, 10);
  const index = courses.findIndex(c => c.id === courseId);

  if (index === -1) {
    return res.status(404).json({ status: 'fail', error: { message: 'Course not found' } });
  }

  courses.splice(index, 1);
  return res.status(204).send(); // 204 No Content for successful deletion
});

const PORT = 3000;
app.listen(PORT, () => console.log(`🚀 API Server running on http://localhost:${PORT}`));
```

---

## 🧠 Industry Cheatsheet & Mental Models

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         REST API DESIGN CHEATSHEET                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  1. URI DESIGN:                                                             │
│     • Plural Nouns ONLY: `/users`, `/products`, `/orders`                   │
│     • Sub-resources: `/users/{id}/orders/{orderId}` (Max 2 levels)          │
│     • NEVER put actions in URIs: ❌ `/deleteUser` ➔ ✅ `DELETE /users/{id}` │
├─────────────────────────────────────────────────────────────────────────────┤
│  2. VERB SEMANTICS:                                                         │
│     • GET    ➔ Fetch (Safe, Idempotent)                                     │
│     • POST   ➔ Create / Non-idempotent action                               │
│     • PUT    ➔ Full Replace (Idempotent)                                    │
│     • PATCH  ➔ Partial Update                                               │
│     • DELETE ➔ Remove (Idempotent)                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  3. IDEMPOTENCY:                                                            │
│     • Retrying GET, PUT, DELETE has no compounding side effects.            │
│     • Protect critical POST endpoints with `Idempotency-Key` headers.       │
├─────────────────────────────────────────────────────────────────────────────┤
│  4. PAGINATION & FILTERING:                                                 │
│     • Use Cursor/Keyset pagination for high-velocity large datasets.        │
│     • Wrap collection responses in root envelope objects for metadata.      │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

> **Next**: Backend Engineering Day 2 — HTTP Status Codes Taxonomy & OpenAPI/Swagger Documentation 🚀
