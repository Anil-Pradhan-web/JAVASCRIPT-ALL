# 18 - Asynchronous JavaScript

## Why This Topic Matters

JavaScript is **single-threaded** — ek time mein ek hi kaam kar sakta hai. But the real world is asynchronous — API calls take time, files take time to read, timers need to wait. Without async JS, your website would **freeze** every time it waits for something.

Real-world use cases:
- **API Calls**: Fetching data from server (takes 100ms-2s)
- **File Uploads**: Uploading images takes time
- **Timers**: setTimeout, setInterval
- **User Events**: Click, scroll, type — we don't know when
- **Database Queries**: Reading from database is slow
- **Animations**: requestAnimationFrame for smooth 60fps

## Real World Analogy

Socho tum ek **restaurant** mein khana order kar rahe ho 🍕

### ❌ Synchronous (Blocking)
```
Tum → Counter → Order diya → Khana bane tak wait kiya
     → Khana mila → Table tak gaya → Khana khaya
     
PROBLEM: Jab tak khana nahi aata, tum kuch aur nahi kar sakte!
         Phone nahi dekh sakte, friend se baat nahi kar sakte.
```

### ✅ Asynchronous (Non-blocking)
```
Tum → Order diya → Number diya → Wait karte hue:
     ✓ Phone dekh liya
     ✓ Friend se baat ki  
     ✓ Aur snacks kha liye
     ↓
"Order #42 ready!" → Apna number dikhaya → Khana mila

FAYDA: Wait time mein kuch aur kaam kar sakte ho!
```

## Theory (Hinglish)

### Synchronous vs Asynchronous

```javascript
// Synchronous — line by line execution
console.log("Step 1");   // Pehle yeh
console.log("Step 2");   // Phir yeh
console.log("Step 3");   // Phir yeh
// Output: Step 1, Step 2, Step 3 (Order guaranteed)

// Asynchronous — setTimeout ka callback baad mein chalega
console.log("Step 1");
setTimeout(() => console.log("Step 2"), 2000);  // 2 sec baad chalega
console.log("Step 3");
// Output: Step 1, Step 3, Step 2 (Step 2 wait nahi karta!)
```

### The Problem — Blocking Code

```javascript
// ❌ Yeh pura browser freeze kar dega!
function blockThread() {
    let start = Date.now();
    while (Date.now() - start < 5000) {
        // 5 seconds tak kuch nahi hoga!
        // Browser frozen — can't click, scroll, nothing!
    }
    console.log("5 seconds done!");
}

console.log("Start");
blockThread();  // Browser freeze ho gaya!
console.log("This will only print after 5 sec");
// User is watching a frozen screen 😡
```

### The Solution — Asynchronous Callbacks

```javascript
// ✅ Yeh browser ko FREEZE nahi karega
console.log("Start");

setTimeout(() => {
    console.log("5 seconds done!");
}, 5000);  // Timer start hua → code aage badh gaya

console.log("End - Browser is still responsive!");
// User can still click, scroll, type during those 5 seconds!
```

### JavaScript Async Mechanisms

1. **Callbacks** (Old way) — Function ko function mein pass karo
2. **Promises** (ES6) — .then() .catch() pattern
3. **Async/Await** (ES8) — Synchronous-looking async code

## Syntax

```javascript
// ====== setTimeout ======
setTimeout(callback, delay);           // delay in milliseconds
let id = setTimeout(fn, 1000);         // Returns timer ID
clearTimeout(id);                      // Cancel before execution

// ====== setInterval ======
setInterval(callback, interval);       // Har interval pe repeat
let id = setInterval(fn, 1000);        // Returns interval ID
clearInterval(id);                     // Stop repeating

// ====== Callback Pattern ======
function doAsyncWork(callback) {
    setTimeout(() => {
        callback("Done!");
    }, 1000);
}
```

## Code Examples

### Basic Example: setTimeout & setInterval

```javascript
// === setTimeout — ek baar delay ke baad execute ===

console.log("🕐 Timer starting...");                    // 1

let timerId = setTimeout(() => {                         // 2
    console.log("⏰ 2 seconds have passed!");             // 3
    console.log("This runs ONCE after delay");
}, 2000);  // 2000ms = 2 seconds

console.log("📝 This prints immediately");               // 4
console.log("📝 Timer is counting in background");

// Cancel timer before it executes
clearTimeout(timerId);  // ← isko uncomment karo to timer kabhi fire nahi karega

// === setInterval — har interval mein repeat ===

let count = 0;                                            // 5
let intervalId = setInterval(() => {                      // 6
    count++;                                               // 7
    console.log(`⏱️ Tick #${count}`);
    
    if (count >= 5) {                                      // 8
        console.log("🛑 Stopping interval!");
        clearInterval(intervalId);                         // 9
    }
}, 1000);  // Har 1 second

// === setTimeout with 0ms delay ===
console.log("\n=== setTimeout(0) Demo ===");              // 10
console.log("A");
setTimeout(() => console.log("B"), 0);  // Even with 0 delay!
console.log("C");
// Output: A, C, B  (B hamesha baad mein aayega!)
```

**Line-by-line explanation:**
- **Line 1**: "Timer starting" print hoga immediately.
- **Line 2**: `setTimeout` — do kaam karta hai: (1) timer start karta hai, (2) code aage badhata hai. Returns ek timer ID.
- **Line 3**: Yeh code 2 seconds BAAD execute hoga, immediately nahi.
- **Line 4**: Yeh immediately execute hoga. `setTimeout` ne code BLOCK nahi kiya!
- **Line 5-9**: `setInterval` har 1 second mein callback chalata hai. `clearInterval` se rok sakte hain.
- **Line 10**: `setTimeout(fn, 0)` — 0ms delay hone ke bawajood callback baad mein chalega (event loop ki wajah se).

### Intermediate Example: Callback Pattern & Callback Hell

```javascript
// === Callback Pattern ===

function simulateAPI(url, callback) {                    // 1
    console.log(`🌐 Fetching: ${url}...`);
    
    setTimeout(() => {                                     // 2
        let data = {                                       // 3
            status: 200,
            data: { id: 1, name: "Anil", role: "Developer" }
        };
        
        console.log(`✅ Response received from ${url}`);
        callback(null, data);  // Success — error = null   // 4
    }, 2000);  // 2 second API delay
}

function simulateErrorAPI(url, callback) {                 // 5
    console.log(`🌐 Fetching: ${url}...`);
    
    setTimeout(() => {
        // Simulate error
        callback(new Error("500 Internal Server Error"), null);  // 6
    }, 1000);
}

// Using callbacks
simulateAPI("/api/user", (error, data) => {                // 7
    if (error) {
        console.error("❌ Error:", error.message);
        return;
    }
    console.log("👤 User:", data.data.name);
});

// === CALLBACK HELL (Pyramid of Doom) ===
// Yeh hai JAB DARD hota hai callbacks mein:

function fetchUser(userId, callback) {                     // 8
    setTimeout(() => {
        callback({ id: userId, name: "Anil" });
    }, 1000);
}

function fetchPosts(userId, callback) {
    setTimeout(() => {
        callback(["Post 1", "Post 2", "Post 3"]);
    }, 1000);
}

function fetchComments(postId, callback) {
    setTimeout(() => {
        callback(["Great post!", "Nice work!", "Keep it up!"]);
    }, 1000);
}

// Callback Hell — nested callbacks
fetchUser(1, (user) => {                                    // 9
    console.log("👤 Got user:", user.name);
    
    fetchPosts(user.id, (posts) => {                        // 10 — nested
        console.log("📝 Got posts:", posts.length);
        
        fetchComments(posts[0].id, (comments) => {          // 11 — double nested!
            console.log("💬 Comments:", comments);
            
            // Agar aur nesting hoti to...
            // Yeh "Callback Hell" or "Pyramid of Doom" kehlata hai
        });
    });
});

// Isliye Promises aur Async/Await banaye gaye!
```

**Line-by-line explanation:**
- **Line 1-4**: Ek function jo async operation simulate karta hai (jaise API call).
- **Line 5-6**: Error scenario simulate karta hai.
- **Line 7**: Callback pattern — function pass karte hain jo baad mein chalega.
- **Line 8-11**: **Callback Hell** — jab ek callback ke andar doosra callback, uske andar teesra. Code ">" shape ka ho jaata hai — isliye "Pyramid of Doom".

### Real World Example: Countdown Timer & Digital Clock

```javascript
// === Real World: Countdown Timer ===

class CountdownTimer {
    constructor(durationInSeconds, onTick, onComplete) {  // 1
        this.remaining = durationInSeconds;
        this.onTick = onTick;
        this.onComplete = onComplete;
        this.intervalId = null;
        this.isRunning = false;
    }
    
    start() {                                              // 2
        if (this.isRunning) return;
        this.isRunning = true;
        
        console.log(`⏱️ Countdown started: ${this.remaining}s`);
        
        this.intervalId = setInterval(() => {              // 3
            this.remaining--;
            
            if (this.onTick) {
                this.onTick(this.remaining);               // 4 — callback
            }
            
            if (this.remaining <= 0) {                     // 5
                this.stop();
                if (this.onComplete) {
                    this.onComplete();                     // 6 — completion callback
                }
            }
        }, 1000);
    }
    
    stop() {                                               // 7
        if (this.intervalId) {
            clearInterval(this.intervalId);
            this.intervalId = null;
            this.isRunning = false;
            console.log("⏱️ Timer stopped at:", this.remaining);
        }
    }
    
    reset(newDuration) {                                    // 8
        this.stop();
        this.remaining = newDuration || this.remaining;
        console.log(`⏱️ Reset to: ${this.remaining}s`);
    }
}

// === Usage ===
console.log("=== COUNTDOWN TIMER DEMO ===\n");

let timer = new CountdownTimer(
    10,  // 10 seconds
    
    // onTick — har second chalega
    (remaining) => {
        let display = remaining.toString().padStart(2, "0");
        let progress = "█".repeat(remaining) + "░".repeat(10 - remaining);
        console.log(`⏰ ${display}s ${progress}`);
    },
    
    // onComplete — jab timer khatam ho
    () => {
        console.log("\n🎉🎉🎉 TIME'S UP! 🎉🎉🎉");
        console.log("⏰ Alarm ringing!");
    }
);

timer.start();

// Simulate user stopping timer early
// setTimeout(() => timer.stop(), 4000);  // 4 sec baad stop

// === Real World: Debounced Search with setTimeout ===

class SearchInput {                                        // 9
    constructor(inputElement, onSearch) {
        this.input = inputElement;
        this.onSearch = onSearch;
        this.debounceTimer = null;
        this.setupListener();
    }
    
    setupListener() {
        this.input.addEventListener("input", (e) => {      // 10
            let query = e.target.value.trim();
            
            // Har key press pe previous timer cancel karo
            clearTimeout(this.debounceTimer);               // 11
            
            if (query.length < 2) return;
            
            // 300ms baad search karo (jab user typing band kare)
            this.debounceTimer = setTimeout(() => {         // 12
                console.log(`🔍 Searching for: "${query}"`);
                this.onSearch(query);
            }, 300);
        });
    }
}

// SearchInput ka usage aise hoga:
// let search = new SearchInput(
//     document.querySelector("#searchBox"),
//     (query) => fetch(`/api/search?q=${query}`)
// );

// === Real World: setInterval for Animations ===

function createFrameAnimator(fps = 60) {                   // 13
    let frameCount = 0;
    let isPlaying = false;
    let intervalId = null;
    let frameInterval = 1000 / fps;  // 60fps → ~16.6ms
    
    return {
        start() {
            if (isPlaying) return;
            isPlaying = true;
            
            console.log(`🎬 Animation started at ${fps}fps`);
            
            intervalId = setInterval(() => {                 // 14
                frameCount++;
                // console.log(`Frame #${frameCount}`);
                // Draw next frame logic yahan aayegi
            }, frameInterval);
        },
        
        stop() {
            clearInterval(intervalId);
            isPlaying = false;
            console.log(`🎬 Animation stopped. Total frames: ${frameCount}`);
        },
        
        getFrameCount() {
            return frameCount;
        }
    };
}

// Better approach: requestAnimationFrame (for real animations)
function animate() {                                        // 15
    let position = 0;
    let box = document.querySelector("#animatedBox");
    
    function frame() {                                      // 16
        position += 2;
        if (box) box.style.transform = `translateX(${position}px)`;
        
        if (position < 500) {
            requestAnimationFrame(frame);                   // 17 — next frame
        }
    }
    
    requestAnimationFrame(frame);  // Start animation
}
// requestAnimationFrame is BETTER than setInterval for animations!
// It syncs with monitor refresh rate (60fps) and pauses when tab is inactive.
```

**Line-by-line explanation:**
- **Line 1-8**: `CountdownTimer` class — `setInterval` ka real-world use case.
- **Line 9-12**: `SearchInput` class — debouncing with `setTimeout`. Har key press pe previous timer cancel hota hai.
- **Line 13-14**: Animation frame counter using `setInterval`.
- **Line 15-17**: `requestAnimationFrame` — real animations ke liye better approach.

## Memory Diagram

### setTimeout Flow

```
console.log("Start");          ───▶ Call Stack: [log]
                                      Print: "Start"
                                      
setTimeout(cb, 1000);          ───▶ Call Stack: [setTimeout]
                                      Web API: Timer starts (1000ms)
                                      Callback goes to Timer Queue
                                      
console.log("End");            ───▶ Call Stack: [log]
                                      Print: "End"
                                      
[1000ms passes...]             ───▶ Timer done
                                      Callback → Callback Queue
                                      
Call Stack Empty?              ───▶ Yes!
                                      Event Loop: "Queue mein kuch hai?"
                                      cb → Call Stack
                                      Print: "2 seconds passed!"
```

### Callback Hell Visualization

```
fetchUser(1, function(user) {            ──┐
    fetchPosts(user.id, function(posts) {   ├── Level 1
        fetchComments(posts[0], function() { ├── Level 2
            // more nesting...              ├── Level 3
        });                                 │
    });                                     │
});                                       ──┘

Dikhta kaisa hai:
    ┌───┐
    │ 1 │  ← Level 1
    ├───┤
    │ 2 │  ← Level 2  
    ├───┤
    │ 3 │  ← Level 3
    ├───┤
    │ 4 │  ← Level 4
    └───┘

Isliye kehte hain "Pyramid of Doom" — 
har level ke saath indentation badhti hai
aur code readability girti hai!
```

## Common Beginner Mistakes

### Mistake 1: Blocking the event loop

```javascript
// ❌ Galat — synchronous blocking
let start = Date.now();
while (Date.now() - start < 3000) {
    // Empty loop blocks everything!
    // setTimeout callbacks, clicks, scrolls — sab blocked!
}

// ✅ Sahi — use setTimeout or async patterns
setTimeout(() => {
    console.log("3 seconds later");
}, 3000);
console.log("Code continues immediately");
```

### Mistake 2: Forgetting clearInterval/clearTimeout

```javascript
// ❌ Memory leak! Timer continues forever
let id = setInterval(() => console.log("Tick"), 1000);
// Component/page removed but timer still running!

// ✅ Always cleanup
let id = setInterval(() => console.log("Tick"), 1000);

// Later, somewhere:
clearInterval(id);  // Cleanup!

// In class component:
class Timer {
    start() {
        this.timer = setInterval(this.tick, 1000);
    }
    stop() {
        clearInterval(this.timer); // ✅ Cleanup
    }
}
```

### Mistake 3: Assuming setTimeout(0) runs immediately

```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");

// ❌ Students think: A, B, C
// ✅ Actually: A, C, B

// setTimeout(0) means "execute as soon as
// current execution context finishes"
// NOT "execute after 0ms"
```

### Mistake 4: Not returning from callback

```javascript
function processUser(id, callback) {
    fetchUser(id, (error, user) => {
        if (error) {
            callback(error);  // ❌ return bhool gaye!
        }
        callback(null, user);  // Yeh bhi chalega!
    });
}

// ✅ Sahi
function processUser(id, callback) {
    fetchUser(id, (error, user) => {
        if (error) {
            return callback(error);  // ✅ Return with early exit
        }
        callback(null, user);
    });
}
```

## Behind The Scenes

### How setTimeout Works Internally

```
Browser (Web APIs) Vs. JavaScript Engine:

1. JS Engine encounters setTimeout(cb, 1000)
        │
2. It doesn't HAVE a timer mechanism!
   It gives the timer to Web API (browser).
        │
3. Web API starts a timer in a separate thread
   JS Engine continues running main code
        │
4. After 1000ms, Web API moves cb to Callback Queue
        │
5. Event Loop checks: "Is Call Stack empty?"
        │
6. Call Stack empty → Move cb to Call Stack
        │
7. cb executes normally
```

### Async Code Flow Summary

```
Synchronous Code:
    Call Stack: [main()] → [log()] → [log()] → [empty]
    
Asynchronous Code (setTimeout):
    Call Stack: [main] → [log] → [setTimeout] → [log] → [empty]
    Web APIs:                           [Timer: 2s]
    Callback Queue:                                   [cb]
    Event Loop: check → empty → move cb → [cb] → [log]
```

## Interview Questions

### Theory Questions
1. Synchronous aur Asynchronous code mein kya difference hai?
2. `setTimeout(cb, 0)` — callback immediately run karega ya nahi? Explain.
3. Callback hell kya hota hai? Iska solution kya hai?
4. `setInterval` aur recursive `setTimeout` mein kya difference hai?
5. Browser context mein Web APIs kya hain? Examples do.

### Output Prediction Questions

```javascript
// Q1:
console.log("First");
setTimeout(() => console.log("Second"), 0);
console.log("Third");

// Q2:
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}

// Q3:
let count = 0;
let id = setInterval(() => {
    count++;
    console.log(count);
    if (count === 3) clearInterval(id);
}, 1000);

// Q4:
console.log("A");
setTimeout(() => console.log("B"), 500);
setTimeout(() => console.log("C"), 200);
console.log("D");
```

### Scenario Questions
1. Ek real-time search input banao jo typing stop karne ke 300ms baad API call kare. setTimeout kaise use karoge?

2. Ek countdown timer banao jo 10 se 0 tak count kare har 1 second mein. setInterval use karo. Jab 0 aaye to "Time Up!" print karo.

## Summary

### Key Points 📝

- **JavaScript is single-threaded** — ek time mein ek kaam
- **Synchronous** — line by line, blocking
- **Asynchronous** — non-blocking, callbacks baad mein chalte hain
- **setTimeout(fn, delay)** — ek baar delay ke baad execute
- **setInterval(fn, interval)** — har interval mein repeat
- **clearTimeout/clearInterval** — cleanup zaroori hai!
- **setTimeout(0)** — immediately nahi, balki "jald se jald" execute
- **Callback Hell** — nested callbacks pyramid — Promises se solve
- **Event Loop** — async operations ka manager (detailed in Chapter 26)
- **requestAnimationFrame** — animations ke liye best (60fps, tab-aware)

### Async Patterns Evolution

```
1995-2015: Callbacks  →  "Callback Hell 😱"
2015 (ES6): Promises  →  ".then().catch() chain 📋"
2017 (ES8): Async/Await  →  "Looks synchronous! ✨"
```

---

# Practice Questions

### Easy Question 1
`setTimeout` use karke 3 seconds baad console mein "Hello after 3 seconds!" print karo.

### Easy Question 2
`setInterval` use karke har 1 second mein ek number print karo (1 se shuru karo). Jab 5 tak pahunch jaye to interval stop karo.

### Medium Question 1
Ek **countdown timer** banao:
1. Start value 10 hai
2. Har second mein 1 kam karo
3. Har second display karo: "Remaining: X seconds"
4. Jab 0 ho jaye to "⏰ Time's Up!" print karo
5. isRunning property banao (multiple starts prevent karo)

### Hard Question 1
Ek **task scheduler** banao using callbacks:
```javascript
// Expected behavior:
const scheduler = createTaskScheduler();

scheduler.addTask("Task 1", () => console.log("1"), 1000);
scheduler.addTask("Task 2", () => console.log("2"), 500);
scheduler.addTask("Task 3", () => console.log("3"), 2000);

scheduler.start();
// Task 2 pehle chalega (500ms)
// Task 1 phir (1000ms)  
// Task 3 sabse baad (2000ms)

scheduler.pause();  // Timer temporarily stop
scheduler.resume(); // Timer continue from where paused
```

Requirements:
- Tasks apne specified delay ke baad execute ho
- Ek task queue maintain karo
- Pause/resume functionality
- Task completion callback
- Task count property

---

**Next Chapter: Promises** → Promise resolve/reject, chaining, Promise.all, Promise.race.