# Docker Deployment
> Containerizing Node.js applications

## সূচিপত্র
- [Docker Basics](#docker-basics)
- [Dockerfile](#dockerfile)
- [Multi-stage Builds](#multi-stage-builds)
- [Docker Compose](#docker-compose)
- [Best Practices](#best-practices)

---

## Docker Basics

```bash
# Build image
docker build -t myapp .

# Run container
docker run -p 3000:3000 myapp

# List containers
docker ps

# Stop container
docker stop <container-id>

# Remove container
docker rm <container-id>

# Remove image
docker rmi myapp
```

---

## Dockerfile

### Basic Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### With Environment Variables

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["node", "server.js"]
```

---

## Multi-stage Builds

```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Production stage
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY --from=builder /app/dist ./dist

ENV NODE_ENV=production

EXPOSE 3000

USER node

CMD ["node", "dist/server.js"]
```

---

## Docker Compose

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=mongodb
      - REDIS_HOST=redis
    depends_on:
      - mongodb
      - redis
    restart: unless-stopped

  mongodb:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  mongo-data:
  redis-data:
```

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop services
docker-compose down

# Rebuild
docker-compose up -d --build
```

---

## Best Practices

### 1. Use .dockerignore

```
node_modules
npm-debug.log
.git
.env
.DS_Store
dist
coverage
```

### 2. Optimize Layer Caching

```dockerfile
# ✅ Good: Copy package files first
COPY package*.json ./
RUN npm ci
COPY . .

# ❌ Bad: Copy everything first
COPY . .
RUN npm ci
```

### 3. Use Specific Node Version

```dockerfile
# ✅ Good: Specific version
FROM node:20.11.0-alpine

# ❌ Bad: Latest tag
FROM node:latest
```

### 4. Run as Non-root User

```dockerfile
# Create user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Change ownership
COPY --chown=nodejs:nodejs . .

# Switch user
USER nodejs

CMD ["node", "server.js"]
```

### 5. Health Checks

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js
```

```javascript
// healthcheck.js
import http from 'http';

const options = {
  host: 'localhost',
  port: 3000,
  path: '/health',
  timeout: 2000
};

http.get(options, (res) => {
  if (res.statusCode === 200) {
    process.exit(0);
  } else {
    process.exit(1);
  }
}).on('error', () => {
  process.exit(1);
});
```

### 6. Secrets Management

```yaml
# docker-compose.yml
services:
  app:
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

---

**পরবর্তী**: [CI/CD Pipeline](./58-cicd-pipeline.md)
