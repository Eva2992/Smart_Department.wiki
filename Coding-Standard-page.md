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
4. ⚙️ Functions
5. 🏛 Classes & Types
6. 📝 Naming
7. 💬 Comments & JSDoc
8. 🚫 Disallowed Features
9. ✅ Quick Checklist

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

---

# 📦 Imports & Exports

> **Must** use ES Modules. **Should** prefer named imports/exports.

### ✅ Good

```ts
import type { User } from "./types";
import { UserService } from "./service";

export class AccountService {}
export function createUser() {}
```

### ❌ Bad

```ts
const service = require("./service");

namespace App {}

export default class Service {}
```

---

# 🔤 Variables

> **Should** default to `const`. **Avoid** `var`.

### ✅ Good

```ts
const apiUrl = "...";
let retries = 0;
```

### ❌ Bad

```ts
var apiUrl = "...";
let a = 1, b = 2;
```

---

# ⚙️ Functions

> **Must** keep functions focused. **Should** use explicit return types for public APIs.

### ✅ Good

```ts
function calculateTotal(price: number, tax: number): number {
  return price + tax;
}
```

### ❌ Bad

```ts
const calculateTotal = function(price: any, tax: any) {
  return price + tax;
};
```

---

# 🏛 Classes & Types

> **Should** prefer interfaces for object contracts.

| ✅ Good Practice | ❌ Bad Practice |
|-----------------|----------------|
| `interface` | `type ... = any` |
| `private` | `#private` |
| `readonly` | Mutable public fields |

### ✅ Good

```ts
interface User {
  id: number;
  name: string;
}

class UserService {
  private readonly cache = new Map();
}
```

### ❌ Bad

```ts
type User = any;

class UserService {
  #cache = new Map();
  public data = [];
}
```

---

# 📝 Naming

| Element | Convention |
|---------|------------|
| Class | PascalCase |
| Interface | PascalCase |
| Function | camelCase |
| Variable | camelCase |
| Constant | CONSTANT_CASE |

### ✅ Good

```ts
class UserService {}
const userName = "Eva";
function getUser() {}
```

### ❌ Bad

```ts
class user_service {}
const USERname = "";
function GET_USER() {}
```

---

# 💬 Comments & JSDoc

> **Must** document exported APIs.

### ✅ Good

```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 */
export function getUser(id: number) {}
```

### ❌ Bad

```ts
// gets user
export function getUser(id) {}
```

> 💡 Explain **why**, not what the code obviously does.

---

# 🚫 Disallowed Features

| ❌ Avoid | ✅ Use Instead |
|----------|----------------|
| `var` | `const` / `let` |
| `==` | `===` |
| `require()` | `import` |
| `namespace` | ES Modules |
| `any` | `unknown` / interfaces |
| `throw "error"` | `throw new Error()` |

### ✅ Good

```ts
if (status === "active") {
  throw new Error("Invalid user");
}
```

### ❌ Bad

```ts
if (status == "active") {
  throw "Invalid user";
}
```

```mermaid
flowchart TD
Write-->TypeCheck-->Lint-->CodeReview-->Merge
```

---

# 📋 Cheat Sheet

| Must | Should | Avoid |
|------|--------|-------|
| Use ES Modules | Prefer `const` | `var` |
| Named exports | Small functions | `any` |
| JSDoc on exports | Interfaces | `require()` |
| `===` | Readonly fields | Default exports |

---

# ✅ Quick Checklist

- [x] Use `const` by default
- [x] Prefer named imports/exports
- [x] Keep functions small
- [x] Prefer interfaces
- [x] Avoid `any`
- [x] Write JSDoc for exported APIs
- [x] Use `===`
- [x] Run formatter and linter

---

> 📚 **Reference:** https://google.github.io/styleguide/tsguide.html