# 🧪 Backend Engineering Day 13 — Testing for Backend Engineers: Mocks, TDD & Coverage from First Principles

> **Lecture Reference**: [26. Testing for Backend Engineers: mocks, TDD and coverage](https://youtu.be/HgVrfHX92y4)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles*  
> **Duration**: ~1h 25m | **Core Focus**: Building confidence to deploy on Fridays. The Test Pyramid, the 5 Test Doubles (Dummy, Stub, Spy, Mock, Fake), Dependency Injection & Functional Core, Testcontainers for real Postgres testing, TDD (Red-Green-Refactor), Flaky Tests, and why **Mutation Testing (Stryker)** exposes the 100% Code Coverage lie.

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │             THE BACKEND TESTING ARCHITECTURE            │
                   ├────────────────────────────┬────────────────────────────┤
                   │  PART 1: TESTING STRATEGY  │  PART 2: INFRA & QUALITY   │
                   │  • Why Tests Matter (AAA)  │  • Testcontainers (Docker) │
                   │  • The Testing Pyramid     │  • Mocking Time & Network  │
                   │  • The 5 Test Doubles      │  • TDD (Red-Green-Refactor)│
                   │  • Functional Core Pattern │  • Flaky Test Causes       │
                   │  • Dependency Injection    │  • Coverage vs Stryker Mut.│
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Focus & Simple Example |
|---|---------|-----------------------------|
| 1 | **A Backend with Zero Tests: What a Test Actually Is** | The Fear of Refactoring & the **AAA** (Arrange, Act, Assert) mental model. |
| 2 | **The Testing Pyramid & Test Sizes** | Unit (Fast/Isolated) vs Integration (DB/API) vs End-to-End (Browser/Flow). |
| 3 | **The 5 Test Doubles Demystified** | Clear examples of **Dummy**, **Stub**, **Spy**, **Mock**, and **Fake**. |
| 4 | **Design for Testability: Functional Core & DI** | Separating pure business math from side-effect I/O (Databases/HTTP). |
| 5 | **Testing Real Infrastructure: Testcontainers, Time & Network** | Why SQLite lies in Postgres tests. Using Docker Testcontainers & Fake Clocks. |
| 6 | **TDD Workflow: Red, Green, Refactor** | Writing the failing specification first before implementing logic. |
| 7 | **Flaky Tests: The Cancer of CI/CD** | Non-deterministic failures (sleeps, shared DB state, race conditions). |
| 8 | **The 100% Coverage Lie & Mutation Testing (Stryker)** | Line coverage vs Bug detection. Injecting mutants (`>` to `<`) to audit tests. |
| 9 | **Complexity & The Static Analysis Shield** | Cyclomatic vs Cognitive Complexity, Type Checkers, Linters & Formatters. |
| 10| **Master Cheatsheet & Testing Rules of Thumb** | Fast mental models and production testing checklist. |

---

## 1️⃣ A Backend with Zero Tests: What a Test Actually Is

> 💡 **First Principle**: *Without automated tests, every single code change is a gamble. You stop refactoring ugly legacy code out of fear of breaking production.*

Every automated test in any language follows one universal 3-step structure (**AAA Pattern**):

```javascript
// The AAA Pattern (Arrange - Act - Assert)
test('calculateDiscount applies 20% off for VIP users', () => {
  // 1. ARRANGE: Set up inputs and preconditions
  const user = { id: 1, tier: 'VIP' };
  const cartTotal = 1000;

  // 2. ACT: Execute the target function under test
  const finalPrice = calculateDiscount(user, cartTotal);

  // 3. ASSERT: Verify the actual output matches expectation
  expect(finalPrice).toBe(800);
});
```

---

## 2️⃣ The Testing Pyramid & Test Sizes

```
                                   /\
                                  /  \       E2E TESTS (5-10%)
                                 /    \      • Slowest (Seconds/Minutes)
                                /──────\     • Real Browser + API + DB
                               /        \    
                              /  INTEGR. \   INTEGRATION TESTS (20-30%)
                             /   TESTS    \  • Medium speed (Milliseconds)
                            /──────────────\ • Real Service + Real DB (Testcontainers)
                           /                \
                          /    UNIT TESTS    \ UNIT TESTS (60-70%)
                         /                    \• Blazingly fast (Microseconds)
                        /──────────────────────\• Isolated pure functions (Zero network/DB)
```

| Test Type | Scope | Speed | Real Dependencies? | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Unit** | Single function / class | **< 1 ms** | ❌ None (Pure / Doubles) | Verify business logic, edge cases, math. |
| **Integration** | Module boundaries | **50–500 ms** | ✅ Real DB / Redis | Verify SQL queries, transactions, HTTP wiring. |
| **End-to-End** | Full deployed system | **Seconds** | ✅ Everything real | Verify critical user flows (Signup $\rightarrow$ Checkout). |

---

## 3️⃣ The 5 Test Doubles Demystified (With Examples)

Developers loosely call everything a "Mock", but there are **5 distinct Test Doubles**:

```
┌─────────────┬───────────────────────────────────────────┬──────────────────────────────────────────┐
│ Double Type │ Exact Behavior                            │ Simple Backend Example                   │
├─────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┤
│ **1. Dummy**│ Passed only to fill required arguments;   │ Passing `dummyLogger = {}` to a service  │
│             │ never actually called or read.            │ constructor when testing pricing math.   │
├─────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┤
│ **2. Stub** │ Returns hardcoded canned responses;       │ `paymentStub.charge = () => ({ ok: true })`│
│             │ ignores actual logic.                     │ so tests don't hit real Stripe servers.  │
├─────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┤
│ **3. Spy**  │ Wraps a real/stub function and **records**│ Checking `expect(emailSpy).toHaveBeenCalledTimes(1)`│
│             │ how many times & with what args it ran.   │ and verifying it received `'a@b.com'`.   │
├─────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┤
│ **4. Mock** │ Pre-programmed with strict **behavioral** │ Asserts *interaction*: fails the test if │
│             │ expectations (fails if call order/args off)| `repo.save()` wasn't called exactly once.|
├─────────────┼───────────────────────────────────────────┼──────────────────────────────────────────┤
│ **5. Fake** │ A **real working lightweight**            │ An `InMemoryUserRepository` using a JS   │
│             │ implementation (not production-grade).    │ `Map()` instead of connecting to Postgres.|
└─────────────┴───────────────────────────────────────────┴──────────────────────────────────────────┘
```

---

## 4️⃣ Design for Testability: Functional Core & Dependency Injection

### ❌ The Untestable Code Trap:
```javascript
// ❌ IMPOSSIBLE TO UNIT TEST WITHOUT A LIVE DATABASE!
async function processOrder(orderId) {
  const db = new PostgresClient('postgres://prod...'); // Hardcoded dependency!
  const order = await db.query('SELECT * FROM orders WHERE id = $1', [orderId]);
  const tax = order.amount * 0.18; // Business logic trapped inside DB I/O!
  await db.query('UPDATE orders SET tax = $1 WHERE id = $2', [tax, orderId]);
}
```

### ✅ The Fix: Dependency Injection (DI) + Functional Core, Imperative Shell

```
                     FUNCTIONAL CORE, IMPERATIVE SHELL:

  ┌──────────────────────────────────────────────────────────────────┐
  │ IMPERATIVE SHELL (Thin, Side-Effect Layer)                       │
  │ • Reads HTTP request, fetches row from DB, calls Functional Core,│
  │   writes result back to DB. (Tested via Integration Tests).      │
  │                                                                  │
  │     ┌──────────────────────────────────────────────────────┐     │
  │     │ FUNCTIONAL CORE (Pure Business Logic)                │     │
  │     │ • Pure functions: `calculateTax(amount, region)`     │     │
  │     │ • ZERO network, ZERO DB, ZERO side effects!          │     │
  │     │ • 100% Unit Testable in microseconds with ZERO mocks!│     │
  │     └──────────────────────────────────────────────────────┘     │
  └──────────────────────────────────────────────────────────────────┘
```

---

## 5️⃣ Testing Real Infrastructure: Testcontainers, Time & Network

### 🐳 1. Databases: Why Mocking Postgres or Using SQLite Lies to You
- **The Trap**: Many teams run unit tests on **SQLite in-memory** to avoid spinning up PostgreSQL.
- **Why it breaks**: SQLite does NOT support Postgres `JSONB`, `ARRAY` types, `TIMESTAMPTZ`, or Postgres MVCC locking! Your tests pass in CI, and production SQL crashes!
- **The Solution: Testcontainers**:
  - Automatically spins up a **real, disposable PostgreSQL Docker container** before your integration test suite runs, executes real migrations + real SQL queries, and destroys the container when done!

### ⏰ 2. Testing Time & External Networks
- **Time**: Never rely on `new Date()` or `Date.now()` directly when testing JWT expiration or subscription billing cycles. Inject a **Clock interface** or use **Fake Timers** (`vi.setSystemTime('2026-12-31')`) to jump 30 days into the future in 1 millisecond!
- **Network**: Never call live 3rd-party APIs (Stripe, Twilio) in tests. Intercept outbound HTTP at the socket/adapter level (using `nock` or `MSW`) to simulate `200 OK`, `429 Rate Limit`, or `504 Gateway Timeout`.

---

## 6️⃣ TDD Workflow: Red, Green, Refactor

**Test-Driven Development (TDD)** flips the script: you write the test *before* writing the production code.

```
                        THE TDD CYCLE (3 STRICT PHASES):

       ┌──────────────────────────────────────────────────────────────────┐
       │                                                                  │
       ▼                                                                  │
  [ 1. RED ] ──► Write a test for a feature that doesn't exist yet.       │
       │         Run test ➔ Verify it FAILS! (Proves test isn't broken).  │
       │                                                                  │
       ▼                                                                  │
  [ 2. GREEN ] ──► Write the *simplest, minimal* code to pass the test.   │
       │           Don't worry about perfection yet. Make it pass!        │
       │                                                                  │
       ▼                                                                  │
  [ 3. REFACTOR ] ──► Clean up duplication, improve naming & structure.   │
                      Tests stay GREEN ➔ Zero regression guaranteed! ─────┘
```

---

## 7️⃣ Flaky Tests: The Cancer of CI/CD

A **Flaky Test** is a test that passes and fails randomly without any changes to the code. Once developers stop trusting red builds, the entire test suite becomes useless!

### 🚨 Top 4 Causes of Flaky Tests:
1. **`sleep(500)` / Hardcoded Timeouts**: Waiting 500ms hoping an async background job finishes. Under heavy CI CPU load, it takes 600ms $\rightarrow$ Random Failure! (**Fix: Poll until condition or await explicit events**).
2. **Shared Mutable Database State**: Test A inserts `user@test.com`, Test B runs in parallel and fails with Duplicate Key error! (**Fix: Isolate each test inside its own rolled-back DB transaction or unique schema**).
3. **Time Zone & Midnight Bugs**: Tests passing in IST (+05:30) and failing in UTC CI servers.
4. **Hitting Live Internet APIs**: External API rate limits or network blips fail your build.

---

## 8️⃣ The 100% Coverage Lie & Mutation Testing (Stryker)

### ❌ Why Line Coverage Lies:
```javascript
function isAdult(age) {
  return age >= 18;
}

// Bad Test:
test('runs isAdult', () => {
  isAdult(20); // ZERO assertions! No `expect()`!
});
// Code Coverage Report: 100% Lines Covered! ✅ (Completely useless test!)
```
- **Code Coverage** only tells you which lines were **executed**, NOT whether your assertions actually verified correctness!

---

### 🧬 Mutation Testing (e.g., Stryker): Testing Your Tests!
How do you measure the real quality of your test suite? **Mutation Testing!**

```
                        HOW STRYKER MUTATION TESTING WORKS:

  1. Your Original Code:        `if (age >= 18) return true;`
  2. Stryker Injects Mutants:   
     • Mutant A: `if (age > 18)`    (Boundary mutated!)
     • Mutant B: `if (age < 18)`    (Operator flipped!)
     • Mutant C: `if (true)`        (Condition removed!)
  3. Stryker Re-runs Your Test Suite against EACH Mutant:
     • If a test FAILS ──► **Mutant KILLED!** ✅ (Your tests caught the bug!)
     • If all tests PASS ─► **Mutant SURVIVED!** 😱 (Weak test! You missed an edge case!)
```
- Notice that if you only tested `isAdult(20)` and `isAdult(10)`, **Mutant A (`age > 18`) SURVIVES**! Mutation testing forces you to add the exact boundary test `isAdult(18)`.

---

## 9️⃣ Complexity & The Static Analysis Shield

Before unit tests even run, cheap automated tools catch 60%+ of bugs in seconds:

```
                         THE STATIC ANALYSIS SHIELD:

  1. Formatters (Prettier / Black)   ──► Eliminates style debates & messy diffs.
  2. Linters (ESLint / Ruff)         ──► Catches unused vars, security anti-patterns.
  3. Type Checkers (TypeScript / Mypy)──► Eliminates entire classes of `null` & typo bugs.
  4. Unit & Integration Tests        ──► Verifies business logic & DB behavior.
```

- **Cyclomatic Complexity**: Number of independent execution paths (`if`, `else`, `for`, `case`). High cyclomatic complexity = Exponentially more unit tests needed!
- **Cognitive Complexity**: How hard the code is for a human brain to read (deeply nested loops inside `if` inside `try/catch`). Keep functions small and flat using **Early Returns**.

---

## 🧠 Master Cheatsheet & Testing Rules of Thumb

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                           BACKEND TESTING PRODUCTION GOLDEN RULES                           │
├─────────────────────┬───────────────────────────────────────────────────────────────────────┤
│ Rule                │ Engineering Action                                                    │
├─────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ **Architecture**    │ Separate pure math (**Functional Core**) from DB/HTTP I/O (**Shell**).│
│ **Test Doubles**    │ Use **Fakes/Stubs** at boundaries; avoid over-mocking internal calls. │
│ **Databases**       │ Never test Postgres SQL on SQLite. Use **Testcontainers** (Docker).   │
│ **Time & Network**  │ Inject Clocks & intercept HTTP so tests never depend on real time/net.│
│ **Coverage Metric** │ Treat line coverage as a floor, use **Mutation Testing** for truth.   │
│ **Flakiness**       │ Delete or fix flaky tests immediately; never ignore red CI pipelines. │
└─────────────────────┴───────────────────────────────────────────────────────────────────────┘
```

---

> **Series Complete!** You have mastered the core Backend from First Principles curriculum: from HTTP Wire Anatomy, AuthN/AuthZ, Layered Architecture, REST API Design, PostgreSQL Internals, Caching, Security, Scaling, Concurrency, and Production Testing! 🎉
