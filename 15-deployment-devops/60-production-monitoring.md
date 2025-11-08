# Production Monitoring
> Real-time monitoring and alerting

## সূচিপত্র
- [Application Monitoring](#application-monitoring)
- [Infrastructure Monitoring](#infrastructure-monitoring)
- [Log Aggregation](#log-aggregation)
- [Alerting](#alerting)
- [Tracing](#tracing)

---

## Application Monitoring

### PM2 Monitoring

```bash
pm2 start app.js --name myapp
pm2 monit  # Real-time monitoring
pm2 logs   # View logs
pm2 show myapp  # Detailed info
```

### New Relic

```bash
npm install newrelic
```

```javascript
// Load at app start
import newrelic from 'newrelic';

// Custom metrics
newrelic.recordMetric('Custom/UserRegistration', 1);

// Custom transactions
newrelic.startWebTransaction('customTransaction', function() {
  // Your code
  newrelic.endTransaction();
});
```

---

## Infrastructure Monitoring

### Prometheus + Grafana

```javascript
import prometheus from 'prom-client';

// Create metrics
const httpDuration = new prometheus.Histogram({
  name: 'http_request_duration_ms',
  help: 'Duration of HTTP requests in ms',
  labelNames: ['method', 'route', 'code']
});

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});
```

---

## Log Aggregation

### ELK Stack (Elasticsearch, Logstash, Kibana)

```javascript
import winston from 'winston';
import { ElasticsearchTransport } from 'winston-elasticsearch';

const logger = winston.createLogger({
  transports: [
    new ElasticsearchTransport({
      level: 'info',
      clientOpts: {
        node: 'http://localhost:9200'
      },
      index: 'logs'
    })
  ]
});
```

---

## Alerting

### PagerDuty Integration

```javascript
import axios from 'axios';

async function sendAlert(message, severity = 'error') {
  await axios.post('https://events.pagerduty.com/v2/enqueue', {
    routing_key: process.env.PAGERDUTY_KEY,
    event_action: 'trigger',
    payload: {
      summary: message,
      severity,
      source: 'nodejs-app'
    }
  });
}
```

---

## Tracing

### OpenTelemetry

```javascript
import { NodeTracerProvider } from '@opentelemetry/sdk-trace-node';
import { registerInstrumentations } from '@opentelemetry/instrumentation';

const provider = new NodeTracerProvider();
provider.register();

registerInstrumentations({
  instrumentations: [
    // Auto-instrument HTTP, Express, etc.
  ]
});
```

---

**পরবর্তী**: [TypeScript with Node.js](../16-advanced-topics/61-typescript-nodejs.md)
