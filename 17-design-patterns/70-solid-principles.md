# SOLID Principles
> Clean code principles for Node.js

## সূচিপত্র
- [Single Responsibility](#single-responsibility)
- [Open/Closed](#open-closed)
- [Liskov Substitution](#liskov-substitution)
- [Interface Segregation](#interface-segregation)
- [Dependency Inversion](#dependency-inversion)

---

## Single Responsibility

```javascript
// ❌ Bad: Multiple responsibilities
class User {
  constructor(data) {
    this.data = data;
  }
  
  save() {
    // Database logic
    db.save(this.data);
  }
  
  sendEmail() {
    // Email logic
    emailService.send(this.data.email);
  }
}

// ✅ Good: Separate concerns
class User {
  constructor(data) {
    this.data = data;
  }
}

class UserRepository {
  save(user) {
    return db.save(user.data);
  }
}

class EmailService {
  sendWelcome(user) {
    return emailService.send(user.data.email);
  }
}
```

---

## Open/Closed

```javascript
// ✅ Open for extension, closed for modification
class PaymentProcessor {
  process(payment, method) {
    return method.pay(payment);
  }
}

class CreditCardPayment {
  pay(payment) {
    // Credit card logic
  }
}

class PayPalPayment {
  pay(payment) {
    // PayPal logic
  }
}
```

---

## Liskov Substitution

```javascript
// Parent class
class Bird {
  fly() {
    console.log('Flying');
  }
}

// ❌ Bad: Penguin can't fly
class Penguin extends Bird {
  fly() {
    throw new Error("Can't fly");
  }
}

// ✅ Good: Proper abstraction
class Bird {
  move() {
    console.log('Moving');
  }
}

class FlyingBird extends Bird {
  fly() {
    console.log('Flying');
  }
}

class Penguin extends Bird {
  swim() {
    console.log('Swimming');
  }
}
```

---

## Interface Segregation

```javascript
// ❌ Bad: Fat interface
class Worker {
  work() {}
  eat() {}
  sleep() {}
}

// ✅ Good: Segregated interfaces
class Workable {
  work() {}
}

class Eatable {
  eat() {}
}

class Human extends Workable {
  work() {
    console.log('Working');
  }
}
```

---

## Dependency Inversion

```javascript
// ❌ Bad: High-level depends on low-level
class UserService {
  constructor() {
    this.db = new MySQL(); // Tight coupling
  }
}

// ✅ Good: Depend on abstractions
class UserService {
  constructor(database) {
    this.db = database; // Dependency injection
  }
}

const mysql = new MySQL();
const userService = new UserService(mysql);
```

---

**পরবর্তী**: [Blog API Project](../18-real-world-projects/71-blog-api-project.md)
