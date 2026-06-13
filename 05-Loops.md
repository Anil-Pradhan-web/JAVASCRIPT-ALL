# 05 - Loops

## Why This Topic Matters

Loops are the **automation workers** of programming. Jab aapko same kaam baar-baar karna ho, to loop use karte hain. Bina loops ke aapko har item ke liye alag code likhna padega.

Real-world use cases:
- **E-commerce**: Har product ke liye card banao (loop through array)
- **Social Media**: Feed mein har post show karo
- **Data Processing**: 1000 users ko email bhejo
- **Games**: Har frame pe game state update karo (game loop)

## Real World Analogy

Socho tum ek **factory worker** ho jo 1000 boxes ko label karna hai 🏭

- **`for` loop** = "Box 1 se 1000 tak label karo" → exact count pata hai
  - Start: Box 1
  - End: Box 1000
  - Step: Next box

- **`while` loop** = "Jab tak boxes hain, label karte raho" → exact count nahi pata
  - Condition: Box remain hai kya?
  - Jab tak true hai, kaam karo

- **`do-while`** = "Pehle ek box label karo, PHIR check karo ki aur boxes hain ya nahi"
  - Kaam pehle, condition baad mein (at least ek baar to hoga hi)

## Theory (Hinglish)

### For Loop

Jab aapko pata ho ki kitni baar loop chalana hai.

```javascript
for (initialization; condition; increment) {
    // code to repeat
}
```

- **Initialization**: Loop start karte waqt ek baar execute hota hai (usually counter variable)
- **Condition**: Har iteration se pehle check hota hai. True → loop continue, False → loop stop
- **Increment**: Har iteration ke end mein execute hota hai

### While Loop

Jab aapko nahi pata exact count, but condition pata hai.

```javascript
while (condition) {
    // code to repeat
}
```

### Do-While Loop

While jaisa hi, lekin ek baar to execute hoga hi (condition check baad mein hoti hai).

```javascript
do {
    // code to repeat (at least once)
} while (condition);
```

### Break and Continue

- **`break`** = Loop ko poori tarah se rok do (exit loop immediately)
- **`continue`** = Current iteration skip karo, next iteration pe jao

### For...Of Loop (ES6)

Arrays aur iterables ke liye — directly value deta hai.

```javascript
for (let value of iterable) {
    // code
}
```

### For...In Loop

Objects ke liye — keys/properties deta hai.

```javascript
for (let key in object) {
    // code
}
```

## Syntax

```javascript
// For loop
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// While loop
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

// Do-While loop
let j = 0;
do {
    console.log(j);
    j++;
} while (j < 5);

// Break
for (let i = 0; i < 10; i++) {
    if (i === 5) break;  // loop stops at 5
    console.log(i); // 0, 1, 2, 3, 4
}

// Continue
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;  // skip 2
    console.log(i); // 0, 1, 3, 4
}

// For...Of
let fruits = ["Apple", "Banana", "Mango"];
for (let fruit of fruits) {
    console.log(fruit);
}

// For...In
let person = {name: "Anil", age: 25};
for (let key in person) {
    console.log(key, person[key]);
}
```

## Code Examples

### Basic Example: Print 1 to 5

```javascript
// For loop — simplest example
for (let i = 1; i <= 5; i++) {        // 1
    console.log("Count:", i);          // 2
}
// Output:
// Count: 1
// Count: 2
// Count: 3
// Count: 4
// Count: 5
```

**Line-by-line explanation:**
- **Line 1**: `for` loop ka structure:
  - `let i = 1` → Initialization: Ek variable `i` banao jiska value 1 hai. Yeh sirf ek baar execute hota hai.
  - `i <= 5` → Condition: Har baar check karo ki i <= 5 hai ya nahi. True hai to loop andar jao, false hai to loop se bahar.
  - `i++` → Increment: Har iteration ke end mein i ko 1 se badhao.
- **Line 2**: Counter value print karo. Ye line utni baar chalegi jitni baar condition true hogi.

### Intermediate Example: Sum of Array Elements

```javascript
let numbers = [10, 20, 30, 40, 50];    // 1
let sum = 0;                            // 2

// For loop se sum calculate karna
for (let i = 0; i < numbers.length; i++) { // 3
    sum += numbers[i];                     // 4
}
console.log("Sum using for:", sum);        // 150

// While loop — same kaam
let index = 0;                             // 5
sum = 0;                                   // 6
while (index < numbers.length) {           // 7
    sum += numbers[index];                 // 8
    index++;                               // 9
}
console.log("Sum using while:", sum);      // 150

// Break example — 30 tak sum karo, phir stop
sum = 0;                                   // 10
for (let i = 0; i < numbers.length; i++) { // 11
    if (numbers[i] === 30) {               // 12
        break;  // loop yahin ruk jayega   // 13
    }
    sum += numbers[i];                     // 14
}
console.log("Sum until 30:", sum);         // 30 (10 + 20)

// Continue example — even numbers ka sum
let allNumbers = [1, 2, 3, 4, 5, 6];      // 15
let evenSum = 0;                           // 16
for (let i = 0; i < allNumbers.length; i++) { // 17
    if (allNumbers[i] % 2 !== 0) {         // 18 (odd number check)
        continue;  // odd skip karo       // 19
    }
    evenSum += allNumbers[i];              // 20
}
console.log("Sum of evens:", evenSum);     // 12 (2 + 4 + 6)
```

**Line-by-line explanation:**
- **Line 1**: Array of numbers bana liya.
- **Line 2**: Sum variable initialize kiya 0 se.
- **Line 3**: For loop — `i = 0` se start, `i < numbers.length` (5) tak chale ga, har baar `i++`.
- **Line 4**: `sum += numbers[i]` — array ke current element ko sum mein add karo.
- **Line 5-6**: While loop ke liye index aur sum reset kiya.
- **Line 7-9**: While loop — condition check karo, element add karo, index increment karo. Jab loop automatically condition check karta rehta hai.
- **Line 10-14**: Break example — jab array mein 30 milega, loop break ho jayega. Sirf 10 + 20 = 30 sum hoga.
- **Line 15-20**: Continue example — `allNumbers` array mein se sirf even numbers ka sum. Odd numbers skip ho jayenge.

### Real World Example: Product Catalog Display

```javascript
// Product catalog
const products = [                             // 1
    { id: 1, name: "iPhone 15", price: 79999, inStock: true },
    { id: 2, name: "Samsung S24", price: 64999, inStock: false },
    { id: 3, name: "OnePlus 12", price: 55999, inStock: true },
    { id: 4, name: "Pixel 8", price: 59999, inStock: true },
    { id: 5, name: "Vivo X100", price: 49999, inStock: false }
];

console.log("=== PRODUCT CATALOG ===\n");

// For loop — full catalog
for (let i = 0; i < products.length; i++) {   // 2
    let product = products[i];                 // 3
    console.log(`${i + 1}. ${product.name}`);
    console.log(`   Price: ₹${product.price}`);
    console.log(`   Status: ${product.inStock ? "✅ In Stock" : "❌ Out of Stock"}`);
    console.log("");  // blank line
}

// While loop — sirf in-stock products ka total value
console.log("=== INVENTORY VALUE ===\n");
let totalValue = 0;                            // 4
let index = 0;                                 // 5
while (index < products.length) {              // 6
    if (products[index].inStock) {             // 7
        totalValue += products[index].price;   // 8
        console.log(`✅ ${products[index].name}: ₹${products[index].price}`);
    }
    index++;                                   // 9
}
console.log(`\nTotal Inventory Value: ₹${totalValue}`);

// For...Of loop — simple iteration
console.log("\n=== PRODUCT NAMES ===");
for (let product of products) {               // 10
    console.log(product.name);
}

// Nested loop — 2D array example (product reviews)
const reviews = [                              // 11
    [4, 5, 3],     // iPhone reviews
    [5, 4, 4, 3],  // Samsung reviews
    [3, 4, 5]      // OnePlus reviews
];

console.log("\n=== PRODUCT REVIEWS ===");
for (let i = 0; i < reviews.length; i++) {    // 12 — outer loop
    console.log(`Product ${i + 1} reviews:`);
    let sum = 0;
    for (let j = 0; j < reviews[i].length; j++) { // 13 — inner loop
        sum += reviews[i][j];
    }
    let average = sum / reviews[i].length;
    console.log(`   Average rating: ${average.toFixed(1)} / 5`);
}
```

**Line-by-line explanation:**
- **Line 1**: Products ka array of objects. Har product mein id, name, price, aur stock status hai.
- **Line 2**: For loop — `i` 0 se products.length (5) tak. Har product ke liye ek card print karega.
- **Line 3**: `products[i]` current product object hai. Uske `.name`, `.price`, `.inStock` properties use kar rahe hain.
- **Line 4-5**: Inventory calculation ke liye variables.
- **Line 6-9**: While loop — condition `index < products.length` true hai tab tak loop chalta hai. Sirf in-stock products ka price add hota hai.
- **Line 10**: `for...of` loop — directly array ki value deta hai, index nahi. Clean syntax for simple iteration.
- **Line 11**: 2D array (array of arrays) — har product ke reviews store hain.
- **Line 12**: Outer loop — har product ke reviews array pe iterate karta hai.
- **Line 13**: Inner loop (nested loop) — current product ke sab reviews iterate karta hai. Average calculate karta hai.

## Memory Diagram

### For Loop Execution Flow

```
for (let i = 0; i < 3; i++) {
    console.log(i);
}

Step-by-Step Execution:
┌─────────────────────────────────────────────┐
│ Iteration 1:                                │
│   i = 0 (initialization)                   │
│   i < 3? → true                            │
│   console.log(0)                           │
│   i++ → i = 1                              │
├─────────────────────────────────────────────┤
│ Iteration 2:                                │
│   i < 3? → true                            │
│   console.log(1)                           │
│   i++ → i = 2                              │
├─────────────────────────────────────────────┤
│ Iteration 3:                                │
│   i < 3? → true                            │
│   console.log(2)                           │
│   i++ → i = 3                              │
├─────────────────────────────────────────────┤
│ Iteration 4:                                │
│   i < 3? → false (3 < 3 = false)          │
│   Loop ends → exit                         │
└─────────────────────────────────────────────┘
```

### Memory Changes During Loop

```
Initial State:
┌────────┬───────┐
│ i      │ 0     │  ← Created (let i = 0)
│ sum    │ 0     │
└────────┴───────┘

After iteration 0:
┌────────┬───────┐
│ i      │ 1     │  ← i++
│ sum    │ 0+arr[0]│
└────────┴───────┘

After iteration 1:
┌────────┬───────┐
│ i      │ 2     │  ← i++
│ sum    │ arr[0]+arr[1]│
└────────┴───────┘

...continues until condition false
```

## Common Beginner Mistakes

### Mistake 1: Infinite loop (condition kabhi false nahi hoti)

```javascript
// ❌ Galat — infinite loop!
for (let i = 0; i >= 0; i++) {
    console.log("Chalta rahega!");
}

// ❌ Galat — increment bhool gaye
let i = 0;
while (i < 5) {
    console.log(i);
    // i++ bhool gaye → infinite loop!
}

// ✅ Sahi
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

**Kyun?** Loop ka condition kabhi false nahi hota, to loop infinite chalta rahega. Browser ya Node.js crash kar sakta hai.

### Mistake 2: Off-by-one errors (<= vs <)

```javascript
let arr = [10, 20, 30];

// ❌ Galat — i <= arr.length (i 0,1,2,3)
for (let i = 0; i <= arr.length; i++) {
    console.log(arr[i]); // arr[3] = undefined!
}

// ✅ Sahi — i < arr.length (i 0,1,2)
for (let i = 0; i < arr.length; i++) {
    console.log(arr[i]); // 10, 20, 30
}
```

**Kyun?** Array index 0 se start hota hai. Length 3 hai to indices 0, 1, 2 hain. `<=` 3 bhi try karega jo undefined hai.

### Mistake 3: For loop mein variable ko reuse karna

```javascript
// ❌ Galat — global leak with var
for (var i = 0; i < 5; i++) {
    // code
}
console.log(i); // 5! — yeh leak ho gaya global scope mein

// ✅ Sahi — let block-scoped hai
for (let i = 0; i < 5; i++) {
    // code
}
console.log(i); // ReferenceError — i yahan exist nahi karta
```

### Mistake 4: Continue ke baad increment bhoolna (while mein)

```javascript
// ❌ Galat — infinite loop!
let i = 0;
while (i < 5) {
    if (i === 2) {
        continue;  // increment skip ho gaya!
    }
    console.log(i);
    i++;  // 2 pe continue → i++ kabhi execute nahi hua
}

// ✅ Sahi — increment continue se pehle
while (i < 5) {
    if (i === 2) {
        i++;  // pehle increment karo
        continue;
    }
    console.log(i);
    i++;
}
```

### Mistake 5: For...in vs For...of confusion

```javascript
let arr = [10, 20, 30];

// ❌ Confusion
for (let item in arr) {
    console.log(item);  // "0", "1", "2" — indices! values nahi!
}

// ✅ For...of — values
for (let item of arr) {
    console.log(item);  // 10, 20, 30 — values!
}
```

## Behind The Scenes

### Loop Optimization — JS Engine Ka Internal Kaam

Jab aap loop likhte ho, to JS engine (V8) behind the scenes optimization karta hai:

```
1. Loop Detected
        │
        ▼
2. Hot Loop? (loop jo baar-baar chalta hai)
        │
        ├─ Yes → Compiler (TurboFan) optimized machine code bana deta hai
        │          → Loop bahut fast chalta hai
        │
        └─ No  → Interpreter (Ignition) bytecode chlata hai
                   → Normal speed
```

### For Loop — Variable Lifecycle in Memory

```
for (let i = 0; i < 3; i++) {
    // block scope
}

Memory (per iteration):
┌───────────────────┐
│ Block Scope 1:    │  ← Iteration 0
│   i = 0           │
└───────────────────┘
┌───────────────────┐
│ Block Scope 2:    │  ← Iteration 1 (new i with value 1)
│   i = 1           │
└───────────────────┘
┌───────────────────┐
│ Block Scope 3:    │  ← Iteration 2 (new i with value 2)
│   i = 2           │
└───────────────────┘

Let is block-scoped → har iteration ke liye naya variable
Var is function-scoped → ek hi variable, value change hoti hai
```

## Interview Questions

### Theory Questions

1. `for`, `while`, `do-while` loops mein kya difference hai? Kab kaunsa use karna chahiye?
2. `break` aur `continue` mein kya difference hai? Examples do.
3. `for...in` aur `for...of` loops mein kya difference hai?
4. Infinite loop kya hota hai? Kaise avoid karein?
5. For loop ke 3 parts (initialization, condition, increment) mein se kaunsa optional hai?

### Output Prediction Questions

```javascript
// Q1:
for (let i = 0; i < 5; i += 2) {
    console.log(i);
}

// Q2:
let i = 0;
while (i < 3) {
    console.log(i);
    i++;
}

// Q3:
for (let i = 0; i < 10; i++) {
    if (i === 5) break;
    console.log(i);
}

// Q4:
for (let i = 0; i < 5; i++) {
    if (i % 2 === 0) continue;
    console.log(i);
}

// Q5:
let arr = ["a", "b", "c"];
for (let item in arr) {
    console.log(item);
}
for (let item of arr) {
    console.log(item);
}
```

### Scenario Questions

1. Ek array mein 10 numbers hain. Unmein se sabse bada number (maximum) find karo. Loop use karo.

2. Ek todo list mein se sab incomplete tasks count karo. Array ke har item mein `{task: "Buy milk", completed: false}` object hai. Kitne tasks incomplete hain?

## Summary

### Key Points 📝

- **`for` loop**: Jab count pata ho, `for (init; condition; increment)`
- **`while` loop**: Jab condition pata ho, exact count nahi pata
- **`do-while` loop**: At least ek baar execute hoga hi
- **`break`**: Loop se immediately exit
- **`continue`**: Current iteration skip, next pe jao
- **`for...of`**: Arrays, strings, Maps ke liye — values deta hai
- **`for...in`**: Objects ke liye — keys/properties deta hai
- **Nested loops**: Ek loop ke andar doosra loop (2D arrays ke liye)
- **Infinite loops**: Condition kabhi false nahi hoti → crash! Increment/condition dhyan se likho
- **Off-by-one**: `<= length` instead of `< length` — common mistake

### Loop Comparison Cheatsheet

| Loop Type | Use Case | Key Feature |
|-----------|----------|-------------|
| `for` | Known count | Clean syntax with counter |
| `while` | Unknown count, known condition | Simple condition check |
| `do-while` | Must run at least once | Runs before checking |
| `for...of` | Array/iterable values | Direct value access |
| `for...in` | Object properties | Key/enumerable access |

---

# Practice Questions

### Easy Question 1
Ek `for` loop use karke 1 se 10 tak numbers print karo. Lekin har number ko 2 se multiply karke print karo (2, 4, 6, 8, ..., 20).

### Easy Question 2
Ek array `[5, 10, 15, 20, 25]` hai. `while` loop use karke saare elements ka sum calculate karo aur print karo.

### Medium Question 1
Ek program likho jo check kare ki koi number **prime** hai ya nahi. Loop use karo 2 se lekar number/2 tak. Agar koi number divide ho gaya to prime nahi hai. (Hint: `number % i === 0` check karo)

### Hard Question 1
Ek **pattern printing** program likho:

```
*
* *
* * *
* * * *
* * * * *
```

Nested loops use karo (ek loop rows ke liye, ek loop columns ke liye). Rhombus pattern ya pyramid pattern bhi bonus mein try karo.

(Hint: Outer loop rows ke liye, inner loop columns ke liye. Row 1 mein 1 star, row 2 mein 2 stars...)

---

**Next Chapter: Functions** → Code ko reusable blocks mein organize karna seekhenge. Parameters, return values, aur function declarations.