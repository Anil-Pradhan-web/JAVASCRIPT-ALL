# 07 - Arrays

## Why This Topic Matters

Arrays are **ordered collections** used everywhere. Almost any app you build will use arrays to store and manage lists of data.

Real-world use cases:
- **E-commerce**: Product list, cart items, orders history
- **Social Media**: Posts feed, followers list, comments
- **Music App**: Playlist, liked songs, albums
- **Dashboard**: Sales data for charts, user analytics

## Real World Analogy

Socho tumhare paas ek **backpack** hai 🎒

- **Array** = Backpack jisme multiple cheezein rakhi hain ordered way mein
  - Slot 0: Water bottle
  - Slot 1: Lunch box
  - Slot 2: Notebook
  - Slot 3: Pencil box

- Aap cheez nikal sakte ho, nayi cheez daal sakte ho, existing cheez replace kar sakte ho
- Har cheez ka ek **index** (position number) hai — 0 se start hota hai

## Theory (Hinglish)

### Array Kya Hai?

Array ek **ordered collection** hai jo multiple values ko ek hi variable mein store karta hai. Har value ka ek **index** hota hai (0 se start).

### Array Creation

```javascript
// Method 1: Array literal (preferred)
let fruits = ["Apple", "Banana", "Mango"];

// Method 2: Array constructor
let numbers = new Array(1, 2, 3);

// Method 3: Empty array
let empty = [];
```

### Accessing Elements

```javascript
let fruits = ["Apple", "Banana", "Mango"];
console.log(fruits[0]); // "Apple" — first element
console.log(fruits[2]); // "Mango" — third element
console.log(fruits[3]); // undefined — doesn't exist
```

### Array Properties

```javascript
let fruits = ["Apple", "Banana", "Mango"];
console.log(fruits.length); // 3
```

### Array Methods (Basic)

| Method | Description | Example |
|--------|-------------|---------|
| `push()` | End mein add karo | `arr.push(4)` |
| `pop()` | End se hatao | `arr.pop()` |
| `unshift()` | Start mein add karo | `arr.unshift(0)` |
| `shift()` | Start se hatao | `arr.shift()` |
| `indexOf()` | Element ka index do | `arr.indexOf(2)` |
| `includes()` | Element hai ya nahi | `arr.includes(5)` |
| `join()` | Array ko string banao | `arr.join("-")` |
| `reverse()` | Array ulta karo | `arr.reverse()` |
| `concat()` | Do arrays jodo | `arr1.concat(arr2)` |
| `slice()` | Part copy karo | `arr.slice(1, 3)` |
| `splice()` | Add/remove elements | `arr.splice(1, 0, "new")` |

## Syntax

```javascript
// Create
let arr = [1, 2, 3, 4, 5];

// Access
console.log(arr[0]); // first element
console.log(arr[arr.length - 1]); // last element

// Modify
arr[1] = 20; // change element at index 1

// Add/Remove
arr.push(6); // add at end
arr.pop(); // remove from end
arr.unshift(0); // add at start
arr.shift(); // remove from start
```

## Code Examples

### Basic Example

```javascript
// Array basics
let colors = ["Red", "Green", "Blue"];    // 1

console.log(colors);                      // ["Red", "Green", "Blue"]
console.log(colors.length);               // 3
console.log(colors[0]);                   // "Red"
console.log(colors[colors.length - 1]);   // "Blue" — last element

// Modify
colors[1] = "Yellow";                     // 2
console.log(colors);                      // ["Red", "Yellow", "Blue"]

// Add elements
colors.push("Purple");                    // 3
console.log(colors);                      // ["Red", "Yellow", "Blue", "Purple"]

colors.unshift("Orange");                 // 4
console.log(colors);                      // ["Orange", "Red", "Yellow", "Blue", "Purple"]

// Remove elements
let last = colors.pop();                  // 5
console.log(last);                        // "Purple"
console.log(colors);                      // ["Orange", "Red", "Yellow", "Blue"]

let first = colors.shift();              // 6
console.log(first);                       // "Orange"
console.log(colors);                      // ["Red", "Yellow", "Blue"]

// Check elements
console.log(colors.includes("Red"));      // true
console.log(colors.indexOf("Blue"));      // 2
console.log(colors.indexOf("Pink"));      // -1 (not found)
```

**Line-by-line explanation:**
- **Line 1**: Array literal syntax — square brackets `[]` se array bana rahe hain. 3 strings hain.
- **Line 2**: Array mutable hai — `colors[1]` ko "Yellow" se replace kar diya.
- **Line 3**: `push()` — array ke end mein ek naya element add karta hai. Length increase ho jati hai.
- **Line 4**: `unshift()` — array ke start mein element add karta hai. Baaki elements shift ho jaate hain.
- **Line 5**: `pop()` — last element remove karta hai aur use return karta hai.
- **Line 6**: `shift()` — first element remove karta hai aur return karta hai.

### Intermediate Example

```javascript
// Array manipulation
let numbers = [3, 1, 4, 1, 5, 9, 2, 6];   // 1

// Copy array
let copy1 = [...numbers];                  // 2 — spread operator
let copy2 = numbers.slice();               // 3 — slice method

// Join arrays
let moreNumbers = [10, 20];                // 4
let allNumbers = numbers.concat(moreNumbers); // 5
console.log(allNumbers);                    // [3,1,4,1,5,9,2,6,10,20]

// Slice — part of array copy karna
let firstThree = numbers.slice(0, 3);      // 6
console.log(firstThree);                    // [3, 1, 4]

let lastTwo = numbers.slice(-2);           // 7
console.log(lastTwo);                       // [2, 6]

// Splice — remove + insert (mutates original!)
let removed = numbers.splice(2, 2);        // 8
console.log(removed);                       // [4, 1]
console.log(numbers);                       // [3, 1, 5, 9, 2, 6]

numbers.splice(1, 0, 100, 200);            // 9 — insert at index 1
console.log(numbers);                       // [3, 100, 200, 1, 5, 9, 2, 6]

// Sort (by default — alphabetically)
let unsorted = [5, 2, 10, 1, 20];          // 10
unsorted.sort();
console.log(unsorted);                      // [1, 10, 2, 20, 5] — string sort!

// Numeric sort
unsorted.sort((a, b) => a - b);            // 11
console.log(unsorted);                      // [1, 2, 5, 10, 20]
```

**Line-by-line explanation:**
- **Line 1**: Array with 8 numbers.
- **Line 2**: Spread operator `...` se array copy kiya — yeh ek nayi array banata hai, reference nahi.
- **Line 3**: `slice()` bhi nayi array return karta hai. (`slice()` bina arguments ke poori array copy karta hai)
- **Line 4-5**: `concat()` do arrays ko jod kar ek nayi array return karta hai. Original arrays change nahi hote.
- **Line 6**: `slice(0, 3)` — index 0 se 2 tak (3 exclusive). [3,1,4] return karega.
- **Line 7**: `slice(-2)` — last 2 elements. Negative index end se count karta hai.
- **Line 8**: `splice(2, 2)` — index 2 se 2 elements remove karo. Yeh **original array modify karta hai**!
- **Line 9**: `splice(1, 0, 100, 200)` — index 1 pe 0 elements remove karo aur 100, 200 insert karo.
- **Line 10**: Default `sort()` — lexicographic (alphabetical) sort. 2 > 10 string comparison mein!
- **Line 11**: Numeric sort — compare function `a - b` ascending order deta hai.

### Real World Example: Music Playlist Manager

```javascript
// Music Playlist Manager
let playlist = [];                           // 1

// --- Helper Functions ---
function addSong(title, artist, duration) {  // 2
    let song = { title, artist, duration };  // 3 — shorthand property
    playlist.push(song);
    console.log(`✅ "${title}" added to playlist`);
}

function removeSong(title) {                 // 4
    let index = playlist.findIndex(song => song.title === title);
    if (index !== -1) {
        let removed = playlist.splice(index, 1);
        console.log(`🗑️ "${removed[0].title}" removed`);
    } else {
        console.log(`❌ "${title}" not found`);
    }
}

function displayPlaylist() {                 // 5
    if (playlist.length === 0) {
        console.log("📭 Playlist is empty");
        return;
    }
    console.log("\n=== 🎵 MY PLAYLIST ===");
    for (let i = 0; i < playlist.length; i++) {
        let s = playlist[i];
        console.log(`${i + 1}. ${s.title} — ${s.artist} (${s.duration}s)`);
    }
    console.log(`Total: ${playlist.length} songs`);
}

function getTotalDuration() {                // 6
    let total = 0;
    for (let song of playlist) {
        total += song.duration;
    }
    return total;
}

function shufflePlaylist() {                 // 7
    // Fisher-Yates shuffle algorithm
    for (let i = playlist.length - 1; i > 0; i--) {
        let j = Math.floor(Math.random() * (i + 1));
        [playlist[i], playlist[j]] = [playlist[j], playlist[i]]; // swap
    }
    console.log("🔀 Playlist shuffled!");
}

// --- Using the Playlist ---
addSong("Blinding Lights", "The Weeknd", 200);   // 8
addSong("Shape of You", "Ed Sheeran", 235);
addSong("Bohemian Rhapsody", "Queen", 355);
addSong("Stairway to Heaven", "Led Zeppelin", 482);

displayPlaylist();                                 // 9

console.log(`\n⏱️ Total Duration: ${getTotalDuration()}s (${Math.round(getTotalDuration()/60)} min)`);

removeSong("Shape of You");                       // 10
displayPlaylist();

shufflePlaylist();                                // 11
displayPlaylist();
```

**Line-by-line explanation:**
- **Line 1**: Empty array se start kiya.
- **Line 2**: Arrow function jo song object banata hai aur push karta hai.
- **Line 3**: Object shorthand — `{ title, artist, duration }` = `{ title: title, artist: artist, duration: duration }`.
- **Line 4**: `findIndex()` — callback function ek condition check karta hai. Jahan match mile woh index return karta hai. `splice(index, 1)` se remove karte hain.
- **Line 5**: For loop se saare songs display. Template literal use ho raha hai.
- **Line 6**: `for...of` loop — directly values iterate karta hai. Total duration calculate karta hai.
- **Line 7**: Fisher-Yates shuffle — array ke elements randomly swap karta hai. Destructuring `[a, b] = [b, a]` se swap.
- **Line 8-11**: Functions call kar rahe hain to demonstrate sab kuch.

## Memory Diagram

### Array in Memory

```
let fruits = ["Apple", "Banana", "Mango"];

Stack Memory:
┌──────────────┬──────────┐
│ Variable     │ Value    │
├──────────────┼──────────┤
│ fruits       │ ref123   │
└──────────────┴──────────┘

Heap Memory:
ref123 → ┌─────────────────────────┐
         │ Index │ Value           │
         ├───────┼─────────────────┤
         │ 0     │ "Apple"         │
         │ 1     │ "Banana"        │
         │ 2     │ "Mango"         │
         │ length│ 3               │
         └───────┴─────────────────┘

Array is Reference Type — fruits variable mein array ka
address (reference) store hai, actual data heap mein hai.
```

### Array Copy — Deep vs Shallow

```
let original = [1, 2, 3];

Shallow Copy (spread...):
let copy = [...original];

Memory:
original → [1, 2, 3]  (different array, same values)
copy     → [1, 2, 3]  (different array)

--- BUT With Nested Arrays ---
let nested = [[1, 2], [3, 4]];
let shallowCopy = [...nested];

nested[0][0] = 99;
console.log(shallowCopy[0][0]); // 99! — BAD!

Shallow copy only copies first level.
Inner arrays ka reference copy hota hai.
```

## Common Beginner Mistakes

### Mistake 1: const array ko modify karna

```javascript
// ❌ Confusion
const arr = [1, 2, 3];
arr = [4, 5, 6]; // ❌ TypeError — can't reassign const

// ✅ Allowed
arr.push(4);     // ✅ — modifying content is fine
arr[0] = 10;     // ✅ — modifying content is fine
arr.pop();       // ✅ — modifying content is fine
```

### Mistake 2: Reference copy vs value copy

```javascript
let arr1 = [1, 2, 3];

// ❌ Dono same array ko point karte hain
let arr2 = arr1;
arr2.push(4);
console.log(arr1); // [1, 2, 3, 4] — arr1 bhi change ho gaya!

// ✅ Proper copy
let arr3 = [...arr1]; // or arr1.slice()
arr3.push(5);
console.log(arr1); // [1, 2, 3, 4] — unaffected
```

### Mistake 3: Array index out of bounds

```javascript
let arr = [10, 20, 30];

// ❌ Index out of bounds
console.log(arr[5]);  // undefined — no error, but unexpected

// ✅ Check length first
if (arr.length > 5) {
    console.log(arr[5]);
} else {
    console.log("Index out of bounds");
}
```

### Mistake 4: sort() without compare function

```javascript
let nums = [5, 2, 10, 1, 20];

// ❌ Default sort — string comparison!
nums.sort();
console.log(nums); // [1, 10, 2, 20, 5]

// ✅ Numeric sort
nums.sort((a, b) => a - b);
console.log(nums); // [1, 2, 5, 10, 20]
```

## Behind The Scenes

### Array Implementation in V8 Engine

```
JavaScript arrays are NOT like traditional arrays.

Traditional arrays:
- Fixed size
- Contiguous memory blocks
- Same type elements

JavaScript arrays:
- Dynamic size
- Actually OBJECTS with numeric keys!
- Can hold mixed types

Internally, V8 optimizes:
1. Small arrays → actual contiguous array
2. Large/sparse arrays → hash table (like object)

This is why:
- arr[0] is actually like obj["0"]
- arr.length auto-grows
- arr[-1] works (adds a property, not array element)
```

### Array vs Object — Behind the Scenes

```
let arr = [1, 2, 3];
let obj = {0: 1, 1: 2, 2: 3};

Both are similar internally!
But array has special methods (push, pop, etc.)
And array has length property that auto-updates.
```

## Interview Questions

### Theory Questions

1. Array aur Object mein kya difference hai? Kab kaunsa use karna chahiye?
2. `slice()` aur `splice()` mein kya difference hai?
3. Spread operator `...` se array copy kaise karte hain? Is it deep copy?
4. `push()` vs `unshift()` — performance wise kaunsa fast hai aur kyun?
5. `const` array mein `push()` kyun allowed hai?

### Output Prediction Questions

```javascript
// Q1:
let arr = [1, 2, 3];
let copy = arr;
copy.push(4);
console.log(arr.length);

// Q2:
let a = [1, 2, 3];
let b = a.slice();
b[0] = 100;
console.log(a[0]);

// Q3:
console.log([1, 2, 3, 4, 5].splice(1, 2));
console.log([1, 2, 3, 4, 5].slice(1, 2));

// Q4:
let fruits = ["Apple", "Banana"];
fruits[5] = "Mango";
console.log(fruits.length);
console.log(fruits[3]);

// Q5:
console.log([10, 2, 30].sort());
```

### Scenario Questions

1. Ek function `removeDuplicates` likho jo ek array lega aur duplicate values hata kar nayi array return karega.

2. Ek 2D array (matrix) ko transpose karna hai. Rows ko columns mein convert karo.
   - Input: `[[1,2],[3,4],[5,6]]`
   - Output: `[[1,3,5],[2,4,6]]`

## Summary

### Key Points 📝

- **Array** = Ordered collection, zero-indexed
- **Creation**: `[]` (preferred), `new Array()`
- **Properties**: `length`
- **Mutating Methods**: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`
- **Non-mutating Methods**: `slice`, `concat`, `join`, `indexOf`, `includes`
- **Arrays are Objects** internally — `typeof []` = "object"
- **Copy**: `[...arr]` or `arr.slice()` for shallow copy
- **Reference Type**: Assignment copies reference, not actual data
- **sort()**: Default is alphabetical → use compare function for numbers
- **Performance**: `push/pop` are fast, `shift/unshift` are slow (re-indexing)

### Array Operations Cheatsheet

```javascript
let arr = [1, 2, 3, 4, 5];

// CRUD operations
arr.push(6)          // Create at end
arr.unshift(0)       // Create at start
arr[1] = 99          // Update
arr.pop()            // Delete from end
arr.shift()          // Delete from start
delete arr[2]        // Delete but leaves hole

// Information
arr.length           // Size
arr.indexOf(3)       // Find index
arr.includes(5)      // Check existence

// Transformations
arr.slice(1, 3)      // Extract portion
arr.splice(1, 1)     // Remove at index
arr.concat([6,7])    // Merge arrays
[...arr, 6, 7]       // Spread merge
```

---

# Practice Questions

### Easy Question 1
Ek array `[1, 2, 3, 4, 5]` hai. Ismein 6 ko end mein add karo, 0 ko start mein add karo, aur 3 ko remove karo. Final array console mein print karo.

### Easy Question 2
Do arrays `[1, 2, 3]` aur `[4, 5, 6]` ko merge karo, phir result ko string mein convert karo with separator `" - "`. Output: `"1 - 2 - 3 - 4 - 5 - 6"`

### Medium Question 1
Ek function `rotateArray` likho jo ek array aur ek number k lega. Array ko k baar right rotate karna hai.
- Input: `([1, 2, 3, 4, 5], 2)`
- Output: `[4, 5, 1, 2, 3]`
(Hint: pop + unshift k baar, ya slice + concat use karo)

### Hard Question 1
Ek **Matrix Spiral** program likho:
Ek N×N matrix (2D array) do aur elements ko spiral order mein read karo.
- Input: `[[1,2,3],[4,5,6],[7,8,9]]`
- Output: `[1,2,3,6,9,8,7,4,5]`

(Hint: Four pointers use karo — top, bottom, left, right. Bounds ko gradually shrink karo.)

---

**Next Chapter: Strings** → String methods, template literals, aur string manipulation techniques.