# 11 - Scope and Hoisting

## Why This Topic Matters

Scope determines **where variables are accessible** in your code. Hoisting is how JavaScript **rearranges declarations** internally. Without understanding these, you'll face confusing bugs and unexpected undefined errors.

Real-world use cases:
- Debugging "undefined" errors
- Understanding why `let` behaves differently from `var`
- Writing clean, predictable code in large applications
- Interview questions — this is a **favorite topic** for FAANG interviews

## Real World Analogy

Socho tum ek **apartment building** mein rehte ho 🏢

- **Global Scope** = Society ka park — sabko access hai
- **Function Scope** = Tumhara flat — sirf tum aur family members
- **Block Scope** = Tumhara bedroom — sirf tum
- **Lexical Scope** = Floor ke rules — upar wale floor ko niche ka pata hai (children ko parent ka pata hai)
- **Hoisting** = Jaise construction mein pehle building ka **skeleton** banata hai (declarations), phir andar furniture daalta hai (assignments)

## Theory (Hinglish)

### Scope Kya Hai?

Scope ek **area** ya **boundary** hai jahan variables accessible hote hain. JavaScript mein 3 types ke scopes hain:

### 1. Global Scope

Variables jo kisi function ya block ke bahar declare hote hain. Code mein kahin bhi accessible.

```javascript
let globalVar = "Main har jagah accessible hoon";

function test() {
    console.log(globalVar); // ✅ Accessible
}

if (true) {
    console.log(globalVar); // ✅ Accessible
}
```

### 2. Function Scope

`var` se declare kiya gaya variable function ke andar tak limited hota hai.

```javascript
function myFunction() {
    var functionScoped = "Sirf function mein";
    console.log(functionScoped); // ✅
}
console.log(functionScoped); // ❌ ReferenceError
```

### 3. Block Scope

`let` aur `const` curly braces `{}` ke andar limited hote hain.

```javascript
if (true) {
    let blockScoped = "Sirf block mein";
    const alsoBlockScoped = "Mai bhi";
    var notBlockScoped = "Mai bahar bhi hoon";
}
console.log(notBlockScoped);  // ✅ "Mai bahar bhi hoon"
console.log(blockScoped);     // ❌ ReferenceError
```

### Lexical Scope

Inner function apne **parent function** ke variables ko access kar sakta hai. Yeh **compile-time** decide hota hai — jahan function likha hai wahan ka scope.

```javascript
function outer() {
    let outerVar = "Outer";
    
    function inner() {
        console.log(outerVar); // ✅ Lexical scope: inner ko outer ka access
    }
    
    inner();
}
outer();
```

### Scope Chain

Jab aap koi variable access karte ho, to JS **scope chain** follow karta hai:
1. Apne local scope mein dekho
2. Nahi mila to parent scope mein dekho
3. Nahi mila to grandparent mein...
4. Last tak (global scope) — nahi mila to ReferenceError

### Hoisting Kya Hai?

Hoisting ka matlab hai ki **declarations (var, function) ko automatically top par move kar diya jaata hai** during compilation phase.

```javascript
console.log(x);  // undefined (error nahi!)
var x = 5;
```

Actual execution mein code aisa behave karta hai:
```javascript
var x;           // Declaration hoisted (top pe)
console.log(x);  // undefined
x = 5;           // Assignment yahan rehti hai
```

## Syntax

```javascript
// ====== SCOPE ======

// Global scope
let global = "I'm global";

// Function scope
function example() {
    var funcVar = "Function scoped";
    let blockLet = "Block scoped to function";
}

// Block scope
if (true) {
    let blockVar = "Block scoped";
    const blockConst = "Also block scoped";
    var notBlocked = "Not block scoped";
}

// ====== HOISTING ======

// var hoisting
console.log(a); // undefined (not error)
var a = 5;

// let/const hoisting (TDZ)
console.log(b); // ❌ ReferenceError: Cannot access before initialization
let b = 10;

// Function hoisting
sayHello(); // ✅ "Hello!" — function declarations are hoisted
function sayHello() {
    console.log("Hello!");
}

// Function expression NOT hoisted
sayHi(); // ❌ TypeError
var sayHi = function() {
    console.log("Hi!");
};
```

## Code Examples

### Basic Example: Scope Types

```javascript
let globalVar = "🌍 Global";                        // 1

function demo() {
    let functionVar = "🏠 Function";                // 2
    
    if (true) {
        var varBlock = "📦 var (function scoped)";  // 3
        let letBlock = "📦 let (block scoped)";     // 4
        const constBlock = "📦 const (block scoped)"; // 5
        console.log(globalVar);  // ✅ "🌍 Global"
        console.log(functionVar); // ✅ "🏠 Function"
        console.log(letBlock);   // ✅ "📦 let (block scoped)"
    }
    
    console.log(varBlock);   // ✅ "📦 var (function scoped)"
    console.log(letBlock);   // ❌ ReferenceError
    console.log(globalVar);  // ✅ "🌍 Global"
    console.log(functionVar); // ✅ "🏠 Function"
}

demo();
console.log(globalVar);  // ✅ "🌍 Global"
console.log(functionVar); // ❌ ReferenceError
```

**Line-by-line explanation:**
- **Line 1**: Global variable — kahi bhi accessible.
- **Line 2**: Function-scoped variable — sirf `demo` function ke andar.
- **Line 3**: `var` — block scope nahi hota, function scope hota hai. Isliye block ke bahar bhi accessible.
- **Line 4-5**: `let` aur `const` — block scoped. Sirf `if` block ke andar accessible.
- **Line 6-7**: Scope chain — inner block ko parent scope (function) aur global scope ka access hai.
- **Line 8**: `letBlock` sirf block mein tha, yahan ReferenceError aayega.

### Intermediate Example: Hoisting

```javascript
// What actually happens with hoisting:
console.log(myVar);           // undefined (hoisted)    // 1
// console.log(myLet);       // ❌ TDZ error           // 2

var myVar = "I am var";                                 // 3
let myLet = "I am let";                                 // 4

sayHello();                   // ✅ "Hello!"           // 5

function sayHello() {                                   // 6
    console.log("Hello!");
}

// But NOT with expressions:
// sayHi();                   // ❌ TypeError           // 7
var sayHi = function() {                                // 8
    console.log("Hi!");
};

// Behind the scenes, the code becomes:
// Phase 1 (Creation): 
//   var myVar = undefined;
//   function sayHello = <function>
//   var sayHi = undefined;
// 
// Phase 2 (Execution):
//   console.log(myVar); // undefined
//   myVar = "I am var";
//   sayHello(); // "Hello!"
//   sayHi = function() { ... }
```

**Line-by-line explanation:**
- **Line 1**: `myVar` undefined print hoga — var declaration hoisted hua, assignment nahi hui.
- **Line 2**: `myLet` ❌ error — let bhi hoisted hota hai lekin TDZ (Temporal Dead Zone) mein hota hai.
- **Line 3-4**: Actual declarations (hoisting phase mein top pe move hue).
- **Line 5-6**: Function declaration ko call kar rahe hain **before** definition. Work karega kyunki function declaration fully hoisted hai.
- **Line 7-8**: Function expression — hoisted nahi hota. `sayHi` undefined hai, usko call kiya to TypeError.

### Real World Example: Module Pattern using Scope

```javascript
// Using scope to create private variables (Module Pattern)
function createBankAccount(initialBalance) {             // 1
    // Private variable — bahar se directly access nahi kar sakte
    let balance = initialBalance;                        // 2
    
    // Private function
    function validateAmount(amount) {                    // 3
        return amount > 0 && typeof amount === "number";
    }
    
    // Public methods (closure — scope preserved)
    return {                                             // 4
        deposit(amount) {                                // 5
            if (!validateAmount(amount)) {
                console.log("❌ Invalid amount");
                return;
            }
            balance += amount;
            console.log(`✅ Deposited ₹${amount}. Balance: ₹${balance}`);
        },
        
        withdraw(amount) {                               // 6
            if (!validateAmount(amount)) {
                console.log("❌ Invalid amount");
                return;
            }
            if (amount > balance) {
                console.log("❌ Insufficient funds");
                return;
            }
            balance -= amount;
            console.log(`✅ Withdrew ₹${amount}. Balance: ₹${balance}`);
        },
        
        getBalance() {                                   // 7
            console.log(`💰 Balance: ₹${balance}`);
        }
    };
}

// Create accounts
let myAccount = createBankAccount(5000);                 // 8
let friendAccount = createBankAccount(10000);            // 9

// Using public methods only
myAccount.deposit(2000);        // ✅ Deposited ₹2000. Balance: ₹7000
myAccount.withdraw(1000);       // ✅ Withdrew ₹1000. Balance: ₹6000
myAccount.getBalance();         // 💰 Balance: ₹6000

// Private variables are not accessible!
console.log(myAccount.balance); // ❌ undefined
console.log(myAccount.validateAmount); // ❌ undefined

// Each account has its OWN balance (separate scope)
friendAccount.getBalance();     // 💰 Balance: ₹10000

// Lexical scope in action — hoisting example
console.log("--- Hoisting Demo ---");

var x = 10;                                            // 10

function testHoisting() {
    console.log(x);  // ❌ undefined (not 10!)         // 11
    var x = 20;                                        // 12
    console.log(x);  // 20                             // 13
}

testHoisting();
```

**Line-by-line explanation:**
- **Line 1-4**: `createBankAccount` ek factory function hai. Iska scope `balance` variable ko private rakhta hai.
- **Line 2**: `balance` — function scope mein hai. Bahar se koi access nahi kar sakta.
- **Line 3**: `validateAmount` — private helper function. Sirf deposit/withdraw methods hi call kar sakte hain.
- **Line 4-7**: Returned object ke methods — yeh **closures** hain jo `balance` variable ko "remember" karte hain.
- **Line 8-9**: Har account ka apna alag scope hai. Balance independent hain.
- **Line 10-13**: Hoisting demo — function ke andar `var x` hoisted hota hai, global `x` ko overshadow kar deta hai.

## Memory Diagram

### Scope Chain

```
Global Scope:
┌──────────────────────────────────────┐
│ globalVar = "🌍 Global"              │
│ demo = <function>                   │
│ myVar = "I am var"                  │
└──────────────────────────────────────┘
         ▲
         │ (scope chain)
         │
demo() Scope (Function):
┌──────────────────────────────────────┐
│ functionVar = "🏠 Function"          │
│ varBlock = "📦 var"                 │
│ (arguments)                          │
└──────────────────────────────────────┘
         ▲
         │ (scope chain)
         │
if Block Scope:
┌──────────────────────────────────────┐
│ letBlock = "📦 let"                 │
│ constBlock = "📦 const"             │
└──────────────────────────────────────┘

Variable lookup: inner → outer → global
letBlock → (nahi mila) → functionVar → (nahi mila) → globalVar
```

### Hoisting — Two Phases

```
Original Code:
console.log(x);
var x = 5;
sayHello();
function sayHello() { console.log("Hi"); }

After Hoisting (JavaScript Engine View):
Phase 1 — Creation / Memory Allocation:
┌──────────────────────────────────────┐
│ var x = undefined                    │
│ function sayHello = <function>       │
│ (memory allocated for all)           │
└──────────────────────────────────────┘

Phase 2 — Execution:
┌──────────────────────────────────────┐
│ console.log(x);  // undefined        │
│ x = 5;                              │
│ sayHello();   // "Hi"               │
└──────────────────────────────────────┘
```

### Temporal Dead Zone (TDZ)

```
let x = "global";

function example() {
    console.log(x);     // ❌ ReferenceError (TDZ)
    let x = "local";
}

JS engine sees:
function example() {
    // TDZ starts for 'x' from here
    // x is hoisted but UNINITIALIZED
    // Any access to x throws ReferenceError
    
    console.log(x);  // TDZ error!
    
    let x = "local"; // TDZ ends here
    // x is initialized
}
```

## Common Beginner Mistakes

### Mistake 1: var in loops — function scope

```javascript
// ❌ Galat — var function scoped hai
for (var i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 5, 5, 5, 5, 5
}

// ✅ Sahi — let block scoped hai
for (let i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), 100); // 0, 1, 2, 3, 4
}
```

**Kyun?** var ek hi variable hai jo loop ke baad 5 ho jata hai. Let har iteration ke liye naya variable banata hai.

### Mistake 2: Hoisting confusion with function expressions

```javascript
// ❌ Galat — function expression NOT hoisted
console.log(square(5)); // TypeError: square is not a function
var square = function(x) { return x * x; };

// ✅ Sahi — function declaration IS hoisted
console.log(square(5)); // 25
function square(x) { return x * x; }
```

### Mistake 3: Block scope with var

```javascript
// ❌ Galat — var block scoped nahi hai
if (true) {
    var secret = "Hidden";
}
console.log(secret); // "Hidden" — leak ho gaya!

// ✅ Sahi — let/const block scoped hai
if (true) {
    let secret = "Hidden";
}
console.log(secret); // ReferenceError
```

### Mistake 4: Hoisting with let (TDZ)

```javascript
// ❌ Galat — let hoisted but in TDZ
console.log(name); // ReferenceError
let name = "Anil";

// ✅ Sahi — declare pehle karo
let name = "Anil";
console.log(name); // "Anil"
```

## Behind The Scenes

### Execution Context — Creation and Execution Phases

```
Jab code run hota hai, JS engine 2 phases follow karta hai:

Phase 1: Creation Phase (Memory Allocation)
┌──────────────────────────────────────────────┐
│ 1. Global Object (window/global) create      │
│ 2. 'this' keyword bind                       │
│ 3. Variable & Function memory allocate       │
│    - var → undefined initialize              │
│    - let/const → uninitialized (TDZ)         │
│    - Function → full definition store        │
└──────────────────────────────────────────────┘

Phase 2: Execution Phase
┌──────────────────────────────────────────────┐
│ 1. Code line-by-line execute                  │
│ 2. Assignments happen                        │
│ 3. Functions called                          │
│ 4. New execution contexts created            │
└──────────────────────────────────────────────┘
```

### Lexical Environment (Internal Implementation)

```
Each scope has a "Lexical Environment" object:
{
    environmentRecord: {
        // Variables and functions in this scope
        x: undefined,  // var
        y: <uninitialized>,  // let — TDZ
    },
    outer: <reference to parent Lexical Environment>
}

Scope chain is literally a linked list of these
Lexical Environment objects!

Example:
function outer() {
    let a = 1;  // outer's environment: a=1
    function inner() {
        let b = 2;  // inner's environment: b=2
        // inner.outer = outer's environment
        console.log(a); // goes up the chain
    }
}
```

## Interview Questions

### Theory Questions

1. Scope kya hota hai? JavaScript mein kitne types ke scopes hain?
2. Hoisting kya hota hai? `var`, `let`, `const`, aur `function` declaration ka hoisting behavior kya hai?
3. Temporal Dead Zone (TDZ) kya hota hai?
4. Lexical scope aur scope chain mein kya difference hai?
5. Module pattern kya hota hai? Ismein scope kaise use hota hai?

### Output Prediction Questions

```javascript
// Q1:
var x = 10;
function foo() {
    console.log(x);
}
foo();

// Q2:
var x = 10;
function bar() {
    console.log(x);
    var x = 20;
}
bar();

// Q3:
let x = 10;
if (true) {
    let x = 20;
    console.log(x);
}
console.log(x);

// Q4:
var funcs = [];
for (var i = 0; i < 3; i++) {
    funcs.push(() => console.log(i));
}
funcs.forEach(fn => fn());

// Q5:
console.log(a);
var a = 5;
console.log(b);
let b = 10;
```

### Scenario Questions

1. Ek counter function banao jo har baar call karne pe count increment kare. Count global nahi hona chahiye (closure/scope use karo).

2. Is code mein kya problem hai aur kaise fix karoge?
```javascript
for (var i = 0; i < 5; i++) {
    setTimeout(() => console.log(i), i * 1000);
}
```

## Summary

### Key Points 📝

- **Global Scope**: Variables declared outside any function/block
- **Function Scope**: `var` — function ke andar limited
- **Block Scope**: `let`/`const` — `{}` ke andar limited
- **Lexical Scope**: Child function parent ke variables access kar sakta hai
- **Scope Chain**: Variable lookup — apne scope → parent → grandparent → global
- **Hoisting**: Declarations ko top par move kar diya jaata hai
  - `var` → hoisted with `undefined`
  - `let`/`const` → hoisted but uninitialized (TDZ)
  - `function` declaration → fully hoisted
  - Function expressions → NOT hoisted
- **TDZ**: Temporal Dead Zone — `let`/`const` access karne se pehle ka zone
- **Module Pattern**: Functions ke scope se private variables banate hain

### Scope Rules Mnemonic

```
var → function scope (apne function mein)
let/const → block scope ({ } mein)
global → kahin bhi
lexical → jahan likha hai wahan ka scope
```

---

# Practice Questions

### Easy Question 1
Is code ka output kya hoga?
```javascript
let name = "Global";
function show() {
    console.log(name);
}
show();
```

### Easy Question 2
Is code ka output kya hoga? Aur kyun?
```javascript
console.log(a);
var a = 10;
console.log(b);
let b = 20;
```

### Medium Question 1
Ek function `outer` aur `inner` banao. Inner function outer ke variable ko access kare. Phir outer mein variable change karo aur inner ko dobara call karo. Observe karo ki inner updated value dekhta hai ya purani.

### Hard Question 1
Ek **Event Emitter** (custom events system) banao using scope:
```javascript
const emitter = createEventEmitter();

emitter.on("click", (data) => console.log("Click:", data));
emitter.on("hover", (data) => console.log("Hover:", data));

emitter.emit("click", {x: 10, y: 20}); // "Click: {x: 10, y: 20}"
emitter.emit("hover", {element: "button"}); // "Hover: {element: 'button'}"
```

Requirements:
- Events store karo private scope mein (bahar accessible nahi)
- `on(event, callback)` — event register karo
- `emit(event, data)` — event trigger karo, saare callbacks call karo
- `off(event, callback)` — callback remove karo
- Multiple callbacks per event allowed

---

**Next Chapter: Closures** → Functions jo apne scope ko "remember" karte hain — JavaScript ka superpower!