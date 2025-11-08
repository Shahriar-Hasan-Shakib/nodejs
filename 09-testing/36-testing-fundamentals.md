# Testing Fundamentals
> Node.js application testing এর মূল concepts

## সূচিপত্র
- [কেন Testing গুরুত্বপূর্ণ](#কেন-testing-গুরুত্বপূর্ণ)
- [Testing এর প্রকারভেদ](#testing-এর-প্রকারভেদ)
- [Test-Driven Development (TDD)](#test-driven-development-tdd)
- [Testing Pyramid](#testing-pyramid)
- [Code Coverage](#code-coverage)
- [Best Practices](#best-practices)

---

## কেন Testing গুরুত্বপূর্ণ

✅ Bugs তাড়াতাড়ি ধরা যায়  
✅ Code refactoring নিরাপদ হয়  
✅ Documentation হিসেবে কাজ করে  
✅ Confidence বাড়ায়  
✅ Regression বন্ধ করে

---

## Testing এর প্রকারভেদ

### 1. Unit Testing
Individual functions/methods test করা

```javascript
function add(a, b) {
  return a + b;
}

// Test
assert.equal(add(2, 3), 5);
```

### 2. Integration Testing
Multiple components একসাথে test করা

```javascript
// API endpoint test
const response = await request(app)
  .post('/api/users')
  .send({ name: 'John' });
  
assert.equal(response.status, 201);
```

### 3. End-to-End Testing
সম্পূর্ণ user flow test করা

```javascript
// Browser automation
await browser.goto('http://localhost:3000');
await browser.click('#login-button');
await browser.fill('#email', 'user@example.com');
await browser.submit();
```

---

## Test-Driven Development (TDD)

### TDD Cycle

1. **Red**: Test লিখুন (fails)
2. **Green**: Minimum code লিখুন (passes)
3. **Refactor**: Code improve করুন

```javascript
// 1. Test first (Red)
test('should multiply two numbers', () => {
  expect(multiply(2, 3)).toBe(6);
});

// 2. Implementation (Green)
function multiply(a, b) {
  return a * b;
}

// 3. Refactor (if needed)
function multiply(...numbers) {
  return numbers.reduce((acc, n) => acc * n, 1);
}
```

---

## Testing Pyramid

```
       /\
      /E2E\       ← Few, slow, expensive
     /------\
    / Integr\    ← More, medium speed
   /----------\
  /   Unit     \  ← Many, fast, cheap
 /--------------\
```

### Test Distribution
- **70%** Unit Tests
- **20%** Integration Tests
- **10%** E2E Tests

---

## Code Coverage

```bash
# Coverage report
npm test -- --coverage

# Coverage thresholds
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "statements": 80,
        "branches": 80,
        "functions": 80,
        "lines": 80
      }
    }
  }
}
```

---

## Best Practices

### ✅ Test একটি জিনিস
```javascript
// ✅ Good
test('should add two numbers', () => {
  expect(add(2, 3)).toBe(5);
});

// ❌ Bad - multiple assertions unrelated
test('math operations', () => {
  expect(add(2, 3)).toBe(5);
  expect(subtract(5, 2)).toBe(3);
  expect(multiply(2, 3)).toBe(6);
});
```

### ✅ Descriptive Names
```javascript
// ✅ Good
test('should return 404 when user not found', () => {});

// ❌ Bad
test('user test', () => {});
```

### ✅ AAA Pattern
```javascript
test('should calculate discount', () => {
  // Arrange
  const price = 100;
  const discount = 10;
  
  // Act
  const result = calculateDiscount(price, discount);
  
  // Assert
  expect(result).toBe(90);
});
```

---

**পরবর্তী**: [Node.js Test Runner](./37-nodejs-test-runner.md)
