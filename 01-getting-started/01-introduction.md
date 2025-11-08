# ১. Node.js পরিচিতি

## Node.js কী?

Node.js হলো একটি **ওপেন সোর্স, ক্রস-প্ল্যাটফর্ম JavaScript রানটাইম এনভায়রনমেন্ট** যা ব্রাউজারের বাইরে JavaScript কোড চালাতে দেয়। এটি **Google এর V8 JavaScript Engine** এর উপর নির্মিত, যা Chrome ব্রাউজারেও ব্যবহৃত হয়।

সহজ কথায়:
- ব্রাউজারে JavaScript শুধু ফ্রন্টএন্ডে কাজ করে
- Node.js দিয়ে আপনি JavaScript দিয়ে **সার্ভার, API, ডেস্কটপ অ্যাপ** বানাতে পারবেন
- একই ভাষা (JavaScript) দিয়ে পুরো স্ট্যাক (Full Stack) ডেভেলপমেন্ট করা যায়

```javascript
// Node.js এ একটি সাধারণ HTTP সার্ভার
import http from 'http';

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from Node.js!');
});

server.listen(3000, () => {
  console.log('Server running at http://localhost:3000/');
});
```

### মূল বৈশিষ্ট্য:
- **JavaScript Everywhere**: ফ্রন্ট-এন্ড এবং ব্যাক-এন্ড উভয় জায়গায় একই ভাষা ব্যবহার করা যায়
- **Non-Blocking I/O**: একসাথে অনেক request handle করতে পারে
- **Event-Driven**: Event-based architecture ব্যবহার করে
- **Fast Execution**: V8 Engine এর কারণে অত্যন্ত দ্রুত
- **NPM Ecosystem**: বিশাল package ecosystem (১০ লাখের বেশি packages)

---

## Node.js এর ইতিহাস ও বিবর্তন

### ইতিহাস:

- **২০০৯**: Ryan Dahl Node.js তৈরি করেন
- **২০১০**: NPM (Node Package Manager) চালু হয়
- **২০১১**: Windows support যুক্ত হয়
- **২০১৫**: Node.js Foundation তৈরি হয়, io.js এর সাথে merge হয়
- **২০১৯**: OpenJS Foundation এর অধীনে আসে
- **২০২২**: Node.js 18 LTS (Hydrogen) রিলিজ হয়
- **২০২৩**: Node.js 20 LTS (Iron) রিলিজ হয়
- **২০২৪**: Node.js 22 LTS (Jod) রিলিজ হয়
- **২০২৫**: Node.js 23 (Current) এবং Node.js 24 LTS (Krypton) expected

### Version Timeline:
```
v0.x → v4.x → v6.x → v8.x → v10.x → v12.x → v14.x → v16.x → v18.x → v20.x → v22.x (LTS) → v23.x (Current)
```

---

## Node.js বনাম Browser JavaScript

| বৈশিষ্ট্য | Node.js | Browser JavaScript |
|---------|---------|-------------------|
| **Environment** | Server-side | Client-side |
| **DOM API** | নেই | আছে (document, window) |
| **File System** | সরাসরি access আছে (fs module) | নেই (security reasons) |
| **Global Object** | `global` (Node.js < 16), `globalThis` | `window`, `globalThis` |
| **Modules** | CommonJS, ES Modules | ES Modules, Script tags |
| **Purpose** | Backend APIs, servers, CLI tools | User interface, interactivity |
| **Networking** | HTTP, TCP, UDP servers তৈরি করা যায় | Fetch API, WebSocket client |

### উদাহরণ:

**Browser JavaScript:**
```javascript
// DOM manipulation
document.getElementById('button').addEventListener('click', () => {
  console.log('Button clicked!');
});

// Window object
console.log(window.location.href);
```

**Node.js:**
```javascript
// File system access
import fs from 'fs';

// ফাইল পড়া
const data = fs.readFileSync('file.txt', 'utf-8');
console.log(data);

// HTTP server তৈরি
import http from 'http';

const server = http.createServer((req, res) => {
  res.end('Hello from Node.js!');
});

server.listen(3000);
```

---

## কেন Node.js ব্যবহার করবেন?

### ১. **JavaScript Everywhere**
একই ভাষা ব্যবহার করে frontend এবং backend উভয় তৈরি করা যায়। এতে developers রা সহজে context switch করতে পারে।

### ২. **High Performance**
V8 Engine JavaScript কে machine code এ compile করে, যা অত্যন্ত দ্রুত execution দেয়।

### ৩. **Non-Blocking I/O**
Node.js asynchronous এবং non-blocking, অর্থাৎ একটি request শেষ হওয়ার জন্য wait না করেই পরবর্তী request process করতে পারে।

```javascript
// Non-blocking example
import fs from 'fs/promises';

// একসাথে দুইটি file পড়া (parallel)
async function readFiles() {
  const [file1, file2] = await Promise.all([
    fs.readFile('file1.txt', 'utf-8'),
    fs.readFile('file2.txt', 'utf-8')
  ]);
  
  console.log('File 1:', file1);
  console.log('File 2:', file2);
}

readFiles();
```

### ৪. **NPM - বিশাল Package Ecosystem**
১০ লাখের বেশি packages available যা development দ্রুত এবং সহজ করে।

### ৫. **Scalability**
Node.js সহজে horizontal এবং vertical scaling করা যায়। Clustering এবং load balancing support built-in।

### ৬. **Community Support**
বিশাল active community এবং প্রচুর learning resources।

---

## Node.js এর Use Cases

### ১. **RESTful APIs**
Backend APIs তৈরি করার জন্য আদর্শ।

```javascript
import express from 'express';

const app = express();

app.get('/api/users', (req, res) => {
  res.json({ users: ['Alice', 'Bob', 'Charlie'] });
});

app.listen(3000, () => {
  console.log('API running on port 3000');
});
```

### ২. **Real-Time Applications**
Chat apps, live notifications, collaborative tools:

- Socket.io দিয়ে real-time communication
- WebSocket support
- Server-Sent Events (SSE)

### ৩. **Microservices**
Small, independent services যা একসাথে কাজ করে।

### ৪. **Streaming Applications**
Video/audio streaming, file uploads:

```javascript
import fs from 'fs';
import http from 'http';

http.createServer((req, res) => {
  const stream = fs.createReadStream('video.mp4');
  stream.pipe(res); // Stream করে video পাঠানো
}).listen(3000);
```

### ৫. **Command Line Tools (CLI)**
Development tools, utilities:

```javascript
#!/usr/bin/env node
// CLI tool example

import { Command } from 'commander';

const program = new Command();

program
  .version('1.0.0')
  .description('My CLI tool')
  .option('-n, --name <name>', 'Your name')
  .action((options) => {
    console.log(`Hello, ${options.name}!`);
  });

program.parse(process.argv);
```

### ৬. **IoT Applications**
Raspberry Pi, Arduino সাথে integration।

### ৭. **Serverless Functions**
AWS Lambda, Google Cloud Functions, Azure Functions।

### Node.js কোথায় ব্যবহার করবেন না:

❌ **CPU-Intensive Tasks**: Heavy computation যেমন image/video processing, machine learning  
❌ **Blocking Operations**: Long-running synchronous operations  

এসব ক্ষেত্রে Python, Go, বা Java ভালো option।

---

## Node.js Architecture Overview

Node.js এর architecture তিনটি main component:

```
┌─────────────────────────────────┐
│   JavaScript Code (Your App)   │
├─────────────────────────────────┤
│    Node.js APIs & Modules       │
├─────────────────────────────────┤
│      Node.js Bindings           │
├─────────────────────────────────┤
│   V8 Engine  │    Libuv         │
├──────────────┴──────────────────┤
│      Operating System            │
└─────────────────────────────────┘
```

### Components:

1. **JavaScript Code**: আপনার লেখা code
2. **Node.js APIs**: Built-in modules (fs, http, etc.)
3. **V8 Engine**: JavaScript কে machine code এ compile করে
4. **Libuv**: Async I/O operations handle করে (C library)
5. **Node.js Bindings**: V8 এবং Libuv কে connect করে

---

## Event-Driven, Non-Blocking I/O Model

### Blocking (Synchronous):
```javascript
import fs from 'fs';

// Blocking: পরবর্তী line execute হওয়ার আগে file পড়া শেষ হবে
const data = fs.readFileSync('file.txt', 'utf-8');
console.log(data);
console.log('File read complete'); // এটি file পড়ার পরে execute হবে
```

### Non-Blocking (Asynchronous):
```javascript
import fs from 'fs/promises';

// Non-blocking: file পড়া শুরু হবে কিন্তু program থেমে থাকবে না
async function readFile() {
  const data = await fs.readFile('file.txt', 'utf-8');
  console.log(data);
}

readFile();
console.log('Reading file...'); // এটি আগে execute হবে
```

### Event-Driven Example:
```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// Event listener
emitter.on('greet', (name) => {
  console.log(`Hello, ${name}!`);
});

// Event emit
emitter.emit('greet', 'Node.js'); // Output: Hello, Node.js!
```

---

## Single-Threaded Event Loop

Node.js **single-threaded** কিন্তু **asynchronous I/O** operations handle করতে পারে।

### Event Loop Phases:

```
   ┌───────────────────────────┐
┌─>│           timers          │ (setTimeout, setInterval)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │ (I/O callbacks)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │ (internal)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │ (retrieve new I/O events)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │ (setImmediate)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──│      close callbacks      │
   └───────────────────────────┘
```

### Example:
```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timer 1'); // 3rd (timer phase)
}, 0);

setImmediate(() => {
  console.log('Immediate 1'); // 4th (check phase)
});

process.nextTick(() => {
  console.log('Next Tick 1'); // 2nd (microtask)
});

console.log('End'); // 1st (synchronous)

// Output:
// Start
// End
// Next Tick 1
// Timer 1
// Immediate 1
```

---

## Libuv এবং C++ Bindings

### Libuv:
- **Cross-platform C library**
- Async I/O operations handle করে (file system, networking, etc.)
- Thread pool maintain করে (default: 4 threads)
- Event loop implement করে

### কিভাবে কাজ করে:
```
JavaScript Code (fs.readFile)
         ↓
   Node.js Bindings
         ↓
   Libuv Thread Pool
         ↓
   Operating System (read file)
         ↓
   Callback returns to Event Loop
```

### Thread Pool Size Change:
```javascript
// Set thread pool size
process.env.UV_THREADPOOL_SIZE = 8;

import fs from 'fs';

// Heavy I/O operation
fs.readFile('large-file.txt', (err, data) => {
  console.log('File read complete');
});
```

---

## V8 JavaScript Engine

### V8 Engine কী?
- **Google** দ্বারা তৈরি open-source JavaScript engine
- Chrome browser এ ব্যবহৃত হয়
- JavaScript কে **machine code** এ compile করে (JIT compilation)
- Node.js এ embedded

### V8 Features:
- **JIT Compilation**: Runtime এ code optimize করে
- **Garbage Collection**: Automatic memory management
- **Hidden Classes**: Objects এর structure optimize করে
- **Inline Caching**: Property access দ্রুত করে

### V8 Optimization Tips:
```javascript
// ❌ Bad: Dynamic property addition
const obj = {};
obj.name = 'Alice';
obj.age = 25;

// ✅ Good: Define structure upfront
const obj = { name: 'Alice', age: 25 };

// ❌ Bad: Changing types
let x = 42;
x = 'Hello'; // Type change

// ✅ Good: Consistent types
let num = 42;
let str = 'Hello';
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Blocking the Event Loop
```javascript
// Bad: Synchronous operations
import fs from 'fs';

const data = fs.readFileSync('large-file.txt'); // Blocks!
```

**✅ Fix:**
```javascript
// Good: Asynchronous operations
import fs from 'fs/promises';

const data = await fs.readFile('large-file.txt');
```

### ❌ Mistake 2: Not Handling Errors
```javascript
// Bad: No error handling
fs.readFile('file.txt', (err, data) => {
  console.log(data.toString()); // Crashes if file doesn't exist
});
```

**✅ Fix:**
```javascript
// Good: Proper error handling
fs.readFile('file.txt', (err, data) => {
  if (err) {
    console.error('Error reading file:', err);
    return;
  }
  console.log(data.toString());
});
```

### ❌ Mistake 3: Using Global Variables
```javascript
// Bad: Global variables
var config = { apiUrl: 'https://api.example.com' };
```

**✅ Fix:**
```javascript
// Good: Module exports
const config = { apiUrl: 'https://api.example.com' };
export default config;
```

---

## Recommended Folder Structure

```
my-nodejs-project/
├── src/
│   ├── config/
│   │   └── config.js
│   ├── controllers/
│   │   └── userController.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── userRoutes.js
│   ├── utils/
│   │   └── helpers.js
│   └── app.js
├── tests/
│   └── user.test.js
├── package.json
├── .env
├── .gitignore
└── README.md
```

---

## References & Learning Resources

### Official Documentation:
- [Node.js Official Docs](https://nodejs.org/docs/)
- [Node.js API Reference](https://nodejs.org/api/)

### Community Resources:
- [Node.js GitHub](https://github.com/nodejs/node)
- [NPM Registry](https://www.npmjs.com/)
- [Node.js Blog](https://nodejs.org/en/blog/)

### Books:
- "Node.js Design Patterns" by Mario Casciaro
- "Node.js The Right Way" by Jim Wilson

### Online Learning:
- [Node.js Official Learning](https://nodejs.org/en/learn/)
- [MDN Web Docs - Node.js](https://developer.mozilla.org/)
- [freeCodeCamp Node.js](https://www.freecodecamp.org/)

---

## পরবর্তী পাঠ

এখন যেহেতু আপনি Node.js সম্পর্কে জানেন, পরবর্তী পাঠে আমরা শিখব কীভাবে Node.js install এবং setup করতে হয়।

**Next**: [২. পরিবেশ সেটআপ](./02-environment-setup.md)
