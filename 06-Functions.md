# 06 - Functions

## Why This Topic Matters

Functions are the **reusable action blocks** of JavaScript. Aap ek baar function define karte ho, aur use baar-baar call kar sakte ho. Yeh **DRY (Don't Repeat Yourself)** principle ka foundation hai.

Real-world use cases:
- **E-commerce**: `calculateTotal(price, quantity, tax)` — har order ke liye reuse
- **Social Media**: `formatPost(content, images)` — har post ke liye
- **Validation**: `validateEmail(email)` — login, signup, profile update sab jagah
- **API Calls**: `fetchUserData(userId)` — ek baar likho, har jagah use karo

## Real World Analogy

Socho tum ek **restaurant** mein ho 🍽️

- **Function = Recipe** (jaise "Egg Curry" banane ka tareeka)
  - **Parameters = Ingredients** (ande, pyaaz, masala)
  - **Function Body = Steps** (anda todho, pyaaz kato, pakao)
  - **Return Value = Final Dish** (ready egg curry)

- **Calling Function = Chef ko bolo "Egg Curry banao"**
  - `makeEggCurry(eggs, onions, spices)` → Chef execute karega recipe → Curry ready!

- **Reusability** = Aaj egg curry, kal bhi egg curry — ek hi recipe, alag-alag ingredients ke saath

## Theory (Hinglish)

### Function Kya Hai?

Function ek **code block** hai jo ek specific task perform karta hai. Aap use define karte ho (define), phir use call karte ho (invoke).

### Function Declaration (Named Function)

```javascript
function functionName(parameter1, parameter2) {
    // code to execute
    return result;
}
```

### Function Expression

Function ko variable mein store karna.

```javascript
const functionName = function(parameter1, parameter2) {
    // code
    return result;
};
```

### Arrow Function (ES6) — Modern Way

```javascript
const functionName = (parameter1, parameter2) => {
    // code
    return result;
};

// Shorthand — single parameter, no parentheses needed
const double = x => x * 2;

// Shorthand — single expression, no return keyword needed
const add = (a, b) => a + b;
```

### Parameters vs Arguments

- **Parameters**: Function define karte waqt jo variables likhte ho
- **Arguments**: Function call karte waqt jo actual values pass karte ho

### Default Parameters (ES6)

```javascript
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}
greet(); // Hello, Guest!
greet("Anil"); // Hello, Anil!
```

### Rest Parameters (ES6)

```javascript
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4); // 10
```

### Return Statement

Function kuch return kar sakta hai (result), ya kuch nahi (undefined return hota hai).

```javascript
function add(a, b) {
    return a + b;  // function yahin khatam, value return
    console.log("After return"); // yeh kabhi execute nahi hoga!
}
```

## Syntax

```javascript
// Function Declaration
function square(x) {
    return x * x;
}

// Function Expression
const cube = function(x) {
    return x * x * x;
};

// Arrow Function
const double = (x) => x * 2;

// With multiple parameters
const multiply = (a, b) => a * b;

// With no parameters
const sayHello = () => console.log("Hello!");

// Function calling another function
function greetUser(name) {
    return `Welcome, ${name}!`;
}

function displayMessage(name) {
    console.log(greetUser(name));
}
```

## Code Examples

### Basic Example: Temperature Converter

```javascript
// Function declaration
function celsiusToFahrenheit(celsius) {          // 1
    let fahrenheit = (celsius * 9/5) + 32;       // 2
    return fahrenheit;                            // 3
}

// Calling the function
let tempInC = 30;                                 // 4
let tempInF = celsiusToFahrenheit(tempInC);       // 5
console.log(`${tempInC}°C = ${tempInF}°F`);      // 30°C = 86°F

// Multiple calls
console.log(celsiusToFahrenheit(0));   // 32      // 6
console.log(celsiusToFahrenheit(100)); // 212     // 7
```

**Line-by-line explanation:**
- **Line 1**: `function` keyword se function declare kiya. Function ka naam `celsiusToFahrenheit` hai. `celsius` parameter hai (input).
- **Line 2**: Function body mein calculation ho rahi hai — Celsius ko Fahrenheit mein convert kar rahe hain. Formula: `(C × 9/5) + 32`.
- **Line 3**: `return` keyword se result wapas bhej rahe hain jahan function call hua tha.
- **Line 4-5**: `tempInC` mein value 30 store kiya. Phir function call kiya with `tempInC` as argument. Jo value return hui, woh `tempInF` mein store hui.
- **Line 6-7**: Function ko different arguments ke saath call kar rahe hain — reusability ka example.

### Intermediate Example: E-Commerce Price Calculator

```javascript
// --- Function Definitions ---

function calculateItemTotal(price, quantity, taxRate = 0.18) {  // 1
    let subtotal = price * quantity;                             // 2
    let taxAmount = subtotal * taxRate;                          // 3
    let total = subtotal + taxAmount;                            // 4
    return {                                                     // 5
        subtotal: subtotal,
        tax: taxAmount,
        total: total
    };
}

function formatPrice(amount) {                                   // 6
    return `₹${amount.toFixed(2)}`;                              // 7
}

function applyDiscount(total, couponCode) {                      // 8
    if (couponCode === "SAVE10") {
        return total * 0.9;  // 10% off
    } else if (couponCode === "SAVE20") {
        return total * 0.8;  // 20% off
    }
    return total;  // no discount
}

// --- Function Calls ---
let item1 = calculateItemTotal(499, 2);                          // 9
console.log("Item 1:", formatPrice(item1.total));                // ₹1176.82

let item2 = calculateItemTotal(1299, 1, 0.12);                   // 10
console.log("Item 2:", formatPrice(item2.total));                // ₹1454.88

let cartTotal = item1.total + item2.total;                       // 11
console.log("Cart Total before discount:", formatPrice(cartTotal));

let finalTotal = applyDiscount(cartTotal, "SAVE10");             // 12
console.log("Final Total:", formatPrice(finalTotal));
```

**Line-by-line explanation:**
- **Line 1**: Function with 3 parameters. `taxRate = 0.18` default parameter hai — agar taxRate pass nahi kiya to 0.18 (18%) use hoga.
- **Line 2-4**: Calculations step by step — subtotal, tax, total.
- **Line 5**: Function ek **object** return kar raha hai jisme multiple values hain. Yeh ek function se multiple values return karne ka tarika hai.
- **Line 6-7**: Helper function — price ko formatted string mein badalta hai. `toFixed(2)` se 2 decimal places tak round karta hai.
- **Line 8-12**: Discount function me conditionals hain. Coupon code ke hisaab se discount calculate karta hai.
- **Line 9**: Function call with 2 arguments (default taxRate use hoga).
- **Line 10**: 3 arguments pass kiye, custom taxRate (12%).
- **Line 11**: Do function calls ke results ko combine kiya.
- **Line 12**: Final total par discount apply kiya.

### Real World Example: User Authentication System

```javascript
// --- Validation Functions ---

function validateEmail(email) {                                 // 1
    let hasAtSign = email.includes("@");                         // 2
    let hasDot = email.includes(".");                            // 3
    let isLongEnough = email.length > 5;                        // 4
    return hasAtSign && hasDot && isLongEnough;                  // 5
}

function validatePassword(password) {                            // 6
    if (password.length < 8) {                                  // 7
        return { valid: false, message: "Password must be at least 8 characters" };
    }
    if (!/[A-Z]/.test(password)) {                              // 8
        return { valid: false, message: "Password must have one uppercase letter" };
    }
    if (!/[0-9]/.test(password)) {                              // 9
        return { valid: false, message: "Password must have one number" };
    }
    return { valid: true, message: "Password is strong" };      // 10
}

// Arrow function for creating user
const createUser = (name, email, password) => {                  // 11
    if (!name || !email || !password) {                         // 12
        return { success: false, error: "All fields required" };
    }
    if (!validateEmail(email)) {                                // 13
        return { success: false, error: "Invalid email format" };
    }
    let passwordCheck = validatePassword(password);              // 14
    if (!passwordCheck.valid) {
        return { success: false, error: passwordCheck.message };
    }
    return {                                                     // 15
        success: true,
        user: {
            id: Date.now(),
            name: name,
            email: email,
            createdAt: new Date().toISOString()
        }
    };
};

// --- Using the functions ---
let result1 = createUser("Anil", "anil@example.com", "Pass1234");  // 16
console.log("Result 1:", result1);

let result2 = createUser("", "bad-email", "weak");                  // 17
console.log("Result 2:", result2);

// Function as a callback (function passed to another function)
function processUserData(userData, callback) {                      // 18
    console.log("Processing user data...");
    let processedData = {
        ...userData,
        processedAt: new Date().toISOString()
    };
    callback(processedData);                                        // 19
}

processUserData(result1.user, (data) => {                           // 20
    console.log("Processed user:", data.name);
});
```

**Line-by-line explanation:**
- **Line 1-5**: `validateEmail` function — 3 conditions check karta hai: @ hona chahiye, . hona chahiye, length 5+ honi chahiye. Sab true honge tabhi valid email.
- **Line 6-10**: `validatePassword` function — multiple validations with early returns. Har condition fail hone par specific error message return karta hai. Password mein uppercase, number, aur minimum length check karta hai.
- **Line 11**: Arrow function syntax se `createUser` function. Multiple parameters.
- **Line 12-15**: Guard clauses — pehle validation check karo, agar kuch galat hai to error return karo. Sab sahi hai to success object return karo.
- **Line 16-17**: Function calls with different arguments. First success, second failure with errors.
- **Line 18-20**: **Callback function** — ek function ko doosre function ke parameter ke roop mein pass karna. `processUserData` function ek callback leta hai jo processed data ke saath kuch karega.
- **Line 20**: Arrow function ko callback ke roop mein pass kiya.

## Memory Diagram

### Function Call — Call Stack

```
Call Stack (LIFO — Last In, First Out)
┌──────────────────────────────────────┐
│                                      │
│   function greet() {                 │
│       console.log("Hello!");         │
│   }                                  │
│                                      │
│   greet();  // Call function         │
│                                      │
└──────────────────────────────────────┘

Step-by-step execution:
1. Global Execution Context (main program)
        │
2. greet() call hua → naya Execution Context bana
        │
   ┌────▼──────────────────────────────┐
   │ greet() Execution Context         │
   │ console.log("Hello!") → output    │
   │ Function ends → context remove    │
   └───────────────────────────────────┘
        │
3. Wapas Global Execution Context
        │
4. Program ends
```

### Parameters and Arguments in Memory

```
function add(a, b) {
    return a + b;
}

let result = add(5, 3);

Memory:
┌────────────────────────────┐
│ Global Scope               │
│   result = undefined (init) │
└────────────────────────────┘

When add(5, 3) is called:
┌────────────────────────────┐
│ add() Execution Context    │
│   a = 5 (parameter)       │
│   b = 3 (parameter)       │
│   return 8                │
└────────────────────────────┘

After return:
┌────────────────────────────┐
│ Global Scope               │
│   result = 8               │
└────────────────────────────┘
```

## Common Beginner Mistakes

### Mistake 1: return bhoolna

```javascript
// ❌ Galat — return nahi kiya
function square(x) {
    let result = x * x;
    // return nahi kiya!
}
console.log(square(5)); // undefined

// ✅ Sahi
function square(x) {
    return x * x;
}
console.log(square(5)); // 25
```

**Kyun?** Agar `return` nahi likhte to function by default `undefined` return karta hai.

### Mistake 2: Return ke baad code likhna

```javascript
// ❌ Galat — unreachable code
function checkAge(age) {
    return "Adult";
    console.log("Yeh kabhi execute nahi hoga"); // Unreachable!
}

// ✅ Sahi
function checkAge(age) {
    if (age >= 18) {
        return "Adult";
    }
    return "Minor";
}
```

### Mistake 3: Function vs Function Call confusion

```javascript
function greet() {
    return "Hello!";
}

// ❌ Galat — reference
console.log(greet);  // [Function: greet] — function ka code print hoga!

// ✅ Sahi — call
console.log(greet());  // Hello!
```

**Kyun?** `greet` (bina parentheses) = function ka reference. `greet()` = function ko call karna.

### Mistake 4: Arrow function mein return bhoolna (with {})

```javascript
// ❌ Galat — {} use kiya but return nahi
const double = (x) => { x * 2; };
console.log(double(5)); // undefined

// ✅ Sahi
const double = (x) => x * 2;  // no braces = implicit return
const double2 = (x) => { return x * 2; };  // with braces = explicit return
```

### Mistake 5: Global variable ko function andar modify karna

```javascript
let counter = 0;

// ❌ Galat — side effect
function increment() {
    counter++;  // global variable change ho raha hai
}

// ✅ Sahi — pure function
function incrementCount(count) {
    return count + 1;
}
counter = incrementCount(counter);
```

## Behind The Scenes

### Function Execution — Complete Flow

```
Jab aap function call karte ho:

Step 1: Function Invocation
        greet("Anil");
        
Step 2: Execution Context Creation
        ┌──────────────────────────────────────┐
        │ New Execution Context:               │
        │  - Variable Environment              │
        │  - Scope Chain                       │
        │  - this binding                      │
        │  - Arguments object (for old JS)     │
        └──────────────────────────────────────┘

Step 3: Memory Allocation Phase (Creation Phase)
        ┌──────────────────────────────────────┐
        │ Parameters → memory allocate karo    │
        │   name = "Anil"                     │
        │ Function body → execute nahi karo    │
        │   abhi, bas store karo               │
        └──────────────────────────────────────┘

Step 4: Execution Phase (Code Run)
        ┌──────────────────────────────────────┐
        │ Line by line execute karo            │
        │ console.log("Hello, Anil!")          │
        │ Return value calculate karo          │
        └──────────────────────────────────────┘

Step 5: Return Value
        Result wapas caller ko bhejo

Step 6: Cleanup
        Execution Context destroy karo
        Variable memory free karo
```

### Hoisting in Functions

```javascript
// Function Declaration — HOISTED
sayHello(); // ✅ Works!
function sayHello() {
    console.log("Hello!");
}

// Function Expression — NOT hoisted
sayHi(); // ❌ ReferenceError!
const sayHi = function() {
    console.log("Hi!");
};
```

**Kyun?** Function declarations poori tarah hoisted hoti hain (memory mein store ho jaati hain). Function expressions sirf variable declaration ki tarah behave karti hain.

### Pure Functions vs Impure Functions

```javascript
// Pure Function — same input = same output, no side effects
function add(a, b) {
    return a + b;
}
add(2, 3); // hamesha 5

// Impure Function — side effects ya external state depend
let taxRate = 0.18;
function calculateTax(amount) {
    return amount * taxRate;  // taxRate change ho sakta hai!
}
calculateTax(100); // kya result? depends on taxRate
```

## Interview Questions

### Theory Questions

1. Function Declaration aur Function Expression mein kya difference hai?
2. Arrow function aur regular function mein kya difference hai? (at least 3)
3. Pure function kya hota hai? Example do.
4. Callback function kya hota hai?
5. Default parameters aur rest parameters kya hain?

### Output Prediction Questions

```javascript
// Q1:
function test() {
    return 1;
    return 2;
}
console.log(test());

// Q2:
const add = (a, b) => a + b;
console.log(add(5, 3));

// Q3:
function outer(x) {
    function inner(y) {
        return x + y;
    }
    return inner;
}
let fn = outer(10);
console.log(fn(5));

// Q4:
console.log(typeof function(){});
console.log(typeof (() => {}));

// Q5:
function multiply(a, b = 10) {
    return a * b;
}
console.log(multiply(5));
console.log(multiply(5, 2));
```

### Scenario Questions

1. Ek function likho jo kisi bhi number of arguments ko accept kare aur unka sum return kare. (Hint: Rest parameter use karo)

2. Ek shopping cart mein kuch functions hain: `addItem`, `removeItem`, `calculateTotal`, `applyCoupon`. Inhein implement karo. Har product object hai `{id, name, price, quantity}`.

## Summary

### Key Points 📝

- **Function** = Reusable code block jo specific task perform karta hai
- **Function Declaration**: `function name() {}` — hoisted, can be called before definition
- **Function Expression**: `const name = function() {}` — not hoisted
- **Arrow Function**: `const name = () => {}` — concise, no `this` binding, no `arguments` object
- **Parameters** = Input variables (function definition mein)
- **Arguments** = Actual values (function call mein)
- **Return** = Function se value wapas bhejna. Agar nahi likha to `undefined`
- **Default Parameters** = Agar argument pass nahi kiya to default value use hogi
- **Rest Parameters** = `...args` — multiple arguments ko array mein collect karna
- **Callback** = Function ko doosre function mein argument ke roop mein pass karna
- **Pure Function** = Same input → same output, no side effects
- **Hoisting** = Function declaration pura hoisted hota hai, expression nahi

### Functions Cheatsheet

```javascript
// 4 ways to write functions
function add1(a, b) { return a + b; }                    // Declaration
const add2 = function(a, b) { return a + b; };           // Expression
const add3 = (a, b) => { return a + b; };                // Arrow (block)
const add4 = (a, b) => a + b;                             // Arrow (implicit)

// Calling
add1(5, 3);  // 8
add2(5, 3);  // 8
add3(5, 3);  // 8
add4(5, 3);  // 8
```

---

# Practice Questions

### Easy Question 1
Ek function `isEven` likho jo ek number lega aur `true` return karega agar woh even hai, warna `false`. Arrow function syntax use karo.

### Easy Question 2
Ek function `greetUser` likho jo name lega aur `"Namaste, [name]!"` return karega. Agar name pass nahi kiya to `"Namaste, Guest!"` return karo. Default parameter use karo.

### Medium Question 1
Ek function `calculateGrade` likho jo marks (array of numbers) lega aur ek object return karega:
```javascript
{
    average: 85,
    highest: 95,
    lowest: 72,
    grade: "A"
}
```
(Hint: Loop through array, calculate average = sum/length)

### Hard Question 1
Ek **Bank Account** system banao using functions (no objects/classes yet):
1. `createAccount(name, initialDeposit)` — account object return karega
2. `deposit(account, amount)` — account mein paise jodega
3. `withdraw(account, amount)` — account se paise nikalega (with balance check)
4. `transfer(fromAccount, toAccount, amount)` — ek account se doosre mein paise bhejega
5. `checkBalance(account)` — balance display karega

(Har function pure function ho — new object return karo, existing modify mat karo)

---

**Next Chapter: Arrays** → JavaScript mein arrays — ordered collection of data, array methods, aur operations.