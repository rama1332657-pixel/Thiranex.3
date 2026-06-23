<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To-Do List App</title>
<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}
body{
    background:#f4f4f4;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}
.container{
    background:white;
    padding:25px;
    width:400px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}
h1{
    text-align:center;
    margin-bottom:20px;
}
.input-section{
    display:flex;
    gap:10px;
}
input{
    flex:1;
    padding:10px;
}
button{
    padding:10px 15px;
    border:none;
    cursor:pointer;
    border-radius:5px;
}
#addBtn{
    background:#007bff;
    color:white;
}
.filters{
    display:flex;
    justify-content:space-between;
    margin:15px 0;
}
.filter-btn{
    background:#ddd;
}
.filter-btn.active{
    background:#007bff;
    color:white;
}
li{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:10px;
    margin-top:10px;
    background:#eee;
    border-radius:5px;
}
.completed{
    text-decoration:line-through;
    color:gray;
}
.actions button{
    margin-left:5px;
}
</style>
</head>
<body>

<div class="container">
    <h1>To-Do List</h1>
    <div class="input-section">
        <input type="text" id="taskInput" placeholder="Enter a task">
        <button id="addBtn">Add</button>
    </div>
    <div class="filters">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="active">Active</button>
        <button class="filter-btn" data-filter="completed">Completed</button>
    </div>
    <ul id="taskList"></ul>
</div>

<script>
const taskInput = document.getElementById("taskInput");
const addBtn = document.getElementById("addBtn");
const taskList = document.getElementById("taskList");
const filterBtns = document.querySelectorAll(".filter-btn");

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
let currentFilter = "all";

function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}

function renderTasks() {
    taskList.innerHTML = "";
    let filteredTasks = tasks.filter(task => {
        if (currentFilter === "active") return !task.completed;
        if (currentFilter === "completed") return task.completed;
        return true;
    });
    filteredTasks.forEach(task => {
        const li = document.createElement("li");
        li.innerHTML = `
            <span class="${task.completed ? 'completed' : ''}">${task.text}</span>
            <div class="actions">
                <button onclick="toggleTask(${task.id})">${task.completed ? 'Undo' : 'Done'}</button>
                <button onclick="editTask(${task.id})">Edit</button>
                <button onclick="deleteTask(${task.id})">Delete</button>
            </div>
        `;
        taskList.appendChild(li);
    });
}

function addTask() {
    const text = taskInput.value.trim();
    if(text === "") { alert("Enter a task"); return; }
    tasks.push({ id: Date.now(), text, completed: false });
    saveTasks();
    renderTasks();
    taskInput.value = "";
}

function toggleTask(id) {
    tasks = tasks.map(task => task.id === id ? {...task, completed: !task.completed} : task);
    saveTasks();
    renderTasks();
}

function editTask(id) {
    const task = tasks.find(t => t.id === id);
    const newText = prompt("Edit Task:", task.text);
    if(newText !== null && newText.trim() !== "") {
        task.text = newText;
        saveTasks();
        renderTasks();
    }
}

function deleteTask(id) {
    tasks = tasks.filter(task => task.id !== id);
    saveTasks();
    renderTasks();
}

addBtn.addEventListener("click", addTask);
taskInput.addEventListener("keypress", e => { if(e.key === "Enter") addTask(); });

filterBtns.forEach(btn => {
    btn.addEventListener("click", () => {
        filterBtns.forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentFilter = btn.dataset.filter;
        renderTasks();
    });
});

renderTasks();
</script>
</body>
</html>