# Authentication Fundamentals
> Node.js এ user authentication implement করা

## বিষয়সূচি
- [Authentication বনাম Authorization](#authentication-বনাম-authorization)
- [Session-Based Authentication](#session-based-authentication)
- [Token-Based Authentication](#token-based-authentication)
- [JWT (JSON Web Tokens)](#jwt-json-web-tokens)
- [Password Hashing](#password-hashing-bcrypt)
- [OAuth 2.0](#oauth-20)
- [Best Practices](#best-practices)

---

## Authentication বনাম Authorization

**Authentication (প্রমাণীকরণ)**: ব্যবহারকারী কে?  
**Authorization (অনুমোদন)**: ব্যবহারকারী কী করতে পারবে?

---

## Session-Based Authentication

### Express Session

```javascript
import express from 'express';
import session from 'express-session';
import bcrypt from 'bcrypt';

const app = express();

app.use(express.json());
app.use(session({
  secret: 'your-secret-key',
  resave: false,
  saveUninitialized: false,
  cookie: { 
    secure: false, // true for HTTPS
    maxAge: 24 * 60 * 60 * 1000 // 24 hours
  }
}));

// Login
app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  
  // Find user
  const user = await User.findOne({ email });
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Verify password
  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Create session
  req.session.userId = user._id;
  res.json({ message: 'Logged in successfully' });
});

// Protected route
app.get('/profile', (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({ error: 'Not authenticated' });
  }
  
  res.json({ userId: req.session.userId });
});

// Logout
app.post('/logout', (req, res) => {
  req.session.destroy();
  res.json({ message: 'Logged out' });
});

app.listen(3000);
```

---

## Token-Based Authentication

### Simple Token Auth

```javascript
import crypto from 'crypto';

const tokens = new Map(); // In production, use Redis

// Login
app.post('/login', async (req, res) => {
  // Verify credentials
  const user = await verifyCredentials(req.body);
  
  // Generate token
  const token = crypto.randomBytes(32).toString('hex');
  tokens.set(token, { userId: user._id, createdAt: Date.now() });
  
  res.json({ token });
});

// Auth middleware
function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const session = tokens.get(token);
  if (!session) {
    return res.status(401).json({ error: 'Invalid token' });
  }
  
  req.userId = session.userId;
  next();
}

// Protected route
app.get('/profile', authenticate, (req, res) => {
  res.json({ userId: req.userId });
});
```

---

## JWT (JSON Web Tokens)

### JWT Authentication

```javascript
import jwt from 'jsonwebtoken';
import bcrypt from 'bcrypt';

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';

// Register
app.post('/register', async (req, res) => {
  const { email, password } = req.body;
  
  // Hash password
  const hashedPassword = await bcrypt.hash(password, 10);
  
  // Save user
  const user = await User.create({
    email,
    password: hashedPassword
  });
  
  res.status(201).json({ message: 'User created' });
});

// Login
app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  
  const user = await User.findOne({ email });
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Generate JWT
  const token = jwt.sign(
    { userId: user._id, email: user.email },
    JWT_SECRET,
    { expiresIn: '24h' }
  );
  
  res.json({ token });
});

// Auth middleware
function authenticateJWT(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
}

// Protected routes
app.get('/profile', authenticateJWT, (req, res) => {
  res.json({ user: req.user });
});

// Refresh token
app.post('/refresh', authenticateJWT, (req, res) => {
  const newToken = jwt.sign(
    { userId: req.user.userId, email: req.user.email },
    JWT_SECRET,
    { expiresIn: '24h' }
  );
  
  res.json({ token: newToken });
});
```

---

## Password Hashing (bcrypt)

### Secure Password Storage

```javascript
import bcrypt from 'bcrypt';

// Hash password
const SALT_ROUNDS = 10;

async function hashPassword(password) {
  const hash = await bcrypt.hash(password, SALT_ROUNDS);
  return hash;
}

// Verify password
async function verifyPassword(password, hash) {
  const isValid = await bcrypt.compare(password, hash);
  return isValid;
}

// Usage
const password = 'mySecurePassword123';
const hashed = await hashPassword(password);
console.log('Hashed:', hashed);

const isValid = await verifyPassword(password, hashed);
console.log('Valid:', isValid); // true
```

---

## OAuth 2.0

### Passport.js with Google OAuth

```javascript
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';

passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: 'http://localhost:3000/auth/google/callback'
  },
  async (accessToken, refreshToken, profile, done) => {
    // Find or create user
    let user = await User.findOne({ googleId: profile.id });
    
    if (!user) {
      user = await User.create({
        googleId: profile.id,
        email: profile.emails[0].value,
        name: profile.displayName
      });
    }
    
    done(null, user);
  }
));

app.use(passport.initialize());
app.use(passport.session());

// Routes
app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  (req, res) => {
    res.redirect('/dashboard');
  }
);
```

---

## Best Practices

### ✅ নিরাপদ Password Requirements

```javascript
function validatePassword(password) {
  // কমপক্ষে 8 characters
  if (password.length < 8) {
    return false;
  }
  
  // Uppercase, lowercase, number, special char
  const hasUpper = /[A-Z]/.test(password);
  const hasLower = /[a-z]/.test(password);
  const hasNumber = /\d/.test(password);
  const hasSpecial = /[!@#$%^&*]/.test(password);
  
  return hasUpper && hasLower && hasNumber && hasSpecial;
}
```

### ✅ Secure JWT Storage

```javascript
// ❌ localStorage (XSS vulnerable)
localStorage.setItem('token', token);

// ✅ httpOnly cookie
res.cookie('token', token, {
  httpOnly: true,
  secure: true, // HTTPS only
  sameSite: 'strict',
  maxAge: 24 * 60 * 60 * 1000
});
```

### ✅ Rate Limiting

```javascript
import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts
  message: 'Too many login attempts'
});

app.post('/login', loginLimiter, async (req, res) => {
  // Login logic
});
```

---

**পরবর্তী**: [Security Best Practices](./34-security-best-practices.md)
