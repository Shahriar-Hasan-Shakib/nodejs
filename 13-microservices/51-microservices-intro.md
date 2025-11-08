# Microservices Architecture
> Distributed system design patterns

## সূচিপত্র
- [Microservices কি](#microservices-কি)
- [Monolith vs Microservices](#monolith-vs-microservices)
- [Design Principles](#design-principles)
- [Communication Patterns](#communication-patterns)
- [Service Discovery](#service-discovery)

---

## Microservices কি

Microservices হল একটি architectural style যেখানে application কে ছোট, independent services-এ ভাগ করা হয়।

**বৈশিষ্ট্য:**
- Single responsibility
- Independently deployable
- Technology agnostic
- Decentralized data management
- Failure isolation

---

## Monolith vs Microservices

| Monolith | Microservices |
|----------|--------------|
| Single codebase | Multiple services |
| Tightly coupled | Loosely coupled |
| Scale entire app | Scale individual services |
| Simple deployment | Complex deployment |
| Single technology | Polyglot architecture |

---

## Design Principles

### 1. Single Responsibility

```javascript
// ❌ Monolith
app.post('/order', async (req, res) => {
  // Create order
  // Process payment
  // Update inventory
  // Send email
  // Generate invoice
});

// ✅ Microservices
// Order Service
app.post('/orders', createOrder);

// Payment Service
app.post('/payments', processPayment);

// Inventory Service
app.put('/inventory', updateInventory);

// Notification Service
app.post('/notifications', sendEmail);
```

### 2. API Gateway

```javascript
// API Gateway
import express from 'express';
import { createProxyMiddleware } from 'http-proxy-middleware';

const app = express();

// Route to services
app.use('/api/users', createProxyMiddleware({
  target: 'http://user-service:3001',
  changeOrigin: true
}));

app.use('/api/orders', createProxyMiddleware({
  target: 'http://order-service:3002',
  changeOrigin: true
}));

app.use('/api/products', createProxyMiddleware({
  target: 'http://product-service:3003',
  changeOrigin: true
}));

app.listen(3000);
```

---

## Communication Patterns

### 1. Synchronous (HTTP/REST)

```javascript
// Order Service
import axios from 'axios';

async function createOrder(userId, productId) {
  // Call User Service
  const user = await axios.get(`http://user-service/users/${userId}`);
  
  // Call Product Service
  const product = await axios.get(`http://product-service/products/${productId}`);
  
  // Create order
  const order = await Order.create({
    userId: user.data.id,
    productId: product.data.id,
    total: product.data.price
  });
  
  // Call Payment Service
  await axios.post('http://payment-service/payments', {
    orderId: order.id,
    amount: order.total
  });
  
  return order;
}
```

### 2. Asynchronous (Message Queue)

```javascript
// Order Service (Publisher)
import amqp from 'amqplib';

async function createOrder(data) {
  const order = await Order.create(data);
  
  // Publish event
  const connection = await amqp.connect('amqp://localhost');
  const channel = await connection.createChannel();
  
  await channel.assertQueue('order.created');
  channel.sendToQueue('order.created', Buffer.from(JSON.stringify(order)));
  
  return order;
}

// Payment Service (Consumer)
async function startConsumer() {
  const connection = await amqp.connect('amqp://localhost');
  const channel = await connection.createChannel();
  
  await channel.assertQueue('order.created');
  
  channel.consume('order.created', async (msg) => {
    const order = JSON.parse(msg.content.toString());
    await processPayment(order);
    channel.ack(msg);
  });
}
```

---

## Service Discovery

### Consul

```javascript
import Consul from 'consul';

const consul = new Consul({ host: 'localhost' });

// Register service
await consul.agent.service.register({
  id: 'order-service-1',
  name: 'order-service',
  address: 'localhost',
  port: 3002,
  check: {
    http: 'http://localhost:3002/health',
    interval: '10s'
  }
});

// Discover service
const services = await consul.catalog.service.nodes('order-service');
const service = services[0];
const url = `http://${service.ServiceAddress}:${service.ServicePort}`;
```

---

## Best Practices

✅ **Do:**
- Design services around business capabilities
- Use API Gateway for client access
- Implement circuit breakers
- Use asynchronous messaging
- Monitor and log everything
- Automate deployment

❌ **Don't:**
- Share databases between services
- Create too many small services
- Neglect monitoring
- Ignore network failures
- Skip testing

---

**পরবর্তী**: [API Gateway](./52-api-gateway.md)
