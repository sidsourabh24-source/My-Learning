# 📋 Backend Engineering Day 2 — HTTP Status Codes, Response Architecture & OpenAPI / Swagger
> **Video Resource**: [API Status Codes and OpenAPI Documentation](https://youtu.be/doR604EaOhM) | **Instructor**: Caleb Curry | **Series**: Backend Engineering Mastery

---

## 🗂️ Table of Contents

| # | Section | Key Concepts |
|---|---------|--------------|
| 1 | **Server Response Anatomy** | Headers (`Content-Type`, `Cache-Control`), Response Bodies, Envelopes |
| 2 | **Response Body Structure: Bare Array vs Root Object Envelope** | JSON Hijacking security, Extensibility, Metadata attachment |
| 3 | **HTTP Status Codes Taxonomy (1xx to 5xx)** | Comprehensive breakdown of all production status codes |
| 4 | **Standard Status Codes for CRUD Operations** | Production rules for `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` |
| 5 | **Authentication vs Authorization: 401 vs 403 vs 404** | Security implications, preventing user enumeration attacks |
| 6 | **Standardized Error Formatting (RFC 7807 & RFC 9457)** | Problem Details for HTTP APIs (`type`, `title`, `status`, `detail`) |
| 7 | **Middleware Architecture in Backend Systems** | Request pipeline: Logging, Auth, Rate Limiting, Validation, Error Handling |
| 8 | **OpenAPI (OAS) & Swagger Documentation** | Contract-First vs Code-First, Anatomy of an OpenAPI 3.1 Specification |
| 9 | **Hands-On: OpenAPI Specification & Swagger UI Setup** | Practical YAML API Contract & Express Swagger middleware |
| 10| **Production Cheatsheet & Best Practices** | Quick reference table for code reviews and backend interviews |

---

## 1️⃣ Server Response Anatomy

Har HTTP response ke do main hisse hote hain: **Headers (Metadata)** aur **Body (Data payload)**.

```
                      ANATOMY OF AN HTTP RESPONSE:

  HTTP/1.1 201 Created                             ◄── 1. Status Line (Protocol + Code + Reason)
  Date: Wed, 04 Nov 2026 15:13:12 GMT
  Content-Type: application/json; charset=utf-8   ◄── 2. Response Headers (Metadata)
  Content-Length: 142
  Location: /api/v1/users/9821
  Cache-Control: no-cache, no-store
  X-Request-Id: req_78129a0f
  
  {                                                ◄── 3. Response Body (Payload)
    "status": "success",
    "data": {
      "id": 9821,
      "name": "Sourabh Sharma",
      "email": "sourabh@example.com"
    }
  }
```

---

## 2️⃣ Response Body Structure: Bare Array vs Root Object Envelope

> ❓ **Debate**: Jab list of items return karte hain, toh kya direct raw array return karna chahiye ya object me wrap karna chahiye?

```
       ❌ BARE ARRAY RESPONSE:                      ✅ ROOT OBJECT ENVELOPE RESPONSE:
  [                                            {
    { "id": 1, "name": "Laptop" },               "status": "success",
    { "id": 2, "name": "Phone"  }                "count": 2,
  ]                                              "totalRecords": 150,
                                                 "page": 1,
                                                 "data": [
                                                   { "id": 1, "name": "Laptop" },
                                                   { "id": 2, "name": "Phone"  }
                                                 ]
                                               }
```

### 🌟 Why the Envelope Pattern is Industry Standard:
1. **Extensibility**: Agar kal ko pagination metadata (`totalRecords`, `hasNextPage`), execution latency (`responseTime: "12ms"`), ya status flags add karne hon, toh bina client ka code tode directly root object me keys add ho sakti hain!
2. **Security (Legacy JSON Hijacking)**: Puraane browsers me top-level array script tags ke through prototype override se hijack ho sakta tha; top-level object `{}` valid JavaScript statement nahi banta bina assignment ke, isliye safe rehta hai.
3. **Consistency**: Frontends har response me `response.data` aur `response.error` ki predictable schema expect kar sakte hain.

---

## 3️⃣ HTTP Status Codes Taxonomy (1xx to 5xx)

HTTP Status codes standard 3-digit numbers hote hain jo client ko batate hain ki request ka kya result raha:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          HTTP STATUS CODE CLASSES                           │
├─────────┬───────────────────┬───────────────────────────────────────────────┤
│ Class   │ Category          │ Meaning                                       │
├─────────┼───────────────────┼───────────────────────────────────────────────┤
│ **1xx** │ Informational     │ Request received, continuing process          │
│ **2xx** │ Success           │ Request successfully received, understood & OK│
│ **3xx** │ Redirection       │ Further action needed to complete request     │
│ **4xx** │ Client Error      │ Bad syntax or cannot be fulfilled by client   │
│ **5xx** │ Server Error      │ Server failed to fulfill an apparently valid  │
└─────────┴───────────────────┴───────────────────────────────────────────────┘
```

---

### 🟢 2xx Success Codes
| Code | Status Name | When to Use in Production |
|------|-------------|---------------------------|
| **`200`** | **OK** | Standard success for `GET`, `PUT`, `PATCH`, or `POST` actions that return a body. |
| **`201`** | **Created** | Naya resource successfully database me insert hua (Hamesha `Location` header ke sath return karo). |
| **`202`** | **Accepted** | Request accept ho gayi par background worker/job me process hogi (Async task, Video transcoding). |
| **`204`** | **No Content**| Request succeed hui par response body me **koi data nahi hai** (`DELETE` ya empty `PUT`). |

---

### 🟡 3xx Redirection Codes
| Code | Status Name | When to Use in Production |
|------|-------------|---------------------------|
| **`301`** | **Moved Permanently** | Resource permanently naye URI pe shift ho gaya (SEO friendly). |
| **`304`** | **Not Modified** | Caching! Client ka ETag/Cache match kar gaya, data resend karne ki zaroorat nahi (Saves bandwidth!). |
| **`307`** | **Temporary Redirect**| Same HTTP method barkarar rakhte hue temporary URL pe redirect karta hai. |
| **`308`** | **Permanent Redirect**| Same HTTP method (`POST` will remain `POST`) ke sath permanent redirect. |

---

### 🔴 4xx Client Error Codes (User's Fault)
| Code | Status Name | When to Use in Production |
|------|-------------|---------------------------|
| **`400`** | **Bad Request** | Malformed JSON syntax, invalid query params, ya unparseable body. |
| **`401`** | **Unauthorized**| **Who are you?** Authentication missing ya token expired/invalid. |
| **`403`** | **Forbidden** | **You can't touch this!** Authenticated hai, par permission/role nahi hai. |
| **`404`** | **Not Found** | Resource URI database me exist nahi karta. |
| **`405`** | **Method Not Allowed** | Endpoint exists karta hai par wo HTTP verb supported nahi (e.g. `POST /health`). |
| **`409`** | **Conflict** | State collision: e.g., duplicate email register karna ya concurrent booking conflict. |
| **`422`** | **Unprocessable Entity**| JSON syntactically valid hai, par business validation fail ho gayi (e.g., `age: -5`). |
| **`429`** | **Too Many Requests**| Rate limiting trigger ho gaya! (`Retry-After` header bhejo). |

---

### 🔥 5xx Server Error Codes (Backend's Fault)
| Code | Status Name | When to Use in Production |
|------|-------------|---------------------------|
| **`500`** | **Internal Server Error** | Unexpected unhandled crash, unhandled exception, uncaught null pointer. |
| **`502`** | **Bad Gateway** | Nginx/Reverse Proxy ko upstream application server (Node/Go) se invalid response mila. |
| **`503`** | **Service Unavailable** | Server temporarily down hai (Maintenance, heavy overload, out of memory). |
| **`504`** | **Gateway Timeout** | Upstream database ya microservice ne deadline ke andar response nahi diya. |

---

## 4️⃣ Standard Status Codes for CRUD Operations

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       CRUD OPERATIONS STATUS CODE MATRIX                    │
├─────────┬──────────────────┬─────────────────┬──────────────────────────────┤
│ Method  │ Target Endpoint  │ Success Code    │ Typical Failure Codes        │
├─────────┼──────────────────┼─────────────────┼──────────────────────────────┤
│ `GET`   │ `/products`      │ **200 OK**      │ 400, 401, 500                │
│ `GET`   │ `/products/:id`  │ **200 OK**      │ 404 (Not Found), 401, 500    │
│ `POST`  │ `/products`      │ **201 Created** │ 400 (Bad Syntax), 409, 422   │
│ `PUT`   │ `/products/:id`  │ **200 / 204**   │ 404, 400, 422, 409           │
│ `PATCH` │ `/products/:id`  │ **200 OK**      │ 404, 400, 422                │
│ `DELETE`│ `/products/:id`  │ **204 No Cont** │ 404 (or 204 idempotent)      │
└─────────┴──────────────────┴─────────────────┴──────────────────────────────┘
```

> ⚠️ **Common Bug in Junior Code**: Successful creation par `200 OK` return karna. **Always return `201 Created`** with newly created entity and optionally `Location: /api/v1/items/{id}`!

---

## 5️⃣ Authentication vs Authorization: 401 vs 403 vs 404

```
                   401 UNAUTHORIZED (Authentication):
   User: "Hey, give me access to this secret project!"
   Server: "Who are you? You didn't provide a valid Bearer JWT Token!"
   
                   403 FORBIDDEN (Authorization):
   User: "Here is my valid Token! I am logged in as a 'FREE_TIER' user."
   Server: "I know who you are! But Free users are FORBIDDEN from viewing Admin dashboards."
```

### 🕵️‍♂️ The Security Leak: When to Return `404` Instead of `403`
Maan lo company ki ek private deal file hai: `/documents/merger-with-google.pdf`.
- Agar koi random logged-in employee access kare aur server bole: **`403 Forbidden`** ➔ Employee ko confirm ho gaya ki **file exist karti hai!** (Resource Enumeration Leak).
- **Security Solution**: High-security systems me unauthorized users ko `404 Not Found` return kiya jaata hai taaki document ki existence secretly hidden rahe!

---

## 6️⃣ Standardized Error Formatting (RFC 7807 & RFC 9457)

Inconsistent error messages (`{ "msg": "err" }` vs `{ "error": "failed" }`) frontend developers ka nightmare hote hain. IETF ne **RFC 7807 / 9457 (Problem Details for HTTP APIs)** define kiya hai:

```json
{
  "type": "https://api.mycompany.com/errors/insufficient-funds",
  "title": "Insufficient Account Balance",
  "status": 409,
  "detail": "Your current balance is ₹1,200.00, but the transaction requested ₹5,000.00.",
  "instance": "/accounts/acc_9123/transfers/txn_00192",
  "invalid_params": [
    {
      "name": "amount",
      "reason": "Amount exceeds available overdraft limit."
    }
  ]
}
```

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      RFC 7807 PROBLEM DETAILS SCHEMA                        │
├──────────────┬──────────────────────────────────────────────────────────────┤
│ `type`       │ URI reference identifying the specific error category/type.  │
│ `title`      │ Short, human-readable summary of problem (Doesn't change).   │
│ `status`     │ The HTTP status code (Must match the response status).       │
│ `detail`     │ Specific explanation of what went wrong in this occurrence.  │
│ `instance`   │ URI identifying the specific request that generated error.   │
└──────────────┴──────────────────────────────────────────────────────────────┘
```

---

## 7️⃣ Middleware Architecture in Backend Systems

> 💡 **What is Middleware?** Middleware is software that acts as an assembly line pipeline between the incoming HTTP Request and the final Controller handler.

```
                         THE MIDDLEWARE PIPELINE:
                         
  Incoming Request
         │
         ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 1. Logger Middleware (Logs IP, Method, Route, Timestamp) │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 2. Rate Limiting Middleware (Blocks 429 if too fast)     │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 3. Authentication Middleware (Verifies JWT / API Key)    │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 4. Validation Middleware (Zod/Joi checks payload schema) │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 5. Route Controller (Executes Business Logic & Database) │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 6. Centralized Error Handling Middleware (Catches 500s)  │
  └────────────────────────────┬─────────────────────────────┘
                               ▼
  Outgoing JSON Response
```

---

## 8️⃣ OpenAPI (OAS) & Swagger Documentation

> 💡 **What is OpenAPI?** OpenAPI Specification (OAS) is a standardized, language-agnostic interface description format for REST APIs.  
> **Swagger** is the collection of open-source tools (Swagger UI, Swagger Editor, Swagger Codegen) built around the OpenAPI specification.

```
                      CONTRACT-FIRST vs CODE-FIRST API DESIGN:

  Approach 1: Contract-First (Design-First) 🏆
  • Pehle OpenAPI YAML document likho.
  • Frontend aur Backend teams ek sath API contract agree karti hain.
  • Frontend mocks generate karke turant kaam shuru kar sakti hai!

  Approach 2: Code-First
  • Pehle backend code likho, phir decorators/comments se docs generate karo.
  • Faster for small solo prototypes, but harder to maintain in enterprise teams.
```

---

## 9️⃣ Hands-On: Complete OpenAPI Specification (YAML)

Neeche ek complete, production-grade **OpenAPI 3.1** specification document hai jo ek Store API ko describe karta hai:

```yaml
openapi: 3.1.0
info:
  title: Developer Store API
  description: High-performance E-Commerce & Course Catalog API
  version: 1.0.0
  contact:
    name: Backend Engineering Team
    email: api-support@example.com

servers:
  - url: https://api.example.com/v1
    description: Production Server
  - url: http://localhost:3000/api/v1
    description: Local Development Environment

paths:
  /courses:
    get:
      summary: Get paginated list of courses
      description: Retrieve all available courses with optional category filtering and pagination.
      parameters:
        - name: category
          in: query
          required: false
          schema:
            type: string
          example: Database
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            default: 10
      responses:
        '200':
          description: A successful array of courses wrapped in root envelope.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CourseListResponse'
        '500':
          $ref: '#/components/responses/InternalServerError'

    post:
      summary: Create a new course
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CourseCreateInput'
      responses:
        '201':
          description: Course created successfully.
          headers:
            Location:
              description: URI of the newly created course resource.
              schema:
                type: string
                example: /api/v1/courses/105
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/CourseResponse'
        '400':
          description: Validation error or invalid request payload.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'

components:
  schemas:
    Course:
      type: object
      required: [id, title, category, price]
      properties:
        id:
          type: integer
          example: 1
        title:
          type: string
          example: System Design Architecture
        category:
          type: string
          example: Architecture
        price:
          type: number
          format: float
          example: 4999.00

    CourseCreateInput:
      type: object
      required: [title, category, price]
      properties:
        title:
          type: string
          minLength: 3
          maxLength: 100
        category:
          type: string
        price:
          type: number
          minimum: 0.0

    CourseResponse:
      type: object
      properties:
        status:
          type: string
          example: success
        data:
          $ref: '#/components/schemas/Course'

    CourseListResponse:
      type: object
      properties:
        status:
          type: string
          example: success
        count:
          type: integer
          example: 2
        data:
          type: array
          items:
            $ref: '#/components/schemas/Course'

    ProblemDetails:
      type: object
      required: [type, title, status, detail]
      properties:
        type:
          type: string
        title:
          type: string
        status:
          type: integer
        detail:
          type: string

  responses:
    InternalServerError:
      description: Unexpected internal server exception.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
```

---

## 🔟 Production Cheatsheet & Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HTTP STATUS & DOCUMENTATION CHEATSHEET                   │
├─────────────────────────────────────────────────────────────────────────────┤
│  STATUS CODE QUICK GUIDE:                                                   │
│    • 200 OK           ➔ Standard read / modify response                     │
│    • 201 Created      ➔ Insertion success (+ Location header)               │
│    • 204 No Content   ➔ Deletion success (Zero response body)               │
│    • 400 Bad Request  ➔ Client JSON malformed / unparseable                 │
│    • 401 Unauthorized ➔ Authentication missing / invalid token              │
│    • 403 Forbidden    ➔ Authenticated user lacks permission                 │
│    • 404 Not Found    ➔ Resource does not exist in DB                       │
│    • 409 Conflict     ➔ Duplicate key / Concurrent collision                │
│    • 422 Unprocessable➔ Business validation rule failed                     │
│    • 429 Too Many Req ➔ Rate limiter blocked query                          │
│    • 500 Server Error ➔ Uncaught code crash                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  BODY ARCHITECTURE:                                                         │
│    • Always wrap collections in a root object: `{ "data": [...], "meta": }` │
│    • Use RFC 7807 Problem Details for all 4xx and 5xx errors                │
├─────────────────────────────────────────────────────────────────────────────┤
│  OPENAPI SPECIFICATION:                                                     │
│    • Use OAS 3.1 YAML for contract-first design.                            │
│    • Leverage `$ref: '#/components/schemas/...'` for DRY reusable models.   │
│    • Mount Swagger UI at `/api-docs` for team exploration.                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

> **Next**: Backend Engineering Day 3 — Authentication Architectures (Sessions, Cookies, JWTs & OAuth 2.0) 🚀
