# Caching Strategies
> Performance optimization with caching

## সূচিপত্র
- [Caching কি](#caching-কি)
- [Redis Caching](#redis-caching)
- [Cache Patterns](#cache-patterns)
- [Cache Invalidation](#cache-invalidation)
- [CDN Caching](#cdn-caching)

---

## Caching কি

Caching হল frequently accessed data-কে fast storage-এ রাখা যাতে response time কমে।

**সুবিধা:**
- Faster response times
- Reduced database load
- Lower costs
- Better scalability

**Cache Levels:**
- Client-side (Browser)
- CDN
- Application (In-memory)
- Database query cache

---

## Redis Caching

```bash
npm install redis
```

```javascript
import { createClient } from 'redis';

const redis = createClient({
  host: 'localhost',
  port: 6379
});

await redis.connect();

// Set cache
await redis.set('user:123', JSON.stringify(user), {
  EX: 3600 // expire in 1 hour
});

// Get cache
const cached = await redis.get('user:123');
if (cached) {
  return JSON.parse(cached);
}

// Delete cache
await redis.del('user:123');
```

---

## Cache Patterns

### 1. Cache-Aside (Lazy Loading)

```javascript
async function getUser(userId) {
  // Check cache first
  const cached = await redis.get(`user:${userId}`);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // If not in cache, fetch from DB
  const user = await User.findById(userId);
  
  // Store in cache
  await redis.set(
    `user:${userId}`,
    JSON.stringify(user),
    { EX: 3600 }
  );
  
  return user;
}
```

### 2. Write-Through

```javascript
async function updateUser(userId, data) {
  // Update database
  const user = await User.findByIdAndUpdate(userId, data, { new: true });
  
  // Update cache
  await redis.set(
    `user:${userId}`,
    JSON.stringify(user),
    { EX: 3600 }
  );
  
  return user;
}
```

### 3. Write-Behind

```javascript
// Write to cache immediately
async function updateUser(userId, data) {
  const user = { ...data, id: userId };
  
  // Write to cache
  await redis.set(`user:${userId}`, JSON.stringify(user));
  
  // Queue for DB write
  await queue.add('update-user', { userId, data });
  
  return user;
}

// Background worker writes to DB
async function processQueue() {
  const job = await queue.process('update-user');
  await User.findByIdAndUpdate(job.userId, job.data);
}
```

### 4. Refresh-Ahead

```javascript
async function getUser(userId) {
  const cached = await redis.get(`user:${userId}`);
  
  if (cached) {
    const data = JSON.parse(cached);
    
    // Check TTL
    const ttl = await redis.ttl(`user:${userId}`);
    
    // Refresh if expiring soon
    if (ttl < 600) { // less than 10 minutes
      // Async refresh
      refreshUser(userId).catch(console.error);
    }
    
    return data;
  }
  
  return await refreshUser(userId);
}

async function refreshUser(userId) {
  const user = await User.findById(userId);
  await redis.set(`user:${userId}`, JSON.stringify(user), { EX: 3600 });
  return user;
}
```

---

## Cache Invalidation

### 1. Time-based (TTL)

```javascript
// Expire after 1 hour
await redis.set('key', 'value', { EX: 3600 });
```

### 2. Event-based

```javascript
// After update
async function updateUser(userId, data) {
  const user = await User.findByIdAndUpdate(userId, data);
  
  // Invalidate cache
  await redis.del(`user:${userId}`);
  await redis.del(`users:list`);
  
  return user;
}
```

### 3. Pattern-based

```javascript
// Delete all user caches
const keys = await redis.keys('user:*');
if (keys.length > 0) {
  await redis.del(keys);
}
```

### 4. Cache Tags

```javascript
// Add tags
await redis.set('user:123', JSON.stringify(user));
await redis.sAdd('tag:users', 'user:123');
await redis.sAdd('tag:premium', 'user:123');

// Invalidate by tag
const keys = await redis.sMembers('tag:premium');
await redis.del(keys);
await redis.del('tag:premium');
```

---

## CDN Caching

### HTTP Cache Headers

```javascript
app.get('/api/products', (req, res) => {
  // Public cache, 1 hour
  res.set('Cache-Control', 'public, max-age=3600');
  res.json(products);
});

app.get('/api/profile', authenticate, (req, res) => {
  // Private cache, 5 minutes
  res.set('Cache-Control', 'private, max-age=300');
  res.json(user);
});

app.get('/api/live-data', (req, res) => {
  // No cache
  res.set('Cache-Control', 'no-store');
  res.json(liveData);
});
```

### ETags

```javascript
import etag from 'etag';

app.get('/api/products', async (req, res) => {
  const products = await Product.find();
  const content = JSON.stringify(products);
  
  const tag = etag(content);
  
  // Check if client has cached version
  if (req.headers['if-none-match'] === tag) {
    return res.status(304).end();
  }
  
  res.set('ETag', tag);
  res.json(products);
});
```

---

## Best Practices

✅ **Do:**
- Set appropriate TTL values
- Use cache for read-heavy data
- Implement cache warming
- Monitor cache hit rates
- Use compression for large values

❌ **Don't:**
- Cache everything
- Use cache for frequently changing data
- Ignore cache invalidation
- Store sensitive data without encryption
- Forget to handle cache failures

---

**পরবর্তী**: [Database Optimization](./55-database-optimization.md)
