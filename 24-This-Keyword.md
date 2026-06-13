# 24 - This Keyword

## Why This Topic Matters

`this` is one of the **most confusing** concepts in JavaScript. It refers to different things depending on **how** a function is called, not where it's defined. Understanding `this` is crucial for:
- Writing correct object methods
- Event handlers
- Classes and constructors
- Passing functions as callbacks
- React components (class-based)

## Real World Analogy

Socho tumhare paas ek **remote control** hai 📱

- **`this`** = Remote abhi kis device ko control kar raha hai?
  - Agar TV pe point kiya → TV control => `this` = TV
  - Agar AC pe point kiya → AC control => `this` = AC
  - Remote tumhare haath mein hai → `this` = window

`this` ka value decide hota hai **function call kaise ho raha hai** se, function kahan likha hai se nahi.

## Theory (Hinglish)

### 5 Binding Rules

JavaScript mein `this` 5 rules follow karta hai. Rule 1 sabse low priority, Rule 5 sabse high priority:

| Priority | Rule | When |
|----------|------|------|
| 1 (Low) | Default Binding | Regular function call |
| 2 | Implicit Binding | Object method call |
| 3 | Explicit Binding | call/apply/bind |
| 4 | New Binding | Constructor with `new` |
| 5 (High) | Arrow Function | Lexical `this` — cannot be changed |

### Rule 1: Default Binding

Jab aap function ko normally call karte ho (bina kisi dot, call, apply, bind, ya new ke):

```javascript
function showThis() {
    console.log(this); // window (browser) / global (Node)
}
showThis(); // Default binding
```

### Rule 2: Implicit Binding

Jab function kisi object ki property ke roop mein call hota hai:

```javascript
const person = {
    name: "Anil",
    greet() {
        console.log(this.name); // this = person (dot ke left mein jo hai)
    }
};
person.greet(); // "Anil"
```

### Rule 3: Explicit Binding

Aap khud decide karte ho `this` kya hoga — `call`, `apply`, `bind` ke through:

```javascript
function greet() {
    console.log(`Hello, ${this.name}`);
}
const user = { name: "Anil" };
greet.call(user); // "Hello, Anil"
```

### Rule 4: New Binding

Jab `new` keyword se function call hota hai, to `this` ek naya object hota hai:

```javascript
function Person(name) {
    this.name = name; // this = naya object
}
const p = new Person("Anil");
console.log(p.name); // "Anil"
```

### Rule 5: Arrow Function Binding

Arrow functions ka apna `this` nahi hota. Yeh surrounding (lexical) scope ka `this` use karte hain:

```javascript
const obj = {
    name: "Anil",
    regular: function() {
        console.log(this.name); // "Anil" (obj)
    },
    arrow: () => {
        console.log(this.name); // undefined (window/global)
    }
};
```

## Syntax

```javascript
// ====== EXPLICIT BINDING ======
func.call(thisArg, arg1, arg2);    // Call with arguments one by one
func.apply(thisArg, [argsArray]);  // Call with arguments as array
func.bind(thisArg, arg1, arg2);    // Returns new function with bound this

// ====== CHECKING this ======
console.log(this);  // Global context

function check() {
    "use strict";
    console.log(this); // undefined in strict mode
}
```

## Code Examples

### Basic Example: All 5 Rules Demonstrated

```javascript
// ====== RULE 1: Default Binding ======
function showDefaultThis() {
    console.log("Default:", this); // window (browser) / global (Node)
}
showDefaultThis();                                                  // 1

// ====== RULE 2: Implicit Binding ======
const user = {                                                      // 2
    name: "Anil",
    greet() {
        console.log(`Hello, I'm ${this.name}`);
    },
    nested: {
        name: "Inner",
        greet() {
            console.log(`Inner says: ${this.name}`);
        }
    }
};

user.greet();        // "Hello, I'm Anil"    (this = user)
user.nested.greet(); // "Inner says: Inner"  (this = nested)

// Losing 'this' — common problem!
let greetFn = user.greet;                                           // 3
greetFn(); // "Hello, I'm undefined" (this = window, window.name doesn't exist)

// ====== RULE 3: Explicit Binding ======
function introduce(language, experience) {                          // 4
    console.log(`I'm ${this.name}. I know ${language} (${experience} years)`);
}

const dev1 = { name: "Anil" };
const dev2 = { name: "Rahul" };

introduce.call(dev1, "JavaScript", 3);      // "I'm Anil. I know JavaScript (3 years)"
introduce.apply(dev2, ["Python", 5]);       // "I'm Rahul. I know Python (5 years)"
const boundIntroduce = introduce.bind(dev1, "JavaScript");          // 5
boundIntroduce(4); // "I'm Anil. I know JavaScript (4 years)"

// ====== RULE 4: New Binding ======
function Car(brand, model) {                                        // 6
    this.brand = brand;
    this.model = model;
    this.start = function() {
        console.log(`${this.brand} ${this.model} is starting...`);
    };
}

const myCar = new Car("Toyota", "Fortuner");                        // 7
myCar.start(); // "Toyota Fortuner is starting..."

const anotherCar = new Car("Honda", "City");
anotherCar.start(); // "Honda City is starting..."

// ====== RULE 5: Arrow Function ======
const timer = {                                                     // 8
    name: "Countdown Timer",
    seconds: 10,
    
    // Regular function — 'this' depends on call site
    startBad() {
        setInterval(function() {
            this.seconds--;  // this = window (not timer!)
            console.log(this.seconds); // NaN
        }, 1000);
    },
    
    // Arrow function — 'this' is lexical (from surrounding scope)
    startGood() {
        setInterval(() => {
            this.seconds--;  // this = timer (lexical!)
            console.log(`${this.name}: ${this.seconds}s`);
        }, 1000);
    }
};

timer.startGood(); // ✅ Works correctly!
// timer.startBad(); // ❌ this.seconds is NaN
```

**Line-by-line explanation:**
- **Line 1**: Default binding — function ko normally call kiya, `this` = window.
- **Line 2**: Implicit binding — `user.greet()` mein `this` = `user` (dot ke left).
- **Line 3**: `this` loss — function ko variable mein assign kiya, reference lost.
- **Line 4**: `call` vs `apply` — `call` arguments ek-ek karke, `apply` array mein.
- **Line 5**: `bind` — permanently `this` bind kar deta hai. Returns new function.
- **Line 6**: Constructor function — capital letter se shuru hota hai convention.
- **Line 7**: `new` keyword — `this` = naya object.
- **Line 8**: Arrow function vs regular — setInterval mein difference.

### Intermediate Example: call, apply, bind in Practice

```javascript
// ====== call() with arguments ======
function calculateTax(rate, currency) {                              // 1
    let tax = this.price * rate;
    console.log(`${this.name}: Tax = ${currency}${tax.toFixed(2)}`);
}

const products = [
    { name: "Laptop", price: 55000 },
    { name: "Phone", price: 25000 },
    { name: "Tablet", price: 35000 }
];

// call() — ek-ek karke
products.forEach(product => {
    calculateTax.call(product, 0.18, "₹");                          // 2
});

// ====== apply() with array arguments ======
function logUserInfo(city, age, hobby) {                             // 3
    console.log(
        `${this.name} from ${city}, ${age} years old, likes ${hobby}`
    );
}

const userData = ["Delhi", 25, "coding"];
const user = { name: "Anil" };
logUserInfo.apply(user, userData);  // Arguments array mein pass kiye      // 4

// ====== bind() — Practical use ======
class Button {                                                       // 5
    constructor(text) {
        this.text = text;
        this.clickCount = 0;
        
        // ❌ Without bind — this is lost
        // this.handleClick = this.handleClick;
        
        // ✅ With bind — this is permanently button instance
        this.handleClick = this.handleClick.bind(this);              // 6
    }
    
    handleClick() {
        this.clickCount++;
        console.log(`Button "${this.text}" clicked ${this.clickCount} times`);
    }
    
    render() {
        const btn = document.createElement("button");
        btn.textContent = this.text;
        btn.addEventListener("click", this.handleClick);             // 7
        return btn;
    }
}

// const saveBtn = new Button("Save");
// document.body.appendChild(saveBtn.render());

// ====== bind() for partial application ======
function multiply(a, b) {                                            // 8
    return a * b;
}

// Pre-set first argument
const double = multiply.bind(null, 2);                                // 9
const triple = multiply.bind(null, 3);

console.log(double(5));  // 10  (2 * 5)
console.log(double(10)); // 20  (2 * 10)
console.log(triple(5));  // 15  (3 * 5)

// ====== bind() in setTimeout ======
class Timer {
    constructor(name) {
        this.name = name;
        this.seconds = 0;
    }
    
    start() {
        // Without bind — ❌
        setInterval(function() {
            // this.seconds++; // this is window!
        }, 1000);
        
        // With bind — ✅
        setInterval(function() {
            this.seconds++;
            console.log(`${this.name}: ${this.seconds}s`);
        }.bind(this), 1000);
        
        // Or use arrow function — ✅ (cleaner)
        setInterval(() => {
            this.seconds++;
            console.log(`${this.name}: ${this.seconds}s`);
        }, 1000);
    }
}
```

**Line-by-line explanation:**
- **Line 1-4**: `call` and `apply` — explicitly set `this` for a function.
- **Line 5-7**: Class mein `bind` — constructor mein `this.handleClick.bind(this)` kar ke event handler mein `this` ko safe rakhna.
- **Line 8-9**: Partial application — `bind` ke saath arguments pre-set karna.

### Real World Example: Event Handling with this

```javascript
// ====== Scenario: Shopping Cart UI ======

class ShoppingCart {
    constructor() {
        this.items = [];
        this.total = 0;
        
        // Bind methods to maintain correct 'this'
        this.addItem = this.addItem.bind(this);                      // 1
        this.removeItem = this.removeItem.bind(this);
        this.updateUI = this.updateUI.bind(this);
        
        this.init();
    }
    
    init() {
        // Event listeners — 'this' will be wrong without bind
        document.getElementById("addBtn")?.addEventListener(
            "click", this.addItem                                    // 2
        );
        
        // Event delegation — 'this' problem!
        document.getElementById("cartList")?.addEventListener(
            "click", function(e) {
                if (e.target.classList.contains("remove-btn")) {
                    // this.removeItem? — ❌ 'this' is the list element!
                    // We need to call the class method explicitly
                    cart.removeItem(e.target.dataset.id);             // 3
                }
            }
        );
    }
    
    addItem() {
        const nameInput = document.getElementById("itemName");
        const priceInput = document.getElementById("itemPrice");
        
        const name = nameInput?.value.trim();
        const price = parseFloat(priceInput?.value);
        
        if (!name || !price) {
            alert("Please fill all fields");
            return;
        }
        
        this.items.push({ id: Date.now(), name, price });
        this.updateUI();
        
        nameInput.value = "";
        priceInput.value = "";
    }
    
    removeItem(id) {
        this.items = this.items.filter(item => item.id !== Number(id));
        this.updateUI();
    }
    
    updateUI() {
        const list = document.getElementById("cartList");
        this.total = this.items.reduce((sum, item) => sum + item.price, 0);
        
        if (list) {
            list.innerHTML = this.items.map(item => `
                <li>
                    ${item.name} — ₹${item.price}
                    <button class="remove-btn" data-id="${item.id}">
                        ❌
                    </button>
                </li>
            `).join("");
        }
        
        document.getElementById("total").textContent = `₹${this.total.toFixed(2)}`;
    }
}

const cart = new ShoppingCart();

// ====== Arrow Function Solution ======
class BetterCart {
    constructor() {
        this.items = [];
        
        // Arrow function in class field — no bind needed!              // 4
        this.handleClick = (e) => {
            console.log(this.items.length); // 'this' is always cart
        };
    }
}

// ====== call vs apply vs bind Summary ======
function example() {
    const obj = { value: 42 };
    
    function show(a, b) {
        console.log(this.value, a, b);
    }
    
    // call — arguments individually
    show.call(obj, 1, 2);    // 42 1 2
    
    // apply — arguments as array
    show.apply(obj, [1, 2]); // 42 1 2
    
    // bind — new function with bound this
    const bound = show.bind(obj, 1, 2);
    bound();                 // 42 1 2
}
```

**Line-by-line explanation:**
- **Line 1**: Constructor mein `bind` — class methods ko bind kiya taki callbacks mein `this` safe rahe.
- **Line 2**: Event listener — `this.addItem` bina bind ke event element ko point karega.
- **Line 3**: Alternative solution — closure variable `cart` se access karna.
- **Line 4**: Arrow function class field — automatically correct `this`!

## Memory Diagram

### this Binding Rules — Function Call Types

```
How function is called:          What 'this' refers to:
─────────────────────────       ────────────────────────
showTime()                       → window/global
                                  (Default Binding)

obj.showTime()                   → obj
                                  (Implicit Binding)

showTime.call(obj)               → obj
                                  (Explicit Binding)

new ShowTime()                   → new empty object
                                  (New Binding)

arrow function                   → surrounding scope's this
                                  (Lexical Binding)
```

### this in Different Contexts

```
Global Scope:
console.log(this === window); // true (browser)

Regular Function:
function test() {
    console.log(this === window); // true (non-strict)
}
test();

Object Method:
const obj = {
    method() {
        console.log(this === obj); // true
    }
};
obj.method();

Constructor:
function Person(name) {
    console.log(this instanceof Person); // true
    this.name = name;
}
new Person("Anil");

Event Handler:
btn.addEventListener("click", function() {
    console.log(this === btn); // true (regular function)
});

Arrow Function:
const arrow = () => {
    console.log(this === window); // true (lexical)
};
```

## Common Beginner Mistakes

### Mistake 1: Losing this in Callback

```javascript
class Logger {
    constructor() {
        this.count = 0;
    }
    
    // ❌ Galat — this lost!
    startBad() {
        setInterval(function() {
            this.count++;  // this = window!
            console.log(this.count); // NaN
        }, 1000);
    }
    
    // ✅ Solution 1: bind
    startBind() {
        setInterval(function() {
            this.count++;
        }.bind(this), 1000);
    }
    
    // ✅ Solution 2: arrow function
    startArrow() {
        setInterval(() => {
            this.count++;  // lexical this = instance
        }, 1000);
    }
    
    // ✅ Solution 3: that/self pattern (old way)
    startOld() {
        const self = this;  // capture this in closure
        setInterval(function() {
            self.count++;
        }, 1000);
    }
}
```

### Mistake 2: Arrow function in object method

```javascript
const obj = {
    name: "Anil",
    // ❌ Galat — arrow function ka apna this nahi hota
    greet: () => {
        console.log(this.name); // undefined (this = window)
    },
    // ✅ Sahi — regular function
    greet2() {
        console.log(this.name); // "Anil"
    }
};
```

### Mistake 3: Method reference without context

```javascript
const person = {
    name: "Anil",
    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
};

// ❌ Galat — method reference, this lost
const ref = person.greet;
ref(); // "Hi, I'm undefined"

// ✅ Sahi — bind karo
const bound = person.greet.bind(person);
bound(); // "Hi, I'm Anil"

// ✅ Sahi — wrapper function
const wrapped = () => person.greet();
wrapped(); // "Hi, I'm Anil"
```

### Mistake 4: Forgetting new keyword in constructor

```javascript
function Person(name) {
    this.name = name;
}

// ❌ Galat — 'new' bhool gaye!
const p1 = Person("Anil");  // this = window! Sets window.name = "Anil"
console.log(p1); // undefined (function returns nothing)

// ✅ Sahi — 'new' use karo
const p2 = new Person("Anil");
console.log(p2.name); // "Anil"
```

## Behind The Scenes

### How JavaScript Determines this

```
When a function is called, JavaScript engine:
1. Checks if function is an arrow function → uses lexical this
2. Checks if called with 'new' → creates new object
3. Checks if called with call/apply/bind → uses specified this
4. Checks if called as object method → this = that object
5. Otherwise → this = window (or undefined in strict mode)
```

### call(), apply(), bind() — Internal Working

```
call(thisArg, arg1, arg2):
1. Creates a temporary property on thisArg
2. Assigns the function to that property
3. Calls the property with given arguments
4. Deletes the temporary property

Example:
function greet() { console.log(this.name); }
const obj = { name: "Anil" };

// call() internally does something like:
obj.tempFunc = greet;
obj.tempFunc();  // "Anil"
delete obj.tempFunc;

bind(thisArg):
1. Returns a NEW function
2. When new function is called, uses call() internally
3. The bound this CANNOT be changed (even with call/apply)
```

## Interview Questions

### Theory Questions
1. `this` keyword kya hota hai? Ye function ke andar kis par depend karta hai?
2. Regular function aur arrow function ke `this` mein kya difference hai?
3. `call()`, `apply()`, aur `bind()` mein kya difference hai?
4. Jab aap method ko variable mein assign karte hain to `this` kyun lost hota hai?
5. `new` keyword `this` ko kaise affect karta hai?

### Output Prediction Questions

```javascript
// Q1:
const obj = {
    name: "Anil",
    greet() { console.log(this.name); }
};
const fn = obj.greet;
fn();

// Q2:
function show() {
    console.log(this);
}
const obj1 = { show };
const obj2 = { show };
obj1.show();
obj2.show();

// Q3:
const obj3 = {
    name: "Outer",
    inner: {
        name: "Inner",
        greet() { console.log(this.name); }
    }
};
obj3.inner.greet();

// Q4:
function Person(name) {
    this.name = name;
    this.greet = () => console.log(this.name);
}
const p = new Person("Anil");
const greet = p.greet;
greet();
```

### Scenario Questions
1. Ek `Button` class banao jisme `handleClick` method ho. Agar aap `setTimeout(button.handleClick, 1000)` karte ho to problem kya hogi? Kaise fix karoge?

2. Ek logging system banao jisme har method call log ho. `apply` ya `call` kaise use karoge original function ko call karne ke liye?

## Summary

### Key Points 📝

- **`this`** depends on **how** function is called, not where defined
- **5 Rules**: Default → Implicit → Explicit → New → Arrow
- **Default**: Function standalone call → `this` = window/global
- **Implicit**: Method call → `this` = object before dot
- **Explicit**: `call/apply/bind` → `this` = whatever you pass
- **New**: Constructor → `this` = new instance
- **Arrow**: No own `this` → uses lexical (parent) scope
- **Common pitfall**: Method reference loses `this` — use `bind` or arrow
- **`call`**: Invoke with specific `this` + individual args
- **`apply`**: Invoke with specific `this` + array args
- **`bind`**: Returns new function with permanent `this`

### this Cheatsheet

```javascript
// Check what 'this' will be:
function checkThis() {
    console.log(this);
}

checkThis();              // window (default)
obj.checkThis();          // obj (implicit)
checkThis.call(obj);      // obj (explicit)
new checkThis();          // new object (new)
arrowCheckThis();         // lexical (arrow)
```

---

# Practice Questions

### Easy Question 1
Ek object `person` banao with `name` and `greet` method. `greet` method `this.name` use kare. Direct call karo, phir variable mein assign karke call karo — difference dekho.

### Easy Question 2
Ek function `introduce` banao jo `this.name` aur `this.age` use kare. Do objects banao aur `call` se function call karo.

### Medium Question 1
Ek `Counter` class banao with `count` property and `increment` method. `setInterval` mein `increment` ko call karo. `this` lost hone ki problem aayegi — use arrow function ya `bind` se fix karo.

### Hard Question 1
Ek **Logger decorator** banao using `apply`:
```javascript
function withLogging(fn) {
    return function(...args) {
        console.log(`📝 Calling ${fn.name} with:`, args);
        let result = fn.apply(this, args);
        console.log(`✅ Result:`, result);
        return result;
    };
}

// Test with object method
const calculator = {
    value: 0,
    add(a, b) {
        this.value = a + b;
        return this.value;
    }
};

// 'this' should still refer to calculator!
calculator.add = withLogging(calculator.add);
calculator.add(5, 3); // Should log and return 8
```

Requirements:
- Logger should work with any method
- `this` should be preserved
- Arguments and result should be logged

---

**Next Chapter: Execution Context and Call Stack** → JavaScript engine ka internal working.