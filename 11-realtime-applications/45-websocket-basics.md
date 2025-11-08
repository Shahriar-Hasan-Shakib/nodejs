# WebSocket Basics
> Real-time bidirectional communication

## সূচিপত্র
- [WebSocket কি](#websocket-কি)
- [WebSocket vs HTTP](#websocket-vs-http)
- [ws Library](#ws-library)
- [Broadcasting](#broadcasting)
- [Authentication](#authentication)

---

## WebSocket কি

WebSocket হল একটি protocol যা client এবং server-এর মধ্যে real-time, bidirectional communication সক্ষম করে।

**Use Cases:**
- Chat applications
- Live notifications
- Real-time gaming
- Live sports updates
- Collaborative editing

---

## WebSocket vs HTTP

| HTTP | WebSocket |
|------|-----------|
| Request-Response | Bidirectional |
| Stateless | Stateful connection |
| High overhead | Low overhead |
| Polling required | Push-based |

---

## ws Library

```bash
npm install ws
```

### Server

```javascript
import { WebSocketServer } from 'ws';

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('Client connected');
  
  // Receive message
  ws.on('message', (data) => {
    console.log('Received:', data.toString());
    
    // Send response
    ws.send(`Echo: ${data}`);
  });
  
  // Handle close
  ws.on('close', () => {
    console.log('Client disconnected');
  });
  
  // Handle error
  ws.on('error', (error) => {
    console.error('WebSocket error:', error);
  });
  
  // Send welcome message
  ws.send('Welcome to WebSocket server!');
});
```

### Client

```javascript
const ws = new WebSocket('ws://localhost:8080');

ws.onopen = () => {
  console.log('Connected');
  ws.send('Hello Server!');
};

ws.onmessage = (event) => {
  console.log('Received:', event.data);
};

ws.onerror = (error) => {
  console.error('Error:', error);
};

ws.onclose = () => {
  console.log('Disconnected');
};
```

---

## Broadcasting

```javascript
// Broadcast to all clients
wss.clients.forEach((client) => {
  if (client.readyState === WebSocket.OPEN) {
    client.send(message);
  }
});

// Broadcast except sender
wss.on('connection', (ws) => {
  ws.on('message', (data) => {
    wss.clients.forEach((client) => {
      if (client !== ws && client.readyState === WebSocket.OPEN) {
        client.send(data);
      }
    });
  });
});
```

---

## Authentication

```javascript
import { WebSocketServer } from 'ws';
import jwt from 'jsonwebtoken';

const wss = new WebSocketServer({ noServer: true });

server.on('upgrade', (request, socket, head) => {
  // Parse token from query or header
  const token = new URL(request.url, 'ws://localhost').searchParams.get('token');
  
  try {
    const user = jwt.verify(token, process.env.JWT_SECRET);
    
    wss.handleUpgrade(request, socket, head, (ws) => {
      ws.user = user;
      wss.emit('connection', ws, request);
    });
  } catch (error) {
    socket.write('HTTP/1.1 401 Unauthorized\r\n\r\n');
    socket.destroy();
  }
});

wss.on('connection', (ws) => {
  console.log('User connected:', ws.user);
});
```

---

**পরবর্তী**: [Socket.IO](./46-socketio.md)
