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
6. 🧩 Arrays & Objects
7. 📝 Naming
8. 💬 Comments & JSDoc
9. 🚫 Disallowed Features
10. ✅ Quick Checklist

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

### Best Practices

- Use `import type` for type-only imports.
- Prefer named exports.
- Avoid `default` exports except for third-party compatibility.
- Never use `require()` or `namespace`.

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

| ✅ Good Practice | ❌ Bad Practice |
|---|---|
| `const` by default | `var` |
| One declaration per line | `let a=1,b=2` |
| Initialize immediately | Use before declaration |

```ts
const apiUrl = "...";
let retries = 0;
```

---

# ⚙️ Functions

> **Must** keep functions focused. **Should** use explicit return types for public APIs.

- Prefer function declarations.
- Use arrow functions for callbacks.
- Use rest parameters instead of `arguments`.
- Use default parameter values without side effects.

### ✅ Good

```ts
function calculateTotal(price:number,tax:number):number{
  return price+tax;
}
```

### ❌ Bad

```ts
const calculateTotal=function(price:any,tax:any){
  return price+tax;
};
```

---
## 5. Language Features — Variables
 
### Use `const` and `let`, Never `var`
 
- **Always** use `const` or `let`.
- **Default to `const`** — use `let` only when the variable needs to be reassigned.
- **Never** use `var` — it is function-scoped and causes subtle bugs.
- Declare **one variable per declaration** — no `let a = 1, b = 2;`.
- Variables **must not** be used before their declaration.
```ts
// ✅ Good
const foo = otherValue;  // Never changes
let bar = someValue;     // Will be reassigned later
 
// ❌ Bad
var foo = someValue;     // Function-scoped, avoid
let a = 1, b = 2;        // Multiple declarations
```
 
---

# 🏛 Classes & Types

> **Should** prefer interfaces for object contracts.

| ✅ Good Practice | ❌ Bad Practice |
|---|---|
| `interface` | `type Foo = any` |
| `private` | `#private` |
| `readonly` | Mutable public fields |
| Parameter properties | Boilerplate constructors |

```ts
interface User {
  id:number;
  name:string;
}

class UserService{
  private readonly cache=new Map();
}
```

---

# 🧩 Arrays & Objects

- Use `[]` and `{}` literals.
- Avoid `new Array()` and `Object()`.
- Prefer `for...of` for arrays.
- Prefer `Object.keys()`, `Object.entries()` for objects.
- Only spread iterable/object values.

---

# 📝 Naming

| Element | Convention |
|---|---|
| Class | PascalCase |
| Interface | PascalCase |
| Function | camelCase |
| Variable | camelCase |
| Constant | CONSTANT_CASE |
| File | snake_case |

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

---

# 💬 Comments & TSDoc

> **Must** document exported APIs.

```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 */
export function getUser(id:number){}
```

Explain **why**, not what obvious code does.

---
# 📝 Namespace vs. Named Imports
- **Prefer named imports** for symbols used frequently or with clear standalone names.
- **Prefer namespace imports** when using many different symbols from a large API.
```ts
// ✅ Good — namespace import for large API
import * as tableview from './tableview';
let item: tableview.Item | undefined;
 
// ❌ Bad — long aliased named imports for the same thing
import {Item as TableviewItem, Header as TableviewHeader} from './tableview';
```
 
```ts
// ✅ Good — named imports for well-known test helpers
import {describe, it, expect} from './testing';
 
// ❌ Bad — namespace adds noise for common functions
import * as testing from './testing';
testing.describe('foo', () => { testing.it('bar', () => { ... }); });
```
# 📝 Modules vs. Namespaces
- Code **must** use ES module imports/exports (`import`/`export`).
- Code **must not** use the `namespace Foo { }` construct (except to interface with third-party code).
- Code **must not** use `require()` — use ES6 `import` syntax.
```ts
// ❌ Bad
namespace Rocket { function launch() { ... } }
/// <reference path="..."/>
import x = require('mydep');
 
// ✅ Good
import {launch} from './rocket';
```
 
---
# 📝 Exception Handling
 
- **Always** use `new Error()` when throwing — not `throw 'string'` or `Error()` without `new`.
- **Only throw** instances of `Error` or its subclasses (non-Error throws produce no stack trace).
- Empty catch blocks **must** include a comment explaining why no action is taken.
- Keep try blocks focused — move non-throwable code outside the try block.
```ts
// ✅ Good
throw new Error('Something went wrong.');
class MyError extends Error {}
throw new MyError('custom error');
 
// ❌ Bad
throw 'oh noes!';   // No stack trace
throw Error('...');  // Inconsistent with how objects are instantiated
```
 
### Type & Non-Nullability Assertions
 
Avoid `x as Foo` and `y!` without an explicit reason. Prefer runtime checks.
 
```ts
// ✅ Good — runtime check
if (x instanceof Foo) { x.foo(); }
if (y) { y.bar(); }
 
// Acceptable when reason is clear
// x is a Foo, because ...
(x as Foo).foo();
```
 
- Always use `as` syntax for type assertions (not angle brackets `<Foo>x`).
- For double assertions, use `unknown` as the intermediate type (not `any` or `{}`).
- Use type annotations (`: Foo`) on object literals, not type assertions (`as Foo`).
---
 
## 10. Type System
 

# 🚫 Disallowed Features

| ❌ Avoid | ✅ Use Instead |
|---|---|
| `var` | `const` / `let` |
| `==` | `===` |
| `require()` | `import` |
| `namespace` | ES Modules |
| `any` | `unknown` / interfaces |
| `throw "error"` | `throw new Error()` |
| `for...in` on arrays | `for...of` |
| `new String()` | `string` |

```mermaid
flowchart TD
Write-->TypeCheck-->Lint-->CodeReview-->Merge
```

---

# 📋 Cheat Sheet

| Must | Should | Avoid |
|------|--------|-------|
| ES Modules | `const` | `var` |
| Named exports | Small functions | `any` |
| JSDoc exports | Interfaces | Default exports |
| `===` | `readonly` | `require()` |

---

# ✅ Quick Checklist

- [x] Use `const` by default
- [x] Prefer named imports/exports
- [x] Keep functions small
- [x] Prefer interfaces
- [x] Avoid `any`
- [x] Write JSDoc for exported APIs
- [x] Use `===`
- [x] Use `readonly` where possible
- [x] Run formatter and linter

> **Reference:** https://google.github.io/styleguide/tsguide.html