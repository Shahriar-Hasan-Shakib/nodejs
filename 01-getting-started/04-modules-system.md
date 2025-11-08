# ৪. Node.js Modules সিস্টেম (CommonJS)

Node.js এ modules হল code কে reusable এবং organized রাখার প্রধান উপায়। এই পাঠে আমরা CommonJS module system শিখব।

---

## বিষয়সূচি
- [Modules কী এবং কেন](#modules-কী-এবং-কেন)
- [CommonJS Module System](#commonjs-module-system)
- [require() Function](#require-function)
- [module.exports এবং exports](#moduleexports-এবং-exports)
- [Custom Modules তৈরি](#custom-modules-তৈরি)
- [Module Caching](#module-caching)
- [Module Wrapper Function](#module-wrapper-function)
- [Circular Dependencies](#circular-dependencies)
- [Core vs External Modules](#core-vs-external-modules)

---

## Modules কী এবং কেন

### Module কী?

**Module** হল একটি isolated এবং reusable code file। প্রতিটি file একটি আলাদা module।

### কেন Modules ব্যবহার করবেন?

✅ **Code Organization**: বড় application কে ছোট ছোট অংশে ভাগ করা  
✅ **Reusability**: একবার লিখুন, যেকোনো জায়গায় ব্যবহার করুন  
✅ **Maintainability**: সহজে update এবং debug করা যায়  
✅ **Encapsulation**: Private data এবং functions রাখা যায়  
✅ **Dependency Management**: সহজে dependencies manage করা  

### উদাহরণ:

**Without modules (Bad):**
```javascript
// app.js - সব কিছু এক file এ

const PI = 3.14159;

function calculateArea(radius) {
  return PI * radius * radius;
}

function calculateCircumference(radius) {
  return 2 * PI * radius;
}

function greet(name) {
  return `Hello, ${name}!`;
}

function formatDate(date) {
  return date.toLocaleDateString();
}

// More functions...
// File becomes huge and unmanageable!
```

**With modules (Good):**
```javascript
// math.js
const PI = 3.14159;

function calculateArea(radius) {
  return PI * radius * radius;
}

function calculateCircumference(radius) {
  return 2 * PI * radius;
}

module.exports = { calculateArea, calculateCircumference };

// utils.js
function greet(name) {
  return `Hello, ${name}!`;
}

function formatDate(date) {
  return date.toLocaleDateString();
}

module.exports = { greet, formatDate };

// app.js
const math = require('./math');
const utils = require('./utils');

console.log(math.calculateArea(5));
console.log(utils.greet('Alice'));
```

---

## CommonJS Module System

CommonJS হল Node.js এর original module system।

### মূল বৈশিষ্ট্য:

- **Synchronous loading**: Modules synchronously load হয়
- **require()**: Modules import করার জন্য
- **module.exports**: Modules export করার জন্য
- **File-based**: প্রতিটি file একটি module
- **.js extension optional**: `require('./file')` এবং `require('./file.js')` same

### Basic Syntax:

```javascript
// Exporting (module.js)
module.exports = someValue;

// Importing (app.js)
const someValue = require('./module');
```

---

## require() Function

`require()` function modules load করার জন্য ব্যবহৃত হয়।

### Syntax:

```javascript
const moduleName = require('module-identifier');
```

### Types of require():

#### 1. **Core Modules** (Built-in)

```javascript
// Node.js built-in modules
const fs = require('fs');
const http = require('http');
const path = require('path');
const os = require('os');

// Use করুন
console.log('Platform:', os.platform());
```

#### 2. **Local Modules** (Your files)

```javascript
// Relative path দিয়ে
const myModule = require('./myModule');      // Same directory
const utils = require('./utils/helpers');     // Subdirectory
const config = require('../config/app');      // Parent directory

// .js extension optional
const math = require('./math');        // math.js
const data = require('./data.json');   // JSON file
```

#### 3. **External Modules** (NPM packages)

```javascript
// NPM থেকে installed packages
const express = require('express');
const mongoose = require('mongoose');
const axios = require('axios');
```

### require() Resolution Order:

```javascript
const module = require('mymodule');

// Node.js এই order এ search করে:
// 1. Core modules (fs, http, etc.)
// 2. node_modules/ in current directory
// 3. node_modules/ in parent directories
// 4. Global node_modules/
```

### Example:

```javascript
// calculator.js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };

// app.js
const calculator = require('./calculator');

console.log('10 + 5 =', calculator.add(10, 5));       // 15
console.log('10 - 5 =', calculator.subtract(10, 5));  // 5
```

---

## module.exports এবং exports

### module.exports

`module.exports` হল actual export করা object।

```javascript
// math.js

// Method 1: Export একটি object
module.exports = {
  PI: 3.14159,
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

// Method 2: Export একটি function
module.exports = function(name) {
  return `Hello, ${name}!`;
};

// Method 3: Export একটি class
module.exports = class Calculator {
  add(a, b) {
    return a + b;
  }
  subtract(a, b) {
    return a - b;
  }
};
```

### exports Shorthand

`exports` হল `module.exports` এর একটি reference।

```javascript
// helpers.js

// ✅ এটি কাজ করবে
exports.greet = function(name) {
  return `Hello, ${name}!`;
};

exports.farewell = function(name) {
  return `Goodbye, ${name}!`;
};

// ❌ এটি কাজ করবে না!
exports = function(name) {
  return `Hello, ${name}!`;
};
// Reason: এটি reference break করে দেয়
```

### module.exports vs exports:

```javascript
// math.js

// ✅ Correct: module.exports
module.exports = {
  add: (a, b) => a + b
};

// ✅ Correct: exports.property
exports.subtract = (a, b) => a - b;

// ❌ Wrong: reassigning exports
exports = {
  multiply: (a, b) => a * b
};
// এটি কাজ করবে না কারণ reference lost হয়ে যায়

// ✅ Fix: module.exports use করুন
module.exports = {
  multiply: (a, b) => a * b
};
```

### Best Practice:

```javascript
// ✅ Recommended: শুধু module.exports use করুন
module.exports = {
  func1,
  func2,
  func3
};

// অথবা

module.exports.func1 = func1;
module.exports.func2 = func2;
module.exports.func3 = func3;
```

---

## Custom Modules তৈরি

### Example 1: Simple Module

**greet.js:**
```javascript
// greet.js - Simple greeting module

function greet(name) {
  return `Hello, ${name}!`;
}

function greetFormal(name) {
  return `Good day, ${name}!`;
}

function greetCasual(name) {
  return `Hey, ${name}!`;
}

// Export করুন
module.exports = {
  greet,
  greetFormal,
  greetCasual
};
```

**app.js:**
```javascript
// app.js
const greetings = require('./greet');

console.log(greetings.greet('Alice'));         // Hello, Alice!
console.log(greetings.greetFormal('Bob'));     // Good day, Bob!
console.log(greetings.greetCasual('Charlie')); // Hey, Charlie!
```

### Example 2: Math Module

**math.js:**
```javascript
// math.js - Math operations module

const PI = 3.14159;
const E = 2.71828;

// Private function (not exported)
function validate(num) {
  if (typeof num !== 'number' || isNaN(num)) {
    throw new Error('Invalid number');
  }
  return true;
}

// Public functions
function add(a, b) {
  validate(a);
  validate(b);
  return a + b;
}

function subtract(a, b) {
  validate(a);
  validate(b);
  return a - b;
}

function multiply(a, b) {
  validate(a);
  validate(b);
  return a * b;
}

function divide(a, b) {
  validate(a);
  validate(b);
  if (b === 0) {
    throw new Error('Cannot divide by zero');
  }
  return a / b;
}

function circleArea(radius) {
  validate(radius);
  return PI * radius * radius;
}

// Export করুন
module.exports = {
  PI,
  E,
  add,
  subtract,
  multiply,
  divide,
  circleArea
};

// validate() private থাকবে, export হবে না
```

**app.js:**
```javascript
const math = require('./math');

console.log('Constants:');
console.log('PI =', math.PI);
console.log('E =', math.E);

console.log('\nOperations:');
console.log('10 + 5 =', math.add(10, 5));
console.log('10 - 5 =', math.subtract(10, 5));
console.log('10 * 5 =', math.multiply(10, 5));
console.log('10 / 5 =', math.divide(10, 5));

console.log('\nCircle:');
console.log('Circle area (r=5) =', math.circleArea(5));

// ❌ validate() access করা যাবে না (private)
// math.validate(10); // Error: undefined
```

### Example 3: Database Config Module

**database.js:**
```javascript
// database.js - Database configuration module

const config = {
  development: {
    host: 'localhost',
    port: 5432,
    database: 'myapp_dev',
    user: 'dev_user',
    password: 'dev_pass'
  },
  production: {
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD
  }
};

function getConfig(env = 'development') {
  if (!config[env]) {
    throw new Error(`Invalid environment: ${env}`);
  }
  return config[env];
}

function getConnectionString(env) {
  const cfg = getConfig(env);
  return `postgresql://${cfg.user}:${cfg.password}@${cfg.host}:${cfg.port}/${cfg.database}`;
}

module.exports = {
  getConfig,
  getConnectionString
};
```

**app.js:**
```javascript
const db = require('./database');

// Development config
const devConfig = db.getConfig('development');
console.log('Dev config:', devConfig);

// Connection string
const connStr = db.getConnectionString('development');
console.log('Connection string:', connStr);
```

---

## Module Caching

Node.js modules **cache** করে রাখে। একবার load হলে পরবর্তীতে cache থেকে পাওয়া যায়।

### Example:

**counter.js:**
```javascript
// counter.js
let count = 0;

function increment() {
  count++;
  console.log('Count:', count);
  return count;
}

function getCount() {
  return count;
}

module.exports = { increment, getCount };
```

**app.js:**
```javascript
// app.js

// প্রথমবার require - module load এবং cache হয়
const counter1 = require('./counter');
counter1.increment(); // Count: 1
counter1.increment(); // Count: 2

// দ্বিতীয়বার require - cache থেকে পায়, নতুন instance নয়!
const counter2 = require('./counter');
counter2.increment(); // Count: 3 (not 1!)

console.log('Counter1:', counter1.getCount()); // 3
console.log('Counter2:', counter2.getCount()); // 3

// counter1 এবং counter2 same instance!
console.log(counter1 === counter2); // true
```

### Cache Clear করা:

```javascript
// app.js

const counter1 = require('./counter');
counter1.increment(); // Count: 1

// Cache clear করুন
delete require.cache[require.resolve('./counter')];

// নতুন instance load হবে
const counter2 = require('./counter');
counter2.increment(); // Count: 1 (fresh start)

console.log(counter1 === counter2); // false (different instances)
```

### Cache এর সুবিধা:

✅ **Performance**: বারবার load করতে হয় না  
✅ **Singleton Pattern**: একই instance পাওয়া যায়  
✅ **State Sharing**: Modules এর মধ্যে state share করা যায়  

---

## Module Wrapper Function

প্রতিটি module Node.js automatically একটি wrapper function এ wrap করে।

### Wrapper Function:

```javascript
(function(exports, require, module, __filename, __dirname) {
  // Your module code here
});
```

### Example:

**mymodule.js:**
```javascript
// আপনি যা লিখেন:
const PI = 3.14159;

function getArea(radius) {
  return PI * radius * radius;
}

module.exports = { getArea };
```

**Node.js internally:**
```javascript
// Node.js এটাতে wrap করে:
(function(exports, require, module, __filename, __dirname) {
  const PI = 3.14159;

  function getArea(radius) {
    return PI * radius * radius;
  }

  module.exports = { getArea };
});
```

### Wrapper এর Parameters:

```javascript
// info.js
console.log('exports:', exports);         // {}
console.log('require:', typeof require);  // function
console.log('module:', module);           // Module object
console.log('__filename:', __filename);   // Full file path
console.log('__dirname:', __dirname);     // Directory path

// এদের সব wrapper function থেকে পাওয়া যায়
```

### কেন Wrapper Function?

✅ **Variable Isolation**: Top-level variables global হয় না  
✅ **Module-specific variables**: `module`, `exports`, `require`, etc.  
✅ **Scope**: প্রতিটি module এর নিজস্ব scope থাকে  

---

## require.resolve()

`require.resolve()` module এর full path return করে, কিন্তু load করে না।

### Example:

```javascript
// app.js

// Module এর path খুঁজুন
const mathPath = require.resolve('./math');
console.log('Math module path:', mathPath);
// Output: /home/user/project/math.js

// Built-in module
const fsPath = require.resolve('fs');
console.log('fs module path:', fsPath);
// Output: fs (core module, no path)

// External module
const expressPath = require.resolve('express');
console.log('Express path:', expressPath);
// Output: /home/user/project/node_modules/express/index.js
```

### Use Cases:

```javascript
// Check if module exists
try {
  require.resolve('./config');
  console.log('Config module exists');
} catch (err) {
  console.log('Config module not found');
}

// Get module directory
const path = require('path');
const modulePath = require.resolve('express');
const moduleDir = path.dirname(modulePath);
console.log('Express directory:', moduleDir);
```

---

## Circular Dependencies

Circular dependency হয় যখন দুইটি modules একে অপরকে require করে।

### Example:

**a.js:**
```javascript
// a.js
console.log('a.js: start');

exports.done = false;
const b = require('./b');
console.log('a.js: b.done =', b.done);

exports.done = true;
console.log('a.js: end');
```

**b.js:**
```javascript
// b.js
console.log('b.js: start');

exports.done = false;
const a = require('./a');
console.log('b.js: a.done =', a.done);

exports.done = true;
console.log('b.js: end');
```

**main.js:**
```javascript
// main.js
console.log('main.js: start');
const a = require('./a');
const b = require('./b');

console.log('main.js: a.done =', a.done);
console.log('main.js: b.done =', b.done);
```

**Output:**
```
main.js: start
a.js: start
b.js: start
b.js: a.done = false
b.js: end
a.js: b.done = true
a.js: end
main.js: a.done = true
main.js: b.done = true
```

### সমস্যা:

`b.js` যখন `a.js` require করে, তখন `a.js` এখনো সম্পূর্ণ load হয়নি। তাই `a.done` এখনো `false`।

### ❌ Avoid Circular Dependencies:

```javascript
// Bad - circular dependency
// user.js requires post.js
// post.js requires user.js
```

### ✅ Solutions:

**1. Restructure Code:**
```javascript
// Extract common code to a third module
// user.js, post.js both require common.js
```

**2. Lazy Loading:**
```javascript
// b.js
exports.getData = function() {
  const a = require('./a'); // Lazy load
  return a.data;
};
```

**3. Dependency Injection:**
```javascript
// Pass dependencies as parameters instead of requiring
```

---

## Core vs External Modules

### Core Modules (Built-in)

Node.js এর সাথে built-in modules:

```javascript
// File system
const fs = require('fs');

// HTTP server
const http = require('http');

// Path utilities
const path = require('path');

// Operating system
const os = require('os');

// Events
const events = require('events');

// Crypto
const crypto = require('crypto');

// Complete list
console.log(require('module').builtinModules);
```

### External Modules (NPM Packages)

NPM থেকে install করা packages:

```bash
# Install করুন
npm install express
npm install mongoose
npm install axios
```

```javascript
// Use করুন
const express = require('express');
const mongoose = require('mongoose');
const axios = require('axios');
```

### Local Modules (Your Code)

আপনার তৈরি modules:

```javascript
const myModule = require('./myModule');
const utils = require('./utils/helpers');
const config = require('../config/database');
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Forgetting ./ for Local Modules

```javascript
// Bad
const utils = require('utils'); // Tries to find NPM package
```

**✅ Fix:**
```javascript
// Good
const utils = require('./utils'); // Local file
```

### ❌ Mistake 2: Reassigning exports

```javascript
// Bad
exports = function() {
  return 'Hello';
};
```

**✅ Fix:**
```javascript
// Good
module.exports = function() {
  return 'Hello';
};
```

### ❌ Mistake 3: Exporting After Timeout

```javascript
// Bad
setTimeout(() => {
  module.exports = { data: 'async' };
}, 1000);
// Module exports immediately, not after 1 second!
```

**✅ Fix:**
```javascript
// Good
module.exports = {
  getData: function(callback) {
    setTimeout(() => {
      callback({ data: 'async' });
    }, 1000);
  }
};
```

### ❌ Mistake 4: Modifying Required Object

```javascript
// config.js
module.exports = {
  port: 3000
};

// app.js
const config = require('./config');
config.port = 5000; // ❌ Modifies cached module!

// other-file.js
const config = require('./config');
console.log(config.port); // 5000 (unexpected!)
```

**✅ Fix:**
```javascript
// Return a copy or use Object.freeze()
module.exports = Object.freeze({
  port: 3000
});
```

---

## Recommended Folder Structure

```
my-app/
├── modules/
│   ├── math.js
│   ├── greet.js
│   └── database.js
├── utils/
│   ├── helpers.js
│   └── validators.js
├── config/
│   ├── app.js
│   └── database.js
├── app.js
└── package.json
```

---

## Practice Exercises

### Exercise 1: User Module
একটি user module তৈরি করুন যাতে create, update, delete functions থাকবে।

### Exercise 2: Logger Module
একটি logger module তৈরি করুন যা log levels support করে (info, warn, error)।

### Exercise 3: Calculator Module
একটি calculator module তৈরি করুন সব basic math operations সহ।

---

## References

- [Node.js Modules](https://nodejs.org/api/modules.html)
- [CommonJS Specification](http://www.commonjs.org/specs/modules/1.0/)
- [require() Documentation](https://nodejs.org/api/modules.html#requireid)

---

## পরবর্তী পাঠ

এখন আমরা modern ES Modules (ESM) শিখব।

**Next**: [৫. ES Modules (ESM)](./05-es-modules.md)
