# Node.js Debugging
> Debugging tools এবং techniques

## সূচিপত্র
- [Console Debugging](#console-debugging)
- [Built-in Debugger](#built-in-debugger)
- [VS Code Debugger](#vs-code-debugger)
- [Chrome DevTools](#chrome-devtools)
- [Debug Module](#debug-module)

---

## Console Debugging

```javascript
// Basic logging
console.log('Value:', value);
console.error('Error:', error);
console.warn('Warning:', warning);

// Object inspection
console.dir(object, { depth: null });

// Table format
console.table([
  { name: 'John', age: 30 },
  { name: 'Jane', age: 25 }
]);

// Timing
console.time('operation');
// ... operation
console.timeEnd('operation'); // operation: 123.45ms

// Stack trace
console.trace('Trace point');

// Assertions
console.assert(condition, 'Error message');
```

---

## Built-in Debugger

```bash
node inspect app.js

# Commands:
# cont, c - Continue
# next, n - Next line
# step, s - Step in
# out, o - Step out
# repl - Enter REPL mode
```

```javascript
// Breakpoint
debugger;

function calculate(a, b) {
  debugger; // execution থামবে এখানে
  return a + b;
}
```

---

## VS Code Debugger

### launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug App",
      "program": "${workspaceFolder}/app.js",
      "skipFiles": ["<node_internals>/**"]
    },
    {
      "type": "node",
      "request": "attach",
      "name": "Attach",
      "port": 9229
    }
  ]
}
```

### Breakpoints
- Click line number to set breakpoint
- F5 - Start debugging
- F10 - Step over
- F11 - Step into
- Shift+F11 - Step out

---

## Chrome DevTools

```bash
node --inspect app.js
# Debugger listening on ws://127.0.0.1:9229/...

node --inspect-brk app.js
# Break at first line
```

Chrome-এ যান: `chrome://inspect`

---

## Debug Module

```bash
npm install debug
```

```javascript
import debug from 'debug';

const log = debug('app:server');
const error = debug('app:error');

log('Server started on port %d', 3000);
error('Database connection failed');

// Enable debug output
// DEBUG=app:* node app.js
// DEBUG=app:server node app.js
```

---

## সাধারণ ভুল ❌

```javascript
// ❌ Production-এ console.log রেখে দেওয়া
console.log('Debug info');

// ✅ Debug module ব্যবহার করুন
const debug = debug('app');
debug('Debug info');

// ❌ Error catch না করা
doSomething();

// ✅ Try-catch ব্যবহার করুন
try {
  doSomething();
} catch (error) {
  console.error('Error:', error);
}
```

---

**পরবর্তী**: [Error Handling](./42-error-handling.md)
