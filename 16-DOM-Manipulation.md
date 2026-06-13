# 16 - DOM Manipulation

## Why This Topic Matters

DOM (Document Object Model) Manipulation is how JavaScript **interacts with HTML**. Without DOM, aap sirf console mein code likh sakte ho — web page ko change nahi kar sakte.

Real-world use cases:
- **Dynamic Content**: News feed, product list load karna
- **Form Validation**: Real-time error messages dikhana
- **Animations**: Element ko move, hide, show karna
- **Single Page Apps**: React, Vue, Angular — sab DOM manipulate karte hain

## Real World Analogy

Socho tum ek **puppeteer** (katputli wala) ho 🎭

- **HTML** = Katputli ka danda (structure)
- **CSS** = Katputli ki dress (styling)
- **DOM API** = Tumhare haath mein **doriyaan** — jinhein kheenchkar tum katputli ko nachate ho
  - `document.querySelector()` = Dhundho konsi katputli
  - `element.textContent` = Uski awaaz badlo
  - `element.style` = Uski dress badlo
  - `element.appendChild()` = Nayi katputli jodo
  - `element.remove()` = Katputli hatao

## Theory (Hinglish)

### DOM Kya Hai?

DOM ek **tree structure** hai jo browser ne HTML se banaya hai. JavaScript is tree ko access kar sakti hai aur nodes ko add/edit/delete kar sakti hai.

```
Document
  └── html
       ├── head
       │    ├── title
       │    └── meta
       └── body
            ├── h1
            ├── div
            │    ├── p
            │    └── span
            └── script
```

### Selecting Elements

```javascript
// Single element
document.getElementById("myId");           // By ID
document.querySelector(".myClass");        // CSS selector (first match)

// Multiple elements
document.getElementsByClassName("myClass"); // Live HTMLCollection
document.getElementsByTagName("div");       // Live HTMLCollection
document.querySelectorAll(".myClass");      // Static NodeList
```

### Creating & Modifying Elements

```javascript
// Create
let div = document.createElement("div");
let text = document.createTextNode("Hello");

// Add content
element.textContent = "Text only (safe)";
element.innerHTML = "<span>HTML (dangerous)</span>";

// Attributes
element.setAttribute("class", "myClass");
element.getAttribute("class");
element.removeAttribute("class");
element.id = "myId";
element.className = "myClass";

// Styles
element.style.color = "red";
element.style.backgroundColor = "blue";
element.style.cssText = "color: red; background: blue;";

// ClassList
element.classList.add("active");
element.classList.remove("hidden");
element.classList.toggle("visible");
element.classList.contains("active"); // boolean
```

### Traversing DOM

```javascript
let el = document.querySelector(".myClass");

el.parentElement        // Parent element
el.children             // HTMLCollection of children
el.firstElementChild    // First child
el.lastElementChild     // Last child
el.nextElementSibling   // Next sibling
el.previousElementSibling // Previous sibling
el.closest(".container") // Nearest ancestor matching selector
```

### Inserting Elements

```javascript
parent.appendChild(child);           // End mein add
parent.insertBefore(newChild, refChild); // Ref se pehle add
parent.replaceChild(newChild, oldChild); // Replace
parent.prepend(child);               // Start mein add (ES6)
parent.append(child);                // End mein add (ES6)
child.remove();                      // Self-remove (ES6)
element.insertAdjacentHTML("beforeend", "<p>Hi</p>"); // Fast!
```

## Code Examples

### Basic Example

```html
<!DOCTYPE html>
<html>
<head><title>DOM Demo</title></head>
<body>
    <h1 id="title">Hello World</h1>
    <div class="container">
        <p class="text">Paragraph 1</p>
        <p class="text">Paragraph 2</p>
    </div>
    <ul id="list"></ul>
    <script src="script.js"></script>
</body>
</html>
```

```javascript
// 1. Select elements
let title = document.getElementById("title");
let container = document.querySelector(".container");
let paragraphs = document.querySelectorAll(".text");
let list = document.querySelector("#list");

// 2. Modify content
title.textContent = "DOM Manipulation!";
title.style.color = "blue";
title.classList.add("highlight");

// 3. Create and add elements
let newItem = document.createElement("li");
newItem.textContent = "Item 1";
list.appendChild(newItem);

// 4. Multiple items
for (let i = 2; i <= 5; i++) {
    let li = document.createElement("li");
    li.textContent = `Item ${i}`;
    li.style.color = i % 2 === 0 ? "green" : "orange";
    list.appendChild(li);
}

// 5. Remove element
// paragraphs[0].remove();

// 6. Event (basic)
title.addEventListener("click", () => {
    alert("Title clicked!");
});
```

### Intermediate Example: Dynamic Table

```javascript
const data = [
    { name: "Anil", age: 25, city: "Delhi" },
    { name: "Priya", age: 22, city: "Mumbai" },
    { name: "Rahul", age: 28, city: "Bangalore" }
];

function createTable(data) {
    // Create table
    let table = document.createElement("table");
    table.style.borderCollapse = "collapse";
    table.style.width = "100%";
    
    // Create header
    let thead = document.createElement("thead");
    let headerRow = document.createElement("tr");
    
    Object.keys(data[0]).forEach(key => {
        let th = document.createElement("th");
        th.textContent = key.toUpperCase();
        th.style.border = "1px solid #ddd";
        th.style.padding = "8px";
        th.style.backgroundColor = "#f4f4f4";
        headerRow.appendChild(th);
    });
    
    thead.appendChild(headerRow);
    table.appendChild(thead);
    
    // Create body
    let tbody = document.createElement("tbody");
    
    data.forEach(item => {
        let row = document.createElement("tr");
        
        Object.values(item).forEach(value => {
            let td = document.createElement("td");
            td.textContent = value;
            td.style.border = "1px solid #ddd";
            td.style.padding = "8px";
            row.appendChild(td);
        });
        
        // Highlight on hover
        row.addEventListener("mouseenter", () => {
            row.style.backgroundColor = "#f0f0f0";
        });
        row.addEventListener("mouseleave", () => {
            row.style.backgroundColor = "";
        });
        
        tbody.appendChild(row);
    });
    
    table.appendChild(tbody);
    return table;
}

document.body.appendChild(createTable(data));
```

### Real World Example: To-Do App (DOM Version)

```javascript
// Complete To-Do App using DOM
class TodoApp {
    constructor(containerId) {
        this.container = document.getElementById(containerId);
        this.todos = [];
        this.render();
    }
    
    render() {
        this.container.innerHTML = `
            <div class="todo-app">
                <h2>📝 My Todo List</h2>
                <div class="input-group">
                    <input type="text" id="todoInput" placeholder="Add a new task...">
                    <button id="addBtn">Add</button>
                </div>
                <ul id="todoList"></ul>
                <div class="stats">
                    <span id="todoCount">0 tasks</span>
                </div>
            </div>
        `;
        
        this.input = this.container.querySelector("#todoInput");
        this.addBtn = this.container.querySelector("#addBtn");
        this.list = this.container.querySelector("#todoList");
        this.count = this.container.querySelector("#todoCount");
        
        this.addBtn.addEventListener("click", () => this.addTodo());
        this.input.addEventListener("keypress", (e) => {
            if (e.key === "Enter") this.addTodo();
        });
    }
    
    addTodo() {
        let text = this.input.value.trim();
        if (!text) return;
        
        this.todos.push({ id: Date.now(), text, completed: false });
        this.input.value = "";
        this.updateList();
    }
    
    toggleTodo(id) {
        let todo = this.todos.find(t => t.id === id);
        if (todo) todo.completed = !todo.completed;
        this.updateList();
    }
    
    deleteTodo(id) {
        this.todos = this.todos.filter(t => t.id !== id);
        this.updateList();
    }
    
    updateList() {
        this.list.innerHTML = "";
        
        this.todos.forEach(todo => {
            let li = document.createElement("li");
            li.className = todo.completed ? "completed" : "";
            
            let checkbox = document.createElement("input");
            checkbox.type = "checkbox";
            checkbox.checked = todo.completed;
            checkbox.addEventListener("change", () => this.toggleTodo(todo.id));
            
            let span = document.createElement("span");
            span.textContent = todo.text;
            
            let deleteBtn = document.createElement("button");
            deleteBtn.textContent = "❌";
            deleteBtn.className = "delete-btn";
            deleteBtn.addEventListener("click", () => this.deleteTodo(todo.id));
            
            li.appendChild(checkbox);
            li.appendChild(span);
            li.appendChild(deleteBtn);
            this.list.appendChild(li);
        });
        
        this.count.textContent = `${this.todos.length} tasks`;
    }
}

// Usage: new TodoApp("app");
```

## Common Beginner Mistakes

### Mistake 1: Multiple elements with same ID

```javascript
// ❌ ID unique hona chahiye!
document.getElementById("myId"); // Sirf pehla element return karega

// ✅ Class use karo multiple elements ke liye
document.querySelectorAll(".myClass");
```

### Mistake 2: innerHTML vs textContent

```javascript
// ❌ innerHTML with user input = XSS vulnerability
element.innerHTML = userInput; // User "<script>alert('hack')</script>" daal sakta hai

// ✅ textContent safe hai
element.textContent = userInput; // Text as text, HTML parse nahi hoga
```

## Summary

### Key Points 📝

- **DOM** = HTML ka tree representation
- **Select**: `querySelector`, `getElementById`, `querySelectorAll`
- **Create**: `document.createElement`, `textContent`
- **Modify**: `textContent`, `innerHTML`, `style`, `classList`
- **Insert**: `appendChild`, `append`, `prepend`, `insertAdjacentHTML`
- **Remove**: `remove()`, `removeChild`
- **Traverse**: `parentElement`, `children`, `nextElementSibling`
- **Performance**: Batch DOM updates, use `DocumentFragment` for many inserts

---

# Practice Questions

### Easy Question 1
Ek button banao HTML mein. JavaScript se button click karne par `h1` ka text change ho.

### Medium Question 1
Ek dynamic list banao. Ek input field aur add button ho. User text type kare, add button pe list mein add ho.

### Hard Question 1
Ek dynamic table banao jo API se data le kar render kare (mock data use karo). Sortable columns banao — click on header to sort.

---

**Next Chapter: Events** → Event listeners, event object, event bubbling, delegation.