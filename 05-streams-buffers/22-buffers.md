# ২২. Buffers

> Binary Data Handling in Node.js

## বিষয়সূচি
- [Buffers কী?](#buffers-কী)
- [Buffers তৈরি করা](#buffers-তৈরি-করা)
- [Buffer থেকে পড়া](#buffer-থেকে-পড়া)
- [Buffer-এ লেখা](#buffer-এ-লেখা)
- [Buffer Length এবং Size](#buffer-length-এবং-size)
- [Buffer Concatenation](#buffer-concatenation)
- [Buffer Comparison](#buffer-comparison)
- [Buffer এবং String Encoding](#buffer-এবং-string-encoding)
- [Buffer Slicing](#buffer-slicing)
- [Buffer Performance](#buffer-performance)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Buffers কী?

**Buffer** হল Node.js-এ **binary data handle করার mechanism**। এটি **raw memory allocation** যা JavaScript-এর বাইরে, V8 heap-এর বাইরে।

**কেন Buffers প্রয়োজন?**
- ✅ Binary data (images, videos, files) handle করতে
- ✅ Network protocols যেখানে binary data আসে
- ✅ File system operations
- ✅ Cryptographic operations
- ✅ Stream processing

### JavaScript এবং Binary Data

```javascript
// JavaScript strings Unicode-based, binary data-র জন্য নয়
const text = 'Hello'; // String (text)

// Buffer binary data represent করে
const buffer = Buffer.from('Hello'); // Buffer (binary)

console.log(text); // Hello
console.log(buffer); // <Buffer 48 65 6c 6c 6f>
console.log(buffer.toString()); // Hello
```

---

## Buffers তৈরি করা

### Buffer.alloc() - Safe Initialization

```javascript
// 10 bytes-এর buffer তৈরি করা (সব 0)
const buf1 = Buffer.alloc(10);
console.log(buf1); // <Buffer 00 00 00 00 00 00 00 00 00 00>

// Fill value দিয়ে তৈরি করা
const buf2 = Buffer.alloc(5, 'a');
console.log(buf2); // <Buffer 61 61 61 61 61>
console.log(buf2.toString()); // aaaaa

// Specific byte value
const buf3 = Buffer.alloc(3, 0xFF);
console.log(buf3); // <Buffer ff ff ff>
```

### Buffer.allocUnsafe() - Fast but Unsafe

```javascript
// ⚠️ Fast কিন্তু old memory contain করতে পারে
const buf = Buffer.allocUnsafe(10);
console.log(buf); // May contain old data

// Safe করার জন্য fill করুন
buf.fill(0);
console.log(buf); // <Buffer 00 00 00 00 00 00 00 00 00 00>
```

### Buffer.from() - From Existing Data

```javascript
// String থেকে buffer
const buf1 = Buffer.from('Hello');
console.log(buf1); // <Buffer 48 65 6c 6c 6f>

// Array থেকে buffer
const buf2 = Buffer.from([72, 101, 108, 108, 111]);
console.log(buf2.toString()); // Hello

// Another buffer থেকে (copy)
const buf3 = Buffer.from(buf1);
console.log(buf3.toString()); // Hello

// ArrayBuffer থেকে
const arr = new Uint8Array([1, 2, 3]);
const buf4 = Buffer.from(arr);
console.log(buf4); // <Buffer 01 02 03>
```

### Encoding Options

```javascript
// বিভিন্ন encoding
const bufUtf8 = Buffer.from('Hello', 'utf8');
const bufHex = Buffer.from('48656c6c6f', 'hex');
const bufBase64 = Buffer.from('SGVsbG8=', 'base64');

console.log(bufUtf8.toString()); // Hello
console.log(bufHex.toString()); // Hello
console.log(bufBase64.toString()); // Hello
```

---

## Buffer থেকে পড়া

### toString() Method

```javascript
const buf = Buffer.from('Hello World');

// Full buffer to string
console.log(buf.toString()); // Hello World

// Specific encoding
console.log(buf.toString('hex')); // 48656c6c6f20576f726c64
console.log(buf.toString('base64')); // SGVsbG8gV29ybGQ=

// Partial buffer
console.log(buf.toString('utf8', 0, 5)); // Hello
console.log(buf.toString('utf8', 6)); // World
```

### Individual Bytes পড়া

```javascript
const buf = Buffer.from('Hello');

// Array notation দিয়ে
console.log(buf[0]); // 72 (H)
console.log(buf[1]); // 101 (e)

// readUInt8 method
console.log(buf.readUInt8(0)); // 72
console.log(buf.readUInt8(1)); // 101

// Loop করে সব bytes পড়া
for (let i = 0; i < buf.length; i++) {
  console.log(`Byte ${i}: ${buf[i]} (${String.fromCharCode(buf[i])})`);
}
```

### Multi-byte Values পড়া

```javascript
const buf = Buffer.allocUnsafe(4);

// 16-bit integer লেখা
buf.writeUInt16BE(0x1234, 0);
buf.writeUInt16BE(0x5678, 2);

// পড়া
console.log(buf.readUInt16BE(0).toString(16)); // 1234
console.log(buf.readUInt16BE(2).toString(16)); // 5678

// 32-bit integer
const buf32 = Buffer.allocUnsafe(4);
buf32.writeUInt32BE(0x12345678, 0);
console.log(buf32.readUInt32BE(0).toString(16)); // 12345678
```

---

## Buffer-এ লেখা

### write() Method

```javascript
const buf = Buffer.alloc(10);

// String লেখা
const bytesWritten = buf.write('Hello');
console.log(bytesWritten); // 5
console.log(buf.toString()); // Hello

// Offset দিয়ে লেখা
buf.write('World', 5);
console.log(buf.toString()); // HelloWorld
```

### Array Notation দিয়ে লেখা

```javascript
const buf = Buffer.alloc(3);

buf[0] = 72;  // H
buf[1] = 105; // i
buf[2] = 33;  // !

console.log(buf.toString()); // Hi!
```

### writeInt/writeUInt Methods

```javascript
const buf = Buffer.allocUnsafe(8);

// 8-bit unsigned integer
buf.writeUInt8(255, 0);
console.log(buf.readUInt8(0)); // 255

// 16-bit big-endian
buf.writeUInt16BE(0x1234, 1);
console.log(buf.readUInt16BE(1).toString(16)); // 1234

// 32-bit little-endian
buf.writeUInt32LE(0x12345678, 3);
console.log(buf.readUInt32LE(3).toString(16)); // 12345678
```

### fill() Method

```javascript
const buf = Buffer.alloc(10);

// Single value দিয়ে fill করা
buf.fill(0x41); // ASCII 'A'
console.log(buf.toString()); // AAAAAAAAAA

// String দিয়ে fill
buf.fill('abc');
console.log(buf.toString()); // abcabcabca

// Range specify করা
buf.fill('X', 0, 5);
console.log(buf.toString()); // XXXXXabca
```

---

## Buffer Length এবং Size

### length Property

```javascript
const buf = Buffer.from('Hello');

console.log(buf.length); // 5 bytes
console.log(buf.byteLength); // 5 bytes (same)

// Unicode characters
const bufUnicode = Buffer.from('হ্যালো');
console.log(bufUnicode.length); // Byte count (varies)
console.log('হ্যালো'.length); // Character count
```

### Buffer.byteLength()

```javascript
// String-এর actual byte length check করা
console.log(Buffer.byteLength('Hello')); // 5
console.log(Buffer.byteLength('হ্যালো')); // 15 (UTF-8)
console.log(Buffer.byteLength('Hello', 'utf16le')); // 10

// বিভিন্ন encoding
const text = 'Node.js';
console.log(Buffer.byteLength(text, 'utf8')); // 7
console.log(Buffer.byteLength(text, 'utf16le')); // 14
console.log(Buffer.byteLength(text, 'base64')); // 5
```

---

## Buffer Concatenation

### Buffer.concat()

```javascript
const buf1 = Buffer.from('Hello ');
const buf2 = Buffer.from('World');
const buf3 = Buffer.from('!');

// Multiple buffers concatenate করা
const combined = Buffer.concat([buf1, buf2, buf3]);
console.log(combined.toString()); // Hello World!

// Total length specify করা
const limited = Buffer.concat([buf1, buf2], 10);
console.log(limited.toString()); // Hello Worl
```

### Manual Concatenation

```javascript
const chunks = [];
let totalLength = 0;

// Collecting chunks
chunks.push(Buffer.from('Part1'));
chunks.push(Buffer.from('Part2'));
chunks.push(Buffer.from('Part3'));

// Total length calculate করা
for (const chunk of chunks) {
  totalLength += chunk.length;
}

// Concatenate করা
const result = Buffer.concat(chunks, totalLength);
console.log(result.toString()); // Part1Part2Part3
```

---

## Buffer Comparison

### equals() Method

```javascript
const buf1 = Buffer.from('ABC');
const buf2 = Buffer.from('ABC');
const buf3 = Buffer.from('abc');

console.log(buf1.equals(buf2)); // true
console.log(buf1.equals(buf3)); // false (case-sensitive)
```

### compare() Method

```javascript
const buf1 = Buffer.from('ABC');
const buf2 = Buffer.from('BCD');
const buf3 = Buffer.from('ABC');

console.log(buf1.compare(buf2)); // -1 (buf1 < buf2)
console.log(buf2.compare(buf1)); // 1 (buf2 > buf1)
console.log(buf1.compare(buf3)); // 0 (equal)

// Sorting buffers
const buffers = [
  Buffer.from('ZZZ'),
  Buffer.from('AAA'),
  Buffer.from('BBB')
];

buffers.sort(Buffer.compare);
console.log(buffers.map(b => b.toString())); // ['AAA', 'BBB', 'ZZZ']
```

---

## Buffer এবং String Encoding

Node.js বিভিন্ন encoding support করে:

### Supported Encodings

```javascript
const text = 'Hello World';

// 1. UTF-8 (default)
const utf8 = Buffer.from(text, 'utf8');
console.log(utf8.toString('utf8'));

// 2. UTF-16LE
const utf16 = Buffer.from(text, 'utf16le');
console.log(utf16.toString('utf16le'));

// 3. Latin1 (binary)
const latin1 = Buffer.from(text, 'latin1');
console.log(latin1.toString('latin1'));

// 4. Base64
const base64 = Buffer.from(text).toString('base64');
console.log(base64); // SGVsbG8gV29ybGQ=
console.log(Buffer.from(base64, 'base64').toString());

// 5. Hex
const hex = Buffer.from(text).toString('hex');
console.log(hex); // 48656c6c6f20576f726c64
console.log(Buffer.from(hex, 'hex').toString());

// 6. ASCII
const ascii = Buffer.from(text, 'ascii');
console.log(ascii.toString('ascii'));
```

### Encoding Conversion

```javascript
// UTF-8 to Base64
function toBase64(str) {
  return Buffer.from(str, 'utf8').toString('base64');
}

// Base64 to UTF-8
function fromBase64(base64Str) {
  return Buffer.from(base64Str, 'base64').toString('utf8');
}

const original = 'Hello Node.js!';
const encoded = toBase64(original);
const decoded = fromBase64(encoded);

console.log('Original:', original);
console.log('Base64:', encoded);
console.log('Decoded:', decoded);
```

---

## Buffer Slicing

### slice() Method

```javascript
const buf = Buffer.from('Hello World');

// Slice করা (view তৈরি করে, copy নয়)
const slice1 = buf.slice(0, 5);
console.log(slice1.toString()); // Hello

const slice2 = buf.slice(6);
console.log(slice2.toString()); // World

// ⚠️ Warning: Slice modifies original
slice1[0] = 0x4A; // J
console.log(buf.toString()); // Jello World
console.log(slice1.toString()); // Jello
```

### subarray() Method (Recommended)

```javascript
const buf = Buffer.from('Hello World');

// subarray() slice()-এর alias (Node.js 10+)
const sub = buf.subarray(0, 5);
console.log(sub.toString()); // Hello
```

### Creating Independent Copy

```javascript
const original = Buffer.from('Hello');

// ❌ Slice shares memory
const slice = original.slice();
slice[0] = 0x4A;
console.log(original.toString()); // Jello

// ✅ Buffer.from() creates copy
const copy = Buffer.from(original);
copy[0] = 0x48;
console.log(original.toString()); // Jello (unchanged)
console.log(copy.toString()); // Hello
```

---

## Buffer Performance

### Performance Tips

```javascript
// ✅ ভালো: Reuse buffers
const pool = Buffer.allocUnsafe(1024);
let offset = 0;

function writeData(data) {
  const len = Buffer.byteLength(data);
  pool.write(data, offset);
  offset += len;
}

// ✅ ভালো: Pre-allocate করা
const largeBuffer = Buffer.alloc(1024 * 1024); // 1MB

// ❌ এড়িয়ে চলুন: Multiple small allocations
for (let i = 0; i < 1000; i++) {
  const buf = Buffer.alloc(100); // Bad!
}

// ✅ ভালো: Single large allocation
const bigBuf = Buffer.alloc(100 * 1000);
```

### Buffer Pooling

```javascript
// Node.js internally pools small buffers
const buf1 = Buffer.allocUnsafe(100); // From pool
const buf2 = Buffer.allocUnsafe(100); // From pool

// Large buffers not pooled
const largeBuf = Buffer.allocUnsafe(8192); // Direct allocation
```

---

## Best Practices

### ✅ DO: Use Buffer.alloc() for Safety

```javascript
// ✅ Safe - initialized to zero
const safe = Buffer.alloc(10);

// ⚠️ Fast but unsafe - may contain sensitive data
const unsafe = Buffer.allocUnsafe(10);
unsafe.fill(0); // Make it safe
```

### ✅ DO: Handle Encoding Properly

```javascript
// ✅ Explicit encoding
const buf = Buffer.from('Hello', 'utf8');
const str = buf.toString('utf8');

// ❌ Implicit encoding (assumes utf8)
const buf2 = Buffer.from('Hello');
const str2 = buf2.toString();
```

### ✅ DO: Check Buffer Length

```javascript
function safeRead(buf, index) {
  if (index >= 0 && index < buf.length) {
    return buf[index];
  }
  throw new Error('Index out of bounds');
}
```

### ✅ DO: Use Appropriate Methods

```javascript
// ✅ For text data
const textBuf = Buffer.from('Hello');

// ✅ For binary data
const binaryBuf = Buffer.from([0x48, 0x65, 0x6c, 0x6c, 0x6f]);

// ✅ For structured data
const structBuf = Buffer.allocUnsafe(8);
structBuf.writeUInt32BE(0x12345678, 0);
structBuf.writeUInt32BE(0x9ABCDEF0, 4);
```

---

## Common Mistakes

### ❌ Mistake 1: Buffer Mutation After Slice

```javascript
// ❌ ভুল
const original = Buffer.from('Hello');
const slice = original.slice(0, 3);
slice[0] = 0x4A;
console.log(original.toString()); // Jello (changed!)

// ✅ সঠিক
const copy = Buffer.from(original.slice(0, 3));
copy[0] = 0x4A;
console.log(original.toString()); // Hello (unchanged)
```

### ❌ Mistake 2: Not Checking Length

```javascript
// ❌ ভুল
const buf = Buffer.alloc(5);
buf.write('Hello World!'); // Overflow! Only 5 bytes

// ✅ সঠিক
const text = 'Hello World!';
const buf2 = Buffer.alloc(Buffer.byteLength(text));
buf2.write(text);
```

### ❌ Mistake 3: Assuming String Length = Buffer Length

```javascript
// ❌ ভুল
const text = 'হ্যালো'; // Bengali text
const buf = Buffer.alloc(text.length); // Wrong size!
buf.write(text); // Doesn't fit

// ✅ সঠিক
const buf2 = Buffer.alloc(Buffer.byteLength(text));
buf2.write(text);
```

### ❌ Mistake 4: Using allocUnsafe Without fill()

```javascript
// ❌ ভুল: Sensitive data leak
function getBuffer() {
  return Buffer.allocUnsafe(100); // May contain old password!
}

// ✅ সঠিক
function getBuffer() {
  const buf = Buffer.allocUnsafe(100);
  buf.fill(0); // Clear memory
  return buf;
}
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Buffers** - Binary data representation
2. **Buffer Creation** - alloc(), allocUnsafe(), from()
3. **Reading/Writing** - toString(), write(), array notation
4. **Operations** - concat(), compare(), equals()
5. **Encoding** - UTF-8, Base64, Hex, etc.
6. **Slicing** - Memory views vs copies
7. **Performance** - Buffer pooling, reuse

### মূল Points

- ✅ Buffers binary data handle করে
- ✅ Fixed-size, raw memory
- ✅ Buffer.alloc() safe, allocUnsafe() fast
- ✅ Encoding সঠিকভাবে specify করুন
- ✅ slice() memory share করে

---

**পরবর্তী Lesson**: [২৩. Streams Fundamentals](./23-streams-fundamentals.md)

**আগের Lesson**: [২১. Async/Await](../04-asynchronous-programming/21-async-await.md)

---

## References

- [Node.js Buffer Documentation](https://nodejs.org/api/buffer.html)
- [Understanding Buffers in Node.js](https://nodejs.dev/learn/nodejs-buffers)
