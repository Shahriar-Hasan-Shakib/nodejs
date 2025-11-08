# Node.js Test Runner
> Built-in test runner (node:test module)

## সূচিপত্র
- [node:test Module](#nodetest-module)
- [Test Suite তৈরি করা](#test-suite-তৈরি-করা)
- [Assertions](#assertions)
- [Hooks](#hooks)
- [Mocking](#mocking)
- [Coverage](#coverage)

---

## node:test Module

Node.js 18+ এ built-in test runner আছে।

```javascript
import test from 'node:test';
import assert from 'node:assert';

test('basic test', () => {
  assert.strictEqual(1 + 1, 2);
});
```

---

## Test Suite তৈরি করা

```javascript
import { describe, it } from 'node:test';
import assert from 'node:assert';

describe('Math operations', () => {
  it('should add numbers', () => {
    assert.strictEqual(2 + 3, 5);
  });
  
  it('should multiply numbers', () => {
    assert.strictEqual(2 * 3, 6);
  });
});

// Async tests
describe('Async operations', () => {
  it('should resolve promise', async () => {
    const result = await Promise.resolve(42);
    assert.strictEqual(result, 42);
  });
});
```

---

## Assertions

```javascript
import assert from 'node:assert';

// Equality
assert.strictEqual(actual, expected);
assert.deepStrictEqual(obj1, obj2);

// Truthy/Falsy
assert.ok(value);
assert.equal(value, true);

// Throws
assert.throws(() => {
  throw new Error('error');
});

// Async throws
await assert.rejects(async () => {
  throw new Error('async error');
});
```

---

## Hooks

```javascript
import { describe, it, before, after, beforeEach, afterEach } from 'node:test';

describe('User API', () => {
  before(async () => {
    // Setup database
  });
  
  after(async () => {
    // Cleanup database
  });
  
  beforeEach(() => {
    // Run before each test
  });
  
  afterEach(() => {
    // Run after each test
  });
  
  it('should create user', () => {
    // Test
  });
});
```

---

## Mocking

```javascript
import { mock } from 'node:test';

test('should mock function', () => {
  const mockFn = mock.fn();
  
  mockFn('arg1', 'arg2');
  
  assert.strictEqual(mockFn.mock.calls.length, 1);
  assert.deepStrictEqual(mockFn.mock.calls[0].arguments, ['arg1', 'arg2']);
});

// Mock module
test('should mock module', async (t) => {
  t.mock.method(Math, 'random', () => 0.5);
  
  assert.strictEqual(Math.random(), 0.5);
});
```

---

## Coverage

```bash
# Run tests with coverage
node --test --experimental-test-coverage

# Specific files
node --test test/*.test.js

# Watch mode
node --test --watch
```

---

**পরবর্তী**: [Jest Testing](./38-testing-with-jest.md)
