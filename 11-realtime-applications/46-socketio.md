# Socket.IO
> Feature-rich WebSocket library

## সূচিপত্র
- [Socket.IO Setup](#setup)
- [Events](#events)
- [Rooms](#rooms)
- [Namespaces](#namespaces)
- [Broadcasting](#broadcasting)

---

## Setup

```bash
npm install socket.io socket.io-client
```

### Server

```javascript
import { Server } from 'socket.io';
import { createServer } from 'http';

const httpServer = createServer();
const io = new Server(httpServer, {
  cors: {
    origin: 'http://localhost:3000',
    methods: ['GET', 'POST']
  }
});

io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

httpServer.listen(3000);
```

### Client

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000');

socket.on('connect', () => {
  console.log('Connected:', socket.id);
});

socket.on('disconnect', () => {
  console.log('Disconnected');
});
```

---

## Events

```javascript
// Server
io.on('connection', (socket) => {
  // Listen to event
  socket.on('chat message', (msg) => {
    console.log('Message:', msg);
    
    // Send to sender
    socket.emit('message received', 'Got your message');
    
    // Send to all (including sender)
    io.emit('chat message', msg);
    
    // Send to all except sender
    socket.broadcast.emit('chat message', msg);
  });
  
  // Acknowledgment
  socket.on('message', (data, callback) => {
    console.log(data);
    callback({ status: 'ok' });
  });
});

// Client
socket.emit('chat message', 'Hello!');

socket.on('chat message', (msg) => {
  console.log('Message:', msg);
});

// With acknowledgment
socket.emit('message', 'Hello', (response) => {
  console.log(response); // { status: 'ok' }
});
```

---

## Rooms

```javascript
// Join room
socket.on('join room', (room) => {
  socket.join(room);
  console.log(`Socket ${socket.id} joined room ${room}`);
  
  // Notify room
  socket.to(room).emit('user joined', socket.id);
});

// Leave room
socket.on('leave room', (room) => {
  socket.leave(room);
  socket.to(room).emit('user left', socket.id);
});

// Send to room
socket.on('room message', ({ room, message }) => {
  io.to(room).emit('room message', message);
});

// Get all rooms
const rooms = io.sockets.adapter.rooms;
```

---

## Namespaces

```javascript
// Server
const adminNamespace = io.of('/admin');

adminNamespace.on('connection', (socket) => {
  console.log('Admin connected:', socket.id);
  
  socket.on('admin action', (data) => {
    // Handle admin action
  });
});

// Client
const adminSocket = io('http://localhost:3000/admin');

adminSocket.emit('admin action', { type: 'update' });
```

---

## Broadcasting

```javascript
// To all clients
io.emit('broadcast', 'message');

// To all except sender
socket.broadcast.emit('broadcast', 'message');

// To room
io.to('room1').emit('room message', 'message');

// To multiple rooms
io.to('room1').to('room2').emit('message', 'message');

// To all in namespace
io.of('/namespace').emit('message', 'message');
```

---

## Middleware

```javascript
// Authentication
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  
  try {
    const user = verifyToken(token);
    socket.user = user;
    next();
  } catch (error) {
    next(new Error('Authentication error'));
  }
});

// Client
const socket = io('http://localhost:3000', {
  auth: {
    token: 'your-jwt-token'
  }
});
```

---

**পরবর্তী**: [Real-time Chat Application](./47-realtime-chat-app.md)
