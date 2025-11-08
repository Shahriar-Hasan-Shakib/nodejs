# Database Optimization
> Query optimization এবং indexing strategies

## সূচিপত্র
- [Indexing](#indexing)
- [Query Optimization](#query-optimization)
- [Connection Pooling](#connection-pooling)
- [Replication](#replication)
- [Sharding](#sharding)

---

## Indexing

### MongoDB Indexes

```javascript
// Single field index
await User.collection.createIndex({ email: 1 });

// Compound index
await Order.collection.createIndex({ userId: 1, createdAt: -1 });

// Text index
await Post.collection.createIndex({ title: 'text', content: 'text' });

// Unique index
await User.collection.createIndex({ email: 1 }, { unique: true });

// Partial index
await User.collection.createIndex(
  { email: 1 },
  { partialFilterExpression: { status: 'active' } }
);

// Check indexes
const indexes = await User.collection.indexes();
console.log(indexes);

// Explain query
const explain = await User.find({ email: 'test@example.com' }).explain();
```

### PostgreSQL Indexes

```javascript
// B-tree index (default)
await db.query('CREATE INDEX idx_users_email ON users(email)');

// Composite index
await db.query('CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC)');

// Partial index
await db.query('CREATE INDEX idx_active_users ON users(email) WHERE status = \'active\'');

// GIN index (for JSON/arrays)
await db.query('CREATE INDEX idx_tags ON posts USING GIN(tags)');

// Analyze query
const result = await db.query('EXPLAIN ANALYZE SELECT * FROM users WHERE email = $1', ['test@example.com']);
```

---

## Query Optimization

### MongoDB

```javascript
// ❌ Bad: Select all fields
const users = await User.find({ status: 'active' });

// ✅ Good: Select only needed fields
const users = await User.find({ status: 'active' })
  .select('name email')
  .lean(); // Convert to plain JS object

// ❌ Bad: N+1 query problem
const posts = await Post.find();
for (const post of posts) {
  post.author = await User.findById(post.authorId);
}

// ✅ Good: Use populate
const posts = await Post.find().populate('author', 'name email');

// ✅ Better: Use aggregation
const posts = await Post.aggregate([
  {
    $lookup: {
      from: 'users',
      localField: 'authorId',
      foreignField: '_id',
      as: 'author'
    }
  },
  { $unwind: '$author' },
  { $project: { 'author.password': 0 } }
]);

// Pagination
const page = 1;
const limit = 20;
const posts = await Post.find()
  .skip((page - 1) * limit)
  .limit(limit)
  .sort({ createdAt: -1 });
```

### PostgreSQL

```javascript
// ❌ Bad: SELECT *
const result = await db.query('SELECT * FROM users WHERE status = $1', ['active']);

// ✅ Good: Select only needed columns
const result = await db.query('SELECT id, name, email FROM users WHERE status = $1', ['active']);

// Use prepared statements
const stmt = await db.prepare('SELECT * FROM users WHERE email = $1');
const result = await stmt.execute(['test@example.com']);

// Batch inserts
const values = users.map((u, i) => `($${i * 2 + 1}, $${i * 2 + 2})`).join(',');
const params = users.flatMap(u => [u.name, u.email]);
await db.query(`INSERT INTO users (name, email) VALUES ${values}`, params);
```

---

## Connection Pooling

### MongoDB

```javascript
import mongoose from 'mongoose';

await mongoose.connect('mongodb://localhost/mydb', {
  maxPoolSize: 10,
  minPoolSize: 5,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000
});
```

### PostgreSQL

```javascript
import pg from 'pg';

const pool = new pg.Pool({
  host: 'localhost',
  port: 5432,
  database: 'mydb',
  user: 'user',
  password: 'password',
  max: 20,          // Max clients in pool
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

// Use pool
const client = await pool.connect();
try {
  const result = await client.query('SELECT * FROM users');
  return result.rows;
} finally {
  client.release();
}
```

---

## Replication

### MongoDB Replica Set

```javascript
await mongoose.connect('mongodb://host1,host2,host3/mydb?replicaSet=rs0', {
  readPreference: 'secondaryPreferred' // Read from secondary
});

// Read from primary
const users = await User.find().read('primary');

// Read from secondary
const stats = await Stats.find().read('secondary');
```

### PostgreSQL Read Replicas

```javascript
// Master connection (writes)
const masterPool = new pg.Pool({
  host: 'master.db.example.com',
  // ... config
});

// Read replica connection
const replicaPool = new pg.Pool({
  host: 'replica.db.example.com',
  // ... config
});

// Write
async function createUser(data) {
  return await masterPool.query('INSERT INTO users ...', [data]);
}

// Read
async function getUsers() {
  return await replicaPool.query('SELECT * FROM users');
}
```

---

## Sharding

### MongoDB Sharding

```javascript
// Enable sharding on database
sh.enableSharding("mydb")

// Shard collection
sh.shardCollection("mydb.users", { userId: "hashed" })

// Query with shard key for best performance
const user = await User.findOne({ userId: '123' });
```

### Application-level Sharding

```javascript
// Shard by user ID
function getShardDb(userId) {
  const shardId = userId % SHARD_COUNT;
  return shards[shardId];
}

// Write
async function createOrder(userId, data) {
  const db = getShardDb(userId);
  return await db.orders.insertOne({ userId, ...data });
}

// Read
async function getUserOrders(userId) {
  const db = getShardDb(userId);
  return await db.orders.find({ userId });
}
```

---

## Monitoring

```javascript
// MongoDB slow query log
mongoose.set('debug', (coll, method, query, doc) => {
  const start = Date.now();
  console.log(`${coll}.${method}`, JSON.stringify(query));
  
  // Log slow queries
  const duration = Date.now() - start;
  if (duration > 100) {
    console.warn(`Slow query: ${duration}ms`);
  }
});

// PostgreSQL: Enable slow query log
// postgresql.conf
// log_min_duration_statement = 100 # milliseconds
```

---

**পরবর্তী**: [Node.js Performance](./56-nodejs-performance.md)
