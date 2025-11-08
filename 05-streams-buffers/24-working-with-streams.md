# ২৪. Working with Streams

> Advanced Stream Operations এবং Patterns

## বিষয়সূচি
- [Readable Streams তৈরি করা](#readable-streams-তৈরি-করা)
- [Streams থেকে Data পড়া](#streams-থেকে-data-পড়া)
- [Writable Streams তৈরি করা](#writable-streams-তৈরি-করা)
- [Streams-এ Data লেখা](#streams-এ-data-লেখা)
- [Streams Piping করা](#streams-piping-করা)
- [Pipeline Function](#pipeline-function)
- [Streams Chaining করা](#streams-chaining-করা)
- [Streams-এ Error Handling](#streams-এ-error-handling)
- [Stream Performance Optimization](#stream-performance-optimization)
- [Object Mode Streams](#object-mode-streams)
- [Custom Streams Implementation](#custom-streams-implementation)
- [Stream Use Cases](#stream-use-cases)

---

## Readable Streams তৈরি করা

### Built-in Readable Streams

```javascript
import { createReadStream } from 'fs';
import { get } from 'http';

// File stream
const fileStream = createReadStream('data.txt');

// HTTP response
get('http://example.com', (res) => {
  // res is a readable stream
  res.on('data', chunk => console.log(chunk));
});

// Process stdin
process.stdin.on('data', data => {
  console.log('Input:', data.toString());
});
```

### Custom Readable Stream

```javascript
import { Readable } from 'stream';

class CounterStream extends Readable {
  constructor(max, options) {
    super(options);
    this.max = max;
    this.current = 0;
  }
  
  _read() {
    if (this.current >= this.max) {
      // No more data
      this.push(null);
      return;
    }
    
    this.current++;
    const data = `${this.current}\n`;
    
    // Push data to buffer
    this.push(data);
  }
}

// ব্যবহার
const counter = new CounterStream(10);

counter.on('data', (chunk) => {
  console.log('Count:', chunk.toString().trim());
});

counter.on('end', () => {
  console.log('Counting complete');
});
```

### Readable from Array

```javascript
import { Readable } from 'stream';

function createArrayStream(array) {
  return Readable.from(array);
}

// ব্যবহার
const numbers = [1, 2, 3, 4, 5];
const stream = createArrayStream(numbers);

stream.on('data', (num) => {
  console.log('Number:', num);
});
```

### Readable from Generator

```javascript
import { Readable } from 'stream';

function* generateData() {
  yield 'First chunk\n';
  yield 'Second chunk\n';
  yield 'Third chunk\n';
}

const stream = Readable.from(generateData());

stream.pipe(process.stdout);
```

### Async Generator Stream

```javascript
import { Readable } from 'stream';

async function* asyncGenerator() {
  for (let i = 1; i <= 5; i++) {
    await new Promise(resolve => setTimeout(resolve, 100));
    yield `Item ${i}\n`;
  }
}

const stream = Readable.from(asyncGenerator());

stream.on('data', (chunk) => {
  process.stdout.write(chunk);
});
```

---

## Streams থেকে Data পড়া

### Method 1: 'data' Event (Flowing Mode)

```javascript
import { createReadStream } from 'fs';

const stream = createReadStream('file.txt', {
  encoding: 'utf8',
  highWaterMark: 16 * 1024 // 16KB chunks
});

let totalBytes = 0;

stream.on('data', (chunk) => {
  totalBytes += chunk.length;
  console.log(`Received ${chunk.length} bytes`);
});

stream.on('end', () => {
  console.log(`Total: ${totalBytes} bytes`);
});
```

### Method 2: 'readable' Event (Paused Mode)

```javascript
const stream = createReadStream('file.txt');

stream.on('readable', () => {
  let chunk;
  
  // Read all available data
  while ((chunk = stream.read()) !== null) {
    console.log('Chunk size:', chunk.length);
  }
});

stream.on('end', () => {
  console.log('Reading complete');
});
```

### Method 3: Async Iterator

```javascript
import { createReadStream } from 'fs';

async function readFile() {
  const stream = createReadStream('file.txt', {
    encoding: 'utf8'
  });
  
  for await (const chunk of stream) {
    console.log('Chunk:', chunk);
  }
  
  console.log('Done reading');
}

readFile();
```

### Method 4: Stream to String

```javascript
import { createReadStream } from 'fs';

async function streamToString(stream) {
  const chunks = [];
  
  for await (const chunk of stream) {
    chunks.push(chunk);
  }
  
  return Buffer.concat(chunks).toString('utf8');
}

// ব্যবহার
const stream = createReadStream('file.txt');
const content = await streamToString(stream);
console.log(content);
```

---

## Writable Streams তৈরি করা

### Built-in Writable Streams

```javascript
import { createWriteStream } from 'fs';
import { createServer } from 'http';

// File stream
const fileStream = createWriteStream('output.txt');

// HTTP response
createServer((req, res) => {
  // res is a writable stream
  res.write('Hello ');
  res.end('World');
}).listen(3000);

// Process stdout
process.stdout.write('Console output\n');
```

### Custom Writable Stream

```javascript
import { Writable } from 'stream';

class LogStream extends Writable {
  constructor(options) {
    super(options);
    this.lineCount = 0;
  }
  
  _write(chunk, encoding, callback) {
    // Process the chunk
    const lines = chunk.toString().split('\n');
    this.lineCount += lines.length - 1;
    
    // Log with line numbers
    lines.forEach((line, index) => {
      if (line.trim()) {
        console.log(`[${this.lineCount + index}] ${line}`);
      }
    });
    
    // Signal completion
    callback();
  }
  
  _final(callback) {
    console.log(`\nTotal lines written: ${this.lineCount}`);
    callback();
  }
}

// ব্যবহার
const logger = new LogStream();

logger.write('First line\n');
logger.write('Second line\n');
logger.end('Final line\n');
```

### Array Writer Stream

```javascript
import { Writable } from 'stream';

class ArrayWriterStream extends Writable {
  constructor(options) {
    super(options);
    this.data = [];
  }
  
  _write(chunk, encoding, callback) {
    this.data.push(chunk);
    callback();
  }
  
  getData() {
    return Buffer.concat(this.data);
  }
}

// ব্যবহার
const writer = new ArrayWriterStream();

writer.write('Hello ');
writer.write('World');
writer.end();

writer.on('finish', () => {
  console.log(writer.getData().toString());
});
```

---

## Streams-এ Data লেখা

### Basic Writing

```javascript
import { createWriteStream } from 'fs';

const stream = createWriteStream('output.txt');

// Writing data
stream.write('Line 1\n');
stream.write('Line 2\n');
stream.write('Line 3\n');

// End the stream
stream.end('Final line\n');

// Or end without data
// stream.end();

stream.on('finish', () => {
  console.log('All data written');
});
```

### Writing with Backpressure Handling

```javascript
const stream = createWriteStream('large-file.txt');

function writeMillionLines() {
  let i = 1000000;
  
  write();
  
  function write() {
    let ok = true;
    
    do {
      i--;
      
      if (i === 0) {
        // Last write
        stream.write('Final line\n');
        stream.end();
      } else {
        ok = stream.write(`Line ${i}\n`);
      }
    } while (i > 0 && ok);
    
    if (i > 0) {
      // Buffer full, wait for drain
      stream.once('drain', write);
    }
  }
}

writeMillionLines();

stream.on('finish', () => {
  console.log('Done writing 1 million lines');
});
```

---

## Streams Piping করা

### Basic Piping

```javascript
import { createReadStream, createWriteStream } from 'fs';

// Simple pipe
createReadStream('input.txt')
  .pipe(createWriteStream('output.txt'));

console.log('Copying file...');
```

### Piping with Events

```javascript
const readable = createReadStream('source.txt');
const writable = createWriteStream('destination.txt');

readable
  .pipe(writable)
  .on('finish', () => {
    console.log('Copy complete');
  })
  .on('error', (err) => {
    console.error('Error:', err);
  });
```

### Multiple Destinations

```javascript
const readable = createReadStream('data.txt');
const writable1 = createWriteStream('copy1.txt');
const writable2 = createWriteStream('copy2.txt');

// Pipe to multiple destinations
readable.pipe(writable1);
readable.pipe(writable2);

// Both files will have same content
```

### Unpipe

```javascript
const readable = createReadStream('file.txt');
const writable = createWriteStream('output.txt');

readable.pipe(writable);

setTimeout(() => {
  // Stop piping after 1 second
  readable.unpipe(writable);
  writable.end();
  console.log('Stopped piping');
}, 1000);
```

---

## Pipeline Function

`pipeline()` সব streams একসাথে chain করে এবং error automatically handle করে।

### Basic Pipeline

```javascript
import { pipeline } from 'stream/promises';
import { createReadStream, createWriteStream } from 'fs';
import { createGzip } from 'zlib';

// pipeline() with async/await
try {
  await pipeline(
    createReadStream('input.txt'),
    createGzip(),
    createWriteStream('output.txt.gz')
  );
  
  console.log('Pipeline successful');
} catch (err) {
  console.error('Pipeline failed:', err);
}
```

### Pipeline with Transform

```javascript
import { pipeline } from 'stream/promises';
import { Transform } from 'stream';

// Uppercase transform
const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  }
});

await pipeline(
  createReadStream('input.txt'),
  uppercase,
  createWriteStream('output.txt')
);
```

### Multiple Transforms Pipeline

```javascript
import { Transform } from 'stream';

// Remove whitespace
const trimmer = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().trim() + '\n');
  }
});

// Add line numbers
let lineNumber = 0;
const numberer = new Transform({
  transform(chunk, encoding, callback) {
    lineNumber++;
    callback(null, `${lineNumber}: ${chunk}`);
  }
});

await pipeline(
  createReadStream('input.txt'),
  trimmer,
  numberer,
  createWriteStream('output.txt')
);
```

---

## Streams Chaining করা

### Multi-step Processing

```javascript
import { createReadStream, createWriteStream } from 'fs';
import { createGzip } from 'zlib';
import { createCipheriv } from 'crypto';

const key = Buffer.alloc(32); // 256-bit key
const iv = Buffer.alloc(16);  // 128-bit IV

// Read → Compress → Encrypt → Write
createReadStream('secret.txt')
  .pipe(createGzip())
  .pipe(createCipheriv('aes-256-cbc', key, iv))
  .pipe(createWriteStream('secret.txt.gz.enc'))
  .on('finish', () => {
    console.log('File compressed and encrypted');
  });
```

### Decompression and Decryption Chain

```javascript
import { createDecipheriv } from 'crypto';
import { createGunzip } from 'zlib';

// Decrypt → Decompress → Write
createReadStream('secret.txt.gz.enc')
  .pipe(createDecipheriv('aes-256-cbc', key, iv))
  .pipe(createGunzip())
  .pipe(createWriteStream('secret-decrypted.txt'))
  .on('finish', () => {
    console.log('File decrypted and decompressed');
  });
```

---

## Streams-এ Error Handling

### Problem: Error Not Handled

```javascript
// ❌ ভুল: Error handlers নেই
createReadStream('missing.txt')
  .pipe(createWriteStream('output.txt'));
// Unhandled error crash করবে
```

### Solution 1: Individual Error Handlers

```javascript
// ✅ সঠিক: প্রতিটি stream-এ error handler
const readable = createReadStream('input.txt');
const writable = createWriteStream('output.txt');

readable.on('error', (err) => {
  console.error('Read error:', err);
});

writable.on('error', (err) => {
  console.error('Write error:', err);
});

readable.pipe(writable);
```

### Solution 2: Pipeline (Recommended)

```javascript
// ✅ Best: pipeline() automatically handles errors
import { pipeline } from 'stream/promises';

try {
  await pipeline(
    createReadStream('input.txt'),
    createGzip(),
    createWriteStream('output.gz')
  );
} catch (err) {
  console.error('Pipeline error:', err);
}
```

### Solution 3: pump Module

```javascript
import pump from 'pump';

pump(
  createReadStream('input.txt'),
  createGzip(),
  createWriteStream('output.gz'),
  (err) => {
    if (err) {
      console.error('Pump error:', err);
    } else {
      console.log('Success');
    }
  }
);
```

---

## Stream Performance Optimization

### Optimize highWaterMark

```javascript
// Default: 16KB
const defaultStream = createReadStream('file.txt');

// Optimized for large files: 1MB
const optimizedStream = createReadStream('large-file.txt', {
  highWaterMark: 1024 * 1024 // 1MB chunks
});

// Optimized for small frequent reads: 4KB
const smallStream = createReadStream('config.json', {
  highWaterMark: 4 * 1024 // 4KB chunks
});
```

### Parallel Stream Processing

```javascript
import { pipeline } from 'stream/promises';

async function processFiles(files) {
  const promises = files.map(file => 
    pipeline(
      createReadStream(file),
      processTransform(),
      createWriteStream(`processed-${file}`)
    )
  );
  
  await Promise.all(promises);
}

// Process multiple files in parallel
await processFiles(['file1.txt', 'file2.txt', 'file3.txt']);
```

### Stream Pooling

```javascript
class StreamPool {
  constructor(size) {
    this.size = size;
    this.active = 0;
    this.queue = [];
  }
  
  async process(stream, processor) {
    while (this.active >= this.size) {
      await new Promise(resolve => this.queue.push(resolve));
    }
    
    this.active++;
    
    try {
      await processor(stream);
    } finally {
      this.active--;
      const resolve = this.queue.shift();
      if (resolve) resolve();
    }
  }
}

// ব্যবহার
const pool = new StreamPool(5); // Max 5 concurrent streams

for (const file of files) {
  await pool.process(
    createReadStream(file),
    async (stream) => {
      // Process stream
    }
  );
}
```

---

## Object Mode Streams

Object mode streams JavaScript objects transport করে (Buffers/strings নয়)।

### Object Mode Readable Stream

```javascript
import { Readable } from 'stream';

const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

const userStream = Readable.from(users, {
  objectMode: true
});

userStream.on('data', (user) => {
  console.log('User:', user); // JavaScript object
});
```

### Object Mode Transform Stream

```javascript
import { Transform } from 'stream';

class JSONParserStream extends Transform {
  constructor() {
    super({ objectMode: true });
    this.buffer = '';
  }
  
  _transform(chunk, encoding, callback) {
    this.buffer += chunk.toString();
    const lines = this.buffer.split('\n');
    
    this.buffer = lines.pop();
    
    for (const line of lines) {
      if (line.trim()) {
        try {
          const obj = JSON.parse(line);
          this.push(obj); // Push object
        } catch (err) {
          this.emit('error', err);
        }
      }
    }
    
    callback();
  }
  
  _flush(callback) {
    if (this.buffer.trim()) {
      try {
        this.push(JSON.parse(this.buffer));
      } catch (err) {
        this.emit('error', err);
      }
    }
    callback();
  }
}

// ব্যবহার
createReadStream('data.ndjson')
  .pipe(new JSONParserStream())
  .on('data', (obj) => {
    console.log('Parsed:', obj);
  });
```

---

## Custom Streams Implementation

### Custom Duplex Stream

```javascript
import { Duplex } from 'stream';

class EchoStream extends Duplex {
  constructor(options) {
    super(options);
    this.buffer = [];
  }
  
  _read(size) {
    if (this.buffer.length > 0) {
      this.push(this.buffer.shift());
    }
  }
  
  _write(chunk, encoding, callback) {
    // Echo back what was written
    this.buffer.push(chunk);
    callback();
  }
}

const echo = new EchoStream();

// Write
echo.write('Hello\n');
echo.write('World\n');

// Read
echo.on('data', (data) => {
  console.log('Echo:', data.toString());
});
```

---

## Stream Use Cases

### Use Case 1: Large File Processing

```javascript
// Process 1GB log file
import { createReadStream } from 'fs';
import { createInterface } from 'readline';

const rl = createInterface({
  input: createReadStream('large-log.txt'),
  crlfDelay: Infinity
});

let errorCount = 0;

for await (const line of rl) {
  if (line.includes('ERROR')) {
    errorCount++;
  }
}

console.log(`Found ${errorCount} errors`);
```

### Use Case 2: HTTP File Upload

```javascript
import { createServer } from 'http';
import { createWriteStream } from 'fs';

createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const writeStream = createWriteStream('uploaded-file.dat');
    
    req
      .pipe(writeStream)
      .on('finish', () => {
        res.end('Upload complete');
      })
      .on('error', (err) => {
        res.statusCode = 500;
        res.end('Upload failed');
      });
  }
}).listen(3000);
```

### Use Case 3: Data Transformation Pipeline

```javascript
import { Transform } from 'stream';

// CSV to JSON pipeline
const csvToJson = new Transform({
  objectMode: true,
  transform(chunk, encoding, callback) {
    const lines = chunk.toString().split('\n');
    
    for (const line of lines) {
      if (line.trim()) {
        const [id, name, email] = line.split(',');
        this.push(JSON.stringify({ id, name, email }) + '\n');
      }
    }
    
    callback();
  }
});

await pipeline(
  createReadStream('users.csv'),
  csvToJson,
  createWriteStream('users.json')
);
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Creating Streams** - Custom readable/writable streams
2. **Reading/Writing** - Various methods and patterns
3. **Piping** - Connecting streams together
4. **Pipeline** - Error-safe stream chaining
5. **Error Handling** - Proper error management
6. **Performance** - Optimization techniques
7. **Object Mode** - Transporting JavaScript objects
8. **Custom Implementations** - Building custom streams

### মূল Points

- ✅ Use pipeline() for error-safe chaining
- ✅ Handle backpressure correctly
- ✅ Always add error handlers
- ✅ Choose appropriate highWaterMark
- ✅ Use object mode for structured data

---

**পরবর্তী Lesson**: [২৫. File Streams](./25-file-streams.md)

**আগের Lesson**: [২৩. Streams Fundamentals](./23-streams-fundamentals.md)

---

## References

- [Node.js Stream API](https://nodejs.org/api/stream.html)
- [Stream Handbook](https://github.com/substack/stream-handbook)
