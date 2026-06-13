# 19 - Promises

## Why This Topic Matters

Promises solve **callback hell** and provide a **clean, chainable** way to handle asynchronous operations. Modern JavaScript (fetch, async/await, most libraries) is built on promises. Understanding promises is essential for writing clean async code.

Real-world use cases:
- **API calls**: fetch() returns a Promise
- **File operations**: Reading files in Node.js
- **Database queries**: MongoDB, PostgreSQL clients
- **Animations**: Waiting for animations to complete
- **User authentication**: Login/Signup flows

## Real World Analogy

Socho tum **Zomato** se khana order karte ho 📱

- **Promise** = "Aapka order confirm ho gaya hai" (PENDING)
- **Resolve** = "Khana deliver ho gaya! ✅" (FULFILLED)
- **Reject** = "Restaurant ne order cancel kar diya ❌" (REJECTED)
- **.then()** = "Khana aane ke baad plate mein nikaalo" (success handler)
- **.catch()** = "Order cancel hua to refund process karo" (error handler)
- **.finally()** = "Chahe kuch bhi ho, restaurant ko rating do" (always runs)

## Theory (Hinglish)

### Promise Kya Hai?

Promise ek **object** hai jo **future value** represent karta hai. Jab aap async operation start karte ho (jaise API call), to immediately ek Promise milta hai. Yeh Promise kuch resolve/reject ho sakta hai.

### Promise States

```
┌─────────────────────────────────────────────────────┐
│                  PROMISE STATES                      │
│                                                      │
│   ┌──────────┐                                      │
│   │ PENDING  │ ← Initial state, operation chal raha │
│   └────┬─────┘                                      │
│        │                                            │
│        ├── Success ──► ┌───────────┐                │
│        │               │FULFILLED │ ← .then()      │
│        │               └───────────┘                │
│        │                                            │
│        └── Failure ──► ┌───────────┐                │
│                        │ REJECTED  │ ← .catch()    │
│                        └───────────┘                │
│                                                      │
│   Once settled (fulfilled/rejected),                 │
│   state cannot change! (Immutable)                  │
└─────────────────────────────────────────────────────┘
```

### Creating a Promise

```javascript
const myPromise = new Promise((resolve, reject) => {
    // Async operation here
    if (success) {
        resolve(value);  // → .then() ko value milti hai
    } else {
        reject(error);   // → .catch() ko error milta hai
    }
});
```

### Consuming a Promise

```javascript
myPromise
    .then(result => console.log("Success:", result))
    .catch(error => console.error("Error:", error))
    .finally(() => console.log("Done — always runs"));
```

## Code Examples

### Basic Example: Creating & Using Promises

```javascript
// Simulate fetching user data
function fetchUser(userId) {                                // 1
    return new Promise((resolve, reject) => {               // 2
        console.log(`🔍 Fetching user ${userId}...`);
        
        setTimeout(() => {                                   // 3 — simulate delay
            if (userId <= 0) {
                reject(new Error("❌ Invalid user ID"));     // 4 — failure
            } else {
                resolve({                                    // 5 — success
                    id: userId,
                    name: "Anil",
                    role: "Developer"
                });
            }
        }, 2000);  // 2 second delay
    });
}

// Using the Promise
console.log("⏳ Starting fetch...");

let userPromise = fetchUser(1);                              // 6 — Promise returned

userPromise
    .then(user => {                                          // 7 — success handler
        console.log("✅ User fetched successfully!");
        console.log("👤 Name:", user.name);
        console.log("💼 Role:", user.role);
        return user.role;  // Pass to next .then()           // 8 — chaining
    })
    .then(role => {
        console.log("📋 Role extracted:", role);
        // Yeh tab chalega jab pehla .then complete hoga
    })
    .catch(error => {                                        // 9 — error handler
        console.error("❌ Error:", error.message);
    })
    .finally(() => {                                         // 10 — always runs
        console.log("🏁 Fetch operation completed");
    });

// Test with invalid ID
fetchUser(-1)
    .then(user => console.log("This won't run"))
    .catch(err => console.error("Expected error:", err.message));
```

**Line-by-line explanation:**
- **Line 1**: `fetchUser` ek function hai jo Promise return karta hai.
- **Line 2**: `new Promise((resolve, reject) => {...})` — Promise constructor do callbacks leta hai: resolve (success ke liye) aur reject (failure ke liye).
- **Line 3**: `setTimeout` async operation simulate karta hai (jaise API call).
- **Line 4**: `reject(new Error(...))` — agar userId invalid hai to error throw karo.
- **Line 5**: `resolve(...)` — success hone par data return karo.
- **Line 6**: `fetchUser(1)` call karne par turant ek Promise milta hai (pending state).
- **Line 7**: `.then()` — Promise resolve hone par yeh callback chalega.
- **Line 8**: `.then()` se jo return karte ho, woh next `.then()` ko milta hai (chaining).
- **Line 9**: `.catch()` — Promise reject hone par yeh callback chalega.
- **Line 10**: `.finally()` — chahe resolve ho ya reject, yeh hamesha chalega.

### Intermediate Example: Promise Chaining

```javascript
// Simulating multiple dependent API calls

function getUser(id) {                                      // 1
    return new Promise(resolve => {
        setTimeout(() => resolve({ id, name: "Anil" }), 1000);
    });
}

function getPosts(userId) {                                 // 2
    return new Promise(resolve => {
        setTimeout(() => resolve(["Post 1", "Post 2"]), 1000);
    });
}

function getComments(postId) {                              // 3
    return new Promise(resolve => {
        setTimeout(() => resolve(["Great!", "Nice!"]), 1000);
    });
}

// ====== WITHOUT Chaining (callback hell style) ======
// getUser(1).then(user => {
//     getPosts(user.id).then(posts => {
//         getComments(posts[0]).then(comments => {
//             console.log(comments); // Callback hell!
//         });
//     });
// });

// ====== WITH Chaining (clean) ======
getUser(1)
    .then(user => {
        console.log("👤 User:", user.name);
        return getPosts(user.id);                            // 4 — return promise
    })
    .then(posts => {
        console.log("📝 Posts:", posts);
        return getComments(posts[0]);                        // 5 — chain continues
    })
    .then(comments => {
        console.log("💬 Comments:", comments);
        return "All done!";                                  // 6 — can pass any value
    })
    .then(message => {
        console.log("✅", message);
    })
    .catch(error => {
        console.error("❌ Error in chain:", error.message);
    });

// ====== Promise.all — Parallel Execution ======
console.log("\n=== PROMISE.ALL DEMO ===");

const promise1 = getUser(1);                                 // 7
const promise2 = getPosts(1);
const promise3 = getComments(1);

Promise.all([promise1, promise2, promise3])                  // 8 — sabka wait karo
    .then(([user, posts, comments]) => {                     // 9 — destructuring
        console.log("✅ All completed in parallel!");
        console.log("User:", user.name);
        console.log("Posts:", posts.length);
        console.log("Comments:", comments.length);
    })
    .catch(error => {
        console.log("❌ Ek bhi fail hua to sab fail:", error);
    });

// ====== Promise.race — Jo pehle complete ho ======
console.log("\n=== PROMISE.RACE DEMO ===");

const fast = new Promise(resolve => setTimeout(() => resolve("⚡ Fast"), 500));
const slow = new Promise(resolve => setTimeout(() => resolve("🐢 Slow"), 2000));

Promise.race([fast, slow])
    .then(winner => console.log("🏆 Winner:", winner));      // "Fast" wins!

// ====== Promise.allSettled — Saare ka result ======
console.log("\n=== PROMISE.ALLSETTLED DEMO ===");

const p1 = Promise.resolve("✅ Success");
const p2 = Promise.reject("❌ Failure");
const p3 = new Promise(resolve => setTimeout(() => resolve("✅ Slow"), 1000));

Promise.allSettled([p1, p2, p3])
    .then(results => {
        results.forEach((result, i) => {
            if (result.status === "fulfilled") {
                console.log(`Promise ${i}: ✅ ${result.value}`);
            } else {
                console.log(`Promise ${i}: ❌ ${result.reason}`);
            }
        });
    });

// ====== Promise.any — Jo pehle SUCCESSFULLY complete ho ======
console.log("\n=== PROMISE.ANY DEMO ===");

const r1 = Promise.reject("❌ Error 1");
const r2 = new Promise(resolve => setTimeout(() => resolve("✅ Success!"), 500));
const r3 = Promise.reject("❌ Error 3");

Promise.any([r1, r2, r3])
    .then(firstSuccess => console.log("🏆 First success:", firstSuccess))
    .catch(error => console.log("❌ Sab fail hue:", error));
```

**Line-by-line explanation:**
- **Line 1-3**: Three functions jo Promises return karte hain (simulating API calls).
- **Line 4-6**: Promise chaining — har `.then()` doosra Promise return karta hai, to chain continue hoti hai.
- **Line 7-9**: `Promise.all` — saare Promises ko parallel mein run karta hai. Sabka result ek array mein milta hai.

### Real World Example: Complete API Client

```javascript
// ====== API Client with Promise-based Error Handling ======

class APIClient {                                            // 1
    constructor(baseURL) {
        this.baseURL = baseURL;
        this.defaultTimeout = 10000;
    }
    
    request(endpoint, options = {}) {                        // 2
        const { method = "GET", data = null, timeout = this.defaultTimeout } = options;
        
        return new Promise((resolve, reject) => {
            const controller = new AbortController();
            const timeoutId = setTimeout(() => controller.abort(), timeout);
            
            const config = {
                method,
                headers: { "Content-Type": "application/json" },
                signal: controller.signal
            };
            
            if (data && method !== "GET") {
                config.body = JSON.stringify(data);
            }
            
            fetch(`${this.baseURL}${endpoint}`, config)
                .then(response => {
                    clearTimeout(timeoutId);
                    
                    if (!response.ok) {
                        // HTTP errors ko bhi reject karo
                        return response.json().then(errData => {
                            reject(new APIError(
                                response.status,
                                errData.message || response.statusText,
                                endpoint
                            ));
                        }).catch(() => {
                            reject(new APIError(
                                response.status,
                                response.statusText,
                                endpoint
                            ));
                        });
                    }
                    
                    return response.json();
                })
                .then(data => resolve(data))
                .catch(error => {
                    clearTimeout(timeoutId);
                    
                    if (error.name === "AbortError") {
                        reject(new APIError(408, "Request timeout", endpoint));
                    } else if (error instanceof APIError) {
                        reject(error);
                    } else {
                        reject(new APIError(0, "Network error", endpoint));
                    }
                });
        });
    }
    
    // Convenience methods
    get(endpoint) { return this.request(endpoint); }
    post(endpoint, data) { return this.request(endpoint, { method: "POST", data }); }
    put(endpoint, data) { return this.request(endpoint, { method: "PUT", data }); }
    delete(endpoint) { return this.request(endpoint, { method: "DELETE" }); }
}

// Custom Error Class
class APIError extends Error {                              // 3
    constructor(statusCode, message, endpoint) {
        super(message);
        this.name = "APIError";
        this.statusCode = statusCode;
        this.endpoint = endpoint;
        this.timestamp = new Date().toISOString();
    }
}

// ====== Retry Logic with Promises ======

function withRetry(fn, maxRetries = 3, delay = 1000) {      // 4
    return function(...args) {
        return new Promise((resolve, reject) => {
            function attempt(remaining) {
                fn(...args)
                    .then(resolve)
                    .catch(error => {
                        if (remaining <= 0) {
                            reject(error);
                        } else {
                            console.log(`🔄 Retrying... ${remaining} attempts left`);
                            setTimeout(() => attempt(remaining - 1), delay);
                        }
                    });
            }
            attempt(maxRetries);
        });
    };
}

// ====== Usage Example ======

const api = new APIClient("https://jsonplaceholder.typicode.com");

// Basic usage with chaining
api.get("/users/1")
    .then(user => {
        console.log("✅ Got user:", user.name);
        console.log("📧 Email:", user.email);
        
        // Chain another API call
        return api.get(`/users/${user.id}/posts`);
    })
    .then(posts => {
        console.log("📝 Posts count:", posts.length);
        return Promise.all(posts.slice(0, 3).map(p => 
            api.get(`/posts/${p.id}/comments`)
        ));
    })
    .then(comments => {
        console.log("💬 Comments fetched for 3 posts");
    })
    .catch(error => {
        if (error instanceof APIError) {
            console.error(`❌ API Error [${error.statusCode}]:`, error.message);
            console.error(`📍 Endpoint: ${error.endpoint}`);
        } else {
            console.error("❌ Unexpected error:", error);
        }
    })
    .finally(() => {
        console.log("🏁 API call chain completed");
    });

// Retry example
const safeFetchUser = withRetry(api.get.bind(api), 3, 1000);
safeFetchUser("/users/1")
    .then(user => console.log("✅ With retry:", user.name))
    .catch(err => console.error("❌ Failed after retries:", err));
```

**Line-by-line explanation:**
- **Line 1-2**: `APIClient` class — Promise-based HTTP client with timeout, error handling.
- **Line 3**: `APIError` custom class — status code, message, endpoint track karta hai.
- **Line 4**: `withRetry` — fail hone par retry karta hai (Promise-based).

## Common Beginner Mistakes

### Mistake 1: Not returning the promise in a chain

```javascript
// ❌ Galat — .then() returns undefined!
fetchUser(1)
    .then(user => {
        fetchPosts(user.id);  // Not returned!
    })
    .then(posts => {
        console.log(posts); // undefined!
    });

// ✅ Sahi — return the promise
fetchUser(1)
    .then(user => fetchPosts(user.id))  // Returned!
    .then(posts => console.log(posts));
```

### Mistake 2: Forgetting to add .catch()

```javascript
// ❌ Unhandled Promise rejection!
fetchUser(-1).then(user => console.log(user)); // Error not caught!

// ✅ Always add .catch()
fetchUser(-1)
    .then(user => console.log(user))
    .catch(err => console.error("Handled:", err.message));
```

### Mistake 3: Creating Promises when you don't need to

```javascript
// ❌ Unnecessary Promise wrapper
function getData() {
    return new Promise(resolve => {
        resolve(fetch("/api/data"));
    });
}

// ✅ Directly return the promise
function getData() {
    return fetch("/api/data");
}
```

## Summary

| Method | What it does |
|--------|-------------|
| `Promise.all([...])` | Sabka wait karo. Ek fail = sab fail |
| `Promise.race([...])` | Jo pehle complete ho (success/fail dono) |
| `Promise.allSettled([...])` | Sabka result do (success/fail alag) |
| `Promise.any([...])` | Jo pehle SUCCESS ho |
| `.then(fn)` | Success handler |
| `.catch(fn)` | Error handler |
| `.finally(fn)` | Hamesha chalega |

---

# Practice Questions

### Easy: Create a promise that resolves with "Hello World" after 1 second. Use .then() to print it.

### Medium: Fetch 3 users using Promise.all. Each fetch takes 1 second. Calculate total time.

### Hard: Implement a custom Promise.all polyfill from scratch.

---

**Next Chapter: Async/Await** → Promise par syntactic sugar — async functions aur await keyword.