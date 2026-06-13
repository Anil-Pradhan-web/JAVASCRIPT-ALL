# 31 - Mini Projects

## Project 1: Calculator

### Features
- Basic operations: +, -, ×, ÷
- Clear (AC), Decimal point, Backspace
- Keyboard support
- Error handling (divide by zero)

### Folder Structure
```
calculator/
├── index.html
├── style.css
└── script.js
```

### Step-by-Step Implementation

**Step 1: HTML Structure**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="calculator">
        <div class="display" id="display">0</div>
        <div class="buttons">
            <button onclick="clearAll()">AC</button>
            <button onclick="deleteLast()">⌫</button>
            <button onclick="append('%')">%</button>
            <button onclick="append('/')">÷</button>
            
            <button onclick="append('7')">7</button>
            <button onclick="append('8')">8</button>
            <button onclick="append('9')">9</button>
            <button onclick="append('*')">×</button>
            
            <button onclick="append('4')">4</button>
            <button onclick="append('5')">5</button>
            <button onclick="append('6')">6</button>
            <button onclick="append('-')">−</button>
            
            <button onclick="append('1')">1</button>
            <button onclick="append('2')">2</button>
            <button onclick="append('3')">3</button>
            <button onclick="append('+')">+</button>
            
            <button onclick="append('0')" class="span-two">0</button>
            <button onclick="append('.')">.</button>
            <button onclick="calculate()">=</button>
        </div>
    </div>
    <script src="script.js"></script>
</body>
</html>
```

**Step 2: JavaScript Logic**
```javascript
let display = document.getElementById("display");
let currentInput = "0";
let previousInput = "";
let operator = null;
let shouldResetDisplay = false;

function append(value) {
    if (shouldResetDisplay) {
        currentInput = "";
        shouldResetDisplay = false;
    }
    if (value === "." && currentInput.includes(".")) return;
    if (currentInput === "0" && value !== ".") {
        currentInput = value;
    } else {
        currentInput += value;
    }
    updateDisplay();
}

function clearAll() {
    currentInput = "0";
    previousInput = "";
    operator = null;
    updateDisplay();
}

function deleteLast() {
    currentInput = currentInput.slice(0, -1) || "0";
    updateDisplay();
}

function chooseOperation(op) {
    if (operator !== null) calculate();
    previousInput = currentInput;
    operator = op;
    shouldResetDisplay = true;
}

function calculate() {
    let result;
    let prev = parseFloat(previousInput);
    let current = parseFloat(currentInput);
    
    if (isNaN(prev) || isNaN(current)) return;
    
    switch (operator) {
        case "+": result = prev + current; break;
        case "-": result = prev - current; break;
        case "*": result = prev * current; break;
        case "/": 
            result = current === 0 ? "Error" : prev / current;
            break;
        case "%": result = prev % current; break;
        default: return;
    }
    
    currentInput = result.toString();
    operator = null;
    previousInput = "";
    updateDisplay();
}

function updateDisplay() {
    display.textContent = currentInput;
}

// Keyboard support
document.addEventListener("keydown", (e) => {
    if (e.key >= "0" && e.key <= "9") append(e.key);
    if (e.key === ".") append(".");
    if (e.key === "+" || e.key === "-" || e.key === "*" || e.key === "/") {
        chooseOperation(e.key);
    }
    if (e.key === "Enter" || e.key === "=") calculate();
    if (e.key === "Backspace") deleteLast();
    if (e.key === "Escape") clearAll();
});
```

### Concepts Used
- DOM manipulation, Event handling, Keyboard events
- Functions, Conditionals, Switch statements
- String/Number conversion

### Suggested Improvements
- Add memory functions (M+, M-, MR, MC)
- Dark/light theme toggle
- History of calculations
- Scientific calculator mode

---

## Project 2: To-Do App

### Features
- Add/Delete tasks
- Mark as complete
- Filter (All, Active, Completed)
- LocalStorage persistence
- Task counter

### Folder Structure
```
todo-app/
├── index.html
├── style.css
└── script.js
```

### Step-by-Step Implementation

```html
<!DOCTYPE html>
<html>
<head>
    <title>Todo App</title>
</head>
<body>
    <div class="todo-container">
        <h1>📝 My Todo List</h1>
        <div class="input-group">
            <input type="text" id="todoInput" placeholder="Add a new task...">
            <button id="addBtn">Add</button>
        </div>
        
        <div class="filters">
            <button class="filter active" data-filter="all">All</button>
            <button class="filter" data-filter="active">Active</button>
            <button class="filter" data-filter="completed">Completed</button>
        </div>
        
        <ul id="todoList"></ul>
        
        <div class="footer">
            <span id="taskCount">0 tasks left</span>
            <button id="clearCompleted">Clear Completed</button>
        </div>
    </div>
    <script src="script.js"></script>
</body>
</html>
```

```javascript
// script.js
let todos = JSON.parse(localStorage.getItem("todos")) || [];
let currentFilter = "all";

const todoInput = document.getElementById("todoInput");
const addBtn = document.getElementById("addBtn");
const todoList = document.getElementById("todoList");
const taskCount = document.getElementById("taskCount");

// Add todo
function addTodo() {
    const text = todoInput.value.trim();
    if (!text) return;
    
    todos.push({
        id: Date.now(),
        text,
        completed: false,
        createdAt: new Date().toISOString()
    });
    
    todoInput.value = "";
    saveAndRender();
}

// Toggle complete
function toggleTodo(id) {
    todos = todos.map(todo =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
    );
    saveAndRender();
}

// Delete todo
function deleteTodo(id) {
    todos = todos.filter(todo => todo.id !== id);
    saveAndRender();
}

// Filter
function setFilter(filter) {
    currentFilter = filter;
    document.querySelectorAll(".filter").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.filter === filter);
    });
    render();
}

// Clear completed
function clearCompleted() {
    todos = todos.filter(todo => !todo.completed);
    saveAndRender();
}

// Get filtered todos
function getFilteredTodos() {
    switch (currentFilter) {
        case "active": return todos.filter(t => !t.completed);
        case "completed": return todos.filter(t => t.completed);
        default: return todos;
    }
}

// Save to localStorage and render
function saveAndRender() {
    localStorage.setItem("todos", JSON.stringify(todos));
    render();
}

// Render
function render() {
    const filtered = getFilteredTodos();
    const activeCount = todos.filter(t => !t.completed).length;
    
    todoList.innerHTML = filtered.map(todo => `
        <li class="${todo.completed ? 'completed' : ''}">
            <input type="checkbox" ${todo.completed ? 'checked' : ''} 
                   onchange="toggleTodo(${todo.id})">
            <span>${todo.text}</span>
            <button onclick="deleteTodo(${todo.id})">🗑️</button>
        </li>
    `).join("");
    
    taskCount.textContent = `${activeCount} task${activeCount !== 1 ? 's' : ''} left`;
}

// Event listeners
addBtn.addEventListener("click", addTodo);
todoInput.addEventListener("keypress", (e) => {
    if (e.key === "Enter") addTodo();
});

document.querySelectorAll(".filter").forEach(btn => {
    btn.addEventListener("click", () => setFilter(btn.dataset.filter));
});

document.getElementById("clearCompleted").addEventListener("click", clearCompleted);

// Initial render
render();
```

### Concepts Used
- CRUD operations on arrays
- LocalStorage for persistence
- Event delegation, Filtering
- Template literals for HTML generation

### Suggested Improvements
- Drag-and-drop reordering
- Due dates with calendar picker
- Categories/tags
- Search functionality

---

## Project 3: Weather App

### Features
- Search by city name
- Display temperature, humidity, wind speed
- Weather icon based on condition
- 5-day forecast
- Recent searches

### Folder Structure
```
weather-app/
├── index.html
├── style.css
└── script.js
```

### Step-by-Step Implementation

```javascript
// script.js
const API_KEY = "YOUR_API_KEY"; // Get from openweathermap.org
const API_URL = "https://api.openweathermap.org/data/2.5";

const searchInput = document.getElementById("searchInput");
const searchBtn = document.getElementById("searchBtn");
const weatherDisplay = document.getElementById("weatherDisplay");

async function getWeatherData(city) {
    try {
        const response = await fetch(
            `${API_URL}/weather?q=${city}&appid=${API_KEY}&units=metric`
        );
        
        if (!response.ok) {
            throw new Error(response.status === 404 ? "City not found" : "API error");
        }
        
        return await response.json();
    } catch (error) {
        console.error("Weather fetch failed:", error);
        showError(error.message);
        return null;
    }
}

async function getForecast(city) {
    try {
        const response = await fetch(
            `${API_URL}/forecast?q=${city}&appid=${API_KEY}&units=metric`
        );
        if (!response.ok) return null;
        return await response.json();
    } catch (error) {
        return null;
    }
}

function displayWeather(data) {
    const html = `
        <div class="weather-card">
            <h2>${data.name}, ${data.sys.country}</h2>
            <div class="temp">${Math.round(data.main.temp)}°C</div>
            <div class="weather-condition">
                <img src="https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png" 
                     alt="${data.weather[0].description}">
                <span>${data.weather[0].main}</span>
            </div>
            <div class="details">
                <div>💧 Humidity: ${data.main.humidity}%</div>
                <div>💨 Wind: ${data.wind.speed} m/s</div>
                <div>🌡️ Feels like: ${Math.round(data.main.feels_like)}°C</div>
            </div>
        </div>
    `;
    weatherDisplay.innerHTML = html;
}

function showError(message) {
    weatherDisplay.innerHTML = `<div class="error">❌ ${message}</div>`;
}

async function searchWeather() {
    const city = searchInput.value.trim();
    if (!city) return;
    
    const data = await getWeatherData(city);
    if (data) displayWeather(data);
}

searchBtn.addEventListener("click", searchWeather);
searchInput.addEventListener("keypress", (e) => {
    if (e.key === "Enter") searchWeather();
});

// Save recent searches
function saveRecentSearch(city) {
    let recent = JSON.parse(localStorage.getItem("recentSearches") || "[]");
    recent = recent.filter(c => c !== city);
    recent.unshift(city);
    if (recent.length > 5) recent.pop();
    localStorage.setItem("recentSearches", JSON.stringify(recent));
}
```

### Concepts Used
- Async/Await for API calls
- Fetch API, Error handling
- DOM manipulation, LocalStorage
- API integration

### Suggested Improvements
- Geolocation (auto-detect user location)
- Hourly forecast
- Charts for temperature trends
- Background images based on weather

---

## Project 4: Quiz App

### Features
- Multiple choice questions
- Timer per question
- Score tracking
- Progress bar
- Review answers

```javascript
const quizData = [
    {
        question: "What does DOM stand for?",
        options: ["Document Object Model", "Data Object Model", "Document Oriented Model", "Digital Output Management"],
        correct: 0
    },
    {
        question: "Which method adds an element to the end of an array?",
        options: ["pop()", "push()", "shift()", "unshift()"],
        correct: 1
    },
    {
        question: "What is the typeof null in JavaScript?",
        options: ["null", "undefined", "object", "boolean"],
        correct: 2
    }
];

let currentQuestion = 0;
let score = 0;
let timeLeft = 15;
let timer;

function startQuiz() {
    currentQuestion = 0;
    score = 0;
    showQuestion();
}

function showQuestion() {
    const q = quizData[currentQuestion];
    document.getElementById("question").textContent = q.question;
    
    const optionsHtml = q.options.map((opt, i) => `
        <button class="option" onclick="selectAnswer(${i})">
            ${opt}
        </button>
    `).join("");
    
    document.getElementById("options").innerHTML = optionsHtml;
    document.getElementById("progress").textContent = 
        `Question ${currentQuestion + 1} of ${quizData.length}`;
    
    startTimer();
}

function selectAnswer(index) {
    clearInterval(timer);
    const correct = quizData[currentQuestion].correct;
    
    if (index === correct) score += 10;
    
    currentQuestion++;
    if (currentQuestion < quizData.length) {
        showQuestion();
    } else {
        showResult();
    }
}

function startTimer() {
    timeLeft = 15;
    document.getElementById("timer").textContent = `⏱️ ${timeLeft}s`;
    
    timer = setInterval(() => {
        timeLeft--;
        document.getElementById("timer").textContent = `⏱️ ${timeLeft}s`;
        if (timeLeft <= 0) {
            clearInterval(timer);
            selectAnswer(-1); // Timeout = skip
        }
    }, 1000);
}

function showResult() {
    document.getElementById("quiz").innerHTML = `
        <h2>🎉 Quiz Complete!</h2>
        <p>Your score: ${score} / ${quizData.length * 10}</p>
        <p>Correct: ${Math.round(score / 10)} / ${quizData.length}</p>
        <button onclick="startQuiz()">Try Again</button>
    `;
}

startQuiz();
```

---

## Project 5: Expense Tracker

### Features
- Add income/expense transactions
- Display balance, income, expenses
- Delete transactions
- LocalStorage persistence
- Category-wise summary

```javascript
let transactions = JSON.parse(localStorage.getItem("transactions")) || [];

function addTransaction(e) {
    e.preventDefault();
    
    const text = document.getElementById("text").value.trim();
    const amount = parseFloat(document.getElementById("amount").value);
    
    if (!text || !amount) return alert("Please fill all fields");
    
    const transaction = {
        id: Date.now(),
        text,
        amount: amount,
        type: amount > 0 ? "income" : "expense",
        date: new Date().toISOString()
    };
    
    transactions.push(transaction);
    saveAndUpdate();
    document.getElementById("text").value = "";
    document.getElementById("amount").value = "";
}

function deleteTransaction(id) {
    transactions = transactions.filter(t => t.id !== id);
    saveAndUpdate();
}

function saveAndUpdate() {
    localStorage.setItem("transactions", JSON.stringify(transactions));
    updateUI();
}

function updateUI() {
    const amounts = transactions.map(t => t.amount);
    const total = amounts.reduce((acc, item) => acc + item, 0).toFixed(2);
    const income = amounts.filter(a => a > 0).reduce((acc, a) => acc + a, 0).toFixed(2);
    const expense = Math.abs(amounts.filter(a => a < 0).reduce((acc, a) => acc + a, 0)).toFixed(2);
    
    document.getElementById("balance").textContent = `₹${total}`;
    document.getElementById("income").textContent = `+₹${income}`;
    document.getElementById("expense").textContent = `-₹${expense}`;
    
    const list = document.getElementById("transactionList");
    list.innerHTML = transactions.map(t => `
        <li class="${t.amount > 0 ? 'plus' : 'minus'}">
            ${t.text} <span>${t.amount > 0 ? '+' : '-'}₹${Math.abs(t.amount)}</span>
            <button onclick="deleteTransaction(${t.id})">✕</button>
        </li>
    `).join("");
}

document.getElementById("form").addEventListener("submit", addTransaction);
updateUI();
```

---

## Project 6: Notes App

### Features
- Create/Edit/Delete notes
- Markdown-like formatting
- Search notes
- Color coding
- LocalStorage persistence

```javascript
let notes = JSON.parse(localStorage.getItem("notes")) || [];
let currentNoteId = null;

function createNote() {
    const note = {
        id: Date.now(),
        title: "Untitled",
        content: "",
        color: "#fff",
        pinned: false,
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString()
    };
    
    notes.unshift(note);
    saveNotes();
    renderNotes();
    selectNote(note.id);
}

function saveNote() {
    if (!currentNoteId) return;
    
    const title = document.getElementById("noteTitle").value;
    const content = document.getElementById("noteContent").value;
    
    notes = notes.map(n => n.id === currentNoteId ? {
        ...n, title, content, updatedAt: new Date().toISOString()
    } : n);
    
    saveNotes();
    renderNotes();
}

function deleteNote(id) {
    notes = notes.filter(n => n.id !== id);
    saveNotes();
    renderNotes();
    
    if (currentNoteId === id) {
        currentNoteId = null;
        document.getElementById("noteEditor").innerHTML = "<p>Select or create a note</p>";
    }
}

function searchNotes(query) {
    const filtered = notes.filter(n => 
        n.title.toLowerCase().includes(query.toLowerCase()) ||
        n.content.toLowerCase().includes(query.toLowerCase())
    );
    renderNotes(filtered);
}

function togglePin(id) {
    notes = notes.map(n => n.id === id ? { ...n, pinned: !n.pinned } : n);
    saveNotes();
    renderNotes();
}

function saveNotes() {
    localStorage.setItem("notes", JSON.stringify(notes));
}

function renderNotes(filteredNotes = null) {
    const list = document.getElementById("notesList");
    const displayNotes = filteredNotes || notes;
    
    // Sort: pinned first, then by updatedAt
    displayNotes.sort((a, b) => {
        if (a.pinned && !b.pinned) return -1;
        if (!a.pinned && b.pinned) return 1;
        return new Date(b.updatedAt) - new Date(a.updatedAt);
    });
    
    list.innerHTML = displayNotes.map(n => `
        <div class="note-card ${n.id === currentNoteId ? 'active' : ''}" 
             style="background: ${n.color}"
             onclick="selectNote(${n.id})">
            <h3>${n.title || "Untitled"}</h3>
            <p>${n.content.substring(0, 50)}...</p>
            <small>${new Date(n.updatedAt).toLocaleDateString()}</small>
        </div>
    `).join("");
}

function selectNote(id) {
    currentNoteId = id;
    const note = notes.find(n => n.id === id);
    if (!note) return;
    
    document.getElementById("noteEditor").innerHTML = `
        <input type="text" id="noteTitle" value="${note.title}" oninput="saveNote()">
        <textarea id="noteContent" oninput="saveNote()">${note.content}</textarea>
        <div class="note-actions">
            <button onclick="deleteNote(${note.id})">🗑️ Delete</button>
            <button onclick="togglePin(${note.id})">${note.pinned ? '📌 Unpin' : '📌 Pin'}</button>
        </div>
    `;
}

// Auto-save with debounce
let saveTimeout;
document.addEventListener("input", () => {
    clearTimeout(saveTimeout);
    saveTimeout = setTimeout(saveNote, 500);
});

renderNotes();
```

---

## Project 7: Digital Clock

### Features
- Live time display (HH:MM:SS)
- Date display
- 12/24 hour toggle
- Multiple timezone support
- Alarm with sound

```javascript
function updateClock() {
    const now = new Date();
    const timezone = document.getElementById("timezone").value;
    
    const options = {
        timeZone: timezone,
        hour: "2-digit",
        minute: "2-digit",
        second: "2-digit",
        hour12: document.getElementById("formatToggle").checked
    };
    
    const timeStr = now.toLocaleTimeString("en-US", options);
    const dateStr = now.toLocaleDateString("en-US", {
        weekday: "long",
        year: "numeric",
        month: "long",
        day: "numeric",
        timeZone: timezone
    });
    
    document.getElementById("time").textContent = timeStr;
    document.getElementById("date").textContent = dateStr;
    
    // Check alarm
    checkAlarm(timeStr);
}

// Alarm functionality
let alarms = JSON.parse(localStorage.getItem("alarms")) || [];

function setAlarm() {
    const time = document.getElementById("alarmTime").value;
    if (!time) return;
    
    alarms.push({
        id: Date.now(),
        time,
        active: true
    });
    
    localStorage.setItem("alarms", JSON.stringify(alarms));
    renderAlarms();
}

function checkAlarm(currentTime) {
    alarms.forEach(alarm => {
        if (alarm.active) {
            const alarmFormatted = new Date(`2000-01-01 ${alarm.time}`)
                .toLocaleTimeString("en-US", { hour: "2-digit", minute: "2-digit", hour12: true });
            
            if (currentTime === alarmFormatted) {
                playAlarmSound();
                alarm.active = false;
                localStorage.setItem("alarms", JSON.stringify(alarms));
                renderAlarms();
            }
        }
    });
}

function playAlarmSound() {
    // Create a simple beep sound using Web Audio API
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const oscillator = audioCtx.createOscillator();
    const gainNode = audioCtx.createGain();
    
    oscillator.connect(gainNode);
    gainNode.connect(audioCtx.destination);
    
    oscillator.frequency.value = 800;
    oscillator.type = "sine";
    gainNode.gain.value = 0.5;
    
    oscillator.start();
    setTimeout(() => {
        oscillator.stop();
    }, 1000);
}

// Stopwatch
let stopwatchInterval;
let stopwatchTime = 0;

function startStopwatch() {
    if (stopwatchInterval) return;
    
    stopwatchInterval = setInterval(() => {
        stopwatchTime++;
        const hours = Math.floor(stopwatchTime / 3600);
        const minutes = Math.floor((stopwatchTime % 3600) / 60);
        const seconds = stopwatchTime % 60;
        
        document.getElementById("stopwatch").textContent = 
            `${hours.toString().padStart(2, "0")}:${minutes.toString().padStart(2, "0")}:${seconds.toString().padStart(2, "0")}`;
    }, 1000);
}

function stopStopwatch() {
    clearInterval(stopwatchInterval);
    stopwatchInterval = null;
}

function resetStopwatch() {
    stopStopwatch();
    stopwatchTime = 0;
    document.getElementById("stopwatch").textContent = "00:00:00";
}

// Initialize
updateClock();
setInterval(updateClock, 1000);
renderAlarms();
```

---

## Project 8: Password Generator

### Features
- Customizable length (4-32)
- Include/exclude: Uppercase, Lowercase, Numbers, Symbols
- Generate button
- Copy to clipboard
- Password strength indicator

```javascript
const CHARACTERS = {
    uppercase: "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
    lowercase: "abcdefghijklmnopqrstuvwxyz",
    numbers: "0123456789",
    symbols: "!@#$%^&*()_+-=[]{}|;:,.<>?"
};

function generatePassword() {
    const length = parseInt(document.getElementById("length").value);
    const useUppercase = document.getElementById("uppercase").checked;
    const useLowercase = document.getElementById("lowercase").checked;
    const useNumbers = document.getElementById("numbers").checked;
    const useSymbols = document.getElementById("symbols").checked;
    
    let availableChars = "";
    if (useUppercase) availableChars += CHARACTERS.uppercase;
    if (useLowercase) availableChars += CHARACTERS.lowercase;
    if (useNumbers) availableChars += CHARACTERS.numbers;
    if (useSymbols) availableChars += CHARACTERS.symbols;
    
    if (!availableChars) {
        alert("Please select at least one character type");
        return "";
    }
    
    let password = "";
    
    // Ensure at least one of each selected type
    if (useUppercase) password += getRandomChar(CHARACTERS.uppercase);
    if (useLowercase) password += getRandomChar(CHARACTERS.lowercase);
    if (useNumbers) password += getRandomChar(CHARACTERS.numbers);
    if (useSymbols) password += getRandomChar(CHARACTERS.symbols);
    
    // Fill the rest randomly
    for (let i = password.length; i < length; i++) {
        password += availableChars[Math.floor(Math.random() * availableChars.length)];
    }
    
    // Shuffle the password
    password = password.split("").sort(() => Math.random() - 0.5).join("");
    
    document.getElementById("passwordOutput").value = password;
    updateStrength(password);
    return password;
}

function getRandomChar(charSet) {
    return charSet[Math.floor(Math.random() * charSet.length)];
}

function copyToClipboard() {
    const password = document.getElementById("passwordOutput");
    password.select();
    navigator.clipboard.writeText(password.value)
        .then(() => alert("✅ Password copied to clipboard!"))
        .catch(() => alert("❌ Failed to copy"));
}

function updateStrength(password) {
    const strengthBar = document.getElementById("strengthBar");
    const strengthText = document.getElementById("strengthText");
    
    let score = 0;
    
    // Length scoring
    if (password.length >= 8) score += 25;
    if (password.length >= 12) score += 25;
    if (password.length >= 16) score += 25;
    
    // Character variety scoring
    if (/[a-z]/.test(password)) score += 10;
    if (/[A-Z]/.test(password)) score += 10;
    if (/[0-9]/.test(password)) score += 10;
    if (/[^a-zA-Z0-9]/.test(password)) score += 10;
    if (/(.)\1/.test(password)) score -= 10; // Repeated characters
    
    score = Math.min(100, Math.max(0, score));
    
    strengthBar.style.width = `${score}%`;
    strengthBar.className = score < 40 ? "weak" : score < 70 ? "medium" : "strong";
    
    const labels = ["Very Weak", "Weak", "Medium", "Strong", "Very Strong"];
    strengthText.textContent = labels[Math.floor(score / 25)];
}

// Quick generate button
document.getElementById("generateBtn").addEventListener("click", generatePassword);
document.getElementById("copyBtn").addEventListener("click", copyToClipboard);

// Generate on load
generatePassword();

// Real-time length display
document.getElementById("length").addEventListener("input", function() {
    document.getElementById("lengthValue").textContent = this.value;
});
```

---

## Final Words 🎉

Congratulations! You have completed the **Complete JavaScript Course** — from absolute beginner to advanced concepts.

### What you've learned:

✅ **Basics**: Variables, Data Types, Operators, Conditionals, Loops
✅ **Core**: Functions, Arrays, Strings, Objects
✅ **Modern JS**: ES6+, Arrow functions, Destructuring, Spread, Modules
✅ **Advanced**: Closures, Hoisting, Scope, Event Loop, `this` keyword
✅ **Async Programming**: Callbacks, Promises, Async/Await, Fetch API
✅ **DOM**: DOM Manipulation, Events, LocalStorage
✅ **Performance**: Debouncing, Throttling
✅ **OOP**: Classes, Inheritance, Encapsulation
✅ **Interview Prep**: 10 most common JS interview questions

### Next Steps for MERN Stack

1. **MongoDB** — NoSQL database
2. **Express.js** — Backend framework
3. **React** — Frontend library (you'll use JS heavily here!)
4. **Node.js** — Runtime for server-side JS

### Resources
- Practice daily on **LeetCode** / **HackerRank**
- Build real projects and put them on **GitHub**
- Read MDN documentation
- Follow JavaScript communities

**Happy Coding! 🚀**