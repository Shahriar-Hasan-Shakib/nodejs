# Node.js Cheat Sheet
> Quick reference guide

## Basic Commands

```bash
# Initialize project
npm init -y

# Install packages
npm install express
npm install -D nodemon

# Run scripts
npm start
npm test
npm run dev

# Version check
node -v
npm -v
```

---

## Module Syntax

```javascript
// CommonJS
const express = require('express');
module.exports = app;

// ESM
import express from 'express';
export default app;
export { router };
```

---

## Express Basics

```javascript
import express from 'express';
const app = express();

// Middleware
app.use(express.json());

// Routes
app.get('/api/users', (req, res) => {
  res.json({ users: [] });
});

app.post('/api/users', (req, res) => {
  res.status(201).json({ message: 'Created' });
});

// Listen
app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## Async Patterns

```javascript
// Promises
fetch(url)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));

// Async/Await
try {
  const res = await fetch(url);
  const data = await res.json();
  console.log(data);
} catch (error) {
  console.error(error);
}
```

---

## File Operations

```javascript
import fs from 'fs/promises';

// Read
const data = await fs.readFile('file.txt', 'utf8');

// Write
await fs.writeFile('file.txt', 'content');

// Append
await fs.appendFile('file.txt', 'more content');

// Delete
await fs.unlink('file.txt');
```

---

## Database

```javascript
// MongoDB (Mongoose)
import mongoose from 'mongoose';

await mongoose.connect('mongodb://localhost/mydb');

const User = mongoose.model('User', {
  name: String,
  email: String
});

const user = await User.create({ name: 'John', email: 'john@example.com' });
const users = await User.find();
```

---

## Environment Variables

```javascript
import dotenv from 'dotenv';
dotenv.config();

const port = process.env.PORT || 3000;
const dbUrl = process.env.DATABASE_URL;
```

---

## Error Handling

```javascript
// Try-catch
try {
  await riskyOperation();
} catch (error) {
  console.error(error);
}

// Express error middleware
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

---

**পরবর্তী**: [Best Practices Checklist](./d-best-practices-checklist.md)
