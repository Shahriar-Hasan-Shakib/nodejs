# Monitoring এবং Logging
> Production monitoring এবং structured logging

## সূচিপত্র
- [Winston Logger](#winston-logger)
- [Morgan HTTP Logger](#morgan)
- [APM Tools](#apm-tools)
- [Health Checks](#health-checks)
- [Metrics](#metrics)

---

## Winston Logger

```bash
npm install winston
```

```javascript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Development console
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

// Usage
logger.info('User logged in', { userId: 123 });
logger.error('Database error', { error: err.message });
```

---

## Morgan HTTP Logger

```bash
npm install morgan
```

```javascript
import morgan from 'morgan';
import fs from 'fs';
import path from 'path';

// Access log
const accessLogStream = fs.createWriteStream(
  path.join('logs', 'access.log'),
  { flags: 'a' }
);

app.use(morgan('combined', { stream: accessLogStream }));

// Custom format
morgan.token('body', (req) => JSON.stringify(req.body));
app.use(morgan(':method :url :status :body'));
```

---

## APM Tools

### PM2

```bash
npm install -g pm2

pm2 start app.js
pm2 monit  # real-time monitoring
pm2 logs   # view logs
```

### New Relic / Datadog

```javascript
// newrelic.js
import newrelic from 'newrelic';

// app.js
import './newrelic.js';
```

---

## Health Checks

```javascript
app.get('/health', async (req, res) => {
  const health = {
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    checks: {}
  };
  
  // Database check
  try {
    await db.ping();
    health.checks.database = 'OK';
  } catch (error) {
    health.checks.database = 'FAIL';
    health.status = 'DEGRADED';
  }
  
  // Redis check
  try {
    await redis.ping();
    health.checks.redis = 'OK';
  } catch (error) {
    health.checks.redis = 'FAIL';
    health.status = 'DEGRADED';
  }
  
  res.status(health.status === 'OK' ? 200 : 503).json(health);
});
```

---

## Metrics

```javascript
import prometheus from 'prom-client';

// Metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code']
});

const httpRequestTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status_code']
});

// Middleware
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .observe(duration);
    httpRequestTotal
      .labels(req.method, req.route?.path || req.path, res.statusCode)
      .inc();
  });
  
  next();
});

// Expose metrics
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});
```

---

**পরবর্তী**: [WebSocket Basics](../11-realtime-applications/45-websocket-basics.md)
