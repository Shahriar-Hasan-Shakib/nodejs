# ১৮. Asynchronous JavaScript বোঝা

> JavaScript Event Loop এবং Asynchronous Programming-এর মূল ধারণা

## বিষয়সূচি
- [Synchronous বনাম Asynchronous](#synchronous-বনাম-asynchronous)
- [Blocking বনাম Non-Blocking Code](#blocking-বনাম-non-blocking-code)
- [JavaScript Event Loop](#javascript-event-loop)
- [Call Stack](#call-stack)
- [Task Queue (Callback Queue)](#task-queue-callback-queue)
- [Microtask Queue](#microtask-queue)
- [Event Loop Phases](#event-loop-phases)
- [process.nextTick()](#processnexttick)
- [setImmediate বনাম setTimeout](#setimmediate-বনাম-settimeout)
- [Practical Examples](#practical-examples)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Synchronous বনাম Asynchronous

### Synchronous Code

Synchronous code **একটির পর একটি** (sequentially) execute হয়। এক লাইন শেষ না হওয়া পর্যন্ত পরের লাইন শুরু হয় না।

```javascript
// Synchronous example
console.log('First');
console.log('Second');
console.log('Third');

// Output:
// First
// Second
// Third
```

**সমস্যা:**
```javascript
// ❌ Synchronous file reading (blocking)
import fs from 'fs';

console.log('Start');

// এই line execute হওয়া পর্যন্ত সবকিছু থেমে থাকবে
const data = fs.readFileSync('large-file.txt', 'utf8');
console.log('File read complete');

console.log('End');
```

### Asynchronous Code

Asynchronous code **অপেক্ষা না করে** পরের কাজ শুরু করে দেয়। Time-consuming operations background-এ চলে।

```javascript
// Asynchronous example
console.log('First');

// setTimeout asynchronous - এটি background-এ চলবে
setTimeout(() => {
  console.log('Second (after 1 second)');
}, 1000);

console.log('Third');

// Output:
// First
// Third
// Second (after 1 second)
```

**সমাধান:**
```javascript
// ✅ Asynchronous file reading (non-blocking)
import fs from 'fs';

console.log('Start');

// Background-এ file read হবে, program continue করবে
fs.readFile('large-file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log('File read complete');
});

console.log('End');

// Output:
// Start
// End
// File read complete
```

---

## Blocking বনাম Non-Blocking Code

### Blocking Code

Blocking code **execution থামিয়ে দেয়** যতক্ষণ না operation complete হয়।

```javascript
import fs from 'fs';

console.log('Before reading file');

// ❌ Blocking: Program freeze হয়ে যাবে
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data);

console.log('After reading file');
```

**Problems:**
- Server সব requests-এর জন্য একই process ব্যবহার করে
- একটি blocking operation সব users-কে affect করবে
- Poor performance এবং scalability

```javascript
// ❌ এই server একবারে একটি request handle করতে পারবে
import http from 'http';
import fs from 'fs';

const server = http.createServer((req, res) => {
  // Blocking operation - সব requests block হবে
  const data = fs.readFileSync('large-file.txt', 'utf8');
  res.end(data);
});

server.listen(3000);
```

### Non-Blocking Code

Non-blocking code **execution continue করে**, result পরে process হয়।

```javascript
import fs from 'fs';

console.log('Before reading file');

// ✅ Non-blocking: Program continue করবে
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});

console.log('After reading file');

// Output:
// Before reading file
// After reading file
// [file content]
```

**Benefits:**
```javascript
// ✅ এই server multiple requests একসাথে handle করতে পারবে
import http from 'http';
import fs from 'fs';

const server = http.createServer((req, res) => {
  // Non-blocking - other requests block হবে না
  fs.readFile('large-file.txt', 'utf8', (err, data) => {
    if (err) {
      res.writeHead(500);
      res.end('Error reading file');
      return;
    }
    res.end(data);
  });
});

server.listen(3000);
```

---

## JavaScript Event Loop

Event Loop হল JavaScript-এর **asynchronous behavior-এর core mechanism**। এটি নির্ধারণ করে কোন code কখন execute হবে।

### Event Loop কীভাবে কাজ করে

```
┌───────────────────────────┐
│       Call Stack          │  ← Synchronous code execute হয়
└───────────────────────────┘
            │
            ↓
┌───────────────────────────┐
│      Web APIs / Node APIs │  ← Async operations (setTimeout, fs.readFile, etc.)
└───────────────────────────┘
            │
            ↓
┌───────────────────────────┐
│    Callback Queue         │  ← Callbacks wait করে
│    (Task Queue)           │
└───────────────────────────┘
            │
            ↓ (Event Loop checks)
┌───────────────────────────┐
│       Call Stack          │  ← Callback execute হয়
└───────────────────────────┘
```

### Simple Example

```javascript
console.log('1: Start');

setTimeout(() => {
  console.log('2: Timeout callback');
}, 0);

console.log('3: End');

// Output:
// 1: Start
// 3: End
// 2: Timeout callback
```

**কেন এই order?**

1. `console.log('1: Start')` - Call Stack-এ execute হয়
2. `setTimeout()` - Web API-তে যায়, callback Task Queue-তে register হয়
3. `console.log('3: End')` - Call Stack-এ execute হয়
4. Call Stack খালি হওয়ার পর Event Loop Task Queue থেকে callback নিয়ে আসে
5. `console.log('2: Timeout callback')` - এখন execute হয়

---

## Call Stack

Call Stack হল **function execution track করার stack**। LIFO (Last In, First Out) নিয়মে কাজ করে।

### Call Stack Visualization

```javascript
function first() {
  console.log('Inside first');
  second();
  console.log('Back to first');
}

function second() {
  console.log('Inside second');
  third();
  console.log('Back to second');
}

function third() {
  console.log('Inside third');
}

first();

/*
Call Stack Evolution:

Step 1:           Step 2:           Step 3:           Step 4:
┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐
│ first() │      │ second()│      │ third() │      │ second()│
└─────────┘      │ first() │      │ second()│      │ first() │
                 └─────────┘      │ first() │      └─────────┘
                                  └─────────┘

Step 5:           Step 6:
┌─────────┐      (empty)
│ first() │
└─────────┘

Output:
Inside first
Inside second
Inside third
Back to second
Back to first
*/
```

### Stack Overflow

Call stack-এর limit থাকে। Recursive function সাবধানে লিখতে হয়:

```javascript
// ❌ Stack overflow error
function infiniteRecursion() {
  infiniteRecursion(); // No base case
}

infiniteRecursion();
// RangeError: Maximum call stack size exceeded

// ✅ Proper recursion with base case
function countdown(n) {
  if (n <= 0) return; // Base case
  console.log(n);
  countdown(n - 1);
}

countdown(5); // Works fine
```

---

## Task Queue (Callback Queue)

Task Queue (বা Callback Queue) হল যেখানে **asynchronous callbacks অপেক্ষা করে**।

### Task Queue Example

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timeout 1');
}, 0);

setTimeout(() => {
  console.log('Timeout 2');
}, 0);

console.log('End');

// Output:
// Start
// End
// Timeout 1
// Timeout 2
```

**Execution flow:**

1. `console.log('Start')` - Call Stack
2. First `setTimeout` - Callback → Task Queue
3. Second `setTimeout` - Callback → Task Queue
4. `console.log('End')` - Call Stack
5. Call Stack খালি → Event Loop Task Queue check করে
6. First callback execute হয়
7. Second callback execute হয়

---

## Microtask Queue

Microtask Queue হল **high-priority tasks-এর জন্য special queue**। Task Queue-এর আগে execute হয়।

### Microtasks vs Macrotasks

**Microtasks:**
- Promise callbacks (`.then()`, `.catch()`, `.finally()`)
- `process.nextTick()` (Node.js)
- `queueMicrotask()`

**Macrotasks (Tasks):**
- `setTimeout()`
- `setInterval()`
- `setImmediate()` (Node.js)
- I/O operations

### Priority Example

```javascript
console.log('1: Start');

setTimeout(() => {
  console.log('2: Macrotask (setTimeout)');
}, 0);

Promise.resolve().then(() => {
  console.log('3: Microtask (Promise)');
});

console.log('4: End');

// Output:
// 1: Start
// 4: End
// 3: Microtask (Promise)    ← Microtask first
// 2: Macrotask (setTimeout)  ← Macrotask after

/*
Priority order:
1. Synchronous code (Call Stack)
2. Microtasks (Promise callbacks)
3. Macrotasks (setTimeout, setInterval)
*/
```

### Complex Example

```javascript
console.log('Script start');

setTimeout(() => {
  console.log('setTimeout 1');
  Promise.resolve().then(() => {
    console.log('Promise inside setTimeout');
  });
}, 0);

Promise.resolve()
  .then(() => {
    console.log('Promise 1');
  })
  .then(() => {
    console.log('Promise 2');
  });

setTimeout(() => {
  console.log('setTimeout 2');
}, 0);

console.log('Script end');

// Output:
// Script start
// Script end
// Promise 1
// Promise 2
// setTimeout 1
// Promise inside setTimeout
// setTimeout 2
```

---

## Event Loop Phases

Node.js-এর Event Loop **৬টি phases**-এ কাজ করে:

```
   ┌───────────────────────────┐
┌─>│           timers          │  ← setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  ← I/O callbacks (error handling)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  ← Internal use
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  ← Retrieve new I/O events
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  ← setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  ← socket.on('close', ...)
   └───────────────────────────┘
```

### Phase Details

```javascript
import fs from 'fs';

// 1. Timers Phase
setTimeout(() => {
  console.log('setTimeout (timers phase)');
}, 0);

// 2. Poll Phase (I/O)
fs.readFile('file.txt', () => {
  console.log('File read (poll phase)');
  
  // 3. Check Phase
  setImmediate(() => {
    console.log('setImmediate (check phase)');
  });
  
  // Back to Timers Phase
  setTimeout(() => {
    console.log('setTimeout inside readFile');
  }, 0);
});

// 4. Close Phase
const net = require('net');
const socket = net.createConnection();
socket.on('close', () => {
  console.log('Socket closed (close phase)');
});
```

---

## process.nextTick()

`process.nextTick()` হল Node.js-এর **সবচেয়ে high-priority async method**। Current operation complete হওয়ার পরই, কিন্তু Event Loop পরবর্তী phase-এ যাওয়ার **আগে** execute হয়।

### Priority Order

```javascript
console.log('Start');

setTimeout(() => {
  console.log('setTimeout');
}, 0);

setImmediate(() => {
  console.log('setImmediate');
});

process.nextTick(() => {
  console.log('nextTick');
});

Promise.resolve().then(() => {
  console.log('Promise');
});

console.log('End');

// Output:
// Start
// End
// nextTick          ← Highest priority
// Promise           ← Microtask
// setTimeout        ← Macrotask
// setImmediate      ← Check phase
```

### nextTick Use Cases

```javascript
import { EventEmitter } from 'events';

class MyEmitter extends EventEmitter {
  constructor() {
    super();
    
    // ❌ ভুল: Event emit হবে listener attach হওয়ার আগে
    // this.emit('ready');
    
    // ✅ সঠিক: nextTick দিয়ে defer করা
    process.nextTick(() => {
      this.emit('ready');
    });
  }
}

const emitter = new MyEmitter();

// এখন listener attach করা হচ্ছে
emitter.on('ready', () => {
  console.log('Emitter is ready!');
});

// Output: Emitter is ready!
```

### nextTick Recursion Warning

```javascript
// ⚠️ সাবধান: Infinite nextTick loop Event Loop block করবে
function recursiveNextTick() {
  process.nextTick(recursiveNextTick);
}

recursiveNextTick(); // Program hang হবে

// ✅ ভালো: setImmediate ব্যবহার করুন
function recursiveImmediate() {
  setImmediate(recursiveImmediate);
}

recursiveImmediate(); // Event Loop continue করবে
```

---

## setImmediate বনাম setTimeout

### setImmediate

`setImmediate()` **check phase**-এ execute হয়।

```javascript
setImmediate(() => {
  console.log('setImmediate');
});
```

### setTimeout

`setTimeout()` **timers phase**-এ execute হয়।

```javascript
setTimeout(() => {
  console.log('setTimeout');
}, 0);
```

### Main Module Context

Main module-এ কোনটি আগে execute হবে তা **unpredictable**:

```javascript
// Unpredictable order
setTimeout(() => {
  console.log('setTimeout');
}, 0);

setImmediate(() => {
  console.log('setImmediate');
});

// May output:
// setTimeout
// setImmediate
// OR
// setImmediate
// setTimeout
```

### I/O Cycle Context

I/O cycle-এর মধ্যে `setImmediate` সবসময় আগে execute হয়:

```javascript
import fs from 'fs';

fs.readFile('file.txt', () => {
  // I/O callback-এর মধ্যে setImmediate আগে
  setTimeout(() => {
    console.log('setTimeout');
  }, 0);
  
  setImmediate(() => {
    console.log('setImmediate');
  });
});

// Always outputs:
// setImmediate
// setTimeout
```

### When to Use

```javascript
// ✅ setImmediate: I/O operations-এর পর কিছু করতে
fs.readFile('data.txt', (err, data) => {
  setImmediate(() => {
    // Process data in next iteration
    processData(data);
  });
});

// ✅ setTimeout: Specific delay প্রয়োজন হলে
setTimeout(() => {
  console.log('After 1 second');
}, 1000);
```

---

## Practical Examples

### Example 1: File Operations

```javascript
import fs from 'fs';

console.log('1: Program start');

// Asynchronous file read
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error reading file:', err);
    return;
  }
  console.log('3: File content:', data);
  
  // Process data after reading
  process.nextTick(() => {
    console.log('4: Processing file data...');
  });
});

console.log('2: Program continues...');

// Output:
// 1: Program start
// 2: Program continues...
// 3: File content: [content]
// 4: Processing file data...
```

### Example 2: Multiple Async Operations

```javascript
import fs from 'fs';

console.log('Start');

// Multiple async operations
fs.readFile('file1.txt', 'utf8', (err, data1) => {
  console.log('File 1 read');
});

fs.readFile('file2.txt', 'utf8', (err, data2) => {
  console.log('File 2 read');
});

setTimeout(() => {
  console.log('Timeout');
}, 0);

Promise.resolve().then(() => {
  console.log('Promise');
});

console.log('End');

// Typical output:
// Start
// End
// Promise (microtask first)
// Timeout
// File 1 read (or File 2 read - order depends on I/O)
// File 2 read (or File 1 read)
```

### Example 3: Event Loop Visualization

```javascript
function simulateEventLoop() {
  console.log('=== Event Loop Demo ===\n');
  
  // Synchronous
  console.log('1. Synchronous code');
  
  // Macrotask
  setTimeout(() => {
    console.log('4. setTimeout (Macrotask)');
  }, 0);
  
  // Microtask
  Promise.resolve().then(() => {
    console.log('3. Promise (Microtask)');
  });
  
  // nextTick (highest priority)
  process.nextTick(() => {
    console.log('2. nextTick');
  });
  
  // setImmediate (check phase)
  setImmediate(() => {
    console.log('5. setImmediate (Check phase)');
  });
}

simulateEventLoop();

// Output:
// === Event Loop Demo ===
// 
// 1. Synchronous code
// 2. nextTick
// 3. Promise (Microtask)
// 4. setTimeout (Macrotask)
// 5. setImmediate (Check phase)
```

---

## Best Practices

### ✅ DO: Non-Blocking Code লিখুন

```javascript
// ✅ ভালো: Asynchronous
import fs from 'fs/promises';

async function readFiles() {
  try {
    const data = await fs.readFile('file.txt', 'utf8');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}

readFiles();
```

### ✅ DO: Promise বা Async/Await ব্যবহার করুন

```javascript
// ✅ Modern approach
import fs from 'fs/promises';

async function processFiles() {
  try {
    const [file1, file2] = await Promise.all([
      fs.readFile('file1.txt', 'utf8'),
      fs.readFile('file2.txt', 'utf8')
    ]);
    
    console.log('Both files read');
  } catch (err) {
    console.error('Error:', err);
  }
}
```

### ✅ DO: Error Handling যুক্ত করুন

```javascript
// ✅ Proper error handling
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Failed to read file:', err);
    return;
  }
  console.log(data);
});
```

### ❌ DON'T: Synchronous Methods ব্যবহার করবেন না (Production)

```javascript
// ❌ এড়িয়ে চলুন: Production code-এ sync methods
import fs from 'fs';

const data = fs.readFileSync('file.txt', 'utf8'); // Blocks entire app
```

---

## Common Mistakes

### ❌ Mistake 1: Synchronous Code ব্যবহার করা

```javascript
// ❌ ভুল: Server block হবে
import http from 'http';
import fs from 'fs';

http.createServer((req, res) => {
  const data = fs.readFileSync('large-file.txt'); // Blocks all requests
  res.end(data);
}).listen(3000);

// ✅ সঠিক: Asynchronous
http.createServer((req, res) => {
  fs.readFile('large-file.txt', (err, data) => {
    if (err) {
      res.writeHead(500);
      res.end('Error');
      return;
    }
    res.end(data);
  });
}).listen(3000);
```

### ❌ Mistake 2: Event Loop বুঝতে না পারা

```javascript
// ❌ ভুল expectation
console.log('Start');

setTimeout(() => {
  console.log('This will NOT run first');
}, 0);

console.log('End');

// Output: Start, End, This will NOT run first
```

### ❌ Mistake 3: process.nextTick() Overuse

```javascript
// ❌ ভুল: nextTick recursion Event Loop starve করে
function recursiveTask() {
  process.nextTick(recursiveTask);
}

recursiveTask(); // Program hangs

// ✅ সঠিক: setImmediate ব্যবহার করুন
function recursiveTask() {
  setImmediate(recursiveTask);
}

recursiveTask(); // Event Loop continue করবে
```

### ❌ Mistake 4: Microtask vs Macrotask বুঝতে না পারা

```javascript
// ❌ ভুল expectation
setTimeout(() => {
  console.log('I thought I would run first!');
}, 0);

Promise.resolve().then(() => {
  console.log('But I run first!');
});

// Output:
// But I run first!
// I thought I would run first!
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Synchronous vs Asynchronous** - Code execution-এর পার্থক্য
2. **Blocking vs Non-Blocking** - Performance impact
3. **Event Loop** - JavaScript asynchronous behavior-এর core
4. **Call Stack** - Function execution tracking
5. **Task Queue** - Macrotask (setTimeout, setInterval)
6. **Microtask Queue** - High-priority tasks (Promises)
7. **Event Loop Phases** - Node.js-এর ৬টি phase
8. **process.nextTick()** - Highest priority scheduling
9. **setImmediate vs setTimeout** - কখন কোনটি ব্যবহার করবেন

### মূল Points

- ✅ Node.js asynchronous এবং non-blocking
- ✅ Event Loop single-threaded কিন্তু concurrent
- ✅ Microtasks (Promises) Macrotasks-এর আগে execute হয়
- ✅ `process.nextTick()` সবচেয়ে high-priority
- ✅ Production code-এ sync methods এড়িয়ে চলুন

---

**পরবর্তী Lesson**: [১৯. Callbacks](./19-callbacks.md) - Callback Pattern এবং Error Handling

**আগের Lesson**: [১৭. Util Module](../03-core-modules/17-util-module.md)

---

## References

- [Node.js Event Loop Documentation](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
- [MDN: Concurrency Model and Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
- [Philip Roberts: What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
