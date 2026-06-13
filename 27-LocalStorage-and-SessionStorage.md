# 27 - LocalStorage and SessionStorage

## Why This Topic Matters

Web storage lets you **persist data** in the browser. Unlike cookies, data isn't sent to the server with every request. Perfect for user preferences, theme settings, cart data, auth tokens.

Real-world use cases:
- **Theme preference**: Dark/light mode save karo
- **Shopping cart**: Cart items persist across page refreshes
- **Form auto-save**: Drafts save karo jab user typing kare
- **Auth tokens**: JWT tokens store karo (though httpOnly cookies are safer)

## LocalStorage vs SessionStorage

| Feature | LocalStorage | SessionStorage |
|---------|-------------|----------------|
| Persistence | Until manually cleared | Until tab closes |
| Scope | All tabs/windows of same origin | Single tab only |
| Capacity | ~5-10 MB | ~5-10 MB |
| Data sent to server | No | No |
| API | Same for both | Same for both |

## API Methods

```javascript
// SET — store data
localStorage.setItem("key", "value");       // Value must be string!
sessionStorage.setItem("key", "value");

// GET — retrieve data
localStorage.getItem("key");               // Returns null if not found
sessionStorage.getItem("key");

// REMOVE — delete single item
localStorage.removeItem("key");
sessionStorage.removeItem("key");

// CLEAR — delete everything
localStorage.clear();
sessionStorage.clear();

// INFO
localStorage.length;                        // Number of stored items
localStorage.key(0);                        // Get key name by index
```

## Storing Objects

Since localStorage only stores strings, you must **serialize** objects:

```javascript
// Store
const user = { name: "Anil", age: 25 };
localStorage.setItem("user", JSON.stringify(user));

// Retrieve
const stored = JSON.parse(localStorage.getItem("user"));
console.log(stored.name); // "Anil"

// Delete
localStorage.removeItem("user");
```

## Code Example: Complete Theme Manager

```javascript
class StorageManager {
    static set(key, value) {
        const data = typeof value === "object" ? JSON.stringify(value) : value;
        localStorage.setItem(key, data);
    }
    
    static get(key) {
        const data = localStorage.getItem(key);
        try { return JSON.parse(data); }
        catch { return data; }
    }
    
    static remove(key) { localStorage.removeItem(key); }
    static clear() { localStorage.clear(); }
}

class ThemeManager {
    constructor() {
        this.key = "theme-preference";
        this.init();
    }
    
    init() {
        const saved = StorageManager.get(this.key) || { mode: "light", accent: "#007bff" };
        this.applyTheme(saved);
        this.setupUI();
    }
    
    setTheme(mode, accent) {
        const theme = { mode, accent };
        StorageManager.set(this.key, theme);
        this.applyTheme(theme);
    }
    
    applyTheme(theme) {
        document.documentElement.setAttribute("data-theme", theme.mode);
        document.documentElement.style.setProperty("--accent", theme.accent);
    }
    
    setupUI() {
        const toggle = document.getElementById("themeToggle");
        toggle?.addEventListener("click", () => {
            const current = StorageManager.get(this.key)?.mode || "light";
            this.setTheme(current === "dark" ? "light" : "dark", "#007bff");
        });
    }
}
```

## SessionStorage Use Cases

```javascript
// Form data persistence across page refreshes
document.querySelectorAll("input").forEach(input => {
    const saved = sessionStorage.getItem(input.id);
    if (saved) input.value = saved;
    
    input.addEventListener("input", () => {
        sessionStorage.setItem(input.id, input.value);
    });
});

// Clear on successful submit
document.querySelector("form").addEventListener("submit", () => {
    sessionStorage.clear();
});
```

## Storage Events (Cross-tab communication)

```javascript
// Listen for changes in other tabs
window.addEventListener("storage", (e) => {
    console.log(`Key "${e.key}" changed`);
    console.log(`Old: ${e.oldValue} → New: ${e.newValue}`);
    console.log(`From: ${e.url}`);
    
    if (e.key === "theme-preference") {
        // Update UI when theme changes in another tab
        location.reload();
    }
});
```

---

# Practice Questions

### Easy: Save user's name on form submit. Show it on page load.

### Medium: Build a notes app that saves to localStorage. Show as list.

### Hard: Implement localStorage with TTL — data auto-deletes after expiry time.

---

**Next Chapter: Debouncing and Throttling** → Performance optimization techniques.