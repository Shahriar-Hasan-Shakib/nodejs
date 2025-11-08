# Database Integration
> Node.js এ Database সংযোগ এবং operations

## বিষয়সূচি
- [Database Options](#database-options)
- [SQL বনাম NoSQL](#sql-বনাম-nosql)
- [MongoDB Integration](#mongodb-integration)
- [Mongoose ODM](#mongoose-odm)
- [PostgreSQL Integration](#postgresql-integration)
- [MySQL Integration](#mysql-integration)
- [Database Connection Pooling](#database-connection-pooling)
- [Best Practices](#best-practices)

---

## Database Options

Node.js supports বিভিন্ন databases:

**NoSQL**:
- MongoDB (Document database)
- Redis (Key-value store)
- Cassandra (Wide-column store)

**SQL**:
- PostgreSQL
- MySQL
- SQLite

---

## SQL বনাম NoSQL

### কখন NoSQL

✅ Flexible schema  
✅ Horizontal scaling  
✅ High write volume  
✅ Rapid development

### কখন SQL

✅ Complex relationships  
✅ ACID transactions  
✅ Structured data  
✅ Complex queries

---

## MongoDB Integration

### MongoDB Native Driver

```javascript
import { MongoClient } from 'mongodb';

const url = 'mongodb://localhost:27017';
const client = new MongoClient(url);

async function connectDB() {
  await client.connect();
  console.log('Connected to MongoDB');
  
  const db = client.db('myapp');
  return db;
}

// CRUD Operations
async function operations() {
  const db = await connectDB();
  const users = db.collection('users');
  
  // Create
  await users.insertOne({ name: 'John', age: 30 });
  
  // Read
  const user = await users.findOne({ name: 'John' });
  
  // Update
  await users.updateOne(
    { name: 'John' },
    { $set: { age: 31 } }
  );
  
  // Delete
  await users.deleteOne({ name: 'John' });
}
```

---

## Mongoose ODM

### Setup এবং Schema

```javascript
import mongoose from 'mongoose';
import express from 'express';

// Connection
await mongoose.connect('mongodb://localhost:27017/myapp');

// Schema
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  age: { type: Number, min: 0 },
  createdAt: { type: Date, default: Date.now }
});

// Model
const User = mongoose.model('User', userSchema);

// Express Routes
const app = express();
app.use(express.json());

// Create
app.post('/users', async (req, res) => {
  const user = new User(req.body);
  await user.save();
  res.status(201).json(user);
});

// Read all
app.get('/users', async (req, res) => {
  const users = await User.find();
  res.json(users);
});

// Read one
app.get('/users/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});

// Update
app.put('/users/:id', async (req, res) => {
  const user = await User.findByIdAndUpdate(
    req.params.id,
    req.body,
    { new: true, runValidators: true }
  );
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});

// Delete
app.delete('/users/:id', async (req, res) => {
  const user = await User.findByIdAndDelete(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json({ message: 'Deleted' });
});

app.listen(3000);
```

---

## PostgreSQL Integration

### pg Library

```javascript
import pg from 'pg';
const { Pool } = pg;

const pool = new Pool({
  host: 'localhost',
  port: 5432,
  database: 'myapp',
  user: 'postgres',
  password: 'password'
});

// Query
const result = await pool.query('SELECT * FROM users WHERE id = $1', [1]);
console.log(result.rows);

// Insert
await pool.query(
  'INSERT INTO users(name, email) VALUES($1, $2)',
  ['John', 'john@example.com']
);

// Transaction
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE accounts SET balance = balance - 100 WHERE id = 1');
  await client.query('UPDATE accounts SET balance = balance + 100 WHERE id = 2');
  await client.query('COMMIT');
} catch (e) {
  await client.query('ROLLBACK');
  throw e;
} finally {
  client.release();
}
```

---

## MySQL Integration

### mysql2 Library

```javascript
import mysql from 'mysql2/promise';

const connection = await mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: 'password',
  database: 'myapp'
});

// Query
const [rows] = await connection.execute(
  'SELECT * FROM users WHERE id = ?',
  [1]
);

// Insert
const [result] = await connection.execute(
  'INSERT INTO users(name, email) VALUES(?, ?)',
  ['John', 'john@example.com']
);

console.log('Inserted ID:', result.insertId);
```

---

## Database Connection Pooling

### Connection Pool

```javascript
import pg from 'pg';

const pool = new pg.Pool({
  host: 'localhost',
  database: 'myapp',
  max: 20, // maximum connections
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

// Middleware
app.use(async (req, res, next) => {
  try {
    req.db = await pool.connect();
    res.on('finish', () => req.db.release());
    next();
  } catch (error) {
    next(error);
  }
});
```

---

## Best Practices

### ✅ Environment Variables

```javascript
const dbConfig = {
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD
};
```

### ✅ Error Handling

```javascript
try {
  const result = await pool.query('SELECT * FROM users');
  res.json(result.rows);
} catch (error) {
  console.error('Database error:', error);
  res.status(500).json({ error: 'Database error' });
}
```

### ✅ SQL Injection Prevention

```javascript
// ❌ ভুল - SQL injection risk
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ সঠিক - Parameterized queries
const query = 'SELECT * FROM users WHERE id = $1';
await pool.query(query, [userId]);
```

---

**পরবর্তী**: [Authentication Fundamentals](../08-authentication-security/33-authentication-fundamentals.md)
