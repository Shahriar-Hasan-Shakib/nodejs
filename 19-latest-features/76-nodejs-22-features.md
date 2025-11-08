# Node.js 22 Features
> Latest features in Node.js 22 LTS

## সূচিপত্র
- [ECMAScript Modules Improvements](#esm-improvements)
- [Test Runner Enhancements](#test-runner)
- [Permission Model](#permission-model)
- [V8 12.4](#v8-update)
- [New APIs](#new-apis)

---

## ESM Improvements

### require() এ ESM সাপোর্ট

```javascript
// Node.js 22-এ CommonJS থেকে ESM import করা যায়
const { default: express } = require('express');
```

### Import Attributes

```javascript
// JSON import with assertions
import data from './data.json' with { type: 'json' };

// CSS modules
import styles from './styles.css' with { type: 'css' };
```

---

## Test Runner

### Improved Coverage

```bash
node --test --experimental-test-coverage
```

### Test Mocking

```javascript
import { test, mock } from 'node:test';

test('mocking example', () => {
  const fn = mock.fn();
  fn('test');
  
  assert.strictEqual(fn.mock.calls.length, 1);
  assert.strictEqual(fn.mock.calls[0].arguments[0], 'test');
});
```

### Test Snapshot

```javascript
import { test } from 'node:test';
import assert from 'node:assert';

test('snapshot test', (t) => {
  const result = { name: 'John', age: 30 };
  t.assert.snapshot(result);
});
```

---

## Permission Model

```bash
# Restrict file system access
node --experimental-permission --allow-fs-read=/app/data index.js

# Restrict network access
node --experimental-permission --allow-net=api.example.com index.js
```

```javascript
// Check permissions at runtime
if (process.permission.has('fs.read', '/path/to/file')) {
  // Read file
}
```

---

## V8 Update

Node.js 22 uses V8 12.4 with:
- Array grouping
- Improved RegExp performance
- Better WebAssembly support

```javascript
// Array grouping
const items = [
  { type: 'fruit', name: 'apple' },
  { type: 'vegetable', name: 'carrot' },
  { type: 'fruit', name: 'banana' }
];

const grouped = Object.groupBy(items, item => item.type);
// {
//   fruit: [{ type: 'fruit', name: 'apple' }, ...],
//   vegetable: [...]
// }
```

---

## New APIs

### WebSocket Client

```javascript
import { WebSocket } from 'node:ws';

const ws = new WebSocket('wss://example.com');

ws.on('open', () => {
  ws.send('Hello!');
});

ws.on('message', (data) => {
  console.log('Received:', data);
});
```

### Async Context Tracking

```javascript
import { AsyncLocalStorage } from 'async_hooks';

const storage = new AsyncLocalStorage();

function logWithContext(message) {
  const requestId = storage.getStore();
  console.log(`[${requestId}] ${message}`);
}

app.use((req, res, next) => {
  storage.run(req.id, () => next());
});
```

---

**পরবর্তী**: [Node.js 23 Features](./77-nodejs-23-features.md)
