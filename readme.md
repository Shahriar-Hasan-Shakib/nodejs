# Node.js সম্পূর্ণ বাংলা ডকুমেন্টেশন

> Node.js শেখার জন্য সহজ, সরল এবং পূর্ণাঙ্গ বাংলা গাইড

## সূচিপত্র (Table of Contents)

### [Part 1: Node.js দিয়ে শুরু করা](./01-getting-started/)

#### [১. Node.js পরিচিতি](./01-getting-started/01-introduction.md)
- Node.js কী?
- Node.js এর ইতিহাস ও বিবর্তন
- Node.js বনাম Browser JavaScript
- কেন Node.js ব্যবহার করবেন?
- Node.js এর Use Cases
- Node.js Architecture সংক্ষিপ্ত বিবরণ
- Event-Driven, Non-Blocking I/O মডেল
- Single-Threaded Event Loop
- Libuv এবং C++ Bindings
- V8 JavaScript Engine

#### [২. পরিবেশ সেটআপ](./01-getting-started/02-environment-setup.md)
- Windows এ Node.js ইনস্টল করা
- macOS এ Node.js ইনস্টল করা
- Linux এ Node.js ইনস্টল করা
- Node Version Manager (NVM) ব্যবহার
- ইনস্টলেশন যাচাই করা
- Node.js সংস্করণ বোঝা (LTS vs Current)
- সঠিক সংস্করণ নির্বাচন করা
- Code Editor সেটআপ (VS Code)
- প্রয়োজনীয় VS Code Extensions
- Terminal/Shell কনফিগারেশন

#### [৩. Node.js বেসিক](./01-getting-started/03-nodejs-basics.md)
- প্রথম Node.js প্রোগ্রাম চালানো
- Node.js REPL (Read-Eval-Print-Loop)
- REPL Commands এবং Shortcuts
- JavaScript ফাইল চালানো
- Command Line Arguments (process.argv)
- process.exit() এবং Exit Codes
- Standard Input এবং Output
- Environment Variables (process.env)
- Node.js এ Global Objects
- __dirname এবং __filename

#### [৪. Node.js Modules সিস্টেম](./01-getting-started/04-modules-system.md)
- Modules বোঝা
- CommonJS Module সিস্টেম
- require() ফাংশন
- module.exports এবং exports
- Custom Modules তৈরি করা
- Module Caching
- Module Wrapper Function
- require.resolve()
- Circular Dependencies
- Core Modules বনাম External Modules

#### [৫. ES Modules (ESM)](./01-getting-started/05-es-modules.md)
- ES Modules পরিচিতি
- import এবং export সিনট্যাক্স
- Named Exports বনাম Default Exports
- Dynamic import()
- package.json "type" ফিল্ড
- .mjs এবং .cjs এক্সটেনশন
- ESM বনাম CommonJS
- Node.js 23 এ require(esm)
- CJS এবং ESM এর মধ্যে Interoperability
- CommonJS থেকে ESM এ Migration

---

### [Part 2: NPM এবং Package Management](./02-npm-package-management/)

#### [৬. NPM ফান্ডামেন্টাল](./02-npm-package-management/06-npm-fundamentals.md)
- NPM কী?
- package.json ফাইল
- npm init কমান্ড
- লোকাল প্যাকেজ ইনস্টল করা
- গ্লোবাল প্যাকেজ ইনস্টল করা
- package-lock.json
- node_modules ডিরেক্টরি
- Semantic Versioning (Semver)
- Version Ranges এবং Operators
- npm install বনাম npm ci

#### [৭. NPM কমান্ড এবং Scripts](./02-npm-package-management/07-npm-commands-scripts.md)
- npm install এর বিভিন্ন রূপ
- npm update কমান্ড
- npm uninstall কমান্ড
- npm list কমান্ড
- npm outdated কমান্ড
- Security এর জন্য npm audit
- npm Scripts
- Pre এবং Post Scripts
- npm run দিয়ে Scripts চালানো
- node --run (Node.js 22 এ নতুন)

#### [৮. Advanced Package Management](./02-npm-package-management/08-advanced-package-management.md)
- Dependencies বনাম DevDependencies
- peerDependencies
- optionalDependencies
- NPM Workspaces (Monorepos)
- NPM Packages প্রকাশ করা
- Private NPM Packages
- NPM Organizations
- .npmrc কনফিগারেশন
- .npmignore ফাইল
- বিকল্প Package Managers (Yarn, pnpm)

---

### [Part 3: Core Node.js Modules](./03-core-modules/)

#### [৯. File System (fs) Module](./03-core-modules/09-file-system-module.md)
- fs Module পরিচিতি
- Synchronously ফাইল পড়া
- Asynchronously ফাইল পড়া
- fs Promises API
- ফাইলে লেখা
- ফাইলে Append করা
- ফাইল মুছে ফেলা
- ফাইল Rename এবং Move করা
- File Stats এবং Metadata
- ফাইলের অস্তিত্ব চেক করা
- Directories নিয়ে কাজ করা
- Directories তৈরি করা
- Directory Contents পড়া
- Directories মুছে ফেলা
- Files এবং Directories Watch করা
- File Descriptors
- fs/promises বনাম Callback বনাম Sync

#### [১০. Path Module](./03-core-modules/10-path-module.md)
- Path Module পরিচিতি
- path.join()
- path.resolve()
- path.basename()
- path.dirname()
- path.extname()
- path.parse() এবং path.format()
- path.normalize()
- path.isAbsolute()
- path.relative()
- Cross-Platform Path Handling

#### [১১. OS Module](./03-core-modules/11-os-module.md)
- OS Module পরিচিতি
- os.platform()
- os.arch()
- os.cpus()
- os.totalmem() এবং os.freemem()
- os.hostname()
- os.networkInterfaces()
- os.uptime()
- os.userInfo()
- os.tmpdir()
- OS Module দিয়ে System Monitoring

#### [১২. Events Module](./03-core-modules/12-events-module.md)
- Event-Driven Architecture
- EventEmitter ক্লাস
- Events Emit করা
- Events শোনা
- Event Listeners বনাম once()
- Event Listeners মুছে ফেলা
- Error Events
- Custom Event Emitters
- EventEmitter Methods
- Max Listeners Warning
- Event Arguments

#### [১৩. HTTP Module](./03-core-modules/13-http-module.md)
- HTTP Module পরিচিতি
- HTTP Server তৈরি করা
- Request এবং Response Objects
- বিভিন্ন Routes হ্যান্ডল করা
- HTTP Methods (GET, POST, ইত্যাদি)
- Request Headers
- Response Headers
- Status Codes
- JSON Responses পাঠানো
- Static Files সার্ভ করা
- Query Strings
- URL Parsing
- HTTP Client Requests
- GET Requests করা
- POST Requests করা

#### [১৪. HTTPS Module](./03-core-modules/14-https-module.md)
- HTTPS পরিচিতি
- HTTPS Server তৈরি করা
- SSL/TLS Certificates
- Self-Signed Certificates
- HTTPS Client Requests
- Certificate Validation
- HTTPS বনাম HTTP

#### [১৫. URL Module](./03-core-modules/15-url-module.md)
- URL ক্লাস
- URLs Parse করা
- URL Components
- URLSearchParams
- URLs তৈরি করা
- Query String Manipulation
- Legacy url.parse() বনাম URL Class

#### [১৬. Query String Module](./03-core-modules/16-querystring-module.md)
- querystring.parse()
- querystring.stringify()
- querystring.escape()
- querystring.unescape()
- URL Search Params বনাম Query String

#### [১৭. Util Module](./03-core-modules/17-util-module.md)
- util.promisify()
- util.callbackify()
- util.inherits()
- util.format()
- util.inspect()
- util.types Methods
- util.deprecate()
- util.debuglog()

---

### [Part 4: Asynchronous Programming](./04-asynchronous-programming/)

#### [১৮. Asynchronous JavaScript বোঝা](./04-asynchronous-programming/18-understanding-async.md)
- Synchronous বনাম Asynchronous
- Blocking বনাম Non-Blocking Code
- JavaScript Event Loop
- Call Stack
- Task Queue (Callback Queue)
- Microtask Queue
- Event Loop Phases
- nextTick Queue
- setImmediate বনাম setTimeout
- process.nextTick()

#### [১৯. Callbacks](./04-asynchronous-programming/19-callbacks.md)
- Callbacks কী?
- Error-First Callbacks
- Callback Hell
- Pyramid of Doom
- Callback Hell এড়ানো
- Named Functions
- Callbacks Modularize করা

#### [২০. Promises](./04-asynchronous-programming/20-promises.md)
- Promises পরিচিতি
- Promise States
- Promises তৈরি করা
- then() এবং catch()
- finally()
- Promise Chaining
- Promises এ Error Handling
- Promise.all()
- Promise.race()
- Promise.allSettled()
- Promise.any()
- Callbacks থেকে Promises এ রূপান্তর

#### [২১. Async/Await](./04-asynchronous-programming/21-async-await.md)
- Async/Await পরিচিতি
- async Functions
- await Keyword
- try-catch দিয়ে Error Handling
- Async/Await বনাম Promises
- Async/Await দিয়ে Parallel Execution
- Sequential বনাম Concurrent Execution
- Top-Level Await
- সাধারণ Async/Await Patterns
- Async/Await Best Practices

---

### [Part 5: Streams এবং Buffers](./05-streams-buffers/)

#### [২২. Buffers](./05-streams-buffers/22-buffers.md)
- Buffers কী?
- Buffers তৈরি করা
- Buffer.from()
- Buffer.alloc()
- Buffer.allocUnsafe()
- Buffers থেকে পড়া
- Buffers এ লেখা
- Buffer Length
- Buffer Concatenation
- Buffer Comparison
- Buffer এবং String Encoding
- Buffer Performance

#### [২৩. Streams ফান্ডামেন্টাল](./05-streams-buffers/23-streams-fundamentals.md)
- Streams কী?
- কেন Streams ব্যবহার করবেন?
- Streams এর প্রকারভেদ
- Readable Streams
- Writable Streams
- Duplex Streams
- Transform Streams
- Stream Events
- Backpressure
- Stream Modes (Flowing বনাম Paused)

#### [২৪. Streams নিয়ে কাজ করা](./05-streams-buffers/24-working-with-streams.md)
- Readable Streams তৈরি করা
- Streams থেকে Data পড়া
- Writable Streams তৈরি করা
- Streams এ Data লেখা
- Streams Piping করা
- Pipeline Function
- Streams Chaining করা
- Streams এ Error Handling
- Stream Performance Optimization
- Object Mode Streams
- Custom Streams Implementation
- Stream Use Cases

#### [২৫. File Streams](./05-streams-buffers/25-file-streams.md)
- fs.createReadStream()
- fs.createWriteStream()
- বড় ফাইল পড়া
- বড় ফাইল লেখা
- Streams দিয়ে ফাইল Copy করা
- Streams দিয়ে File Upload
- Stream Options এবং highWaterMark

---

### [Part 6: Child Processes এবং Clustering](./06-child-processes-clustering/)

#### [২৬. Child Processes](./06-child-processes-clustering/26-child-processes.md)
- Child Processes পরিচিতি
- child_process.exec()
- child_process.execFile()
- child_process.spawn()
- child_process.fork()
- Methods এর মধ্যে পার্থক্য
- Parent এবং Child এর মধ্যে Communication
- IPC (Inter-Process Communication)
- Child Process Events
- Child Processes এ Error Handling
- Child Processes Kill করা
- Detached Processes

#### [২৭. Cluster Module](./06-child-processes-clustering/27-cluster-module.md)
- Clustering পরিচিতি
- Master-Worker Architecture
- Worker Processes তৈরি করা
- Load Balancing
- Worker Events
- Worker Communication
- Graceful Shutdown
- Worker Restart Strategies
- Cluster বনাম Child Processes
- PM2 Process Manager

#### [২৮. Worker Threads](./06-child-processes-clustering/28-worker-threads.md)
- Worker Threads পরিচিতি
- Worker Threads বনাম Child Processes
- Worker Threads তৈরি করা
- Worker Thread Communication
- MessagePort এবং MessageChannel
- SharedArrayBuffer
- CPU-Intensive Tasks
- Thread Pool
- Worker Thread Best Practices

---

### [Part 7: Web Applications তৈরি](./07-web-applications/)

#### [২৯. HTTP Server Deep Dive](./07-web-applications/29-http-server-deep-dive.md)
- Advanced HTTP Server Configuration
- Request Body Parsing
- Form Data হ্যান্ডল করা
- File Upload হ্যান্ডল করা
- Cookie Management
- Session Management
- CORS (Cross-Origin Resource Sharing)
- Content Negotiation
- HTTP/2 Support
- Server-Sent Events (SSE)

#### [৩০. REST APIs তৈরি](./07-web-applications/30-building-rest-apis.md)
- REST API Principles
- API Routing
- HTTP Methods এবং CRUD
- Request Validation
- Response Formatting
- Error Handling
- Status Codes
- API Versioning
- Rate Limiting
- API Documentation

#### [৩১. Express.js ফান্ডামেন্টাল](./07-web-applications/31-express-fundamentals.md)
- Express.js পরিচিতি
- Express ইনস্টল করা
- প্রথম Express Application
- Express Routing
- Route Parameters
- Query Parameters
- Middleware ধারণা
- Application-Level Middleware
- Router-Level Middleware
- Built-in Middleware
- Third-Party Middleware
- Error-Handling Middleware
- Express Router
- Static Files
- Template Engines

#### [৩২. Database Integration](./07-web-applications/32-database-integration.md)
- Node.js এর জন্য Database Options
- SQL বনাম NoSQL
- Node.js এ MongoDB
- MongoDB Native Driver
- Mongoose ODM
- Node.js এ PostgreSQL
- Node.js এ MySQL
- Node.js এ SQLite
- Database Connection Pooling
- Database Transactions
- ORM/ODM Patterns
- Query Builders

---

### [Part 8: Authentication এবং Security](./08-authentication-security/)

#### [৩৩. Authentication ফান্ডামেন্টাল](./08-authentication-security/33-authentication-fundamentals.md)
- Authentication বনাম Authorization
- Session-Based Authentication
- Token-Based Authentication
- JWT (JSON Web Tokens)
- Passport.js
- OAuth 2.0
- Social Login Integration
- Password Hashing (bcrypt)
- Password Salt
- Secure Password Storage

#### [৩৪. Node.js Security Best Practices](./08-authentication-security/34-security-best-practices.md)
- সাধারণ Security Vulnerabilities
- SQL Injection প্রতিরোধ
- NoSQL Injection প্রতিরোধ
- XSS (Cross-Site Scripting) প্রতিরোধ
- CSRF (Cross-Site Request Forgery) Protection
- Security Headers এর জন্য Helmet.js
- Input Validation এবং Sanitization
- Rate Limiting
- HTTPS এবং SSL/TLS
- Environment Variables এবং Secrets
- npm audit এবং Security Scanning
- Dependency Management
- Security Updates
- OWASP Top 10

#### [৩৫. Node.js এ Cryptography](./08-authentication-security/35-cryptography.md)
- crypto Module Overview
- Hashing Algorithms
- HMAC
- Encryption এবং Decryption
- Symmetric Encryption
- Asymmetric Encryption
- Digital Signatures
- Random Data Generation
- Key Derivation
- Certificate Handling

---

### [Part 9: Testing](./09-testing/)

#### [৩৬. Testing ফান্ডামেন্টাল](./09-testing/36-testing-fundamentals.md)
- কেন Test করবেন?
- Testing এর প্রকারভেদ
- Unit Testing
- Integration Testing
- End-to-End Testing
- Test-Driven Development (TDD)
- Testing Pyramid
- Code Coverage

#### [৩৭. Node.js Test Runner](./09-testing/37-nodejs-test-runner.md)
- Built-in Test Runner (node:test)
- node:test দিয়ে Tests লেখা
- Test Suites এবং describe()
- test() Function
- Assertions
- Before এবং After Hooks
- node:test দিয়ে Mocking
- Test Coverage
- --test Flag দিয়ে Tests চালানো
- Test Runner এ Glob Patterns (Node.js 22)

#### [৩৮. Jest দিয়ে Testing](./09-testing/38-testing-with-jest.md)
- Jest পরিচিতি
- Jest Installation এবং Setup
- Jest Tests লেখা
- Jest Matchers
- Jest এ Mocking
- Snapshot Testing
- Async Testing
- Jest Configuration
- Jest দিয়ে Code Coverage

#### [৩৯. Mocha এবং Chai দিয়ে Testing](./09-testing/39-testing-mocha-chai.md)
- Mocha Setup
- Chai Assertion Library
- BDD বনাম TDD Style
- Test Hooks
- Mocha এ Async Testing
- Test Reporters

#### [৪০. Advanced Testing](./09-testing/40-advanced-testing.md)
- HTTP Requests Mocking করা
- API Testing এর জন্য Supertest
- Database Testing
- Test Fixtures
- Stubbing এবং Spying (Sinon.js)
- Integration Test Strategies
- E2E Testing Tools
- Performance Testing

---

### [Part 10: Debugging এবং Profiling](./10-debugging-profiling/)

#### [৪১. Node.js Applications Debugging](./10-debugging-profiling/41-debugging-nodejs.md)
- console.log() Debugging
- Node.js Debugger
- Chrome DevTools Integration
- VS Code Debugging
- Breakpoints
- Watch Expressions
- Call Stack Inspection
- Remote Debugging
- Async Code Debugging
- Source Maps

#### [৪২. Logging](./10-debugging-profiling/42-logging.md)
- console Module
- Log Levels
- Winston Logger
- Morgan HTTP Logger
- Pino Logger
- Log Formatting
- Log Rotation
- Centralized Logging
- Structured Logging
- Error Tracking (Sentry)

#### [৪৩. Performance Profiling](./10-debugging-profiling/43-performance-profiling.md)
- Node.js Performance Hooks
- CPU Profiling
- Memory Profiling
- Heap Snapshots
- Flame Graphs
- Performance Timing API
- Clinic.js
- 0x Flamegraph Profiler
- Performance Monitoring
- APM Tools (New Relic, DataDog)

#### [৪৪. Error Handling](./10-debugging-profiling/44-error-handling.md)
- Node.js এ Error Types
- try-catch Blocks
- Error Objects
- Custom Error Classes
- Async Error Handling
- Unhandled Rejections
- Uncaught Exceptions
- process.on('uncaughtException')
- process.on('unhandledRejection')
- Graceful Error Recovery
- Error Logging Best Practices

---

### [Part 11: Real-Time Applications](./11-realtime-applications/)

#### [৪৫. WebSockets](./11-realtime-applications/45-websockets.md)
- WebSockets পরিচিতি
- WebSocket Protocol
- ws Library
- WebSocket Client (Node.js 22 এ Native)
- WebSocket Server তৈরি করা
- WebSocket Events
- Messages Broadcasting করা
- WebSocket Authentication
- WebSocket বনাম HTTP

#### [৪৬. Socket.IO](./11-realtime-applications/46-socketio.md)
- Socket.IO পরিচিতি
- Socket.IO Installation
- Socket.IO Server Setup করা
- Events Emit করা
- Events শোনা
- Broadcasting
- Rooms এবং Namespaces
- Socket.IO Middleware
- Socket.IO Authentication
- Socket.IO Scaling করা

#### [৪৭. Chat Applications তৈরি](./11-realtime-applications/47-chat-applications.md)
- Real-Time Chat Architecture
- User Connection Management
- Message Broadcasting
- Private Messaging
- Chat Rooms
- Typing Indicators
- Online Status
- Message Persistence
- File Sharing

---

### [Part 12: Node.js এ GraphQL](./12-graphql/)

#### [৪৮. GraphQL ফান্ডামেন্টাল](./12-graphql/48-graphql-fundamentals.md)
- GraphQL পরিচিতি
- GraphQL বনাম REST
- GraphQL Schema
- Types এবং Fields
- Queries
- Mutations
- Subscriptions
- Resolvers

#### [৪৯. Apollo Server](./12-graphql/49-apollo-server.md)
- Apollo Server Setup করা
- Type Definitions
- Resolver Functions
- Context
- Data Sources
- Error Handling
- Authentication
- File Upload
- Subscriptions
- Apollo Studio

#### [৫০. GraphQL Best Practices](./12-graphql/50-graphql-best-practices.md)
- Schema Design
- N+1 Problem
- DataLoader
- Pagination
- Caching
- Security Considerations
- Rate Limiting
- Query Complexity

---

### [Part 13: Microservices Architecture](./13-microservices/)

#### [৫১. Microservices ফান্ডামেন্টাল](./13-microservices/51-microservices-fundamentals.md)
- Monolith বনাম Microservices
- Microservices এর সুবিধা এবং চ্যালেঞ্জ
- Service Discovery
- API Gateway Pattern
- Inter-Service Communication
- Message Queues
- Event-Driven Architecture
- Circuit Breaker Pattern
- Service Mesh

#### [৫২. Microservices তৈরি](./13-microservices/52-building-microservices.md)
- Microservice Design Principles
- Service Boundaries
- RESTful Microservices
- Node.js এ gRPC
- Message Brokers (RabbitMQ, Kafka)
- Caching এর জন্য Redis
- Service প্রতি Database
- Distributed Transactions
- Saga Pattern
- CQRS Pattern

#### [৫৩. Containerization](./13-microservices/53-containerization.md)
- Docker পরিচিতি
- Node.js এর জন্য Dockerfile
- Docker Compose
- Multi-Stage Builds
- Docker Best Practices
- Container Orchestration
- Kubernetes Basics
- Kubernetes এ Deploy করা

---

### [Part 14: Performance Optimization](./14-performance-optimization/)

#### [৫৪. Node.js Performance Best Practices](./14-performance-optimization/54-performance-best-practices.md)
- Performance Bottlenecks বোঝা
- CPU-Bound বনাম I/O-Bound
- Synchronous Code Optimize করা
- Caching Strategies
- Redis Caching
- Memory Caching
- HTTP Caching Headers
- Database Query Optimization
- Connection Pooling
- Load Balancing

#### [৫৫. Code Optimization](./14-performance-optimization/55-code-optimization.md)
- V8 Optimization Tips
- Memory Leaks এড়ানো
- Garbage Collection
- Object Pooling
- Async Optimization
- Stream Performance
- JSON Parsing Optimization
- RegExp Performance
- Array এবং Object Optimization
- Module Loading Optimization

#### [৫৬. Node.js Applications Scaling](./14-performance-optimization/56-scaling-applications.md)
- Horizontal Scaling
- Vertical Scaling
- Load Balancers (Nginx)
- Reverse Proxies
- CDN Integration
- Database Scaling
- Caching Layers
- Rate Limiting Strategies
- Auto-Scaling
- Monitoring এবং Metrics

---

### [Part 15: Deployment এবং DevOps](./15-deployment-devops/)

#### [৫৭. Deployment Preparation](./15-deployment-devops/57-deployment-preparation.md)
- Environment Configuration
- Environment Variables Management
- Production বনাম Development
- Build Process
- Asset Optimization
- Minification এবং Bundling
- Health Check Endpoints
- Graceful Shutdown
- Process Managers

#### [৫৮. Deployment Platforms](./15-deployment-devops/58-deployment-platforms.md)
- Heroku তে Deploy করা
- AWS EC2 তে Deploy করা
- AWS Elastic Beanstalk
- AWS Lambda (Serverless)
- Google Cloud এ Deploy করা
- Azure তে Deploy করা
- DigitalOcean Deployment
- Vercel for Node.js
- Railway Deployment
- Render.com

#### [৫৯. CI/CD Pipelines](./15-deployment-devops/59-cicd-pipelines.md)
- CI/CD পরিচিতি
- GitHub Actions
- GitLab CI/CD
- Jenkins Setup
- CI তে Automated Testing
- Deployment Automation
- Blue-Green Deployment
- Canary Releases
- Rollback Strategies

#### [৬০. Process Management](./15-deployment-devops/60-process-management.md)
- PM2 Process Manager
- PM2 Cluster Mode
- PM2 Monitoring
- PM2 Log Management
- Forever.js
- Node.js এর জন্য Systemd
- Supervisor
- Process Restart Strategies

---

### [Part 16: Advanced Topics](./16-advanced-topics/)

#### [৬১. Node.js এ TypeScript](./16-advanced-topics/61-typescript-nodejs.md)
- কেন TypeScript?
- TypeScript Setup করা
- tsconfig.json Configuration
- Type Definitions (@types)
- TypeScript Compile করা
- Development এর জন্য ts-node
- TypeScript Best Practices
- TypeScript এ Migration করা

#### [৬২. Native Addons](./16-advanced-topics/62-native-addons.md)
- Native Addons পরিচিতি
- Node-API (N-API)
- node-gyp
- Native Modules তৈরি করা
- C++ Integration
- Native Code দিয়ে Performance
- WebAssembly (WASM)
- Node.js এ WASM

#### [৬৩. Node.js এ Serverless](./16-advanced-topics/63-serverless-nodejs.md)
- Serverless Architecture
- AWS Lambda Functions
- Lambda Handler
- API Gateway Integration
- Serverless Framework
- Google Cloud Functions
- Azure Functions
- Cold Start Optimization
- Serverless Best Practices

#### [৬৪. Command Line Tools](./16-advanced-topics/64-cli-tools.md)
- CLI Tools তৈরি করা
- Commander.js
- Prompts এর জন্য Inquirer.js
- Colors এর জন্য Chalk
- Spinners এর জন্য Ora
- CLI Arguments Parsing
- CLI Tools Publish করা
- Shebang এবং Permissions

#### [৬৫. Email এবং Notifications](./16-advanced-topics/65-email-notifications.md)
- Nodemailer
- Email Configuration
- Emails পাঠানো
- Email Templates
- Attachments
- Email Services (SendGrid, Mailgun)
- Twilio দিয়ে SMS
- Push Notifications
- FCM (Firebase Cloud Messaging)

#### [৬৬. File Processing](./16-advanced-topics/66-file-processing.md)
- CSV Processing (csv-parser)
- Excel Files (xlsx)
- PDF Generation (pdfkit)
- PDF Parsing
- Image Processing (Sharp)
- Image Resizing এবং Optimization
- Video Processing (FFmpeg)
- ZIP Archives (archiver)

#### [৬৭. Scheduling এবং Cron Jobs](./16-advanced-topics/67-scheduling-cron.md)
- node-cron
- Cron Syntax
- Scheduled Tasks
- Background Jobs
- Bull Queue
- Job Queues
- Agenda.js
- Distributed Scheduling

#### [৬৮. Web Scraping](./16-advanced-topics/68-web-scraping.md)
- HTML Parsing এর জন্য Cheerio
- Puppeteer
- Headless Browsers
- Playwright
- Web Scraping Ethics
- Scrapers এ Rate Limiting
- Proxy Management
- Data Extraction Patterns

---

### [Part 17: Design Patterns](./17-design-patterns/)

#### [৬৯. Node.js Design Patterns](./17-design-patterns/69-nodejs-design-patterns.md)
- Singleton Pattern
- Factory Pattern
- Observer Pattern
- Module Pattern
- Middleware Pattern
- Dependency Injection
- Repository Pattern
- Service Layer Pattern
- MVC Pattern
- Clean Architecture

#### [৭০. Code Organization](./17-design-patterns/70-code-organization.md)
- Project Structure
- Folder Organization
- Separation of Concerns
- Configuration Management
- Environment-Specific Config
- Constants এবং Enums
- Utility Functions
- Code Modularity
- Naming Conventions
- Documentation Standards

---

### [Part 18: Real-World Projects](./18-real-world-projects/)

#### [৭১. Blog API](./18-real-world-projects/71-blog-api.md)
- Project Setup
- Database Design
- User Authentication
- Post CRUD Operations
- Comments System
- File Upload
- Search এবং Filtering
- API Documentation

#### [৭২. E-Commerce API](./18-real-world-projects/72-ecommerce-api.md)
- Product Management
- Shopping Cart
- Order Processing
- Payment Integration (Stripe)
- Inventory Management
- User Reviews
- Order Tracking
- Email Notifications

#### [৭৩. Real-Time Chat Application](./18-real-world-projects/73-chat-application.md)
- WebSocket Setup
- User Authentication
- Message Broadcasting
- Private Rooms
- File Sharing
- Typing Indicators
- Message History
- Notifications

#### [৭৪. Task Management API](./18-real-world-projects/74-task-management-api.md)
- Project Structure
- User এবং Team Management
- Task CRUD
- Task Assignment
- Status Tracking
- Comments এবং Activity
- File Attachments
- Notifications

#### [৭৫. Social Media API](./18-real-world-projects/75-social-media-api.md)
- User Profiles
- Post Creation
- Like এবং Comment System
- Follow System
- News Feed Algorithm
- Direct Messaging
- Notifications
- Media Upload

---

### [Part 19: Node.js 22 এবং 23 Features](./19-latest-features/)

#### [৭৬. Node.js 22 (LTS) নতুন Features](./19-latest-features/76-nodejs-22-features.md)
- ES Modules এর জন্য require()
- WebSocket Client (Native)
- V8 12.4 Engine Updates
- Maglev Compiler
- node --run Command (Stable)
- Watch Mode (Stable)
- Stream Performance Improvements
- Test Runner Enhancements
- glob এবং globSync Support

#### [৭৭. Node.js 23 সর্বশেষ Features](./19-latest-features/77-nodejs-23-features.md)
- require(esm) Default দ্বারা Enabled
- Windows 32-bit Support বাদ
- Stable node --run Command
- Enhanced Test Runner
- V8 11.8 Engine
- MockTimers API
- Resizable ArrayBuffer দিয়ে Buffer
- Path glob Matching (path.matchGlob)
- Module Sync Exports
- TypeScript Integration Improvements

#### [৭৮. Migration Guides](./19-latest-features/78-migration-guides.md)
- Node.js 16 থেকে 18 এ Migrate করা
- Node.js 18 থেকে 20 এ Migrate করা
- Node.js 20 থেকে 22 এ Migrate করা
- Breaking Changes Overview
- Deprecation Warnings
- Dependencies Update করা
- Migration Testing
- Production Migration Strategy

---

## Appendix

### [A. প্রয়োজনীয় NPM Packages](./appendix/essential-packages.md)
### [B. Node.js Glossary](./appendix/glossary.md)
### [C. Debugging Checklist](./appendix/debugging-checklist.md)
### [D. Security Checklist](./appendix/security-checklist.md)
### [E. Performance Optimization Checklist](./appendix/performance-checklist.md)
### [F. শেখার Resource](./appendix/learning-resources.md)

---

## কীভাবে এই ডকুমেন্টেশন ব্যবহার করবেন

১. **শুরু থেকে শুরু করুন**: যদি আপনি Node.js এ নতুন হন, তাহলে Part 1 থেকে শুরু করুন এবং ক্রমানুসারে এগিয়ে যান।

২. **নির্দিষ্ট বিষয় খুঁজুন**: যদি আপনি একটি নির্দিষ্ট বিষয় খুঁজছেন, উপরের সূচিপত্র ব্যবহার করুন।

৩. **Code Examples চালান**: প্রতিটি lesson এ কোড উদাহরণ আছে। সেগুলো নিজে চালিয়ে দেখুন।

৪. **Practice করুন**: শুধু পড়ে থাকবেন না। প্রতিটি concept নিজে হাতে-কলমে implement করুন।

৫. **Real-World Projects**: শেষে Real-World Projects section থেকে complete projects তৈরি করুন।

---

**Node.js Version**: v22.x LTS (Iron) | Latest: v23.x  
**Last Updated**: November 2025  
**Language**: বাংলা (Bangla/Bengali)

---

## অবদান রাখুন (Contribution)

এই ডকুমেন্টেশনটি উন্মুক্ত এবং সবার জন্য। যদি আপনি কোনো ভুল খুঁজে পান বা কিছু যোগ করতে চান, অবশ্যই অবদান রাখুন।

---

## লাইসেন্স

এই ডকুমেন্টেশনটি MIT License এর অধীনে প্রকাশিত।
