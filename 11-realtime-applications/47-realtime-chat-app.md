# Real-time Chat Application
> Complete chat app with Socket.IO

## সূচিপত্র
- [Project Setup](#project-setup)
- [Server Implementation](#server-implementation)
- [Client Implementation](#client-implementation)
- [Features](#features)

---

## Project Setup

```bash
npm init -y
npm install express socket.io
npm install --save-dev nodemon
```

```json
{
  "scripts": {
    "dev": "nodemon server.js"
  }
}
```

---

## Server Implementation

```javascript
// server.js
import express from 'express';
import { createServer } from 'http';
import { Server } from 'socket.io';

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer);

app.use(express.static('public'));

const users = new Map();

io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  // User joins
  socket.on('user join', (username) => {
    users.set(socket.id, username);
    
    // Notify all users
    io.emit('user joined', {
      username,
      userCount: users.size
    });
    
    // Send user list
    socket.emit('user list', Array.from(users.values()));
  });
  
  // Chat message
  socket.on('chat message', (msg) => {
    const username = users.get(socket.id);
    
    io.emit('chat message', {
      username,
      message: msg,
      timestamp: new Date().toISOString()
    });
  });
  
  // Typing indicator
  socket.on('typing', () => {
    const username = users.get(socket.id);
    socket.broadcast.emit('user typing', username);
  });
  
  socket.on('stop typing', () => {
    socket.broadcast.emit('user stop typing');
  });
  
  // Private message
  socket.on('private message', ({ to, message }) => {
    const fromUser = users.get(socket.id);
    const toSocketId = Array.from(users.entries())
      .find(([_, username]) => username === to)?.[0];
    
    if (toSocketId) {
      io.to(toSocketId).emit('private message', {
        from: fromUser,
        message
      });
    }
  });
  
  // Disconnect
  socket.on('disconnect', () => {
    const username = users.get(socket.id);
    users.delete(socket.id);
    
    io.emit('user left', {
      username,
      userCount: users.size
    });
  });
});

httpServer.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

---

## Client Implementation

```html
<!-- public/index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>Chat App</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; }
    #app { max-width: 800px; margin: 20px auto; }
    #messages { 
      height: 400px; 
      border: 1px solid #ccc; 
      overflow-y: auto; 
      padding: 10px;
      margin-bottom: 10px;
    }
    .message { margin-bottom: 10px; }
    .message-username { font-weight: bold; }
    .message-time { color: #999; font-size: 12px; }
    #input-area { display: flex; gap: 10px; }
    #messageInput { flex: 1; padding: 10px; }
    #sendBtn { padding: 10px 20px; }
    #typing { color: #666; font-style: italic; min-height: 20px; }
  </style>
</head>
<body>
  <div id="app">
    <h1>Chat App</h1>
    <div id="userCount">Users: 0</div>
    <div id="messages"></div>
    <div id="typing"></div>
    <div id="input-area">
      <input id="messageInput" placeholder="Type a message..." />
      <button id="sendBtn">Send</button>
    </div>
  </div>

  <script src="/socket.io/socket.io.js"></script>
  <script>
    const socket = io();
    const messagesDiv = document.getElementById('messages');
    const messageInput = document.getElementById('messageInput');
    const sendBtn = document.getElementById('sendBtn');
    const typingDiv = document.getElementById('typing');
    const userCountDiv = document.getElementById('userCount');

    // Join with username
    const username = prompt('Enter your username:');
    socket.emit('user join', username);

    // Send message
    sendBtn.onclick = sendMessage;
    messageInput.onkeypress = (e) => {
      if (e.key === 'Enter') sendMessage();
    };

    function sendMessage() {
      const msg = messageInput.value.trim();
      if (msg) {
        socket.emit('chat message', msg);
        messageInput.value = '';
        socket.emit('stop typing');
      }
    }

    // Typing indicator
    let typingTimeout;
    messageInput.oninput = () => {
      socket.emit('typing');
      clearTimeout(typingTimeout);
      typingTimeout = setTimeout(() => {
        socket.emit('stop typing');
      }, 1000);
    };

    // Receive messages
    socket.on('chat message', (data) => {
      const msgDiv = document.createElement('div');
      msgDiv.className = 'message';
      msgDiv.innerHTML = `
        <span class="message-username">${data.username}:</span>
        ${data.message}
        <span class="message-time">${new Date(data.timestamp).toLocaleTimeString()}</span>
      `;
      messagesDiv.appendChild(msgDiv);
      messagesDiv.scrollTop = messagesDiv.scrollHeight;
    });

    // User joined
    socket.on('user joined', (data) => {
      userCountDiv.textContent = `Users: ${data.userCount}`;
      addSystemMessage(`${data.username} joined the chat`);
    });

    // User left
    socket.on('user left', (data) => {
      userCountDiv.textContent = `Users: ${data.userCount}`;
      addSystemMessage(`${data.username} left the chat`);
    });

    // Typing indicator
    socket.on('user typing', (username) => {
      typingDiv.textContent = `${username} is typing...`;
    });

    socket.on('user stop typing', () => {
      typingDiv.textContent = '';
    });

    function addSystemMessage(msg) {
      const msgDiv = document.createElement('div');
      msgDiv.style.color = '#666';
      msgDiv.style.fontStyle = 'italic';
      msgDiv.textContent = msg;
      messagesDiv.appendChild(msgDiv);
    }
  </script>
</body>
</html>
```

---

## Features

✅ Real-time messaging
✅ User join/leave notifications
✅ Typing indicators
✅ User count
✅ Message timestamps
✅ Private messaging support

---

**পরবর্তী**: [GraphQL Basics](../12-graphql/48-graphql-basics.md)
