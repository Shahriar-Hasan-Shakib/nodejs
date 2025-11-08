# Express.js Fundamentals
> সবচেয়ে জনপ্রিয় Node.js web framework

## বিষয়সূচি
- [Express.js পরিচিতি](#expressjs-পরিচিতি)
- [Express Installation এবং Setup](#express-installation-এবং-setup)
- [প্রথম Express Application](#প্রথম-express-application)
- [Express Routing](#express-routing)
- [Route Parameters](#route-parameters)
- [Query Parameters](#query-parameters)
- [Middleware](#middleware-ধারণা)
- [Application-Level Middleware](#application-level-middleware)
- [Router-Level Middleware](#router-level-middleware)
- [Built-in Middleware](#built-in-middleware)
- [Third-Party Middleware](#third-party-middleware)
- [Error-Handling Middleware](#error-handling-middleware)
- [Express Router](#express-router)
- [Static Files](#static-files)
- [Template Engines](#template-engines)
- [Best Practices](#best-practices)

---

## Express.js পরিচিতি

Express.js হল একটি minimal এবং flexible Node.js web application framework যা web এবং mobile applications তৈরি করার জন্য শক্তিশালী features প্রদান করে।

### কেন Express.js ব্যবহার করবেন?

✅ **সহজ এবং minimalist**: কম boilerplate code  
✅ **Flexible**: আপনার প্রয়োজন অনুযায়ী customize করা যায়  
✅ **Middleware system**: Powerful plugin architecture  
✅ **Routing**: শক্তিশালী routing system  
✅ **বিশাল ecosystem**: হাজার হাজার middleware packages  
✅ **Popular**: সবচেয়ে বেশি ব্যবহৃত Node.js framework

---

## Express Installation এবং Setup

### Installation

```bash
# নতুন project তৈরি করুন
mkdir my-express-app
cd my-express-app
npm init -y

# Express install করুন
npm install express

# Development dependencies
npm install --save-dev nodemon
```

### Package.json Scripts

```json
{
  "name": "my-express-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

---

## প্রথম Express Application

### Hello World Server

```javascript
import express from 'express';

// Express app তৈরি করা
const app = express();
const PORT = 3000;

// Route define করা
app.get('/', (req, res) => {
  res.send('Hello World!');
});

// Server start করা
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### JSON Response

```javascript
import express from 'express';

const app = express();

app.get('/api/data', (req, res) => {
  res.json({
    success: true,
    message: 'Data retrieved successfully',
    data: {
      users: 100,
      posts: 500
    }
  });
});

app.listen(3000);
```

### Multiple Routes

```javascript
import express from 'express';

const app = express();

// Home route
app.get('/', (req, res) => {
  res.send('Home Page');
});

// About route
app.get('/about', (req, res) => {
  res.send('About Page');
});

// Contact route
app.get('/contact', (req, res) => {
  res.send('Contact Page');
});

// 404 route
app.use((req, res) => {
  res.status(404).send('Page Not Found');
});

app.listen(3000);
```

---

## Express Routing

### HTTP Methods

```javascript
import express from 'express';

const app = express();

// GET request
app.get('/users', (req, res) => {
  res.json({ message: 'Get all users' });
});

// POST request
app.post('/users', (req, res) => {
  res.json({ message: 'Create user' });
});

// PUT request
app.put('/users/:id', (req, res) => {
  res.json({ message: `Update user ${req.params.id}` });
});

// DELETE request
app.delete('/users/:id', (req, res) => {
  res.json({ message: `Delete user ${req.params.id}` });
});

// PATCH request
app.patch('/users/:id', (req, res) => {
  res.json({ message: `Partially update user ${req.params.id}` });
});

app.listen(3000);
```

### Route Chaining

```javascript
app.route('/users')
  .get((req, res) => {
    res.json({ message: 'Get all users' });
  })
  .post((req, res) => {
    res.json({ message: 'Create user' });
  });

app.route('/users/:id')
  .get((req, res) => {
    res.json({ message: `Get user ${req.params.id}` });
  })
  .put((req, res) => {
    res.json({ message: `Update user ${req.params.id}` });
  })
  .delete((req, res) => {
    res.json({ message: `Delete user ${req.params.id}` });
  });
```

---

## Route Parameters

### URL Parameters

```javascript
// একটি parameter
app.get('/users/:id', (req, res) => {
  const userId = req.params.id;
  res.json({ userId });
});

// একাধিক parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.json({ userId, postId });
});

// Optional parameter
app.get('/users/:id?', (req, res) => {
  if (req.params.id) {
    res.json({ userId: req.params.id });
  } else {
    res.json({ message: 'All users' });
  }
});
```

### Parameter Validation

```javascript
// Numeric parameter
app.get('/users/:id(\\d+)', (req, res) => {
  res.json({ userId: req.params.id });
});

// Parameter with pattern
app.get('/files/:filename([\\w-]+\\.txt)', (req, res) => {
  res.json({ filename: req.params.filename });
});
```

### param() Middleware

```javascript
// Parameter middleware
app.param('userId', (req, res, next, id) => {
  console.log(`User ID: ${id}`);
  
  // Validation
  if (!/^\d+$/.test(id)) {
    return res.status(400).json({ error: 'Invalid user ID' });
  }
  
  // Database query simulation
  req.user = { id, name: 'John Doe' };
  next();
});

app.get('/users/:userId', (req, res) => {
  res.json({ user: req.user });
});

app.get('/users/:userId/posts', (req, res) => {
  res.json({
    user: req.user,
    posts: []
  });
});
```

---

## Query Parameters

### Accessing Query Strings

```javascript
// URL: /search?q=nodejs&limit=10&sort=desc
app.get('/search', (req, res) => {
  const { q, limit, sort } = req.query;
  
  res.json({
    query: q,
    limit: limit || 10,
    sort: sort || 'asc'
  });
});

// Query parameter validation
app.get('/users', (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 10;
  
  if (limit > 100) {
    return res.status(400).json({ error: 'Limit cannot exceed 100' });
  }
  
  res.json({
    page,
    limit,
    users: [] // Paginated users
  });
});
```

---

## Middleware ধারণা

Middleware functions হল এমন functions যারা request-response cycle এর মধ্যে access পায় এবং:
- Request object (req) modify করতে পারে
- Response object (res) modify করতে পারে
- পরবর্তী middleware call করতে পারে (next())
- Request-response cycle শেষ করতে পারে

### Middleware Structure

```javascript
function myMiddleware(req, res, next) {
  console.log('Middleware executed');
  
  // Request object modify করা
  req.customProperty = 'custom value';
  
  // পরবর্তী middleware বা route handler call করা
  next();
  
  // অথবা response পাঠানো এবং cycle শেষ করা
  // res.send('Response from middleware');
}

app.use(myMiddleware);
```

---

## Application-Level Middleware

### Global Middleware

```javascript
import express from 'express';

const app = express();

// সব requests এ চলবে
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});

// JSON body parser
app.use(express.json());

// URL-encoded body parser
app.use(express.urlencoded({ extended: true }));

// Custom middleware
app.use((req, res, next) => {
  req.timestamp = new Date().toISOString();
  next();
});

app.get('/', (req, res) => {
  res.json({
    message: 'Hello',
    timestamp: req.timestamp
  });
});

app.listen(3000);
```

### Path-Specific Middleware

```javascript
// নির্দিষ্ট path এ middleware
app.use('/api', (req, res, next) => {
  console.log('API request');
  next();
});

// একাধিক middleware
app.use('/admin', 
  authMiddleware,
  adminCheckMiddleware,
  (req, res, next) => {
    console.log('Admin area');
    next();
  }
);
```

---

## Router-Level Middleware

### Express Router

```javascript
import express from 'express';

const router = express.Router();

// Router-level middleware
router.use((req, res, next) => {
  console.log('Router middleware');
  next();
});

// Routes
router.get('/users', (req, res) => {
  res.json({ users: [] });
});

router.post('/users', (req, res) => {
  res.json({ message: 'User created' });
});

// Mount router
app.use('/api', router);
```

### Multiple Routers

```javascript
// users.js
import express from 'express';

const usersRouter = express.Router();

usersRouter.get('/', (req, res) => {
  res.json({ users: [] });
});

usersRouter.get('/:id', (req, res) => {
  res.json({ user: { id: req.params.id } });
});

export default usersRouter;

// posts.js
import express from 'express';

const postsRouter = express.Router();

postsRouter.get('/', (req, res) => {
  res.json({ posts: [] });
});

export default postsRouter;

// server.js
import usersRouter from './routes/users.js';
import postsRouter from './routes/posts.js';

app.use('/api/users', usersRouter);
app.use('/api/posts', postsRouter);
```

---

## Built-in Middleware

### express.json()

```javascript
// JSON body parser
app.use(express.json());

app.post('/api/data', (req, res) => {
  console.log(req.body); // Parsed JSON
  res.json({ received: req.body });
});
```

### express.urlencoded()

```javascript
// URL-encoded form data parser
app.use(express.urlencoded({ extended: true }));

app.post('/submit', (req, res) => {
  console.log(req.body); // Parsed form data
  res.json({ received: req.body });
});
```

### express.static()

```javascript
// Static files serve করা
app.use(express.static('public'));

// Custom path
app.use('/assets', express.static('public'));

// Options সহ
app.use(express.static('public', {
  maxAge: '1d',
  etag: true
}));
```

---

## Third-Party Middleware

### cors

```javascript
import cors from 'cors';

// সব origins allow করা
app.use(cors());

// Custom configuration
app.use(cors({
  origin: 'http://localhost:3000',
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE']
}));
```

### morgan (Logging)

```javascript
import morgan from 'morgan';

// Development logging
app.use(morgan('dev'));

// Combined logging
app.use(morgan('combined'));

// Custom format
app.use(morgan(':method :url :status :response-time ms'));
```

### helmet (Security)

```javascript
import helmet from 'helmet';

// Basic security headers
app.use(helmet());

// Custom configuration
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"]
    }
  }
}));
```

### compression

```javascript
import compression from 'compression';

// Response compression
app.use(compression());

// Custom options
app.use(compression({
  threshold: 1024 // শুধু > 1KB responses compress করবে
}));
```

---

## Error-Handling Middleware

### Basic Error Handler

```javascript
// Error-handling middleware (সবসময় 4 parameters)
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  res.status(err.status || 500).json({
    success: false,
    error: err.message || 'Internal Server Error'
  });
});
```

### Custom Error Class

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
    
    Error.captureStackTrace(this, this.constructor);
  }
}

// Usage in routes
app.get('/users/:id', (req, res, next) => {
  const user = findUser(req.params.id);
  
  if (!user) {
    return next(new AppError('User not found', 404));
  }
  
  res.json({ user });
});

// Error handler
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  
  res.status(statusCode).json({
    success: false,
    error: err.message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  });
});
```

### Async Error Handling

```javascript
// Async wrapper
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

// Usage
app.get('/users', asyncHandler(async (req, res) => {
  const users = await User.find();
  res.json({ users });
}));
```

---

## Express Router

### Modular Routes

**routes/users.js**

```javascript
import express from 'express';

const router = express.Router();

router.get('/', (req, res) => {
  res.json({ message: 'Get all users' });
});

router.get('/:id', (req, res) => {
  res.json({ message: `Get user ${req.params.id}` });
});

router.post('/', (req, res) => {
  res.json({ message: 'Create user' });
});

router.put('/:id', (req, res) => {
  res.json({ message: `Update user ${req.params.id}` });
});

router.delete('/:id', (req, res) => {
  res.json({ message: `Delete user ${req.params.id}` });
});

export default router;
```

**server.js**

```javascript
import express from 'express';
import usersRouter from './routes/users.js';

const app = express();

app.use('/api/users', usersRouter);

app.listen(3000);
```

---

## Static Files

### Serving Static Files

```javascript
// public folder থেকে static files
app.use(express.static('public'));

/*
public/
  ├── css/
  │   └── style.css
  ├── js/
  │   └── script.js
  └── images/
      └── logo.png

Access:
http://localhost:3000/css/style.css
http://localhost:3000/js/script.js
http://localhost:3000/images/logo.png
*/

// Custom mount path
app.use('/static', express.static('public'));

// একাধিক static directories
app.use(express.static('public'));
app.use(express.static('files'));
```

---

## Template Engines

### EJS Setup

```bash
npm install ejs
```

```javascript
import express from 'express';

const app = express();

// EJS template engine set করা
app.set('view engine', 'ejs');
app.set('views', './views');

app.get('/', (req, res) => {
  res.render('index', {
    title: 'Home Page',
    message: 'Welcome to Express'
  });
});

app.listen(3000);
```

**views/index.ejs**

```html
<!DOCTYPE html>
<html>
<head>
  <title><%= title %></title>
</head>
<body>
  <h1><%= message %></h1>
  <p>Current time: <%= new Date().toLocaleString() %></p>
</body>
</html>
```

### Pug Setup

```bash
npm install pug
```

```javascript
app.set('view engine', 'pug');

app.get('/', (req, res) => {
  res.render('index', {
    title: 'Home',
    message: 'Hello Pug'
  });
});
```

**views/index.pug**

```pug
doctype html
html
  head
    title= title
  body
    h1= message
    p Current time: #{new Date().toLocaleString()}
```

---

## Best Practices

### ✅ Environment Variables

```javascript
import 'dotenv/config';

const PORT = process.env.PORT || 3000;
const NODE_ENV = process.env.NODE_ENV || 'development';

app.listen(PORT, () => {
  console.log(`Server running in ${NODE_ENV} mode on port ${PORT}`);
});
```

### ✅ Request Logging

```javascript
import morgan from 'morgan';

if (process.env.NODE_ENV === 'development') {
  app.use(morgan('dev'));
} else {
  app.use(morgan('combined'));
}
```

### ✅ Error Handling

```javascript
// 404 handler (সব routes এর পরে)
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' });
});

// Error handler (সবার শেষে)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({
    error: err.message || 'Internal Server Error'
  });
});
```

### ✅ Security

```javascript
import helmet from 'helmet';
import cors from 'cors';

app.use(helmet());
app.use(cors());
app.use(express.json({ limit: '10mb' }));
```

---

## সারাংশ

Express.js দিয়ে web applications তৈরি করা অত্যন্ত সহজ। এই lesson এ আমরা শিখলাম:

- ✅ Express.js installation এবং setup
- ✅ Routing এবং HTTP methods
- ✅ Route parameters এবং query strings
- ✅ Middleware system
- ✅ Error handling
- ✅ Static files এবং template engines
- ✅ Best practices

পরবর্তী lesson এ database integration শিখব! 🚀

---

**পরবর্তী**: [Database Integration](./32-database-integration.md)
