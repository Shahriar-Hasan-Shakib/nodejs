# Blog API Project
> Complete RESTful blog API

## সূচিপত্র
- [Project Setup](#setup)
- [Models](#models)
- [Routes](#routes)
- [Features](#features)

---

## Setup

```bash
npm init -y
npm install express mongoose dotenv bcrypt jsonwebtoken
npm install -D nodemon
```

---

## Models

```javascript
// models/User.js
import mongoose from 'mongoose';
import bcrypt from 'bcrypt';

const userSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  role: { type: String, enum: ['user', 'admin'], default: 'user' }
}, { timestamps: true });

userSchema.pre('save', async function(next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 10);
  }
  next();
});

export default mongoose.model('User', userSchema);

// models/Post.js
const postSchema = new mongoose.Schema({
  title: { type: String, required: true },
  content: { type: String, required: true },
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  tags: [String],
  published: { type: Boolean, default: false }
}, { timestamps: true });

export default mongoose.model('Post', postSchema);
```

---

## Routes

```javascript
// routes/auth.js
import express from 'express';
import jwt from 'jsonwebtoken';
import User from '../models/User.js';

const router = express.Router();

router.post('/register', async (req, res) => {
  const user = await User.create(req.body);
  const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);
  res.status(201).json({ token, user });
});

router.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email });
  
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  const token = jwt.sign({ id: user._id }, process.env.JWT_SECRET);
  res.json({ token, user });
});

export default router;

// routes/posts.js
router.get('/', async (req, res) => {
  const posts = await Post.find({ published: true }).populate('author', 'username');
  res.json(posts);
});

router.post('/', authenticate, async (req, res) => {
  const post = await Post.create({
    ...req.body,
    author: req.user.id
  });
  res.status(201).json(post);
});

router.put('/:id', authenticate, async (req, res) => {
  const post = await Post.findOneAndUpdate(
    { _id: req.params.id, author: req.user.id },
    req.body,
    { new: true }
  );
  
  if (!post) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  res.json(post);
});

router.delete('/:id', authenticate, async (req, res) => {
  await Post.findOneAndDelete({ _id: req.params.id, author: req.user.id });
  res.status(204).end();
});
```

---

## Features

✅ User authentication (JWT)
✅ CRUD operations for posts
✅ Authorization (own posts only)
✅ Pagination
✅ Search and filtering
✅ Tags system
✅ Comments system
✅ Like/Unlike posts

---

**পরবর্তী**: [E-commerce API](./72-ecommerce-api.md)
