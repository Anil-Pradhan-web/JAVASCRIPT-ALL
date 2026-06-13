# 23 - Classes and OOP

## Why This Topic Matters

Classes are **blueprints** for creating objects. They make OOP (Object-Oriented Programming) in JavaScript cleaner and more familiar for developers from Java, C++, etc. Most modern frameworks (React, Angular, Node.js) use classes or class-like patterns.

Real-world use cases:
- **React**: Components are classes (or use class-like hooks)
- **Express**: Route controllers, middleware classes
- **MongoDB/Mongoose**: Schema models
- **Game Development**: Player, Enemy, NPC classes

## Real World Analogy

Socho tum ek **car factory** chala rahe ho 🏭

- **Class** = Car ka blueprint (design document)
- **Object (Instance)** = Actual car jo factory se nikli
- **Constructor** = Factory ki assembly line — car banate time sabse pehle call hoti hai
- **Methods** = Car ke features (start(), stop(), accelerate())
- **Inheritance (extends)** = SUV car blueprint → Electric SUV blueprint (base features + new features)
- **Encapsulation** = Engine ke andar ki complex cheezein hidden (private fields `#`)
- **Static** = Factory ka general tool (belongs to factory, not to any specific car)
- **Polymorphism** = Different cars ka different behavior for same method name (start() for petrol vs electric)

## Theory (Hinglish)

### Class Syntax (ES6)

```javascript
class ClassName {
    constructor(params) { /* Initialize properties */ }
    methodName() { /* Method logic */ }
    static staticMethod() { /* Called on class, not instance */ }
    get prop() { /* Getter */ }
    set prop(v) { /* Setter */ }
}
```

### Key Concepts

1. **Constructor** — Object create hote waqt automatically call hota hai. Initialize karo properties.
2. **Methods** — Class ke andar functions. Har instance ke paas yeh methods hote hain.
3. **Static Methods** — Class pe call hote hain, instances pe nahi. Utility functions ke liye.
4. **Getters/Setters** — Properties ko controlled way mein access/modify karna.
5. **Inheritance** — `extends` keyword se ek class doosri ki properties/methods inherit kar sakti hai.
6. **Super** — Parent class ke constructor/methods ko call karna.
7. **Private Fields (#)** — ES2020 se private properties jo class ke bahar accessible nahi.

## Code Examples

### Basic: Class Syntax

```javascript
class Person {
    constructor(name, age) {                                     // 1
        this.name = name;
        this.age = age;
        this.createdAt = new Date();
    }
    
    greet() {                                                    // 2
        return `Hello, I'm ${this.name} and I'm ${this.age}`;
    }
    
    haveBirthday() {                                             // 3
        this.age++;
        console.log(`🎂 Happy Birthday ${this.name}! Now ${this.age}`);
    }
    
    static species() {                                           // 4
        return "Homo Sapiens";
    }
    
    static createAnonymous() {                                   // 5
        return new Person("Anonymous", 0);
    }
    
    get birthYear() {                                            // 6
        return new Date().getFullYear() - this.age;
    }
    
    set birthYear(year) {                                        // 7
        this.age = new Date().getFullYear() - year;
    }
}

// Usage
let anil = new Person("Anil", 25);                               // 8
console.log(anil.greet());    // "Hello, I'm Anil and I'm 25"
anil.haveBirthday();          // "🎂 Happy Birthday Anil! Now 26"

console.log(anil.birthYear);  // 1998 (getter)
anil.birthYear = 1995;        // setter
console.log(anil.age);        // 30

console.log(Person.species()); // "Homo Sapiens" (static — called on class, not instance)

let anonymous = Person.createAnonymous();                        // 9
console.log(anonymous.greet()); // "Hello, I'm Anonymous and I'm 0"
```

**Line-by-line explanation:**
- **Line 1**: Constructor — auto-called when `new Person()` is used. Initializes properties.
- **Line 2**: Regular method — available on all instances.
- **Line 3**: Method that modifies instance state.
- **Line 4**: Static method — called as `Person.species()`, not `anil.species()`.
- **Line 5**: Factory method — creates and returns a new instance.
- **Line 6**: Getter — computed property (accessed without parentheses).
- **Line 7**: Setter — controlled assignment.
- **Line 8**: Creating an instance with `new` keyword.
- **Line 9**: Using static factory method.

### Intermediate: Inheritance

```javascript
class Animal {                                                   // 1
    constructor(name) {
        this.name = name;
        this.speed = 0;
    }
    
    move(speed) {                                                // 2
        this.speed = speed;
        console.log(`${this.name} moves at ${speed}km/h`);
    }
    
    makeSound() {                                                // 3
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {                                       // 4
    constructor(name, breed) {
        super(name);  // Must call super before using 'this'     // 5
        this.breed = breed;
    }
    
    // Override parent method
    makeSound() {                                                // 6
        super.makeSound();  // Optional: call parent's version
        console.log(`${this.name} barks! Woof woof!`);
    }
    
    // New method specific to Dog
    fetch() {                                                    // 7
        console.log(`${this.name} fetches the ball! 🎾`);
    }
    
    // Override with different behavior
    move(speed) {                                                // 8
        super.move(speed);
        console.log(`${this.name} wags tail while running`);
    }
}

class Cat extends Animal {                                      // 9
    makeSound() {
        console.log(`${this.name} says Meow! 🐱`);
    }
    
    climb(tree) {
        console.log(`${this.name} climbs the ${tree}`);
    }
}

// Usage
let dog = new Dog("Bruno", "Labrador");                         // 10
let cat = new Cat("Kitty");

console.log("=== DOG ===");
dog.makeSound();     // "makes a sound" + "barks! Woof woof!"
dog.move(30);        // "moves at 30km/h" + "wags tail"
dog.fetch();         // "fetches the ball!"

console.log("\n=== CAT ===");
cat.makeSound();     // "says Meow!"
cat.move(15);        // "moves at 15km/h"
cat.climb("tree");   // "climbs the tree"

// Check instanceof
console.log(dog instanceof Dog);    // true
console.log(dog instanceof Animal); // true (inheritance!)
console.log(dog instanceof Object); // true (everything extends Object)
```

**Line-by-line explanation:**
- **Line 1-3**: Base class `Animal` with common properties/methods.
- **Line 4**: `extends` keyword — `Dog` inherits from `Animal`.
- **Line 5**: `super(name)` — parent class ka constructor call karna mandatory hai.
- **Line 6**: Method override — child class parent method ko re-define kar sakti hai.
- **Line 8**: `super.move(speed)` — parent class ka method explicitly call karna.
- **Line 9**: Multiple inheritance — `Cat` bhi `Animal` extend karti hai.
- **Line 10**: Polymorphism — different classes same method ko differently implement karte hain.

### Real World Example: E-Commerce System with Private Fields

```javascript
class Product {                                                  // 1
    #id;       // Private field (ES2020)
    #price;
    #stock;
    
    constructor(id, name, price, stock = 0) {
        this.#id = id;
        this.name = name;
        this.#price = price;
        this.#stock = stock;
    }
    
    // Getters — controlled access to private fields
    get id() { return this.#id; }
    get price() { return this.#price; }
    get stock() { return this.#stock; }
    
    // Computed property
    get formattedPrice() {
        return `₹${this.#price.toLocaleString("en-IN")}`;
    }
    
    get isInStock() {
        return this.#stock > 0;
    }
    
    // Methods
    applyDiscount(percent) {                                     // 2
        if (percent < 0 || percent > 100) {
            throw new Error("Invalid discount percentage");
        }
        this.#price = this.#price * (1 - percent / 100);
        console.log(`✅ Discount applied! New price: ${this.formattedPrice}`);
    }
    
    updateStock(quantity) {                                      // 3
        if (this.#stock + quantity < 0) {
            throw new Error("Insufficient stock");
        }
        this.#stock += quantity;
        console.log(`📦 Stock updated: ${this.#stock} units`);
    }
    
    display() {                                                  // 4
        console.log(`${this.name}: ${this.formattedPrice} (${this.#stock} in stock)`);
    }
    
    // Static method
    static comparePrice(p1, p2) {                                // 5
        return p1.price - p2.price;
    }
}

class Electronics extends Product {                              // 6
    constructor(id, name, price, warrantyYears, stock) {
        super(id, name, price, stock);
        this.warranty = warrantyYears;
    }
    
    display() {                                                  // 7
        super.display();
        console.log(`   Warranty: ${this.warranty} years`);
    }
    
    get warrantyStatus() {                                       // 8
        const currentYear = new Date().getFullYear();
        return `Warranty valid until ${currentYear + this.warranty}`;
    }
}

class ShoppingCart {                                             // 9
    #items = [];  // Private array
    
    addItem(product, quantity = 1) {
        if (!product.isInStock) {
            console.log(`❌ ${product.name} is out of stock`);
            return;
        }
        
        const existing = this.#items.find(i => i.product.id === product.id);
        if (existing) {
            existing.quantity += quantity;
        } else {
            this.#items.push({ product, quantity });
        }
        console.log(`✅ Added ${product.name} × ${quantity}`);
    }
    
    removeItem(productId) {
        this.#items = this.#items.filter(i => i.product.id !== productId);
    }
    
    get total() {                                                // 10
        return this.#items.reduce(
            (sum, item) => sum + item.product.price * item.quantity, 0
        );
    }
    
    get itemCount() {
        return this.#items.reduce((sum, item) => sum + item.quantity, 0);
    }
    
    checkout() {                                                 // 11
        if (this.#items.length === 0) {
            console.log("❌ Cart is empty");
            return;
        }
        
        console.log("\n=== 🧾 INVOICE ===");
        this.#items.forEach(item => {
            console.log(
                `${item.product.name} × ${item.quantity} = ₹${item.product.price * item.quantity}`
            );
            item.product.updateStock(-item.quantity);  // Reduce stock
        });
        console.log(`\n💰 Total: ₹${this.total}`);
        this.#items = [];  // Clear cart
    }
}

// === USAGE ===
let laptop = new Electronics(1, "Laptop", 55000, 2, 10);
let phone = new Product(2, "Phone", 25000, 20);
let charger = new Product(3, "Charger", 1500, 50);

laptop.display();
// Laptop: ₹55,000 (10 in stock)
// Warranty: 2 years

let cart = new ShoppingCart();
cart.addItem(laptop, 1);
cart.addItem(phone, 2);
cart.addItem(charger, 3);

console.log("\n🛒 Cart total:", cart.total);      // ₹106,500
console.log("📦 Items:", cart.itemCount);          // 6

laptop.applyDiscount(10);                          // 10% off
cart.checkout();                                   // Print invoice, reduce stock

// Private field demo
console.log(laptop.#price);  // ❌ SyntaxError — private!
console.log(cart.#items);    // ❌ SyntaxError — private!
```

**Line-by-line explanation:**
- **Line 1**: Class with private fields (`#id`, `#price`, `#stock`) — cannot access from outside.
- **Line 2-4**: Methods to interact with private fields — controlled access.
- **Line 5**: Static method — `Product.comparePrice(laptop, phone)` — utility for comparing.
- **Line 6-8**: Inheritance — `Electronics extends Product` with additional warranty features.
- **Line 9**: `ShoppingCart` class with private `#items` array — cart management.
- **Line 10**: Computed getter for total price.
- **Line 11**: Checkout method — generates invoice, updates stock, clears cart.

## Memory Diagram

### Class and Instance Memory

```
Class Definition (Prototype):
┌─────────────────────────────────────┐
│ Person.prototype                   │
│   greet() — shared across instances│
│   haveBirthday() — shared          │
└─────────────────────────────────────┘
         ▲          ▲
         │          │
         │          │
Instance 1          Instance 2
┌──────────────┐   ┌──────────────┐
│ name: "Anil" │   │ name: "Rahul"│
│ age: 25      │   │ age: 30      │
│ [[Prototype]]│   │ [[Prototype]]│
│  → Person    │   │  → Person    │
└──────────────┘   └──────────────┘

Methods are SHARED via prototype — not copied to each instance!
Only instance-specific data (name, age) is stored per instance.
```

## Common Beginner Mistakes

### Mistake 1: Forgetting `new` keyword
```javascript
// ❌ Galat — without new, this = window!
let p = Person("Anil", 25);
console.log(p); // undefined

// ✅ Sahi — new creates a new object
let p = new Person("Anil", 25);
```

### Mistake 2: Forgetting `super()` in constructor
```javascript
class Dog extends Animal {
    constructor(name, breed) {
        // ❌ Must call super first!
        this.breed = breed; // ReferenceError!
        
        // ✅ Correct order
        super(name);
        this.breed = breed;
    }
}
```

### Mistake 3: Trying to access private fields from outside
```javascript
class Bank {
    #balance = 1000;
}
let acc = new Bank();
console.log(acc.#balance); // ❌ SyntaxError!
```

## Summary

| Concept | Syntax | Example |
|---------|--------|---------|
| Class | `class Name {}` | `class Car {}` |
| Constructor | `constructor() {}` | `constructor(brand) { this.brand = brand; }` |
| Method | `method() {}` | `start() { ... }` |
| Extends | `class Child extends Parent` | `class SUV extends Car` |
| Super | `super()` | `super(brand)` — parent constructor |
| Static | `static method()` | `Car.compare(c1, c2)` |
| Private | `#property` | `this.#balance` |
| Getter | `get prop()` | `get price()` |
| Setter | `set prop(v)` | `set price(v)` |

---

# Practice Questions

### Easy Question 1
Create a `Book` class with `title`, `author`, `year`. Add a method `getAge()` that returns how old the book is. Add a getter `description` that returns "title by author (year)".

### Easy Question 2
Create a `Rectangle` class with `width` and `height`. Add getter for `area` and `perimeter`. Add a method `scale(factor)` that multiplies both dimensions.

### Medium Question 1
Create a `Student` class that extends `Person`. Add `grades` array (private). Add methods: `addGrade(grade)`, `getAverage()`, `getGrade()` (letter grade A/B/C/D/F based on average).

### Hard Question 1
Create a **Library Management System** using classes:
1. `Book` class — id, title, author, isBorrowed (private)
2. `Member` class — id, name, borrowedBooks (private array)
3. `Library` class — books array, members array, methods:
   - `addBook(book)`, `registerMember(member)`
   - `borrowBook(memberId, bookId)` — check if available, mark borrowed
   - `returnBook(memberId, bookId)` — mark available
   - `getAvailableBooks()` — filter not borrowed
   - `getMemberHistory(memberId)` — show current borrowed books

---

**Next Chapter: This Keyword** → `this` binding in different contexts — 5 rules explained.