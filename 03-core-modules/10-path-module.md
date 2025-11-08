# ১০. Path Module

`path` module cross-platform file এবং directory paths handle করার জন্য।

---

## বিষয়সূচি
- [Path Module পরিচিতি](#path-module-পরিচিতি)
- [path.join()](#pathjoin)
- [path.resolve()](#pathresolve)
- [path.basename()](#pathbasename)
- [path.dirname()](#pathdirname)
- [path.extname()](#pathextname)
- [path.parse()](#pathparse)
- [path.format()](#pathformat)
- [path.normalize()](#pathnormalize)
- [path.relative()](#pathrelative)
- [path.isAbsolute()](#pathisabsolute)
- [Platform-specific Paths](#platform-specific-paths)

---

## Path Module পরিচিতি

**path** module file paths নিয়ে কাজ করার utility functions প্রদান করে।

### Import করুন:

```javascript
// ES Module
import path from 'path';

// CommonJS
const path = require('path');
```

### কেন Path Module ব্যবহার করবেন?

✅ **Cross-platform**: Windows/Linux/macOS compatible  
✅ **Path Separators**: `/` (POSIX) vs `\` (Windows) handle করে  
✅ **Path Manipulation**: Join, resolve, normalize  
✅ **Path Information**: Basename, dirname, extension  

---

## path.join()

Path segments একসাথে জোড়া দেয়।

### Basic Usage:

```javascript
// path-join.js
import path from 'path';

// Join path segments
const fullPath = path.join('users', 'alice', 'documents', 'file.txt');
console.log(fullPath);
// Output (POSIX): users/alice/documents/file.txt
// Output (Windows): users\alice\documents\file.txt
```

### Relative Paths:

```javascript
// relative-join.js
import path from 'path';

// .. goes up one directory
const result1 = path.join('folder', 'subfolder', '..', 'file.txt');
console.log(result1);
// Output: folder/file.txt

// . is current directory
const result2 = path.join('folder', '.', 'file.txt');
console.log(result2);
// Output: folder/file.txt

// Multiple ..
const result3 = path.join('a', 'b', 'c', '..', '..', 'd');
console.log(result3);
// Output: a/d
```

### Practical Example:

```javascript
// uploads-path.js
import path from 'path';

const uploadDir = 'uploads';
const userId = '12345';
const fileName = 'avatar.jpg';

// Cross-platform path
const filePath = path.join(uploadDir, userId, fileName);
console.log('File path:', filePath);
// Output: uploads/12345/avatar.jpg
```

---

## path.resolve()

Absolute path generate করে।

### Basic Usage:

```javascript
// path-resolve.js
import path from 'path';

// Resolve to absolute path
const absolutePath = path.resolve('users', 'alice', 'file.txt');
console.log(absolutePath);
// Output: /home/user/project/users/alice/file.txt (current working directory থেকে)
```

### Current Working Directory:

```javascript
// cwd-resolve.js
import path from 'path';

console.log('Current directory:', process.cwd());

const resolved = path.resolve('file.txt');
console.log('Resolved path:', resolved);
// Output: /home/user/project/file.txt
```

### From Specific Path:

```javascript
// specific-resolve.js
import path from 'path';

// Start from specific absolute path
const result = path.resolve('/home', 'user', 'documents', 'file.txt');
console.log(result);
// Output: /home/user/documents/file.txt

// If any segment starts with /, previous paths ignored
const result2 = path.resolve('folder', '/absolute', 'file.txt');
console.log(result2);
// Output: /absolute/file.txt
```

### join() vs resolve():

```javascript
// join-vs-resolve.js
import path from 'path';

console.log('=== join() ===');
console.log(path.join('folder', 'file.txt'));
// Output: folder/file.txt (relative)

console.log('\n=== resolve() ===');
console.log(path.resolve('folder', 'file.txt'));
// Output: /home/user/project/folder/file.txt (absolute)

console.log('\n=== With / ===');
console.log(path.join('folder', '/file.txt'));
// Output: folder/file.txt

console.log(path.resolve('folder', '/file.txt'));
// Output: /file.txt (absolute path, previous ignored)
```

---

## path.basename()

Path এর শেষ অংশ return করে (filename)।

### Get Filename:

```javascript
// basename.js
import path from 'path';

const filePath = '/users/alice/documents/report.pdf';

const filename = path.basename(filePath);
console.log('Filename:', filename);
// Output: report.pdf
```

### Remove Extension:

```javascript
// basename-no-ext.js
import path from 'path';

const filePath = '/users/alice/documents/report.pdf';

// Remove .pdf extension
const nameWithoutExt = path.basename(filePath, '.pdf');
console.log('Name without extension:', nameWithoutExt);
// Output: report

// Works with any extension
const name2 = path.basename('/path/to/file.txt', '.txt');
console.log(name2);
// Output: file
```

### Windows Paths:

```javascript
// basename-windows.js
import path from 'path';

const windowsPath = 'C:\\Users\\Alice\\Documents\\file.txt';

const filename = path.basename(windowsPath);
console.log('Filename:', filename);
// Output: file.txt
```

---

## path.dirname()

Path এর directory অংশ return করে।

### Get Directory:

```javascript
// dirname.js
import path from 'path';

const filePath = '/users/alice/documents/report.pdf';

const directory = path.dirname(filePath);
console.log('Directory:', directory);
// Output: /users/alice/documents
```

### Multiple Levels:

```javascript
// dirname-levels.js
import path from 'path';

let currentPath = '/a/b/c/d/file.txt';

console.log('Original:', currentPath);

// Go up one level
currentPath = path.dirname(currentPath);
console.log('Parent:', currentPath);
// Output: /a/b/c/d

// Go up another level
currentPath = path.dirname(currentPath);
console.log('Grandparent:', currentPath);
// Output: /a/b/c
```

### Current File Directory:

```javascript
// current-dir.js
import path from 'path';
import { fileURLToPath } from 'url';

// ES Modules: Get current file directory
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

console.log('Current file:', __filename);
console.log('Current directory:', __dirname);
```

---

## path.extname()

File extension return করে।

### Get Extension:

```javascript
// extname.js
import path from 'path';

console.log(path.extname('file.txt'));
// Output: .txt

console.log(path.extname('archive.tar.gz'));
// Output: .gz (শুধু শেষ extension)

console.log(path.extname('README'));
// Output: '' (no extension)

console.log(path.extname('.gitignore'));
// Output: '' (dot file)
```

### Filter by Extension:

```javascript
// filter-by-extension.js
import path from 'path';
import fs from 'fs/promises';

async function findFilesByExtension(dirPath, extension) {
  try {
    const files = await fs.readdir(dirPath);
    
    const filtered = files.filter(file => {
      return path.extname(file) === extension;
    });
    
    return filtered;
  } catch (err) {
    console.error('Error:', err);
    return [];
  }
}

// Usage: Find all .js files
const jsFiles = await findFilesByExtension('.', '.js');
console.log('JavaScript files:', jsFiles);
```

---

## path.parse()

Path এর সব components একসাথে return করে।

### Parse Path:

```javascript
// parse-path.js
import path from 'path';

const filePath = '/users/alice/documents/report.pdf';

const parsed = path.parse(filePath);
console.log(parsed);

/* Output:
{
  root: '/',
  dir: '/users/alice/documents',
  base: 'report.pdf',
  ext: '.pdf',
  name: 'report'
}
*/
```

### Access Components:

```javascript
// parse-components.js
import path from 'path';

const filePath = 'C:\\Users\\Alice\\Documents\\report.pdf';

const { root, dir, base, ext, name } = path.parse(filePath);

console.log('Root:', root);       // C:\
console.log('Directory:', dir);   // C:\Users\Alice\Documents
console.log('Base:', base);       // report.pdf
console.log('Extension:', ext);   // .pdf
console.log('Name:', name);       // report
```

### Rename File:

```javascript
// rename-with-parse.js
import path from 'path';

const filePath = '/uploads/image.jpg';

// Parse path
const parsed = path.parse(filePath);

// Change name, keep extension
parsed.name = 'photo';
parsed.base = parsed.name + parsed.ext;

// Reconstruct path
const newPath = path.format(parsed);
console.log('New path:', newPath);
// Output: /uploads/photo.jpg
```

---

## path.format()

Path object থেকে string path তৈরি করে।

### Format Path:

```javascript
// format-path.js
import path from 'path';

const pathObject = {
  dir: '/users/alice/documents',
  base: 'report.pdf'
};

const formatted = path.format(pathObject);
console.log('Formatted:', formatted);
// Output: /users/alice/documents/report.pdf
```

### With Root:

```javascript
// format-with-root.js
import path from 'path';

const pathObject = {
  root: '/',
  dir: '/users/alice',
  base: 'file.txt'
};

const formatted = path.format(pathObject);
console.log(formatted);
// Output: /users/alice/file.txt
```

### Name + Extension:

```javascript
// format-name-ext.js
import path from 'path';

const pathObject = {
  dir: '/uploads',
  name: 'photo',
  ext: '.jpg'
};

const formatted = path.format(pathObject);
console.log(formatted);
// Output: /uploads/photo.jpg
```

---

## path.normalize()

Path normalize করে (redundant separators remove)।

### Normalize Path:

```javascript
// normalize.js
import path from 'path';

// Remove extra slashes
console.log(path.normalize('/users//alice///documents/file.txt'));
// Output: /users/alice/documents/file.txt

// Resolve . and ..
console.log(path.normalize('/users/./alice/../bob/file.txt'));
// Output: /users/bob/file.txt

// Mixed separators (Windows)
console.log(path.normalize('C:\\Users/Alice\\Documents/file.txt'));
// Output: C:\Users\Alice\Documents\file.txt
```

---

## path.relative()

From path থেকে to path এর relative path calculate করে।

### Calculate Relative Path:

```javascript
// relative-path.js
import path from 'path';

const from = '/users/alice/documents';
const to = '/users/alice/pictures/photo.jpg';

const relative = path.relative(from, to);
console.log('Relative path:', relative);
// Output: ../pictures/photo.jpg
```

### Same Directory:

```javascript
// relative-same-dir.js
import path from 'path';

const from = '/users/alice';
const to = '/users/alice/file.txt';

const relative = path.relative(from, to);
console.log(relative);
// Output: file.txt
```

### Practical Example:

```javascript
// relative-import.js
import path from 'path';

const currentFile = '/project/src/components/Button.js';
const targetFile = '/project/src/utils/helpers.js';

const relativePath = path.relative(
  path.dirname(currentFile),
  targetFile
);

console.log(`import helpers from '${relativePath}';`);
// Output: import helpers from '../utils/helpers.js';
```

---

## path.isAbsolute()

Path absolute কিনা check করে।

### Check Absolute Path:

```javascript
// is-absolute.js
import path from 'path';

console.log(path.isAbsolute('/users/alice'));    // true
console.log(path.isAbsolute('C:\\Users\\Alice'));  // true (Windows)
console.log(path.isAbsolute('users/alice'));     // false
console.log(path.isAbsolute('./file.txt'));      // false
console.log(path.isAbsolute('../file.txt'));     // false
```

### Validate Path:

```javascript
// validate-path.js
import path from 'path';

function validatePath(filePath) {
  if (!path.isAbsolute(filePath)) {
    throw new Error('Path must be absolute');
  }
  return true;
}

try {
  validatePath('/absolute/path/file.txt');  // OK
  validatePath('relative/path/file.txt');   // Error
} catch (err) {
  console.error(err.message);
}
```

---

## Platform-specific Paths

### path.sep - Path Separator

```javascript
// path-separator.js
import path from 'path';

console.log('Path separator:', path.sep);
// POSIX: /
// Windows: \

// Build path using separator
const parts = ['users', 'alice', 'file.txt'];
const filePath = parts.join(path.sep);
console.log(filePath);
// POSIX: users/alice/file.txt
// Windows: users\alice\file.txt
```

### path.delimiter - PATH Delimiter

```javascript
// path-delimiter.js
import path from 'path';

console.log('PATH delimiter:', path.delimiter);
// POSIX: :
// Windows: ;

// Parse PATH environment variable
const paths = process.env.PATH.split(path.delimiter);
console.log('PATH directories:');
paths.forEach(dir => console.log('  -', dir));
```

### path.posix - POSIX Methods

```javascript
// posix-paths.js
import path from 'path';

// Always use POSIX separators (/)
const posixPath = path.posix.join('users', 'alice', 'file.txt');
console.log('POSIX path:', posixPath);
// Output (any platform): users/alice/file.txt
```

### path.win32 - Windows Methods

```javascript
// windows-paths.js
import path from 'path';

// Always use Windows separators (\)
const winPath = path.win32.join('users', 'alice', 'file.txt');
console.log('Windows path:', winPath);
// Output (any platform): users\alice\file.txt
```

---

## Common Use Cases

### 1. Get Project Root

```javascript
// project-root.js
import path from 'path';
import { fileURLToPath } from 'url';

// Current file location
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// Project root (assuming structure: project/src/utils/file.js)
const projectRoot = path.resolve(__dirname, '../..');
console.log('Project root:', projectRoot);
```

### 2. Build Config Path

```javascript
// config-path.js
import path from 'path';
import { fileURLToPath } from 'url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));

// Config file path (project root)
const configPath = path.resolve(__dirname, '..', 'config', 'app.json');
console.log('Config path:', configPath);
```

### 3. Generate Upload Path

```javascript
// upload-path.js
import path from 'path';
import fs from 'fs/promises';

async function generateUploadPath(userId, filename) {
  // Parse filename
  const { name, ext } = path.parse(filename);
  
  // Add timestamp
  const timestamp = Date.now();
  const uniqueName = `${name}-${timestamp}${ext}`;
  
  // Build path
  const uploadDir = path.join('uploads', userId);
  const filePath = path.join(uploadDir, uniqueName);
  
  // Create directory if not exists
  await fs.mkdir(uploadDir, { recursive: true });
  
  return filePath;
}

// Usage
const uploadPath = await generateUploadPath('12345', 'photo.jpg');
console.log('Upload path:', uploadPath);
// Output: uploads/12345/photo-1234567890.jpg
```

### 4. Find Files Recursively

```javascript
// find-files.js
import path from 'path';
import fs from 'fs/promises';

async function findFiles(dirPath, extension, results = []) {
  try {
    const entries = await fs.readdir(dirPath, { withFileTypes: true });
    
    for (const entry of entries) {
      const fullPath = path.join(dirPath, entry.name);
      
      if (entry.isDirectory()) {
        // Recursive search
        await findFiles(fullPath, extension, results);
      } else if (path.extname(entry.name) === extension) {
        results.push(fullPath);
      }
    }
    
    return results;
  } catch (err) {
    console.error('Error:', err);
    return results;
  }
}

// Usage: Find all .js files
const jsFiles = await findFiles('.', '.js');
console.log('JavaScript files:', jsFiles);
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: String Concatenation

```javascript
// Bad: Not cross-platform
const filePath = 'uploads/' + userId + '/' + filename;
```

**✅ Fix:**
```javascript
// Good: Cross-platform
import path from 'path';
const filePath = path.join('uploads', userId, filename);
```

### ❌ Mistake 2: Hardcoded Separators

```javascript
// Bad: Only works on POSIX
const parts = filePath.split('/');
```

**✅ Fix:**
```javascript
// Good: Works on all platforms
import path from 'path';
const parts = filePath.split(path.sep);
```

### ❌ Mistake 3: Not Normalizing Paths

```javascript
// Bad: May have extra slashes
const filePath = baseDir + '//uploads///file.txt';
```

**✅ Fix:**
```javascript
// Good: Normalized path
import path from 'path';
const filePath = path.normalize(path.join(baseDir, 'uploads', 'file.txt'));
```

### ❌ Mistake 4: Relative Path Assumptions

```javascript
// Bad: Assumes current directory
const configPath = './config/app.json';
```

**✅ Fix:**
```javascript
// Good: Absolute path from current file
import path from 'path';
import { fileURLToPath } from 'url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const configPath = path.resolve(__dirname, 'config', 'app.json');
```

---

## Best Practices

✅ **Always use path module**: For cross-platform compatibility  
✅ **Use path.join()**: For relative paths  
✅ **Use path.resolve()**: For absolute paths  
✅ **Avoid string concatenation**: Use path methods  
✅ **Normalize paths**: Use path.normalize()  
✅ **Parse before manipulate**: Use path.parse()  
✅ **Check absolute**: Use path.isAbsolute()  
✅ **Use __dirname correctly**: In ES modules  

---

## Quick Reference

```javascript
import path from 'path';

// Join paths
path.join('a', 'b', 'c');           // a/b/c

// Resolve to absolute
path.resolve('a', 'b');             // /current/dir/a/b

// Get filename
path.basename('/path/to/file.txt'); // file.txt

// Get directory
path.dirname('/path/to/file.txt');  // /path/to

// Get extension
path.extname('file.txt');           // .txt

// Parse path
path.parse('/path/to/file.txt');    // { root, dir, base, ext, name }

// Format path
path.format({ dir: '/path', base: 'file.txt' }); // /path/file.txt

// Normalize path
path.normalize('//path/../to//file.txt'); // /to/file.txt

// Relative path
path.relative('/a/b', '/a/c');      // ../c

// Is absolute?
path.isAbsolute('/path');           // true

// Platform info
path.sep                            // / or \
path.delimiter                      // : or ;
```

---

## References

- [Node.js Path Documentation](https://nodejs.org/api/path.html)
- [Path Methods](https://nodejs.org/api/path.html#path-methods)

---

## পরবর্তী পাঠ

**Next**: [১১. OS Module](./11-os-module.md)
