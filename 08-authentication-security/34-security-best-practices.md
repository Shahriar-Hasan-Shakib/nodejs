# Node.js Security Best Practices
> Production-ready security implementation

## সূচিপত্র
- [Common Vulnerabilities](#common-vulnerabilities)
- [Input Validation](#input-validation)
- [SQL/NoSQL Injection Prevention](#sqlnosql-injection-prevention)
- [XSS Prevention](#xss-prevention)
- [CSRF Protection](#csrf-protection)
- [Security Headers](#security-headers)
- [Rate Limiting](#rate-limiting)
- [HTTPS এবং SSL/TLS](#https-এবং-ssltls)
- [Environment Variables](#environment-variables)
- [Dependency Security](#dependency-security)

---

## Common Vulnerabilities

### OWASP Top 10
1. Injection
2. Broken Authentication
3. Sensitive Data Exposure
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

---

## Input Validation

```javascript
import validator from 'validator';

function validateUserInput(data) {
  const errors = [];
  
  // Email validation
  if (!validator.isEmail(data.email)) {
    errors.push('Invalid email');
  }
  
  // Sanitize strings
  data.name = validator.escape(data.name);
  
  // URL validation
  if (data.website && !validator.isURL(data.website)) {
    errors.push('Invalid URL');
  }
  
  return { isValid: errors.length === 0, errors, data };
}
```

---

## SQL/NoSQL Injection Prevention

```javascript
// ❌ SQL Injection vulnerable
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Parameterized queries
const query = 'SELECT * FROM users WHERE id = $1';
await pool.query(query, [userId]);

// ❌ NoSQL Injection vulnerable
User.find({ email: req.body.email });

// ✅ Type validation
User.find({ email: String(req.body.email) });
```

---

## XSS Prevention

```javascript
import helmet from 'helmet';
import xss from 'xss';

// Helmet for headers
app.use(helmet());

// Sanitize input
app.post('/comment', (req, res) => {
  const clean = xss(req.body.comment);
  // Save clean comment
});

// Content Security Policy
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "'unsafe-inline'"],
    styleSrc: ["'self'", "'unsafe-inline'"]
  }
}));
```

---

## CSRF Protection

```javascript
import csrf from 'csurf';
import cookieParser from 'cookie-parser';

app.use(cookieParser());
app.use(csrf({ cookie: true }));

app.get('/form', (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});

app.post('/submit', (req, res) => {
  // CSRF token automatically verified
  res.send('Success');
});
```

---

## Security Headers

```javascript
import helmet from 'helmet';

app.use(helmet());

// Custom headers
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Strict-Transport-Security', 'max-age=31536000');
  next();
});
```

---

## Rate Limiting

```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});

app.use('/api/', limiter);
```

---

## HTTPS এবং SSL/TLS

```javascript
import https from 'https';
import fs from 'fs';

const options = {
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem')
};

https.createServer(options, app).listen(443);

// Force HTTPS
app.use((req, res, next) => {
  if (!req.secure) {
    return res.redirect(`https://${req.headers.host}${req.url}`);
  }
  next();
});
```

---

## Environment Variables

```javascript
// .env file
DATABASE_URL=postgresql://localhost/mydb
JWT_SECRET=your-secret-key
API_KEY=your-api-key

// Usage
import 'dotenv/config';

const dbUrl = process.env.DATABASE_URL;
const jwtSecret = process.env.JWT_SECRET;

// Never commit .env to git
// Add to .gitignore
```

---

## Dependency Security

```bash
# Security audit
npm audit

# Fix vulnerabilities
npm audit fix

# Force fix
npm audit fix --force

# Check for updates
npm outdated

# Update packages
npm update
```

---

**পরবর্তী**: [Cryptography](./35-cryptography.md)
