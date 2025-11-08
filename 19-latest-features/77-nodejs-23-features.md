# Node.js 23 Features
> Cutting-edge features in Node.js 23

## সূচিপত্র
- [Module Enhancements](#module-enhancements)
- [Performance Improvements](#performance)
- [New Built-in Modules](#new-modules)
- [Developer Experience](#dx-improvements)

---

## Module Enhancements

### Type Stripping (Experimental)

```bash
# Run TypeScript directly
node --experimental-strip-types app.ts
```

```typescript
// No compilation needed!
interface User {
  name: string;
  age: number;
}

function greet(user: User): string {
  return `Hello, ${user.name}!`;
}
```

### Module Synchronous Load

```javascript
// Synchronous ESM loading (experimental)
const module = require('esm-module'); // Works in Node.js 23
```

---

## Performance

### V8 12.8 Improvements

- 15% faster JSON parsing
- Improved garbage collection
- Better JIT compilation
- Reduced memory usage

### Native Fetch Improvements

```javascript
// Fetch with better performance
const response = await fetch('https://api.example.com', {
  priority: 'high', // Request prioritization
  keepalive: true   // Connection reuse
});
```

---

## New Modules

### Built-in SQLite

```javascript
import { Database } from 'node:sqlite';

const db = new Database(':memory:');

db.exec(`
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
  )
`);

const stmt = db.prepare('INSERT INTO users (name) VALUES (?)');
stmt.run('John');

const users = db.prepare('SELECT * FROM users').all();
console.log(users);
```

### Glob Support

```javascript
import { glob } from 'node:fs';

// Find all JavaScript files
const files = await glob('**/*.js', { cwd: './src' });
console.log(files);
```

---

## DX Improvements

### Better Error Messages

```javascript
// More descriptive stack traces
// Syntax error suggestions
// Better async stack traces
```

### Watch Mode Enhancements

```bash
# Improved watch mode
node --watch --watch-preserve-output app.js
```

### Built-in TypeScript Type Checking

```bash
# Type check without compilation
node --experimental-check-types app.ts
```

---

## Stability Updates

- Test runner: **Stable** ✅
- Permission model: **Stable** ✅
- WebSocket client: **Stable** ✅
- Import attributes: **Stable** ✅

---

**পরবর্তী**: [Migration Guide](./78-migration-guide.md)
