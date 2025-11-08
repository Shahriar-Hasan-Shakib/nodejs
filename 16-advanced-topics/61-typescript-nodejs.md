# TypeScript with Node.js
> Type-safe Node.js development

## সূচিপত্র
- [TypeScript Setup](#setup)
- [Configuration](#configuration)
- [Type Definitions](#type-definitions)
- [Express with TypeScript](#express-typescript)
- [Best Practices](#best-practices)

---

## Setup

```bash
npm install -D typescript @types/node ts-node nodemon

# Initialize
npx tsc --init
```

---

## Configuration

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022"],
    "moduleResolution": "node",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### package.json

```json
{
  "scripts": {
    "build": "tsc",
    "dev": "nodemon --exec ts-node src/server.ts",
    "start": "node dist/server.js"
  }
}
```

---

## Type Definitions

```typescript
// types.ts
export interface User {
  id: string;
  name: string;
  email: string;
  age?: number;
}

export type CreateUserDTO = Omit<User, 'id'>;

export enum UserRole {
  USER = 'user',
  ADMIN = 'admin'
}
```

---

## Express TypeScript

```typescript
import express, { Request, Response, NextFunction } from 'express';

const app = express();

// Typed route handler
app.get('/users/:id', async (req: Request, res: Response) => {
  const user = await getUser(req.params.id);
  res.json(user);
});

// Custom request type
interface AuthRequest extends Request {
  user?: User;
}

app.get('/profile', (req: AuthRequest, res: Response) => {
  res.json(req.user);
});
```

---

## Best Practices

✅ Enable `strict` mode
✅ Use `unknown` instead of `any`
✅ Define interfaces for all data structures
✅ Use type guards for runtime checks
✅ Leverage utility types (Partial, Pick, Omit)

---

**পরবর্তী**: [Serverless Node.js](./62-serverless-nodejs.md)
