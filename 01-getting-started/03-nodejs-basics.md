# ৩. Node.js বেসিক

এই পাঠে আমরা Node.js এর basic concepts এবং fundamental features শিখব।

---

## বিষয়সূচি
- [প্রথম Node.js প্রোগ্রাম চালানো](#প্রথম-nodejs-প্রোগ্রাম-চালানো)
- [Node.js REPL](#nodejs-repl)
- [JavaScript ফাইল চালানো](#javascript-ফাইল-চালানো)
- [Command Line Arguments](#command-line-arguments)
- [process.exit()](#processexit-এবং-exit-codes)
- [Standard Input/Output](#standard-input-এবং-output)
- [Environment Variables](#environment-variables)
- [Global Objects](#global-objects-in-nodejs)
- [__dirname এবং __filename](#__dirname-এবং-__filename)

---

## প্রথম Node.js প্রোগ্রাম চালানো

### Hello World Program

একটি file তৈরি করুন: `hello.js`

```javascript
// hello.js
console.log('Hello, Node.js!');
console.log('Welcome to server-side JavaScript!');
```

**চালান:**

```bash
node hello.js
```

**Output:**
```
Hello, Node.js!
Welcome to server-side JavaScript!
```

### আরও উদাহরণ:

```javascript
// first-program.js

// Basic math
const sum = 10 + 20;
console.log('Sum:', sum);

// Current date
const now = new Date();
console.log('Current time:', now.toLocaleString());

// Node.js version
console.log('Node version:', process.version);

// Platform information
console.log('Platform:', process.platform);
```

**চালান:**
```bash
node first-program.js
```

---

## Node.js REPL

**REPL** = **R**ead-**E**val-**P**rint-**L**oop

REPL হল একটি interactive shell যেখানে JavaScript code লিখে তৎক্ষণাৎ execute করা যায়।

### REPL শুরু করুন:

```bash
node
# অথবা
node --interactive
```

### REPL Commands এবং Shortcuts:

```javascript
// গাণিতিক calculation
> 2 + 2
4

> 10 * 5
50

> Math.sqrt(16)
4

// Variables
> const name = 'Node.js'
undefined

> name
'Node.js'

// Functions
> function greet(name) {
...   return `Hello, ${name}!`;
... }
undefined

> greet('World')
'Hello, World!'

// Arrays
> const numbers = [1, 2, 3, 4, 5]
undefined

> numbers.map(n => n * 2)
[ 2, 4, 6, 8, 10 ]

// Objects
> const person = { name: 'Alice', age: 25 }
undefined

> person.name
'Alice'
```

### বিশেষ REPL Commands:

```javascript
// .help - সব commands দেখুন
> .help

// .save - session save করুন
> .save mysession.js

// .load - saved session load করুন
> .load mysession.js

// .editor - multi-line editor mode
> .editor
// Enter editor mode (Ctrl+D to finish)

// .break - incomplete command থেকে বের হোন
> .break

// .clear - context clear করুন
> .clear

// .exit - REPL থেকে exit করুন
> .exit
// অথবা Ctrl+C দুইবার চাপুন
// অথবা Ctrl+D চাপুন
```

### REPL এ Node.js Modules:

```javascript
// fs module import করুন
> const fs = require('fs')
undefined

> fs.readFileSync('package.json', 'utf-8')
'{ "name": "my-app", ... }'

// http module
> const http = require('http')
undefined

> http.STATUS_CODES[404]
'Not Found'
```

### Underscore (_) Variable:

```javascript
// শেষ expression এর result
> 10 + 20
30

> _
30

> _ * 2
60

> _
60
```

---

## JavaScript ফাইল চালানো

### Basic File Execution:

```javascript
// app.js
const greeting = 'Hello from Node.js!';
const version = process.version;

console.log(greeting);
console.log(`Running on Node.js ${version}`);
```

**চালান:**
```bash
node app.js
```

### Multiple Files:

**math.js:**
```javascript
// math.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;
export const divide = (a, b) => a / b;
```

**main.js:**
```javascript
// main.js
import { add, subtract, multiply, divide } from './math.js';

console.log('10 + 5 =', add(10, 5));       // 15
console.log('10 - 5 =', subtract(10, 5));  // 5
console.log('10 * 5 =', multiply(10, 5));  // 50
console.log('10 / 5 =', divide(10, 5));    // 2
```

**package.json (ES Modules enable করার জন্য):**
```json
{
  "type": "module"
}
```

**চালান:**
```bash
node main.js
```

---

## Command Line Arguments

**process.argv** দিয়ে command line arguments access করা যায়।

### Basic Example:

```javascript
// args.js
console.log('Command line arguments:');
console.log(process.argv);

// প্রথম argument: Node.js executable path
console.log('Node executable:', process.argv[0]);

// দ্বিতীয় argument: Script file path
console.log('Script path:', process.argv[1]);

// বাকি arguments: User provided arguments
const userArgs = process.argv.slice(2);
console.log('User arguments:', userArgs);
```

**চালান:**
```bash
node args.js hello world 123
```

**Output:**
```
Command line arguments:
[
  '/usr/bin/node',           // Node.js path
  '/path/to/args.js',        // Script path
  'hello',                   // User arg 1
  'world',                   // User arg 2
  '123'                      // User arg 3
]
Node executable: /usr/bin/node
Script path: /path/to/args.js
User arguments: [ 'hello', 'world', '123' ]
```

### Practical Example - Calculator:

```javascript
// calculator.js

// Arguments: node calculator.js <operation> <num1> <num2>
const args = process.argv.slice(2);

if (args.length < 3) {
  console.log('Usage: node calculator.js <operation> <num1> <num2>');
  console.log('Operations: add, subtract, multiply, divide');
  process.exit(1);
}

const [operation, num1, num2] = args;
const a = parseFloat(num1);
const b = parseFloat(num2);

// Validate numbers
if (isNaN(a) || isNaN(b)) {
  console.error('Error: Please provide valid numbers');
  process.exit(1);
}

// Perform calculation
let result;
switch (operation) {
  case 'add':
    result = a + b;
    break;
  case 'subtract':
    result = a - b;
    break;
  case 'multiply':
    result = a * b;
    break;
  case 'divide':
    if (b === 0) {
      console.error('Error: Cannot divide by zero');
      process.exit(1);
    }
    result = a / b;
    break;
  default:
    console.error('Error: Unknown operation:', operation);
    process.exit(1);
}

console.log(`${a} ${operation} ${b} = ${result}`);
```

**চালান:**
```bash
node calculator.js add 10 5
# Output: 10 add 5 = 15

node calculator.js multiply 7 8
# Output: 7 multiply 8 = 56

node calculator.js divide 20 4
# Output: 20 divide 4 = 5
```

---

## process.exit() এবং Exit Codes

**process.exit()** program বন্ধ করার জন্য ব্যবহৃত হয়।

### Exit Codes:

- **0**: Success (default)
- **1**: General error
- **2**: Misuse of command
- **3+**: Custom error codes

### Examples:

```javascript
// exit-codes.js

// Success exit
console.log('Program completed successfully');
process.exit(0); // Optional, program exits automatically at end

// Error exit
console.error('Something went wrong!');
process.exit(1);
```

### Practical Example:

```javascript
// file-checker.js
import fs from 'fs';

const filename = process.argv[2];

// Check if filename provided
if (!filename) {
  console.error('Error: Please provide a filename');
  console.log('Usage: node file-checker.js <filename>');
  process.exit(1); // Exit with error
}

// Check if file exists
try {
  if (fs.existsSync(filename)) {
    console.log(`✓ File "${filename}" exists`);
    
    // Get file stats
    const stats = fs.statSync(filename);
    console.log('File size:', stats.size, 'bytes');
    console.log('Created:', stats.birthtime);
    
    process.exit(0); // Exit with success
  } else {
    console.error(`✗ File "${filename}" does not exist`);
    process.exit(1); // Exit with error
  }
} catch (error) {
  console.error('Error checking file:', error.message);
  process.exit(1); // Exit with error
}
```

**চালান:**
```bash
node file-checker.js package.json
# ✓ File "package.json" exists

node file-checker.js nonexistent.txt
# ✗ File "nonexistent.txt" does not exist
```

---

## Standard Input এবং Output

### Standard Output (stdout):

```javascript
// output.js

// console.log() - stdout এ লেখে
console.log('This is standard output');

// process.stdout.write() - newline ছাড়া লেখে
process.stdout.write('Hello ');
process.stdout.write('World\n');

// Formatting output
const name = 'Node.js';
const version = process.version;
console.log(`Running ${name} version ${version}`);
```

### Standard Error (stderr):

```javascript
// error-output.js

// console.error() - stderr এ লেখে
console.error('This is an error message');

// process.stderr.write()
process.stderr.write('Error: Something went wrong\n');

// Difference between stdout and stderr
console.log('Normal message');  // stdout
console.error('Error message'); // stderr
```

**Redirect output:**
```bash
# stdout redirect করুন
node output.js > output.txt

# stderr redirect করুন
node error-output.js 2> errors.txt

# উভয় redirect করুন
node app.js > output.txt 2> errors.txt
```

### Standard Input (stdin):

```javascript
// input.js

// readline module ব্যবহার করে input নিন
import readline from 'readline';

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

// Single question
rl.question('What is your name? ', (name) => {
  console.log(`Hello, ${name}!`);
  rl.close();
});
```

**Advanced Input Example:**

```javascript
// interactive-app.js
import readline from 'readline';

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

// Ask multiple questions
function askName() {
  rl.question('Enter your name: ', (name) => {
    if (!name.trim()) {
      console.log('Name cannot be empty!');
      askName(); // Ask again
      return;
    }
    
    askAge(name);
  });
}

function askAge(name) {
  rl.question('Enter your age: ', (age) => {
    const ageNum = parseInt(age);
    
    if (isNaN(ageNum) || ageNum < 1) {
      console.log('Please enter a valid age!');
      askAge(name); // Ask again
      return;
    }
    
    // Display result
    console.log(`\n--- Summary ---`);
    console.log(`Name: ${name}`);
    console.log(`Age: ${ageNum}`);
    console.log(`Birth year: ${new Date().getFullYear() - ageNum}`);
    
    rl.close();
  });
}

// Start
console.log('Welcome to Interactive App!\n');
askName();
```

---

## Environment Variables

**Environment variables** configuration এবং sensitive data store করার জন্য ব্যবহৃত হয়।

### Access Environment Variables:

```javascript
// env-vars.js

// সব environment variables
console.log('All environment variables:');
console.log(process.env);

// Specific variable
console.log('PATH:', process.env.PATH);
console.log('HOME:', process.env.HOME);
console.log('USER:', process.env.USER);

// Custom variable
console.log('NODE_ENV:', process.env.NODE_ENV);
```

**চালান:**
```bash
# Environment variable set করে চালান
NODE_ENV=production node env-vars.js

# Multiple variables
PORT=3000 NODE_ENV=production node env-vars.js
```

### Using .env File:

**Install dotenv:**
```bash
npm install dotenv
```

**.env file:**
```env
# .env
PORT=3000
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=secret123
API_KEY=your-api-key-here
NODE_ENV=development
```

**Load .env file:**
```javascript
// config.js
import dotenv from 'dotenv';

// Load .env file
dotenv.config();

// Access variables
const config = {
  port: process.env.PORT || 3000,
  dbHost: process.env.DB_HOST,
  dbUser: process.env.DB_USER,
  dbPassword: process.env.DB_PASSWORD,
  apiKey: process.env.API_KEY,
  nodeEnv: process.env.NODE_ENV || 'development'
};

console.log('Configuration:', config);

// Export for use in other files
export default config;
```

**app.js:**
```javascript
// app.js
import config from './config.js';

console.log(`Server will run on port ${config.port}`);
console.log(`Environment: ${config.nodeEnv}`);
console.log(`Database: ${config.dbHost}`);

// Use config in your application
if (config.nodeEnv === 'production') {
  console.log('Running in PRODUCTION mode');
} else {
  console.log('Running in DEVELOPMENT mode');
}
```

**⚠️ Important**: `.env` file কখনও git এ commit করবেন না!

**.gitignore:**
```
.env
.env.local
.env.*.local
```

---

## Global Objects in Node.js

Node.js এ কিছু objects globally available:

### 1. **console**

```javascript
// Different console methods
console.log('Log message');      // Normal log
console.error('Error message');  // Error (red in terminal)
console.warn('Warning message'); // Warning (yellow)
console.info('Info message');    // Info

// Formatting
console.log('Hello %s', 'World');
console.log('Number: %d', 42);
console.log('JSON: %j', { name: 'Alice' });

// Table format
console.table([
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 }
]);

// Time measurement
console.time('operation');
// ... some operation ...
console.timeEnd('operation');
```

### 2. **setTimeout, setInterval, setImmediate**

```javascript
// setTimeout - একবার execute হয়
console.log('Start');

setTimeout(() => {
  console.log('Executed after 2 seconds');
}, 2000);

// setInterval - বারবার execute হয়
let count = 0;
const intervalId = setInterval(() => {
  count++;
  console.log('Count:', count);
  
  if (count === 5) {
    clearInterval(intervalId); // Stop interval
  }
}, 1000);

// setImmediate - next event loop iteration এ execute হয়
setImmediate(() => {
  console.log('Immediate execution');
});

console.log('End');
```

### 3. **Buffer**

```javascript
// Buffer - binary data handle করে
const buf1 = Buffer.from('Hello');
console.log(buf1); // <Buffer 48 65 6c 6c 6f>

const buf2 = Buffer.alloc(10); // 10 bytes buffer
console.log(buf2); // <Buffer 00 00 00 00 00 00 00 00 00 00>

// Buffer to string
console.log(buf1.toString()); // Hello
console.log(buf1.toString('hex')); // 48656c6c6f
```

### 4. **process**

```javascript
// Process information
console.log('Process ID:', process.pid);
console.log('Node version:', process.version);
console.log('Platform:', process.platform);
console.log('Architecture:', process.arch);
console.log('Current directory:', process.cwd());
console.log('Memory usage:', process.memoryUsage());
console.log('Uptime:', process.uptime(), 'seconds');

// Change directory
process.chdir('/tmp');
console.log('New directory:', process.cwd());
```

### 5. **global (globalThis)**

```javascript
// global object (like window in browser)
global.myGlobalVar = 'I am global';

console.log(myGlobalVar); // Accessible without global prefix
console.log(global.myGlobalVar);

// In modern Node.js, use globalThis
globalThis.anotherGlobal = 'Modern global';
console.log(anotherGlobal);

// ⚠️ Avoid using global variables, use modules instead!
```

---

## __dirname এবং __filename

### CommonJS এ (require/module.exports):

```javascript
// file-paths.js (CommonJS)

// Current file এর full path
console.log('__filename:', __filename);
// Output: /home/user/project/file-paths.js

// Current directory এর full path
console.log('__dirname:', __dirname);
// Output: /home/user/project

// Use cases
const path = require('path');

// Join paths
const configPath = path.join(__dirname, 'config', 'app.json');
console.log('Config path:', configPath);

// Read file in same directory
const fs = require('fs');
const data = fs.readFileSync(path.join(__dirname, 'data.txt'), 'utf-8');
console.log('Data:', data);
```

### ES Modules এ (import/export):

**⚠️ ES Modules এ `__dirname` এবং `__filename` নেই!**

```javascript
// file-paths.mjs (ES Module)
import { fileURLToPath } from 'url';
import { dirname } from 'path';

// Get __filename equivalent
const __filename = fileURLToPath(import.meta.url);
console.log('__filename:', __filename);

// Get __dirname equivalent
const __dirname = dirname(__filename);
console.log('__dirname:', __dirname);
```

**Helper function (reusable):**

```javascript
// path-helpers.js
import { fileURLToPath } from 'url';
import { dirname } from 'path';

export function getDirname(metaUrl) {
  const __filename = fileURLToPath(metaUrl);
  return dirname(__filename);
}

export function getFilename(metaUrl) {
  return fileURLToPath(metaUrl);
}
```

**Usage:**

```javascript
// app.js
import { getDirname, getFilename } from './path-helpers.js';
import path from 'path';

const __dirname = getDirname(import.meta.url);
const __filename = getFilename(import.meta.url);

console.log('Current file:', __filename);
console.log('Current directory:', __dirname);

// Use them
const configPath = path.join(__dirname, 'config', 'settings.json');
console.log('Config path:', configPath);
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Forgetting to Handle Input

```javascript
// Bad - crashes if no argument provided
const filename = process.argv[2];
const data = fs.readFileSync(filename); // Error if undefined
```

**✅ Fix:**
```javascript
// Good - validate arguments
const filename = process.argv[2];

if (!filename) {
  console.error('Please provide a filename');
  process.exit(1);
}

const data = fs.readFileSync(filename);
```

### ❌ Mistake 2: Using __dirname in ES Modules

```javascript
// Bad - __dirname not available in ES modules
import fs from 'fs';
const data = fs.readFileSync(__dirname + '/data.txt'); // ReferenceError
```

**✅ Fix:**
```javascript
// Good - use import.meta.url
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';
import fs from 'fs';

const __dirname = dirname(fileURLToPath(import.meta.url));
const data = fs.readFileSync(join(__dirname, 'data.txt'));
```

### ❌ Mistake 3: Exposing Sensitive Data

```javascript
// Bad - hardcoded credentials
const dbPassword = 'secret123';
const apiKey = 'sk-abc123';
```

**✅ Fix:**
```javascript
// Good - use environment variables
import dotenv from 'dotenv';
dotenv.config();

const dbPassword = process.env.DB_PASSWORD;
const apiKey = process.env.API_KEY;
```

### ❌ Mistake 4: Not Closing readline Interface

```javascript
// Bad - program hangs
import readline from 'readline';

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('Name? ', (name) => {
  console.log('Hello', name);
  // Missing: rl.close()
});
```

**✅ Fix:**
```javascript
// Good - close interface
rl.question('Name? ', (name) => {
  console.log('Hello', name);
  rl.close(); // Close to exit program
});
```

---

## Recommended Folder Structure

```
my-node-basics/
├── examples/
│   ├── args.js
│   ├── calculator.js
│   ├── file-checker.js
│   └── interactive-app.js
├── utils/
│   ├── path-helpers.js
│   └── input-helpers.js
├── config/
│   ├── config.js
│   └── .env
├── .gitignore
├── package.json
└── README.md
```

---

## Practice Exercises

### Exercise 1: Greeting CLI
একটি CLI tool তৈরি করুন যা user এর নাম নিয়ে greeting দেখায়।

```bash
node greet.js Alice
# Output: Hello, Alice! Welcome to Node.js!
```

### Exercise 2: File Reader
একটি program লিখুন যা command line argument থেকে filename নিয়ে file content দেখায়।

```bash
node reader.js myfile.txt
# Output: (file contents)
```

### Exercise 3: Environment Config
`.env` file থেকে configuration load করুন এবং দেখান।

---

## References

### Official Documentation:
- [Node.js Process](https://nodejs.org/api/process.html)
- [Node.js Console](https://nodejs.org/api/console.html)
- [Node.js Globals](https://nodejs.org/api/globals.html)
- [Node.js Readline](https://nodejs.org/api/readline.html)

### Packages:
- [dotenv](https://www.npmjs.com/package/dotenv) - Environment variables
- [commander](https://www.npmjs.com/package/commander) - CLI framework
- [inquirer](https://www.npmjs.com/package/inquirer) - Interactive prompts

---

## পরবর্তী পাঠ

এখন আমরা Node.js modules system শিখব।

**Next**: [৪. Node.js Modules সিস্টেম](./04-modules-system.md)
