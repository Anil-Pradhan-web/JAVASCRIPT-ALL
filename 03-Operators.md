# 03 - Operators

## Why This Topic Matters

Operators are the **action heroes** of JavaScript — they do the actual work. Calculations, comparisons, logical decisions — sab operators se hote hain.

Real-world use cases:
- **E-commerce**: Total price = price × quantity + tax - discount
- **Authentication**: Check if user exists AND password matches
- **Games**: Player score += 100; if health <= 0 → game over
- **Form validation**: Check if email contains "@" AND length > 5

## Real World Analogy

Socho tum ek **shopkeeper** ho:

- **Arithmetic Operators (+, -, *, /)** = Guna, jod, ghatav, bhag ka hisaab 🧮
- **Comparison Operators (>, <, ===)** = Check karna ki konsi cheez sasti hai
- **Logical Operators (&&, ||, !)** = Decision making:
  - `&&` (AND) = "Agar customer ke paas paisa bhi hai AUR product bhi pada hai to becho"
  - `||` (OR) = "Agar UPI hai YA card hai to payment lo"
  - `!` (NOT) = "Agar STORE CLOSED nahi hai to andar aao"

## Theory (Hinglish)

JavaScript mein kai types ke operators hain:

### 1. Arithmetic Operators
Math operations ke liye.

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `5 - 3` | `2` |
| `*` | Multiplication | `5 * 3` | `15` |
| `/` | Division | `6 / 3` | `2` |
| `%` | Modulus (Remainder) | `5 % 2` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |
| `++` | Increment | `let x=5; x++` | `6` |
| `--` | Decrement | `let x=5; x--` | `4` |

### 2. Assignment Operators
Variable ko value assign karne ke liye.

| Operator | Example | Equivalent to |
|----------|---------|---------------|
| `=` | `x = 5` | `x = 5` |
| `+=` | `x += 3` | `x = x + 3` |
| `-=` | `x -= 3` | `x = x - 3` |
| `*=` | `x *= 3` | `x = x * 3` |
| `/=` | `x /= 3` | `x = x / 3` |
| `%=` | `x %= 3` | `x = x % 3` |
| `**=` | `x **= 3` | `x = x ** 3` |

### 3. Comparison Operators
Do values ko compare karne ke liye. Result hamesha boolean hota hai (true/false).

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `==` | Loose equality | `5 == "5"` | `true` (type convert karta hai) |
| `===` | Strict equality | `5 === "5"` | `false` (type bhi check hota hai) |
| `!=` | Loose inequality | `5 != "5"` | `false` |
| `!==` | Strict inequality | `5 !== "5"` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `<` | Less than | `5 < 3` | `false` |
| `>=` | Greater or equal | `5 >= 5` | `true` |
| `<=` | Less or equal | `5 <= 5` | `true` |

### 4. Logical Operators
Multiple conditions combine karne ke liye.

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `&&` | AND | `true && false` | `false` |
| `||` | OR | `true || false` | `true` |
| `!` | NOT | `!true` | `false` |

### 5. Ternary Operator (Conditional)
Short if-else.
```javascript
condition ? valueIfTrue : valueIfFalse
```

### 6. Nullish Coalescing Operator (ES2020)
```javascript
let name = null ?? "Guest"; // "Guest"
```

### 7. Optional Chaining (ES2020)
```javascript
let user = {address: {city: "Delhi"}};
console.log(user?.address?.city); // "Delhi" - safe access
```

## Syntax

```javascript
// Arithmetic
let sum = 10 + 5;
let product = 10 * 5;
let remainder = 10 % 3;  // 1

// Assignment with operation
let score = 0;
score += 10;  // score = score + 10

// Comparison
let isEqual = (5 === "5");    // false
let isGreater = (10 > 5);     // true

// Logical
let bothTrue = (true && false);   // false
let eitherTrue = (true || false); // true
let notTrue = !true;              // false

// Ternary
let age = 20;
let status = age >= 18 ? "Adult" : "Minor";

// Nullish Coalescing
let userInput = null;
let value = userInput ?? "Default";

// Optional Chaining
let user = null;
let city = user?.address?.city;  // undefined (no error)
```

## Code Examples

### Basic Example

```javascript
// Arithmetic operations
let a = 10;                    // 1
let b = 3;                     // 2

console.log(a + b);            // 13 (Addition)   // 3
console.log(a - b);            // 7 (Subtraction)  // 4
console.log(a * b);            // 30 (Multiply)    // 5
console.log(a / b);            // 3.33... (Divide) // 6
console.log(a % b);            // 1 (Remainder)    // 7
console.log(a ** b);           // 1000 (10^3)      // 8
console.log(a++);              // 10 (pehle print phir increment) // 9
console.log(a);                // 11               // 10
console.log(++b);              // 4 (pehle increment phir print) // 11
```

**Line-by-line explanation:**
- **Line 1-2**: Do variables declare kiye: a = 10, b = 3.
- **Line 3**: Addition — 10 + 3 = 13.
- **Line 4**: Subtraction — 10 - 3 = 7.
- **Line 5**: Multiplication — 10 * 3 = 30.
- **Line 6**: Division — 10 / 3 = 3.333... (floating point result).
- **Line 7**: Modulus — 10 ko 3 se divide kiya to remainder 1 bachta hai.
- **Line 8**: Exponentiation (ES7) — 10 raised to power 3 = 1000.
- **Line 9**: Post-increment `a++` — Pehle a ki current value (10) return karo, PHIR a ko 1 badhao.
- **Line 10**: Ab a ki value 11 hai.
- **Line 11**: Pre-increment `++b` — Pehle b ko 1 badhao (3→4), PHIR return karo.

### Intermediate Example

```javascript
// Comparison and Logical Operators
let age = 22;                             // 1
let hasLicense = true;                    // 2
let hasCar = false;                       // 3

// Can this person drive?
let canDrive = age >= 18 && hasLicense;   // 4
console.log("Can drive:", canDrive);      // true (kyunki dono conditions true hain)

// Can they drive their own car?
let canDriveOwn = canDrive && hasCar;     // 5
console.log("Can drive own car:", canDriveOwn); // false (hasCar false hai)

// Can they get to work?
let canGetToWork = hasCar || canDrive;    // 6
console.log("Can get to work:", canGetToWork); // true (ek condition true hai)

// Strict vs Loose comparison
console.log(5 == "5");   // true  (loose — type convert kiya) // 7
console.log(5 === "5");  // false (strict — type alag hai)    // 8
console.log(5 != "5");   // false (loose)                     // 9
console.log(5 !== "5");  // true  (strict)                    // 10

// Truthy/Falsy with logical
console.log("" || "Default");    // "Default" (empty string falsy hai)   // 11
console.log("Hello" && "World"); // "World" (dono truthy → last value)  // 12
console.log(null || "Fallback"); // "Fallback"                          // 13
```

**Line-by-line explanation:**
- **Line 1-3**: Variables declare kiye: age, license status, car ownership.
- **Line 4**: `&&` (AND) operator — dono conditions true honi chahiye. Age 18+ hai (true) AND hasLicense true hai → result true.
- **Line 5**: Can drive (true) AND has car (false) → false.
- **Line 6**: `||` (OR) operator — koi ek condition true ho to result true.
- **Line 7**: `==` loose equality — JS "5" string ko 5 number mein convert karta hai → true.
- **Line 8**: `===` strict equality — Type bhi check hota hai. String ≠ Number → false.
- **Line 9-10**: `!=` aur `!==` — same logic but opposite.
- **Line 11**: `||` ke saath — pehli value falsy hai to second value use hoti hai.
- **Line 12**: `&&` ke saath — dono truthy hain to last value return hoti hai.
- **Line 13**: null falsy hai → "Fallback" return hoga.

### Real World Example: E-Commerce Discount Calculator

```javascript
// E-commerce discount system
let cartTotal = 2500;                         // 1
let isPremiumMember = true;                   // 2
let couponCode = "SAVE50";                    // 3
let hasValidCoupon = couponCode === "SAVE50"; // 4

// Discount calculation
let discount = 0;                             // 5

// Multiple conditions using logical operators
if (cartTotal >= 2000 && isPremiumMember) {        // 6
    discount = cartTotal * 0.20;  // 20% off
} else if (cartTotal >= 2000 || hasValidCoupon) {  // 7
    discount = cartTotal * 0.10;  // 10% off
} else {
    discount = 0;  // No discount                   // 8
}

// Ternary operator for shipping
let shipping = cartTotal >= 500 ? 0 : 49;    // 9
console.log(`Shipping: ₹${shipping}`);       // ₹0 (free)

// Nullish coalescing for unknown values
let userNote = null;                         // 10
let deliveryNote = userNote ?? "No special instructions"; // 11
console.log(`Delivery Note: ${deliveryNote}`);

// Final bill
let finalAmount = cartTotal - discount + shipping; // 12
console.log(`Cart Total: ₹${cartTotal}`);          // ₹2500
console.log(`Discount: -₹${discount}`);             // -₹500
console.log(`Final: ₹${finalAmount}`);              // ₹2000

// Check if total is affordable (comparison)
let budget = 1500;                                 // 13
let canAfford = finalAmount <= budget;              // 14
console.log(`Within budget? ${canAfford ? "Yes ✅" : "No ❌"}`); // No
```

**Line-by-line explanation:**
- **Line 1-3**: Cart details — total amount, membership status, coupon code.
- **Line 4**: Strict comparison — check kiya ki coupon code exactly "SAVE50" hai.
- **Line 5**: Discount variable initialize kiya 0 se.
- **Line 6**: `&&` operator — DONO conditions true honi chahiye: total ≥ 2000 AND premium member. Dono true hain → 20% discount.
- **Line 7**: `||` operator — KOI EK condition true ho: total ≥ 2000 (true) ya valid coupon (true). 10% discount.
- **Line 8**: Agar koi condition satisfy nahi hoti to 0 discount.
- **Line 9**: Ternary operator — condition `?` trueValue `:` falseValue. Total ≥ 500 hai to free shipping (0), nahi to ₹49.
- **Line 10**: `userNote` null hai — user ne kuch note nahi likha.
- **Line 11**: `??` (nullish coalescing) — agar userNote null ya undefined hai to default message use karo.
- **Line 12**: Final amount calculation: total - discount + shipping.
- **Line 13-14**: Budget check — comparison operator `<=` use kiya. Final amount 1500 se kam hai ya barabar? No (2000 > 1500).
- **Line 15**: Ternary operator se "Yes" ya "No" decide kiya.

## Memory Diagram

### Operator Precedence (Priority Order)

```
Jab expression mein multiple operators hote hain, to JS engine
operator precedence follow karta hai:

Higher Priority (Pehle execute hoga)
        │
        │  ()  → Parentheses (sabse high priority)
        │  **  → Exponentiation
        │  *, /, % → Multiplication, Division, Modulus
        │  +, - → Addition, Subtraction
        │  <, >, <=, >= → Comparison
        │  ===, !==, ==, != → Equality
        │  &&  → Logical AND
        │  ||  → Logical OR
        │  ?:, ?? → Ternary, Nullish
        │  =, +=, -= → Assignment (sabse low priority)
        │
Lower Priority (Baad mein execute hoga)

Example:
let result = 10 + 5 * 2;  // 20 (pehle 5*2=10, phir 10+10=20)
let result2 = (10 + 5) * 2; // 30 (pehle 10+5=15, phir 15*2=30)
```

### Short-Circuit Evaluation (Logical Operators)

```
&& (AND) — Short Circuit
───────────────
false && anything → false (baaki code execute nahi hota)
true && anything → anything (second operand return hota hai)

|| (OR) — Short Circuit
──────────────
true || anything → true (baaki code execute nahi hota)
false || anything → anything (second operand return hota hai)

Example:
let user = null;
let defaultUser = "Guest";
let displayName = user || defaultUser;
// user null (falsy) → || second operand return karega → "Guest"
```

## Common Beginner Mistakes

### Mistake 1: Assignment (=) vs Comparison (===) confusion

```javascript
// ❌ Galat — assignment kar diya, comparison nahi
if (age = 18) {  // age ko 18 assign kar diya, condition hamesha true
    console.log("Adult");
}

// ✅ Sahi — strict comparison
if (age === 18) {
    console.log("Exactly 18");
}
```

**Kyun?** `=` assignment operator hai, `===` comparison operator hai. If condition mein assignment always truthy hoti hai.

### Mistake 2: == vs === ka confusion

```javascript
// ❌ Problematic
if (1 == true) {  // true — but maybe aapko aisa nahi chahiye
    console.log("Same");
}

// ✅ Safe
if (1 === true) {  // false — type alag hai
    console.log("Same");
}
```

**Kyun?** `==` type coercion karta hai — 1 ko true mein convert karta hai. Hamesha `===` use karo jab tak specific reason na ho.

### Mistake 3: Floating point precision

```javascript
// ❌ Galat — floating point math mein error
console.log(0.1 + 0.2);  // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);  // false!

// ✅ Sahi — round karo ya threshold use karo
let sum = 0.1 + 0.2;
console.log(Math.round(sum * 100) / 100);  // 0.3
console.log(Math.abs(sum - 0.3) < 0.0001); // true
```

**Kyun?** Computers binary mein calculate karte hain. 0.1 aur 0.2 binary mein exact represent nahi hote, isliye slight precision error aati hai.

### Mistake 4: Logical operator ka return value samajhna

```javascript
// ❌ Galat — yeh true/false nahi return karta
let result = "hello" && "world";
console.log(result); // "world" — true nahi!

// ✅ Sahi — logical operators last evaluated value return karte hain
let isAvailable = true && false;  // yeh actual boolean deta hai
```

### Mistake 5: ++ ka prefix vs postfix confusion

```javascript
let x = 5;

// ❌ Galat samajhna:
let y = x++;  // y = 5 (pehle assign, phir increment)

// ✅ Sahi:
let z = ++x;  // z = 7 (pehle increment (x=6), phir assign. Actually x=6 hua, ++x=7)
```

## Behind The Scenes

### Type Coercion — JS Engine Kya Karta Hai

Jab aap `"5" - 3` likhte ho, to JS engine behind the scenes type coercion karta hai:

```
"5" - 3
  │
  ├─ Step 1: "-" operator dono operands ko number mein convert karta hai
  │
  ├─ Step 2: "5" (string) → 5 (number) — implicit conversion
  │
  ├─ Step 3: 5 - 3 = 2
  │
  └─ Result: 2 (number)

Lekin "5" + 3:
  │
  ├─ Step 1: "+" operator — agar ek operand string hai, to sabko string bana do
  │
  ├─ Step 2: 3 (number) → "3" (string)
  │
  ├─ Step 3: "5" + "3" = "53" (string concatenation)
  │
  └─ Result: "53" (string)
```

### Operator Precedence — JS Engine Ka Decision Tree

```
Expression: let result = 2 + 3 * 4 ** 2 / (1 + 3)

Step 1: Parentheses → (1 + 3) = 4
Step 2: Exponentiation → 4 ** 2 = 16
Step 3: Multiplication/Division → 3 * 16 / 4
           → 48 / 4 = 12
Step 4: Addition → 2 + 12 = 14
Step 5: Assignment → result = 14

Isliye: let result = 2 + 3 * 4 ** 2 / (1 + 3) = 14
```

### Short-Circuit Optimization

```
function getUserName() {
    console.log("getUserName called!");
    return "Anil";
}

let name = "" || getUserName();
// Pehle "" (empty string) evaluate hua — falsy hai
// || short-circuit → second operand evaluate hoga
// "getUserName called!" print hoga
// name = "Anil" set hoga

let name2 = "Existing" || getUserName();
// Pehle "Existing" evaluate hua — truthy hai
// || short-circuit → getUserName() CALL HI NAHI HUA!
// name2 = "Existing"
// Performance boost — unnecessary function calls avoid ho jaate hain
```

## Interview Questions

### Theory Questions

1. `==` aur `===` mein kya difference hai? Kab kaunsa use karna chahiye?
2. Type coercion kya hota hai? Example do.
3. Short-circuit evaluation kya hai? `&&` aur `||` ke saath explain karo.
4. Prefix (`++x`) aur Postfix (`x++`) mein kya difference hai?
5. Operator precedence kya hota hai? Example ke saath samjhao.

### Output Prediction Questions

```javascript
// Q1:
console.log(1 + "2" + "2");

// Q2:
console.log(1 + + "2" + "2");

// Q3:
console.log(0.1 + 0.2 === 0.3);

// Q4:
let a = 1;
let b = a++;
let c = ++a;
console.log(b, c);

// Q5:
console.log("hello" || "world");
console.log(null && "world");
console.log("" ?? "default");
```

### Scenario Questions

1. Aap ek login system bana rahe ho. User ka username aur password check karna hai. Dono empty nahi hone chahiye aur password 6 characters se zyada hona chahiye. Conditions likho.

2. Ek e-commerce site mein 3 coupon codes hain: "SAVE10", "SAVE20", "SAVE50". Agar user ke paas valid coupon hai to discount do, nahi to no discount. Ternary operator se likho.

## Summary

### Key Points 📝

- **Arithmetic**: `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--`
- **Assignment**: `=`, `+=`, `-=`, `*=`, `/=`, `%=`
- **Comparison**: `===` (strict), `==` (loose), `>`, `<`, `>=`, `<=`, `!==`, `!=`
- **Logical**: `&&` (AND), `||` (OR), `!` (NOT)
- **Ternary**: `condition ? valueIfTrue : valueIfFalse`
- **Nullish Coalescing (??)**: Null/undefined ke liye default value
- **Optional Chaining (?.)**: Safe property access
- **Short-circuit**: `&&` pehli falsy, `||` pehli truthy value return karta hai
- **Hamesha `===` use karo** `==` ki jagah — unexpected type coercion se bachne ke liye
- **Parentheses `()` use karo** complex expressions mein readability ke liye

### Common Pitfalls Table

| Expression | Result | Reason |
|------------|--------|--------|
| `"5" + 3` | `"53"` | String concatenation |
| `"5" - 3` | `2` | Number conversion |
| `"5" - "3"` | `2` | Both converted to numbers |
| `"hello" - 1` | `NaN` | Can't convert "hello" to number |
| `null + 5` | `5` | null → 0 |
| `undefined + 5` | `NaN` | undefined → NaN |
| `true + false` | `1` | true=1, false=0 |

---

# Practice Questions

### Easy Question 1
Do numbers lo (let a = 15, b = 4). Output mein print karo: addition, subtraction, multiplication, division, modulus, aur exponentiation.

### Easy Question 2
Ek variable `score = 75` banao. Use assignment operators (`+=`, `-=`, `*=`) pehle 25 add karo, phir 10 subtract karo, phir 2 se multiply karo. Har step ke baad score print karo.

### Medium Question 1
Ek program likho jo check kare ki koi year **leap year** hai ya nahi. Conditions:
- Year 4 se divisible hona chahiye
- Lekin 100 se divisible nahi hona chahiye (unless 400 se bhi divisible ho)
- Logical operators (`&&`, `||`, `!`) use karo

### Hard Question 1
Ek **BMI Calculator** banao:
1. User se weight (kg) aur height (m) input lo
2. BMI calculate karo: `weight / (height * height)`
3. BMI ke hisaab se category decide karo (ternary operator use karo):
   - < 18.5 → "Underweight"
   - 18.5 - 24.9 → "Normal"
   - 25 - 29.9 → "Overweight"
   - >= 30 → "Obese"
4. Output: `"Aapka BMI 22.5 hai — Normal category"`

---

**Next Chapter: Conditionals** → `if`, `else if`, `else`, `switch` — JavaScript mein decisions kaise lein.