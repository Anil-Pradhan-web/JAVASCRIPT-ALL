# 01 - Introduction to JavaScript

## Why This Topic Matters

JavaScript (JS) is the **language of the web**. As a future Full Stack Developer, you'll use JS everywhere:

- **Frontend**: React, Angular, Vue — sab JS pe bane hain
- **Backend**: Node.js — server-side JavaScript
- **Mobile Apps**: React Native
- **Desktop Apps**: Electron (VS Code, Slack, Discord)

Companies like Google, Amazon, Microsoft, Uber — sab JS use karte hain. Agar aap MERN stack seekhna chahte ho (MongoDB, Express, React, Node.js), to JavaScript aapki **foundation** hai.

## Real World Analogy

Socho tum ek **new restaurant** khol rahe ho:

- **HTML** = Restaurant ka structure (walls, roof, tables, chairs) 🏗️
- **CSS** = Restaurant ki decoration (colors, lights, furniture style) 🎨
- **JavaScript** = Restaurant ka **staff** jo sab kuch **alive** karta hai
  - Waiter order leta hai
  - Chef khana banata hai
  - Cashier bill calculate karta hai
  - Lights on/off hoti hain

Without JavaScript, website bas ek **photo** hai jo dekh sakte ho lekin kuch kar nahi sakte. JS se website **interactive** ban jaati hai.

## Theory (Hinglish)

### JavaScript Kya Hai?

JavaScript ek **high-level**, **interpreted** programming language hai jo mostly web browsers mein chalti hai.

- **High-level**: Memory management, pointers jaisi complex cheezein JS handle karti hai — aapko tension nahi leni
- **Interpreted**: Code line-by-line execute hota hai, pehle compile nahi karna padta
- **Dynamic typing**: Variable ka type runtime decide hota hai
- **Multi-paradigm**: Aap Functional bhi likh sakte ho, Object-Oriented bhi

### Brief History

- **1995**: Brendan Nees ne 10 din mein JS banaya (uska naam pehle "Mocha" tha, phir "LiveScript", phir "JavaScript")
- **2000s**: AJAX aaya — websites bina refresh ke data load karne lagi (Gmail, Google Maps)
- **2009**: Node.js aaya — JS ab server pe bhi chal sakti hai
- **2015**: ES6 (ECMAScript 2015) aaya — JS ko modern aur powerful banaya
- **Aaj**: JS duniya ki sabse popular language hai

### JavaScript vs Java (Kyunki aap Java jaante ho)

| Java | JavaScript |
|------|------------|
| Compile hoti hai (Bytecode → JVM) | Interpreted hoti hai (Browser/Node.js) |
| Static typing (int x = 5) | Dynamic typing (let x = 5) |
| Class-based OOP | Prototype-based OOP |
| App, Android, Backend | Web, Mobile, Desktop, Backend |
| Har line pe semicolon zaroori hai | Semicolon optional hai |

### Engine Kya Hota Hai?

Browser ke andar ek **JavaScript Engine** hota hai jo JS code ko machine language mein convert karta hai:

- **Chrome**: V8 Engine (C++ mein likha)
- **Firefox**: SpiderMonkey
- **Safari**: JavaScriptCore

Engine ka kaam: Code read karo → Parse karo → Machine code mein convert karo → Run karo.

## Ways to Run JavaScript

### 1. Browser Console

- Kisi bhi website pe right-click → Inspect → Console
- Direct JS likh ke enter karo

### 2. HTML ke andar `<script>` tag

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First JS</title>
</head>
<body>
    <h1>Hello World</h1>
    
    <script>
        // Yeh mera pehla JS code hai
        console.log("Hello, World!");
        alert("Welcome to JavaScript!");
    </script>
</body>
</html>
```

### 3. External JS file (Best Practice)

```html
<!-- index.html -->
<script src="script.js"></script>
```

```javascript
// script.js
console.log("Hello from external file!");
```

### 4. Node.js

```bash
node script.js
```

## Code Examples

### Basic Example

```javascript
console.log("Namaste JavaScript!");    // String
console.log(42);                       // Number
console.log(true);                     // Boolean
console.log([1, 2, 3]);               // Array
console.log({name: "Anil", age: 25}); // Object
```

**Line-by-line explanation:**
- **Line 1**: `console.log()` ek function hai jo kuch bhi print karta hai browser console mein. `"Namaste JavaScript!"` ek string hai (text).
- **Line 2**: Number print kar rahe hain. JS mein numbers ke liye alag type nahi hota — ek hi `Number` type hai.
- **Line 3**: Boolean print kar rahe hain — `true` ya `false`.
- **Line 4**: Array print kar rahe hain — multiple values ka collection.
- **Line 5**: Object print kar rahe hain — key-value pairs ka collection.

### Intermediate Example

```javascript
// User se input lena
let userName = prompt("Aapka naam kya hai?");     // 1
let welcomeMessage = "Namaste, " + userName + "!"; // 2

// Conditional check
if (userName !== null && userName !== "") {        // 3
    console.log(welcomeMessage);                   // 4
    alert(welcomeMessage);                         // 5
} else {
    console.log("User ne name nahi diya");         // 6
}
```

**Line-by-line explanation:**
- **Line 1**: `prompt()` ek popup box dikhata hai jo user se input leta hai. Jo bhi user type karega, woh `userName` variable mein store ho jayega.
- **Line 2**: String concatenation — do strings ko "+" se jod rahe hain. "Namaste, Anil!" banta hai.
- **Line 3**: `if` condition check kar raha hai ki userName null ya empty to nahi hai.
- **Line 4**: Agar condition true hai, to console pe message print karo.
- **Line 5**: Aur browser alert bhi dikhao.
- **Line 6**: Agar condition false hai (user ne cancel kiya ya blank diya), to yeh message print karo.

### Real World Example

```javascript
// Simple digital visitor counter
let visitorCount = 0;                           // 1

function visitWebsite() {                       // 2
    visitorCount++;                             // 3
    console.log(`Visitor #${visitorCount}`);    // 4
    document.title = `(${visitorCount}) My Website`; // 5
}

visitWebsite(); // Visitor #1                    // 6
visitWebsite(); // Visitor #2                    // 7
visitWebsite(); // Visitor #3                    // 8
```

**Line-by-line explanation:**
- **Line 1**: `visitorCount` variable bana rahe hain initial value 0 ke saath.
- **Line 2**: `function` keyword se ek function bana rahe hain jiska naam `visitWebsite` hai.
- **Line 3**: `visitorCount++` ka matlab hai visitorCount ko 1 se increase karo (++ operator).
- **Line 4**: Template literal (backticks `` ` ``) use kar rahe hain — `${}` ke andar variable daal sakte ho.
- **Line 5**: Browser ka title bar change kar rahe hain jo current visitor count dikhata hai.
- **Line 6-8**: Function ko call kar rahe hain. Har baar call karne pe visitorCount increase hota hai.

## Memory Diagram

```
JavaScript Code
      │
      ▼
Parsing (Code ko tokens mein todna)
      │
      ▼
AST (Abstract Syntax Tree) Banta Hai
      │
      ▼
Interpretation / Compilation (V8 Engine)
      │
      ▼
Bytecode
      │
      ▼
Machine Code (Binary - 0 aur 1)
      │
      ▼
Execution (Output Console Mein Dikhta Hai)

---

Simple Variable Memory:

  let message = "Hello";
  
  Variable Name → message
       │
       ▼
  Memory Address → 0x001 (Example)
       │
       ▼
  Stored Value → "Hello"
       │
       ▼
  console.log(message) → Output: Hello
```

## Common Beginner Mistakes

### Mistake 1: Console nahi khulta

```javascript
// ❌ Galat
console.log(Hello World)

// ✅ Sahi
console.log("Hello World");
```

**Kyun hota hai?** Strings hamesha quotes mein likhni chahiye — single (`'`), double (`"`), ya backtick (`).

### Mistake 2: Case Sensitivity

```javascript
// ❌ Galat
Console.log("Hello");  // C capital hai - error aayega

// ✅ Sahi
console.log("Hello");  // c small hai
```

**JavaScript case-sensitive hai** — `console` aur `Console` alag hain.

### Mistake 3: Semicolon ka confusion

```javascript
// Dono sahi hain
let x = 5;
let y = 10

// Lekin yeh problem de sakta hai
let a = 5
[1, 2, 3].forEach(console.log)
```

**Best practice:** Semicolon lagao hamesha. Jab tak aapko pata na ho ki kab nahi lagna chahiye.

### Mistake 4: alert() ko console.log() samajhna

```javascript
// alert() browser popup dikhata hai - annoying hai
alert("Debug");

// console.log() console mein print karta hai - debugging ke liye best
console.log("Debug");
```

## Behind The Scenes

### JavaScript Code Run Kaise Hota Hai?

```
Step 1: Code Load Hota Hai
        Browser ya Node.js aapka .js file read karta hai
                        │
                        ▼
Step 2: Parser
        Parser code ko tokens mein todta hai
        "let x = 5" → ["let", "x", "=", "5"]
                        │
                        ▼
Step 3: AST (Abstract Syntax Tree)
        Tokens se ek tree structure banta hai
        (jo code ka structure represent karta hai)
                        │
                        ▼
Step 4: Interpreter
        V8 Engine ka interpreter (Ignition) 
        code ko bytecode mein convert karta hai
                        │
                        ▼
Step 5: Compiler (JIT - Just In Time)
        Frequently used code ("Hot code") ko 
        TurboFan (compiler) machine code mein 
        compile kar deta hai → faster execution
                        │
                        ▼
Step 6: Execution
        CPU machine code execute karta hai
        Console output dikhta hai
```

### "JavaScript Interpreted Hai" — But Actually Not Fully

Traditional interpretation: Har baar code run karte waqt line-by-line translate hota hai → **slow**

Modern JS Engines (V8): 
1. Pehle interpreter se bytecode banata hai → **fast startup**
2. Jo code baar-baar chalta hai (hot code), usko compiler machine code mein convert karta hai → **fast execution**
3. Agar kuch change hota hai, to wapas interpreted version pe chala jata hai (deoptimization)

Is technique ko **JIT Compilation** (Just-In-Time) kehte hain.

## Interview Questions

### Theory Questions

1. JavaScript aur Java mein kya difference hai?
2. JavaScript engine kya hota hai? Kaam kaise karta hai?
3. What is JIT Compilation?
4. JavaScript ko "interpreted language" kyun kehte hain? (Hint: Actually it's both interpreted and compiled)
5. `<script>` tag ko `<head>` mein rakhein ya `<body>` ke end mein? Difference kya hai?

### Output Prediction Questions

```javascript
// Q1: Kya output aayega?
console.log(10 + 20);

// Q2: Kya output aayega?
console.log("10" + 20);

// Q3: Kya output aayega?
console.log(10 - "5");

// Q4: Correct syntax konsa hai?
// a) console.log("Hello);
// b) console.log('Hello');
// c) console.log("Hello');
```

### Scenario Questions

1. Aap ek website bana rahe ho jahan user ka naam display karna hai. Alert mein name dikhana hai aur console mein bhi. Code likho.

2. Aapko ek visitor counter banana hai jo har baar page refresh hone pe increment ho. (Simple version batao)

## Summary

### Key Points 📝

- **JavaScript** duniya ki sabse popular programming language hai
- **1995** mein Brendan Nees ne banaya
- **HTML** = Structure, **CSS** = Style, **JavaScript** = Behavior
- **Console.log()** debugging ka best friend hai
- JS **case-sensitive** hai — `Name` aur `name` alag hain
- **Semicolons** optional hain but lagana best practice hai
- JS **high-level**, **interpreted**, **dynamically-typed** language hai
- **V8 Engine** Chrome ka JS engine hai (C++ mein likha)
- **JIT Compilation** se JS fast chalti hai
- JS **multi-paradigm** hai — aap functional, OOP, ya procedural likh sakte ho

### Cheat Sheet

```javascript
// Comments
// Single line comment
/* Multi
   line
   comment */

// Output
console.log("Console mein print");
alert("Browser popup");
document.write("Page pe print"); // avoid this

// Input
prompt("Kya naam hai aapka?");

// Variables
let name = "Anil";
const PI = 3.14;
var oldWay = "Avoid this";
```

---

# Practice Questions

### Easy Question 1
Ek program likho jo aapka naam aur age console mein print kare. Output kuch aisa dikhe: `Mera naam Anil hai aur main 25 saal ka hoon`.

### Easy Question 2
User se do numbers input lo (prompt se) aur unka sum console mein print karo. (Hint: prompt se aaya value string hota hai — number mein convert karna padega)

### Medium Question 1
Ek program likho jo user se uske 3 favorite movies ka naam lega (3 baar prompt chalega), aur unhein ek array mein store karke console mein print karega.

### Hard Question 1
Ek simple calculator function banao jo do numbers aur ek operator (+, -, *, /) lega aur result console mein print karega. Use `prompt()` for input and `console.log()` for output.

(Hint: user operator ke liye "+", "-" etc. string mein dega — aapko conditions lagani padegi)

---

**Next Chapter: Variables and Data Types** → JavaScript mein data store karne ke different tarike seekhenge!