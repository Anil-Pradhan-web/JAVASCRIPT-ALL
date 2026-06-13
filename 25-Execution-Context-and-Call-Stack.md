# 25 - Execution Context and Call Stack

## Why This Topic Matters

Execution Context and Call Stack are the **internal machinery** of JavaScript. Understanding them helps you:
- Debug complex errors with stack traces
- Understand hoisting behavior
- Understand closures and scope
- Predict code execution order
- Answer FAANG-level interview questions

## Real World Analogy

Socho tum ek **office building** mein kaam karte ho 🏢

- **Global Execution Context** = Building ka lobby (entry point, hamesha maujood)
- **Function Call** = Ek meeting room book karna
- **Call Stack** = Lift lobby mein laga **visitor board** — kaun kis floor pe hai, kis order mein
- **Stack Overflow** = Lift mein zyada log bhar gaye — "Overflow!"

Jaise tum meeting khatam karte ho, board se naam hata dete ho (pop from stack). Aur meeting book karte ho, board pe naam add karte ho (push to stack).

## Theory (Hinglish)

### Execution Context Kya Hai?

Execution Context ek **environment** hai jahan JavaScript code execute hota hai. Ismein hota hai:

1. **Variable Environment** — Variables, functions, arguments
2. **Scope Chain** — Current scope + parent scopes
3. **`this` Binding** — Current `this` value

### Types of Execution Context

1. **Global Execution Context (GEC)** — Code start hote hi create hota hai. Ek hi hota hai.
2. **Function Execution Context (FEC)** — Har function call pe naya create hota hai.
3. **Eval Execution Context** — `eval()` function ke andar (avoid karo!)

### Two Phases of Execution

Har Execution Context **do phases** mein banta hai:

#### Phase 1: Creation (Memory Allocation)

Yeh phase do kaam karta hai:
1. **Memory allocate** karta hai variables aur functions ke liye
2. **Scope chain** banata hai

```
Creation Phase:
┌──────────────────────────────────────┐
│ Global Object (window) create        │
│ 'this' = window set                  │
│ Variable memory allocate:            │
│   var a → undefined                  │
│   let b → <uninitialized> (TDZ)     │
│   function c → <full function>       │
│ Outer Environment → null (global)    │
└──────────────────────────────────────┘
```

#### Phase 2: Execution

Code line-by-line execute hota hai.

### Call Stack

Call Stack ek **LIFO (Last In, First Out)** data structure hai jo track karta hai ki currently kaunsa function execute ho raha hai.

```
Call Stack Visualization:
┌─────────────┐
│   third()   │ ← Currently executing
├─────────────┤
│  second()   │ ← Waiting for third() to finish
├─────────────┤
│   first()   │ ← Waiting for second() to finish
├─────────────┤
│   global()  │ ← Base
└─────────────┘
```

## Syntax

```javascript
// Call stack ko visualize karne ke liye console.trace() use karo
function a() {
    console.trace("Inside function a");
}
function b() { a(); }
function c() { b(); }

c();
// Console mein stack trace dikhega:
// a → b → c → (anonymous)
```

## Code Examples

### Basic Example: Call Stack Flow

```javascript
function multiply(a, b) {                                   // 1
    console.log(`multiply(${a}, ${b}) called`);
    let result = a * b;                                      // 2
    console.log(`multiply returning: ${result}`);
    return result;
}

function square(n) {                                         // 3
    console.log(`square(${n}) called`);
    let squared = multiply(n, n);                            // 4
    console.log(`square returning: ${squared}`);
    return squared;
}

function cube(n) {                                           // 5
    console.log(`cube(${n}) called`);
    let cubed = multiply(square(n), n);                      // 6
    console.log(`cube returning: ${cubed}`);
    return cubed;
}

console.log("=== Starting Program ===");                     // 7
let result = cube(3);                                        // 8
console.log(`Final result: ${result}`);
console.log("=== Program Ended ===");

/*
Call Stack Evolution:

Step 1: [global] — Program starts
Step 2: [global, cube(3)] — cube() called
Step 3: [global, cube(3), square(3)] — square() called inside cube
Step 4: [global, cube(3), square(3), multiply(3,3)] — multiply() called inside square
Step 5: [global, cube(3), square(3)] — multiply returns, popped
Step 6: [global, cube(3)] — square returns, popped  
Step 7: [global, cube(3), multiply(9,3)] — multiply() called inside cube
Step 8: [global, cube(3)] — multiply returns, popped
Step 9: [global] — cube returns, popped
Step 10: [global] — Program ends

Console Output:
=== Starting Program ===
cube(3) called
square(3) called
multiply(3, 3) called
multiply returning: 9
square returning: 9
multiply(9, 3) called
multiply returning: 27
cube returning: 27
Final result: 27
=== Program Ended ===
*/
```

**Line-by-line explanation:**
- **Line 1-2**: `multiply` function — do numbers multiply karta hai.
- **Line 3-4**: `square` function — `multiply` ko call karta hai (n * n).
- **Line 5-6**: `cube` function — `square` ko call karta hai, phir `multiply` ko.
- **Line 7-8**: Program start hota hai, `cube(3)` call hota hai.
- **Call stack**: Har function call stack mein push hota hai, return hone pe pop.

### Intermediate Example: Execution Context Creation

```javascript
console.log("=== Phase 1: Global Execution Created ===");    // 1

var globalVar = "I'm global";                                // 2

function outer() {                                            // 3
    console.log("outer() execution context created");
    
    var outerVar = "I'm outer";                              // 4
    
    function inner() {                                        // 5
        console.log("inner() execution context created");
        var innerVar = "I'm inner";                          // 6
        console.log("Scope chain demo:");
        console.log("  innerVar:", innerVar);                 // 7 — local
        console.log("  outerVar:", outerVar);                 // 8 — parent's
        console.log("  globalVar:", globalVar);               // 9 — global
        return innerVar + " + " + outerVar + " + " + globalVar;
    }
    
    let result = inner();                                     // 10
    console.log("inner returned:", result);
    return result;
}

console.log("=== Phase 2: Calling outer() ===");             // 11
let final = outer();                                          // 12
console.log("Final result:", final);

/*
Execution Context Creation — Behind the Scenes:

1. Global Execution Context:
   Creation Phase:
     globalVar: undefined (var hoisting)
     outer: <function reference> (function hoisting)
   Execution Phase:
     globalVar = "I'm global"
     outer() called → new context

2. outer() Execution Context:
   Creation Phase:
     outerVar: undefined
     inner: <function reference>
     arguments: []
   Execution Phase:
     outerVar = "I'm outer"
     inner() called → new context

3. inner() Execution Context:
   Creation Phase:
     innerVar: undefined
     arguments: []
   Execution Phase:
     innerVar = "I'm inner"
     console.log() calls...
     return value computed
     → inner context destroyed

4. Back to outer():
   outer continues...
   → outer context destroyed

5. Back to global:
   final = result
   → Program ends
*/
```

**Line-by-line explanation:**
- **Line 1-3**: Global execution context create hota hai. Variables/functions memory allocate hote hain.
- **Line 4-6**: `outer()` call hone pe uska execution context create hota hai.
- **Line 7-9**: Scope chain — `inner` apna variable, phir `outer` ka, phir global ka access kar sakta hai.
- **Line 10**: `inner()` call hone pe uska execution context create hota hai.
- **Line 11-12**: Program flow — nesting ke hisaab se contexts create/destroy hote hain.

### Real World Example: Debugging with Stack Trace

```javascript
// ====== Error Handling with Stack Trace ======

class DatabaseError extends Error {                            // 1
    constructor(message, query, params) {
        super(message);
        this.name = "DatabaseError";
        this.query = query;
        this.params = params;
        this.timestamp = new Date().toISOString();
    }
}

function executeQuery(sql, params) {                            // 2
    console.log(`🔍 Executing: ${sql}`);
    
    // Simulate database error
    throw new DatabaseError(
        "Connection timeout after 5000ms",
        sql,
        params
    );
}

function findUser(userId) {                                     // 3
    console.log(`👤 Finding user: ${userId}`);
    
    try {
        let sql = "SELECT * FROM users WHERE id = ?";
        return executeQuery(sql, [userId]);
    } catch (error) {
        console.error("❌ Query failed:", error.message);
        console.error("📋 Full error:", error);
        console.trace("Stack trace:");                            // 4
        throw error;  // Re-throw
    }
}

async function getUserProfile(userId) {                          // 5
    console.log(`📱 Getting profile for user: ${userId}`);
    
    try {
        let user = findUser(userId);                             // 6
        // More operations...
        return user;
    } catch (error) {
        console.error("💥 Profile fetch failed completely");
        return null;
    }
}

// ====== Simulation ======
console.log("=== STACK TRACE DEMO ===\n");

getUserProfile(42).then(result => {
    console.log("\nFinal result:", result);
});

/*
Console Output (simplified):
=== STACK TRACE DEMO ===
📱 Getting profile for user: 42
👤 Finding user: 42
🔍 Executing: SELECT * FROM users WHERE id = ?
❌ Query failed: Connection timeout after 5000ms
📋 Full error: DatabaseError: Connection timeout after 5000ms
    at executeQuery (script.js:15)
    at findUser (script.js:25)
    at getUserProfile (script.js:41)
    at async script.js:55
Stack trace:
    at findUser (script.js:28)
💥 Profile fetch failed completely
Final result: null
*/

// ====== Recursion and Stack Overflow ======

function factorial(n) {                                         // 7
    console.log(`🔢 factorial(${n}) called — stack depth ${getStackDepth()}`);
    
    // Base case
    if (n <= 1) return 1;
    
    // Recursive case
    return n * factorial(n - 1);
}

function getStackDepth() {                                      // 8
    try {
        return new Error().stack.split("\n").length - 1;
    } catch {
        return 0;
    }
}

function stackOverflow() {                                      // 9
    stackOverflow();  // No base case — infinite recursion!
}

console.log("\n=== FACTORIAL DEMO ===");
console.log("Factorial 5:", factorial(5));  // 120

console.log("\n=== STACK OVERFLOW DEMO ===");
try {
    stackOverflow();                                            // 10
} catch (error) {
    console.error("💀 Stack Overflow:", error.message);
    // "Maximum call stack size exceeded"
}
```

**Line-by-line explanation:**
- **Line 1-2**: Custom error class — stack trace ke saath additional info store karta hai.
- **Line 3-4**: Error handling with `console.trace()` — full stack chain display karta hai.
- **Line 5-6**: Async function chain — har level error ko handle ya re-throw kar sakta hai.
- **Line 7-8**: Recursive factorial — stack depth visualize karta hai.
- **Line 9-10**: Stack overflow — infinite recursion se call stack full ho jata hai.

## Memory Diagram

### Call Stack Evolution

```
Call Stack during cube(3):

Step 1: Start              Step 2: cube(3)         Step 3: square(3)
┌─────────────┐           ┌─────────────┐         ┌─────────────┐
│             │           │             │         │ multiply(3,3)│ ← exec
│             │           │  cube(3)    │         │─────────────│
│             │           │─────────────│         │  square(3)  │
│   global    │           │   global    │         │─────────────│
│             │           │             │         │  cube(3)    │
│             │           │             │         │─────────────│
└─────────────┘           └─────────────┘         │   global    │
                                                   └─────────────┘

Step 4: Return chain      Step 5: Cube complete   Step 6: Done
┌─────────────┐           ┌─────────────┐         ┌─────────────┐
│  cube(3)    │ ← exec    │             │         │             │
│─────────────│           │             │         │             │
│   global    │           │   global    │         │   global    │
└─────────────┘           └─────────────┘         └─────────────┘
```

### Execution Context — Memory Layout

```
Global Execution Context:
┌─────────────────────────────────────────────┐
│ Variable Environment:                       │
│   globalVar: "I'm global"                  │
│   outer: <function reference>               │
│   final: undefined (created later)          │
├─────────────────────────────────────────────┤
│ Scope Chain:                                │
│   [Global Scope]                            │
├─────────────────────────────────────────────┤
│ this: window                                │
└─────────────────────────────────────────────┘

outer() Execution Context:
┌─────────────────────────────────────────────┐
│ Variable Environment:                       │
│   outerVar: "I'm outer"                    │
│   inner: <function reference>               │
│   result: undefined                         │
├─────────────────────────────────────────────┤
│ Scope Chain:                                │
│   [outer Scope] → [Global Scope]            │
├─────────────────────────────────────────────┤
│ this: window (default binding)              │
└─────────────────────────────────────────────┘

inner() Execution Context:
┌─────────────────────────────────────────────┐
│ Variable Environment:                       │
│   innerVar: "I'm inner"                    │
├─────────────────────────────────────────────┤
│ Scope Chain:                                │
│   [inner Scope] → [outer Scope] → [Global]  │
├─────────────────────────────────────────────┤
│ this: window                                │
└─────────────────────────────────────────────┘
```

## Common Beginner Mistakes

### Mistake 1: Confusing creation and execution phases

```javascript
// Yeh code visualize karo:
console.log(a);  // undefined — var hoisted
var a = 5;

console.log(b);  // ❌ ReferenceError — TDZ!
let b = 10;

hello();  // ✅ "Hello!" — function declaration fully hoisted
function hello() { console.log("Hello!"); }

// Creation phase ke baad memory aisi dikhti hai:
// a: undefined
// b: <uninitialized>
// hello: <function>
// Phir execution phase mein values assign hoti hain
```

### Mistake 2: Not understanding stack unwinding

```javascript
function level3() { throw new Error("Boom!"); }
function level2() { level3(); }
function level1() { level2(); }

try {
    level1();
} catch (e) {
    console.log(e.stack);
    // Stack trace:
    // at level3 (file.js:1)
    // at level2 (file.js:2)
    // at level1 (file.js:3)
    // at (file.js:6)
}
```

## Behind The Scenes

### V8 Engine — Execution Context Internal

```
V8 Engine par Execution Context kaise create hota hai:

1. Script Load hota hai
        │
2. Parser code ko parse karta hai
        │
3. Global Execution Context banta hai:
   ├── Global Object (this = window)
   ├── Outer Environment = null
   └── Memory allocate ho rahi hai
        │
4. Code execute hota hai (line by line)
        │
5. Function call hota hai:
   ├── Naya Function Execution Context
   ├── Call Stack mein push
   ├── Creation Phase (local memory)
   ├── Execution Phase (code run)
   └── Return → Pop from Call Stack
        │
6. Program khatam → Global Context destroy
```

### Call Stack Size

```
Browser mein call stack ki size limited hoti hai:
~10,000 to 50,000 frames (browser dependent)

Agar zyada ho → "Maximum call stack size exceeded"

Kaise calculate karein:
function measureStack(i = 0) {
    try {
        measureStack(i + 1);
    } catch (e) {
        console.log("Max depth:", i);
    }
}
measureStack(); // Chrome mein ~10,000-15,000
```

## Interview Questions

### Theory Questions
1. Execution Context kya hota hai? Iske do phases kya hain?
2. Call Stack kya hai? LIFO ka kya matlab hai?
3. Stack Overflow kab hota hai? Real-world example do.
4. Global Execution Context aur Function Execution Context mein kya difference hai?
5. Console.trace() kya karta hai?

### Output Prediction Questions

```javascript
// Q1: Output kya hoga?
function foo() { console.log("foo"); bar(); }
function bar() { console.log("bar"); }
foo();

// Q2:
function a() { b(); }
function b() { c(); }
function c() { console.log("C"); }
a();

// Q3:
console.log("Start");
setTimeout(() => console.log("Timeout"), 0);
console.log("End");

// Q4:
try {
    function recursive() { recursive(); }
    recursive();
} catch (e) {
    console.log(e.message);
}
```

## Summary

### Key Points 📝

- **Execution Context** — Environment jahan code execute hota hai
- **Two Phases**: Creation (memory) → Execution (code run)
- **Hoisting**: `var` → undefined, `function` → full, `let/const` → TDZ
- **Call Stack** — LIFO structure tracking execution
- **Stack Overflow** — Infinite recursion / too deep nesting
- **Stack Trace** — Error aane par function chain ka record
- **Scope Chain** — Current scope → parent → ... → global

---

# Practice Questions

### Easy: Write a function that calls itself recursively 5 times. Trace the call stack manually.

### Medium: Write a program that catches an error and prints the full stack trace.

### Hard: Implement a function that measures the maximum call stack depth in your browser.

---

**Next Chapter: Event Loop** → Microtasks, macrotasks, and the event loop explained.