# API Gateway
> Centralized entry point for microservices

## সূচিপত্র
- [API Gateway কি](#api-gateway-কি)
- [Implementation](#implementation)
- [Authentication](#authentication)
- [Rate Limiting](#rate-limiting)
- [Load Balancing](#load-balancing)

---

## API Gateway কি

API Gateway হল microservices-এর সামনে একটি single entry point যা সব client requests handle করে।

**দায়িত্ব:**
- Request routing
- Authentication/Authorization
- Rate limiting
- Caching
- Load balancing
- Monitoring
- Response transformation

---

## Implementation

### Express Gateway

```bash
npm install express http-proxy-middleware
```

```javascript
import express from 'express';
import { createProxyMiddleware } from 'http-proxy-middleware';
import jwt from 'jsonwebtoken';

const app = express();

// Middleware
app.use(express.json());

// Authentication middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Service routes
app.use('/api/users', 
  authenticate,
  createProxyMiddleware({
    target: process.env.USER_SERVICE_URL,
    changeOrigin: true,
    pathRewrite: { '^/api/users': '' }
  })
);

app.use('/api/orders',
  authenticate,
  createProxyMiddleware({
    target: process.env.ORDER_SERVICE_URL,
    changeOrigin: true,
    pathRewrite: { '^/api/orders': '' }
  })
);

app.use('/api/products',
  createProxyMiddleware({
    target: process.env.PRODUCT_SERVICE_URL,
    changeOrigin: true,
    pathRewrite: { '^/api/products': '' }
  })
);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

app.listen(3000, () => {
  console.log('API Gateway running on port 3000');
});
```

---

## Authentication

```javascript
// JWT Authentication
const authMiddleware = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ error: 'Unauthorized' });
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Optionally fetch user details
    const user = await redis.get(`user:${decoded.userId}`);
    req.user = user ? JSON.parse(user) : decoded;
    
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Apply to routes
app.use('/api/protected/*', authMiddleware);
```

---

## Rate Limiting

```bash
npm install express-rate-limit
```

```javascript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import Redis from 'ioredis';

const redis = new Redis();

// Global rate limit
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: 'Too many requests',
  store: new RedisStore({
    client: redis,
    prefix: 'rl:global:'
  })
});

// Per-user rate limit
const userLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 1000,
  keyGenerator: (req) => req.user?.id || req.ip,
  store: new RedisStore({
    client: redis,
    prefix: 'rl:user:'
  })
});

app.use('/api', globalLimiter);
app.use('/api/users', userLimiter);
```

---

## Load Balancing

```javascript
// Round-robin load balancer
class LoadBalancer {
  constructor(services) {
    this.services = services;
    this.currentIndex = 0;
  }
  
  getNextService() {
    const service = this.services[this.currentIndex];
    this.currentIndex = (this.currentIndex + 1) % this.services.length;
    return service;
  }
}

const orderServices = new LoadBalancer([
  'http://order-service-1:3002',
  'http://order-service-2:3002',
  'http://order-service-3:3002'
]);

app.use('/api/orders', (req, res, next) => {
  const target = orderServices.getNextService();
  
  createProxyMiddleware({
    target,
    changeOrigin: true
  })(req, res, next);
});
```

---

## Circuit Breaker

```bash
npm install opossum
```

```javascript
import CircuitBreaker from 'opossum';
import axios from 'axios';

// Service call function
async function callUserService(userId) {
  const response = await axios.get(`${USER_SERVICE_URL}/users/${userId}`);
  return response.data;
}

// Circuit breaker options
const options = {
  timeout: 3000,
  errorThresholdPercentage: 50,
  resetTimeout: 30000
};

const breaker = new CircuitBreaker(callUserService, options);

// Events
breaker.on('open', () => console.log('Circuit opened'));
breaker.on('halfOpen', () => console.log('Circuit half-open'));
breaker.on('close', () => console.log('Circuit closed'));

// Usage
app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await breaker.fire(req.params.id);
    res.json(user);
  } catch (error) {
    res.status(503).json({ error: 'Service unavailable' });
  }
});
```

---

**পরবর্তী**: [Event-Driven Architecture](./53-event-driven-architecture.md)
