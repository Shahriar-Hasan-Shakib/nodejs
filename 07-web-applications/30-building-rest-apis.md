# REST APIs তৈরি
> RESTful API design এবং implementation

## বিষয়সূচি
- [REST API Principles](#rest-api-principles)
- [API Routing](#api-routing)
- [HTTP Methods এবং CRUD](#http-methods-এবং-crud)
- [Request Validation](#request-validation)
- [Response Formatting](#response-formatting)
- [Error Handling](#error-handling)
- [Status Codes](#status-codes)
- [API Versioning](#api-versioning)
- [Rate Limiting](#rate-limiting)
- [API Documentation](#api-documentation)
- [Best Practices](#best-practices)

---

## REST API Principles

### REST কী?

**REST** (Representational State Transfer) হল একটি architectural style web services তৈরির জন্য।

### REST এর মূল নীতি

✅ **Stateless**: প্রতিটি request স্বতন্ত্র  
✅ **Client-Server**: Separation of concerns  
✅ **Cacheable**: Responses cache করা যায়  
✅ **Uniform Interface**: Consistent API design  
✅ **Layered System**: Multiple layers support  
✅ **Resource-Based**: URLs resources represent করে

### Resource Naming Conventions

```javascript
// ✅ সঠিক - Plural nouns, lowercase
GET    /api/users
GET    /api/users/123
POST   /api/users
PUT    /api/users/123
DELETE /api/users/123

GET    /api/users/123/posts
POST   /api/users/123/posts

// ❌ ভুল - Verbs, inconsistent naming
GET    /api/getUsers
POST   /api/createUser
GET    /api/user/123
```

---

## API Routing

### Simple Router Implementation

```javascript
import http from 'http';
import url from 'url';

class Router {
  constructor() {
    this.routes = {
      GET: new Map(),
      POST: new Map(),
      PUT: new Map(),
      DELETE: new Map(),
      PATCH: new Map()
    };
  }
  
  get(path, handler) {
    this.routes.GET.set(path, handler);
  }
  
  post(path, handler) {
    this.routes.POST.set(path, handler);
  }
  
  put(path, handler) {
    this.routes.PUT.set(path, handler);
  }
  
  delete(path, handler) {
    this.routes.DELETE.set(path, handler);
  }
  
  async handle(req, res) {
    const { pathname } = url.parse(req.url, true);
    const routes = this.routes[req.method];
    
    if (!routes) {
      res.writeHead(405);
      res.end('Method Not Allowed');
      return;
    }
    
    // Exact match
    const handler = routes.get(pathname);
    if (handler) {
      try {
        await handler(req, res);
      } catch (error) {
        res.writeHead(500);
        res.end(JSON.stringify({ error: error.message }));
      }
      return;
    }
    
    // Pattern matching
    for (const [pattern, patternHandler] of routes) {
      const params = this.matchPattern(pathname, pattern);
      if (params) {
        req.params = params;
        try {
          await patternHandler(req, res);
        } catch (error) {
          res.writeHead(500);
          res.end(JSON.stringify({ error: error.message }));
        }
        return;
      }
    }
    
    res.writeHead(404);
    res.end('Not Found');
  }
  
  matchPattern(pathname, pattern) {
    const patternParts = pattern.split('/').filter(Boolean);
    const pathParts = pathname.split('/').filter(Boolean);
    
    if (patternParts.length !== pathParts.length) {
      return null;
    }
    
    const params = {};
    
    for (let i = 0; i < patternParts.length; i++) {
      if (patternParts[i].startsWith(':')) {
        const paramName = patternParts[i].slice(1);
        params[paramName] = pathParts[i];
      } else if (patternParts[i] !== pathParts[i]) {
        return null;
      }
    }
    
    return params;
  }
}

// ব্যবহার
const router = new Router();

router.get('/api/users', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ users: [] }));
});

router.get('/api/users/:id', (req, res) => {
  const { id } = req.params;
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ id, user: {} }));
});

const server = http.createServer((req, res) => {
  router.handle(req, res);
});

server.listen(3000);
```

---

## HTTP Methods এবং CRUD

### Complete CRUD API

```javascript
import http from 'http';

// In-memory data store
const users = new Map([
  [1, { id: 1, name: 'জন ডো', email: 'john@example.com' }],
  [2, { id: 2, name: 'জেন স্মিথ', email: 'jane@example.com' }]
]);

let nextId = 3;

const router = new Router();

// GET - সব users পাওয়া
router.get('/api/users', (req, res) => {
  const userList = Array.from(users.values());
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    data: userList,
    count: userList.length
  }));
});

// GET - একটি user পাওয়া
router.get('/api/users/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const user = users.get(id);
  
  if (!user) {
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'User not found'
    }));
    return;
  }
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    data: user
  }));
});

// POST - নতুন user তৈরি করা
router.post('/api/users', async (req, res) => {
  const body = await parseJSON(req);
  
  // Validation
  if (!body.name || !body.email) {
    res.writeHead(400, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'Name and email are required'
    }));
    return;
  }
  
  const user = {
    id: nextId++,
    name: body.name,
    email: body.email
  };
  
  users.set(user.id, user);
  
  res.writeHead(201, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    data: user
  }));
});

// PUT - user update করা (সম্পূর্ণ replace)
router.put('/api/users/:id', async (req, res) => {
  const id = parseInt(req.params.id);
  
  if (!users.has(id)) {
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'User not found'
    }));
    return;
  }
  
  const body = await parseJSON(req);
  
  const user = {
    id,
    name: body.name,
    email: body.email
  };
  
  users.set(id, user);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    data: user
  }));
});

// PATCH - user update করা (partial update)
router.patch('/api/users/:id', async (req, res) => {
  const id = parseInt(req.params.id);
  const existing = users.get(id);
  
  if (!existing) {
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'User not found'
    }));
    return;
  }
  
  const body = await parseJSON(req);
  
  const updated = {
    ...existing,
    ...body,
    id // ID change করা যাবে না
  };
  
  users.set(id, updated);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    data: updated
  }));
});

// DELETE - user মুছে ফেলা
router.delete('/api/users/:id', (req, res) => {
  const id = parseInt(req.params.id);
  
  if (!users.has(id)) {
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'User not found'
    }));
    return;
  }
  
  users.delete(id);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    success: true,
    message: 'User deleted'
  }));
});

const server = http.createServer((req, res) => {
  router.handle(req, res);
});

server.listen(3000);
```

---

## Request Validation

### Validation Helper

```javascript
class Validator {
  static required(value, fieldName) {
    if (!value) {
      throw new Error(`${fieldName} is required`);
    }
  }
  
  static email(value) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(value)) {
      throw new Error('Invalid email format');
    }
  }
  
  static minLength(value, min, fieldName) {
    if (value.length < min) {
      throw new Error(`${fieldName} must be at least ${min} characters`);
    }
  }
  
  static maxLength(value, max, fieldName) {
    if (value.length > max) {
      throw new Error(`${fieldName} must be at most ${max} characters`);
    }
  }
  
  static number(value, fieldName) {
    if (typeof value !== 'number' || isNaN(value)) {
      throw new Error(`${fieldName} must be a number`);
    }
  }
  
  static inRange(value, min, max, fieldName) {
    if (value < min || value > max) {
      throw new Error(`${fieldName} must be between ${min} and ${max}`);
    }
  }
}

// ব্যবহার
router.post('/api/users', async (req, res) => {
  try {
    const body = await parseJSON(req);
    
    // Validation
    Validator.required(body.name, 'Name');
    Validator.minLength(body.name, 3, 'Name');
    Validator.maxLength(body.name, 50, 'Name');
    
    Validator.required(body.email, 'Email');
    Validator.email(body.email);
    
    if (body.age !== undefined) {
      Validator.number(body.age, 'Age');
      Validator.inRange(body.age, 0, 150, 'Age');
    }
    
    // Create user
    const user = {
      id: nextId++,
      name: body.name,
      email: body.email,
      age: body.age
    };
    
    users.set(user.id, user);
    
    res.writeHead(201, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: true,
      data: user
    }));
  } catch (error) {
    res.writeHead(400, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: error.message
    }));
  }
});
```

---

## Response Formatting

### Consistent Response Structure

```javascript
class APIResponse {
  static success(data, message = null, statusCode = 200) {
    return {
      success: true,
      data,
      message,
      statusCode,
      timestamp: new Date().toISOString()
    };
  }
  
  static error(error, statusCode = 500) {
    return {
      success: false,
      error: error.message || error,
      statusCode,
      timestamp: new Date().toISOString()
    };
  }
  
  static paginated(data, page, limit, total) {
    return {
      success: true,
      data,
      pagination: {
        page,
        limit,
        total,
        totalPages: Math.ceil(total / limit)
      },
      timestamp: new Date().toISOString()
    };
  }
}

// ব্যবহার
router.get('/api/users', (req, res) => {
  const userList = Array.from(users.values());
  
  const response = APIResponse.success(userList, 'Users retrieved successfully');
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(response));
});

router.get('/api/users/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const user = users.get(id);
  
  if (!user) {
    const response = APIResponse.error('User not found', 404);
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify(response));
    return;
  }
  
  const response = APIResponse.success(user);
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(response));
});
```

### Pagination

```javascript
router.get('/api/users', (req, res) => {
  const { query } = url.parse(req.url, true);
  
  const page = parseInt(query.page) || 1;
  const limit = parseInt(query.limit) || 10;
  const skip = (page - 1) * limit;
  
  const userList = Array.from(users.values());
  const total = userList.length;
  const paginated = userList.slice(skip, skip + limit);
  
  const response = APIResponse.paginated(paginated, page, limit, total);
  
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(response));
});
```

---

## Error Handling

### Centralized Error Handler

```javascript
class APIError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.name = 'APIError';
  }
}

function errorHandler(error, req, res) {
  console.error('API Error:', error);
  
  const statusCode = error.statusCode || 500;
  const message = error.message || 'Internal Server Error';
  
  const response = APIResponse.error(message, statusCode);
  
  res.writeHead(statusCode, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(response));
}

// Router এ error handling
class Router {
  async handle(req, res) {
    try {
      // Route handling logic
      const handler = this.findHandler(req);
      
      if (!handler) {
        throw new APIError('Not Found', 404);
      }
      
      await handler(req, res);
    } catch (error) {
      errorHandler(error, req, res);
    }
  }
}

// Route handlers এ custom errors
router.get('/api/users/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const user = users.get(id);
  
  if (!user) {
    throw new APIError('User not found', 404);
  }
  
  const response = APIResponse.success(user);
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(response));
});
```

---

## Status Codes

### HTTP Status Codes Guide

```javascript
const StatusCodes = {
  // Success
  OK: 200,
  CREATED: 201,
  ACCEPTED: 202,
  NO_CONTENT: 204,
  
  // Redirection
  MOVED_PERMANENTLY: 301,
  FOUND: 302,
  NOT_MODIFIED: 304,
  
  // Client Errors
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  METHOD_NOT_ALLOWED: 405,
  CONFLICT: 409,
  UNPROCESSABLE_ENTITY: 422,
  TOO_MANY_REQUESTS: 429,
  
  // Server Errors
  INTERNAL_SERVER_ERROR: 500,
  NOT_IMPLEMENTED: 501,
  BAD_GATEWAY: 502,
  SERVICE_UNAVAILABLE: 503
};

// ব্যবহার
router.post('/api/users', async (req, res) => {
  const user = createUser(await parseJSON(req));
  
  res.writeHead(StatusCodes.CREATED, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(APIResponse.success(user)));
});

router.delete('/api/users/:id', (req, res) => {
  deleteUser(req.params.id);
  
  res.writeHead(StatusCodes.NO_CONTENT);
  res.end();
});
```

---

## API Versioning

### URL Versioning

```javascript
const routerV1 = new Router();
const routerV2 = new Router();

// v1 API
routerV1.get('/api/v1/users', (req, res) => {
  // Old response format
  res.end(JSON.stringify({
    users: Array.from(users.values())
  }));
});

// v2 API
routerV2.get('/api/v2/users', (req, res) => {
  // New response format
  res.end(JSON.stringify({
    success: true,
    data: Array.from(users.values()),
    version: 'v2'
  }));
});

const server = http.createServer((req, res) => {
  if (req.url.startsWith('/api/v1')) {
    routerV1.handle(req, res);
  } else if (req.url.startsWith('/api/v2')) {
    routerV2.handle(req, res);
  } else {
    res.writeHead(404);
    res.end('Not Found');
  }
});
```

### Header Versioning

```javascript
const server = http.createServer((req, res) => {
  const version = req.headers['api-version'] || 'v1';
  
  if (version === 'v1') {
    routerV1.handle(req, res);
  } else if (version === 'v2') {
    routerV2.handle(req, res);
  } else {
    res.writeHead(400);
    res.end('Unsupported API version');
  }
});
```

---

## Rate Limiting

### Simple Rate Limiter

```javascript
class RateLimiter {
  constructor(maxRequests = 100, windowMs = 60000) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
    this.clients = new Map();
  }
  
  check(clientId) {
    const now = Date.now();
    const clientData = this.clients.get(clientId) || { count: 0, resetTime: now + this.windowMs };
    
    // Reset যদি window expire হয়
    if (now > clientData.resetTime) {
      clientData.count = 0;
      clientData.resetTime = now + this.windowMs;
    }
    
    clientData.count++;
    this.clients.set(clientId, clientData);
    
    return {
      allowed: clientData.count <= this.maxRequests,
      remaining: Math.max(0, this.maxRequests - clientData.count),
      resetTime: clientData.resetTime
    };
  }
  
  cleanup() {
    const now = Date.now();
    for (const [clientId, data] of this.clients) {
      if (now > data.resetTime) {
        this.clients.delete(clientId);
      }
    }
  }
}

const rateLimiter = new RateLimiter(100, 60000); // 100 requests per minute

// Cleanup প্রতি মিনিটে
setInterval(() => rateLimiter.cleanup(), 60000);

const server = http.createServer((req, res) => {
  const clientId = req.headers['x-forwarded-for'] || req.socket.remoteAddress;
  const rateLimit = rateLimiter.check(clientId);
  
  // Rate limit headers সেট করা
  res.setHeader('X-RateLimit-Limit', '100');
  res.setHeader('X-RateLimit-Remaining', rateLimit.remaining.toString());
  res.setHeader('X-RateLimit-Reset', new Date(rateLimit.resetTime).toISOString());
  
  if (!rateLimit.allowed) {
    res.writeHead(429, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({
      success: false,
      error: 'Too many requests',
      retryAfter: new Date(rateLimit.resetTime).toISOString()
    }));
    return;
  }
  
  // Normal request processing
  router.handle(req, res);
});
```

---

## API Documentation

### OpenAPI/Swagger-style Documentation

```javascript
const apiDocs = {
  openapi: '3.0.0',
  info: {
    title: 'User API',
    version: '1.0.0',
    description: 'Simple User Management API'
  },
  servers: [
    { url: 'http://localhost:3000', description: 'Development server' }
  ],
  paths: {
    '/api/users': {
      get: {
        summary: 'Get all users',
        responses: {
          '200': {
            description: 'List of users',
            content: {
              'application/json': {
                example: {
                  success: true,
                  data: [
                    { id: 1, name: 'John Doe', email: 'john@example.com' }
                  ]
                }
              }
            }
          }
        }
      },
      post: {
        summary: 'Create a new user',
        requestBody: {
          content: {
            'application/json': {
              schema: {
                type: 'object',
                required: ['name', 'email'],
                properties: {
                  name: { type: 'string' },
                  email: { type: 'string', format: 'email' }
                }
              }
            }
          }
        },
        responses: {
          '201': {
            description: 'User created'
          }
        }
      }
    }
  }
};

router.get('/api-docs', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(apiDocs, null, 2));
});
```

---

## Best Practices

### ✅ RESTful URL Design

```javascript
// ✅ সঠিক
GET    /api/users
GET    /api/users/123
POST   /api/users
PUT    /api/users/123
DELETE /api/users/123

GET    /api/users/123/posts
POST   /api/users/123/posts

// ❌ ভুল
GET    /api/getAllUsers
POST   /api/user/create
GET    /api/user?id=123
```

### ✅ সঠিক HTTP Methods ব্যবহার করুন

```javascript
GET    - Read (safe, idempotent)
POST   - Create (not idempotent)
PUT    - Update/Replace (idempotent)
PATCH  - Partial Update (not idempotent)
DELETE - Delete (idempotent)
```

### ✅ Consistent Response Structure

```javascript
// সব responses একই structure follow করবে
{
  "success": true/false,
  "data": {...},
  "error": "...",
  "timestamp": "2025-11-08T..."
}
```

### ✅ Proper Status Codes ব্যবহার করুন

```javascript
200 - OK (GET, PUT, PATCH successful)
201 - Created (POST successful)
204 - No Content (DELETE successful)
400 - Bad Request (validation error)
404 - Not Found
500 - Internal Server Error
```

---

## সারাংশ

এই lesson এ আমরা REST API তৈরির সব গুরুত্বপূর্ণ aspects শিখলাম:

- ✅ REST principles এবং best practices
- ✅ Routing এবং CRUD operations
- ✅ Request validation
- ✅ Response formatting
- ✅ Error handling
- ✅ API versioning
- ✅ Rate limiting
- ✅ API documentation

পরবর্তী lesson এ Express.js framework শিখব! 🚀

---

**পরবর্তী**: [Express.js Fundamentals](./31-express-fundamentals.md)
