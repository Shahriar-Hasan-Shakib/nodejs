# Real-time Chat Application
> WebSocket-based chat system

## বৈশিষ্ট্য

✅ Real-time messaging
✅ Private and group chats
✅ File sharing
✅ Typing indicators
✅ Read receipts
✅ Message history
✅ User presence (online/offline)
✅ Push notifications

## Architecture

```javascript
// Server setup
import express from 'express';
import { createServer } from 'http';
import { Server } from 'socket.io';
import mongoose from 'mongoose';

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, {
  cors: { origin: process.env.CLIENT_URL }
});

// Socket authentication
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  try {
    const user = jwt.verify(token, process.env.JWT_SECRET);
    socket.userId = user.id;
    next();
  } catch (error) {
    next(new Error('Authentication error'));
  }
});

// Connection handling
io.on('connection', (socket) => {
  console.log('User connected:', socket.userId);
  
  // Join user's rooms
  socket.join(`user:${socket.userId}`);
  
  // Handle events
  socket.on('send_message', async (data) => {
    const message = await Message.create({
      sender: socket.userId,
      receiver: data.receiverId,
      content: data.content
    });
    
    io.to(`user:${data.receiverId}`).emit('new_message', message);
  });
  
  socket.on('typing', (data) => {
    socket.to(`user:${data.receiverId}`).emit('user_typing', {
      userId: socket.userId
    });
  });
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.userId);
  });
});
```

## Models

```javascript
const messageSchema = new mongoose.Schema({
  sender: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  receiver: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  content: String,
  read: { type: Boolean, default: false },
  timestamp: { type: Date, default: Date.now }
});

const roomSchema = new mongoose.Schema({
  name: String,
  members: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  lastMessage: { type: mongoose.Schema.Types.ObjectId, ref: 'Message' }
});
```

---

**পরবর্তী**: [Task Management API](./74-task-management.md)
