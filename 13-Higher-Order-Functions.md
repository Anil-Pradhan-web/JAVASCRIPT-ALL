# 13 - Higher-Order Functions

## Why This Topic Matters

Higher-Order Functions (HOFs) are functions that **operate on other functions** — either taking them as arguments or returning them. This is the foundation of **functional programming** in JavaScript.

Real-world use cases:
- **Array Methods**: `map()`, `filter()`, `reduce()` — sab HOFs hain
- **Callbacks**: Event handlers, setTimeout, promises
- **React**: HOCs (Higher-Order Components), hooks
- **Middleware**: Express.js, Redux middleware chains

## Real World Analogy

Socho tum ek **restaurant** manage karte ho 🏪

- **Regular Function** = Chef jo specific dish banata hai (anda curry)
- **Higher-Order Function** = Restaurant manager jo:
  1. **Functions accept karta hai**: "Waiter, yeh order kitchen ko do" (callback)
  2. **Functions return karta hai**: "Aaj ka special chef banao" (factory)

Manager (HOF) do kaam kar sakta hai:
1. Waiter ko order de (callback pass karo)
2. Naya chef hire karo (function return karo)

## Theory (Hinglish)

### Higher-Order Function Kya Hai?

HOF woh function hai jo:
1. **Doosre functions ko parameter mein le** (callback pattern)
2. **Doosra function return kare** (factory pattern)
3. **Ya dono kare**

### JavaScript Ka Built-in HOFs

```javascript
// 1. Functions jo functions accept karte hain
setTimeout(() => console.log("Hi"), 1000);
arr.map(x => x * 2);
arr.filter(x => x > 0);
arr.reduce((sum, x) => sum + x, 0);
button.addEventListener("click", handleClick);

// 2. Functions jo functions return karte hain
function multiply(x) {
    return function(y) {
        return x * y;
    };
}
```

### First-Class Functions

JavaScript mein functions **first-class citizens** hain — matlab:
- Functions ko variables mein store kar sakte ho
- Functions ko arrays/objects mein store kar sakte ho
- Functions ko arguments mein pass kar sakte ho
- Functions ko return kar sakte ho

## Syntax

```javascript
// HOF accepting a function (callback)
function hof(callback) {
    console.log("I'm the HOF");
    callback();  // Call the passed function
}

hof(() => console.log("I'm the callback"));

// HOF returning a function
function hofFactory(message) {
    return function() {
        console.log(message);
    };
}

let greeter = hofFactory("Hello!");
greeter();  // Hello!
```

## Code Examples

### Basic Example: Array Methods as HOFs

```javascript
let numbers = [1, 2, 3, 4, 5];                     // 1

// map — har element pe function apply karega
let doubled = numbers.map(function(num) {           // 2
    return num * 2;
});
console.log(doubled);  // [2, 4, 6, 8, 10]

// filter — condition satisfy karne wale elements return
let evens = numbers.filter(function(num) {          // 3
    return num % 2 === 0;
});
console.log(evens);  // [2, 4]

// reduce — array ko ek single value mein reduce karega
let sum = numbers.reduce(function(total, num) {     // 4
    return total + num;
}, 0);
console.log(sum);  // 15
```

**Line-by-line explanation:**
- **Line 1**: Array of numbers.
- **Line 2**: `map()` ek HOF hai jo callback function leta hai. Callback har element pe call hota hai, jo value return hogi woh nayi array mein jaati hai.
- **Line 3**: `filter()` bhi HOF hai. Callback true/false return karta hai. True wale elements nayi array mein jaate hain.
- **Line 4**: `reduce()` — callback 2 parameters leta hai: accumulator (total) aur current value. Har iteration mein accumulator update hota hai.

### Intermediate Example: Custom HOF — Timer Wrapper

```javascript
// HOF that wraps any function with timing
function withTiming(fn) {                           // 1
    return function(...args) {                      // 2 — returns new function
        console.time(fn.name);                      // 3 — start timer
        let result = fn(...args);                   // 4 — call original function
        console.timeEnd(fn.name);                   // 5 — end timer
        return result;                              // 6 — return original result
    };
}

// Functions to be wrapped
function slowSum(arr) {                             // 7
    return arr.reduce((a, b) => a + b, 0);
}

function slowMultiply(arr) {                        // 8
    return arr.reduce((a, b) => a * b, 1);
}

// Create timed versions
const timedSum = withTiming(slowSum);               // 9
const timedMultiply = withTiming(slowMultiply);

// Use them
let bigArray = Array.from({ length: 1000000 }, (_, i) => i + 1);

console.log("Running timed functions...");
timedSum(bigArray);      // slowSum: 12.3ms (example)
timedMultiply(bigArray); // slowMultiply: 11.8ms (example)

// Another HOF: validation wrapper
function withValidation(fn, validator) {             // 10
    return function(...args) {
        if (!validator(...args)) {
            throw new Error("Validation failed!");
        }
        return fn(...args);
    };
}

function divide(a, b) {                              // 11
    return a / b;
}

let safeDivide = withValidation(divide, (a, b) => b !== 0);
console.log(safeDivide(10, 2));  // 5
console.log(safeDivide(10, 0));  // Error: Validation failed!
```

**Line-by-line explanation:**
- **Line 1-6**: `withTiming` HOF — kisi bhi function ko timing se wrap karta hai.
- **Line 9**: Timed version create karte hain — `slowSum` function ko `withTiming` mein pass kiya.
- **Line 10-11**: `withValidation` HOF — validation logic ko function se alag rakhta hai (Separation of Concerns).

### Real World Example: Express.js-style Middleware Chain

```javascript
// Middleware chain — jaise Express.js mein hota hai
function createMiddlewareChain() {                   // 1
    let middlewares = [];                             // 2
    
    return {
        use(middleware) {                             // 3
            middlewares.push(middleware);
            return this;  // chaining ke liye
        },
        
        execute(initialData) {                        // 4
            // Compose all middlewares into one function
            let composed = middlewares.reduceRight(    // 5
                (next, middleware) => {
                    return function(data) {
                        return middleware(data, next);
                    };
                },
                (data) => data  // base case — last middleware ke baad
            );
            
            return composed(initialData);
        }
    };
}

// --- Usage ---
let chain = createMiddlewareChain();

// Middleware 1: Logging
chain.use((data, next) => {                           // 6
    console.log(`📝 Log: ${JSON.stringify(data)}`);
    return next(data);
});

// Middleware 2: Authentication check
chain.use((data, next) => {                           // 7
    if (!data.isAuthenticated) {
        console.log("❌ Authentication failed");
        return { error: "Unauthorized" };
    }
    return next(data);
});

// Middleware 3: Data enrichment
chain.use((data, next) => {                           // 8
    data.processedAt = new Date().toISOString();
    return next(data);
});

// Execute chain
let request1 = { user: "Anil", isAuthenticated: true };
let result1 = chain.execute(request1);
console.log("Result 1:", result1);

let request2 = { user: "Hacker", isAuthenticated: false };
let result2 = chain.execute(request2);
console.log("Result 2:", result2);

// --- Another HOF pattern: Partial Application ---
function partial(fn, ...presetArgs) {                  // 9
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name) {                       // 10
    return `${greeting}, ${name}!`;
}

let sayHello = partial(greet, "Hello");                // 11
let sayNamaste = partial(greet, "Namaste");

console.log(sayHello("Anil"));      // Hello, Anil!
console.log(sayNamaste("Rahul"));   // Namaste, Rahul!
```

**Line-by-line explanation:**
- **Line 1-5**: Middleware chain — har middleware function do arguments leta hai: data aur next function.
- **Line 5**: `reduceRight` — array ke right se left jaata hai. Middlewares ko compose karta hai: har middleware next middleware ko call karta hai.
- **Line 6-8**: Three middlewares — logging, auth check, data enrichment.
- **Line 9-11**: `partial` function — function ke kuch parameters pre-set karna (currying ka cousin).

## Memory Diagram

### Higher-Order Function Flow

```
withTiming(fn) returns new function:

┌─────────────────────────────────────────────┐
│ withTiming(slowSum)                         │
│                                             │
│ 1. Accepts function 'fn' (slowSum)          │
│ 2. Creates closure scope                    │
│ 3. Returns new function (timedSum)          │
└─────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────┐
│ timedSum(bigArray) executes:                │
│                                             │
│ console.time('slowSum')   → start timer    │
│ result = slowSum(bigArray) → call original │
│ console.timeEnd('slowSum') → end timer     │
│ return result               → return result│
└─────────────────────────────────────────────┘
```

### Middleware Chain — Execution Flow

```
execute(data) → middleware[0] → middleware[1] → middleware[2] → base
                   │               │               │              
                   ▼               ▼               ▼              
               Log: data    Check auth      Add timestamp         
                   │               │               │              
                   └───────────────┴───────────────┘              
                                       │                          
                                       ▼                          
                                  Final Result                    
```

## Common Beginner Mistakes

### Mistake 1: Callback vs HOF confusion

```javascript
// ❌ Callback function hai, HOF nahi
function callback() { console.log("Hi"); }

// ✅ Yeh HOF hai — callback accept kar raha hai
function hof(cb) { cb(); }
```

### Mistake 2: HOF mein return bhoolna

```javascript
// ❌ Galat — function return nahi kiya
function withLogging(fn) {
    fn();  // call toh kiya but return nahi
}
let wrapped = withLogging(someFunc);
console.log(wrapped); // undefined

// ✅ Sahi — new function return karo
function withLogging(fn) {
    return function(...args) {
        return fn(...args);
    };
}
```

### Mistake 3: Callback hell (nested callbacks)

```javascript
// ❌ Callback hell
getUser(id, function(user) {
    getPosts(user.id, function(posts) {
        getComments(posts[0].id, function(comments) {
            console.log(comments);
        });
    });
});

// ✅ Promises/Async await (later chapters)
```

## Behind The Scenes

### How map/filter/reduce Work Internally

```
Array.prototype.map = function(callback) {
    let result = [];
    for (let i = 0; i < this.length; i++) {
        result.push(callback(this[i], i, this));
    }
    return result;
};

Array.prototype.filter = function(callback) {
    let result = [];
    for (let i = 0; i < this.length; i++) {
        if (callback(this[i], i, this)) {
            result.push(this[i]);
        }
    }
    return result;
};

Array.prototype.reduce = function(callback, initial) {
    let accumulator = initial !== undefined ? initial : this[0];
    let startIndex = initial !== undefined ? 0 : 1;
    
    for (let i = startIndex; i < this.length; i++) {
        accumulator = callback(accumulator, this[i], i, this);
    }
    return accumulator;
};
```

### HOF and Memory

```
Each HOF call creates a new function in memory.
If you call a HOF inside a loop, you create
many functions — can be expensive.

// Bad — creates new function every iteration
for (let i = 0; i < 1000; i++) {
    arr.map(x => x * 2);  // new callback every time
}

// Better — define once
const double = x => x * 2;
for (let i = 0; i < 1000; i++) {
    arr.map(double);  // same function reference
}
```

## Interview Questions

### Theory Questions

1. Higher-Order Function kya hota hai? Examples do.
2. First-class functions kya hoti hain?
3. Callback function aur HOF mein kya relation hai?
4. `map`, `filter`, `reduce` — teeno ko ek line mein explain karo.
5. Function composition kya hota hai?

### Output Prediction Questions

```javascript
// Q1:
function repeat(fn, n) {
    for (let i = 0; i < n; i++) fn();
}
repeat(() => console.log("Hi"), 3);

// Q2:
function add(x) {
    return function(y) {
        return x + y;
    };
}
console.log(add(5)(3));

// Q3:
let numbers = [1, 2, 3, 4];
let result = numbers
    .filter(n => n % 2 === 0)
    .map(n => n * 10);
console.log(result);
```

### Scenario Questions

1. Ek HOF `compose` likho jo do functions leta hai aur ek naya function return karta hai jo pehle second function call kare, phir first function call kare.
   - `const add1 = x => x + 1;`
   - `const double = x => x * 2;`
   - `const add1ThenDouble = compose(double, add1);`
   - `add1ThenDouble(5); // (5+1)*2 = 12`

2. Ek `pipe` function likho jo multiple functions ko chain kare — ek function ka output doosre ka input.

## Summary

### Key Points 📝

- **HOF** = Function jo functions ko accept kare ya return kare
- **First-class functions**: JS mein functions = values
- **Built-in HOFs**: `map()`, `filter()`, `reduce()`, `forEach()`, `setTimeout()`
- **Callback pattern**: Function ko argument mein pass karna
- **Factory pattern**: Function jo function return kare
- **Composition**: Multiple functions ko combine karna
- **Partial Application**: Pre-setting some arguments
- **Function chaining**: `arr.filter().map().reduce()` — each returns array

---

# Practice Questions

### Easy Question 1
Ek HOF `processArray` likho jo array aur callback function lega. Callback har element pe apply hoga aur nayi array return hogi.

### Easy Question 2
Ek HOF `createDiscount` likho jo discount percentage lega aur ek function return karega jo price calculate kare.

### Medium Question 1
Ek `compose` function likho jo any number of functions leta ho (rest parameter use karo) aur unhein compose kare.

### Hard Question 1
Ek **`curry`** function implement karo:
```javascript
function add(a, b, c) { return a + b + c; }
let curriedAdd = curry(add);
curriedAdd(1)(2)(3); // 6
curriedAdd(1, 2)(3); // 6
curriedAdd(1)(2, 3); // 6
```

(Hint: Collect arguments until length matches, then execute)

---

**Next Chapter: Array Methods** → Detailed coverage of map, filter, reduce, find, some, every, sort, etc.