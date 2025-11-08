# ১৪. HTTPS Module

> Secure HTTP Server এবং SSL/TLS

## বিষয়সূচি
- [HTTPS পরিচিতি](#https-পরিচিতি)
- [SSL/TLS Certificates](#ssltls-certificates)
- [Self-Signed Certificate তৈরি করা](#self-signed-certificate-তৈরি-করা)
- [HTTPS Server তৈরি করা](#https-server-তৈরি-করা)
- [HTTP থেকে HTTPS Redirect](#http-থেকে-https-redirect)
- [HTTPS Client Requests](#https-client-requests)
- [Certificate Validation](#certificate-validation)
- [Production-Ready HTTPS Setup](#production-ready-https-setup)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## HTTPS পরিচিতি

HTTPS (HyperText Transfer Protocol Secure) হল HTTP এর secure version যা SSL/TLS encryption ব্যবহার করে।

**কেন HTTPS?**
- ✅ Data encryption - Data চুরি থেকে রক্ষা
- ✅ Authentication - Server authenticity verify করা
- ✅ Data integrity - Data tampering প্রতিরোধ
- ✅ SEO benefits - Google HTTPS sites prefer করে
- ✅ User trust - Browser-এ secure badge

```javascript
// HTTPS module import করা
import https from 'https';

// অথবা CommonJS syntax
// const https = require('https');
```

### HTTP বনাম HTTPS

| Feature | HTTP | HTTPS |
|---------|------|-------|
| Port | 80 | 443 |
| Security | ❌ Unencrypted | ✅ Encrypted (SSL/TLS) |
| Certificate | ❌ Not required | ✅ Required |
| Speed | Slightly faster | Slightly slower |
| SEO | Lower ranking | Higher ranking |

---

## SSL/TLS Certificates

SSL/TLS certificates server identity verify করে এবং encrypted connection enable করে।

### Certificate Types

1. **Self-Signed Certificates**
   - নিজে তৈরি করা
   - Development/testing-এর জন্য
   - Browser warning দেয়

2. **CA-Signed Certificates**
   - Certificate Authority (CA) verify করা
   - Production-এর জন্য
   - Trusted by browsers

3. **Let's Encrypt**
   - Free SSL certificates
   - Automated renewal
   - Production-ready

### Certificate Components

- **Private Key** - Server-এর secret key
- **Public Certificate** - Public key এবং identity information
- **Certificate Chain** - Intermediate certificates

---

## Self-Signed Certificate তৈরি করা

Development-এর জন্য self-signed certificate তৈরি করা যায়।

### OpenSSL দিয়ে Certificate তৈরি

```bash
# Private key তৈরি করা
openssl genrsa -out private-key.pem 2048

# Certificate Signing Request (CSR) তৈরি করা
openssl req -new -key private-key.pem -out csr.pem

# Self-signed certificate তৈরি করা (1 বছরের জন্য)
openssl x509 -req -days 365 -in csr.pem -signkey private-key.pem -out certificate.pem

# অথবা একসাথে:
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout private-key.pem \
  -out certificate.pem \
  -days 365 \
  -subj "/C=BD/ST=Dhaka/L=Dhaka/O=MyCompany/CN=localhost"
```

### Node.js Script দিয়ে Certificate তৈরি

```javascript
import { exec } from 'child_process';
import { promisify } from 'util';
import fs from 'fs/promises';

const execAsync = promisify(exec);

async function generateSelfSignedCertificate() {
  const command = `
    openssl req -x509 -newkey rsa:2048 -nodes \
      -keyout private-key.pem \
      -out certificate.pem \
      -days 365 \
      -subj "/C=BD/ST=Dhaka/L=Dhaka/O=MyCompany/CN=localhost"
  `;
  
  try {
    await execAsync(command);
    console.log('✅ Self-signed certificate created successfully');
    console.log('   - private-key.pem');
    console.log('   - certificate.pem');
  } catch (error) {
    console.error('❌ Error creating certificate:', error.message);
  }
}

generateSelfSignedCertificate();
```

---

## HTTPS Server তৈরি করা

### Basic HTTPS Server

```javascript
import https from 'https';
import fs from 'fs';

// SSL/TLS options
const options = {
  key: fs.readFileSync('private-key.pem'),
  cert: fs.readFileSync('certificate.pem')
};

// HTTPS server তৈরি করা
const server = https.createServer(options, (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html' });
  res.end(`
    <h1>Secure HTTPS Server</h1>
    <p>This connection is encrypted with SSL/TLS</p>
    <p>🔒 Secure</p>
  `);
});

const PORT = 443; // HTTPS default port
server.listen(PORT, () => {
  console.log(`HTTPS Server running on https://localhost:${PORT}/`);
});

// Note: Port 443 এর জন্য sudo/admin permissions লাগতে পারে
// Development-এ port 3000 বা 8443 ব্যবহার করুন
```

### HTTPS Server with Async File Reading

```javascript
import https from 'https';
import fs from 'fs/promises';

async function startHTTPSServer() {
  try {
    // Certificates load করা
    const [key, cert] = await Promise.all([
      fs.readFile('private-key.pem'),
      fs.readFile('certificate.pem')
    ]);
    
    const options = { key, cert };
    
    // Server তৈরি করা
    const server = https.createServer(options, (req, res) => {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({
        message: 'Secure HTTPS Server',
        timestamp: new Date().toISOString(),
        secure: true
      }));
    });
    
    const PORT = 8443;
    server.listen(PORT, () => {
      console.log(`🔒 HTTPS Server running on https://localhost:${PORT}/`);
    });
  } catch (error) {
    console.error('Failed to start HTTPS server:', error.message);
  }
}

startHTTPSServer();
```

### HTTPS Server with Routing

```javascript
import https from 'https';
import fs from 'fs/promises';
import { URL } from 'url';

async function startServer() {
  const [key, cert] = await Promise.all([
    fs.readFile('private-key.pem'),
    fs.readFile('certificate.pem')
  ]);
  
  const options = { key, cert };
  
  const server = https.createServer(options, (req, res) => {
    const reqUrl = new URL(req.url, `https://${req.headers.host}`);
    const pathname = reqUrl.pathname;
    
    // Routing
    switch (pathname) {
      case '/':
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end('<h1>Home - Secure HTTPS</h1>');
        break;
        
      case '/api/data':
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({
          secure: true,
          data: 'Encrypted data'
        }));
        break;
        
      case '/about':
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end('<h1>About - Secure HTTPS</h1>');
        break;
        
      default:
        res.writeHead(404, { 'Content-Type': 'text/plain' });
        res.end('404 - Not Found');
    }
  });
  
  server.listen(8443, () => {
    console.log('🔒 HTTPS Server with routing on https://localhost:8443/');
  });
}

startServer();
```

---

## HTTP থেকে HTTPS Redirect

HTTP requests automatically HTTPS-এ redirect করা।

```javascript
import http from 'http';
import https from 'https';
import fs from 'fs/promises';

async function startServers() {
  // Certificates load করা
  const [key, cert] = await Promise.all([
    fs.readFile('private-key.pem'),
    fs.readFile('certificate.pem')
  ]);
  
  const httpsOptions = { key, cert };
  
  // HTTPS Server
  const httpsServer = https.createServer(httpsOptions, (req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end(`
      <h1>🔒 Secure HTTPS Server</h1>
      <p>This is the secure version</p>
    `);
  });
  
  // HTTP Server - শুধু redirect করে
  const httpServer = http.createServer((req, res) => {
    // HTTPS URL তৈরি করা
    const httpsUrl = `https://${req.headers.host}${req.url}`;
    
    // 301 Permanent Redirect
    res.writeHead(301, { 'Location': httpsUrl });
    res.end();
  });
  
  // Start servers
  const HTTP_PORT = 8080;
  const HTTPS_PORT = 8443;
  
  httpServer.listen(HTTP_PORT, () => {
    console.log(`HTTP Server (redirect) on http://localhost:${HTTP_PORT}/`);
  });
  
  httpsServer.listen(HTTPS_PORT, () => {
    console.log(`🔒 HTTPS Server on https://localhost:${HTTPS_PORT}/`);
  });
}

startServers();

// Visit: http://localhost:8080/ (automatically redirects to HTTPS)
```

### HSTS (HTTP Strict Transport Security)

```javascript
import https from 'https';
import fs from 'fs/promises';

async function startServer() {
  const [key, cert] = await Promise.all([
    fs.readFile('private-key.pem'),
    fs.readFile('certificate.pem')
  ]);
  
  const server = https.createServer({ key, cert }, (req, res) => {
    // HSTS header যোগ করা
    // Browser-কে বলে সবসময় HTTPS ব্যবহার করতে
    res.setHeader(
      'Strict-Transport-Security',
      'max-age=31536000; includeSubDomains; preload'
    );
    
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end('<h1>HTTPS with HSTS</h1>');
  });
  
  server.listen(8443, () => {
    console.log('🔒 HTTPS Server with HSTS on https://localhost:8443/');
  });
}

startServer();
```

---

## HTTPS Client Requests

Node.js থেকে HTTPS requests পাঠানো।

### GET Request

```javascript
import https from 'https';

// HTTPS GET request
https.get('https://jsonplaceholder.typicode.com/posts/1', (res) => {
  console.log('Status Code:', res.statusCode);
  console.log('Headers:', res.headers);
  
  let data = '';
  
  res.on('data', (chunk) => {
    data += chunk;
  });
  
  res.on('end', () => {
    console.log('Response:');
    console.log(JSON.parse(data));
  });
}).on('error', (err) => {
  console.error('Error:', err.message);
});
```

### POST Request

```javascript
import https from 'https';

const postData = JSON.stringify({
  title: 'My Post',
  body: 'Post content',
  userId: 1
});

const options = {
  hostname: 'jsonplaceholder.typicode.com',
  port: 443,
  path: '/posts',
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Content-Length': Buffer.byteLength(postData)
  }
};

const req = https.request(options, (res) => {
  console.log('Status Code:', res.statusCode);
  
  let data = '';
  res.on('data', (chunk) => data += chunk);
  res.on('end', () => {
    console.log('Response:', JSON.parse(data));
  });
});

req.on('error', (err) => {
  console.error('Error:', err.message);
});

req.write(postData);
req.end();
```

### Promise-based HTTPS Request

```javascript
import https from 'https';

function httpsRequest(url, options = {}) {
  return new Promise((resolve, reject) => {
    const req = https.request(url, options, (res) => {
      let data = '';
      
      res.on('data', (chunk) => data += chunk);
      
      res.on('end', () => {
        resolve({
          statusCode: res.statusCode,
          headers: res.headers,
          body: data
        });
      });
    });
    
    req.on('error', reject);
    
    if (options.body) {
      req.write(options.body);
    }
    
    req.end();
  });
}

// ব্যবহার
async function main() {
  try {
    // GET request
    const response = await httpsRequest('https://jsonplaceholder.typicode.com/users/1');
    console.log('Status:', response.statusCode);
    console.log('Data:', JSON.parse(response.body));
    
    // POST request
    const postResponse = await httpsRequest('https://jsonplaceholder.typicode.com/posts', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        title: 'New Post',
        body: 'Content',
        userId: 1
      })
    });
    
    console.log('POST Status:', postResponse.statusCode);
    console.log('POST Data:', JSON.parse(postResponse.body));
  } catch (error) {
    console.error('Error:', error.message);
  }
}

main();
```

---

## Certificate Validation

### Self-Signed Certificate এর জন্য Validation Bypass

```javascript
import https from 'https';

// ⚠️ শুধু development-এ ব্যবহার করুন!
// Production-এ NEVER use করবেন না!
const options = {
  hostname: 'localhost',
  port: 8443,
  path: '/',
  method: 'GET',
  rejectUnauthorized: false // Self-signed certificate accept করে
};

https.request(options, (res) => {
  let data = '';
  res.on('data', chunk => data += chunk);
  res.on('end', () => console.log(data));
}).end();
```

### Custom CA Certificate

```javascript
import https from 'https';
import fs from 'fs';

// Custom CA certificate load করা
const ca = fs.readFileSync('ca-certificate.pem');

const options = {
  hostname: 'myserver.com',
  port: 443,
  path: '/',
  method: 'GET',
  ca: ca // Custom CA
};

https.request(options, (res) => {
  console.log('Verified with custom CA');
  res.on('data', chunk => process.stdout.write(chunk));
}).end();
```

### Certificate Info পাওয়া

```javascript
import https from 'https';

const req = https.request('https://www.google.com', (res) => {
  const cert = res.socket.getPeerCertificate();
  
  if (cert) {
    console.log('Certificate Information:');
    console.log('Subject:', cert.subject);
    console.log('Issuer:', cert.issuer);
    console.log('Valid From:', cert.valid_from);
    console.log('Valid To:', cert.valid_to);
    console.log('Fingerprint:', cert.fingerprint);
  }
});

req.end();
```

---

## Production-Ready HTTPS Setup

### Let's Encrypt দিয়ে Free SSL

Let's Encrypt থেকে free SSL certificates পাওয়া যায়।

```bash
# Certbot install করা (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install certbot

# Certificate তৈরি করা
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# Certificates location:
# /etc/letsencrypt/live/yourdomain.com/fullchain.pem
# /etc/letsencrypt/live/yourdomain.com/privkey.pem
```

### Let's Encrypt Certificate দিয়ে Server

```javascript
import https from 'https';
import fs from 'fs/promises';

async function startProductionServer() {
  try {
    // Let's Encrypt certificates load করা
    const [key, cert] = await Promise.all([
      fs.readFile('/etc/letsencrypt/live/yourdomain.com/privkey.pem'),
      fs.readFile('/etc/letsencrypt/live/yourdomain.com/fullchain.pem')
    ]);
    
    const options = { key, cert };
    
    const server = https.createServer(options, (req, res) => {
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end('<h1>Production HTTPS Server</h1>');
    });
    
    server.listen(443, () => {
      console.log('🔒 Production HTTPS Server running on port 443');
    });
  } catch (error) {
    console.error('Failed to start server:', error.message);
  }
}

startProductionServer();
```

### Complete Production Setup

```javascript
import http from 'http';
import https from 'https';
import fs from 'fs/promises';

class SecureServer {
  constructor(options = {}) {
    this.httpPort = options.httpPort || 80;
    this.httpsPort = options.httpsPort || 443;
    this.certPath = options.certPath;
    this.keyPath = options.keyPath;
  }
  
  async start() {
    try {
      // Certificates load করা
      const [key, cert] = await Promise.all([
        fs.readFile(this.keyPath),
        fs.readFile(this.certPath)
      ]);
      
      const httpsOptions = { key, cert };
      
      // HTTPS Server
      const httpsServer = https.createServer(httpsOptions, this.handleRequest.bind(this));
      
      // HTTP Server (redirect only)
      const httpServer = http.createServer((req, res) => {
        const httpsUrl = `https://${req.headers.host}${req.url}`;
        res.writeHead(301, { 'Location': httpsUrl });
        res.end();
      });
      
      // Start servers
      await Promise.all([
        new Promise((resolve) => httpServer.listen(this.httpPort, resolve)),
        new Promise((resolve) => httpsServer.listen(this.httpsPort, resolve))
      ]);
      
      console.log(`✅ HTTP Server (redirect) on port ${this.httpPort}`);
      console.log(`✅ HTTPS Server on port ${this.httpsPort}`);
    } catch (error) {
      console.error('Failed to start servers:', error.message);
      process.exit(1);
    }
  }
  
  handleRequest(req, res) {
    // Security headers
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
    res.setHeader('X-Content-Type-Options', 'nosniff');
    res.setHeader('X-Frame-Options', 'DENY');
    res.setHeader('X-XSS-Protection', '1; mode=block');
    
    // Request handling
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end('<h1>Secure Production Server</h1>');
  }
}

// ব্যবহার
const server = new SecureServer({
  httpPort: 8080,
  httpsPort: 8443,
  keyPath: './private-key.pem',
  certPath: './certificate.pem'
});

server.start();
```

---

## Best Practices

### ✅ DO: সবসময় Latest TLS Version ব্যবহার করুন

```javascript
import https from 'https';
import fs from 'fs/promises';

async function startServer() {
  const [key, cert] = await Promise.all([
    fs.readFile('private-key.pem'),
    fs.readFile('certificate.pem')
  ]);
  
  const options = {
    key,
    cert,
    // TLS 1.2 এবং 1.3 only
    minVersion: 'TLSv1.2',
    maxVersion: 'TLSv1.3'
  };
  
  const server = https.createServer(options, (req, res) => {
    res.end('Secure with TLS 1.2+');
  });
  
  server.listen(8443);
}

startServer();
```

### ✅ DO: Security Headers যোগ করুন

```javascript
function addSecurityHeaders(res) {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Content-Security-Policy', "default-src 'self'");
}

const server = https.createServer(options, (req, res) => {
  addSecurityHeaders(res);
  res.end('Secure response');
});
```

### ✅ DO: Certificate Expiry Monitor করুন

```javascript
import https from 'https';
import fs from 'fs';

function checkCertificateExpiry(certPath) {
  const cert = fs.readFileSync(certPath, 'utf8');
  const x509 = require('crypto').X509Certificate;
  const certificate = new x509(cert);
  
  const validTo = new Date(certificate.validTo);
  const now = new Date();
  const daysRemaining = Math.floor((validTo - now) / (1000 * 60 * 60 * 24));
  
  console.log(`Certificate expires in ${daysRemaining} days`);
  
  if (daysRemaining < 30) {
    console.warn('⚠️ Certificate expires soon! Renew it.');
  }
  
  return daysRemaining;
}

// Check করুন
checkCertificateExpiry('./certificate.pem');
```

### ❌ DON'T: Private Keys Version Control-এ রাখবেন না

```bash
# .gitignore file-এ যোগ করুন
*.pem
*.key
*.crt
private-key.*
certificate.*
```

### ❌ DON'T: Production-এ Self-Signed Certificates ব্যবহার করবেন না

```javascript
// ❌ Production-এ এড়িয়ে চলুন
const options = {
  rejectUnauthorized: false // Insecure!
};

// ✅ Production-এ CA-signed certificates ব্যবহার করুন
const options = {
  key: fs.readFileSync('/path/to/ca-signed-key.pem'),
  cert: fs.readFileSync('/path/to/ca-signed-cert.pem')
};
```

---

## Common Mistakes

### ❌ Mistake 1: Certificate Files না পাওয়া

```javascript
// ❌ ভুল: Synchronous read যখন file না থাকে
const key = fs.readFileSync('private-key.pem'); // Error if file missing

// ✅ সঠিক: Error handling
try {
  const key = fs.readFileSync('private-key.pem');
  const cert = fs.readFileSync('certificate.pem');
  // Start server
} catch (error) {
  console.error('Certificate files not found:', error.message);
  console.log('Run: openssl req -x509 -newkey rsa:2048 -nodes -keyout private-key.pem -out certificate.pem -days 365');
  process.exit(1);
}
```

### ❌ Mistake 2: Port Permission Issues

```javascript
// ❌ সমস্যা: Port 443 requires root/admin
server.listen(443); // Error: EACCES

// ✅ সমাধান 1: Development-এ higher port ব্যবহার করুন
server.listen(8443);

// ✅ সমাধান 2: Production-এ reverse proxy (Nginx) ব্যবহার করুন
```

### ❌ Mistake 3: Mixed Content Warnings

```javascript
// ❌ ভুল: HTTPS page-এ HTTP resources
res.end(`
  <script src="http://example.com/script.js"></script>
`);

// ✅ সঠিক: সব resources HTTPS হতে হবে
res.end(`
  <script src="https://example.com/script.js"></script>
`);
```

### ❌ Mistake 4: Certificate Path Hardcoding

```javascript
// ❌ ভুল: Hardcoded paths
const key = fs.readFileSync('/home/user/certs/key.pem');

// ✅ সঠিক: Environment variables ব্যবহার করুন
const key = fs.readFileSync(process.env.SSL_KEY_PATH || './key.pem');
const cert = fs.readFileSync(process.env.SSL_CERT_PATH || './cert.pem');
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **HTTPS Basics** - HTTP থেকে পার্থক্য, security benefits
2. **SSL/TLS Certificates** - Types, components
3. **Self-Signed Certificates** - Development-এর জন্য তৈরি করা
4. **HTTPS Server** - Secure server setup করা
5. **HTTP to HTTPS Redirect** - Automatic redirection
6. **HTTPS Client** - Secure requests পাঠানো
7. **Certificate Validation** - Verification এবং custom CAs
8. **Production Setup** - Let's Encrypt, security headers

### কখন ব্যবহার করবেন

- ✅ Production web applications
- ✅ APIs যেখানে sensitive data থাকে
- ✅ Authentication/login systems
- ✅ Payment processing
- ✅ যেকোনো public-facing application

### কখন HTTP যথেষ্ট

- ✅ শুধুমাত্র local development
- ✅ Internal tools (private network)
- ✅ Testing/debugging

---

**পরবর্তী Lesson**: [১৫. URL Module](./15-url-module.md) - URL Parsing এবং Manipulation

**আগের Lesson**: [১৩. HTTP Module](./13-http-module.md)

---

## References

- [Node.js HTTPS Documentation](https://nodejs.org/api/https.html)
- [Let's Encrypt](https://letsencrypt.org/)
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)
- [OWASP TLS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html)
