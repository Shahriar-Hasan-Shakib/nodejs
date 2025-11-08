# Node.js Performance Optimization
> Application-level performance tuning

## সূচিপত্র
- [Event Loop Optimization](#event-loop)
- [Memory Management](#memory-management)
- [CPU Optimization](#cpu-optimization)
- [Cluster Mode](#cluster-mode)
- [Best Practices](#best-practices)

---

## Event Loop

### Avoid Blocking

```javascript
// ❌ Bad: Blocking operation
const data = fs.readFileSync('large-file.txt');

// ✅ Good: Non-blocking
const data = await fs.promises.readFile('large-file.txt');

// ❌ Bad: Heavy computation blocks event loop
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

// ✅ Good: Use Worker Threads
import { Worker } from 'worker_threads';

function runWorker(n) {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./fibonacci-worker.js', {
      workerData: n
    });
    
    worker.on('message', resolve);
    worker.on('error', reject);
  });
}
```

### Process.nextTick vs setImmediate

```javascript
// Process.nextTick: Executes before next event loop
process.nextTick(() => {
  console.log('Next tick');
});

// setImmediate: Executes in next event loop iteration
setImmediate(() => {
  console.log('Immediate');
});

// For I/O operations, prefer setImmediate
setImmediate(() => {
  // I/O heavy task
});
```

---

## Memory Management

### Avoid Memory Leaks

```javascript
// ❌ Bad: Global variables
global.cache = new Map();

// ✅ Good: Use proper cache with limits
import LRU from 'lru-cache';

const cache = new LRU({
  max: 500,
  maxAge: 1000 * 60 * 60 // 1 hour
});

// ❌ Bad: Unremoved event listeners
emitter.on('event', handler); // Never removed

// ✅ Good: Remove listeners
emitter.once('event', handler); // Auto-removes
// or
emitter.off('event', handler);

// ❌ Bad: Circular references
const obj1 = {};
const obj2 = { ref: obj1 };
obj1.ref = obj2;

// ✅ Good: Use WeakMap for references
const weakMap = new WeakMap();
weakMap.set(obj1, obj2);
```

### Stream Large Data

```javascript
// ❌ Bad: Load entire file
const data = await fs.promises.readFile('large.json');
const json = JSON.parse(data.toString());

// ✅ Good: Stream data
import { pipeline } from 'stream/promises';
import { createReadStream } from 'fs';
import { createGunzip } from 'zlib';

await pipeline(
  createReadStream('large.json.gz'),
  createGunzip(),
  async function* (source) {
    for await (const chunk of source) {
      // Process chunk
      yield processChunk(chunk);
    }
  },
  createWriteStream('output.json')
);
```

---

## CPU Optimization

### Optimize Loops

```javascript
// ❌ Bad: Inefficient loop
for (let i = 0; i < array.length; i++) {
  // Recalculates length each iteration
}

// ✅ Good: Cache length
const len = array.length;
for (let i = 0; i < len; i++) {
  // ...
}

// ❌ Bad: Nested loops
for (const item1 of array1) {
  for (const item2 of array2) {
    if (item1.id === item2.id) {
      // ...
    }
  }
}

// ✅ Good: Use Map for lookup
const map = new Map(array2.map(item => [item.id, item]));
for (const item1 of array1) {
  const item2 = map.get(item1.id);
  if (item2) {
    // ...
  }
}
```

### Memoization

```javascript
// Memoize expensive computations
function memoize(fn) {
  const cache = new Map();
  
  return (...args) => {
    const key = JSON.stringify(args);
    
    if (cache.has(key)) {
      return cache.get(key);
    }
    
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const expensiveFunction = memoize((n) => {
  // Heavy computation
  return n * 2;
});
```

---

## Cluster Mode

```javascript
import cluster from 'cluster';
import os from 'os';
import express from 'express';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  
  console.log(`Master ${process.pid} is running`);
  
  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    cluster.fork(); // Restart worker
  });
  
} else {
  const app = express();
  
  app.get('/', (req, res) => {
    res.send(`Worker ${process.pid}`);
  });
  
  app.listen(3000, () => {
    console.log(`Worker ${process.pid} started`);
  });
}
```

---

## Best Practices

### 1. Use Compression

```javascript
import compression from 'compression';

app.use(compression({
  level: 6,
  threshold: 1024 // Only compress if > 1KB
}));
```

### 2. Enable HTTP/2

```javascript
import http2 from 'http2';
import fs from 'fs';

const server = http2.createSecureServer({
  key: fs.readFileSync('private-key.pem'),
  cert: fs.readFileSync('certificate.pem')
});

server.on('stream', (stream, headers) => {
  stream.respond({ ':status': 200 });
  stream.end('Hello HTTP/2');
});

server.listen(8443);
```

### 3. Use Native Modules

```javascript
// Use native crypto instead of JS implementations
import crypto from 'crypto';

const hash = crypto.createHash('sha256').update(data).digest('hex');
```

### 4. Optimize JSON Operations

```javascript
// ❌ Slow: JSON.stringify for large objects
const str = JSON.stringify(largeObject);

// ✅ Fast: Use fast-json-stringify
import fastJson from 'fast-json-stringify';

const stringify = fastJson({
  type: 'object',
  properties: {
    name: { type: 'string' },
    age: { type: 'integer' }
  }
});

const str = stringify(object);
```

### 5. Database Connection Reuse

```javascript
// ❌ Bad: Create connection per request
app.get('/users', async (req, res) => {
  const client = await MongoClient.connect(url);
  const users = await client.db().collection('users').find().toArray();
  await client.close();
  res.json(users);
});

// ✅ Good: Reuse connection
const client = await MongoClient.connect(url);
const db = client.db();

app.get('/users', async (req, res) => {
  const users = await db.collection('users').find().toArray();
  res.json(users);
});
```

---

**পরবর্তী**: [Docker Deployment](../15-deployment-devops/57-docker-deployment.md)
