# ৭. NPM কমান্ড এবং Scripts

এই পাঠে আমরা NPM এর বিভিন্ন commands এবং package.json scripts শিখব।

---

## বিষয়সূচি
- [npm install এর বিভিন্ন রূপ](#npm-install-এর-বিভিন্ন-রূপ)
- [npm update কমান্ড](#npm-update-কমান্ড)
- [npm uninstall কমান্ড](#npm-uninstall-কমান্ড)
- [npm list কমান্ড](#npm-list-কমান্ড)
- [npm outdated কমান্ড](#npm-outdated-কমান্ড)
- [npm audit](#npm-audit-for-security)
- [npm Scripts](#npm-scripts)
- [Pre এবং Post Scripts](#pre-এবং-post-scripts)
- [npm run](#npm-run-দিয়ে-scripts-চালানো)
- [node --run (Node.js 22+)](#node---run-nodejs-22)

---

## npm install এর বিভিন্ন রূপ

### Basic Install:

```bash
# Install all dependencies from package.json
npm install
npm i

# Install specific package
npm install express
npm i express

# Multiple packages
npm install express mongoose dotenv
```

### Save Options:

```bash
# Save to dependencies (default)
npm install express
npm install --save express
npm install -S express

# Save to devDependencies
npm install --save-dev nodemon
npm install -D nodemon

# Save to optionalDependencies
npm install --save-optional fsevents
npm install -O fsevents

# Don't save to package.json
npm install --no-save express
```

### Production Install:

```bash
# Install only dependencies (not devDependencies)
npm install --production
npm install --only=production

# Environment variable
NODE_ENV=production npm install
```

### Force Install:

```bash
# Force reinstall
npm install --force
npm install -f

# Ignore scripts
npm install --ignore-scripts

# Dry run (don't actually install)
npm install --dry-run
```

### Install from Different Sources:

```bash
# NPM registry (default)
npm install express

# GitHub
npm install username/repo
npm install github:username/repo

# Git URL
npm install git+https://github.com/user/repo.git
npm install git+ssh://git@github.com:user/repo.git

# Git branch/tag/commit
npm install user/repo#branch-name
npm install user/repo#v1.2.3
npm install user/repo#commit-hash

# Local path
npm install ../my-package
npm install file:../my-package

# Tarball URL
npm install https://example.com/package.tgz

# Local tarball
npm install ./package.tgz
```

### Specific Version:

```bash
# Latest
npm install express@latest

# Specific version
npm install express@4.18.2

# Version range
npm install express@^4.18.0
npm install express@~4.18.0
npm install express@">=4.0.0 <5.0.0"

# Tag
npm install express@next
npm install express@beta
```

---

## npm update কমান্ড

`npm update` packages এর নতুন version install করে।

### Update All:

```bash
# Update all packages
npm update

# Update with latest
npm update --latest
```

### Update Specific Package:

```bash
# Update one package
npm update express

# Update multiple packages
npm update express mongoose dotenv
```

### Update Global Packages:

```bash
# Update global package
npm update -g package-name

# Update all global packages
npm update -g
```

### Check Before Update:

```bash
# See what will be updated
npm outdated

# Output:
# Package    Current  Wanted  Latest  Location
# express    4.18.0   4.18.2  4.18.2  node_modules/express
# mongoose   7.0.0    7.5.0   7.6.0   node_modules/mongoose
```

### Update to Latest (Breaking Semver):

```bash
# Update to absolute latest (may break)
npm install express@latest

# Or use npm-check-updates
npx npm-check-updates -u
npm install
```

### Example:

**Before:**
```json
{
  "dependencies": {
    "express": "^4.18.0",
    "mongoose": "^7.0.0"
  }
}
```

```bash
npm update
```

**After:**
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0"
  }
}
```

---

## npm uninstall কমান্ড

`npm uninstall` packages remove করে।

### Uninstall Local Package:

```bash
# Uninstall package
npm uninstall express
npm un express
npm remove express
npm rm express

# Multiple packages
npm uninstall express mongoose dotenv

# Uninstall and remove from package.json
npm uninstall express --save
npm uninstall express -S

# Uninstall from devDependencies
npm uninstall nodemon --save-dev
npm uninstall nodemon -D
```

### Uninstall Global Package:

```bash
# Uninstall global package
npm uninstall -g package-name

# Examples
npm uninstall -g nodemon
npm uninstall -g typescript
```

### Uninstall All:

```bash
# Remove all node_modules
rm -rf node_modules/

# Reinstall from package.json
npm install
```

---

## npm list কমান্ড

`npm list` installed packages দেখায়।

### List All:

```bash
# List all packages (tree)
npm list
npm ls

# Output:
# my-project@1.0.0
# ├── express@4.18.2
# │ ├── body-parser@1.20.1
# │ └── cookie@0.5.0
# └── mongoose@7.5.0
```

### Depth Control:

```bash
# Top-level only
npm list --depth=0

# Output:
# my-project@1.0.0
# ├── express@4.18.2
# └── mongoose@7.5.0

# Two levels
npm list --depth=1

# All levels (default)
npm list --depth=Infinity
```

### Specific Package:

```bash
# Show specific package
npm list express

# Output:
# my-project@1.0.0
# └── express@4.18.2
```

### Production Only:

```bash
# List only dependencies (not devDependencies)
npm list --production
npm list --only=prod
```

### Development Only:

```bash
# List only devDependencies
npm list --dev
npm list --only=dev
```

### Global Packages:

```bash
# List global packages
npm list -g --depth=0

# Output:
# /usr/local/lib/node_modules
# ├── nodemon@3.0.1
# ├── npm@10.2.0
# └── typescript@5.2.2
```

### JSON Output:

```bash
# JSON format
npm list --json

# Parseable format
npm list --parseable

# Long format (with descriptions)
npm list --long
```

---

## npm outdated কমান্ড

`npm outdated` outdated packages চেক করে।

### Check Outdated:

```bash
npm outdated
```

**Output:**
```
Package    Current  Wanted  Latest  Location
express    4.18.0   4.18.2  4.18.2  node_modules/express
mongoose   7.0.0    7.5.0   7.6.0   node_modules/mongoose
dotenv     16.0.0   16.3.1  16.3.1  node_modules/dotenv
```

### Columns Explained:

- **Current**: Currently installed version
- **Wanted**: Maximum version satisfying semver in package.json
- **Latest**: Latest version in registry
- **Location**: Package location

### Examples:

```
Current: 4.18.0
Wanted:  4.18.2  (package.json এ ^4.18.0 আছে)
Latest:  4.18.2
→ npm update করলে 4.18.2 install হবে

Current: 7.0.0
Wanted:  7.5.0  (package.json এ ^7.0.0 আছে)
Latest:  7.6.0  (Breaking change, ^7.0.0 satisfy করে না)
→ npm update করলে 7.5.0 install হবে
→ Manual update করতে হবে 7.6.0 এ
```

### Global Outdated:

```bash
# Check global packages
npm outdated -g --depth=0
```

### Update Outdated:

```bash
# Update to "Wanted" versions
npm update

# Update to "Latest" versions
npm install package-name@latest

# Or use npm-check-updates
npx npm-check-updates
npx npm-check-updates -u  # Update package.json
npm install
```

---

## npm audit for Security

`npm audit` security vulnerabilities চেক করে।

### Run Audit:

```bash
# Check vulnerabilities
npm audit

# Output:
# found 5 vulnerabilities (2 moderate, 3 high)
#   run `npm audit fix` to fix them, or `npm audit` for details
```

### Detailed Report:

```bash
# Full report
npm audit

# JSON format
npm audit --json

# Output example:
# ┌───────────────┬──────────────────────────────────────────────────────┐
# │ High          │ Regular Expression Denial of Service                 │
# ├───────────────┼──────────────────────────────────────────────────────┤
# │ Package       │ semver                                               │
# ├───────────────┼──────────────────────────────────────────────────────┤
# │ Patched in    │ >=7.5.2                                             │
# ├───────────────┼──────────────────────────────────────────────────────┤
# │ Dependency of │ express                                              │
# ├───────────────┼──────────────────────────────────────────────────────┤
# │ Path          │ express > semver                                     │
# └───────────────┴──────────────────────────────────────────────────────┘
```

### Fix Vulnerabilities:

```bash
# Auto fix (safe updates)
npm audit fix

# Force fix (may cause breaking changes)
npm audit fix --force

# Dry run (see what would be fixed)
npm audit fix --dry-run
```

### Severity Levels:

```bash
# Show only specific severity
npm audit --audit-level=moderate
npm audit --audit-level=high
npm audit --audit-level=critical

# Production only
npm audit --production
```

### Ignore Audit:

```bash
# Skip audit during install
npm install --no-audit

# Set in .npmrc
audit=false
```

### Example Fix:

```bash
$ npm audit
found 3 vulnerabilities (1 moderate, 2 high)

$ npm audit fix
fixed 2 of 3 vulnerabilities
1 vulnerability requires manual review

$ npm audit fix --force
fixed 3 of 3 vulnerabilities (may have breaking changes)
```

---

## npm Scripts

**npm scripts** custom commands define করার জন্য ব্যবহৃত হয়।

### Basic Scripts:

**package.json:**
```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest",
    "build": "babel src -d dist"
  }
}
```

**Run:**
```bash
npm start        # Special: no "run" needed
npm run dev
npm run test     # Or: npm test (alias)
npm run build
```

### Common Scripts:

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "build": "babel src -d dist",
    "build:prod": "NODE_ENV=production babel src -d dist",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "clean": "rm -rf dist",
    "deploy": "npm run build && npm run deploy:prod"
  }
}
```

### Environment Variables in Scripts:

```json
{
  "scripts": {
    "start": "node index.js",
    "start:dev": "NODE_ENV=development node index.js",
    "start:prod": "NODE_ENV=production node index.js",
    "db:migrate": "DB_HOST=localhost node migrate.js"
  }
}
```

### Cross-platform Scripts:

Windows এ environment variables আলাদা। **cross-env** use করুন:

```bash
npm install --save-dev cross-env
```

```json
{
  "scripts": {
    "start": "cross-env NODE_ENV=production node index.js"
  }
}
```

### Chaining Commands:

```json
{
  "scripts": {
    "clean": "rm -rf dist",
    "build": "babel src -d dist",
    "build:clean": "npm run clean && npm run build",
    
    "test": "jest",
    "lint": "eslint .",
    "check": "npm run lint && npm run test",
    
    "deploy": "npm run build && npm run test && node deploy.js"
  }
}
```

### Parallel Execution:

```bash
# Install npm-run-all
npm install --save-dev npm-run-all
```

```json
{
  "scripts": {
    "watch:js": "babel src -d dist --watch",
    "watch:css": "sass src:dist --watch",
    "watch": "npm-run-all --parallel watch:*",
    
    "test:unit": "jest unit",
    "test:integration": "jest integration",
    "test:all": "npm-run-all test:*"
  }
}
```

### Passing Arguments:

```bash
# Pass arguments to script
npm run test -- --verbose
npm run build -- --watch
```

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

```bash
# Runs: jest --verbose
npm run test -- --verbose

# Runs: jest --watch --coverage
npm run test -- --watch --coverage
```

### Scripts with npm bin:

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "test": "jest"
  },
  "devDependencies": {
    "eslint": "^8.50.0",
    "prettier": "^3.0.3",
    "typescript": "^5.2.2",
    "jest": "^29.7.0"
  }
}
```

Node.js automatically `node_modules/.bin/` কে PATH এ add করে।

---

## Pre এবং Post Scripts

NPM automatically pre/post scripts চালায়।

### Pre Scripts:

```json
{
  "scripts": {
    "pretest": "echo Running pre-test setup",
    "test": "jest",
    "posttest": "echo Test completed"
  }
}
```

```bash
$ npm test
# Output:
# > pretest
# Running pre-test setup
# > test
# (jest runs)
# > posttest
# Test completed
```

### Common Pre/Post Scripts:

```json
{
  "scripts": {
    "prebuild": "npm run clean",
    "build": "babel src -d dist",
    "postbuild": "npm run copy-assets",
    
    "prestart": "npm run build",
    "start": "node dist/index.js",
    
    "pretest": "npm run lint",
    "test": "jest",
    "posttest": "npm run coverage",
    
    "prepublishOnly": "npm run build && npm test",
    "postinstall": "node scripts/setup.js"
  }
}
```

### Lifecycle Scripts:

```json
{
  "scripts": {
    "prepare": "husky install",
    "prepublishOnly": "npm test",
    "preversion": "npm test",
    "version": "npm run build",
    "postversion": "git push && git push --tags"
  }
}
```

### Disable Pre/Post:

```bash
# Skip pre/post scripts
npm run build --ignore-scripts

# Skip specific
npm run build --no-optional
```

---

## npm run দিয়ে Scripts চালানো

### Basic Usage:

```bash
# Run script
npm run script-name
npm run-script script-name

# Examples
npm run dev
npm run build
npm run test
```

### Special Scripts (No "run" Needed):

```bash
# These don't need "run"
npm start       # npm run start
npm test        # npm run test
npm stop        # npm run stop
npm restart     # npm run restart
```

### List All Scripts:

```bash
# List available scripts
npm run

# Output:
# Lifecycle scripts included in my-project:
#   test
#     jest
#   start
#     node index.js
#
# available via `npm run-script`:
#   dev
#     nodemon index.js
#   build
#     babel src -d dist
```

### Run with Options:

```bash
# Pass options
npm run test -- --watch
npm run build -- --production

# Multiple options
npm run test -- --watch --verbose --coverage
```

### Silent Mode:

```bash
# Suppress npm output
npm run build --silent
npm run build -s

# Only show script output
npm run build 2>/dev/null
```

---

## node --run (Node.js 22+)

**Node.js 22** থেকে `node --run` command available (stable in Node.js 23)।

### Basic Usage:

```bash
# Instead of: npm run dev
node --run dev

# Instead of: npm run build
node --run build

# Instead of: npm test
node --run test
```

### Advantages:

✅ **Faster**: NPM overhead নেই  
✅ **Simpler**: Direct Node.js command  
✅ **No npm needed**: যদি npm broken থাকে  

### Example:

**package.json:**
```json
{
  "scripts": {
    "dev": "nodemon index.js",
    "build": "babel src -d dist",
    "test": "jest"
  }
}
```

```bash
# Old way
npm run dev

# New way (Node.js 22+)
node --run dev
```

### Compatibility:

```bash
# Node.js 22+
node --run dev

# Older Node.js
npm run dev
```

### Limitations:

⚠️ Pre/post scripts may not work  
⚠️ Some npm-specific features missing  
⚠️ Still experimental in Node.js 22  

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Using npm start for Custom Scripts

```bash
# ❌ Wrong
npm start dev
```

**✅ Fix:**
```bash
# ✅ Correct
npm run dev
```

### ❌ Mistake 2: Forgetting -- for Arguments

```bash
# ❌ Wrong (npm tries to interpret --watch)
npm run test --watch
```

**✅ Fix:**
```bash
# ✅ Correct
npm run test -- --watch
```

### ❌ Mistake 3: Platform-specific Commands

```json
{
  "scripts": {
    "clean": "rm -rf dist"
  }
}
```
❌ Windows এ কাজ করবে না!

**✅ Fix:**
```bash
npm install --save-dev rimraf
```

```json
{
  "scripts": {
    "clean": "rimraf dist"
  }
}
```

### ❌ Mistake 4: Not Quoting Complex Commands

```json
{
  "scripts": {
    "build": "NODE_ENV=production && babel src -d dist"
  }
}
```

**✅ Fix:**
```json
{
  "scripts": {
    "build": "cross-env NODE_ENV=production babel src -d dist"
  }
}
```

---

## Recommended Scripts

```json
{
  "scripts": {
    "start": "node dist/index.js",
    "dev": "nodemon src/index.js",
    
    "build": "babel src -d dist",
    "build:watch": "babel src -d dist --watch",
    "build:prod": "cross-env NODE_ENV=production npm run build",
    
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    
    "format": "prettier --write src",
    "format:check": "prettier --check src",
    
    "typecheck": "tsc --noEmit",
    
    "clean": "rimraf dist",
    
    "prepare": "husky install",
    "prepublishOnly": "npm run build && npm test"
  }
}
```

---

## References

- [npm-install](https://docs.npmjs.com/cli/v10/commands/npm-install)
- [npm-scripts](https://docs.npmjs.com/cli/v10/using-npm/scripts)
- [npm-audit](https://docs.npmjs.com/cli/v10/commands/npm-audit)
- [package.json scripts](https://docs.npmjs.com/cli/v10/configuring-npm/package-json#scripts)

---

## পরবর্তী পাঠ

এখন আমরা Advanced Package Management শিখব।

**Next**: [৮. Advanced Package Management](./08-advanced-package-management.md)
