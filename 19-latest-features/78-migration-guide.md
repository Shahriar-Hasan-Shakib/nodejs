# Migration Guide
> Upgrading to latest Node.js versions

## সূচিপত্র
- [Version Compatibility](#compatibility)
- [CommonJS to ESM](#commonjs-to-esm)
- [Deprecated APIs](#deprecated-apis)
- [Breaking Changes](#breaking-changes)
- [Best Practices](#best-practices)

---

## Compatibility

### Node.js Version Timeline

| Version | Release | LTS Start | EOL |
|---------|---------|-----------|-----|
| Node.js 18 | Apr 2022 | Oct 2022 | Apr 2025 |
| Node.js 20 | Apr 2023 | Oct 2023 | Apr 2026 |
| Node.js 22 | Apr 2024 | Oct 2024 | Apr 2027 |
| Node.js 23 | Oct 2024 | - | Jun 2025 |

---

## CommonJS to ESM

### Step-by-Step Migration

**1. Update package.json**

```json
{
  "type": "module"
}
```

**2. Change Syntax**

```javascript
// ❌ CommonJS
const express = require('express');
module.exports = app;

// ✅ ESM
import express from 'express';
export default app;
```

**3. File Extensions**

```javascript
// Use .js for ESM (with "type": "module")
// Use .mjs for ESM (without "type": "module")
// Use .cjs for CommonJS

import config from './config.js'; // Extension required
```

**4. __dirname and __filename**

```javascript
// ❌ Not available in ESM
console.log(__dirname);

// ✅ ESM equivalent
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

**5. Dynamic Imports**

```javascript
// CommonJS (synchronous)
const module = require('./module');

// ESM (asynchronous)
const module = await import('./module.js');
```

---

## Deprecated APIs

### Node.js 18+

```javascript
// ❌ Deprecated: url.parse()
const url = require('url').parse('http://example.com');

// ✅ Use: new URL()
const url = new URL('http://example.com');

// ❌ Deprecated: Buffer() constructor
const buf = new Buffer('data');

// ✅ Use: Buffer.from()
const buf = Buffer.from('data');
```

### Node.js 20+

```javascript
// ❌ Deprecated: crypto.DEFAULT_ENCODING
crypto.DEFAULT_ENCODING = 'hex';

// ✅ Specify encoding explicitly
crypto.createHash('sha256').update('data').digest('hex');
```

---

## Breaking Changes

### Node.js 22

**1. require() for ESM**
- Now supports importing ESM from CommonJS

**2. Permission Model**
- New security model (opt-in)

**3. Test Runner**
- Now stable (no `--experimental-test`)

### Node.js 23

**1. V8 12.8**
- Some V8 API changes

**2. Type Stripping**
- Experimental TypeScript support

---

## Best Practices

### 1. Use LTS Versions in Production

```bash
# Install Node.js 22 LTS
nvm install 22
nvm use 22
```

### 2. Test Before Upgrading

```bash
# Test with new version
nvm use 22
npm test
npm run build
```

### 3. Update Dependencies

```bash
# Check for outdated packages
npm outdated

# Update dependencies
npm update

# Check for breaking changes
npx npm-check-updates
```

### 4. Use .nvmrc

```bash
# .nvmrc
22
```

```bash
# Auto-use correct version
nvm use
```

### 5. CI/CD Updates

```yaml
# GitHub Actions
jobs:
  test:
    strategy:
      matrix:
        node-version: [18.x, 20.x, 22.x]
    steps:
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
```

---

## Migration Checklist

✅ Update Node.js version
✅ Update package.json engines field
✅ Update dependencies
✅ Fix deprecated API usage
✅ Test all features
✅ Update CI/CD pipelines
✅ Update documentation
✅ Train team on new features

---

**পরবর্তী**: [Essential Packages](../appendix/a-essential-packages.md)
