# 22 - Modules

## Why This Topic Matters

Modules let you **split code into separate files** — each file has its own scope, and you explicitly share only what you want. Without modules, all your variables would be in global scope, causing naming conflicts and messy code.

Real-world use cases:
- **React**: Each component is a module
- **Node.js**: Express, routes, controllers — all separate modules
- **Utility Libraries**: lodash, axios — imported as modules
- **Project Organization**: API service, helpers, config — file per concern

## Real World Analogy

Socho tum ek **office** manage karte ho 🏢

- **Modules** = Different departments (HR, Finance, Engineering)
- **Export** = Department jo services provide karta hai (HR gives employee records)
- **Import** = Departments ek doosre ki services use karte hain
- **Default Export** = Department ka head (one main person)
- **Named Export** = Department ki specific services (payroll, hiring, training)

Bina modules ke: Saare employees ek hi room mein bhare hain — chaos!
Modules ke saath: Har department apne kaam mein focused — organized!

## Theory (Hinglish)

### Modules Kya Hain?

Module ek **JavaScript file** hai jo `import`/`export` keywords use karta hai. Har module ka apna **scope** hota hai — variables/functions module ke bahar accessible nahi hote jab tak explicitly export na kare.

### Benefits of Modules

1. **Encapsulation** — Private scope, no global pollution
2. **Reusability** — Ek baar likho, kahin bhi import karo
3. **Maintainability** — Code organized, files chhoti
4. **Lazy Loading** — Dynamic imports pe load karo jab zaroorat ho
5. **Tree Shaking** — Unused code automatically hata do (bundlers)

### Types of Exports

```javascript
// === Named Exports (multiple per file) ===
export const PI = 3.14;
export function add(a, b) { return a + b; }
export class Calculator { /* ... */ }

// === Default Export (one per file) ===
export default function greet(name) {
    return `Hello, ${name}!`;
}

// === Mixed ===
export default MainComponent;
export function helperFunction() {}
```

### Types of Imports

```javascript
// Named import
import { add, PI } from "./math.js";

// Rename import
import { add as sum } from "./math.js";

// Import all (namespace)
import * as MathUtils from "./math.js";
MathUtils.add(2, 3);

// Default import
import greet from "./greeter.js";

// Default + Named together
import React, { useState } from "react";

// Dynamic import (returns Promise)
const module = await import("./math.js");
```

## Syntax

```javascript
// math.js — Exporting module
export const PI = 3.14159;

export function circleArea(radius) {
    return PI * radius * radius;
}

function privateHelper() {
    // This function is NOT exported — private to this module
    console.log("I'm private!");
}

// app.js — Importing module
import { PI, circleArea } from "./math.js";

console.log(circleArea(5)); // 78.53975
```

## Code Examples

### Basic Example: Utility Modules

```javascript
// ====== utils/validators.js ======
export function isValidEmail(email) {                          // 1
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}

export function isValidPassword(password) {                    // 2
    if (password.length < 8) return false;
    if (!/[A-Z]/.test(password)) return false;
    if (!/[0-9]/.test(password)) return false;
    return true;
}

export function isAdult(age) {                                 // 3
    return age >= 18;
}

// Private helper (not exported)
function sanitizeString(str) {                                 // 4
    return str.trim().toLowerCase();
}

// ====== utils/formatters.js ======
export function formatCurrency(amount, currency = "INR") {     // 5
    return new Intl.NumberFormat("en-IN", {
        style: "currency",
        currency: currency
    }).format(amount);
}

export function formatDate(date) {                             // 6
    return new Date(date).toLocaleDateString("en-IN", {
        year: "numeric",
        month: "long",
        day: "numeric"
    });
}

export function truncateText(text, maxLength = 100) {          // 7
    if (text.length <= maxLength) return text;
    return text.substring(0, maxLength) + "...";
}

// ====== app.js ======
import { isValidEmail, isValidPassword, isAdult } from "./utils/validators.js";
import { formatCurrency, formatDate, truncateText } from "./utils/formatters.js";

// Usage
let email = "anil@example.com";
console.log(`✅ Email valid: ${isValidEmail(email)}`);

let password = "Weak1";
console.log(`🔒 Password valid: ${isValidPassword(password)}`);  // false

let price = formatCurrency(25000);
console.log(`💰 Price: ${price}`);  // ₹25,000.00

let longText = "This is a very long text that needs to be truncated...";
console.log(truncateText(longText, 20));
```

**Line-by-line explanation:**
- **Line 1-3**: Named exports — multiple functions ek file se export ho rahi hain.
- **Line 4**: `sanitizeString` export nahi hui — yeh module ke andar private hai.
- **Line 5-7**: Formatters module — har function ek specific formatting karta hai.
- **Line 8-9**: Named imports — exactly wohi functions import karo jo chahiye.

### Intermediate Example: Class Module with Default Export

```javascript
// ====== services/userService.js ======
const API_URL = "https://jsonplaceholder.typicode.com";        // 1

export default class UserService {                              // 2 — default export
    static async getAll() {                                     // 3
        let response = await fetch(`${API_URL}/users`);
        return response.json();
    }
    
    static async getById(id) {
        let response = await fetch(`${API_URL}/users/${id}`);
        return response.json();
    }
    
    static async create(userData) {
        let response = await fetch(`${API_URL}/users`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(userData)
        });
        return response.json();
    }
}

// Named export — additional utility
export function formatUserName(user) {                         // 4
    return `${user.name} (${user.email})`;
}

// ====== app.js ======
import UserService, { formatUserName } from "./services/userService.js";  // 5

// Usage
async function main() {
    let users = await UserService.getAll();
    console.log(`📊 Total users: ${users.length}`);
    
    let firstUser = users[0];
    console.log("👤", formatUserName(firstUser));
}

main();
```

**Line-by-line explanation:**
- **Line 1**: Module-level constant — sirf is file mein accessible.
- **Line 2**: `export default class` — ek file mein sirf ek default export allowed hai.
- **Line 3**: Static methods — class ka instance banaye bina use kar sakte hain.
- **Line 4**: Named export alongside default export.
- **Line 5**: Default import (UserService) + Named import (formatUserName) ek saath.

### Real World Example: Library with Re-export

```javascript
// ====== lib/index.js — Barrel file (re-exports) ======

// Re-export everything from other modules
export { default as UserService } from "./services/userService.js";    // 1
export * from "./services/postService.js";                              // 2
export { isValidEmail, isValidPassword } from "./utils/validators.js";
export { formatCurrency, formatDate } from "./utils/formatters.js";

// ====== services/postService.js ======
const API_URL = "https://jsonplaceholder.typicode.com";

export async function getAllPosts() {
    let res = await fetch(`${API_URL}/posts`);
    return res.json();
}

export async function getPostById(id) {
    let res = await fetch(`${API_URL}/posts/${id}`);
    return res.json();
}

export async function createPost(data) {
    let res = await fetch(`${API_URL}/posts`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data)
    });
    return res.json();
}

export const POSTS_PER_PAGE = 10;                                     // 3

// ====== utils/constants.js ======
export const APP_NAME = "MyApp";
export const VERSION = "1.0.0";
export const MAX_LOGIN_ATTEMPTS = 3;

// ====== config.js ======
export default {                                                       // 4
    apiUrl: process.env.API_URL || "http://localhost:3000",
    timeout: 5000,
    retryAttempts: 3,
    theme: {
        primaryColor: "#007bff",
        secondaryColor: "#6c757d"
    }
};

// ====== Dynamic Import Example ======
async function loadAdminModule() {                                     // 5
    try {
        const adminModule = await import("./services/adminService.js");
        adminModule.initializeAdminPanel();
    } catch (error) {
        console.error("Failed to load admin module:", error);
    }
}

// Admin module tab load karo jab zaroorat ho (not on app start)
document.getElementById("adminBtn").addEventListener("click", loadAdminModule);

// ====== main.js ======
import config from "./config.js";
import * as API from "./lib/index.js";                                 // 6

console.log(`🚀 Starting ${config.appName || APP_NAME} v${VERSION}`);

// Use the imported API namespace
async function init() {
    let posts = await API.getAllPosts();
    console.log(`📝 Loaded ${posts.length} posts`);
    
    let users = await API.UserService.getAll();
    console.log(`👥 Loaded ${users.length} users`);
}
```

**Line-by-line explanation:**
- **Line 1**: `export { default as X }` — default export ko rename karke re-export karo.
- **Line 2**: `export *` — saare named exports re-export karo.
- **Line 3**: Named export as constant.
- **Line 4**: Default export — object ko directly export.
- **Line 5**: Dynamic import — module ko runtime mein load karo (lazy loading).
- **Line 6**: Namespace import — `* as API` se saare exports ek object mein.

## Memory Diagram

### Module System

```
File: math.js
┌─────────────────────────────┐
│ Module Scope (Private)      │
│                             │
│ const PI = 3.14;           │  ← Private? NO, exported
│ function add(a, b) {...}   │  ← Private? NO, exported
│ function privateHelper()   │  ← Private! Not exported
│   { console.log("secret"); }│
└─────────────────────────────┘
        │
        │ export { PI, add }
        │
        ▼
File: app.js
┌─────────────────────────────┐
│ import { PI, add }         │
│                             │
│ console.log(PI);  // 3.14  │  ← Accessible
│ console.log(add(2,3));// 5 │  ← Accessible
│ privateHelper(); // ERROR! │  ← NOT accessible
└─────────────────────────────┘
```

### Module Execution

```
Each module is executed ONCE when first imported.
Result is cached for subsequent imports.

math.js first imported:
│
├── Module code executes
├── Exports are registered
├── Result cached
│
math.js imported again (same file):
│
├── Returns cached exports
├── Code does NOT re-execute
```

## Common Beginner Mistakes

### Mistake 1: Forgetting .js extension in browser

```javascript
// ❌ Galat (browser)
import { add } from "./math";  // Browser needs .js extension!

// ✅ Sahi (browser)
import { add } from "./math.js";

// ⚠️ Node.js with "type": "module" in package.json
// Both work in Node:
import { add } from "./math";    // Node resolves .js automatically
import { add } from "./math.js";
```

### Mistake 2: Trying to import without export

```javascript
// ❌ Galat — file exports kuch nahi
import { secret } from "./private.js"; // secret undefined!

// ✅ Sahi — pehle export karo
// private.js
export const secret = "Value";
```

### Mistake 3: Circular dependencies

```javascript
// a.js
import { bFunc } from "./b.js";
export function aFunc() { bFunc(); }

// b.js
import { aFunc } from "./a.js";  // ❌ Circular!
export function bFunc() { aFunc(); }

// Yeh undefined values de sakta hai ya error.
// Solution: Common utilities ko third file mein daalo.
```

## Behind The Scenes

### ES Modules vs CommonJS

```
ES Modules (import/export)     CommonJS (require/module.exports)
───────────────────────────    ───────────────────────────────────
Standard, modern               Legacy (Node.js default)
Static — imports at top        Dynamic — require anywhere
Async                          Synchronous
Tree-shakeable                 Not tree-shakeable
`import { x } from "./y.js"`   `const { x } = require("./y")`
Browser native support          Not supported in browsers

Node.js now supports both!
- .mjs → ES Module
- .cjs → CommonJS
- .js → depends on package.json "type"
```

### How Bundlers Work

```
You Write:                         Bundler (Webpack/Vite):
import { add } from "./math.js"    │
import { sub } from "./calc.js"    ├── Reads all imports
                                   ├── Follows dependency tree
Your Code:                         ├── Combines into ONE file
  math.js → add(), PI             ├── Removes unused exports
  calc.js → sub(), mul()          │   (Tree Shaking)
  app.js → uses add() only        └── Output: bundle.js
                                   │
                                   └── Your app now loads
                                       ONE JavaScript file!
```

## Interview Questions

### Theory Questions
1. Named export aur default export mein kya difference hai?
2. `import * as X` aur `import X` mein kya difference hai?
3. Circular dependency kya hota hai? Kaise avoid karein?
4. Dynamic imports kya hain? Kab use karte hain?
5. ES Modules aur CommonJS mein kya difference hai?

### Coding Questions
1. Ek module kaise banayenge jisme ek default export aur multiple named exports ho?
2. Barrel file kya hota hai? Kaise banate hain?

## Summary

| Concept | Syntax | Use Case |
|---------|--------|----------|
| Named Export | `export const x = 5` | Multiple exports per file |
| Default Export | `export default class` | One main export per file |
| Named Import | `import { x } from "./y"` | Import specific items |
| Default Import | `import x from "./y"` | Import main item |
| Namespace Import | `import * as X from "./y"` | Import all as object |
| Dynamic Import | `const m = await import("./y")` | Lazy loading |
| Re-export | `export { x } from "./y"` | Barrel files |

---

# Practice Questions

### Easy Question 1
Do modules banao:
1. `greetings.js` — export `sayHello(name)` and `sayGoodbye(name)` functions
2. `app.js` — import and use both functions

### Medium Question 1
Ek `config.js` module banao jo default export kare ek configuration object. Aur ek `helpers.js` module banao jo kuch utility functions export kare. `main.js` mein dono ko import karo.

### Hard Question 1
Ek **math library** banao with modules:
- `math/arithmetic.js` — add, subtract, multiply, divide
- `math/advanced.js` — power, factorial, fibonacci (uses arithmetic)
- `math/index.js` — barrel file jo sab re-export kare
- `app.js` — sirf `import * as Math from "./math/index.js"` kare aur saare functions use kare

---

**Next Chapter: Classes and OOP** → Constructor `extends`, `super`, static methods, private fields, getters/setters.