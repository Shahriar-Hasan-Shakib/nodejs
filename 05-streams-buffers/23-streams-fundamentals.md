# ২৩. Streams Fundamentals

> Efficient Data Processing with Node.js Streams

## বিষয়সূচি
- [Streams কী?](#streams-কী)
- [কেন Streams ব্যবহার করবেন?](#কেন-streams-ব্যবহার-করবেন)
- [Streams এর প্রকারভেদ](#streams-এর-প্রকারভেদ)
- [Readable Streams](#readable-streams)
- [Writable Streams](#writable-streams)
- [Duplex Streams](#duplex-streams)
- [Transform Streams](#transform-streams)
- [Stream Events](#stream-events)
- [Backpressure](#backpressure)
- [Stream Modes](#stream-modes)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Streams কী?

**Stream** হল একটি **abstract interface** যা sequential data handle করে **piece by piece** (chunk)। পুরো data memory-তে load না করে **incrementally** process করা যায়।

**Stream = Continuous data flow**

```javascript
// ❌ Without streams - loads entire file in memory
import fs from 'fs';

const data = fs.readFileSync('large-file.txt'); // 1GB in memory!
console.log(data.length);

// ✅ With streams - processes data in chunks
import { createReadStream } from 'fs';

const stream = createReadStream('large-file.txt');

stream.on('data', (chunk) => {
  console.log('Chunk size:', chunk.length); // ~64KB at a time
});
```

---

## কেন Streams ব্যবহার করবেন?

### Memory Efficiency

```javascript
// ❌ Without streams - 500MB in memory
import fs from 'fs/promises';

async function copyFile() {
  const data = await fs.readFile('large-video.mp4'); // 500MB loaded
  await fs.writeFile('copy.mp4', data);
}

// ✅ With streams - ~64KB in memory
import { createReadStream, createWriteStream } from 'fs';

function copyFile() {
  const readStream = createReadStream('large-video.mp4');
  const writeStream = createWriteStream('copy.mp4');
  
  readStream.pipe(writeStream);
}
```

### Time Efficiency

```javascript
// ✅ Streams start processing immediately
const stream = createReadStream('large-file.txt');

stream.on('data', (chunk) => {
  processChunk(chunk); // Process while reading
});

// Data processing শুরু হয় immediately
// পুরো file load হওয়ার জন্য wait করতে হয় না
```

### Composability

```javascript
import { createReadStream, createWriteStream } from 'fs';
import { createGzip } from 'zlib';

// Multiple streams chain করা
createReadStream('input.txt')
  .pipe(createGzip())                    // Compress
  .pipe(createWriteStream('output.gz')); // Write

// Read → Compress → Write (all simultaneously)
```

---

## Streams এর প্রকারভেদ

Node.js-এ **৪ ধরনের** streams আছে:

```
┌─────────────────────┐
│  Readable Stream    │  ← Data পড়া যায়
└─────────────────────┘

┌─────────────────────┐
│  Writable Stream    │  ← Data লেখা যায়
└─────────────────────┘

┌─────────────────────┐
│   Duplex Stream     │  ← Read + Write উভয়ই
└─────────────────────┘

┌─────────────────────┐
│  Transform Stream   │  ← Data transform করে
└─────────────────────┘
```

### Stream Types Examples

```javascript
import fs from 'fs';
import net from 'net';
import zlib from 'zlib';

// 1. Readable Stream
const readStream = fs.createReadStream('file.txt');

// 2. Writable Stream
const writeStream = fs.createWriteStream('output.txt');

// 3. Duplex Stream (read এবং write উভয়)
const socket = net.createConnection({ port: 3000 });

// 4. Transform Stream (data modify করে)
const gzip = zlib.createGzip();
```

---

## Readable Streams

Readable streams থেকে **data পড়া** যায়।

### Examples of Readable Streams

```javascript
// File reading
const fileStream = fs.createReadStream('data.txt');

// HTTP request body
http.createServer((req, res) => {
  req.on('data', chunk => {
    console.log('Received chunk:', chunk);
  });
});

// Process stdin
process.stdin.on('data', data => {
  console.log('Input:', data.toString());
});
```

### Reading Data from Readable Stream

```javascript
import { createReadStream } from 'fs';

const stream = createReadStream('large-file.txt', {
  encoding: 'utf8',
  highWaterMark: 16 * 1024 // 16KB chunks
});

// Event: 'data' - chunk পাওয়া গেলে
stream.on('data', (chunk) => {
  console.log('Chunk received:', chunk.length, 'bytes');
});

// Event: 'end' - সব data পড়া হয়ে গেলে
stream.on('end', () => {
  console.log('Reading complete');
});

// Event: 'error' - error হলে
stream.on('error', (err) => {
  console.error('Error:', err);
});
```

### Readable Stream Methods

```javascript
const stream = createReadStream('file.txt');

// pause() - streaming থামানো
stream.pause();
console.log('Stream paused');

setTimeout(() => {
  // resume() - আবার চালু করা
  stream.resume();
  console.log('Stream resumed');
}, 1000);

// read() - manually data পড়া
stream.on('readable', () => {
  let chunk;
  while ((chunk = stream.read()) !== null) {
    console.log('Read:', chunk.length);
  }
});
```

---

## Writable Streams

Writable streams-এ **data লেখা** যায়।

### Examples of Writable Streams

```javascript
// File writing
const fileStream = fs.createWriteStream('output.txt');

// HTTP response
http.createServer((req, res) => {
  res.write('Hello ');
  res.write('World');
  res.end();
});

// Process stdout
process.stdout.write('Console output\n');
```

### Writing Data to Writable Stream

```javascript
import { createWriteStream } from 'fs';

const stream = createWriteStream('output.txt');

// write() method
stream.write('First line\n');
stream.write('Second line\n');
stream.write('Third line\n');

// end() - লেখা শেষ করা
stream.end('Final line\n');

// Events
stream.on('finish', () => {
  console.log('All data written');
});

stream.on('error', (err) => {
  console.error('Error writing:', err);
});
```

### Writable Stream Methods

```javascript
const stream = createWriteStream('file.txt');

// write() - returns boolean
const canContinue = stream.write('Some data\n');

if (!canContinue) {
  console.log('Buffer full, wait for drain');
  
  // 'drain' event - buffer খালি হলে
  stream.once('drain', () => {
    console.log('Can write again');
    stream.write('More data\n');
  });
}

// end() - optional final data + close
stream.end('Last data\n', () => {
  console.log('Stream closed');
});
```

---

## Duplex Streams

Duplex streams **read এবং write উভয়ই** করতে পারে। **Independent** read এবং write sides।

### Example: TCP Socket

```javascript
import net from 'net';

const server = net.createServer((socket) => {
  console.log('Client connected');
  
  // socket একটি duplex stream
  
  // Reading from client
  socket.on('data', (data) => {
    console.log('Received:', data.toString());
  });
  
  // Writing to client
  socket.write('Welcome to server!\n');
  socket.write('Type something:\n');
  
  socket.on('end', () => {
    console.log('Client disconnected');
  });
});

server.listen(3000, () => {
  console.log('Server listening on port 3000');
});
```

### Custom Duplex Stream

```javascript
import { Duplex } from 'stream';

class MyDuplex extends Duplex {
  constructor(options) {
    super(options);
    this.data = [];
  }
  
  // Implement _read()
  _read(size) {
    if (this.data.length > 0) {
      this.push(this.data.shift());
    } else {
      this.push(null); // No more data
    }
  }
  
  // Implement _write()
  _write(chunk, encoding, callback) {
    this.data.push(chunk);
    callback();
  }
}

const duplex = new MyDuplex();

// Writing
duplex.write('Hello');
duplex.write('World');
duplex.end();

// Reading
duplex.on('data', (chunk) => {
  console.log('Read:', chunk.toString());
});
```

---

## Transform Streams

Transform streams **data modify** করে। Input read করে, transform করে, output write করে।

### Built-in Transform Streams

```javascript
import { createReadStream, createWriteStream } from 'fs';
import { createGzip, createGunzip } from 'zlib';
import { createCipheriv, createDecipheriv } from 'crypto';

// Compression
createReadStream('input.txt')
  .pipe(createGzip())
  .pipe(createWriteStream('output.gz'));

// Decompression
createReadStream('input.gz')
  .pipe(createGunzip())
  .pipe(createWriteStream('output.txt'));

// Encryption
const cipher = createCipheriv('aes-256-cbc', key, iv);
createReadStream('plain.txt')
  .pipe(cipher)
  .pipe(createWriteStream('encrypted.txt'));
```

### Custom Transform Stream

```javascript
import { Transform } from 'stream';

// Uppercase transform
class UppercaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    // Transform data
    const upperChunk = chunk.toString().toUpperCase();
    
    // Push transformed data
    this.push(upperChunk);
    
    // Signal completion
    callback();
  }
}

// ব্যবহার
const uppercase = new UppercaseTransform();

process.stdin
  .pipe(uppercase)
  .pipe(process.stdout);
// Input: hello → Output: HELLO
```

### CSV Parser Transform

```javascript
import { Transform } from 'stream';

class CSVParser extends Transform {
  constructor(options) {
    super(options);
    this.header = null;
  }
  
  _transform(chunk, encoding, callback) {
    const lines = chunk.toString().split('\n');
    
    lines.forEach((line, index) => {
      if (index === 0 && !this.header) {
        // First line is header
        this.header = line.split(',');
      } else if (line.trim()) {
        // Parse data rows
        const values = line.split(',');
        const obj = {};
        
        this.header.forEach((key, i) => {
          obj[key.trim()] = values[i]?.trim();
        });
        
        this.push(JSON.stringify(obj) + '\n');
      }
    });
    
    callback();
  }
}

// ব্যবহার
createReadStream('data.csv')
  .pipe(new CSVParser())
  .pipe(createWriteStream('data.json'));
```

---

## Stream Events

সব streams **EventEmitter** থেকে inherit করে।

### Readable Stream Events

```javascript
const readable = createReadStream('file.txt');

// 'data' - chunk available
readable.on('data', (chunk) => {
  console.log('Data:', chunk.length);
});

// 'end' - no more data
readable.on('end', () => {
  console.log('Reading complete');
});

// 'error' - error occurred
readable.on('error', (err) => {
  console.error('Error:', err);
});

// 'close' - stream closed
readable.on('close', () => {
  console.log('Stream closed');
});

// 'readable' - data ready to read
readable.on('readable', () => {
  let chunk;
  while ((chunk = readable.read()) !== null) {
    console.log('Read chunk:', chunk.length);
  }
});
```

### Writable Stream Events

```javascript
const writable = createWriteStream('output.txt');

// 'drain' - buffer খালি হয়েছে
writable.on('drain', () => {
  console.log('Buffer drained, can write more');
});

// 'finish' - সব data written
writable.on('finish', () => {
  console.log('All data written');
});

// 'error' - write error
writable.on('error', (err) => {
  console.error('Write error:', err);
});

// 'pipe' - readable stream piped
writable.on('pipe', (src) => {
  console.log('Stream piped from:', src);
});

// 'unpipe' - readable stream unpiped
writable.on('unpipe', (src) => {
  console.log('Stream unpiped');
});
```

---

## Backpressure

**Backpressure** ঘটে যখন consumer (writer) producer (reader)-এর তুলনায় **slow**।

### Problem Without Backpressure Handling

```javascript
// ❌ ভুল: Memory overflow হতে পারে
const readable = createReadStream('huge-file.txt');
const writable = createWriteStream('output.txt');

readable.on('data', (chunk) => {
  writable.write(chunk); // Ignoring return value!
});
// Writer slow হলে memory-তে data accumulate হবে
```

### Solution: Handling Backpressure

```javascript
// ✅ সঠিক: Backpressure handle করা
const readable = createReadStream('huge-file.txt');
const writable = createWriteStream('output.txt');

readable.on('data', (chunk) => {
  const canContinue = writable.write(chunk);
  
  if (!canContinue) {
    // Buffer full - pause reading
    console.log('Backpressure: pausing read');
    readable.pause();
  }
});

// Resume when buffer drains
writable.on('drain', () => {
  console.log('Drain: resuming read');
  readable.resume();
});

readable.on('end', () => {
  writable.end();
});
```

### Automatic Backpressure with pipe()

```javascript
// ✅ pipe() automatically handles backpressure
const readable = createReadStream('input.txt');
const writable = createWriteStream('output.txt');

readable.pipe(writable);
// No manual pause/resume needed!
```

### Backpressure Visualization

```
Fast Reader → Slow Writer

Without handling:
Reader ████████████████ → Buffer ████████ → Writer █
                           (Memory grows!)

With handling:
Reader ████ → Buffer ████ → Writer ████
(Reader pauses)   (Balanced)   (Catches up)
```

---

## Stream Modes

Readable streams দুটি mode-এ operate করে:

### 1. Flowing Mode

Data **automatically** read হয় এবং events emit হয়।

```javascript
const stream = createReadStream('file.txt');

// 'data' event listener যুক্ত করলে flowing mode activate হয়
stream.on('data', (chunk) => {
  console.log('Chunk:', chunk.length);
});
// Stream automatically data push করে

// Flowing mode activate করার উপায়:
// 1. stream.on('data', handler)
// 2. stream.resume()
// 3. stream.pipe(destination)
```

### 2. Paused Mode

Data **manually** read করতে হয় `stream.read()` দিয়ে।

```javascript
const stream = createReadStream('file.txt');

// 'readable' event - paused mode
stream.on('readable', () => {
  let chunk;
  
  // Manually read করা
  while ((chunk = stream.read()) !== null) {
    console.log('Read:', chunk.length);
  }
});

// Paused mode activate করার উপায়:
// 1. stream.on('readable', handler)
// 2. stream.pause()
```

### Switching Between Modes

```javascript
const stream = createReadStream('file.txt');

// Start in flowing mode
stream.on('data', (chunk) => {
  console.log('Flowing:', chunk.length);
  
  // Switch to paused mode
  if (someCondition) {
    stream.pause();
    
    // Do something
    setTimeout(() => {
      stream.resume(); // Back to flowing
    }, 1000);
  }
});
```

---

## Best Practices

### ✅ DO: Use pipe() for Simple Cases

```javascript
// ✅ Simple and handles backpressure
createReadStream('input.txt')
  .pipe(createWriteStream('output.txt'));
```

### ✅ DO: Handle Errors

```javascript
// ✅ Error handling
const readable = createReadStream('input.txt');
const writable = createWriteStream('output.txt');

readable
  .pipe(writable)
  .on('error', (err) => {
    console.error('Pipe error:', err);
  });

// Better: Handle errors on each stream
readable.on('error', handleError);
writable.on('error', handleError);
```

### ✅ DO: Use pipeline() for Multiple Streams

```javascript
import { pipeline } from 'stream/promises';
import { createReadStream, createWriteStream } from 'fs';
import { createGzip } from 'zlib';

// ✅ pipeline() handles errors better
await pipeline(
  createReadStream('input.txt'),
  createGzip(),
  createWriteStream('output.gz')
);
```

### ✅ DO: Set Appropriate highWaterMark

```javascript
// ✅ Adjust buffer size based on use case
const stream = createReadStream('file.txt', {
  highWaterMark: 64 * 1024 // 64KB chunks
});

// Small files: smaller chunks
// Large files: larger chunks for efficiency
```

---

## Common Mistakes

### ❌ Mistake 1: Not Handling Backpressure

```javascript
// ❌ ভুল
readable.on('data', (chunk) => {
  writable.write(chunk); // Ignoring return value
});

// ✅ সঠিক
readable.pipe(writable); // Handles backpressure
```

### ❌ Mistake 2: Missing Error Handlers

```javascript
// ❌ ভুল: No error handling
readable.pipe(writable);

// ✅ সঠিক
readable.on('error', console.error);
writable.on('error', console.error);
readable.pipe(writable);
```

### ❌ Mistake 3: Memory Leaks with Event Listeners

```javascript
// ❌ ভুল: Listeners not removed
function processFile() {
  const stream = createReadStream('file.txt');
  
  stream.on('data', (chunk) => {
    // Process
  });
  // Stream not cleaned up!
}

// ✅ সঠিক
function processFile() {
  const stream = createReadStream('file.txt');
  
  stream.on('data', (chunk) => {
    // Process
  });
  
  stream.on('end', () => {
    stream.removeAllListeners();
  });
}
```

### ❌ Mistake 4: Mixing Flowing and Paused Modes

```javascript
// ❌ ভুল: Mixing modes
stream.on('data', handleData);  // Flowing mode
stream.on('readable', () => {   // Paused mode
  stream.read();
});
// Choose one mode!

// ✅ সঠিক: Use one mode
stream.on('data', handleData);
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Streams** - Continuous data flow handling
2. **Stream Types** - Readable, Writable, Duplex, Transform
3. **Memory Efficiency** - Process data in chunks
4. **Events** - data, end, error, finish, drain
5. **Backpressure** - Managing fast producers and slow consumers
6. **Stream Modes** - Flowing vs Paused
7. **Best Practices** - pipe(), error handling, cleanup

### মূল Points

- ✅ Streams memory-efficient (large files-এ ideal)
- ✅ pipe() automatically handles backpressure
- ✅ Always handle errors on streams
- ✅ Choose appropriate stream type for use case
- ✅ Understand flowing vs paused modes

---

**পরবর্তী Lesson**: [২৪. Working with Streams](./24-working-with-streams.md)

**আগের Lesson**: [২২. Buffers](./22-buffers.md)

---

## References

- [Node.js Stream Documentation](https://nodejs.org/api/stream.html)
- [Stream Handbook](https://github.com/substack/stream-handbook)
- [Backpressure Guide](https://nodejs.org/en/docs/guides/backpressuring-in-streams/)
