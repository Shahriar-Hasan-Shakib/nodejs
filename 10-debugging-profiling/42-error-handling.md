# Error Handling
> Production-ready error handling

## সূচিপত্র
- [Error Types](#error-types)
- [Try-Catch](#try-catch)
- [Promise Error Handling](#promise-error-handling)
- [Global Error Handlers](#global-error-handlers)
- [Custom Errors](#custom-errors)

---

## Error Types

```javascript
// Operational errors (expected)
- Network failures
- Database connection errors
- Invalid user input
- File not found

// Programmer errors (bugs)
- Undefined variable
- Null reference
- Wrong function arguments
```

---

## Try-Catch

```javascript
// Synchronous
try {
  const data = JSON.parse(input);
} catch (error) {
  console.error('Parse error:', error.message);
}

// Async/Await
async function fetchData() {
  try {
    const response = await fetch(url);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Fetch error:', error);
    throw error;
  }
}
```

---

## Promise Error Handling

```javascript
// .catch()
fetch(url)
  .then(res => res.json())
  .catch(error => console.error(error));

// Finally
fetch(url)
  .then(res => res.json())
  .catch(error => console.error(error))
  .finally(() => console.log('Complete'));
```

---

## Global Error Handlers

```javascript
// Uncaught exceptions
process.on('uncaughtException', (error) => {
  console.error('Uncaught Exception:', error);
  process.exit(1);
});

// Unhandled promise rejections
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  process.exit(1);
});

// Graceful shutdown
process.on('SIGTERM', () => {
  console.log('SIGTERM received');
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });
});
```

---

## Custom Errors

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 400);
  }
}

class NotFoundError extends AppError {
  constructor(message) {
    super(message, 404);
  }
}

// Usage
throw new ValidationError('Invalid email');
throw new NotFoundError('User not found');
```

---

## Express Error Middleware

```javascript
// Error handling middleware
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  const message = err.message || 'Internal Server Error';
  
  res.status(statusCode).json({
    success: false,
    message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  });
});

// Async handler wrapper
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) throw new NotFoundError('User not found');
  res.json(user);
}));
```

---

**পরবর্তী**: [Performance Profiling](./43-performance-profiling.md)
