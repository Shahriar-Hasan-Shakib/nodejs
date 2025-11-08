# ৯. File System (fs) Module

`fs` module দিয়ে file এবং directory operations করা যায়।

---

## বিষয়সূচি
- [fs Module পরিচিতি](#fs-module-পরিচিতি)
- [File Read করা](#file-read-করা)
- [File Write করা](#file-write-করা)
- [File Append করা](#file-append-করা)
- [File Delete করা](#file-delete-করা)
- [File Rename/Move](#file-renamemove)
- [File Stats/Info](#file-statsinfo)
- [Directory Operations](#directory-operations)
- [Watch Files/Directories](#watch-filesdirectories)
- [Synchronous vs Asynchronous](#synchronous-vs-asynchronous)
- [Promises API](#promises-api)

---

## fs Module পরিচিতি

Node.js এ ৩ ধরনের fs API:

1. **Callback API** - Traditional async (Node.js v0.0.1+)
2. **Synchronous API** - Blocking operations
3. **Promise API** - Modern async/await (Node.js v10+)

### Import করুন:

```javascript
// Callback API
import fs from 'fs';
// or: const fs = require('fs');

// Promise API (recommended)
import fs from 'fs/promises';
// or: const fs = require('fs').promises;

// Synchronous API
import fs from 'fs';
// or: const fs = require('fs');
```

---

## File Read করা

### 1. readFile() - Callback API

```javascript
// read-callback.js
import fs from 'fs';

// Text file read করুন
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error reading file:', err);
    return;
  }
  console.log('File content:', data);
});

console.log('Reading file...');
// Output order: "Reading file..." → "File content: ..."
```

**Binary file read:**
```javascript
// Image/PDF read করুন
fs.readFile('image.png', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  console.log('Buffer:', data);
  console.log('Size:', data.length, 'bytes');
});
```

### 2. readFileSync() - Synchronous API

```javascript
// read-sync.js
import fs from 'fs';

try {
  const data = fs.readFileSync('file.txt', 'utf8');
  console.log('File content:', data);
} catch (err) {
  console.error('Error reading file:', err);
}

console.log('This runs after file read');
// Synchronous - blocks execution
```

**⚠️ Warning:** Synchronous methods block the event loop!

### 3. readFile() - Promise API (Recommended)

```javascript
// read-promise.js
import fs from 'fs/promises';

// async/await ব্যবহার করুন
async function readFileContent() {
  try {
    const data = await fs.readFile('file.txt', 'utf8');
    console.log('File content:', data);
  } catch (err) {
    console.error('Error reading file:', err);
  }
}

readFileContent();
```

**Multiple files read:**
```javascript
// read-multiple.js
import fs from 'fs/promises';

async function readMultipleFiles() {
  try {
    // Parallel read
    const [file1, file2, file3] = await Promise.all([
      fs.readFile('file1.txt', 'utf8'),
      fs.readFile('file2.txt', 'utf8'),
      fs.readFile('file3.txt', 'utf8')
    ]);

    console.log('File 1:', file1);
    console.log('File 2:', file2);
    console.log('File 3:', file3);
  } catch (err) {
    console.error('Error:', err);
  }
}

readMultipleFiles();
```

---

## File Write করা

### 1. writeFile() - Promise API

```javascript
// write-file.js
import fs from 'fs/promises';

async function writeFile() {
  try {
    // File তৈরি করুন বা overwrite করুন
    await fs.writeFile('output.txt', 'Hello, Node.js!', 'utf8');
    console.log('File written successfully');
  } catch (err) {
    console.error('Error writing file:', err);
  }
}

writeFile();
```

**Object/Array write (JSON):**
```javascript
// write-json.js
import fs from 'fs/promises';

async function writeJSON() {
  const data = {
    name: 'Alice',
    age: 25,
    city: 'Dhaka'
  };

  try {
    // JSON string এ convert করুন
    const jsonString = JSON.stringify(data, null, 2);
    await fs.writeFile('data.json', jsonString, 'utf8');
    console.log('JSON file written');
  } catch (err) {
    console.error('Error:', err);
  }
}

writeJSON();
```

### 2. writeFileSync() - Synchronous

```javascript
// write-sync.js
import fs from 'fs';

try {
  fs.writeFileSync('output.txt', 'Hello, World!', 'utf8');
  console.log('File written successfully');
} catch (err) {
  console.error('Error:', err);
}
```

---

## File Append করা

### appendFile() - Add Content

```javascript
// append-file.js
import fs from 'fs/promises';

async function appendToFile() {
  try {
    // Existing content এর শেষে add করুন
    await fs.appendFile('log.txt', 'New log entry\n', 'utf8');
    console.log('Content appended');
  } catch (err) {
    console.error('Error:', err);
  }
}

appendToFile();
```

**Log file example:**
```javascript
// logger.js
import fs from 'fs/promises';

async function log(message) {
  const timestamp = new Date().toISOString();
  const logEntry = `[${timestamp}] ${message}\n`;

  try {
    await fs.appendFile('app.log', logEntry, 'utf8');
  } catch (err) {
    console.error('Failed to write log:', err);
  }
}

// Usage
await log('Application started');
await log('User logged in');
await log('Database connected');
```

---

## File Delete করা

### unlink() - Delete File

```javascript
// delete-file.js
import fs from 'fs/promises';

async function deleteFile() {
  try {
    await fs.unlink('temp.txt');
    console.log('File deleted successfully');
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.log('File does not exist');
    } else {
      console.error('Error deleting file:', err);
    }
  }
}

deleteFile();
```

**Check before delete:**
```javascript
// safe-delete.js
import fs from 'fs/promises';

async function safeDelete(filePath) {
  try {
    // Check if file exists
    await fs.access(filePath);
    
    // File exists, delete it
    await fs.unlink(filePath);
    console.log('File deleted:', filePath);
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.log('File does not exist:', filePath);
    } else {
      console.error('Error:', err);
    }
  }
}

safeDelete('temp.txt');
```

---

## File Rename/Move

### rename() - Rename or Move File

```javascript
// rename-file.js
import fs from 'fs/promises';

async function renameFile() {
  try {
    // Rename file
    await fs.rename('old-name.txt', 'new-name.txt');
    console.log('File renamed successfully');
  } catch (err) {
    console.error('Error renaming file:', err);
  }
}

renameFile();
```

**Move to different directory:**
```javascript
// move-file.js
import fs from 'fs/promises';

async function moveFile() {
  try {
    // Move file to different directory
    await fs.rename('file.txt', 'backup/file.txt');
    console.log('File moved to backup/');
  } catch (err) {
    console.error('Error moving file:', err);
  }
}

moveFile();
```

---

## File Stats/Info

### stat() - Get File Information

```javascript
// file-stats.js
import fs from 'fs/promises';

async function getFileStats() {
  try {
    const stats = await fs.stat('file.txt');

    console.log('File Stats:');
    console.log('Size:', stats.size, 'bytes');
    console.log('Is File:', stats.isFile());
    console.log('Is Directory:', stats.isDirectory());
    console.log('Created:', stats.birthtime);
    console.log('Modified:', stats.mtime);
    console.log('Accessed:', stats.atime);

  } catch (err) {
    console.error('Error:', err);
  }
}

getFileStats();
```

**Check file existence:**
```javascript
// check-exists.js
import fs from 'fs/promises';

async function fileExists(filePath) {
  try {
    await fs.access(filePath);
    return true;
  } catch {
    return false;
  }
}

// Usage
const exists = await fileExists('file.txt');
console.log('File exists:', exists);
```

**File size in human-readable format:**
```javascript
// file-size.js
import fs from 'fs/promises';

function formatBytes(bytes) {
  if (bytes === 0) return '0 Bytes';
  
  const k = 1024;
  const sizes = ['Bytes', 'KB', 'MB', 'GB'];
  const i = Math.floor(Math.log(bytes) / Math.log(k));
  
  return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
}

async function getFileSize(filePath) {
  try {
    const stats = await fs.stat(filePath);
    console.log('Size:', formatBytes(stats.size));
  } catch (err) {
    console.error('Error:', err);
  }
}

getFileSize('large-file.zip');
```

---

## Directory Operations

### 1. Create Directory

```javascript
// create-dir.js
import fs from 'fs/promises';

async function createDirectory() {
  try {
    // Single directory
    await fs.mkdir('my-folder');
    console.log('Directory created');
  } catch (err) {
    if (err.code === 'EEXIST') {
      console.log('Directory already exists');
    } else {
      console.error('Error:', err);
    }
  }
}

createDirectory();
```

**Nested directories:**
```javascript
// create-nested-dirs.js
import fs from 'fs/promises';

async function createNestedDirs() {
  try {
    // Create nested directories recursively
    await fs.mkdir('uploads/images/thumbnails', { recursive: true });
    console.log('Nested directories created');
  } catch (err) {
    console.error('Error:', err);
  }
}

createNestedDirs();
```

### 2. Read Directory

```javascript
// read-dir.js
import fs from 'fs/promises';

async function readDirectory() {
  try {
    const files = await fs.readdir('.');
    
    console.log('Files in current directory:');
    files.forEach(file => {
      console.log('  -', file);
    });
  } catch (err) {
    console.error('Error:', err);
  }
}

readDirectory();
```

**With file types:**
```javascript
// read-dir-types.js
import fs from 'fs/promises';

async function listFilesWithTypes() {
  try {
    const entries = await fs.readdir('.', { withFileTypes: true });
    
    console.log('Contents:');
    for (const entry of entries) {
      const type = entry.isDirectory() ? '[DIR]' : '[FILE]';
      console.log(type, entry.name);
    }
  } catch (err) {
    console.error('Error:', err);
  }
}

listFilesWithTypes();
```

**Recursive directory listing:**
```javascript
// list-recursive.js
import fs from 'fs/promises';
import path from 'path';

async function listAllFiles(dirPath, indent = '') {
  try {
    const entries = await fs.readdir(dirPath, { withFileTypes: true });
    
    for (const entry of entries) {
      const fullPath = path.join(dirPath, entry.name);
      
      if (entry.isDirectory()) {
        console.log(indent + '[DIR]', entry.name);
        await listAllFiles(fullPath, indent + '  ');
      } else {
        console.log(indent + '[FILE]', entry.name);
      }
    }
  } catch (err) {
    console.error('Error:', err);
  }
}

listAllFiles('.');
```

### 3. Delete Directory

```javascript
// delete-dir.js
import fs from 'fs/promises';

async function deleteDirectory() {
  try {
    // Delete empty directory
    await fs.rmdir('old-folder');
    console.log('Directory deleted');
  } catch (err) {
    console.error('Error:', err);
  }
}

deleteDirectory();
```

**Delete directory recursively:**
```javascript
// delete-dir-recursive.js
import fs from 'fs/promises';

async function deleteDirectoryRecursive() {
  try {
    // Delete directory and all contents
    await fs.rm('temp-folder', { recursive: true, force: true });
    console.log('Directory deleted recursively');
  } catch (err) {
    console.error('Error:', err);
  }
}

deleteDirectoryRecursive();
```

---

## Watch Files/Directories

### watch() - Monitor Changes

```javascript
// watch-file.js
import fs from 'fs';

// Watch single file
const watcher = fs.watch('config.json', (eventType, filename) => {
  console.log(`Event: ${eventType}`);
  console.log(`File: ${filename}`);
  
  if (eventType === 'change') {
    console.log('File was modified');
  } else if (eventType === 'rename') {
    console.log('File was renamed or deleted');
  }
});

// Stop watching after 30 seconds
setTimeout(() => {
  watcher.close();
  console.log('Stopped watching');
}, 30000);
```

**Watch directory:**
```javascript
// watch-directory.js
import fs from 'fs';

const watcher = fs.watch('./uploads', { recursive: true }, (eventType, filename) => {
  console.log(`[${new Date().toISOString()}]`);
  console.log(`Event: ${eventType}, File: ${filename}`);
});

// Handle errors
watcher.on('error', (err) => {
  console.error('Watcher error:', err);
});
```

**Advanced file watcher:**
```javascript
// advanced-watcher.js
import fs from 'fs/promises';
import fsSync from 'fs';

class FileWatcher {
  constructor(filePath) {
    this.filePath = filePath;
    this.watcher = null;
  }

  async start() {
    try {
      // Check if file exists
      await fs.access(this.filePath);
      
      this.watcher = fsSync.watch(this.filePath, async (eventType) => {
        if (eventType === 'change') {
          await this.onFileChange();
        }
      });

      console.log(`Watching: ${this.filePath}`);
    } catch (err) {
      console.error('Error starting watcher:', err);
    }
  }

  async onFileChange() {
    try {
      const content = await fs.readFile(this.filePath, 'utf8');
      console.log('File changed. New content:');
      console.log(content);
    } catch (err) {
      console.error('Error reading file:', err);
    }
  }

  stop() {
    if (this.watcher) {
      this.watcher.close();
      console.log('Watcher stopped');
    }
  }
}

// Usage
const watcher = new FileWatcher('config.json');
await watcher.start();

// Stop after 1 minute
setTimeout(() => {
  watcher.stop();
}, 60000);
```

---

## Synchronous vs Asynchronous

### Comparison:

```javascript
// sync-vs-async.js
import fs from 'fs';
import fsPromises from 'fs/promises';

console.log('=== Synchronous (Blocking) ===');
console.log('Start');
const data1 = fs.readFileSync('file1.txt', 'utf8');
console.log('File 1 read');
const data2 = fs.readFileSync('file2.txt', 'utf8');
console.log('File 2 read');
console.log('End');

console.log('\n=== Asynchronous (Non-blocking) ===');
console.log('Start');

await fsPromises.readFile('file1.txt', 'utf8')
  .then(data => console.log('File 1 read'));

await fsPromises.readFile('file2.txt', 'utf8')
  .then(data => console.log('File 2 read'));

console.log('End');
```

### Performance Comparison:

```javascript
// performance-test.js
import fs from 'fs';
import fsPromises from 'fs/promises';

// Test synchronous
console.time('Synchronous');
for (let i = 0; i < 100; i++) {
  fs.readFileSync('test.txt', 'utf8');
}
console.timeEnd('Synchronous');

// Test asynchronous
console.time('Asynchronous');
const promises = [];
for (let i = 0; i < 100; i++) {
  promises.push(fsPromises.readFile('test.txt', 'utf8'));
}
await Promise.all(promises);
console.timeEnd('Asynchronous');
```

**✅ Best Practice:** Use asynchronous methods for better performance!

---

## Promises API

### Complete Example:

```javascript
// fs-promises-example.js
import fs from 'fs/promises';
import path from 'path';

async function fileOperations() {
  try {
    // 1. Create directory
    await fs.mkdir('temp', { recursive: true });
    console.log('✓ Directory created');

    // 2. Write file
    await fs.writeFile('temp/data.txt', 'Hello, World!', 'utf8');
    console.log('✓ File written');

    // 3. Read file
    const content = await fs.readFile('temp/data.txt', 'utf8');
    console.log('✓ File read:', content);

    // 4. Append to file
    await fs.appendFile('temp/data.txt', '\nNew line', 'utf8');
    console.log('✓ Content appended');

    // 5. Get file stats
    const stats = await fs.stat('temp/data.txt');
    console.log('✓ File size:', stats.size, 'bytes');

    // 6. Copy file
    await fs.copyFile('temp/data.txt', 'temp/backup.txt');
    console.log('✓ File copied');

    // 7. Rename file
    await fs.rename('temp/backup.txt', 'temp/backup-renamed.txt');
    console.log('✓ File renamed');

    // 8. List directory
    const files = await fs.readdir('temp');
    console.log('✓ Files in temp/:', files);

    // 9. Delete files
    await fs.unlink('temp/data.txt');
    await fs.unlink('temp/backup-renamed.txt');
    console.log('✓ Files deleted');

    // 10. Delete directory
    await fs.rmdir('temp');
    console.log('✓ Directory deleted');

  } catch (err) {
    console.error('Error:', err);
  }
}

fileOperations();
```

---

## Common Use Cases

### 1. Copy File

```javascript
// copy-file.js
import fs from 'fs/promises';

async function copyFile(source, destination) {
  try {
    await fs.copyFile(source, destination);
    console.log(`Copied ${source} to ${destination}`);
  } catch (err) {
    console.error('Error copying file:', err);
  }
}

copyFile('input.txt', 'output.txt');
```

### 2. Read JSON File

```javascript
// read-json.js
import fs from 'fs/promises';

async function readJSONFile(filePath) {
  try {
    const data = await fs.readFile(filePath, 'utf8');
    const json = JSON.parse(data);
    return json;
  } catch (err) {
    console.error('Error reading JSON:', err);
    return null;
  }
}

// Usage
const config = await readJSONFile('config.json');
console.log('Config:', config);
```

### 3. Write JSON File

```javascript
// write-json.js
import fs from 'fs/promises';

async function writeJSONFile(filePath, data) {
  try {
    const jsonString = JSON.stringify(data, null, 2);
    await fs.writeFile(filePath, jsonString, 'utf8');
    console.log('JSON file written:', filePath);
  } catch (err) {
    console.error('Error writing JSON:', err);
  }
}

// Usage
const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' }
];

await writeJSONFile('users.json', users);
```

### 4. File Upload Handler

```javascript
// upload-handler.js
import fs from 'fs/promises';
import path from 'path';

async function saveUploadedFile(fileData, filename) {
  try {
    const uploadDir = 'uploads';
    
    // Create uploads directory if not exists
    await fs.mkdir(uploadDir, { recursive: true });
    
    // Generate unique filename
    const timestamp = Date.now();
    const ext = path.extname(filename);
    const basename = path.basename(filename, ext);
    const uniqueFilename = `${basename}-${timestamp}${ext}`;
    
    const filePath = path.join(uploadDir, uniqueFilename);
    
    // Save file
    await fs.writeFile(filePath, fileData);
    
    console.log('File saved:', filePath);
    return filePath;
  } catch (err) {
    console.error('Error saving file:', err);
    throw err;
  }
}

// Usage
const fileData = Buffer.from('file content');
await saveUploadedFile(fileData, 'document.pdf');
```

### 5. Cleanup Old Files

```javascript
// cleanup-old-files.js
import fs from 'fs/promises';
import path from 'path';

async function cleanupOldFiles(dirPath, maxAgeDays) {
  try {
    const files = await fs.readdir(dirPath);
    const now = Date.now();
    const maxAge = maxAgeDays * 24 * 60 * 60 * 1000; // Convert to milliseconds
    
    for (const file of files) {
      const filePath = path.join(dirPath, file);
      const stats = await fs.stat(filePath);
      
      // Check if file is older than maxAge
      if (now - stats.mtime.getTime() > maxAge) {
        await fs.unlink(filePath);
        console.log('Deleted old file:', file);
      }
    }
  } catch (err) {
    console.error('Error cleaning up files:', err);
  }
}

// Usage: Delete files older than 30 days
await cleanupOldFiles('temp', 30);
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Using Sync in Production

```javascript
// Bad: Blocks event loop
const data = fs.readFileSync('file.txt', 'utf8');
```

**✅ Fix:**
```javascript
// Good: Non-blocking
const data = await fs.readFile('file.txt', 'utf8');
```

### ❌ Mistake 2: Not Handling Errors

```javascript
// Bad: No error handling
const data = await fs.readFile('file.txt', 'utf8');
```

**✅ Fix:**
```javascript
// Good: Proper error handling
try {
  const data = await fs.readFile('file.txt', 'utf8');
} catch (err) {
  console.error('Error reading file:', err);
}
```

### ❌ Mistake 3: Hardcoded Paths

```javascript
// Bad: Platform-specific path
const filePath = 'uploads\\images\\photo.jpg';  // Windows only
```

**✅ Fix:**
```javascript
// Good: Cross-platform path
import path from 'path';
const filePath = path.join('uploads', 'images', 'photo.jpg');
```

### ❌ Mistake 4: Not Checking File Existence

```javascript
// Bad: May throw error
await fs.unlink('file.txt');
```

**✅ Fix:**
```javascript
// Good: Check before delete
try {
  await fs.access('file.txt');
  await fs.unlink('file.txt');
} catch (err) {
  if (err.code === 'ENOENT') {
    console.log('File does not exist');
  }
}
```

---

## Best Practices

✅ **Use Promise API**: Modern and clean with async/await  
✅ **Handle Errors**: Always use try/catch  
✅ **Cross-platform Paths**: Use `path` module  
✅ **Check Existence**: Before operations  
✅ **Avoid Sync Methods**: In production code  
✅ **Use Recursive**: When creating nested directories  
✅ **Close Watchers**: When done watching  
✅ **Validate Input**: Check file paths  

---

## Error Codes

Common fs error codes:

| Code | Meaning |
|------|---------|
| `ENOENT` | File/directory not found |
| `EEXIST` | File/directory already exists |
| `EACCES` | Permission denied |
| `EISDIR` | Operation on directory, expected file |
| `ENOTDIR` | Operation on file, expected directory |
| `ENOTEMPTY` | Directory not empty |

```javascript
// Handle specific errors
try {
  await fs.readFile('file.txt', 'utf8');
} catch (err) {
  switch (err.code) {
    case 'ENOENT':
      console.error('File not found');
      break;
    case 'EACCES':
      console.error('Permission denied');
      break;
    default:
      console.error('Error:', err.message);
  }
}
```

---

## Quick Reference

```javascript
import fs from 'fs/promises';

// Read
await fs.readFile(path, 'utf8');

// Write
await fs.writeFile(path, data, 'utf8');

// Append
await fs.appendFile(path, data, 'utf8');

// Delete
await fs.unlink(path);

// Rename/Move
await fs.rename(oldPath, newPath);

// Copy
await fs.copyFile(source, dest);

// Stats
await fs.stat(path);

// Exists
await fs.access(path);

// Create Directory
await fs.mkdir(path, { recursive: true });

// Read Directory
await fs.readdir(path);

// Delete Directory
await fs.rm(path, { recursive: true });

// Watch
fs.watch(path, callback);
```

---

## References

- [Node.js fs Documentation](https://nodejs.org/api/fs.html)
- [File System Promises API](https://nodejs.org/api/fs.html#promises-api)
- [Error Codes](https://nodejs.org/api/errors.html#nodejs-error-codes)

---

## পরবর্তী পাঠ

**Next**: [১০. Path Module](./10-path-module.md)
