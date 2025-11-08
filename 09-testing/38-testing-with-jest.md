# Jest দিয়ে Testing
> Popular testing framework

## সূচিপত্র
- [Jest Setup](#jest-setup)
- [Test লেখা](#test-লেখা)
- [Matchers](#matchers)
- [Mocking](#mocking)
- [Snapshot Testing](#snapshot-testing)
- [Async Testing](#async-testing)
- [Coverage](#coverage)

---

## Jest Setup

```bash
npm install --save-dev jest

# package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

---

## Test লেখা

```javascript
// math.js
export function add(a, b) {
  return a + b;
}

// math.test.js
import { add } from './math';

describe('Math functions', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });
  
  it('adds negative numbers', () => {
    expect(add(-1, -2)).toBe(-3);
  });
});
```

---

## Matchers

```javascript
// Equality
expect(value).toBe(expected);
expect(obj).toEqual(expectedObj);

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();

// Numbers
expect(value).toBeGreaterThan(3);
expect(value).toBeLessThan(5);
expect(value).toBeCloseTo(0.3); // floating point

// Strings
expect(str).toMatch(/pattern/);
expect(str).toContain('substring');

// Arrays
expect(array).toContain(item);
expect(array).toHaveLength(3);

// Objects
expect(obj).toHaveProperty('name');
expect(obj).toMatchObject({ name: 'John' });

// Exceptions
expect(() => fn()).toThrow();
expect(() => fn()).toThrow('error message');
```

---

## Mocking

```javascript
// Mock function
const mockFn = jest.fn();
mockFn('arg');

expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith('arg');
expect(mockFn).toHaveBeenCalledTimes(1);

// Mock return value
const mockFn = jest.fn().mockReturnValue(42);
expect(mockFn()).toBe(42);

// Mock implementation
const mockFn = jest.fn((x) => x * 2);
expect(mockFn(2)).toBe(4);

// Mock module
jest.mock('./api');
import { fetchData } from './api';

fetchData.mockResolvedValue({ data: 'test' });
```

---

## Snapshot Testing

```javascript
test('component renders correctly', () => {
  const tree = renderer.create(<Component />).toJSON();
  expect(tree).toMatchSnapshot();
});

// Update snapshots
// npm test -- -u
```

---

## Async Testing

```javascript
// Promises
test('async test', () => {
  return fetchData().then(data => {
    expect(data).toBe('value');
  });
});

// Async/Await
test('async test', async () => {
  const data = await fetchData();
  expect(data).toBe('value');
});

// Resolves/Rejects
test('promise resolves', () => {
  return expect(fetchData()).resolves.toBe('value');
});

test('promise rejects', () => {
  return expect(fetchData()).rejects.toThrow('error');
});
```

---

## Coverage

```bash
jest --coverage

# jest.config.js
export default {
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

---

**পরবর্তী**: [Mocha and Chai](./39-testing-mocha-chai.md)
