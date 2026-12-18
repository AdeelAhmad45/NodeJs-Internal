# Advanced Backend Engineering --- Daily Learning Notes

## Days 1--3: Advanced Node.js Internals

**Program:** 56-Day Advanced Backend Engineering Roadmap\
**Current level:** Intermediate Node.js / Express\
**Daily study time:** 1 hour\
**Learning goal:** Understand how Node.js executes JavaScript,
coordinates asynchronous operations, uses libuv and operating-system
facilities, and protects backend responsiveness.

> This README is the learning record for Days 1--3. We will continue
> adding a new dated/day section for each upcoming module, keeping the
> same structure: concepts, diagrams, code, practical work, interview
> questions, model answers, assessment, and resources.

------------------------------------------------------------------------

## Table of contents

-   [How to use this README](#how-to-use-this-readme)
-   [Day 1 --- Node.js runtime and event
    loop](#day-1--nodejs-runtime-and-event-loop)
-   [Day 2 --- libuv and the thread
    pool](#day-2--libuv-and-the-thread-pool)
-   [Day 3 --- Async I/O and
    performance](#day-3--async-io-and-performance)
-   [Combined interview revision](#combined-interview-revision)
-   [Assessment and progress record](#assessment-and-progress-record)
-   [Practical exercises](#practical-exercises)
-   [Learning resources](#learning-resources)

------------------------------------------------------------------------

# How to use this README

For each day:

1.  Read the concepts and diagrams.
2.  Explain the flow in your own words without looking at the notes.
3.  Run the examples locally.
4.  Answer the interview questions before reading the model answers.
5.  Record mistakes and revisit weak concepts.
6.  Move forward when you can explain both **what happens** and **why it
    happens**.

## The most important mental model

Node.js is not simply "single-threaded" or "multi-threaded." A more
accurate explanation is:

-   JavaScript callbacks for a given Node.js isolate normally execute on
    that isolate's main JavaScript thread.
-   The event loop coordinates when callbacks can execute.
-   The operating system provides asynchronous networking facilities
    used by Node.js.
-   libuv provides cross-platform event-loop and asynchronous-I/O
    infrastructure, including a worker pool used by selected APIs.
-   Worker Threads allow JavaScript to execute in separate threads.
-   Multiple Node.js processes can use multiple CPU cores.

Different operations use different execution paths. Do not assume that
every asynchronous operation goes to the libuv thread pool.

------------------------------------------------------------------------

# Day 1 --- Node.js Runtime and Event Loop

## 1. Learning objectives

By the end of Day 1, you should be able to:

-   Explain what Node.js is.
-   Distinguish V8, Node.js APIs, libuv, and the operating system.
-   Explain the call stack and event loop.
-   Understand timers, callbacks, Promises, microtasks, and
    `process.nextTick()` at a conceptual level.
-   Explain why CPU-heavy JavaScript can block an Express server.
-   Explain why asynchronous I/O allows Node.js to handle many
    concurrent connections.

## 2. What is Node.js?

Node.js is a JavaScript runtime that allows JavaScript to run outside a
browser, including on backend servers.

It combines the V8 JavaScript engine with Node.js APIs and runtime
infrastructure.

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  V8                                  Parses, compiles, optimizes, and
                                      executes JavaScript

  Node.js APIs                        Expose filesystem, networking,
                                      crypto, timers, streams, processes,
                                      and other capabilities

  libuv                               Provides the event loop and
                                      cross-platform asynchronous-I/O
                                      infrastructure

  Operating system                    Provides lower-level networking,
                                      filesystem, process, and scheduling
                                      facilities
  -----------------------------------------------------------------------

**Important:** V8 executes JavaScript. It does not independently manage
every network request or filesystem operation.

## 3. High-level Node.js architecture

``` mermaid
flowchart TD
    A[Node.js Application] --> B[JavaScript]
    B --> C[V8 Engine]
    C --> D[Node.js APIs and bindings]
    D --> E[libuv]
    E --> F[Event Loop]
    E --> G[Worker Pool]
    E --> H[OS I/O Integration]
    G --> I[Selected work: filesystem, crypto, DNS lookup]
    H --> J[Network sockets and readiness]
    F --> K[Eligible callbacks]
    I --> K
    J --> K
    K --> B
```

This is a conceptual diagram, not a literal path followed by every API.
For example, network socket I/O and filesystem operations commonly use
different mechanisms.

## 4. The JavaScript call stack

The call stack tracks the JavaScript functions currently executing.

``` javascript
function first() {
  second();
}

function second() {
  console.log("Inside second");
}

first();
```

Execution:

1.  `first()` is placed on the stack.
2.  `second()` is called and placed above `first()`.
3.  `console.log()` executes.
4.  `second()` finishes and is removed.
5.  `first()` finishes and is removed.

JavaScript execution on the main thread is run-to-completion: an
ordinary JavaScript callback is not interrupted halfway through by
another ordinary callback.

## 5. What is the event loop?

The event loop coordinates when scheduled callbacks can execute.

A simplified sequence:

1.  JavaScript executes on the call stack.
2.  Code starts an asynchronous operation.
3.  The relevant runtime or operating-system mechanism handles that
    operation.
4.  JavaScript can continue doing other work.
5.  When the operation completes, its callback or Promise continuation
    becomes eligible to run.
6.  The event loop and microtask processing allow JavaScript to continue
    with that work.

The event loop does **not** make a long synchronous JavaScript function
execute in the background. If JavaScript blocks the main thread, other
JavaScript callbacks on that thread cannot run.

## 6. Event-loop phases

At a high level, libuv's event loop includes phases such as:

  Phase               Purpose
  ------------------- ---------------------------------------------------
  Timers              Run eligible timer callbacks
  Pending callbacks   Run certain deferred system-level callbacks
  Idle / prepare      Internal libuv work
  Poll                Retrieve and process I/O events; may wait for I/O
  Check               Run `setImmediate()` callbacks
  Close callbacks     Run certain close-event callbacks

### Microtasks and next-tick callbacks

-   Promise reactions, such as `.then()` and `.catch()`, are microtasks.
-   `queueMicrotask()` schedules a microtask.
-   `process.nextTick()` uses Node.js's next-tick queue.
-   Their scheduling has special rules relative to event-loop phases.

Do not imagine that every asynchronous callback is placed in one
universal queue. Learn precise ordering from the current Node.js
documentation and verify it with small experiments.

## 7. Synchronous vs asynchronous examples

### Synchronous execution

``` javascript
console.log("A");
console.log("B");
console.log("C");
```

Output:

``` text
A
B
C
```

Each statement runs before the next one.

### Timer example

``` javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer callback");
}, 0);

console.log("End");
```

Typical output:

``` text
Start
End
Timer callback
```

A zero-millisecond timer does not mean "run immediately." It means the
callback becomes eligible after the timer threshold and relevant
scheduling rules allow it to run.

### Promise microtask example

``` javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise continuation");
});

console.log("End");
```

Typical output in this example:

``` text
Start
End
Promise continuation
Timer
```

This illustrates that Promise reactions are microtasks and are processed
before the next timer callback in this example.

## 8. Why CPU-heavy JavaScript blocks Node.js

Consider an Express endpoint:

``` javascript
app.get("/report", (req, res) => {
  let total = 0;

  for (let i = 0; i < 5_000_000_000; i++) {
    total += i;
  }

  res.json({ total });
});
```

The loop is synchronous JavaScript. While it executes, the main
JavaScript thread cannot run other request callbacks.

Consequences:

-   Other requests in the same process can experience high latency.
-   Health-check endpoints can become slow.
-   Timers and Promise continuations can be delayed.
-   The server may appear unresponsive.

Declaring the handler `async` does not move the loop to another thread.

## 9. Day 1 takeaways

-   V8 executes JavaScript.
-   libuv provides event-loop and asynchronous-I/O infrastructure.
-   The event loop coordinates callbacks; it does not make synchronous
    CPU work non-blocking.
-   JavaScript callbacks on one isolate's main thread execute one at a
    time.
-   Asynchronous I/O can overlap with other work.
-   CPU-heavy JavaScript can block the main thread.
-   Worker Threads or multiple processes can be appropriate for
    CPU-intensive work.

## 10. Day 1 interview questions and model answers

### Q1. What is Node.js?

**Model answer:** Node.js is a JavaScript runtime that uses V8 to
execute JavaScript outside the browser. It provides APIs for networking,
files, streams, timers, cryptography, and processes. Its event-driven,
non-blocking I/O model makes it useful for applications with many
concurrent I/O operations.

### Q2. What is V8?

**Model answer:** V8 is Google's JavaScript engine. It parses, compiles,
optimizes, and executes JavaScript. It is responsible for JavaScript
execution and memory management, but it is not the component that
independently manages every network or filesystem operation.

### Q3. What is libuv?

**Model answer:** libuv is a cross-platform C library used by Node.js.
It provides the event loop, asynchronous-I/O abstractions, and a worker
pool used by selected operations. It also integrates with
operating-system facilities for networking and other tasks.

### Q4. Is Node.js single-threaded?

**Model answer:** JavaScript execution in a typical Node.js process
occurs on the main thread of its JavaScript isolate. However, Node.js
also uses operating-system asynchronous I/O, libuv worker threads for
selected operations, and can use Worker Threads or multiple processes.
Therefore, saying "Node.js is single-threaded" without qualification is
incomplete.

### Q5. Why can Node.js handle many concurrent connections?

**Model answer:** Node.js does not need to dedicate one JavaScript
thread to every connection. It uses non-blocking I/O and event-driven
scheduling. While a connection is waiting for network or database I/O,
the JavaScript thread can process other ready work.

### Q6. What happens when synchronous CPU-heavy code runs in an Express handler?

**Model answer:** It occupies the JavaScript main thread until it
completes. Other JavaScript callbacks in that process cannot execute
during that time, increasing latency for other requests. CPU-heavy work
can be moved to Worker Threads or separate processes.

## 11. Day 1 practical exercises

1.  Create a Node.js script with synchronous logs, `setTimeout()`,
    `setImmediate()`, `Promise.then()`, and `process.nextTick()`.
2.  Run it and record the output.
3.  Create an Express endpoint that performs a deliberately expensive
    synchronous calculation.
4.  Call that endpoint while repeatedly requesting `/health`.
5.  Observe the effect on health-check latency.
6.  Explain why the result occurs.

Run experiments locally with controlled input. Do not use an enormous
loop on a production server.

## 12. Day 1 resources

-   Node.js asynchronous work:
    https://nodejs.org/en/learn/asynchronous-work
-   Don't block the event loop:
    https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
-   Event loop guide:
    https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
-   Hussein Nasser YouTube channel: https://www.youtube.com/@hnasr
-   Event-loop video search:
    https://www.youtube.com/results?search_query=Node.js+event+loop+V8+libuv+explained

------------------------------------------------------------------------

# Day 2 --- libuv and the Thread Pool

## 1. Learning objectives

By the end of Day 2, you should be able to:

-   Explain libuv's role in Node.js.
-   Distinguish operations that use the libuv thread pool from network
    I/O.
-   Identify common APIs that use the pool.
-   Explain thread-pool saturation/starvation.
-   Configure `UV_THREADPOOL_SIZE`.
-   Distinguish the libuv worker pool from a PostgreSQL connection pool.
-   Explain concurrency vs parallelism.

## 2. What is libuv?

libuv is a cross-platform library used by Node.js to provide:

-   Event-loop implementation.
-   Asynchronous-I/O abstractions.
-   Worker-thread pool for selected operations.
-   Timer handling.
-   Filesystem support.
-   Networking integration.
-   Process and signal-related facilities.

V8 executes JavaScript. libuv provides important runtime infrastructure
around asynchronous work.

## 3. The libuv thread pool

Some operations are not handled by the same operating-system
asynchronous networking path used for sockets. Node.js uses libuv's
worker pool for selected APIs.

The default libuv thread-pool size is **4**.

``` mermaid
flowchart TD
    A[Node.js JavaScript] --> B[Asynchronous API call]
    B --> C[libuv worker pool]
    C --> W1[Worker 1]
    C --> W2[Worker 2]
    C --> W3[Worker 3]
    C --> W4[Worker 4]
    W1 --> D[Completion notification]
    W2 --> D
    W3 --> D
    W4 --> D
    D --> E[JavaScript callback or Promise continuation]
```

If all workers are occupied, additional work submitted to the pool can
wait in its queue.

## 4. Which operations use the thread pool?

Common examples:

  -----------------------------------------------------------------------
  API / operation                     Uses libuv thread pool?
  ----------------------------------- -----------------------------------
  `fs.readFile()`                     Yes, asynchronous filesystem work

  `fs.writeFile()`                    Yes, asynchronous filesystem work

  `fs.stat()`                         Yes, asynchronous filesystem work

  `crypto.pbkdf2()`                   Yes

  `crypto.scrypt()`                   Yes

  `dns.lookup()`                      Yes

  `dns.resolve4()`                    No; uses DNS networking mechanisms

  `fetch()` waiting for HTTP response Normally no worker occupied for the
                                      network wait

  `setTimeout()`                      No

  `Promise.then()`                    No

  `process.nextTick()`                No
  -----------------------------------------------------------------------

Important: Do not conclude that every asynchronous API uses the thread
pool. The specific API and implementation path matter.

## 5. Network I/O vs thread-pool work

### Network I/O

For HTTP and socket operations, Node.js generally uses operating-system
networking facilities to monitor socket readiness and process
incoming/outgoing data.

A worker thread is not occupied for the entire time an HTTP request
waits for a remote server.

### Filesystem I/O

Asynchronous filesystem operations such as `fs.readFile()` commonly use
libuv's worker pool.

This is why filesystem work and certain crypto operations can compete
for the same pool capacity.

## 6. Thread-pool starvation / saturation

Suppose the default pool has four workers.

Four expensive `crypto.pbkdf2()` calls occupy all four workers. Another
request calls `fs.readFile()`.

``` mermaid
flowchart TD
    A[Four expensive PBKDF2 operations] --> B[All four libuv workers busy]
    B --> C[fs.readFile submitted]
    C --> D[Waiting in pool queue]
    D --> E[One worker becomes free]
    E --> F[Filesystem operation can execute]
    F --> G[Completion is reported]
```

This is commonly described as thread-pool saturation or starvation.

### Why this matters

A slow filesystem operation may not be caused by a slow disk. It may be
waiting for a worker because other work has saturated the shared pool.

### Possible mitigations

-   Limit concurrent expensive crypto jobs.
-   Measure before changing pool size.
-   Tune `UV_THREADPOOL_SIZE` when appropriate.
-   Move CPU-intensive JavaScript to Worker Threads.
-   Use background job systems for long-running workloads.
-   Avoid flooding the pool with unbounded work.

Increasing the pool size is not automatically a performance improvement.
More threads consume resources and can increase contention.

## 7. Configuring UV_THREADPOOL_SIZE

The default is 4. You can configure the pool size through the
`UV_THREADPOOL_SIZE` environment variable.

Set it before starting Node.js and before the pool is initialized.

### Windows CMD

``` cmd
set UV_THREADPOOL_SIZE=8
node server.js
```

### Windows PowerShell

``` powershell
$env:UV_THREADPOOL_SIZE=8
node server.js
```

### Linux / macOS

``` bash
UV_THREADPOOL_SIZE=8 node server.js
```

Do not choose a value just because it is larger. Benchmark your actual
workload and monitor CPU, memory, throughput, and latency.

## 8. Example: testing PBKDF2 concurrency

``` javascript
const crypto = require("crypto");
const { performance } = require("perf_hooks");

function runHash(id) {
  const start = performance.now();

  crypto.pbkdf2(
    "password",
    "salt",
    200000,
    64,
    "sha512",
    () => {
      const duration = performance.now() - start;
      console.log(`Task ${id}: ${duration.toFixed(2)} ms`);
    }
  );
}

for (let i = 1; i <= 8; i++) {
  runHash(i);
}
```

Run once with the default pool size and again with a different pool size
configured before process startup.

Observe:

-   Completion order.
-   Total elapsed time.
-   CPU utilization.
-   Whether increasing worker count helps or hurts.

Do not compare only one run. Repeat the experiment under similar system
conditions.

## 9. libuv thread pool vs PostgreSQL connection pool

These are different resources.

  -----------------------------------------------------------------------
  libuv thread pool                   PostgreSQL connection pool
  ----------------------------------- -----------------------------------
  Manages background worker threads   Manages reusable DB connections

  Used by selected Node.js operations Used by application code to connect
                                      to PostgreSQL

  Default size is commonly 4          Configured by the database client

  Example: `crypto.pbkdf2()`          Example: `pg.Pool({ max: 10 })`
  -----------------------------------------------------------------------

Example PostgreSQL pool:

``` javascript
const { Pool } = require("pg");

const pool = new Pool({
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

const result = await pool.query(
  "SELECT * FROM users"
);
```

The pool controls how many reusable PostgreSQL connections the
application maintains. It does not mean each query consumes one libuv
worker thread.

Database queries generally use network sockets and asynchronous
networking while the database server executes SQL.

## 10. Concurrency vs parallelism

### Concurrency

Multiple tasks make progress during overlapping time periods. They do
not have to execute at the exact same instant.

Example:

-   Request A waits for PostgreSQL.
-   Request B waits for an external HTTP API.
-   Request C is ready for a JavaScript callback.

Node.js can coordinate these tasks so that time spent waiting does not
force the process to sit idle.

### Parallelism

Multiple tasks execute at the same time on separate processing
resources.

Example:

-   Worker Thread 1 calculates report A.
-   Worker Thread 2 calculates report B.
-   Both execute JavaScript simultaneously on separate threads, subject
    to available CPU resources.

``` text
CONCURRENCY — overlapping progress

Task A: [work] [wait for I/O] [continue]
Task B:      [work] [wait] [continue]
Task C:           [work] [continue]


PARALLELISM — simultaneous execution

CPU Core / Worker 1: [calculate A][calculate A]
CPU Core / Worker 2: [calculate B][calculate B]
```

Remember:

-   Async I/O is useful for concurrency.
-   Worker Threads can provide JavaScript parallelism.
-   Multiple processes can use multiple CPU cores.
-   Having 100 incoming HTTP requests does not mean all 100 are sent to
    the libuv worker pool.

## 11. Day 2 interview questions and model answers

### Q1. What is libuv?

**Model answer:** libuv is a cross-platform C library used by Node.js.
It provides the event loop, asynchronous-I/O abstractions, and a worker
pool for selected operations. It also integrates with operating-system
networking and process facilities.

### Q2. What is the default libuv thread-pool size?

**Model answer:** The default size is four worker threads. It can be
configured using `UV_THREADPOOL_SIZE`, set before Node.js starts and
before the pool is initialized.

### Q3. Which operations use the libuv thread pool?

**Model answer:** Common examples include asynchronous filesystem
operations, `crypto.pbkdf2()`, `crypto.scrypt()`, and `dns.lookup()`.
Not all asynchronous APIs use the pool. For example, network socket I/O
and timers use different mechanisms.

### Q4. Why doesn't an HTTP request waiting for a response normally occupy a libuv worker?

**Model answer:** Node.js generally uses operating-system asynchronous
networking facilities for socket I/O. It can wait for socket events
without occupying one worker thread for the entire network wait.

### Q5. What is thread-pool starvation?

**Model answer:** It occurs when all available libuv worker threads are
busy with other work. Additional operations that need the pool must wait
in its queue. For example, four expensive PBKDF2 tasks can delay a
subsequent asynchronous filesystem operation.

### Q6. How do you change the thread-pool size?

**Model answer:** Set `UV_THREADPOOL_SIZE` before starting Node.js, for
example `UV_THREADPOOL_SIZE=8 node server.js` on Linux/macOS. On
Windows, configure the environment variable in CMD or PowerShell before
starting the process. Benchmark before increasing it.

### Q7. What is the difference between a libuv pool and a PostgreSQL pool?

**Model answer:** The libuv pool manages worker threads used by selected
Node.js operations. A PostgreSQL connection pool manages reusable
database connections. They are separate resources with different
purposes.

### Q8. What is the difference between concurrency and parallelism?

**Model answer:** Concurrency means multiple tasks make progress over
overlapping time periods. Parallelism means multiple tasks execute
simultaneously on separate processing resources. Node.js asynchronous
I/O supports concurrency; Worker Threads can provide parallel JavaScript
execution.

## 12. Day 2 assessment record

### Initial assessment

**Score: 36/80 (45%)**

  Question                              Score
  ------------------------------- -----------
  libuv responsibility                   7/10
  Thread-pool behavior                   6/10
  APIs using thread pool                 7/10
  HTTP network I/O                       0/10
  Thread-pool starvation                 0/10
  `UV_THREADPOOL_SIZE`                   3/10
  libuv pool vs PostgreSQL pool          9/10
  Concurrency vs parallelism             4/10
  **Total**                         **36/80**

The individual marks add up to 36/80. The earlier 43/80 total was a
calculation error; 36/80 is the corrected score.

### Reinforcement assessment

After reviewing the mistakes, the learner answered three reinforcement
questions:

  Topic                                               Score
  --------------------------------------- -----------------
  100 HTTP requests and libuv pool                   8.5/10
  Four PBKDF2 tasks and `fs.readFile()`               10/10
  Concurrency vs parallelism                         8.5/10
  **Total**                                 **27/30 (90%)**

**Result:** Passed the Day 2 reinforcement check and was approved to
continue to Day 3.

## 13. Day 2 resources

-   Node.js CLI and environment options: https://nodejs.org/api/cli.html
-   Don't block the event loop:
    https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
-   libuv documentation: https://docs.libuv.org/
-   Node.js filesystem API: https://nodejs.org/api/fs.html
-   Node.js crypto API: https://nodejs.org/api/crypto.html
-   Node.js DNS API: https://nodejs.org/api/dns.html
-   Worker Threads documentation:
    https://nodejs.org/api/worker_threads.html
-   Hussein Nasser libuv video search:
    https://www.youtube.com/@hnasr/search?query=libuv
-   Thread-pool video search:
    https://www.youtube.com/results?search_query=Node.js+libuv+thread+pool+explained

------------------------------------------------------------------------

# Day 3 --- Async I/O, Non-Blocking I/O, and Performance

## 1. Learning objectives

By the end of Day 3, you should be able to:

-   Explain blocking vs non-blocking I/O.
-   Describe what happens when `fs.promises.readFile()` executes.
-   Explain how network I/O differs from filesystem I/O.
-   Explain why CPU-heavy JavaScript blocks other requests.
-   Explain why `async/await` does not automatically make code
    non-blocking.
-   Choose between the main thread, asynchronous I/O, Streams, and
    Worker Threads for a backend workload.

## 2. What is I/O?

I/O means Input/Output: communication between an application and
something outside its JavaScript execution environment.

Examples:

  Operation                   Type
  --------------------------- ----------------
  Reading a file              Filesystem I/O
  Writing a file              Filesystem I/O
  Querying PostgreSQL         Network I/O
  Calling an external API     Network I/O
  Receiving an HTTP request   Network I/O
  Reading from Redis          Network I/O

A backend request may involve several of these operations.

## 3. Blocking I/O

A blocking operation prevents the current JavaScript execution from
continuing until that operation completes.

Example:

``` javascript
const fs = require("fs");

console.log("Request started");

const data = fs.readFileSync("large-file.txt", "utf8");

console.log("File reading completed");
console.log("Next JavaScript operation can execute");
```

Execution:

1.  JavaScript prints `Request started`.
2.  `readFileSync()` starts synchronous file reading.
3.  The JavaScript thread waits for it to finish.
4.  JavaScript continues after the read completes.

In an Express application, this can delay unrelated requests because
their JavaScript callbacks cannot run on the blocked thread.

## 4. Non-blocking I/O

A non-blocking operation starts work without forcing the JavaScript
thread to wait for the operation's completion.

Example:

``` javascript
const fs = require("fs");

console.log("Request started");

fs.readFile("large-file.txt", "utf8", (err, data) => {
  if (err) {
    console.error(err);
    return;
  }

  console.log("File reading completed");
});

console.log("Next JavaScript operation can execute");
```

The main thread can continue executing JavaScript while the filesystem
operation is in progress.

Important:

-   Non-blocking does not mean instant.
-   Non-blocking does not mean every operation gets a new thread.
-   The operation uses the appropriate runtime or operating-system
    mechanism.
-   Its completion callback is later scheduled for JavaScript execution.

## 5. Two important asynchronous-I/O paths

### Path A: Network I/O

``` mermaid
sequenceDiagram
    participant JS as JavaScript
    participant Node as Node.js networking
    participant OS as Operating system
    participant Remote as Remote server
    JS->>Node: fetch(url)
    Node->>OS: Start socket/network operation
    JS->>JS: Continue other work
    OS->>Remote: Send request
    Remote-->>OS: Response data
    OS-->>Node: Socket becomes ready / data arrives
    Node-->>JS: Schedule Promise continuation
    JS->>JS: Resume after await
```

Node.js generally uses OS-level asynchronous networking for sockets. A
libuv worker thread is not occupied for the entire time an HTTP request
waits for a remote server.

### Path B: Filesystem I/O

``` mermaid
sequenceDiagram
    participant JS as JavaScript
    participant Node as Node.js filesystem API
    participant Pool as libuv worker pool
    participant FS as Filesystem
    JS->>Node: fs.promises.readFile()
    Node->>Pool: Submit filesystem work
    Node-->>JS: Return Promise
    JS->>JS: Continue other work
    Pool->>FS: Perform filesystem operation
    FS-->>Pool: Operation completes
    Pool-->>Node: Completion notification
    Node-->>JS: Fulfill/reject Promise
    JS->>JS: Resume await continuation
```

The exact internal implementation contains more detail, but this is a
useful conceptual model.

## 6. What happens with fs.promises.readFile()?

Example:

``` javascript
const fs = require("fs");

async function readReport() {
  console.log("Before read");

  const data = await fs.promises.readFile(
    "report.txt",
    "utf8"
  );

  console.log("After read");
  return data;
}

readReport();
```

Conceptual sequence:

1.  `readReport()` starts executing on the JavaScript thread.
2.  `fs.promises.readFile()` starts asynchronous filesystem work and
    returns a Promise.
3.  `await` suspends the remainder of this async function; it does not
    block the entire JavaScript thread.
4.  Other JavaScript work can execute.
5.  The filesystem operation completes.
6.  The Promise is fulfilled or rejected.
7.  The continuation after `await` executes on the JavaScript thread.

Do not say that `fs.promises.readFile()` returns a callback. It returns
a Promise.

## 7. Why fetch() does not normally use a libuv worker while waiting

Example:

``` javascript
async function getUser() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users/1"
  );

  const user = await response.json();

  return user;
}
```

While the network response is pending, Node.js does not normally keep a
libuv worker occupied for the whole wait.

This is important for high-concurrency backends: many connections can be
waiting for network responses without requiring one worker-pool thread
per connection.

## 8. CPU-intensive work is different

Consider:

``` javascript
app.get("/report", async (req, res) => {
  const start = Date.now();

  let total = 0;

  for (let i = 0; i < 5_000_000_000; i++) {
    total += i;
  }

  res.json({
    total,
    duration: Date.now() - start
  });
});
```

The route uses `async`, but the loop is synchronous JavaScript.

While the loop runs:

-   The main JavaScript thread is occupied.
-   Other request callbacks in that process cannot execute.
-   Promise continuations on that thread are delayed.
-   Timers and health checks may also be delayed.

`async` and `await` do not automatically create another thread.

## 9. When should Worker Threads be used?

Worker Threads are useful when work is CPU-intensive and can be
separated from the main JavaScript thread.

Examples:

-   Large report calculations.
-   CPU-heavy parsing and transformation.
-   Complex aggregation.
-   Image or data processing.
-   Computational algorithms.

They are not automatically the best choice for ordinary network or
database I/O, which is already asynchronous.

A Worker Thread has overhead:

-   Creating and managing workers.
-   Passing messages and data.
-   Serialization or copying costs in some cases.
-   Memory use.
-   Scheduling and coordination.

For production, a bounded worker pool is usually preferable to creating
an unlimited number of workers.

## 10. CDR analyzer architecture example

Imagine an application that processes millions of CDR records.

A sensible division of responsibility:

  -----------------------------------------------------------------------
  Work                    Mechanism               Reason
  ----------------------- ----------------------- -----------------------
  Accept upload/API       Main thread + event     Lightweight request
  request                 loop                    orchestration

  Read a large file       Async filesystem I/O +  Avoid blocking and
                          Streams                 avoid loading the whole
                                                  file into memory

  Call an external API    Async network I/O       Wait without occupying
                                                  the JavaScript thread

  Query PostgreSQL        Async database/network  Database executes the
                          I/O                     query

  Parse and aggregate     Worker pool / Worker    CPU-intensive
  millions of records     Threads                 JavaScript processing

  Store results           Async database I/O      Avoid synchronous
                                                  waiting

  Return job status       Main thread + event     Respond to client
                          loop                    
  -----------------------------------------------------------------------

``` mermaid
flowchart TD
    A[Client uploads CDR file] --> B[Express API - Main Thread]
    B --> C[Validate request and create job]
    C --> D[Return job ID]
    C --> E[Streaming file reader]
    E --> F[Bounded work queue]
    F --> W1[Worker 1 - Chunk A]
    F --> W2[Worker 2 - Chunk B]
    F --> W3[Worker 3 - Chunk C]
    F --> W4[Worker 4 - Chunk D]
    W1 --> G[Aggregate results]
    W2 --> G
    W3 --> G
    W4 --> G
    G --> H[PostgreSQL]
    H --> I[Mark job completed]
    I --> J[Client retrieves result/status]
```

### Important design considerations

-   Do not load millions of records into memory all at once.
-   Use Streams and chunking.
-   Apply backpressure.
-   Limit the number of active worker jobs.
-   Store progress and job state.
-   Make processing idempotent where retries are possible.
-   Avoid overwhelming PostgreSQL with too many concurrent writes.

For a very large system, a durable background queue may be needed so
jobs survive process restarts and can be retried.

## 11. Day 3 practical experiment

Create `day3.js`:

``` javascript
const express = require("express");
const fs = require("fs");

const app = express();

app.get("/async-file", async (req, res) => {
  const start = Date.now();

  try {
    const data = await fs.promises.readFile(
      "large-file.txt",
      "utf8"
    );

    res.json({
      type: "async I/O",
      duration: Date.now() - start,
      size: data.length
    });
  } catch (error) {
    res.status(500).json({
      message: error.message
    });
  }
});

app.get("/blocking-file", (req, res) => {
  const start = Date.now();

  const data = fs.readFileSync(
    "large-file.txt",
    "utf8"
  );

  res.json({
    type: "blocking I/O",
    duration: Date.now() - start,
    size: data.length
  });
});

app.get("/health", (req, res) => {
  res.json({
    status: "healthy",
    timestamp: new Date().toISOString()
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Create a test file:

``` javascript
const fs = require("fs");

fs.writeFileSync(
  "large-file.txt",
  "Node.js performance testing\n".repeat(2_000_000)
);
```

Run:

``` bash
node day3.js
```

Test:

``` text
http://localhost:3000/async-file
http://localhost:3000/blocking-file
http://localhost:3000/health
```

### Experiment procedure

1.  Call `/async-file` while repeatedly calling `/health`.
2.  Repeat with `/blocking-file`.
3.  Compare health-check latency.
4.  Try a larger file.
5.  Record observations.

The exact timings depend on hardware, disk caching, file size, and
operating-system behavior. Focus on whether synchronous file reading
blocks the JavaScript thread.

## 12. Day 3 interview questions and model answers

### Q1. What is the difference between blocking and non-blocking I/O?

**Model answer:** Blocking I/O prevents the current JavaScript execution
from continuing until the operation completes. Non-blocking I/O starts
an operation and allows JavaScript to perform other work while the
operation is in progress. When it completes, its callback or Promise
continuation can run.

### Q2. What happens internally when `fs.promises.readFile()` executes?

**Model answer:** Node.js starts asynchronous filesystem work, normally
using the libuv worker pool. The API returns a Promise. When the
filesystem operation completes, the Promise is fulfilled or rejected,
and the continuation after `await` executes on the JavaScript thread.

### Q3. Why does fetch() not normally consume a libuv worker while waiting for an HTTP response?

**Model answer:** Node.js generally uses OS-level asynchronous
networking for sockets. The operating system manages network
communication, and Node.js processes socket events when they become
ready. A worker-pool thread is not occupied for the whole network wait.

### Q4. What happens if one request performs a 10-second CPU-intensive calculation?

**Model answer:** The calculation blocks the JavaScript main thread in
that process. Other request callbacks cannot execute on that thread
until the calculation finishes, increasing their latency. Worker Threads
can move CPU-intensive JavaScript to separate threads.

### Q5. Does async/await guarantee that code is non-blocking?

**Model answer:** No. Async/await is syntax for working with Promises.
It does not automatically move synchronous code to another thread. A
CPU-heavy loop inside an async function still blocks the main JavaScript
thread. Worker Threads should be considered for CPU-intensive JavaScript
tasks.

### Q6. How would you process millions of CDR records?

**Model answer:** I would keep HTTP request handling and lightweight
orchestration on the main thread. I would use asynchronous I/O for file
reading, external API calls, and database operations. I would use
Streams to process large files in manageable chunks without loading
everything into memory, and a bounded Worker Thread pool for
CPU-intensive parsing, aggregation, and analysis. Results would be
stored in PostgreSQL, with job status available to the client. For
durable long-running processing, I would consider a background queue.

## 13. Day 3 assessment record

**Score: 43/60 (71.7%)**

  Question                                   Score
  ------------------------------------ -----------
  Blocking vs non-blocking I/O                7/10
  `fs.promises.readFile()` internals          7/10
  `fetch()` and libuv                         6/10
  CPU-intensive calculation                   9/10
  async/await and blocking                    8/10
  CDR analyzer architecture                   6/10
  **Total**                              **43/60**

### Assessment feedback

**Strengths:**

-   Understands why synchronous CPU work blocks other requests.
-   Correctly identified Worker Threads as an option for CPU-intensive
    work.
-   Understands that `async/await` does not automatically make CPU-heavy
    work non-blocking.

**Topics to strengthen:**

-   Explain that non-blocking work does not always run on a worker
    thread.
-   Explain the OS-level asynchronous networking path.
-   Explain the Promise lifecycle for `fs.promises.readFile()`.
-   Design complete large-file processing pipelines using Streams,
    bounded workers, backpressure, and job status.

**Readiness:** Approved to proceed to Day 4 --- Worker Threads. Continue
revising the CDR analyzer architecture example.

## 14. Day 3 resources

-   Node.js don't block the event loop:
    https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
-   Node.js asynchronous work:
    https://nodejs.org/en/learn/asynchronous-work
-   Node.js filesystem API: https://nodejs.org/api/fs.html
-   Node.js fetch / globals: https://nodejs.org/api/globals.html#fetch
-   Worker Threads documentation:
    https://nodejs.org/api/worker_threads.html
-   Hussein Nasser async I/O video search:
    https://www.youtube.com/@hnasr/search?query=async%20I%2FO
-   Node.js non-blocking I/O video search:
    https://www.youtube.com/results?search_query=Node.js+non+blocking+I%2FO+explained
-   Worker Threads video search for the next lesson:
    https://www.youtube.com/results?search_query=Node.js+Worker+Threads+explained

------------------------------------------------------------------------

# Combined interview revision

Use this section for quick revision before interviews.

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What executes JavaScript?           V8

  What provides Node.js event-loop    libuv
  infrastructure?                     

  Does every async operation use the  No
  libuv pool?                         

  Default libuv pool size?            4

  Common filesystem async mechanism?  libuv worker pool

  Does `fetch()` occupy a worker for  Normally no
  the entire network wait?            

  Does `async` make CPU work          No
  parallel?                           

  What blocks the main JavaScript     Long synchronous JavaScript
  thread?                             execution

  What can move CPU-heavy JavaScript  Worker Threads
  to another thread?                  

  What does a PostgreSQL pool manage? Reusable database connections

  What is concurrency?                Overlapping progress of tasks

  What is parallelism?                Simultaneous execution on separate
                                      processing resources

  How should millions of records be   Streams/chunks, bounded workers,
  processed?                          backpressure, and controlled
                                      database writes
  -----------------------------------------------------------------------

## A simple decision guide

``` mermaid
flowchart TD
    A[Backend task] --> B{What kind of work?}
    B -->|Network or database wait| C[Async I/O]
    B -->|Large file read/write| D[Async filesystem I/O + Streams]
    B -->|CPU-intensive JavaScript| E[Worker Threads / worker pool]
    B -->|Lightweight request orchestration| F[Main JavaScript thread]
    C --> G[Continue other work while waiting]
    D --> H[Process chunks and apply backpressure]
    E --> I[Limit worker concurrency]
    F --> J[Keep callbacks short]
```

------------------------------------------------------------------------

# Assessment and progress record

  ------------------------------------------------------------------------
  Day              Topic                       Assessment Status
  ---------------- ---------------- --------------------- ----------------
  1                Runtime and            No formal score Studied
                   Event Loop            recorded in this 
                                                   README 

  2                libuv and Thread       Initial: 36/80; Passed
                   Pool              reinforcement: 27/30 reinforcement

  3                Async I/O and            43/60 (71.7%) Approved for Day
                   Performance                            4

  4                Worker Threads             Not started Upcoming
  ------------------------------------------------------------------------

## Overall learning principles

1.  Understand internals, not just API syntax.
2.  Always identify which resource is doing the work: JavaScript thread,
    libuv pool, OS, database server, or Worker Thread.
3.  Measure latency and throughput rather than guessing about
    performance.
4.  Use bounded concurrency; do not create unlimited work.
5.  Keep production examples safe and test experiments locally.
6.  Apply each concept to the eventual scalable backend project.

------------------------------------------------------------------------

# Practical exercises

## Exercise A --- Event-loop behavior

Write a script using:

-   `console.log()`
-   `process.nextTick()`
-   `Promise.resolve().then()`
-   `setTimeout()`
-   `setImmediate()`

Record the output and explain the scheduling behavior. Be careful: exact
ordering between some callbacks can depend on where they are scheduled
and the Node.js version/runtime context.

## Exercise B --- Thread-pool contention

1.  Start several expensive `crypto.pbkdf2()` tasks.
2.  Start an asynchronous filesystem read.
3.  Measure completion times.
4.  Repeat with a different `UV_THREADPOOL_SIZE`.
5.  Explain the trade-offs.

## Exercise C --- Blocking vs non-blocking

1.  Build an Express `/health` endpoint.
2.  Add a synchronous file-read endpoint.
3.  Add an asynchronous file-read endpoint.
4.  Send concurrent requests.
5.  Compare `/health` latency while the file operations run.

## Exercise D --- CDR processing design

Draw an architecture that includes:

-   Upload endpoint.
-   Job record.
-   Streaming reader.
-   Bounded queue.
-   Worker pool.
-   Result storage.
-   Job-status endpoint.

Explain how you would handle worker failure, retries, duplicate jobs,
memory limits, and database write pressure.

------------------------------------------------------------------------

# Learning resources

## Official documentation

-   Node.js learn: https://nodejs.org/en/learn
-   Node.js API reference: https://nodejs.org/api/
-   libuv documentation: https://docs.libuv.org/
-   Worker Threads: https://nodejs.org/api/worker_threads.html
-   Filesystem API: https://nodejs.org/api/fs.html
-   Crypto API: https://nodejs.org/api/crypto.html
-   DNS API: https://nodejs.org/api/dns.html

## YouTube channels and topic searches

-   Hussein Nasser: https://www.youtube.com/@hnasr
-   Hussein Nasser --- libuv:
    https://www.youtube.com/@hnasr/search?query=libuv
-   Node.js event loop:
    https://www.youtube.com/results?search_query=Node.js+event+loop+V8+libuv+explained
-   Node.js thread pool:
    https://www.youtube.com/results?search_query=Node.js+libuv+thread+pool+explained
-   Node.js non-blocking I/O:
    https://www.youtube.com/results?search_query=Node.js+non+blocking+I%2FO+explained
-   Node.js Worker Threads:
    https://www.youtube.com/results?search_query=Node.js+Worker+Threads+explained

------------------------------------------------------------------------

# Next module --- Day 4: Worker Threads

The next daily notes will cover:

1.  Why Worker Threads exist.
2.  Main thread vs worker thread.
3.  `worker_threads` module.
4.  `Worker`, `parentPort`, and `workerData`.
5.  Message passing.
6.  Structured cloning and data transfer.
7.  SharedArrayBuffer and Atomics.
8.  Worker pools and bounded task distribution.
9.  When Worker Threads help and when they do not.
10. A practical CPU-intensive CDR report-processing implementation.

**Daily notes convention for upcoming modules:** Each lesson will be
added as a new `Day N` section in this README, including diagrams,
detailed explanations, runnable code, practical exercises, interview
questions with model answers, assessment results, and
documentation/YouTube resources.
