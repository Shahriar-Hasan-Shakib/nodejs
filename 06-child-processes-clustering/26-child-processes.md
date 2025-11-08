# Child Processes
> অন্যান্য প্রোগ্রাম চালানো এবং বাহ্যিক কমান্ড execute করা

## বিষয়সূচি
- [Child Processes পরিচিতি](#child-processes-পরিচিতি)
- [child_process.exec()](#child_processexec)
- [child_process.execFile()](#child_processexecfile)
- [child_process.spawn()](#child_processspawn)
- [child_process.fork()](#child_processfork)
- [Methods এর মধ্যে পার্থক্য](#methods-এর-মধ্যে-পার্থক্য)
- [Parent এবং Child Communication](#parent-এবং-child-communication)
- [IPC (Inter-Process Communication)](#ipc-inter-process-communication)
- [Child Process Events](#child-process-events)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)
- [সাধারণ ভুল এবং সমাধান](#সাধারণ-ভুল-এবং-সমাধান)

---

## Child Processes পরিচিতি

Node.js single-threaded হলেও child processes তৈরি করে multiple processes চালানো সম্ভব। এটি CPU-intensive কাজ, বাহ্যিক commands চালানো এবং system utilities ব্যবহারের জন্য খুবই কার্যকর।

### কেন Child Processes ব্যবহার করবেন?

✅ **CPU-intensive tasks**: Main thread block না করে  
✅ **বাহ্যিক commands**: Shell commands execute করা  
✅ **Legacy code**: অন্যান্য languages এর code চালানো  
✅ **Isolation**: Separate process space  
✅ **Parallel execution**: একসাথে কয়েকটি task

### Node.js এ Child Process Methods

```javascript
import { exec, execFile, spawn, fork } from 'child_process';

// 1. exec() - shell command চালায়, buffer এ output
// 2. execFile() - executable file সরাসরি চালায়
// 3. spawn() - streaming data সহ command চালায়
// 4. fork() - নতুন Node.js process তৈরি করে
```

---

## child_process.exec()

`exec()` একটি shell command চালায় এবং সম্পূর্ণ output buffer এ রাখে।

### মৌলিক ব্যবহার

```javascript
import { exec } from 'child_process';

// Simple command
exec('ls -la', (error, stdout, stderr) => {
  if (error) {
    console.error('Error:', error.message);
    return;
  }
  
  if (stderr) {
    console.error('Stderr:', stderr);
    return;
  }
  
  console.log('Output:', stdout);
});
```

### Promise-based exec

```javascript
import { exec } from 'child_process';
import { promisify } from 'util';

const execPromise = promisify(exec);

async function runCommand(command) {
  try {
    const { stdout, stderr } = await execPromise(command);
    
    if (stderr) {
      console.error('Stderr:', stderr);
    }
    
    return stdout.trim();
  } catch (error) {
    console.error('Error:', error.message);
    throw error;
  }
}

// ব্যবহার
const result = await runCommand('pwd');
console.log('Current directory:', result);
```

### Options সহ exec

```javascript
import { exec } from 'child_process';

const options = {
  // Working directory
  cwd: '/tmp',
  
  // Environment variables
  env: { ...process.env, CUSTOM_VAR: 'value' },
  
  // Shell to use
  shell: '/bin/bash',
  
  // Timeout (milliseconds)
  timeout: 5000,
  
  // Max buffer size (bytes)
  maxBuffer: 1024 * 1024, // 1 MB
  
  // Encoding
  encoding: 'utf8',
  
  // Kill signal
  killSignal: 'SIGTERM'
};

exec('echo $CUSTOM_VAR', options, (error, stdout, stderr) => {
  console.log('Output:', stdout); // "value"
});
```

### Practical Example: Git Operations

```javascript
import { promisify } from 'util';
import { exec } from 'child_process';

const execPromise = promisify(exec);

class GitHelper {
  constructor(repoPath) {
    this.repoPath = repoPath;
  }
  
  async getCurrentBranch() {
    const { stdout } = await execPromise('git branch --show-current', {
      cwd: this.repoPath
    });
    return stdout.trim();
  }
  
  async getCommitCount() {
    const { stdout } = await execPromise('git rev-list --count HEAD', {
      cwd: this.repoPath
    });
    return parseInt(stdout.trim());
  }
  
  async hasUncommittedChanges() {
    try {
      await execPromise('git diff --quiet', {
        cwd: this.repoPath
      });
      return false; // No changes
    } catch (error) {
      return true; // Has changes
    }
  }
  
  async getRecentCommits(count = 5) {
    const { stdout } = await execPromise(
      `git log -${count} --pretty=format:"%h - %s (%an)"`,
      { cwd: this.repoPath }
    );
    return stdout.split('\n');
  }
}

// ব্যবহার
const git = new GitHelper('/path/to/repo');
const branch = await git.getCurrentBranch();
console.log('Current branch:', branch);
```

---

## child_process.execFile()

`execFile()` সরাসরি executable file চালায়, shell ব্যবহার করে না। এটি `exec()` থেকে নিরাপদ এবং দ্রুত।

### মৌলিক ব্যবহার

```javascript
import { execFile } from 'child_process';

// Node.js script চালানো
execFile('node', ['--version'], (error, stdout, stderr) => {
  if (error) {
    console.error('Error:', error.message);
    return;
  }
  console.log('Node version:', stdout);
});
```

### Promise-based execFile

```javascript
import { execFile } from 'child_process';
import { promisify } from 'util';

const execFilePromise = promisify(execFile);

async function runExecutable(file, args) {
  try {
    const { stdout, stderr } = await execFilePromise(file, args);
    return stdout.trim();
  } catch (error) {
    console.error('Error:', error.message);
    throw error;
  }
}

// Python script চালানো
const output = await runExecutable('python3', ['--version']);
console.log(output);
```

### Practical Example: Image Processing

```javascript
import { promisify } from 'util';
import { execFile } from 'child_process';
import path from 'path';

const execFilePromise = promisify(execFile);

class ImageProcessor {
  async optimize(inputPath, outputPath) {
    try {
      // ImageMagick দিয়ে image optimize
      await execFilePromise('convert', [
        inputPath,
        '-quality', '85',
        '-strip',
        outputPath
      ]);
      
      console.log('✅ Image optimized');
    } catch (error) {
      console.error('❌ Optimization failed:', error.message);
      throw error;
    }
  }
  
  async resize(inputPath, outputPath, width, height) {
    try {
      await execFilePromise('convert', [
        inputPath,
        '-resize', `${width}x${height}`,
        outputPath
      ]);
      
      console.log('✅ Image resized');
    } catch (error) {
      console.error('❌ Resize failed:', error.message);
      throw error;
    }
  }
  
  async getInfo(imagePath) {
    try {
      const { stdout } = await execFilePromise('identify', [
        '-format', '%wx%h',
        imagePath
      ]);
      
      const [width, height] = stdout.split('x').map(Number);
      return { width, height };
    } catch (error) {
      console.error('❌ Get info failed:', error.message);
      throw error;
    }
  }
}

// ব্যবহার
const processor = new ImageProcessor();
await processor.resize('input.jpg', 'output.jpg', 800, 600);
```

---

## child_process.spawn()

`spawn()` একটি streaming interface প্রদান করে। বড় output এর জন্য এটি সবচেয়ে ভালো।

### মৌলিক ব্যবহার

```javascript
import { spawn } from 'child_process';

// ls command চালানো
const ls = spawn('ls', ['-la', '/home']);

// stdout থেকে data পড়া
ls.stdout.on('data', (data) => {
  console.log(`Output: ${data}`);
});

// stderr থেকে error পড়া
ls.stderr.on('data', (data) => {
  console.error(`Error: ${data}`);
});

// Process শেষ হলে
ls.on('close', (code) => {
  console.log(`Process exited with code ${code}`);
});
```

### Promise-based spawn

```javascript
import { spawn } from 'child_process';

function spawnAsync(command, args, options = {}) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, options);
    
    let stdout = '';
    let stderr = '';
    
    child.stdout?.on('data', (data) => {
      stdout += data.toString();
    });
    
    child.stderr?.on('data', (data) => {
      stderr += data.toString();
    });
    
    child.on('close', (code) => {
      if (code === 0) {
        resolve({ stdout, stderr, code });
      } else {
        reject(new Error(`Process exited with code ${code}\n${stderr}`));
      }
    });
    
    child.on('error', reject);
  });
}

// ব্যবহার
const result = await spawnAsync('ls', ['-la']);
console.log(result.stdout);
```

### Streaming Data

```javascript
import { spawn } from 'child_process';
import fs from 'fs';

// বড় file থেকে grep করা
const grep = spawn('grep', ['error'], {
  stdio: ['pipe', 'pipe', 'pipe']
});

// Input file
const readStream = fs.createReadStream('large-log.txt');
readStream.pipe(grep.stdin);

// Output
grep.stdout.on('data', (data) => {
  console.log(`Match: ${data}`);
});

grep.on('close', (code) => {
  console.log('Grep finished');
});
```

### Practical Example: File Processing Pipeline

```javascript
import { spawn } from 'child_process';
import { pipeline } from 'stream/promises';

async function processLargeFile(inputFile, outputFile) {
  // Multiple commands pipeline
  const cat = spawn('cat', [inputFile]);
  const grep = spawn('grep', ['error']);
  const sort = spawn('sort');
  const uniq = spawn('uniq', ['-c']);
  const tail = spawn('tail', ['-n', '20']);
  
  try {
    await pipeline(
      cat.stdout,
      grep.stdin
    );
    
    await pipeline(
      grep.stdout,
      sort.stdin
    );
    
    await pipeline(
      sort.stdout,
      uniq.stdin
    );
    
    await pipeline(
      uniq.stdout,
      tail.stdin
    );
    
    tail.stdout.pipe(process.stdout);
    
    console.log('✅ Processing complete');
  } catch (error) {
    console.error('❌ Processing failed:', error.message);
  }
}
```

### Progress Monitoring

```javascript
import { spawn } from 'child_process';

function downloadWithProgress(url, outputPath) {
  return new Promise((resolve, reject) => {
    // wget দিয়ে file download
    const wget = spawn('wget', [
      '--progress=bar:force',
      '-O', outputPath,
      url
    ]);
    
    wget.stderr.on('data', (data) => {
      const output = data.toString();
      
      // Progress extract করা
      const match = output.match(/(\d+)%/);
      if (match) {
        const progress = parseInt(match[1]);
        process.stdout.write(`\rDownloading... ${progress}%`);
      }
    });
    
    wget.on('close', (code) => {
      if (code === 0) {
        console.log('\n✅ Download complete');
        resolve();
      } else {
        reject(new Error(`Download failed with code ${code}`));
      }
    });
    
    wget.on('error', reject);
  });
}

// ব্যবহার
await downloadWithProgress(
  'https://example.com/large-file.zip',
  'downloaded-file.zip'
);
```

---

## child_process.fork()

`fork()` একটি নতুন Node.js process তৈরি করে। Parent এবং child এর মধ্যে IPC channel থাকে।

### মৌলিক ব্যবহার

**Parent Process (main.js)**

```javascript
import { fork } from 'child_process';

// Child process spawn করা
const child = fork('worker.js');

// Message পাঠানো
child.send({ type: 'TASK', data: [1, 2, 3, 4, 5] });

// Message receive করা
child.on('message', (message) => {
  console.log('Child বলেছে:', message);
});

// Process শেষ হলে
child.on('exit', (code) => {
  console.log(`Child process exited with code ${code}`);
});
```

**Child Process (worker.js)**

```javascript
// Parent থেকে message receive
process.on('message', (message) => {
  console.log('Parent বলেছে:', message);
  
  if (message.type === 'TASK') {
    // Task প্রসেস করা
    const sum = message.data.reduce((a, b) => a + b, 0);
    
    // Result পাঠানো
    process.send({ type: 'RESULT', sum });
  }
});
```

### Practical Example: Heavy Computation

**Parent Process**

```javascript
import { fork } from 'child_process';

async function calculatePrimes(max) {
  return new Promise((resolve, reject) => {
    const worker = fork('prime-calculator.js');
    
    worker.send({ max });
    
    worker.on('message', (message) => {
      if (message.type === 'RESULT') {
        resolve(message.primes);
        worker.kill();
      }
    });
    
    worker.on('error', reject);
    
    // Timeout
    setTimeout(() => {
      worker.kill();
      reject(new Error('Timeout'));
    }, 30000);
  });
}

// ব্যবহার
console.log('Calculating primes...');
const primes = await calculatePrimes(1000000);
console.log(`Found ${primes.length} primes`);
```

**Worker Process (prime-calculator.js)**

```javascript
// Prime numbers calculate করা
function calculatePrimes(max) {
  const primes = [];
  
  for (let n = 2; n <= max; n++) {
    let isPrime = true;
    
    for (let i = 2; i <= Math.sqrt(n); i++) {
      if (n % i === 0) {
        isPrime = false;
        break;
      }
    }
    
    if (isPrime) {
      primes.push(n);
    }
    
    // Progress report (প্রতি 10000 numbers এ)
    if (n % 10000 === 0) {
      process.send({
        type: 'PROGRESS',
        current: n,
        max
      });
    }
  }
  
  return primes;
}

process.on('message', (message) => {
  const primes = calculatePrimes(message.max);
  process.send({ type: 'RESULT', primes });
});
```

---

## Methods এর মধ্যে পার্থক্য

### তুলনা সারণী

| Feature | exec | execFile | spawn | fork |
|---------|------|----------|-------|------|
| Shell ব্যবহার | ✅ হ্যাঁ | ❌ না | ❌ না | ❌ না |
| Streaming | ❌ না | ❌ না | ✅ হ্যাঁ | ✅ হ্যাঁ |
| Buffer limit | ✅ হ্যাঁ | ✅ হ্যাঁ | ❌ না | ❌ না |
| IPC channel | ❌ না | ❌ না | ❌ না | ✅ হ্যাঁ |
| Node.js only | ❌ না | ❌ না | ❌ না | ✅ হ্যাঁ |
| Command injection risk | ⚠️ উচ্চ | ✅ কম | ✅ কম | ✅ কম |

### কখন কোনটি ব্যবহার করবেন

```javascript
// ✅ exec - ছোট shell commands
exec('ls -la | grep txt', (error, stdout) => {
  console.log(stdout);
});

// ✅ execFile - নির্দিষ্ট executable, নিরাপদ
execFile('node', ['--version'], (error, stdout) => {
  console.log(stdout);
});

// ✅ spawn - বড় data, streaming
const cat = spawn('cat', ['large-file.txt']);
cat.stdout.pipe(process.stdout);

// ✅ fork - Node.js processes, IPC
const worker = fork('worker.js');
worker.send({ task: 'calculate' });
```

---

## Parent এবং Child Communication

### Message Passing (fork সহ)

```javascript
// Parent
import { fork } from 'child_process';

const child = fork('worker.js');

// Message পাঠানো
child.send({ command: 'start', params: { x: 10, y: 20 } });

// Message receive করা
child.on('message', (msg) => {
  console.log('Received:', msg);
});

// Child
process.on('message', (msg) => {
  if (msg.command === 'start') {
    const result = msg.params.x + msg.params.y;
    process.send({ result });
  }
});
```

### stdin/stdout Communication (spawn সহ)

```javascript
import { spawn } from 'child_process';

const python = spawn('python3', ['-u', 'script.py']);

// stdin এ data পাঠানো
python.stdin.write('10\n');
python.stdin.write('20\n');
python.stdin.end();

// stdout থেকে data পড়া
python.stdout.on('data', (data) => {
  console.log('Python output:', data.toString());
});
```

---

## IPC (Inter-Process Communication)

### Advanced IPC Example

```javascript
// Parent
import { fork } from 'child_process';

class WorkerPool {
  constructor(workerPath, poolSize = 4) {
    this.workers = [];
    this.tasks = [];
    this.currentWorker = 0;
    
    for (let i = 0; i < poolSize; i++) {
      const worker = fork(workerPath);
      worker.on('message', (msg) => this.handleMessage(msg, worker));
      this.workers.push({ process: worker, busy: false });
    }
  }
  
  async execute(task) {
    return new Promise((resolve, reject) => {
      const availableWorker = this.workers.find(w => !w.busy);
      
      if (availableWorker) {
        availableWorker.busy = true;
        availableWorker.process.send(task);
        availableWorker.resolve = resolve;
        availableWorker.reject = reject;
      } else {
        this.tasks.push({ task, resolve, reject });
      }
    });
  }
  
  handleMessage(msg, worker) {
    const workerInfo = this.workers.find(w => w.process === worker);
    
    if (msg.type === 'RESULT') {
      workerInfo.resolve?.(msg.data);
    } else if (msg.type === 'ERROR') {
      workerInfo.reject?.(new Error(msg.error));
    }
    
    workerInfo.busy = false;
    delete workerInfo.resolve;
    delete workerInfo.reject;
    
    // পরবর্তী task
    if (this.tasks.length > 0) {
      const { task, resolve, reject } = this.tasks.shift();
      workerInfo.busy = true;
      workerInfo.resolve = resolve;
      workerInfo.reject = reject;
      worker.send(task);
    }
  }
  
  destroy() {
    this.workers.forEach(w => w.process.kill());
  }
}

// ব্যবহার
const pool = new WorkerPool('worker.js', 4);

const results = await Promise.all([
  pool.execute({ operation: 'sum', numbers: [1, 2, 3] }),
  pool.execute({ operation: 'product', numbers: [2, 3, 4] }),
  pool.execute({ operation: 'sum', numbers: [5, 6, 7] })
]);

console.log('Results:', results);
pool.destroy();
```

---

## Child Process Events

```javascript
import { spawn } from 'child_process';

const child = spawn('node', ['script.js']);

// Process spawn হলে
child.on('spawn', () => {
  console.log('✅ Process spawned');
});

// stdout data
child.stdout.on('data', (data) => {
  console.log(`stdout: ${data}`);
});

// stderr data
child.stderr.on('data', (data) => {
  console.error(`stderr: ${data}`);
});

// Error (spawn failed)
child.on('error', (error) => {
  console.error('❌ Failed to start:', error.message);
});

// Process শেষ (code পাওয়ার পর)
child.on('exit', (code, signal) => {
  console.log(`Process exited with code ${code}, signal ${signal}`);
});

// সব stdio streams close হলে
child.on('close', (code, signal) => {
  console.log(`Process closed with code ${code}`);
});

// SIGTERM/SIGKILL এর আগে (Windows এ নয়)
child.on('disconnect', () => {
  console.log('IPC channel disconnected');
});
```

---

## Error Handling

### Common Errors এবং সমাধান

```javascript
import { spawn } from 'child_process';

function safeSpawn(command, args, options = {}) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, options);
    
    let stdout = '';
    let stderr = '';
    
    child.stdout?.on('data', (data) => {
      stdout += data.toString();
    });
    
    child.stderr?.on('data', (data) => {
      stderr += data.toString();
    });
    
    // Spawn error (command not found, etc.)
    child.on('error', (error) => {
      reject({
        type: 'SPAWN_ERROR',
        message: error.message,
        error
      });
    });
    
    child.on('close', (code, signal) => {
      if (code === 0) {
        resolve({ stdout, stderr, code });
      } else {
        reject({
          type: 'EXIT_ERROR',
          code,
          signal,
          stdout,
          stderr
        });
      }
    });
    
    // Timeout
    if (options.timeout) {
      setTimeout(() => {
        child.kill('SIGTERM');
        reject({
          type: 'TIMEOUT_ERROR',
          message: 'Process timeout'
        });
      }, options.timeout);
    }
  });
}

// ব্যবহার
try {
  const result = await safeSpawn('node', ['script.js'], {
    timeout: 5000
  });
  console.log('Success:', result.stdout);
} catch (error) {
  switch (error.type) {
    case 'SPAWN_ERROR':
      console.error('Command not found or failed to start');
      break;
    case 'EXIT_ERROR':
      console.error(`Process failed with code ${error.code}`);
      break;
    case 'TIMEOUT_ERROR':
      console.error('Process timeout');
      break;
  }
}
```

---

## Best Practices

### ✅ সবসময় Error Handling করুন

```javascript
const child = spawn('command');

child.on('error', (error) => {
  console.error('Error:', error.message);
});

child.on('exit', (code) => {
  if (code !== 0) {
    console.error(`Exited with code ${code}`);
  }
});
```

### ✅ Timeout সেট করুন

```javascript
import { spawn } from 'child_process';

const child = spawn('long-running-command');

const timeout = setTimeout(() => {
  child.kill('SIGTERM');
  console.log('Process killed due to timeout');
}, 30000); // 30 seconds

child.on('exit', () => {
  clearTimeout(timeout);
});
```

### ✅ Resource Cleanup করুন

```javascript
const children = [];

function cleanup() {
  children.forEach(child => {
    if (!child.killed) {
      child.kill('SIGTERM');
    }
  });
}

process.on('exit', cleanup);
process.on('SIGINT', cleanup);
process.on('SIGTERM', cleanup);
```

### ✅ নিরাপদ Command Execution

```javascript
// ❌ Dangerous - Command injection risk
exec(`ls ${userInput}`); // NEVER DO THIS!

// ✅ Safe - Arguments আলাদা
execFile('ls', [userInput]);

// ✅ Even safer - Input validation
const safeInput = userInput.replace(/[^a-zA-Z0-9]/g, '');
execFile('ls', [safeInput]);
```

---

## সাধারণ ভুল এবং সমাধান

### ❌ ভুল: Error Handling না করা

```javascript
// এটি করবেন না
const child = spawn('command-that-might-fail');
```

### ✅ সঠিক: Proper Error Handling

```javascript
const child = spawn('command');

child.on('error', (error) => {
  console.error('Spawn failed:', error.message);
});

child.on('exit', (code) => {
  if (code !== 0) {
    console.error('Process failed');
  }
});
```

### ❌ ভুল: Memory Leak (Child Processes পরিষ্কার না করা)

```javascript
// এটি করবেন না - processes accumulate হবে
setInterval(() => {
  spawn('some-command');
}, 1000);
```

### ✅ সঠিক: Proper Cleanup

```javascript
const children = new Set();

setInterval(() => {
  const child = spawn('some-command');
  children.add(child);
  
  child.on('exit', () => {
    children.delete(child);
  });
}, 1000);

process.on('exit', () => {
  children.forEach(child => child.kill());
});
```

### ❌ ভুল: exec() দিয়ে User Input

```javascript
// Command injection vulnerability!
exec(`rm -rf ${userProvidedPath}`);
```

### ✅ সঠিক: execFile() অথবা spawn() ব্যবহার

```javascript
// নিরাপদ
execFile('rm', ['-rf', userProvidedPath]);
```

---

## সারাংশ

Child processes Node.js এর শক্তিশালী feature যা বাহ্যিক commands চালাতে এবং CPU-intensive tasks করতে সাহায্য করে। এই lesson এ আমরা শিখলাম:

- ✅ `exec()` - shell commands (ছোট output)
- ✅ `execFile()` - নিরাপদ executable চালানো
- ✅ `spawn()` - streaming data সহ commands
- ✅ `fork()` - Node.js processes এবং IPC
- ✅ Error handling এবং timeout management
- ✅ নিরাপদ command execution

পরবর্তী lesson এ আমরা cluster module শিখব! 🚀

---

**পরবর্তী**: [Cluster Module](./27-cluster-module.md)
