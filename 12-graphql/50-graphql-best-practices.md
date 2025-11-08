# GraphQL Best Practices
> Production-ready GraphQL patterns

## সূচিপত্র
- [Schema Design](#schema-design)
- [Error Handling](#error-handling)
- [Performance Optimization](#performance)
- [Security](#security)
- [Testing](#testing)

---

## Schema Design

### ✅ Best Practices

```graphql
# Use descriptive names
type User {
  id: ID!
  fullName: String!  # not just 'name'
  emailAddress: String!
}

# Use enums for fixed values
enum OrderStatus {
  PENDING
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
}

# Pagination
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

# Input objects for mutations
input CreateUserInput {
  name: String!
  email: String!
}
```

---

## Error Handling

```javascript
import { GraphQLError } from 'graphql';

// Custom error classes
class AuthenticationError extends GraphQLError {
  constructor(message) {
    super(message, {
      extensions: {
        code: 'UNAUTHENTICATED',
        http: { status: 401 }
      }
    });
  }
}

class ValidationError extends GraphQLError {
  constructor(message, field) {
    super(message, {
      extensions: {
        code: 'BAD_USER_INPUT',
        field,
        http: { status: 400 }
      }
    });
  }
}

// Usage in resolvers
const resolvers = {
  Query: {
    user: async (parent, { id }, context) => {
      if (!context.user) {
        throw new AuthenticationError('You must be logged in');
      }
      
      const user = await User.findById(id);
      if (!user) {
        throw new GraphQLError('User not found', {
          extensions: {
            code: 'NOT_FOUND',
            http: { status: 404 }
          }
        });
      }
      
      return user;
    }
  }
};
```

---

## Performance

### Query Complexity

```bash
npm install graphql-query-complexity
```

```javascript
import { getComplexity, simpleEstimator } from 'graphql-query-complexity';

const server = new ApolloServer({
  typeDefs,
  resolvers,
  plugins: [
    {
      async requestDidStart() {
        return {
          async didResolveOperation({ request, document }) {
            const complexity = getComplexity({
              schema,
              query: document,
              variables: request.variables,
              estimators: [simpleEstimator({ defaultComplexity: 1 })]
            });
            
            if (complexity > 1000) {
              throw new GraphQLError('Query too complex', {
                extensions: { code: 'QUERY_TOO_COMPLEX' }
              });
            }
          }
        };
      }
    }
  ]
});
```

### Query Depth Limiting

```bash
npm install graphql-depth-limit
```

```javascript
import depthLimit from 'graphql-depth-limit';

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [depthLimit(5)]
});
```

---

## Security

### Rate Limiting

```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
});

app.use('/graphql', limiter);
```

### Query Whitelisting (Persistent Queries)

```javascript
const server = new ApolloServer({
  typeDefs,
  resolvers,
  persistedQueries: {
    cache: new Map()
  }
});
```

### Field-level Authorization

```javascript
import { shield, rule } from 'graphql-shield';

const isAuthenticated = rule()(
  async (parent, args, context) => {
    return context.user !== null;
  }
);

const isAdmin = rule()(
  async (parent, args, context) => {
    return context.user?.role === 'ADMIN';
  }
);

const permissions = shield({
  Query: {
    users: isAuthenticated,
    adminDashboard: isAdmin
  },
  Mutation: {
    deleteUser: isAdmin
  }
});
```

---

## Testing

```javascript
import { ApolloServer } from '@apollo/server';

describe('GraphQL API', () => {
  let server;
  
  beforeAll(async () => {
    server = new ApolloServer({
      typeDefs,
      resolvers
    });
  });
  
  it('should fetch users', async () => {
    const result = await server.executeOperation({
      query: `
        query {
          users {
            id
            name
          }
        }
      `
    });
    
    expect(result.errors).toBeUndefined();
    expect(result.data.users).toBeInstanceOf(Array);
  });
  
  it('should create user', async () => {
    const result = await server.executeOperation({
      query: `
        mutation CreateUser($input: CreateUserInput!) {
          createUser(input: $input) {
            id
            name
          }
        }
      `,
      variables: {
        input: {
          name: 'John',
          email: 'john@example.com'
        }
      }
    });
    
    expect(result.errors).toBeUndefined();
    expect(result.data.createUser).toHaveProperty('id');
  });
});
```

---

**পরবর্তী**: [Microservices Architecture](../13-microservices/51-microservices-intro.md)
