# Performance Profiling
> Application performance analysis

## সূচিপত্র
- [Performance Metrics](#performance-metrics)
- [Node.js Built-in Profiler](#nodejs-profiler)
- [Chrome DevTools Profiler](#chrome-devtools)
- [Clinic.js](#clinicjs)
- [Performance Hooks](#performance-hooks)

---

## Performance Metrics

```javascript
import { performance } from 'node:perf_hooks';

// Measure execution time
const start = performance.now();
// ... operation
const end = performance.now();
console.log(`Execution time: ${end - start}ms`);

// Mark and measure
performance.mark('start');
// ... operation
performance.mark('end');
performance.measure('operation', 'start', 'end');

const measure = performance.getEntriesByName('operation')[0];
console.log(`Duration: ${measure.duration}ms`);
```

---

## Node.js Profiler

```bash
# CPU profiling
node --prof app.js

# Process log file
node --prof-process isolate-*.log > processed.txt

# V8 profiler
node --inspect --prof app.js
```

---

## Chrome DevTools

```bash
node --inspect app.js
# Open chrome://inspect
```

**Features:**
- CPU Profiler
- Memory Profiler (Heap snapshot)
- Performance Timeline
- Network monitoring

---

## Clinic.js

```bash
npm install -g clinic

# Doctor (general diagnostics)
clinic doctor -- node app.js

# Flame (CPU profiling)
clinic flame -- node app.js

# Bubbleprof (async operations)
clinic bubbleprof -- node app.js

# Heap profiler
clinic heapprofiler -- node app.js
```

---

## Performance Hooks

```javascript
import { PerformanceObserver, performance } from 'node:perf_hooks';

// Observer
const obs = new PerformanceObserver((items) => {
  items.getEntries().forEach((entry) => {
    console.log(`${entry.name}: ${entry.duration}ms`);
  });
});
obs.observe({ entryTypes: ['measure'] });

// Measure HTTP requests
app.use((req, res, next) => {
  const start = performance.now();
  
  res.on('finish', () => {
    const duration = performance.now() - start;
    console.log(`${req.method} ${req.url}: ${duration}ms`);
  });
  
  next();
});
```

---

## Memory Profiling

```javascript
// Heap usage
const used = process.memoryUsage();
console.log({
  rss: `${Math.round(used.rss / 1024 / 1024)}MB`,
  heapTotal: `${Math.round(used.heapTotal / 1024 / 1024)}MB`,
  heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)}MB`,
  external: `${Math.round(used.external / 1024 / 1024)}MB`
});

// Force garbage collection
node --expose-gc app.js
global.gc(); // manually trigger GC
```

---

**পরবর্তী**: [Monitoring and Logging](./44-monitoring-logging.md)
