<html><head></head><body><h1>Coding Conventions and Guidelines</h1>
<h2>Author:</h2>
<p><em><code></code></em></p>
<blockquote>
<p>These coding standards apply to the <strong>JUCSE Scheduling and Routine Management</strong> project.
All team members must follow these guidelines to ensure consistency, readability, and maintainability across the React codebase.</p>
</blockquote>
<hr>
<h2>1. Naming Conventions</h2>
<hr>
<h3>1.1 General Rules</h3>
<ul>
<li>Use <strong>meaningful and descriptive</strong> names.
<ul>
<li>❌ Bad: <code>data</code>, <code>temp</code>, <code>myComp</code>, <code>x</code></li>
<li>✅ Good: <code>scheduleList</code>, <code>facultyCard</code>, <code>routineTable</code></li>
</ul>
</li>
<li>Avoid abbreviations unless widely understood (e.g., <code>id</code>, <code>url</code>, <code>btn</code>).</li>
<li>Do not use single-letter variable names except for short loop counters (<code>i</code>, <code>j</code>, <code>k</code>).</li>
<li>Names should tell the reader exactly what the variable holds without needing a comment.</li>
</ul>
<hr>
<h3>1.2 Components</h3>
<ul>
<li>Use <strong>PascalCase</strong> for all React component names.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
function ScheduleCard() { ... }
function FacultyDashboard() { ... }
function RoutineTable() { ... }

// ❌ Wrong
function schedulecard() { ... }
function faculty_dashboard() { ... }
function routinetable() { ... }
</code></pre>
<ul>
<li>File names must match component names exactly:
<ul>
<li><code>ScheduleCard.jsx</code></li>
<li><code>FacultyDashboard.jsx</code></li>
<li><code>RoutineTable.jsx</code></li>
</ul>
</li>
</ul>
<hr>
<h3>1.3 Variables and Functions</h3>
<ul>
<li>Use <strong>camelCase</strong> for variables and function names.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
const courseList = [];
const isLoading = false;
const selectedFaculty = null;
function fetchSchedule() { ... }
function generateRoutine(semesterId) { ... }

// ❌ Wrong
const CourseList = [];
const is_loading = false;
function FetchSchedule() { ... }
function Generate_Routine() { ... }
</code></pre>
<hr>
<h3>1.4 Constants</h3>
<ul>
<li>Use <strong>UPPER_SNAKE_CASE</strong> for constants.</li>
</ul>
<pre><code class="language-jsx">const MAX_COURSES_PER_DAY = 5;
const MAX_PERIODS_PER_WEEK = 18;
const API_BASE_URL = "https://api.jucse-schedule.com";
const DEFAULT_SEMESTER = "Spring 2025";
const DAYS_OF_WEEK = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday"];
</code></pre>
<hr>
<h3>1.5 Props</h3>
<ul>
<li>Use <strong>camelCase</strong> for prop names.</li>
<li>Use descriptive prop names that clearly reflect the data being passed.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
&lt;ScheduleCard courseName="CSE-405" facultyName="Dr. Rahman" isActive={true} /&gt;

// ❌ Wrong
&lt;ScheduleCard course_name="CSE-405" FacultyName="Dr. Rahman" active={true} /&gt;
</code></pre>
<hr>
<h3>1.6 Boolean Variables</h3>
<ul>
<li>Prefix boolean variables with <code>is</code>, <code>has</code>, <code>can</code>, or <code>should</code>.</li>
</ul>
<pre><code class="language-jsx">const isLoggedIn = true;
const hasConflict = false;
const canEdit = userRole === "admin";
const shouldShowWarning = conflictCount &gt; 0;
</code></pre>
<hr>
<h3>1.7 Event Handlers</h3>
<ul>
<li>Prefix event handler functions with <code>handle</code>.</li>
<li>For callback props passed to children, use the <code>on</code> prefix.</li>
</ul>
<pre><code class="language-jsx">// Defining handlers
function handleSubmit(e) { ... }
function handleCourseSelect(courseId) { ... }
function handleDeleteRoutine(routineId) { ... }

// Passing as props — use "on" prefix
&lt;RoutineForm
  onSubmit={handleSubmit}
  onCancel={handleCancel}
  onCourseSelect={handleCourseSelect}
/&gt;
</code></pre>
<hr>
<h3>1.8 Custom Hooks</h3>
<ul>
<li>Custom hooks must always start with <code>use</code>.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
useSchedule.js
useFacultyList.js
useConflictDetector.js

// ❌ Wrong
scheduleHook.js
fetchFaculty.js
</code></pre>
<hr>
<h2>2. File and Folder Structure</h2>
<hr>
<pre><code>src/
├── components/         # Reusable UI components
│   ├── ScheduleCard/
│   │   ├── ScheduleCard.jsx
│   │   └── ScheduleCard.css
│   ├── Navbar/
│   │   ├── Navbar.jsx
│   │   └── Navbar.css
│   └── RoutineTable/
│       ├── RoutineTable.jsx
│       └── RoutineTable.css
├── pages/              # Route-level page components
│   ├── Home.jsx
│   ├── AdminDashboard.jsx
│   ├── FacultyView.jsx
│   └── RoutineManagement.jsx
├── hooks/              # Custom React hooks
│   ├── useSchedule.js
│   └── useFacultyList.js
├── context/            # React Context providers
│   └── AuthContext.jsx
├── services/           # API call functions
│   ├── scheduleService.js
│   └── facultyService.js
├── utils/              # Helper/utility functions
│   ├── formatTime.js
│   └── detectConflict.js
├── constants/          # App-wide constants
│   └── config.js
└── assets/             # Images, icons, fonts
</code></pre>
<ul>
<li>Each component lives in its <strong>own folder</strong> with its JSX and CSS file.</li>
<li>Never put API logic inside a component — always use <code>services/</code>.</li>
<li>Never put utility logic inside a component — always use <code>utils/</code>.</li>
</ul>
<hr>
<h2>3. Component Structure</h2>
<hr>
<p>Follow this standard internal ordering for every component:</p>
<pre><code class="language-jsx">// 1. Imports
import React, { useState, useEffect } from "react";
import "./ScheduleCard.css";

// 2. Component definition
function ScheduleCard({ courseName, facultyName, room, time }) {

  // 3. State declarations
  const [isExpanded, setIsExpanded] = useState(false);
  const [isLoading, setIsLoading] = useState(false);

  // 4. Effects
  useEffect(() =&gt; {
    // side effect logic here
  }, []);

  // 5. Handler functions
  function handleToggle() {
    setIsExpanded(!isExpanded);
  }

  function handleEdit() {
    // edit logic here
  }

  // 6. Return JSX
  return (
    &lt;div className="schedule-card"&gt;
      &lt;h3&gt;{courseName}&lt;/h3&gt;
      &lt;p&gt;{facultyName} — Room {room}&lt;/p&gt;
      &lt;p&gt;{time}&lt;/p&gt;
      &lt;button onClick={handleToggle}&gt;
        {isExpanded ? "Collapse" : "Details"}
      &lt;/button&gt;
    &lt;/div&gt;
  );
}

// 7. Export
export default ScheduleCard;
</code></pre>
<hr>
<h2>4. Code Layout</h2>
<hr>
<h3>4.1 Indentation</h3>
<ul>
<li>Use <strong>2 spaces</strong> per indentation level (standard for React/JSX).</li>
<li>Never use tabs.</li>
</ul>
<pre><code class="language-jsx">function Navbar() {
  return (
    &lt;nav&gt;
      &lt;ul&gt;
        &lt;li&gt;Home&lt;/li&gt;
        &lt;li&gt;Schedule&lt;/li&gt;
        &lt;li&gt;Routine&lt;/li&gt;
      &lt;/ul&gt;
    &lt;/nav&gt;
  );
}
</code></pre>
<hr>
<h3>4.2 Line Length</h3>
<ul>
<li>Keep lines under <strong>100 characters</strong>.</li>
<li>Break long JSX props across multiple lines — one prop per line when there are 3 or more:</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
&lt;ScheduleCard
  courseName="Digital Image Processing"
  facultyName="Dr. Hasan"
  room="Lab 3"
  time="08:30 AM"
  isActive={true}
/&gt;

// ❌ Wrong
&lt;ScheduleCard courseName="Digital Image Processing" facultyName="Dr. Hasan" room="Lab 3" time="08:30 AM" isActive={true} /&gt;
</code></pre>
<hr>
<h3>4.3 Blank Lines</h3>
<ul>
<li>Add <strong>one blank line</strong> between logical sections inside a component.</li>
<li>Add <strong>two blank lines</strong> between top-level function definitions.</li>
</ul>
<hr>
<h3>4.4 Semicolons</h3>
<ul>
<li>Always end statements with a semicolon.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
const courseId = "CSE-405";
import React from "react";

// ❌ Wrong
const courseId = "CSE-405"
</code></pre>
<hr>
<h3>4.5 Quotes</h3>
<ul>
<li>Use <strong>double quotes</strong> <code>"</code> for JSX attributes.</li>
<li>Use <strong>single quotes</strong> <code>'</code> or template literals for JavaScript strings.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
&lt;button className="submit-btn"&gt;Submit&lt;/button&gt;
const label = 'Submit Schedule';
const message = `Hello, ${userName}`;

// ❌ Wrong
&lt;button className='submit-btn'&gt;Submit&lt;/button&gt;
</code></pre>
<hr>
<h2>5. State Management</h2>
<hr>
<ul>
<li>Prefer <strong><code>useState</code></strong> for local component state.</li>
<li>Each <code>useState</code> should manage <strong>one logical piece of state</strong> — don't lump unrelated things together.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct — separate concerns
const [isLoading, setIsLoading] = useState(false);
const [errorMessage, setErrorMessage] = useState("");
const [scheduleList, setScheduleList] = useState([]);

// ❌ Avoid — unrelated state grouped together
const [state, setState] = useState({
  isLoading: false,
  error: "",
  data: [],
});
</code></pre>
<ul>
<li>Use <strong>React Context</strong> for shared global state (auth, user role, selected semester).</li>
<li>Avoid prop drilling more than 2 levels deep — use Context instead.</li>
</ul>
<pre><code class="language-jsx">// ✅ Good — using context for auth
const { currentUser } = useContext(AuthContext);

// ❌ Bad — drilling props through multiple components
&lt;Parent user={user}&gt;
  &lt;Child user={user}&gt;
    &lt;GrandChild user={user} /&gt;
  &lt;/Child&gt;
&lt;/Parent&gt;
</code></pre>
<ul>
<li><strong>Do not store derived values in state.</strong> Compute them directly from existing state.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct — derive from state
const [scheduleList, setScheduleList] = useState([]);
const totalCourses = scheduleList.length;           // derived, not stored
const hasConflict = scheduleList.some(s =&gt; s.conflict);

// ❌ Wrong — storing derived values in state
const [totalCourses, setTotalCourses] = useState(0); // redundant!
</code></pre>
<hr>
<h2>6. Comments</h2>
<hr>
<ul>
<li>Write comments for complex logic only — self-explanatory code doesn't need comments.</li>
<li>Comment <strong>why</strong> something is done, not <strong>what</strong> is done.</li>
</ul>
<pre><code class="language-jsx">// ✅ Useful comment — explains WHY
// Rooms 101–105 are reserved for labs and cannot be used for theory classes
const availableRooms = rooms.filter(r =&gt; r.number &gt; 105 || r.type === "theory");

// ✅ Useful comment — non-obvious business logic
// Detect scheduling conflict: same room AND same time slot
function hasConflict(a, b) {
  return a.room === b.room &amp;&amp; a.timeSlot === b.timeSlot;
}

// ❌ Unnecessary comment — the code is self-explanatory
// increment count by 1
setCount(count + 1);
</code></pre>
<ul>
<li>Use <code>//</code> for single-line comments.</li>
<li>Use <code>{/* comment */}</code> inside JSX.</li>
</ul>
<pre><code class="language-jsx">return (
  &lt;div className="schedule-card"&gt;
    {/* Show conflict badge only if there is an overlap */}
    {hasConflict &amp;&amp; &lt;span className="conflict-badge"&gt;Conflict!&lt;/span&gt;}
    &lt;p&gt;{courseName}&lt;/p&gt;
  &lt;/div&gt;
);
</code></pre>
<hr>
<h2>7. Imports Order</h2>
<hr>
<p>Always organize imports in this order:</p>
<pre><code class="language-jsx">// 1. React core
import React, { useState, useEffect } from "react";

// 2. Third-party libraries
import axios from "axios";
import { useNavigate } from "react-router-dom";

// 3. Context
import AuthContext from "../../context/AuthContext";

// 4. Internal components
import ScheduleCard from "../components/ScheduleCard/ScheduleCard";
import RoutineTable from "../components/RoutineTable/RoutineTable";

// 5. Hooks
import useSchedule from "../../hooks/useSchedule";

// 6. Utilities / services
import { formatTime } from "../../utils/formatTime";
import { fetchSchedule } from "../../services/scheduleService";

// 7. Constants
import { DAYS_OF_WEEK, MAX_COURSES_PER_DAY } from "../../constants/config";

// 8. Styles
import "./Dashboard.css";
</code></pre>
<hr>
<h2>8. CSS Conventions</h2>
<hr>
<ul>
<li>Use <strong>kebab-case</strong> for CSS class names.</li>
</ul>
<pre><code class="language-css">/* ✅ Correct */
.schedule-card { }
.faculty-name { }
.routine-table-header { }
.conflict-warning-badge { }

/* ❌ Wrong */
.scheduleCard { }
.FacultyName { }
.routineTableHeader { }
</code></pre>
<ul>
<li>Use <strong>component-scoped CSS files</strong> (e.g., <code>ScheduleCard.css</code> for <code>ScheduleCard.jsx</code>).</li>
<li>Prefix class names with the component name to avoid global conflicts.</li>
</ul>
<pre><code class="language-css">/* ScheduleCard.css */
.schedule-card { ... }
.schedule-card-title { ... }
.schedule-card-footer { ... }
.schedule-card-active { ... }   /* state variant */
</code></pre>
<ul>
<li>Avoid inline styles unless the value is dynamically computed.</li>
</ul>
<pre><code class="language-jsx">// ✅ Acceptable — dynamic value
&lt;div style={{ backgroundColor: course.color }}&gt;...&lt;/div&gt;

// ❌ Wrong — use a CSS class instead
&lt;div style={{ padding: "16px", fontWeight: "bold" }}&gt;...&lt;/div&gt;
</code></pre>
<hr>
<h2>9. Conditional Rendering</h2>
<hr>
<ul>
<li>Use the <strong>ternary operator</strong> for simple if/else rendering.</li>
<li>Use <strong>short-circuit (<code>&amp;&amp;</code>)</strong> for "render only if true" cases.</li>
<li>Avoid nested ternaries — extract to a variable instead.</li>
</ul>
<pre><code class="language-jsx">// ✅ Ternary — simple conditional
{isLoggedIn ? &lt;Dashboard /&gt; : &lt;LoginPage /&gt;}

// ✅ Short-circuit — render only when true
{hasConflict &amp;&amp; &lt;ConflictAlert message="Scheduling conflict detected!" /&gt;}

// ❌ Avoid — nested ternary is hard to read
{isAdmin ? &lt;AdminPanel /&gt; : isFaculty ? &lt;FacultyPanel /&gt; : &lt;StudentPanel /&gt;}

// ✅ Better — use a variable
let Panel = &lt;StudentPanel /&gt;;
if (isAdmin) Panel = &lt;AdminPanel /&gt;;
else if (isFaculty) Panel = &lt;FacultyPanel /&gt;;
return &lt;div&gt;{Panel}&lt;/div&gt;;
</code></pre>
<hr>
<h2>10. Lists and Keys</h2>
<hr>
<ul>
<li>Always provide a <strong>stable, unique <code>key</code></strong> prop when rendering lists.</li>
<li>Never use the array <strong>index</strong> as a key for dynamic lists.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct — using a stable unique ID
{scheduleList.map((course) =&gt; (
  &lt;ScheduleCard
    key={course.id}
    courseName={course.name}
    room={course.room}
  /&gt;
))}

// ❌ Wrong — using array index as key
{scheduleList.map((course, index) =&gt; (
  &lt;ScheduleCard key={index} courseName={course.name} /&gt;
))}
</code></pre>
<hr>
<h2>11. Git Commit Message Convention</h2>
<hr>
<p>Use a consistent format for all commit messages:</p>
<pre><code>&lt;type&gt;: &lt;short description&gt;
</code></pre>
<p><strong>Types:</strong></p>

Type | Use for
-- | --
feat | A new feature
fix | A bug fix
style | CSS or formatting changes
refactor | Code restructuring
docs | Documentation updates
chore | Dependency or config updates


<p><strong>Examples:</strong></p>
<pre><code>feat: add conflict detection for overlapping time slots
fix: fix active link highlight on route change
style: adjust responsive grid for routine table
docs: add coding standard wiki page
refactor: move fetch logic into useSchedule hook
chore: update react-router-dom to v6.14
</code></pre>
<hr>
<h2>References</h2>
<ul>
<li><a href="https://react.dev/">React Official Docs</a></li>
<li><a href="https://github.com/airbnb/javascript/tree/master/react">Airbnb React/JSX Style Guide</a></li>
<li><a href="https://www.conventionalcommits.org/">Conventional Commits</a></li>
<li><a href="https://peps.python.org/pep-0008/">PEP 8 (for general coding principles)</a></li>
<li><a href="https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf">SWE Wiki Coding Standard — JU CSE</a></li>
</ul></body></html># Coding Conventions and Guidelines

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
- Do not use single-letter variable names except for short loop counters (`i`, `j`, `k`).
- Names should tell the reader exactly what the variable holds without needing a comment.

---

### 1.2 Components

- Use **PascalCase** for all React component names.

```jsx
// ✅ Correct
function ScheduleCard() { ... }
function FacultyDashboard() { ... }
function RoutineTable() { ... }

// ❌ Wrong
function schedulecard() { ... }
function faculty_dashboard() { ... }
function routinetable() { ... }
```

- File names must match component names exactly:
  - `ScheduleCard.jsx`
  - `FacultyDashboard.jsx`
  - `RoutineTable.jsx`

---

### 1.3 Variables and Functions

- Use **camelCase** for variables and function names.

```jsx
// ✅ Correct
const courseList = [];
const isLoading = false;
const selectedFaculty = null;
function fetchSchedule() { ... }
function generateRoutine(semesterId) { ... }

// ❌ Wrong
const CourseList = [];
const is_loading = false;
function FetchSchedule() { ... }
function Generate_Routine() { ... }
```

---

### 1.4 Constants

- Use **UPPER_SNAKE_CASE** for constants.

```jsx
const MAX_COURSES_PER_DAY = 5;
const MAX_PERIODS_PER_WEEK = 18;
const API_BASE_URL = "https://api.jucse-schedule.com";
const DEFAULT_SEMESTER = "Spring 2025";
const DAYS_OF_WEEK = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday"];
```

---

### 1.5 Props

- Use **camelCase** for prop names.
- Use descriptive prop names that clearly reflect the data being passed.

```jsx
// ✅ Correct
<ScheduleCard courseName="CSE-405" facultyName="Dr. Rahman" isActive={true} />

// ❌ Wrong
<ScheduleCard course_name="CSE-405" FacultyName="Dr. Rahman" active={true} />
```

---

### 1.6 Boolean Variables

- Prefix boolean variables with `is`, `has`, `can`, or `should`.

```jsx
const isLoggedIn = true;
const hasConflict = false;
const canEdit = userRole === "admin";
const shouldShowWarning = conflictCount > 0;
```

---

### 1.7 Event Handlers

- Prefix event handler functions with `handle`.
- For callback props passed to children, use the `on` prefix.

```jsx
// Defining handlers
function handleSubmit(e) { ... }
function handleCourseSelect(courseId) { ... }
function handleDeleteRoutine(routineId) { ... }

// Passing as props — use "on" prefix
<RoutineForm
  onSubmit={handleSubmit}
  onCancel={handleCancel}
  onCourseSelect={handleCourseSelect}
/>
```

---

### 1.8 Custom Hooks

- Custom hooks must always start with `use`.

```jsx
// ✅ Correct
useSchedule.js
useFacultyList.js
useConflictDetector.js

// ❌ Wrong
scheduleHook.js
fetchFaculty.js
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
│   ├── Navbar/
│   │   ├── Navbar.jsx
│   │   └── Navbar.css
│   └── RoutineTable/
│       ├── RoutineTable.jsx
│       └── RoutineTable.css
├── pages/              # Route-level page components
│   ├── Home.jsx
│   ├── AdminDashboard.jsx
│   ├── FacultyView.jsx
│   └── RoutineManagement.jsx
├── hooks/              # Custom React hooks
│   ├── useSchedule.js
│   └── useFacultyList.js
├── context/            # React Context providers
│   └── AuthContext.jsx
├── services/           # API call functions
│   ├── scheduleService.js
│   └── facultyService.js
├── utils/              # Helper/utility functions
│   ├── formatTime.js
│   └── detectConflict.js
├── constants/          # App-wide constants
│   └── config.js
└── assets/             # Images, icons, fonts
```

- Each component lives in its **own folder** with its JSX and CSS file.
- Never put API logic inside a component — always use `services/`.
- Never put utility logic inside a component — always use `utils/`.

---

## 3. Component Structure

---

Follow this standard internal ordering for every component:

```jsx
// 1. Imports
import React, { useState, useEffect } from "react";
import "./ScheduleCard.css";

// 2. Component definition
function ScheduleCard({ courseName, facultyName, room, time }) {

  // 3. State declarations
  const [isExpanded, setIsExpanded] = useState(false);
  const [isLoading, setIsLoading] = useState(false);

  // 4. Effects
  useEffect(() => {
    // side effect logic here
  }, []);

  // 5. Handler functions
  function handleToggle() {
    setIsExpanded(!isExpanded);
  }

  function handleEdit() {
    // edit logic here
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
        <li>Routine</li>
      </ul>
    </nav>
  );
}
```

---

### 4.2 Line Length

- Keep lines under **100 characters**.
- Break long JSX props across multiple lines — one prop per line when there are 3 or more:

```jsx
// ✅ Correct
<ScheduleCard
  courseName="Digital Image Processing"
  facultyName="Dr. Hasan"
  room="Lab 3"
  time="08:30 AM"
  isActive={true}
/>

// ❌ Wrong
<ScheduleCard courseName="Digital Image Processing" facultyName="Dr. Hasan" room="Lab 3" time="08:30 AM" isActive={true} />
```

---

### 4.3 Blank Lines

- Add **one blank line** between logical sections inside a component.
- Add **two blank lines** between top-level function definitions.

---

### 4.4 Semicolons

- Always end statements with a semicolon.

```jsx
// ✅ Correct
const courseId = "CSE-405";
import React from "react";

// ❌ Wrong
const courseId = "CSE-405"
```

---

### 4.5 Quotes

- Use **double quotes** `"` for JSX attributes.
- Use **single quotes** `'` or template literals for JavaScript strings.

```jsx
// ✅ Correct
<button className="submit-btn">Submit</button>
const label = 'Submit Schedule';
const message = `Hello, ${userName}`;

// ❌ Wrong
<button className='submit-btn'>Submit</button>
```

---

## 5. State Management

---

- Prefer **`useState`** for local component state.
- Each `useState` should manage **one logical piece of state** — don't lump unrelated things together.

```jsx
// ✅ Correct — separate concerns
const [isLoading, setIsLoading] = useState(false);
const [errorMessage, setErrorMessage] = useState("");
const [scheduleList, setScheduleList] = useState([]);

// ❌ Avoid — unrelated state grouped together
const [state, setState] = useState({
  isLoading: false,
  error: "",
  data: [],
});
```

- Use **React Context** for shared global state (auth, user role, selected semester).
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

- **Do not store derived values in state.** Compute them directly from existing state.

```jsx
// ✅ Correct — derive from state
const [scheduleList, setScheduleList] = useState([]);
const totalCourses = scheduleList.length;           // derived, not stored
const hasConflict = scheduleList.some(s => s.conflict);

// ❌ Wrong — storing derived values in state
const [totalCourses, setTotalCourses] = useState(0); // redundant!
```

---

## 6. Comments

---

- Write comments for complex logic only — self-explanatory code doesn't need comments.
- Comment **why** something is done, not **what** is done.

```jsx
// ✅ Useful comment — explains WHY
// Rooms 101–105 are reserved for labs and cannot be used for theory classes
const availableRooms = rooms.filter(r => r.number > 105 || r.type === "theory");

// ✅ Useful comment — non-obvious business logic
// Detect scheduling conflict: same room AND same time slot
function hasConflict(a, b) {
  return a.room === b.room && a.timeSlot === b.timeSlot;
}

// ❌ Unnecessary comment — the code is self-explanatory
// increment count by 1
setCount(count + 1);
```

- Use `//` for single-line comments.
- Use `{/* comment */}` inside JSX.

```jsx
return (
  <div className="schedule-card">
    {/* Show conflict badge only if there is an overlap */}
    {hasConflict && <span className="conflict-badge">Conflict!</span>}
    <p>{courseName}</p>
  </div>
);
```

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

// 3. Context
import AuthContext from "../../context/AuthContext";

// 4. Internal components
import ScheduleCard from "../components/ScheduleCard/ScheduleCard";
import RoutineTable from "../components/RoutineTable/RoutineTable";

// 5. Hooks
import useSchedule from "../../hooks/useSchedule";

// 6. Utilities / services
import { formatTime } from "../../utils/formatTime";
import { fetchSchedule } from "../../services/scheduleService";

// 7. Constants
import { DAYS_OF_WEEK, MAX_COURSES_PER_DAY } from "../../constants/config";

// 8. Styles
import "./Dashboard.css";
```

---

## 8. CSS Conventions

---

- Use **kebab-case** for CSS class names.

```css
/* ✅ Correct */
.schedule-card { }
.faculty-name { }
.routine-table-header { }
.conflict-warning-badge { }

/* ❌ Wrong */
.scheduleCard { }
.FacultyName { }
.routineTableHeader { }
```

- Use **component-scoped CSS files** (e.g., `ScheduleCard.css` for `ScheduleCard.jsx`).
- Prefix class names with the component name to avoid global conflicts.

```css
/* ScheduleCard.css */
.schedule-card { ... }
.schedule-card-title { ... }
.schedule-card-footer { ... }
.schedule-card-active { ... }   /* state variant */
```

- Avoid inline styles unless the value is dynamically computed.

```jsx
// ✅ Acceptable — dynamic value
<div style={{ backgroundColor: course.color }}>...</div>

// ❌ Wrong — use a CSS class instead
<div style={{ padding: "16px", fontWeight: "bold" }}>...</div>
```

---

## 9. Conditional Rendering

---

- Use the **ternary operator** for simple if/else rendering.
- Use **short-circuit (`&&`)** for "render only if true" cases.
- Avoid nested ternaries — extract to a variable instead.

```jsx
// ✅ Ternary — simple conditional
{isLoggedIn ? <Dashboard /> : <LoginPage />}

// ✅ Short-circuit — render only when true
{hasConflict && <ConflictAlert message="Scheduling conflict detected!" />}

// ❌ Avoid — nested ternary is hard to read
{isAdmin ? <AdminPanel /> : isFaculty ? <FacultyPanel /> : <StudentPanel />}

// ✅ Better — use a variable
let Panel = <StudentPanel />;
if (isAdmin) Panel = <AdminPanel />;
else if (isFaculty) Panel = <FacultyPanel />;
return <div>{Panel}</div>;
```

---

## 10. Lists and Keys

---

- Always provide a **stable, unique `key`** prop when rendering lists.
- Never use the array **index** as a key for dynamic lists.

```jsx
// ✅ Correct — using a stable unique ID
{scheduleList.map((course) => (
  <ScheduleCard
    key={course.id}
    courseName={course.name}
    room={course.room}
  />
))}

// ❌ Wrong — using array index as key
{scheduleList.map((course, index) => (
  <ScheduleCard key={index} courseName={course.name} />
))}
```

---

## 11. Git Commit Message Convention

---

Use a consistent format for all commit messages:

```
<type>: <short description>
```

**Types:**

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `style` | CSS or formatting changes |
| `refactor` | Code restructuring |
| `docs` | Documentation updates |
| `chore` | Dependency or config updates |

**Examples:**

```
feat: add conflict detection for overlapping time slots
fix: fix active link highlight on route change
style: adjust responsive grid for routine table
docs: add coding standard wiki page
refactor: move fetch logic into useSchedule hook
chore: update react-router-dom to v6.14
```

---

## References

- [[React Official Docs](https://react.dev/)](https://react.dev/)
- [[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)](https://github.com/airbnb/javascript/tree/master/react)
- [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/)
- [[PEP 8 (for general coding principles)](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
- [[SWE Wiki Coding Standard — JU CSE](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)