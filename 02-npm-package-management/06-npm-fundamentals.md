# ৬. NPM ফান্ডামেন্টাল

NPM (Node Package Manager) হল Node.js এর official package manager এবং বিশ্বের সবচেয়ে বড় software registry।

---

## বিষয়সূচি
- [NPM কী](#npm-কী)
- [package.json ফাইল](#packagejson-ফাইল)
- [npm init কমান্ড](#npm-init-কমান্ড)
- [লোকাল প্যাকেজ ইনস্টল](#লোকাল-প্যাকেজ-ইনস্টল)
- [গ্লোবাল প্যাকেজ ইনস্টল](#গ্লোবাল-প্যাকেজ-ইনস্টল)
- [package-lock.json](#package-lockjson)
- [node_modules ডিরেক্টরি](#node_modules-ডিরেক্টরি)
- [Semantic Versioning](#semantic-versioning-semver)
- [Version Ranges](#version-ranges-এবং-operators)
- [npm install vs npm ci](#npm-install-vs-npm-ci)

---

## NPM কী

### NPM হল:

1. **Package Manager**: JavaScript packages install এবং manage করে
2. **Registry**: ১০ লাখেরও বেশি packages এর registry ([npmjs.com](https://www.npmjs.com/))
3. **CLI Tool**: Command line interface Node.js এর সাথে আসে

### NPM এর কাজ:

✅ Packages install করা  
✅ Dependencies manage করা  
✅ Scripts run করা  
✅ Packages publish করা  
✅ Version manage করা  

### NPM Version চেক করুন:

```bash
npm --version
# Output: 10.x.x

npm -v
# Output: 10.x.x
```

### NPM Update করুন:

```bash
# Latest version
npm install -g npm@latest

# Specific version
npm install -g npm@10.2.0

# Check after update
npm --version
```

---

## package.json ফাইল

**package.json** হল Node.js project এর main configuration file।

### package.json এ কী থাকে:

- Project metadata (name, version, description)
- Dependencies list
- Scripts
- Author information
- License
- Repository link
- Configuration

### Manual তৈরি করা:

**package.json:**
```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "My awesome Node.js project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": ["nodejs", "npm"],
  "author": "Your Name",
  "license": "MIT"
}
```

### Fields বিস্তারিত:

#### Required Fields:

```json
{
  "name": "my-package",
  "version": "1.0.0"
}
```

#### Common Fields:

```json
{
  "name": "my-awesome-app",
  "version": "1.0.0",
  "description": "A brief description of the project",
  "main": "index.js",
  "type": "module",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest",
    "build": "babel src -d dist"
  },
  "keywords": ["node", "javascript", "api"],
  "author": "Your Name <email@example.com>",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/username/repo.git"
  },
  "bugs": {
    "url": "https://github.com/username/repo/issues"
  },
  "homepage": "https://github.com/username/repo#readme"
}
```

#### Dependencies Fields:

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "jest": "^29.7.0"
  },
  "peerDependencies": {
    "react": ">=16.8.0"
  },
  "optionalDependencies": {
    "fsevents": "^2.3.2"
  }
}
```

---

## npm init কমান্ড

`npm init` নতুন project setup করার জন্য ব্যবহৃত হয়।

### Interactive Mode:

```bash
# Step-by-step prompts
npm init

# Prompts:
# package name: (my-project)
# version: (1.0.0)
# description: My awesome project
# entry point: (index.js)
# test command:
# git repository:
# keywords:
# author: Your Name
# license: (ISC)
```

### Default Values (Quick):

```bash
# সব default values accept করে
npm init -y
# অথবা
npm init --yes
```

**Output (package.json):**
```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

### Custom Init:

```bash
# ES Module project
npm init -y
# Then manually add:
# "type": "module"

# TypeScript project
npm init -y
npm install --save-dev typescript @types/node
npx tsc --init
```

### npm init Shortcuts:

```bash
# Create React App
npm init react-app my-app

# Create Vite project
npm init vite@latest my-project

# Create Express app
npm init express-generator my-api

# Create Next.js app
npm init next-app my-next-app
```

---

## লোকাল প্যাকেজ ইনস্টল

Local packages project এর `node_modules/` এ install হয়।

### Install Package:

```bash
# Single package
npm install express

# Multiple packages
npm install express mongoose dotenv

# Short form
npm i express
```

### Save to dependencies:

```bash
# package.json এ "dependencies" তে যুক্ত হবে (default)
npm install express

# Explicitly save
npm install --save express
npm install -S express
```

### Save to devDependencies:

```bash
# Development dependencies (testing, building tools)
npm install --save-dev nodemon
npm install -D jest eslint prettier

# package.json এ "devDependencies" তে যুক্ত হবে
```

### Specific Version Install:

```bash
# Latest version
npm install express

# Specific version
npm install express@4.18.2

# Version range
npm install express@^4.18.0
npm install express@~4.18.0

# Latest minor/patch
npm install express@4.x
npm install express@4.18.x

# Tag-based
npm install express@latest
npm install express@next
```

### Install from Other Sources:

```bash
# GitHub
npm install username/repo

# Git URL
npm install git+https://github.com/user/repo.git

# Git branch
npm install git+https://github.com/user/repo.git#branch-name

# Local path
npm install ../local-package
npm install file:../local-package

# Tarball
npm install https://example.com/package.tgz
```

### Example Project Setup:

```bash
# Create project
mkdir my-express-app
cd my-express-app
npm init -y

# Install dependencies
npm install express dotenv

# Install dev dependencies
npm install -D nodemon

# Check package.json
cat package.json
```

**package.json:**
```json
{
  "name": "my-express-app",
  "version": "1.0.0",
  "dependencies": {
    "dotenv": "^16.3.1",
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

---

## গ্লোবাল প্যাকেজ ইনস্টল

Global packages system-wide install হয় এবং CLI tools হিসেবে ব্যবহৃত হয়।

### Install Globally:

```bash
# Global install
npm install -g package-name
npm install --global package-name

# Examples
npm install -g nodemon
npm install -g typescript
npm install -g create-react-app
npm install -g pm2
```

### Global Packages Location:

```bash
# Global packages কোথায় install হয়
npm root -g

# Linux/Mac: /usr/local/lib/node_modules
# Windows: C:\Users\Username\AppData\Roaming\npm\node_modules
```

### List Global Packages:

```bash
# সব global packages
npm list -g --depth=0

# Output:
# /usr/local/lib/node_modules
# ├── nodemon@3.0.1
# ├── npm@10.2.0
# └── typescript@5.2.2
```

### Uninstall Global Package:

```bash
npm uninstall -g package-name

# Example
npm uninstall -g nodemon
```

### Common Global Packages:

```bash
# Development tools
npm install -g nodemon          # Auto-restart on file changes
npm install -g typescript       # TypeScript compiler
npm install -g ts-node          # Run TypeScript directly

# Build tools
npm install -g webpack-cli
npm install -g vite

# Code quality
npm install -g eslint
npm install -g prettier

# Process management
npm install -g pm2

# Create apps
npm install -g create-react-app
npm install -g @angular/cli
npm install -g @vue/cli

# Utilities
npm install -g http-server      # Simple HTTP server
npm install -g json-server      # Fake REST API
npm install -g npm-check-updates # Check outdated packages
```

### ⚠️ Global vs Local:

**Global:**
- ✅ CLI tools
- ✅ Development utilities
- ❌ Project dependencies

**Local:**
- ✅ Project dependencies
- ✅ Consistent versions across team
- ✅ Easier to manage

---

## package-lock.json

**package-lock.json** exact versions এবং dependencies tree লক করে রাখে।

### কেন দরকার:

✅ **Consistent Installs**: একই versions সবসময়  
✅ **Faster Installs**: Pre-resolved dependency tree  
✅ **Security**: Known dependency versions  
✅ **Reproducible Builds**: Same code, same dependencies  

### Structure:

**package-lock.json:**
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "my-app",
      "version": "1.0.0",
      "dependencies": {
        "express": "^4.18.2"
      }
    },
    "node_modules/express": {
      "version": "4.18.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
      "integrity": "sha512-...",
      "dependencies": {
        "body-parser": "1.20.1",
        "cookie": "0.5.0"
      }
    }
  }
}
```

### কখন Generate হয়:

- `npm install` চালালে
- নতুন package install করলে
- Package update করলে
- Package remove করলে

### Best Practices:

✅ **Commit to Git**: package-lock.json commit করুন  
✅ **Don't Edit Manually**: Manual edit করবেন না  
✅ **Keep Updated**: packages update করলে lock file ও update হবে  

### Lock File Commands:

```bash
# Regenerate lock file
npm install

# Update lock file only (without installing)
npm install --package-lock-only

# Install from lock file
npm ci

# Show outdated dependencies
npm outdated
```

---

## node_modules ডিরেক্টরি

**node_modules/** folder এ সব installed packages থাকে।

### Structure:

```
my-project/
├── node_modules/
│   ├── express/
│   │   ├── index.js
│   │   ├── package.json
│   │   └── lib/
│   ├── mongoose/
│   ├── dotenv/
│   └── .bin/           # Executable scripts
│       ├── nodemon
│       └── jest
├── package.json
└── package-lock.json
```

### Size Warning:

⚠️ **node_modules/ অনেক বড় হতে পারে!**

```bash
# Check size
du -sh node_modules/
# Output: 200M-500M (typical)

# Count files
find node_modules/ -type f | wc -l
# Output: 10,000-50,000+ files
```

### .gitignore:

**Always add to .gitignore:**

```gitignore
# .gitignore
node_modules/
npm-debug.log
.env
```

### Why Not Commit?

❌ **Too Large**: Hundreds of MB  
❌ **Unnecessary**: Can be recreated from package.json  
❌ **Platform-specific**: Some packages vary by OS  

### Recreate node_modules:

```bash
# Delete and reinstall
rm -rf node_modules/
npm install

# Clean install
npm ci
```

### Flat vs Nested:

**Old npm (< v3):** Nested structure  
**Modern npm (>= v3):** Flat structure

```
# Modern (Flat)
node_modules/
├── express/
├── body-parser/      # express এর dependency, কিন্তু top-level
└── cookie/

# Old (Nested)
node_modules/
└── express/
    └── node_modules/
        ├── body-parser/
        └── cookie/
```

---

## Semantic Versioning (Semver)

NPM **Semantic Versioning** follow করে।

### Version Format:

```
MAJOR.MINOR.PATCH
  │     │     │
  │     │     └─── Bug fixes (backward compatible)
  │     └───────── New features (backward compatible)
  └─────────────── Breaking changes
```

### Examples:

```
1.0.0  →  1.0.1  (Patch: bug fix)
1.0.1  →  1.1.0  (Minor: new feature)
1.1.0  →  2.0.0  (Major: breaking change)
```

### Real Example:

```json
{
  "dependencies": {
    "express": "4.18.2"
  }
}
```

```
express@4.18.2
        │ │ │
        │ │ └─ PATCH: Bug fixes
        │ └─── MINOR: New features (backward compatible)
        └───── MAJOR: Breaking changes
```

### Version Lifecycle:

```
1.0.0 → 1.0.1 → 1.0.2 (Patches)
  ↓
1.1.0 → 1.1.1 → 1.1.2 (Minor + Patches)
  ↓
1.2.0 → 1.2.1
  ↓
2.0.0 (Breaking change!)
```

### Pre-release Versions:

```
1.0.0-alpha
1.0.0-alpha.1
1.0.0-beta
1.0.0-beta.1
1.0.0-rc.1 (release candidate)
1.0.0 (stable)
```

---

## Version Ranges এবং Operators

NPM version ranges দিয়ে flexible versioning করা যায়।

### Exact Version:

```json
{
  "dependencies": {
    "express": "4.18.2"
  }
}
```
- শুধুমাত্র **4.18.2** install হবে

### Caret (^) - Default:

```json
{
  "dependencies": {
    "express": "^4.18.2"
  }
}
```
- **Minor** এবং **Patch** updates allow করে
- **4.18.2** থেকে **4.x.x** (কিন্তু **5.0.0** নয়)
- Examples: `4.18.2`, `4.18.3`, `4.19.0`, `4.20.0`

### Tilde (~):

```json
{
  "dependencies": {
    "express": "~4.18.2"
  }
}
```
- শুধুমাত্র **Patch** updates allow করে
- **4.18.2** থেকে **4.18.x** (কিন্তু **4.19.0** নয়)
- Examples: `4.18.2`, `4.18.3`, `4.18.4`

### Greater Than/Less Than:

```json
{
  "dependencies": {
    "express": ">4.18.0",    // 4.18.0 এর বেশি
    "mongoose": ">=7.0.0",   // 7.0.0 বা বেশি
    "dotenv": "<17.0.0",     // 17.0.0 এর কম
    "axios": "<=1.5.0"       // 1.5.0 বা কম
  }
}
```

### Wildcard (x):

```json
{
  "dependencies": {
    "express": "4.x",        // 4.0.0 - 4.999.999
    "mongoose": "4.18.x",    // 4.18.0 - 4.18.999
    "axios": "*"             // যেকোনো version (not recommended!)
  }
}
```

### Range:

```json
{
  "dependencies": {
    "express": ">=4.18.0 <5.0.0",
    "mongoose": "7.0.0 - 7.5.0"
  }
}
```

### OR (||):

```json
{
  "dependencies": {
    "express": "4.x || 5.x"
  }
}
```

### Comparison Table:

| Range | Meaning | Example | Allows |
|-------|---------|---------|--------|
| `4.18.2` | Exact | 4.18.2 only | 4.18.2 |
| `^4.18.2` | Compatible | Minor & Patch | 4.18.2, 4.19.0, 4.20.0 (not 5.0.0) |
| `~4.18.2` | Approximately | Patch only | 4.18.2, 4.18.3 (not 4.19.0) |
| `4.x` | Major | Any minor/patch | 4.0.0, 4.18.2, 4.999.999 |
| `*` | Any | Any version | ⚠️ Not recommended |

### Best Practices:

✅ **Use caret (^)**: Default, safe minor updates  
✅ **Use tilde (~)**: Very strict, only patches  
✅ **Avoid wildcard (*)**: Too unpredictable  
✅ **Lock major versions**: Prevent breaking changes  

---

## npm install vs npm ci

### npm install:

```bash
npm install
npm i
```

**কাজ:**
- package.json থেকে dependencies install করে
- package-lock.json update করতে পারে
- node_modules/ update করে
- Development এ ব্যবহার করুন

**Use cases:**
✅ Local development  
✅ Adding new packages  
✅ Updating packages  

### npm ci:

```bash
npm ci
```

**কাজ:**
- package-lock.json থেকে exact versions install করে
- node_modules/ delete করে নতুন করে install করে
- package-lock.json modify করে না
- Production/CI এ ব্যবহার করুন

**Use cases:**
✅ CI/CD pipelines  
✅ Production builds  
✅ Clean installs  
✅ Reproducible builds  

### Comparison:

| Feature | npm install | npm ci |
|---------|-------------|--------|
| **Source** | package.json | package-lock.json |
| **Speed** | Slower | Faster |
| **Modifies lock** | Yes | No |
| **Existing node_modules** | Updates | Deletes & recreates |
| **Use case** | Development | Production/CI |
| **Lock file required** | No | Yes |

### Examples:

**Development:**
```bash
# Add new package
npm install express

# Install all
npm install

# Update package
npm update express
```

**Production/CI:**
```bash
# Clean install
npm ci

# In Dockerfile
RUN npm ci --only=production

# In GitHub Actions
- name: Install dependencies
  run: npm ci
```

### Performance:

```bash
# Slower (checks, updates)
time npm install
# ~30 seconds

# Faster (no checks, exact versions)
time npm ci
# ~15 seconds
```

---

## Common Mistakes & Fixes

### ❌ Mistake 1: Not Committing package-lock.json

```bash
# Bad
echo "package-lock.json" >> .gitignore
```

**✅ Fix:**
```bash
# Good - commit lock file
git add package-lock.json
git commit -m "Add package-lock.json"
```

### ❌ Mistake 2: Committing node_modules/

```bash
# Bad - commits hundreds of MB
git add .
git commit -m "Initial commit"
```

**✅ Fix:**
```gitignore
# .gitignore
node_modules/
```

### ❌ Mistake 3: Using npm install in CI/CD

```yaml
# Bad - in CI/CD
- run: npm install
```

**✅ Fix:**
```yaml
# Good - in CI/CD
- run: npm ci
```

### ❌ Mistake 4: Installing Everything Globally

```bash
# Bad
npm install -g express mongoose axios
```

**✅ Fix:**
```bash
# Good - local install
npm install express mongoose axios
```

### ❌ Mistake 5: Not Specifying Version

```json
{
  "dependencies": {
    "express": "*"
  }
}
```

**✅ Fix:**
```json
{
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

---

## Recommended Folder Structure

```
my-project/
├── node_modules/           # Git ignored
├── src/
│   ├── index.js
│   └── utils/
├── tests/
├── .env                    # Git ignored
├── .gitignore
├── package.json           # Committed
├── package-lock.json      # Committed
└── README.md
```

**.gitignore:**
```gitignore
# Dependencies
node_modules/

# Environment
.env
.env.local
.env.*.local

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo
```

---

## Quick Reference

```bash
# Init
npm init -y

# Install
npm install package-name
npm install -D package-name
npm install -g package-name

# Uninstall
npm uninstall package-name
npm uninstall -D package-name
npm uninstall -g package-name

# Update
npm update
npm update package-name

# List
npm list
npm list -g --depth=0

# Info
npm info package-name
npm view package-name versions

# Clean
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# CI
npm ci
```

---

## References

- [NPM Documentation](https://docs.npmjs.com/)
- [package.json Reference](https://docs.npmjs.com/cli/v10/configuring-npm/package-json)
- [Semantic Versioning](https://semver.org/)
- [NPM Registry](https://www.npmjs.com/)

---

## পরবর্তী পাঠ

এখন আমরা NPM commands এবং scripts বিস্তারিত শিখব।

**Next**: [৭. NPM কমান্ড এবং Scripts](./07-npm-commands-scripts.md)
