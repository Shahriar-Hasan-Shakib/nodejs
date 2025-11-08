# Design Patterns
> Common patterns in Node.js

## সূচিপত্র
- [Singleton Pattern](#singleton)
- [Factory Pattern](#factory)
- [Observer Pattern](#observer)
- [Middleware Pattern](#middleware)
- [Module Pattern](#module)

---

## Singleton

```javascript
class Database {
  static instance = null;
  
  constructor() {
    if (Database.instance) {
      return Database.instance;
    }
    
    this.connection = null;
    Database.instance = this;
  }
  
  async connect() {
    if (!this.connection) {
      this.connection = await createConnection();
    }
    return this.connection;
  }
}

// Usage
const db1 = new Database();
const db2 = new Database();
console.log(db1 === db2); // true
```

---

## Factory

```javascript
class UserFactory {
  createUser(type, data) {
    switch (type) {
      case 'admin':
        return new AdminUser(data);
      case 'customer':
        return new CustomerUser(data);
      default:
        return new GuestUser(data);
    }
  }
}

const factory = new UserFactory();
const admin = factory.createUser('admin', { name: 'John' });
```

---

## Observer

```javascript
class Subject {
  constructor() {
    this.observers = [];
  }
  
  subscribe(observer) {
    this.observers.push(observer);
  }
  
  unsubscribe(observer) {
    this.observers = this.observers.filter(obs => obs !== observer);
  }
  
  notify(data) {
    this.observers.forEach(observer => observer.update(data));
  }
}

class Observer {
  update(data) {
    console.log('Received:', data);
  }
}
```

---

## Middleware

```javascript
class Pipeline {
  constructor() {
    this.middlewares = [];
  }
  
  use(fn) {
    this.middlewares.push(fn);
    return this;
  }
  
  async execute(context) {
    let index = 0;
    
    const next = async () => {
      if (index < this.middlewares.length) {
        await this.middlewares[index++](context, next);
      }
    };
    
    await next();
  }
}
```

---

## Module

```javascript
// Module revealing pattern
const calculator = (() => {
  // Private
  let result = 0;
  
  function add(x) {
    result += x;
  }
  
  function subtract(x) {
    result -= x;
  }
  
  // Public API
  return {
    add,
    subtract,
    getResult: () => result
  };
})();
```

---

**পরবর্তী**: [SOLID Principles](./70-solid-principles.md)
