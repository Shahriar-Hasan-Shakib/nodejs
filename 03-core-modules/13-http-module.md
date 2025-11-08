# ১৩. HTTP Module

> HTTP Server এবং Client তৈরি করা

## বিষয়সূচি
- [HTTP Module পরিচিতি](#http-module-পরিচিতি)
- [HTTP Server তৈরি করা](#http-server-তৈরি-করা)
- [Request Object (IncomingMessage)](#request-object-incomingmessage)
- [Response Object (ServerResponse)](#response-object-serverresponse)
- [HTTP Methods Handle করা](#http-methods-handle-করা)
- [Routing তৈরি করা](#routing-তৈরি-করা)
- [Request Body Parse করা](#request-body-parse-করা)
- [Query Strings Handle করা](#query-strings-handle-করা)
- [Static Files Serve করা](#static-files-serve-করা)
- [HTTP Client Requests](#http-client-requests)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## HTTP Module পরিচিতি

Node.js-এর `http` module HTTP server এবং client তৈরি করার জন্য built-in functionality প্রদান করে।

**কেন HTTP Module?**
- ✅ Web servers তৈরি করতে
- ✅ REST APIs develop করতে
- ✅ HTTP requests পাঠাতে
- ✅ External dependencies ছাড়াই web applications তৈরি করতে

```javascript
// HTTP module import করা
import http from 'http';

// অথবা CommonJS syntax
// const http = require('http');
```

---

## HTTP Server তৈরি করা

### Basic HTTP Server

```javascript
import http from 'http';

// Server তৈরি করা
const server = http.createServer((req, res) => {
  // Response header set করা
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  
  // Response body পাঠানো
  res.end('Hello, World!');
});

// Server listen করানো
const PORT = 3000;
server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});
```

চালান: `node server.js`  
Browser-এ যান: `http://localhost:3000`

### Server Events

HTTP server EventEmitter extend করে, তাই events listen করা যায়।

```javascript
import http from 'http';

const server = http.createServer();

// request event
server.on('request', (req, res) => {
  console.log(`${req.method} ${req.url}`);
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from event handler');
});

// connection event
server.on('connection', (socket) => {
  console.log('New connection established');
});

// close event
server.on('close', () => {
  console.log('Server closed');
});

// error event
server.on('error', (err) => {
  console.error('Server error:', err.message);
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

### HTML Response

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html' });
  
  const html = `
    <!DOCTYPE html>
    <html>
    <head>
      <title>Node.js Server</title>
      <style>
        body { font-family: Arial; padding: 20px; }
        h1 { color: #333; }
      </style>
    </head>
    <body>
      <h1>Welcome to Node.js HTTP Server</h1>
      <p>This is served from Node.js!</p>
      <p>Current time: ${new Date().toLocaleString()}</p>
    </body>
    </html>
  `;
  
  res.end(html);
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

### JSON Response

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  
  const data = {
    message: 'Hello, World!',
    timestamp: new Date().toISOString(),
    server: 'Node.js HTTP Server'
  };
  
  res.end(JSON.stringify(data));
});

server.listen(3000, () => {
  console.log('JSON API running on port 3000');
});
```

---

## Request Object (IncomingMessage)

Request object (`req`) client থেকে আসা সব information contain করে।

### Request Properties

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  console.log('--- Request Details ---');
  console.log('Method:', req.method);           // GET, POST, PUT, etc.
  console.log('URL:', req.url);                 // /path?query=value
  console.log('HTTP Version:', req.httpVersion); // 1.1
  console.log('Headers:', req.headers);         // Object of headers
  
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Check console for request details');
});

server.listen(3000);
```

### Request Headers

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  // Specific headers পাওয়া
  const userAgent = req.headers['user-agent'];
  const contentType = req.headers['content-type'];
  const host = req.headers['host'];
  
  console.log('User Agent:', userAgent);
  console.log('Content Type:', contentType);
  console.log('Host:', host);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    headers: req.headers,
    userAgent: userAgent
  }, null, 2));
});

server.listen(3000);
```

### Request URL Parsing

```javascript
import http from 'http';
import { URL } from 'url';

const server = http.createServer((req, res) => {
  // URL parse করা
  const baseURL = `http://${req.headers.host}`;
  const reqUrl = new URL(req.url, baseURL);
  
  console.log('Pathname:', reqUrl.pathname);       // /path
  console.log('Search:', reqUrl.search);           // ?key=value
  console.log('Query Params:', reqUrl.searchParams); // URLSearchParams object
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    pathname: reqUrl.pathname,
    search: reqUrl.search,
    params: Object.fromEntries(reqUrl.searchParams)
  }, null, 2));
});

server.listen(3000);
// Visit: http://localhost:3000/users?age=25&name=Alice
```

---

## Response Object (ServerResponse)

Response object (`res`) client-কে response পাঠানোর জন্য methods প্রদান করে।

### Response Methods

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  // Status code এবং headers set করা
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.setHeader('X-Custom-Header', 'MyValue');
  
  // অথবা writeHead() ব্যবহার করুন
  // res.writeHead(200, {
  //   'Content-Type': 'text/plain',
  //   'X-Custom-Header': 'MyValue'
  // });
  
  // Response body লেখা
  res.write('Hello, ');
  res.write('World!\n');
  
  // Response শেষ করা
  res.end('Goodbye!');
});

server.listen(3000);
```

### Status Codes

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, `http://${req.headers.host}`);
  
  if (pathname === '/') {
    // 200 - OK
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Home Page');
  } else if (pathname === '/about') {
    // 200 - OK
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('About Page');
  } else if (pathname === '/redirect') {
    // 301 - Moved Permanently
    res.writeHead(301, { 'Location': '/' });
    res.end();
  } else if (pathname === '/error') {
    // 500 - Internal Server Error
    res.writeHead(500, { 'Content-Type': 'text/plain' });
    res.end('Internal Server Error');
  } else {
    // 404 - Not Found
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('404 - Page Not Found');
  }
});

server.listen(3000);
```

### Common HTTP Status Codes

| Code | বর্ণনা |
|------|--------|
| 200 | OK - Successful request |
| 201 | Created - Resource তৈরি হয়েছে |
| 204 | No Content - Successful, কিন্তু content নেই |
| 301 | Moved Permanently - Permanent redirect |
| 302 | Found - Temporary redirect |
| 400 | Bad Request - Invalid request |
| 401 | Unauthorized - Authentication required |
| 403 | Forbidden - Access denied |
| 404 | Not Found - Resource পাওয়া যায়নি |
| 500 | Internal Server Error - Server error |

---

## HTTP Methods Handle করা

### GET এবং POST Methods

```javascript
import http from 'http';
import { URL } from 'url';

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, `http://${req.headers.host}`);
  
  if (pathname === '/' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <h1>Home Page</h1>
      <form method="POST" action="/submit">
        <input type="text" name="username" placeholder="Username" />
        <button type="submit">Submit</button>
      </form>
    `);
  } else if (pathname === '/submit' && req.method === 'POST') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Form submitted!');
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('404 - Not Found');
  }
});

server.listen(3000);
```

### All HTTP Methods

```javascript
import http from 'http';
import { URL } from 'url';

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, `http://${req.headers.host}`);
  const method = req.method;
  
  // Method এবং path অনুযায়ী response
  if (pathname === '/api/users') {
    if (method === 'GET') {
      // Read all users
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ message: 'Get all users' }));
    } else if (method === 'POST') {
      // Create new user
      res.writeHead(201, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ message: 'User created' }));
    } else if (method === 'PUT') {
      // Update user
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ message: 'User updated' }));
    } else if (method === 'DELETE') {
      // Delete user
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ message: 'User deleted' }));
    } else {
      // Method not allowed
      res.writeHead(405, { 'Content-Type': 'text/plain' });
      res.end('Method Not Allowed');
    }
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('404 - Not Found');
  }
});

server.listen(3000);
```

---

## Routing তৈরি করা

### Basic Routing

```javascript
import http from 'http';
import { URL } from 'url';

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, `http://${req.headers.host}`);
  
  // Routes define করা
  switch (pathname) {
    case '/':
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end('<h1>Home Page</h1>');
      break;
      
    case '/about':
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end('<h1>About Page</h1>');
      break;
      
    case '/contact':
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end('<h1>Contact Page</h1>');
      break;
      
    case '/api/data':
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ message: 'API Data' }));
      break;
      
    default:
      res.writeHead(404, { 'Content-Type': 'text/html' });
      res.end('<h1>404 - Page Not Found</h1>');
  }
});

server.listen(3000, () => {
  console.log('Server with routing on port 3000');
});
```

### Router Class তৈরি করা

```javascript
import http from 'http';
import { URL } from 'url';

class Router {
  constructor() {
    this.routes = {
      GET: {},
      POST: {},
      PUT: {},
      DELETE: {}
    };
  }
  
  // Route register করা
  get(path, handler) {
    this.routes.GET[path] = handler;
  }
  
  post(path, handler) {
    this.routes.POST[path] = handler;
  }
  
  put(path, handler) {
    this.routes.PUT[path] = handler;
  }
  
  delete(path, handler) {
    this.routes.DELETE[path] = handler;
  }
  
  // Request handle করা
  handle(req, res) {
    const { pathname } = new URL(req.url, `http://${req.headers.host}`);
    const method = req.method;
    
    const handler = this.routes[method]?.[pathname];
    
    if (handler) {
      handler(req, res);
    } else {
      res.writeHead(404, { 'Content-Type': 'text/plain' });
      res.end('404 - Not Found');
    }
  }
}

// ব্যবহার
const router = new Router();

// Routes define করা
router.get('/', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html' });
  res.end('<h1>Home Page</h1>');
});

router.get('/about', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html' });
  res.end('<h1>About Page</h1>');
});

router.get('/api/users', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ users: ['Alice', 'Bob'] }));
});

router.post('/api/users', (req, res) => {
  res.writeHead(201, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ message: 'User created' }));
});

// Server তৈরি করা
const server = http.createServer((req, res) => {
  router.handle(req, res);
});

server.listen(3000, () => {
  console.log('Server with Router class on port 3000');
});
```

---

## Request Body Parse করা

POST/PUT requests-এ data body-তে আসে। এটি parse করতে হয়।

### JSON Body Parse করা

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/api/users') {
    let body = '';
    
    // Data chunks receive করা
    req.on('data', (chunk) => {
      body += chunk.toString();
    });
    
    // সব data receive হলে
    req.on('end', () => {
      try {
        // JSON parse করা
        const data = JSON.parse(body);
        
        console.log('Received data:', data);
        
        res.writeHead(201, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({
          message: 'User created',
          user: data
        }));
      } catch (error) {
        res.writeHead(400, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ error: 'Invalid JSON' }));
      }
    });
    
    // Error handling
    req.on('error', (err) => {
      console.error('Request error:', err);
      res.writeHead(500, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ error: 'Server error' }));
    });
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000);

// Test করার জন্য curl command:
// curl -X POST http://localhost:3000/api/users \
//   -H "Content-Type: application/json" \
//   -d '{"name":"Alice","age":25}'
```

### Form Data Parse করা

```javascript
import http from 'http';
import querystring from 'querystring';

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/submit') {
    let body = '';
    
    req.on('data', (chunk) => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      // URL-encoded form data parse করা
      const formData = querystring.parse(body);
      
      console.log('Form Data:', formData);
      
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end(`
        <h1>Form Submitted</h1>
        <p>Name: ${formData.name}</p>
        <p>Email: ${formData.email}</p>
        <a href="/">Go Back</a>
      `);
    });
  } else if (req.method === 'GET' && req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <h1>Submit Form</h1>
      <form method="POST" action="/submit">
        <input type="text" name="name" placeholder="Name" required /><br><br>
        <input type="email" name="email" placeholder="Email" required /><br><br>
        <button type="submit">Submit</button>
      </form>
    `);
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000);
```

### Body Parser Helper Function

```javascript
import http from 'http';

// Reusable body parser function
function parseBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    
    req.on('data', (chunk) => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      try {
        // JSON parse করার চেষ্টা
        const data = JSON.parse(body);
        resolve(data);
      } catch (error) {
        // JSON না হলে raw text return করা
        resolve(body);
      }
    });
    
    req.on('error', reject);
  });
}

// ব্যবহার
const server = http.createServer(async (req, res) => {
  if (req.method === 'POST' && req.url === '/api/data') {
    try {
      const body = await parseBody(req);
      
      console.log('Received:', body);
      
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ received: body }));
    } catch (error) {
      res.writeHead(500, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ error: error.message }));
    }
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000);
```

---

## Query Strings Handle করা

URL query parameters থেকে data extract করা।

```javascript
import http from 'http';
import { URL } from 'url';

const server = http.createServer((req, res) => {
  const reqUrl = new URL(req.url, `http://${req.headers.host}`);
  
  // Query parameters পাওয়া
  const name = reqUrl.searchParams.get('name');
  const age = reqUrl.searchParams.get('age');
  const city = reqUrl.searchParams.get('city');
  
  // সব query parameters পাওয়া
  const allParams = Object.fromEntries(reqUrl.searchParams);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    name: name,
    age: age,
    city: city,
    allParams: allParams
  }, null, 2));
});

server.listen(3000);

// Test করুন:
// http://localhost:3000/?name=Alice&age=25&city=Dhaka
```

### Query Parameters দিয়ে Search

```javascript
import http from 'http';
import { URL } from 'url';

// Sample data
const users = [
  { id: 1, name: 'Alice', age: 25, city: 'Dhaka' },
  { id: 2, name: 'Bob', age: 30, city: 'Chittagong' },
  { id: 3, name: 'Charlie', age: 25, city: 'Dhaka' },
  { id: 4, name: 'David', age: 35, city: 'Sylhet' }
];

const server = http.createServer((req, res) => {
  const reqUrl = new URL(req.url, `http://${req.headers.host}`);
  
  if (reqUrl.pathname === '/api/users') {
    // Query parameters
    const ageFilter = reqUrl.searchParams.get('age');
    const cityFilter = reqUrl.searchParams.get('city');
    
    // Filter করা
    let filteredUsers = users;
    
    if (ageFilter) {
      filteredUsers = filteredUsers.filter(u => u.age === parseInt(ageFilter));
    }
    
    if (cityFilter) {
      filteredUsers = filteredUsers.filter(u => u.city === cityFilter);
    }
    
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      count: filteredUsers.length,
      users: filteredUsers
    }, null, 2));
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('Not Found');
  }
});

server.listen(3000);

// Test করুন:
// http://localhost:3000/api/users
// http://localhost:3000/api/users?age=25
// http://localhost:3000/api/users?city=Dhaka
// http://localhost:3000/api/users?age=25&city=Dhaka
```

---

## Static Files Serve করা

HTML, CSS, JavaScript, images ইত্যাদি static files serve করা।

```javascript
import http from 'http';
import fs from 'fs/promises';
import path from 'path';
import { URL } from 'url';

// MIME types mapping
const mimeTypes = {
  '.html': 'text/html',
  '.css': 'text/css',
  '.js': 'text/javascript',
  '.json': 'application/json',
  '.png': 'image/png',
  '.jpg': 'image/jpeg',
  '.gif': 'image/gif',
  '.svg': 'image/svg+xml',
  '.txt': 'text/plain'
};

const server = http.createServer(async (req, res) => {
  try {
    const reqUrl = new URL(req.url, `http://${req.headers.host}`);
    let filePath = '.' + reqUrl.pathname;
    
    // Default file
    if (filePath === './') {
      filePath = './index.html';
    }
    
    // File extension পাওয়া
    const ext = path.extname(filePath);
    const contentType = mimeTypes[ext] || 'application/octet-stream';
    
    // File read করা
    const content = await fs.readFile(filePath);
    
    // Response পাঠানো
    res.writeHead(200, { 'Content-Type': contentType });
    res.end(content);
    
  } catch (error) {
    if (error.code === 'ENOENT') {
      // File not found
      res.writeHead(404, { 'Content-Type': 'text/html' });
      res.end('<h1>404 - File Not Found</h1>');
    } else {
      // Server error
      res.writeHead(500, { 'Content-Type': 'text/plain' });
      res.end('Server Error');
      console.error(error);
    }
  }
});

server.listen(3000, () => {
  console.log('Static file server on port 3000');
});
```

---

## HTTP Client Requests

Node.js থেকে HTTP requests পাঠানো (external APIs call করা)।

### GET Request

```javascript
import http from 'http';

// GET request পাঠানো
const options = {
  hostname: 'jsonplaceholder.typicode.com',
  port: 80,
  path: '/posts/1',
  method: 'GET'
};

const req = http.request(options, (res) => {
  console.log(`Status Code: ${res.statusCode}`);
  
  let data = '';
  
  // Data receive করা
  res.on('data', (chunk) => {
    data += chunk;
  });
  
  // সব data receive হলে
  res.on('end', () => {
    console.log('Response:');
    console.log(JSON.parse(data));
  });
});

// Error handling
req.on('error', (error) => {
  console.error('Request Error:', error.message);
});

// Request send করা
req.end();
```

### GET Request Shortcut (http.get)

```javascript
import http from 'http';

http.get('http://jsonplaceholder.typicode.com/users/1', (res) => {
  let data = '';
  
  res.on('data', (chunk) => data += chunk);
  
  res.on('end', () => {
    console.log(JSON.parse(data));
  });
}).on('error', (err) => {
  console.error('Error:', err.message);
});
```

### POST Request

```javascript
import http from 'http';

const postData = JSON.stringify({
  title: 'My Post',
  body: 'This is the content',
  userId: 1
});

const options = {
  hostname: 'jsonplaceholder.typicode.com',
  port: 80,
  path: '/posts',
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Content-Length': Buffer.byteLength(postData)
  }
};

const req = http.request(options, (res) => {
  console.log(`Status Code: ${res.statusCode}`);
  
  let data = '';
  res.on('data', (chunk) => data += chunk);
  res.on('end', () => {
    console.log('Response:', JSON.parse(data));
  });
});

req.on('error', (error) => {
  console.error('Error:', error.message);
});

// Data write করা
req.write(postData);
req.end();
```

### HTTP Request Wrapper Function

```javascript
import http from 'http';
import https from 'https';
import { URL } from 'url';

function request(url, options = {}) {
  return new Promise((resolve, reject) => {
    const parsedUrl = new URL(url);
    const protocol = parsedUrl.protocol === 'https:' ? https : http;
    
    const requestOptions = {
      hostname: parsedUrl.hostname,
      port: parsedUrl.port,
      path: parsedUrl.pathname + parsedUrl.search,
      method: options.method || 'GET',
      headers: options.headers || {}
    };
    
    const req = protocol.request(requestOptions, (res) => {
      let data = '';
      
      res.on('data', (chunk) => data += chunk);
      
      res.on('end', () => {
        resolve({
          statusCode: res.statusCode,
          headers: res.headers,
          body: data
        });
      });
    });
    
    req.on('error', reject);
    
    if (options.body) {
      req.write(options.body);
    }
    
    req.end();
  });
}

// ব্যবহার
async function main() {
  try {
    // GET request
    const response = await request('http://jsonplaceholder.typicode.com/posts/1');
    console.log('Status:', response.statusCode);
    console.log('Body:', JSON.parse(response.body));
    
    // POST request
    const postResponse = await request('http://jsonplaceholder.typicode.com/posts', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        title: 'New Post',
        body: 'Content',
        userId: 1
      })
    });
    
    console.log('POST Status:', postResponse.statusCode);
    console.log('POST Body:', JSON.parse(postResponse.body));
  } catch (error) {
    console.error('Error:', error.message);
  }
}

main();
```

---

## Best Practices

### ✅ DO: সবসময় Error Handling করুন

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  try {
    // Request handling code
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Success');
  } catch (error) {
    console.error('Error:', error);
    res.writeHead(500, { 'Content-Type': 'text/plain' });
    res.end('Internal Server Error');
  }
});

server.on('error', (err) => {
  console.error('Server error:', err);
});

server.listen(3000);
```

### ✅ DO: Proper Content-Type Set করুন

```javascript
// ✅ সঠিক
res.writeHead(200, { 'Content-Type': 'application/json' });
res.end(JSON.stringify({ data: 'value' }));

// ✅ সঠিক
res.writeHead(200, { 'Content-Type': 'text/html' });
res.end('<h1>Hello</h1>');
```

### ✅ DO: Request Validation করুন

```javascript
import http from 'http';

const server = http.createServer(async (req, res) => {
  // Method validation
  if (req.method !== 'POST') {
    res.writeHead(405, { 'Content-Type': 'text/plain' });
    res.end('Method Not Allowed');
    return;
  }
  
  // Content-Type validation
  if (req.headers['content-type'] !== 'application/json') {
    res.writeHead(415, { 'Content-Type': 'text/plain' });
    res.end('Unsupported Media Type');
    return;
  }
  
  // Proceed with request handling
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ success: true }));
});

server.listen(3000);
```

### ❌ DON'T: Response পাঠানোর পরে আবার পাঠাবেন না

```javascript
// ❌ ভুল
res.end('First response');
res.end('Second response'); // Error!

// ✅ সঠিক
if (condition) {
  res.end('Response 1');
  return;
}
res.end('Response 2');
```

---

## Common Mistakes

### ❌ Mistake 1: Headers পাঠানোর পরে Set করা

```javascript
// ❌ ভুল
res.write('Hello');
res.setHeader('Content-Type', 'text/plain'); // Error!

// ✅ সঠিক
res.setHeader('Content-Type', 'text/plain');
res.write('Hello');
res.end();
```

### ❌ Mistake 2: Async Body Parsing ভুলে যাওয়া

```javascript
// ❌ ভুল
const server = http.createServer((req, res) => {
  const body = req.body; // undefined!
  res.end(body);
});

// ✅ সঠিক
const server = http.createServer((req, res) => {
  let body = '';
  req.on('data', chunk => body += chunk);
  req.on('end', () => {
    console.log(body);
    res.end('Received');
  });
});
```

### ❌ Mistake 3: Port Already in Use

```javascript
// ❌ সমস্যা: Port already in use
server.listen(3000); // Error: EADDRINUSE

// ✅ সমাধান: Error handling করুন
server.listen(3000);

server.on('error', (err) => {
  if (err.code === 'EADDRINUSE') {
    console.error('Port 3000 is already in use');
    process.exit(1);
  }
});
```

### ❌ Mistake 4: Memory Leak - Response শেষ না করা

```javascript
// ❌ ভুল: res.end() call করা হয়নি
const server = http.createServer((req, res) => {
  res.write('Hello'); // Connection open থাকবে!
});

// ✅ সঠিক
const server = http.createServer((req, res) => {
  res.write('Hello');
  res.end(); // Connection close করা
});
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **HTTP Server** - `http.createServer()` দিয়ে server তৈরি
2. **Request Object** - Client request information
3. **Response Object** - Client-কে response পাঠানো
4. **HTTP Methods** - GET, POST, PUT, DELETE handle করা
5. **Routing** - URL paths handle করা
6. **Request Body** - POST data parse করা
7. **Query Strings** - URL parameters extract করা
8. **Static Files** - HTML, CSS, images serve করা
9. **HTTP Client** - External APIs call করা

### কখন ব্যবহার করবেন

- ✅ Simple web servers তৈরিতে
- ✅ REST APIs develop করতে
- ✅ Learning এবং prototyping
- ✅ Microservices যেখানে external dependencies এড়িয়ে চলতে হবে

### কখন ব্যবহার করবেন না

- ❌ Production-grade applications (Express.js ব্যবহার করুন)
- ❌ Complex routing requirements
- ❌ Large-scale applications (framework ব্যবহার করুন)

---

**পরবর্তী Lesson**: [১৪. HTTPS Module](./14-https-module.md) - Secure HTTP Server

**আগের Lesson**: [১২. Events Module](./12-events-module.md)

---

## References

- [Node.js HTTP Documentation](https://nodejs.org/api/http.html)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
