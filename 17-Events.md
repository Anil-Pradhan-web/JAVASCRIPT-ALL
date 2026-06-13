# 17 - Events

## Why This Topic Matters

Events make websites **interactive**. Without events, your page is just a static document — like a photo instead of a video. Har click, key press, mouse move, form submit sab events hain.

Real-world use cases:
- **Button Click**: Submit form, add to cart, like a post
- **Form Input**: Real-time validation, search suggestions
- **Key Press**: Keyboard shortcuts, game controls
- **Scroll**: Infinite scroll, scroll-based animations
- **Drag & Drop**: File upload, reorder list items

## Real World Analogy

Socho tum ek **shop** mein ho jahan har cheez **automatic** hai 🛎️

- **Event** = Koi shop mein aaya (door sensor trigger)
- **Event Listener** = Sensor laga hua hai — hamesha ready, waiting
- **Event Handler** = "Welcome!" ka automatic message bajta hai
- **Event Object** = Sensor ka data — kis time aaya, kitna lamba hai
- **Bubbling** = Door sensor → Shop alarm → Security office (upward propagation)

## Theory (Hinglish)

### Event Kya Hai?

Event ek **action** ya **occurrence** hai jo browser mein hota hai. Jaise:
- User ne button click kiya
- User ne key press ki
- Page load ho gayi
- Form submit hua

### Three Ways to Handle Events

```javascript
// Method 1: HTML Attribute (❌ AVOID)
<button onclick="handleClick()">Click</button>

// Method 2: DOM Property (⚠️ Only one handler)
btn.onclick = function() { console.log("Clicked"); };

// Method 3: addEventListener (✅ RECOMMENDED)
btn.addEventListener("click", function() {
    console.log("Clicked");
});
```

### addEventListener — The Right Way

```javascript
element.addEventListener(eventType, callback, useCapture);

// eventType: "click", "keydown", "submit", etc.
// callback: function jo execute hogi
// useCapture: true/false (optional, default false)
```

### Event Object

Event handler ko automatically ek **event object** milta hai jisme event ke baare mein saari details hoti hain.

```javascript
btn.addEventListener("click", function(event) {
    event.target;        // Kis element pe click hua
    event.currentTarget; // Kis element pe listener laga hai
    event.type;          // Event ka type (e.g., "click")
    event.preventDefault(); // Default behavior roko
    event.stopPropagation(); // Bubbling roko
});
```

### Event Bubbling & Capturing

Jab koi event hota hai to woh 3 phases mein travel karta hai:

```
Phase 1: Capturing (window → target)
Phase 2: Target (actual element)
Phase 3: Bubbling (target → window)

Example: div > button click
Bubbling: button → div → body → html → document → window
```

### Event Delegation

Bubbling ka fayda uthake **parent** element pe ek listener lagao aur **child** events ko handle karo.

## Syntax

```javascript
// Add listener
element.addEventListener("click", handleClick);

// Remove listener (must be same function reference)
element.removeEventListener("click", handleClick);

// One-time listener
element.addEventListener("click", handler, { once: true });

// Passive (performance — scroll)
element.addEventListener("scroll", handler, { passive: true });
```

## Code Examples

### Basic Example: Button Click

```javascript
// HTML: <button id="myBtn">Click Me</button>
// HTML: <p id="output"></p>

let btn = document.getElementById("myBtn");            // 1
let output = document.getElementById("output");        // 2

function handleClick(event) {                          // 3
    console.log("Event object:", event);               // 4
    
    output.textContent = "✅ Button was clicked!";     // 5
    output.style.color = "green";
    
    console.log("Target:", event.target);              // 6
    console.log("Type:", event.type);                  // 7
    console.log("Timestamp:", event.timeStamp);        // 8
}

btn.addEventListener("click", handleClick);             // 9

// Multiple handlers — sab chalenge
btn.addEventListener("click", function() {              // 10
    console.log("Second handler also runs!");
});
```

**Line-by-line explanation:**
- **Line 1-2**: Button aur output element select kiye.
- **Line 3-4**: `handleClick` function ko event object automatically milta hai. `event` parameter mein saari details hain.
- **Line 5**: Output paragraph ka text change kiya aur color green kiya.
- **Line 6-8**: Event object ki properties — `target` (kis element pe event hua), `type` (event ka naam), `timeStamp` (kab hua).
- **Line 9**: `addEventListener` se event attach kiya. `handleClick` function reference diya (bina parentheses!).
- **Line 10**: Dusra listener — dono chalenge. Event listener add kar sakte ho unlimited.

### Intermediate Example: Form Validation with Real-time Feedback

```javascript
let form = document.querySelector("#signupForm");      // 1
let nameInput = document.querySelector("#name");       // 2
let emailInput = document.querySelector("#email");
let passwordInput = document.querySelector("#password");
let nameError = document.querySelector("#nameError");
let emailError = document.querySelector("#emailError");
let passwordError = document.querySelector("#passwordError");

// Real-time validation on input (har key press pe)
nameInput.addEventListener("input", function(e) {      // 3
    let value = e.target.value;
    
    if (value.length < 2) {
        nameError.textContent = "❌ Name must be at least 2 characters";
        nameError.style.color = "red";
    } else {
        nameError.textContent = "✅ Looks good!";
        nameError.style.color = "green";
    }
});

// Blur event — jab focus chhode tab validate karo
emailInput.addEventListener("blur", function(e) {       // 4
    let email = e.target.value;
    
    if (!email.includes("@") || !email.includes(".")) {
        emailError.textContent = "❌ Please enter a valid email";
    } else {
        emailError.textContent = "✅ Valid email";
    }
});

// Keydown — keyboard shortcuts
passwordInput.addEventListener("keydown", function(e) { // 5
    // Show password requirements as user types
    let pwd = e.target.value + e.key;
    
    if (pwd.length >= 8) {
        document.querySelector("#req-length").style.color = "green";
    }
    if (/[A-Z]/.test(pwd)) {
        document.querySelector("#req-uppercase").style.color = "green";
    }
    if (/[0-9]/.test(pwd)) {
        document.querySelector("#req-number").style.color = "green";
    }
});

// Form submit
form.addEventListener("submit", function(e) {          // 6
    e.preventDefault();                                 // 7 — page reload nahi hoga
    
    let name = nameInput.value.trim();
    let email = emailInput.value.trim();
    let password = passwordInput.value.trim();
    
    if (!name || !email || !password) {
        alert("❌ Please fill all fields");
        return;
    }
    
    if (password.length < 6) {
        alert("❌ Password too short");
        return;
    }
    
    console.log("✅ Form submitted:", { name, email });
    // Form submit karne ka code yahan aayega (API call)
});
```

**Line-by-line explanation:**
- **Line 1-2**: Form aur input elements ko select kiya.
- **Line 3**: `input` event — har baar jab user kuch type kare tab trigger hota hai. Real-time validation ke liye perfect.
- **Line 4**: `blur` event — jab user input field se focus hatae tab trigger hota hai. Email validation ke liye use kiya.
- **Line 5**: `keydown` event — jab bhi key press hoti hai. Password requirements check kar rahe hain real-time.
- **Line 6**: `submit` event — form submit hone pe trigger hota hai.
- **Line 7**: `e.preventDefault()` — form ka default behavior (page reload) rokta hai.

### Real World Example: Event Delegation for Dynamic List

```javascript
// Problem: Dynamic items pe events lagana
// ❌ Galat Tareeka — har item pe alag listener
function wrongWay() {
    let items = document.querySelectorAll(".todo-item");
    items.forEach(item => {
        item.addEventListener("click", () => {
            console.log("Clicked:", item.textContent);
        });
    });
    // Problem: Naye items add honge to unke liye listener nahi hoga!
}

// ✅ Sahi Tareeka — Event Delegation
let todoList = document.querySelector("#todoList");      // 1

todoList.addEventListener("click", function(e) {         // 2
    let target = e.target;                               // 3
    
    // Check: Kis type ka click hua?
    if (target.classList.contains("delete-btn")) {        // 4
        let item = target.closest(".todo-item");          // 5
        if (item) {
            item.remove();
            console.log("🗑️ Deleted:", item.dataset.id);
            updateCount();
        }
    }
    
    if (target.classList.contains("checkbox")) {          // 6
        let item = target.closest(".todo-item");
        if (item) {
            item.classList.toggle("completed");
            console.log("✅ Toggled:", item.dataset.id);
        }
    }
    
    if (target.classList.contains("edit-btn")) {          // 7
        let item = target.closest(".todo-item");
        let textEl = item.querySelector(".todo-text");
        let newText = prompt("Edit task:", textEl.textContent);
        if (newText) {
            textEl.textContent = newText;
            console.log("✏️ Edited:", item.dataset.id);
        }
    }
});

// Event Bubbling Example
document.querySelector("#outer").addEventListener("click", function(e) {  // 8
    console.log("Outer div clicked");
    // e.stopPropagation(); // — isko uncomment karo to body tak nahi jayega
});

document.querySelector("#inner").addEventListener("click", function(e) {  // 9
    console.log("Inner div clicked");
    e.stopPropagation(); // Sirf inner wala chalega, outer nahi
});

// --- Mouse Events ---
let box = document.querySelector("#dragBox");            // 10

box.addEventListener("mousedown", startDrag);            // 11
document.addEventListener("mousemove", duringDrag);      // 12
document.addEventListener("mouseup", endDrag);           // 13

let isDragging = false;
let offsetX, offsetY;

function startDrag(e) {
    isDragging = true;
    offsetX = e.offsetX;
    offsetY = e.offsetY;
    box.style.cursor = "grabbing";
}

function duringDrag(e) {
    if (!isDragging) return;
    
    let rect = box.parentElement.getBoundingClientRect();
    let x = e.clientX - rect.left - offsetX;
    let y = e.clientY - rect.top - offsetY;
    
    // Boundary check
    x = Math.max(0, Math.min(x, rect.width - box.offsetWidth));
    y = Math.max(0, Math.min(y, rect.height - box.offsetHeight));
    
    box.style.left = x + "px";
    box.style.top = y + "px";
}

function endDrag() {
    isDragging = false;
    box.style.cursor = "grab";
}
```

**Line-by-line explanation:**
- **Line 1**: List ka parent element select kiya.
- **Line 2**: Parent pe ek hi listener laga diya — Event Delegation!
- **Line 3**: `e.target` — woh actual element jispe click hua.
- **Line 4-7**: `classList.contains` se check karte hain ki konsa button click hua. `closest()` se parent `.todo-item` tak jaate hain.
- **Line 8-9**: Bubbling demo — inner click karo to outer bhi trigger hota hai. `stopPropagation()` se rok sakte ho.
- **Line 10-13**: Mouse events — `mousedown`, `mousemove`, `mouseup` se drag & drop implement kiya.

### Window Events

```javascript
// Page load events
window.addEventListener("DOMContentLoaded", function() {  // 1
    console.log("✅ DOM ready — HTML parsed");
    // Safe to manipulate DOM here
});

window.addEventListener("load", function() {              // 2
    console.log("✅ Fully loaded — images, CSS included");
});

// Resize event — debounce karo performance ke liye
let resizeTimeout;
window.addEventListener("resize", function() {            // 3
    clearTimeout(resizeTimeout);
    resizeTimeout = setTimeout(() => {
        console.log("📐 Window resized to:", window.innerWidth, "x", window.innerHeight);
    }, 250);
});

// Scroll event — throttle karo
let lastScrollTime = 0;
window.addEventListener("scroll", function() {            // 4
    let now = Date.now();
    if (now - lastScrollTime >= 100) {  // 100ms throttle
        lastScrollTime = now;
        console.log("📜 Scrolled to:", window.scrollY);
    }
});

// Beforeunload — unsaved changes ka warning
let hasUnsavedChanges = true;
window.addEventListener("beforeunload", function(e) {     // 5
    if (hasUnsavedChanges) {
        e.preventDefault();
        e.returnValue = "";  // Browser apna default message dikhayega
    }
});
```

**Line-by-line explanation:**
- **Line 1**: `DOMContentLoaded` — HTML parse hote hi fire hota hai. CSS/images ka wait nahi karta.
- **Line 2**: `load` — sab kuch load hone ke baad fire hota hai (images, stylesheets).
- **Line 3**: `resize` event — debounce kiya hai taki baar-baar na chale.
- **Line 4**: `scroll` event — throttle kiya hai. Har 100ms mein maximum ek baar.
- **Line 5**: `beforeunload` — user page close/refresh kare tab warning dikhata hai.

## Memory Diagram

### Event Bubbling & Capturing

```
Capturing Phase (down):
    window
      │
    document
      │
    <html>
      │
    <body>
      │
    <div id="outer">   ← click here
      │
    <div id="inner">   ← click here
      │
Target Phase:
    <button id="btn">  ← actual click

Bubbling Phase (up):
    <button> → <div id="inner"> → <div id="outer"> → <body> → <html> → document → window
```

### Event Listener Memory

```
let btn = document.getElementById("btn");
btn.addEventListener("click", handler);

Memory:
┌──────────────────────────────────┐
│ btn element                      │
│   ┌─────────────────────────┐    │
│   │ Event Listeners:        │    │
│   │ click → [handler]       │    │
│   └─────────────────────────┘    │
└──────────────────────────────────┘

When btn.remove() is called WITHOUT
removeEventListener → MEMORY LEAK!
The handler still exists in memory
even though the element is gone.
```

## Common Beginner Mistakes

### Mistake 1: Function call instead of reference

```javascript
// ❌ Galat — immediately call ho gaya!
btn.addEventListener("click", doSomething());  // doSomething pehle hi chal gaya

// ✅ Sahi — function reference do
btn.addEventListener("click", doSomething);  // bina parentheses
btn.addEventListener("click", () => doSomething());  // ya arrow function
```

### Mistake 2: Arrow function aur `this`

```javascript
// ❌ Arrow function — this bahar ka scope leta hai
btn.addEventListener("click", () => {
    console.log(this); // window/undefined, NOT btn
});

// ✅ Regular function — this = element
btn.addEventListener("click", function() {
    console.log(this); // btn element
});
```

### Mistake 3: RemoveEventListener with anonymous function

```javascript
// ❌ Galat — remove nahi hoga!
btn.addEventListener("click", function() { console.log("Hi"); });
btn.removeEventListener("click", function() { console.log("Hi"); });
// Dono alag functions hain! Remove nahi hoga.

// ✅ Sahi — named function do
function handler() { console.log("Hi"); }
btn.addEventListener("click", handler);
btn.removeEventListener("click", handler); // Same reference — remove ho jayega!
```

### Mistake 4: PreventDefault bhoolna on form submit

```javascript
// ❌ Galat — page reload ho jayega
form.addEventListener("submit", function() {
    console.log("Submitted");
});

// ✅ Sahi — preventDefault karo
form.addEventListener("submit", function(e) {
    e.preventDefault();
    console.log("Submitted");
});
```

## Behind The Scenes

### How Browser Handles Events

```
1. User clicks button
        │
2. Browser detects click (OS level)
        │
3. Browser creates event object
        │
4. Capturing phase (window → target)
        │
5. Target phase (listeners on element)
        │
6. Bubbling phase (target → window)
        │
7. Event object destroyed
```

### Event Loop Integration

```
Events are MACROTASKS in the event loop.

1. Call stack empty
2. Event occurs (user clicks)
3. Callback goes to macrotask queue
4. Event loop picks it up
5. Handler executes
6. Any microtasks (Promise.then) from handler
   execute before next macrotask

This is why setTimeout(0) is different from
real user clicks — setTimeout goes to queue,
but click events have higher priority.
```

## Interview Questions

### Theory Questions
1. Event bubbling aur capturing mein kya difference hai?
2. `event.preventDefault()` aur `event.stopPropagation()` mein kya difference hai?
3. Event delegation kya hai? Kab use karte hain?
4. `addEventListener` aur `onclick` mein kya difference hai?
5. `e.target` aur `e.currentTarget` mein kya difference hai?

### Output Prediction Questions

```javascript
// Q1:
<div id="parent">
    <button id="child">Click</button>
</div>
parent.addEventListener("click", () => console.log("Parent"));
child.addEventListener("click", () => console.log("Child"));
// Child click karne par output?

// Q2:
btn.addEventListener("click", () => console.log(1));
btn.addEventListener("click", () => console.log(2));
// Dono chalenge? Order kya hoga?

// Q3:
form.addEventListener("submit", (e) => {
    e.preventDefault();
    console.log("Submitted");
});
// Submit button click → kya hoga?

// Q4:
function handler() { console.log("Clicked"); }
btn.addEventListener("click", handler);
btn.removeEventListener("click", handler);
btn.click(); // Kya hoga?
```

### Scenario Questions
1. Ek table hai jisme 100 rows hain. Har row pe click event lagana hai. Best approach kya hogi?

2. Ek custom dropdown banao jo click toggle kare, but bahar click kare to close ho jaye. Kaise implement karoge?

## Summary

### Key Points 📝

- **addEventListener** — Recommended way, multiple handlers possible
- **removeEventListener** — Cleanup zaroori hai, memory leak se bachne ke liye
- **Event Object** — `e.target`, `e.type`, `e.preventDefault()`, `e.stopPropagation()`
- **Bubbling** — Event upar jaata hai (child → parent → body → document → window)
- **Capturing** — Event neeche aata hai (window → target) — rarely used
- **Delegation** — Parent pe ek listener, children ke events handle karo
- **Performance** — Scroll/resize events ko debounce/throttle karo
- **Memory** — Element remove karte waqt listener bhi remove karo

### Event Types Quick Reference

| Event | Trigger | Common Use |
|-------|---------|------------|
| `click` | Mouse click | Buttons, links |
| `dblclick` | Double click | Text selection, edit |
| `mouseenter` | Hover start | Tooltips, hover effects |
| `mouseleave` | Hover end | Hide tooltips |
| `mousedown/up` | Mouse press/release | Drag & drop |
| `keydown/up` | Key press | Keyboard shortcuts |
| `input` | Value change | Real-time validation |
| `change` | Value finalized | Dropdowns, checkboxes |
| `submit` | Form submit | Form handling |
| `focus/blur` | Focus gain/lose | Validation |
| `scroll` | Scroll | Infinite scroll |
| `resize` | Window resize | Responsive adjustments |
| `load/DOMContentLoaded` | Page load | Initialization |
| `drag/drop` | Drag & drop | File upload |

---

# Practice Questions

### Easy Question 1
Ek button banao HTML mein. Click karne par console mein "Button clicked!" print karo aur button ka text "Clicked!" mein change karo. `addEventListener` use karo.

### Easy Question 2
Ek input field banao aur ek `p` tag. User input field mein kuch bhi type kare to `p` tag mein wohi text real-time display ho (keyup ya input event use karo).

### Medium Question 1
Ek list banao with 3 items. Har item ke paas delete button hai. Event delegation use karo — parent `ul` pe ek hi listener lagao aur delete functionality implement karo.

### Hard Question 1
Ek **Drag & Drop File Upload** component banao:
1. Ek drop zone div banao (dashed border wala)
2. `dragover` event — zone ka background highlight karo
3. `dragleave` event — highlight hatao
4. `drop` event — files ka info display karo (name, size, type)
5. Files ko `FormData` mein append karke console mein log karo (simulate upload)
6. Agar user ne file nahi drop ki to `click` event se file dialog open karo

---

**Next Chapter: Asynchronous JavaScript** → setTimeout, setInterval, callbacks, aur async programming.