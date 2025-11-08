# ১৫. URL Module

> URL Parsing এবং Manipulation

## বিষয়সূচি
- [URL Module পরিচিতি](#url-module-পরিচিতি)
- [URL Class](#url-class)
- [URL Components](#url-components)
- [URLSearchParams](#urlsearchparams)
- [URL Manipulation](#url-manipulation)
- [Legacy url.parse() API](#legacy-urlparse-api)
- [URL Validation](#url-validation)
- [Real-World Examples](#real-world-examples)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## URL Module পরিচিতি

Node.js-এর `url` module URLs parse এবং manipulate করার জন্য utilities প্রদান করে।

**কেন URL Module?**
- ✅ URLs parse করা সহজ
- ✅ Query parameters extract করা
- ✅ URLs তৈরি এবং modify করা
- ✅ Cross-platform URL handling

```javascript
// URL module import করা
import { URL, URLSearchParams } from 'url';

// অথবা CommonJS syntax
// const { URL, URLSearchParams } = require('url');
```

### URL Structure

একটি complete URL-এর structure:

```
protocol://username:password@hostname:port/pathname?search#hash
```

Example:
```
https://user:pass@example.com:8080/path/to/page?name=value&age=25#section
```

- **Protocol**: `https:`
- **Username**: `user`
- **Password**: `pass`
- **Hostname**: `example.com`
- **Port**: `8080`
- **Pathname**: `/path/to/page`
- **Search**: `?name=value&age=25`
- **Hash**: `#section`

---

## URL Class

Modern URL API যা WHATWG URL Standard follow করে।

### URL Object তৈরি করা

```javascript
import { URL } from 'url';

// Absolute URL
const myUrl = new URL('https://example.com/path?name=value');

console.log('URL:', myUrl.href);
console.log('Protocol:', myUrl.protocol);
console.log('Hostname:', myUrl.hostname);
console.log('Pathname:', myUrl.pathname);
console.log('Search:', myUrl.search);
```

### Relative URL with Base

```javascript
import { URL } from 'url';

// Base URL
const base = 'https://example.com/api/';

// Relative URLs
const url1 = new URL('users', base);
console.log(url1.href); // https://example.com/api/users

const url2 = new URL('./posts', base);
console.log(url2.href); // https://example.com/api/posts

const url3 = new URL('../admin', base);
console.log(url3.href); // https://example.com/admin
```

### URL থেকে Components পাওয়া

```javascript
import { URL } from 'url';

const myUrl = new URL('https://user:pass@example.com:8080/path?key=value#hash');

console.log('href:', myUrl.href);         // পূর্ণ URL
console.log('origin:', myUrl.origin);     // https://example.com:8080
console.log('protocol:', myUrl.protocol); // https:
console.log('username:', myUrl.username); // user
console.log('password:', myUrl.password); // pass
console.log('host:', myUrl.host);         // example.com:8080
console.log('hostname:', myUrl.hostname); // example.com
console.log('port:', myUrl.port);         // 8080
console.log('pathname:', myUrl.pathname); // /path
console.log('search:', myUrl.search);     // ?key=value
console.log('hash:', myUrl.hash);         // #hash
```

---

## URL Components

### Protocol

```javascript
import { URL } from 'url';

const url = new URL('https://example.com');

console.log('Protocol:', url.protocol); // https:

// Protocol change করা
url.protocol = 'http:';
console.log('New URL:', url.href); // http://example.com/
```

### Hostname এবং Port

```javascript
import { URL } from 'url';

const url = new URL('https://example.com:8080/path');

console.log('Hostname:', url.hostname); // example.com
console.log('Port:', url.port);         // 8080
console.log('Host:', url.host);         // example.com:8080

// Change করা
url.hostname = 'newdomain.com';
url.port = '3000';
console.log('New URL:', url.href); // https://newdomain.com:3000/path
```

### Pathname

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/api/users');

console.log('Pathname:', url.pathname); // /api/users

// Pathname change করা
url.pathname = '/api/posts';
console.log('New URL:', url.href); // https://example.com/api/posts

// Path segments
const segments = url.pathname.split('/').filter(Boolean);
console.log('Segments:', segments); // ['api', 'posts']
```

### Hash

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/page#section1');

console.log('Hash:', url.hash); // #section1

// Hash change করা
url.hash = 'section2';
console.log('New URL:', url.href); // https://example.com/page#section2

// Hash remove করা
url.hash = '';
console.log('No hash:', url.href); // https://example.com/page
```

---

## URLSearchParams

Query parameters handle করার জন্য powerful API।

### URLSearchParams তৈরি করা

```javascript
import { URLSearchParams } from 'url';

// String থেকে
const params1 = new URLSearchParams('name=Alice&age=25&city=Dhaka');

// Object থেকে
const params2 = new URLSearchParams({
  name: 'Bob',
  age: '30',
  city: 'Chittagong'
});

// Array থেকে
const params3 = new URLSearchParams([
  ['name', 'Charlie'],
  ['age', '35'],
  ['city', 'Sylhet']
]);

console.log(params1.toString()); // name=Alice&age=25&city=Dhaka
console.log(params2.toString()); // name=Bob&age=30&city=Chittagong
console.log(params3.toString()); // name=Charlie&age=35&city=Sylhet
```

### Query Parameters পাওয়া

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/search?name=Alice&age=25&city=Dhaka');
const params = url.searchParams;

// Single value পাওয়া
console.log('Name:', params.get('name'));   // Alice
console.log('Age:', params.get('age'));     // 25
console.log('City:', params.get('city'));   // Dhaka
console.log('Missing:', params.get('country')); // null

// Check করা parameter আছে কিনা
console.log('Has name?', params.has('name'));     // true
console.log('Has country?', params.has('country')); // false
```

### Multiple Values

একই parameter-এর multiple values।

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/search?tag=javascript&tag=nodejs&tag=tutorial');
const params = url.searchParams;

// First value only
console.log('First tag:', params.get('tag')); // javascript

// All values
const allTags = params.getAll('tag');
console.log('All tags:', allTags); // ['javascript', 'nodejs', 'tutorial']
```

### Parameters Add/Update/Delete

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/search?name=Alice');
const params = url.searchParams;

// নতুন parameter add করা
params.append('age', '25');
params.append('city', 'Dhaka');
console.log('Added:', url.href);
// https://example.com/search?name=Alice&age=25&city=Dhaka

// Parameter update করা
params.set('name', 'Bob');
console.log('Updated:', url.href);
// https://example.com/search?name=Bob&age=25&city=Dhaka

// Parameter delete করা
params.delete('age');
console.log('Deleted:', url.href);
// https://example.com/search?name=Bob&city=Dhaka

// সব parameters delete করা
// params.forEach((value, key) => params.delete(key));
```

### Parameters Iterate করা

```javascript
import { URL } from 'url';

const url = new URL('https://example.com/search?name=Alice&age=25&city=Dhaka');
const params = url.searchParams;

// forEach()
params.forEach((value, key) => {
  console.log(`${key}: ${value}`);
});

// for...of loop
for (const [key, value] of params) {
  console.log(`${key}: ${value}`);
}

// entries()
for (const [key, value] of params.entries()) {
  console.log(`${key}: ${value}`);
}

// keys()
for (const key of params.keys()) {
  console.log('Key:', key);
}

// values()
for (const value of params.values()) {
  console.log('Value:', value);
}
```

### URLSearchParams Sort করা

```javascript
import { URLSearchParams } from 'url';

const params = new URLSearchParams('z=3&a=1&m=2');
console.log('Original:', params.toString()); // z=3&a=1&m=2

params.sort();
console.log('Sorted:', params.toString()); // a=1&m=2&z=3
```

---

## URL Manipulation

### URL Build করা

```javascript
import { URL } from 'url';

// Base URL
const url = new URL('https://api.example.com');

// Pathname set করা
url.pathname = '/users';

// Query parameters add করা
url.searchParams.append('page', '1');
url.searchParams.append('limit', '10');
url.searchParams.append('sort', 'name');

console.log('Built URL:', url.href);
// https://api.example.com/users?page=1&limit=10&sort=name
```

### Query Builder Function

```javascript
import { URL } from 'url';

function buildUrl(base, path, params = {}) {
  const url = new URL(path, base);
  
  Object.entries(params).forEach(([key, value]) => {
    if (Array.isArray(value)) {
      // Array values-এর জন্য
      value.forEach(v => url.searchParams.append(key, v));
    } else if (value !== undefined && value !== null) {
      url.searchParams.append(key, value);
    }
  });
  
  return url.href;
}

// ব্যবহার
const apiUrl = buildUrl(
  'https://api.example.com',
  '/search',
  {
    q: 'nodejs',
    page: 1,
    limit: 20,
    tags: ['javascript', 'tutorial'],
    author: 'Alice'
  }
);

console.log('API URL:', apiUrl);
// https://api.example.com/search?q=nodejs&page=1&limit=20&tags=javascript&tags=tutorial&author=Alice
```

### URL Modify করা

```javascript
import { URL } from 'url';

function modifyUrl(urlString, modifications) {
  const url = new URL(urlString);
  
  if (modifications.protocol) url.protocol = modifications.protocol;
  if (modifications.hostname) url.hostname = modifications.hostname;
  if (modifications.port) url.port = modifications.port;
  if (modifications.pathname) url.pathname = modifications.pathname;
  if (modifications.hash) url.hash = modifications.hash;
  
  if (modifications.params) {
    Object.entries(modifications.params).forEach(([key, value]) => {
      url.searchParams.set(key, value);
    });
  }
  
  return url.href;
}

// ব্যবহার
const originalUrl = 'http://example.com:8080/old/path?old=value';

const newUrl = modifyUrl(originalUrl, {
  protocol: 'https:',
  port: '443',
  pathname: '/new/path',
  params: {
    new: 'value',
    page: '1'
  },
  hash: 'section'
});

console.log('Original:', originalUrl);
console.log('Modified:', newUrl);
// https://example.com:443/new/path?old=value&new=value&page=1#section
```

---

## Legacy url.parse() API

⚠️ **Deprecated**: নতুন code-এ URL class ব্যবহার করুন।

```javascript
import url from 'url';

// Legacy API (deprecated)
const parsedUrl = url.parse('https://example.com:8080/path?name=value#hash', true);

console.log('Protocol:', parsedUrl.protocol);   // https:
console.log('Hostname:', parsedUrl.hostname);   // example.com
console.log('Port:', parsedUrl.port);           // 8080
console.log('Pathname:', parsedUrl.pathname);   // /path
console.log('Query:', parsedUrl.query);         // { name: 'value' }
console.log('Hash:', parsedUrl.hash);           // #hash

// ✅ Modern API দিয়ে same result
const modernUrl = new URL('https://example.com:8080/path?name=value#hash');
console.log('Protocol:', modernUrl.protocol);
console.log('Hostname:', modernUrl.hostname);
console.log('Port:', modernUrl.port);
console.log('Pathname:', modernUrl.pathname);
console.log('Query:', Object.fromEntries(modernUrl.searchParams));
console.log('Hash:', modernUrl.hash);
```

---

## URL Validation

### Valid URL Check করা

```javascript
import { URL } from 'url';

function isValidUrl(string) {
  try {
    new URL(string);
    return true;
  } catch (error) {
    return false;
  }
}

// Test করা
console.log(isValidUrl('https://example.com'));           // true
console.log(isValidUrl('http://example.com/path'));       // true
console.log(isValidUrl('not a url'));                     // false
console.log(isValidUrl('example.com'));                   // false (protocol missing)
console.log(isValidUrl('ftp://example.com'));             // true
```

### Protocol Validation

```javascript
import { URL } from 'url';

function isValidHttpUrl(string) {
  try {
    const url = new URL(string);
    return url.protocol === 'http:' || url.protocol === 'https:';
  } catch (error) {
    return false;
  }
}

// Test করা
console.log(isValidHttpUrl('https://example.com'));  // true
console.log(isValidHttpUrl('http://example.com'));   // true
console.log(isValidHttpUrl('ftp://example.com'));    // false
console.log(isValidHttpUrl('ws://example.com'));     // false
```

### Domain Validation

```javascript
import { URL } from 'url';

function isValidDomain(string, allowedDomains) {
  try {
    const url = new URL(string);
    return allowedDomains.includes(url.hostname);
  } catch (error) {
    return false;
  }
}

const allowedDomains = ['example.com', 'api.example.com', 'test.com'];

console.log(isValidDomain('https://example.com', allowedDomains));       // true
console.log(isValidDomain('https://api.example.com', allowedDomains));   // true
console.log(isValidDomain('https://malicious.com', allowedDomains));     // false
```

---

## Real-World Examples

### Example 1: API URL Builder

```javascript
import { URL } from 'url';

class ApiUrlBuilder {
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
  }
  
  build(endpoint, options = {}) {
    const url = new URL(endpoint, this.baseUrl);
    
    // Query parameters
    if (options.params) {
      Object.entries(options.params).forEach(([key, value]) => {
        if (value !== undefined && value !== null) {
          url.searchParams.append(key, String(value));
        }
      });
    }
    
    // Pagination
    if (options.page) url.searchParams.set('page', options.page);
    if (options.limit) url.searchParams.set('limit', options.limit);
    
    // Sorting
    if (options.sort) url.searchParams.set('sort', options.sort);
    if (options.order) url.searchParams.set('order', options.order);
    
    // Filtering
    if (options.filter) {
      Object.entries(options.filter).forEach(([key, value]) => {
        url.searchParams.set(`filter[${key}]`, value);
      });
    }
    
    return url.href;
  }
}

// ব্যবহার
const api = new ApiUrlBuilder('https://api.example.com');

const usersUrl = api.build('/users', {
  page: 1,
  limit: 20,
  sort: 'name',
  order: 'asc',
  filter: {
    status: 'active',
    role: 'admin'
  }
});

console.log('Users URL:', usersUrl);
// https://api.example.com/users?page=1&limit=20&sort=name&order=asc&filter[status]=active&filter[role]=admin
```

### Example 2: URL Router

```javascript
import { URL } from 'url';

class UrlRouter {
  constructor() {
    this.routes = new Map();
  }
  
  register(pattern, handler) {
    this.routes.set(pattern, handler);
  }
  
  match(urlString) {
    const url = new URL(urlString, 'http://localhost');
    const pathname = url.pathname;
    
    for (const [pattern, handler] of this.routes) {
      const regex = new RegExp('^' + pattern.replace(/:\w+/g, '([^/]+)') + '$');
      const match = pathname.match(regex);
      
      if (match) {
        const params = {};
        const paramNames = pattern.match(/:\w+/g) || [];
        
        paramNames.forEach((name, index) => {
          params[name.slice(1)] = match[index + 1];
        });
        
        return {
          handler,
          params,
          query: Object.fromEntries(url.searchParams)
        };
      }
    }
    
    return null;
  }
}

// ব্যবহার
const router = new UrlRouter();

router.register('/users', () => 'Get all users');
router.register('/users/:id', (params) => `Get user ${params.id}`);
router.register('/posts/:postId/comments/:commentId', (params) => {
  return `Get comment ${params.commentId} from post ${params.postId}`;
});

// Test করা
const result1 = router.match('http://localhost/users');
console.log(result1);
// { handler: [Function], params: {}, query: {} }

const result2 = router.match('http://localhost/users/123');
console.log(result2);
// { handler: [Function], params: { id: '123' }, query: {} }

const result3 = router.match('http://localhost/posts/456/comments/789?page=2');
console.log(result3);
// { handler: [Function], params: { postId: '456', commentId: '789' }, query: { page: '2' } }
```

### Example 3: URL Sanitizer

```javascript
import { URL } from 'url';

class UrlSanitizer {
  constructor(options = {}) {
    this.allowedProtocols = options.allowedProtocols || ['http:', 'https:'];
    this.allowedDomains = options.allowedDomains || [];
    this.removeParams = options.removeParams || [];
  }
  
  sanitize(urlString) {
    try {
      const url = new URL(urlString);
      
      // Protocol check
      if (!this.allowedProtocols.includes(url.protocol)) {
        throw new Error(`Protocol ${url.protocol} not allowed`);
      }
      
      // Domain check
      if (this.allowedDomains.length > 0 && !this.allowedDomains.includes(url.hostname)) {
        throw new Error(`Domain ${url.hostname} not allowed`);
      }
      
      // Remove specific parameters
      this.removeParams.forEach(param => {
        url.searchParams.delete(param);
      });
      
      // Remove authentication info
      url.username = '';
      url.password = '';
      
      return url.href;
    } catch (error) {
      throw new Error(`Invalid URL: ${error.message}`);
    }
  }
}

// ব্যবহার
const sanitizer = new UrlSanitizer({
  allowedProtocols: ['https:'],
  allowedDomains: ['example.com', 'api.example.com'],
  removeParams: ['utm_source', 'utm_medium', 'session_id']
});

try {
  const sanitized = sanitizer.sanitize(
    'https://user:pass@example.com/path?name=value&utm_source=email&session_id=123'
  );
  console.log('Sanitized:', sanitized);
  // https://example.com/path?name=value
} catch (error) {
  console.error('Error:', error.message);
}
```

---

## Best Practices

### ✅ DO: URL Class ব্যবহার করুন

```javascript
// ✅ Modern URL API
import { URL } from 'url';

const url = new URL('https://example.com/path?key=value');
console.log(url.pathname);

// ❌ Legacy API (deprecated)
import url from 'url';
const parsed = url.parse('https://example.com/path?key=value');
```

### ✅ DO: URL Validation করুন

```javascript
import { URL } from 'url';

function processUrl(urlString) {
  try {
    const url = new URL(urlString);
    // Process URL
    return url.href;
  } catch (error) {
    console.error('Invalid URL:', error.message);
    return null;
  }
}
```

### ✅ DO: URLSearchParams ব্যবহার করুন Query Strings-এর জন্য

```javascript
// ✅ ভালো
const url = new URL('https://example.com');
url.searchParams.append('name', 'Alice & Bob');
console.log(url.href);
// https://example.com/?name=Alice+%26+Bob (automatically encoded)

// ❌ এড়িয়ে চলুন: Manual concatenation
const bad = 'https://example.com/?name=Alice & Bob'; // Not encoded!
```

### ❌ DON'T: Sensitive Information URL-এ রাখবেন না

```javascript
// ❌ ভুল: Password URL-এ
const badUrl = new URL('https://user:password123@example.com');

// ✅ সঠিক: Headers বা body-তে পাঠান
// Authorization: Bearer token
```

---

## Common Mistakes

### ❌ Mistake 1: Relative URL without Base

```javascript
// ❌ ভুল: Base URL ছাড়া relative URL
try {
  const url = new URL('/path'); // Error!
} catch (error) {
  console.error(error.message);
}

// ✅ সঠিক: Base URL প্রদান করুন
const url = new URL('/path', 'https://example.com');
console.log(url.href); // https://example.com/path
```

### ❌ Mistake 2: Query String Manually Build করা

```javascript
// ❌ ভুল: Manual concatenation
const name = 'Alice & Bob';
const badUrl = `https://example.com?name=${name}`; // Not encoded!

// ✅ সঠিক: URLSearchParams ব্যবহার করুন
const url = new URL('https://example.com');
url.searchParams.set('name', name);
console.log(url.href); // Properly encoded
```

### ❌ Mistake 3: Protocol Missing

```javascript
// ❌ ভুল: Protocol নেই
try {
  const url = new URL('example.com'); // Error!
} catch (error) {
  console.error(error.message);
}

// ✅ সঠিক: Protocol add করুন
const url = new URL('https://example.com');
```

### ❌ Mistake 4: searchParams Overwrite করা

```javascript
const url = new URL('https://example.com?existing=value');

// ❌ ভুল: Overwrite করে
url.search = '?new=value'; // existing=value হারিয়ে যাবে

// ✅ সঠিক: searchParams ব্যবহার করুন
url.searchParams.append('new', 'value'); // Both parameters থাকবে
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **URL Class** - Modern URL parsing API
2. **URL Components** - Protocol, hostname, pathname, etc.
3. **URLSearchParams** - Query parameters handle করা
4. **URL Manipulation** - URLs তৈরি এবং modify করা
5. **URL Validation** - Valid URLs check করা
6. **Real-World Examples** - API URL builder, router, sanitizer

### কখন ব্যবহার করবেন

- ✅ URLs parse করতে
- ✅ Query parameters extract/modify করতে
- ✅ API URLs build করতে
- ✅ URL validation
- ✅ Routing systems

### Legacy API এড়িয়ে চলুন

- ❌ `url.parse()` - Deprecated
- ✅ `URL` class - Modern standard

---

**পরবর্তী Lesson**: [১৬. Query String Module](./16-querystring-module.md) - Query String Parsing

**আগের Lesson**: [১৪. HTTPS Module](./14-https-module.md)

---

## References

- [Node.js URL Documentation](https://nodejs.org/api/url.html)
- [WHATWG URL Standard](https://url.spec.whatwg.org/)
- [URLSearchParams MDN](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
