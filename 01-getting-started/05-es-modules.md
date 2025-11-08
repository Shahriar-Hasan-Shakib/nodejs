# ৫. ES Modules (ESM)

ES Modules হল JavaScript এর modern এবং standard module system। Node.js এ এখন full support আছে।

---

## বিষয়সূচি
- [ES Modules কী এবং কেন](#es-modules-কী-এবং-কেন)
- [import এবং export সিনট্যাক্স](#import-এবং-export-সিনট্যাক্স)
- [Named vs Default Exports](#named-vs-default-exports)
- [Dynamic import()](#dynamic-import)
- [package.json "type" ফিল্ড](#packagejson-type-ফিল্ড)
- [.mjs এবং .cjs এক্সটেনশন](#mjs-এবং-cjs-এক্সটেনশন)
- [ESM vs CommonJS](#esm-vs-commonjs)
- [require(esm) - Node.js 22+](#requireesm---nodejs-22)
- [Interoperability](#interoperability)
- [Migration Guide](#migration-guide)

---

## ES Modules কী এবং কেন

### ES Modules (ESM) কী?

**ES Modules** হল ECMAScript এর official module system যা `import` এবং `export` statements ব্যবহার করে।

### কেন ES Modules?

✅ **Standard**: JavaScript এর official standard  
✅ **Browser Compatible**: Browser এ directly কাজ করে  
✅ **Static Analysis**: Build tools optimize করতে পারে  
✅ **Named Imports**: Specific exports import করা যায়  
✅ **Top-level await**: Async operations সহজ  
✅ **Tree Shaking**: Unused code remove করা যায়  
✅ **Future-proof**: JavaScript এর future  

### CommonJS vs ES Modules:

| Feature | CommonJS | ES Modules |
|---------|----------|------------|
| Syntax | `require()`, `module.exports` | `import`, `export` |
| Loading | Synchronous | Asynchronous |
| Browser | ❌ No | ✅ Yes |
| Top-level await | ❌ No | ✅ Yes |
| Dynamic imports | Via `require()` | Via `import()` |
| File extension | `.js` (default) | `.js` (with package.json) or `.mjs` |
| Node.js support | Since beginning | Since v12, stable v14+ |

---

## import এবং export সিনট্যাক্স

### Basic Export এবং Import:

**math.js (Export):**
```javascript
// math.js - ES Module

// Named exports
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  if (b === 0) {
    throw new Error('Cannot divide by zero');
  }
  return a / b;
}
```

**app.js (Import):**
```javascript
// app.js

// Named imports
import { PI, E, add, subtract } from './math.js';

console.log('PI:', PI);
console.log('E:', E);
console.log('10 + 5 =', add(10, 5));
console.log('10 - 5 =', subtract(10, 5));
```

### Import সব কিছু একসাথে:

```javascript
// app.js

// Import all as namespace
import * as math from './math.js';

console.log('PI:', math.PI);
console.log('E:', math.E);
console.log('10 + 5 =', math.add(10, 5));
console.log('10 * 5 =', math.multiply(10, 5));
```

### Rename করে Import:

```javascript
// app.js

// Import with alias
import { 
  add as sum, 
  subtract as minus,
  multiply as times 
} from './math.js';

console.log('10 + 5 =', sum(10, 5));
console.log('10 - 5 =', minus(10, 5));
console.log('10 * 5 =', times(10, 5));
```

---

## Named vs Default Exports

### Named Exports

একাধিক values export করা।

**utils.js:**
```javascript
// utils.js - Named exports

// Export করার সময়
export function greet(name) {
  return `Hello, ${name}!`;
}

export function farewell(name) {
  return `Goodbye, ${name}!`;
}

export const version = '1.0.0';

// অথবা একসাথে export
function capitalize(str) {
  return str.charAt(0).toUpperCase() + str.slice(1);
}

function lowercase(str) {
  return str.toLowerCase();
}

export { capitalize, lowercase };
```

**Import:**
```javascript
// Named imports - curly braces দরকার
import { greet, farewell, version } from './utils.js';

console.log(greet('Alice'));
console.log(version);
```

### Default Export

একটি main value export করা।

**calculator.js:**
```javascript
// calculator.js - Default export

// Default export - একটি class
export default class Calculator {
  add(a, b) {
    return a + b;
  }
  
  subtract(a, b) {
    return a - b;
  }
  
  multiply(a, b) {
    return a * b;
  }
  
  divide(a, b) {
    if (b === 0) {
      throw new Error('Cannot divide by zero');
    }
    return a / b;
  }
}

// অথবা default export - একটি function
// export default function calculate(operation, a, b) {
//   // ...
// }

// অথবা default export - একটি object
// export default {
//   add: (a, b) => a + b,
//   subtract: (a, b) => a - b
// };
```

**Import:**
```javascript
// Default import - curly braces নেই, যেকোনো নাম দিতে পারেন
import Calculator from './calculator.js';

const calc = new Calculator();
console.log('10 + 5 =', calc.add(10, 5));
```

### Named + Default একসাথে:

**user.js:**
```javascript
// user.js - Named এবং Default উভয়

// Default export
export default class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
  
  getInfo() {
    return `${this.name} (${this.email})`;
  }
}

// Named exports
export const USER_ROLES = {
  ADMIN: 'admin',
  USER: 'user',
  GUEST: 'guest'
};

export function validateEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

**Import:**
```javascript
// Import default এবং named একসাথে
import User, { USER_ROLES, validateEmail } from './user.js';

const user = new User('Alice', 'alice@example.com');
console.log(user.getInfo());
console.log('Roles:', USER_ROLES);
console.log('Valid email?', validateEmail('test@test.com'));
```

---

## Dynamic import()

**Dynamic import** runtime এ module load করার জন্য ব্যবহৃত হয়।

### Basic Dynamic Import:

```javascript
// app.js

// Static import - file এর শুরুতেই load হয়
import { add } from './math.js';

// Dynamic import - যখন দরকার তখন load হয়
async function loadMath() {
  const math = await import('./math.js');
  console.log('10 + 5 =', math.add(10, 5));
}

loadMath();
```

### Conditional Import:

```javascript
// app.js

const environment = process.env.NODE_ENV || 'development';

// Environment অনুযায়ী config load করুন
async function loadConfig() {
  if (environment === 'production') {
    const config = await import('./config/production.js');
    return config.default;
  } else {
    const config = await import('./config/development.js');
    return config.default;
  }
}

const config = await loadConfig();
console.log('Config:', config);
```

### Lazy Loading:

```javascript
// app.js

// Heavy module শুধু দরকার হলে load করুন
async function processImage(imagePath) {
  console.log('Loading image processor...');
  
  // sharp module অনেক বড়, তাই lazy load
  const sharp = await import('sharp');
  
  const image = sharp.default(imagePath);
  await image.resize(300, 300).toFile('output.jpg');
  
  console.log('Image processed!');
}

// User যখন image process করতে চাইবে তখন load হবে
if (needsImageProcessing) {
  await processImage('input.jpg');
}
```

### Error Handling:

```javascript
// app.js

async function loadModule(moduleName) {
  try {
    const module = await import(`./${moduleName}.js`);
    console.log('Module loaded:', moduleName);
    return module;
  } catch (error) {
    console.error(`Failed to load module ${moduleName}:`, error.message);
    return null;
  }
}

const utils = await loadModule('utils');
if (utils) {
  utils.doSomething();
}
```

### Dynamic Import Use Cases:

✅ **Code Splitting**: বড় modules ভাগ করা  
✅ **Conditional Loading**: নির্দিষ্ট শর্তে load করা  
✅ **Lazy Loading**: দরকার হলে load করা  
✅ **Performance**: Initial load time কমানো  

---

## package.json "type" ফিল্ড

Node.js কে বলার জন্য যে `.js` files ES Modules:

### package.json Configure করুন:

**package.json:**
```json
{
  "name": "my-esm-project",
  "version": "1.0.0",
  "type": "module",
  "description": "ES Modules project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  }
}
```

### "type" ফিল্ড:

- **`"type": "module"`**: সব `.js` files ES Modules হিসেবে treated হবে
- **`"type": "commonjs"`** (default): সব `.js` files CommonJS হিসেবে treated হবে
- ফিল্ড না থাকলে: Default CommonJS

### Example:

**Without `"type": "module"`:**
```javascript
// app.js

// ❌ Error: Cannot use import statement outside a module
import { add } from './math.js';
```

**With `"type": "module"`:**
```javascript
// app.js

// ✅ Works!
import { add } from './math.js';
console.log(add(10, 5));
```

---

## .mjs এবং .cjs এক্সটেনশন

File extension দিয়ে module type specify করা যায়।

### .mjs (ES Module)

**Always** ES Module হিসেবে treated হবে, `package.json` এর `type` field নির্ভর না করে।

```javascript
// math.mjs - Always ES Module

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

```javascript
// app.mjs

import { add, subtract } from './math.mjs';

console.log('10 + 5 =', add(10, 5));
```

**চালান:**
```bash
node app.mjs
```

### .cjs (CommonJS)

**Always** CommonJS হিসেবে treated হবে।

```javascript
// math.cjs - Always CommonJS

function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };
```

```javascript
// app.cjs

const { add, subtract } = require('./math.cjs');

console.log('10 + 5 =', add(10, 5));
```

**চালান:**
```bash
node app.cjs
```

### File Extension Priority:

```
.mjs  → Always ES Module
.cjs  → Always CommonJS
.js   → Depends on package.json "type" field
```

### কখন কোন Extension ব্যবহার করবেন:

✅ **`.js` + `"type": "module"`**: Recommended for new projects  
✅ **`.mjs`**: যখন mixed project (ES + CommonJS)  
✅ **`.cjs`**: যখন CommonJS file ES Module project এ  

---

## ESM vs CommonJS

### Syntax Comparison:

#### Exporting:

```javascript
// CommonJS
module.exports = { func1, func2 };
exports.func1 = func1;

// ES Modules
export { func1, func2 };
export const func1 = () => {};
export default func1;
```

#### Importing:

```javascript
// CommonJS
const module = require('./module');
const { func1 } = require('./module');

// ES Modules
import module from './module.js';
import { func1 } from './module.js';
import * as module from './module.js';
```

### Key Differences:

| Feature | CommonJS | ES Modules |
|---------|----------|------------|
| **Syntax** | `require()`, `module.exports` | `import`, `export` |
| **Loading** | Synchronous, runtime | Asynchronous, compile-time |
| **File extension** | `.js` (default) | `.js` (with package.json) or `.mjs` |
| **`__dirname`** | ✅ Available | ❌ Not available (need workaround) |
| **`__filename`** | ✅ Available | ❌ Not available (need workaround) |
| **`require()`** | ✅ Available | ❌ Not available (Node 22+: available) |
| **Top-level await** | ❌ No | ✅ Yes |
| **Tree shaking** | ❌ Harder | ✅ Easier |
| **Dynamic imports** | `require()` anywhere | `import()` (async) |
| **Circular deps** | Partial support | Better handling |
| **Browser support** | ❌ No (needs bundler) | ✅ Yes (native) |

### __dirname এবং __filename Workaround (ESM):

```javascript
// utils.js (ES Module)
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

// Get __filename equivalent
const __filename = fileURLToPath(import.meta.url);

// Get __dirname equivalent
const __dirname = dirname(__filename);

console.log('Current file:', __filename);
console.log('Current directory:', __dirname);

// Use them
const configPath = join(__dirname, 'config', 'app.json');
console.log('Config path:', configPath);
```

### Top-Level Await (ESM Only):

```javascript
// CommonJS - ❌ Top-level await not allowed
const data = await fetch('https://api.example.com/data');
// SyntaxError!

// ES Modules - ✅ Top-level await allowed
const response = await fetch('https://api.example.com/data');
const data = await response.json();
console.log(data);
```

---

## require(esm) - Node.js 22+

**Node.js 22** থেকে `require()` দিয়ে ES Modules load করা যায় (experimental)।  
**Node.js 23** থেকে stable!

### Synchronous require() for ESM:

**math.js (ES Module):**
```javascript
// math.js - ES Module
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

**app.cjs (CommonJS):**
```javascript
// app.cjs - CommonJS file

// Node.js 22+ এ এটি কাজ করে!
const math = require('./math.js');

console.log('10 + 5 =', math.add(10, 5));
console.log('10 - 5 =', math.subtract(10, 5));
```

### Enable করুন (Node.js 22):

```bash
# Node.js 22 এ experimental flag দরকার
node --experimental-require-module app.cjs

# Node.js 23+ এ automatic (stable)
node app.cjs
```

### Limitations:

❌ Top-level await থাকলে load করা যাবে না  
❌ ESM dependencies থাকলে কিছু ক্ষেত্রে issue হতে পারে  
✅ Simple ES Modules load করা যায়  

---

## Interoperability

CommonJS এবং ES Modules একসাথে ব্যবহার করা।

### ESM থেকে CommonJS Import:

```javascript
// math.cjs - CommonJS
module.exports = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// app.js - ES Module (with "type": "module")
import math from './math.cjs';

console.log('10 + 5 =', math.add(10, 5));
// ✅ Works! Default import হিসেবে পাওয়া যায়
```

### CommonJS থেকে ESM Import:

```javascript
// math.js - ES Module
export function add(a, b) {
  return a + b;
}

// app.cjs - CommonJS
// ❌ Cannot use require() for ESM (Node.js < 22)
// const math = require('./math.js'); // Error!

// ✅ Use dynamic import (async)
(async () => {
  const math = await import('./math.js');
  console.log('10 + 5 =', math.add(10, 5));
})();
```

### Best Practices:

✅ **New projects**: Use ES Modules (`"type": "module"`)  
✅ **Legacy projects**: Keep CommonJS বা gradually migrate  
✅ **Libraries**: Support both (dual package)  
✅ **Mixed projects**: Use `.mjs` এবং `.cjs` extensions  

---

## Migration Guide

CommonJS থেকে ES Modules এ migrate করার steps।

### Step 1: Update package.json

```json
{
  "type": "module"
}
```

### Step 2: Update Imports/Exports

**Before (CommonJS):**
```javascript
const fs = require('fs');
const path = require('path');
const myModule = require('./myModule');

module.exports = { func1, func2 };
```

**After (ES Modules):**
```javascript
import fs from 'fs';
import path from 'path';
import myModule from './myModule.js'; // .js extension দরকার!

export { func1, func2 };
```

### Step 3: Add File Extensions

ES Modules এ file extensions **mandatory**:

```javascript
// ❌ Wrong
import utils from './utils';

// ✅ Correct
import utils from './utils.js';
```

### Step 4: Fix __dirname এবং __filename

**Before (CommonJS):**
```javascript
const configPath = path.join(__dirname, 'config.json');
```

**After (ES Modules):**
```javascript
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

const configPath = join(__dirname, 'config.json');
```

### Step 5: Handle Dynamic Requires

**Before (CommonJS):**
```javascript
const moduleName = getModuleName();
const module = require(moduleName);
```

**After (ES Modules):**
```javascript
const moduleName = getModuleName();
const module = await import(moduleName);
```

### Step 6: Update Scripts

**package.json:**
```json
{
  "scripts": {
    "start": "node --experimental-specifier-resolution=node index.js"
  }
}
```

### Migration Checklist:

- [ ] Add `"type": "module"` to package.json
- [ ] Replace `require()` with `import`
- [ ] Replace `module.exports` with `export`
- [ ] Add `.js` extensions to imports
- [ ] Fix `__dirname` and `__filename`
- [ ] Update dynamic imports
- [ ] Test thoroughly
- [ ] Update documentation

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Missing File Extension

```javascript
// ❌ Wrong
import utils from './utils';
```

**✅ Fix:**
```javascript
// ✅ Correct
import utils from './utils.js';
```

### ❌ Mistake 2: Using require() in ESM

```javascript
// ❌ Wrong (in ES Module)
const fs = require('fs');
```

**✅ Fix:**
```javascript
// ✅ Correct
import fs from 'fs';
```

### ❌ Mistake 3: Top-level await in CommonJS

```javascript
// ❌ Wrong (in CommonJS)
const data = await fetchData();
```

**✅ Fix:**
```javascript
// ✅ Correct (wrap in async function)
(async () => {
  const data = await fetchData();
})();

// অথবা migrate to ES Modules
```

### ❌ Mistake 4: Using __dirname in ESM

```javascript
// ❌ Wrong (in ES Module)
const path = __dirname + '/file.txt';
```

**✅ Fix:**
```javascript
// ✅ Correct
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __dirname = dirname(fileURLToPath(import.meta.url));
const path = __dirname + '/file.txt';
```

---

## Recommended Folder Structure

```
my-esm-project/
├── src/
│   ├── utils/
│   │   ├── helpers.js
│   │   └── validators.js
│   ├── modules/
│   │   ├── user.js
│   │   └── product.js
│   ├── config/
│   │   ├── development.js
│   │   └── production.js
│   └── index.js
├── package.json         # "type": "module"
├── .gitignore
└── README.md
```

---

## References

### Official Documentation:
- [Node.js ES Modules](https://nodejs.org/api/esm.html)
- [MDN import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
- [MDN export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

### Articles:
- [Node.js ES Modules Guide](https://nodejs.org/docs/latest/api/esm.html)
- [Pure ESM Package](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c)

---

## পরবর্তী পাঠ

এখন আমরা NPM (Node Package Manager) শিখব।

**Next**: [৬. NPM ফান্ডামেন্টাল](../02-npm-package-management/06-npm-fundamentals.md)
