# 26 - Event Loop

## Why This Topic Matters

Event Loop is the **heart** of JavaScript's asynchronous model. It's the mechanism that allows JavaScript — a single-threaded language — to handle thousands of operations without blocking. Understanding the event loop separates **junior from senior developers**. Every major tech interview includes event loop questions.

Real-world use cases:
- **Why setTimeout(0) behaves differently**
- **Why Promise.then runs before setTimeout**
- **How async/await actually works internally**
- **Performance debugging** — why is my app slow?
- **Rendering performance** — 60fps animations

## Real World Analogy

Socho tum ek **chai wala thela** chala rahe ho ☕

- **Call Stack** = Aap khud — ek time mein ek hi kaam kar sakte ho (chai banana)
- **Web APIs** = Tumhara helper jo alag tasks handle karta hai (payment lena, package karna)
- **Callback Queue (Task Queue)** = Waiting line — jo log chai ke liye wait kar rahe hain
- **Microtask Queue** = VIP line — jo log pehle serve hote hain (promises/callbacks)
- **Event Loop** = Thela ka supervisor — continuously check karta hai "Aap free ho? Queue mein koi hai?"

### The Problem
```
Aap (Call Stack): Chai bana rahe ho ☕
Helper (Web API): Paisa le raha hai 💵

Jab helper kaam khatam karta hai:
→ Callback (task) = "Ye lo paisa" → Queue mein jaata hai
→ Event Loop check karta hai: "Aap free ho?"
→ Queue se utha kar aapko deta hai
```

## Theory (Hinglish)

### Event Loop Kya Hai?

Event Loop ek **infinite loop** hai jo continuously check karta hai:
1. "Kya Call Stack empty hai?"
2. "Kya Microtask Queue mein kuch hai?"
3. "Kya Callback Queue (Macrotask Queue) mein kuch hai?"

### Components

```
┌─────────────────────────────────────────────────────┐
│                   JAVASCRIPT ENGINE                 │
│  ┌──────────────┐    ┌──────────────────────────┐   │
│  │ Call Stack   │    │     Heap (Memory)        │   │
│  │ (LIFO)       │    │                          │   │
│  └──────────────┘    └──────────────────────────┘   │
│           │                                          │
└───────────┼──────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────┐
│               WEB APIs (Browser)                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ setTimeout│ │  fetch   │ │   DOM    │            │
│  └──────────┘ └──────────┘ └──────────┘            │
└─────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────┐
│              TASK QUEUES                            │
│  ┌──────────────────────┐ ┌──────────────────────┐  │
│  │  MICROTASK QUEUE     │ │  MACROTASK QUEUE      │  │
│  │  (Promise callbacks) │ │  (setTimeout, click)  │  │
│  │  (Higher Priority)   │ │  (Lower Priority)     │  │
│  └──────────────────────┘ └──────────────────────┘  │
│           ▲                            ▲            │
└───────────┼────────────────────────────┼────────────┘
            │                            │
            └─────────── EVENT LOOP ─────┘
                        (Checks both queues in order)
```

### Execution Order — The Golden Rule

```
1. ALL Synchronous code (Call Stack)
2. ALL Microtasks (Promise.then, catch, finally, queueMicrotask)
3. ONE Macrotask (setTimeout, setInterval, I/O)
4. UI Rendering (if needed)
5. Go back to step 2
```

## Syntax

```javascript
// QueueMicrotask — manually add to microtask queue
queueMicrotask(() => {
    console.log("This runs before any macrotask");
});

// Visualize event loop order
console.log("1 - Sync");
setTimeout(() => console.log("2 - Macrotask"), 0);
Promise.resolve().then(() => console.log("3 - Microtask"));
console.log("4 - Sync");
// Output: 1, 4, 3, 2
```

## Code Examples

### Basic Example: Event Loop Order

```javascript
console.log("🟢 A - Sync start");                           // 1

// Macrotask
setTimeout(() => {                                            // 2
    console.log("🔴 B - setTimeout (Macrotask)");
}, 0);

// Microtask
Promise.resolve().then(() => {                                // 3
    console.log("🟡 C - Promise.then (Microtask)");
});

// Another microtask
Promise.resolve().then(() => {                                // 4
    console.log("🟡 D - Another Promise (Microtask)");
});

// Another macrotask
setTimeout(() => {                                            // 5
    console.log("🔴 E - Second setTimeout (Macrotask)");
}, 0);

console.log("🟢 F - Sync end");                              // 6

// ====== PREDICT THE OUTPUT ======
// A, F, C, D, B, E
// NOT: A, B, C, D, E, F (common mistake!)
```

**Line-by-line explanation:**
- **Line 1**: Synchronous code — immediately executes. Output: "A"
- **Line 2**: `setTimeout(cb, 0)` — callback goes to **Macrotask Queue** (even with 0ms delay!)
- **Line 3**: `Promise.resolve().then()` — callback goes to **Microtask Queue**
- **Line 4**: Another microtask — same queue, runs in FIFO order
- **Line 5**: Another macrotask — macrotask queue mein line lagti hai
- **Line 6**: Synchronous — immediately executes. Output: "F"

### Intermediate Example: Nested Queues

```javascript
console.log("1 - Start");                                     // 1

setTimeout(() => {                                             // 2
    console.log("2 - setTimeout 1");
    
    Promise.resolve().then(() => {                             // 3
        console.log("3 - Microtask INSIDE setTimeout");
    });
}, 0);

Promise.resolve().then(() => {                                 // 4
    console.log("4 - Promise 1");
    
    setTimeout(() => {                                         // 5
        console.log("5 - setTimeout INSIDE Promise");
    }, 0);
});

Promise.resolve().then(() => {                                 // 6
    console.log("6 - Promise 2");
});

console.log("7 - End");                                        // 7

/*
Execution Flow:
┌─────────────────────────────────────────────────────┐
│ Step 1: Sync code executes                          │
│   1 - Start                                         │
│   7 - End                                           │
├─────────────────────────────────────────────────────┤
│ Step 2: Event loop checks MICROTASK queue           │
│   4 - Promise 1                                     │
│      ↓ setTimeout(5) added to MACROTASK queue       │
│   6 - Promise 2                                     │
├─────────────────────────────────────────────────────┤
│ Step 3: Event loop takes ONE MACROTASK              │
│   2 - setTimeout 1                                   │
│      ↓ Promise(3) added to MICROTASK queue          │
├─────────────────────────────────────────────────────┤
│ Step 4: MICROTASK queue cleared FIRST               │
│   3 - Microtask INSIDE setTimeout                   │
├─────────────────────────────────────────────────────┤
│ Step 5: Next MACROTASK from queue                   │
│   5 - setTimeout INSIDE Promise                     │
└─────────────────────────────────────────────────────┘

Output: 1, 7, 4, 6, 2, 3, 5
*/
```

**Line-by-line explanation:**
- **Line 1**: Sync — immediate
- **Line 2**: Macrotask queue mein setTimeout callback daala
- **Line 3**: Yeh Promise tab tak queue mein nahi jayega jab tak setTimeout execute nahi hota
- **Line 4-6**: All Promises go to microtask queue, execute BEFORE setTimeout
- **Line 7**: Sync — immediate

### Real World Example: UI Rendering & Performance

```javascript
// ====== Scenario 1: Blocking the Event Loop ======

function blockEventLoop(ms) {                               // 1
    const start = performance.now();
    while (performance.now() - start < ms) {
        // Busy waiting — blocks EVERYTHING!
        // No Promise callbacks
        // No setTimeout callbacks
        // No UI rendering
        // No click handlers
    }
}

console.log("🔄 Blocking event loop for 3 seconds...");
blockEventLoop(3000);  // App FREEZES for 3 seconds!       // 2
console.log("✅ Unblocked!");

// ====== Scenario 2: Async Yielding (Good) ======

function yieldToEventLoop() {                               // 3
    return new Promise(resolve => {
        setTimeout(resolve, 0);  // Let other tasks run
    });
}

async function processLargeArray(items) {                   // 4
    const BATCH_SIZE = 1000;
    let result = [];
    
    for (let i = 0; i < items.length; i += BATCH_SIZE) {
        // Process batch synchronously
        const batch = items.slice(i, i + BATCH_SIZE);
        batch.forEach(item => result.push(item * 2));
        
        console.log(`📦 Processed batch ${i/BATCH_SIZE + 1}`);
        
        // Yield to event loop every batch
        await yieldToEventLoop();                           // 5
    }
    
    return result;
}

// This keeps the UI responsive!
const bigArray = Array.from({ length: 100000 }, (_, i) => i);
processLargeArray(bigArray).then(result => {
    console.log(`✅ Processed ${result.length} items`);
});

// ====== Scenario 3: requestAnimationFrame ======

function smoothAnimation() {                                // 6
    let position = 0;
    let div = document.getElementById("animated");
    
    function frame(timestamp) {
        position += 2;
        if (div) {
            div.style.transform = `translateX(${position}px)`;
        }
        
        if (position < 500) {
            requestAnimationFrame(frame);  // Next repaint ke pehle
        }
    }
    
    requestAnimationFrame(frame);
}

// requestAnimationFrame runs BEFORE repaint,
// AFTER all microtasks but BEFORE next macrotask

// ====== Scenario 4: Understanding Microtask Starvation ======

function microtaskStarvation() {                             // 7
    function loop() {
        queueMicrotask(() => {                               // 8
            console.log("🔄 Microtask loop...");
            loop();  // Keep adding microtasks
        });
    }
    
    loop();
    
    // This setTimeout NEVER executes — starved!
    setTimeout(() => {
        console.log("⏰ This never runs! (starved)");
    }, 1000);
}

// ⚠️ Uncomment at your own risk!
// microtaskStarvation(); // Never call this — infinite loop!

// ====== Scenario 5: Event Loop with async/await ======

async function asyncEventLoopDemo() {                       // 9
    console.log("A - async function start");
    
    await Promise.resolve();  // ← Microtask!               // 10
    console.log("C - After await (microtask)");
    
    await new Promise(resolve => setTimeout(resolve, 0));    // 11
    console.log("E - After setTimeout await (macrotask)");
}

console.log("B - Before async call");
asyncEventLoopDemo();
console.log("D - After async call (sync)");

// Output: A, B, D, C, E
// (A because async body runs sync until first await)
```

**Line-by-line explanation:**
- **Line 1-2**: Synchronous blocking — event loop freeze. No callbacks, no rendering.
- **Line 3-5**: Async yielding — har batch ke baad event loop ko breathe karne deta hai.
- **Line 6**: `requestAnimationFrame` — browser repaint se pehle execute hota hai.
- **Line 7-8**: Microtask starvation — agar microtask queue continuously add karte rahe to macrotasks kabhi execute nahi hote.
- **Line 9-11**: `async/await` internally Promises use karta hai — microtasks trigger hoti hain.

## Memory Diagram

### Event Loop Execution Cycle

```
One Complete Event Loop Cycle:
┌────────────────────────────────────────────────────────────┐
│ 1. Call Stack empty? (Is any function currently running?)  │
│    │                                                       │
│    YES ──► 2. Microtask Queue empty?                      │
│              │                                             │
│              NO ──► Clear ALL microtasks (FIFO)          │
│              │     Go back to step 1                      │
│              │                                             │
│              YES ──► 3. Take ONE macrotask from queue      │
│                      Execute it completely                │
│                      │                                     │
│                      4. UI RENDER (if needed)              │
│                      │                                     │
│                      5. Go back to step 1                  │
│                                                           │
│    NO ──► Continue executing current function             │
│           (Keep call stack busy)                          │
└────────────────────────────────────────────────────────────┘
```

### Queue Priority Visualization

```
Priority: HIGH
    │
    ▼
┌─────────────────────────┐
│   MICROTASK QUEUE       │ ← ALL microtasks cleared per cycle
│   - Promise.then()      │
│   - queueMicrotask()    │
│   - MutationObserver    │
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│   RENDERING             │ ← Browser repaint (if scheduled)
│   - requestAnimationFrame│
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│   MACROTASK QUEUE       │ ← Only ONE per cycle
│   - setTimeout/setInterval│
│   - DOM events (click)  │
│   - I/O (fetch)         │
└─────────────────────────┘

Priority: LOW
```

## Common Beginner Mistakes

### Mistake 1: Assuming setTimeout(0) is instant

```javascript
// ❌ Galat assumption
setTimeout(() => console.log("Done!"), 0);
// "Yeh immediately run karega"

// ✅ Reality
// Callback goes to MACROTASK queue
// Runs only after ALL sync code AND ALL microtasks are done
```

### Mistake 2: Not understanding async/await and event loop

```javascript
async function test() {
    console.log("1");
    await Promise.resolve();
    console.log("2");
}

console.log("3");
test();
console.log("4");

// ❌ Students think: 1, 3, 4, 2 (wrong order assumption)
// ✅ Actually: 3, 1, 4, 2
// Because async function starts SYNC until first await!
```

### Mistake 3: Forgetting that Promise is microtask

```javascript
setTimeout(() => console.log("1"), 0);
Promise.resolve().then(() => console.log("2"));

// Output: 2, 1 (Promise microtask runs BEFORE setTimeout macrotask)
// Even though setTimeout was written first!
```

### Mistake 4: CPU-intensive tasks blocking the loop

```javascript
// ❌ This blocks everything
function heavyComputation() {
    for (let i = 0; i < 1000000000; i++) {
        // Million operations — UI freezes!
    }
}

// ✅ Break into chunks with yielding
async function chunkedComputation() {
    for (let i = 0; i < 1000; i++) {
        // Process chunk
        await new Promise(r => setTimeout(r, 0)); // Yield
    }
}
```

## Behind The Scenes

### V8 + Browser Event Loop

```
1. V8 Engine executes JavaScript
   - Single thread
   - One call stack
   - Synchronous by default

2. When async operation encounters:
   setTimeout → Timer started by browser (not V8)
   fetch → HTTP request by browser (not V8)
   DOM event → Browser event system

3. When async operation completes:
   Browser puts callback in appropriate queue
   Microtask queue (Promise callbacks)
   Macrotask queue (setTimeout, DOM events)

4. Event Loop runs continuously:
   Check call stack
   Check microtask queue (clear ALL)
   Take one macrotask
   Render if needed
   Repeat
```

### Node.js Event Loop vs Browser

```
Node.js Event Loop Phases (different from browser):
1. timers — setTimeout, setInterval callbacks
2. I/O callbacks — fs, network operations
3. idle, prepare — internal
4. poll — retrieve new I/O events
5. check — setImmediate callbacks
6. close callbacks — socket.on('close', ...)

Microtask queue is checked BETWEEN each phase!
```

## Interview Questions

### Theory Questions
1. Event loop kya hai? Iske components kya hain?
2. Microtask aur Macrotask mein kya difference hai?
3. `setTimeout(cb, 0)` aur `Promise.resolve().then(cb)` mein kya difference hai?
4. `requestAnimationFrame` kab execute hota hai?
5. Microtask starvation kya hota hai? Kaise avoid karein?

### Output Prediction Questions

```javascript
// Q1:
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");

// Q2:
Promise.resolve().then(() => console.log("1"));
setTimeout(() => console.log("2"), 0);
queueMicrotask(() => console.log("3"));
console.log("4");

// Q3:
console.log("Start");
setTimeout(() => {
    console.log("Timeout 1");
    Promise.resolve().then(() => console.log("Promise inside timeout"));
}, 0);
Promise.resolve().then(() => console.log("Promise 1"));
setTimeout(() => console.log("Timeout 2"), 0);
console.log("End");

// Q4:
async function foo() {
    console.log("A");
    await null;
    console.log("B");
}
console.log("C");
foo();
console.log("D");
```

### Scenario Questions
1. Ek heavy computation function hai jo UI ko freeze karta hai. Use chunk karke responsive kaise banayenge? (Event loop yielding)

2. Agar aap continuously microtasks add karte rahe to kya hoga? Is situation ko "starvation" kyun kehte hain?

## Summary

### Key Points 📝

- **JavaScript single-threaded** — ek time mein ek kaam
- **Call Stack** — currently executing function
- **Web APIs** — browser provides async capabilities (timers, fetch, DOM)
- **Microtask Queue** — Promise.then, queueMicrotask (HIGH priority)
- **Macrotask Queue** — setTimeout, setInterval, DOM events (LOW priority)
- **Event Loop** — continuously checks stacks and queues
- **Execution Order**: Sync → ALL Microtasks → ONE Macrotask → Render → Repeat
- **Rendering** happens between macrotasks (but not every cycle)
- **requestAnimationFrame** runs before render, after microtasks
- **Starvation** — microtasks continuously added prevent macrotasks from running

### Event Loop Cheatsheet

```javascript
// Priority Order
1. Sync Code (call stack)
2. Microtasks (Promise callbacks)
3. requestAnimationFrame (before render)
4. Browser Render (paint)
5. Macrotask (one setTimeout/setInterval/I/O)
6. Back to step 2

// Key insight: await = Promise.resolve() + .then()
// So await makes the rest of the function a microtask!
```

---

# Practice Questions

### Easy Question 1
Is code ka output predict karo:
```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```

### Easy Question 2
Nested setTimeout aur Promise ka output predict karo:
```javascript
setTimeout(() => console.log("A"), 0);
Promise.resolve().then(() => {
    console.log("B");
    setTimeout(() => console.log("C"), 0);
});
setTimeout(() => console.log("D"), 0);
```

### Medium Question 1
Ek **custom scheduler** banao jo event loop ko simulate kare. Microtask aur Macrotask queues manage kare.

### Hard Question 1
Ek **progressive image loader** banao:
1. 100 images hain jo load karni hain
2. Har batch mein 5 images load karo
3. Har batch ke baad event loop ko yield karo (UI update ke liye)
4. Progress bar show karo
5. Blocking se bacho — browser responsive rahe

(Hint: Use `requestAnimationFrame` ya `setTimeout` to yield)

---

**Next Chapter: LocalStorage and SessionStorage** → Browser storage mechanisms for persisting data.