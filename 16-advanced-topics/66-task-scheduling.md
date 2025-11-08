# Task Scheduling
> Cron jobs এবং scheduled tasks

## সূচিপত্র
- [node-cron](#node-cron)
- [Agenda](#agenda)
- [Bull Queue](#bull-queue)
- [Best Practices](#best-practices)

---

## node-cron

```bash
npm install node-cron
```

```javascript
import cron from 'node-cron';

// Run every minute
cron.schedule('* * * * *', () => {
  console.log('Running task every minute');
});

// Run every day at midnight
cron.schedule('0 0 * * *', () => {
  console.log('Daily cleanup task');
});

// Run every Monday at 9 AM
cron.schedule('0 9 * * MON', () => {
  console.log('Weekly report');
});

// Cron format: * * * * *
// ┬ ┬ ┬ ┬ ┬
// │ │ │ │ │
// │ │ │ │ └─ Day of week (0-7, 0=Sunday)
// │ │ │ └─── Month (1-12)
// │ │ └───── Day of month (1-31)
// │ └─────── Hour (0-23)
// └───────── Minute (0-59)
```

---

## Agenda

```bash
npm install agenda
```

```javascript
import Agenda from 'agenda';

const agenda = new Agenda({
  db: { address: 'mongodb://localhost/agenda' }
});

// Define job
agenda.define('send email', async (job) => {
  const { to, subject } = job.attrs.data;
  await sendEmail(to, subject);
});

// Schedule job
await agenda.start();
await agenda.schedule('in 5 minutes', 'send email', {
  to: 'user@example.com',
  subject: 'Hello'
});

// Recurring job
await agenda.every('1 day', 'daily cleanup');
```

---

## Bull Queue

```bash
npm install bull
```

```javascript
import Bull from 'bull';

const queue = new Bull('email', {
  redis: { host: 'localhost', port: 6379 }
});

// Add job
await queue.add({ email: 'user@example.com' });

// Process job
queue.process(async (job) => {
  await sendEmail(job.data.email);
});

// Scheduled job
await queue.add(
  { email: 'user@example.com' },
  { delay: 5000 } // 5 seconds
);

// Recurring job
await queue.add(
  { task: 'cleanup' },
  { repeat: { cron: '0 0 * * *' } }
);
```

---

## Best Practices

✅ Use queue for long-running tasks
✅ Implement job retry logic
✅ Monitor job failures
✅ Set appropriate timeouts
✅ Use separate workers for heavy tasks

---

**পরবর্তী**: [Web Scraping](./67-web-scraping.md)
