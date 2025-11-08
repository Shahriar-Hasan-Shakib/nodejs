# Pub/Sub Patterns
> Publisher-Subscriber messaging patterns

## সূচিপত্র
- [Redis Pub/Sub](#redis-pubsub)
- [Event Emitters](#event-emitters)
- [Message Patterns](#patterns)

---

## Redis Pub/Sub

```javascript
import { createClient } from 'redis';

// Publisher
const publisher = createClient();
await publisher.connect();

await publisher.publish('notifications', JSON.stringify({
  type: 'new_order',
  orderId: '123'
}));

// Subscriber
const subscriber = createClient();
await subscriber.connect();

await subscriber.subscribe('notifications', (message) => {
  const data = JSON.parse(message);
  console.log('Received:', data);
});
```

---

## Event Emitters

```javascript
import { EventEmitter } from 'events';

class OrderService extends EventEmitter {
  async createOrder(data) {
    const order = await Order.create(data);
    this.emit('order:created', order);
    return order;
  }
}

const orderService = new OrderService();

orderService.on('order:created', async (order) => {
  console.log('Processing order:', order.id);
  await processPayment(order);
});

await orderService.createOrder({ userId: '123' });
```

---

## Patterns

### Fan-out

```javascript
// One publisher, multiple subscribers
publisher.publish('events', 'message');

subscriber1.subscribe('events', handleEvent);
subscriber2.subscribe('events', handleEvent);
subscriber3.subscribe('events', handleEvent);
```

### Topic-based

```javascript
// Subscribe to specific topics
await subscriber.subscribe('orders:created', handleOrderCreated);
await subscriber.subscribe('orders:shipped', handleOrderShipped);
await subscriber.subscribe('users:*', handleAllUserEvents);
```

---

**পরবর্তী**: [Singleton Pattern](../17-design-patterns/69-singleton-factory-patterns.md)
