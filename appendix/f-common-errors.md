# Common Errors & Solutions
> সাধারণ সমস্যা এবং সমাধান

## Installation Errors

### Error: EACCES permission denied

```bash
# ❌ Problem
npm install -g package

# ✅ Solution 1: Use nvm
nvm install 20
nvm use 20

# ✅ Solution 2: Fix permissions
sudo chown -R $USER /usr/local/lib/node_modules
```

### Error: Module not found

```bash
# ❌ Problem
Error: Cannot find module 'express'

# ✅ Solution
npm install express

# Clear cache if needed
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

---

## Runtime Errors

### Error: EADDRINUSE

```bash
# ❌ Problem
Error: listen EADDRINUSE: address already in use :::3000

# ✅ Solution: Kill process
# Linux/Mac
lsof -ti:3000 | xargs kill -9

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Or use different port
const PORT = process.env.PORT || 3001;
```

### UnhandledPromiseRejection

```javascript
// ❌ Problem
async function fetchData() {
  const data = await fetch(url); // No error handling
}

// ✅ Solution
async function fetchData() {
  try {
    const data = await fetch(url);
    return data;
  } catch (error) {
    console.error('Fetch error:', error);
    throw error;
  }
}

// Global handler
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  process.exit(1);
});
```

---

## Database Errors

### MongoDB Connection Error

```javascript
// ❌ Problem
MongooseServerSelectionError: connect ECONNREFUSED

// ✅ Solution
// 1. Check if MongoDB is running
sudo systemctl status mongod

// 2. Start MongoDB
sudo systemctl start mongod

// 3. Check connection string
mongoose.connect('mongodb://localhost:27017/mydb')
  .then(() => console.log('Connected'))
  .catch(err => console.error('Connection error:', err));
```

### Duplicate Key Error

```javascript
// ❌ Problem
E11000 duplicate key error collection

// ✅ Solution
try {
  await User.create({ email: 'test@example.com' });
} catch (error) {
  if (error.code === 11000) {
    console.error('Email already exists');
  }
}
```

---

## Express Errors

### Cannot GET /api/users

```javascript
// ❌ Problem - Route not defined
app.get('/api/user', handler); // Typo

// ✅ Solution
app.get('/api/users', handler);

// Debug routes
app._router.stack.forEach(r => {
  if (r.route) console.log(r.route.path);
});
```

### req.body is undefined

```javascript
// ❌ Problem - Missing body parser
app.post('/api/users', (req, res) => {
  console.log(req.body); // undefined
});

// ✅ Solution
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

---

## JWT Errors

### JsonWebTokenError: invalid signature

```javascript
// ❌ Problem - Wrong secret key
jwt.verify(token, 'wrong-secret');

// ✅ Solution
// Use same secret for sign and verify
const token = jwt.sign({ id: user.id }, process.env.JWT_SECRET);
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```

### TokenExpiredError

```javascript
// ❌ Problem - Token expired

// ✅ Solution
try {
  const decoded = jwt.verify(token, secret);
} catch (error) {
  if (error.name === 'TokenExpiredError') {
    return res.status(401).json({ error: 'Token expired' });
  }
}
```

---

## CORS Errors

### Access-Control-Allow-Origin error

```javascript
// ❌ Problem
Access to fetch at 'http://localhost:3000' from origin 'http://localhost:5173' has been blocked by CORS

// ✅ Solution
import cors from 'cors';

app.use(cors({
  origin: 'http://localhost:5173',
  credentials: true
}));

// Or allow all origins (development only)
app.use(cors());
```

---

## Memory Errors

### JavaScript heap out of memory

```bash
# ❌ Problem
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory

# ✅ Solution
# Increase memory limit
node --max-old-space-size=4096 app.js

# Or in package.json
{
  "scripts": {
    "start": "node --max-old-space-size=4096 app.js"
  }
}
```

---

## File System Errors

### ENOENT: no such file or directory

```javascript
// ❌ Problem
fs.readFileSync('file.txt');

// ✅ Solution
import { existsSync } from 'fs';

if (existsSync('file.txt')) {
  const data = fs.readFileSync('file.txt', 'utf8');
} else {
  console.error('File not found');
}
```

---

## Tips for Debugging

✅ Use `console.log()` strategically
✅ Use debugger in VS Code
✅ Check error stack traces
✅ Read error messages carefully
✅ Use try-catch blocks
✅ Enable detailed logging
✅ Check Node.js version compatibility
✅ Verify environment variables
✅ Test endpoints with Postman
✅ Search error on Stack Overflow

---

**শেষ** - আপনি সম্পূর্ণ Node.js ডকুমেন্টেশন complete করেছেন! 🎉
