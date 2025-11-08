# ১১. OS Module

> Operating System তথ্য এবং System Monitoring

## বিষয়সূচি
- [OS Module পরিচিতি](#os-module-পরিচিতি)
- [Platform এবং Architecture তথ্য](#platform-এবং-architecture-তথ্য)
- [CPU তথ্য](#cpu-তথ্য)
- [Memory তথ্য](#memory-তথ্য)
- [Network Interfaces](#network-interfaces)
- [System Uptime এবং User তথ্য](#system-uptime-এবং-user-তথ্য)
- [Temporary Directory](#temporary-directory)
- [System Monitoring Application](#system-monitoring-application)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)

---

## OS Module পরিচিতি

Node.js-এর `os` module operating system-related utility methods এবং properties প্রদান করে। এটি একটি built-in module, তাই কোনো ইনস্টলেশনের প্রয়োজন নেই।

**কেন OS Module ব্যবহার করবেন?**
- ✅ System information সংগ্রহ করতে
- ✅ Cross-platform compatibility ensure করতে
- ✅ System resources monitor করতে
- ✅ Environment-specific configuration তৈরি করতে

```javascript
// OS module import করা
import os from 'os';

// অথবা CommonJS syntax
// const os = require('os');

console.log('Operating System:', os.type());
console.log('Platform:', os.platform());
```

---

## Platform এবং Architecture তথ্য

### os.platform()

Operating system platform নির্ধারণ করে।

```javascript
import os from 'os';

const platform = os.platform();
console.log('Platform:', platform);

// Platform-specific code লেখা
switch (platform) {
  case 'win32':
    console.log('Running on Windows');
    break;
  case 'darwin':
    console.log('Running on macOS');
    break;
  case 'linux':
    console.log('Running on Linux');
    break;
  default:
    console.log('Unknown platform:', platform);
}
```

**Possible return values:**
- `'win32'` - Windows
- `'darwin'` - macOS
- `'linux'` - Linux
- `'freebsd'` - FreeBSD
- `'openbsd'` - OpenBSD
- `'sunos'` - SunOS
- `'aix'` - AIX

### os.arch()

CPU architecture return করে।

```javascript
import os from 'os';

const arch = os.arch();
console.log('Architecture:', arch);

// Architecture-specific logic
if (arch === 'x64') {
  console.log('64-bit system');
} else if (arch === 'arm64') {
  console.log('ARM 64-bit system (e.g., Apple Silicon)');
}
```

**Possible return values:**
- `'x64'` - 64-bit x86
- `'arm64'` - 64-bit ARM
- `'ia32'` - 32-bit x86
- `'arm'` - 32-bit ARM

### os.type()

Operating system name return করে।

```javascript
import os from 'os';

console.log('OS Type:', os.type());
// Output examples:
// 'Linux' on Linux
// 'Darwin' on macOS
// 'Windows_NT' on Windows
```

### os.release()

Operating system release version return করে।

```javascript
import os from 'os';

console.log('OS Release:', os.release());
// Example: '5.15.0-86-generic' on Linux
// Example: '10.0.22621' on Windows 11
```

---

## CPU তথ্য

### os.cpus()

System-এর সব CPU/cores সম্পর্কে তথ্য return করে।

```javascript
import os from 'os';

const cpus = os.cpus();

console.log('Number of CPU cores:', cpus.length);
console.log('\nFirst CPU details:');
console.log('Model:', cpus[0].model);
console.log('Speed:', cpus[0].speed, 'MHz');

// সব CPUs এর average speed calculate করা
const avgSpeed = cpus.reduce((sum, cpu) => sum + cpu.speed, 0) / cpus.length;
console.log('\nAverage CPU Speed:', avgSpeed.toFixed(2), 'MHz');

// CPU usage information
cpus.forEach((cpu, index) => {
  const total = Object.values(cpu.times).reduce((a, b) => a + b, 0);
  const idle = cpu.times.idle;
  const usage = ((total - idle) / total * 100).toFixed(2);
  
  console.log(`\nCore ${index}:`);
  console.log(`  Model: ${cpu.model}`);
  console.log(`  Speed: ${cpu.speed} MHz`);
  console.log(`  Usage: ${usage}%`);
});
```

**CPU object structure:**
```javascript
{
  model: 'Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz',
  speed: 2600, // MHz
  times: {
    user: 252020,    // CPU user mode-এ যত সময় spent করেছে
    nice: 0,         // Nice priority process-এ সময়
    sys: 30340,      // System mode-এ সময়
    idle: 1070356,   // Idle mode-এ সময়
    irq: 0           // IRQ handling-এ সময়
  }
}
```

### CPU Load Average

```javascript
import os from 'os';

// Load average পাওয়া (শুধু Unix-like systems)
const loadAvg = os.loadavg();

console.log('Load Average:');
console.log('  1 minute:', loadAvg[0].toFixed(2));
console.log('  5 minutes:', loadAvg[1].toFixed(2));
console.log('  15 minutes:', loadAvg[2].toFixed(2));

// Load average interpret করা
const cpuCount = os.cpus().length;
const load1min = loadAvg[0];

if (load1min > cpuCount) {
  console.log('⚠️ System is under heavy load');
} else if (load1min > cpuCount * 0.7) {
  console.log('⚠️ System load is high');
} else {
  console.log('✅ System load is normal');
}
```

**Note:** `loadavg()` Windows-এ `[0, 0, 0]` return করে কারণ Windows load average support করে না।

---

## Memory তথ্য

### os.totalmem() এবং os.freemem()

System memory information পাওয়া।

```javascript
import os from 'os';

// Total memory (bytes এ)
const totalMem = os.totalmem();
// Free memory (bytes এ)
const freeMem = os.freemem();
// Used memory calculate করা
const usedMem = totalMem - freeMem;

// Bytes থেকে GB-তে convert করা
const toGB = (bytes) => (bytes / 1024 / 1024 / 1024).toFixed(2);

console.log('Memory Information:');
console.log('  Total:', toGB(totalMem), 'GB');
console.log('  Free:', toGB(freeMem), 'GB');
console.log('  Used:', toGB(usedMem), 'GB');
console.log('  Usage:', ((usedMem / totalMem) * 100).toFixed(2) + '%');

// Memory warning check করা
const memUsagePercent = (usedMem / totalMem) * 100;

if (memUsagePercent > 90) {
  console.log('🔴 Critical: Memory usage very high!');
} else if (memUsagePercent > 75) {
  console.log('⚠️ Warning: Memory usage is high');
} else {
  console.log('✅ Memory usage is normal');
}
```

### Real-time Memory Monitoring

```javascript
import os from 'os';

// Memory monitor function
function monitorMemory() {
  const totalMem = os.totalmem();
  const freeMem = os.freemem();
  const usedMem = totalMem - freeMem;
  const usagePercent = ((usedMem / totalMem) * 100).toFixed(2);
  
  const toGB = (bytes) => (bytes / 1024 / 1024 / 1024).toFixed(2);
  
  console.clear();
  console.log('=== Memory Monitor ===');
  console.log('Total:', toGB(totalMem), 'GB');
  console.log('Used:', toGB(usedMem), 'GB');
  console.log('Free:', toGB(freeMem), 'GB');
  console.log('Usage:', usagePercent + '%');
  console.log('\nPress Ctrl+C to stop');
}

// প্রতি 2 সেকেন্ডে memory monitor করা
setInterval(monitorMemory, 2000);
monitorMemory(); // Immediately show করা
```

---

## Network Interfaces

### os.networkInterfaces()

System-এর সব network interfaces এর তথ্য পাওয়া।

```javascript
import os from 'os';

const networkInterfaces = os.networkInterfaces();

console.log('Network Interfaces:');

for (const [name, interfaces] of Object.entries(networkInterfaces)) {
  console.log(`\n${name}:`);
  
  interfaces.forEach(iface => {
    // IPv4 এবং IPv6 আলাদা করা
    if (iface.family === 'IPv4') {
      console.log(`  IPv4: ${iface.address}`);
      console.log(`  Netmask: ${iface.netmask}`);
      console.log(`  MAC: ${iface.mac}`);
      console.log(`  Internal: ${iface.internal}`);
    } else if (iface.family === 'IPv6') {
      console.log(`  IPv6: ${iface.address}`);
    }
  });
}
```

### Local IP Address পাওয়া

```javascript
import os from 'os';

function getLocalIPAddress() {
  const interfaces = os.networkInterfaces();
  
  for (const name of Object.keys(interfaces)) {
    for (const iface of interfaces[name]) {
      // Internal নয় এবং IPv4
      if (iface.family === 'IPv4' && !iface.internal) {
        return iface.address;
      }
    }
  }
  
  return 'localhost';
}

const localIP = getLocalIPAddress();
console.log('Local IP Address:', localIP);
console.log(`Server running at http://${localIP}:3000`);
```

### All IP Addresses পাওয়া

```javascript
import os from 'os';

function getAllIPAddresses() {
  const interfaces = os.networkInterfaces();
  const addresses = {
    ipv4: [],
    ipv6: []
  };
  
  for (const name of Object.keys(interfaces)) {
    for (const iface of interfaces[name]) {
      if (!iface.internal) {
        if (iface.family === 'IPv4') {
          addresses.ipv4.push(iface.address);
        } else if (iface.family === 'IPv6') {
          addresses.ipv6.push(iface.address);
        }
      }
    }
  }
  
  return addresses;
}

const addresses = getAllIPAddresses();
console.log('IPv4 Addresses:', addresses.ipv4);
console.log('IPv6 Addresses:', addresses.ipv6);
```

---

## System Uptime এবং User তথ্য

### os.uptime()

System boot হওয়ার পর থেকে কত সেকেন্ড চলছে তা return করে।

```javascript
import os from 'os';

const uptimeSeconds = os.uptime();

// Seconds থেকে human-readable format-এ convert করা
function formatUptime(seconds) {
  const days = Math.floor(seconds / 86400);
  const hours = Math.floor((seconds % 86400) / 3600);
  const minutes = Math.floor((seconds % 3600) / 60);
  const secs = Math.floor(seconds % 60);
  
  return `${days}d ${hours}h ${minutes}m ${secs}s`;
}

console.log('System Uptime:', formatUptime(uptimeSeconds));
console.log('Uptime (hours):', (uptimeSeconds / 3600).toFixed(2));
```

### os.hostname()

System hostname return করে।

```javascript
import os from 'os';

const hostname = os.hostname();
console.log('Hostname:', hostname);

// Server configuration-এ use করা
const serverConfig = {
  host: hostname,
  port: 3000,
  environment: process.env.NODE_ENV || 'development'
};

console.log('Server Config:', serverConfig);
```

### os.userInfo()

Current user সম্পর্কে তথ্য return করে।

```javascript
import os from 'os';

const userInfo = os.userInfo();

console.log('User Information:');
console.log('  Username:', userInfo.username);
console.log('  Home Directory:', userInfo.homedir);
console.log('  Shell:', userInfo.shell);
console.log('  UID:', userInfo.uid); // Unix-like systems only
console.log('  GID:', userInfo.gid); // Unix-like systems only
```

### os.homedir()

Current user-এর home directory path return করে।

```javascript
import os from 'os';
import path from 'path';

const homeDir = os.homedir();
console.log('Home Directory:', homeDir);

// User-specific config file path তৈরি করা
const configPath = path.join(homeDir, '.myapp', 'config.json');
console.log('Config Path:', configPath);
```

---

## Temporary Directory

### os.tmpdir()

Temporary files-এর জন্য default directory path return করে।

```javascript
import os from 'os';
import path from 'path';
import fs from 'fs/promises';

const tmpDir = os.tmpdir();
console.log('Temporary Directory:', tmpDir);

// Temporary file তৈরি করা
async function createTempFile() {
  const tempFilePath = path.join(tmpDir, `temp-${Date.now()}.txt`);
  
  await fs.writeFile(tempFilePath, 'This is a temporary file');
  console.log('Temporary file created:', tempFilePath);
  
  // File content পড়া
  const content = await fs.readFile(tempFilePath, 'utf8');
  console.log('Content:', content);
  
  // Cleanup: temporary file delete করা
  await fs.unlink(tempFilePath);
  console.log('Temporary file deleted');
}

createTempFile();
```

### Unique Temporary Directory তৈরি করা

```javascript
import os from 'os';
import path from 'path';
import fs from 'fs/promises';
import { randomBytes } from 'crypto';

async function createUniqueTempDir() {
  const tmpDir = os.tmpdir();
  const uniqueId = randomBytes(8).toString('hex');
  const uniqueTmpDir = path.join(tmpDir, `app-${uniqueId}`);
  
  // Directory তৈরি করা
  await fs.mkdir(uniqueTmpDir, { recursive: true });
  console.log('Unique temp directory created:', uniqueTmpDir);
  
  return uniqueTmpDir;
}

// ব্যবহার
createUniqueTempDir()
  .then(dir => console.log('Created:', dir))
  .catch(err => console.error('Error:', err));
```

---

## System Monitoring Application

Complete system monitoring tool তৈরি করা।

```javascript
import os from 'os';

class SystemMonitor {
  constructor() {
    this.startTime = Date.now();
  }
  
  // System information সংগ্রহ করা
  getSystemInfo() {
    return {
      platform: os.platform(),
      arch: os.arch(),
      type: os.type(),
      release: os.release(),
      hostname: os.hostname(),
      uptime: this.formatUptime(os.uptime())
    };
  }
  
  // CPU information
  getCPUInfo() {
    const cpus = os.cpus();
    const avgSpeed = cpus.reduce((sum, cpu) => sum + cpu.speed, 0) / cpus.length;
    
    return {
      model: cpus[0].model,
      cores: cpus.length,
      averageSpeed: avgSpeed,
      loadAverage: os.loadavg()
    };
  }
  
  // Memory information
  getMemoryInfo() {
    const totalMem = os.totalmem();
    const freeMem = os.freemem();
    const usedMem = totalMem - freeMem;
    
    return {
      total: this.formatBytes(totalMem),
      free: this.formatBytes(freeMem),
      used: this.formatBytes(usedMem),
      usagePercent: ((usedMem / totalMem) * 100).toFixed(2)
    };
  }
  
  // Network interfaces
  getNetworkInfo() {
    const interfaces = os.networkInterfaces();
    const result = {};
    
    for (const [name, ifaces] of Object.entries(interfaces)) {
      result[name] = ifaces
        .filter(iface => !iface.internal)
        .map(iface => ({
          family: iface.family,
          address: iface.address,
          mac: iface.mac
        }));
    }
    
    return result;
  }
  
  // Complete report
  generateReport() {
    return {
      timestamp: new Date().toISOString(),
      system: this.getSystemInfo(),
      cpu: this.getCPUInfo(),
      memory: this.getMemoryInfo(),
      network: this.getNetworkInfo()
    };
  }
  
  // Utility: bytes format করা
  formatBytes(bytes) {
    const sizes = ['Bytes', 'KB', 'MB', 'GB', 'TB'];
    if (bytes === 0) return '0 Bytes';
    const i = Math.floor(Math.log(bytes) / Math.log(1024));
    return (bytes / Math.pow(1024, i)).toFixed(2) + ' ' + sizes[i];
  }
  
  // Utility: uptime format করা
  formatUptime(seconds) {
    const days = Math.floor(seconds / 86400);
    const hours = Math.floor((seconds % 86400) / 3600);
    const minutes = Math.floor((seconds % 3600) / 60);
    return `${days}d ${hours}h ${minutes}m`;
  }
  
  // Live monitoring শুরু করা
  startMonitoring(interval = 5000) {
    console.log('🖥️  System Monitor Started\n');
    
    const monitor = () => {
      console.clear();
      const report = this.generateReport();
      
      console.log('=== System Monitor ===');
      console.log('Time:', new Date().toLocaleTimeString());
      console.log('\n--- System Info ---');
      console.log('Platform:', report.system.platform);
      console.log('Hostname:', report.system.hostname);
      console.log('Uptime:', report.system.uptime);
      
      console.log('\n--- CPU Info ---');
      console.log('Model:', report.cpu.model);
      console.log('Cores:', report.cpu.cores);
      console.log('Speed:', report.cpu.averageSpeed.toFixed(2), 'MHz');
      
      console.log('\n--- Memory Info ---');
      console.log('Total:', report.memory.total);
      console.log('Used:', report.memory.used);
      console.log('Free:', report.memory.free);
      console.log('Usage:', report.memory.usagePercent + '%');
      
      console.log('\n--- Network Interfaces ---');
      for (const [name, ifaces] of Object.entries(report.network)) {
        if (ifaces.length > 0) {
          console.log(`${name}:`);
          ifaces.forEach(iface => {
            console.log(`  ${iface.family}: ${iface.address}`);
          });
        }
      }
      
      console.log('\nPress Ctrl+C to stop');
    };
    
    monitor(); // Immediately run
    this.monitorInterval = setInterval(monitor, interval);
  }
  
  // Monitoring বন্ধ করা
  stopMonitoring() {
    if (this.monitorInterval) {
      clearInterval(this.monitorInterval);
      console.log('\n✅ System Monitor Stopped');
    }
  }
}

// ব্যবহার
const monitor = new SystemMonitor();

// Single report generate করা
const report = monitor.generateReport();
console.log(JSON.stringify(report, null, 2));

// অথবা live monitoring
// monitor.startMonitoring(3000); // প্রতি 3 সেকেন্ডে update

// Graceful shutdown
process.on('SIGINT', () => {
  monitor.stopMonitoring();
  process.exit(0);
});
```

---

## Best Practices

### ✅ DO: Cross-platform Code লেখা

```javascript
import os from 'os';
import path from 'path';

// ✅ Platform-independent path handling
const configDir = path.join(os.homedir(), '.myapp');

// ✅ Platform check করা
const isWindows = os.platform() === 'win32';
const pathSeparator = isWindows ? '\\' : '/';
```

### ✅ DO: Memory Usage Monitor করা

```javascript
import os from 'os';

function checkMemoryUsage() {
  const totalMem = os.totalmem();
  const freeMem = os.freemem();
  const usagePercent = ((totalMem - freeMem) / totalMem) * 100;
  
  if (usagePercent > 90) {
    console.warn('⚠️ High memory usage detected');
    // Trigger garbage collection বা cleanup
  }
}
```

### ✅ DO: Environment-specific Configuration

```javascript
import os from 'os';

const config = {
  platform: os.platform(),
  maxMemory: os.totalmem(),
  workers: os.cpus().length,
  tempDir: os.tmpdir()
};

// Worker count CPU cores অনুযায়ী set করা
const clusterWorkers = Math.max(1, os.cpus().length - 1);
```

### ❌ DON'T: Frequent Polling এড়িয়ে চলুন

```javascript
// ❌ এড়িয়ে চলুন: অতিরিক্ত frequent polling
setInterval(() => {
  const freeMem = os.freemem();
  console.log(freeMem);
}, 100); // 100ms interval খুব frequent

// ✅ ভালো: Reasonable interval ব্যবহার করুন
setInterval(() => {
  const freeMem = os.freemem();
  console.log(freeMem);
}, 5000); // 5 seconds reasonable
```

---

## Common Mistakes

### ❌ Mistake 1: Platform-specific Code

```javascript
// ❌ ভুল: Hardcoded paths
const configPath = 'C:\\Users\\username\\.myapp\\config.json';

// ✅ সঠিক: Platform-independent
import os from 'os';
import path from 'path';

const configPath = path.join(os.homedir(), '.myapp', 'config.json');
```

### ❌ Mistake 2: Memory Leak Check না করা

```javascript
// ❌ ভুল: Memory monitor করা হচ্ছে না
function processLargeData() {
  const data = new Array(1000000).fill('data');
  // Processing...
}

// ✅ সঠিক: Memory check করা
import os from 'os';

function processLargeData() {
  const freeMem = os.freemem();
  const requiredMem = 100 * 1024 * 1024; // 100MB
  
  if (freeMem < requiredMem) {
    throw new Error('Insufficient memory');
  }
  
  const data = new Array(1000000).fill('data');
  // Processing...
}
```

### ❌ Mistake 3: Load Average Windows-এ

```javascript
// ❌ ভুল: Windows-এ loadavg() check না করা
const loadAvg = os.loadavg()[0];
if (loadAvg > 5) {
  console.log('High load');
}

// ✅ সঠিক: Platform check করা
import os from 'os';

if (os.platform() !== 'win32') {
  const loadAvg = os.loadavg()[0];
  if (loadAvg > 5) {
    console.log('High load');
  }
} else {
  console.log('Load average not supported on Windows');
}
```

### ❌ Mistake 4: Bytes Formatting না করা

```javascript
// ❌ ভুল: Raw bytes দেখানো
console.log('Total Memory:', os.totalmem()); // 17179869184

// ✅ সঠিক: Human-readable format
function formatBytes(bytes) {
  const gb = (bytes / 1024 / 1024 / 1024).toFixed(2);
  return `${gb} GB`;
}

console.log('Total Memory:', formatBytes(os.totalmem())); // 16.00 GB
```

---

## সারাংশ

এই lesson-এ আমরা শিখেছি:

1. **Platform Info** - `os.platform()`, `os.arch()`, `os.type()`
2. **CPU Info** - `os.cpus()`, load average
3. **Memory Info** - `os.totalmem()`, `os.freemem()`
4. **Network Info** - `os.networkInterfaces()`, local IP address
5. **System Info** - `os.uptime()`, `os.hostname()`, `os.userInfo()`
6. **Temp Directory** - `os.tmpdir()` ব্যবহার
7. **System Monitoring** - Complete monitoring tool তৈরি করা

### কখন ব্যবহার করবেন

- ✅ System information দেখাতে
- ✅ Cross-platform applications তৈরিতে
- ✅ Resource monitoring এবং alerting
- ✅ Dynamic configuration (CPU cores অনুযায়ী workers)
- ✅ Environment-specific behavior

### কখন ব্যবহার করবেন না

- ❌ Simple applications যেখানে system info প্রয়োজন নেই
- ❌ Client-side browser JavaScript (os module শুধু Node.js-এ কাজ করে)

---

**পরবর্তী Lesson**: [১২. Events Module](./12-events-module.md) - Event-Driven Architecture এবং EventEmitter

**আগের Lesson**: [১০. Path Module](./10-path-module.md)

---

## References

- [Node.js OS Module Documentation](https://nodejs.org/api/os.html)
- [System Monitoring Best Practices](https://nodejs.org/en/docs/guides/simple-profiling/)
