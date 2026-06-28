# Coding Conventions and Guidelines

## Author:
*`Your Name (Initials)`*

> These coding standards apply to the **JUCSE Scheduling and Routine Management** project.
> All team members must follow these guidelines to ensure consistency, readability, and maintainability across the React codebase.

---

## 1. Naming Conventions

---

### 1.1 General Rules

- Use **meaningful and descriptive** names.
  - ❌ Bad: `data`, `temp`, `myComp`, `x`
  - ✅ Good: `scheduleList`, `facultyCard`, `routineTable`
- Avoid abbreviations unless widely understood (e.g., `id`, `url`, `btn`).

---

### 1.2 Components

- Use **PascalCase** for all React component names.

```jsx
// ✅ Correct
function ScheduleCard() { ... }
function FacultyDashboard() { ... }

// ❌ Wrong
function schedulecard() { ... }
function faculty_dashboard() { ... }
```

- File names must match component names exactly:
  - `ScheduleCard.jsx`
  - `FacultyDashboard.jsx`

---

### 1.3 Variables and Functions

- Use **camelCase** for variables and function names.

```jsx
// ✅ Correct
const courseList = [];
const isLoading = false;
function fetchSchedule() { ... }

// ❌ Wrong
const CourseList = [];
const is_loading = false;
function FetchSchedule() { ... }
```

---

### 1.4 Constants

- Use **UPPER_SNAKE_CASE** for constants.

```jsx
const MAX_COURSES_PER_DAY = 5;
const API_BASE_URL = "https://api.jucse-schedule.com";
```

---

### 1.5 Props

- Use **camelCase** for prop names.

```jsx
// ✅ Correct
<ScheduleCard courseName="CSE-405" facultyName="Dr. Rahman" isActive={true} />

// ❌ Wrong
<ScheduleCard course_name="CSE-405" FacultyName="Dr. Rahman" />
```

---

### 1.6 Boolean Variables

- Prefix boolean variables with `is`, `has`, or `can`.

```jsx
const isLoggedIn = true;
const hasConflict = false;
const canEdit = userRole === "admin";
```

---

### 1.7 Event Handlers

- Prefix event handler functions with `handle`.

```jsx
function handleSubmit(e) { ... }
function handleCourseSelect(courseId) { ... }
const handleDelete = (id) => { ... }
```

---

## 2. File and Folder Structure

---

```
src/
├── components/         # Reusable UI components
│   ├── ScheduleCard/
│   │   ├── ScheduleCard.jsx
│   │   └── ScheduleCard.css
│   └── Navbar/
│       ├── Navbar.jsx
│       └── Navbar.css
├── pages/              # Route-level page components
│   ├── Home.jsx
│   ├── Dashboard.jsx
│   └── Routine.jsx
├── hooks/              # Custom React hooks
│   └── useSchedule.js
├── context/            # React Context providers
│   └── AuthContext.jsx
├── services/           # API call functions
│   └── scheduleService.js
├── utils/              # Helper/utility functions
│   └── formatTime.js
└── assets/             # Images, icons, fonts
```

- Each component lives in its **own folder** with its JSX and CSS file.

---

## 3. Component Structure

---

- Follow this standard structure for every component:

```jsx
// 1. Imports
import React, { useState, useEffect } from "react";
import "./ScheduleCard.css";

// 2. Component definition
function ScheduleCard({ courseName, facultyName, room, time }) {

  // 3. State declarations
  const [isExpanded, setIsExpanded] = useState(false);

  // 4. Effects
  useEffect(() => {
    // side effect logic
  }, []);

  // 5. Handler functions
  function handleToggle() {
    setIsExpanded(!isExpanded);
  }

  // 6. Return JSX
  return (
    <div className="schedule-card">
      <h3>{courseName}</h3>
      <p>{facultyName} — Room {room}</p>
      <p>{time}</p>
      <button onClick={handleToggle}>
        {isExpanded ? "Collapse" : "Details"}
      </button>
    </div>
  );
}

// 7. Export
export default ScheduleCard;
```

---

## 4. Code Layout

---

### 4.1 Indentation

- Use **2 spaces** per indentation level (standard for React/JSX).
- Never use tabs.

```jsx
function Navbar() {
  return (
    <nav>
      <ul>
        <li>Home</li>
        <li>Schedule</li>
      </ul>
    </nav>
  );
}
```

---

### 4.2 Line Length

- Keep lines under **100 characters**.
- Break long JSX props across multiple lines:

```jsx
// ✅ Correct
<ScheduleCard
  courseName="Digital Image Processing"
  facultyName="Dr. Hasan"
  room="Lab 3"
  time="08:30 AM"
/>

// ❌ Wrong
<ScheduleCard courseName="Digital Image Processing" facultyName="Dr. Hasan" room="Lab 3" time="08:30 AM" />
```

---

### 4.3 Blank Lines

- Add **one blank line** between logical sections inside a component.
- Add **two blank lines** between top-level function definitions.

---

## 5. State Management

---

- Prefer **`useState`** for local component state.
- Use **React Context** for shared global state (auth, user role, theme).
- Avoid prop drilling more than 2 levels deep — use Context instead.

```jsx
// ✅ Good — using context for auth
const { currentUser } = useContext(AuthContext);

// ❌ Bad — drilling props through multiple components
<Parent user={user}>
  <Child user={user}>
    <GrandChild user={user} />
  </Child>
</Parent>
```

---

## 6. Comments

---

- Write comments for complex logic only — self-explanatory code doesn't need comments.

```jsx
// ✅ Useful comment
// Detect scheduling conflict: same room, same time slot
function hasConflict(a, b) {
  return a.room === b.room && a.timeSlot === b.timeSlot;
}

// ❌ Unnecessary comment
// increment count by 1
setCount(count + 1);
```

- Use `//` for single-line comments, `/* */` for block comments.
- For JSX, use `{/* comment */}` syntax.

---

## 7. Imports Order

---

Always organize imports in this order:

```jsx
// 1. React core
import React, { useState, useEffect } from "react";

// 2. Third-party libraries
import axios from "axios";
import { useNavigate } from "react-router-dom";

// 3. Internal components
import ScheduleCard from "../components/ScheduleCard/ScheduleCard";

// 4. Utilities / services
import { formatTime } from "../utils/formatTime";

// 5. Styles
import "./Dashboard.css";
```

---

## 8. CSS Conventions

---

- Use **kebab-case** for CSS class names.

```css
/* ✅ Correct */
.schedule-card { ... }
.faculty-name { ... }

/* ❌ Wrong */
.scheduleCard { ... }
.FacultyName { ... }
```

- Use **component-scoped CSS files** (e.g., `ScheduleCard.css` for `ScheduleCard.jsx`).
- Avoid inline styles unless dynamically computed.

---

## References

- [[React Official Docs](https://react.dev/)](https://react.dev/)
- [[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)](https://github.com/airbnb/javascript/tree/master/react)
- [[PEP 8 (for general coding principles)](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
- [[SWE Wiki Coding Standard — JU CSE](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)