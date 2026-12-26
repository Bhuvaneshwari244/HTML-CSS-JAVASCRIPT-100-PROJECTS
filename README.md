# 🌐 HTML, CSS & JavaScript – 100 Projects

![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactivity-F7DF1E?logo=javascript&logoColor=black)
![Frontend Development](https://img.shields.io/badge/Frontend-Web%20Development-purple)
![Projects](https://img.shields.io/badge/Projects-100-brightgreen)

A collection of **100 HTML, CSS, and JavaScript projects** developed through practical frontend development exercises.

This repository showcases my hands-on learning in building interactive web pages, responsive user interfaces, animations, dynamic components, games, utility applications, and creative website designs. 

The projects focus on strengthening frontend development fundamentals through practical implementation and continuous coding practice.
 
--- 
 
## 📌 Table of Contents

1. [About the Repository](#-about-the-repository)
2. [Introduction to Frontend Development](#-introduction-to-frontend-development)
3. [Technologies Explained](#-technologies-explained)
4. [Core Concepts Covered](#-core-concepts-covered)
5. [Project Collection](#-project-collection) 
6. [Project Categories](#-project-categories)
7. [How HTML, CSS and JavaScript Work Together](#-how-html-css-and-javascript-work-together)
8. [Installation and Setup](#-installation-and-setup)
9. [How to Run the Projects](#-how-to-run-the-projects)
10. [Skills Developed](#-skills-developed)
11. [Repository Structure](#-repository-structure)
12. [Learning Outcomes](#-learning-outcomes)
13. [About Me](#-about-me)

---

## 🎯 About the Repository

This repository contains a collection of frontend development projects created using:

- HTML5
- CSS3
- JavaScript

The primary objective is to understand how modern websites are structured, styled, and made interactive.

Instead of focusing only on theoretical concepts, I practiced frontend development by creating individual projects covering animations, navigation menus, forms, calculators, image galleries, games, dynamic content, and website layouts.

### Main Objectives

- Understand the fundamentals of web development.
- Create structured web pages using HTML.
- Design attractive interfaces using CSS.
- Develop interactive functionality using JavaScript.
- Understand DOM manipulation and event handling.
- Implement animations and transitions.
- Build reusable UI components.
- Improve problem-solving and frontend development skills.

---

## 💡 Introduction to Frontend Development

Frontend development is the process of creating the visual and interactive parts of a website or web application that users directly interact with.

It mainly involves three core technologies:

| Technology | Responsibility |
|---|---|
| HTML | Defines the structure and content |
| CSS | Controls styling, layout, and appearance |
| JavaScript | Adds functionality and interactivity |

### Frontend Development Workflow 

```text
        HTML
         |
         v
   Page Structure
         |
         v
        CSS
         |
         v
  Styling and Layout
         |
         v
    JavaScript
         |
         v
 Interactivity and Logic
         |
         v
  Complete Web Application
```

---

## 🛠️ Technologies Explained

### 1. HTML5 – HyperText Markup Language

HTML is the standard markup language used to create the structure of web pages. 

It defines elements such as headings, paragraphs, images, links, tables, forms, and sections.

**Important HTML Concepts:**

- Document structure
- Headings and paragraphs
- Links and navigation
- Images and multimedia
- Lists and tables
- Forms and input elements
- Semantic HTML
- HTML attributes
- Buttons and containers

**Example:**
 
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Website</title>
</head>
<body>

    <h1>Welcome to My Website</h1>
    <p>This is my first web page.</p>

    <button>Click Me</button>

</body>
</html>
```

### 2. CSS3 – Cascading Style Sheets

CSS is used to style HTML elements and control the visual presentation of web pages.

It helps create attractive layouts, responsive designs, transitions, and animations.

**Important CSS Concepts:**

- Selectors and properties
- Colors and backgrounds
- Fonts and typography
- Box model
- Margin and padding
- Borders and shadows
- Display properties
- Positioning
- Flexbox
- CSS Grid
- Pseudo-classes and pseudo-elements
- Transitions and animations
- Responsive design
- Media queries
- Transformations

**Example:**

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    text-align: center;
}

h1 {
    color: #2563eb;
}

button {
    background-color: #2563eb;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background-color: #1d4ed8;
}
```

### 3. JavaScript – Programming Language of the Web

JavaScript is a programming language used to make websites dynamic and interactive.

It allows developers to respond to user actions, manipulate HTML elements, validate forms, update content, and implement application logic.

**Important JavaScript Concepts:**

- Variables and data types
- Operators
- Conditional statements
- Loops
- Functions
- Arrays and objects
- Strings and numbers
- Arrow functions
- Array methods
- DOM manipulation
- Event handling
- Form validation
- Timers
- Asynchronous JavaScript
- Promises and async/await
- Fetch API

**Example:**

```javascript
function showMessage() {
    alert("Welcome to JavaScript!");
}
```

```html
<button onclick="showMessage()">
    Click Here
</button>
```

---

## 📚 Core Concepts Covered

### 1. DOM Manipulation

DOM stands for **Document Object Model**.

It represents an HTML document as a tree of objects, allowing JavaScript to access and modify page elements dynamically.

Common methods:

| Method | Purpose |
|---|---|
| `getElementById()` | Select an element using its ID |
| `querySelector()` | Select the first matching element |
| `querySelectorAll()` | Select all matching elements |
| `createElement()` | Create a new HTML element |
| `appendChild()` | Add an element to another element |
| `remove()` | Remove an element |
| `classList.add()` | Add a CSS class |
| `classList.remove()` | Remove a CSS class |
| `textContent` | Read or update text |

Example:

```javascript
const heading = document.getElementById("title");

heading.textContent = "Welcome to Frontend Development";
```

### 2. Event Handling

Events are actions or occurrences detected by the browser, such as clicks, keyboard input, mouse movement, and form submission.

Common events:

- `click`
- `mouseover`
- `mouseout`
- `keydown`
- `keyup`
- `submit`
- `change`
- `input`
- `load`

Example:

```javascript
const button = document.querySelector("button");

button.addEventListener("click", function() {
    alert("Button clicked!");
});
```

### 3. CSS Animations and Transitions

CSS animations and transitions help create smooth visual effects.

**Transitions** gradually change CSS property values when a state changes.

```css
button {
    transition: background-color 0.3s ease;
}

button:hover {
    background-color: orange;
}
```

**Animations** allow elements to move or change appearance through keyframes.

```css
@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(100px);
    }
}

.box {
    animation: move 2s infinite alternate;
}
```

### 4. Responsive Web Design

Responsive web design ensures that websites adapt to different screen sizes, including desktops, tablets, and mobile devices.

Important techniques:

- Flexible layouts
- CSS Flexbox
- CSS Grid
- Relative units
- Media queries
- Responsive images

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

### 5. Form Validation

Form validation checks whether user-provided information satisfies the required conditions.

Examples include:

- Required fields
- Email validation
- Password validation
- Input length restrictions
- Numeric validation

```javascript
function validateEmail(email) {
    const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    return pattern.test(email);
}
```

### 6. Array Methods

JavaScript provides built-in array methods to process and manipulate collections of data.

| Method | Purpose |
|---|---|
| `map()` | Transform array elements |
| `filter()` | Select elements based on conditions |
| `find()` | Find the first matching element |
| `forEach()` | Iterate over elements |
| `reduce()` | Combine elements into a single value |
| `sort()` | Sort array elements |
| `includes()` | Check whether a value exists |

Example:

```javascript
const numbers = [10, 20, 30, 40, 50];

const filtered = numbers.filter(
    number => number > 20
);

console.log(filtered);
```

### 7. Asynchronous JavaScript

Asynchronous JavaScript allows operations to execute without blocking the main execution flow while waiting for certain tasks.

Important concepts:

- Callbacks
- Promises
- `async`
- `await`
- Fetch API
- Error handling

Example:

```javascript
async function getData() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/posts"
        );

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.error("Error:", error);
    }
}
```

---

## 💻 Project Collection

The repository contains 100 numbered project folders. Below are examples of projects visible in the repository.

| No. | Project Name | Main Learning Area |
|---:|---|---|
| 01 | Background Video | Video backgrounds |
| 02 | Creative Loading Animation | CSS animation |
| 03 | Custom Scrollbar | CSS customization |
| 04 | Creative Image Hover Effect | Hover effects |
| 05 | Top 5 Creative Buttons | Button styling |
| 06 | Creative Menus | Navigation UI |
| 07 | Creative Image Effect | Image styling |
| 08 | Creative Cards | Card components |
| 09 | Tooltip | Interactive UI |
| 10 | Accordion | Expandable components |
| 11 | Scrollbar | CSS styling |
| 12 | Image Background Text | Background effects |
| 13 | Page Scroll Indicator | Scroll interaction |
| 14 | Heart | CSS effects |
| 15 | Background Color Changer | DOM manipulation |
| 16 | Auto Text | Dynamic text |
| 17 | Cursor | Mouse interaction |
| 18 | Video Trailer Popup | Modal interaction |
| 19 | Color Toggler | Dynamic styling |
| 20 | Animated Navigation | Navigation animation |
| 23 | Simple Calculator | JavaScript logic |
| 25 | Progress Steps | Interactive UI |
| 26 | Popup Form | Forms and modals |
| 27 | Lazy Loading | Loading optimization |
| 28 | Show Hide Password | Form interaction |
| 35 | Image Gallery | Image presentation |
| 37 | Expanding Cards | Interactive components |
| 38 | KeyCode | Keyboard events |
| 39 | Tabs | Tab navigation |
| 42 | Random Quote | Dynamic content |
| 43 | Email Validation | Form validation |
| 45 | Digital Clock | Date and time |
| 46 | Browse File Upload | File input |
| 48 | Search and Highlight | Search functionality |
| 49 | Custom Range Slider | Input controls |
| 60 | Modern Calculator | JavaScript logic |
| 64 | Gradient Generator | CSS generation |
| 67 | Password Generator | Random generation |
| 68 | Box Shadow Generator | CSS customization |
| 69 | Decimal to Binary Converter | Number conversion |
| 70 | Captcha Project | Validation |
| 71 | Drag and Drop | Drag-and-drop interaction |
| 75 | Todo List | CRUD-style UI |
| 78 | Dad Jokes | Dynamic content |
| 80 | Live User Filter | Search and filtering |
| 82 | Emoji Catcher Game | Game interaction |
| 84 | BookList Project | Data management |
| 86 | Typing Game | Keyboard interaction |
| 90 | Construction Landing Page | Website design |
| 91 | Foody Landing Page | Landing page design |
| 97 | Form Validation | Input validation |
| 98 | Meal Finder | Search and API-related functionality |
| 99 | GitHub Profile Clone | Profile UI |
| 100 | Wikipedia Clone | Search-oriented interface |

*The table highlights selected projects rather than describing every implementation in detail. Refer to the numbered folders for the complete collection.*

---

## 🧩 Project Categories

The projects can be explored through these learning categories.

### 🎨 UI Components and Styling

- Creative Buttons
- Creative Cards
- Tooltips
- Custom Scrollbar
- Animated Navigation
- Rounded Navbar
- Expanding Cards
- Custom Range Slider

**Focus:** CSS selectors, layouts, hover effects, styling, and reusable components.

### ✨ Animations and Visual Effects

- Creative Loading Animation
- Creative Image Hover Effect
- CSS Clip Path Animation
- Rotating Text
- Background Image Carousel
- Sidebar Animation
- Animated Images Website

**Focus:** CSS transitions, keyframes, transforms, and animation effects.

### ⚙️ JavaScript Utilities

- Simple Calculator
- Modern Calculator
- Digital Clock
- Password Generator
- Gradient Generator
- Decimal to Binary Converter
- World Counter
- Timer

**Focus:** Functions, conditions, loops, events, calculations, and dynamic updates.

### 📝 Forms and User Interaction

- Popup Form
- Show Hide Password
- Email Validation
- Two Sided Form
- Form Validation
- Feedback
- Captcha Project

**Focus:** Input handling, validation, event listeners, and user interaction.

### 🖼️ Dynamic Content and Data Handling

- Random Images Feed
- Random Quote
- Random User
- Live User Filter
- Dad Jokes
- Meal Finder
- GitHub Profile Clone
- Wikipedia Clone

**Focus:** Dynamic rendering, searching, filtering, and data presentation.

### 🎮 Games and Interactive Applications

- Emoji Catcher Game
- Typing Game
- Shape Clicker Game
- Todo List
- BookList Project

**Focus:** Application logic, event handling, state updates, and DOM manipulation.

### 🌐 Website and Landing Page Designs

- Construction Landing Page
- Foody Landing Page
- Coffee
- The Art
- Hoodie
- Chairs

**Focus:** Layout design, typography, colors, responsive styling, and visual presentation.

---

## 🔄 How HTML, CSS and JavaScript Work Together

These three technologies work together to create complete frontend applications.

Consider a simple interactive counter.

**HTML – Structure**

```html
<h2 id="count">0</h2>

<button id="increase">
    Increase
</button>
```

**CSS – Appearance**

```css
button {
    padding: 10px 20px;
    background-color: blue;
    color: white;
    border: none;
    cursor: pointer;
}
```

**JavaScript – Functionality**

```javascript
let count = 0;

const display = document.getElementById("count");
const button = document.getElementById("increase");

button.addEventListener("click", () => {
    count++;
    display.textContent = count;
});
```

**Result:** HTML creates the counter and button, CSS styles them, and JavaScript updates the counter whenever the user clicks the button.

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/HTML-CSS-JAVASCRIPT-100-PROJECTS.git
```

### 2. Navigate to the Repository

```bash
cd HTML-CSS-JAVASCRIPT-100-PROJECTS
```

### 3. Open in Visual Studio Code

```bash
code .
```

### 4. Explore the Project Folders

Select any numbered project folder and locate its HTML entry file.

---

## ▶️ How to Run the Projects

Most basic HTML, CSS, and JavaScript projects can be executed directly in a web browser.

**Method 1: Browser**

1. Open the required project folder.
2. Locate its `index.html` file.
3. Double-click the file.
4. The project opens in your default browser.

**Method 2: Visual Studio Code**

1. Open the repository in VS Code.
2. Open the required project folder.
3. Open `index.html`.
4. Use the Live Server extension if installed.
5. View the project in your browser.

**Note:** Projects that use external APIs or additional dependencies may require internet access or extra setup.

---

## 📈 Skills Developed

| Area | Skills |
|---|---|
| HTML5 | Page structure, forms, semantic elements |
| CSS3 | Styling, layouts, Flexbox, Grid |
| JavaScript | Programming logic, functions, arrays |
| DOM | Dynamic HTML manipulation |
| Events | Click, keyboard, mouse, and form events |
| Animations | Transitions, transformations, keyframes |
| Responsive Design | Media queries and flexible layouts |
| Validation | Form and input validation |
| Problem Solving | Practical coding and debugging |
| UI Development | Interactive components and page design |

---

## 📁 Repository Structure

```text
HTML-CSS-JAVASCRIPT-100-PROJECTS/
│
├── 01.bg-video/
├── 02.Creative Loading Animation/
├── 03. Custom Scrollbar/
├── 04. Creative Image Hover Effect/
├── 05. Top 5 Creative Buttons/
├── 06. Creative Menus/
├── 07. Creative Image Effect/
├── 08. Creative Cards/
├── 09. Tooltip/
├── 10. Accordion/
│
├── 11. Scrollbar/
├── 12. Image Bg Text/
├── 13. Page Scroll Indicator/
├── ...
│
├── 23. Simple Calculator/
├── 35. Image Gallery/
├── 45. Digital Clock/
├── 64. Gradient Generator/
├── 75. Todo List/
├── 86. Typing Game/
├── 97. Form Validation/
├── 98. Meal Finder/
├── 99. Github Profile Clone/
├── 100. Wikipedia Clone/
│
└── README.md
```

*The ellipsis represents the remaining numbered project folders.*

---

## 🎓 Learning Outcomes

Working through this project collection helped me strengthen my frontend development fundamentals through practical implementation.

Key takeaways:

- Developed a stronger understanding of HTML page structure.
- Improved CSS styling and layout development.
- Practiced JavaScript programming fundamentals.
- Learned to manipulate web pages using the DOM.
- Implemented interactive elements using event listeners.
- Explored CSS animations and transitions.
- Practiced form validation and user input handling.
- Built utility applications, games, and website interfaces.
- Improved debugging and problem-solving skills.

---

## 🚀 Future Learning Goals

- Explore advanced JavaScript concepts.
- Build more responsive and accessible interfaces.
- Integrate frontend applications with REST APIs.
- Learn modern frontend frameworks such as React.
- Develop full-stack web applications.
- Improve UI/UX design and frontend architecture.

---

## 👩‍💻 About Me

**Bhuvaneshwari Rebba**

Aspiring Software Developer | Python | Data Analytics | Machine Learning | Frontend Development

I enjoy learning new technologies and building practical projects that strengthen my programming and development skills.

**GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

**Repository:** [HTML-CSS-JAVASCRIPT-100-PROJECTS](https://github.com/Bhuvaneshwari244/HTML-CSS-JAVASCRIPT-100-PROJECTS)

---

⭐ If you find this repository useful, feel free to explore the projects and follow my learning journey.

**Learning by building. Improving through practice. Growing as a developer.**
