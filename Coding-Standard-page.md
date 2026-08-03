# TypeScript Coding Standards
 
A short, practical style guide for writing TypeScript on this project, loosely based on Google's TypeScript Style Guide.
 
We use three levels of guidance: **must** (non-negotiable), **should** (do it unless you have a good reason not to), and **avoid** (discouraged, but not banned).
 
---
 
## Core Principle
 
Write code that's easy to read before you try to make it clever. Prefer strong typing over `any`, small focused files over large ones, and explicit APIs over hidden behavior.
 
---
 
## Imports & Exports
 
Use ES Modules everywhere. Prefer named imports and exports over default exports — they're easier to refactor and search for. Never use `require()` or `namespace`.
 
```ts
// Good
import type { User } from "./types";
import { UserService } from "./service";
 
export class AccountService {}
 
// Avoid
const service = require("./service");
export default class Service {}
```
 
If you're pulling in a lot of symbols from one large API, a namespace import is fine:
 
```ts
import * as tableview from "./tableview";
```
 
But for a handful of well-known symbols (like test helpers), named imports read better:
 
```ts
import { describe, it, expect } from "./testing";
```
 
---
 
## Variables
 
Default to `const`. Use `let` only when a variable genuinely needs to be reassigned. Never use `var` — it's function-scoped and causes subtle bugs. One declaration per line.
 
```ts
// Good
const apiUrl = "...";
let retries = 0;
 
// Avoid
var foo = someValue;
let a = 1, b = 2;
```
 
---
 
## Functions
 
Keep functions small and focused on one thing. Use explicit return types on public/exported functions so the API is self-documenting. Prefer function declarations for top-level functions and arrow functions for callbacks.
 
```ts
// Good
function calculateTotal(price: number, tax: number): number {
  return price + tax;
}
 
// Avoid
const calculateTotal = function (price: any, tax: any) {
  return price + tax;
};
```
 
---
 
## Classes & Types
 
Prefer `interface` for describing object shapes. Keep fields `private` and `readonly` by default, and only widen access when something actually needs it.
 
```ts
interface User {
  id: number;
  name: string;
}
 
class UserService {
  private readonly cache = new Map();
}
```
 
**Member order:** static fields → static methods → public fields → protected fields → private fields → constructor → public methods → protected methods → private methods.
 
---
 
## Arrays & Objects
 
Use `[]` and `{}` literals, not `new Array()` or `new Object()`. Prefer `for...of` over `for...in` for arrays, and `Object.keys()` / `Object.entries()` for objects.
 
---
 
## Naming
 
| Element | Convention |
|---|---|
| Class / Interface | `PascalCase` |
| Function / Variable | `camelCase` |
| Constant | `CONSTANT_CASE` |
| File | `snake_case` |
 
---
 
## Layout
 
One statement per line. Keep files small. Leave a blank line between top-level declarations. Prefer early returns over deep nesting.
 
```ts
function process(user: User): void {
  if (!user.active) {
    return;
  }
  save(user);
}
```
 
---
 
## Comments
 
Document every exported function or class with a short TSDoc comment. Focus comments on *why* something is done, not what the code obviously does.
 
```ts
/**
 * Returns a user by ID.
 * @param id User identifier.
 */
export function getUser(id: number) {}
```
 
---
 
## Error Handling
 
Always throw `Error` (or a subclass) with `new` — never throw a plain string. Non-`Error` throws lose their stack trace.
 
```ts
// Good
throw new Error("Something went wrong.");
 
// Avoid
throw "oh noes!";
throw Error("...");
```
 
If a catch block intentionally does nothing, leave a comment explaining why.
 
For type assertions, prefer a runtime check over `as`:
 
```ts
// Good
if (x instanceof Foo) { 
  x.foo(); 
}
 
// Only when you're sure, and the reason is clear
(x as Foo).foo();
```
 
---
 
## Avoid These
 
| Instead of | Use |
|---|---|
| `var` | `const` / `let` |
| `==` | `===` |
| `require()` | `import` |
| `namespace` | ES Modules |
| `any` | `unknown` or a proper interface |
| `throw "error"` | `throw new Error()` |
| `for...in` on arrays | `for...of` |
| `new String()` | `string` |
 
---
 
## Quick Checklist
 
- `const` by default
- Named imports/exports
- Small, focused functions
- Interfaces over loose types
- No `any`
- TSDoc on exported APIs
- `===`, not `==`
- `readonly` where it makes sense
- Formatter and linter run before commit
> Reference: [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)


## Formatting — Prettier

We use **Prettier** to automatically format all TypeScript and React code on save and during CI, ensuring a consistent code style without debates over spacing, quotes, or semicolons.

### Why Prettier (vs. Other Options)

| Option | Why Not Chosen |
|----------|----------------|
| **ESLint Stylistic Rules** | Can enforce coding style but does not automatically rewrite code. Developers must manually fix formatting violations. |
| **Manual Style Guide Only** | Depends on developers remembering formatting rules and reviewers checking them in every pull request, making the process slow and inconsistent. |
| **EditorConfig Alone** | Handles only basic formatting (indentation, line endings, etc.) but does not enforce quotes, line wrapping, trailing commas, or other style conventions. |
| **No Formatter** | Leads to inconsistent code style, noisy pull requests, and unnecessary discussions about whitespace and formatting. |

### Why Prettier Fits Our Project

- **Opinionated and Zero-Configuration:** Eliminates debates over coding style by enforcing a single, consistent format.
- **Automatic Formatting:** Runs on save and through pre-commit hooks, ensuring code is properly formatted before review.
- **Works with ESLint:** Prettier focuses on **formatting**, while ESLint focuses on **code quality and correctness**, avoiding rule conflicts.
- **Strong Ecosystem Support:** Widely adopted in the TypeScript and React ecosystem, with excellent integration into editors, IDEs, and CI pipelines.
 