# HTTP Server Deep Dive
> Advanced HTTP server configuration এবং techniques

## বিষয়সূচি
- [Advanced HTTP Server Configuration](#advanced-http-server-configuration)
- [Request Body Parsing](#request-body-parsing)
- [Form Data হ্যান্ডল করা](#form-data-হ্যান্ডল-করা)
- [File Upload হ্যান্ডল করা](#file-upload-হ্যান্ডল-করা)
- [Cookie Management](#cookie-management)
- [Session Management](#session-management)
- [CORS](#cors-cross-origin-resource-sharing)
- [Content Negotiation](#content-negotiation)
- [HTTP/2 Support](#http2-support)
- [Server-Sent Events](#server-sent-events-sse)
- [Best Practices](#best-practices)

---

## Advanced HTTP Server Configuration

### Production-Ready HTTP Server

```javascript
import http from 'http';

const server = http.createServer((req, res) => {
  // Request timeout
  req.setTimeout(30000); // 30 seconds
  
  // Response headers
  res.setHeader('X-Powered-By', 'Node.js');
  res.setHeader('X-Content-Type-Options', 'nosniff');
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ status: 'ok' }));
});

// Server configuration
server.timeout = 120000; // 2 minutes
server.keepAliveTimeout = 65000; // 65 seconds
server.maxHeadersCount = 100;

// Error handling
server.on('error', (error) => {
  console.error('Server error:', error);
});

server.on('clientError', (error, socket) => {
  socket.end('HTTP/1.1 400 Bad Request\r\n\r\n');
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### Request Headers Processing

```javascript
import http from 'http';

http.createServer((req, res) => {
  // Headers পড়া
  const userAgent = req.headers['user-agent'];
  const contentType = req.headers['content-type'];
  const accept = req.headers['accept'];
  
  console.log('User-Agent:', userAgent);
  console.log('Content-Type:', contentType);
  console.log('Accept:', accept);
  
  // সব headers দেখা
  console.log('All headers:', req.headers);
  
  res.end('Headers received');
}).listen(3000);
```

---

## Request Body Parsing

### JSON Body Parsing

```javascript
import http from 'http';

function parseJSON(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    
    req.on('data', (chunk) => {
      body += chunk.toString();
      
      // Body size limit (1MB)
      if (body.length > 1e6) {
        req.socket.destroy();
        reject(new Error('Request body too large'));
      }
    });
    
    req.on('end', () => {
      try {
        const parsed = JSON.parse(body);
        resolve(parsed);
      } catch (error) {
        reject(new Error('Invalid JSON'));
      }
    });
    
    req.on('error', reject);
  });
}

http.createServer(async (req, res) => {
  if (req.method === 'POST' && req.url === '/api/data') {
    try {
      const data = await parseJSON(req);
      
      console.log('Received data:', data);
      
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ success: true, data }));
    } catch (error) {
      res.writeHead(400, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ error: error.message }));
    }
  } else {
    res.writeHead(404);
    res.end('Not Found');
  }
}).listen(3000);
```

### URL-Encoded Body Parsing

```javascript
import http from 'http';
import querystring from 'querystring';

function parseURLEncoded(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    
    req.on('data', (chunk) => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      const parsed = querystring.parse(body);
      resolve(parsed);
    });
    
    req.on('error', reject);
  });
}

http.createServer(async (req, res) => {
  if (req.method === 'POST' && req.headers['content-type'] === 'application/x-www-form-urlencoded') {
    const data = await parseURLEncoded(req);
    console.log('Form data:', data);
    
    res.end('Form received');
  }
}).listen(3000);
```

---

## Form Data হ্যান্ডল করা

### Multipart Form Data Parser

```javascript
import http from 'http';

class MultipartParser {
  constructor(req) {
    this.req = req;
    this.boundary = this.getBoundary();
  }
  
  getBoundary() {
    const contentType = this.req.headers['content-type'];
    const match = contentType.match(/boundary=(.+)$/);
    return match ? match[1] : null;
  }
  
  async parse() {
    return new Promise((resolve, reject) => {
      const chunks = [];
      
      this.req.on('data', (chunk) => {
        chunks.push(chunk);
      });
      
      this.req.on('end', () => {
        const buffer = Buffer.concat(chunks);
        const parts = this.parseParts(buffer);
        resolve(parts);
      });
      
      this.req.on('error', reject);
    });
  }
  
  parseParts(buffer) {
    const boundaryBuffer = Buffer.from(`--${this.boundary}`);
    const parts = [];
    let start = 0;
    
    while (true) {
      const boundaryIndex = buffer.indexOf(boundaryBuffer, start);
      if (boundaryIndex === -1) break;
      
      const nextBoundary = buffer.indexOf(boundaryBuffer, boundaryIndex + boundaryBuffer.length);
      if (nextBoundary === -1) break;
      
      const partData = buffer.slice(
        boundaryIndex + boundaryBuffer.length,
        nextBoundary
      );
      
      const part = this.parsePart(partData);
      if (part) parts.push(part);
      
      start = nextBoundary;
    }
    
    return parts;
  }
  
  parsePart(buffer) {
    const headerEnd = buffer.indexOf('\r\n\r\n');
    if (headerEnd === -1) return null;
    
    const headers = buffer.slice(0, headerEnd).toString();
    const content = buffer.slice(headerEnd + 4, buffer.length - 2);
    
    // Content-Disposition parse করা
    const nameMatch = headers.match(/name="([^"]+)"/);
    const filenameMatch = headers.match(/filename="([^"]+)"/);
    
    return {
      name: nameMatch ? nameMatch[1] : null,
      filename: filenameMatch ? filenameMatch[1] : null,
      content: content
    };
  }
}

http.createServer(async (req, res) => {
  if (req.method === 'POST' && req.headers['content-type']?.includes('multipart/form-data')) {
    const parser = new MultipartParser(req);
    const parts = await parser.parse();
    
    console.log('Form parts:', parts);
    
    res.end('Form data received');
  }
}).listen(3000);
```

---

## File Upload হ্যান্ডল করা

### Simple File Upload

```javascript
import http from 'http';
import fs from 'fs';
import path from 'path';

const UPLOAD_DIR = './uploads';

// Upload directory তৈরি করা
fs.mkdirSync(UPLOAD_DIR, { recursive: true });

http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const filename = req.headers['x-filename'] || `file-${Date.now()}`;
    const filepath = path.join(UPLOAD_DIR, filename);
    
    const writeStream = fs.createWriteStream(filepath);
    
    let uploadedBytes = 0;
    
    req.on('data', (chunk) => {
      uploadedBytes += chunk.length;
      console.log(`Uploaded: ${uploadedBytes} bytes`);
    });
    
    req.pipe(writeStream);
    
    writeStream.on('finish', () => {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({
        success: true,
        filename,
        size: uploadedBytes
      }));
    });
    
    writeStream.on('error', (error) => {
      res.writeHead(500);
      res.end('Upload failed');
    });
  } else {
    res.writeHead(404);
    res.end('Not Found');
  }
}).listen(3000);
```

---

## Cookie Management

### Cookie Parser এবং Setter

```javascript
import http from 'http';

class CookieManager {
  static parse(cookieHeader) {
    const cookies = {};
    
    if (cookieHeader) {
      cookieHeader.split(';').forEach(cookie => {
        const [name, value] = cookie.trim().split('=');
        cookies[name] = decodeURIComponent(value);
      });
    }
    
    return cookies;
  }
  
  static serialize(name, value, options = {}) {
    let cookie = `${name}=${encodeURIComponent(value)}`;
    
    if (options.maxAge) {
      cookie += `; Max-Age=${options.maxAge}`;
    }
    
    if (options.expires) {
      cookie += `; Expires=${options.expires.toUTCString()}`;
    }
    
    if (options.path) {
      cookie += `; Path=${options.path}`;
    }
    
    if (options.domain) {
      cookie += `; Domain=${options.domain}`;
    }
    
    if (options.secure) {
      cookie += '; Secure';
    }
    
    if (options.httpOnly) {
      cookie += '; HttpOnly';
    }
    
    if (options.sameSite) {
      cookie += `; SameSite=${options.sameSite}`;
    }
    
    return cookie;
  }
}

http.createServer((req, res) => {
  // Cookies পড়া
  const cookies = CookieManager.parse(req.headers.cookie);
  console.log('Cookies:', cookies);
  
  // Cookie সেট করা
  const cookieHeader = CookieManager.serialize('userId', '12345', {
    maxAge: 86400, // 1 day
    path: '/',
    httpOnly: true,
    secure: false,
    sameSite: 'Lax'
  });
  
  res.setHeader('Set-Cookie', cookieHeader);
  res.end('Cookie set');
}).listen(3000);
```

---

## Session Management

### In-Memory Session Store

```javascript
import http from 'http';
import crypto from 'crypto';

class SessionStore {
  constructor() {
    this.sessions = new Map();
  }
  
  create(data) {
    const sessionId = crypto.randomBytes(32).toString('hex');
    this.sessions.set(sessionId, {
      id: sessionId,
      data,
      createdAt: Date.now()
    });
    return sessionId;
  }
  
  get(sessionId) {
    return this.sessions.get(sessionId);
  }
  
  update(sessionId, data) {
    const session = this.sessions.get(sessionId);
    if (session) {
      session.data = { ...session.data, ...data };
    }
  }
  
  destroy(sessionId) {
    this.sessions.delete(sessionId);
  }
  
  cleanup(maxAge = 3600000) {
    const now = Date.now();
    for (const [id, session] of this.sessions) {
      if (now - session.createdAt > maxAge) {
        this.sessions.delete(id);
      }
    }
  }
}

const sessions = new SessionStore();

// Cleanup প্রতি ঘণ্টায়
setInterval(() => sessions.cleanup(), 3600000);

http.createServer((req, res) => {
  // Session থেকে sessionId পাওয়া
  const cookies = CookieManager.parse(req.headers.cookie);
  const sessionId = cookies.sessionId;
  
  let session = sessions.get(sessionId);
  
  if (!session) {
    // নতুন session তৈরি করা
    const newSessionId = sessions.create({ userId: null, visits: 0 });
    
    res.setHeader('Set-Cookie', CookieManager.serialize('sessionId', newSessionId, {
      maxAge: 86400,
      httpOnly: true
    }));
    
    session = sessions.get(newSessionId);
  }
  
  // Visit count বাড়ানো
  session.data.visits++;
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    sessionId: session.id,
    visits: session.data.visits
  }));
}).listen(3000);
```

---

## CORS (Cross-Origin Resource Sharing)

### CORS Headers সেট করা

```javascript
import http from 'http';

function setCORSHeaders(res, origin = '*') {
  res.setHeader('Access-Control-Allow-Origin', origin);
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  res.setHeader('Access-Control-Allow-Credentials', 'true');
  res.setHeader('Access-Control-Max-Age', '86400');
}

http.createServer((req, res) => {
  // CORS headers সেট করা
  setCORSHeaders(res);
  
  // Preflight request হ্যান্ডল করা
  if (req.method === 'OPTIONS') {
    res.writeHead(204);
    res.end();
    return;
  }
  
  // Normal request
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ message: 'CORS enabled' }));
}).listen(3000);
```

### Dynamic CORS Origin

```javascript
const allowedOrigins = [
  'http://localhost:3000',
  'https://example.com',
  'https://app.example.com'
];

http.createServer((req, res) => {
  const origin = req.headers.origin;
  
  if (allowedOrigins.includes(origin)) {
    res.setHeader('Access-Control-Allow-Origin', origin);
    res.setHeader('Access-Control-Allow-Credentials', 'true');
  }
  
  if (req.method === 'OPTIONS') {
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
    res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
    res.writeHead(204);
    res.end();
    return;
  }
  
  res.end('OK');
}).listen(3000);
```

---

## Content Negotiation

### Accept Header Processing

```javascript
import http from 'http';

http.createServer((req, res) => {
  const accept = req.headers.accept || '';
  
  const data = {
    message: 'Hello World',
    timestamp: new Date().toISOString()
  };
  
  if (accept.includes('application/json')) {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify(data));
  } else if (accept.includes('text/html')) {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <!DOCTYPE html>
      <html>
        <body>
          <h1>${data.message}</h1>
          <p>Time: ${data.timestamp}</p>
        </body>
      </html>
    `);
  } else if (accept.includes('text/plain')) {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end(`${data.message}\nTime: ${data.timestamp}`);
  } else {
    res.writeHead(406); // Not Acceptable
    res.end('Not Acceptable');
  }
}).listen(3000);
```

---

## HTTP/2 Support

### HTTP/2 Server

```javascript
import http2 from 'http2';
import fs from 'fs';

const server = http2.createSecureServer({
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
});

server.on('stream', (stream, headers) => {
  // Request headers
  console.log('Method:', headers[':method']);
  console.log('Path:', headers[':path']);
  
  // Response
  stream.respond({
    ':status': 200,
    'content-type': 'application/json'
  });
  
  stream.end(JSON.stringify({
    message: 'HTTP/2 response',
    protocol: 'HTTP/2'
  }));
});

server.listen(3000);
```

### Server Push

```javascript
import http2 from 'http2';
import fs from 'fs';

const server = http2.createSecureServer({
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
});

server.on('stream', (stream, headers) => {
  if (headers[':path'] === '/') {
    // HTML পাঠানো
    stream.respond({
      ':status': 200,
      'content-type': 'text/html'
    });
    
    // CSS push করা
    stream.pushStream({ ':path': '/style.css' }, (err, pushStream) => {
      if (err) throw err;
      
      pushStream.respond({
        ':status': 200,
        'content-type': 'text/css'
      });
      
      pushStream.end('body { color: blue; }');
    });
    
    stream.end('<html><head><link rel="stylesheet" href="/style.css"></head><body>Hello</body></html>');
  }
});

server.listen(3000);
```

---

## Server-Sent Events (SSE)

### SSE Implementation

```javascript
import http from 'http';

http.createServer((req, res) => {
  if (req.url === '/events') {
    // SSE headers
    res.writeHead(200, {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
      'Access-Control-Allow-Origin': '*'
    });
    
    // প্রতি 2 সেকেন্ডে event পাঠানো
    const intervalId = setInterval(() => {
      const data = {
        time: new Date().toISOString(),
        random: Math.random()
      };
      
      res.write(`data: ${JSON.stringify(data)}\n\n`);
    }, 2000);
    
    // Client disconnect হলে
    req.on('close', () => {
      clearInterval(intervalId);
      res.end();
    });
  } else {
    // HTML client
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <!DOCTYPE html>
      <html>
        <body>
          <h1>Server-Sent Events</h1>
          <div id="events"></div>
          <script>
            const eventSource = new EventSource('/events');
            
            eventSource.onmessage = (event) => {
              const data = JSON.parse(event.data);
              document.getElementById('events').innerHTML += 
                '<p>' + data.time + ': ' + data.random + '</p>';
            };
          </script>
        </body>
      </html>
    `);
  }
}).listen(3000);
```

---

## Best Practices

### ✅ Request Timeout সেট করুন

```javascript
const server = http.createServer((req, res) => {
  req.setTimeout(30000, () => {
    res.writeHead(408); // Request Timeout
    res.end('Request Timeout');
  });
  
  // Handle request
});
```

### ✅ Error Handling সবসময় করুন

```javascript
server.on('error', (error) => {
  console.error('Server error:', error);
});

server.on('clientError', (error, socket) => {
  socket.end('HTTP/1.1 400 Bad Request\r\n\r\n');
});
```

### ✅ Security Headers যোগ করুন

```javascript
res.setHeader('X-Content-Type-Options', 'nosniff');
res.setHeader('X-Frame-Options', 'DENY');
res.setHeader('X-XSS-Protection', '1; mode=block');
res.setHeader('Strict-Transport-Security', 'max-age=31536000');
```

### ✅ Graceful Shutdown

```javascript
function gracefulShutdown() {
  console.log('Shutting down gracefully...');
  
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });
  
  setTimeout(() => {
    console.error('Forced shutdown');
    process.exit(1);
  }, 30000);
}

process.on('SIGTERM', gracefulShutdown);
process.on('SIGINT', gracefulShutdown);
```

---

## সারাংশ

এই lesson এ আমরা advanced HTTP server techniques শিখলাম:

- ✅ Request body parsing (JSON, form data)
- ✅ File upload handling
- ✅ Cookie এবং session management
- ✅ CORS configuration
- ✅ Content negotiation
- ✅ HTTP/2 support
- ✅ Server-Sent Events (SSE)
- ✅ Production best practices

পরবর্তী lesson এ REST APIs তৈরি করা শিখব! 🚀

---

**পরবর্তী**: [REST APIs তৈরি](./30-building-rest-apis.md)
