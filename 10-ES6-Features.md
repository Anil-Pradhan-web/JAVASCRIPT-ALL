# 10 - ES6 Features

## Why This Topic Matters

ES6 (ECMAScript 2015) was a **revolution** for JavaScript. It introduced modern syntax and features that made JS more powerful, readable, and developer-friendly. Almost all modern codebases (React, Node.js, Vue) use ES6+ features extensively.

Real-world use cases:
- **React**: Components use arrow functions, destructuring, spread, template literals
- **Node.js**: `const`/`let`, arrow functions, modules (import/export)
- **Every project**: Template literals for strings, destructuring for cleaner code

## Real World Analogy

Socho tumhare paas ek **purana phone** (ES5) aur ek **smartphone** (ES6) hai 📱

- **ES5** = Nokia 3310 — kaam karta hai, but limited features
- **ES6** = iPhone 15 — zyada powerful, easy to use, modern features:
  - `var` → `let/const` (old keys → modern lockers)
  - Regular functions → Arrow functions (cycle → sports bike)
  - String concatenation → Template literals (tape → quick glue)
  - Manual copy → Spread operator (copy manually → photocopy machine)

## Theory (Hinglish)

### ES6 Kya Hai?

ES6 = ECMAScript 2015 = JavaScript ka major update. ES6 ke baad har saal naye features aate hain (ES7, ES8, ES9...), but ES6 was the biggest update.

### Key ES6+ Features Covered in This Chapter

1. **let & const** (already covered in Ch 2)
2. **Arrow functions** (already covered in Ch 6)
3. **Template literals** (already covered in Ch 8)
4. **Destructuring** (arrays & objects)
5. **Spread & Rest operators**
6. **Default parameters** (covered in Ch 6)
7. **Enhanced object literals**
8. **For...of loop** (covered in Ch 5)
9. **Map, Set, WeakMap, WeakSet**
10. **Symbols**
11. **Promises** (covered in Ch 19)
12. **Modules** (covered in Ch 22)
13. **Classes** (covered in Ch 23)

## Syntax

```javascript
// ====== DESTRUCTURING ======
// Array destructuring
let [a, b] = [1, 2, 3];
console.log(a, b); // 1, 2

// Object destructuring
let { name, age } = { name: "Anil", age: 25 };

// ====== SPREAD & REST ======
// Spread — expand an array/object
let arr = [1, 2, 3];
let newArr = [...arr, 4, 5]; // [1, 2, 3, 4, 5]

// Rest — collect remaining values
let [first, ...rest] = [1, 2, 3, 4, 5];
console.log(first, rest); // 1, [2, 3, 4, 5]

// ====== ENHANCED OBJECT LITERALS ======
let name2 = "Anil";
let age2 = 25;

// Shorthand property
let obj = { name2, age2 }; // { name2: "Anil", age2: 25 }

// Computed property keys
let key = "dynamicKey";
let obj2 = { [key]: "value" }; // { dynamicKey: "value" }

// ====== MAP & SET ======
let map = new Map();
map.set("key", "value");

let set = new Set([1, 2, 2, 3]); // {1, 2, 3} — unique values only

// ====== SYMBOL ======
let sym = Symbol("id");
let obj3 = { [sym]: "secret" };
```

## Code Examples

### Basic Example: Destructuring

```javascript
// Array destructuring
let colors = ["Red", "Green", "Blue", "Yellow"];     // 1

let [first, second] = colors;                        // 2
console.log(first);   // "Red"
console.log(second);  // "Green"

// Skip elements
let [, , third] = colors;                            // 3
console.log(third);   // "Blue"

// Rest pattern
let [primary, ...others] = colors;                   // 4
console.log(primary);  // "Red"
console.log(others);   // ["Green", "Blue", "Yellow"]

// Swap variables (no temp variable needed!)
let x = 10, y = 20;                                  // 5
[x, y] = [y, x];
console.log(x, y);  // 20, 10

// Object destructuring
let person = { name: "Anil", age: 25, city: "Delhi" }; // 6

let { name, age, city } = person;                    // 7
console.log(name);  // "Anil"
console.log(age);   // 25

// Rename
let { name: fullName, age: years } = person;         // 8
console.log(fullName);  // "Anil"
console.log(years);     // 25

// Default value
let { salary = 50000 } = person;                     // 9
console.log(salary);  // 50000 (default)
```

**Line-by-line explanation:**
- **Line 1-2**: Array destructuring — `[first, second]` extracts first two elements.
- **Line 3**: Comma se skip — `[, , third]` third element le raha hai.
- **Line 4**: Rest pattern `...others` — remaining elements ko array mein collect karta hai.
- **Line 5**: Swap without temp variable — destructuring assignment ka magic!
- **Line 6-7**: Object destructuring — property names match hone chahiye.
- **Line 8**: Rename with `: newName` syntax.
- **Line 9**: Default value — agar property exist nahi karti to default use karo.

### Intermediate Example: Spread Operator

```javascript
// Spread with arrays
let arr1 = [1, 2, 3];                                // 1
let arr2 = [4, 5, 6];

let combined = [...arr1, ...arr2];                    // 2
console.log(combined);  // [1, 2, 3, 4, 5, 6]

let copy = [...arr1];                                 // 3
console.log(copy);      // [1, 2, 3] (new array, not reference)

// Spread with function arguments
let numbers = [10, 20, 30, 40, 50];                  // 4
console.log(Math.max(...numbers));  // 50

// Spread with objects
let user = { name: "Anil", age: 25 };                 // 5
let details = { city: "Delhi", age: 26 };

let merged = { ...user, ...details };                 // 6
console.log(merged);  // { name: "Anil", age: 26, city: "Delhi" }
// Note: age 26 (details overrides user's age)

// Spread for immutability
let todoList = ["Buy milk", "Learn JS"];              // 7
let newTodoList = [...todoList, "Practice coding"];   // 8
console.log(newTodoList);  // ["Buy milk", "Learn JS", "Practice coding"]
console.log(todoList);     // ["Buy milk", "Learn JS"] (unchanged!)

// Rest parameters in functions
function sum(message, ...numbers) {                   // 9
    console.log(message);
    return numbers.reduce((total, n) => total + n, 0);
}
console.log(sum("Adding numbers:", 1, 2, 3, 4, 5));  // 15
```

**Line-by-line explanation:**
- **Line 1-2**: Spread operator `...` arrays ko expand kar deta hai. Dono arrays ek ho jaate hain.
- **Line 3**: Array copy — `...arr1` nayi array banata hai, reference copy nahi.
- **Line 4**: `Math.max(...numbers)` — numbers array ko individual arguments mein convert karta hai.
- **Line 5-6**: Object merge — age property override ho gayi kyunki `details` baad mein spread hua.
- **Line 7-8**: Immutability pattern — original array change nahi hota. Naya array banta hai with extra item.
- **Line 9**: Rest parameters — pehla parameter `message`, baaki saare `...numbers` array mein collect ho jaate hain.

### Real World Example: React-Style State Management

```javascript
// Simulating React-style state management with ES6 features

// --- Initial State ---
const initialState = {                                // 1
    user: null,
    posts: [],
    isLoading: false,
    error: null,
    theme: "light"
};

// --- Action Creators (using arrow functions) ---
const loginUser = (userData) => ({                   // 2
    type: "LOGIN",
    payload: userData
});

const addPost = (post) => ({                         // 3
    type: "ADD_POST", 
    payload: post
});

const updateTheme = (theme) => ({                    // 4
    type: "UPDATE_THEME",
    payload: theme
});

// --- Reducer (pure function using spread for immutability) ---
function reducer(state, action) {                    // 5
    switch (action.type) {
        case "LOGIN":
            return { ...state, user: action.payload, isLoading: false };
        case "LOGOUT":
            return { ...state, user: null };
        case "ADD_POST":
            return { ...state, posts: [...state.posts, action.payload] };
        case "SET_LOADING":
            return { ...state, isLoading: action.payload };
        case "UPDATE_THEME":
            return { ...state, theme: action.payload };
        case "SET_ERROR":
            return { ...state, error: action.payload };
        default:
            return state;
    }
}

// --- Usage ---
let state = initialState;                             // 6

// Login
state = reducer(state, loginUser({                    // 7
    id: 1, 
    name: "Anil", 
    email: "anil@example.com" 
}));
console.log("After Login:", state.user);

// Add posts (destructuring in action)
state = reducer(state, addPost({ id: 1, title: "ES6 Features" }));
state = reducer(state, addPost({ id: 2, title: "React Hooks" }));
console.log("Posts:", state.posts.length);            // 2

// Update theme
state = reducer(state, updateTheme("dark"));
console.log("Theme:", state.theme);                   // "dark"

// Nested destructuring with renaming
let { user: { name: userName, email }, posts: [firstPost, secondPost] } = state;
console.log(`${userName} (${email}) wrote: "${firstPost.title}"`);
// "Anil (anil@example.com) wrote: "ES6 Features""
```

**Line-by-line explanation:**
- **Line 1**: Initial state object using object literal.
- **Line 2-4**: Arrow functions returning objects — note `({})` syntax (parentheses around object literal). Yeh function body `{}` nahi, object literal hai.
- **Line 5**: Reducer function — pure function jo naya state object return karta hai. Har case mein `...state` spread hota hai (immutability). Posts update time `[...state.posts, newPost]` use hota hai (new array).
- **Line 6-9**: State management ka usage — har action ke baad naya state banta hai.
- **Line 10**: Nested destructuring with renaming — `user.name` ko `userName` mein, `user.email` ko `email` mein, `posts[0]` ko `firstPost` mein extract kar rahe hain.

## Memory Diagram

### Spread vs Rest

```
SPREAD OPERATOR — Array ka expansion
┌─────────────────────────────────────────┐
│ let arr = [1, 2, 3];                   │
│ let newArr = [...arr, 4, 5];           │
│                                         │
│ arr     → [1, 2, 3]                    │
│ newArr  → [1, 2, 3, 4, 5]             │
│           ▲ copied values              │
│                                         │
│ Spread "expands" array into elements   │
│ ...arr → 1, 2, 3                       │
└─────────────────────────────────────────┘

REST PARAMETER — Multiple values → Array
┌─────────────────────────────────────────┐
│ function sum(...numbers) { }           │
│ sum(1, 2, 3, 4);                      │
│                                         │
│ Arguments: 1, 2, 3, 4                  │
│                    │                    │
│              ┌─────▼─────┐              │
│              │ numbers = │             │
│              │ [1,2,3,4] │             │
│              └───────────┘              │
│                                         │
│ Rest "collects" values into array      │
└─────────────────────────────────────────┘
```

### Destructuring in Memory

```
Array Destructuring:
let [a, b, ...rest] = [1, 2, 3, 4];

Memory:
a = 1         (first element)
b = 2         (second element)
rest = [3, 4] (remaining — new array)

Object Destructuring:
let { name, age } = { name: "Anil", age: 25 };

Memory:
name = "Anil"  (property value copied)
age = 25       (property value copied)
```

## Common Beginner Mistakes

### Mistake 1: Rest vs Spread confusion

```javascript
// ❌ Confusion — same syntax different use
function wrong(...args) { }  // Rest — parameter mein
let arr = [1, 2, 3];
let copy = [...arr];  // Spread — expression mein

// ✅ Memory trick:
// Spread → expands (array → elements)
// Rest → collects (elements → array)
```

### Mistake 2: Object destructuring with variable names that don't match

```javascript
let person = { name: "Anil", age: 25 };

// ❌ Variable names must match property names
let { fullName, years } = person;
console.log(fullName);  // undefined!
console.log(years);     // undefined!

// ✅ Correct
let { name, age } = person;

// ✅ Rename if needed
let { name: fullName, age: years } = person;
```

### Mistake 3: Trying to destructure null/undefined

```javascript
// ❌ Runtime error!
let data = null;
let { name } = data;  // TypeError: Cannot destructure of null

// ✅ Always add default
let { name } = data || {};  // undefined (no error)
```

### Mistake 4: Spread creates shallow copy only

```javascript
let original = { a: 1, b: { c: 2 } };

let copy = { ...original };
copy.b.c = 99;

console.log(original.b.c);  // 99! — shallow copy!
```

## Behind The Scenes

### ES6 Transpilation (Babel)

```
ES6 code is often transpiled to ES5 for browser compatibility.

ES6 code:
    const greet = (name) => `Hello, ${name}!`;

Transpiled to ES5 (by Babel):
    var greet = function greet(name) {
        return "Hello, " + name + "!";
    };

Destructuring:
    let { name, age } = person;

Transpiled:
    var name = person.name;
    var age = person.age;

Spread:
    let newArr = [...arr, 4];

Transpiled:
    let newArr = arr.concat([4]);
    // or using .apply for function calls
```

### Map vs Object — Internal Implementation

```
Objects:
- Created with {} literal
- Prototype chain inherited
- Keys must be strings or symbols
- No order guarantee (but ES6 maintains insertion order)

Maps:
- Created with new Map()
- No prototype chain issues
- Keys can be ANY type (objects, functions, NaN)
- Maintains insertion order
- Better performance for frequent add/delete

When to use what?
- Simple key-value → Object
- Complex keys / frequent operations → Map
- JSON data → Object
```

## Interview Questions

### Theory Questions

1. Spread operator aur rest parameter mein kya difference hai?
2. Array destructuring aur object destructuring mein kya difference hai?
3. Map aur Object mein kya difference hai? Kab kaunsa use karna chahiye?
4. Symbol kya hota hai? Kab use karte hain?
5. Object literal enhancement (shorthand properties) kya hota hai?

### Output Prediction Questions

```javascript
// Q1:
let [a, b = 10, c] = [1, , 3];
console.log(a, b, c);

// Q2:
let x = 1, y = 2;
[x, y] = [y, x];
console.log(x, y);

// Q3:
let obj1 = { a: 1, b: 2 };
let obj2 = { b: 3, c: 4 };
let merged = { ...obj1, ...obj2 };
console.log(merged);

// Q4:
let data = { name: "Anil", age: 25, city: "Delhi" };
let { name, ...rest } = data;
console.log(name, rest);

// Q5:
let set = new Set([1, 2, 2, 3, 3, 4]);
console.log([...set]);
```

### Scenario Questions

1. Ek function `mergeObjects` likho jo multiple objects ko merge kare (spread operator use karo). Agar conflicting keys hain to last object ki priority ho.

2. Ek array of objects hai `[{name: "Anil", score: 80}, {name: "Rahul", score: 95}]`. Har object se `name` aur `score` destructure karo aur print karo.

## Summary

### Key Points 📝

- **Destructuring**: Extract values from arrays/objects into variables
  - Arrays: `let [a, b] = [1, 2]`
  - Objects: `let { key } = { key: "value" }`
  - Rename: `let { key: newName } = obj`
- **Spread `...`**: Expand arrays/objects (copy, merge, function args)
- **Rest `...`**: Collect remaining values into array (function params, destructuring)
- **Enhanced Object Literals**: `{ name, age }`, `{ [key]: value }`
- **Map**: Key-value with any key types, `map.get()`, `map.set()`
- **Set**: Unique values only, `set.add()`, `set.has()`
- **Symbol**: Unique identifiers, `Symbol("desc")`
- **Immutability**: Spread operator helps create new arrays/objects without modifying originals
- **ES6 is baseline**: Modern projects assume ES6+ knowledge

### ES6+ Cheatsheet

```javascript
// Variables
const PI = 3.14;  // constant
let count = 0;    // mutable, block-scoped

// Functions
const add = (a, b) => a + b;
const greet = name => `Hello ${name}`;

// Template Literals
`Hello ${name}, you are ${age} years old`

// Destructuring
const [a, b] = [1, 2];
const { name } = { name: "Anil" };

// Spread/Rest
const copy = [...arr];
const merge = { ...obj1, ...obj2 };
function fn(...args) {}

// Enhanced Objects
const obj = { name, age, [dynamicKey]: value };

// Map/Set
const map = new Map();
const set = new Set([1, 2, 3]);

// Promises
fetch(url).then(res => res.json()).catch(err => console.log(err));

// Modules
import { something } from './module.js';
export const myFunction = () => {};
```

---

# Practice Questions

### Easy Question 1
Ek array `[10, 20, 30, 40, 50]` hai. Destructuring use karke pehle do elements ko variables mein extract karo aur baaki ko rest array mein.

### Easy Question 2
Do objects `{a: 1, b: 2}` aur `{c: 3, d: 4}` ko spread operator se merge karo. Result print karo.

### Medium Question 1
Ek function `createPerson` likho jo `name`, `age`, `city` lega (default parameters use karo: city = "Delhi"). Return karo object using enhanced object literals.

### Hard Question 1
Ek **Deep Merge** function likho:
- Multiple objects merge karo
- Agar nested objects hain to recursively merge karo (shallow nahi, deep)
- Arrays ko replace karo, merge nahi
- Use spread, destructuring, rest parameters

Example:
```javascript
deepMerge(
    { a: 1, b: { c: 2, d: 3 } },
    { b: { c: 4, e: 5 }, f: 6 }
)
// → { a: 1, b: { c: 4, d: 3, e: 5 }, f: 6 }
```

---

**Next Chapter: Scope and Hoisting** → Global scope, function scope, block scope, lexical scope, TDZ, aur hoisting ki internal working.