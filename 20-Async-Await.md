# 20 - Async/Await

## Why This Topic Matters

Async/Await makes asynchronous code look **synchronous**. It's syntactic sugar over Promises that makes code more readable and easier to reason about. Used everywhere in modern JavaScript — React, Node.js, Express, MongoDB.

Real-world use cases:
- **API calls**: Fetching data from multiple endpoints
- **File operations**: Reading/writing files in Node.js
- **Database queries**: await User.findById(id)
- **User authentication**: await loginUser(email, password)

## Real World Analogy

Socho tum **ATM** se paise nikal rahe ho 🏧

- **Promise way (.then)** = "PIN enter karo → .then(amount select) → .then(paise lo) → .catch(error)"
- **Async/Await way** = Jaise normally kaam karte ho:

```
async function withdrawMoney() {
    try {
        await insertCard();
        await enterPIN();
        let cash = await selectAmount();
        console.log("Paise mil gaye!", cash);
    } catch (error) {
        console.log("❌", error);
    }
}
```

Same kaam, but code synchronous jaisa dikhta hai! No chaining, no nesting.

## Theory (Hinglish)

### Async Function

`async` keyword function se pehle lagta hai. Yeh function automatically ek **Promise return karta hai**.

```javascript
async function myFunc() {
    return "Hello";  // Wrap hota hai: Promise.resolve("Hello")
}
myFunc().then(val => console.log(val)); // "Hello"
```

### Await Keyword

`await` sirf async function ke andar use hota hai. Yeh execution ko **rokta hai** jab tak Promise resolve na ho. But blocking nahi — event loop continue rehta hai.

```javascript
async function getData() {
    let result = await fetch("https://api.example.com");
    // JS engine yahan wait karega
    // Lekin event loop FREE hai — other tasks chal sakte hain
    let data = await result.json();
    return data;
}
```

### Error Handling

```javascript
async function safeFetch() {
    try {
        let data = await fetch(url);
        if (!data.ok) throw new Error("Failed");
        return await data.json();
    } catch (error) {
        console.error("Fetch failed:", error);
        return null;
    }
}
```

## Code Examples

### Basic Example: Promise vs Async/Await

```javascript
// ====== PROMISE WAY ======
function fetchUserPromise(id) {
    return fetch(`https://jsonplaceholder.typicode.com/users/${id}`)
        .then(res => {
            if (!res.ok) throw new Error(`HTTP ${res.status}`);
            return res.json();
        })
        .then(user => {
            console.log("👤 (Promise) User:", user.name);
            return user;
        })
        .catch(err => console.error("❌", err.message));
}

// ====== ASYNC/AWAIT WAY ======
async function fetchUserAsync(id) {
    try {
        let res = await fetch(
            `https://jsonplaceholder.typicode.com/users/${id}`
        );
        
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        
        let user = await res.json();
        console.log("👤 (Async) User:", user.name);
        return user;
    } catch (error) {
        console.error("❌", error.message);
        return null;
    }
}

// Dono same kaam karte hain, but async/await cleaner hai!
```

### Intermediate: Multiple API Calls — Sequential vs Parallel

```javascript
// ====== Sequential (SLOW — ek ke baad ek) ======
async function getSequential(userId) {
    console.time("Sequential");
    
    let user = await fetch(
        `https://jsonplaceholder.typicode.com/users/${userId}`
    ).then(r => r.json());
    
    let posts = await fetch(
        `https://jsonplaceholder.typicode.com/users/${userId}/posts`
    ).then(r => r.json());
    
    console.timeEnd("Sequential");
    return { user, posts };
}

// ====== Parallel (FAST — saare ek saath) ======
async function getParallel(userId) {
    console.time("Parallel");
    
    const [user, posts] = await Promise.all([
        fetch(`https://jsonplaceholder.typicode.com/users/${userId}`)
            .then(r => r.json()),
        fetch(`https://jsonplaceholder.typicode.com/users/${userId}/posts`)
            .then(r => r.json())
    ]);
    
    console.timeEnd("Parallel");
    return { user, posts };
}

// Parallel will be ~2x faster than Sequential!
```

### Real World: Complete API Service

```javascript
class DataService {
    constructor(baseUrl) {
        this.baseUrl = baseUrl;
    }
    
    async request(endpoint, options = {}) {
        const controller = new AbortController();
        const timeout = setTimeout(() => controller.abort(), 5000);
        
        try {
            const res = await fetch(`${this.baseUrl}${endpoint}`, {
                ...options,
                signal: controller.signal,
                headers: {
                    "Content-Type": "application/json",
                    ...options.headers
                }
            });
            
            if (!res.ok) throw new Error(`HTTP ${res.status}: ${res.statusText}`);
            return await res.json();
        } catch (error) {
            if (error.name === "AbortError") throw new Error("Request timeout");
            throw error;
        } finally {
            clearTimeout(timeout);
        }
    }
}

// Usage
const api = new DataService("https://jsonplaceholder.typicode.com");
async function getUserPosts(userId) {
    const user = await api.getUser(userId);
    const posts = await api.getPosts(userId);
    return { user, posts };
}
```

## Summary

- `async function` always returns a Promise
- `await` pauses execution until Promise resolves
- Use `try/catch` for error handling
- Use `Promise.all` for parallel execution
- `async/await` is syntactic sugar over Promises

---

# Practice Questions

### Easy: Write an async function that fetches a user and returns their name.

### Medium: Fetch 3 API endpoints in parallel using Promise.all with async/await.

### Hard: Implement a retry mechanism — try an API call 3 times with 1-second delay.

---

**Next Chapter: Fetch API** → Browser's built-in fetch function for HTTP requests.