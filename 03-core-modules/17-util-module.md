# ১৭. Util Module

> Node.js Utility Functions এবং Helpers

## বিষয়সূচি
- [Util Module পরিচিতি](#util-module-পরিচিতি)
- [util.promisify()](#utilpromisify)
- [util.callbackify()](#utilcallbackify)
- [util.format()](#utilformat)
- [util.inspect()](#utilinspect)
- [util.types](#utiltypes)
- [util.deprecate()](#utildeprecate)
- [util.debuglog()](#utildebuglog)
- [util.inherits()](#utilinherits)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Util Module পরিচিতি

Node.js-এর `util` module বিভিন্ন utility functions প্রদান করে যা development-এ সহায়ক।

**কেন Util Module?**
- ✅ Callback থেকে Promise-এ convert করা
- ✅ Objects inspect এবং debug করা
- ✅ String formatting
- ✅ Type checking
- ✅ Deprecation warnings

```javascript
// Util module import করা
import util from 'util';

// অথবা specific functions
import { promisify, inspect, format } from 'util';

// CommonJS syntax
// const util = require('util');
```

---

## util.promisify()

Callback-style functions থেকে Promise-based functions তৈরি করে।

### Basic Usage

```javascript
import util from 'util';
import fs from 'fs';

// Callback-style function
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});

// ✅ Promise-style function
const readFileAsync = util.promisify(fs.readFile);

// async/await দিয়ে ব্যবহার
async function readFile() {
  try {
    const data = await readFileAsync('file.txt', 'utf8');
    console.log(data);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

readFile();
```

### Multiple Functions

```javascript
import util from 'util';
import fs from 'fs';

// Multiple functions promisify করা
const readFileAsync = util.promisify(fs.readFile);
const writeFileAsync = util.promisify(fs.writeFile);
const unlinkAsync = util.promisify(fs.unlink);

async function fileOperations() {
  try {
    // Read
    const data = await readFileAsync('input.txt', 'utf8');
    console.log('Read:', data);
    
    // Write
    await writeFileAsync('output.txt', data.toUpperCase());
    console.log('Written to output.txt');
    
    // Delete
    await unlinkAsync('temp.txt');
    console.log('Deleted temp.txt');
  } catch (error) {
    console.error('Error:', error.message);
  }
}

fileOperations();
```

### Custom Function

```javascript
import util from 'util';

// Custom callback-style function
function fetchData(id, callback) {
  setTimeout(() => {
    if (id > 0) {
      callback(null, { id, name: 'User ' + id });
    } else {
      callback(new Error('Invalid ID'));
    }
  }, 1000);
}

// Promisify করা
const fetchDataAsync = util.promisify(fetchData);

// ব্যবহার
async function getUser() {
  try {
    const user = await fetchDataAsync(1);
    console.log('User:', user);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

getUser();
```

### util.promisify.custom

Custom promisification behavior define করা।

```javascript
import util from 'util';

function myFunction(arg, callback) {
  // Regular callback implementation
  setTimeout(() => callback(null, arg * 2), 100);
}

// Custom promisified version
myFunction[util.promisify.custom] = (arg) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (arg < 0) {
        reject(new Error('Negative numbers not allowed'));
      } else {
        resolve(arg * 2);
      }
    }, 100);
  });
};

const myFunctionAsync = util.promisify(myFunction);

// ব্যবহার
myFunctionAsync(5)
  .then(result => console.log('Result:', result))
  .catch(err => console.error('Error:', err.message));
```

---

## util.callbackify()

Promise-based functions থেকে callback-style functions তৈরি করে (বিপরীত of promisify)।

### Basic Usage

```javascript
import util from 'util';

// Promise-based function
async function fetchUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id > 0) {
        resolve({ id, name: 'User ' + id });
      } else {
        reject(new Error('Invalid ID'));
      }
    }, 1000);
  });
}

// Callback-style function-এ convert করা
const fetchUserCallback = util.callbackify(fetchUser);

// ব্যবহার
fetchUserCallback(1, (err, user) => {
  if (err) {
    console.error('Error:', err.message);
  } else {
    console.log('User:', user);
  }
});
```

### With Legacy Code

```javascript
import util from 'util';

// Modern async function
async function processData(data) {
  // Processing...
  await new Promise(resolve => setTimeout(resolve, 1000));
  return data.toUpperCase();
}

// Legacy callback-based code-এর জন্য
const processDataCallback = util.callbackify(processData);

// Legacy code থেকে call করা
function legacyCode() {
  processDataCallback('hello', (err, result) => {
    if (err) throw err;
    console.log('Result:', result); // HELLO
  });
}

legacyCode();
```

---

## util.format()

printf-style string formatting।

### Basic Formatting

```javascript
import util from 'util';

// %s - String
console.log(util.format('Hello %s', 'World'));
// Hello World

// %d - Number (integer/float)
console.log(util.format('Age: %d', 25));
// Age: 25

// %i - Integer
console.log(util.format('Count: %i', 42));
// Count: 42

// %f - Float
console.log(util.format('Price: %f', 19.99));
// Price: 19.99

// %j - JSON
console.log(util.format('Data: %j', { name: 'Alice', age: 25 }));
// Data: {"name":"Alice","age":25}

// %o - Object (inspect)
console.log(util.format('Object: %o', { x: 1, y: 2 }));
// Object: { x: 1, y: 2 }

// %% - Single percent sign
console.log(util.format('Discount: 20%%'));
// Discount: 20%
```

### Multiple Placeholders

```javascript
import util from 'util';

const name = 'Alice';
const age = 25;
const city = 'Dhaka';

const message = util.format('Name: %s, Age: %d, City: %s', name, age, city);
console.log(message);
// Name: Alice, Age: 25, City: Dhaka

// Extra arguments
const extra = util.format('Hello %s', 'Alice', 'Bob', 'Charlie');
console.log(extra);
// Hello Alice Bob Charlie (extra arguments appended)
```

### Template Strings Alternative

```javascript
// util.format() alternative
import util from 'util';

const name = 'Alice';
const age = 25;

// Using util.format()
console.log(util.format('Name: %s, Age: %d', name, age));

// ✅ Modern alternative: Template literals
console.log(`Name: ${name}, Age: ${age}`);
```

---

## util.inspect()

Objects deeply inspect করা (debugging-এর জন্য খুবই useful)।

### Basic Inspection

```javascript
import util from 'util';

const obj = {
  name: 'Alice',
  age: 25,
  address: {
    city: 'Dhaka',
    country: 'Bangladesh'
  },
  hobbies: ['reading', 'coding']
};

console.log(util.inspect(obj));
// {
//   name: 'Alice',
//   age: 25,
//   address: { city: 'Dhaka', country: 'Bangladesh' },
//   hobbies: [ 'reading', 'coding' ]
// }
```

### Inspection Options

```javascript
import util from 'util';

const obj = {
  name: 'Alice',
  nested: {
    level1: {
      level2: {
        level3: {
          deep: 'value'
        }
      }
    }
  }
};

// Default (depth: 2)
console.log(util.inspect(obj));

// Custom depth
console.log(util.inspect(obj, { depth: null })); // Infinite depth
console.log(util.inspect(obj, { depth: 1 }));    // Shallow

// Colors (terminal-এ color)
console.log(util.inspect(obj, { colors: true }));

// Show hidden properties
console.log(util.inspect(obj, { showHidden: true }));

// Compact format
console.log(util.inspect(obj, { compact: true }));
console.log(util.inspect(obj, { compact: false }));
```

### Complex Objects

```javascript
import util from 'util';

class User {
  constructor(name, age) {
    this.name = name;
    this.age = age;
    this._password = 'secret'; // Private property
  }
  
  greet() {
    return `Hello, ${this.name}`;
  }
}

const user = new User('Alice', 25);

// Basic inspect
console.log(util.inspect(user));
// User { name: 'Alice', age: 25, _password: 'secret' }

// With options
console.log(util.inspect(user, {
  showHidden: true,
  depth: null,
  colors: true
}));
```

### Custom Inspect

```javascript
import util from 'util';

class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
    this.secret = 'private data';
  }
  
  // Custom inspect method
  [util.inspect.custom](depth, options) {
    return `Person(${this.name}, ${this.age})`;
  }
}

const person = new Person('Alice', 25);

console.log(util.inspect(person));
// Person(Alice, 25)

console.log(person);
// Person(Alice, 25)
```

---

## util.types

Type checking utilities।

### Type Checking Functions

```javascript
import util from 'util';

// isDate
console.log(util.types.isDate(new Date()));        // true
console.log(util.types.isDate('2024-01-01'));      // false

// isPromise
console.log(util.types.isPromise(Promise.resolve())); // true
console.log(util.types.isPromise({}));                // false

// isRegExp
console.log(util.types.isRegExp(/abc/));           // true
console.log(util.types.isRegExp('abc'));           // false

// isMap
console.log(util.types.isMap(new Map()));          // true
console.log(util.types.isMap({}));                 // false

// isSet
console.log(util.types.isSet(new Set()));          // true
console.log(util.types.isSet([]));                 // false

// isTypedArray
console.log(util.types.isTypedArray(new Uint8Array())); // true
console.log(util.types.isTypedArray([]));               // false

// isArrayBuffer
console.log(util.types.isArrayBuffer(new ArrayBuffer(10))); // true
```

### Practical Usage

```javascript
import util from 'util';

function processData(data) {
  if (util.types.isDate(data)) {
    return data.toISOString();
  } else if (util.types.isMap(data)) {
    return Object.fromEntries(data);
  } else if (util.types.isSet(data)) {
    return Array.from(data);
  } else if (util.types.isPromise(data)) {
    return data.then(result => processData(result));
  } else {
    return data;
  }
}

// Test করা
console.log(processData(new Date()));           // ISO string
console.log(processData(new Map([['a', 1]])));  // { a: 1 }
console.log(processData(new Set([1, 2, 3])));   // [1, 2, 3]
```

---

## util.deprecate()

Function deprecation warnings দেখানো।

### Basic Usage

```javascript
import util from 'util';

// Old function (deprecated)
function oldFunction() {
  console.log('This is the old way');
}

// Deprecated version
const deprecatedFunction = util.deprecate(
  oldFunction,
  'oldFunction() is deprecated. Use newFunction() instead.'
);

// Call করলে warning দেখাবে
deprecatedFunction();
// DeprecationWarning: oldFunction() is deprecated. Use newFunction() instead.
// This is the old way
```

### With Custom Code

```javascript
import util from 'util';

// Deprecated API endpoint
const oldApiCall = util.deprecate(
  function(id) {
    return fetch(`/api/v1/users/${id}`);
  },
  'oldApiCall() is deprecated. Use /api/v2/users/:id instead.',
  'DEP001' // Deprecation code
);

// Warning শুধু একবার দেখায়
oldApiCall(1);
oldApiCall(2); // No warning (already shown)
```

---

## util.debuglog()

Conditional debugging messages।

### Basic Usage

```javascript
import util from 'util';

// Debug logger তৈরি করা
const debug = util.debuglog('myapp');

debug('This is a debug message');
debug('User logged in: %s', 'Alice');

// Debug messages শুধু তখনই show করবে যখন:
// NODE_DEBUG=myapp node script.js
```

### Multiple Debug Sections

```javascript
import util from 'util';

const debugAuth = util.debuglog('auth');
const debugDb = util.debuglog('database');
const debugApi = util.debuglog('api');

debugAuth('User authentication started');
debugDb('Database connection established');
debugApi('API request received');

// Enable করার জন্য:
// NODE_DEBUG=auth,database,api node script.js
// অথবা সব enable করতে:
// NODE_DEBUG=* node script.js
```

---

## util.inherits()

⚠️ **Deprecated**: ES6 classes ব্যবহার করুন।

```javascript
import util from 'util';

// ❌ Old way (deprecated)
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  console.log(this.name + ' makes a sound');
};

function Dog(name) {
  Animal.call(this, name);
}

util.inherits(Dog, Animal);

// ✅ Modern way (ES6 classes)
class Animal {
  constructor(name) {
    this.name = name;
  }
  
  speak() {
    console.log(`${this.name} makes a sound`);
  }
}

class Dog extends Animal {
  constructor(name) {
    super(name);
  }
  
  bark() {
    console.log(`${this.name} barks`);
  }
}

const dog = new Dog('Buddy');
dog.speak(); // Buddy makes a sound
dog.bark();  // Buddy barks
```

---

## Best Practices

### ✅ DO: util.promisify() ব্যবহার করুন

```javascript
import util from 'util';
import fs from 'fs';

// ✅ ভালো
const readFileAsync = util.promisify(fs.readFile);

async function readConfig() {
  const data = await readFileAsync('config.json', 'utf8');
  return JSON.parse(data);
}

// ❌ এড়িয়ে চলুন: Manual promisification
function readFileManual(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, 'utf8', (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
}
```

### ✅ DO: util.inspect() Debugging-এ ব্যবহার করুন

```javascript
import util from 'util';

const complexObject = {
  nested: {
    deep: {
      data: 'value'
    }
  }
};

// ✅ Debugging
console.log(util.inspect(complexObject, { depth: null, colors: true }));

// ❌ এড়িয়ে চলুন
console.log(JSON.stringify(complexObject)); // Circular references error হতে পারে
```

### ✅ DO: Type Checking করুন

```javascript
import util from 'util';

function processInput(input) {
  if (util.types.isPromise(input)) {
    return input.then(result => processInput(result));
  }
  
  if (util.types.isDate(input)) {
    return input.toISOString();
  }
  
  return String(input);
}
```

---

## Common Mistakes

### ❌ Mistake 1: promisify() Non-standard Callbacks-এ

```javascript
import util from 'util';

// ❌ ভুল: Non-standard callback signature
function customCallback(arg, callback) {
  callback(result, error); // Wrong order! Should be (error, result)
}

// util.promisify() কাজ করবে না
const promisified = util.promisify(customCallback); // Incorrect behavior

// ✅ সঠিক: Standard error-first callback
function standardCallback(arg, callback) {
  callback(error, result); // Correct order
}
```

### ❌ Mistake 2: inspect() Output Parse করা

```javascript
import util from 'util';

const obj = { name: 'Alice', age: 25 };

// ❌ ভুল: inspect() output parse করা
const inspected = util.inspect(obj);
const parsed = JSON.parse(inspected); // Error!

// ✅ সঠিক: Object directly ব্যবহার করুন
const data = obj; // Use the object itself
```

### ❌ Mistake 3: format() Security Issues

```javascript
import util from 'util';

// ❌ ভুল: User input directly format-এ
const userInput = '%s%s%s%s'; // Malicious input
console.log(util.format(userInput)); // Can cause issues

// ✅ সঠিক: User input sanitize করুন
const safeInput = userInput.replace(/%/g, '%%');
console.log(util.format('User said: %s', safeInput));
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **util.promisify()** - Callback থেকে Promise-এ convert
2. **util.callbackify()** - Promise থেকে callback-এ convert
3. **util.format()** - String formatting
4. **util.inspect()** - Deep object inspection
5. **util.types** - Type checking utilities
6. **util.deprecate()** - Deprecation warnings
7. **util.debuglog()** - Conditional debugging
8. **util.inherits()** - Prototype inheritance (deprecated)

### Key Takeaways

- ✅ `util.promisify()` async/await pattern-এর জন্য essential
- ✅ `util.inspect()` debugging-এর জন্য powerful tool
- ✅ `util.types` reliable type checking
- ⚠️ Legacy functions (`inherits`, etc.) এড়িয়ে ES6 features ব্যবহার করুন

### Modern Alternatives

| util Method | Modern Alternative |
|-------------|-------------------|
| `util.inherits()` | ES6 `class` and `extends` |
| `util.format()` | Template literals |
| Manual type checks | `util.types.*` |

---

**Part 3 Complete!** 🎉

**পরবর্তী Part**: [Part 4: Asynchronous Programming](../04-asynchronous-programming/) - Node.js-এর core strength!

**আগের Lesson**: [১৬. Query String Module](./16-querystring-module.md)

---

## References

- [Node.js Util Documentation](https://nodejs.org/api/util.html)
- [Promisify Guide](https://nodejs.org/api/util.html#util_util_promisify_original)
- [Inspect Options](https://nodejs.org/api/util.html#util_util_inspect_object_options)
