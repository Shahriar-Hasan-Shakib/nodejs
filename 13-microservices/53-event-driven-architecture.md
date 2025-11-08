# Event-Driven Architecture
> Asynchronous communication with events

## সূচিপত্র
- [Event-Driven Architecture কি](#eda-কি)
- [Message Brokers](#message-brokers)
- [RabbitMQ](#rabbitmq)
- [Event Sourcing](#event-sourcing)
- [CQRS Pattern](#cqrs)

---

## EDA কি

Event-Driven Architecture (EDA) হল একটি pattern যেখানে services events-এর মাধ্যমে communicate করে।

**সুবিধা:**
- Loose coupling
- Scalability
- Resilience
- Real-time processing
- Event history

---

## Message Brokers

### RabbitMQ vs Kafka

| RabbitMQ | Kafka |
|----------|-------|
| Message broker | Event streaming |
| Push-based | Pull-based |
| Message queues | Topics/Partitions |
| Low latency | High throughput |
| Traditional messaging | Event log |

---

## RabbitMQ

```bash
npm install amqplib
```

### Publisher

```javascript
import amqp from 'amqplib';

class EventPublisher {
  constructor() {
    this.connection = null;
    this.channel = null;
  }
  
  async connect() {
    this.connection = await amqp.connect('amqp://localhost');
    this.channel = await this.connection.createChannel();
  }
  
  async publish(exchange, routingKey, data) {
    await this.channel.assertExchange(exchange, 'topic', { durable: true });
    
    this.channel.publish(
      exchange,
      routingKey,
      Buffer.from(JSON.stringify(data)),
      { persistent: true }
    );
  }
  
  async close() {
    await this.channel.close();
    await this.connection.close();
  }
}

// Usage
const publisher = new EventPublisher();
await publisher.connect();

await publisher.publish('orders', 'order.created', {
  orderId: '123',
  userId: '456',
  total: 99.99
});
```

### Consumer

```javascript
class EventConsumer {
  constructor() {
    this.connection = null;
    this.channel = null;
  }
  
  async connect() {
    this.connection = await amqp.connect('amqp://localhost');
    this.channel = await this.connection.createChannel();
  }
  
  async subscribe(exchange, queue, routingKeys, handler) {
    await this.channel.assertExchange(exchange, 'topic', { durable: true });
    await this.channel.assertQueue(queue, { durable: true });
    
    // Bind routing keys
    for (const key of routingKeys) {
      await this.channel.bindQueue(queue, exchange, key);
    }
    
    // Consume messages
    this.channel.consume(queue, async (msg) => {
      if (msg) {
        const data = JSON.parse(msg.content.toString());
        
        try {
          await handler(data);
          this.channel.ack(msg);
        } catch (error) {
          console.error('Handler error:', error);
          this.channel.nack(msg, false, true); // Requeue
        }
      }
    });
  }
}

// Payment Service
const consumer = new EventConsumer();
await consumer.connect();

await consumer.subscribe(
  'orders',
  'payment-queue',
  ['order.created'],
  async (data) => {
    console.log('Processing payment for order:', data.orderId);
    // Process payment logic
  }
);

// Notification Service
await consumer.subscribe(
  'orders',
  'notification-queue',
  ['order.created', 'order.shipped'],
  async (data) => {
    console.log('Sending notification:', data);
    // Send email/SMS
  }
);
```

---

## Event Sourcing

```javascript
// Event Store
class EventStore {
  constructor() {
    this.events = [];
  }
  
  append(event) {
    event.timestamp = new Date();
    event.version = this.events.length + 1;
    this.events.push(event);
  }
  
  getEvents(aggregateId) {
    return this.events.filter(e => e.aggregateId === aggregateId);
  }
}

// Order Aggregate
class Order {
  constructor(id) {
    this.id = id;
    this.status = 'PENDING';
    this.items = [];
    this.total = 0;
  }
  
  // Commands
  create(userId, items) {
    return {
      type: 'ORDER_CREATED',
      aggregateId: this.id,
      data: { userId, items }
    };
  }
  
  confirm() {
    if (this.status !== 'PENDING') {
      throw new Error('Cannot confirm order');
    }
    
    return {
      type: 'ORDER_CONFIRMED',
      aggregateId: this.id
    };
  }
  
  // Apply events
  apply(event) {
    switch (event.type) {
      case 'ORDER_CREATED':
        this.status = 'PENDING';
        this.items = event.data.items;
        this.total = event.data.items.reduce((sum, item) => sum + item.price, 0);
        break;
        
      case 'ORDER_CONFIRMED':
        this.status = 'CONFIRMED';
        break;
        
      case 'ORDER_SHIPPED':
        this.status = 'SHIPPED';
        break;
    }
  }
  
  // Rebuild from events
  static fromEvents(events) {
    const order = new Order(events[0].aggregateId);
    events.forEach(event => order.apply(event));
    return order;
  }
}
```

---

## CQRS

```javascript
// Write Model (Commands)
class OrderCommandService {
  constructor(eventStore) {
    this.eventStore = eventStore;
  }
  
  async createOrder(userId, items) {
    const order = new Order(generateId());
    const event = order.create(userId, items);
    
    this.eventStore.append(event);
    await this.publishEvent(event);
    
    return order.id;
  }
}

// Read Model (Queries)
class OrderQueryService {
  constructor(db) {
    this.db = db;
  }
  
  async getOrder(orderId) {
    return await this.db.orders.findOne({ id: orderId });
  }
  
  async getUserOrders(userId) {
    return await this.db.orders.find({ userId });
  }
}

// Event Projector
class OrderProjector {
  constructor(db) {
    this.db = db;
  }
  
  async project(event) {
    switch (event.type) {
      case 'ORDER_CREATED':
        await this.db.orders.insertOne({
          id: event.aggregateId,
          userId: event.data.userId,
          items: event.data.items,
          status: 'PENDING',
          createdAt: event.timestamp
        });
        break;
        
      case 'ORDER_CONFIRMED':
        await this.db.orders.updateOne(
          { id: event.aggregateId },
          { $set: { status: 'CONFIRMED' } }
        );
        break;
    }
  }
}
```

---

**পরবর্তী**: [Caching Strategies](../14-performance-optimization/54-caching-strategies.md)
