# 15 - Error Handling

## Why This Topic Matters

Error handling is how you make your applications **robust and crash-proof**. Without proper error handling, a single unexpected input can crash your entire app.

Real-world use cases:
- **API Calls**: Network failure, server errors (500), timeouts
- **User Input**: Invalid data, empty fields, wrong format
- **File Operations**: File not found, permission denied
- **JSON Parsing**: Invalid JSON from APIs or files

## Real World Analogy

Socho tum ek **car** chala rahe ho 🚗

- **try** = Car chalana (normal code execution)
- **throw** = Achanak road pe koi aagaya (error scenario)
- **catch** = Brakes lagao, car rokdo (error handle)
- **finally** = Ignition band karo, door lock karo (hamesha chalta hai)

Ya phir:
- **try** = Exam dene jaana
- **throw** = Copy karte pakde gaye (exam fail)
- **catch** = Principal ke paas jaakar maafi maangi
- **finally** = Ghar wapas aana (chahe pass ho ya fail)

## Theory (Hinglish)

### Errors in JavaScript

JavaScript mein do types ke errors hote hain:

1. **Syntax Error**: Code ka grammar galat hai. Code run hi nahi hoga.
2. **Runtime Error**: Code run ho raha hai, but kuch galat ho gaya.

### try...catch...finally

```javascript
try {
    // Code jo error throw kar sakta hai
} catch (error) {
    // Error handle karo
} finally {
    // Yeh hamesha chalega (optional)
}
```

### throw Statement

Aap khud error create kar sakte ho using `throw`.

```javascript
throw new Error("Kuch galat ho gaya!");
```

### Error Types

| Error Type | When it occurs |
|------------|----------------|
| `ReferenceError` | Variable undefined hai |
| `TypeError` | Wrong type operation |
| `SyntaxError` | Code syntax galat |
| `RangeError` | Value out of range |
| `URIError` | URI functions galat use |

## Syntax

```javascript
// Basic try-catch
try {
    let result = 10 / 0;
    console.log(result);
} catch (error) {
    console.log("Error:", error.message);
}

// With finally
try {
    console.log("Try block");
} catch (error) {
    console.log("Catch block");
} finally {
    console.log("Finally — hamesha chalega");
}

// Throwing custom errors
function divide(a, b) {
    if (b === 0) {
        throw new Error("Divide by zero not allowed");
    }
    return a / b;
}
```

## Code Examples

### Basic Example: Error Types

```javascript
// ReferenceError
try {
    console.log(x);  // x declare nahi hai
} catch (error) {
    console.log("Error type:", error.name);     // ReferenceError
    console.log("Message:", error.message);     // x is not defined
    console.log("Stack:", error.stack);         // Full stack trace
}

// TypeError
try {
    let num = 5;
    num.toUpperCase();  // number ka uppercase? TypeError
} catch (error) {
    console.log("TypeError:", error.message);
}

// RangeError
try {
    let arr = new Array(-1);  // Negative array size
} catch (error) {
    console.log("RangeError:", error.message);
}

// Finally block
function readFile() {
    try {
        console.log("Opening file...");
        // Simulate error
        throw new Error("File corrupted!");
    } catch (error) {
        console.log("Error:", error.message);
        return "Default data";  // Even with return, finally runs!
    } finally {
        console.log("Closing file...");  // Will always run
    }
}

let data = readFile();
console.log("Data:", data);
```

**Line-by-line explanation:**
- References errors occur when accessing undeclared variables
- TypeError for wrong operations on wrong types
- RangeError for values outside allowed range
- `finally` block runs even if there's a `return` in `try` or `catch`

### Intermediate Example: Custom Validation

```javascript
class ValidationError extends Error {                 // 1
    constructor(message, field) {
        super(message);
        this.name = "ValidationError";
        this.field = field;
    }
}

function validateUser(user) {                         // 2
    if (!user.name || user.name.trim().length < 2) {
        throw new ValidationError("Name must be at least 2 characters", "name");
    }
    
    if (!user.email || !user.email.includes("@")) {
        throw new ValidationError("Invalid email format", "email");
    }
    
    if (user.age < 0 || user.age > 150) {
        throw new ValidationError("Age must be between 0 and 150", "age");
    }
    
    if (typeof user.age !== "number" || isNaN(user.age)) {
        throw new ValidationError("Age must be a valid number", "age");
    }
    
    return { valid: true, user };
}

function processUser(rawData) {                        // 3
    try {
        let result = validateUser(rawData);
        console.log("✅ User validated:", result.user.name);
        return result.user;
    } catch (error) {
        if (error instanceof ValidationError) {        // 4
            console.log(`❌ Validation failed at '${error.field}': ${error.message}`);
        } else {
            console.log("❌ Unexpected error:", error.message);
        }
        return null;
    } finally {
        console.log("📝 Validation attempt logged");
    }
}

// Testing
processUser({ name: "Anil", email: "anil@test.com", age: 25 });  // ✅
processUser({ name: "A", email: "invalid", age: -5 });           // ❌
processUser(null);  // ❌ Unexpected error
```

**Line-by-line explanation:**
- **Line 1**: Custom error class extending Error. Field property adds context.
- **Line 2-3**: Validation functions throw specific errors with field information.
- **Line 4**: `instanceof` check differentiates between validation and unexpected errors.

### Real World Example: API Call with Error Handling

```javascript
async function fetchUserData(userId) {                   // 1
    // Timeout controller
    const controller = new AbortController();             // 2
    const timeoutId = setTimeout(() => controller.abort(), 5000);
    
    try {
        console.log(`🔍 Fetching user ${userId}...`);
        
        let response = await fetch(                       // 3
            `https://api.example.com/users/${userId}`,
            { signal: controller.signal }
        );
        
        if (!response.ok) {                               // 4
            switch (response.status) {
                case 404:
                    throw new Error(`User ${userId} not found`);
                case 401:
                    throw new Error("Unauthorized access");
                case 500:
                    throw new Error("Server error, try later");
                default:
                    throw new Error(`HTTP error: ${response.status}`);
            }
        }
        
        let data = await response.json();                 // 5
        
        if (!data.name) {                                 // 6
            throw new Error("Invalid user data format");
        }
        
        return data;
        
    } catch (error) {
        if (error.name === "AbortError") {                // 7
            console.error("⏱️ Request timed out");
        } else {
            console.error("❌", error.message);
        }
        
        // Return fallback data
        return { name: "Guest", role: "viewer" };
        
    } finally {
        clearTimeout(timeoutId);                          // 8
        console.log("✅ Request completed");
    }
}

// Error handling wrapper for async functions
function withErrorHandling(fn, fallback) {               // 9
    return async function(...args) {
        try {
            return await fn(...args);
        } catch (error) {
            console.error(`Function ${fn.name} failed:`, error.message);
            return typeof fallback === "function" 
                ? fallback(error) 
                : fallback;
        }
    };
}

const safeFetch = withErrorHandling(fetchUserData, { name: "Guest" });
await safeFetch(123);
```

**Line-by-line explanation:**
- **Line 1-8**: Complete API call with error handling for timeout, HTTP errors, and data validation.
- **Line 2**: AbortController for timeout handling.
- **Line 4**: HTTP status code specific error messages.
- **Line 7**: Different error types handled differently.
- **Line 9**: HOF wrapper for error handling — reusable pattern.

## Memory Diagram

### try-catch-finally Flow

```
Normal Execution:
try → code runs → no error → skip catch → finally

Error Execution:
try → code runs → error → catch executes → finally

With Return in try/catch:
try → return → finally runs → return happens
catch → return → finally runs → return happens
```

### Error Object Structure

```
Error Object:
{
    name: "TypeError",
    message: "Cannot read property 'x' of undefined",
    stack: "TypeError: Cannot read property 'x' of undefined
            at Object.<anonymous> (file.js:10:15)
            at Module._compile (module.js:653:30)
            ...",
    // Custom properties if added
}
```

## Common Beginner Mistakes

### Mistake 1: Catching but not handling

```javascript
// ❌ Empty catch — error ignored!
try {
    riskyOperation();
} catch (e) {
    // Nothing! Error silently ignored
}

// ✅ Always handle or re-throw
try {
    riskyOperation();
} catch (e) {
    console.error(e);
    // Or: throw e; // re-throw
}
```

### Mistake 2: Using try-catch with JSON.parse

```javascript
// ❌ Error crashes app
let data = JSON.parse(invalidJSON);

// ✅ Safe parsing
try {
    let data = JSON.parse(invalidJSON);
} catch {
    data = {}; // fallback
}
```

## Interview Questions

### Theory Questions

1. try-catch-finally ka flow kya hai?
2. throw statement kya karta hai?
3. Custom errors kaise banate hain?
4. finally block kab run hota hai? Return ke baad bhi?

### Output Prediction Questions

```javascript
// Q1:
try {
    throw new Error("Oops!");
} catch (e) {
    console.log("Caught:", e.message);
} finally {
    console.log("Finally");
}

// Q2:
function test() {
    try {
        return "from try";
    } finally {
        console.log("Finally runs");
    }
}
console.log(test());
```

## Summary

### Key Points 📝

- **try**: Risky code wrap karo
- **catch**: Error handle karo
- **finally**: Hamesha chalega (cleanup)
- **throw**: Custom error create karo
- **Error types**: ReferenceError, TypeError, RangeError, SyntaxError
- **Custom errors**: Extend Error class
- **Error object**: name, message, stack
- **Best practice**: Always handle or re-throw

---

# Practice Questions

### Easy Question 1
Ek function divide(a, b) likho. Agar b=0 hai to error throw karo. try-catch se handle karo.

### Medium Question 1
Ek JSON parser banao jo safe parse kare. Invalid JSON pe error handle karke default object return kare.

### Hard Question 1
Ek retry mechanism banao — function ko 3 baar try karo agar fail ho. Har attempt ke beech 1 second wait karo.

---

**Next Chapter: DOM Manipulation** → JavaScript se HTML elements ko select, create, modify karna.