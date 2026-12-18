# ✅ ToDoApp

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Design-6366F1?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-222222?style=for-the-badge&logo=github&logoColor=white)

A responsive task management application built with **HTML, CSS, and vanilla JavaScript**.

ToDoApp allows users to create, manage, edit, and delete tasks through a clean interface featuring a dark glassmorphism design.

### 🌐 [Live Demo](https://yamkelamazwi.github.io/ToDoApp/) | 💻 [Source Code](https://github.com/yamkelamazwi/ToDoApp)

---

## 📸 Preview

![ToDoApp Screenshot](./toDoApp.png)

---

## ✨ Features

- ✅ Create tasks with titles, dates, and descriptions
- ✏️ Edit existing tasks
- 🗑️ Delete tasks
- 📋 Display dynamically generated task cards
- ⚠️ Confirm before discarding unsaved changes
- 🔍 Identify tasks using unique IDs
- 🛡️ Sanitize special characters in task identifiers
- 📱 Responsive, mobile-first interface
- 🧊 Modern glassmorphism UI

---

## 🧠 Challenges & Problem-Solving

Building this application introduced several challenges that strengthened my understanding of JavaScript and frontend development.

### 1. Managing Tasks with JavaScript Objects

**Challenge:**

Each task needed to store multiple pieces of information while remaining individually identifiable.

**Solution:**

I used JavaScript objects to represent tasks and an array to manage the collection.

```javascript
const taskObj = {
  id: `${Date.now()}-${titleInput.value
    .toLowerCase()
    .split(" ")
    .join("-")}`,
  title: titleInput.value,
  date: dateInput.value,
  description: descriptionInput.value
};
```

**What I learned:**

- Working with objects and arrays
- Organizing application data
- Generating task identifiers
- Accessing and updating object properties

### 2. Finding and Updating Existing Tasks

**Challenge:**

Editing a task required locating the correct object in the task array without accidentally modifying another task.

**Solution:**

I used JavaScript's `findIndex()` method to locate tasks by their unique IDs.

```javascript
const dataArrIndex = taskData.findIndex(
  (item) => item.id === currentTask.id
);
```

**What I learned:**

- Array searching
- Callback functions
- Comparing object properties
- Updating application state

### 3. Handling Special Characters in Task IDs

**Challenge:**

Task names containing special characters, such as quotation marks or apostrophes, could cause problems when identifying dynamically generated HTML elements.

**Solution:**

I created a reusable function to remove special characters from generated task identifiers.

```javascript
const removeSpecialChars = (str) => {
  return str.replace(/[^a-zA-Z0-9 ]/g, "");
};
```

The function preserves letters, numbers, and spaces while removing unwanted special characters.

**What I learned:**

- Regular expressions
- String manipulation
- Debugging dynamic HTML identifiers
- Writing reusable utility functions

### 4. Preventing Accidental Data Loss

**Challenge:**

Users could accidentally close the task form while editing or creating a task.

**Solution:**

I implemented a confirmation dialog that allows users to decide whether to discard their changes.

**What I learned:**

- Conditional logic
- Browser dialog elements
- Form state management
- Designing safer user interactions

### 5. Building a Responsive Interface

**Challenge:**

The application needed to remain usable on smaller screens without sacrificing its visual appearance.

**Solution:**

I implemented a mobile-first layout using CSS Flexbox, responsive sizing, and media queries.

The interface uses translucent panels, backdrop blur, gradients, and subtle animations to create a modern glassmorphism aesthetic.

**What I learned:**

- Mobile-first CSS
- Responsive layouts
- CSS custom properties
- Flexbox
- Glassmorphism styling

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure and forms |
| CSS3 | Responsive layout and glassmorphism styling |
| JavaScript | Task management and application logic |
| DOM API | Dynamic rendering and event handling |
| Git | Version control |
| GitHub Pages | Application hosting |

---

## 📂 Project Structure

The application separates its core responsibilities into HTML, CSS, and JavaScript:

- **HTML:** Defines the application structure and task form.
- **CSS:** Controls the responsive design and visual styling.
- **JavaScript:** Handles task creation, editing, deletion, and dynamic rendering.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yamkelamazwi/ToDoApp.git
```

### 2. Navigate into the project

```bash
cd ToDoApp
```

### 3. Run the application

Open `index.html` in your browser.

No frameworks or package installations are required.

Alternatively, try the hosted version:

**[Launch ToDoApp](https://yamkelamazwi.github.io/ToDoApp/)**

---

## 🔮 Future Improvements

Potential features for future development:

- [ ] Task completion tracking
- [ ] Filter tasks by completion status
- [ ] Search functionality
- [ ] Task priority levels
- [ ] Due-date reminders
- [ ] Dark/light theme toggle
- [ ] Improved keyboard accessibility

---

## 📚 Key Takeaways

This project helped me move beyond learning JavaScript syntax and toward understanding how different parts of a web application work together.

Some of my biggest takeaways include:

- Understanding how JavaScript objects represent application data
- Using arrays to manage collections of tasks
- Manipulating the DOM dynamically
- Handling user interactions through event listeners
- Debugging problems caused by unexpected input
- Creating reusable functions
- Building responsive interfaces without relying on frameworks

The most valuable lesson was learning to approach bugs systematically, understand their causes, and implement solutions rather than simply changing code until something works.

---

## 👨‍💻 Author

**Yamkela Mazwi**

Aspiring Frontend Developer | JavaScript Enthusiast

- GitHub: [@yamkelamazwi](https://github.com/yamkelamazwi)
- Live Project: [ToDoApp](https://yamkelamazwi.github.io/ToDoApp/)

---

⭐ If you found this project interesting, consider giving the repository a star!
