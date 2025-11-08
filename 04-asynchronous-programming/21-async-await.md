# ২১. Async/Await

> Modern এবং Clean Asynchronous Programming Syntax

## বিষয়সূচি
- [Async/Await পরিচিতি](#asyncawait-পরিচিতি)
- [async Functions](#async-functions)
- [await Keyword](#await-keyword)
- [Error Handling with try-catch](#error-handling-with-try-catch)
- [Async/Await বনাম Promises](#asyncawait-বনাম-promises)
- [Parallel Execution](#parallel-execution)
- [Sequential বনাম Concurrent](#sequential-বনাম-concurrent)
- [Top-Level Await](#top-level-await)
- [Common Async Patterns](#common-async-patterns)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Async/Await পরিচিতি

**Async/Await** হল Promises-এর উপর built একটি **syntactic sugar** যা asynchronous code synchronous-এর মতো দেখতে এবং লিখতে সাহায্য করে।

**কেন Async/Await?**
- ✅ Synchronous code-এর মতো readable
- ✅ Promise chaining থেকে cleaner
- ✅ Better error handling (try-catch)
- ✅ Debugging সহজ

### Promise vs Async/Await

```javascript
// ❌ Promise chaining
function getUser() {
  return fetch('https://api.example.com/user')
    .then(response => response.json())
    .then(user => {
      return fetch(`https://api.example.com/posts/${user.id}`);
    })
    .then(response => response.json())
    .then(posts => {
      console.log('Posts:', posts);
      return posts;
    })
    .catch(error => {
      console.error('Error:', error);
    });
}

// ✅ Async/Await - much cleaner
async function getUser() {
  try {
    const userResponse = await fetch('https://api.example.com/user');
    const user = await userResponse.json();
    
    const postsResponse = await fetch(`https://api.example.com/posts/${user.id}`);
    const posts = await postsResponse.json();
    
    console.log('Posts:', posts);
    return posts;
  } catch (error) {
    console.error('Error:', error);
  }
}
```

---

## async Functions

`async` keyword একটি function-কে **asynchronous** করে দেয় এবং সবসময় একটি **Promise return** করে।

### Basic async Function

```javascript
// async function declaration
async function myFunction() {
  return 'Hello';
}

// এটি একটি Promise return করে
console.log(myFunction()); // Promise { 'Hello' }

// Value পেতে then() ব্যবহার করুন
myFunction().then(value => {
  console.log(value); // 'Hello'
});
```

### Different Ways to Define async Functions

```javascript
// 1. Function declaration
async function getData() {
  return 'data';
}

// 2. Function expression
const getData = async function() {
  return 'data';
};

// 3. Arrow function
const getData = async () => {
  return 'data';
};

// 4. Method in object
const obj = {
  async getData() {
    return 'data';
  }
};

// 5. Class method
class MyClass {
  async getData() {
    return 'data';
  }
}
```

### Automatic Promise Wrapping

```javascript
async function example1() {
  return 'Hello'; // Automatically wrapped in Promise
}

// Equivalent to:
function example2() {
  return Promise.resolve('Hello');
}

// Both return Promise { 'Hello' }
console.log(await example1()); // 'Hello'
console.log(await example2()); // 'Hello'
```

---

## await Keyword

`await` keyword **শুধুমাত্র async functions-এর ভিতরে** ব্যবহার করা যায়। এটি Promise resolve হওয়া পর্যন্ত অপেক্ষা করে।

### Basic await Usage

```javascript
async function fetchData() {
  // await Promise resolve হওয়া পর্যন্ত অপেক্ষা করে
  const result = await Promise.resolve('Data received');
  console.log(result); // 'Data received'
  return result;
}

fetchData();
```

### File Reading with await

```javascript
import fs from 'fs/promises';

async function readFile() {
  try {
    // await file read complete হওয়া পর্যন্ত wait করে
    const data = await fs.readFile('file.txt', 'utf8');
    console.log('File content:', data);
    return data;
  } catch (error) {
    console.error('Error reading file:', error);
  }
}

readFile();
```

### Multiple await Statements

```javascript
import fs from 'fs/promises';

async function processFiles() {
  // Sequential execution
  const file1 = await fs.readFile('file1.txt', 'utf8');
  console.log('File 1 read');
  
  const file2 = await fs.readFile('file2.txt', 'utf8');
  console.log('File 2 read');
  
  const file3 = await fs.readFile('file3.txt', 'utf8');
  console.log('File 3 read');
  
  return file1 + file2 + file3;
}
```

### await Any Promise

```javascript
async function example() {
  // Fetch API
  const response = await fetch('https://api.example.com/data');
  const data = await response.json();
  
  // Timeout
  await new Promise(resolve => setTimeout(resolve, 1000));
  console.log('1 second passed');
  
  // Custom promise
  const result = await customAsyncOperation();
  
  return data;
}
```

---

## Error Handling with try-catch

Async/await-এ error handling **try-catch** দিয়ে খুব clean করা যায়।

### Basic try-catch

```javascript
async function fetchUserData() {
  try {
    const response = await fetch('https://api.example.com/user');
    const user = await response.json();
    console.log('User:', user);
    return user;
  } catch (error) {
    console.error('Error fetching user:', error.message);
    // Error handle করা
    return null;
  }
}
```

### Multiple Operations with Single try-catch

```javascript
import fs from 'fs/promises';

async function processFiles() {
  try {
    // যেকোনো operation fail হলে catch block-এ যাবে
    const data1 = await fs.readFile('file1.txt', 'utf8');
    const data2 = await fs.readFile('file2.txt', 'utf8');
    const combined = data1 + data2;
    await fs.writeFile('output.txt', combined);
    
    console.log('Files processed successfully');
  } catch (error) {
    console.error('Error processing files:', error.message);
  }
}
```

### finally Block

```javascript
async function fetchWithLoading() {
  showLoadingSpinner();
  
  try {
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Error:', error);
    return null;
  } finally {
    // সবসময় execute হবে
    hideLoadingSpinner();
  }
}
```

### Multiple try-catch Blocks

```javascript
async function complexOperation() {
  let user;
  
  // First operation
  try {
    user = await fetchUser();
  } catch (error) {
    console.error('User fetch failed:', error);
    return;
  }
  
  // Second operation
  try {
    const posts = await fetchUserPosts(user.id);
    console.log('Posts:', posts);
  } catch (error) {
    console.error('Posts fetch failed:', error);
    // Continue with default posts
    const posts = [];
  }
  
  // Third operation
  try {
    await updateUserProfile(user);
  } catch (error) {
    console.error('Profile update failed:', error);
  }
}
```

---

## Async/Await বনাম Promises

### Readability Comparison

```javascript
// Promise chaining
function getUserPosts() {
  return fetchUser()
    .then(user => {
      return fetchPosts(user.id);
    })
    .then(posts => {
      return processPosts(posts);
    })
    .then(processed => {
      console.log('Processed:', processed);
      return processed;
    })
    .catch(error => {
      console.error('Error:', error);
    });
}

// Async/Await - much cleaner
async function getUserPosts() {
  try {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    const processed = await processPosts(posts);
    console.log('Processed:', processed);
    return processed;
  } catch (error) {
    console.error('Error:', error);
  }
}
```

### Error Handling Comparison

```javascript
// Promise error handling
fetchData()
  .then(data => processData(data))
  .then(result => saveResult(result))
  .catch(error => console.error(error))
  .finally(() => cleanup());

// Async/Await error handling
async function handleData() {
  try {
    const data = await fetchData();
    const result = await processData(data);
    await saveResult(result);
  } catch (error) {
    console.error(error);
  } finally {
    cleanup();
  }
}
```

### When to Use What

```javascript
// ✅ Promises ভালো: Simple chains
fetchUser().then(user => console.log(user));

// ✅ Async/Await ভালো: Complex logic
async function complexLogic() {
  const user = await fetchUser();
  
  if (user.isPremium) {
    const premiumData = await fetchPremiumData(user.id);
    return processPremiumData(premiumData);
  } else {
    const regularData = await fetchRegularData(user.id);
    return processRegularData(regularData);
  }
}
```

---

## Parallel Execution

Async/await দিয়ে parallel operations চালানোর বিভিন্ন উপায়।

### Problem: Sequential Execution (Slow)

```javascript
// ❌ Sequential - each waits for previous
async function fetchAllData() {
  const user = await fetchUser();      // 1 second
  const posts = await fetchPosts();    // 1 second
  const comments = await fetchComments(); // 1 second
  // Total: 3 seconds
  
  return { user, posts, comments };
}
```

### Solution 1: Promise.all()

```javascript
// ✅ Parallel with Promise.all()
async function fetchAllData() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),      // All start together
    fetchPosts(),
    fetchComments()
  ]);
  // Total: 1 second (longest operation)
  
  return { user, posts, comments };
}
```

### Solution 2: Start Promises Before await

```javascript
// ✅ Start all, then await
async function fetchAllData() {
  // Promises immediately start executing
  const userPromise = fetchUser();
  const postsPromise = fetchPosts();
  const commentsPromise = fetchComments();
  
  // Now await all of them
  const user = await userPromise;
  const posts = await postsPromise;
  const comments = await commentsPromise;
  
  return { user, posts, comments };
}
```

### Conditional Parallel Execution

```javascript
async function fetchUserData(userId) {
  const user = await fetchUser(userId);
  
  if (user.isPremium) {
    // Parallel fetch for premium users
    const [posts, analytics, recommendations] = await Promise.all([
      fetchPosts(userId),
      fetchAnalytics(userId),
      fetchRecommendations(userId)
    ]);
    
    return { user, posts, analytics, recommendations };
  } else {
    // Only posts for regular users
    const posts = await fetchPosts(userId);
    return { user, posts };
  }
}
```

---

## Sequential বনাম Concurrent

### Sequential Execution

Operations একটির পর একটি চলে:

```javascript
async function sequential() {
  console.time('Sequential');
  
  const result1 = await operation1(); // Wait
  const result2 = await operation2(); // Wait
  const result3 = await operation3(); // Wait
  
  console.timeEnd('Sequential'); // ~3 seconds
  return [result1, result2, result3];
}
```

### Concurrent Execution

Operations একসাথে শুরু হয়:

```javascript
async function concurrent() {
  console.time('Concurrent');
  
  const results = await Promise.all([
    operation1(), // Start together
    operation2(),
    operation3()
  ]);
  
  console.timeEnd('Concurrent'); // ~1 second
  return results;
}
```

### Mixed: Sequential + Concurrent

```javascript
async function mixed() {
  // First, get user (must complete first)
  const user = await fetchUser();
  
  // Then, parallel fetch user-specific data
  const [posts, friends, messages] = await Promise.all([
    fetchPosts(user.id),
    fetchFriends(user.id),
    fetchMessages(user.id)
  ]);
  
  // Finally, process everything sequentially
  const processed = await processUserData({
    user,
    posts,
    friends,
    messages
  });
  
  return processed;
}
```

### Loop Patterns

```javascript
const userIds = [1, 2, 3, 4, 5];

// ❌ Sequential in loop (slow)
async function fetchUsersSequential() {
  const users = [];
  
  for (const id of userIds) {
    const user = await fetchUser(id); // One at a time
    users.push(user);
  }
  
  return users;
}

// ✅ Parallel (fast)
async function fetchUsersParallel() {
  const promises = userIds.map(id => fetchUser(id));
  const users = await Promise.all(promises);
  return users;
}

// ✅ Parallel with map
async function fetchUsersMap() {
  return await Promise.all(
    userIds.map(id => fetchUser(id))
  );
}
```

---

## Top-Level Await

**Node.js 14.8+** এবং **ES Modules** দিয়ে module-এর top level-এ await ব্যবহার করা যায়।

### Basic Top-Level Await

```javascript
// file: data.js (ES Module)

// ❌ Old way - needed async wrapper
// (async () => {
//   const data = await fetchData();
//   export default data;
// })();

// ✅ New way - direct await
const data = await fetchData();
const config = await loadConfig();

export { data, config };
```

### Conditional Imports

```javascript
// Dynamic import with await
const isDevelopment = process.env.NODE_ENV === 'development';

if (isDevelopment) {
  const devTools = await import('./devTools.js');
  devTools.initialize();
}

const app = await import('./app.js');
export default app.default;
```

### Database Connection

```javascript
// db.js
import mongoose from 'mongoose';

await mongoose.connect(process.env.MONGODB_URI);
console.log('Database connected');

export default mongoose;
```

### Configuration Loading

```javascript
// config.js
import fs from 'fs/promises';

const configData = await fs.readFile('config.json', 'utf8');
const config = JSON.parse(configData);

export default config;
```

### ⚠️ Top-Level Await Caveats

```javascript
// ⚠️ Module execution blocks until await completes
const slowData = await verySlowOperation(); // Blocks module loading

// ✅ Better: Load in parallel if possible
const [config, data] = await Promise.all([
  loadConfig(),
  loadData()
]);
```

---

## Common Async Patterns

### Pattern 1: Retry Logic

```javascript
async function fetchWithRetry(url, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url);
      
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }
      
      return await response.json();
    } catch (error) {
      console.error(`Attempt ${i + 1} failed:`, error.message);
      
      if (i === maxRetries - 1) {
        throw new Error(`Failed after ${maxRetries} attempts`);
      }
      
      // Exponential backoff
      await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, i)));
    }
  }
}
```

### Pattern 2: Timeout

```javascript
function timeout(ms) {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Timeout')), ms);
  });
}

async function fetchWithTimeout(url, timeoutMs = 5000) {
  try {
    const response = await Promise.race([
      fetch(url),
      timeout(timeoutMs)
    ]);
    
    return await response.json();
  } catch (error) {
    console.error('Fetch error:', error.message);
    throw error;
  }
}
```

### Pattern 3: Queue Processing

```javascript
async function processQueue(items, processor, concurrency = 3) {
  const results = [];
  const executing = [];
  
  for (const item of items) {
    const promise = processor(item).then(result => {
      results.push(result);
      executing.splice(executing.indexOf(promise), 1);
    });
    
    executing.push(promise);
    
    if (executing.length >= concurrency) {
      await Promise.race(executing);
    }
  }
  
  await Promise.all(executing);
  return results;
}

// ব্যবহার
const items = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

await processQueue(items, async (item) => {
  await delay(1000);
  console.log('Processed:', item);
  return item * 2;
}, 3); // Max 3 concurrent
```

### Pattern 4: Race with Fallback

```javascript
async function fetchWithFallback(primaryUrl, fallbackUrl) {
  try {
    return await fetch(primaryUrl).then(r => r.json());
  } catch (error) {
    console.warn('Primary failed, trying fallback');
    return await fetch(fallbackUrl).then(r => r.json());
  }
}
```

### Pattern 5: Batch Processing

```javascript
async function batchProcess(items, batchSize = 10) {
  const results = [];
  
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    
    console.log(`Processing batch ${i / batchSize + 1}`);
    
    const batchResults = await Promise.all(
      batch.map(item => processItem(item))
    );
    
    results.push(...batchResults);
  }
  
  return results;
}
```

---

## Best Practices

### ✅ DO: Parallel Operations যখন সম্ভব

```javascript
// ❌ Sequential (slow)
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();

// ✅ Parallel (fast)
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
]);
```

### ✅ DO: Error Handling যুক্ত করুন

```javascript
// ✅ ভালো
async function getData() {
  try {
    const data = await fetchData();
    return data;
  } catch (error) {
    console.error('Error:', error);
    throw error; // অথবা handle করুন
  }
}
```

### ✅ DO: Specific Errors Catch করুন

```javascript
async function processData() {
  try {
    const data = await fetchData();
    return processData(data);
  } catch (error) {
    if (error.code === 'ENOENT') {
      console.error('File not found');
    } else if (error.code === 'EACCES') {
      console.error('Permission denied');
    } else {
      console.error('Unknown error:', error);
    }
  }
}
```

### ✅ DO: finally ব্যবহার করুন Cleanup-এর জন্য

```javascript
async function processWithCleanup() {
  const connection = await openConnection();
  
  try {
    return await processData(connection);
  } finally {
    await connection.close(); // Always closes
  }
}
```

---

## Common Mistakes

### ❌ Mistake 1: Forgetting await

```javascript
// ❌ ভুল: await ভুলে গেছেন
async function getData() {
  const data = fetchData(); // Returns Promise, not data!
  console.log(data); // Promise { <pending> }
  return data;
}

// ✅ সঠিক
async function getData() {
  const data = await fetchData(); // Wait for Promise
  console.log(data); // Actual data
  return data;
}
```

### ❌ Mistake 2: Sequential When Could Be Parallel

```javascript
// ❌ ভুল: Unnecessary sequential
async function getAllData() {
  const users = await fetchUsers();     // 1s
  const posts = await fetchPosts();     // 1s
  const comments = await fetchComments(); // 1s
  // Total: 3s
}

// ✅ সঠিক: Parallel
async function getAllData() {
  const [users, posts, comments] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
    fetchComments()
  ]);
  // Total: 1s
}
```

### ❌ Mistake 3: Using async Without await

```javascript
// ❌ ভুল: async keyword unnecessary
async function justReturn() {
  return 'Hello'; // No await, no need for async
}

// ✅ সঠিক: Regular function
function justReturn() {
  return 'Hello';
}

// ✅ async needed: When using await
async function needsAsync() {
  const data = await fetchData();
  return data;
}
```

### ❌ Mistake 4: Not Handling Rejected Promises

```javascript
// ❌ ভুল: Unhandled rejection
async function riskyOperation() {
  const data = await fetchData(); // May throw error
  return data;
}

riskyOperation(); // No .catch()!

// ✅ সঠিক: Handle errors
async function riskyOperation() {
  try {
    const data = await fetchData();
    return data;
  } catch (error) {
    console.error('Error:', error);
  }
}

riskyOperation().catch(err => console.error(err));
```

### ❌ Mistake 5: await in Loops (Usually Wrong)

```javascript
// ❌ ভুল: Sequential loop
async function processUsers(userIds) {
  const results = [];
  
  for (const id of userIds) {
    const user = await fetchUser(id); // One at a time
    results.push(user);
  }
  
  return results;
}

// ✅ সঠিক: Parallel processing
async function processUsers(userIds) {
  return await Promise.all(
    userIds.map(id => fetchUser(id))
  );
}
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **async Functions** - Always return Promise
2. **await Keyword** - Wait for Promise resolution
3. **try-catch** - Clean error handling
4. **Parallel Execution** - Promise.all() for speed
5. **Sequential vs Concurrent** - When to use what
6. **Top-Level Await** - Module-level async
7. **Common Patterns** - Retry, timeout, batching
8. **Best Practices** - Performance এবং readability

### মূল Points

- ✅ Async/await হল Promises-এর clean syntax
- ✅ Synchronous code-এর মতো লেখা যায়
- ✅ Better error handling with try-catch
- ✅ Parallel operations-এ Promise.all() ব্যবহার করুন
- ✅ Top-level await ES Modules-এ available

### কখন Async/Await ব্যবহার করবেন

- ✅ Complex asynchronous logic
- ✅ Multiple sequential operations
- ✅ Conditional async operations
- ✅ Better error handling চাইলে
- ✅ Readable code চাইলে

---

**পরবর্তী Lesson**: [২২. Buffers](../05-streams-buffers/22-buffers.md) - Binary Data Handling

**আগের Lesson**: [২০. Promises](./20-promises.md)

---

## References

- [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN: await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)
- [Node.js Async/Await Best Practices](https://nodejs.dev/learn/modern-asynchronous-javascript-with-async-and-await)
