# 14 - Array Methods

## Why This Topic Matters

Array methods are the **bread and butter** of modern JavaScript. Instead of writing manual loops, these methods let you process data **declaratively** — you say WHAT you want, not HOW to do it.

Real-world use cases:
- **React**: `map()` for rendering lists
- **Data Processing**: `filter()` for search, `reduce()` for totals
- **API Responses**: `find()` to find items, `some()` for validation
- **Reports**: Chain methods for complex data transformations

## Real World Analogy

Socho tum ek **factory assembly line** ho 🏭

- **`map()`** = Har item ko process karo aur naya item banao (box → labeled box)
- **`filter()`** = Quality check — jo sahi hai woh aage jayega (impure items reject)
- **`reduce()`** = Saare items ko combine karo ek cheez mein (grapes → juice)
- **`find()`** = Pehla matching item dhundho (needle in haystack)
- **`some()`** = Check karo koi to hai? (Koi 18+ hai party mein?)
- **`every()`** = Check karo sab hain? (Sab ne homework kiya?)

## Theory (Hinglish)

### Important Note

Most array methods are **immutable** — they don't change the original array, they return a new one. Exception: `sort()`, `reverse()`, `splice()` mutate the original.

### Method Categories

| Category | Methods |
|----------|---------|
| **Iteration** | `forEach`, `map`, `filter`, `reduce`, `reduceRight` |
| **Search** | `find`, `findIndex`, `findLast`, `indexOf`, `includes` |
| **Validation** | `some`, `every`, `includes` |
| **Transform** | `sort`, `reverse`, `flat`, `flatMap`, `join` |
| **Add/Remove** | `push`, `pop`, `shift`, `unshift`, `splice`, `slice` |
| **Create** | `Array.from`, `Array.of`, `fill` |

## Syntax

```javascript
arr.map((element, index, array) => newValue)
arr.filter((element, index, array) => boolean)
arr.reduce((accumulator, element, index, array) => newAcc, initialValue)
arr.find((element, index, array) => boolean)  // returns element or undefined
arr.findIndex((element, index, array) => boolean)  // returns index or -1
arr.some((element, index, array) => boolean)  // returns true/false
arr.every((element, index, array) => boolean)  // returns true/false
arr.forEach((element, index, array) => void)
```

## Code Examples

### Basic Example: Core Methods

```javascript
const users = [                                                    // 1
    { id: 1, name: "Anil", age: 25, active: true, score: 85 },
    { id: 2, name: "Rahul", age: 17, active: false, score: 92 },
    { id: 3, name: "Priya", age: 22, active: true, score: 78 },
    { id: 4, name: "Sneha", age: 30, active: true, score: 95 },
    { id: 5, name: "Vikas", age: 16, active: false, score: 88 }
];

// map — transform each element
const names = users.map(user => user.name);                        // 2
console.log(names); // ["Anil", "Rahul", "Priya", "Sneha", "Vikas"]

// filter — keep elements that pass test
const activeUsers = users.filter(user => user.active);             // 3
console.log(activeUsers.length); // 3

// find — get first matching element
const firstAdult = users.find(user => user.age >= 18);             // 4
console.log(firstAdult?.name); // "Anil"

// findIndex — get index of first match
const inactiveIndex = users.findIndex(user => !user.active);       // 5
console.log(inactiveIndex); // 1

// some — is at least one?
const hasMinors = users.some(user => user.age < 18);               // 6
console.log(hasMinors); // true

// every — do all pass?
const allAdult = users.every(user => user.age >= 18);              // 7
console.log(allAdult); // false
```

**Line-by-line explanation:**
- **Line 1**: Array of user objects.
- **Line 2**: `map()` — har user se sirf `name` property extract karo.
- **Line 3**: `filter()` — sirf active users (true) wale return karo.
- **Line 4**: `find()` — pehla user jiska age >= 18 hai. Returns object or undefined.
- **Line 5**: `findIndex()` — pehla inactive user ka index.
- **Line 6**: `some()` — koi minor hai? true (Rahul age 17).
- **Line 7**: `every()` — sab adult hain? false (Rahul aur Vikas nahi hain).

### Intermediate Example: reduce and Method Chaining

```javascript
const products = [                                                   // 1
    { id: 1, name: "Laptop", category: "electronics", price: 55000, stock: 5 },
    { id: 2, name: "Phone", category: "electronics", price: 25000, stock: 0 },
    { id: 3, name: "Shirt", category: "clothing", price: 1500, stock: 20 },
    { id: 4, name: "Tablet", category: "electronics", price: 35000, stock: 3 },
    { id: 5, name: "Jeans", category: "clothing", price: 2000, stock: 0 },
    { id: 6, name: "Watch", category: "accessories", price: 5000, stock: 10 }
];

// Task 1: Get total value of in-stock electronics
const totalElectronicsValue = products                               // 2
    .filter(p => p.category === "electronics" && p.stock > 0)        // 3
    .map(p => p.price * p.stock)                                     // 4
    .reduce((total, value) => total + value, 0);                     // 5

console.log(`Electronics value: ₹${totalElectronicsValue}`);

// Task 2: Group products by category (reduce is powerful!)
const groupedByCategory = products.reduce((acc, product) => {        // 6
    const category = product.category;
    if (!acc[category]) {
        acc[category] = [];
    }
    acc[category].push(product.name);
    return acc;
}, {});

console.log(groupedByCategory);
// { electronics: ["Laptop", "Phone", "Tablet"],
//   clothing: ["Shirt", "Jeans"],
//   accessories: ["Watch"] }

// Task 3: Sort products by price (descending)
const sortedByPrice = [...products].sort((a, b) => b.price - a.price); // 7
console.log(sortedByPrice[0].name); // "Laptop" (highest price)

// Task 4: flatMap — map then flatten
const allWords = products.flatMap(p => p.name.split(" "));           // 8
console.log(allWords); // ["Laptop", "Phone", "Shirt", "Tablet", "Jeans", "Watch"]

// Task 5: Check stock availability
const outOfStock = products.filter(p => p.stock === 0).map(p => p.name); // 9
console.log("Out of stock:", outOfStock); // ["Phone", "Jeans"]
```

**Line-by-line explanation:**
- **Line 2-5**: Method chaining — `filter()` → `map()` → `reduce()`. Pehle electronics select karo, phir value calculate karo, phir sum karo.
- **Line 6**: `reduce()` ka complex use — products ko category ke hisaab se group kar rahe hain.
- **Line 7**: `sort()` with compare function. `[...products]` creates copy to avoid mutation.
- **Line 8**: `flatMap()` — pehle `map()` apply karta hai (split karta hai), phir `flat()` karta hai (nested arrays ko flatten).
- **Line 9**: Chaining `filter` + `map` — filter out-of-stock items, then extract names.

### Real World Example: Dashboard Analytics

```javascript
const orders = [                                                      // 1
    { id: 101, customer: "Anil", amount: 1500, status: "delivered", date: "2024-01-15" },
    { id: 102, customer: "Rahul", amount: 2500, status: "pending", date: "2024-01-16" },
    { id: 103, customer: "Priya", amount: 3500, status: "delivered", date: "2024-01-16" },
    { id: 104, customer: "Sneha", amount: 500, status: "cancelled", date: "2024-01-17" },
    { id: 105, customer: "Anil", amount: 2000, status: "delivered", date: "2024-01-18" },
    { id: 106, customer: "Vikas", amount: 1000, status: "pending", date: "2024-01-18" },
    { id: 107, customer: "Priya", amount: 4000, status: "delivered", date: "2024-01-19" }
];

// === Analytics Dashboard ===

// 1. Total revenue (only delivered orders)
const totalRevenue = orders                                          // 2
    .filter(o => o.status === "delivered")
    .reduce((sum, o) => sum + o.amount, 0);
console.log(`💰 Total Revenue: ₹${totalRevenue}`);

// 2. Average order value
const avgOrderValue = totalRevenue / orders.filter(o => o.status === "delivered").length;
console.log(`📊 Avg Order Value: ₹${avgOrderValue.toFixed(2)}`);

// 3. Pending revenue
const pendingRevenue = orders                                        // 3
    .filter(o => o.status === "pending")
    .reduce((sum, o) => sum + o.amount, 0);
console.log(`⏳ Pending Revenue: ₹${pendingRevenue}`);

// 4. Top customer (by total spent)
const customerSpending = orders.reduce((acc, order) => {             // 4
    if (order.status === "delivered") {
        acc[order.customer] = (acc[order.customer] || 0) + order.amount;
    }
    return acc;
}, {});

const topCustomer = Object.entries(customerSpending)
    .sort(([,a], [,b]) => b - a)[0];
console.log(`🏆 Top Customer: ${topCustomer?.[0]} (₹${topCustomer?.[1]})`);

// 5. Daily revenue breakdown
const dailyRevenue = orders                                          // 5
    .filter(o => o.status === "delivered")
    .reduce((acc, order) => {
        acc[order.date] = (acc[order.date] || 0) + order.amount;
        return acc;
    }, {});

console.log("📅 Daily Revenue:", dailyRevenue);

// 6. Order statistics summary using reduce (single pass!)
const stats = orders.reduce((acc, order) => {                        // 6
    acc.total++;
    acc[order.status] = (acc[order.status] || 0) + 1;
    acc.totalAmount += order.amount;
    if (order.amount > acc.highestAmount) acc.highestAmount = order.amount;
    if (order.amount < acc.lowestAmount) acc.lowestAmount = order.amount;
    return acc;
}, { total: 0, delivered: 0, pending: 0, cancelled: 0, totalAmount: 0, highestAmount: 0, lowestAmount: Infinity });

console.log("📈 Order Stats:", stats);
```

**Line-by-line explanation:**
- **Line 1**: Orders data array.
- **Line 2**: Revenue calculation — `filter` delivered orders, `reduce` to sum amounts.
- **Line 3**: Pending revenue — similar pattern, different status filter.
- **Line 4**: Complex reduce — har customer ki total spending calculate karta hai. Phir `Object.entries` se array banata hai aur sort karta hai.
- **Line 5**: Daily revenue breakdown using reduce with date as key.
- **Line 6**: **Single-pass reduce** — ek hi loop mein multiple statistics calculate karta hai (count, status counts, total, min, max).

## Memory Diagram

### Method Chaining Flow

```
products
  │
  ▼
.filter(p => p.category === "electronics" && p.stock > 0)
  │
  │ Returns: [{Laptop, 5}, {Tablet, 3}]  ← New array
  ▼
.map(p => p.price * p.stock)
  │
  │ Returns: [275000, 105000]            ← New array (transformed)
  ▼
.reduce((total, value) => total + value, 0)
  │
  │ Returns: 380000                       ← Single value
  ▼
console.log(totalElectronicsValue)
```

### Performance Considerations

```
Method chaining creates intermediate arrays:
products.filter(...)  → new array (1)
       .map(...)      → new array (2)
       .reduce(...)   → single value

For small arrays (1000 items): No problem
For huge arrays (1M+ items): May be memory-heavy
Solution: Use reduce for single-pass operations
```

## Common Beginner Mistakes

### Mistake 1: Forgetting to return in callback

```javascript
const nums = [1, 2, 3, 4, 5];

// ❌ No return — returns undefined
const doubled = nums.map(n => {
    n * 2;  // return missing!
});
console.log(doubled); // [undefined, undefined, undefined, ...]

// ✅ With return
const doubled2 = nums.map(n => n * 2); // implicit return
const doubled3 = nums.map(n => { return n * 2; }); // explicit return
```

### Mistake 2: Using map when should use forEach

```javascript
// ❌ map but ignoring result
nums.map(n => console.log(n)); // works but wrong method

// ✅ forEach for side effects
nums.forEach(n => console.log(n));

// ✅ map for transforming
const squares = nums.map(n => n * n);
```

**Rule**: `map` should always return something. If you're not using the returned array, use `forEach`.

### Mistake 3: Mutating original in map/filter

```javascript
const users = [{ name: "Anil", age: 25 }];

// ❌ Mutating original
users.map(u => { u.age += 10; return u; });
console.log(users[0].age); // 35 — original changed!

// ✅ Return new object
const updated = users.map(u => ({ ...u, age: u.age + 10 }));
console.log(users[0].age); // 25 — original unchanged
```

### Mistake 4: reduce without initial value

```javascript
const nums = [1, 2, 3];

// ✅ With initial value
nums.reduce((sum, n) => sum + n, 0); // 6

// ⚠️ Without initial value — works but risky
nums.reduce((sum, n) => sum + n); // 6 (sum starts as 1, n starts as 2)

// ❌ Problem with empty array
[].reduce((sum, n) => sum + n); // TypeError!
[].reduce((sum, n) => sum + n, 0); // 0 — safe!
```

### Mistake 5: sort() mutates original

```javascript
const nums = [3, 1, 2];
const sorted = nums.sort();
console.log(nums); // [1, 2, 3] — original CHANGED!
console.log(sorted); // [1, 2, 3]

// ✅ Create copy first
const safe = [...nums].sort(); // or nums.slice().sort()
```

## Behind The Scenes

### Polyfills — Kaise kaam karte hain

```javascript
// Polyfill for Array.prototype.filter
if (!Array.prototype.filter) {
    Array.prototype.filter = function(callback, thisArg) {
        const result = [];
        for (let i = 0; i < this.length; i++) {
            if (i in this) {  // check for sparse arrays
                if (callback.call(thisArg, this[i], i, this)) {
                    result.push(this[i]);
                }
            }
        }
        return result;
    };
}
```

## Interview Questions

### Theory Questions

1. `map()` aur `forEach()` mein kya difference hai? Kab kaunsa use karna chahiye?
2. `reduce()` ka real-world use case batao (at least 3 examples).
3. Method chaining kya hai? Performance implications kya hain?
4. `find()` aur `filter()` mein kya difference hai?
5. `some()` aur `every()` kab use karte hain?

### Output Prediction Questions

```javascript
// Q1:
[1, 2, 3, 4, 5].filter(n => n % 2 === 0).map(n => n * 10);

// Q2:
[1, 2, 3].reduce((acc, n) => acc + n, 0);

// Q3:
let items = [1, 2, 3];
let result = items.map(item => {
    items.push(item * 10);
    return item;
});
console.log(result.length); // ?

// Q4:
let arr = [2, 4, 6, 8];
console.log(arr.some(n => n > 5));
console.log(arr.every(n => n > 5));
```

### Scenario Questions

1. Ek array of transactions hai. Sabhi transactions ka net balance calculate karo (credit positive, debit negative).

2. Ek search functionality implement karo — array of products mein se name ya category ke hisaab se filter karo (case-insensitive).

## Summary

### Key Points 📝

| Method | Returns | Use Case |
|--------|---------|----------|
| `map()` | New array (same length) | Transform each element |
| `filter()` | New array (filtered) | Keep matching elements |
| `reduce()` | Single value | Combine elements |
| `find()` | Element or undefined | Find first match |
| `findIndex()` | Index or -1 | Find position |
| `some()` | Boolean | At least one matches? |
| `every()` | Boolean | All match? |
| `forEach()` | undefined | Side effects |
| `sort()` | Same array (mutated!) | Sort elements |
| `flat()` | New array (flattened) | Flatten nested arrays |
| `flatMap()` | New array | Map then flatten |

---

# Practice Questions

### Easy Question 1
Ek array `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` hai. `filter()` se sirf even numbers nikaalo, phir `map()` se unhein square karo.

### Easy Question 2
Ek array of numbers hai. `reduce()` se sum calculate karo aur average bhi.

### Medium Question 1
Ek array of objects `[{name: "Anil", marks: 85}, ...]` hai. 5 students hain. Highest marks wale student ka naam find karo using `reduce()`.

### Hard Question 1
Custom **`groupBy`** function implement karo using `reduce()`:
```javascript
const students = [
    { name: "Anil", grade: "A", city: "Delhi" },
    { name: "Rahul", grade: "B", city: "Mumbai" },
    { name: "Priya", grade: "A", city: "Delhi" },
    { name: "Sneha", grade: "C", city: "Bangalore" },
    { name: "Vikas", grade: "B", city: "Mumbai" }
];

// groupBy(students, 'grade')
// Output: { A: [{...}, {...}], B: [{...}, {...}], C: [{...}] }

// Bonus: groupBy(students, (s) => s.city[0])
// Output: { D: [{...}, {...}], M: [{...}, {...}], B: [{...}] }
```
---

**Next Chapter: Error Handling** → try, catch, finally, throw — JavaScript mein errors ko gracefully handle karna.