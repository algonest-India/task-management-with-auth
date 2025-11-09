# Quick Implementation Guide

This guide provides step-by-step implementation hints for the Task Management Application capstone project.

## 🚀 Quick Start Checklist

### Phase 1: Basic Setup

```bash
# 1. Create project directory
mkdir task-management-app-with-auth
cd task-management-app-with-auth

# 2. Initialize npm
npm init -y

# 3. Install dependencies
npm install express ejs ejs-mate express-session bcrypt
npm install --save-dev nodemon

# 4. Update package.json
# Add: "type": "module"
# Add scripts: "start": "node app.js", "dev": "nodemon app.js"
```

### Phase 2: File Structure

Create the following structure:
```
task-management-app-with-auth/
├── app.js
├── package.json
├── public/
│   └── css/
│       └── style.css
└── views/
    ├── layouts/
    │   └── main.ejs
    ├── partials/
    │   ├── header.ejs
    │   └── footer.ejs
    ├── home.ejs
    ├── login.ejs
    ├── register.ejs
    ├── dashboard.ejs
    └── edit.ejs
```

---

## 📝 Implementation Steps

### Step 1: Basic Express Server (app.js)

```javascript
import express from 'express';
import session from 'express-session';
import ejsMate from 'ejs-mate';

const app = express();
const PORT = 3000;

// EJS setup
app.engine('ejs', ejsMate);
app.set('view engine', 'ejs');
app.set('views', './views');

// Middleware
app.use(express.urlencoded({ extended: true }));
app.use(express.static('./public'));

// Session configuration
app.use(session({
  secret: 'your-secret-key-change-in-production',
  resave: false,
  saveUninitialized: false,
  cookie: { 
    maxAge: 1000 * 60 * 60 * 24, // 1 day
    httpOnly: true
  }
}));

// Data storage (in-memory)
const users = [];
const tasks = [];
let nextTaskId = 1;

// Routes
app.get('/', (req, res) => {
  res.render('home', { titlePage: 'Home' });
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### Step 2: Main Layout (views/layouts/main.ejs)

```ejs
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="/css/style.css">
    <title><%= titlePage %></title>
</head>
<body>
    <%- include('../partials/header') %>
    <main class="container mt-4">
        <% if (typeof error !== 'undefined' && error) { %>
            <div class="alert alert-danger alert-dismissible fade show" role="alert">
                <%= error %>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        <% } %>
        <% if (typeof success !== 'undefined' && success) { %>
            <div class="alert alert-success alert-dismissible fade show" role="alert">
                <%= success %>
                <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
            </div>
        <% } %>
        <%- body %>
    </main>
    <%- include('../partials/footer') %>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Step 3: Header Partial (views/partials/header.ejs)

```ejs
<nav class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
        <a class="navbar-brand" href="/">Task Manager</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <% if (typeof user !== 'undefined' && user) { %>
                    <li class="nav-item">
                        <a class="nav-link" href="/dashboard">Dashboard</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/logout">Logout</a>
                    </li>
                <% } else { %>
                    <li class="nav-item">
                        <a class="nav-link" href="/register">Register</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/login">Login</a>
                    </li>
                <% } %>
            </ul>
        </div>
    </div>
</nav>
```

### Step 4: Flash Message Middleware

Add to app.js before routes:

```javascript
// Flash message middleware
app.use((req, res, next) => {
  res.locals.error = req.session.error;
  res.locals.success = req.session.success;
  res.locals.user = req.session.user;
  delete req.session.error;
  delete req.session.success;
  next();
});
```

### Step 5: Authentication Middleware

```javascript
function isAuthenticated(req, res, next) {
  if (req.session.user) {
    return next();
  }
  req.session.error = 'Please log in to access this page.';
  res.redirect('/login');
}
```

### Step 6: Registration Route

```javascript
import bcrypt from 'bcrypt';

// GET /register
app.get('/register', (req, res) => {
  res.render('register', { titlePage: 'Register' });
});

// POST /register
app.post('/register', async (req, res) => {
  const { username, password } = req.body;
  
  // Validation
  if (!username || !password) {
    req.session.error = 'Username and password are required.';
    return res.redirect('/register');
  }
  
  // Check for duplicate
  const existingUser = users.find(u => u.username === username);
  if (existingUser) {
    req.session.error = 'Username already exists.';
    return res.redirect('/register');
  }
  
  // Hash password
  const hashedPassword = await bcrypt.hash(password, 10);
  
  // Store user
  users.push({ username, password: hashedPassword });
  
  req.session.success = 'Registration successful! Please log in.';
  res.redirect('/login');
});
```

### Step 7: Login Route

```javascript
// GET /login
app.get('/login', (req, res) => {
  res.render('login', { titlePage: 'Login' });
});

// POST /login
app.post('/login', async (req, res) => {
  const { username, password } = req.body;
  
  // Find user
  const user = users.find(u => u.username === username);
  
  // Verify password
  if (!user || !(await bcrypt.compare(password, user.password))) {
    req.session.error = 'Invalid username or password.';
    return res.redirect('/login');
  }
  
  // Create session
  req.session.user = username;
  req.session.success = 'Logged in successfully!';
  res.redirect('/dashboard');
});
```

### Step 8: Dashboard Route

```javascript
// GET /dashboard
app.get('/dashboard', isAuthenticated, (req, res) => {
  const userTasks = tasks.filter(t => t.user === req.session.user);
  const pending = userTasks.filter(t => !t.completed);
  const completed = userTasks.filter(t => t.completed);
  
  res.render('dashboard', {
    user: req.session.user,
    pending,
    completed,
    titlePage: 'Dashboard'
  });
});
```

### Step 9: Create Task Route

```javascript
// POST /tasks
app.post('/tasks', isAuthenticated, (req, res) => {
  const { title, desc, due } = req.body;
  
  if (!title) {
    req.session.error = 'Task title is required.';
    return res.redirect('/dashboard');
  }
  
  tasks.push({
    id: nextTaskId++,
    title,
    desc: desc || '',
    due: due || '',
    completed: false,
    user: req.session.user
  });
  
  req.session.success = 'Task added successfully!';
  res.redirect('/dashboard');
});
```

### Step 10: Edit Task Routes

```javascript
// GET /tasks/:id/edit
app.get('/tasks/:id/edit', isAuthenticated, (req, res) => {
  const task = tasks.find(
    t => t.id === parseInt(req.params.id) && t.user === req.session.user
  );
  
  if (!task) {
    req.session.error = 'Task not found.';
    return res.redirect('/dashboard');
  }
  
  res.render('edit', { task, titlePage: 'Edit Task' });
});

// POST /tasks/:id
app.post('/tasks/:id', isAuthenticated, (req, res) => {
  const task = tasks.find(
    t => t.id === parseInt(req.params.id) && t.user === req.session.user
  );
  
  if (!task) {
    req.session.error = 'Task not found.';
    return res.redirect('/dashboard');
  }
  
  const { title, desc, due } = req.body;
  task.title = title || task.title;
  task.desc = desc || task.desc;
  task.due = due || task.due;
  
  req.session.success = 'Task updated successfully!';
  res.redirect('/dashboard');
});
```

### Step 11: Toggle Task Completion

```javascript
// POST /tasks/:id/toggle
app.post('/tasks/:id/toggle', isAuthenticated, (req, res) => {
  const task = tasks.find(
    t => t.id === parseInt(req.params.id) && t.user === req.session.user
  );
  
  if (!task) {
    req.session.error = 'Task not found.';
    return res.redirect('/dashboard');
  }
  
  task.completed = !task.completed;
  req.session.success = 'Task status updated!';
  res.redirect('/dashboard');
});
```

### Step 12: Delete Task

```javascript
// POST /tasks/:id/delete
app.post('/tasks/:id/delete', isAuthenticated, (req, res) => {
  const index = tasks.findIndex(
    t => t.id === parseInt(req.params.id) && t.user === req.session.user
  );
  
  if (index === -1) {
    req.session.error = 'Task not found.';
    return res.redirect('/dashboard');
  }
  
  tasks.splice(index, 1);
  req.session.success = 'Task deleted successfully!';
  res.redirect('/dashboard');
});
```

---

## 🎨 View Templates

### Home Page (views/home.ejs)

```ejs
<% layout('layouts/main') -%>
<h1 class="text-center mb-4">Welcome to the Task Manager</h1>
<p class="text-center">Register or log in to manage your tasks securely.</p>
```

### Register Page (views/register.ejs)

```ejs
<% layout('layouts/main') -%>
<h1 class="text-center mb-4">Register</h1>
<form action="/register" method="POST">
    <div class="mb-3">
        <label for="username" class="form-label">Username</label>
        <input type="text" name="username" class="form-control" required>
    </div>
    <div class="mb-3">
        <label for="password" class="form-label">Password</label>
        <input type="password" name="password" class="form-control" required>
    </div>
    <button type="submit" class="btn btn-primary">Register</button>
</form>
```

### Login Page (views/login.ejs)

```ejs
<% layout('layouts/main') -%>
<h1 class="text-center mb-4">Login</h1>
<form action="/login" method="POST">
    <div class="mb-3">
        <label for="username" class="form-label">Username</label>
        <input type="text" name="username" class="form-control" required>
    </div>
    <div class="mb-3">
        <label for="password" class="form-label">Password</label>
        <input type="password" name="password" class="form-control" required>
    </div>
    <button type="submit" class="btn btn-primary">Login</button>
</form>
```

### Dashboard Page (views/dashboard.ejs)

```ejs
<% layout('layouts/main') -%>
<h2>Hello, <%= user %>!</h2>

<!-- Add Task Form -->
<h3>Add New Task</h3>
<form action="/tasks" method="POST">
  <div class="mb-3">
    <label for="title" class="form-label">Title</label>
    <input type="text" class="form-control" id="title" name="title" required>
  </div>
  <div class="mb-3">
    <label for="desc" class="form-label">Description</label>
    <textarea class="form-control" id="desc" name="desc"></textarea>
  </div>
  <div class="mb-3">
    <label for="due" class="form-label">Due Date</label>
    <input type="date" class="form-control" id="due" name="due">
  </div>
  <button type="submit" class="btn btn-primary">Add Task</button>
</form>

<!-- Pending Tasks -->
<h3 class="mt-5">Pending Tasks</h3>
<% if (pending.length === 0) { %>
  <p>No pending tasks.</p>
<% } else { %>
  <div class="row">
    <% pending.forEach(task => { %>
      <div class="col-md-6 mb-3">
        <div class="card">
          <div class="card-body">
            <h5 class="card-title"><%= task.title %></h5>
            <p class="card-text"><%= task.desc %></p>
            <p><strong>Due:</strong> <%= task.due || 'None' %></p>
            <form action="/tasks/<%= task.id %>/toggle" method="POST" class="d-inline">
              <button type="submit" class="btn btn-success btn-sm">Mark Complete</button>
            </form>
            <a href="/tasks/<%= task.id %>/edit" class="btn btn-warning btn-sm">Edit</a>
            <form action="/tasks/<%= task.id %>/delete" method="POST" class="d-inline">
              <button type="submit" class="btn btn-danger btn-sm">Delete</button>
            </form>
          </div>
        </div>
      </div>
    <% }) %>
  </div>
<% } %>

<!-- Completed Tasks -->
<h3 class="mt-5">Completed Tasks</h3>
<% if (completed.length === 0) { %>
  <p>No completed tasks.</p>
<% } else { %>
  <div class="row">
    <% completed.forEach(task => { %>
      <div class="col-md-6 mb-3">
        <div class="card bg-light">
          <div class="card-body">
            <h5 class="card-title"><%= task.title %></h5>
            <p class="card-text"><%= task.desc %></p>
            <p><strong>Due:</strong> <%= task.due || 'None' %></p>
            <form action="/tasks/<%= task.id %>/toggle" method="POST" class="d-inline">
              <button type="submit" class="btn btn-secondary btn-sm">Mark Pending</button>
            </form>
            <a href="/tasks/<%= task.id %>/edit" class="btn btn-warning btn-sm">Edit</a>
            <form action="/tasks/<%= task.id %>/delete" method="POST" class="d-inline">
              <button type="submit" class="btn btn-danger btn-sm">Delete</button>
            </form>
          </div>
        </div>
      </div>
    <% }) %>
  </div>
<% } %>
```

### Edit Task Page (views/edit.ejs)

```ejs
<% layout('layouts/main') -%>
<h2>Edit Task</h2>
<form action="/tasks/<%= task.id %>" method="POST">
  <div class="mb-3">
    <label for="title" class="form-label">Title</label>
    <input type="text" class="form-control" id="title" name="title" value="<%= task.title %>" required>
  </div>
  <div class="mb-3">
    <label for="desc" class="form-label">Description</label>
    <textarea class="form-control" id="desc" name="desc"><%= task.desc %></textarea>
  </div>
  <div class="mb-3">
    <label for="due" class="form-label">Due Date</label>
    <input type="date" class="form-control" id="due" name="due" value="<%= task.due %>">
  </div>
  <button type="submit" class="btn btn-primary">Update Task</button>
  <a href="/dashboard" class="btn btn-secondary">Cancel</a>
</form>
```

---

## 🐛 Common Issues & Solutions

### Issue 1: "Cannot find module 'bcrypt'"
**Solution:** Make sure you installed bcrypt: `npm install bcrypt`

### Issue 2: "Layout is not a function"
**Solution:** Make sure you configured ejs-mate: `app.engine('ejs', ejsMate);`

### Issue 3: Sessions not persisting
**Solution:** Check session configuration and ensure `saveUninitialized: false` for security

### Issue 4: Flash messages not showing
**Solution:** Ensure flash middleware is before routes and uses `res.locals`

### Issue 5: "Cannot read property 'user' of undefined"
**Solution:** Check that `res.locals.user` is set in middleware before rendering views

---

## ✅ Testing Checklist

- [ ] Server starts without errors
- [ ] Home page loads
- [ ] Can register new user
- [ ] Cannot register duplicate username
- [ ] Can login with correct credentials
- [ ] Cannot login with wrong credentials
- [ ] Dashboard requires authentication
- [ ] Can create new task
- [ ] Can view own tasks
- [ ] Can edit own task
- [ ] Cannot edit other user's task
- [ ] Can toggle task completion
- [ ] Can delete task
- [ ] Flash messages display correctly
- [ ] Logout works and destroys session

---

## 📚 Key Concepts to Understand

1. **Middleware:** Functions that run between request and response
2. **Sessions:** Server-side storage for user data
3. **Password Hashing:** Using bcrypt to secure passwords
4. **Route Protection:** Using middleware to protect routes
5. **Flash Messages:** Temporary messages stored in session
6. **Template Inheritance:** Using ejs-mate layouts
7. **CRUD Operations:** Create, Read, Update, Delete

---

Good luck with your implementation! 🚀

