# Mocha এবং Chai Testing
> Flexible testing framework

## সূচিপত্র
- [Setup](#setup)
- [Mocha Tests](#mocha-tests)
- [Chai Assertions](#chai-assertions)
- [Hooks](#hooks)
- [Async Testing](#async-testing)

---

## Setup

```bash
npm install --save-dev mocha chai

# package.json
{
  "scripts": {
    "test": "mocha"
  }
}
```

---

## Mocha Tests

```javascript
import { expect } from 'chai';

describe('Array', () => {
  describe('#indexOf()', () => {
    it('should return -1 when value not present', () => {
      expect([1, 2, 3].indexOf(4)).to.equal(-1);
    });
  });
});
```

---

## Chai Assertions

```javascript
// BDD Style (expect)
expect(foo).to.be.a('string');
expect(foo).to.equal('bar');
expect(foo).to.have.lengthOf(3);
expect(tea).to.have.property('flavors').with.lengthOf(3);

// TDD Style (assert)
import { assert } from 'chai';

assert.equal(foo, 'bar');
assert.lengthOf(foo, 3);
assert.property(tea, 'flavors');

// Should Style
import chai from 'chai';
chai.should();

foo.should.be.a('string');
foo.should.equal('bar');
```

---

## Hooks

```javascript
describe('hooks', () => {
  before(() => {
    // runs once before all tests
  });
  
  after(() => {
    // runs once after all tests
  });
  
  beforeEach(() => {
    // runs before each test
  });
  
  afterEach(() => {
    // runs after each test
  });
  
  it('test 1', () => {});
  it('test 2', () => {});
});
```

---

## Async Testing

```javascript
// Promise
it('should resolve', () => {
  return Promise.resolve(42).then(value => {
    expect(value).to.equal(42);
  });
});

// Async/Await
it('should resolve', async () => {
  const value = await Promise.resolve(42);
  expect(value).to.equal(42);
});

// Callback (done)
it('should call callback', (done) => {
  setTimeout(() => {
    expect(true).to.be.true;
    done();
  }, 100);
});
```

---

**পরবর্তী**: [Advanced Testing](./40-advanced-testing.md)
