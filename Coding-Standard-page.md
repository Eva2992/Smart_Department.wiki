# 💙 TypeScript Coding Standards

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![Style Guide](https://img.shields.io/badge/Inspired_by-Google_TS_Style_Guide-blue?style=for-the-badge)

> A concise coding standard inspired by the Google TypeScript Style Guide.

---

## 📑 Quick Navigation

- 🎯 Principles
- 📦 Imports & Exports
- 🔤 Variables
- ⚙️ Functions
- 🏛️ Classes & Types
- 📝 Naming
- 💬 Comments
- 🚫 Avoid
- ✅ Checklist

```mermaid
flowchart LR
Readable --> Consistent --> Maintainable --> Reliable
```

---

# 🎯 Core Principles

- ✅ Prefer readability over cleverness.
- ✅ Write small, focused modules.
- ✅ Keep APIs strongly typed.
- ✅ Be consistent across the project.

---

# 📦 Imports & Exports

| ✅ Good | ❌ Avoid |
|---------|---------|
| Named imports | `require()` |
| `import type` for types | `namespace` |
| Named exports | Default exports everywhere |

```ts
// ✅ Good
import type { User } from "./types";
import { UserService } from "./service";

// ❌ Bad
const svc = require("./service");
```

---

# 🔤 Variables

> **Rule:** Prefer `const`. Use `let` only when reassignment is needed.

```ts
// ✅ Good
const apiUrl = "...";
let retries = 0;

// ❌ Bad
var count = 0;
let a = 1, b = 2;
```

---

# ⚙️ Functions

- Keep functions short.
- One responsibility.
- Use explicit return types for public APIs.

```ts
// ✅ Good
function sum(a:number,b:number):number{
  return a+b;
}

// ❌ Bad
const sum = function(a:any,b:any){ return a+b; };
```

---

# 🏛️ Classes & Types

| ✅ Prefer | ❌ Avoid |
|-----------|----------|
| `interface` for contracts | Overusing `any` |
| `readonly` fields | Mutable public state |
| `private` keyword | `#private` |

```ts
interface User{
  id:number;
  name:string;
}

class UserService{
  private readonly cache = new Map();
}
```

---

# 📝 Naming

| Element | Style |
|---------|-------|
| Classes | PascalCase |
| Interfaces | PascalCase |
| Functions | camelCase |
| Variables | camelCase |
| Constants | UPPER_CASE (shared constants) |

```ts
// ✅ Good
class UserService {}
const userName = "Eva";

// ❌ Bad
class user_service {}
const USERname = "";
```

---

# 💬 Comments & JSDoc

Use comments to explain **why**, not **what**.

```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 */
export function getUser(id:number){}
```

---

# 🚫 Avoid

- ❌ `var`
- ❌ `any` when a better type exists
- ❌ `==` / `!=`
- ❌ `require()`
- ❌ `namespace`
- ❌ Default exports by default
- ❌ Throwing strings (`throw "error"`)

---

# 📊 Good vs Bad

| ✅ Good Practice | ❌ Bad Practice |
|-----------------|----------------|
| `const` | `var` |
| `===` | `==` |
| `interface` | `any` |
| Small functions | Large functions |
| Named imports | `require()` |

```mermaid
flowchart TD
Write --> TypeCheck --> Lint --> Review --> Merge
```

---

# ✅ Quick Checklist

- [x] Prefer `const`
- [x] Use meaningful names
- [x] Keep functions focused
- [x] Prefer interfaces
- [x] Avoid `any`
- [x] Write JSDoc for exported APIs
- [x] Use named imports/exports
- [x] Run formatter and linter

---

> 📚 **Reference:** https://google.github.io/styleguide/tsguide.html