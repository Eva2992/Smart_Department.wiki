# 💙 TypeScript Coding Standards

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![Style Guide](https://img.shields.io/badge/Coding-Standards-success?style=for-the-badge)
![Reference](https://img.shields.io/badge/Based_on-Google_TS_Style_Guide-blue?style=for-the-badge)

> **Purpose:** An original, concise coding standard inspired by the Google TypeScript Style Guide. It summarizes key recommendations in practical language with examples.

---

# 📑 Table of Contents

- 🎯 Philosophy
- 📁 Project Organization
- 🏷 Naming Conventions
- 📦 Imports & Exports
- 🔤 Variables
- ⚙️ Functions
- 🏛 Classes & Interfaces
- 🧩 Types
- 💬 Comments & JSDoc
- 🎨 Formatting
- 🚫 Do & Don't
- ✅ Checklist

---

# 🎯 Philosophy

```mermaid
flowchart LR
A[Readable] --> B[Maintainable]
B --> C[Consistent]
C --> D[Reliable]
```

Good TypeScript prioritizes:

- ✅ Readability
- ✅ Simplicity
- ✅ Strong typing
- ✅ Consistency
- ✅ Small reusable modules

---

# 📁 Project Organization

```text
src/
├── components/
├── services/
├── models/
├── utils/
├── types/
└── index.ts
```

| Rule | Recommendation |
|------|----------------|
| Files | One primary responsibility |
| Modules | Keep focused |
| Exports | Export only public APIs |

---

# 🏷 Naming Conventions

| Item | Style | Example |
|------|-------|---------|
| Class | PascalCase | `UserService` |
| Interface | PascalCase | `UserProfile` |
| Function | camelCase | `getUser()` |
| Variable | camelCase | `userName` |
| Constant | camelCase or UPPER_CASE (shared constants) | `maxRetries` |

✅ Prefer meaningful names.

❌ `a`, `tmp`, `data1`

---

# 📦 Imports & Exports

```ts
import { UserService } from "./services/user-service";

export class UserController {}
```

✔ Group imports.
✔ Remove unused imports.
✔ Prefer named exports.

---

# 🔤 Variables

```ts
const apiUrl = "...";
let counter = 0;
```

✅ Prefer `const`.

Use `let` only when reassignment is required.

Avoid `var`.

---

# ⚙️ Functions

```ts
function calculateTotal(price:number,tax:number):number{
  return price+tax;
}
```

Guidelines:

- Keep functions small.
- One responsibility.
- Explicit return types for public APIs.
- Avoid deeply nested logic.

---

# 🏛 Classes & Interfaces

```ts
interface User{
  id:number;
  name:string;
}

class UserService{
  getUser():User{
    return {id:1,name:"Eva"};
  }
}
```

Prefer interfaces for contracts.

Keep classes cohesive.

---

# 🧩 Type System

```ts
type Status="active"|"inactive";
```

✅ Prefer precise types.

❌ Avoid `any` unless unavoidable.

Use:

- union types
- literal types
- generics
- readonly where appropriate

---

# 💬 Comments & JSDoc

```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 * @returns User object.
 */
```

Document exported APIs.

Comments should explain **why**, not obvious code.

---

# 🎨 Formatting

| Rule | Recommendation |
|------|----------------|
| Indentation | 2 spaces |
| Line Length | Keep readable |
| Quotes | Be consistent |
| Semicolons | Follow project config |
| Trailing commas | Prefer when supported |

---

# 🚫 Do & Don't

| ✅ Do | ❌ Don't |
|-------|---------|
| Use const | Use var |
| Prefer interfaces | Overuse any |
| Small functions | Giant functions |
| Meaningful names | Single-letter names |
| Strong typing | Ignore compiler warnings |

---

# 📊 Workflow

```mermaid
flowchart TD
Write --> TypeCheck
TypeCheck --> Lint
Lint --> Review
Review --> Merge
```

---

# ✅ Quick Checklist

- [x] Use `const` by default
- [x] Prefer explicit types for public APIs
- [x] Avoid `any`
- [x] Write JSDoc for exported members
- [x] Keep modules focused
- [x] Use meaningful names
- [x] Remove dead code
- [x] Run formatter and linter

---

# 📚 Reference

This guide is an original summary inspired by the Google TypeScript Style Guide and is intended as a practical quick-reference rather than a reproduction of the original document.