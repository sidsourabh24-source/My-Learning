# 🔐 Backend Engineering Day 4 — Authentication & Authorization from First Principles

> **Lecture Reference**: [8. Authentication and authorization for backend engineers](https://youtu.be/A95rliroC8Q)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles*  
> **Core Theme**: Stripping away framework abstractions (Passport, Spring Security, NextAuth) to understand how identity, cryptographic signatures, session state, and access control work on the wire.

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │             THE IDENTITY & ACCESS LANDSCAPE             │
                   ├────────────────────────────┬────────────────────────────┤
                   │  AUTHENTICATION (AuthN)    │  AUTHORIZATION (AuthZ)     │
                   │  • "Who are you?"          │  • "What can you do?"      │
                   │  • Passwords & Salts       │  • RBAC vs ABAC vs ACL     │
                   │  • Stateful Sessions/Redis │  • Ownership Guards (IDOR) │
                   │  • Stateless Tokens (JWT)  │  • Middleware Pipelines    │
                   │  • Asymmetric Signatures   │  • Least Privilege Principle│
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Takeaway |
|---|---------|---------------|
| 1 | **The Core Distinction: AuthN vs AuthZ** | Identity verification vs Permission boundaries. The Golden Rule of Security. |
| 2 | **The Stateless HTTP Dilemma** | Why passing credentials on every request is disastrous; The Handshake principle. |
| 3 | **Stateful Auth: Sessions & Cookies** | Server-side memory/Redis, `Set-Cookie`, `HttpOnly`, `SameSite`, and instant revocation. |
| 4 | **Cryptographic Foundations** | Symmetric (HMAC) vs Asymmetric (RSA/ECDSA), Diffie-Hellman Key Exchange. |
| 5 | **Stateless Auth: Tokens & JWT Deep-Dive** | Header.Payload.Signature anatomy, Zero-DB lookups, and the Revocation Dilemma. |
| 6 | **The Dual-Token Architecture** | Short-lived Access Tokens + Long-lived Refresh Token Rotation. |
| 7 | **Authorization Models (RBAC, ABAC, ACL)** | Coarse-grained roles vs Fine-grained contextual attributes. |
| 8 | **Production Security Traps & Vulnerabilities** | bcrypt vs SHA-256, LocalStorage vs Cookies, IDOR, Timing Attacks. |
| 9 | **Hands-On Code Architecture** | Production-ready Express/Node.js JWT & RBAC Middleware pipeline. |
| 10| **Master Cheatsheet & System Design Decision Matrix** | Interview comparison table: Stateful Sessions vs Stateless Tokens. |

---

## 1️⃣ The Core Distinction: AuthN vs AuthZ

> 💡 **The Golden Rule**: *You cannot authorize an entity until you have definitively authenticated them!* Conflating these two concepts leads to catastrophic security bugs like Broken Object Level Authorization (BOLA/IDOR).

```
                      THE TWO SECURITY GATES:
                      
                 [ Incoming Client Request ]
                             │
                             ▼
     ┌─────────────────────────────────────────────────┐
     │  GATE 1: AUTHENTICATION (AuthN)                 │
     │  Question: "Who are you?"                       │
     │  Proof: Password, Session Cookie, JWT Token     │
     └───────────────────────┬─────────────────────────┘
                             │
            ❌ Invalid Proof  │  ✅ Valid Identity (User ID: 42)
            ┌────────────────┴────────────────────────┐
            ▼                                         ▼
     [ 401 Unauthorized ]      ┌─────────────────────────────────────────────────┐
                               │  GATE 2: AUTHORIZATION (AuthZ)                  │
                               │  Question: "What are you allowed to do?"        │
                               │  Proof: Roles (Admin?), Permissions, Ownership  │
                               └───────────────────────┬─────────────────────────┘
                                                       │
                                      ❌ Forbidden      │  ✅ Allowed
                                      ┌────────────────┴────────────────┐
                                      ▼                                 ▼
                               [ 403 Forbidden ]          [ Execute Controller Logic ]
```

### 🆚 Conceptual Comparison:

| Feature | Authentication (**AuthN**) | Authorization (**AuthZ**) |
| :--- | :--- | :--- |
| **Core Question** | *"Who are you?"* (Identity verification) | *"What are you allowed to do?"* (Access control) |
| **Input Data** | Email, password, biometric, signature, token | User roles, permissions, resource owner ID |
| **Failure Status** | **`401 Unauthorized`** (Identity unverified) | **`403 Forbidden`** (Identity known, but access denied) |
| **Location** | Entry boundary (Auth Middleware) | Route level & Controller level (Permission Guards) |
| **Example** | Checking if login password matches the DB hash | Checking if User 42 can delete Invoice #908 |

---

## 2️⃣ The Stateless HTTP Dilemma & The Handshake Pattern

HTTP is fundamentally a **stateless protocol** (RFC 9110). Server memory me past requests ka koi record nahi hota.

```
  Naive Approach (Worst Practice):
  Client ──[ Request 1 + "user:pass" in Header ]──► Server (DB lookup)
  Client ──[ Request 2 + "user:pass" in Header ]──► Server (DB lookup)
  Client ──[ Request 3 + "user:pass" in Header ]──► Server (DB lookup)
  
  ❌ Problem: 
  1. Plain credentials travel over the network on EVERY single request (massive blast radius).
  2. Expensive password hash checking (bcrypt) on every single API call kills server CPU.
```

### 🤝 The First-Principles Solution: The Credential Handshake

```
                           THE HANDSHAKE PROTOCOL:

  Client                                                      Server
    │                                                           │
    │─── 1. POST /login (username + password) ─────────────────►│
    │                                                           │ 2. Verify Credentials
    │                                                           │    (Single expensive hash check)
    │                                                           │ 3. Generate Temporary Credential
    │                                                           │    (Session ID or Signed Token)
    │◄── 4. Set-Cookie: sid=xyz  OR  { accessToken: "jwt..." } ──│
    │                                                           │
    │─── 5. GET /dashboard (Cookie: sid=xyz / Bearer jwt) ─────►│
    │                                                           │ 6. Fast Validation (Cache or Math)
    │◄── 6. 200 OK + Dashboard Data ────────────────────────────│
```

---

## 3️⃣ Stateful Authentication: Sessions & Cookies

In traditional stateful authentication, the **server holds the source of truth** in its own storage (RAM, Database, or Redis).

```
                      STATEFUL SESSION ARCHITECTURE:

  [ Browser ]                                       [ Backend Server ]          [ Redis Cache ]
       │                                                    │                          │
       │── 1. POST /login (user, pass) ────────────────────►│                          │
       │                                                    │── 2. Create Session ────►│
       │                                                    │      sid: "sess_a89f"    │
       │                                                    │      data: { userId: 7 } │
       │◄── 3. 200 OK                                       │                          │
       │       Set-Cookie: sid=sess_a89f; HttpOnly; Secure  │                          │
       │                                                    │                          │
       │── 4. GET /orders (Cookie: sid=sess_a89f) ─────────►│                          │
       │                                                    │── 5. Lookup sid ────────►│
       │                                                    │◄── 6. User 7 Session ────│
       │◄── 7. 200 OK (Orders for User 7) ──────────────────│                          │
```

### 🛡️ Critical Cookie Security Attributes:
Jab backend browser ko `Set-Cookie` header bhejta hai, toh 3 flags lagana mandatory hai:
1. **`HttpOnly`**: Prevents client-side JavaScript (`document.cookie`) from reading the cookie. **Complete defense against token-stealing XSS attacks!**
2. **`Secure`**: Cookie sirf HTTPS (encrypted TLS) connection par transmit hoga. Plain HTTP par browser cookie drop kar dega.
3. **`SameSite`**: Cross-site request policy to prevent **CSRF (Cross-Site Request Forgery)**:
   - `SameSite=Strict`: Third-party website ke links ya form submissions se cookie kabhi nahi jayega.
   - `SameSite=Lax` (Default): Safe top-level navigations (links) pe cookie jayega, but cross-site POST requests pe block hoga.

### ⚖️ Stateful Sessions: The Architectural Tradeoff

| Advantages (Pros) | Bottlenecks (Cons) |
| :--- | :--- |
| **Instant Revocation**: User ko logout ya ban karna hai? Just `DEL session:sess_a89f` in Redis. Agli request instantly reject! | **Storage Overhead**: Millions of active users = Millions of keys in Redis memory. |
| **Small Payload**: Wire par sirf ek 32-character opaque string (`sid=...`) travel karti hai. | **Network I/O Latency**: Har ek API request par Redis ya Database me lookup karna padta hai. |
| **Tight Control**: Server session me stored data (role, status) dynamically modify kar sakta hai without issuing a new token. | **Distributed Bottleneck**: Multi-region architecture me Redis cache sync karna complex ho jata hai. |

---

## 4️⃣ The Cryptographic Bedrock: Symmetric vs Asymmetric

Stateless authentication (tokens) samajhne se pehle, cryptography ke fundamental building blocks samajhna zaroori hai.

```
                      SYMMETRIC vs ASYMMETRIC SIGNING:

  SYMMETRIC (HMAC - Single Shared Secret):
  
  [ Auth Service ]  ── Signs with 'SECRET_KEY_123' ──►  [ Token ]
  [ Order Service ] ── Verifies with 'SECRET_KEY_123'  ✅
  ⚠️ RISK: Agar Order Service compromise ho gaya, attacker naye valid tokens mint kar sakta hai!

  ─────────────────────────────────────────────────────────────────────────

  ASYMMETRIC (RSA / ECDSA - Public / Private Key Pair):
  
  [ Auth Service ]  ── Signs with PRIVATE KEY (Keep Secret!) ──►  [ Token ]
  [ Order Service ] ── Verifies with PUBLIC KEY (Shared openly) ✅
  [ Email Service ] ── Verifies with PUBLIC KEY (Shared openly) ✅
  🛡️ BENEFIT: Downstream services tokens VERIFY kar sakti hain, but MINT nahi kar sakti!
```

### 🤝 Diffie-Hellman Key Exchange (First Principles):
- **Problem**: Do computers (Client aur Server) ek public, untrusted internet par communicate kar rahe hain jahan har packet koi bhi sun sakta hai. Bina secret key share kiye shared encryption key kaise banayein?
- **Solution (Diffie-Hellman)**:
  1. Dono parties public math base numbers agree karti hain ($g$ aur $p$).
  2. Alice apna private secret $a$ chunti hai, aur Bob apna private secret $b$ chunta hai.
  3. Alice Bob ko $A = g^a \pmod p$ bhejti hai; Bob Alice ko $B = g^b \pmod p$ bhejta hai.
  4. Alice calculate karti hai: $K = B^a \pmod p = (g^b)^a \pmod p$.
  5. Bob calculate karta hai: $K = A^b \pmod p = (g^a)^b \pmod p$.
  - **Result**: Dono ke paas identical shared secret $K$ aa gaya, bina secret $a$ ya $b$ ko wire par transmit kiye!

---

## 5️⃣ Stateless Authentication: JSON Web Tokens (JWT) Deep-Dive

Token-based auth me **server session store maintain nahi karta**. Server token ke andar hi user ka data embed karta hai aur use cryptographically sign karke client ko de deta hai.

```
                             ANATOMY OF A JWT:
                             
  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTYiLCJuYW1lIjoiU291cmFiaCIsInJvbGUiOiJBRE1JTiIsImV4cCI6MTc5MTI5ODAwMH0.dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
  └──────────────────┬─────────────────┘ └───────────────────────────┬───────────────────────────┘ └─────────────────────────┬────────────────────────┘
                     ▼                                               ▼                                                     ▼
             PART 1: HEADER                                  PART 2: PAYLOAD                                       PART 3: SIGNATURE
        Base64UrlEncoded JSON                           Base64UrlEncoded Claims                               Mathematical Cryptographic Hash
        {                                               {                                                     HMACSHA256(
          "alg": "HS256",                                 "sub": "123456",                                      base64Url(header) + "." +
          "typ": "JWT"                                    "name": "Sourabh",                                    base64Url(payload),
        }                                                 "role": "ADMIN",                                      secretKey
                                                          "exp": 1791298000                                   )
                                                        }
```

> ⚠️ **CRITICAL SECURITY NOTE**: JWT Payload is **NOT ENCRYPTED**! It is merely **Base64URL encoded**. Any client, proxy, or hacker can decode it using `atob()` or jwt.io. **Never store passwords, secrets, or sensitive PII inside a JWT payload!**

### ⚡ Why JWTs are Fast: Zero Database Lookups
Jab request backend par aati hai:
1. Server `header` aur `payload` ko alag karta hai.
2. Server apne local `SECRET_KEY` ke sath signature recalculate karta hai:
   $$\text{ExpectedSig} = \text{HMAC}(\text{Base64}(H) + \text{"."} + \text{Base64}(P), \text{Secret})$$
3. Agar $\text{ExpectedSig} == \text{IncomingSig}$, request authentic hai!
4. Check if `Date.now() < payload.exp`. If valid, continue!
- **Time Complexity**: $O(1)$ CPU math computation (no database or cache round-trip).

---

### 💥 The Fundamental JWT Dilemma: The Revocation Problem

Because JWTs are purely stateless, **the server cannot revoke a valid token before its expiration!**

```
  Scenario:
  1. User logs in, gets JWT with 7-day expiration.
  2. Day 2: User's laptop is stolen, or Admin bans the user.
  3. Admin marks user as "BANNED" in the database.
  4. Attacker uses stolen JWT ➔ Server validates cryptographic signature ➔ VALID! ✅
  5. Attacker successfully accesses user's bank account for the next 5 days! 😱
```

---

## 6️⃣ The Production Solution: The Dual-Token Architecture

To combine the scalability of stateless tokens with the security of stateful revocation, production systems use a **Dual-Token Pattern**:

```
┌────────────────────────┬────────────────────────┬────────────────────────────────────────────┐
│ Token Type             │ Lifetime               │ Storage Location                           │
├────────────────────────┼────────────────────────┼────────────────────────────────────────────┤
│ **Access Token (JWT)** │ Very Short (10-15 min) │ Memory / Short-lived Cookie (Stateless)    │
│ **Refresh Token**      │ Long (7-30 days)       │ `HttpOnly`, `Secure` Cookie (Stored in DB) │
└────────────────────────┴────────────────────────┴────────────────────────────────────────────┘
```

```
                     DUAL-TOKEN ROTATION WORKFLOW:

  Client                                                            Server
    │                                                                 │
    │─── 1. API Call (Authorization: Bearer <Access Token>) ─────────►│
    │◄── 2. 401 Unauthorized (Error: "Token Expired") ────────────────│
    │                                                                 │
    │─── 3. POST /auth/refresh (Cookie: refreshToken=rt_abc123) ─────►│
    │                                                                 │ 4. Check Redis/DB:
    │                                                                 │    Is rt_abc123 valid & active?
    │                                                                 │ 5. ROTATE: Invalidate rt_abc123,
    │                                                                 │    Generate new rt_xyz999 + new JWT!
    │◄── 6. 200 OK + New Access Token + New Refresh Token Cookie ─────│
    │                                                                 │
    │─── 7. Re-try API Call with New Access Token ───────────────────►│
    │◄── 8. 200 OK (Success!) ────────────────────────────────────────│
```

- **Blast Radius Reduction**: Agar Access Token chori bhi ho jaye, attacker ke paas sirf 10 minutes hote hain.
- **Instant Revocation**: User logout karta hai ya admin ban karta hai, toh backend sirf **Refresh Token** ko DB/Redis se delete karta hai. 10 minutes baad access hamesha ke liye band!

---

## 7️⃣ Authorization Models: RBAC vs ABAC vs ACL

Jab identity confirm ho jaye (AuthN passed), tab Authorization (AuthZ) engine decide karta hai ki action allow karna hai ya deny.

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                AUTHORIZATION PATTERNS COMPARISON                                 │
├──────────────┬──────────────────────────────┬──────────────────────────────────┬─────────────────┤
│ Model        │ Decision Based On            │ Real-World Example               │ Granularity     │
├──────────────┼──────────────────────────────┼──────────────────────────────────┼─────────────────┤
│ **RBAC**     │ User's assigned **Role**     │ "Only `ADMIN` can view logs"     │ Coarse-grained  │
│ **ABAC**     │ User + Resource + Env Context│ "User can edit IF owner AND <5pm"│ Fine-grained    │
│ **ACL**      │ Resource-level User mapping  │ "File A shared with [Alice, Bob]"│ Per-Object List │
└──────────────┴──────────────────────────────┴──────────────────────────────────┴─────────────────┤
```

### 1. RBAC (Role-Based Access Control):
```javascript
// Coarse check
if (!user.roles.includes("FINANCE_ADMIN")) {
  throw new ForbiddenError("Insufficient role permissions");
}
```

### 2. ABAC (Attribute-Based Access Control):
```javascript
// Fine-grained contextual policy
const canEditDocument = (user, document, env) => {
  const isOwner = document.authorId === user.id;
  const isDraft = document.status === "DRAFT";
  const isWorkingHours = env.currentHour >= 9 && env.currentHour <= 18;
  return (isOwner && isDraft) || user.role === "SUPER_ADMIN";
};
```

---

## 8️⃣ Production Security Pitfalls & Defense-in-Depth

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       CRITICAL BACKEND SECURITY TRAPS                       │
├──────────────────────────┬──────────────────────────────────────────────────┤
│ 1. Fast Hash Algorithms  │ NEVER hash passwords with MD5, SHA-1, or SHA-256!│
│                          │ Modern GPUs compute billions of SHA-256/sec.     │
│                          │ Use slow KDFs: **bcrypt**, **scrypt**, or        │
│                          │ **Argon2id** with salt & high cost factor.       │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ 2. Token in LocalStorage │ JavaScript has access to `window.localStorage`.  │
│                          │ A single malicious npm dependency or XSS script  │
│                          │ can steal all tokens! Use `HttpOnly` cookies.    │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ 3. IDOR Vulnerabilities  │ Insecure Direct Object Reference: Checking if    │
│                          │ user is logged in, but forgetting to check if    │
│                          │ they own the resource (`req.params.id == owner`).│
├──────────────────────────┼──────────────────────────────────────────────────┤
│ 4. Timing Attacks        │ Standard string equality (`a === b`) short-      │
│                          │ circuits on the first mismatched byte, leaking   │
│                          │ key length. Use `crypto.timingSafeEqual()`.      │
└──────────────────────────┴──────────────────────────────────────────────────┘
```

---

## 9️⃣ Hands-On Production Architecture: Auth Pipeline in Node.js

Production-grade clean architecture for Authentication & RBAC Authorization Middleware:

```javascript
/**
 * Production Auth & RBAC Authorization Pipeline
 * Demonstrates: Hashing, JWT verification, Request Context, and RBAC Guard
 */
const crypto = require('crypto');

// ============================================================================
// 1. TIMING-SAFE COMPARISON HELPER
// ============================================================================
function timingSafeEqualStr(a, b) {
  const bufA = Buffer.from(a);
  const bufB = Buffer.from(b);
  if (bufA.length !== bufB.length) {
    // Prevent length leak by running comparison against dummy buffer
    crypto.timingSafeEqual(bufA, bufA);
    return false;
  }
  return crypto.timingSafeEqual(bufA, bufB);
}

// ============================================================================
// 2. AUTHENTICATION MIDDLEWARE (AuthN: "Who are you?")
// ============================================================================
function authenticateToken(secretKey) {
  return (req, res, next) => {
    const authHeader = req.headers['authorization'];
    const token = authHeader && authHeader.split(' ')[1]; // "Bearer <TOKEN>"

    if (!token) {
      return res.status(401).json({
        error: "Unauthorized",
        message: "No bearer authentication token provided."
      });
    }

    try {
      // Decode JWT parts (Header.Payload.Signature)
      const parts = token.split('.');
      if (parts.length !== 3) {
        return res.status(401).json({ error: "Malformed token format." });
      }

      const [headerB64, payloadB64, signatureB64] = parts;
      
      // Cryptographic signature verification
      const expectedSignature = crypto
        .createHmac('sha256', secretKey)
        .update(`${headerB64}.${payloadB64}`)
        .digest('base64url');

      if (!timingSafeEqualStr(signatureB64, expectedSignature)) {
        return res.status(401).json({ error: "Tampered or invalid token signature." });
      }

      // Check Expiration (exp claim)
      const payload = JSON.parse(Buffer.from(payloadB64, 'base64url').toString('utf-8'));
      const nowInSeconds = Math.floor(Date.now() / 1000);
      if (payload.exp && payload.exp < nowInSeconds) {
        return res.status(401).json({ error: "Token has expired. Please refresh." });
      }

      // ATTACH IDENTITY TO REQUEST CONTEXT
      req.user = {
        id: payload.sub,
        email: payload.email,
        roles: payload.roles || []
      };

      next(); // AuthN passed! Proceed to next middleware
    } catch (err) {
      return res.status(401).json({ error: "Invalid token payload.", details: err.message });
    }
  };
}

// ============================================================================
// 3. AUTHORIZATION GUARD (AuthZ: "What are you allowed to do?")
// ============================================================================
function requireRoles(...allowedRoles) {
  return (req, res, next) => {
    // Prerequisite: AuthN must have executed first!
    if (!req.user) {
      return res.status(500).json({ error: "Misconfigured server: AuthN must precede AuthZ." });
    }

    const hasRole = req.user.roles.some(role => allowedRoles.includes(role));
    if (!hasRole) {
      return res.status(403).json({
        error: "Forbidden",
        message: `Access denied. Required roles: [${allowedRoles.join(', ')}].`
      });
    }

    next(); // AuthZ passed! Proceed to Controller
  };
}

// ============================================================================
// 4. RESOURCE OWNERSHIP GUARD (IDOR Prevention)
// ============================================================================
function requireResourceOwnership(getResourceOwnerIdAsync) {
  return async (req, res, next) => {
    const resourceId = req.params.id;
    const ownerId = await getResourceOwnerIdAsync(resourceId);

    // Allow if user owns resource OR is a Super Admin
    if (req.user.id !== ownerId && !req.user.roles.includes("SUPER_ADMIN")) {
      return res.status(403).json({
        error: "Forbidden",
        message: "You do not have permission to modify this resource."
      });
    }

    next();
  };
}

module.exports = {
  authenticateToken,
  requireRoles,
  requireResourceOwnership
};
```

---

## 🧠 Master Cheatsheet & System Design Decision Matrix

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                   STATEFUL SESSIONS vs STATELESS JWT: ARCHITECTURAL DECISION MATRIX            │
├─────────────────────┬─────────────────────────────────┬────────────────────────────────────────┤
│ Dimension           │ Stateful Session (Redis/DB)     │ Stateless Token (JWT)                  │
├─────────────────────┼─────────────────────────────────┼────────────────────────────────────────┤
│ **Scaling Model**   │ Requires centralized cache/DB   │ Horizontally infinite (zero DB I/O)    │
│ **Revocation Speed**│ **Instant** (Delete key)        │ Difficult (Requires short exp + RT)    │
│ **Wire Overhead**   │ Tiny (~32 byte UUID cookie)     │ Larger (300-800 bytes per request)     │
│ **Microservices**   │ Complex (Every service hits DB) │ **Ideal** (Public Key local validation)│
│ **Best Used For**   │ Web apps, Banking, Dashboards   │ Mobile Apps, Public APIs, Microservices│
└─────────────────────┴─────────────────────────────────┴────────────────────────────────────────┘
```

### 🧭 System Design Interview Rules of Thumb:
1. **Public Web Dashboard / Monolith?** $\rightarrow$ Use **Session Cookies** (`HttpOnly`, `SameSite=Strict`, stored in Redis). Fast, zero token management on frontend, and instant revocation.
2. **Distributed Microservices / High-Scale Mobile App?** $\rightarrow$ Use **Dual-Token JWTs** (RS256 Asymmetric). Auth service signs with Private Key; microservices verify locally with Public Key without touching any database.
3. **Third-Party Integrations?** $\rightarrow$ Use **OAuth 2.0 with PKCE** for delegated authorization. Never ask users for third-party passwords.

---

> **Next**: Backend Engineering Day 5 — Database Indexing, Query Optimization & Transaction Isolation Levels 🚀
