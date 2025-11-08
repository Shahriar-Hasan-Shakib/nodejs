# Task Management System
> Project management API

## বৈশিষ্ট্য

✅ Projects and tasks
✅ Team collaboration
✅ Task assignments
✅ Due dates and priorities
✅ Comments and attachments
✅ Activity tracking
✅ Notifications

## Models

```javascript
const projectSchema = new mongoose.Schema({
  name: String,
  description: String,
  owner: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  members: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  status: { type: String, enum: ['active', 'completed', 'archived'] }
});

const taskSchema = new mongoose.Schema({
  title: String,
  description: String,
  project: { type: mongoose.Schema.Types.ObjectId, ref: 'Project' },
  assignee: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  status: { type: String, enum: ['todo', 'in-progress', 'done'] },
  priority: { type: String, enum: ['low', 'medium', 'high'] },
  dueDate: Date,
  tags: [String]
});

const commentSchema = new mongoose.Schema({
  task: { type: mongoose.Schema.Types.ObjectId, ref: 'Task' },
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  content: String,
  timestamp: { type: Date, default: Date.now }
});
```

## API Endpoints

```javascript
// Projects
GET    /api/projects
POST   /api/projects
GET    /api/projects/:id
PUT    /api/projects/:id
DELETE /api/projects/:id

// Tasks
GET    /api/projects/:projectId/tasks
POST   /api/projects/:projectId/tasks
GET    /api/tasks/:id
PUT    /api/tasks/:id
DELETE /api/tasks/:id

// Comments
GET    /api/tasks/:taskId/comments
POST   /api/tasks/:taskId/comments
```

---

**পরবর্তী**: [Social Media API](./75-social-media-api.md)
