# Documentation Tool: React (Storybook)

## Author

`Your Name (Initials)`

---

## Introduction

> *What is Storybook?*

Storybook is the most widely used documentation and development tool for React components. It lets you build, display, and document each UI component in isolation — completely separate from the main application. Each component and its different visual states are documented as **"stories"**.

In the **JUCSE Scheduling and Routine Management** project, Storybook is used to document all reusable React components such as `ScheduleCard`, `RoutineTable`, `Navbar`, and `ConflictAlert`. Any team member can open Storybook and instantly see every component, its props, and all its visual states without running the full application.

Storybook also acts as a **living style guide** — it always reflects the real current state of the component code.

> *Basic Concept — Stories:*

A **story** is a single documented state of a component. For example, the `ScheduleCard` component might have three stories:
- `Default` — a normal card with course info
- `WithConflict` — a card showing a red conflict badge
- `Inactive` — a card for an unassigned slot

Each story is a named export in a `.stories.jsx` file placed next to the component.

```jsx
export default {
  title: "Components/ScheduleCard",
  component: ScheduleCard,
};

export const Default = {
  args: {
    courseName: "Digital Image Processing",
    facultyName: "Dr. Hasan",
    room: "Lab 3",
    time: "08:30 AM",
    isActive: true,
  },
};

export const WithConflict = {
  args: {
    courseName: "Data Structures",
    facultyName: "Dr. Rahman",
    room: "Lab 3",
    time: "08:30 AM",
    hasConflict: true,
  },
};
```

---

## Installation

> *How to install Storybook in your React project?*

**Step 1 — Make sure you already have a React project.** If not, create one first:

```bash
npx create-react-app jucse-scheduling
cd jucse-scheduling
```

**Step 2 — Run the Storybook initializer** inside your project folder:

```bash
npx storybook@latest init
```

This command automatically:
- Detects that you are using React
- Installs all required Storybook packages
- Creates a `.storybook/` configuration folder
- Adds example story files inside `src/stories/`
- Adds `storybook` and `build-storybook` scripts to your `package.json`

**Step 3 — Start Storybook:**

```bash
npm run storybook
```

Storybook opens automatically in your browser at `http://localhost:6006`.

---

## Usage

> *How to write stories for your components:*

**Step 1 — Create a story file** next to your component:

```
components/
└── ScheduleCard/
    ├── ScheduleCard.jsx
    ├── ScheduleCard.css
    └── ScheduleCard.stories.jsx   ← story file
```

**Step 2 — Write the default export** (metadata about the component):

```jsx
import ScheduleCard from "./ScheduleCard";

export default {
  title: "Components/ScheduleCard",
  component: ScheduleCard,
  tags: ["autodocs"],
  argTypes: {
    isActive: { control: "boolean" },
    hasConflict: { control: "boolean" },
    time: { control: "text" },
  },
};
```

**Step 3 — Write named exports** for each visual state:

```jsx
export const Default = {
  args: {
    courseName: "Digital Image Processing",
    facultyName: "Dr. Hasan",
    room: "Lab 3",
    time: "08:30 AM",
    isActive: true,
    hasConflict: false,
  },
};

export const WithConflict = {
  args: {
    courseName: "Data Structures",
    facultyName: "Dr. Rahman",
    room: "Lab 3",
    time: "08:30 AM",
    isActive: true,
    hasConflict: true,
  },
};

export const Inactive = {
  args: {
    courseName: "Algorithm Design",
    facultyName: "Dr. Karim",
    room: "Room 201",
    time: "10:30 AM",
    isActive: false,
    hasConflict: false,
  },
};
```

> *The Controls Panel:*

When you add `argTypes` to your default export, Storybook generates an interactive **Controls** panel below the component. Team members can change prop values in real time directly from the browser without touching any code.

> *The Autodocs Page:*

Adding `tags: ["autodocs"]` automatically generates a full documentation page for the component, including a props table with types, descriptions, and default values pulled directly from your PropTypes definitions.

> *Building a static documentation site:*

To generate a static, shareable HTML version of Storybook (for hosting on GitHub Pages):

```bash
npm run build-storybook
```

This creates a `storybook-static/` folder. You can host this folder on GitHub Pages so the whole team can access the documentation from a URL without running anything locally.

---

## Advantages and Disadvantages

> *Advantages:*

**Isolated Component Development:**
- Advantage: Storybook lets you build and test each component completely in isolation, without needing to set up routes, authentication, or database connections.
- Why it matters: Developers can work on the `RoutineTable` or `ScheduleCard` independently without touching the rest of the application. This speeds up development significantly.

**Living Documentation:**
- Advantage: Stories are written in code alongside the component itself. When the component changes, the story updates too — the documentation is always in sync with the actual code.
- Why it matters: Unlike a Word document or a separate wiki page, Storybook documentation cannot become outdated because it is the component itself.

**Interactive Controls:**
- Advantage: The Controls panel lets anyone on the team change prop values and see the result instantly in the browser — no coding required.
- Why it matters: Designers and non-developers can explore component behavior and test edge cases without writing a single line of code.

**Automatic Props Table:**
- Advantage: With `autodocs` enabled, Storybook generates a complete props table including types, default values, and descriptions.
- Why it matters: New team members can instantly understand what a component accepts without reading the source code.

**Easy Sharing:**
- Advantage: A built static Storybook site can be hosted on GitHub Pages and shared with anyone via a URL.
- Why it matters: Clients, instructors, or reviewers can see the full component library in a browser without setting up the development environment.

> *Disadvantages:*

**Initial Setup Time:**
- Disadvantage: Running `storybook init` usually works smoothly, but configuring advanced features like custom themes or addons takes additional time.
- Consideration: For this project, the default setup is enough. Avoid over-configuring Storybook until the basic story writing is complete.

**Maintaining Stories Alongside Components:**
- Disadvantage: Every time a component's props change, the corresponding story must also be updated. If forgotten, stories can show outdated prop usage.
- Consideration: During code review, always check that story files are updated alongside their component files.

**Not Suitable for Page-Level Documentation:**
- Disadvantage: Storybook is designed for individual components — not for documenting full pages, API endpoints, or backend logic.
- Consideration: Use Storybook for component documentation and the GitHub Wiki for project-level and architecture documentation.

**Bundle Size:**
- Disadvantage: Storybook is a development-only tool that adds a large number of `devDependencies` to the project.
- Consideration: These packages only affect development — they are never included in the production build of the application.

---

## References

- [[Storybook Official Documentation](https://storybook.js.org/docs)](https://storybook.js.org/docs)
- [[Storybook for React Tutorial](https://storybook.js.org/tutorials/intro-to-storybook/react/en/get-started/)](https://storybook.js.org/tutorials/intro-to-storybook/react/en/get-started/)
- [[React PropTypes Documentation](https://react.dev/reference/react/Component#static-proptypes)](https://react.dev/reference/react/Component#static-proptypes)
- [[Hosting Storybook on GitHub Pages](https://storybook.js.org/docs/sharing/publish-storybook)](https://storybook.js.org/docs/sharing/publish-storybook)