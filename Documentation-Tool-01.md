<html><head></head><body><h1>Documentation Tool: TypeScript (TSDoc)</h1>
<h2>Author</h2>
<p><code></code></p>
<hr>
<h2>Introduction</h2>
<blockquote>
<p><em>What is TSDoc?</em></p>
</blockquote>
<p>TSDoc is the official documentation standard for TypeScript code. It defines how to write structured comments in TypeScript so that tools, editors, and documentation generators can all understand them consistently.</p>
<p>TSDoc comments look similar to JSDoc but are specifically designed for TypeScript projects. They work seamlessly with TypeScript's type system, allowing you to document interfaces, types, functions, and classes — without needing to repeat type information that TypeScript already knows.</p>
<p>In the <strong>JUCSE Scheduling and Routine Management</strong> project, TSDoc is used to document all TypeScript files including service functions, utility helpers, type definitions, and API interfaces.</p>
<blockquote>
<p><em>Basic Syntax:</em></p>
</blockquote>
<p>A TSDoc comment always starts with <code>/**</code> and ends with <code>*/</code>.</p>
<pre><code class="language-ts">/**
 * Fetches the weekly routine for a given semester.
 *
 * @param semesterId - The unique ID of the semester
 * @returns A promise that resolves to an array of schedule slots
 */
async function fetchRoutine(semesterId: string): Promise&lt;ScheduleSlot[]&gt; {
  // implementation
}
</code></pre>
<blockquote>
<p><em>Common TSDoc Tags:</em></p>
</blockquote>

Tag | Purpose
-- | --
@param | Documents a function parameter
@returns | Documents the return value
@remarks | Adds extra notes or context
@example | Shows a usage example
@throws | Documents errors the function may throw
@deprecated | Marks something as no longer recommended
@see | Links to related documentation
@typeParam | Documents a generic type parameter


<hr>
<h2>Installation</h2>
<blockquote>
<p><em>How to set up TSDoc in your project?</em></p>
</blockquote>
<p><strong>Step 1 — Install TypeScript</strong> (if not already installed):</p>
<pre><code class="language-bash">npm install --save-dev typescript
</code></pre>
<p><strong>Step 2 — Install <code>typedoc</code></strong>, the most popular TSDoc-compatible documentation generator:</p>
<pre><code class="language-bash">npm install --save-dev typedoc
</code></pre>
<p><strong>Step 3 — Add a <code>tsconfig.json</code></strong> if you don't have one:</p>
<pre><code class="language-bash">npx tsc --init
</code></pre>
<p><strong>Step 4 — Add a TypeDoc script</strong> to your <code>package.json</code>:</p>
<pre><code class="language-json">{
  "scripts": {
    "docs": "typedoc --entryPointStrategy expand ./src"
  }
}
</code></pre>
<hr>
<h2>Usage</h2>
<blockquote>
<p><em>Documenting a function:</em></p>
</blockquote>
<pre><code class="language-ts">/**
 * Calculates the total number of teaching hours for a faculty member.
 *
 * @param courses - List of courses assigned to the faculty
 * @returns Total hours per week as a number
 *
 * @example
 * const total = calculateTeachingHours(facultyCourses);
 * console.log(total); // 12
 */
function calculateTeachingHours(courses: Course[]): number {
  return courses.reduce((sum, c) =&gt; sum + c.hoursPerWeek, 0);
}
</code></pre>
<blockquote>
<p><em>Documenting an Interface:</em></p>
</blockquote>
<pre><code class="language-ts">/**
 * Represents a single course slot in the weekly routine.
 */
interface ScheduleSlot {
  /** Unique identifier of the slot */
  id: string;

  /** Name of the course (e.g., "CSE-405") */
  courseName: string;

  /** Faculty member assigned to this slot */
  facultyName: string;

  /** Room or lab number (e.g., "Lab 3", "Room 201") */
  room: string;

  /** Time slot string in HH:MM format (e.g., "08:30") */
  startTime: string;

  /** Day of the week (e.g., "Sunday", "Monday") */
  day: string;
}
</code></pre>
<blockquote>
<p><em>Documenting a Class:</em></p>
</blockquote>
<pre><code class="language-ts">/**
 * Manages all scheduling operations for a given semester.
 *
 * @remarks
 * This class is the central service used by the Admin Dashboard
 * to create, update, and validate the course routine.
 */
class ScheduleManager {
  private semesterId: string;

  /**
   * Creates a new ScheduleManager instance.
   * @param semesterId - The semester to manage
   */
  constructor(semesterId: string) {
    this.semesterId = semesterId;
  }

  /**
   * Checks whether two schedule slots have a room conflict.
   *
   * @param slotA - First slot to compare
   * @param slotB - Second slot to compare
   * @returns `true` if both slots share the same room and time
   *
   * @example
   * const conflict = manager.hasConflict(slot1, slot2);
   * if (conflict) alert("Room conflict detected!");
   */
  hasConflict(slotA: ScheduleSlot, slotB: ScheduleSlot): boolean {
    return slotA.room === slotB.room &amp;&amp; slotA.startTime === slotB.startTime;
  }
}
</code></pre>
<blockquote>
<p><em>Generating the documentation:</em></p>
</blockquote>
<p>After adding TSDoc comments, run:</p>
<pre><code class="language-bash">npm run docs
</code></pre>
<p>This generates a <code>docs/</code> folder with a full HTML documentation website. Open <code>docs/index.html</code> in your browser to view it.</p>
<p>One of the biggest benefits of TSDoc is that VS Code shows comments automatically as <strong>hover tooltips</strong> while writing code — without generating any HTML. Simply hover over any function you have documented and the description and parameter info will appear inline.</p>
<hr>
<h2>Advantages and Disadvantages</h2>
<blockquote>
<p><em>Advantages:</em></p>
</blockquote>
<p><strong>Type-Aware Documentation:</strong></p>
<ul>
<li>Advantage: TSDoc works hand-in-hand with TypeScript's type system. You never need to repeat <code>@type</code> tags because TypeScript already knows the types — TSDoc focuses only on meaning and intent.</li>
<li>Why it matters: This keeps your comments lean and focused on what the function <em>does</em>, not what types it already declares.</li>
</ul>
<p><strong>IntelliSense in VS Code:</strong></p>
<ul>
<li>Advantage: All TSDoc comments appear instantly as hover tooltips in VS Code. Your teammates see documentation without ever opening a browser.</li>
<li>Why it matters: This speeds up development — no need to look up a separate docs site for every function.</li>
</ul>
<p><strong>Automatic HTML Documentation:</strong></p>
<ul>
<li>Advantage: TypeDoc generates a full, browsable documentation website from your TSDoc comments with a single command.</li>
<li>Why it matters: The project always has an up-to-date reference site that can also be shared with non-technical stakeholders.</li>
</ul>
<p><strong>Standardized Across the Ecosystem:</strong></p>
<ul>
<li>Advantage: TSDoc is supported by TypeScript itself, VS Code, TypeDoc, and other major tools. The same comments power multiple workflows.</li>
<li>Why it matters: You are not locked into one tool.</li>
</ul>
<blockquote>
<p><em>Disadvantages:</em></p>
</blockquote>
<p><strong>Extra Effort to Maintain:</strong></p>
<ul>
<li>Disadvantage: Comments must be updated whenever the code changes. An outdated comment is worse than no comment.</li>
<li>Consideration: Make updating TSDoc comments part of the code review checklist.</li>
</ul>
<p><strong>Learning Curve:</strong></p>
<ul>
<li>Disadvantage: New team members unfamiliar with TSDoc syntax may find the tag system confusing at first.</li>
<li>Consideration: Share this wiki page and the official TSDoc reference with all new contributors.</li>
</ul>
<p><strong>Redundancy with TypeScript Types:</strong></p>
<ul>
<li>Disadvantage: Some information (like parameter types) is already visible from the TypeScript type signature, so comments can feel redundant.</li>
<li>Consideration: Focus TSDoc on <em>why</em> and <em>what</em> rather than <em>what type</em> — TypeScript handles types, TSDoc handles meaning.</li>
</ul>
<p><strong>Generated Output Needs Hosting:</strong></p>
<ul>
<li>Disadvantage: The HTML output from TypeDoc needs to be hosted somewhere to be shared with the team.</li>
<li>Consideration: Configure GitHub Actions to auto-publish the <code>docs/</code> folder to GitHub Pages on every push to main.</li>
</ul>
<hr>
<h2>References</h2>
<ul>
<li><a href="https://tsdoc.org/">TSDoc Official Website</a></li>
<li><a href="https://typedoc.org/">TypeDoc Documentation Generator</a></li>
<li><a href="https://www.typescriptlang.org/docs/">TypeScript Official Docs</a></li>
<li><a href="https://code.visualstudio.com/docs/languages/typescript">VS Code TSDoc Support</a></li>
</ul></body></html># Documentation Tool: TypeScript (TSDoc)

## Author

`Your Name (Initials)`

---

## Introduction

> *What is TSDoc?*

TSDoc is the official documentation standard for TypeScript code. It defines how to write structured comments in TypeScript so that tools, editors, and documentation generators can all understand them consistently.

TSDoc comments look similar to JSDoc but are specifically designed for TypeScript projects. They work seamlessly with TypeScript's type system, allowing you to document interfaces, types, functions, and classes — without needing to repeat type information that TypeScript already knows.

In the **JUCSE Scheduling and Routine Management** project, TSDoc is used to document all TypeScript files including service functions, utility helpers, type definitions, and API interfaces.

> *Basic Syntax:*

A TSDoc comment always starts with `/**` and ends with `*/`.

```ts
/**
 * Fetches the weekly routine for a given semester.
 *
 * @param semesterId - The unique ID of the semester
 * @returns A promise that resolves to an array of schedule slots
 */
async function fetchRoutine(semesterId: string): Promise<ScheduleSlot[]> {
  // implementation
}
```

> *Common TSDoc Tags:*

| Tag | Purpose |
|-----|---------|
| `@param` | Documents a function parameter |
| `@returns` | Documents the return value |
| `@remarks` | Adds extra notes or context |
| `@example` | Shows a usage example |
| `@throws` | Documents errors the function may throw |
| `@deprecated` | Marks something as no longer recommended |
| `@see` | Links to related documentation |
| `@typeParam` | Documents a generic type parameter |

---

## Installation

> *How to set up TSDoc in your project?*

**Step 1 — Install TypeScript** (if not already installed):

```bash
npm install --save-dev typescript
```

**Step 2 — Install `typedoc`**, the most popular TSDoc-compatible documentation generator:

```bash
npm install --save-dev typedoc
```

**Step 3 — Add a `tsconfig.json`** if you don't have one:

```bash
npx tsc --init
```

**Step 4 — Add a TypeDoc script** to your `package.json`:

```json
{
  "scripts": {
    "docs": "typedoc --entryPointStrategy expand ./src"
  }
}
```

---

## Usage

> *Documenting a function:*

```ts
/**
 * Calculates the total number of teaching hours for a faculty member.
 *
 * @param courses - List of courses assigned to the faculty
 * @returns Total hours per week as a number
 *
 * @example
 * const total = calculateTeachingHours(facultyCourses);
 * console.log(total); // 12
 */
function calculateTeachingHours(courses: Course[]): number {
  return courses.reduce((sum, c) => sum + c.hoursPerWeek, 0);
}
```

> *Documenting an Interface:*

```ts
/**
 * Represents a single course slot in the weekly routine.
 */
interface ScheduleSlot {
  /** Unique identifier of the slot */
  id: string;

  /** Name of the course (e.g., "CSE-405") */
  courseName: string;

  /** Faculty member assigned to this slot */
  facultyName: string;

  /** Room or lab number (e.g., "Lab 3", "Room 201") */
  room: string;

  /** Time slot string in HH:MM format (e.g., "08:30") */
  startTime: string;

  /** Day of the week (e.g., "Sunday", "Monday") */
  day: string;
}
```

> *Documenting a Class:*

```ts
/**
 * Manages all scheduling operations for a given semester.
 *
 * @remarks
 * This class is the central service used by the Admin Dashboard
 * to create, update, and validate the course routine.
 */
class ScheduleManager {
  private semesterId: string;

  /**
   * Creates a new ScheduleManager instance.
   * @param semesterId - The semester to manage
   */
  constructor(semesterId: string) {
    this.semesterId = semesterId;
  }

  /**
   * Checks whether two schedule slots have a room conflict.
   *
   * @param slotA - First slot to compare
   * @param slotB - Second slot to compare
   * @returns `true` if both slots share the same room and time
   *
   * @example
   * const conflict = manager.hasConflict(slot1, slot2);
   * if (conflict) alert("Room conflict detected!");
   */
  hasConflict(slotA: ScheduleSlot, slotB: ScheduleSlot): boolean {
    return slotA.room === slotB.room && slotA.startTime === slotB.startTime;
  }
}
```

> *Generating the documentation:*

After adding TSDoc comments, run:

```bash
npm run docs
```

This generates a `docs/` folder with a full HTML documentation website. Open `docs/index.html` in your browser to view it.

One of the biggest benefits of TSDoc is that VS Code shows comments automatically as **hover tooltips** while writing code — without generating any HTML. Simply hover over any function you have documented and the description and parameter info will appear inline.

---

## Advantages and Disadvantages

> *Advantages:*

**Type-Aware Documentation:**
- Advantage: TSDoc works hand-in-hand with TypeScript's type system. You never need to repeat `@type` tags because TypeScript already knows the types — TSDoc focuses only on meaning and intent.
- Why it matters: This keeps your comments lean and focused on what the function *does*, not what types it already declares.

**IntelliSense in VS Code:**
- Advantage: All TSDoc comments appear instantly as hover tooltips in VS Code. Your teammates see documentation without ever opening a browser.
- Why it matters: This speeds up development — no need to look up a separate docs site for every function.

**Automatic HTML Documentation:**
- Advantage: TypeDoc generates a full, browsable documentation website from your TSDoc comments with a single command.
- Why it matters: The project always has an up-to-date reference site that can also be shared with non-technical stakeholders.

**Standardized Across the Ecosystem:**
- Advantage: TSDoc is supported by TypeScript itself, VS Code, TypeDoc, and other major tools. The same comments power multiple workflows.
- Why it matters: You are not locked into one tool.

> *Disadvantages:*

**Extra Effort to Maintain:**
- Disadvantage: Comments must be updated whenever the code changes. An outdated comment is worse than no comment.
- Consideration: Make updating TSDoc comments part of the code review checklist.

**Learning Curve:**
- Disadvantage: New team members unfamiliar with TSDoc syntax may find the tag system confusing at first.
- Consideration: Share this wiki page and the official TSDoc reference with all new contributors.

**Redundancy with TypeScript Types:**
- Disadvantage: Some information (like parameter types) is already visible from the TypeScript type signature, so comments can feel redundant.
- Consideration: Focus TSDoc on *why* and *what* rather than *what type* — TypeScript handles types, TSDoc handles meaning.

**Generated Output Needs Hosting:**
- Disadvantage: The HTML output from TypeDoc needs to be hosted somewhere to be shared with the team.
- Consideration: Configure GitHub Actions to auto-publish the `docs/` folder to GitHub Pages on every push to main.

---

## References

- [[TSDoc Official Website](https://tsdoc.org/)](https://tsdoc.org/)
- [[TypeDoc Documentation Generator](https://typedoc.org/)](https://typedoc.org/)
- [[TypeScript Official Docs](https://www.typescriptlang.org/docs/)](https://www.typescriptlang.org/docs/)
- [[VS Code TSDoc Support](https://code.visualstudio.com/docs/languages/typescript)](https://code.visualstudio.com/docs/languages/typescript)