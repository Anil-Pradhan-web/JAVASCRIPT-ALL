# 04 - Conditionals

## Why This Topic Matters

Conditionals are the **decision-makers** in your code. Har program mein aise points aate hain where you need to decide: "Yeh karo, WOH karo, warna kuch aur karo."

Real-world use cases:
- **Login System**: If password matches → allow access, else → show error
- **E-commerce**: If order total > 500 → free shipping, else → ₹49 shipping
- **Banking**: If balance >= withdrawal amount → process, else → "Insufficient funds"
- **Games**: If health <= 0 → game over, else → continue playing

## Real World Analogy

Socho tum ek **traffic police** ho 🚦

- **`if`** = Agar light RED hai → STOP
- **`else if`** = Agar light YELLOW hai → READY / SLOW DOWN  
- **`else`** = Agar light GREEN hai → GO
- **`switch`** = Jaise ek ghoomne wala menu jahan aap choice select karte ho
  - Aap: "Mujhe dosa chahiye"
  - Waiter: "Dosa aa gaya" → bas utna hi hota hai (break)
  - Agar "dosa" nahi bologe to waiter puchta hai kuch aur? (default)

## Theory (Hinglish)

### If Statement

Simple decision — agar condition true hai to code block execute karo.

```javascript
if (condition) {
    // code to execute if condition is true
}
```

### If-Else Statement

Do options hain — ek condition true hone ke liye, ek false hone ke liye.

```javascript
if (condition) {
    // code if true
} else {
    // code if false
}
```

### If-Else If-Else Statement

Multiple conditions check karni hain.

```javascript
if (condition1) {
    // code if condition1 is true
} else if (condition2) {
    // code if condition2 is true
} else if (condition3) {
    // code if condition3 is true
} else {
    // code if none of the above are true
}
```

### Switch Statement

Jab ek hi variable ki multiple values check karni ho (if-else se clean syntax).

```javascript
switch (expression) {
    case value1:
        // code for value1
        break;
    case value2:
        // code for value2
        break;
    default:
        // code if no case matches
}
```

### Ternary Operator (Short If-Else)

Pichle chapter mein padha — conditional expression ka shorthand.

```javascript
condition ? valueIfTrue : valueIfFalse
```

## Truthy and Falsy Values (Important!)

Conditionals mein JS kisi bhi value ko true/false mein convert karta hai.

**Falsy Values** (6 values — yeh sab false treat hoti hain):
1. `false`
2. `0`
3. `""` (empty string)
4. `null`
5. `undefined`
6. `NaN`

**Sab kuch aur truthy hai** — including `"false"`, `[]`, `{}`, `-1`, etc.

## Syntax

```javascript
// Basic if
let age = 20;
if (age >= 18) {
    console.log("You are an adult");
}

// if-else
if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}

// if-else if-else
let marks = 85;
if (marks >= 90) {
    grade = "A";
} else if (marks >= 75) {
    grade = "B";
} else if (marks >= 50) {
    grade = "C";
} else {
    grade = "F";
}

// Switch
let day = "Monday";
switch (day) {
    case "Monday":
        console.log("Start of week!");
        break;
    case "Friday":
        console.log("Weekend near!");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend!");
        break;
    default:
        console.log("Regular day");
}
```

## Code Examples

### Basic Example: Even or Odd

```javascript
let number = 7;                          // 1

if (number % 2 === 0) {                  // 2
    console.log(`${number} even hai`);   // 3
} else {
    console.log(`${number} odd hai`);    // 4
}
```

**Line-by-line explanation:**
- **Line 1**: Variable declare kiya jiska value 7 hai.
- **Line 2**: Condition check — `number % 2 === 0`. Agar remainder 0 hai to even number hai.
  - `%` (modulus) operator remainder deta hai: 7 / 2 = 3 remainder 1. Isliye 7 odd hai.
- **Line 3**: Agar condition true (even) to yeh execute hoga. Lekin 7 even nahi hai.
- **Line 4**: Condition false hogi, to else block execute hoga → "7 odd hai" print hoga.

### Intermediate Example: Grade Calculator

```javascript
let marks = 82;                          // 1
let grade;                               // 2

if (marks >= 90) {                       // 3
    grade = "A+";
} else if (marks >= 80) {               // 4
    grade = "A";
} else if (marks >= 70) {               // 5
    grade = "B";
} else if (marks >= 60) {               // 6
    grade = "C";
} else if (marks >= 50) {               // 7
    grade = "D";
} else {                                 // 8
    grade = "F";
}

console.log(`Marks: ${marks}, Grade: ${grade}`); // 9: Marks: 82, Grade: A

// Nested conditions
let hasCertificate = true;               // 10

if (grade === "A" || grade === "A+") {   // 11
    if (hasCertificate) {                // 12
        console.log("Outstanding performance! 🏆");
    } else {
        console.log("Great work, try getting certified!");
    }
}
```

**Line-by-line explanation:**
- **Line 1**: Marks variable jisme 82 hai.
- **Line 2**: Grade variable declare kiya, abhi value assign nahi ki.
- **Line 3-8**: Multiple conditions — `else if` ka use. JavaScript pehle true condition milegi tabhi execute karega.
  - Line 3: 82 >= 90? No → skip.
  - Line 4: 82 >= 80? Yes → grade = "A". Baaki conditions SKIP ho jayengi.
- **Line 9**: Template literal use karke output print kiya.
- **Line 10**: Boolean variable for certificate.
- **Line 11**: `||` (OR) operator — grade A ya A+ hai kya?
- **Line 12**: **Nested if** — ek if ke andar doosra if. Pehle check kiya grade acha hai, phir check kiya certificate hai.

### Real World Example: ATM Withdrawal System

```javascript
// ATM Withdrawal System
let balance = 5000;                          // 1
let withdrawalAmount = 2000;                 // 2
let dailyLimit = 10000;                      // 3
let todayWithdrawn = 3000;                   // 4
let pinCorrect = true;                       // 5

console.log(`Current Balance: ₹${balance}`);  // 6
console.log(`Requested: ₹${withdrawalAmount}`);

if (!pinCorrect) {                           // 7
    console.log("❌ Wrong PIN! Try again.");
} else if (withdrawalAmount > balance) {     // 8
    console.log("❌ Insufficient balance!");
} else if (withdrawalAmount > 5000) {        // 9
    console.log("❌ Per transaction limit is ₹5000");
} else if (todayWithdrawn + withdrawalAmount > dailyLimit) { // 10
    console.log("❌ Daily limit exceeded!");
} else {                                     // 11
    balance -= withdrawalAmount;             // 12
    todayWithdrawn += withdrawalAmount;      // 13
    console.log(`✅ Withdrawal successful!`);
    console.log(`Remaining balance: ₹${balance}`);
    console.log(`Today's total withdrawal: ₹${todayWithdrawn}`);
}

// Switch example — ATM Menu
let choice = 2;                              // 14

switch (choice) {
    case 1:
        console.log("🏦 Balance Inquiry");  // 15
        break;
    case 2:
        console.log("💰 Withdraw Money");   // 16
        break;
    case 3:
        console.log("💳 Deposit Money");
        break;
    case 4:
        console.log("📄 Mini Statement");
        break;
    default:                                 // 17
        console.log("❌ Invalid choice");
}
```

**Line-by-line explanation:**
- **Line 1-5**: ATM ke variables — balance, withdrawal amount, daily limit, aaj ki total withdrawal, PIN status.
- **Line 6**: Current status print kiya template literal se.
- **Line 7**: `!pinCorrect` — pinCorrect true hai, isliye `!true = false`. Yeh block skip hoga.
- **Line 8**: withdrawalAmount (2000) > balance (5000)? No. Condition false → skip.
- **Line 9**: 2000 > 5000? No → skip.
- **Line 10**: todayWithdrawn (3000) + withdrawalAmount (2000) = 5000. Daily limit 10000. 5000 > 10000? No → skip.
- **Line 11**: Else block execute hoga — kyunki koi bhi condition true nahi hui.
- **Line 12**: `balance -= withdrawalAmount` — balance = 5000 - 2000 = 3000.
- **Line 13**: `todayWithdrawn += withdrawalAmount` — 3000 + 2000 = 5000.
- **Line 14-17**: Switch statement — `choice = 2`. Case 2 match hoga → "Withdraw Money" print hoga. `break` se switch end. `default` koi case match nahi hua to execute hota hai.

## Memory Diagram

### If-Else Flow

```
        ┌──────────┐
        │  Start   │
        └────┬─────┘
             │
        ┌────▼─────┐
        │ Condition│
        │  Check   │
        └────┬─────┘
             │
      ┌──────┴──────┐
      │             │
   true            false
      │             │
┌─────▼────┐  ┌────▼─────┐
│   If     │  │   Else   │
│  Block   │  │  Block   │
└────┬─────┘  └────┬─────┘
      │             │
      └──────┬──────┘
             │
        ┌────▼─────┐
        │   End    │
        └──────────┘
```

### Switch Flow

```
        ┌──────────┐
        │  Start   │
        └────┬─────┘
             │
        ┌────▼─────┐
        │ switch(x)│
        └────┬─────┘
             │
        ┌────▼─────┐    true     ┌───────────┐
        │ x === 1? │───────────▶│  Case 1   │──▶ break ▶ Exit
        └────┬─────┘             └───────────┘
             │ false
        ┌────▼─────┐    true     ┌───────────┐
        │ x === 2? │───────────▶│  Case 2   │──▶ break ▶ Exit
        └────┬─────┘             └───────────┘
             │ false
        ┌────▼─────┐
        │ default  │───────────▶│  Default  │──▶ Exit
        └──────────┘             └───────────┘
```

## Common Beginner Mistakes

### Mistake 1: Assignment instead of comparison

```javascript
// ❌ Galat
if (age = 18) {  // assignment! age ab 18 ho gaya
    console.log("Age is 18");
}

// ✅ Sahi
if (age === 18) {  // comparison
    console.log("Age is 18");
}
```

**Kyun?** `=` assignment operator hai. `if (age = 18)` pahle age ko 18 set karega, phir 18 truthy hai to block execute hoga. Yeh hamesha true rahega!

### Mistake 2: else if ko alag likhna

```javascript
// ❌ Galat
if (marks >= 90) {
    grade = "A";
} 
else if (marks >= 80) {  // alag line — allowed but less readable
    grade = "B";
}

// ✅ Sahi — ek saath
if (marks >= 90) {
    grade = "A";
} else if (marks >= 80) {
    grade = "B";
}
```

### Mistake 3: switch mein break bhoolna

```javascript
// ❌ Galat — break nahi hai!
let fruit = "apple";
switch (fruit) {
    case "apple":
        console.log("Apple is red");   // print hoga
    case "banana":
        console.log("Banana is yellow"); // bhi print hoga! (fall-through)
    case "orange":
        console.log("Orange is orange"); // bhi print hoga!
        break;
}

// ✅ Sahi
switch (fruit) {
    case "apple":
        console.log("Apple is red");
        break;  // yeh break zaroori hai!
    case "banana":
        console.log("Banana is yellow");
        break;
}
```

**Kyun?** Break nahi lagaya to "fall-through" hota hai — next case bhi execute hota hai jab tak break na mile.

### Mistake 4: Confusing == and === in conditions

```javascript
// ❌ Problematic
let input = "0";
if (input == false) {  // true! "0" == false (type coercion)
    console.log("Falsy value");
}

// ✅ Sahi
if (input === "0") {  // compare as string
    console.log("It's zero");
}
```

### Mistake 5: Multiple if vs else if

```javascript
let score = 85;

// ❌ Galat — teeno if execute honge
if (score > 80) console.log("A"); // true
if (score > 70) console.log("B"); // true — bhi print hoga!
if (score > 60) console.log("C"); // true — bhi print hoga!

// ✅ Sahi — else if ek hi execute hoga
if (score > 80) console.log("A"); // true — sirf yeh
else if (score > 70) console.log("B");
else if (score > 60) console.log("C");
```

## Behind The Scenes

### How JavaScript Evaluates Conditions

Jab aap `if (condition)` likhte ho, to JS engine:

```
Step 1: Condition ko evaluate karo
        ┌─────────────────────────────────┐
        │ if ("hello")  → "hello" truthy │
        │ if (0)        → 0 falsy        │
        │ if (5 > 3)    → true           │
        └─────────────────────────────────┘
        
Step 2: Boolean conversion (ToBoolean abstract operation)
        ┌─────────────────────────────────┐
        │ Agar value falsy hai → false    │
        │ Agar value truthy hai → true    │
        └─────────────────────────────────┘
        
Step 3: Decision
        ┌─────────────────────────────────┐
        │ true  → if block execute karo   │
        │ false → else/skip karo          │
        └─────────────────────────────────┘
```

### Switch — Behind The Scenes

```
switch (x) {
    case "apple": ...
    case "banana": ...
}

Behind the scenes:
1. Expression evaluate karo → x (e.g., "apple")
2. Case values ke saath STRICT EQUALITY (===) check karo
3. Match mila → us case se start karo
4. break tak saare statements execute karo (fall-through)
5. break → switch se bahar aao
6. koi match nahi → default execute karo
```

## Interview Questions

### Theory Questions

1. `if-else` aur `switch` mein kab kaunsa use karna chahiye?
2. Truthy aur falsy values konsi hain? Examples do.
3. Switch mein `break` bhool gaye to kya hoga?
4. Nested if kya hota hai? Example do.
5. Ternary operator aur if-else mein kya difference hai?

### Output Prediction Questions

```javascript
// Q1:
let x = 0;
if (x) {
    console.log("Truthy");
} else {
    console.log("Falsy");
}

// Q2:
let value = "false";
if (value) {
    console.log("Has value");
}

// Q3:
let day = 2;
switch (day) {
    case 1:
        console.log("Mon");
    case 2:
        console.log("Tue");
    case 3:
        console.log("Wed");
}

// Q4:
let a = 5, b = 10;
if (a > 0 && b > 0) {
    console.log("Both positive");
} else if (a > 0 || b > 0) {
    console.log("At least one positive");
}
```

### Scenario Questions

1. Ek login system mein user role check karna hai. 3 roles hain: "admin", "user", "guest". Har role ke liye alag access level dikhana hai. Code likho.

2. Ek online exam system mein agar student ne 40% se kam marks liye to "Fail", 40-60% to "Pass", 60-80% to "First Division", 80%+ to "Distinction". Code likho with proper conditions.

## Summary

### Key Points 📝

- **`if`** — Single condition check
- **`if-else`** — Do options: true/false
- **`if-else if-else`** — Multiple conditions ek ke baad ek
- **`switch`** — Ek value ke multiple cases ke liye, clean syntax
- **`break`** — Switch mein break mat bhoolna! (fall-through se bachne ke liye)
- **`default`** — Koi case match nahi hua to execute hota hai
- **Ternary** — `condition ? trueVal : falseVal` — short if-else
- **6 Falsy values**: false, 0, "", null, undefined, NaN
- **Nested if** — Ek if ke andar doosra if
- **Order matters** — Specific conditions pehle likho, general baad mein

### Best Practices

```javascript
// ✅ Use early return to avoid nested ifs
function checkAge(age) {
    if (age < 0) return "Invalid age";
    if (age < 18) return "Minor";
    return "Adult";
}

// ✅ Use switch for multiple fixed values
// ✅ Use ternary for simple conditions
// ❌ Avoid deeply nested ifs (more than 3 levels)
// ❌ Avoid == in conditions (always use ===)
```

---

# Practice Questions

### Easy Question 1
Ek number variable lo. Check karo ki woh positive hai, negative hai, ya zero hai. Corresponding message console mein print karo.

### Easy Question 2
Ek variable `age` lo. Agar age 18 se zyada hai to "You can vote" print karo, nahi to "You cannot vote" print karo. Ternary operator use karo.

### Medium Question 1
Ek program likho jo user ke marks (0-100) input kare aur grade assign kare:
- 90+ → "A"
- 80-89 → "B"
- 70-79 → "C"
- 60-69 → "D"
- < 60 → "F"
Phir check karo ki grade "A" ya "B" hai to "Pass with Distinction", C/D hai to "Pass", F hai to "Fail" print karo. (Nested if use karo)

### Hard Question 1
Ek **Electricity Bill Calculator** banao:
1. User se units input lo (prompt se)
2. Rates:
   - 0-100 units → ₹5/unit
   - 101-200 units → ₹7/unit (pehle 100 units ₹5, baaki ₹7)
   - 201-300 units → ₹10/unit (pehle 200 units slab rates, baaki ₹10)
   - 300+ units → ₹15/unit
3. Additional charges:
   - Agar bill > ₹1000 → 10% surcharge
   - Agar bill ≤ ₹1000 → no surcharge
4. Final amount console mein print karo

---

**Next Chapter: Loops** → `for`, `while`, `do-while` — repetitive tasks ko automate karna seekhenge.