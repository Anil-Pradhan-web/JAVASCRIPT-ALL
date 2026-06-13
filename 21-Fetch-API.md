# 21 - Fetch API

## Why This Topic Matters

Fetch API is the **modern way** to make HTTP requests in JavaScript. It replaces the older XMLHttpRequest and is built into every browser and Node.js (v18+). Almost every web app communicates with servers — Fetch is how you do that.

Real-world use cases:
- **Social Media**: Load posts, like, comment, share
- **E-commerce**: Load products, add to cart, place order
- **Authentication**: Login, signup, token refresh
- **Real-time Data**: Stock prices, weather, news feeds
- **File Operations**: Upload images, download documents

## Real World Analogy

Socho tum ek **courier service** use kar rahe ho 📦

- **fetch(url)** = Courier ko package pickup karne bhejna
- **Request** = Package (kya chahiye? data? file?)
- **Response** = Courier wapas aaya package lekar
- **response.json()** = Package kholo aur andar ka data dekho
- **Error** = Package lost / Address wrong / Server down

## Theory (Hinglish)

### Fetch Kya Hai?

`fetch()` ek built-in browser API hai jo HTTP requests karti hai. Yeh ek **Promise** return karti hai — matlab async hai.

```javascript
let promise = fetch("https://api.example.com/data");
// Yeh immediately ek Promise return karega
// Actual data baad mein aayega
```

### HTTP Methods (CRUD)

| Method | Operation | Use Case |
|--------|-----------|----------|
| **GET** | Read | Load data, get user, fetch posts |
| **POST** | Create | New user, new post, place order |
| **PUT** | Update (full) | Update profile, edit post |
| **PATCH** | Update (partial) | Update single field |
| **DELETE** | Delete | Delete user, remove post |

### Request & Response

```javascript
// Request
fetch(url, {
    method: "GET", // or POST, PUT, DELETE
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data) // Only for POST/PUT
});

// Response
let response = await fetch(url);
response.ok;       // true if 200-299
response.status;   // 200, 404, 500, etc.
response.statusText; // "OK", "Not Found"
response.headers;  // Response headers
response.json();   // Parse as JSON
response.text();   // Parse as text
response.blob();   // Parse as binary (images, files)
```

## Syntax

```javascript
// GET — basic
fetch("https://api.example.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// POST — with data
fetch("https://api.example.com/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ name: "Anil", age: 25 })
});

// With async/await (cleaner)
async function getData() {
    try {
        let response = await fetch(url);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return await response.json();
    } catch (error) {
        console.error("Fetch failed:", error);
    }
}
```

## Code Examples

### Basic Example: Fetching Data

```javascript
// HTML: <div id="userContainer"></div>

async function fetchUser(userId) {                        // 1
    try {
        console.log(`🔍 Fetching user ${userId}...`);
        
        let response = await fetch(                       // 2
            `https://jsonplaceholder.typicode.com/users/${userId}`
        );
        
        console.log("Response status:", response.status); // 3
        
        if (!response.ok) {                                // 4
            throw new Error(`HTTP Error: ${response.status}`);
        }
        
        let userData = await response.json();              // 5
        
        console.log("✅ User fetched successfully!");
        return userData;                                    // 6
        
    } catch (error) {
        console.error("❌ Fetch failed:", error.message);  // 7
        return null;
    }
}

function displayUser(user) {                               // 8
    if (!user) {
        document.getElementById("userContainer").innerHTML = 
            "<p>❌ User not found</p>";
        return;
    }
    
    document.getElementById("userContainer").innerHTML = `
        <div class="user-card">
            <h2>${user.name}</h2>
            <p>📧 ${user.email}</p>
            <p>🏙️ ${user.address.city}</p>
            <p>🏢 ${user.company.name}</p>
        </div>
    `;
}

// Usage
async function init() {                                    // 9
    let user = await fetchUser(1);
    displayUser(user);
}

init();
```

**Line-by-line explanation:**
- **Line 1**: `async function` — kyunki hum `await` use karenge.
- **Line 2**: `fetch()` — HTTP GET request bhejta hai. URL mein `jsonplaceholder.typicode.com` ek free fake API hai.
- **Line 3**: Response status check — 200 means success, 404 means not found.
- **Line 4**: `response.ok` — true only for status 200-299. Agar false hai to error throw karo.
- **Line 5**: `response.json()` — response body ko JavaScript object mein convert karta hai. Yeh bhi async hai!
- **Line 6**: User data return karo.
- **Line 7**: Agar koi error aaya (network failure, 404, etc.) to catch block handle karega.
- **Line 8**: User data ko DOM mein display karo.
- **Line 9**: Async function ko call karte hain.

### Intermediate Example: CRUD Operations

```javascript
const API = "https://jsonplaceholder.typicode.com";       // 1

class PostService {                                        // 2
    // GET — read all posts
    async getPosts() {                                     // 3
        try {
            let res = await fetch(`${API}/posts`);
            if (!res.ok) throw new Error("Failed to fetch posts");
            return await res.json();
        } catch (error) {
            console.error("GET error:", error);
            return [];
        }
    }
    
    // GET by ID — read single post
    async getPost(id) {                                    // 4
        try {
            let res = await fetch(`${API}/posts/${id}`);
            if (!res.ok) {
                throw new Error(res.status === 404 
                    ? "Post not found" 
                    : "Failed to fetch post");
            }
            return await res.json();
        } catch (error) {
            console.error(`GET /posts/${id} error:`, error);
            return null;
        }
    }
    
    // POST — create new post
    async createPost(postData) {                           // 5
        try {
            let res = await fetch(`${API}/posts`, {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify(postData)
            });
            
            if (!res.ok) throw new Error("Failed to create post");
            
            let createdPost = await res.json();
            console.log("✅ Created post ID:", createdPost.id);
            return createdPost;
        } catch (error) {
            console.error("POST error:", error);
            return null;
        }
    }
    
    // PUT — update entire post
    async updatePost(id, postData) {                       // 6
        try {
            let res = await fetch(`${API}/posts/${id}`, {
                method: "PUT",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify(postData)
            });
            
            if (!res.ok) throw new Error("Failed to update post");
            return await res.json();
        } catch (error) {
            console.error("PUT error:", error);
            return null;
        }
    }
    
    // DELETE — delete post
    async deletePost(id) {                                 // 7
        try {
            let res = await fetch(`${API}/posts/${id}`, {
                method: "DELETE"
            });
            
            if (!res.ok) throw new Error("Failed to delete post");
            console.log(`🗑️ Deleted post ${id}`);
            return true;
        } catch (error) {
            console.error("DELETE error:", error);
            return false;
        }
    }
}

// === Usage ===
async function demo() {
    const postService = new PostService();
    
    // GET all posts
    let posts = await postService.getPosts();
    console.log(`📊 Total posts: ${posts.length}`);
    
    // GET single post
    let post = await postService.getPost(1);
    console.log("📝 Post #1:", post?.title);
    
    // POST — create new
    let newPost = await postService.createPost({
        title: "My New Post",
        body: "This is the content of my new post.",
        userId: 1
    });
    
    // PUT — update
    let updated = await postService.updatePost(1, {
        ...post,
        title: "Updated Title"
    });
    
    // DELETE
    let deleted = await postService.deletePost(1);
}

// demo();
```

**Line-by-line explanation:**
- **Line 1**: Base URL constant — saare requests yahi use karenge.
- **Line 2-7**: `PostService` class — CRUD operations ko organize karta hai.
- **Line 3**: GET request — sabse simple. Sirf URL do.
- **Line 4**: GET with ID — URL mein ID add karo. 404 handle karo.
- **Line 5**: POST request — `method: "POST"`, `headers` mein `Content-Type`, `body` mein JSON.stringify data.
- **Line 6**: PUT request — poori resource replace karta hai.
- **Line 7**: DELETE request — response body empty hoti hai usually.

### Real World Example: Weather Dashboard with Error Handling

```javascript
class WeatherService {                                     // 1
    constructor(apiKey) {
        this.apiKey = apiKey;
        this.baseUrl = "https://api.openweathermap.org/data/2.5";
        this.cache = new Map();
        this.cacheDuration = 5 * 60 * 1000;  // 5 minutes
    }
    
    async fetchWithTimeout(url, timeout = 8000) {          // 2
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), timeout);
        
        try {
            let response = await fetch(url, {
                signal: controller.signal
            });
            return response;
        } finally {
            clearTimeout(timer);
        }
    }
    
    async getWeatherByCity(city) {                          // 3
        // Check cache first
        let cached = this.cache.get(city);
        if (cached && (Date.now() - cached.timestamp) < this.cacheDuration) {
            console.log(`📦 Returning cached weather for ${city}`);
            return cached.data;
        }
        
        console.log(`🌐 Fetching weather for ${city}...`);
        
        try {
            let response = await this.fetchWithTimeout(
                `${this.baseUrl}/weather?q=${city}&appid=${this.apiKey}&units=metric`
            );
            
            if (!response.ok) {
                switch (response.status) {
                    case 404:
                        throw new Error(`🏙️ City "${city}" not found`);
                    case 401:
                        throw new Error("🔑 Invalid API key");
                    case 429:
                        throw new Error("⏳ Too many requests. Please wait...");
                    default:
                        throw new Error(`Server error: ${response.status}`);
                }
            }
            
            let data = await response.json();
            
            // Cache the result
            this.cache.set(city, {
                data: data,
                timestamp: Date.now()
            });
            
            return data;
            
        } catch (error) {
            if (error.name === "AbortError") {
                throw new Error("⏱️ Request timed out. Check your connection.");
            }
            throw error;  // Re-throw other errors
        }
    }
    
    async getWeatherByCoords(lat, lon) {                   // 4
        try {
            let response = await this.fetchWithTimeout(
                `${this.baseUrl}/weather?lat=${lat}&lon=${lon}&appid=${this.apiKey}&units=metric`
            );
            
            if (!response.ok) throw new Error("Failed to get weather");
            return await response.json();
        } catch (error) {
            if (error.name === "AbortError") {
                throw new Error("Request timed out");
            }
            throw error;
        }
    }
    
    async getForecast(city) {                               // 5
        try {
            let response = await this.fetchWithTimeout(
                `${this.baseUrl}/forecast?q=${city}&appid=${this.apiKey}&units=metric`
            );
            
            if (!response.ok) throw new Error("Failed to get forecast");
            return await response.json();
        } catch (error) {
            console.error("Forecast error:", error);
            return null;
        }
    }
}

// === Weather Display Component ===

function displayWeather(data) {                            // 6
    if (!data) {
        return `<div class="error">❌ No weather data available</div>`;
    }
    
    let temp = Math.round(data.main.temp);
    let feelsLike = Math.round(data.main.feels_like);
    let humidity = data.main.humidity;
    let windSpeed = data.wind.speed;
    let description = data.weather[0].description;
    let icon = data.weather[0].icon;
    let cityName = data.name;
    let country = data.sys.country;
    
    return `
        <div class="weather-card">
            <div class="weather-header">
                <h2>${cityName}, ${country}</h2>
                <p class="description">${description}</p>
            </div>
            <div class="weather-body">
                <div class="temperature">
                    <img src="https://openweathermap.org/img/wn/${icon}@2x.png" 
                         alt="${description}">
                    <span class="temp-value">${temp}°C</span>
                    <span class="feels-like">Feels like ${feelsLike}°C</span>
                </div>
                <div class="details">
                    <div class="detail-item">
                        <span class="label">💧 Humidity</span>
                        <span class="value">${humidity}%</span>
                    </div>
                    <div class="detail-item">
                        <span class="label">💨 Wind</span>
                        <span class="value">${windSpeed} m/s</span>
                    </div>
                    <div class="detail-item">
                        <span class="label">🌅 Pressure</span>
                        <span class="value">${data.main.pressure} hPa</span>
                    </div>
                    <div class="detail-item">
                        <span class="label">👁️ Visibility</span>
                        <span class="value">${(data.visibility / 1000).toFixed(1)} km</span>
                    </div>
                </div>
            </div>
        </div>
    `;
}

// === Usage with error handling ===
async function searchCityWeather(city) {
    const weatherService = new WeatherService("YOUR_API_KEY");
    const container = document.getElementById("weatherContainer");
    
    try {
        container.innerHTML = '<div class="loading">⏳ Loading...</div>';
        
        let data = await weatherService.getWeatherByCity(city);
        container.innerHTML = displayWeather(data);
        
        // Save to recent searches
        saveRecentSearch(city);
        
    } catch (error) {
        container.innerHTML = `
            <div class="error">
                <p>❌ ${error.message}</p>
                <button onclick="searchCityWeather('${city}')">🔄 Try Again</button>
            </div>
        `;
    }
}

// Recent searches with localStorage
function saveRecentSearch(city) {
    let searches = JSON.parse(localStorage.getItem("weatherSearches") || "[]");
    searches = searches.filter(s => s.toLowerCase() !== city.toLowerCase());
    searches.unshift(city);
    if (searches.length > 5) searches.pop();
    localStorage.setItem("weatherSearches", JSON.stringify(searches));
}

function getRecentSearches() {
    return JSON.parse(localStorage.getItem("weatherSearches") || "[]");
}
```

**Line-by-line explanation:**
- **Line 1-5**: `WeatherService` class with API key, base URL, and caching.
- **Line 2**: `fetchWithTimeout` — AbortController se request timeout implement kiya.
- **Line 3**: `getWeatherByCity` — cache check, fetch, error handling, caching.
- **Line 4**: `getWeatherByCoords` — geolocation based weather.
- **Line 5**: `getForecast` — 5-day forecast.
- **Line 6**: `displayWeather` — data ko HTML mein convert karta hai.

## Memory Diagram

### Fetch Request Flow

```
Your Code                           Browser                         Server
   │                                  │                               │
   ├── fetch(url) ──────────────────► │                               │
   │                                  ├── HTTP Request ───────────────►│
   │                                  │                               ├── Process
   │           Promise<pending>       │                               │
   │              ◄───────────        │                               │
   │                                  │◄──── HTTP Response ───────────│
   │                                  │                               │
   ├── await response ──────────────► │                               │
   │           Promise<resolved>      │                               │
   │              ◄───────────        │                               │
   │                                  │                               │
   ├── response.json() ─────────────► │                               │
   │           Promise<parsed data>   │                               │
   │              ◄───────────        │                               │
   │                                  │                               │
   └── Use data ──────────────────────┘                               │
```

### Error Handling Flow

```
fetch(url)
    │
    ├── Network Error (no internet) ────▶ catch block
    │                                       │
    ├── HTTP 404 (not found) ─────────────▶ if (!response.ok)
    │                                       │
    ├── HTTP 500 (server error) ──────────▶ if (!response.ok)
    │                                       │
    ├── Invalid JSON ─────────────────────▶ catch (response.json())
    │                                       │
    └── Timeout ──────────────────────────▶ AbortError
```

## Common Beginner Mistakes

### Mistake 1: Forgetting to check response.ok

```javascript
// ❌ Galat — 404/500 pe bhi success assume!
let res = await fetch("/api/users/999999");
let data = await res.json();  // 404 pe bhi JSON parse ki koshish!
console.log(data); // Unexpected result

// ✅ Sahi — always check ok
let res = await fetch("/api/users/999999");
if (!res.ok) {
    throw new Error(`HTTP ${res.status}: ${res.statusText}`);
}
let data = await res.json(); // Safe to parse
```

### Mistake 2: Forgetting .json() or .text()

```javascript
// ❌ Galat — Response object, not data
let data = await fetch(url);
console.log(data); // Response { type: "cors", ... }

// ✅ Sahi — parse the body
let data = await fetch(url).then(r => r.json());
// OR
let res = await fetch(url);
let data = await res.json();
```

### Mistake 3: Not handling network errors

```javascript
// ❌ Galat — no catch block
let res = await fetch(url);  // Throws if no internet!

// ✅ Sahi — always wrap in try-catch
try {
    let res = await fetch(url);
} catch (error) {
    console.error("Network error:", error);
    // Show user-friendly message
}
```

### Mistake 4: Sequential API calls instead of parallel

```javascript
// ❌ Slow — 2 seconds total
let user = await fetch("/user/1").then(r => r.json());     // 1s
let posts = await fetch("/posts/1").then(r => r.json());   // 1s — waits!

// ✅ Fast — 1 second total (parallel)
let [user, posts] = await Promise.all([
    fetch("/user/1").then(r => r.json()),
    fetch("/posts/1").then(r => r.json())
]);  // Both start simultaneously
```

## Behind The Scenes

### How Fetch Works

```
1. fetch(url) called
        │
2. Creates a Request object
        │
3. Returns a Promise (pending state)
        │
4. Browser sends HTTP request (separate thread)
        │
5. JavaScript continues executing (non-blocking)
        │
6. Server responds
        │
7. Promise resolves with Response object
        │
8. .json() reads the body stream and parses JSON
        │
9. Second Promise resolves with parsed data
```

### Fetch vs XMLHttpRequest

```
Feature              Fetch              XMLHttpRequest
────────────────────────────────────────────────────
Promise-based       ✅ Yes              ❌ No (callbacks)
Stream support      ✅ Yes              ❌ No
Service Workers     ✅ Yes              ❌ No
Request/Response    ✅ Yes              ❌ No (manual)
Progress tracking   ❌ No               ✅ Yes (upload.progress)
Timeout             ❌ Manual           ✅ Built-in
Default cookies     ✅ Yes (same-origin) ✅ Yes
```

## Interview Questions

### Theory Questions
1. `fetch()` Promise return karta hai ya nahi? Kya hota hai jab server offline ho?
2. `response.json()` aur `response.text()` mein kya difference hai?
3. `fetch` mein custom headers kaise bhejte hain?
4. `fetch` ke saath timeout kaise implement karoge?
5. CORS kya hai? Fetch ke saath CORS error kyun aata hai?

### Output Prediction Questions

```javascript
// Q1:
async function test() {
    let res = await fetch("https://invalid.url.xyz");
    console.log("Done");
}
test(); // Kya hoga?

// Q2:
fetch("/api/data")
    .then(res => res.json())
    .then(data => console.log(data))
    .catch(err => console.log("Error:", err));
// /api/data returns 404 — kya print hoga?

// Q3:
let res = await fetch("/api/users");
console.log(res.status); // 200
let data = res.json();
console.log(data); // Kya print hoga?
```

### Scenario Questions
1. Tum ek file upload system bana rahe ho. Fetch ka use karke FormData kaise bhejoge? Content-Type header kya hoga?

2. Ek search feature banao jo har keystroke pe API call kare. Performance kaise optimize karoge (debounce)? API call kaise structure karoge?

## Summary

### Key Points 📝

- **fetch(url)** — GET request, returns Promise<Response>
- **response.ok** — check if request successful (200-299)
- **response.json()** — parse response body as JSON
- **response.text()** — parse as text
- **response.blob()** — for binary data (images, files)
- **POST/PUT** — use `method`, `headers`, `body` options
- **DELETE** — just `method: "DELETE"`
- **Error handling** — always use try-catch with async/await
- **Network errors** — catch block mein handle karo
- **AbortController** — implement timeouts
- **Parallel requests** — use Promise.all for independent calls
- **CORS** — cross-origin requests need server headers

### Fetch Cheatsheet

```javascript
// GET
fetch(url).then(r => r.json());

// POST
fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data)
});

// With Auth
fetch(url, {
    headers: { "Authorization": "Bearer " + token }
});

// FormData (file upload)
let formData = new FormData();
formData.append("file", file);
fetch(url, { method: "POST", body: formData });

// Timeout
const controller = new AbortController();
setTimeout(() => controller.abort(), 5000);
fetch(url, { signal: controller.signal });

// Error handling
try {
    let res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
} catch (e) {
    console.error(e);
}
```

---

# Practice Questions

### Easy Question 1
JSONPlaceholder API se users ki list fetch karo (`/users`) aur console mein sabke naam print karo.

### Easy Question 2
Ek function `getTodo` likho jo todo ID lega, fetch karega (`/todos/ID`), aur todo ka title aur completed status console mein print karega.

### Medium Question 1
Ek function `getUserWithPosts` likho jo userId lega aur parallel mein user details aur user ke posts fetch kare. Promise.all use karo.

### Hard Question 1
Ek **pagination system** banao using fetch:
1. JSONPlaceholder `/posts` endpoint use karo
2. Har page mein 10 posts hain (use `?_page=1&_limit=10`)
3. "Previous" aur "Next" buttons banao
4. Current page number display karo
5. Loading state handle karo
6. Error state handle karo
7. Disable buttons appropriately (page 1 pe "Previous" disabled)

---

**Next Chapter: Modules** → import/export, default exports, named exports, dynamic imports.