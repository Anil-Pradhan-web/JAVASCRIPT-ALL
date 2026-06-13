# 09 - Objects

## Why This Topic Matters

Objects are the **foundation of data organization** in JavaScript. Almost everything in JS is or behaves like an object. Arrays, functions, dates, promises — sab objects hain ya objects use karte hain.

Real-world use cases:
- **User Profile**: `{name, email, age, address, preferences}`
- **API Response**: `{status, data, message, timestamp}`
- **Product Catalog**: `{id, name, price, category, inStock}`
- **Configuration**: `{theme, language, notifications, privacy}`

## Real World Analogy

Socho tumhare paas ek **Aadhar card** hai 🆔

- **Object** = Aadhar card
  - **Keys/Properties** = Fields (Name, DOB, Address, Aadhar Number)
  - **Values** = Actual data ("Anil Kumar", "01/01/2000", "Delhi", "1234 5678 9012")

```
let aadharCard = {
    name: "Anil Kumar",
    dob: "01/01/2000",
    address: "Delhi",
    aadharNumber: "1234 5678 9012"
};
```

## Theory (Hinglish)

### Object Kya Hai?

Object ek **collection of key-value pairs** hai. Har key ek string (property name) hai, aur value kuch bhi ho sakti hai — number, string, array, function, ya doosra object.

### Object Creation

```javascript
// Method 1: Object literal (preferred)
let person = {
    name: "Anil",
    age: 25,
    city: "Delhi"
};

// Method 2: new Object()
let person2 = new Object();
person2.name = "Rahul";

// Method 3: Object.create()
let person3 = Object.create(null);
```

### Accessing Properties

```javascript
let person = { name: "Anil", age: 25 };

// Dot notation
console.log(person.name);  // "Anil"

// Bracket notation
console.log(person["age"]);  // 25

// When key has spaces or special chars
let obj = { "full name": "Anil Kumar" };
console.log(obj["full name"]);  // Must use brackets
```

### Adding/Updating Properties

```javascript
let person = { name: "Anil" };

// Add new
person.age = 25;
person["city"] = "Delhi";

// Update
person.name = "Rahul";
```

### Deleting Properties

```javascript
let person = { name: "Anil", age: 25, temp: "remove me" };
delete person.temp;
console.log(person);  // { name: "Anil", age: 25 }
```

### Checking Properties

```javascript
let person = { name: "Anil", age: 25 };

console.log("name" in person);       // true
console.log(person.hasOwnProperty("name"));  // true
console.log(person.name !== undefined);      // true (but not reliable)
```

### Object Methods (Functions in Objects)

```javascript
let person = {
    name: "Anil",
    age: 25,
    greet: function() {
        console.log("Hello, I'm " + this.name);
    },
    // ES6 shorthand
    sayHi() {
        console.log(`Hi, I'm ${this.name}`);
    }
};

person.greet();  // "Hello, I'm Anil"
person.sayHi();  // "Hi, I'm Anil"
```

### Object.keys, Object.values, Object.entries (ES6)

```javascript
let person = { name: "Anil", age: 25, city: "Delhi" };

console.log(Object.keys(person));    // ["name", "age", "city"]
console.log(Object.values(person));  // ["Anil", 25, "Delhi"]
console.log(Object.entries(person)); // [["name","Anil"], ["age",25], ["city","Delhi"]]
```

### Object Destructuring (ES6)

```javascript
let person = { name: "Anil", age: 25, city: "Delhi" };

// Extract properties to variables
let { name, age } = person;
console.log(name);  // "Anil"
console.log(age);   // 25

// Rename
let { name: fullName, city: location } = person;
console.log(fullName);  // "Anil"

// Default values
let { salary = 50000 } = person;
console.log(salary);  // 50000 (default since not in object)
```

### Spread Operator with Objects (ES2018)

```javascript
let person = { name: "Anil", age: 25 };
let details = { city: "Delhi", age: 26 };  // age will override

let merged = { ...person, ...details };
console.log(merged);  // { name: "Anil", age: 26, city: "Delhi" }
```

### Object.freeze vs Object.seal

```javascript
let obj = { name: "Anil", age: 25 };

Object.freeze(obj);  // Can't add, delete, or modify properties
obj.name = "Rahul";  // Silent fail (strict mode mein error)
console.log(obj.name); // "Anil"

Object.seal(obj);    // Can't add or delete, but can modify existing
obj.name = "Rahul";  // ✅ Works!
delete obj.age;      // ❌ Silent fail
```

## Syntax

```javascript
// Object literal
let obj = {
    key: "value",
    numberKey: 42,
    nestedObj: { inside: "yes" },
    method() {
        return this.key;
    }
};

// Access
obj.key;           // Dot notation
obj["key"];        // Bracket notation
obj.method();      // Call method

// Modify
obj.newKey = "new value";
obj["newKey"] = "updated";

// Delete
delete obj.oldKey;

// Check
"key" in obj;
obj.hasOwnProperty("key");
```

## Code Examples

### Basic Example

```javascript
// Creating a user object
let user = {                                         // 1
    username: "anil_dev",                            // 2
    email: "anil@example.com",                       // 3
    isActive: true,                                  // 4
    loginCount: 42                                   // 5
};

// Access
console.log(user.username);        // "anil_dev"    // 6
console.log(user["email"]);        // "anil@example.com" // 7

// Update
user.loginCount++;                 // 43             // 8
user.isActive = false;                              // 9

// Add new property
user.lastLogin = new Date();                        // 10

// Delete
delete user.tempData;  // if exists                  // 11

// Check
console.log("email" in user);  // true               // 12

// All keys
console.log(Object.keys(user));                     // 13
// ["username", "email", "isActive", "loginCount", "lastLogin"]
```

**Line-by-line explanation:**
- **Line 1-5**: Object literal creating a user profile with 4 properties.
- **Line 6-7**: Two ways to access properties — dot notation (preferred) and bracket notation.
- **Line 8-9**: Updating existing properties.
- **Line 10**: Adding a new property dynamically — `lastLogin` previous exist nahi karta tha.
- **Line 11**: `delete` operator se property remove karte hain.
- **Line 12-13**: `in` operator checks existence. `Object.keys()` returns array of all keys.

### Intermediate Example: E-Commerce Product

```javascript
// Product object with methods
let product = {                                      // 1
    id: 101,
    name: "Wireless Headphones",
    brand: "SoundPro",
    price: 2499,
    discount: 20,  // percentage
    rating: 4.5,
    reviews: 234,
    inStock: true,
    specs: {                                         // 2 — nested object
        color: "Black",
        batteryLife: "30 hours",
        wireless: true
    },
    
    // Method 1: Get discounted price
    getDiscountedPrice() {                           // 3
        return this.price - (this.price * this.discount / 100);
    },
    
    // Method 2: Update stock
    updateStock(status) {                            // 4
        this.inStock = status;
        return `Stock updated to ${status}`;
    },
    
    // Method 3: Display product info
    displayInfo() {                                  // 5
        return `${this.brand} ${this.name} — ₹${this.price}` +
               ` (${this.discount}% off → ₹${this.getDiscountedPrice()})`;
    }
};

console.log(product.displayInfo());  // "SoundPro Wireless Headphones — ₹2499 (20% off → ₹1999.2)"

// Bulk update with Object.assign
let updates = { price: 2199, discount: 15 };         // 6
Object.assign(product, updates);                     // 7
console.log(product.displayInfo());  // Updated price

// Destructure
let { name, brand, price } = product;                // 8
console.log(`${brand} ${name}: ₹${price}`);           // "SoundPro Wireless Headphones: ₹2199"

// Nested destructuring
let { specs: { color, batteryLife } } = product;     // 9
console.log(`Color: ${color}, Battery: ${batteryLife}`);
```

**Line-by-line explanation:**
- **Line 1-2**: Product object with nested `specs` object.
- **Line 3-5**: Methods inside object — `getDiscountedPrice()`, `updateStock()`, `displayInfo()`. `this` keyword refers to the object itself.
- **Line 6-7**: `Object.assign()` — target object mein source properties copy karta hai. Multiple updates ek saath.
- **Line 8**: Object destructuring — properties ko directly variables mein extract kar rahe hain.
- **Line 9**: Nested destructuring — `specs` ke andar se `color` aur `batteryLife` direct variables mein.

### Real World Example: Shopping Cart System

```javascript
// Shopping Cart — complex object operations
const cart = {                                       // 1
    items: [],                                       // 2 — array in object
    totalItems: 0,
    totalPrice: 0,
    couponCode: null,
    discount: 0,
    
    // Add item to cart
    addItem(product, quantity = 1) {                // 3
        let existingItem = this.items.find(item => item.id === product.id);
        
        if (existingItem) {
            existingItem.quantity += quantity;       // 4 — update quantity
        } else {
            this.items.push({                       // 5 — add new item
                ...product,                          // 6 — spread product properties
                quantity: quantity
            });
        }
        
        this.updateTotals();                         // 7 — call another method
        return `${product.name} added to cart!`;
    },
    
    // Remove item
    removeItem(productId) {                          // 8
        this.items = this.items.filter(item => item.id !== productId);
        this.updateTotals();
    },
    
    // Update totals
    updateTotals() {                                 // 9
        this.totalItems = this.items.reduce((sum, item) => sum + item.quantity, 0);
        this.totalPrice = this.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
        this.applyCoupon();                          // 10 — auto-apply coupon on update
    },
    
    // Apply coupon
    applyCoupon(code) {                              // 11
        if (code) this.couponCode = code;
        
        if (this.couponCode === "SAVE10") {
            this.discount = this.totalPrice * 0.1;
        } else if (this.couponCode === "SAVE20") {
            this.discount = this.totalPrice * 0.2;
        } else {
            this.discount = 0;
        }
    },
    
    // Get final total
    getFinalTotal() {                                // 12
        return this.totalPrice - this.discount;
    },
    
    // Clear cart
    clearCart() {                                    // 13
        this.items = [];
        this.totalItems = 0;
        this.totalPrice = 0;
        this.discount = 0;
        this.couponCode = null;
    }
};

// --- Using the Cart ---
let product1 = { id: 1, name: "iPhone 15", price: 79999 };
let product2 = { id: 2, name: "AirPods", price: 19999 };
let product3 = { id: 3, name: "Charger", price: 1999 };

cart.addItem(product1);                              // 14
cart.addItem(product2, 2);                           // 15 — quantity 2
cart.addItem(product3);
cart.applyCoupon("SAVE10");

console.log("Cart Items:", cart.items.length);
console.log("Total Items:", cart.totalItems);
console.log("Subtotal: ₹" + cart.totalPrice);
console.log("Discount: -₹" + cart.discount);
console.log("Final Total: ₹" + cart.getFinalTotal());

// Remove item
cart.removeItem(3);                                  // 16
console.log("\nAfter removing charger:");
console.log("Final Total: ₹" + cart.getFinalTotal());

// View cart items
console.log("\n=== CART DETAILS ===");
cart.items.forEach(item => {                         // 17
    console.log(`${item.name} × ${item.quantity} = ₹${item.price * item.quantity}`);
});
```

**Line-by-line explanation:**
- **Line 1-13**: Cart object with multiple methods and state management.
- **Line 2**: `items` array — empty initially, objects add kiye jayenge.
- **Line 3-7**: `addItem()` — checks if product exists. If yes, quantity update. If no, spread operator `...product` se naya item object banata hai.
- **Line 8**: `removeItem()` — `filter()` method se item ko hata deta hai.
- **Line 9-10**: `updateTotals()` — `reduce()` se totals calculate karta hai. Phir coupon auto-apply karta hai.
- **Line 11-12**: `applyCoupon()` and `getFinalTotal()` — discount application and final calculation.
- **Line 13**: `clearCart()` — sab kuch reset.
- **Line 14-17**: Example usage showing the cart system in action.

## Memory Diagram

### Object in Memory

```
let person = {
    name: "Anil",
    age: 25,
    address: {
        city: "Delhi",
        pincode: 110001
    }
};

Stack Memory:
┌──────────┬──────────┐
│ person   │ ref001   │
└──────────┴──────────┘

Heap Memory:
ref001 → ┌──────────────────────┐
         │ name: "Anil"        │
         │ age: 25             │
         │ address: ref002 ────│─────┐
         └──────────────────────┘     │
                                      │
                           ┌──────────▼────────┐
                           │ city: "Delhi"     │
                    ref002→│ pincode: 110001   │
                           └───────────────────┘

Object is Reference Type:
- person variable mein reference (address) store hai
- Actual data heap mein hai
- Nested objects = nested references
```

### Object.assign — Shallow Copy

```
let original = { a: 1, b: { c: 2 } };
let copy = Object.assign({}, original);

Memory after copy:
original → { a: 1, b: refX }
copy     → { a: 1, b: refX }  ← Same reference!

copy.a = 99;             // ✅ No effect on original
copy.b.c = 999;          // ❌ Original.b.c also changes!
```

## Common Beginner Mistakes

### Mistake 1: const object modify karna

```javascript
const person = { name: "Anil" };

// Allowed — properties change ho sakti hain
person.name = "Rahul";      // ✅
person.age = 25;            // ✅
delete person.name;         // ✅

// Not allowed — reassign
person = { name: "New" };   // ❌ TypeError
```

### Mistake 2: Dot notation with variable keys

```javascript
let key = "name";
let person = { name: "Anil", age: 25 };

// ❌ Dot notation se variable use nahi kar sakte
console.log(person.key);  // undefined — "key" property search karega

// ✅ Bracket notation use karo
console.log(person[key]);  // "Anil"
```

### Mistake 3: Comparing objects

```javascript
let obj1 = { name: "Anil" };
let obj2 = { name: "Anil" };
let obj3 = obj1;

console.log(obj1 === obj2);  // false — different references
console.log(obj1 === obj3);  // true — same reference

// ✅ Deep comparison manually
function isEqual(a, b) {
    return JSON.stringify(a) === JSON.stringify(b);
}
console.log(isEqual(obj1, obj2));  // true
```

### Mistake 4: this keyword confusion in methods

```javascript
let person = {
    name: "Anil",
    greet: () => {
        console.log(`Hello, ${this.name}`);  // ❌ this = window/undefined
    },
    greet2() {
        console.log(`Hello, ${this.name}`);  // ✅ this = person
    }
};
```

### Mistake 5: Object.copy vs reference

```javascript
let cart = { items: ["apple", "banana"] };

// ❌ Reference copy
let cartCopy = cart;
cartCopy.items.push("mango");
console.log(cart.items);  // ["apple", "banana", "mango"] — modified!

// ✅ Shallow copy
let safeCopy = { ...cart };
safeCopy.items.push("orange");
// Still modifies original! Because items array is reference type
```

## Behind The Scenes

### Objects as Hash Tables

```
JavaScript objects are essentially hash tables.

When you do:
  let obj = { name: "Anil", age: 25 };
  
Behind the scenes:
  name → hash function → memory address → "Anil"
  age  → hash function → memory address → 25

Property lookup is O(1) — constant time.
It doesn't matter if object has 2 or 2000 properties,
lookup time is roughly the same!

But V8 optimizes further:
- Small, simple objects → "Inline Caching" — super fast
- Complex, dynamic objects → dictionary mode — slower
```

### Prototype Chain

```
Every JavaScript object has an internal prototype.
When you access obj.property:
1. Check obj's own properties
2. If not found, check obj's prototype (__proto__)
3. If not found, check prototype's prototype
4. Continue until null (end of chain)

let obj = { name: "Anil" };
console.log(obj.toString());  // "[object Object]"
// obj.toString doesn't exist → goes up prototype chain
// Found in Object.prototype.toString

This is why ALL objects have toString, hasOwnProperty, etc.
They're inherited from the prototype chain!
```

## Interview Questions

### Theory Questions

1. Dot notation aur bracket notation mein kya difference hai? Kab kaunsa use karna chahiye?
2. `Object.freeze()` aur `Object.seal()` mein kya difference hai?
3. Shallow copy aur deep copy mein kya difference hai? Object ko copy karne ke 3 tareeke batao.
4. Prototype chain kya hota hai? Object.methods kaise inherit karte hain?
5. `this` keyword object method mein kya refer karta hai? Arrow function mein kyun change hota hai?

### Output Prediction Questions

```javascript
// Q1:
const obj = { a: 1, b: 2 };
obj.a = 3;
console.log(obj.a);

// Q2:
let obj1 = { x: 10 };
let obj2 = obj1;
obj2.x = 20;
console.log(obj1.x);

// Q3:
console.log(Object.keys({ name: "A", age: 25 }));
console.log(Object.values({ name: "A", age: 25 }));

// Q4:
let person = {
    name: "Anil",
    greet: () => `Hi ${this.name}`,
    greet2() { return `Hi ${this.name}`; }
};
console.log(person.greet());
console.log(person.greet2());

// Q5:
let a = { value: 1 };
let b = { value: 1 };
console.log(a === b);
console.log(JSON.stringify(a) === JSON.stringify(b));
```

### Scenario Questions

1. Ek `createUser` function likho jo name, email, age lega aur ek user object return karega jisme ek `canVote` method bhi ho (check karega age >= 18).

2. Do objects ko merge karna hai. Agar same key exist karti hai to second object ki value priority legi. (Hint: Spread operator use karo)

## Summary

### Key Points 📝

- **Object** = Collection of key-value pairs
- **Creation**: `{}` (literal), `new Object()`, `Object.create()`
- **Access**: `obj.key` (dot), `obj["key"]` (bracket)
- **Methods**: Functions inside objects using `this`
- **Reference Type**: Assignment copies reference, not data
- **Spread**: `...obj` for copying/merging objects
- **Destructure**: `let { key } = obj` extract properties
- **Object.keys/values/entries**: Iterate over objects
- **Object.freeze()**: Immutable object (can't change anything)
- **Object.seal()**: Can modify existing, can't add/delete
- **Shallow Copy**: `{...obj}`, `Object.assign({}, obj)`
- **Deep Copy**: `JSON.parse(JSON.stringify(obj))` (has limitations)

### Object Operations Cheatsheet

```javascript
// Create
let obj = { key: "value" };
let obj2 = new Object();

// Read
obj.key;
obj["key with spaces"];

// Update
obj.key = "new value";

// Delete
delete obj.key;

// Check
"key" in obj;
obj.hasOwnProperty("key");

// Iterate
for (let key in obj) console.log(key, obj[key]);
Object.keys(obj).forEach(k => console.log(k, obj[k]));
Object.values(obj).forEach(v => console.log(v));
Object.entries(obj).forEach(([k, v]) => console.log(k, v));

// Copy
let copy = { ...obj };
let merge = { ...obj1, ...obj2 };

// Convert
JSON.stringify(obj);    // object → JSON string
JSON.parse(jsonString); // JSON string → object
```

---

# Practice Questions

### Easy Question 1
Ek `car` object banao with properties: `brand`, `model`, `year`, `color`. Phir brand aur model console mein print karo. Phir `year` update karo. Phir ek nayi property `mileage` add karo.

### Easy Question 2
Do objects `obj1 = {a: 1, b: 2}` aur `obj2 = {c: 3, d: 4}` ko merge karo using spread operator. Result: `{a: 1, b: 2, c: 3, d: 4}`

### Medium Question 1
Ek function `countProperties` likho jo ek object lega aur batayega ki usme kitni properties hain. (Agar nested object hai to inner properties bhi count karo)

### Hard Question 1
Ek **Deep Clone** function likho (manually, bina JSON.parse.stringify ke):
- Function ek object lega aur uska deep copy return karega
- Agar property value primitive hai to direct copy karo
- Agar property value object/array hai to recursively clone karo
- Edge cases handle karo: null, arrays, nested objects

(Hint: typeof check karo, Array.isArray() check karo, recursion use karo)

---

**Next Chapter: ES6 Features** → Let, const, arrow functions, destructuring, spread, modules — modern JavaScript features.