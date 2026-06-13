# 12 - Closures

## Why This Topic Matters

Closures are JavaScript's **superpower**. They allow functions to "remember" variables from their creation scope even after that scope is gone. Closures are used everywhere — React hooks, callbacks, event handlers, module pattern, debouncing, throttling.

Real-world use cases:
- **React Hooks**: `useState`, `useEffect` internally use closures
- **Event Handlers**: Click handler remembers state from creation time
- **Module Pattern**: Private variables in JavaScript
- **Debouncing/Throttling**: Remember the last timer ID
- **Interview Favorite**: Almost every JS interview has closure questions

## Real World Analogy

Socho tum ek **time capsule** buriye ho ⏳

- **Function** = Time capsule
- **Variables** = Items andar rakhe
- **Closure** = Jab tum capsule band karte ho, to items andar hi rehte hain chaahe kitna bhi time ho jaye

Thoda aur simple example:
```
Tum apne bachpan ka ek box (function) banate ho
Aur andar ek toy (variable) rakhte ho — 5 rupaye
Box band karte ho (function return karte ho)
20 saal baad box kholte ho (function call karte ho)
→ Toy abhi bhi andar hai! 5 rupaye abhi bhi hain!
```

## Theory (Hinglish)

### Closure Kya Hai?

Closure tab banta hai jab ek function apne **lexical scope** ke variables ko "remember" karta hai, even after parent function execute ho chuka hai.

```javascript
function outer() {
    let secret = "My Secret";  // outer ka variable
    
    function inner() {
        console.log(secret);  // inner ko outer ka variable access hai
    }
    
    return inner;
}

let myFunction = outer();  // outer execute hua, lekin...
myFunction();  // "My Secret" — secret abhi bhi accessible hai!
```

### Closure kaise banta hai?

Closure tabhi banta hai jab:
1. Ek function doosre function ke **andar** define ho
2. Inner function parent function ke **variables ko reference** kare
3. Inner function ko parent function ke **bahar** use kiya jaye

### Closures Practical Uses

1. **Private Variables**: Data hiding
2. **Factory Functions**: Functions jo functions banayein
3. **Callbacks**: setTimeout, event listeners, promises
4. **Partial Application**: Pre-setting some parameters
5. **Memoization**: Caching results

## Syntax

```javascript
// Basic closure pattern
function createFunction() {
    let value = 0;           // Private variable
    
    return function() {      // Closure
        value++;
        return value;
    };
}

let counter = createFunction();
console.log(counter()); // 1
console.log(counter()); // 2

// Closure with parameters
function multiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

let double = multiplier(2);
console.log(double(5)); // 10
```

## Code Examples

### Basic Example: Counter

```javascript
function createCounter() {                           // 1
    let count = 0;                                   // 2 — private variable
    
    return function() {                              // 3 — closure
        count++;                                     // 4 — count ko remember karega
        return count;
    };
}

let counter = createCounter();                       // 5

console.log(counter());  // 1                        // 6
console.log(counter());  // 2
console.log(counter());  // 3

let anotherCounter = createCounter();                 // 7 — naya counter, naya scope
console.log(anotherCounter());  // 1                  // 8 — alag count!
console.log(counter());  // 4                          // original counter still 4
```

**Line-by-line explanation:**
- **Line 1**: `createCounter` ek factory function hai.
- **Line 2**: `count` local variable — yeh function scope mein hai.
- **Line 3-4**: Return kiya hua function ek **closure** hai. Yeh `count` variable ko "remember" karega.
- **Line 5**: `counter` ko `createCounter()` ka result assign kiya — woh inner function.
- **Line 6**: Har baar `counter()` call karne pe `count` increment hota hai. `count` function ke scope mein safe hai.
- **Line 7-8**: `anotherCounter` naya closure hai apne alag `count` ke saath. Original counter unaffected.

### Intermediate Example: Private Variables (Bank Account)

```javascript
function createBankAccount(owner, initialBalance) {    // 1
    let balance = initialBalance;                       // 2 — private
    
    return {
        owner: owner,                                   // 3 — public
        
        deposit(amount) {                               // 4 — closure method
            if (amount <= 0) {
                console.log("❌ Invalid amount");
                return;
            }
            balance += amount;
            console.log(`✅ ${owner} deposited ₹${amount}. Balance: ₹${balance}`);
        },
        
        withdraw(amount) {                               // 5 — closure method
            if (amount > balance) {
                console.log(`❌ Insufficient balance for ${owner}`);
                return;
            }
            balance -= amount;
            console.log(`✅ ${owner} withdrew ₹${amount}. Balance: ₹${balance}`);
        },
        
        getBalance() {                                   // 6 — closure method
            console.log(`💰 ${owner}'s balance: ₹${balance}`);
            return balance;
        },
        
        transfer(amount, targetAccount) {                // 7 — closure method
            if (amount > balance) {
                console.log(`❌ Insufficient funds for transfer`);
                return;
            }
            this.withdraw(amount);
            targetAccount.deposit(amount);
            console.log(`✅ Transfer of ₹${amount} complete`);
        }
    };
}

let anilAccount = createBankAccount("Anil", 5000);       // 8
let rahulAccount = createBankAccount("Rahul", 3000);

anilAccount.deposit(2000);    // ✅ Anil deposited ₹2000. Balance: ₹7000
anilAccount.withdraw(500);     // ✅ Anil withdrew ₹500. Balance: ₹6500
anilAccount.getBalance();     // 💰 Anil's balance: ₹6500

// Private variable cannot be accessed directly!
console.log(anilAccount.balance);  // ❌ undefined

// Transfer
anilAccount.transfer(2000, rahulAccount);  // ✅ Transfer of ₹2000 complete
rahulAccount.getBalance();  // 💰 Rahul's balance: ₹5000

// Each account has independent balance
console.log(anilAccount.getBalance() === rahulAccount.getBalance()); // false
```

**Line-by-line explanation:**
- **Line 1-7**: Factory function jo bank account banata hai.
- **Line 2**: `balance` ek private variable hai — bahar se directly accessible nahi.
- **Line 4-7**: Methods (closures) jo `balance` variable ko access kar sakte hain.
- **Line 8**: Har account ka apna closure scope hai with independent `balance`.

### Real World Example: useMemo-like Caching (Memoization)

```javascript
// Memoization — expensive calculations ko cache karna
function createMemoizedFunction(fn) {                    // 1
    let cache = {};                                      // 2 — private cache
    
    return function(...args) {                           // 3 — closure
        let key = JSON.stringify(args);                  // 4
        
        if (cache[key] !== undefined) {                  // 5 — cache hit
            console.log(`⚡ Cache hit for ${key}`);
            return cache[key];
        }
        
        console.log(`🔄 Computing for ${key}...`);
        let result = fn(...args);                        // 6 — calculate
        cache[key] = result;                             // 7 — store in cache
        return result;
    };
}

// Expensive function — Fibonacci (slow recursive)
function slowFibonacci(n) {                              // 8
    if (n <= 1) return n;
    return slowFibonacci(n - 1) + slowFibonacci(n - 2);
}

// Memoized version
const fastFibonacci = createMemoizedFunction(slowFibonacci);

console.log("First call (computing):");
console.log(fastFibonacci(40));  // 🔄 Computing... → 102334155 (slow)
console.log("Second call (cached):");
console.log(fastFibonacci(40));  // ⚡ Cache hit! → 102334155 (instant!)

// Practical: API response caching
function createApiCache() {                              // 9
    let cache = new Map();                               // 10
    let cacheDuration = 60000;  // 1 minute
    
    return {
        async getData(url) {
            let cached = cache.get(url);
            if (cached && (Date.now() - cached.timestamp) < cacheDuration) {
                console.log(`📦 Returning cached data for: ${url}`);
                return cached.data;
            }
            
            console.log(`🌐 Fetching fresh data: ${url}`);
            let response = await fetch(url);
            let data = await response.json();
            
            cache.set(url, {
                data: data,
                timestamp: Date.now()
            });
            
            return data;
        },
        
        clearCache() {
            cache.clear();
            console.log("🗑️ Cache cleared");
        },
        
        getCacheSize() {
            return cache.size;
        }
    };
}
```

**Line-by-line explanation:**
- **Line 1-7**: `createMemoizedFunction` — ek generic caching wrapper.
- **Line 2**: `cache` object private hai — closure scope mein.
- **Line 4**: Arguments ko stringify karke key banate hain.
- **Line 5**: Cache hit — agar result already cached hai to return karo.
- **Line 6-7**: Cache miss — calculate karo aur store karo.
- **Line 8**: Slow Fibonacci function (exponential complexity).
- **Line 9-11**: Real-world API caching with expiration.

## Memory Diagram

### Closure Memory

```
function outer() {
    let x = 10;
    return function inner() {
        console.log(x);
    };
}
let fn = outer();

Memory Diagram:

Global Scope:
┌─────────────────────────────┐
│ fn = <function>            │
│ outer = <function>         │
└─────────────────────────────┘

After outer() executes:
outer() Execution Context:
┌─────────────────────────────┐
│ x = 10                     │
│ returns inner function      │
└─────────────────────────────┘
        │
        ▼ (outer's context is POPPED from stack)
        │
BUT! inner function keeps a reference to
outer's lexical environment:
        │
        ▼
Closure ([[Scopes]] property):
┌─────────────────────────────┐
│ x = 10  ← Still in memory! │
│ (Not garbage collected)     │
└─────────────────────────────┘

This is called "Preserved Scope" or "Closure".
inner() can still access x even though outer() is gone!
```

### Multiple Closures — Independent Scopes

```
let counter1 = createCounter();  // closure 1
let counter2 = createCounter();  // closure 2

Memory:
┌─────────────────────────────────────────────┐
│ Global Scope:                              │
│ counter1 = <function>                      │
│ counter2 = <function>                      │
├─────────────────────────────────────────────┤
│ Closure 1 (counter1's [[Scopes]]):         │
│   count = 3  (incremented 3 times)         │
├─────────────────────────────────────────────┤
│ Closure 2 (counter2's [[Scopes]]):         │
│   count = 1  (incremented 1 time)          │
└─────────────────────────────────────────────┘

Each closure has its own COPY of the variable.
They are completely independent!
```

## Common Beginner Mistakes

### Mistake 1: Closure in loops (var issue)

```javascript
// ❌ Galat
for (var i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 5, 5, 5, 5, 5
}

// ✅ Sahi — let block scope
for (let i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 0, 1, 2, 3, 4
}

// ✅ Sahi — closure with IIFE (old way)
for (var i = 0; i < 5; i++) {
    (function(j) {
        setTimeout(() => console.log(j), 100);
    })(i); // 0, 1, 2, 3, 4
}
```

### Mistake 2: Closure creating memory leaks

```javascript
// ❌ Galat — closure bada object hold karta hai
function createLeak() {
    let hugeData = new Array(1000000).fill("💾");
    
    return function() {
        console.log("Leak!");
        // 'hugeData' is never used but closure holds reference!
    };
}

// ✅ Sahi — only reference what you need
function createNoLeak() {
    let hugeData = new Array(1000000).fill("💾");
    let message = "No leak!";
    
    return function() {
        console.log(message);
        // Only 'message' is in closure, not hugeData
    };
}
```

### Mistake 3: Thinking closure = current value

```javascript
function createFunctions() {
    let funcs = [];
    
    // ❌ Wrong expectation
    for (var i = 0; i < 3; i++) {
        funcs.push(function() {
            console.log(i); // thinks: 0, 1, 2 — but actually: 3, 3, 3
        });
    }
    
    // ✅ With let
    for (let i = 0; i < 3; i++) {
        funcs.push(function() {
            console.log(i); // 0, 1, 2
        });
    }
    
    return funcs;
}
```

## Behind The Scenes

### How Closures Work Internally (V8 Engine)

```
Each function has an internal property: [[Scopes]]
This is an array of lexical environments that the function
has access to.

function outer() {
    let a = 1;
    function inner() {
        let b = 2;
        console.log(a + b);
    }
    return inner;
}

inner.[[Scopes]] = [
    { a: 1 },           // outer's lexical environment
    { outer: <func> },  // global scope
    { ... }              // more globals
]

When inner is created, it captures the entire scope chain
as its [[Scopes]] property. Only the variables that are
actually referenced are kept in memory (V8 optimization).
```

### Closure and Garbage Collection

```
Normally, when a function finishes:
→ Its local variables are eligible for garbage collection
→ Memory is freed

But with closures:
→ If inner function holds references to outer variables
→ Those variables are NOT garbage collected
→ They stay in memory as long as the inner function exists

Memory management tip:
- If you don't need a closure anymore, set it to null
- This allows the closure and its scope to be GC'd
- Be careful not to create closures that hold large data
  unnecessarily
```

## Interview Questions

### Theory Questions

1. Closure kya hota hai? Real-life example do.
2. Closures kis tarah ke problems solve karte hain?
3. Closure aur scope chain mein kya relation hai?
4. Closure ka memory implications kya hain? Kab memory leak hota hai?
5. Module pattern closures kaise use karta hai?

### Output Prediction Questions

```javascript
// Q1:
function outer() {
    let count = 0;
    return function() {
        count++;
        return count;
    };
}
let fn1 = outer();
let fn2 = outer();
console.log(fn1(), fn1(), fn2());

// Q2:
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}

// Q3:
function createIncrement() {
    let count = 0;
    function increment() {
        count++;
    }
    let message = `Count is ${count}`;
    function log() {
        console.log(message);
    }
    return [increment, log];
}
const [increment, log] = createIncrement();
increment();
increment();
log(); // ?

// Q4:
let x = 1;
function outer() {
    let x = 2;
    function inner() {
        console.log(x);
    }
    return inner;
}
let fn = outer();
x = 3;
fn(); // ?
```

### Scenario Questions

1. Ek `once` function likho jo kisi bhi function ko sirf **ek baar** execute hone de. Second call pe ignore kare.
   - `const initialize = once(() => console.log("Init!"));`
   - `initialize(); // "Init!"`
   - `initialize(); // (nothing happens)`

2. Ek **throttle** function implement karo using closures. Har 1 second mein maximum ek baar function call ho.

## Summary

### Key Points 📝

- **Closure** = Function + uske creation time ke variables ka reference
- Closure tab banta hai jab inner function parent function ke variables ko reference kare
- **Private variables** — closures se bina classes ke encapsulation
- **Factory functions** — closures se customized functions banate hain
- **Memoization** — caching using closures
- **Module pattern** — public/private methods using closures
- **vars in loops** — closure problem with `var`, solved by `let`
- **Memory** — closures prevent garbage collection of referenced variables
- **Interview favorite** — closures ko practically samajhna most JS interviews mein puchha jaata hai

### Closure Patterns Cheatsheet

```javascript
// 1. Counter
function counter() {
    let count = 0;
    return () => ++count;
}

// 2. Private variable
function person(name) {
    return {
        getName: () => name,
        setName: (n) => { name = n; }
    };
}

// 3. Function factory
function multiply(factor) {
    return (num) => num * factor;
}

// 4. Once
function once(fn) {
    let done = false;
    return (...args) => {
        if (!done) {
            done = true;
            return fn(...args);
        }
    };
}

// 5. Memoize
function memoize(fn) {
    let cache = {};
    return (...args) => {
        let key = JSON.stringify(args);
        if (cache[key] === undefined) {
            cache[key] = fn(...args);
        }
        return cache[key];
    };
}
```

---

# Practice Questions

### Easy Question 1
Ek function `greet` banao jo `name` parameter lega aur ek function return karega jo `"Hello, [name]!"` print kare. Closure use karo.

### Easy Question 2
Ek `createMultiplier` function banao jo `factor` lega aur ek function return karega jo kisi bhi number ko us factor se multiply kare.

### Medium Question 1
Ek `createLogger` function banao jo `prefix` lega aur return karega ek function jo koi bhi message log kare with prefix.

Example:
```javascript
let warn = createLogger("WARN");
warn("Low battery"); // "[WARN] Low battery"
```

### Hard Question 1
Ek **Rate Limiter** banao using closures:
- Function `createRateLimiter(limit, interval)` jo limit aur interval (ms) lega
- Return function jo har baar call pe check karega ki uss interval mein kitni baar call hui
- Agar limit cross ho gayi to "Rate limit exceeded" return kare, otherwise function execute kare

(Hint: Timer array or timestamps store karo closure mein)

---

**Next Chapter: Higher-Order Functions** → Functions jo functions return karte hain ya functions accept karte hain.