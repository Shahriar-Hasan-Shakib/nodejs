# File Streams দিয়ে কাজ করা
> বড় ফাইল দক্ষভাবে পড়া এবং লেখা

## বিষয়সূচি
- [File Streams পরিচিতি](#file-streams-পরিচিতি)
- [fs.createReadStream()](#fscreatereadstream)
- [fs.createWriteStream()](#fscreatewritestream)
- [বড় ফাইল পড়া](#বড়-ফাইল-পড়া)
- [বড় ফাইল লেখা](#বড়-ফাইল-লেখা)
- [Streams দিয়ে ফাইল Copy করা](#streams-দিয়ে-ফাইল-copy-করা)
- [File Upload হ্যান্ডল করা](#file-upload-হ্যান্ডল-করা)
- [Stream Options এবং highWaterMark](#stream-options-এবং-highwatermark)
- [Best Practices](#best-practices)
- [সাধারণ ভুল এবং সমাধান](#সাধারণ-ভুল-এবং-সমাধান)

---

## File Streams পরিচিতি

File streams হল Node.js-এর সবচেয়ে শক্তিশালী এবং মেমরি-দক্ষ উপায় বড় ফাইল নিয়ে কাজ করার জন্য। সাধারণ `fs.readFile()` বা `fs.writeFile()` পুরো ফাইল মেমরিতে লোড করে, কিন্তু streams ছোট chunks এ ডেটা প্রসেস করে।

### কেন File Streams ব্যবহার করবেন?

✅ **মেমরি দক্ষতা**: বড় ফাইল (GB সাইজ) সহজে হ্যান্ডল করা যায়  
✅ **Performance**: ডেটা আসার সাথে সাথে প্রসেস করা যায়  
✅ **Backpressure**: স্বয়ংক্রিয়ভাবে ডেটা flow নিয়ন্ত্রণ  
✅ **Streaming**: রিয়েল-টাইম ডেটা প্রসেসিং

---

## fs.createReadStream()

`fs.createReadStream()` একটি Readable Stream তৈরি করে যা ফাইল থেকে ডেটা পড়ে।

### মৌলিক ব্যবহার

```javascript
import fs from 'fs';

// একটি read stream তৈরি করুন
const readStream = fs.createReadStream('large-file.txt', {
  encoding: 'utf8', // ডেটা string হিসেবে পড়ুন
  highWaterMark: 64 * 1024 // 64 KB chunks (default: 64 KB)
});

// ডেটা পড়া শুরু করুন
readStream.on('data', (chunk) => {
  console.log('নতুন chunk পেয়েছি:', chunk.length, 'bytes');
  console.log('Content:', chunk);
});

// ফাইল পড়া শেষ
readStream.on('end', () => {
  console.log('ফাইল পড়া সম্পন্ন হয়েছে');
});

// Error handling
readStream.on('error', (error) => {
  console.error('Error:', error.message);
});
```

### Options

```javascript
const options = {
  // Encoding: 'utf8', 'ascii', 'base64', ইত্যাদি
  encoding: 'utf8',
  
  // High water mark: প্রতি chunk এর সাইজ (bytes)
  highWaterMark: 64 * 1024, // 64 KB
  
  // Start position: কোথা থেকে পড়া শুরু করবেন
  start: 0,
  
  // End position: কোথায় পড়া শেষ করবেন
  end: 1000,
  
  // Flags: file opening flags
  flags: 'r' // 'r' = read
};

const stream = fs.createReadStream('file.txt', options);
```

### নির্দিষ্ট অংশ পড়া

```javascript
// ফাইলের প্রথম 100 bytes পড়ুন
const partialStream = fs.createReadStream('file.txt', {
  start: 0,
  end: 99 // 0-indexed, inclusive
});

partialStream.on('data', (chunk) => {
  console.log('Data:', chunk.toString());
});

// ফাইলের মাঝখান থেকে পড়ুন
const middleStream = fs.createReadStream('file.txt', {
  start: 1000,
  end: 1999 // 1000 bytes পড়বে
});
```

---

## fs.createWriteStream()

`fs.createWriteStream()` একটি Writable Stream তৈরি করে যা ফাইলে ডেটা লেখে।

### মৌলিক ব্যবহার

```javascript
import fs from 'fs';

// একটি write stream তৈরি করুন
const writeStream = fs.createWriteStream('output.txt', {
  encoding: 'utf8',
  flags: 'w' // 'w' = write (overwrite), 'a' = append
});

// ডেটা লেখা
writeStream.write('প্রথম লাইন\n');
writeStream.write('দ্বিতীয় লাইন\n');
writeStream.write('তৃতীয় লাইন\n');

// Stream শেষ করুন
writeStream.end('শেষ লাইন\n');

// লেখা সম্পন্ন হলে
writeStream.on('finish', () => {
  console.log('ফাইল লেখা সম্পন্ন হয়েছে');
});

// Error handling
writeStream.on('error', (error) => {
  console.error('Error:', error.message);
});
```

### Options

```javascript
const options = {
  // Encoding
  encoding: 'utf8',
  
  // Flags: 'w' (write), 'a' (append), 'wx' (exclusive write)
  flags: 'w',
  
  // Mode: file permissions (octal)
  mode: 0o666,
  
  // Start: কোথা থেকে লেখা শুরু করবেন
  start: 0,
  
  // High water mark
  highWaterMark: 16 * 1024 // 16 KB
};

const stream = fs.createWriteStream('output.txt', options);
```

### Backpressure হ্যান্ডল করা

```javascript
const writeStream = fs.createWriteStream('large-output.txt');

function writeMillionLines() {
  let i = 0;
  
  function write() {
    let ok = true;
    
    // যতক্ষণ buffer full না হয় ততক্ষণ লিখুন
    while (i < 1000000 && ok) {
      i++;
      const line = `লাইন ${i}\n`;
      
      // write() false return করলে buffer full
      ok = writeStream.write(line);
    }
    
    if (i < 1000000) {
      // Buffer drain হওয়ার জন্য অপেক্ষা করুন
      writeStream.once('drain', write);
    } else {
      // সব ডেটা লেখা শেষ
      writeStream.end();
    }
  }
  
  write();
}

writeMillionLines();

writeStream.on('finish', () => {
  console.log('১ মিলিয়ন লাইন লেখা সম্পন্ন');
});
```

---

## বড় ফাইল পড়া

বড় ফাইল পড়ার সময় streams ব্যবহার করলে মেমরি সাশ্রয় হয়।

### উদাহরণ: Log File পড়া এবং বিশ্লেষণ

```javascript
import fs from 'fs';
import readline from 'readline';

// Log file থেকে error খুঁজুন
function findErrors(filePath) {
  const readStream = fs.createReadStream(filePath);
  
  // Readline interface তৈরি করুন
  const rl = readline.createInterface({
    input: readStream,
    crlfDelay: Infinity
  });
  
  let errorCount = 0;
  let lineNumber = 0;
  
  rl.on('line', (line) => {
    lineNumber++;
    
    if (line.includes('ERROR') || line.includes('FATAL')) {
      errorCount++;
      console.log(`Line ${lineNumber}: ${line}`);
    }
  });
  
  rl.on('close', () => {
    console.log(`\nমোট errors পাওয়া গেছে: ${errorCount}`);
  });
  
  readStream.on('error', (error) => {
    console.error('Error reading file:', error.message);
  });
}

findErrors('application.log');
```

### উদাহরণ: CSV File পড়া

```javascript
import fs from 'fs';
import readline from 'readline';

function processCSV(filePath) {
  const readStream = fs.createReadStream(filePath);
  
  const rl = readline.createInterface({
    input: readStream,
    crlfDelay: Infinity
  });
  
  let headers = null;
  const records = [];
  
  rl.on('line', (line) => {
    const values = line.split(',');
    
    if (!headers) {
      // প্রথম লাইন headers
      headers = values;
    } else {
      // ডেটা লাইন
      const record = {};
      headers.forEach((header, index) => {
        record[header] = values[index];
      });
      records.push(record);
    }
  });
  
  rl.on('close', () => {
    console.log(`মোট records: ${records.length}`);
    console.log('প্রথম record:', records[0]);
  });
}

processCSV('data.csv');
```

---

## বড় ফাইল লেখা

বড় ফাইল লেখার সময় streams ব্যবহার করলে মেমরি overflow হয় না।

### উদাহরণ: বড় JSON File তৈরি করা

```javascript
import fs from 'fs';

function generateLargeJSON(outputPath, count) {
  const writeStream = fs.createWriteStream(outputPath);
  
  // JSON array শুরু
  writeStream.write('[\n');
  
  let i = 0;
  
  function write() {
    let ok = true;
    
    while (i < count && ok) {
      const record = {
        id: i + 1,
        name: `User ${i + 1}`,
        email: `user${i + 1}@example.com`,
        timestamp: new Date().toISOString()
      };
      
      const line = i === 0 
        ? `  ${JSON.stringify(record)}`
        : `,\n  ${JSON.stringify(record)}`;
      
      ok = writeStream.write(line);
      i++;
    }
    
    if (i < count) {
      // Drain event এর জন্য অপেক্ষা করুন
      writeStream.once('drain', write);
    } else {
      // JSON array শেষ
      writeStream.end('\n]');
    }
  }
  
  write();
  
  writeStream.on('finish', () => {
    console.log(`${count} records লেখা সম্পন্ন`);
  });
  
  writeStream.on('error', (error) => {
    console.error('Error:', error.message);
  });
}

// ১০ মিলিয়ন records তৈরি করুন
generateLargeJSON('large-data.json', 10000000);
```

### উদাহরণ: Log File তৈরি করা

```javascript
import fs from 'fs';

class Logger {
  constructor(filePath) {
    this.stream = fs.createWriteStream(filePath, {
      flags: 'a' // append mode
    });
  }
  
  log(level, message) {
    const timestamp = new Date().toISOString();
    const logEntry = `[${timestamp}] [${level}] ${message}\n`;
    this.stream.write(logEntry);
  }
  
  info(message) {
    this.log('INFO', message);
  }
  
  error(message) {
    this.log('ERROR', message);
  }
  
  warn(message) {
    this.log('WARN', message);
  }
  
  close() {
    return new Promise((resolve) => {
      this.stream.end(() => {
        resolve();
      });
    });
  }
}

// ব্যবহার
const logger = new Logger('app.log');

logger.info('Application started');
logger.error('Something went wrong');
logger.warn('This is a warning');

// Application শেষ হলে
process.on('exit', () => {
  logger.close();
});
```

---

## Streams দিয়ে ফাইল Copy করা

Streams ব্যবহার করে ফাইল copy করা খুবই সহজ এবং মেমরি-দক্ষ।

### মৌলিক ফাইল Copy

```javascript
import fs from 'fs';

function copyFile(source, destination) {
  const readStream = fs.createReadStream(source);
  const writeStream = fs.createWriteStream(destination);
  
  // Pipe ব্যবহার করে copy করুন
  readStream.pipe(writeStream);
  
  readStream.on('error', (error) => {
    console.error('Read error:', error.message);
  });
  
  writeStream.on('error', (error) => {
    console.error('Write error:', error.message);
  });
  
  writeStream.on('finish', () => {
    console.log('ফাইল copy সম্পন্ন');
  });
}

copyFile('source.txt', 'destination.txt');
```

### Pipeline ব্যবহার করে (প্রস্তাবিত)

```javascript
import fs from 'fs';
import { pipeline } from 'stream/promises';

async function copyFile(source, destination) {
  try {
    await pipeline(
      fs.createReadStream(source),
      fs.createWriteStream(destination)
    );
    console.log('ফাইল copy সম্পন্ন');
  } catch (error) {
    console.error('Copy error:', error.message);
  }
}

await copyFile('source.txt', 'destination.txt');
```

### Progress সহ Copy

```javascript
import fs from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';

function createProgressTransform(totalSize) {
  let transferred = 0;
  
  return new Transform({
    transform(chunk, encoding, callback) {
      transferred += chunk.length;
      const percentage = ((transferred / totalSize) * 100).toFixed(2);
      
      process.stdout.write(`\rProgress: ${percentage}%`);
      
      callback(null, chunk);
    }
  });
}

async function copyFileWithProgress(source, destination) {
  try {
    // ফাইলের size জানুন
    const stats = await fs.promises.stat(source);
    const totalSize = stats.size;
    
    await pipeline(
      fs.createReadStream(source),
      createProgressTransform(totalSize),
      fs.createWriteStream(destination)
    );
    
    console.log('\n✅ Copy সম্পন্ন');
  } catch (error) {
    console.error('Error:', error.message);
  }
}

await copyFileWithProgress('large-file.zip', 'backup.zip');
```

---

## File Upload হ্যান্ডল করা

HTTP request থেকে file upload হ্যান্ডল করার জন্য streams খুবই কার্যকর।

### মৌলিক File Upload

```javascript
import http from 'http';
import fs from 'fs';
import path from 'path';

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const filename = req.headers['x-filename'] || 'uploaded-file';
    const filepath = path.join('uploads', filename);
    
    // Upload directory নিশ্চিত করুন
    fs.mkdirSync('uploads', { recursive: true });
    
    const writeStream = fs.createWriteStream(filepath);
    
    // Request body সরাসরি ফাইলে লিখুন
    req.pipe(writeStream);
    
    writeStream.on('finish', () => {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({
        success: true,
        message: 'File uploaded successfully',
        filename
      }));
    });
    
    writeStream.on('error', (error) => {
      console.error('Upload error:', error.message);
      res.writeHead(500);
      res.end('Upload failed');
    });
  } else {
    res.writeHead(404);
    res.end('Not found');
  }
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### Size Limit সহ Upload

```javascript
import http from 'http';
import fs from 'fs';
import { Transform } from 'stream';

// Size limit transform stream
class SizeLimitStream extends Transform {
  constructor(maxSize) {
    super();
    this.maxSize = maxSize;
    this.size = 0;
  }
  
  _transform(chunk, encoding, callback) {
    this.size += chunk.length;
    
    if (this.size > this.maxSize) {
      // Size limit exceed
      callback(new Error('File size exceeds limit'));
    } else {
      callback(null, chunk);
    }
  }
}

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const filename = 'uploaded-file.dat';
    const writeStream = fs.createWriteStream(filename);
    const maxSize = 10 * 1024 * 1024; // 10 MB
    const limitStream = new SizeLimitStream(maxSize);
    
    req
      .pipe(limitStream)
      .pipe(writeStream)
      .on('finish', () => {
        res.writeHead(200);
        res.end('Upload successful');
      })
      .on('error', (error) => {
        // ফাইল মুছে ফেলুন
        fs.unlink(filename, () => {});
        
        res.writeHead(413, { 'Content-Type': 'text/plain' });
        res.end('File too large');
      });
  } else {
    res.writeHead(404);
    res.end('Not found');
  }
});

server.listen(3000);
```

---

## Stream Options এবং highWaterMark

`highWaterMark` হল internal buffer এর সাইজ যা stream কতটা ডেটা একসাথে রাখবে তা নির্ধারণ করে।

### highWaterMark বোঝা

```javascript
import fs from 'fs';

// ছোট chunks (1 KB)
const smallChunks = fs.createReadStream('file.txt', {
  highWaterMark: 1024 // 1 KB
});

smallChunks.on('data', (chunk) => {
  console.log('Small chunk:', chunk.length); // ~1024 bytes
});

// বড় chunks (1 MB)
const largeChunks = fs.createReadStream('file.txt', {
  highWaterMark: 1024 * 1024 // 1 MB
});

largeChunks.on('data', (chunk) => {
  console.log('Large chunk:', chunk.length); // ~1048576 bytes
});
```

### Performance Tuning

```javascript
import fs from 'fs';

// Fast read/write (বড় chunks)
function fastCopy(source, destination) {
  const readStream = fs.createReadStream(source, {
    highWaterMark: 256 * 1024 // 256 KB chunks
  });
  
  const writeStream = fs.createWriteStream(destination, {
    highWaterMark: 256 * 1024
  });
  
  readStream.pipe(writeStream);
}

// Memory-efficient (ছোট chunks)
function efficientCopy(source, destination) {
  const readStream = fs.createReadStream(source, {
    highWaterMark: 16 * 1024 // 16 KB chunks
  });
  
  const writeStream = fs.createWriteStream(destination, {
    highWaterMark: 16 * 1024
  });
  
  readStream.pipe(writeStream);
}
```

### অন্যান্য গুরুত্বপূর্ণ Options

```javascript
import fs from 'fs';

const advancedOptions = {
  // File opening flags
  flags: 'r',        // 'r': read, 'w': write, 'a': append
                     // 'r+': read/write, 'w+': read/write (create)
                     // 'a+': read/append, 'wx': exclusive write
  
  // File encoding
  encoding: 'utf8',  // 'utf8', 'ascii', 'base64', 'hex', etc.
                     // null for Buffer
  
  // File descriptor (already opened file)
  fd: null,
  
  // File mode (permissions)
  mode: 0o666,       // rw-rw-rw-
  
  // Auto close file descriptor
  autoClose: true,
  
  // Emit 'close' event
  emitClose: true,
  
  // Start reading position
  start: 0,
  
  // End reading position
  end: Infinity,
  
  // Internal buffer size
  highWaterMark: 64 * 1024 // 64 KB
};

const stream = fs.createReadStream('file.txt', advancedOptions);
```

---

## Best Practices

### ✅ যখন File Streams ব্যবহার করবেন

```javascript
// বড় ফাইল (> 1 MB)
const readStream = fs.createReadStream('large-video.mp4');

// রিয়েল-টাইম processing
readStream.on('data', (chunk) => {
  processChunk(chunk);
});

// Network streaming
readStream.pipe(httpResponse);
```

### ❌ যখন File Streams ব্যবহার করবেন না

```javascript
// ছোট ফাইল (< 100 KB)
// এখানে fs.readFile() ভালো
const content = await fs.promises.readFile('config.json', 'utf8');

// একবারে সব ডেটা দরকার
// Stream ব্যবহার করলে জটিল হবে
const data = await fs.promises.readFile('data.json', 'utf8');
const parsed = JSON.parse(data);
```

### Error Handling সবসময় করুন

```javascript
import fs from 'fs';
import { pipeline } from 'stream/promises';

async function safeCopy(source, destination) {
  try {
    await pipeline(
      fs.createReadStream(source),
      fs.createWriteStream(destination)
    );
    console.log('✅ Success');
  } catch (error) {
    console.error('❌ Error:', error.message);
    
    // Cleanup: incomplete file মুছে ফেলুন
    try {
      await fs.promises.unlink(destination);
    } catch (cleanupError) {
      // Ignore cleanup errors
    }
  }
}
```

### Pipeline ব্যবহার করুন

```javascript
import { pipeline } from 'stream/promises';
import fs from 'fs';
import zlib from 'zlib';

// ❌ Manual piping (error handling কঠিন)
readStream
  .pipe(gzipStream)
  .pipe(writeStream);

// ✅ Pipeline (automatic error handling)
await pipeline(
  fs.createReadStream('input.txt'),
  zlib.createGzip(),
  fs.createWriteStream('output.txt.gz')
);
```

---

## সাধারণ ভুল এবং সমাধান

### ❌ ভুল: Backpressure Ignore করা

```javascript
// এটি করবেন না - memory overflow হতে পারে
const writeStream = fs.createWriteStream('output.txt');

for (let i = 0; i < 1000000; i++) {
  writeStream.write(`Line ${i}\n`);
}
```

### ✅ সঠিক: Backpressure Handle করা

```javascript
const writeStream = fs.createWriteStream('output.txt');
let i = 0;

function write() {
  let ok = true;
  
  while (i < 1000000 && ok) {
    ok = writeStream.write(`Line ${i}\n`);
    i++;
  }
  
  if (i < 1000000) {
    writeStream.once('drain', write);
  } else {
    writeStream.end();
  }
}

write();
```

### ❌ ভুল: Error Handling না করা

```javascript
// এটি করবেন না
const readStream = fs.createReadStream('file.txt');
readStream.pipe(writeStream); // error handling নেই
```

### ✅ সঠিক: Proper Error Handling

```javascript
import { pipeline } from 'stream/promises';

try {
  await pipeline(readStream, writeStream);
} catch (error) {
  console.error('Error:', error.message);
}
```

### ❌ ভুল: Stream শেষ না করা

```javascript
// এটি করবেন না - ফাইল সম্পূর্ণ লেখা হবে না
const writeStream = fs.createWriteStream('output.txt');
writeStream.write('Hello');
// writeStream.end() call করা হয়নি
```

### ✅ সঠিক: Stream Properly Close করা

```javascript
const writeStream = fs.createWriteStream('output.txt');
writeStream.write('Hello');
writeStream.end('\n'); // সবসময় end() call করুন
```

### ❌ ভুল: ছোট ফাইলের জন্য Stream

```javascript
// 10 KB config file এর জন্য stream অপ্রয়োজনীয়
const stream = fs.createReadStream('config.json');
```

### ✅ সঠিক: ছোট ফাইলের জন্য Simple Read

```javascript
// ছোট ফাইলের জন্য এটি ভালো
const content = await fs.promises.readFile('config.json', 'utf8');
```

---

## সারাংশ

File streams হল Node.js-এ বড় ফাইল নিয়ে কাজ করার সবচেয়ে কার্যকর উপায়। এই lesson এ আমরা শিখলাম:

- ✅ `fs.createReadStream()` দিয়ে ফাইল পড়া
- ✅ `fs.createWriteStream()` দিয়ে ফাইল লেখা
- ✅ Streams দিয়ে ফাইল copy করা
- ✅ File upload হ্যান্ডল করা
- ✅ `highWaterMark` এবং performance tuning
- ✅ Backpressure properly হ্যান্ডল করা

File streams ব্যবহার করলে আপনার application মেমরি-দক্ষ এবং scalable হবে! 🚀

---

**পরবর্তী**: [Part 6: Child Processes](../06-child-processes-clustering/26-child-processes.md)
