# ১২. Events Module

> Event-Driven Architecture এবং EventEmitter

## বিষয়সূচি
- [Event-Driven Architecture কী?](#event-driven-architecture-কী)
- [EventEmitter ক্লাস](#eventemitter-ক্লাস)
- [Events Emit এবং Listen করা](#events-emit-এবং-listen-করা)
- [Event Arguments](#event-arguments)
- [Event Listeners Management](#event-listeners-management)
- [Error Events](#error-events)
- [Custom Event Emitters তৈরি করা](#custom-event-emitters-তৈরি-করা)
- [Advanced EventEmitter Features](#advanced-eventemitter-features)
- [Real-World Examples](#real-world-examples)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Event-Driven Architecture কী?

Event-driven architecture হল একটি programming paradigm যেখানে code execution events এর উপর নির্ভর করে। Node.js এর core এই architecture-এর উপর built।

**কেন Event-Driven?**
- ✅ Asynchronous operations handle করা সহজ
- ✅ Loosely coupled code
- ✅ Scalable applications
- ✅ Real-time systems এর জন্য ideal

```javascript
// Event-driven example
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// Event listener register করা
emitter.on('greet', () => {
  console.log('Hello, World!');
});

// Event emit করা
emitter.emit('greet'); // Output: Hello, World!
```

### Node.js-এ Event-Driven Pattern

Node.js-এর অনেক built-in modules EventEmitter ব্যবহার করে:

```javascript
import http from 'http';
import fs from 'fs';

// HTTP Server - EventEmitter
const server = http.createServer();
server.on('request', (req, res) => {
  console.log('Request received');
});

// File Stream - EventEmitter
const readStream = fs.createReadStream('file.txt');
readStream.on('data', (chunk) => {
  console.log('Data chunk received');
});

// Process - EventEmitter
process.on('exit', (code) => {
  console.log('Process exiting with code:', code);
});
```

---

## EventEmitter ক্লাস

EventEmitter হল Node.js-এর `events` module-এর core class।

### Basic Import

```javascript
// ES Module syntax
import { EventEmitter } from 'events';

// অথবা CommonJS
// const EventEmitter = require('events');

// EventEmitter instance তৈরি করা
const emitter = new EventEmitter();
```

### EventEmitter-এর Main Methods

| Method | বর্ণনা |
|--------|--------|
| `on(event, listener)` | Event listener add করা |
| `emit(event, ...args)` | Event trigger করা |
| `once(event, listener)` | One-time listener add করা |
| `removeListener(event, listener)` | Specific listener remove করা |
| `removeAllListeners([event])` | All listeners remove করা |
| `listenerCount(event)` | Listener count পাওয়া |
| `listeners(event)` | Array of listeners পাওয়া |

---

## Events Emit এবং Listen করা

### Basic Event Listening

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// Event listener register করা
emitter.on('message', () => {
  console.log('Message received!');
});

// Event emit করা
emitter.emit('message'); // Output: Message received!
```

### Multiple Listeners

একই event-এর জন্য multiple listeners থাকতে পারে।

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// First listener
emitter.on('userLogin', () => {
  console.log('Logging user activity...');
});

// Second listener
emitter.on('userLogin', () => {
  console.log('Sending welcome email...');
});

// Third listener
emitter.on('userLogin', () => {
  console.log('Updating last login time...');
});

// Event emit করলে সব listeners call হবে
emitter.emit('userLogin');
// Output:
// Logging user activity...
// Sending welcome email...
// Updating last login time...
```

### Listener Execution Order

Listeners registration order অনুযায়ী execute হয়।

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('test', () => console.log('First'));
emitter.on('test', () => console.log('Second'));
emitter.on('test', () => console.log('Third'));

emitter.emit('test');
// Output:
// First
// Second
// Third
```

---

## Event Arguments

Events emit করার সময় data pass করা যায়।

### Single Argument

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('greet', (name) => {
  console.log(`Hello, ${name}!`);
});

emitter.emit('greet', 'Alice'); // Output: Hello, Alice!
emitter.emit('greet', 'Bob');   // Output: Hello, Bob!
```

### Multiple Arguments

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('userRegistered', (username, email, date) => {
  console.log(`New user registered:`);
  console.log(`  Username: ${username}`);
  console.log(`  Email: ${email}`);
  console.log(`  Date: ${date}`);
});

emitter.emit('userRegistered', 'john_doe', 'john@example.com', new Date());
```

### Object as Argument

Complex data pass করার জন্য object ব্যবহার করা ভালো।

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('orderPlaced', (order) => {
  console.log(`Order #${order.id} placed`);
  console.log(`Customer: ${order.customer}`);
  console.log(`Total: $${order.total}`);
  console.log(`Items: ${order.items.length}`);
});

const order = {
  id: 12345,
  customer: 'Alice',
  total: 150.50,
  items: ['Product A', 'Product B'],
  timestamp: new Date()
};

emitter.emit('orderPlaced', order);
```

---

## Event Listeners Management

### on() vs once()

`on()` - প্রতিবার event emit হলে execute হয়  
`once()` - শুধু first time execute হয়

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// on() - প্রতিবার execute হবে
emitter.on('tick', () => {
  console.log('Tick (on)');
});

// once() - শুধু প্রথমবার execute হবে
emitter.once('tick', () => {
  console.log('Tick (once)');
});

emitter.emit('tick');
// Output:
// Tick (on)
// Tick (once)

emitter.emit('tick');
// Output:
// Tick (on)
// (once listener আর execute হবে না)
```

### Removing Listeners

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// Named function as listener
function onMessage() {
  console.log('Message received');
}

// Listener add করা
emitter.on('message', onMessage);

emitter.emit('message'); // Output: Message received

// Listener remove করা
emitter.removeListener('message', onMessage);
// অথবা: emitter.off('message', onMessage);

emitter.emit('message'); // কোনো output নেই
```

### Removing All Listeners

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('event1', () => console.log('Event 1'));
emitter.on('event1', () => console.log('Event 1 again'));
emitter.on('event2', () => console.log('Event 2'));

// Specific event-এর সব listeners remove করা
emitter.removeAllListeners('event1');

emitter.emit('event1'); // কোনো output নেই
emitter.emit('event2'); // Output: Event 2

// সব events-এর সব listeners remove করা
emitter.removeAllListeners();
```

### Listener Count

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('test', () => {});
emitter.on('test', () => {});
emitter.on('test', () => {});

console.log('Listener count:', emitter.listenerCount('test')); // 3

// সব listeners পাওয়া
const listeners = emitter.listeners('test');
console.log('Number of listeners:', listeners.length); // 3
```

### Prepending Listeners

Listener-কে list-এর শুরুতে add করা।

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('test', () => console.log('Second'));
emitter.prependListener('test', () => console.log('First'));

emitter.emit('test');
// Output:
// First
// Second
```

---

## Error Events

Error events খুবই গুরুত্বপূর্ণ। যদি error event emit হয় কিন্তু কোনো listener না থাকে, Node.js crash হবে।

### Error Event Handling

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// ❌ ভুল: Error listener নেই
// emitter.emit('error', new Error('Something went wrong'));
// Node.js crash হবে!

// ✅ সঠিক: Error listener আছে
emitter.on('error', (err) => {
  console.error('Error occurred:', err.message);
});

emitter.emit('error', new Error('Something went wrong'));
// Output: Error occurred: Something went wrong
```

### Best Practice: সবসময় Error Listener যোগ করুন

```javascript
import { EventEmitter } from 'events';

class MyEmitter extends EventEmitter {
  constructor() {
    super();
    
    // Default error handler যোগ করা
    this.on('error', (err) => {
      console.error('MyEmitter Error:', err.message);
    });
  }
  
  doSomething() {
    try {
      // Risky operation
      throw new Error('Operation failed');
    } catch (error) {
      // Error event emit করা
      this.emit('error', error);
    }
  }
}

const emitter = new MyEmitter();
emitter.doSomething();
```

---

## Custom Event Emitters তৈরি করা

Custom classes যেগুলো EventEmitter extend করে।

### Basic Custom Emitter

```javascript
import { EventEmitter } from 'events';

class User extends EventEmitter {
  constructor(name) {
    super();
    this.name = name;
  }
  
  login() {
    console.log(`${this.name} logged in`);
    this.emit('login', this.name);
  }
  
  logout() {
    console.log(`${this.name} logged out`);
    this.emit('logout', this.name);
  }
}

// ব্যবহার
const user = new User('Alice');

user.on('login', (name) => {
  console.log(`Welcome, ${name}!`);
});

user.on('logout', (name) => {
  console.log(`Goodbye, ${name}!`);
});

user.login();
// Output:
// Alice logged in
// Welcome, Alice!

user.logout();
// Output:
// Alice logged out
// Goodbye, Alice!
```

### Advanced Custom Emitter - Job Queue

```javascript
import { EventEmitter } from 'events';

class JobQueue extends EventEmitter {
  constructor() {
    super();
    this.jobs = [];
    this.processing = false;
  }
  
  // Job add করা
  addJob(job) {
    this.jobs.push(job);
    this.emit('jobAdded', job);
    
    // Processing শুরু করা যদি না চলছে
    if (!this.processing) {
      this.processJobs();
    }
  }
  
  // Jobs process করা
  async processJobs() {
    if (this.jobs.length === 0) {
      this.processing = false;
      this.emit('queueEmpty');
      return;
    }
    
    this.processing = true;
    const job = this.jobs.shift();
    
    this.emit('jobStarted', job);
    
    try {
      // Job execute করা
      await job.execute();
      this.emit('jobCompleted', job);
    } catch (error) {
      this.emit('jobFailed', job, error);
    }
    
    // পরের job process করা
    this.processJobs();
  }
  
  // Queue clear করা
  clearQueue() {
    const count = this.jobs.length;
    this.jobs = [];
    this.emit('queueCleared', count);
  }
}

// ব্যবহার
const queue = new JobQueue();

// Event listeners
queue.on('jobAdded', (job) => {
  console.log(`✅ Job added: ${job.name}`);
});

queue.on('jobStarted', (job) => {
  console.log(`⏳ Processing: ${job.name}`);
});

queue.on('jobCompleted', (job) => {
  console.log(`✅ Completed: ${job.name}`);
});

queue.on('jobFailed', (job, error) => {
  console.log(`❌ Failed: ${job.name} - ${error.message}`);
});

queue.on('queueEmpty', () => {
  console.log('🎉 All jobs completed!');
});

// Jobs add করা
queue.addJob({
  name: 'Send Email',
  execute: () => new Promise(resolve => {
    setTimeout(() => {
      console.log('  Email sent');
      resolve();
    }, 1000);
  })
});

queue.addJob({
  name: 'Generate Report',
  execute: () => new Promise(resolve => {
    setTimeout(() => {
      console.log('  Report generated');
      resolve();
    }, 1500);
  })
});

queue.addJob({
  name: 'Update Database',
  execute: () => new Promise(resolve => {
    setTimeout(() => {
      console.log('  Database updated');
      resolve();
    }, 800);
  })
});
```

---

## Advanced EventEmitter Features

### Max Listeners Warning

Default-এ প্রতি event-এর জন্য maximum 10 listeners থাকতে পারে। বেশি হলে warning আসে।

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// 11 listeners add করা (warning আসবে)
for (let i = 0; i < 11; i++) {
  emitter.on('test', () => {});
}

// Warning: Possible EventEmitter memory leak detected...
```

### Max Listeners Set করা

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// Max listeners increase করা
emitter.setMaxListeners(20);

// অথবা unlimited করা
emitter.setMaxListeners(0); // 0 = unlimited

// Check করা
console.log('Max Listeners:', emitter.getMaxListeners()); // 20
```

### Event Names পাওয়া

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

emitter.on('event1', () => {});
emitter.on('event2', () => {});
emitter.on('event3', () => {});

const eventNames = emitter.eventNames();
console.log('Events:', eventNames); // ['event1', 'event2', 'event3']
```

### newListener এবং removeListener Events

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// newListener event - যখন কোনো listener add হয়
emitter.on('newListener', (event, listener) => {
  console.log(`New listener added for event: ${event}`);
});

// removeListener event - যখন কোনো listener remove হয়
emitter.on('removeListener', (event, listener) => {
  console.log(`Listener removed for event: ${event}`);
});

const myListener = () => console.log('Hello');

emitter.on('test', myListener);
// Output: New listener added for event: test

emitter.removeListener('test', myListener);
// Output: Listener removed for event: test
```

---

## Real-World Examples

### Example 1: File Upload Progress

```javascript
import { EventEmitter } from 'events';

class FileUploader extends EventEmitter {
  constructor() {
    super();
  }
  
  upload(file) {
    this.emit('start', { filename: file.name, size: file.size });
    
    // Simulate upload chunks
    let uploaded = 0;
    const chunkSize = file.size / 10;
    
    const interval = setInterval(() => {
      uploaded += chunkSize;
      const progress = Math.min((uploaded / file.size) * 100, 100);
      
      this.emit('progress', {
        filename: file.name,
        progress: progress.toFixed(2)
      });
      
      if (uploaded >= file.size) {
        clearInterval(interval);
        this.emit('complete', { filename: file.name });
      }
    }, 200);
  }
}

// ব্যবহার
const uploader = new FileUploader();

uploader.on('start', (data) => {
  console.log(`📤 Starting upload: ${data.filename} (${data.size} bytes)`);
});

uploader.on('progress', (data) => {
  console.log(`⏳ ${data.filename}: ${data.progress}%`);
});

uploader.on('complete', (data) => {
  console.log(`✅ Upload complete: ${data.filename}`);
});

uploader.on('error', (error) => {
  console.error(`❌ Upload failed: ${error.message}`);
});

// Simulate file upload
uploader.upload({ name: 'document.pdf', size: 1024000 });
```

### Example 2: Chat Room

```javascript
import { EventEmitter } from 'events';

class ChatRoom extends EventEmitter {
  constructor(name) {
    super();
    this.name = name;
    this.users = new Set();
  }
  
  join(username) {
    this.users.add(username);
    this.emit('userJoined', { username, room: this.name });
    return this;
  }
  
  leave(username) {
    this.users.delete(username);
    this.emit('userLeft', { username, room: this.name });
    return this;
  }
  
  sendMessage(username, message) {
    if (!this.users.has(username)) {
      this.emit('error', new Error(`User ${username} not in room`));
      return this;
    }
    
    this.emit('message', {
      username,
      message,
      room: this.name,
      timestamp: new Date()
    });
    
    return this;
  }
  
  getUserCount() {
    return this.users.size;
  }
}

// ব্যবহার
const room = new ChatRoom('General');

room.on('userJoined', (data) => {
  console.log(`✅ ${data.username} joined ${data.room}`);
});

room.on('userLeft', (data) => {
  console.log(`👋 ${data.username} left ${data.room}`);
});

room.on('message', (data) => {
  console.log(`[${data.room}] ${data.username}: ${data.message}`);
});

room.on('error', (error) => {
  console.error(`❌ Error: ${error.message}`);
});

// Simulate chat
room.join('Alice');
room.join('Bob');

room.sendMessage('Alice', 'Hello everyone!');
room.sendMessage('Bob', 'Hi Alice!');

room.leave('Alice');
console.log(`Users in room: ${room.getUserCount()}`);
```

### Example 3: Timer with Events

```javascript
import { EventEmitter } from 'events';

class Timer extends EventEmitter {
  constructor(duration) {
    super();
    this.duration = duration; // seconds
    this.remaining = duration;
    this.interval = null;
  }
  
  start() {
    if (this.interval) {
      return; // Already running
    }
    
    this.emit('start', { duration: this.duration });
    
    this.interval = setInterval(() => {
      this.remaining--;
      
      this.emit('tick', { remaining: this.remaining });
      
      if (this.remaining <= 0) {
        this.stop();
        this.emit('end');
      }
    }, 1000);
  }
  
  stop() {
    if (this.interval) {
      clearInterval(this.interval);
      this.interval = null;
      this.emit('stop', { remaining: this.remaining });
    }
  }
  
  reset() {
    this.stop();
    this.remaining = this.duration;
    this.emit('reset');
  }
}

// ব্যবহার
const timer = new Timer(10);

timer.on('start', (data) => {
  console.log(`⏰ Timer started: ${data.duration} seconds`);
});

timer.on('tick', (data) => {
  console.log(`⏳ Time remaining: ${data.remaining} seconds`);
});

timer.on('end', () => {
  console.log('🔔 Timer ended!');
});

timer.on('stop', (data) => {
  console.log(`⏸️ Timer stopped at ${data.remaining} seconds`);
});

timer.on('reset', () => {
  console.log('🔄 Timer reset');
});

timer.start();

// 5 সেকেন্ড পরে stop করা
setTimeout(() => timer.stop(), 5000);
```

---

## Best Practices

### ✅ DO: সবসময় Error Listener যোগ করুন

```javascript
import { EventEmitter } from 'events';

class MyEmitter extends EventEmitter {
  constructor() {
    super();
    
    // Default error handler
    this.on('error', (err) => {
      console.error('Error:', err.message);
    });
  }
}
```

### ✅ DO: Named Functions ব্যবহার করুন Removal-এর জন্য

```javascript
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

// ✅ Named function
function handleMessage() {
  console.log('Message');
}

emitter.on('message', handleMessage);
emitter.removeListener('message', handleMessage);
```

### ✅ DO: Method Chaining Support করুন

```javascript
import { EventEmitter } from 'events';

class MyEmitter extends EventEmitter {
  doSomething() {
    this.emit('something');
    return this; // Chaining-এর জন্য
  }
  
  doAnother() {
    this.emit('another');
    return this;
  }
}

const emitter = new MyEmitter();
emitter.doSomething().doAnother(); // Chaining
```

### ✅ DO: Descriptive Event Names ব্যবহার করুন

```javascript
// ✅ ভালো: Descriptive names
emitter.on('userLoggedIn', handler);
emitter.on('paymentProcessed', handler);
emitter.on('fileUploadCompleted', handler);

// ❌ এড়িয়ে চলুন: Generic names
emitter.on('event1', handler);
emitter.on('data', handler);
emitter.on('done', handler);
```

### ❌ DON'T: Memory Leaks তৈরি করবেন না

```javascript
// ❌ ভুল: Listeners remove করা হচ্ছে না
function createUser() {
  const emitter = new EventEmitter();
  emitter.on('update', () => {
    // Handler
  });
  return emitter;
}

// ✅ সঠিক: Cleanup করুন
function createUser() {
  const emitter = new EventEmitter();
  const handler = () => {
    // Handler
  };
  emitter.on('update', handler);
  
  // Cleanup method
  emitter.cleanup = () => {
    emitter.removeListener('update', handler);
  };
  
  return emitter;
}
```

---

## Common Mistakes

### ❌ Mistake 1: Error Event Handler নেই

```javascript
// ❌ ভুল: Error handler নেই
const emitter = new EventEmitter();
emitter.emit('error', new Error('Crash!')); // Application crash হবে!

// ✅ সঠিক: Error handler আছে
const emitter = new EventEmitter();
emitter.on('error', (err) => {
  console.error('Error:', err.message);
});
emitter.emit('error', new Error('Handled!'));
```

### ❌ Mistake 2: Arrow Function Remove করতে পারছেন না

```javascript
// ❌ ভুল: Arrow function remove করা যাবে না
emitter.on('test', () => console.log('Test'));
emitter.removeListener('test', () => console.log('Test')); // কাজ করবে না

// ✅ সঠিক: Named function ব্যবহার করুন
const handler = () => console.log('Test');
emitter.on('test', handler);
emitter.removeListener('test', handler); // কাজ করবে
```

### ❌ Mistake 3: this Context হারিয়ে যাওয়া

```javascript
// ❌ ভুল: this context lost
class MyClass {
  constructor() {
    this.name = 'MyClass';
    this.emitter = new EventEmitter();
    
    // Arrow function না হলে this হারিয়ে যাবে
    this.emitter.on('test', function() {
      console.log(this.name); // undefined!
    });
  }
}

// ✅ সঠিক: Arrow function ব্যবহার করুন
class MyClass {
  constructor() {
    this.name = 'MyClass';
    this.emitter = new EventEmitter();
    
    this.emitter.on('test', () => {
      console.log(this.name); // 'MyClass'
    });
  }
}
```

### ❌ Mistake 4: Too Many Listeners

```javascript
// ❌ ভুল: Loop-এ listeners add করা
for (let i = 0; i < 100; i++) {
  emitter.on('data', () => {
    // Handler
  });
}
// Warning: Possible EventEmitter memory leak

// ✅ সঠিক: একবারই listener add করুন
emitter.on('data', (data) => {
  // Handle all data
});
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Event-Driven Architecture** - Node.js-এর core concept
2. **EventEmitter Class** - Events handle করার main tool
3. **Events Emit & Listen** - `on()`, `emit()`, `once()`
4. **Event Arguments** - Data pass করা
5. **Listener Management** - Add, remove, count
6. **Error Events** - Critical error handling
7. **Custom Emitters** - নিজস্ব EventEmitter class তৈরি
8. **Real-World Examples** - File upload, chat room, timer

### কখন ব্যবহার করবেন

- ✅ Asynchronous operations handle করতে
- ✅ Loosely coupled architecture তৈরিতে
- ✅ Real-time applications (chat, notifications)
- ✅ Plugin systems এবং extensibility
- ✅ Observer pattern implement করতে

### কখন ব্যবহার করবেন না

- ❌ Simple synchronous operations
- ❌ One-to-one function calls (সরাসরি function call করুন)
- ❌ Complex data flow (Promise/async-await ভালো হতে পারে)

---

**পরবর্তী Lesson**: [১৩. HTTP Module](./13-http-module.md) - HTTP Server তৈরি করা

**আগের Lesson**: [১১. OS Module](./11-os-module.md)

---

## References

- [Node.js Events Documentation](https://nodejs.org/api/events.html)
- [EventEmitter API Reference](https://nodejs.org/api/events.html#class-eventemitter)
- [Event-Driven Programming](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
