# Social Media API
> Instagram-like social platform

## বৈশিষ্ট্য

✅ User profiles and follow system
✅ Posts with images
✅ Like and comment system
✅ News feed algorithm
✅ Stories feature
✅ Direct messaging
✅ Hashtags and mentions
✅ Search functionality

## Models

```javascript
const userSchema = new mongoose.Schema({
  username: { type: String, unique: true },
  email: { type: String, unique: true },
  bio: String,
  avatar: String,
  followers: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  following: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  posts: Number,
  verified: { type: Boolean, default: false }
});

const postSchema = new mongoose.Schema({
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  caption: String,
  images: [String],
  likes: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  comments: [{
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    text: String,
    timestamp: Date
  }],
  hashtags: [String],
  createdAt: { type: Date, default: Date.now }
});

const storySchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  media: String,
  expiresAt: { type: Date, default: () => Date.now() + 24*60*60*1000 }
});
```

## Feed Algorithm

```javascript
router.get('/feed', authenticate, async (req, res) => {
  const user = await User.findById(req.user.id);
  
  const posts = await Post.find({
    author: { $in: user.following }
  })
  .populate('author', 'username avatar')
  .sort({ createdAt: -1 })
  .limit(20);
  
  res.json(posts);
});
```

---

**পরবর্তী**: [Node.js 22 Features](../19-latest-features/76-nodejs-22-features.md)
