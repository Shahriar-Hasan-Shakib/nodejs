# GraphQL Basics
> Modern API query language

## সূচিপত্র
- [GraphQL কি](#graphql-কি)
- [GraphQL vs REST](#graphql-vs-rest)
- [Schema এবং Types](#schema-types)
- [Queries এবং Mutations](#queries-mutations)
- [Apollo Server Setup](#apollo-server)

---

## GraphQL কি

GraphQL হল একটি query language এবং runtime যা API-এর জন্য। এটি client-কে শুধু প্রয়োজনীয় data request করতে দেয়।

**সুবিধা:**
- Single endpoint
- Flexible data fetching
- Strong typing
- No over-fetching/under-fetching
- Self-documenting

---

## GraphQL vs REST

| REST | GraphQL |
|------|---------|
| Multiple endpoints | Single endpoint |
| Fixed response structure | Flexible queries |
| Over-fetching common | Exact data needed |
| Versioning required | Schema evolution |

---

## Schema Types

```graphql
# Scalar types
String
Int
Float
Boolean
ID

# Object type
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  createdAt: String!
}

# Input type
input CreateUserInput {
  name: String!
  email: String!
  age: Int
}

# Enum
enum Role {
  USER
  ADMIN
  MODERATOR
}

# Query and Mutation
type Query {
  users: [User!]!
  user(id: ID!): User
  posts: [Post!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: CreateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}
```

---

## Queries এবং Mutations

### Query

```graphql
# Get all users
query {
  users {
    id
    name
    email
  }
}

# Get user by ID
query {
  user(id: "1") {
    id
    name
    posts {
      title
    }
  }
}

# With variables
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
  }
}
```

### Mutation

```graphql
mutation {
  createUser(input: {
    name: "John Doe"
    email: "john@example.com"
  }) {
    id
    name
  }
}

# With variables
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    id
    name
  }
}
```

---

## Apollo Server

```bash
npm install @apollo/server graphql
```

```javascript
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

// Type definitions
const typeDefs = `#graphql
  type User {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    users: [User!]!
    user(id: ID!): User
  }

  type Mutation {
    createUser(name: String!, email: String!): User!
  }
`;

// Sample data
const users = [
  { id: '1', name: 'John', email: 'john@example.com' },
  { id: '2', name: 'Jane', email: 'jane@example.com' }
];

// Resolvers
const resolvers = {
  Query: {
    users: () => users,
    user: (parent, args) => {
      return users.find(u => u.id === args.id);
    }
  },
  Mutation: {
    createUser: (parent, args) => {
      const newUser = {
        id: String(users.length + 1),
        name: args.name,
        email: args.email
      };
      users.push(newUser);
      return newUser;
    }
  }
};

// Create server
const server = new ApolloServer({
  typeDefs,
  resolvers
});

// Start server
const { url } = await startStandaloneServer(server, {
  listen: { port: 4000 }
});

console.log(`Server ready at ${url}`);
```

---

**পরবর্তী**: [GraphQL with Express](./49-graphql-express.md)
