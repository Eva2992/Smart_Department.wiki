# 💙 TypeScript Coding Standards

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![Google Style Guide](https://img.shields.io/badge/Inspired%20by-Google%20TypeScript%20Style%20Guide-blue?style=for-the-badge)

> A concise GitHub Wiki guide inspired by the Google TypeScript Style Guide using **RFC 2119** terminology.
>
> **Must** = Required • **Should** = Recommended • **Avoid** = Discouraged • **May** = Optional

---

# 📑 Table of Contents

1. 🎯 Core Principles
2. 📦 Imports & Exports
3. 🔤 Variables
4. 📐 Layout Conventions
5. ⚙️ Functions
6. 🏛 Classes & Types
7. 👥 Member Ordering
8. 🧩 Arrays & Objects
9. 📝 Naming
10. 💬 Comments & JSDoc
11. 🎨 Formatting
12. 🚫 Disallowed Features
13. ✅ Quick Checklist

```mermaid
flowchart LR
Readable-->Consistent-->Maintainable-->Reliable
```

---

# 🎯 Core Principles

> 💡 **Must** write code that is easy to read before trying to make it clever.

| ✅ Prefer | ❌ Avoid |
|-----------|----------|
| Readability | Clever tricks |
| Strong typing | Excessive `any` |
| Small modules | Large files |
| Explicit APIs | Hidden behavior |

---

# 📦 Imports & Exports

> **Must** use ES Modules. **Should** prefer named imports/exports.

- Use `import type` for type-only imports.
- Prefer named exports.
- Avoid `default` exports except for third-party compatibility.
- Never use `require()` or `namespace`.

```ts
import type { User } from "./types";
import { UserService } from "./service";

export class AccountService {}
export function createUser() {}
```

---

# 🔤 Variables

- Default to `const`.
- Use `let` only when reassignment is required.
- Never use `var`.
- One declaration per line.

```ts
const apiUrl = "...";
let retries = 0;
```

---

# 📐 Layout Conventions

- One statement per line.
- Keep files small.
- Leave one blank line between top-level declarations.
- Avoid deep nesting.
- Prefer early returns.

```ts
function process(user: User): void {
  if (!user.active) {
    return;
  }

  save(user);
}
```

---

# ⚙️ Functions

- Keep functions focused.
- Prefer function declarations.
- Use arrow functions for callbacks.
- Explicit return types for public APIs.

```ts
function calculateTotal(price:number,tax:number):number{
  return price+tax;
}
```

---

# 🏛 Classes & Types

- Prefer interfaces for object contracts.
- Use `readonly` where possible.
- Prefer parameter properties.

```ts
interface User{
  id:number;
  name:string;
}
```

---

# 👥 Member Ordering

Recommended order:

1. Static fields
2. Static methods
3. Public fields
4. Protected fields
5. Private fields
6. Constructor
7. Public methods
8. Protected methods
9. Private methods

```ts
class UserService{
  static readonly VERSION="1.0";
  public readonly name:string;
  private readonly cache=new Map();

  constructor(name:string){
    this.name=name;
  }

  public getUser(){}
  private loadCache(){}
}
```

---

# 🧩 Arrays & Objects

- Use literals (`[]`, `{}`).
- Prefer `for...of`.
- Prefer `Object.keys()` / `Object.entries()`.
- Only spread iterable/object values.

---

# 📝 Naming

| Element | Convention |
|---|---|
| Class | PascalCase |
| Interface | PascalCase |
| Function | camelCase |
| Method | camelCase |
| Variable | camelCase |
| Property | camelCase |
| Enum | PascalCase |
| Enum Member | PascalCase |
| Generic | `T`, `TValue`, `TResult` |
| Constant | CONSTANT_CASE |
| File | snake_case |

- Boolean names should start with `is`, `has`, `can`, or `should`.
- Avoid unclear abbreviations.

---

# 💬 Comments & JSDoc

- Document exported APIs.
- Explain **why**, not **what**.
- Remove stale comments.
- Use `TODO:` and `FIXME:` sparingly.

```ts
/**
 * Returns a user by ID.
 */
export function getUser(id:number){}
```

---

# 🎨 Formatting

| ✅ Prefer | ❌ Avoid |
|---|---|
| `===` | `==` |
| Consistent quotes | Mixed quotes |
| Trailing commas | Inconsistent commas |
| Spaces around operators | `a+b` |
| Braces | Implicit one-line bodies |

---

# 🚫 Disallowed Features

| ❌ Avoid | ✅ Use Instead |
|---|---|
| `var` | `const` / `let` |
| `==` | `===` |
| `require()` | `import` |
| `namespace` | ES Modules |
| `any` | `unknown` |
| `throw "error"` | `throw new Error()` |

---

# ✅ Quick Checklist

- [x] Use `const` by default
- [x] Prefer named imports/exports
- [x] Keep functions small
- [x] Prefer interfaces
- [x] Avoid `any`
- [x] Use `===`
- [x] Use `readonly`
- [x] Follow naming conventions
- [x] Follow member ordering
- [x] Write meaningful comments
- [x] Run formatter and linter

> **Reference:** https://google.github.io/styleguide/tsguide.html
