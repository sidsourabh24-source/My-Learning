# ⚡ Backend Engineering Day 12 — Concurrency & Parallelism: IO-Bound vs CPU-Bound from First Principles

> **Lecture Reference**: [22. Concurrency & Parallelism: IO Bound vs CPU Bound](https://youtu.be/bs9MEYRTA30)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles*  
> **Duration**: ~1h 30m | **Core Focus**: Demystifying how modern backends handle thousands of concurrent requests without melting the CPU. Concurrency vs Parallelism, IO-Bound vs CPU-Bound workloads, the cost of OS Threads & Context Switching, the Event Loop (epoll/kqueue), Async/Await state machines, Goroutines/Virtual Threads (M:N model), Race Conditions, and Mutexes vs Channels.

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │             CONCURRENCY & RUNTIME ARCHITECTURES         │
                   ├────────────────────────────┬────────────────────────────┤
                   │  PART 1: THE CORE CONCEPTS │  PART 2: RUNTIME MODELS    │
                   │  • Concurrency vs Parallel │  • OS Threads & Context Sw │
                   │  • IO-Bound vs CPU-Bound   │  • Event Loop & Non-Block  │
                   │  • The Cost of Blocking    │  • Async/Await Under Hood  │
                   │  • Rob Pike's Definition   │  • Virtual Threads/Go M:N  │
                   ├────────────────────────────┼────────────────────────────┤
                   │  PART 3: RACE CONDITIONS   │  PART 4: SUMMARY & MATRIX  │
                   │  • Shared State Hazards    │  • Cheatsheet & Rules      │
                   │  • Mutexes & Locks         │  • Language Runtime Matrix │
                   │  • Channels & CSP Model    │  • Decision Flowchart      │
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Focus & Real-World Example |
|---|---------|---------------------------------|
| 1 | **Concurrency vs Parallelism: The Mental Model** | Rob Pike's definition: Dealing with many things vs Doing many things at once. |
| 2 | **Workload Taxonomy: IO-Bound vs CPU-Bound** | Waiting for network/disk sockets vs Burning raw CPU clock cycles. |
| 3 | **The OS Threading Model & The C10K Problem** | Thread stack memory (1-8MB), kernel context switching, and thread pool exhaustion. |
| 4 | **The Event Loop Architecture (Non-Blocking I/O)** | Single thread handling 100,000 connections via OS notifications (`epoll`/`kqueue`). |
| 5 | **How Async/Await Works Under the Hood** | Compiler-generated State Machines, microtasks, and cooperative resumption. |
| 6 | **Virtual Threads & Goroutines (The M:N Model)** | Multiplexing 1,000,000 lightweight 2KB green threads over 8 OS kernel threads. |
| 7 | **Race Conditions & Critical Sections** | The shared counter disaster (`count++`), atomicity, and memory visibility. |
| 8 | **Synchronization: Mutexes vs Channels (CSP)** | "Do not communicate by sharing memory; share memory by communicating." |
| 9 | **Master Cheatsheet & Runtime Decision Matrix** | Comparison of Node.js vs Go vs Java vs Python for backend engineering. |

---

## 1️⃣ Concurrency vs Parallelism: The Mental Model

> 🗣️ *"Concurrency is about **structure** (dealing with a lot of things at once). Parallelism is about **execution** (doing a lot of things at once)."* — Rob Pike (Creator of Go)

```
                         THE JUGGLER vs THE MULTI-CORE TEAM:

  CONCURRENCY (1 Juggler, 3 Balls):
  • 1 CPU Core switches rapidly between Task A, Task B, and Task C.
  • At any exact nanosecond, only ONE task is running.
  • Progress is made on all three by time-slicing (Interleaved execution).

  PARALLELISM (3 People, 3 Balls):
  • 3 separate physical CPU Cores.
  • Core 1 runs Task A, Core 2 runs Task B, Core 3 runs Task C simultaneously!
  • Truly executed at the exact same physical instant.
```

- **Concurrency** enables your server to accept 10,000 incoming web sockets without blocking.
- **Parallelism** uses multiple CPU cores to compute video encoding or machine learning calculations simultaneously.

---

## 2️⃣ Workload Taxonomy: IO-Bound vs CPU-Bound

Understanding which bottleneck your code faces determines your entire architecture:

```
┌─────────────────────────────────┬─────────────────────────────────┐
│ IO-BOUND WORKLOAD               │ CPU-BOUND WORKLOAD              │
├─────────────────────────────────┼─────────────────────────────────┤
│ • Spends 95% of time **waiting**│ • Spends 95% of time **burning**│
│   for external hardware/network.│   CPU clock cycles.             │
│ • Examples:                     │ • Examples:                     │
│   - Database SQL queries (50ms) │   - Video compression (FFmpeg)  │
│   - Calling 3rd-party Stripe API│   - Password hashing (Argon2id) │
│   - Reading file from NVMe SSD  │   - Image resizing / ML inference│
│ • Bottleneck: Network & Sockets │ • Bottleneck: CPU Core Speed    │
│ • Solution: **Non-blocking I/O**│ • Solution: **Multi-Core &      │
│   & Event Loops / Async.        │   Worker Threads / Multiprocess│
└─────────────────────────────────┴─────────────────────────────────┘
```

```
                        TIMELINE OF AN IO-BOUND REQUEST:

  CPU Active (0.2ms)    Waiting for Postgres Database (49.8ms)      CPU Active (0.2ms)
  [ Parse JSON ] ───► [ Zzz... CPU Idle Waiting for Socket Bytes ] ───► [ Serialize JSON ]
  
  ❌ Synchronous Disaster: CPU core is locked, frozen, and completely wasted for 49.8ms!
  ✅ Asynchronous Superpower: CPU yields the core to handle 200 other requests while DB works!
```

---

## 3️⃣ The OS Threading Model & The C10K Problem

In traditional web servers (like classic Apache HTTP Server), every incoming request spawned a dedicated **OS Kernel Thread**:

```
                       THREAD-PER-CONNECTION DISASTER:

  Request 1 ──► OS Thread 1 (Allocates 8MB Stack RAM) ──► Waits for DB (Idle)
  Request 2 ──► OS Thread 2 (Allocates 8MB Stack RAM) ──► Waits for DB (Idle)
  ...
  Request 10,000 ──► 10,000 Threads x 8MB = 80 GB RAM just for empty idle stacks! 💥
```

### 🛑 Why OS Threads Break Down at Scale:
1. **Memory Overhead**: Each OS thread reserves 1MB to 8MB of virtual memory for its stack.
2. **Context Switching Penalty**: When the OS switches CPU execution between 5,000 threads, the CPU spends more time **saving/restoring registers and trashing L1/L2 caches** than doing actual application work!
3. **The C10K Problem**: Classic servers collapsed when handling 10,000 concurrent connections.

---

## 4️⃣ The Event Loop Architecture (Non-Blocking I/O)

Node.js, Nginx, Redis, and Python's `asyncio` solved the C10K problem using **Non-Blocking OS System Calls**:

```
                     THE EVENT LOOP & OS NOTIFICATION ENGINE:

   [ Client 1 ]  [ Client 2 ]  [ Client 3 ] ... [ Client 10,000 ]
         │             │             │                  │
         └─────────────┼─────────────┼──────────────────┘
                       ▼
            ┌───────────────────────────────────┐
            │ SINGLE-THREADED EVENT LOOP        │
            │ (Picks up events & delegates)     │
            └─────────────────┬─────────────────┘
                              │ Registers sockets with OS Kernel
                              ▼
            ┌───────────────────────────────────┐
            │ OS MULTIPLEXER (epoll / kqueue)   │ ──► Kernel monitors sockets in hardware!
            └─────────────────┬─────────────────┘
                              │ Socket receives data from DB/Network
                              ▼
            [ Kernel notifies Event Loop: "Client 2 data is ready!" ]
            [ Event Loop resumes callback / Promise for Client 2!   ]
```

- **`epoll` (Linux) / `kqueue` (macOS)**: Instead of 10,000 threads waiting, a single thread registers 10,000 file descriptors with the OS kernel. The kernel alerts the thread only when actual bytes arrive!
- **Memory Footprint**: Drop from 80 GB RAM down to **~50 MB RAM**!

---

## 5️⃣ How Async/Await Works Under the Hood

`async/await` is **NOT** multi-threading! It is syntactic sugar for **Compiler-Generated State Machines**:

```javascript
// What you write:
async function fetchUserOrders(userId) {
  const user = await db.users.find(userId);      // <-- PAUSE POINT 1
  const orders = await db.orders.find(user.id);  // <-- PAUSE POINT 2
  return { user, orders };
}
```

```
                     COMPILER STATE MACHINE TRANSFORMATION:

  STATE 0: Start function ➔ Call `db.users.find(userId)`
           Attach Promise Callback ➔ SUSPEND & YIELD CPU back to Event Loop!
           (Event Loop processes other requests...)
           
  STATE 1: When DB returns ➔ Event Loop pops callback from Microtask Queue!
           Restore local variables ➔ Resume at Pause Point 1!
           Call `db.orders.find(user.id)` ➔ SUSPEND & YIELD CPU again!
           
  STATE 2: When Orders return ➔ Restore variables ➔ Return final object!
```
- While awaiting, **zero CPU threads are blocked**. The thread is free to serve other users!

---

## 6️⃣ Virtual Threads & Goroutines (The M:N Model)

What if you want the clean, straightforward code of synchronous blocking, but the lightweight scale of async?  
Enter **Go (Goroutines)** and **Java 21+ (Virtual Threads)**:

```
                            THE M:N THREADING MODEL:

    [ Goroutine 1 ] [ Goroutine 2 ] [ Goroutine 3 ] ... [ Goroutine 100,000 ]  (User Space: ~2KB RAM each)
          │               │               │                     │
          └───────────────┴───────┬───────┴─────────────────────┘
                                  ▼
                   [ Go / Java Runtime Scheduler ]
                                  ▼
                 ┌─────────────────────────────────┐
                 │ OS KERNEL THREAD POOL           │  (Kernel Space: Exactly 8 Threads
                 │ [ Thread 1 ] ... [ Thread 8 ]   │   matching 8 CPU Cores!)
                 └─────────────────────────────────┘
```

```
┌──────────────────┬─────────────────────────────┬────────────────────────────────────────────┐
│ Feature          │ OS Kernel Thread            │ Goroutine / Virtual Thread                 │
├──────────────────┼─────────────────────────────┼────────────────────────────────────────────┤
│ **Memory Size**  │ 1MB – 8MB fixed stack       │ **~2 KB initial stack** (Grows dynamic)    │
│ **Creation Cost**│ Expensive OS syscall        │ Instant user-space heap allocation         │
│ **Switching**    │ Slow kernel context switch  │ Fast user-space cooperatively scheduled    │
│ **Capacity**     │ Thousands max per server    │ **Millions concurrently on 1 machine!**    │
└──────────────────┴─────────────────────────────┴────────────────────────────────────────────┘
```

---

## 7️⃣ Race Conditions & Shared State Hazards

When multiple concurrent tasks read and write to the same memory location, bugs happen:

```
                      THE CLASSIC RACE CONDITION DISASTER:

  Shared Variable in Memory: `balance = 100`
  
  Thread A (Withdraw $80)                 Thread B (Withdraw $80)
  ───────────────────────                 ───────────────────────
  1. Reads balance: $100                  
                                          2. Reads balance: $100
  3. Checks: $100 >= $80 (OK!)            
                                          4. Checks: $100 >= $80 (OK!)
  5. Sets balance: $100 - $80 = $20       
                                          6. Sets balance: $100 - $80 = $20
                                          
  💥 RESULT: Both withdrawals succeed! $160 withdrawn from $100 balance!
```

---

## 8️⃣ Synchronization: Mutexes vs Channels (CSP)

### 🔒 1. Mutex (Mutual Exclusion Lock)
A Mutex ensures that **only one thread enters the Critical Section** at a time:

```go
var mu sync.Mutex
var balance = 100

func withdraw(amount int) {
    mu.Lock()         // 🚪 Lock the door! Other threads must wait outside in line.
    defer mu.Unlock() // 🔑 Unlock when finished.
    
    if balance >= amount {
        balance -= amount
    }
}
```

---

### 📬 2. Channels & Communicating Sequential Processes (CSP)

> 🗣️ *"Do not communicate by sharing memory; instead, share memory by communicating."* — Go Proverb

Instead of locking shared variables with keys, tasks communicate by passing messages through queues (**Channels**):

```
                               CHANNEL WORKFLOW:

  [ Worker Goroutine 1 ] ──►\
  [ Worker Goroutine 2 ] ────► [ Thread-Safe Channel (Queue) ] ──► [ Dedicated Owner Goroutine ]
  [ Worker Goroutine 3 ] ──►/                                       (Exclusively mutates Balance!)
```
- Because only **one single worker owns the data**, race conditions are eliminated by design!

---

## 9️⃣ Master Cheatsheet & Runtime Decision Matrix

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                          LANGUAGE RUNTIMES CONCURRENCY MATRIX                               │
├──────────────┬──────────────────┬──────────────────┬────────────────────────────────────────┤
│ Runtime      │ Primary Model    │ Best Suited For  │ Weakness / Gotcha                      │
├──────────────┼──────────────────┼──────────────────┼────────────────────────────────────────┤
│ **Node.js**  │ Single-Threaded  │ High IO-Bound    │ CPU-heavy tasks block entire event loop│
│              │ Event Loop       │ APIs & Real-time │ for ALL other users!                   │
├──────────────┼──────────────────┼──────────────────┼────────────────────────────────────────┤
│ **Go**       │ M:N Goroutines   │ High throughput  │ Shared memory race conditions if       │
│              │ & Channels       │ Microservices    │ Mutex/Channels are neglected.          │
├──────────────┼──────────────────┼──────────────────┼────────────────────────────────────────┤
│ **Java 21+** │ Virtual Threads  │ High scale       │ Legacy synchronized blocks can pin     │
│              │ (Project Loom)   │ Enterprise APIs  │ underlying carrier threads.            │
├──────────────┼──────────────────┼──────────────────┼────────────────────────────────────────┤
│ **Python**   │ GIL + Asyncio    │ Data processing  │ Global Interpreter Lock (GIL) limits   │
│              │ / Multiprocess   │ & AI backends    │ true CPU parallelism in 1 process.     │
└──────────────┴──────────────────┴──────────────────┴────────────────────────────────────────┘
```

### 🧭 Performance Rule of Thumb:
1. **Handling 50,000 web requests waiting for database?** $\rightarrow$ Use **Async/Await Event Loop** or **Virtual Threads/Goroutines** (IO-Bound).
2. **Generating AI embeddings, resizing images, or encrypting passwords?** $\rightarrow$ Offload to a **Worker Thread Pool / Multiprocess queue** (CPU-Bound). Never run CPU-heavy loops on the main event loop!

---

> **Next**: Backend Engineering Day 13 — Asynchronous Task Queues, Message Brokers & Event-Driven Systems (RabbitMQ & Kafka) 🚀
