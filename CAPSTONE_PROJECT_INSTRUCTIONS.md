# Capstone Project: Task Management Application with Authentication

## 📋 Project Overview

You will build a full-stack **Task Management Web Application** with user authentication using Node.js, Express.js, and EJS templating. This project will demonstrate your understanding of server-side development, session management, password security, and CRUD operations.

**Project Duration:** 4-6 Hours  
**Technology Stack:** Node.js, Express.js, EJS, Bootstrap 5, bcrypt, express-session

---

## 🎯 Learning Objectives

Upon completion of this project, you will be able to:

1. Build a complete full-stack web application using Express.js
2. Implement secure user authentication and session management
3. Create and manage CRUD operations for tasks
4. Use EJS templating engine for dynamic content rendering
5. Apply middleware for authentication and flash messages
6. Implement password hashing for security
7. Design responsive user interfaces with Bootstrap
8. Handle form validation and error messages
9. Structure a Node.js application following best practices

---

## 📚 Prerequisites

Before starting this project, you should have knowledge of:

- JavaScript (ES6+)
- Node.js fundamentals
- Express.js basics
- HTML/CSS
- HTTP methods (GET, POST)
- Basic understanding of sessions and cookies
- Command line/terminal usage

---

## 🛠️ Required Features (Core Requirements)

### Phase 1: Project Setup & Basic Structure 

1. **Initialize Node.js Project**
   - Create a new project directory
   - Initialize `package.json` with proper metadata
   - Install required dependencies: `express`, `ejs`, `ejs-mate`, `express-session`, `bcrypt`, `nodemon`
   - Set up project structure (views, public, routes)

2. **Basic Express Server**
   - Create `app.js` as the main server file
   - Configure Express middleware
   - Set up EJS as the view engine
   - Create a basic home page route
   - Test server runs on `http://localhost:3000`

### Phase 2: User Authentication 

3. **User Registration**
   - Create registration page (`/register`)
   - Implement registration form with username and password fields
   - Validate input (username and password required)
   - Check for duplicate usernames
   - Hash passwords using bcrypt (salt rounds: 10)
   - Store users in memory (array)
   - Display success/error flash messages
   - Redirect to login page after successful registration

4. **User Login**
   - Create login page (`/login`)
   - Implement login form
   - Verify username exists
   - Compare hashed password with bcrypt
   - Create session upon successful login
   - Store username in session
   - Display appropriate flash messages
   - Redirect to dashboard after successful login

5. **Session Management**
   - Configure express-session middleware
   - Set secure session options (secret, cookie settings)
   - Implement logout functionality (`/logout`)
   - Destroy session on logout
   - Redirect to home page after logout

6. **Authentication Middleware**
   - Create `isAuthenticated` middleware function
   - Protect routes that require login
   - Redirect unauthenticated users to login page
   - Display error message when accessing protected routes

### Phase 3: Task Management 

7. **Dashboard (Protected Route)**
   - Create dashboard page (`/dashboard`)
   - Display welcome message with username
   - Show user's tasks separated into:
     - Pending Tasks
     - Completed Tasks
   - Display "No tasks" message when lists are empty
   - Add navigation links (logout, dashboard)

8. **Create Tasks**
   - Create form to add new tasks
   - Task fields:
     - Title (required)
     - Description (optional)
     - Due Date (optional, date picker)
   - Store tasks in memory (array)
   - Associate tasks with logged-in user
   - Auto-generate unique task IDs
   - Display success message after creation
   - Redirect to dashboard after creation

9. **View Tasks**
   - Display tasks in card layout
   - Show task title, description, and due date
   - Display "None" if due date is not set
   - Use Bootstrap cards for styling
   - Separate pending and completed tasks visually

10. **Update Tasks**
    - Create edit page (`/tasks/:id/edit`)
    - Pre-fill form with existing task data
    - Allow editing of title, description, and due date
    - Validate that task belongs to logged-in user
    - Update task in memory
    - Display success message
    - Redirect to dashboard after update

11. **Toggle Task Completion**
    - Add "Mark Complete" button for pending tasks
    - Add "Mark Pending" button for completed tasks
    - Toggle `completed` status
    - Update task in memory
    - Display success message
    - Redirect to dashboard

12. **Delete Tasks**
    - Add delete button for each task
    - Confirm deletion (optional: use JavaScript confirmation)
    - Validate task ownership
    - Remove task from memory
    - Display success message
    - Redirect to dashboard

### Phase 4: UI/UX Enhancement 

13. **Layout System**
    - Create main layout template using ejs-mate
    - Implement header partial with navigation
    - Implement footer partial
    - Use layout system for all pages
    - Ensure consistent styling across pages

14. **Flash Messages**
    - Implement flash message middleware
    - Display success messages (green alerts)
    - Display error messages (red alerts)
    - Use Bootstrap alert components
    - Make alerts dismissible
    - Show messages on all pages

15. **Mobile-First Responsive Design**
    - **IMPORTANT:** Design for mobile devices first, then enhance for larger screens
    - Use Bootstrap 5 for styling with mobile-first breakpoints
    - Ensure perfect mobile responsiveness (test on actual devices or browser dev tools)
    - Create attractive card layouts that work on small screens
    - Use CSS Grid or Flexbox for responsive task grids
    - Style forms to be touch-friendly (larger buttons, proper spacing)
    - Add proper spacing and typography that scales well
    - Test on multiple screen sizes (320px, 375px, 768px, 1024px, 1440px)
    - Ensure navigation works well on mobile (hamburger menu)
    - Make buttons and interactive elements easy to tap on mobile

16. **Navigation**
    - Dynamic navigation based on authentication status
    - Show "Login/Register" when logged out
    - Show "Dashboard/Logout" when logged in
    - Make navigation responsive (mobile menu)

### Phase 5: Error Handling & Validation 

17. **Input Validation**
    - Validate all form inputs
    - Check for required fields
    - Display appropriate error messages
    - Prevent invalid data submission

18. **Error Handling**
    - Handle "task not found" errors
    - Handle unauthorized access attempts
    - Handle invalid user operations
    - Display user-friendly error messages

19. **Security Enhancements**
    - Ensure users can only access their own tasks
    - Prevent unauthorized task modifications
    - Validate all user inputs
    - Use secure session configuration

---

## 📁 Project Structure

Your project should follow this structure:

```
task-management-app-with-auth/
├── app.js                 # Main server file
├── package.json           # Project dependencies
├── package-lock.json      # Dependency lock file
├── .gitignore            # Git ignore file
├── README.md             # Project documentation
├── public/               # Static files
│   └── css/
│       └── style.css     # Mobile-first custom styles
└── views/                # EJS templates
    ├── layouts/
    │   └── main.ejs      # Main layout template
    ├── partials/
    │   ├── header.ejs    # Header partial (mobile-responsive)
    │   └── footer.ejs    # Footer partial
    ├── home.ejs          # Home page
    ├── login.ejs         # Login page
    ├── register.ejs      # Registration page
    ├── dashboard.ejs     # Dashboard page
    └── edit.ejs          # Edit task page
```

### CSS Architecture (Mobile-First)

Your `style.css` should follow mobile-first principles:

1. **Base styles** - Default styles for mobile (no media queries)
2. **Progressive enhancement** - Use `@media (min-width: ...)` to enhance for larger screens
3. **CSS Custom Properties** - Use CSS variables for colors, spacing, etc.
4. **Responsive breakpoints:**
   - Mobile: Default (no media query)
   - Tablet: `@media (min-width: 576px)`
   - Desktop: `@media (min-width: 768px)`
   - Large Desktop: `@media (min-width: 992px)`
   - Extra Large: `@media (min-width: 1200px)`

---

## 🚀 Getting Started

### Step 1: Project Setup

1. Create a new directory for your project:
   ```bash
   mkdir task-management-app-with-auth
   cd task-management-app-with-auth
   ```

2. Initialize npm:
   ```bash
   npm init -y
   ```

3. Install dependencies:
   ```bash
   npm install express ejs ejs-mate express-session bcrypt
   npm install --save-dev nodemon
   ```

4. Update `package.json`:
   - Add `"type": "module"` for ES6 modules
   - Add scripts: `"start": "node app.js"` and `"dev": "nodemon app.js"`

### Step 2: Create Basic Server

Create `app.js` with basic Express setup:

```javascript
import express from 'express';

const app = express();
const PORT = 3000;

// Middleware
app.use(express.urlencoded({ extended: true }));
app.use(express.static('./public'));

// EJS setup
app.set('view engine', 'ejs');
app.set('views', './views');

// Routes
app.get('/', (req, res) => {
    res.render('home', { titlePage: 'Home' });
});

// Start server
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### Step 3: Create Basic Views

Start with a simple `views/home.ejs`:

```ejs
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Manager</title>
</head>
<body>
    <h1>Welcome to Task Manager</h1>
</body>
</html>
```

### Step 4: Test Your Setup

Run the server:
```bash
npm run dev
```

Visit `http://localhost:3000` and verify the home page loads.

---

## ✅ Implementation Checklist

Use this checklist to track your progress:

### Authentication
- [ ] User registration page created
- [ ] Password hashing implemented (bcrypt)
- [ ] Duplicate username validation
- [ ] Login page created
- [ ] Session management configured
- [ ] Authentication middleware created
- [ ] Logout functionality implemented
- [ ] Protected routes working

### Task Management
- [ ] Dashboard page created
- [ ] Task creation form implemented
- [ ] Tasks stored in memory
- [ ] Tasks associated with users
- [ ] Task display (pending/completed)
- [ ] Task editing implemented
- [ ] Task deletion implemented
- [ ] Task completion toggle working

### UI/UX
- [ ] Layout system implemented (ejs-mate)
- [ ] Header partial created
- [ ] Footer partial created
- [ ] Bootstrap styling applied
- [ ] Flash messages displayed
- [ ] Responsive design implemented
- [ ] Navigation working correctly

### Error Handling
- [ ] Input validation implemented
- [ ] Error messages displayed
- [ ] Success messages displayed
- [ ] Unauthorized access prevented
- [ ] Task ownership validated

---

## 🧪 Testing Requirements

Test your application thoroughly:

### Authentication Tests
1. **Registration:**
   - Register with valid credentials → Should succeed
   - Register with duplicate username → Should show error
   - Register with empty fields → Should show error

2. **Login:**
   - Login with correct credentials → Should succeed
   - Login with wrong password → Should show error
   - Login with non-existent username → Should show error

3. **Session:**
   - Access dashboard without login → Should redirect to login
   - Access dashboard after login → Should show dashboard
   - Logout → Should destroy session and redirect

### Task Management Tests
1. **Create Task:**
   - Create task with title only → Should succeed
   - Create task with all fields → Should succeed
   - Create task without title → Should show error

2. **View Tasks:**
   - View own tasks → Should display correctly
   - View empty task list → Should show "No tasks" message
   - Tasks separated by status → Should work correctly

3. **Edit Task:**
   - Edit own task → Should succeed
   - Edit non-existent task → Should show error
   - Edit another user's task → Should show error

4. **Delete Task:**
   - Delete own task → Should succeed
   - Delete non-existent task → Should show error

5. **Toggle Completion:**
   - Mark pending task as complete → Should move to completed
   - Mark completed task as pending → Should move to pending

---

## 📝 Code Quality Requirements

1. **Code Organization:**
   - Clean, readable code
   - Proper comments where needed
   - Consistent indentation (2 spaces)
   - Meaningful variable and function names

2. **Best Practices:**
   - Use ES6+ features
   - Follow Express.js conventions
   - Implement proper error handling
   - Use middleware appropriately

3. **Security:**
   - Passwords are hashed (never stored in plain text)
   - Session secret is secure
   - User input is validated
   - Users can only access their own data

---

## 🎨 UI/UX Requirements

1. **Design:**
   - Clean, modern interface
   - Consistent color scheme
   - Professional appearance
   - Good use of whitespace

2. **User Experience:**
   - Intuitive navigation (especially on mobile)
   - Clear call-to-action buttons (large enough for touch)
   - Helpful error messages
   - Success confirmations
   - **Mobile-first design** - Works perfectly on phones, then enhanced for tablets/desktops
   - Touch-friendly interface (minimum 44x44px touch targets)
   - Fast loading and smooth animations

3. **Accessibility:**
   - Proper form labels
   - Semantic HTML
   - Keyboard navigation support

---

## 📦 Submission Requirements

Submit the following:

1. **Source Code:**
   - Complete project folder
   - All files properly organized
   - `.gitignore` file included

2. **README.md:**
   - Project description
   - Installation instructions
   - How to run the application
   - Features list
   - Screenshots (optional but recommended)

3. **Documentation:**
   - Code comments explaining complex logic
   - Brief explanation of your implementation approach

4. **Git Repository (if applicable):**
   - Commit history showing development progress
   - Meaningful commit messages

---

## 🏆 Bonus Features (Optional - Extra Credit)

Implement any of these for additional points:

1. **Database Integration:**
   - Replace in-memory storage with MongoDB or PostgreSQL
   - Use Mongoose or Sequelize ORM
   - Persistent data storage

2. **Advanced Features:**
   - Task categories/tags
   - Task priorities (High, Medium, Low)
   - Task search functionality
   - Task filtering and sorting
   - Task due date reminders
   - Task sharing between users

3. **Enhanced Security:**
   - Password strength requirements
   - Email verification
   - Password reset functionality
   - Rate limiting for login attempts

4. **UI Enhancements:**
   - Dark mode toggle
   - Task drag-and-drop reordering
   - Calendar view for tasks
   - Task statistics/charts
   - Export tasks to CSV/PDF

5. **Testing:**
   - Unit tests for functions
   - Integration tests for routes
   - Use Jest or Mocha

---

## 📊 Grading Rubric

| Category | Points | Criteria |
|----------|--------|----------|
| **Functionality** | 40 | All core features working correctly |
| **Authentication** | 20 | Secure login, registration, sessions |
| **Code Quality** | 15 | Clean, organized, well-commented code |
| **UI/UX** | 15 | Professional, responsive design |
| **Error Handling** | 10 | Proper validation and error messages |
| **Bonus Features** | +10 | Additional features implemented |

**Total: 100 points (+ up to 10 bonus points)**

---

## 📚 Resources

### Documentation
- [Express.js Documentation](https://expressjs.com/)
- [EJS Documentation](https://ejs.co/)
- [Bootstrap 5 Documentation](https://getbootstrap.com/docs/5.3/)
- [Bootstrap 5 Mobile-First Guide](https://getbootstrap.com/docs/5.3/layout/breakpoints/)
- [bcrypt Documentation](https://www.npmjs.com/package/bcrypt)
- [express-session Documentation](https://www.npmjs.com/package/express-session)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Mobile-First Design Principles](https://www.w3.org/WAI/mobile/)

### Tutorials
- Express.js Getting Started
- EJS Templating Guide
- Session Management in Express
- Password Hashing with bcrypt

---

## ⚠️ Important Notes

1. **Do NOT share code with other students** - This is an individual project
2. **Start early** - Don't wait until the last week
3. **Test thoroughly** - Make sure all features work before submission
4. **Ask for help** - If you're stuck, ask your instructor
5. **Document your code** - Comments help you and your instructor understand your code
6. **Commit regularly** - If using Git, commit your work frequently

---

## 🆘 Getting Help

If you encounter issues:

1. **Check Documentation:** Review official documentation first
2. **Debug:** Use `console.log()` to debug your code
3. **Error Messages:** Read error messages carefully - they often tell you what's wrong
4. **Ask Questions:** Don't hesitate to ask your instructor for clarification
5. **Stack Overflow:** Search for similar problems (but don't copy code directly)

---

## 🎓 Learning Outcomes

By completing this project, you will have demonstrated:

- ✅ Ability to build a complete full-stack application
- ✅ Understanding of authentication and security
- ✅ Proficiency in Express.js and middleware
- ✅ Skills in templating and dynamic content
- ✅ Knowledge of session management
- ✅ Ability to implement CRUD operations
- ✅ Experience with form handling and validation
- ✅ Understanding of responsive web design

---

## 📅 Timeline Suggestion

- **Week 1:** Project setup, basic server, home page
- **Week 2:** Authentication (register, login, logout, sessions)
- **Week 3:** Task CRUD operations (create, read, update, delete)
- **Week 4:** UI/UX enhancements, flash messages, styling
- **Week 5:** Error handling, validation, testing
- **Week 6:** Final polish, documentation, submission

---

**Good luck with your capstone project! 🚀**

*Remember: The goal is not just to complete the project, but to understand how all the pieces work together to create a functional web application.*

