# 30 - Interview Preparation

## Most Common JS Interview Questions

### 1. var vs let vs const

**Q: Difference between var, let, and const?**

```javascript
// Hoisting
console.log(a); // undefined (var hoisted)
var a = 5;

console.log(b); // ❌ ReferenceError — TDZ!
let b = 10;

console.log(c); // ❌ ReferenceError — TDZ!
const c = 15;

// Scope
function test() {
    var x = 1;    // Function scoped
    let y = 2;    // Block scoped
    const z = 3;  // Block scoped
    
    if (true) {
        var x = 10;   // Same x! Overwrites!
        let y = 20;   // Different y (block scoped)
    }
    
    console.log(x); // 10 (var leaks!)
    console.log(y); // 2 (let is safe)
}

// Reassignment
var v = 1; v = 2;  // ✅
let l = 1; l = 2;  // ✅
const c = 1; c = 2; // ❌ TypeError

// const with objects
const obj = { name: "Anil" };
obj.name = "Rahul"; // ✅ Allowed — modifying, not reassigning
obj = {};            // ❌ TypeError — reassigning
```

### 2. Closure + setTimeout Loop Problem

**Q: Predict output and fix:**

```javascript
// PROBLEM: var with closure in loop
for (var i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 0); // 5, 5, 5, 5, 5
}

// Why? var is function scoped, one i shared across all iterations
// By the time setTimeout runs, i is already 5

// SOLUTION 1: Use let (block scoped)
for (let i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 0); // 0, 1, 2, 3, 4
}

// SOLUTION 2: IIFE (Immediately Invoked Function Expression)
for (var i = 0; i < 5; i++) {
    (function(j) {
        setTimeout(() => console.log(j), 0);
    })(i); // 0, 1, 2, 3, 4
}

// SOLUTION 3: bind
for (var i = 0; i < 5; i++) {
    setTimeout(console.log.bind(console, i), 0);
}
```

### 3. Event Loop Output Prediction

**Q: What's the output?**

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");

// Output: 1, 4, 3, 2
// Order: Sync (1,4) → Microtask (Promise → 3) → Macrotask (setTimeout → 2)

// More complex:
console.log("A");
setTimeout(() => {
    console.log("B");
    Promise.resolve().then(() => console.log("C"));
}, 0);
Promise.resolve().then(() => {
    console.log("D");
    setTimeout(() => console.log("E"), 0);
});
console.log("F");
// Output: A, F, D, B, C, E
```

### 4. this Keyword

**Q: What will this output?**

```javascript
const obj = {
    name: "Anil",
    regular: function() {
        console.log(this.name);
    },
    arrow: () => {
        console.log(this.name); // undefined (this = global/window)
    }
};

obj.regular(); // "Anil"
obj.arrow();   // undefined

const fn1 = obj.regular;
fn1(); // undefined (this lost!)

const fn2 = obj.regular.bind(obj);
fn2(); // "Anil"
```

### 5. Deep vs Shallow Copy

**Q: How to clone an object?**

```javascript
const original = { a: 1, b: { c: 2, d: [3, 4] } };

// SHALLOW — inner objects still reference
const shallow1 = { ...original };
const shallow2 = Object.assign({}, original);

shallow1.b.c = 99;
console.log(original.b.c); // 99! — Modified!

// DEEP — simple but limited
const deep1 = JSON.parse(JSON.stringify(original));

// DEEP — recursive
function deepClone(obj) {
    if (obj === null || typeof obj !== "object") return obj;
    if (Array.isArray(obj)) return obj.map(deepClone);
    if (obj instanceof Date) return new Date(obj);
    if (obj instanceof RegExp) return new RegExp(obj);
    
    const clone = {};
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            clone[key] = deepClone(obj[key]);
        }
    }
    return clone;
}
```

### 6. Debounce Implementation

```javascript
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}
```

### 7. Throttle Implementation

```javascript
function throttle(fn, limit) {
    let waiting = false;
    return function(...args) {
        if (!waiting) {
            fn.apply(this, args);
            waiting = true;
            setTimeout(() => waiting = false, limit);
        }
    };
}
```

### 8. Promise.all Implementation

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];
        let completed = 0;
        
        if (promises.length === 0) {
            resolve(results);
            return;
        }
        
        promises.forEach((promise, index) => {
            Promise.resolve(promise)
                .then(result => {
                    results[index] = result;
                    completed++;
                    if (completed === promises.length) resolve(results);
                })
                .catch(reject);
        });
    });
}
```

### 9. Flatten Array

```javascript
function flatten(arr) {
    return arr.reduce((acc, val) => 
        acc.concat(Array.isArray(val) ? flatten(val) : val), []);
}

console.log(flatten([1, [2, [3, 4], 5], 6])); // [1, 2, 3, 4, 5, 6]
```

### 10. Currying

```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        }
        return (...more) => curried(...args, ...more);
    };
}
```

### 11. Polyfill for bind

```javascript
if (!Function.prototype.bind) {
    Function.prototype.bind = function(thisArg, ...boundArgs) {
        const fn = this;
        return function(...args) {
            return fn.apply(thisArg, [...boundArgs, ...args]);
        };
    };
}
```

### 12. async/await vs Promises

**Q: Convert this to async/await:**

```javascript
// Promise version
function getUser(id) {
    return fetch(`/users/${id}`)
        .then(r => r.json())
        .then(user => fetch(`/posts?userId=${user.id}`))
        .then(r => r.json())
        .catch(err => console.error(err));
}

// Async/await version
async function getUser(id) {
    try {
        const user = await fetch(`/users/${id}`).then(r => r.json());
        const posts = await fetch(`/posts?userId=${user.id}`).then(r => r.json());
        return posts;
    } catch (err) {
        console.error(err);
    }
}
```

## Quick Interview Cheatsheet

| Topic | Key Points |
|-------|-----------|
| **Closures** | Function + lexical scope. Inner function remembers outer variables |
| **Hoisting** | var→undefined, let/const→TDZ, function→fully hoisted |
| **this** | Depends on call site (how function is called), not definition |
| **Event Loop** | Sync → Microtasks (Promises) → Macrotasks (setTimeout) |
| **== vs ===** | Always use `===` (no type coercion) |
| **null vs undefined** | null = intentional, undefined = unassigned |
| **Spread vs Rest** | `...` expands (spread) or collects (rest) |
| **map vs forEach** | map returns new array, forEach returns undefined |
| **slice vs splice** | slice copies, splice mutates |
| **Promise methods** | all (all or fail), race (first), allSettled (all results), any (first success) |