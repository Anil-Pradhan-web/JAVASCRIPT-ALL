# 08 - Strings

## Why This Topic Matters

Strings handle **text data** — and text is everywhere. User input, API responses, file contents, database queries — almost everything involves string manipulation at some point.

Real-world use cases:
- **Form Validation**: Check email format, password strength
- **Social Media**: Post content, comments, hashtags, mentions
- **E-commerce**: Product descriptions, search functionality
- **Data Processing**: CSV parsing, JSON formatting, URL building

## Real World Analogy

Socho tumhare paas ek **string (dhaga)** hai 🧵

- **String concatenation** = Do dhagon ko jodna (knot)
- **slice/substring** = Dhage ka ek tukda katna
- **replace** = Dhage par laga stain hatana (replace with new thread)
- **toUpperCase/toLowerCase** = Dhage ko rang dena
- **trim** = Dhage ke extra tukde hatana
- **split** = Dhage ko multiple pieces mein todna

## Theory (Hinglish)

### String Kya Hai?

String **text data** represent karta hai. JS mein strings ko 3 tarah se likh sakte ho:

```javascript
let single = 'Hello';     // Single quotes
let double = "Hello";     // Double quotes
let backtick = `Hello`;   // Template literals (ES6) — most powerful
```

### String Properties

```javascript
let str = "Hello";
console.log(str.length); // 5
```

### String Indexing

Strings **zero-indexed** hoti hain — har character ka ek index hota hai:
```
Index:  0  1  2  3  4
String: H  e  l  l  o
```

### String Immutability

Strings **immutable** hain — ek baar bana di to change nahi kar sakte. Aap nayi string bana sakte ho, lekin original change nahi hogi.

```javascript
let str = "Hello";
str[0] = "J";  // ❌ No error but doesn't work!
console.log(str); // "Hello"
```

### Template Literals (ES6)

```javascript
let name = "Anil";
let age = 25;

// Old way
console.log("My name is " + name + " and I am " + age);

// Template literal
console.log(`My name is ${name} and I am ${age}`);

// Multi-line string
let multi = `
  This is
  multi-line
  string
`;
```

## Common String Methods

| Method | Description | Example | Result |
|--------|-------------|---------|--------|
| `length` | String ki length | `"Hello".length` | `5` |
| `toUpperCase()` | Upper case mein | `"hello".toUpperCase()` | `"HELLO"` |
| `toLowerCase()` | Lower case mein | `"HELLO".toLowerCase()` | `"hello"` |
| `includes()` | Contains check | `"Hello".includes("ell")` | `true` |
| `indexOf()` | Find index | `"Hello".indexOf("l")` | `2` |
| `lastIndexOf()` | Last index | `"Hello".lastIndexOf("l")` | `3` |
| `startsWith()` | Start check | `"Hello".startsWith("He")` | `true` |
| `endsWith()` | End check | `"Hello".endsWith("lo")` | `true` |
| `slice(start, end)` | Extract part | `"Hello".slice(1, 4)` | `"ell"` |
| `substring(start, end)` | Similar to slice | `"Hello".substring(1, 4)` | `"ell"` |
| `split(separator)` | String → Array | `"a,b,c".split(",")` | `["a","b","c"]` |
| `join(separator)` | Array → String | `["a","b"].join("-")` | `"a-b"` |
| `trim()` | Remove spaces | `" Hello ".trim()` | `"Hello"` |
| `replace(old, new)` | Replace first | `"Hi Hi".replace("Hi", "Bye")` | `"Bye Hi"` |
| `replaceAll(old, new)` | Replace all | `"Hi Hi".replaceAll("Hi", "Bye")` | `"Bye Bye"` |
| `repeat(n)` | Repeat string | `"Ha".repeat(3)` | `"HaHaHa"` |
| `charAt(index)` | Char at index | `"Hello".charAt(1)` | `"e"` |
| `charCodeAt(index)` | ASCII code | `"A".charCodeAt(0)` | `65` |
| `padStart()` | Pad at start | `"5".padStart(3,"0")` | `"005"` |
| `padEnd()` | Pad at end | `"5".padEnd(3,"0")` | `"500"` |

## Syntax

```javascript
// Creating strings
let str1 = "Hello";
let str2 = 'World';
let str3 = `Hello ${str2}`;

// Accessing characters
str[0]; // "H"
str.charAt(0); // "H"

// Common operations
str.length;
str.toUpperCase();
str.toLowerCase();
str.includes("ell");
str.indexOf("l");
str.slice(1, 4);
str.split("");
str.trim();
str.replace("H", "J");
```

## Code Examples

### Basic Example

```javascript
// String basics
let message = "  Hello, JavaScript!  ";            // 1

console.log(message.length);                        // 21
console.log(message[0]);                            // " " (space)
console.log(message.charAt(2));                     // "H"

// Case conversion
console.log(message.toUpperCase());                 // "  HELLO, JAVASCRIPT!  "
console.log(message.toLowerCase());                 // "  hello, javascript!  "

// Trim
console.log(message.trim());                        // "Hello, JavaScript!"
console.log(message.trimStart());                   // "Hello, JavaScript!  "
console.log(message.trimEnd());                     // "  Hello, JavaScript!"

// Search
let str = "I love JavaScript. JavaScript is awesome!";
console.log(str.indexOf("JavaScript"));             // 7 (first occurrence)
console.log(str.lastIndexOf("JavaScript"));         // 22 (last occurrence)
console.log(str.includes("Python"));                // false
console.log(str.startsWith("I love"));              // true
console.log(str.endsWith("awesome!"));              // true
```

**Line-by-line explanation:**
- **Line 1**: String with leading/trailing spaces.
- **Line 2-4**: `length` property, bracket notation, `charAt()` method — same kaam.
- **Line 6-8**: Case conversion methods — original string unchanged (immutable).
- **Line 10-13**: `trim()` family — whitespace remove karta hai.
- **Line 15-19**: Search methods — `indexOf` returns -1 if not found.

### Intermediate Example

```javascript
// String manipulation
let email = "  anil.kumar@example.com  ";            // 1
email = email.trim();                                 // 2

// Check if valid email
let hasAt = email.includes("@");                     // 3
let hasDot = email.includes(".");
console.log(`Valid email: ${hasAt && hasDot}`);       // true

// Extract parts
let atIndex = email.indexOf("@");                    // 4
let username = email.slice(0, atIndex);               // 5
let domain = email.slice(atIndex + 1);               // 6

console.log(`Username: ${username}`);                 // "anil.kumar"
console.log(`Domain: ${domain}`);                     // "example.com"

// Split
let nameParts = username.split(".");                  // 7
console.log(nameParts);                               // ["anil", "kumar"]

// Pad (useful for formatting)
let id = "42";                                        // 8
console.log(id.padStart(5, "0"));                     // "00042"
console.log(id.padEnd(5, "*"));                       // "42***"

// Repeat
console.log("⚠️ ".repeat(3));                        // "⚠️ ⚠️ ⚠️ "

// Replace
let sentence = "I like cats";                         // 9
let newSentence = sentence.replace("cats", "dogs");
console.log(newSentence);                              // "I like dogs"

// Replace All
let text = "cat and cat and cat";                     // 10
console.log(text.replaceAll("cat", "dog"));            // "dog and dog and dog"
```

**Line-by-line explanation:**
- **Line 1-2**: Raw email with spaces → trim.
- **Line 3**: `includes()` checks if substring exists. Returns boolean.
- **Line 4-6**: `indexOf("@")` gives position of @. `slice(0, atIndex)` extracts username. `slice(atIndex + 1)` extracts domain.
- **Line 7**: `split(".")` — dot ke hisaab se string ko array mein tod deta hai.
- **Line 8**: `padStart(5, "0")` — total length 5 lao, bachi hui jagah "0" se bharo.
- **Line 9-10**: `replace` first occurrence replace karta hai. `replaceAll` sab replace karta hai.

### Real World Example: URL Slug Generator & Validator

```javascript
// URL Slug Generator — SEO-friendly URLs banata hai
function generateSlug(title) {                         // 1
    let slug = title
        .toLowerCase()                                 // 2 — sab small
        .trim()                                        // 3 — extra spaces hatao
        .replace(/[^\w\s-]/g, "")                      // 4 — remove special chars
        .replace(/[\s]+/g, "-")                        // 5 — spaces ko hyphen banao
        .replace(/-+/g, "-")                           // 6 — multiple hyphens ko single karo
        .replace(/^-|-$/g, "");                        // 7 — start/end hyphens hatao
    
    return slug;
}

// Strong Password Validator
function validatePassword(password) {                  // 8
    const errors = [];
    
    if (password.length < 8) {
        errors.push("At least 8 characters required");
    }
    if (!/[A-Z]/.test(password)) {
        errors.push("At least one uppercase letter");
    }
    if (!/[a-z]/.test(password)) {
        errors.push("At least one lowercase letter");
    }
    if (!/[0-9]/.test(password)) {
        errors.push("At least one number");
    }
    if (!/[!@#$%^&*]/.test(password)) {
        errors.push("At least one special character (!@#$%^&*)");
    }
    
    return {
        isValid: errors.length === 0,
        errors: errors
    };
}

// Phone Number Formatter
function formatPhoneNumber(phone) {                    // 9
    // Remove all non-digits
    let digits = phone.replace(/\D/g, "");             // 10
    
    if (digits.length === 10) {
        return `+91 ${digits.slice(0,5)} ${digits.slice(5)}`;  // 11
    }
    return "Invalid phone number";
}

// --- Testing ---
console.log("=== SLUG GENERATOR ===");
console.log(generateSlug("Hello World!"));             // "hello-world"
console.log(generateSlug("   My   JavaScript Course   ")); // "my-javascript-course"
console.log(generateSlug("What's New in ES6?"));       // "whats-new-in-es6"

console.log("\n=== PASSWORD VALIDATOR ===");
let passResult = validatePassword("Hello123");         // 12
console.log(passResult);

let strongPass = validatePassword("Strong@123");       // 13
console.log(strongPass);

console.log("\n=== PHONE FORMATTER ===");
console.log(formatPhoneNumber("9876543210"));           // "+91 98765 43210"
console.log(formatPhoneNumber("987-654-3210"));         // "+91 98765 43210"
```

**Line-by-line explanation:**
- **Line 1-7**: Slug generator — chaining multiple string methods.
  - `toLowerCase()`: Sab characters lowercase
  - `trim()`: Extra spaces hatao
  - `replace(/[^\w\s-]/g, "")`: Regex — alphanumeric (\w), space (\s), hyphen (-) ke alawa sab hatao
  - `replace(/[\s]+/g, "-")`: Ek ya zyada spaces ko single hyphen banao
  - `replace(/-+/g, "-")`: Multiple hyphens ko single karo
  - `replace(/^-|-$/g, "")`: Start ya end ka hyphen hatao
- **Line 8**: Password validator using regex `.test()` methods.
- **Line 9-11**: Phone formatter — `replace(/\D/g, "")` removes all non-digit characters.
- **Line 12-13**: Testing with different passwords.

## Memory Diagram

### String in Memory

```
let str = "Hello";

Stack Memory:
┌──────────┬──────────┐
│ str      │ ref456   │
└──────────┴──────────┘

Heap Memory:
ref456 → ┌─────────────────────┐
         │ "Hello"             │
         │ length: 5           │
         └─────────────────────┘

Strings are primitive but stored in heap
when they're large. Small strings are
interned (stored in a common pool).
```

### String Immutability

```
Step 1: let str = "Hello";
        Memory: str → "Hello"

Step 2: str = str.toUpperCase();
        Memory: NEW string "HELLO" created
                str → "HELLO" (new reference)
                "Hello" still in memory (garbage collected later)

Step 3: str[0] = "J";  // NO EFFECT
        JS ignores this silently.
        Strings are read-only collections of characters.
```

## Common Beginner Mistakes

### Mistake 1: Strings are not arrays

```javascript
let str = "Hello";

// ❌ Can't use array methods directly
str.push("!"); // ❌ TypeError

// ✅ Convert to array first
let arr = str.split(""); // ["H", "e", "l", "l", "o"]
arr.push("!");
console.log(arr.join("")); // "Hello!"
```

### Mistake 2: Case-sensitive comparison

```javascript
// ❌ Case matters
let input = "Hello";
if (input === "hello") {  // false!
    console.log("Match");
}

// ✅ Normalize first
if (input.toLowerCase() === "hello") {
    console.log("Match");
}
```

### Mistake 3: Using == instead of === for strings

```javascript
// ❌ Loose equality — works but avoid
if ("5" == 5) { // true — type coercion!

// ✅ Always use ===
if ("5" === 5) { // false
```

### Mistake 4: Modifying strings

```javascript
let str = "Hello";

// ❌ Trying to modify character
str[0] = "J"; // No error, but won't work!
console.log(str); // "Hello" — unchanged!

// ✅ Create new string
str = "J" + str.slice(1); // "Jello"
```

## Behind The Scenes

### String Pool (Interning)

```
JavaScript engines optimize string storage:

Short strings (like "Hello", "world") are "interned":
- Stored in a global string pool
- Same literal strings share same memory
- let a = "Hello"; let b = "Hello"; 
  a === b → true (same reference)

Dynamically created strings:
- Created at runtime
- Don't share memory
- let a = "Hel" + "lo";  
  Still pooled because concatenation of literals
  is optimized at compile time!

Long strings:
- Stored separately
- Not interned (would take too much memory)
```

### String Methods — Behind the Scenes

```
str.slice(1, 4)
Behind the scenes:
1. Check if str is a string primitive
2. If yes, wrap in String object (temporarily)
3. Call slice method on String object
4. Return new string
5. String object discarded

This "wrapping" is called auto-boxing.
It's why primitives can have methods!
```

## Interview Questions

### Theory Questions

1. Strings mutable hain ya immutable? Explain with example.
2. `slice()`, `substring()`, aur `substr()` mein kya difference hai? (Note: substr is deprecated)
3. Template literals ke kya advantages hain? (At least 3)
4. `split("")` aur `Array.from(str)` mein kya difference hai? (Hint: Unicode/emoji handling)
5. String interning kya hota hai?

### Output Prediction Questions

```javascript
// Q1:
let str = "JavaScript";
console.log(str.slice(0, 4));
console.log(str.substring(4, 0)); // What? swap nahi karta?

// Q2:
console.log("5" + 3);
console.log("5" - 3);
console.log("5" * "3");

// Q3:
let text = "  Hello World  ";
console.log(text.trim().length);

// Q4:
console.log("hello".includes("ll"));
console.log("hello".indexOf("l"));
console.log("hello".lastIndexOf("l"));

// Q5:
console.log("hello".split("").reverse().join(""));
```

### Scenario Questions

1. Ek function `isPalindrome` likho jo check kare ki string palindrome hai ya nahi (aage se aur peeche se same padhe).
   - "racecar" → true
   - "hello" → false

2. Ek function `countVowels` likho jo string mein vowels (a, e, i, o, u) ki count return kare.

## Summary

### Key Points 📝

- **Strings** represent text data — immutable, zero-indexed
- **3 ways**: Single quotes `'`, Double quotes `"`, Backticks `` ` ``
- **Template literals**: `${variable}`, multi-line, expressions
- **Immutability**: Strings change nahi ho sakti — nayi string banti hai
- **Length**: `str.length` property
- **Extract**: `slice(start, end)`, `substring(start, end)`
- **Search**: `indexOf()`, `lastIndexOf()`, `includes()`, `startsWith()`, `endsWith()`
- **Transform**: `toUpperCase()`, `toLowerCase()`, `trim()`, `replace()`
- **Split/Join**: `split()` → array, `join()` → string
- **Chaining**: Multiple methods ek saath — `str.trim().toLowerCase().split(" ")`
- **Regex**: Regular expressions for pattern matching

### String Operations Cheatsheet

```javascript
let str = " JavaScript ";

// Cleanup
str.trim()             // "JavaScript"
str.trimStart()        // "JavaScript "
str.trimEnd()          // " JavaScript"

// Transform
str.toUpperCase()      // " JAVASCRIPT "
str.toLowerCase()      // " javascript "
str.replace("Java", "ECMA")  // " ECMAScript "

// Extract
str.slice(1, 5)        // "Java"
str.charAt(4)          // "S"
str.split("")          // ["J","a","v","a",...]

// Check
str.includes("Script")     // true
str.startsWith(" ")        // true
str.length                 // 12

// Format
"5".padStart(3, "0")   // "005"
"Ha".repeat(3)         // "HaHaHa"
```

---

# Practice Questions

### Easy Question 1
Ek string `"Namaste JavaScript"` hai. Iska length find karo, uppercase karo, aur check karo ki "Script" includes hai ya nahi.

### Easy Question 2
User se input lo (prompt se) aur check karo ki input empty hai ya nahi. Agar empty hai to "Input required" print karo. `trim()` method use karo.

### Medium Question 1
Ek function `capitalizeWords` likho jo ek sentence lega aur har word ka first letter capital karega.
- Input: `"hello world from javascript"`
- Output: `"Hello World From Javascript"`

(Hint: split(" "), har word ka first char uppercase, baaki lowercase, join(" "))

### Hard Question 1
Ek **String Compression** program likho:
- Input: `"aaabbccccd"`
- Output: `"a3b2c4d1"`
- Har character ke baad uski count likho.
- Agar compressed string original se lambi ho to original return karo.

(Hint: Loop through string, count consecutive characters, build compressed string)

---

**Next Chapter: Objects** → Key-value pairs, object methods, `this`, aur object manipulation.