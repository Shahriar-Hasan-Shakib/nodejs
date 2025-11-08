# ১৬. Query String Module

> Query String Parsing এবং Serialization

## বিষয়সূচি
- [Query String Module পরিচিতি](#query-string-module-পরিচিতি)
- [querystring.parse()](#querystringparse)
- [querystring.stringify()](#querystringstringify)
- [querystring.escape() এবং unescape()](#querystringescape-এবং-unescape)
- [URLSearchParams বনাম querystring](#urlsearchparams-বনাম-querystring)
- [Real-World Examples](#real-world-examples)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## Query String Module পরিচিতি

`querystring` module query strings parse এবং format করার utilities প্রদান করে।

**⚠️ Note**: এই module legacy API। নতুন code-এ `URLSearchParams` ব্যবহার করা recommended।

```javascript
// Query string module import করা
import querystring from 'querystring';

// অথবা CommonJS syntax
// const querystring = require('querystring');
```

### Query String কী?

URL-এর `?` চিহ্নের পরে key-value pairs:

```
https://example.com/search?name=Alice&age=25&city=Dhaka
                           └─────────────────────────────┘
                                  Query String
```

---

## querystring.parse()

Query string থেকে object তৈরি করে।

### Basic Parsing

```javascript
import querystring from 'querystring';

const query = 'name=Alice&age=25&city=Dhaka';
const parsed = querystring.parse(query);

console.log(parsed);
// { name: 'Alice', age: '25', city: 'Dhaka' }

// Individual values পাওয়া
console.log('Name:', parsed.name);     // Alice
console.log('Age:', parsed.age);       // 25
console.log('City:', parsed.city);     // Dhaka
```

### Multiple Values

Same key-তে multiple values থাকলে array হয়।

```javascript
import querystring from 'querystring';

const query = 'tag=javascript&tag=nodejs&tag=tutorial';
const parsed = querystring.parse(query);

console.log(parsed);
// { tag: ['javascript', 'nodejs', 'tutorial'] }

console.log('Tags:', parsed.tag); // Array of tags
```

### Custom Separator এবং Assignment

```javascript
import querystring from 'querystring';

// Custom separator (default: '&')
const query1 = 'name=Alice;age=25;city=Dhaka';
const parsed1 = querystring.parse(query1, ';');
console.log(parsed1);
// { name: 'Alice', age: '25', city: 'Dhaka' }

// Custom assignment character (default: '=')
const query2 = 'name:Alice&age:25&city:Dhaka';
const parsed2 = querystring.parse(query2, '&', ':');
console.log(parsed2);
// { name: 'Alice', age: '25', city: 'Dhaka' }
```

### Max Keys Limit

```javascript
import querystring from 'querystring';

const query = 'a=1&b=2&c=3&d=4&e=5';

// Maximum 3 keys parse করবে
const parsed = querystring.parse(query, '&', '=', { maxKeys: 3 });
console.log(parsed);
// { a: '1', b: '2', c: '3' }
// d এবং e ignore করা হয়েছে
```

### URL-encoded Values

```javascript
import querystring from 'querystring';

// URL-encoded query string
const query = 'name=Alice%20Bob&city=New%20York&message=Hello%20%26%20Welcome';
const parsed = querystring.parse(query);

console.log(parsed);
// {
//   name: 'Alice Bob',
//   city: 'New York',
//   message: 'Hello & Welcome'
// }
```

---

## querystring.stringify()

Object থেকে query string তৈরি করে।

### Basic Stringification

```javascript
import querystring from 'querystring';

const obj = {
  name: 'Alice',
  age: 25,
  city: 'Dhaka'
};

const query = querystring.stringify(obj);
console.log(query);
// name=Alice&age=25&city=Dhaka
```

### Arrays

Array values multiple parameters হিসেবে represent হয়।

```javascript
import querystring from 'querystring';

const obj = {
  name: 'Alice',
  tags: ['javascript', 'nodejs', 'tutorial']
};

const query = querystring.stringify(obj);
console.log(query);
// name=Alice&tags=javascript&tags=nodejs&tags=tutorial
```

### Custom Separator এবং Assignment

```javascript
import querystring from 'querystring';

const obj = {
  name: 'Alice',
  age: 25,
  city: 'Dhaka'
};

// Custom separator (;)
const query1 = querystring.stringify(obj, ';');
console.log(query1);
// name=Alice;age=25;city=Dhaka

// Custom separator এবং assignment
const query2 = querystring.stringify(obj, ';', ':');
console.log(query2);
// name:Alice;age:25;city:Dhaka
```

### Special Characters Encoding

```javascript
import querystring from 'querystring';

const obj = {
  name: 'Alice & Bob',
  message: 'Hello World!',
  email: 'user@example.com'
};

const query = querystring.stringify(obj);
console.log(query);
// name=Alice%20%26%20Bob&message=Hello%20World!&email=user%40example.com
```

### Nested Objects (Not Supported)

⚠️ `querystring` nested objects support করে না।

```javascript
import querystring from 'querystring';

const obj = {
  user: {
    name: 'Alice',
    age: 25
  }
};

const query = querystring.stringify(obj);
console.log(query);
// user= (empty, nested object converted to string "[object Object]")

// Alternative: Flatten করুন
const flatObj = {
  'user[name]': 'Alice',
  'user[age]': 25
};

const flatQuery = querystring.stringify(flatObj);
console.log(flatQuery);
// user%5Bname%5D=Alice&user%5Bage%5D=25
```

---

## querystring.escape() এবং unescape()

URL encoding/decoding করার জন্য।

### querystring.escape()

String URL-encode করে।

```javascript
import querystring from 'querystring';

const str = 'Alice & Bob';
const encoded = querystring.escape(str);
console.log(encoded);
// Alice%20%26%20Bob

const email = 'user@example.com';
const encodedEmail = querystring.escape(email);
console.log(encodedEmail);
// user%40example.com

const url = 'https://example.com/page?key=value';
const encodedUrl = querystring.escape(url);
console.log(encodedUrl);
// https%3A%2F%2Fexample.com%2Fpage%3Fkey%3Dvalue
```

### querystring.unescape()

URL-encoded string decode করে।

```javascript
import querystring from 'querystring';

const encoded = 'Alice%20%26%20Bob';
const decoded = querystring.unescape(encoded);
console.log(decoded);
// Alice & Bob

const encodedEmail = 'user%40example.com';
const email = querystring.unescape(encodedEmail);
console.log(email);
// user@example.com
```

### Encoding Comparison

```javascript
import querystring from 'querystring';

const str = 'Hello World! @#$%^&*()';

console.log('Original:', str);
console.log('Escaped:', querystring.escape(str));
console.log('Unescaped:', querystring.unescape(querystring.escape(str)));

// Output:
// Original: Hello World! @#$%^&*()
// Escaped: Hello%20World!%20%40%23%24%25%5E%26*()
// Unescaped: Hello World! @#$%^&*()
```

---

## URLSearchParams বনাম querystring

### URLSearchParams (Modern, Recommended)

```javascript
import { URLSearchParams } from 'url';

// Parse করা
const params = new URLSearchParams('name=Alice&age=25&city=Dhaka');

console.log('Name:', params.get('name'));       // Alice
console.log('Age:', params.get('age'));         // 25
console.log('Has city?', params.has('city'));   // true

// Stringify করা
params.append('country', 'Bangladesh');
console.log('Query:', params.toString());
// name=Alice&age=25&city=Dhaka&country=Bangladesh
```

### querystring (Legacy)

```javascript
import querystring from 'querystring';

// Parse করা
const parsed = querystring.parse('name=Alice&age=25&city=Dhaka');
console.log(parsed);
// { name: 'Alice', age: '25', city: 'Dhaka' }

// Stringify করা
const obj = { name: 'Alice', age: 25 };
console.log(querystring.stringify(obj));
// name=Alice&age=25
```

### Comparison Table

| Feature | URLSearchParams | querystring |
|---------|----------------|-------------|
| Status | ✅ Modern, Standard | ⚠️ Legacy |
| API Style | Object methods | Functions |
| Browser Compatible | ✅ Yes | ❌ Node.js only |
| Multiple Values | `getAll()` method | Automatic arrays |
| Iterate | `for...of`, `forEach()` | Manual iteration |
| Recommended | ✅ Use this | ❌ Avoid in new code |

---

## Real-World Examples

### Example 1: Form Data Parser

```javascript
import querystring from 'querystring';
import http from 'http';

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/submit') {
    let body = '';
    
    req.on('data', chunk => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      // Parse form data
      const formData = querystring.parse(body);
      
      console.log('Form Data:', formData);
      
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({
        message: 'Form received',
        data: formData
      }));
    });
  } else if (req.method === 'GET' && req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <form method="POST" action="/submit">
        <input type="text" name="username" placeholder="Username" required /><br>
        <input type="email" name="email" placeholder="Email" required /><br>
        <textarea name="message" placeholder="Message"></textarea><br>
        <button type="submit">Submit</button>
      </form>
    `);
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### Example 2: Query String Builder

```javascript
import querystring from 'querystring';

class QueryBuilder {
  constructor(base = {}) {
    this.params = { ...base };
  }
  
  set(key, value) {
    this.params[key] = value;
    return this;
  }
  
  remove(key) {
    delete this.params[key];
    return this;
  }
  
  clear() {
    this.params = {};
    return this;
  }
  
  build() {
    return querystring.stringify(this.params);
  }
  
  toString() {
    return this.build();
  }
}

// ব্যবহার
const query = new QueryBuilder({ page: 1 });

query
  .set('limit', 20)
  .set('sort', 'name')
  .set('order', 'asc');

console.log('Query:', query.build());
// page=1&limit=20&sort=name&order=asc

query.remove('order');
console.log('Updated:', query.build());
// page=1&limit=20&sort=name
```

### Example 3: Search Filter

```javascript
import querystring from 'querystring';
import http from 'http';
import { URL } from 'url';

// Sample data
const products = [
  { id: 1, name: 'Laptop', category: 'electronics', price: 50000 },
  { id: 2, name: 'Phone', category: 'electronics', price: 20000 },
  { id: 3, name: 'Shirt', category: 'clothing', price: 1500 },
  { id: 4, name: 'Shoes', category: 'clothing', price: 3000 }
];

const server = http.createServer((req, res) => {
  const reqUrl = new URL(req.url, 'http://localhost');
  
  if (reqUrl.pathname === '/products') {
    // Parse query parameters
    const filters = querystring.parse(reqUrl.search.slice(1));
    
    // Filter products
    let results = products;
    
    if (filters.category) {
      results = results.filter(p => p.category === filters.category);
    }
    
    if (filters.minPrice) {
      results = results.filter(p => p.price >= parseInt(filters.minPrice));
    }
    
    if (filters.maxPrice) {
      results = results.filter(p => p.price <= parseInt(filters.maxPrice));
    }
    
    if (filters.search) {
      const searchTerm = filters.search.toLowerCase();
      results = results.filter(p => p.name.toLowerCase().includes(searchTerm));
    }
    
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      filters: filters,
      count: results.length,
      products: results
    }, null, 2));
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
  console.log('Try: http://localhost:3000/products?category=electronics');
  console.log('Try: http://localhost:3000/products?minPrice=2000&maxPrice=30000');
  console.log('Try: http://localhost:3000/products?search=phone');
});
```

---

## Best Practices

### ✅ DO: URLSearchParams ব্যবহার করুন নতুন Code-এ

```javascript
// ✅ Modern approach
import { URLSearchParams } from 'url';

const params = new URLSearchParams('name=Alice&age=25');
console.log(params.get('name'));

// ❌ Legacy approach (avoid in new code)
import querystring from 'querystring';
const parsed = querystring.parse('name=Alice&age=25');
```

### ✅ DO: Input Validation করুন

```javascript
import querystring from 'querystring';

function parseQuerySafely(query) {
  try {
    const parsed = querystring.parse(query);
    
    // Validate values
    if (parsed.age && isNaN(parsed.age)) {
      throw new Error('Age must be a number');
    }
    
    return parsed;
  } catch (error) {
    console.error('Query parse error:', error.message);
    return {};
  }
}

// ব্যবহার
const result = parseQuerySafely('name=Alice&age=invalid');
// Error logged, returns {}
```

### ✅ DO: Max Keys Limit Set করুন (DoS Protection)

```javascript
import querystring from 'querystring';

// ❌ ভুল: Unlimited keys (DoS risk)
const parsed1 = querystring.parse(maliciousQuery);

// ✅ সঠিক: Limited keys
const parsed2 = querystring.parse(query, '&', '=', { maxKeys: 100 });
```

### ❌ DON'T: Sensitive Data Query String-এ রাখবেন না

```javascript
// ❌ ভুল: Password query string-এ
const badQuery = querystring.stringify({
  username: 'alice',
  password: 'secret123' // Logged in URLs, browser history!
});

// ✅ সঠিক: POST body-তে sensitive data
// Use request body for passwords, tokens, etc.
```

---

## Common Mistakes

### ❌ Mistake 1: Nested Objects

```javascript
import querystring from 'querystring';

// ❌ ভুল: Nested objects work করবে না
const obj = {
  user: {
    name: 'Alice',
    age: 25
  }
};

console.log(querystring.stringify(obj));
// user= (incorrect)

// ✅ সঠিক: Flatten করুন
const flatObj = {
  'user.name': 'Alice',
  'user.age': 25
};

console.log(querystring.stringify(flatObj));
// user.name=Alice&user.age=25
```

### ❌ Mistake 2: Type Coercion

```javascript
import querystring from 'querystring';

const parsed = querystring.parse('age=25&active=true');

console.log(typeof parsed.age);      // 'string', not number!
console.log(typeof parsed.active);   // 'string', not boolean!

// ✅ সঠিক: Manual type conversion
const age = parseInt(parsed.age);
const active = parsed.active === 'true';
```

### ❌ Mistake 3: Empty Values

```javascript
import querystring from 'querystring';

// Empty values
const parsed = querystring.parse('name=&age=25');

console.log(parsed);
// { name: '', age: '25' }

console.log(parsed.name === '');     // true
console.log(parsed.name === null);   // false
console.log(parsed.name === undefined); // false

// Check করুন
if (!parsed.name) {
  console.log('Name is empty');
}
```

### ❌ Mistake 4: URL থেকে Directly Parse করা

```javascript
import querystring from 'querystring';

// ❌ ভুল: Full URL parse করা
const fullUrl = 'https://example.com/path?name=Alice&age=25';
const parsed = querystring.parse(fullUrl); // Incorrect!

// ✅ সঠিক: শুধু query string part
const url = new URL(fullUrl);
const query = url.search.slice(1); // Remove '?'
const correct = querystring.parse(query);
console.log(correct);
// { name: 'Alice', age: '25' }
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **querystring.parse()** - Query string থেকে object
2. **querystring.stringify()** - Object থেকে query string
3. **querystring.escape/unescape()** - URL encoding/decoding
4. **URLSearchParams বনাম querystring** - Modern vs Legacy
5. **Real-World Examples** - Form parser, query builder, search filter

### Migration Recommendation

⚠️ **Legacy Module**: `querystring` হল legacy API। নতুন projects-এ `URLSearchParams` ব্যবহার করুন।

```javascript
// ✅ Recommended for new code
import { URLSearchParams } from 'url';

// ⚠️ Legacy (still works but not recommended)
import querystring from 'querystring';
```

### কখন ব্যবহার করবেন

- ✅ Legacy codebase maintain করতে
- ✅ Simple query string operations (যদি URLSearchParams না চান)
- ⚠️ নতুন projects-এ URLSearchParams prefer করুন

---

**পরবর্তী Lesson**: [১৭. Util Module](./17-util-module.md) - Utility Functions

**আগের Lesson**: [১৫. URL Module](./15-url-module.md)

---

## References

- [Node.js Query String Documentation](https://nodejs.org/api/querystring.html)
- [URLSearchParams (Modern Alternative)](https://nodejs.org/api/url.html#class-urlsearchparams)
- [URL Encoding](https://developer.mozilla.org/en-US/docs/Glossary/percent-encoding)
