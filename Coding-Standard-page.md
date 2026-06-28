<html><head></head><body><h1>Coding Conventions and Guidelines</h1>
<h2>Author:</h2>
<p><em><code></code></em></p>
<blockquote>
<p>These coding standards apply to the <strong>JUCSE Scheduling and Routine Management</strong> project.
All team members <strong>must</strong> follow these guidelines to ensure consistency, readability, scalability, and maintainability across the entire React codebase. Non-compliance will be flagged during code review.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#1-naming-conventions">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#2-file-and-folder-structure">File and Folder Structure</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#3-component-structure">Component Structure</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#4-code-layout-and-formatting">Code Layout and Formatting</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#5-props-and-proptypes">Props and PropTypes</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#6-state-management">State Management</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#7-hooks--rules-and-best-practices">Hooks — Rules and Best Practices</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#8-custom-hooks">Custom Hooks</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#9-api-calls-and-async-handling">API Calls and Async Handling</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#10-error-handling">Error Handling</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#11-comments-and-documentation">Comments and Documentation</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#12-imports-order">Imports Order</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#13-css-and-styling-conventions">CSS and Styling Conventions</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#14-conditional-rendering">Conditional Rendering</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#15-lists-and-keys">Lists and Keys</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#16-performance-best-practices">Performance Best Practices</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#17-git-commit-message-convention">Git Commit Message Convention</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#18-dos-and-donts-summary">Do's and Don'ts Summary</a></li>
<li><a href="https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#references">References</a></li>
</ol>
<hr>
<h2>1. Naming Conventions</h2>
<hr>
<h3>1.1 General Rules</h3>
<ul>
<li>Use <strong>meaningful and descriptive</strong> names. The name should clearly communicate what the variable, function, or component does.
<ul>
<li>❌ Bad: <code>data</code>, <code>temp</code>, <code>myComp</code>, <code>x</code>, <code>thing</code>, <code>val</code></li>
<li>✅ Good: <code>scheduleList</code>, <code>facultyCard</code>, <code>routineTable</code>, <code>selectedCourseId</code></li>
</ul>
</li>
<li>Avoid abbreviations unless they are universally understood (e.g., <code>id</code>, <code>url</code>, <code>btn</code>, <code>img</code>).</li>
<li>Do not use single-letter variable names except for short loop counters (<code>i</code>, <code>j</code>, <code>k</code>).</li>
<li>Names should be self-documenting — a reader should understand what it holds without needing a comment.</li>
</ul>
<hr>
<h3>1.2 Components</h3>
<ul>
<li>Use <strong>PascalCase</strong> for all React component names — both functional and class-based.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
function ScheduleCard() { ... }
function FacultyDashboard() { ... }
function RoutineTable() { ... }
class ConflictChecker extends React.Component { ... }

// ❌ Wrong
function schedulecard() { ... }
function faculty_dashboard() { ... }
function routinetable() { ... }
</code></pre>
<ul>
<li>
<p>File names must <strong>exactly match</strong> the component name:</p>
<ul>
<li><code>ScheduleCard.jsx</code> → exports <code>ScheduleCard</code></li>
<li><code>FacultyDashboard.jsx</code> → exports <code>FacultyDashboard</code></li>
<li><code>RoutineTable.jsx</code> → exports <code>RoutineTable</code></li>
</ul>
</li>
<li>
<p>Page-level components (route targets) go in <code>/pages/</code> and follow the same PascalCase rule:</p>
<ul>
<li><code>Home.jsx</code>, <code>AdminDashboard.jsx</code>, <code>RoutineView.jsx</code></li>
</ul>
</li>
</ul>
<hr>
<h3>1.3 Variables and Functions</h3>
<ul>
<li>Use <strong>camelCase</strong> for all variable and function names.</li>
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
<li>Use <strong>UPPER_SNAKE_CASE</strong> for application-wide constants defined outside components.</li>
</ul>
<pre><code class="language-jsx">// constants/config.js
export const MAX_COURSES_PER_DAY = 5;
export const MAX_PERIODS_PER_WEEK = 18;
export const API_BASE_URL = "https://api.jucse-schedule.com/v1";
export const DEFAULT_SEMESTER = "Spring 2025";
export const DAYS_OF_WEEK = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday"];
</code></pre>
<hr>
<h3>1.5 Props</h3>
<ul>
<li>Use <strong>camelCase</strong> for all prop names when passing them to components.</li>
<li>Use <strong>descriptive prop names</strong> that clearly reflect the data being passed.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
&lt;ScheduleCard
  courseName="CSE-405"
  facultyName="Dr. Rahman"
  roomNumber="Lab 3"
  isActive={true}
  onSelect={handleCourseSelect}
/&gt;

// ❌ Wrong
&lt;ScheduleCard
  course_name="CSE-405"
  FacultyName="Dr. Rahman"
  room="Lab 3"
  active={true}
  select={handleCourseSelect}
/&gt;
</code></pre>
<hr>
<h3>1.6 Boolean Variables</h3>
<ul>
<li>Always prefix boolean variables/props with <code>is</code>, <code>has</code>, <code>can</code>, <code>should</code>, or <code>did</code>.</li>
</ul>
<pre><code class="language-jsx">// State
const [isLoading, setIsLoading] = useState(false);
const [hasConflict, setHasConflict] = useState(false);
const [isModalOpen, setIsModalOpen] = useState(false);

// Derived
const canEditSchedule = currentUser?.role === "admin";
const shouldShowWarning = conflictCount &gt; 0;
const didFetchComplete = !isLoading &amp;&amp; data !== null;

// Props
&lt;ScheduleRow isEditable={true} hasOverlap={false} /&gt;
</code></pre>
<hr>
<h3>1.7 Event Handlers</h3>
<ul>
<li>Prefix all event handler functions with <code>handle</code>.</li>
<li>For prop callbacks passed down to children, prefix with <code>on</code>.</li>
</ul>
<pre><code class="language-jsx">// In the parent — defining handlers
function handleSubmit(e) {
  e.preventDefault();
  // submit logic
}

function handleCourseSelect(courseId) {
  setSelectedCourse(courseId);
}

function handleDeleteRoutine(routineId) {
  // delete logic
}

// Passing as props to children — use "on" prefix
&lt;RoutineForm
  onSubmit={handleSubmit}
  onCancel={handleCancel}
  onCourseSelect={handleCourseSelect}
/&gt;
</code></pre>
<hr>
<h3>1.8 Custom Hooks</h3>
<ul>
<li>Custom hooks <strong>must</strong> start with <code>use</code> — this is a React requirement, not just a convention.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
useSchedule.js
useFacultyList.js
useConflictDetector.js
useAuthStatus.js

// ❌ Wrong
scheduleHook.js
fetchFaculty.js
</code></pre>
<hr>
<h3>1.9 Context Names</h3>
<ul>
<li>Name Context files with a <code>Context</code> suffix.</li>
</ul>
<pre><code class="language-jsx">AuthContext.jsx
ScheduleContext.jsx
ThemeContext.jsx
</code></pre>
<hr>
<h2>2. File and Folder Structure</h2>
<hr>
<p>A clean and predictable folder structure is essential for a team project. Every team member must place files in the correct location.</p>
<pre><code>src/
├── components/               # Reusable UI components (used in multiple pages)
│   ├── ScheduleCard/
│   │   ├── ScheduleCard.jsx
│   │   ├── ScheduleCard.css
│   │   └── index.js          # re-export for cleaner imports
│   ├── Navbar/
│   │   ├── Navbar.jsx
│   │   └── Navbar.css
│   ├── ConflictAlert/
│   │   ├── ConflictAlert.jsx
│   │   └── ConflictAlert.css
│   └── RoutineTable/
│       ├── RoutineTable.jsx
│       └── RoutineTable.css
│
├── pages/                    # Route-level page components
│   ├── Home.jsx
│   ├── AdminDashboard.jsx
│   ├── FacultyView.jsx
│   ├── StudentView.jsx
│   └── RoutineManagement.jsx
│
├── hooks/                    # Custom React hooks
│   ├── useSchedule.js
│   ├── useFacultyList.js
│   └── useConflictDetector.js
│
├── context/                  # React Context providers
│   ├── AuthContext.jsx
│   └── ScheduleContext.jsx
│
├── services/                 # All API/network call functions
│   ├── scheduleService.js
│   ├── facultyService.js
│   └── courseService.js
│
├── utils/                    # Pure helper/utility functions
│   ├── formatTime.js
│   ├── detectConflict.js
│   └── generateRoutineMatrix.js
│
├── constants/                # App-wide constants
│   └── config.js
│
├── routes/                   # Route definitions
│   └── AppRoutes.jsx
│
└── assets/                   # Static files
    ├── images/
    ├── icons/
    └── fonts/
</code></pre>
<p><strong>Rules:</strong></p>
<ul>
<li>Each component lives in <strong>its own folder</strong> with its JSX, CSS, and an optional <code>index.js</code> for cleaner imports.</li>
<li>Never put API logic inside a component — always use <code>services/</code>.</li>
<li>Never put utility logic inside a component — always use <code>utils/</code>.</li>
<li>Business logic that uses React state goes in <code>hooks/</code>.</li>
</ul>
<hr>
<h2>3. Component Structure</h2>
<hr>
<p>Every component must follow this exact internal ordering. Consistency makes code reviews faster and teammates can find things immediately.</p>
<pre><code class="language-jsx">// ─── 1. Imports ──────────────────────────────────────────────
import React, { useState, useEffect, useCallback } from "react";
import PropTypes from "prop-types";
import { useNavigate } from "react-router-dom";
import ScheduleCard from "../ScheduleCard/ScheduleCard";
import { fetchScheduleById } from "../../services/scheduleService";
import { formatTime } from "../../utils/formatTime";
import "./FacultySchedulePanel.css";

// ─── 2. Component Definition ──────────────────────────────────
function FacultySchedulePanel({ facultyId, semesterId, isEditable }) {

  // ─── 3. Hooks (router, context) ────────────────────────────
  const navigate = useNavigate();

  // ─── 4. State ──────────────────────────────────────────────
  const [scheduleData, setScheduleData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [hasError, setHasError] = useState(false);
  const [errorMessage, setErrorMessage] = useState("");

  // ─── 5. Derived / computed values ──────────────────────────
  const totalCourses = scheduleData.length;
  const hasSchedule = totalCourses &gt; 0;

  // ─── 6. Effects ────────────────────────────────────────────
  useEffect(() =&gt; {
    async function loadSchedule() {
      setIsLoading(true);
      try {
        const data = await fetchScheduleById(facultyId, semesterId);
        setScheduleData(data);
      } catch (error) {
        setHasError(true);
        setErrorMessage(error.message);
      } finally {
        setIsLoading(false);
      }
    }

    loadSchedule();
  }, [facultyId, semesterId]);

  // ─── 7. Handler functions ───────────────────────────────────
  const handleCardClick = useCallback((courseId) =&gt; {
    navigate(`/course/${courseId}`);
  }, [navigate]);

  function handleEditToggle() {
    // toggle edit mode logic
  }

  // ─── 8. Early returns (loading / error states) ─────────────
  if (isLoading) return &lt;p className="loading-text"&gt;Loading schedule...&lt;/p&gt;;
  if (hasError) return &lt;p className="error-text"&gt;Error: {errorMessage}&lt;/p&gt;;
  if (!hasSchedule) return &lt;p className="empty-text"&gt;No courses assigned.&lt;/p&gt;;

  // ─── 9. Main JSX return ─────────────────────────────────────
  return (
    &lt;div className="faculty-schedule-panel"&gt;
      &lt;h2 className="panel-title"&gt;Schedule ({totalCourses} courses)&lt;/h2&gt;

      &lt;div className="card-grid"&gt;
        {scheduleData.map((course) =&gt; (
          &lt;ScheduleCard
            key={course.id}
            courseName={course.name}
            room={course.room}
            time={formatTime(course.startTime)}
            onClick={() =&gt; handleCardClick(course.id)}
          /&gt;
        ))}
      &lt;/div&gt;

      {isEditable &amp;&amp; (
        &lt;button className="edit-btn" onClick={handleEditToggle}&gt;
          Edit Schedule
        &lt;/button&gt;
      )}
    &lt;/div&gt;
  );
}

// ─── 10. PropTypes ──────────────────────────────────────────────
FacultySchedulePanel.propTypes = {
  facultyId: PropTypes.string.isRequired,
  semesterId: PropTypes.string.isRequired,
  isEditable: PropTypes.bool,
};

FacultySchedulePanel.defaultProps = {
  isEditable: false,
};

// ─── 11. Export ──────────────────────────────────────────────────
export default FacultySchedulePanel;
</code></pre>
<hr>
<h2>4. Code Layout and Formatting</h2>
<hr>
<h3>4.1 Indentation</h3>
<ul>
<li>Use <strong>2 spaces</strong> per indentation level. This is the standard for React/JSX projects.</li>
<li><strong>Never use tabs.</strong> Configure your editor (VS Code) to use spaces.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct — 2-space indent
function RoutineRow({ day, periods }) {
  return (
    &lt;tr className="routine-row"&gt;
      &lt;td&gt;{day}&lt;/td&gt;
      {periods.map((p) =&gt; (
        &lt;td key={p.id}&gt;{p.courseName}&lt;/td&gt;
      ))}
    &lt;/tr&gt;
  );
}
</code></pre>
<hr>
<h3>4.2 Line Length</h3>
<ul>
<li>Keep lines under <strong>100 characters</strong> wide.</li>
<li>Break long JSX props across multiple lines — one prop per line when there are 3 or more props.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct — multiple props on separate lines
&lt;ScheduleCard
  courseName="Digital Image Processing"
  facultyName="Dr. Hasan"
  roomNumber="Lab 3"
  timeSlot="08:30 AM – 09:30 AM"
  isEditable={true}
  onSelect={handleCourseSelect}
/&gt;

// ❌ Wrong — everything crammed on one line
&lt;ScheduleCard courseName="Digital Image Processing" facultyName="Dr. Hasan" roomNumber="Lab 3" timeSlot="08:30 AM" isEditable={true} /&gt;
</code></pre>
<hr>
<h3>4.3 Blank Lines and Spacing</h3>
<ul>
<li>Add <strong>one blank line</strong> between logical sections within a function.</li>
<li>Add <strong>two blank lines</strong> between top-level function/component definitions in the same file.</li>
<li>Do not add trailing blank lines at the end of a file.</li>
</ul>
<hr>
<h3>4.4 Semicolons</h3>
<ul>
<li>Always end statements with a <strong>semicolon</strong>.</li>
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
<li>Use <strong>single quotes</strong> <code>'</code> or <strong>template literals</strong> <code>`</code> for JavaScript strings.</li>
</ul>
<pre><code class="language-jsx">// ✅ Correct
&lt;button className="submit-btn"&gt;Submit&lt;/button&gt;
const label = 'Submit Schedule';
const message = `Hello, ${userName}`;

// ❌ Wrong
&lt;button className='submit-btn'&gt;Submit&lt;/button&gt;
const label = "Submit Schedule";
</code></pre>
<hr>
<h2>5. Props and PropTypes</h2>
<hr>
<ul>
<li>Always define <strong>PropTypes</strong> for every component. This acts as lightweight documentation and catches bugs early.</li>
<li>Define <strong>defaultProps</strong> for any optional prop.</li>
</ul>
<pre><code class="language-jsx">import PropTypes from "prop-types";

function CourseTag({ courseName, credits, isElective }) {
  return (
    &lt;span className={`course-tag ${isElective ? "elective" : "core"}`}&gt;
      {courseName} ({credits} cr)
    &lt;/span&gt;
  );
}

CourseTag.propTypes = {
  courseName: PropTypes.string.isRequired,
  credits: PropTypes.number.isRequired,
  isElective: PropTypes.bool,
};

CourseTag.defaultProps = {
  isElective: false,
};
</code></pre>
<p><strong>Common PropTypes:</strong></p>

Type | Example
-- | --
PropTypes.string | Course name, faculty name
PropTypes.number | Credits, room number
PropTypes.bool | isActive, hasConflict
PropTypes.func | onClick, onSubmit
PropTypes.array | scheduleList
PropTypes.object | courseData
PropTypes.arrayOf(PropTypes.shape({...})) | Array of course objects


<p><strong>Examples:</strong></p>
<pre><code>feat(schedule): add conflict detection for overlapping time slots
fix(navbar): fix active link highlight on route change
style(routine-table): adjust responsive grid breakpoints
refactor(useSchedule): extract fetch logic into custom hook
docs(wiki): add coding standard page
chore: update react-router-dom to v6.14
</code></pre>
<hr>
<h2>18. Do's and Don'ts Summary</h2>
<hr>
<h3>✅ Do's</h3>
<ul>
<li>Use PascalCase for components, camelCase for variables/functions</li>
<li>Define PropTypes for every component</li>
<li>Put API calls in <code>services/</code>, complex logic in <code>utils/</code>, reusable stateful logic in <code>hooks/</code></li>
<li>Handle loading, error, and empty states in every component that fetches data</li>
<li>Write JSDoc comments for exported functions and custom hooks</li>
<li>Use meaningful Git commit messages following the Conventional Commits format</li>
<li>Keep components small and focused — if a component does too many things, split it</li>
</ul>
<h3>❌ Don'ts</h3>
<ul>
<li>Don't write API calls inside components</li>
<li>Don't use array index as a <code>key</code> in dynamic lists</li>
<li>Don't store derived values in state</li>
<li>Don't prop drill more than 2 levels — use Context</li>
<li>Don't use hardcoded inline styles for static values</li>
<li>Don't commit code with <code>console.log</code> statements left in</li>
<li>Don't use nested ternaries in JSX</li>
<li>Don't put multiple components in the same file (except very small helper components)</li>
</ul>
<hr>
<h2>References</h2>
<ul>
<li><a href="https://react.dev/">React Official Documentation</a></li>
<li><a href="https://github.com/airbnb/javascript/tree/master/react">Airbnb React/JSX Style Guide</a></li>
<li><a href="https://www.conventionalcommits.org/">Conventional Commits Specification</a></li>
<li><a href="https://react.dev/reference/rules/rules-of-hooks">React Hooks Rules</a></li>
<li><a href="https://jsdoc.app/">JSDoc Reference</a></li>
<li><a href="https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf">SWE Wiki Coding Standard — JU CSE</a></li>
<li><a href="https://peps.python.org/pep-0008/">PEP 8 — General Coding Principles</a></li>
</ul></body></html># Coding Conventions and Guidelines

## Author:
*`Your Name (Initials)`*

> These coding standards apply to the **JUCSE Scheduling and Routine Management** project.
> All team members **must** follow these guidelines to ensure consistency, readability, scalability, and maintainability across the entire React codebase. Non-compliance will be flagged during code review.

---

## Table of Contents

1. [[Naming Conventions](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#1-naming-conventions)](#1-naming-conventions)
2. [[File and Folder Structure](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#2-file-and-folder-structure)](#2-file-and-folder-structure)
3. [[Component Structure](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#3-component-structure)](#3-component-structure)
4. [[Code Layout and Formatting](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#4-code-layout-and-formatting)](#4-code-layout-and-formatting)
5. [[Props and PropTypes](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#5-props-and-proptypes)](#5-props-and-proptypes)
6. [[State Management](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#6-state-management)](#6-state-management)
7. [[Hooks — Rules and Best Practices](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#7-hooks--rules-and-best-practices)](#7-hooks--rules-and-best-practices)
8. [[Custom Hooks](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#8-custom-hooks)](#8-custom-hooks)
9. [[API Calls and Async Handling](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#9-api-calls-and-async-handling)](#9-api-calls-and-async-handling)
10. [[Error Handling](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#10-error-handling)](#10-error-handling)
11. [[Comments and Documentation](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#11-comments-and-documentation)](#11-comments-and-documentation)
12. [[Imports Order](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#12-imports-order)](#12-imports-order)
13. [[CSS and Styling Conventions](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#13-css-and-styling-conventions)](#13-css-and-styling-conventions)
14. [[Conditional Rendering](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#14-conditional-rendering)](#14-conditional-rendering)
15. [[Lists and Keys](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#15-lists-and-keys)](#15-lists-and-keys)
16. [[Performance Best Practices](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#16-performance-best-practices)](#16-performance-best-practices)
17. [[Git Commit Message Convention](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#17-git-commit-message-convention)](#17-git-commit-message-convention)
18. [[Do's and Don'ts Summary](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#18-dos-and-donts-summary)](#18-dos-and-donts-summary)
19. [[References](https://claude.ai/chat/50897b80-1f15-4c0e-9301-c3432671903d#references)](#references)

---

## 1. Naming Conventions

---

### 1.1 General Rules

- Use **meaningful and descriptive** names. The name should clearly communicate what the variable, function, or component does.
  - ❌ Bad: `data`, `temp`, `myComp`, `x`, `thing`, `val`
  - ✅ Good: `scheduleList`, `facultyCard`, `routineTable`, `selectedCourseId`
- Avoid abbreviations unless they are universally understood (e.g., `id`, `url`, `btn`, `img`).
- Do not use single-letter variable names except for short loop counters (`i`, `j`, `k`).
- Names should be self-documenting — a reader should understand what it holds without needing a comment.

---

### 1.2 Components

- Use **PascalCase** for all React component names — both functional and class-based.

```jsx
// ✅ Correct
function ScheduleCard() { ... }
function FacultyDashboard() { ... }
function RoutineTable() { ... }
class ConflictChecker extends React.Component { ... }

// ❌ Wrong
function schedulecard() { ... }
function faculty_dashboard() { ... }
function routinetable() { ... }
```

- File names must **exactly match** the component name:
  - `ScheduleCard.jsx` → exports `ScheduleCard`
  - `FacultyDashboard.jsx` → exports `FacultyDashboard`
  - `RoutineTable.jsx` → exports `RoutineTable`

- Page-level components (route targets) go in `/pages/` and follow the same PascalCase rule:
  - `Home.jsx`, `AdminDashboard.jsx`, `RoutineView.jsx`

---

### 1.3 Variables and Functions

- Use **camelCase** for all variable and function names.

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

- Use **UPPER_SNAKE_CASE** for application-wide constants defined outside components.

```jsx
// constants/config.js
export const MAX_COURSES_PER_DAY = 5;
export const MAX_PERIODS_PER_WEEK = 18;
export const API_BASE_URL = "https://api.jucse-schedule.com/v1";
export const DEFAULT_SEMESTER = "Spring 2025";
export const DAYS_OF_WEEK = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday"];
```

---

### 1.5 Props

- Use **camelCase** for all prop names when passing them to components.
- Use **descriptive prop names** that clearly reflect the data being passed.

```jsx
// ✅ Correct
<ScheduleCard
  courseName="CSE-405"
  facultyName="Dr. Rahman"
  roomNumber="Lab 3"
  isActive={true}
  onSelect={handleCourseSelect}
/>

// ❌ Wrong
<ScheduleCard
  course_name="CSE-405"
  FacultyName="Dr. Rahman"
  room="Lab 3"
  active={true}
  select={handleCourseSelect}
/>
```

---

### 1.6 Boolean Variables

- Always prefix boolean variables/props with `is`, `has`, `can`, `should`, or `did`.

```jsx
// State
const [isLoading, setIsLoading] = useState(false);
const [hasConflict, setHasConflict] = useState(false);
const [isModalOpen, setIsModalOpen] = useState(false);

// Derived
const canEditSchedule = currentUser?.role === "admin";
const shouldShowWarning = conflictCount > 0;
const didFetchComplete = !isLoading && data !== null;

// Props
<ScheduleRow isEditable={true} hasOverlap={false} />
```

---

### 1.7 Event Handlers

- Prefix all event handler functions with `handle`.
- For prop callbacks passed down to children, prefix with `on`.

```jsx
// In the parent — defining handlers
function handleSubmit(e) {
  e.preventDefault();
  // submit logic
}

function handleCourseSelect(courseId) {
  setSelectedCourse(courseId);
}

function handleDeleteRoutine(routineId) {
  // delete logic
}

// Passing as props to children — use "on" prefix
<RoutineForm
  onSubmit={handleSubmit}
  onCancel={handleCancel}
  onCourseSelect={handleCourseSelect}
/>
```

---

### 1.8 Custom Hooks

- Custom hooks **must** start with `use` — this is a React requirement, not just a convention.

```jsx
// ✅ Correct
useSchedule.js
useFacultyList.js
useConflictDetector.js
useAuthStatus.js

// ❌ Wrong
scheduleHook.js
fetchFaculty.js
```

---

### 1.9 Context Names

- Name Context files with a `Context` suffix.

```jsx
AuthContext.jsx
ScheduleContext.jsx
ThemeContext.jsx
```

---

## 2. File and Folder Structure

---

A clean and predictable folder structure is essential for a team project. Every team member must place files in the correct location.

```
src/
├── components/               # Reusable UI components (used in multiple pages)
│   ├── ScheduleCard/
│   │   ├── ScheduleCard.jsx
│   │   ├── ScheduleCard.css
│   │   └── index.js          # re-export for cleaner imports
│   ├── Navbar/
│   │   ├── Navbar.jsx
│   │   └── Navbar.css
│   ├── ConflictAlert/
│   │   ├── ConflictAlert.jsx
│   │   └── ConflictAlert.css
│   └── RoutineTable/
│       ├── RoutineTable.jsx
│       └── RoutineTable.css
│
├── pages/                    # Route-level page components
│   ├── Home.jsx
│   ├── AdminDashboard.jsx
│   ├── FacultyView.jsx
│   ├── StudentView.jsx
│   └── RoutineManagement.jsx
│
├── hooks/                    # Custom React hooks
│   ├── useSchedule.js
│   ├── useFacultyList.js
│   └── useConflictDetector.js
│
├── context/                  # React Context providers
│   ├── AuthContext.jsx
│   └── ScheduleContext.jsx
│
├── services/                 # All API/network call functions
│   ├── scheduleService.js
│   ├── facultyService.js
│   └── courseService.js
│
├── utils/                    # Pure helper/utility functions
│   ├── formatTime.js
│   ├── detectConflict.js
│   └── generateRoutineMatrix.js
│
├── constants/                # App-wide constants
│   └── config.js
│
├── routes/                   # Route definitions
│   └── AppRoutes.jsx
│
└── assets/                   # Static files
    ├── images/
    ├── icons/
    └── fonts/
```

**Rules:**
- Each component lives in **its own folder** with its JSX, CSS, and an optional `index.js` for cleaner imports.
- Never put API logic inside a component — always use `services/`.
- Never put utility logic inside a component — always use `utils/`.
- Business logic that uses React state goes in `hooks/`.

---

## 3. Component Structure

---

Every component must follow this exact internal ordering. Consistency makes code reviews faster and teammates can find things immediately.

```jsx
// ─── 1. Imports ──────────────────────────────────────────────
import React, { useState, useEffect, useCallback } from "react";
import PropTypes from "prop-types";
import { useNavigate } from "react-router-dom";
import ScheduleCard from "../ScheduleCard/ScheduleCard";
import { fetchScheduleById } from "../../services/scheduleService";
import { formatTime } from "../../utils/formatTime";
import "./FacultySchedulePanel.css";

// ─── 2. Component Definition ──────────────────────────────────
function FacultySchedulePanel({ facultyId, semesterId, isEditable }) {

  // ─── 3. Hooks (router, context) ────────────────────────────
  const navigate = useNavigate();

  // ─── 4. State ──────────────────────────────────────────────
  const [scheduleData, setScheduleData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [hasError, setHasError] = useState(false);
  const [errorMessage, setErrorMessage] = useState("");

  // ─── 5. Derived / computed values ──────────────────────────
  const totalCourses = scheduleData.length;
  const hasSchedule = totalCourses > 0;

  // ─── 6. Effects ────────────────────────────────────────────
  useEffect(() => {
    async function loadSchedule() {
      setIsLoading(true);
      try {
        const data = await fetchScheduleById(facultyId, semesterId);
        setScheduleData(data);
      } catch (error) {
        setHasError(true);
        setErrorMessage(error.message);
      } finally {
        setIsLoading(false);
      }
    }

    loadSchedule();
  }, [facultyId, semesterId]);

  // ─── 7. Handler functions ───────────────────────────────────
  const handleCardClick = useCallback((courseId) => {
    navigate(`/course/${courseId}`);
  }, [navigate]);

  function handleEditToggle() {
    // toggle edit mode logic
  }

  // ─── 8. Early returns (loading / error states) ─────────────
  if (isLoading) return <p className="loading-text">Loading schedule...</p>;
  if (hasError) return <p className="error-text">Error: {errorMessage}</p>;
  if (!hasSchedule) return <p className="empty-text">No courses assigned.</p>;

  // ─── 9. Main JSX return ─────────────────────────────────────
  return (
    <div className="faculty-schedule-panel">
      <h2 className="panel-title">Schedule ({totalCourses} courses)</h2>

      <div className="card-grid">
        {scheduleData.map((course) => (
          <ScheduleCard
            key={course.id}
            courseName={course.name}
            room={course.room}
            time={formatTime(course.startTime)}
            onClick={() => handleCardClick(course.id)}
          />
        ))}
      </div>

      {isEditable && (
        <button className="edit-btn" onClick={handleEditToggle}>
          Edit Schedule
        </button>
      )}
    </div>
  );
}

// ─── 10. PropTypes ──────────────────────────────────────────────
FacultySchedulePanel.propTypes = {
  facultyId: PropTypes.string.isRequired,
  semesterId: PropTypes.string.isRequired,
  isEditable: PropTypes.bool,
};

FacultySchedulePanel.defaultProps = {
  isEditable: false,
};

// ─── 11. Export ──────────────────────────────────────────────────
export default FacultySchedulePanel;
```

---

## 4. Code Layout and Formatting

---

### 4.1 Indentation

- Use **2 spaces** per indentation level. This is the standard for React/JSX projects.
- **Never use tabs.** Configure your editor (VS Code) to use spaces.

```jsx
// ✅ Correct — 2-space indent
function RoutineRow({ day, periods }) {
  return (
    <tr className="routine-row">
      <td>{day}</td>
      {periods.map((p) => (
        <td key={p.id}>{p.courseName}</td>
      ))}
    </tr>
  );
}
```

---

### 4.2 Line Length

- Keep lines under **100 characters** wide.
- Break long JSX props across multiple lines — one prop per line when there are 3 or more props.

```jsx
// ✅ Correct — multiple props on separate lines
<ScheduleCard
  courseName="Digital Image Processing"
  facultyName="Dr. Hasan"
  roomNumber="Lab 3"
  timeSlot="08:30 AM – 09:30 AM"
  isEditable={true}
  onSelect={handleCourseSelect}
/>

// ❌ Wrong — everything crammed on one line
<ScheduleCard courseName="Digital Image Processing" facultyName="Dr. Hasan" roomNumber="Lab 3" timeSlot="08:30 AM" isEditable={true} />
```

---

### 4.3 Blank Lines and Spacing

- Add **one blank line** between logical sections within a function.
- Add **two blank lines** between top-level function/component definitions in the same file.
- Do not add trailing blank lines at the end of a file.

---

### 4.4 Semicolons

- Always end statements with a **semicolon**.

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
- Use **single quotes** `'` or **template literals** `` ` `` for JavaScript strings.

```jsx
// ✅ Correct
<button className="submit-btn">Submit</button>
const label = 'Submit Schedule';
const message = `Hello, ${userName}`;

// ❌ Wrong
<button className='submit-btn'>Submit</button>
const label = "Submit Schedule";
```

---

## 5. Props and PropTypes

---

- Always define **PropTypes** for every component. This acts as lightweight documentation and catches bugs early.
- Define **defaultProps** for any optional prop.

```jsx
import PropTypes from "prop-types";

function CourseTag({ courseName, credits, isElective }) {
  return (
    <span className={`course-tag ${isElective ? "elective" : "core"}`}>
      {courseName} ({credits} cr)
    </span>
  );
}

CourseTag.propTypes = {
  courseName: PropTypes.string.isRequired,
  credits: PropTypes.number.isRequired,
  isElective: PropTypes.bool,
};

CourseTag.defaultProps = {
  isElective: false,
};
```

**Common PropTypes:**

| Type | Example |
|------|---------|
| `PropTypes.string` | Course name, faculty name |
| `PropTypes.number` | Credits, room number |
| `PropTypes.bool` | isActive, hasConflict |
| `PropTypes.func` | onClick, onSubmit |
| `PropTypes.array` | scheduleList |
| `PropTypes.object` | courseData |
| `PropTypes.arrayOf(PropTypes.shape({...}))` | Array of course objects |

---

## 6. State Management

---

### 6.1 Local State with `useState`

- Use `useState` for UI state that belongs to a single component.
- Each `useState` call should manage **one logical piece of state**.

```jsx
// ✅ Correct — separate concerns
const [isLoading, setIsLoading] = useState(false);
const [errorMessage, setErrorMessage] = useState("");
const [scheduleList, setScheduleList] = useState([]);

// ❌ Avoid — lumping unrelated state together in one object
const [state, setState] = useState({
  isLoading: false,
  error: "",
  data: [],
});
```

---

### 6.2 Global State with Context

- Use **React Context** for state that is shared across many components: authenticated user, user role, theme, selected semester.
- Avoid passing props more than **2 levels deep** — use Context instead.

```jsx
// ✅ Good — reading from Context
const { currentUser, userRole } = useContext(AuthContext);

// ❌ Bad — prop drilling through 3+ components
<App user={user}>
  <Layout user={user}>
    <Sidebar user={user}>
      <ProfileBadge user={user} />
    </Sidebar>
  </Layout>
</App>
```

---

### 6.3 Derived State

- Do **not** store derived values in state. Compute them from existing state directly.

```jsx
// ✅ Correct — derive from state
const [scheduleList, setScheduleList] = useState([]);
const totalCourses = scheduleList.length;            // derived, not stored
const hasConflict = scheduleList.some(s => s.conflict); // derived

// ❌ Wrong — storing derived values in state
const [totalCourses, setTotalCourses] = useState(0); // redundant!
```

---

## 7. Hooks — Rules and Best Practices

---

React enforces these rules — violating them causes runtime errors.

### 7.1 Rules of Hooks

- Only call hooks **at the top level** of a component — never inside loops, conditions, or nested functions.
- Only call hooks from **React function components** or **custom hooks** — not regular JS functions.

```jsx
// ✅ Correct
function SchedulePage() {
  const [semester, setSemester] = useState("Spring");
  useEffect(() => { ... }, [semester]);
  ...
}

// ❌ Wrong — hook inside a condition
function SchedulePage({ isAdmin }) {
  if (isAdmin) {
    const [data, setData] = useState([]); // 🚫 illegal!
  }
}
```

---

### 7.2 `useEffect` Best Practices

- Always specify the **dependency array** — never omit it.
- Avoid side effects without cleanup when the component unmounts.

```jsx
useEffect(() => {
  let isMounted = true;

  async function loadData() {
    const result = await fetchRoutineData(semesterId);
    if (isMounted) setRoutineData(result);
  }

  loadData();

  // Cleanup to prevent state update on unmounted component
  return () => {
    isMounted = false;
  };
}, [semesterId]); // ← dependency array: re-runs only when semesterId changes
```

---

### 7.3 `useCallback` and `useMemo`

- Use `useCallback` to memoize functions passed as props to child components (prevents unnecessary re-renders).
- Use `useMemo` to memoize expensive computations.

```jsx
// useCallback — stable function reference for child props
const handleSelect = useCallback((courseId) => {
  setSelectedCourse(courseId);
}, []); // only created once

// useMemo — expensive computation cached until dependencies change
const conflictingSlots = useMemo(() => {
  return detectAllConflicts(scheduleMatrix);
}, [scheduleMatrix]);
```

---

## 8. Custom Hooks

---

Custom hooks let you extract and reuse stateful logic across components. Any logic involving `useState`, `useEffect`, or other hooks that you find yourself repeating should become a custom hook.

```jsx
// hooks/useSchedule.js

import { useState, useEffect } from "react";
import { fetchScheduleById } from "../services/scheduleService";

/**
 * Fetches and returns schedule data for a given faculty and semester.
 * @param {string} facultyId
 * @param {string} semesterId
 * @returns {{ data, isLoading, hasError, errorMessage }}
 */
function useSchedule(facultyId, semesterId) {
  const [data, setData] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [hasError, setHasError] = useState(false);
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    let isMounted = true;

    async function load() {
      setIsLoading(true);
      try {
        const result = await fetchScheduleById(facultyId, semesterId);
        if (isMounted) setData(result);
      } catch (err) {
        if (isMounted) {
          setHasError(true);
          setErrorMessage(err.message);
        }
      } finally {
        if (isMounted) setIsLoading(false);
      }
    }

    load();
    return () => { isMounted = false; };
  }, [facultyId, semesterId]);

  return { data, isLoading, hasError, errorMessage };
}

export default useSchedule;
```

**Usage in a component:**

```jsx
// FacultyView.jsx
import useSchedule from "../../hooks/useSchedule";

function FacultyView({ facultyId, semesterId }) {
  const { data, isLoading, hasError } = useSchedule(facultyId, semesterId);

  if (isLoading) return <p>Loading...</p>;
  if (hasError) return <p>Failed to load schedule.</p>;

  return <RoutineTable scheduleData={data} />;
}
```

---

## 9. API Calls and Async Handling

---

- **Never** write API calls directly inside components. Always use the `services/` layer.
- Use `async/await` — not raw `.then()/.catch()` chains.
- Always handle loading and error states.

```jsx
// services/scheduleService.js

const BASE_URL = "https://api.jucse-schedule.com/v1";

/**
 * Fetches the weekly routine for a given semester.
 * @param {string} semesterId
 * @returns {Promise<Array>}
 */
export async function fetchRoutineBySemester(semesterId) {
  const response = await fetch(`${BASE_URL}/routines/${semesterId}`);

  if (!response.ok) {
    throw new Error(`Failed to fetch routine: ${response.statusText}`);
  }

  return response.json();
}

/**
 * Creates a new course slot in the schedule.
 * @param {Object} slotData
 * @returns {Promise<Object>}
 */
export async function createScheduleSlot(slotData) {
  const response = await fetch(`${BASE_URL}/slots`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(slotData),
  });

  if (!response.ok) {
    throw new Error(`Failed to create slot: ${response.statusText}`);
  }

  return response.json();
}
```

---

## 10. Error Handling

---

- Every async operation must be wrapped in `try/catch`.
- Show a user-friendly error message — never show raw technical error strings to the end user.
- Log errors to the console during development.

```jsx
// ✅ Correct — proper error handling
async function handleSaveRoutine() {
  setIsLoading(true);
  try {
    await saveRoutine(routineData);
    setSuccessMessage("Routine saved successfully!");
  } catch (error) {
    console.error("Save routine error:", error);
    setErrorMessage("Something went wrong. Please try again.");
  } finally {
    setIsLoading(false);
  }
}

// ❌ Wrong — swallowing errors silently
async function handleSaveRoutine() {
  await saveRoutine(routineData); // crashes the app if this throws
}
```

---

## 11. Comments and Documentation

---

### 11.1 When to Comment

- Comment **why** something is done, not **what** is done — the code itself shows what.
- Write comments for complex algorithms, workarounds, or non-obvious business logic.

```jsx
// ✅ Useful — explains WHY
// Rooms 101–105 are reserved for labs and cannot be scheduled for theory classes.
const availableRooms = rooms.filter(r => r.number > 105 || r.type === "theory");

// ✅ Useful — explains non-obvious logic
// We detect conflicts before saving because the backend does not enforce
// time-slot uniqueness for rooms — only the frontend does.
if (detectConflict(newSlot, existingSlots)) {
  setConflictWarning(true);
  return;
}

// ❌ Unnecessary — the code is self-explanatory
// Set loading to true
setIsLoading(true);
```

---

### 11.2 JSDoc for Functions and Hooks

- Add a JSDoc block above every exported function, service, and custom hook.

```jsx
/**
 * Detects if two schedule slots conflict with each other.
 * Two slots conflict if they share the same room AND the same time slot.
 *
 * @param {Object} slotA - First schedule slot
 * @param {string} slotA.room - Room identifier
 * @param {string} slotA.timeSlot - Time slot string (e.g., "08:30-09:30")
 * @param {Object} slotB - Second schedule slot
 * @param {string} slotB.room - Room identifier
 * @param {string} slotB.timeSlot - Time slot string
 * @returns {boolean} True if the slots conflict
 */
export function detectConflict(slotA, slotB) {
  return slotA.room === slotB.room && slotA.timeSlot === slotB.timeSlot;
}
```

---

### 11.3 Comment Syntax

| Use case | Syntax |
|----------|--------|
| Single-line JS comment | `// comment` |
| Block JS comment | `/* comment */` |
| JSDoc block | `/** @param ... */` |
| JSX inline comment | `{/* comment */}` |

---

## 12. Imports Order

---

Always organize imports in this exact order, separated by blank lines:

```jsx
// ── 1. React core ───────────────────────────────
import React, { useState, useEffect, useCallback } from "react";

// ── 2. Third-party libraries ────────────────────
import axios from "axios";
import { useNavigate, useParams } from "react-router-dom";
import PropTypes from "prop-types";

// ── 3. Context ──────────────────────────────────
import { useContext } from "react";
import AuthContext from "../../context/AuthContext";

// ── 4. Internal components ──────────────────────
import ScheduleCard from "../ScheduleCard/ScheduleCard";
import ConflictAlert from "../ConflictAlert/ConflictAlert";

// ── 5. Hooks ────────────────────────────────────
import useSchedule from "../../hooks/useSchedule";

// ── 6. Services / Utils ─────────────────────────
import { fetchRoutineBySemester } from "../../services/scheduleService";
import { formatTime, detectConflict } from "../../utils";

// ── 7. Constants ────────────────────────────────
import { DAYS_OF_WEEK, MAX_COURSES_PER_DAY } from "../../constants/config";

// ── 8. Styles ───────────────────────────────────
import "./Dashboard.css";
```

---

## 13. CSS and Styling Conventions

---

### 13.1 Class Names

- Use **kebab-case** for all CSS class names.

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

---

### 13.2 File Scope

- Each component has its **own dedicated CSS file**.
- CSS class names should be prefixed with the component name to avoid conflicts.

```css
/* ScheduleCard.css */
.schedule-card { ... }
.schedule-card__title { ... }
.schedule-card__footer { ... }
.schedule-card--highlighted { ... }  /* modifier variant */
```

---

### 13.3 No Inline Styles

- **Avoid inline styles** unless the value is dynamically computed.

```jsx
// ✅ Acceptable — dynamic value
<div style={{ backgroundColor: course.color }}>...</div>

// ❌ Wrong — hardcoded inline style
<div style={{ padding: "16px", fontWeight: "bold" }}>...</div>
// Use a CSS class instead ↑
```

---

### 13.4 Responsive Design

- Use **relative units** (`rem`, `em`, `%`, `vw`, `vh`) over fixed pixel values.
- Always write **mobile-first** CSS.

```css
/* ✅ Mobile-first */
.routine-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .routine-grid {
    grid-template-columns: repeat(5, 1fr); /* 5-column grid for desktop */
  }
}
```

---

## 14. Conditional Rendering

---

- Use the **ternary operator** for simple if/else rendering.
- Use **short-circuit (`&&`)** for "render only if true" cases.
- Avoid nested ternaries — extract to a variable or helper instead.

```jsx
// ✅ Ternary — simple conditional
{isLoggedIn ? <Dashboard /> : <LoginPage />}

// ✅ Short-circuit — render only when condition is true
{hasConflict && <ConflictAlert message="Schedule conflict detected!" />}

// ❌ Avoid — nested ternary is hard to read
{isAdmin ? <AdminPanel /> : isFaculty ? <FacultyPanel /> : <StudentPanel />}

// ✅ Better — use a variable
let Panel = <StudentPanel />;
if (isAdmin) Panel = <AdminPanel />;
else if (isFaculty) Panel = <FacultyPanel />;

return <div>{Panel}</div>;
```

---

## 15. Lists and Keys

---

- Always provide a **stable, unique `key`** prop when rendering lists.
- Never use the array **index** as a key for dynamic lists (items that can be reordered or deleted).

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

## 16. Performance Best Practices

---

| Practice | When to Use |
|----------|------------|
| `React.memo` | Wrap child components that receive the same props frequently and re-render unnecessarily |
| `useCallback` | Stabilize function references passed as props to memoized children |
| `useMemo` | Cache expensive computations (e.g., conflict detection across entire schedule) |
| Lazy loading (`React.lazy`) | Load heavy page components only when the route is visited |
| Pagination or virtual lists | Render long lists (faculty lists, full routine tables) without performance degradation |

```jsx
// React.memo — skip re-render if props haven't changed
const ScheduleCard = React.memo(function ScheduleCard({ courseName, room }) {
  return (
    <div className="schedule-card">
      <p>{courseName}</p>
      <p>{room}</p>
    </div>
  );
});

// React.lazy — load AdminDashboard only when navigated to
const AdminDashboard = React.lazy(() => import("./pages/AdminDashboard"));
```

---

## 17. Git Commit Message Convention

---

Use the **Conventional Commits** format for all commit messages:

```
<type>(<scope>): <short description>
```

**Types:**

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `style` | Formatting/CSS changes, no logic change |
| `refactor` | Code restructuring without feature changes |
| `docs` | Documentation changes (wiki, README, comments) |
| `test` | Adding or fixing tests |
| `chore` | Build config, dependency updates |

**Examples:**

```
feat(schedule): add conflict detection for overlapping time slots
fix(navbar): fix active link highlight on route change
style(routine-table): adjust responsive grid breakpoints
refactor(useSchedule): extract fetch logic into custom hook
docs(wiki): add coding standard page
chore: update react-router-dom to v6.14
```

---

## 18. Do's and Don'ts Summary

---

### ✅ Do's

- Use PascalCase for components, camelCase for variables/functions
- Define PropTypes for every component
- Put API calls in `services/`, complex logic in `utils/`, reusable stateful logic in `hooks/`
- Handle loading, error, and empty states in every component that fetches data
- Write JSDoc comments for exported functions and custom hooks
- Use meaningful Git commit messages following the Conventional Commits format
- Keep components small and focused — if a component does too many things, split it

### ❌ Don'ts

- Don't write API calls inside components
- Don't use array index as a `key` in dynamic lists
- Don't store derived values in state
- Don't prop drill more than 2 levels — use Context
- Don't use hardcoded inline styles for static values
- Don't commit code with `console.log` statements left in
- Don't use nested ternaries in JSX
- Don't put multiple components in the same file (except very small helper components)

---

## References

- [[React Official Documentation](https://react.dev/)](https://react.dev/)
- [[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)](https://github.com/airbnb/javascript/tree/master/react)
- [[Conventional Commits Specification](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/)
- [[React Hooks Rules](https://react.dev/reference/rules/rules-of-hooks)](https://react.dev/reference/rules/rules-of-hooks)
- [[JSDoc Reference](https://jsdoc.app/)](https://jsdoc.app/)
- [[SWE Wiki Coding Standard — JU CSE](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/Updated_coding-standard.pdf)
- [[PEP 8 — General Coding Principles](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)