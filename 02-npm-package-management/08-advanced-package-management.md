# ৮. Advanced Package Management

এই পাঠে আমরা NPM এর advanced features এবং package management এর বিস্তারিত শিখব।

---

## বিষয়সূচি
- [Dependencies বনাম DevDependencies](#dependencies-বনাম-devdependencies)
- [peerDependencies](#peerdependencies)
- [optionalDependencies](#optionaldependencies)
- [NPM Workspaces (Monorepos)](#npm-workspaces-monorepos)
- [NPM Packages প্রকাশ করা](#npm-packages-প্রকাশ-করা)
- [Private NPM Packages](#private-npm-packages)
- [NPM Organizations](#npm-organizations)
- [.npmrc কনফিগারেশন](#npmrc-কনফিগারেশন)
- [.npmignore ফাইল](#npmignore-ফাইল)
- [বিকল্প Package Managers](#বিকল্প-package-managers)

---

## Dependencies বনাম DevDependencies

### Dependencies

**Production** এ যেসব packages দরকার।

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "dotenv": "^16.3.1",
    "axios": "^1.5.0"
  }
}
```

**Install করুন:**
```bash
npm install express mongoose dotenv axios
npm install --save express  # Same as above
npm install -S express       # Short form
```

**কখন ব্যবহার করবেন:**
- Runtime এ দরকার
- Production server এ চালাতে হবে
- Application logic এর অংশ

**Examples:**
- `express` - Web framework
- `mongoose` - Database ORM
- `axios` - HTTP client
- `dotenv` - Environment variables
- `bcrypt` - Password hashing
- `jsonwebtoken` - JWT tokens

---

### DevDependencies

**Development** এ যেসব packages দরকার, production এ না।

```json
{
  "devDependencies": {
    "nodemon": "^3.0.1",
    "jest": "^29.7.0",
    "eslint": "^8.50.0",
    "prettier": "^3.0.3",
    "typescript": "^5.2.2",
    "@types/node": "^20.8.0"
  }
}
```

**Install করুন:**
```bash
npm install --save-dev nodemon jest eslint
npm install -D nodemon jest eslint  # Short form
```

**কখন ব্যবহার করবেন:**
- Development tools
- Testing frameworks
- Build tools
- Code linting/formatting
- Type definitions

**Examples:**
- `nodemon` - Auto-restart development server
- `jest` - Testing framework
- `eslint` - Code linter
- `prettier` - Code formatter
- `typescript` - TypeScript compiler
- `@types/*` - TypeScript type definitions
- `webpack` - Module bundler
- `babel` - JavaScript compiler

---

### Production Install

Production এ শুধু dependencies install করুন:

```bash
# Only dependencies, skip devDependencies
npm install --production
npm install --only=production

# Set NODE_ENV
NODE_ENV=production npm install
```

**package.json:**
```json
{
  "scripts": {
    "install:prod": "npm install --only=production"
  }
}
```

---

### Comparison Table

| Feature | dependencies | devDependencies |
|---------|-------------|-----------------|
| **Production** | ✅ Installed | ❌ Not installed |
| **Development** | ✅ Installed | ✅ Installed |
| **Runtime needed** | ✅ Yes | ❌ No |
| **Build/Test only** | ❌ No | ✅ Yes |
| **Bundle size** | Affects | Doesn't affect |

---

## peerDependencies

**peerDependencies** হল dependencies যা hosting package এর সাথে compatible হতে হবে।

### কখন ব্যবহার করবেন:

✅ **Plugin/Extension তৈরি করার সময়**  
✅ **Library যা অন্য library এর সাথে কাজ করে**  
✅ **Framework-specific packages**  

### Example - React Component Library:

**package.json:**
```json
{
  "name": "my-react-components",
  "version": "1.0.0",
  "peerDependencies": {
    "react": ">=16.8.0",
    "react-dom": ">=16.8.0"
  },
  "devDependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
```

**Meaning:**
- আপনার package React ১৬.৮.০ বা তার উপরে compatible
- User এর project এ React থাকতে হবে
- আপনার package নিজে React install করবে না

### Example - Express Middleware:

```json
{
  "name": "express-custom-middleware",
  "version": "1.0.0",
  "peerDependencies": {
    "express": "^4.0.0 || ^5.0.0"
  }
}
```

### Install করলে Warning:

```bash
npm install my-react-components

# Output:
# npm WARN my-react-components@1.0.0 requires a peer of react@>=16.8.0
# but none is installed. You must install peer dependencies yourself.
```

### Fix করুন:

```bash
# Install peer dependencies manually
npm install react react-dom
```

---

## optionalDependencies

**optionalDependencies** হল dependencies যা fail হলেও installation continue হবে।

### কখন ব্যবহার করবেন:

✅ Platform-specific packages  
✅ Performance enhancements (optional)  
✅ Fallback functionality  

### Example:

**package.json:**
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2"
  },
  "optionalDependencies": {
    "fsevents": "^2.3.2",
    "canvas": "^2.11.2"
  }
}
```

**fsevents** - macOS file watching (শুধু macOS এ কাজ করে)  
**canvas** - Native canvas module (install fail হতে পারে)

### Code এ Handle করুন:

```javascript
// app.js

// Optional dependency চেক করুন
let fsevents;
try {
  fsevents = require('fsevents');
  console.log('fsevents loaded (macOS)');
} catch (err) {
  console.log('fsevents not available (not macOS)');
  // Fallback to alternative
}

// Optional canvas
let canvas;
try {
  canvas = require('canvas');
  console.log('Canvas module available');
} catch (err) {
  console.log('Canvas not available, using fallback');
  // Use alternative rendering
}
```

### Install করুন:

```bash
# Install with optionalDependencies (default)
npm install

# Skip optionalDependencies
npm install --no-optional
```

---

## NPM Workspaces (Monorepos)

**Workspaces** একাধিক packages একসাথে manage করার জন্য (Monorepo)।

### Setup করুন:

**Root package.json:**
```json
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "packages/*"
  ]
}
```

**Folder Structure:**
```
my-monorepo/
├── package.json
├── package-lock.json
├── node_modules/
└── packages/
    ├── app/
    │   ├── package.json
    │   └── index.js
    ├── shared/
    │   ├── package.json
    │   └── utils.js
    └── api/
        ├── package.json
        └── server.js
```

### Individual Package Setup:

**packages/shared/package.json:**
```json
{
  "name": "@myorg/shared",
  "version": "1.0.0",
  "main": "utils.js"
}
```

**packages/app/package.json:**
```json
{
  "name": "@myorg/app",
  "version": "1.0.0",
  "dependencies": {
    "@myorg/shared": "1.0.0",
    "express": "^4.18.2"
  }
}
```

**packages/api/package.json:**
```json
{
  "name": "@myorg/api",
  "version": "1.0.0",
  "dependencies": {
    "@myorg/shared": "1.0.0",
    "express": "^4.18.2"
  }
}
```

### Install All Workspaces:

```bash
# Root directory থেকে চালান
npm install

# সব workspaces এর dependencies install হবে
# Shared dependencies একবার install হবে
```

### Workspace Commands:

```bash
# Specific workspace এ command চালান
npm run build --workspace=packages/app
npm run build -w packages/app

# All workspaces এ command
npm run test --workspaces

# Multiple workspaces
npm run build -w packages/app -w packages/api
```

### Add Dependency to Workspace:

```bash
# Specific workspace এ dependency add করুন
npm install axios --workspace=packages/app
npm install axios -w packages/app
```

### Use Shared Package:

**packages/shared/utils.js:**
```javascript
// Shared utility functions
export function formatDate(date) {
  return date.toLocaleDateString();
}

export function capitalize(str) {
  return str.charAt(0).toUpperCase() + str.slice(1);
}
```

**packages/app/index.js:**
```javascript
// Import from shared workspace
import { formatDate, capitalize } from '@myorg/shared';

const now = new Date();
console.log('Today:', formatDate(now));
console.log('Name:', capitalize('alice'));
```

### Benefits:

✅ **Code Sharing**: Packages সহজে share করা যায়  
✅ **Dependency Management**: Centralized dependencies  
✅ **Version Control**: একসাথে versioning  
✅ **Build Optimization**: Shared build process  

---

## NPM Packages প্রকাশ করা

### Preparation:

#### 1. NPM Account তৈরি করুন:

```bash
# NPM registry তে signup
# Visit: https://www.npmjs.com/signup

# CLI থেকে login
npm login

# Enter credentials:
# Username: your-username
# Password: your-password
# Email: your@email.com
```

#### 2. Package তৈরি করুন:

**package.json:**
```json
{
  "name": "my-awesome-package",
  "version": "1.0.0",
  "description": "An awesome Node.js package",
  "main": "index.js",
  "scripts": {
    "test": "jest"
  },
  "keywords": ["nodejs", "utility", "helper"],
  "author": "Your Name <your@email.com>",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/username/my-awesome-package"
  },
  "bugs": {
    "url": "https://github.com/username/my-awesome-package/issues"
  },
  "homepage": "https://github.com/username/my-awesome-package#readme"
}
```

#### 3. README.md তৈরি করুন:

**README.md:**
```markdown
# My Awesome Package

A brief description of your package.

## Installation

\`\`\`bash
npm install my-awesome-package
\`\`\`

## Usage

\`\`\`javascript
import myPackage from 'my-awesome-package';

myPackage.doSomething();
\`\`\`

## API

### `doSomething()`

Description of the function.

## License

MIT
```

#### 4. .npmignore তৈরি করুন:

**.npmignore:**
```
# Development files
node_modules/
.git/
.github/
tests/
examples/
docs/

# Config files
.eslintrc.js
.prettierrc
jest.config.js
tsconfig.json

# IDE
.vscode/
.idea/

# Misc
*.log
.DS_Store
```

### Publish করুন:

```bash
# First publish
npm publish

# Specific tag
npm publish --tag beta

# Public package (if scoped)
npm publish --access public
```

### Version Update করুন:

```bash
# Patch version (1.0.0 → 1.0.1)
npm version patch

# Minor version (1.0.0 → 1.1.0)
npm version minor

# Major version (1.0.0 → 2.0.0)
npm version major

# Publish new version
npm publish
```

### Unpublish করুন:

```bash
# Specific version unpublish
npm unpublish my-package@1.0.0

# Complete package unpublish (within 72 hours)
npm unpublish my-package --force

# ⚠️ Unpublish সতর্কতার সাথে করুন!
```

---

## Private NPM Packages

### Private Packages কেন:

✅ Company internal packages  
✅ Proprietary code  
✅ Not ready for public release  

### Method 1: Scoped Packages

**package.json:**
```json
{
  "name": "@mycompany/private-package",
  "version": "1.0.0",
  "private": true
}
```

**Publish:**
```bash
# Private package publish করুন
npm publish --access restricted

# NPM Pro/Teams account দরকার
```

### Method 2: Private Registry

**Configure private registry:**

**.npmrc:**
```
registry=https://registry.company.com/
//registry.company.com/:_authToken=YOUR_TOKEN
```

**Publish to private registry:**
```bash
npm publish --registry=https://registry.company.com/
```

### Method 3: Git Dependencies

**package.json:**
```json
{
  "dependencies": {
    "my-private-package": "git+ssh://git@github.com:company/private-repo.git#v1.0.0"
  }
}
```

### Method 4: Local Path

**package.json:**
```json
{
  "dependencies": {
    "my-private-package": "file:../my-private-package"
  }
}
```

---

## NPM Organizations

**Organizations** team collaboration এর জন্য।

### Create Organization:

```bash
# Visit: https://www.npmjs.com/org/create
# Or CLI:
npm org create my-org
```

### Organization Packages:

**package.json:**
```json
{
  "name": "@my-org/package-name",
  "version": "1.0.0"
}
```

### Add Team Members:

```bash
# Add member to organization
npm team add my-org:developers username

# Create team
npm team create my-org:developers

# List teams
npm team ls my-org
```

### Publish to Organization:

```bash
# Public package
npm publish --access public

# Private package (requires paid plan)
npm publish --access restricted
```

---

## .npmrc কনফিগারেশন

**.npmrc** হল NPM configuration file।

### Locations:

1. **Per-project**: `/path/to/project/.npmrc`
2. **Per-user**: `~/.npmrc`
3. **Global**: `/usr/local/etc/npmrc`
4. **Built-in**: `/path/to/npm/npmrc`

### Common Configurations:

**Project .npmrc:**
```ini
# Registry
registry=https://registry.npmjs.org/

# Save exact versions
save-exact=true

# Auto save dependencies
save=true

# Install depth
depth=0

# Audit level
audit-level=moderate

# Fund message
fund=false

# Progress bar
progress=false

# Log level
loglevel=error

# Cache directory
cache=/path/to/cache

# Prefix for global installs
prefix=/usr/local
```

### Authentication:

**.npmrc:**
```ini
# NPM token
//registry.npmjs.org/:_authToken=${NPM_TOKEN}

# Private registry
@mycompany:registry=https://npm.company.com/
//npm.company.com/:_authToken=${PRIVATE_TOKEN}
```

### Environment Variables:

```bash
# Set token in environment
export NPM_TOKEN=your-npm-token

# Use in .npmrc
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

### Scoped Registry:

**.npmrc:**
```ini
# Default registry
registry=https://registry.npmjs.org/

# Scoped registry
@mycompany:registry=https://npm.company.com/
```

---

## .npmignore ফাইল

**.npmignore** specify করে কোন files publish করা হবে না।

### Default Ignored:

NPM automatically এগুলো ignore করে:
- `node_modules/`
- `.git/`
- `.npmrc`
- `npm-debug.log`

### Custom .npmignore:

**.npmignore:**
```
# Source files
src/
tests/
examples/
docs/

# Config files
.eslintrc.js
.prettierrc
.babelrc
tsconfig.json
jest.config.js
webpack.config.js

# Build artifacts
*.log
*.swp
*.swo
coverage/
.nyc_output/

# IDE
.vscode/
.idea/
*.sublime-*

# OS
.DS_Store
Thumbs.db

# CI
.github/
.gitlab-ci.yml
.travis.yml

# Misc
.env
.env.*
TODO.md
```

### Check Published Files:

```bash
# See what will be published
npm pack --dry-run

# Create tarball (test publish)
npm pack

# Extract and check
tar -xzf my-package-1.0.0.tgz
ls package/
```

### files Field Alternative:

**package.json:**
```json
{
  "files": [
    "dist/",
    "lib/",
    "index.js",
    "README.md",
    "LICENSE"
  ]
}
```

---

## বিকল্প Package Managers

### Yarn

**Install:**
```bash
npm install -g yarn
```

**Commands:**
```bash
# Install
yarn
yarn install

# Add package
yarn add express
yarn add -D nodemon

# Remove package
yarn remove express

# Update
yarn upgrade

# Scripts
yarn start
yarn test
```

**yarn.lock:**
- Similar to package-lock.json
- Commit to version control

### pnpm

**Install:**
```bash
npm install -g pnpm
```

**Commands:**
```bash
# Install
pnpm install

# Add package
pnpm add express
pnpm add -D nodemon

# Remove
pnpm remove express

# Update
pnpm update

# Scripts
pnpm start
pnpm test
```

**Benefits:**
- ✅ Faster than npm/yarn
- ✅ Efficient disk space usage
- ✅ Strict node_modules structure

### Comparison:

| Feature | npm | Yarn | pnpm |
|---------|-----|------|------|
| **Speed** | Medium | Fast | Fastest |
| **Disk Space** | High | High | Low (hardlinks) |
| **Lock File** | package-lock.json | yarn.lock | pnpm-lock.yaml |
| **Workspaces** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Offline** | Limited | ✅ Yes | ✅ Yes |

---

## Common Mistakes & Fixes

### ❌ Mistake 1: DevDependencies in Production

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "nodemon": "^3.0.1"
  }
}
```

**✅ Fix:**
```json
{
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### ❌ Mistake 2: Publishing with Sensitive Data

```bash
npm publish
# Accidentally publishes .env file!
```

**✅ Fix:**
```
# .npmignore
.env
.env.*
config/secrets.js
```

### ❌ Mistake 3: Not Using Workspaces for Monorepo

```bash
cd packages/app && npm install
cd packages/api && npm install
# Duplicate dependencies!
```

**✅ Fix:**
```json
{
  "workspaces": ["packages/*"]
}
```

```bash
npm install  # Root level
```

### ❌ Mistake 4: Publishing with Wrong Version

```bash
npm publish
# Version conflict!
```

**✅ Fix:**
```bash
npm version patch
npm publish
```

---

## Best Practices

✅ **Use dependencies correctly**: Production vs Development  
✅ **Commit lock files**: package-lock.json, yarn.lock  
✅ **Use .npmignore**: Don't publish unnecessary files  
✅ **Semver properly**: Follow semantic versioning  
✅ **Test before publish**: `npm pack --dry-run`  
✅ **Document well**: Good README.md  
✅ **Use workspaces**: For monorepos  
✅ **Private packages**: Use scoped packages  

---

## Quick Reference

```bash
# Dependencies
npm install --save package
npm install --save-dev package
npm install --production

# Workspaces
npm install --workspace=packages/app
npm run build --workspaces

# Publishing
npm login
npm publish
npm version patch
npm unpublish package@version

# Configuration
npm config list
npm config set key value
npm config get key
npm config delete key
```

---

## References

- [NPM Documentation](https://docs.npmjs.com/)
- [Workspaces](https://docs.npmjs.com/cli/v10/using-npm/workspaces)
- [Publishing Packages](https://docs.npmjs.com/packages-and-modules/contributing-packages-to-the-registry)
- [Yarn Documentation](https://yarnpkg.com/)
- [pnpm Documentation](https://pnpm.io/)

---

## পরবর্তী পাঠ

Part 2 সম্পন্ন! এখন আমরা Part 3 এ Node.js Core Modules শিখব।

**Next**: [৯. File System (fs) Module](../03-core-modules/09-file-system-module.md)
