# ১৯. Callbacks

> Asynchronous Programming-এ Callback Pattern এবং Error Handling

## বিষয়সূচি
- [Callbacks কী?](#callbacks-কী)
- [Callback Function Basics](#callback-function-basics)
- [Error-First Callbacks](#error-first-callbacks)
- [Asynchronous Callbacks](#asynchronous-callbacks)
- [Callback Hell](#callback-hell)
- [Pyramid of Doom](#pyramid-of-doom)
- [Callback Hell এড়ানোর উপায়](#callback-hell-এড়ানোর-উপায়)
- [Named Functions ব্যবহার করা](#named-functions-ব্যবহার-করা)
- [Callbacks Modularize করা](#callbacks-modularize-করা)
- [Practical Examples](#practical-examples)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Callbacks কী?

Callback হল একটি **function যা অন্য function-এর argument হিসেবে pass করা হয়** এবং পরে execute হয়।

### Simple Example

```javascript
// Callback function
function greet(name) {
  console.log(`Hello, ${name}!`);
}

// Higher-order function যা callback নেয়
function processUserInput(callback) {
  const name = 'John';
  callback(name); // Callback execute করা
}

processUserInput(greet);
// Output: Hello, John!
```

### Inline Callback

```javascript
// Callback inline define করা
processUserInput(function(name) {
  console.log(`Hello, ${name}!`);
});

// Arrow function দিয়ে
processUserInput((name) => {
  console.log(`Hello, ${name}!`);
});
```

---

## Callback Function Basics

### Synchronous Callbacks

Synchronous callbacks **তৎক্ষণাৎ execute** হয়।

```javascript
// Array methods synchronous callbacks ব্যবহার করে
const numbers = [1, 2, 3, 4, 5];

// forEach callback
numbers.forEach((num) => {
  console.log(num * 2);
});

// map callback
const doubled = numbers.map((num) => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter callback
const evenNumbers = numbers.filter((num) => num % 2 === 0);
console.log(evenNumbers); // [2, 4]
```

### Asynchronous Callbacks

Asynchronous callbacks **পরে execute** হয় (যখন operation complete হয়)।

```javascript
// setTimeout asynchronous callback ব্যবহার করে
console.log('Start');

setTimeout(() => {
  console.log('This runs after 2 seconds');
}, 2000);

console.log('End');

// Output:
// Start
// End
// This runs after 2 seconds
```

---

## Error-First Callbacks

Node.js-এ **Error-First Callback** pattern ব্যাপকভাবে ব্যবহৃত হয়। প্রথম parameter সবসময় error object।

### Error-First Pattern Structure

```javascript
function callback(error, result) {
  if (error) {
    // Error handle করা
    console.error('Error:', error);
    return;
  }
  
  // Success - result নিয়ে কাজ করা
  console.log('Success:', result);
}
```

### File System Example

```javascript
import fs from 'fs';

// Error-first callback
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error reading file:', err.message);
    return;
  }
  
  console.log('File content:', data);
});
```

### Custom Error-First Function

```javascript
// নিজের error-first callback function তৈরি করা
function divideAsync(a, b, callback) {
  // Async operation simulate করা
  setTimeout(() => {
    if (b === 0) {
      // Error পাঠানো
      callback(new Error('Division by zero'));
      return;
    }
    
    // Success - result পাঠানো
    callback(null, a / b);
  }, 1000);
}

// ব্যবহার
divideAsync(10, 2, (err, result) => {
  if (err) {
    console.error('Error:', err.message);
    return;
  }
  
  console.log('Result:', result); // 5
});

divideAsync(10, 0, (err, result) => {
  if (err) {
    console.error('Error:', err.message); // Error: Division by zero
    return;
  }
  
  console.log('Result:', result);
});
```

---

## Asynchronous Callbacks

Node.js-এ বেশিরভাগ async operations callbacks ব্যবহার করে।

### File Operations

```javascript
import fs from 'fs';

// File পড়া
fs.readFile('input.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Read error:', err);
    return;
  }
  
  console.log('Read successful:', data);
  
  // File লেখা
  fs.writeFile('output.txt', data.toUpperCase(), (err) => {
    if (err) {
      console.error('Write error:', err);
      return;
    }
    
    console.log('Write successful');
  });
});
```

### HTTP Requests

```javascript
import http from 'http';

// HTTP GET request
http.get('http://api.example.com/data', (res) => {
  let data = '';
  
  // Data chunks receive করা
  res.on('data', (chunk) => {
    data += chunk;
  });
  
  // Complete হলে callback
  res.on('end', () => {
    console.log('Response:', data);
  });
}).on('error', (err) => {
  console.error('Request error:', err);
});
```

### Database Operations

```javascript
// MongoDB example (conceptual)
function findUser(userId, callback) {
  db.collection('users').findOne({ _id: userId }, (err, user) => {
    if (err) {
      callback(err);
      return;
    }
    
    if (!user) {
      callback(new Error('User not found'));
      return;
    }
    
    callback(null, user);
  });
}

// ব্যবহার
findUser('12345', (err, user) => {
  if (err) {
    console.error('Error:', err.message);
    return;
  }
  
  console.log('User:', user.name);
});
```

---

## Callback Hell

**Callback Hell** (বা **Pyramid of Doom**) ঘটে যখন **multiple nested callbacks** থাকে। Code পড়তে এবং maintain করতে কঠিন হয়ে যায়।

### Callback Hell Example

```javascript
import fs from 'fs';

// ❌ Callback Hell - ভয়ানক nested structure
fs.readFile('file1.txt', 'utf8', (err1, data1) => {
  if (err1) {
    console.error('Error 1:', err1);
    return;
  }
  
  fs.readFile('file2.txt', 'utf8', (err2, data2) => {
    if (err2) {
      console.error('Error 2:', err2);
      return;
    }
    
    fs.readFile('file3.txt', 'utf8', (err3, data3) => {
      if (err3) {
        console.error('Error 3:', err3);
        return;
      }
      
      fs.writeFile('output.txt', data1 + data2 + data3, (err4) => {
        if (err4) {
          console.error('Error 4:', err4);
          return;
        }
        
        console.log('All files processed!');
      });
    });
  });
});
```

### সমস্যা

1. **Readability** - Code পড়তে কঠিন
2. **Maintainability** - Modify করা কঠিন
3. **Error Handling** - প্রতিটি level-এ error check করতে হয়
4. **Debugging** - Debug করা জটিল
5. **Code Reusability** - Code reuse করা কঠিন

---

## Pyramid of Doom

Pyramid of Doom হল callback hell-এর visual representation - code ডানদিকে "pyramid" shape নেয়।

### Visual Example

```javascript
// ❌ Pyramid of Doom
getData((dataA) => {
  getMoreData(dataA, (dataB) => {
    getMoreData(dataB, (dataC) => {
      getMoreData(dataC, (dataD) => {
        getMoreData(dataD, (dataE) => {
          // আরো nested হতে পারে...
          console.log(dataE);
        });
      });
    });
  });
});

/*
Visual structure:
getData(() => {
  getMoreData(() => {
    getMoreData(() => {
      getMoreData(() => {
        getMoreData(() => {
          // Pyramid shape →
        });
      });
    });
  });
});
*/
```

### Real-World Pyramid

```javascript
// ❌ Authentication flow with callbacks
function authenticateUser(username, password) {
  validateCredentials(username, password, (err, isValid) => {
    if (err || !isValid) return handleError(err);
    
    getUserData(username, (err, userData) => {
      if (err) return handleError(err);
      
      checkUserPermissions(userData.id, (err, permissions) => {
        if (err) return handleError(err);
        
        generateToken(userData, permissions, (err, token) => {
          if (err) return handleError(err);
          
          saveSession(token, (err, session) => {
            if (err) return handleError(err);
            
            sendWelcomeEmail(userData.email, (err, sent) => {
              if (err) return handleError(err);
              
              console.log('User authenticated successfully!');
            });
          });
        });
      });
    });
  });
}
```

---

## Callback Hell এড়ানোর উপায়

### Solution 1: Named Functions

Anonymous functions-এর বদলে named functions ব্যবহার করুন।

```javascript
import fs from 'fs';

// ✅ Named functions ব্যবহার করা
function handleFile1(err, data1) {
  if (err) {
    console.error('Error 1:', err);
    return;
  }
  
  fs.readFile('file2.txt', 'utf8', handleFile2.bind(null, data1));
}

function handleFile2(data1, err, data2) {
  if (err) {
    console.error('Error 2:', err);
    return;
  }
  
  fs.readFile('file3.txt', 'utf8', handleFile3.bind(null, data1, data2));
}

function handleFile3(data1, data2, err, data3) {
  if (err) {
    console.error('Error 3:', err);
    return;
  }
  
  const combined = data1 + data2 + data3;
  fs.writeFile('output.txt', combined, handleWrite);
}

function handleWrite(err) {
  if (err) {
    console.error('Error 4:', err);
    return;
  }
  
  console.log('All files processed!');
}

// Start the process
fs.readFile('file1.txt', 'utf8', handleFile1);
```

### Solution 2: Modularization

Callbacks আলাদা modules-এ organize করুন।

```javascript
// fileProcessor.js
import fs from 'fs/promises';

export async function readFiles() {
  try {
    const data1 = await fs.readFile('file1.txt', 'utf8');
    const data2 = await fs.readFile('file2.txt', 'utf8');
    const data3 = await fs.readFile('file3.txt', 'utf8');
    
    return data1 + data2 + data3;
  } catch (err) {
    throw new Error(`Failed to read files: ${err.message}`);
  }
}

export async function writeFile(data) {
  try {
    await fs.writeFile('output.txt', data);
    console.log('File written successfully');
  } catch (err) {
    throw new Error(`Failed to write file: ${err.message}`);
  }
}

// main.js
import { readFiles, writeFile } from './fileProcessor.js';

async function processFiles() {
  try {
    const combinedData = await readFiles();
    await writeFile(combinedData);
  } catch (err) {
    console.error('Error:', err.message);
  }
}

processFiles();
```

### Solution 3: Promises

Callbacks থেকে Promises-এ migrate করুন।

```javascript
import fs from 'fs/promises';

// ✅ Promise chain - much cleaner
fs.readFile('file1.txt', 'utf8')
  .then((data1) => {
    return fs.readFile('file2.txt', 'utf8').then((data2) => {
      return { data1, data2 };
    });
  })
  .then(({ data1, data2 }) => {
    return fs.readFile('file3.txt', 'utf8').then((data3) => {
      return data1 + data2 + data3;
    });
  })
  .then((combined) => {
    return fs.writeFile('output.txt', combined);
  })
  .then(() => {
    console.log('All files processed!');
  })
  .catch((err) => {
    console.error('Error:', err);
  });
```

### Solution 4: Async/Await

সবচেয়ে clean solution - async/await ব্যবহার করুন।

```javascript
import fs from 'fs/promises';

// ✅ Async/await - সবচেয়ে readable
async function processFiles() {
  try {
    const data1 = await fs.readFile('file1.txt', 'utf8');
    const data2 = await fs.readFile('file2.txt', 'utf8');
    const data3 = await fs.readFile('file3.txt', 'utf8');
    
    const combined = data1 + data2 + data3;
    await fs.writeFile('output.txt', combined);
    
    console.log('All files processed!');
  } catch (err) {
    console.error('Error:', err);
  }
}

processFiles();
```

---

## Named Functions ব্যবহার করা

Named functions callback hell কমাতে সাহায্য করে।

### Anonymous vs Named

```javascript
// ❌ Anonymous callbacks - nested এবং hard to debug
setTimeout(() => {
  console.log('Step 1');
  setTimeout(() => {
    console.log('Step 2');
    setTimeout(() => {
      console.log('Step 3');
    }, 1000);
  }, 1000);
}, 1000);

// ✅ Named functions - flat এবং readable
function step1() {
  console.log('Step 1');
  setTimeout(step2, 1000);
}

function step2() {
  console.log('Step 2');
  setTimeout(step3, 1000);
}

function step3() {
  console.log('Step 3');
}

setTimeout(step1, 1000);
```

### Error Stack Traces

Named functions debugging-এ সাহায্য করে:

```javascript
// ❌ Anonymous function - poor error message
setTimeout(() => {
  throw new Error('Something went wrong');
}, 1000);
// Error stack: "at Timeout._onTimeout (anonymous)"

// ✅ Named function - clear error message
function handleTimeout() {
  throw new Error('Something went wrong');
}

setTimeout(handleTimeout, 1000);
// Error stack: "at Timeout._onTimeout (handleTimeout)"
```

---

## Callbacks Modularize করা

Large callbacks আলাদা modules-এ ভাগ করুন।

### Before Modularization

```javascript
// ❌ Everything in one file
import fs from 'fs';
import http from 'http';

function processRequest(req, res) {
  fs.readFile('data.json', 'utf8', (err, fileData) => {
    if (err) {
      res.writeHead(500);
      res.end('Error reading file');
      return;
    }
    
    const data = JSON.parse(fileData);
    
    http.get('http://api.example.com/validate', (apiRes) => {
      let apiData = '';
      
      apiRes.on('data', (chunk) => {
        apiData += chunk;
      });
      
      apiRes.on('end', () => {
        const validated = JSON.parse(apiData);
        
        if (validated.success) {
          fs.writeFile('log.txt', 'Success', (err) => {
            if (err) {
              res.writeHead(500);
              res.end('Error writing log');
              return;
            }
            
            res.writeHead(200);
            res.end(JSON.stringify(data));
          });
        }
      });
    });
  });
}
```

### After Modularization

```javascript
// ✅ fileService.js
import fs from 'fs/promises';

export async function readData() {
  const data = await fs.readFile('data.json', 'utf8');
  return JSON.parse(data);
}

export async function writeLog(message) {
  await fs.writeFile('log.txt', message);
}

// ✅ apiService.js
export async function validateData() {
  const response = await fetch('http://api.example.com/validate');
  return response.json();
}

// ✅ requestHandler.js
import { readData, writeLog } from './fileService.js';
import { validateData } from './apiService.js';

export async function processRequest(req, res) {
  try {
    const data = await readData();
    const validated = await validateData();
    
    if (validated.success) {
      await writeLog('Success');
      res.writeHead(200);
      res.end(JSON.stringify(data));
    } else {
      res.writeHead(400);
      res.end('Validation failed');
    }
  } catch (err) {
    res.writeHead(500);
    res.end('Internal server error');
  }
}
```

---

## Practical Examples

### Example 1: Sequential File Processing

```javascript
import fs from 'fs';

// Sequential file reading with callbacks
function readFilesSequentially(files, callback) {
  const results = [];
  let index = 0;
  
  function readNext() {
    if (index >= files.length) {
      callback(null, results);
      return;
    }
    
    const file = files[index];
    
    fs.readFile(file, 'utf8', (err, data) => {
      if (err) {
        callback(err);
        return;
      }
      
      results.push(data);
      index++;
      readNext(); // Next file পড়া
    });
  }
  
  readNext();
}

// ব্যবহার
const files = ['file1.txt', 'file2.txt', 'file3.txt'];

readFilesSequentially(files, (err, results) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  
  console.log('All files read:');
  results.forEach((content, index) => {
    console.log(`File ${index + 1}:`, content);
  });
});
```

### Example 2: Parallel Operations with Callbacks

```javascript
import fs from 'fs';

// Parallel file reading
function readFilesParallel(files, callback) {
  const results = [];
  let completed = 0;
  let hasError = false;
  
  files.forEach((file, index) => {
    fs.readFile(file, 'utf8', (err, data) => {
      if (hasError) return;
      
      if (err) {
        hasError = true;
        callback(err);
        return;
      }
      
      results[index] = data;
      completed++;
      
      if (completed === files.length) {
        callback(null, results);
      }
    });
  });
}

// ব্যবহার
const files = ['file1.txt', 'file2.txt', 'file3.txt'];

readFilesParallel(files, (err, results) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  
  console.log('All files read in parallel:');
  results.forEach((content, index) => {
    console.log(`File ${index + 1}:`, content);
  });
});
```

### Example 3: Retry Logic with Callbacks

```javascript
// Retry mechanism
function retryOperation(operation, maxRetries, callback) {
  let attempt = 0;
  
  function tryOperation() {
    attempt++;
    
    operation((err, result) => {
      if (!err) {
        callback(null, result);
        return;
      }
      
      if (attempt >= maxRetries) {
        callback(new Error(`Failed after ${maxRetries} attempts: ${err.message}`));
        return;
      }
      
      console.log(`Attempt ${attempt} failed, retrying...`);
      setTimeout(tryOperation, 1000 * attempt); // Exponential backoff
    });
  }
  
  tryOperation();
}

// ব্যবহার
function unreliableOperation(callback) {
  const random = Math.random();
  
  setTimeout(() => {
    if (random < 0.7) {
      callback(new Error('Operation failed'));
    } else {
      callback(null, 'Success!');
    }
  }, 100);
}

retryOperation(unreliableOperation, 5, (err, result) => {
  if (err) {
    console.error('Final error:', err.message);
    return;
  }
  
  console.log('Result:', result);
});
```

---

## Best Practices

### ✅ DO: Error-First Pattern অনুসরণ করুন

```javascript
// ✅ সঠিক: Error first parameter
function readConfig(callback) {
  fs.readFile('config.json', 'utf8', (err, data) => {
    if (err) {
      callback(err); // Error first
      return;
    }
    
    try {
      const config = JSON.parse(data);
      callback(null, config); // null for error, then result
    } catch (parseErr) {
      callback(parseErr);
    }
  });
}
```

### ✅ DO: Early Return ব্যবহার করুন

```javascript
// ✅ ভালো: Early return
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return; // Early return
  }
  
  console.log(data);
});

// ❌ এড়িয়ে চলুন: Nested if
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (!err) {
    console.log(data);
  } else {
    console.error(err);
  }
});
```

### ✅ DO: Callback শুধু একবার Call করুন

```javascript
// ✅ সঠিক: Callback একবার call
function processData(data, callback) {
  if (!data) {
    callback(new Error('No data'));
    return; // return দিয়ে ensure করা
  }
  
  callback(null, data.toUpperCase());
}

// ❌ ভুল: Multiple callback calls
function processDataWrong(data, callback) {
  if (!data) {
    callback(new Error('No data'));
    // return নেই - callback আবার call হতে পারে
  }
  
  callback(null, data.toUpperCase()); // Danger!
}
```

### ✅ DO: Named Functions ব্যবহার করুন

```javascript
// ✅ ভালো: Named functions
function handleFileRead(err, data) {
  if (err) {
    console.error(err);
    return;
  }
  
  console.log(data);
}

fs.readFile('file.txt', 'utf8', handleFileRead);
```

---

## Common Mistakes

### ❌ Mistake 1: Callback Multiple Times Call করা

```javascript
// ❌ ভুল: Callback দুইবার call হতে পারে
function fetchData(callback) {
  if (someCondition) {
    callback(new Error('Failed'));
    // return নেই!
  }
  
  callback(null, data); // এখানেও call হবে
}

// ✅ সঠিক: return দিয়ে ensure করা
function fetchData(callback) {
  if (someCondition) {
    callback(new Error('Failed'));
    return; // Prevent further execution
  }
  
  callback(null, data);
}
```

### ❌ Mistake 2: Error Handling না করা

```javascript
// ❌ ভুল: Error check নেই
fs.readFile('file.txt', 'utf8', (err, data) => {
  console.log(data); // err থাকলে crash হবে
});

// ✅ সঠিক: Error handling
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  
  console.log(data);
});
```

### ❌ Mistake 3: Synchronous Exceptions Handle না করা

```javascript
// ❌ ভুল: Synchronous error handle নেই
function parseJSON(jsonString, callback) {
  const data = JSON.parse(jsonString); // May throw error
  callback(null, data);
}

// ✅ সঠিক: try-catch ব্যবহার
function parseJSON(jsonString, callback) {
  try {
    const data = JSON.parse(jsonString);
    callback(null, data);
  } catch (err) {
    callback(err);
  }
}
```

### ❌ Mistake 4: Pyramid of Doom

```javascript
// ❌ ভুল: Deeply nested
doSomething((err, result1) => {
  doSomethingElse(result1, (err, result2) => {
    doAnotherThing(result2, (err, result3) => {
      doFinalThing(result3, (err, result4) => {
        console.log(result4);
      });
    });
  });
});

// ✅ সঠিক: Promises বা async/await ব্যবহার করুন
async function processAll() {
  try {
    const result1 = await doSomething();
    const result2 = await doSomethingElse(result1);
    const result3 = await doAnotherThing(result2);
    const result4 = await doFinalThing(result3);
    console.log(result4);
  } catch (err) {
    console.error(err);
  }
}
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Callbacks** - Function as argument pattern
2. **Error-First Pattern** - Node.js standard (err, result)
3. **Synchronous vs Asynchronous Callbacks** - পার্থক্য
4. **Callback Hell** - Nested callbacks-এর সমস্যা
5. **Pyramid of Doom** - Code readability issue
6. **Solutions** - Named functions, modularization, Promises, async/await
7. **Best Practices** - Error handling, early return, single callback call

### মূল Points

- ✅ Error-first callback convention follow করুন
- ✅ সবসময় error handling যুক্ত করুন
- ✅ Callback একবারই call করুন
- ✅ Named functions ব্যবহার করে readability বাড়ান
- ✅ Deep nesting এড়িয়ে চলুন
- ✅ Modern code-এ Promises বা async/await prefer করুন

### পরবর্তী Steps

Callbacks ভালো foundation, কিন্তু modern Node.js development-এ **Promises** এবং **async/await** ব্যবহার করা উচিত। পরবর্তী lessons-এ এগুলো শিখবো।

---

**পরবর্তী Lesson**: [২০. Promises](./20-promises.md) - Modern Asynchronous Pattern

**আগের Lesson**: [১৮. Understanding Async JavaScript](./18-understanding-async.md)

---

## References

- [Node.js Error Handling Best Practices](https://nodejs.org/en/docs/guides/error-handling/)
- [Callback Hell](http://callbackhell.com/)
- [MDN: Callback Function](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)
