# Node.js Internals – Theory

## 1. Node.js Architecture

Node.js uses a **single-threaded, event-driven, non-blocking architecture**.  
This means it can handle many requests at the same time without creating a new thread for each request.

### Main parts of Node.js architecture:
- JavaScript Engine (V8)
- Node.js Core APIs
- Native Bindings
- Event Loop
- libuv

This architecture makes Node.js fast, scalable, and suitable for applications that handle many users.

---

##  JavaScript Engine (V8)

- V8 is the JavaScript engine developed by Google.
- It converts JavaScript code into machine-level code.
- Node.js uses V8 to execute JavaScript outside the browser.

### Responsibilities of V8:
- Executes JavaScript code
- Manages memory
- Performs garbage collection

Without V8, Node.js cannot run JavaScript programs.

---

##  Node.js Core APIs

- Core APIs are built-in modules provided by Node.js.
- They allow JavaScript to interact with the system.

### Examples of Core APIs:
- `fs` – file system operations
- `http` – create web servers
- `path` – handle file paths
- `os` – get system information

These APIs make it easy to build server-side applications.

---

##  Native Bindings

- Native bindings connect JavaScript with C/C++ code.
- Node.js core is written in C++, but developers write code in JavaScript.
- Native bindings act as a bridge between them.

They allow JavaScript to access low-level system features.

---

##  Event Loop

- The event loop is the most important part of Node.js.
- It allows Node.js to perform non-blocking operations.
- It runs continuously and checks:
  - Call stack
  - Callback queues

### How it works:
- Executes code in the call stack
- When the stack is empty, it moves tasks from queues to the stack

The event loop allows Node.js to handle multiple requests efficiently using one thread.

---

## 2. libuv

### What is libuv?
- libuv is a C library used internally by Node.js.
- It handles asynchronous operations and the event loop.

### Why Node.js needs libuv
- JavaScript cannot handle low-level system tasks directly.
- libuv provides support for:
  - File system operations
  - Networking
  - Timers
  - Thread pool

### Responsibilities of libuv
- Managing the event loop
- Handling asynchronous I/O
- Managing the thread pool
- Providing cross-platform support

---

## 3. Thread Pool

### What is a Thread Pool?
- A thread pool is a group of background threads.
- These threads execute heavy or blocking operations.

### Why Node.js uses a Thread Pool
- Some tasks cannot be handled asynchronously by the OS.
- Using the thread pool prevents blocking the main thread.

### Operations handled by the Thread Pool
- File system operations
- Cryptographic operations
- DNS lookups
- Compression tasks

By default, Node.js uses **4 threads** in the thread pool.

---

## 4. Worker Threads

### What are Worker Threads?
- Worker threads are separate JavaScript threads.
- They allow parallel execution of JavaScript code.

### Why Worker Threads are needed
- JavaScript is single-threaded by default.
- CPU-heavy tasks can block the event loop.
- Worker threads help run such tasks in parallel.

### Difference between Thread Pool and Worker Threads

| Thread Pool | Worker Threads |
|------------|----------------|
| Managed by libuv | Managed by Node.js |
| Used internally | Used by developers |
| Executes C/C++ tasks | Executes JavaScript code |
| Fixed size | Can be created as needed |

---

## 5. Event Loop Queues

### Macro Task Queue
- Contains tasks that are executed after micro tasks.
- Examples:
  - `setTimeout`
  - `setInterval`
  - I/O callbacks
  - `setImmediate`

### Micro Task Queue
- Contains high-priority tasks.
- Executed immediately after the current operation.
- Examples:
  - `Promise.then()`
  - `process.nextTick()`

### Execution Priority
1. Call Stack
2. Micro Task Queue
3. Macro Task Queue

### Examples
- Promise callbacks → Micro Task Queue
- Timer callbacks → Macro Task Queue

Micro tasks are always executed before macro tasks.

---

## Conclusion

Node.js internally uses V8, libuv, the event loop, and background threads to efficiently handle asynchronous operations.  
This design makes Node.js fast, scalable, and suitable for real-world server-side applications.
