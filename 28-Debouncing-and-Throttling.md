# 28 - Debouncing and Throttling

## Why This Topic Matters

Performance optimization techniques that **limit how often** a function can execute. Without these, your app can become laggy due to excessive function calls from scroll, resize, or keypress events.

## Debouncing

**Delays execution** until after a specified time of inactivity. Only runs after the user "stops" doing something.

**Use cases**: Search input, form validation, window resize, auto-save

```javascript
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId); // Cancel previous timer
        timeoutId = setTimeout(() => {
            func.apply(this, args); // Execute after delay
        }, delay);
    };
}

// Usage: Search API
const searchAPI = debounce(async (query) => {
    let res = await fetch(`/api/search?q=${query}`);
    let data = await res.json();
    console.log("Results:", data);
}, 500);

searchInput.addEventListener("input", (e) => {
    searchAPI(e.target.value); // Only calls after 500ms of no typing
});
```

## Throttling

**Limits execution** to at most once in a specified time interval.

**Use cases**: Scroll events, button clicks (prevent double submit), game loops

```javascript
function throttle(func, limit) {
    let inThrottle = false;
    
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

// Usage: Scroll handler
const handleScroll = throttle(() => {
    console.log("Scroll pos:", window.scrollY);
    // Load more content, update UI, etc.
}, 100);

window.addEventListener("scroll", handleScroll);
```

## Debounce vs Throttle

| Situation | Best Choice |
|-----------|-------------|
| Search input (API call) | Debounce (wait until typing stops) |
| Infinite scroll | Throttle (check position periodically) |
| Window resize resize | Debounce (wait until resize ends) |
| Button click (double submit) | Throttle (once per click) |
| Mouse move tracking | Throttle (limit updates) |
| Auto-save form | Debounce (save after pause) |

---

# Practice Questions

### Easy: Create a debounced version of a function that logs "Resized!" on window resize.

### Medium: Implement a search input that debounces API calls by 500ms.

### Hard: Build a throttled scroll spinner — show scroll percentage at most every 200ms.

---

**Next Chapter: Advanced Concepts Overview** → Generators, Proxies, Reflect, Web Workers.