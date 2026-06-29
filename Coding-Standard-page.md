# 💙 TypeScript Coding Standards

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![Google Style](https://img.shields.io/badge/Inspired%20by-Google%20TS%20Style%20Guide-blue?style=for-the-badge)

> **Concise coding standards** inspired by the Google TypeScript Style Guide.

---

## 📑 Contents
- 🎯 Principles
- 📦 Imports & Exports
- 🔤 Variables
- ⚙️ Functions
- 🏛 Classes & Types
- 📝 Naming
- 💬 Comments
- 🚫 Disallowed
- ✅ Cheat Sheet

```mermaid
flowchart LR
Readability-->Consistency-->Maintainability-->Quality
```

# 🎯 Principles
- **Must** write readable code.
- **Prefer** explicit, strong typing.
- **Avoid** clever or overly complex code.

---

# 📦 Imports & Exports

| ✅ Good | ❌ Bad |
|---|---|
| Named imports | `require()` |
| `import type` | `namespace` |
| Named exports | Default exports everywhere |

```ts
// ✅
import type { User } from "./types";
import { Service } from "./service";
export class UserService {}

// ❌
const svc = require("./service");
export default class Service {}
```

---

# 🔤 Variables

> Prefer `const`; use `let` only when reassignment is required.

```ts
// ✅
const url = "...";
let retries = 0;

// ❌
var count = 0;
let a = 1, b = 2;
```

---

# ⚙️ Functions

```ts
// ✅
function add(a:number,b:number):number{
  return a+b;
}

// ❌
const add=function(a:any,b:any){return a+b;}
```

- Keep functions small.
- Prefer declarations over function expressions.
- Public APIs should have explicit return types.

---

# 🏛 Classes & Types

| ✅ Prefer | ❌ Avoid |
|---|---|
| `interface` | `any` |
| `private` | `#private` |
| `readonly` | Mutable public fields |

```ts
interface User { id:number; name:string; }

class UserService{
  private readonly cache=new Map();
}
```

---

# 📝 Naming

| Item | Style |
|---|---|
| Classes | PascalCase |
| Interfaces | PascalCase |
| Variables | camelCase |
| Functions | camelCase |
| Constants | CONSTANT_CASE |

```ts
// ✅
class UserService {}
const userName="Eva";

// ❌
class user_service {}
const USERname="";
```

---

# 💬 Comments & JSDoc

```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 */
export function getUser(id:number){}
```

- Document exported APIs.
- Explain **why**, not obvious code.

---

# 🚫 Disallowed

- ❌ `var`
- ❌ `require()`
- ❌ `namespace`
- ❌ `==`
- ❌ `any` when a better type exists
- ❌ `throw "error"`
- ❌ `@ts-ignore` unless justified

---

# ✅ Quick Cheat Sheet

| ✅ Do | ❌ Don't |
|---|---|
| `const` | `var` |
| `===` | `==` |
| `interface` | `type` for object contracts |
| Named exports | Default exports |
| `unknown` | `any` |

```mermaid
flowchart TD
Write-->TypeCheck-->Lint-->Review-->Merge
```

> 📚 Reference: https://google.github.io/styleguide/tsguide.html