# Cluster Module
> Multi-core processors কাজে লাগিয়ে Node.js applications scale করা

## বিষয়সূচি
- [Clustering পরিচিতি](#clustering-পরিচিতি)
- [Master-Worker Architecture](#master-worker-architecture)
- [Worker Processes তৈরি করা](#worker-processes-তৈরি-করা)
- [Load Balancing](#load-balancing)
- [Worker Events](#worker-events)
- [Worker Communication](#worker-communication)
- [Graceful Shutdown](#graceful-shutdown)
- [Worker Restart Strategies](#worker-restart-strategies)
- [Cluster বনাম Child Processes](#cluster-বনাম-child-processes)
- [PM2 Process Manager](#pm2-process-manager)
- [Best Practices](#best-practices)
- [সাধারণ ভুল এবং সমাধান](#সাধারণ-ভুল-এবং-সমাধান)

---

## Clustering পরিচিতি

Node.js single-threaded হওয়ায় শুধুমাত্র একটি CPU core ব্যবহার করে। Cluster module ব্যবহার করে আপনি একাধিক Node.js processes চালাতে পারেন যা সব CPU cores কাজে লাগায়।

### কেন Clustering ব্যবহার করবেন?

✅ **Multiple CPU cores ব্যবহার**: সম্পূর্ণ server capacity  
✅ **High availability**: একটি worker crash হলেও service চলবে  
✅ **Load distribution**: Request সব workers এ বণ্টন  
✅ **Zero-downtime restart**: Rolling restart সম্ভব  
✅ **Better performance**: আরও বেশি concurrent requests

### Architecture Overview

```
┌──────────────────────────────────────┐
│         Master Process               │
│  (Manages workers, doesn't handle    │
│   HTTP requests)                     │
└────────┬─────────────────────────────┘
         │
    ┌────┴────┬────────┬────────┬───────┐
    │         │        │        │       │
┌───▼───┐ ┌──▼───┐ ┌──▼───┐ ┌──▼───┐
│Worker1│ │Worker2│ │Worker3│ │Worker4│
│(Core 1)│(Core 2)│(Core 3)│(Core 4)│
└───────┘ └──────┘ └──────┘ └──────┘
```

---

## Master-Worker Architecture

Cluster module দুই ধরনের process তৈরি করে:

1. **Master Process**: Workers manage করে, requests handle করে না
2. **Worker Processes**: Actual কাজ করে (HTTP requests, etc.)

### মৌলিক Cluster Setup

```javascript
import cluster from 'cluster';
import os from 'os';
import http from 'http';

if (cluster.isPrimary) {
  // Master process
  console.log(`Master ${process.pid} is running`);
  
  // CPU cores অনুযায়ী workers তৈরি করুন
  const numCPUs = os.cpus().length;
  
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
  });
} else {
  // Worker process
  const server = http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Handled by worker ${process.pid}\n`);
  });
  
  server.listen(3000, () => {
    console.log(`Worker ${process.pid} started`);
  });
}
```

### cluster.isPrimary vs cluster.isMaster

```javascript
// Node.js 16+ এ isPrimary ব্যবহার করুন
if (cluster.isPrimary) {
  // Master code
}

// পুরাতন code এ isMaster (deprecated)
if (cluster.isMaster) {
  // Master code
}
```

---

## Worker Processes তৈরি করা

### সব CPU Cores ব্যবহার

```javascript
import cluster from 'cluster';
import os from 'os';
import http from 'http';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Master starting ${numCPUs} workers...`);
  
  // প্রতিটি CPU core এর জন্য worker
  for (let i = 0; i < numCPUs; i++) {
    const worker = cluster.fork();
    console.log(`Worker ${worker.id} (PID: ${worker.process.pid}) started`);
  }
  
  cluster.on('online', (worker) => {
    console.log(`Worker ${worker.id} is online`);
  });
  
  cluster.on('listening', (worker, address) => {
    console.log(`Worker ${worker.id} listening on ${address.port}`);
  });
} else {
  // Worker code
  http.createServer((req, res) => {
    res.end(`Worker ${process.pid} handled request\n`);
  }).listen(3000);
}
```

### Environment Variables সহ Workers

```javascript
if (cluster.isPrimary) {
  const numWorkers = 4;
  
  for (let i = 0; i < numWorkers; i++) {
    // প্রতিটি worker এর জন্য আলাদা env variables
    cluster.fork({
      WORKER_ID: i + 1,
      WORKER_TYPE: i % 2 === 0 ? 'API' : 'TASK'
    });
  }
} else {
  console.log(`Worker ${process.env.WORKER_ID}, Type: ${process.env.WORKER_TYPE}`);
  
  // Worker এর type অনুযায়ী কাজ
  if (process.env.WORKER_TYPE === 'API') {
    // HTTP server
  } else {
    // Background tasks
  }
}
```

---

## Load Balancing

Cluster module স্বয়ংক্রিয়ভাবে load balancing করে। দুটি algorithms ব্যবহৃত হয়:

### 1. Round-Robin (Default on non-Windows)

```javascript
import cluster from 'cluster';

if (cluster.isPrimary) {
  // Round-robin scheduling (default)
  cluster.schedulingPolicy = cluster.SCHED_RR;
  
  // বা explicitly set করুন
  // cluster.schedulingPolicy = cluster.SCHED_NONE;
  
  for (let i = 0; i < 4; i++) {
    cluster.fork();
  }
}
```

### 2. OS-Level Load Balancing (Windows default)

```javascript
// Windows এ OS handle করে
cluster.schedulingPolicy = cluster.SCHED_NONE;
```

### Load Test করা

```javascript
import cluster from 'cluster';
import http from 'http';
import os from 'os';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  let requestCounts = {};
  
  for (let i = 0; i < numCPUs; i++) {
    const worker = cluster.fork();
    requestCounts[worker.id] = 0;
    
    // Worker থেকে request count পাওয়া
    worker.on('message', (msg) => {
      if (msg.type === 'REQUEST') {
        requestCounts[worker.id]++;
      }
    });
  }
  
  // প্রতি 5 সেকেন্ডে stats দেখানো
  setInterval(() => {
    console.log('Request distribution:', requestCounts);
  }, 5000);
} else {
  http.createServer((req, res) => {
    // Master কে জানানো
    process.send({ type: 'REQUEST' });
    
    res.end(`Worker ${process.pid}\n`);
  }).listen(3000);
}
```

---

## Worker Events

### Master Process Events

```javascript
import cluster from 'cluster';

if (cluster.isPrimary) {
  const worker = cluster.fork();
  
  // Worker spawn হচ্ছে
  worker.on('online', () => {
    console.log('Worker is online');
  });
  
  // Worker listening শুরু করেছে
  worker.on('listening', (address) => {
    console.log(`Worker listening on ${address.address}:${address.port}`);
  });
  
  // Worker disconnect হয়েছে
  worker.on('disconnect', () => {
    console.log('Worker disconnected');
  });
  
  // Worker exit করেছে
  worker.on('exit', (code, signal) => {
    if (signal) {
      console.log(`Worker killed by signal ${signal}`);
    } else if (code !== 0) {
      console.log(`Worker exited with error code ${code}`);
    } else {
      console.log('Worker exited successfully');
    }
  });
  
  // Worker থেকে message
  worker.on('message', (msg) => {
    console.log('Received message from worker:', msg);
  });
  
  // Worker spawn error
  worker.on('error', (error) => {
    console.error('Worker error:', error);
  });
}
```

### Cluster-Level Events

```javascript
if (cluster.isPrimary) {
  // কোনো worker fork হলে
  cluster.on('fork', (worker) => {
    console.log(`Worker ${worker.id} forked`);
  });
  
  // সব workers থেকে শুনুন
  cluster.on('message', (worker, msg) => {
    console.log(`Message from worker ${worker.id}:`, msg);
  });
  
  // কোনো worker exit করলে
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.id} died`);
    
    // নতুন worker spawn করুন
    console.log('Starting a new worker...');
    cluster.fork();
  });
}
```

---

## Worker Communication

### Master থেকে Worker এ Message

```javascript
if (cluster.isPrimary) {
  const workers = [];
  
  for (let i = 0; i < 4; i++) {
    workers.push(cluster.fork());
  }
  
  // সব workers কে message পাঠানো
  workers.forEach(worker => {
    worker.send({ type: 'CONFIG', data: { maxConnections: 100 } });
  });
  
  // নির্দিষ্ট worker কে message
  workers[0].send({ type: 'SPECIAL_TASK', data: { priority: 'high' } });
} else {
  process.on('message', (msg) => {
    console.log('Received from master:', msg);
    
    if (msg.type === 'CONFIG') {
      // Configuration update করা
      console.log('Updating config:', msg.data);
    }
  });
}
```

### Worker থেকে Master এ Message

```javascript
if (cluster.isPrimary) {
  cluster.on('message', (worker, msg) => {
    if (msg.type === 'METRICS') {
      console.log(`Worker ${worker.id} metrics:`, msg.data);
    }
  });
  
  cluster.fork();
} else {
  // Periodic metrics পাঠানো
  setInterval(() => {
    process.send({
      type: 'METRICS',
      data: {
        memory: process.memoryUsage(),
        uptime: process.uptime()
      }
    });
  }, 10000);
}
```

### Practical Example: Shared Counter

```javascript
if (cluster.isPrimary) {
  let counter = 0;
  
  for (let i = 0; i < 4; i++) {
    cluster.fork();
  }
  
  cluster.on('message', (worker, msg) => {
    if (msg.type === 'INCREMENT') {
      counter++;
      
      // সব workers কে নতুন value পাঠানো
      for (const id in cluster.workers) {
        cluster.workers[id].send({
          type: 'COUNTER_UPDATE',
          value: counter
        });
      }
    }
  });
} else {
  let localCounter = 0;
  
  process.on('message', (msg) => {
    if (msg.type === 'COUNTER_UPDATE') {
      localCounter = msg.value;
      console.log(`Worker ${process.pid} counter: ${localCounter}`);
    }
  });
  
  // Example: HTTP server
  http.createServer((req, res) => {
    process.send({ type: 'INCREMENT' });
    res.end(`Counter: ${localCounter}\n`);
  }).listen(3000);
}
```

---

## Graceful Shutdown

### Zero-Downtime Restart

```javascript
import cluster from 'cluster';
import http from 'http';

if (cluster.isPrimary) {
  const workers = [];
  
  // Workers তৈরি করা
  for (let i = 0; i < 4; i++) {
    workers.push(cluster.fork());
  }
  
  // Graceful restart function
  function gracefulRestart() {
    const workersToRestart = [...workers];
    
    function restartNext() {
      const worker = workersToRestart.shift();
      
      if (!worker) {
        console.log('✅ All workers restarted');
        return;
      }
      
      console.log(`Restarting worker ${worker.id}...`);
      
      // নতুন worker spawn করা
      const newWorker = cluster.fork();
      
      newWorker.once('listening', () => {
        // নতুন worker ready হলে পুরাতন worker disconnect
        worker.disconnect();
        
        // পুরাতন worker exit করলে পরবর্তী
        worker.once('exit', () => {
          console.log(`Worker ${worker.id} gracefully restarted`);
          setTimeout(restartNext, 1000); // 1 second delay
        });
      });
    }
    
    restartNext();
  }
  
  // SIGUSR2 signal এ restart
  process.on('SIGUSR2', gracefulRestart);
  
  console.log('Send SIGUSR2 to gracefully restart: kill -USR2', process.pid);
} else {
  const server = http.createServer((req, res) => {
    res.end(`Worker ${process.pid}\n`);
  });
  
  server.listen(3000);
  
  // Graceful shutdown
  process.on('message', (msg) => {
    if (msg === 'shutdown') {
      server.close(() => {
        console.log(`Worker ${process.pid} shutting down`);
        process.exit(0);
      });
    }
  });
}
```

### Connection Draining

```javascript
if (cluster.isWorker) {
  const server = http.createServer((req, res) => {
    // Long request simulation
    setTimeout(() => {
      res.end('Done\n');
    }, 5000);
  });
  
  server.listen(3000);
  
  let isShuttingDown = false;
  
  function gracefulShutdown() {
    if (isShuttingDown) return;
    isShuttingDown = true;
    
    console.log(`Worker ${process.pid} shutting down...`);
    
    // নতুন connections বন্ধ করা
    server.close(() => {
      console.log('All connections closed');
      process.exit(0);
    });
    
    // Timeout (30 seconds)
    setTimeout(() => {
      console.error('Forcefully shutting down');
      process.exit(1);
    }, 30000);
  }
  
  process.on('SIGTERM', gracefulShutdown);
  process.on('SIGINT', gracefulShutdown);
  process.on('message', (msg) => {
    if (msg === 'shutdown') {
      gracefulShutdown();
    }
  });
}
```

---

## Worker Restart Strategies

### Automatic Worker Restart

```javascript
if (cluster.isPrimary) {
  const MAX_RESTARTS = 5;
  const RESTART_INTERVAL = 60000; // 1 minute
  const restartCounts = {};
  
  function createWorker() {
    const worker = cluster.fork();
    const workerId = worker.id;
    
    // Restart count initialize
    if (!restartCounts[workerId]) {
      restartCounts[workerId] = {
        count: 0,
        timestamp: Date.now()
      };
    }
    
    worker.on('exit', (code, signal) => {
      if (signal) {
        console.log(`Worker ${workerId} killed by signal ${signal}`);
      } else if (code !== 0) {
        console.log(`Worker ${workerId} exited with error code ${code}`);
      }
      
      // Restart logic
      const now = Date.now();
      const restartData = restartCounts[workerId];
      
      // Reset count যদি RESTART_INTERVAL পার হয়
      if (now - restartData.timestamp > RESTART_INTERVAL) {
        restartData.count = 0;
        restartData.timestamp = now;
      }
      
      restartData.count++;
      
      if (restartData.count <= MAX_RESTARTS) {
        console.log(`Restarting worker ${workerId} (attempt ${restartData.count})`);
        setTimeout(createWorker, 1000);
      } else {
        console.error(`Worker ${workerId} crashed too many times. Not restarting.`);
      }
    });
  }
  
  // Initial workers
  for (let i = 0; i < 4; i++) {
    createWorker();
  }
}
```

### Health Checks

```javascript
if (cluster.isPrimary) {
  const HEALTH_CHECK_INTERVAL = 10000; // 10 seconds
  const HEALTH_CHECK_TIMEOUT = 5000; // 5 seconds
  
  function healthCheck(worker) {
    return new Promise((resolve) => {
      const timeout = setTimeout(() => {
        resolve(false); // Unhealthy
      }, HEALTH_CHECK_TIMEOUT);
      
      worker.once('message', (msg) => {
        if (msg.type === 'HEALTH_CHECK_RESPONSE') {
          clearTimeout(timeout);
          resolve(true); // Healthy
        }
      });
      
      worker.send({ type: 'HEALTH_CHECK' });
    });
  }
  
  async function monitorWorkers() {
    for (const id in cluster.workers) {
      const worker = cluster.workers[id];
      const healthy = await healthCheck(worker);
      
      if (!healthy) {
        console.log(`Worker ${id} is unhealthy. Restarting...`);
        worker.kill();
      }
    }
  }
  
  setInterval(monitorWorkers, HEALTH_CHECK_INTERVAL);
  
  for (let i = 0; i < 4; i++) {
    cluster.fork();
  }
} else {
  process.on('message', (msg) => {
    if (msg.type === 'HEALTH_CHECK') {
      // Health check করা
      const healthy = true; // আপনার logic
      process.send({
        type: 'HEALTH_CHECK_RESPONSE',
        healthy
      });
    }
  });
  
  http.createServer((req, res) => {
    res.end('OK\n');
  }).listen(3000);
}
```

---

## Cluster বনাম Child Processes

### পার্থক্য

| Feature | Cluster | Child Processes |
|---------|---------|-----------------|
| Purpose | Load balancing | Run external commands |
| Process type | Node.js only | Any executable |
| Port sharing | ✅ হ্যাঁ | ❌ না |
| IPC | ✅ হ্যাঁ | ✅ হ্যাঁ |
| Load balancing | ✅ Built-in | ❌ Manual |
| Use case | Web servers | Scripts, utilities |

### কখন কোনটি ব্যবহার করবেন

```javascript
// ✅ Cluster - Web servers, APIs
if (cluster.isPrimary) {
  for (let i = 0; i < 4; i++) {
    cluster.fork();
  }
} else {
  http.createServer(...).listen(3000);
}

// ✅ Child Process - বাহ্যিক commands, different languages
import { spawn } from 'child_process';
const python = spawn('python3', ['script.py']);
```

---

## PM2 Process Manager

PM2 হল production-ready process manager যা clustering সহজ করে।

### PM2 Installation

```bash
npm install -g pm2
```

### PM2 দিয়ে Cluster Mode

```bash
# Cluster mode এ চালানো (সব CPU cores)
pm2 start app.js -i max

# নির্দিষ্ট সংখ্যক instances
pm2 start app.js -i 4

# Application list দেখা
pm2 list

# Monitoring
pm2 monit

# Logs
pm2 logs

# Restart
pm2 restart app

# Graceful reload (zero-downtime)
pm2 reload app

# Stop
pm2 stop app

# Delete
pm2 delete app
```

### PM2 Ecosystem File

```javascript
// ecosystem.config.js
export default {
  apps: [{
    name: 'api-server',
    script: './server.js',
    instances: 'max', // বা নির্দিষ্ট সংখ্যা
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'development'
    },
    env_production: {
      NODE_ENV: 'production'
    },
    max_memory_restart: '1G',
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm Z',
    min_uptime: '10s',
    max_restarts: 10,
    autorestart: true,
    watch: false
  }]
};
```

```bash
# Ecosystem file দিয়ে চালানো
pm2 start ecosystem.config.js

# Production mode
pm2 start ecosystem.config.js --env production
```

---

## Best Practices

### ✅ Worker Count সঠিকভাবে সেট করুন

```javascript
import os from 'os';

const numCPUs = os.cpus().length;

// CPU-bound tasks এর জন্য
const workers = numCPUs;

// I/O-bound tasks এর জন্য
const workersIO = numCPUs * 2;

// Memory constraints consider করুন
const maxWorkers = Math.min(numCPUs, 8);
```

### ✅ Stateless Workers রাখুন

```javascript
// ❌ Worker-specific state (সমস্যা হবে)
let requestCount = 0;

http.createServer((req, res) => {
  requestCount++; // প্রতিটি worker আলাদা count রাখবে
  res.end(`Count: ${requestCount}`);
});

// ✅ Shared storage ব্যবহার করুন (Redis, Database)
import redis from 'redis';
const client = redis.createClient();

http.createServer(async (req, res) => {
  await client.incr('request_count');
  const count = await client.get('request_count');
  res.end(`Count: ${count}`);
});
```

### ✅ Graceful Shutdown সবসময় implement করুন

```javascript
function gracefulShutdown() {
  server.close(() => {
    process.exit(0);
  });
  
  setTimeout(() => {
    process.exit(1);
  }, 30000);
}

process.on('SIGTERM', gracefulShutdown);
process.on('SIGINT', gracefulShutdown);
```

---

## সাধারণ ভুল এবং সমাধান

### ❌ ভুল: Workers এ Shared State

```javascript
// এটি করবেন না - প্রতিটি worker আলাদা memory space
let counter = 0;

if (cluster.isWorker) {
  http.createServer((req, res) => {
    counter++; // প্রতিটি worker নিজের counter রাখবে
    res.end(`${counter}`);
  }).listen(3000);
}
```

### ✅ সঠিক: External Storage ব্যবহার

```javascript
import redis from 'redis';
const client = redis.createClient();

if (cluster.isWorker) {
  http.createServer(async (req, res) => {
    const count = await client.incr('counter');
    res.end(`${count}`);
  }).listen(3000);
}
```

### ❌ ভুল: Crashed Workers Restart না করা

```javascript
// এটি করবেন না
if (cluster.isPrimary) {
  cluster.fork();
  // Worker crash হলে কোনো restart logic নেই
}
```

### ✅ সঠিক: Auto Restart

```javascript
if (cluster.isPrimary) {
  cluster.fork();
  
  cluster.on('exit', (worker) => {
    console.log(`Worker ${worker.id} died, starting new one`);
    cluster.fork();
  });
}
```

---

## সারাংশ

Cluster module দিয়ে আপনি Node.js applications সব CPU cores এ চালাতে পারেন। এই lesson এ আমরা শিখলাম:

- ✅ Master-worker architecture
- ✅ Workers তৈরি এবং management
- ✅ Load balancing strategies
- ✅ Worker communication (IPC)
- ✅ Graceful shutdown এবং restart
- ✅ PM2 process manager
- ✅ Production best practices

পরবর্তী lesson এ আমরা Worker Threads শিখব! 🚀

---

**পরবর্তী**: [Worker Threads](./28-worker-threads.md)
