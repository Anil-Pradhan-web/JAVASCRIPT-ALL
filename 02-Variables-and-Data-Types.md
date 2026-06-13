# 02 - Variables and Data Types

## Why This Topic Matters

Variables and data types are the **building blocks** of any program. Without them, aap kuch bhi store nahi kar sakte — na user ka naam, na total price, na login status.

Real-world use cases:
- **E-commerce**: Product price, quantity, total amount store karna
- **Social Media**: User profile data, posts, likes count
- **Banking App**: Account balance, transaction history
- **Games**: Player score, health points, level

Har company ka interview **data types aur variables** ke basic questions puchti hai — especially `var`, `let`, `const` ka difference.

## Real World Analogy

Socho tumhare paas **alag-alag containers** hain kitchen mein:

- **`let`** = Ek dabba jisme aap baad mein kuch aur daal sakte ho 🔄
  - Pehle andar "namak" hai, baad mein "chini" daal sakte ho
  
- **`const`** = Ek dabba jiska lid permanently sealed hai 🔒
  - Andar kuch bhi daalo, lekin badal nahi sakte

- **`var`** = Purane zamane ka dabba (ab use mat karo) 🗑️
  - Kaam karta hai lekin problems aati hain

Container ke types (Data Types):
- **String** = Koi bhi text — "Anil", "Hello World"
- **Number** = Koi bhi number — 25, 3.14, -10
- **Boolean** = Sirf do values — true / false
- **Array** = Ek dabba jisme multiple cheezein hain — `[1, 2, 3]`
- **Object** = Ek file jisme multiple details hain — `{name: "Anil", age: 25}`

## Theory (Hinglish)

### Variable Kya Hai?

Variable ek **named container** hai jo memory mein ek value store karta hai. Aap is value ko read kar sakte ho, change kar sakte ho, aur program mein use kar sakte ho.

### var, let, const — Tino Mein Kya Difference Hai?

| Feature | `var` | `let` | `const` |
|---------|-------|-------|---------|
| **Scope** | Function scope | Block scope `{}` | Block scope `{}` |
| **Re-assign** | ✅ Possible | ✅ Possible | ❌ Not possible |
| **Re-declare** | ✅ Possible | ❌ Not possible | ❌ Not possible |
| **Hoisting** | Hoisted (undefined) | Hoisted (Temporal Dead Zone) | Hoisted (Temporal Dead Zone) |
| **Modern Use** | ❌ Avoid | ✅ Use by default | ✅ Use for constants |

### Data Types in JavaScript

JavaScript mein data types do categories mein aate hain:

**Primitive (Simple) Types:**
1. **String** — Text data ("Hello", 'Namaste', `Hi`)
2. **Number** — Integers aur floats (25, 3.14, -10)
3. **Boolean** — true ya false
4. **Undefined** — Variable declared but value assign nahi hui
5. **Null** — Intentionally empty value
6. **Symbol** — Unique identifier (ES6)
7. **BigInt** — Bahut bade numbers ke liye (ES2020)

**Reference (Complex) Types:**
1. **Object** — Key-value pairs
2. **Array** — Ordered list
3. **Function** — Code ka block

### Primitive vs Reference — Crucial Difference

```javascript
// Primitive — Copy hota hai VALUE ka
let a = 10;
let b = a;  // b mein a ki value copy hui
a = 20;
console.log(b); // 10 — kyunki value copy thi

// Reference — Copy hota hai REFERENCE ka
let obj1 = {name: "Anil"};
let obj2 = obj1;  // obj2 ko mila obj1 ka reference (address)
obj1.name = "Rahul";
console.log(obj2.name); // "Rahul" — kyunki same memory location point karte hain
```

### typeof Operator

`typeof` operator batata hai ki kisi value ka type kya hai.

## Syntax

```javascript
// Variable declaration
let name;                 // Declaration
name = "Anil";            // Assignment
let age = 25;             // Declaration + Assignment

const PI = 3.14;          // Constant (must assign value immediately)

var oldVar = "Avoid me";  // Old way - avoid

// typeof usage
console.log(typeof "Hello");     // "string"
console.log(typeof 42);          // "number"
```

## Code Examples

### Basic Example

```javascript
// Different data types with typeof
let name = "Anil";                        // 1
let age = 25;                            // 2
let isStudent = true;                    // 3
let salary;                              // 4
let bankBalance = null;                  // 5
let bigNumber = 1234567890123456789n;    // 6

console.log(typeof name);         // "string"   // 7
console.log(typeof age);          // "number"   // 8
console.log(typeof isStudent);    // "boolean"  // 9
console.log(typeof salary);       // "undefined" // 10
console.log(typeof bankBalance);  // "object" (yeh JS ka historical bug hai!) // 11
console.log(typeof bigNumber);    // "bigint"   // 12
```

**Line-by-line explanation:**
- **Line 1**: `let` keyword se variable declare kiya. `"Anil"` ek string hai.
- **Line 2**: `age` variable mein number store kiya — 25.
- **Line 3**: `isStudent` boolean variable hai — true ya false hi store karega.
- **Line 4**: `salary` declare kiya lekin assign nahi kiya. Default value `undefined` hoti hai.
- **Line 5**: `null` intentionally empty value assign ki. Type "object" aayega (yeh JS ka famous bug hai).
- **Line 6**: `n` suffix se BigInt banta hai — normal number se zyada bada number store kar sakta hai.
- **Line 7-12**: `typeof` operator har variable ka type bata raha hai.

### Intermediate Example

```javascript
// Type coercion and conversion
let score = "100";                          // 1
console.log(typeof score);                  // "string"

let convertedScore = Number(score);         // 2
console.log(typeof convertedScore);         // "number"
console.log(convertedScore);                // 100

let price = 99.99;                         // 3
let priceString = String(price);           // 4
console.log(priceString);                   // "99.99"

let isLoggedIn = "yes";                    // 5
let boolValue = Boolean(isLoggedIn);       // 6
console.log(boolValue);                     // true (kyunki non-empty string truthy hai)

// Tricky Part: Truthy aur Falsy Values
console.log(Boolean(0));          // false    // 7
console.log(Boolean(""));         // false    // 8
console.log(Boolean(null));       // false    // 9
console.log(Boolean(undefined));  // false    // 10
console.log(Boolean("false"));    // true     // 11 (kyunki yeh non-empty string hai)
```

**Line-by-line explanation:**
- **Line 1**: `score` string hai — "100" number nahi, text hai.
- **Line 2**: `Number()` function string ko number mein convert karta hai. Ab `convertedScore = 100` (number).
- **Line 3**: Float value (decimal) store kar rahe hain. JS mein integer aur float alag nahi hain — dono `number` type.
- **Line 4**: `String()` number ko string mein convert karta hai.
- **Line 5**: String value jo "yes" hai.
- **Line 6**: `Boolean()` non-empty string ko `true` mein convert karta hai.
- **Line 7-10**: Ye falsy values hain — boolean conversion false deti hai.
- **Line 11**: "false" string hai (non-empty), isliye true. Sirf empty string false hoti hai.

### Real World Example: Shopping Cart System

```javascript
// Shopping cart example
let productName = "iPhone 15";            // 1
let productPrice = 79999.99;             // 2
let quantity = 2;                         // 3
const TAX_RATE = 0.18;                    // 4
let isPremiumCustomer = false;            // 5
let discount = null;                      // 6

// Calculate total
let subtotal = productPrice * quantity;  // 7
console.log(`Subtotal: ₹${subtotal}`);   // ₹159999.98

let taxAmount = subtotal * TAX_RATE;     // 8
console.log(`Tax (18%): ₹${taxAmount}`); // ₹28799.9964

// Premium customer ko 10% discount
if (isPremiumCustomer) {                  // 9
    discount = subtotal * 0.10;
}

let totalAmount = subtotal + taxAmount - (discount || 0); // 10
console.log(`Total: ₹${totalAmount}`);    // Output

// Dynamic type change — JavaScript allows this
productName = 123;                        // 11
console.log(typeof productName);          // "number" — type badal gaya!
```

**Line-by-line explanation:**
- **Line 1**: Product name string mein store kiya.
- **Line 2**: Price number mein store kiya (float).
- **Line 3**: Quantity number mein store kiya (integer).
- **Line 4**: `TAX_RATE` constant hai — kyunki GST rate change nahi hoga declare karne ke baad.
- **Line 5**: Boolean variable — premium customer hai ya nahi.
- **Line 6**: Discount initially null hai — abhi calculate nahi kiya.
- **Line 7**: Subtotal = price × quantity. String interpolation (template literal) use kar rahe hain.
- **Line 8**: Tax amount calculate kar rahe hain.
- **Line 9**: Agar premium customer hai to 10% discount milega.
- **Line 10**: Total = subtotal + tax - discount. `|| 0` ka matlab hai agar null hai to 0 consider karo.
- **Line 11**: **Dynamic typing** — JavaScript mein variable ka type runtime mein change ho sakta hai. Pehle `productName` string tha, ab number ban gaya. Java mein aisa nahi kar sakte!

## Memory Diagram

### Primitive Types Memory

```
Stack Memory (Fast, Small)
┌─────────────────────────┐
│ Variable     │ Value    │
├─────────────────────────┤
│ name         │ "Anil"   │
│ age          │ 25       │
│ isStudent    │ true     │
│ salary       │ undefined│
│ bankBalance  │ null     │
└─────────────────────────┘

Primitive values directly stack mein store hote hain.
Copy karne par poori value copy hoti hai.
```

### Reference Types Memory

```
Stack                   Heap (Slow, Large)
┌──────────────┐        ┌──────────────────────┐
│ obj1 │  ref1 │───────▶│ {name: "Anil",       │
│       │       │        │  age: 25}            │
├──────────────┤        └──────────────────────┘
│ obj2 │  ref1 │───────▶ (Same object!)
│       │       │        ┌──────────────────────┐
│ arr1 │  ref2 │───────▶│ [1, 2, 3, 4, 5]      │
└──────────────┘        └──────────────────────┘

Stack mein sirf reference (pointer/address) store hota hai.
Actual object heap memory mein store hota hai.
Isliye obj1 === obj2 true hota hai — same address point karte hain.
```

### typeof - Type Comparison

```
Value               →    typeof Result
────────────────────────────────────────
"Anil"              →    "string"
25                  →    "number"
3.14                →    "number"
true                →    "boolean"
undefined           →    "undefined"
null                →    "object" (BUG!)
123456n             →    "bigint"
Symbol("id")        →    "symbol"
[1,2,3]             →    "object"
{name:"Anil"}       →    "object"
function(){}        →    "function"
```

## Common Beginner Mistakes

### Mistake 1: const ko change karne ki koshish

```javascript
// ❌ Galat
const PI = 3.14;
PI = 3.14159; // TypeError: Assignment to constant variable

// ✅ Sahi
const PI = 3.14159;

// ⚠️ Lekin const array/object ke andar ki values change ho sakti hain
const person = {name: "Anil"};
person.name = "Rahul"; // ✅ Ye allowed hai!
console.log(person); // {name: "Rahul"}
```

**Kyun?** `const` ka matlab hai ki aap **re-assign** nahi kar sakte. Lekin agar value reference type hai (object, array), to uske **andar ki properties** change kar sakte ho.

### Mistake 2: null vs undefined confusion

```javascript
// ❌ Galat — same samajhna
let a = null;
let b;
console.log(a == b);  // true (loose equality)
console.log(a === b); // false (strict equality)

// ✅ Sahi — dono alag hain
// undefined → variable declare hua but value assign nahi hui
// null → intentionally "kuch nahi" assign kiya
```

**Kyun?** `==` (loose equality) type coercion karta hai isliye null ≈ undefined. Lekin `===` (strict equality) type bhi check karta hai.

### Mistake 3: String vs Number confusion

```javascript
// ❌ Galat
let result = "5" + 5; // "55" — number string mein convert ho gaya
let result2 = "5" - 2; // 3 — string number mein convert ho gayi

// ✅ Sahi — explicit conversion karo
let total = Number("5") + 5; // 10
```

**Kyun?** `+` operator string ke saath concatenation karta hai. Lekin `-`, `*`, `/` operators numbers ke saath kaam karte hain, isliye JS string ko number mein convert kar leta hai.

### Mistake 4: Variable name rules bhoolna

```javascript
// ❌ Galat
let 123name = "Anil";     // Digit se start nahi kar sakte
let my-name = "Anil";     // Hyphen nahi use kar sakte
let let = "value";        // Reserved keyword use nahi kar sakte

// ✅ Sahi
let name123 = "Anil";     // Digit baad mein aa sakta hai
let my_name = "Anil";     // Underscore allowed hai
let myName = "Anil";      // CamelCase — Standard practice
```

## Behind The Scenes

### Variable Creation — JS Engine Kya Karta Hai

Jab aap `let name = "Anil"` likhte ho, to JS engine behind the scenes yeh steps follow karta hai:

```
Step 1: Variable Declaration Phase
        ┌──────────────────────────────────┐
        │ let name;  ← Memory allocate     │
        │ Initial value: undefined         │
        │ (Temporal Dead Zone starts)      │
        └──────────────────────────────────┘
        
Step 2: Initialization Phase
        ┌──────────────────────────────────┐
        │ name = "Anil";                   │
        │ Memory address pe "Anil" store   │
        │ (Temporal Dead Zone ends)        │
        └──────────────────────────────────┘
```

### Temporal Dead Zone (TDZ) — Important Concept

```javascript
console.log(x);  // ❌ ReferenceError: Cannot access 'x' before initialization
let x = 5;

// var ke saath aisa nahi hota:
console.log(y);  // undefined (no error!)
var y = 5;
```

**Kyun?** `let` aur `const` TDZ mein hote hain — declaration se lekar initialization tak aap unhein access nahi kar sakte. `var` hoisted hota hai with `undefined`.

### Primitives vs References — Memory Mein

```
Primitive Assignment:
let a = 10;
let b = a;    // NAYA memory space, value 10 copy hui
a = 20;       // a change hua, b pe koi effect nahi
b = 10        // ✅ b still 10

Reference Assignment:
let objA = {value: 10};
let objB = objA;  // objB ko mila objA ka REFERENCE (address)
objA.value = 20;  // objA ke through object change hua
objB.value = 20   // ✅ objB bhi change dikhega — kyunki same object hai!
```

## Interview Questions

### Theory Questions

1. `var`, `let`, `const` mein kya difference hai? Examples ke saath explain karo.
2. Primitive aur Reference data types mein kya difference hai?
3. JavaScript mein `null` aur `undefined` mein kya difference hai?
4. `typeof null` ka output "object" kyun aata hai? (Historical bug)
5. Temporal Dead Zone kya hota hai?

### Output Prediction Questions

```javascript
// Q1:
let a = 10;
let b = a;
a = 20;
console.log(b); // ?

// Q2:
const obj = {name: "Anil"};
obj.name = "Rahul";
console.log(obj.name); // ?

// Q3:
console.log(typeof "Hello");
console.log(typeof 42);
console.log(typeof null);
console.log(typeof undefined);

// Q4:
let x = 5;
let y = "5";
console.log(x == y);  // ?
console.log(x === y); // ?
```

### Scenario Questions

1. Aap ek banking app bana rahe ho. Account balance `const` se declare karo ya `let` se? Reason batao.

2. User se age input lo (string mein aayega) aur check karo ki woh eligible hai voting ke liye ya nahi (18+). Type conversion kaise karoge?

## Summary

### Key Points 📝

- **`let`** — Use by default. Block scoped. Re-assign possible.
- **`const`** — Use for values that won't change. Block scoped. Re-assign not possible.
- **`var`** — Avoid using. Function scoped. Old way.
- **7 primitive types**: string, number, boolean, undefined, null, symbol, bigint
- **3 reference types**: object, array, function
- **`typeof`** — Type pata karne ka operator
- **Dynamic typing** — Variable ka type runtime mein change ho sakta hai
- **Primitives** — Stack mein store hote hain, value copy hoti hai
- **References** — Heap mein store hote hain, reference copy hota hai
- **Truthy values** — Jo boolean conversion mein true ho. Almost sab kuch truthy hai.
- **Falsy values** — `false`, `0`, `""`, `null`, `undefined`, `NaN` — yeh 6 values falsy hain

### Naming Conventions (Best Practices)

```javascript
// ✅ CamelCase (Standard)
let myName = "Anil";
let totalPrice = 999;

// ✅ Meaningful names
let userAge = 25;  // Not just "a" or "x"

// ✅ Booleans — is/has prefix
let isActive = true;
let hasPermission = false;

// ❌ Avoid
let x = "Anil";        // Meaning unclear
let data = "stuff";    // Too vague
```

---

# Practice Questions

### Easy Question 1
Do variables banao: `firstName` aur `lastName`. Unhein concatenate karke poora naam console mein print karo. Output: `"Anil Kumar"`

### Easy Question 2
Ek variable `temperature` banao jisme value 30 hai. Check karo ki temperature 25 se zyada hai ya nahi, aur result boolean variable mein store karo. Console mein print karo: `"Kya garmi hai? true"`

### Medium Question 1
Ek program likho jo user se uski birth year input lega (prompt se), aur calculate karke uski current age console mein print karega. Dhyan rahe: prompt se string aati hai — number mein convert karna padega.

### Hard Question 1
Ek shopping cart system banao:

1. 3 variables banao: `item1`, `item2`, `item3` (Object hain — har object mein name aur price hoga)
2. Total price calculate karo aur store karo
3. GST (18%) add karo
4. Agar total 1000 se zyada hai to discount 50 do
5. Final amount console mein print karo

(Hint: Object syntax — `{name: "Shirt", price: 499}` )

---

**Next Chapter: Operators** → Arithmetic, comparison, logical operators — calculations aur comparisons kaise karein JavaScript mein.