# 29 - Advanced Concepts Overview

## Why This Topic Matters

These advanced features make JavaScript more powerful. Generators for lazy evaluation, Proxies for meta-programming, Web Workers for parallelism — these concepts separate senior from junior developers.

## Generators

Functions that can be **paused and resumed** using `function*` syntax and `yield`.

```javascript
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numberGenerator();
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }

// Practical: Infinite ID generator
function* idGenerator() {
    let id = 1;
    while (true) yield id++;
}

const ids = idGenerator();
console.log(ids.next().value); // 1
console.log(ids.next().value); // 2
console.log(ids.next().value); // 3
```

## Proxies

Intercept and customize operations on objects.

```javascript
const handler = {
    get(target, prop) {
        if (prop === "password") return "🔒 Hidden";
        if (prop in target) return target[prop];
        return `Property "${prop}" not found`;
    },
    set(target, prop, value) {
        if (prop === "age" && (value < 0 || value > 150)) {
            throw new Error("Invalid age");
        }
        target[prop] = value;
        return true;
    }
};

const user = new Proxy({ name: "Anil", age: 25 }, handler);
console.log(user.name); // "Anil"
console.log(user.password); // "🔒 Hidden"
console.log(user.nonExistent); // 'Property "nonExistent" not found'
user.age = 200; // ❌ Error: Invalid age
```

## Web Workers

Run JavaScript in background threads for parallel execution.

```javascript
// main.js
const worker = new Worker("worker.js");
worker.postMessage({ data: [1, 2, 3, 4, 5] });
worker.onmessage = (e) => console.log("Result:", e.data);

// worker.js
onmessage = function(e) {
    const result = e.data.data.map(n => n * n);
    postMessage(result);
};
```

## Optional Chaining & Nullish Coalescing

```javascript
const user = { address: { city: "Delhi" } };
console.log(user?.address?.city);          // "Delhi" (safe access)
console.log(user?.contact?.phone ?? "N/A"); // "N/A" (nullish)
```

---

# Practice Questions

### Easy: Create a generator that yields numbers 1 to 5.

### Medium: Use Proxy to validate object properties — only allow string values.

### Hard: Create a Web Worker that sorts an array and returns it.

---

**Next Chapter: Interview Preparation** → Most common JS interview questions.