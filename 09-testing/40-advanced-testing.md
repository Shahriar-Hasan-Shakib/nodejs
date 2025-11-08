# Advanced Testing
> API testing, mocking, এবং integration tests

## সূচিপত্র
- [API Testing with Supertest](#api-testing)
- [Database Testing](#database-testing)
- [Mocking with Sinon](#mocking-with-sinon)
- [Integration Tests](#integration-tests)

---

## API Testing

### Supertest

```javascript
import request from 'supertest';
import app from './app';

describe('GET /api/users', () => {
  it('should return users', async () => {
    const res = await request(app)
      .get('/api/users')
      .expect('Content-Type', /json/)
      .expect(200);
    
    expect(res.body).toHaveProperty('users');
    expect(res.body.users).toBeInstanceOf(Array);
  });
});

describe('POST /api/users', () => {
  it('should create user', async () => {
    const res = await request(app)
      .post('/api/users')
      .send({ name: 'John', email: 'john@example.com' })
      .expect(201);
    
    expect(res.body).toHaveProperty('id');
  });
});
```

---

## Database Testing

```javascript
import mongoose from 'mongoose';
import { MongoMemoryServer } from 'mongodb-memory-server';

let mongoServer;

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  await mongoose.connect(mongoServer.getUri());
});

afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});

beforeEach(async () => {
  await User.deleteMany({});
});

test('should create user', async () => {
  const user = await User.create({
    name: 'John',
    email: 'john@example.com'
  });
  
  expect(user).toHaveProperty('_id');
});
```

---

## Mocking with Sinon

```javascript
import sinon from 'sinon';

// Spy
const spy = sinon.spy(console, 'log');
console.log('test');
expect(spy.calledOnce).toBe(true);
spy.restore();

// Stub
const stub = sinon.stub(Math, 'random').returns(0.5);
expect(Math.random()).toBe(0.5);
stub.restore();

// Mock
const mock = sinon.mock(object);
mock.expects('method').once().withArgs('arg');
object.method('arg');
mock.verify();
```

---

## Integration Tests

```javascript
describe('User Registration Flow', () => {
  it('should register and login user', async () => {
    // Register
    const registerRes = await request(app)
      .post('/api/register')
      .send({
        email: 'test@example.com',
        password: 'password123'
      })
      .expect(201);
    
    // Login
    const loginRes = await request(app)
      .post('/api/login')
      .send({
        email: 'test@example.com',
        password: 'password123'
      })
      .expect(200);
    
    expect(loginRes.body).toHaveProperty('token');
    
    // Access protected route
    await request(app)
      .get('/api/profile')
      .set('Authorization', `Bearer ${loginRes.body.token}`)
      .expect(200);
  });
});
```

---

**পরবর্তী**: [Debugging Node.js](../10-debugging-profiling/41-debugging-nodejs.md)
