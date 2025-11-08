# Node.js এ Cryptography
> Encryption, hashing, এবং secure data handling

## সূচিপত্র
- [crypto Module](#crypto-module)
- [Hashing](#hashing)
- [HMAC](#hmac)
- [Encryption এবং Decryption](#encryption-এবং-decryption)
- [Random Data Generation](#random-data-generation)
- [Digital Signatures](#digital-signatures)
- [Best Practices](#best-practices)

---

## crypto Module

```javascript
import crypto from 'crypto';

// Available algorithms
const algorithms = crypto.getHashes();
console.log(algorithms); // ['sha256', 'sha512', 'md5', ...]
```

---

## Hashing

```javascript
import crypto from 'crypto';

// SHA-256 Hash
function hash(data) {
  return crypto.createHash('sha256').update(data).digest('hex');
}

const hashed = hash('mypassword');
console.log(hashed);

// File hashing
import fs from 'fs';

function hashFile(filename) {
  return new Promise((resolve, reject) => {
    const hash = crypto.createHash('sha256');
    const stream = fs.createReadStream(filename);
    
    stream.on('data', chunk => hash.update(chunk));
    stream.on('end', () => resolve(hash.digest('hex')));
    stream.on('error', reject);
  });
}

const fileHash = await hashFile('file.txt');
```

---

## HMAC

```javascript
// HMAC (Hash-based Message Authentication Code)
function createHMAC(message, secret) {
  return crypto
    .createHmac('sha256', secret)
    .update(message)
    .digest('hex');
}

const secret = 'my-secret-key';
const message = 'important message';
const hmac = createHMAC(message, secret);

// Verify HMAC
function verifyHMAC(message, secret, receivedHMAC) {
  const computed = createHMAC(message, secret);
  return crypto.timingSafeEqual(
    Buffer.from(computed),
    Buffer.from(receivedHMAC)
  );
}
```

---

## Encryption এবং Decryption

### AES Encryption

```javascript
// AES-256-GCM Encryption
function encrypt(text, password) {
  const salt = crypto.randomBytes(16);
  const key = crypto.scryptSync(password, salt, 32);
  const iv = crypto.randomBytes(16);
  
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  
  const authTag = cipher.getAuthTag();
  
  return {
    encrypted,
    salt: salt.toString('hex'),
    iv: iv.toString('hex'),
    authTag: authTag.toString('hex')
  };
}

// Decryption
function decrypt(encrypted, password, salt, iv, authTag) {
  const key = crypto.scryptSync(
    password,
    Buffer.from(salt, 'hex'),
    32
  );
  
  const decipher = crypto.createDecipheriv(
    'aes-256-gcm',
    key,
    Buffer.from(iv, 'hex')
  );
  
  decipher.setAuthTag(Buffer.from(authTag, 'hex'));
  
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  
  return decrypted;
}

// Usage
const data = 'secret message';
const password = 'strong-password';

const result = encrypt(data, password);
const decrypted = decrypt(
  result.encrypted,
  password,
  result.salt,
  result.iv,
  result.authTag
);

console.log(decrypted); // 'secret message'
```

---

## Random Data Generation

```javascript
// Random bytes
const randomBytes = crypto.randomBytes(32);
console.log(randomBytes.toString('hex'));

// Random token
function generateToken() {
  return crypto.randomBytes(32).toString('base64url');
}

// Random password
function generatePassword(length = 16) {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*';
  let password = '';
  
  for (let i = 0; i < length; i++) {
    const randomIndex = crypto.randomInt(0, chars.length);
    password += chars[randomIndex];
  }
  
  return password;
}
```

---

## Digital Signatures

```javascript
// Generate key pair
const { privateKey, publicKey } = crypto.generateKeyPairSync('rsa', {
  modulusLength: 2048
});

// Sign data
function sign(data, privateKey) {
  const sign = crypto.createSign('SHA256');
  sign.update(data);
  return sign.sign(privateKey, 'hex');
}

// Verify signature
function verify(data, signature, publicKey) {
  const verify = crypto.createVerify('SHA256');
  verify.update(data);
  return verify.verify(publicKey, signature, 'hex');
}

// Usage
const data = 'important document';
const signature = sign(data, privateKey);
const isValid = verify(data, signature, publicKey);

console.log('Valid:', isValid); // true
```

---

## Best Practices

### ✅ Use Strong Algorithms

```javascript
// ✅ Modern algorithms
crypto.createHash('sha256');
crypto.createCipheriv('aes-256-gcm', key, iv);

// ❌ Weak algorithms (avoid)
crypto.createHash('md5');
crypto.createCipheriv('des', key, iv);
```

### ✅ Proper Key Management

```javascript
// ❌ Hardcoded keys
const key = 'my-secret-key-12345';

// ✅ Environment variables
const key = process.env.ENCRYPTION_KEY;

// ✅ Key derivation
const key = crypto.scryptSync(password, salt, 32);
```

### ✅ Use Authenticated Encryption

```javascript
// ✅ GCM mode (authenticated)
crypto.createCipheriv('aes-256-gcm', key, iv);

// ❌ ECB mode (insecure)
crypto.createCipheriv('aes-256-ecb', key, iv);
```

---

**পরবর্তী**: [Testing Fundamentals](../09-testing/36-testing-fundamentals.md)
