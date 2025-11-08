# GraphQL with Express
> Integrating GraphQL with Express

## সূচিপত্র
- [Setup](#setup)
- [Database Integration](#database-integration)
- [Authentication](#authentication)
- [Advanced Features](#advanced-features)

---

## Setup

```bash
npm install express @apollo/server @apollo/server-express graphql
```

```javascript
import express from 'express';
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import cors from 'cors';
import bodyParser from 'body-parser';

const app = express();

// Type definitions
const typeDefs = `#graphql
  type User {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    users: [User!]!
  }
`;

// Resolvers
const resolvers = {
  Query: {
    users: () => users
  }
};

// Apollo Server
const server = new ApolloServer({
  typeDefs,
  resolvers
});

await server.start();

// Middleware
app.use(cors());
app.use(bodyParser.json());
app.use('/graphql', expressMiddleware(server));

app.listen(4000, () => {
  console.log('Server running on http://localhost:4000/graphql');
});
```

---

## Database Integration

```javascript
import mongoose from 'mongoose';

// User Model
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  age: Number
});

const User = mongoose.model('User', userSchema);

// Type definitions
const typeDefs = `#graphql
  type User {
    id: ID!
    name: String!
    email: String!
    age: Int
  }

  type Query {
    users: [User!]!
    user(id: ID!): User
  }

  type Mutation {
    createUser(name: String!, email: String!, age: Int): User!
    updateUser(id: ID!, name: String, email: String, age: Int): User!
    deleteUser(id: ID!): Boolean!
  }
`;

// Resolvers
const resolvers = {
  Query: {
    users: async () => {
      return await User.find();
    },
    user: async (parent, { id }) => {
      return await User.findById(id);
    }
  },
  Mutation: {
    createUser: async (parent, args) => {
      const user = new User(args);
      await user.save();
      return user;
    },
    updateUser: async (parent, { id, ...updates }) => {
      return await User.findByIdAndUpdate(id, updates, { new: true });
    },
    deleteUser: async (parent, { id }) => {
      await User.findByIdAndDelete(id);
      return true;
    }
  }
};
```

---

## Authentication

```javascript
import jwt from 'jsonwebtoken';

// Context with authentication
app.use('/graphql', expressMiddleware(server, {
  context: async ({ req }) => {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (token) {
      try {
        const user = jwt.verify(token, process.env.JWT_SECRET);
        return { user };
      } catch (error) {
        console.error('Invalid token');
      }
    }
    
    return {};
  }
}));

// Protected resolver
const resolvers = {
  Query: {
    me: (parent, args, context) => {
      if (!context.user) {
        throw new Error('Not authenticated');
      }
      return context.user;
    }
  },
  Mutation: {
    login: async (parent, { email, password }) => {
      const user = await User.findOne({ email });
      if (!user) throw new Error('User not found');
      
      const valid = await bcrypt.compare(password, user.password);
      if (!valid) throw new Error('Invalid password');
      
      const token = jwt.sign(
        { id: user.id, email: user.email },
        process.env.JWT_SECRET
      );
      
      return { token, user };
    }
  }
};
```

---

## Advanced Features

### DataLoader (N+1 problem সমাধান)

```bash
npm install dataloader
```

```javascript
import DataLoader from 'dataloader';

// Batch loading function
const batchUsers = async (ids) => {
  const users = await User.find({ _id: { $in: ids } });
  return ids.map(id => users.find(u => u.id === id.toString()));
};

// Context with DataLoader
context: async ({ req }) => {
  return {
    loaders: {
      user: new DataLoader(batchUsers)
    }
  };
}

// Resolver using DataLoader
const resolvers = {
  Post: {
    author: (parent, args, context) => {
      return context.loaders.user.load(parent.authorId);
    }
  }
};
```

### Subscriptions

```graphql
type Subscription {
  postCreated: Post!
}
```

```javascript
import { PubSub } from 'graphql-subscriptions';

const pubsub = new PubSub();

const resolvers = {
  Mutation: {
    createPost: async (parent, args) => {
      const post = await Post.create(args);
      pubsub.publish('POST_CREATED', { postCreated: post });
      return post;
    }
  },
  Subscription: {
    postCreated: {
      subscribe: () => pubsub.asyncIterator(['POST_CREATED'])
    }
  }
};
```

---

**পরবর্তী**: [GraphQL Best Practices](./50-graphql-best-practices.md)
