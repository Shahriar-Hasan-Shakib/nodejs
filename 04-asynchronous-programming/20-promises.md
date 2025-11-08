# ২০. Promises

> Modern Asynchronous Programming Pattern

## বিষয়সূচি
- [Promises পরিচিতি](#promises-পরিচিতি)
- [Promise States](#promise-states)
- [Promises তৈরি করা](#promises-তৈরি-করা)
- [then() এবং catch()](#then-এবং-catch)
- [finally()](#finally)
- [Promise Chaining](#promise-chaining)
- [Error Handling](#error-handling)
- [Promise.all()](#promiseall)
- [Promise.race()](#promiserace)
- [Promise.allSettled()](#promiseallsettled)
- [Promise.any()](#promiseany)
- [Callbacks থেকে Promises এ রূপান্তর](#callbacks-থেকে-promises-এ-রূপান্তর)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Promises পরিচিতি

Promise হল একটি **object যা asynchronous operation-এর eventual result represent করে**। এটি callback hell থেকে মুক্তি দেয় এবং code আরো readable করে।

**কেন Promises?**
- ✅ Callback hell এড়ানো যায়
- ✅ Better error handling
- ✅ Chainable operations
- ✅ Cleaner, more readable code

### Callback vs Promise

```javascript
// ❌ Callback approach
import fs from 'fs';

fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(data);
});

// ✅ Promise approach
import fs from 'fs/promises';

fs.readFile('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

---

## Promise States

একটি Promise তিনটি state-এর একটিতে থাকতে পারে:

```
┌─────────────┐
│   Pending   │  ← Initial state
└──────┬──────┘
       │
       ├──────────────┬──────────────┐
       │              │              │
       ▼              ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│Fulfilled │   │ Rejected │   │ Settled  │
│(Success) │   │ (Error)  │   │(Generic) │
└──────────┘   └──────────┘   └──────────┘
```

### 1. Pending (অপেক্ষমাণ)

Promise তৈরি হয়েছে কিন্তু এখনো complete হয়নি।

```javascript
const promise = new Promise((resolve, reject) => {
  // এখনো কিছু হয়নি
});

console.log(promise); // Promise { <pending> }
```

### 2. Fulfilled (সফল)

Operation সফলভাবে complete হয়েছে।

```javascript
const promise = Promise.resolve('Success!');
console.log(promise); // Promise { 'Success!' }
```

### 3. Rejected (ব্যর্থ)

Operation ব্যর্থ হয়েছে বা error হয়েছে।

```javascript
const promise = Promise.reject(new Error('Failed!'));
console.log(promise); // Promise { <rejected> Error: Failed! }
```

---

## Promises তৈরি করা

### Basic Promise Creation

```javascript
// Promise তৈরি করা
const myPromise = new Promise((resolve, reject) => {
  // Asynchronous operation
  const success = true;
  
  if (success) {
    resolve('Operation successful!'); // Fulfill করা
  } else {
    reject(new Error('Operation failed!')); // Reject করা
  }
});

// Promise use করা
myPromise
  .then(result => console.log(result)) // Success case
  .catch(error => console.error(error)); // Error case
```

### Async Operation Example

```javascript
// Simulating async operation
function fetchUserData(userId) {
  return new Promise((resolve, reject) => {
    // Simulate API call with setTimeout
    setTimeout(() => {
      if (userId > 0) {
        resolve({
          id: userId,
          name: 'John Doe',
          email: 'john@example.com'
        });
      } else {
        reject(new Error('Invalid user ID'));
      }
    }, 1000);
  });
}

// ব্যবহার
fetchUserData(1)
  .then(user => {
    console.log('User:', user);
  })
  .catch(error => {
    console.error('Error:', error.message);
  });
```

### Promise.resolve() এবং Promise.reject()

Already resolved/rejected promise তৈরি করা:

```javascript
// Immediately resolved
const resolved = Promise.resolve('Success');
resolved.then(value => console.log(value)); // 'Success'

// Immediately rejected
const rejected = Promise.reject(new Error('Failed'));
rejected.catch(err => console.error(err.message)); // 'Failed'

// Converting value to Promise
const valuePromise = Promise.resolve(42);
valuePromise.then(val => console.log(val)); // 42
```

---

## then() এবং catch()

### then() Method

`then()` fulfilled promise handle করে।

```javascript
const promise = Promise.resolve('Hello');

promise.then(value => {
  console.log(value); // 'Hello'
  return value.toUpperCase();
}).then(upperValue => {
  console.log(upperValue); // 'HELLO'
});
```

### then() এর দুটি Parameter

```javascript
promise.then(
  // Success callback
  value => {
    console.log('Success:', value);
  },
  // Error callback (optional)
  error => {
    console.error('Error:', error);
  }
);
```

### catch() Method

`catch()` rejected promise handle করে।

```javascript
const promise = Promise.reject(new Error('Something went wrong'));

promise.catch(error => {
  console.error('Caught error:', error.message);
});

// catch() হল then(null, errorHandler) এর shorthand
promise.then(null, error => {
  console.error('Error:', error.message);
});
```

### Chaining then() and catch()

```javascript
fetchUserData(1)
  .then(user => {
    console.log('User found:', user.name);
    return user.id;
  })
  .then(userId => {
    console.log('User ID:', userId);
    return fetchUserPosts(userId);
  })
  .then(posts => {
    console.log('Posts:', posts);
  })
  .catch(error => {
    console.error('Error in chain:', error.message);
  });
```

---

## finally()

`finally()` Promise resolved বা rejected যেভাবেই হোক না কেন, **সবসময় execute হয়**। Cleanup operations-এর জন্য ideal।

```javascript
function fetchData() {
  showLoadingSpinner(); // Loading start
  
  return fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => {
      console.log('Data:', data);
      return data;
    })
    .catch(error => {
      console.error('Error:', error);
      throw error;
    })
    .finally(() => {
      hideLoadingSpinner(); // Loading end (সবসময় চলবে)
    });
}
```

### finally() Characteristics

```javascript
Promise.resolve('Success')
  .finally(() => {
    console.log('Finally block');
    // Return value ignored হয়
    return 'This is ignored';
  })
  .then(value => {
    console.log('Value:', value); // 'Success' (original value)
  });

Promise.reject(new Error('Failed'))
  .finally(() => {
    console.log('Cleanup');
  })
  .catch(err => {
    console.error('Error:', err.message); // 'Failed'
  });
```

---

## Promise Chaining

Promise chaining multiple async operations sequential করতে পারে।

### Basic Chaining

```javascript
// Sequential operations
Promise.resolve(1)
  .then(value => {
    console.log(value); // 1
    return value + 1;
  })
  .then(value => {
    console.log(value); // 2
    return value + 1;
  })
  .then(value => {
    console.log(value); // 3
  });
```

### Real-World Example

```javascript
import fs from 'fs/promises';

// Sequential file processing
fs.readFile('input.txt', 'utf8')
  .then(data => {
    console.log('File read');
    // Transform data
    return data.toUpperCase();
  })
  .then(transformedData => {
    console.log('Data transformed');
    // Write to new file
    return fs.writeFile('output.txt', transformedData);
  })
  .then(() => {
    console.log('File written');
    // Read the written file to verify
    return fs.readFile('output.txt', 'utf8');
  })
  .then(verifyData => {
    console.log('Verification:', verifyData);
  })
  .catch(error => {
    console.error('Error in chain:', error);
  });
```

### Returning Promises in Chain

```javascript
function step1() {
  return new Promise(resolve => {
    setTimeout(() => {
      console.log('Step 1 complete');
      resolve('Result 1');
    }, 1000);
  });
}

function step2(data) {
  return new Promise(resolve => {
    setTimeout(() => {
      console.log('Step 2 complete with:', data);
      resolve('Result 2');
    }, 1000);
  });
}

function step3(data) {
  return new Promise(resolve => {
    setTimeout(() => {
      console.log('Step 3 complete with:', data);
      resolve('Final Result');
    }, 1000);
  });
}

// Chaining promises
step1()
  .then(result1 => step2(result1))
  .then(result2 => step3(result2))
  .then(finalResult => {
    console.log('All steps complete:', finalResult);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

---

## Error Handling

Promises error handling callbacks থেকে অনেক better।

### Single catch() for Multiple then()

```javascript
fetchUser()
  .then(user => {
    // Error এখানে throw হলে
    if (!user.isActive) {
      throw new Error('User is inactive');
    }
    return user;
  })
  .then(user => {
    // অথবা এখানে throw হলে
    return fetchUserProfile(user.id);
  })
  .then(profile => {
    // অথবা এখানে throw হলে
    return processProfile(profile);
  })
  .catch(error => {
    // সব errors এখানে handle হবে
    console.error('Error caught:', error.message);
  });
```

### Multiple catch() Blocks

```javascript
fetchUser()
  .then(user => {
    return validateUser(user);
  })
  .catch(error => {
    console.error('Validation error:', error);
    // Error recover করা
    return getDefaultUser();
  })
  .then(user => {
    return processUser(user);
  })
  .catch(error => {
    console.error('Processing error:', error);
    throw error; // Re-throw
  })
  .catch(error => {
    console.error('Final error handler:', error);
  });
```

### Error Propagation

```javascript
function fetchData() {
  return Promise.resolve('data')
    .then(data => {
      throw new Error('Processing failed');
    });
}

fetchData()
  .then(result => {
    console.log('This will not run');
  })
  .catch(error => {
    console.error('Caught:', error.message); // 'Processing failed'
  });
```

---

## Promise.all()

`Promise.all()` **সব promises complete হওয়া পর্যন্ত অপেক্ষা করে**। একটি fail হলে পুরোটা reject হয়।

### Basic Usage

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.resolve(2);
const promise3 = Promise.resolve(3);

Promise.all([promise1, promise2, promise3])
  .then(results => {
    console.log(results); // [1, 2, 3]
  });
```

### Parallel File Reading

```javascript
import fs from 'fs/promises';

const files = ['file1.txt', 'file2.txt', 'file3.txt'];

// Parallel read করা
const readPromises = files.map(file => fs.readFile(file, 'utf8'));

Promise.all(readPromises)
  .then(contents => {
    console.log('All files read:');
    contents.forEach((content, index) => {
      console.log(`File ${index + 1}:`, content);
    });
  })
  .catch(error => {
    console.error('Error reading files:', error);
  });
```

### API Calls in Parallel

```javascript
async function fetchMultipleUsers() {
  const userIds = [1, 2, 3, 4, 5];
  
  const promises = userIds.map(id => 
    fetch(`https://api.example.com/users/${id}`)
      .then(res => res.json())
  );
  
  try {
    const users = await Promise.all(promises);
    console.log('All users:', users);
  } catch (error) {
    console.error('Failed to fetch users:', error);
  }
}
```

### Fail-Fast Behavior

```javascript
const promises = [
  Promise.resolve('Success 1'),
  Promise.reject(new Error('Failed!')), // এটি fail করবে
  Promise.resolve('Success 3') // এটি execute হবে কিন্তু result ignored
];

Promise.all(promises)
  .then(results => {
    console.log('This will not run');
  })
  .catch(error => {
    console.error('Promise.all failed:', error.message); // 'Failed!'
  });
```

---

## Promise.race()

`Promise.race()` **প্রথম যে promise settle হয় সেটি return করে** (fulfill বা reject যেটাই হোক)।

### Basic Usage

```javascript
const promise1 = new Promise(resolve => setTimeout(() => resolve('First'), 1000));
const promise2 = new Promise(resolve => setTimeout(() => resolve('Second'), 500));

Promise.race([promise1, promise2])
  .then(result => {
    console.log('Winner:', result); // 'Second' (faster)
  });
```

### Timeout Pattern

```javascript
function fetchWithTimeout(url, timeout = 5000) {
  const fetchPromise = fetch(url);
  
  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => {
      reject(new Error('Request timeout'));
    }, timeout);
  });
  
  return Promise.race([fetchPromise, timeoutPromise]);
}

// ব্যবহার
fetchWithTimeout('https://api.example.com/slow', 3000)
  .then(response => response.json())
  .then(data => console.log('Data:', data))
  .catch(error => console.error('Error:', error.message));
```

### First Successful Response

```javascript
// Multiple API endpoints - যেকোনো একটি থেকে data পাওয়া
const endpoints = [
  'https://api1.example.com/data',
  'https://api2.example.com/data',
  'https://api3.example.com/data'
];

Promise.race(endpoints.map(url => fetch(url)))
  .then(response => response.json())
  .then(data => {
    console.log('First response:', data);
  })
  .catch(error => {
    console.error('All endpoints failed:', error);
  });
```

---

## Promise.allSettled()

`Promise.allSettled()` **সব promises complete হওয়া পর্যন্ত অপেক্ষা করে** এবং সব results return করে (success বা failure যাই হোক)।

### Basic Usage

```javascript
const promises = [
  Promise.resolve('Success 1'),
  Promise.reject(new Error('Failed')),
  Promise.resolve('Success 2')
];

Promise.allSettled(promises)
  .then(results => {
    console.log(results);
    /*
    [
      { status: 'fulfilled', value: 'Success 1' },
      { status: 'rejected', reason: Error: Failed },
      { status: 'fulfilled', value: 'Success 2' }
    ]
    */
  });
```

### Processing All Results

```javascript
import fs from 'fs/promises';

const files = ['file1.txt', 'missing.txt', 'file3.txt'];

const promises = files.map(file => 
  fs.readFile(file, 'utf8')
    .then(content => ({ file, content }))
);

Promise.allSettled(promises)
  .then(results => {
    results.forEach((result, index) => {
      if (result.status === 'fulfilled') {
        console.log(`✅ ${files[index]}:`, result.value.content);
      } else {
        console.error(`❌ ${files[index]}:`, result.reason.message);
      }
    });
  });
```

### API Health Check

```javascript
async function checkAPIsHealth() {
  const apis = [
    'https://api1.example.com/health',
    'https://api2.example.com/health',
    'https://api3.example.com/health'
  ];
  
  const promises = apis.map(url =>
    fetch(url)
      .then(res => ({ url, status: res.status }))
  );
  
  const results = await Promise.allSettled(promises);
  
  results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
      console.log(`✅ ${apis[index]}: OK`);
    } else {
      console.error(`❌ ${apis[index]}: Failed`);
    }
  });
}
```

---

## Promise.any()

`Promise.any()` **প্রথম fulfilled promise return করে**। সব reject হলেই error throw করে।

### Basic Usage

```javascript
const promises = [
  Promise.reject(new Error('Error 1')),
  Promise.resolve('Success!'),
  Promise.reject(new Error('Error 2'))
];

Promise.any(promises)
  .then(result => {
    console.log('First success:', result); // 'Success!'
  })
  .catch(error => {
    console.error('All failed:', error);
  });
```

### Fallback API Pattern

```javascript
// Primary, secondary, tertiary APIs
async function fetchDataWithFallback() {
  const apis = [
    fetch('https://primary-api.com/data'),
    fetch('https://secondary-api.com/data'),
    fetch('https://tertiary-api.com/data')
  ];
  
  try {
    const response = await Promise.any(apis);
    const data = await response.json();
    console.log('Data from first successful API:', data);
  } catch (error) {
    console.error('All APIs failed:', error);
  }
}
```

### All Rejected Case

```javascript
const promises = [
  Promise.reject(new Error('Error 1')),
  Promise.reject(new Error('Error 2')),
  Promise.reject(new Error('Error 3'))
];

Promise.any(promises)
  .catch(error => {
    console.error('Type:', error.name); // 'AggregateError'
    console.error('Errors:', error.errors); // Array of all errors
  });
```

---

## Callbacks থেকে Promises এ রূপান্তর

### util.promisify() ব্যবহার করা

```javascript
import { promisify } from 'util';
import fs from 'fs';

// Callback-based function
const readFileCallback = fs.readFile;

// Promise-based version
const readFilePromise = promisify(readFileCallback);

// ব্যবহার
readFilePromise('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### Manual Conversion

```javascript
// Callback function
function getUser(id, callback) {
  setTimeout(() => {
    if (id > 0) {
      callback(null, { id, name: 'John' });
    } else {
      callback(new Error('Invalid ID'));
    }
  }, 1000);
}

// Promise wrapper
function getUserPromise(id) {
  return new Promise((resolve, reject) => {
    getUser(id, (err, user) => {
      if (err) {
        reject(err);
      } else {
        resolve(user);
      }
    });
  });
}

// ব্যবহার
getUserPromise(1)
  .then(user => console.log('User:', user))
  .catch(err => console.error('Error:', err));
```

### fs/promises Module

Node.js built-in promise-based fs module:

```javascript
// ❌ Old way (callbacks)
import fs from 'fs';

fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});

// ✅ New way (promises)
import fs from 'fs/promises';

fs.readFile('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// ✅ Even better (async/await)
try {
  const data = await fs.readFile('file.txt', 'utf8');
  console.log(data);
} catch (err) {
  console.error(err);
}
```

---

## Best Practices

### ✅ DO: সবসময় Error Handle করুন

```javascript
// ✅ ভালো
fetchData()
  .then(data => console.log(data))
  .catch(err => console.error(err));

// ❌ এড়িয়ে চলুন: Unhandled rejection
fetchData()
  .then(data => console.log(data));
  // No catch() - dangerous!
```

### ✅ DO: Promise.all() Parallel Operations-এর জন্য

```javascript
// ✅ ভালো: Parallel (fast)
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
]);

// ❌ এড়িয়ে চলুন: Sequential (slow)
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

### ✅ DO: Return Promises in Chains

```javascript
// ✅ সঠিক
fetchUser()
  .then(user => {
    return fetchUserPosts(user.id); // Return promise
  })
  .then(posts => {
    console.log(posts);
  });

// ❌ ভুল: Promise return না করা
fetchUser()
  .then(user => {
    fetchUserPosts(user.id); // Missing return!
  })
  .then(posts => {
    console.log(posts); // undefined
  });
```

### ✅ DO: finally() Cleanup-এর জন্য

```javascript
// ✅ ভালো
showLoader();

fetchData()
  .then(data => processData(data))
  .catch(err => handleError(err))
  .finally(() => {
    hideLoader(); // Always runs
  });
```

---

## Common Mistakes

### ❌ Mistake 1: Nested Promises (Promise Hell)

```javascript
// ❌ ভুল: Callback hell-এর মতো
fetchUser()
  .then(user => {
    fetchPosts(user.id)
      .then(posts => {
        fetchComments(posts[0].id)
          .then(comments => {
            console.log(comments);
          });
      });
  });

// ✅ সঠিক: Flat chain
fetchUser()
  .then(user => fetchPosts(user.id))
  .then(posts => fetchComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(err => console.error(err));
```

### ❌ Mistake 2: Forgetting to Return

```javascript
// ❌ ভুল
getData()
  .then(data => {
    processData(data); // Missing return!
  })
  .then(result => {
    console.log(result); // undefined
  });

// ✅ সঠিক
getData()
  .then(data => {
    return processData(data); // Return promise
  })
  .then(result => {
    console.log(result); // Correct value
  });
```

### ❌ Mistake 3: Not Handling Errors

```javascript
// ❌ ভুল: No error handling
Promise.resolve()
  .then(() => {
    throw new Error('Oops');
  });
// Unhandled rejection!

// ✅ সঠিক
Promise.resolve()
  .then(() => {
    throw new Error('Oops');
  })
  .catch(err => {
    console.error('Caught:', err.message);
  });
```

### ❌ Mistake 4: Mixing Promises and Callbacks

```javascript
// ❌ ভুল: Mixing patterns
function fetchData() {
  return new Promise((resolve) => {
    getData((err, data) => {
      if (err) throw err; // Wrong!
      resolve(data);
    });
  });
}

// ✅ সঠিক: Proper error handling
function fetchData() {
  return new Promise((resolve, reject) => {
    getData((err, data) => {
      if (err) {
        reject(err); // Proper rejection
        return;
      }
      resolve(data);
    });
  });
}
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Promise Basics** - States, creation, usage
2. **then/catch/finally** - Handling results এবং errors
3. **Promise Chaining** - Sequential async operations
4. **Error Handling** - Better than callbacks
5. **Promise.all()** - Parallel operations
6. **Promise.race()** - First to complete
7. **Promise.allSettled()** - All results regardless of status
8. **Promise.any()** - First successful result
9. **Callback Conversion** - util.promisify() ব্যবহার

### মূল Points

- ✅ Promises callback hell solve করে
- ✅ Better error handling mechanism
- ✅ Chainable এবং composable
- ✅ Built-in methods parallel operations-এর জন্য
- ✅ Modern Node.js APIs Promise-based

---

**পরবর্তী Lesson**: [২১. Async/Await](./21-async-await.md) - Promises-এর সবচেয়ে clean syntax

**আগের Lesson**: [১৯. Callbacks](./19-callbacks.md)

---

## References

- [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [Node.js Promises](https://nodejs.org/api/promises.html)
- [JavaScript.info: Promises](https://javascript.info/promise-basics)
