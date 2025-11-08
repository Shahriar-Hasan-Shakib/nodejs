# Worker Threads
> CPU-intensive কাজের জন্য multi-threading

## বিষয়সূচি
- [Worker Threads পরিচিতি](#worker-threads-পরিচিতি)
- [Worker Threads বনাম Child Processes](#worker-threads-বনাম-child-processes)
- [Worker Threads তৈরি করা](#worker-threads-তৈরি-করা)
- [Worker Thread Communication](#worker-thread-communication)
- [MessagePort এবং MessageChannel](#messageport-এবং-messagechannel)
- [SharedArrayBuffer](#sharedarraybuffer)
- [CPU-Intensive Tasks](#cpu-intensive-tasks)
- [Thread Pool](#thread-pool)
- [Best Practices](#best-practices)
- [সাধারণ ভুল এবং সমাধান](#সাধারণ-ভুল-এবং-সমাধান)

---

## Worker Threads পরিচিতি

Worker threads CPU-intensive কাজ parallel এ চালানোর জন্য ব্যবহৃত হয়। এটি Node.js এ true multi-threading enable করে।

### কেন Worker Threads ব্যবহার করবেন?

✅ **CPU-intensive tasks**: Main thread block না করে  
✅ **True parallelism**: Multiple cores ব্যবহার  
✅ **Shared memory**: SharedArrayBuffer দিয়ে  
✅ **Lightweight**: Child processes থেকে কম resource  
✅ **Fast communication**: Structured clone algorithm

### Worker Threads Module

```javascript
import { Worker, isMainThread, parentPort } from 'worker_threads';
```

---

## Worker Threads বনাম Child Processes

### পার্থক্য

| Feature | Worker Threads | Child Processes |
|---------|----------------|-----------------|
| Memory | Shared (optional) | Separate |
| Startup time | দ্রুত | ধীর |
| Communication | Fast (structured clone) | Slow (serialization) |
| Use case | CPU-intensive | I/O, isolation |
| Overhead | কম | বেশি |

### কখন কোনটি ব্যবহার করবেন

```javascript
// ✅ Worker Threads - CPU-intensive computation
// Image processing, cryptography, data processing
new Worker('./cpu-task.js');

// ✅ Child Processes - External commands, isolation
// Running shell commands, different languages
spawn('python', ['script.py']);

// ✅ Cluster - Web servers, load balancing
// HTTP servers across multiple cores
cluster.fork();
```

---

## Worker Threads তৈরি করা

### মৌলিক Worker Thread

**Main Thread**

```javascript
import { Worker } from 'worker_threads';

// Worker thread তৈরি করা
const worker = new Worker('./worker.js');

// Message পাঠানো
worker.postMessage({ task: 'calculate', data: [1, 2, 3, 4, 5] });

// Message receive করা
worker.on('message', (result) => {
  console.log('Result from worker:', result);
});

// Error handling
worker.on('error', (error) => {
  console.error('Worker error:', error);
});

// Worker exit হলে
worker.on('exit', (code) => {
  if (code !== 0) {
    console.error(`Worker stopped with exit code ${code}`);
  }
});
```

**Worker Thread (worker.js)**

```javascript
import { parentPort } from 'worker_threads';

// Message receive করা
parentPort.on('message', (message) => {
  console.log('Received from main:', message);
  
  if (message.task === 'calculate') {
    // Calculation করা
    const sum = message.data.reduce((a, b) => a + b, 0);
    
    // Result পাঠানো
    parentPort.postMessage({ result: sum });
  }
});
```

### Inline Worker (workerData সহ)

```javascript
import { Worker } from 'worker_threads';

const worker = new Worker(`
  const { parentPort, workerData } = require('worker_threads');
  
  // workerData থেকে data পাওয়া
  const result = workerData.numbers.reduce((a, b) => a + b, 0);
  
  parentPort.postMessage(result);
`, {
  eval: true,
  workerData: {
    numbers: [1, 2, 3, 4, 5]
  }
});

worker.on('message', (result) => {
  console.log('Sum:', result); // 15
});
```

### Promise-based Worker

```javascript
import { Worker } from 'worker_threads';

function runWorker(workerPath, data) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(workerPath, {
      workerData: data
    });
    
    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', (code) => {
      if (code !== 0) {
        reject(new Error(`Worker stopped with exit code ${code}`));
      }
    });
  });
}

// ব্যবহার
try {
  const result = await runWorker('./worker.js', {
    numbers: [1, 2, 3, 4, 5]
  });
  console.log('Result:', result);
} catch (error) {
  console.error('Error:', error.message);
}
```

---

## Worker Thread Communication

### workerData দিয়ে Data পাঠানো

```javascript
import { Worker } from 'worker_threads';

const worker = new Worker('./worker.js', {
  workerData: {
    config: { timeout: 5000 },
    input: [1, 2, 3, 4, 5]
  }
});

// worker.js
import { workerData, parentPort } from 'worker_threads';

console.log('Config:', workerData.config);
console.log('Input:', workerData.input);

const result = workerData.input.reduce((a, b) => a + b, 0);
parentPort.postMessage(result);
```

### postMessage দিয়ে Communication

```javascript
// Main thread
const worker = new Worker('./worker.js');

worker.postMessage({ type: 'START', data: [1, 2, 3] });

worker.on('message', (msg) => {
  if (msg.type === 'PROGRESS') {
    console.log(`Progress: ${msg.percentage}%`);
  } else if (msg.type === 'RESULT') {
    console.log('Result:', msg.data);
  }
});

// Worker thread
import { parentPort } from 'worker_threads';

parentPort.on('message', (msg) => {
  if (msg.type === 'START') {
    // Processing with progress updates
    for (let i = 0; i < msg.data.length; i++) {
      const percentage = ((i + 1) / msg.data.length) * 100;
      parentPort.postMessage({
        type: 'PROGRESS',
        percentage
      });
    }
    
    const result = msg.data.reduce((a, b) => a + b, 0);
    parentPort.postMessage({
      type: 'RESULT',
      data: result
    });
  }
});
```

### Transferable Objects

```javascript
import { Worker } from 'worker_threads';

// ArrayBuffer transfer করা (zero-copy)
const buffer = new ArrayBuffer(1024);
const view = new Uint8Array(buffer);
view.fill(42);

const worker = new Worker('./worker.js');

// Buffer transfer করা (মূল thread এ আর accessible নয়)
worker.postMessage({ buffer }, [buffer]);

console.log(buffer.byteLength); // 0 (transferred)

// worker.js
import { parentPort } from 'worker_threads';

parentPort.on('message', (msg) => {
  const view = new Uint8Array(msg.buffer);
  console.log('Received buffer, first value:', view[0]); // 42
});
```

---

## MessagePort এবং MessageChannel

### MessageChannel তৈরি করা

```javascript
import { Worker, MessageChannel } from 'worker_threads';

const worker = new Worker('./worker.js');
const { port1, port2 } = new MessageChannel();

// port2 worker এ পাঠানো
worker.postMessage({ port: port2 }, [port2]);

// port1 দিয়ে communication
port1.on('message', (msg) => {
  console.log('Received via port:', msg);
});

port1.postMessage('Hello from main thread');

// worker.js
import { parentPort } from 'worker_threads';

parentPort.on('message', (msg) => {
  if (msg.port) {
    const port = msg.port;
    
    port.on('message', (data) => {
      console.log('Received in worker:', data);
      port.postMessage('Hello from worker');
    });
  }
});
```

---

## SharedArrayBuffer

Shared memory একাধিক threads এর মধ্যে।

### মৌলিক SharedArrayBuffer

```javascript
import { Worker } from 'worker_threads';

// Shared memory তৈরি করা
const sharedBuffer = new SharedArrayBuffer(1024);
const sharedArray = new Int32Array(sharedBuffer);

// Initial value সেট করা
sharedArray[0] = 0;

const worker = new Worker(`
  const { workerData, parentPort } = require('worker_threads');
  const sharedArray = new Int32Array(workerData.sharedBuffer);
  
  // Shared memory modify করা
  for (let i = 0; i < 1000; i++) {
    Atomics.add(sharedArray, 0, 1);
  }
  
  parentPort.postMessage('done');
`, {
  eval: true,
  workerData: { sharedBuffer }
});

worker.on('message', () => {
  console.log('Counter value:', sharedArray[0]); // 1000
});
```

### Atomics দিয়ে Thread-Safe Operations

```javascript
import { Worker } from 'worker_threads';

const sharedBuffer = new SharedArrayBuffer(4);
const sharedArray = new Int32Array(sharedBuffer);

function createCounterWorker() {
  return new Worker(`
    const { workerData } = require('worker_threads');
    const sharedArray = new Int32Array(workerData.sharedBuffer);
    
    for (let i = 0; i < 100000; i++) {
      // Atomic increment (thread-safe)
      Atomics.add(sharedArray, 0, 1);
    }
  `, {
    eval: true,
    workerData: { sharedBuffer }
  });
}

// ১০টি workers তৈরি করা
const workers = Array.from({ length: 10 }, () => createCounterWorker());

Promise.all(workers.map(w => new Promise(resolve => w.on('exit', resolve))))
  .then(() => {
    console.log('Final counter:', sharedArray[0]); // 1000000
  });
```

---

## CPU-Intensive Tasks

### Example: Prime Number Calculation

**Main Thread**

```javascript
import { Worker } from 'worker_threads';

async function findPrimes(max, numWorkers = 4) {
  const chunkSize = Math.floor(max / numWorkers);
  const workers = [];
  
  for (let i = 0; i < numWorkers; i++) {
    const start = i * chunkSize + (i === 0 ? 2 : 0);
    const end = i === numWorkers - 1 ? max : (i + 1) * chunkSize;
    
    const worker = new Worker('./prime-worker.js', {
      workerData: { start, end }
    });
    
    workers.push(new Promise((resolve, reject) => {
      worker.on('message', resolve);
      worker.on('error', reject);
    }));
  }
  
  const results = await Promise.all(workers);
  return results.flat();
}

console.time('findPrimes');
const primes = await findPrimes(1000000, 4);
console.timeEnd('findPrimes');
console.log(`Found ${primes.length} primes`);
```

**Worker (prime-worker.js)**

```javascript
import { workerData, parentPort } from 'worker_threads';

function isPrime(n) {
  if (n < 2) return false;
  if (n === 2) return true;
  if (n % 2 === 0) return false;
  
  for (let i = 3; i <= Math.sqrt(n); i += 2) {
    if (n % i === 0) return false;
  }
  return true;
}

function findPrimesInRange(start, end) {
  const primes = [];
  for (let n = start; n <= end; n++) {
    if (isPrime(n)) {
      primes.push(n);
    }
  }
  return primes;
}

const { start, end } = workerData;
const primes = findPrimesInRange(start, end);
parentPort.postMessage(primes);
```

### Example: Image Processing

```javascript
import { Worker } from 'worker_threads';
import fs from 'fs/promises';

async function processImage(imagePath) {
  // Image data পড়া
  const buffer = await fs.readFile(imagePath);
  
  return new Promise((resolve, reject) => {
    const worker = new Worker(`
      const { parentPort, workerData } = require('worker_threads');
      
      // Image processing logic
      const buffer = Buffer.from(workerData.buffer);
      
      // Grayscale conversion (simple example)
      for (let i = 0; i < buffer.length; i += 4) {
        const avg = (buffer[i] + buffer[i + 1] + buffer[i + 2]) / 3;
        buffer[i] = avg;     // Red
        buffer[i + 1] = avg; // Green
        buffer[i + 2] = avg; // Blue
      }
      
      parentPort.postMessage(buffer);
    `, {
      eval: true,
      workerData: { buffer }
    });
    
    worker.on('message', resolve);
    worker.on('error', reject);
  });
}

const processed = await processImage('image.png');
await fs.writeFile('output.png', processed);
```

---

## Thread Pool

### Simple Thread Pool Implementation

```javascript
import { Worker } from 'worker_threads';
import os from 'os';
import { EventEmitter } from 'events';

class WorkerPool extends EventEmitter {
  constructor(workerPath, numWorkers = os.cpus().length) {
    super();
    this.workerPath = workerPath;
    this.workers = [];
    this.freeWorkers = [];
    this.tasks = [];
    
    for (let i = 0; i < numWorkers; i++) {
      this.addWorker();
    }
  }
  
  addWorker() {
    const worker = new Worker(this.workerPath);
    
    worker.on('message', (result) => {
      // Task complete
      if (worker.currentTask) {
        worker.currentTask.resolve(result);
        worker.currentTask = null;
      }
      
      // পরবর্তী task নেওয়া
      if (this.tasks.length > 0) {
        const task = this.tasks.shift();
        this.runTask(worker, task);
      } else {
        this.freeWorkers.push(worker);
      }
    });
    
    worker.on('error', (error) => {
      if (worker.currentTask) {
        worker.currentTask.reject(error);
        worker.currentTask = null;
      }
    });
    
    this.workers.push(worker);
    this.freeWorkers.push(worker);
  }
  
  runTask(worker, task) {
    worker.currentTask = task;
    worker.postMessage(task.data);
  }
  
  exec(data) {
    return new Promise((resolve, reject) => {
      const task = { data, resolve, reject };
      
      if (this.freeWorkers.length > 0) {
        const worker = this.freeWorkers.pop();
        this.runTask(worker, task);
      } else {
        this.tasks.push(task);
      }
    });
  }
  
  destroy() {
    for (const worker of this.workers) {
      worker.terminate();
    }
  }
}

// ব্যবহার
const pool = new WorkerPool('./worker.js', 4);

// একসাথে অনেক tasks
const tasks = Array.from({ length: 100 }, (_, i) => {
  return pool.exec({ number: i });
});

const results = await Promise.all(tasks);
console.log('All tasks completed');

pool.destroy();
```

---

## Best Practices

### ✅ সঠিক সংখ্যক Threads ব্যবহার করুন

```javascript
import os from 'os';

// CPU cores এর সমান
const numWorkers = os.cpus().length;

// অথবা একটু কম (main thread এর জন্য)
const optimalWorkers = Math.max(1, os.cpus().length - 1);
```

### ✅ Worker Pool ব্যবহার করুন

```javascript
// ❌ প্রতি request এ নতুন worker (expensive)
app.get('/process', (req, res) => {
  const worker = new Worker('./worker.js');
  // ...
});

// ✅ Worker pool ব্যবহার করুন
const pool = new WorkerPool('./worker.js', 4);

app.get('/process', async (req, res) => {
  const result = await pool.exec(req.body);
  res.json(result);
});
```

### ✅ Error Handling সবসময় করুন

```javascript
const worker = new Worker('./worker.js');

worker.on('error', (error) => {
  console.error('Worker error:', error);
});

worker.on('exit', (code) => {
  if (code !== 0) {
    console.error(`Worker stopped with exit code ${code}`);
  }
});
```

### ✅ Large Data Transfer এর জন্য SharedArrayBuffer ব্যবহার করুন

```javascript
// ❌ Large data clone করা (slow)
worker.postMessage({ bigArray: new Array(1000000) });

// ✅ SharedArrayBuffer ব্যবহার করুন
const sharedBuffer = new SharedArrayBuffer(1000000 * 4);
worker.postMessage({ sharedBuffer });
```

---

## সাধারণ ভুল এবং সমাধান

### ❌ ভুল: Closures Worker Code এ

```javascript
// এটি করবেন না - worker আলাদা context এ চলে
const multiplier = 2;

const worker = new Worker(`
  // multiplier accessible নয়!
  const result = ${multiplier} * 10;
`, { eval: true });
```

### ✅ সঠিক: workerData ব্যবহার করুন

```javascript
const worker = new Worker('./worker.js', {
  workerData: { multiplier: 2 }
});

// worker.js
import { workerData } from 'worker_threads';
const result = workerData.multiplier * 10;
```

### ❌ ভুল: Worker Threads Leak

```javascript
// এটি করবেন না
setInterval(() => {
  new Worker('./worker.js');
}, 1000);
```

### ✅ সঠিক: Workers Properly Terminate করুন

```javascript
const workers = [];

setInterval(() => {
  const worker = new Worker('./worker.js');
  workers.push(worker);
  
  worker.on('exit', () => {
    const index = workers.indexOf(worker);
    workers.splice(index, 1);
  });
}, 1000);

// Cleanup
process.on('exit', () => {
  workers.forEach(w => w.terminate());
});
```

---

## সারাংশ

Worker threads Node.js এ true parallelism enable করে। এই lesson এ আমরা শিখলাম:

- ✅ Worker threads তৈরি এবং management
- ✅ Worker thread communication (postMessage, workerData)
- ✅ SharedArrayBuffer এবং Atomics
- ✅ CPU-intensive tasks parallel এ চালানো
- ✅ Thread pool implementation
- ✅ Best practices এবং common pitfalls

পরবর্তী part এ আমরা web applications development শিখব! 🚀

---

**পরবর্তী**: [Part 7: Web Applications](../07-web-applications/29-http-server-deep-dive.md)
