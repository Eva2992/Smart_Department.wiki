<html><head></head><body><h1>TypeScript Coding Standards</h1>
<blockquote>
<p>Based on the <a href="https://google.github.io/styleguide/tsguide.html">Google TypeScript Style Guide</a>.<br>
Uses <a href="https://tools.ietf.org/html/rfc2119">RFC 2119</a> terminology: <strong>must</strong> = required, <strong>should/prefer</strong> = recommended, <strong>may</strong> = optional, <strong>avoid</strong> = not recommended.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#1-source-file-basics">Source File Basics</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#2-source-file-structure">Source File Structure</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#3-imports">Imports</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#4-exports">Exports</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#5-language-features--variables">Language Features — Variables</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#6-language-features--arrays--objects">Language Features — Arrays &amp; Objects</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#7-language-features--classes">Language Features — Classes</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#8-language-features--functions">Language Features — Functions</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#9-control-structures">Control Structures</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#10-type-system">Type System</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#11-naming-conventions">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#12-comments--documentation">Comments &amp; Documentation</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#13-disallowed-features">Disallowed Features</a></li>
</ol>
<hr>
<h2>1. Source File Basics</h2>
<h3>Encoding</h3>
<ul>
<li>Source files <strong>must</strong> be encoded in <strong>UTF-8</strong>.</li>
</ul>
<h3>Characters &amp; Escapes</h3>
<ul>
<li>Use the actual Unicode character (e.g. <code>∞</code>) for non-ASCII printable characters — not hex escapes like <code>\u221e</code>.</li>
<li>For non-printable characters, use hex or Unicode escapes with an explanatory comment.</li>
<li>Use named escape sequences (<code>\n</code>, <code>\t</code>, <code>\\</code>, etc.) rather than numeric escapes (<code>\x0a</code>, <code>\u000a</code>).</li>
<li>Never use legacy octal escapes.</li>
</ul>
<pre><code class="language-ts">// ✅ Good
const units = 'μs';
const output = '\ufeff' + content; // byte order mark

// ❌ Bad
const units = '\u03bcs'; // Hard to read, error-prone
</code></pre>
<hr>
<h2>2. Source File Structure</h2>
<p>Files <strong>must</strong> follow this order, with <strong>exactly one blank line</strong> between each present section:</p>
<ol>
<li>Copyright / license (if present)</li>
<li><code>@fileoverview</code> JSDoc (if present)</li>
<li>Imports</li>
<li>The file's implementation</li>
</ol>
<pre><code class="language-ts">/**
 * @fileoverview Description of file and its purpose.
 */

import {Foo} from './foo';

export class MyClass { ... }
</code></pre>
<hr>
<h2>3. Imports</h2>
<h3>Import Types</h3>

Import type | Example | Use for
-- | -- | --
module (namespace) | import * as foo from '...'; | Large APIs with many symbols
named (destructuring) | import {SomeThing} from '...'; | Preferred for most TypeScript imports
default | import SomeThing from '...'; | Only when required by external libraries
side-effect | import '...'; | Loading libraries for side-effects only


<hr>
<h2>Quick Reference Cheatsheet</h2>
<pre><code class="language-ts">// ✅ Variables
const x = 5;
let y = 'mutable';

// ✅ Imports / Exports
import {Foo} from './foo';
import * as bar from './bar';
export class MyClass { }
export const MY_CONST = 42;

// ✅ Classes
class Service {
  private readonly items: string[] = [];
  constructor(private readonly dep: Dep) {}
  get count() { return this.items.length; } // pure getter
}

// ✅ Functions
function compute(a: number, b: number): number { return a + b; }
const doubled = arr.map(n =&gt; n * 2);

// ✅ Types
interface User { name: string; age?: number; }
const user: User = { name: 'Alice' };
const val: unknown = getVal(); // unknown over any

// ✅ Control flow
for (const item of list) { ... }
for (const [k, v] of Object.entries(obj)) { ... }
if (foo === 'bar') { ... }
throw new Error('message');

// ✅ Naming
class UserService { }          // UpperCamelCase
const userName = 'alice';      // lowerCamelCase
const MAX_SIZE = 100;          // CONSTANT_CASE
</code></pre>
<hr>
<p><em>For the full specification, see the <a href="https://google.github.io/styleguide/tsguide.html">Google TypeScript Style Guide</a>.</em></p></body></html># TypeScript Coding Standards

> Based on the [[Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)](https://google.github.io/styleguide/tsguide.html).  
> Uses [[RFC 2119](https://tools.ietf.org/html/rfc2119)](https://tools.ietf.org/html/rfc2119) terminology: **must** = required, **should/prefer** = recommended, **may** = optional, **avoid** = not recommended.

---

## Table of Contents

1. [[Source File Basics](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#1-source-file-basics)](#1-source-file-basics)
2. [[Source File Structure](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#2-source-file-structure)](#2-source-file-structure)
3. [[Imports](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#3-imports)](#3-imports)
4. [[Exports](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#4-exports)](#4-exports)
5. [[Language Features — Variables](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#5-language-features--variables)](#5-language-features--variables)
6. [[Language Features — Arrays & Objects](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#6-language-features--arrays--objects)](#6-language-features--arrays--objects)
7. [[Language Features — Classes](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#7-language-features--classes)](#7-language-features--classes)
8. [[Language Features — Functions](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#8-language-features--functions)](#8-language-features--functions)
9. [[Control Structures](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#9-control-structures)](#9-control-structures)
10. [[Type System](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#10-type-system)](#10-type-system)
11. [[Naming Conventions](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#11-naming-conventions)](#11-naming-conventions)
12. [[Comments & Documentation](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#12-comments--documentation)](#12-comments--documentation)
13. [[Disallowed Features](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#13-disallowed-features)](#13-disallowed-features)

---

## 1. Source File Basics

### Encoding
- Source files **must** be encoded in **UTF-8**.

### Characters & Escapes
- Use the actual Unicode character (e.g. `∞`) for non-ASCII printable characters — not hex escapes like `\u221e`.
- For non-printable characters, use hex or Unicode escapes with an explanatory comment.
- Use named escape sequences (`\n`, `\t`, `\\`, etc.) rather than numeric escapes (`\x0a`, `\u000a`).
- Never use legacy octal escapes.

```ts
// ✅ Good
const units = 'μs';
const output = '\ufeff' + content; // byte order mark

// ❌ Bad
const units = '\u03bcs'; // Hard to read, error-prone
```

---

## 2. Source File Structure

Files **must** follow this order, with **exactly one blank line** between each present section:

1. Copyright / license (if present)
2. `@fileoverview` JSDoc (if present)
3. Imports
4. The file's implementation

```ts
/**
 * @fileoverview Description of file and its purpose.
 */

import {Foo} from './foo';

export class MyClass { ... }
```

---

## 3. Imports

### Import Types

| Import type | Example | Use for |
|---|---|---|
| **module** (namespace) | `import * as foo from '...';` | Large APIs with many symbols |
| **named** (destructuring) | `import {SomeThing} from '...';` | Preferred for most TypeScript imports |
| **default** | `import SomeThing from '...';` | Only when required by external libraries |
| **side-effect** | `import '...';` | Loading libraries for side-effects only |

### Import Paths
- **Must** use paths (relative or rooted) to import other TypeScript files.
- **Should** use relative imports (`./foo`) for files within the same project — makes the project portable.
- Avoid deep parent traversal (`../../../`) as it obscures structure.

```ts
// ✅ Good
import {Symbol1} from 'path/from/root';
import {Symbol2} from '../parent/file';
import {Symbol3} from './sibling';
```

### Namespace vs. Named Imports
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

### Import/Export Type
- Use `import type {...}` when the imported symbol is only used as a type.
- Use `export type` when re-exporting a type.

```ts
import type {Foo} from './foo';   // type-only
import {Bar} from './foo';         // value

export type {AnInterface} from './foo';
```

### Modules vs. Namespaces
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

## 4. Exports

### Always Use Named Exports

```ts
// ✅ Good
export class Foo { ... }
export const FOO = 1;
export function bar() { return 1; }

// ❌ Bad — default exports have no canonical name
export default class Foo { ... }
```

**Why no defaults?** Default exports allow any import name (`import Foo from './bar'` and `import Bar from './bar'` are both legal), making central maintenance harder and errors less visible.

### Export Rules

- **Do not** use `export let` — mutable exports are hard to reason about and behave inconsistently with re-exports.
- **Do not** create container classes with static methods/properties just for namespacing — export individual constants and functions instead.
- Only export symbols that are used outside the module. Minimize exported API surface.

```ts
// ❌ Bad — mutable export
export let foo = 3;

// ✅ Good — use an explicit getter for mutable state
let foo = 3;
export function getFoo() { return foo; }

// ❌ Bad — container class as namespace
export class Container {
  static FOO = 1;
  static bar() { return 1; }
}

// ✅ Good — individual exports
export const FOO = 1;
export function bar() { return 1; }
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

## 6. Language Features — Arrays & Objects

### Arrays

- **Do not** use the `Array()` constructor — its behavior is inconsistent (`new Array(2)` vs `new Array(2, 3)`).
- Use bracket notation `[]` to initialize arrays.
- **Do not** define non-numeric properties on arrays — use a `Map` or `Object` instead.
- When using spread (`[...foo]`), only spread iterables. Never spread `null`, `undefined`, or primitives.

```ts
// ✅ Good
const a = [2];
const b = [2, 3];
const c = [...foo, 6, 7];

// ❌ Bad
const a = new Array(2);    // [undefined, undefined]
const b = new Array(2, 3); // [2, 3] — confusing inconsistency
```

### Array Destructuring

```ts
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray; // Omit unused elements

// ✅ Good — default values on left-hand side
function destructured([a = 4, b = 2] = []) { ... }

// ❌ Bad
function badDestructuring([a, b] = [4, 2]) { ... }
```

### Objects

- **Do not** use the `Object()` constructor — use object literals `{}` instead.
- **Do not** use unfiltered `for (... in ...)` — it includes prototype chain properties.
- When using spread (`{...bar}`), only spread objects. Never spread arrays, `null`, `undefined`, or primitives.

```ts
// ✅ Good — safe object iteration
for (const x of Object.keys(someObj)) { ... }
for (const [key, value] of Object.entries(someObj)) { ... }

// ❌ Bad — iterates prototype chain
for (const x in someObj) { ... }
```

### Object Destructuring

Keep destructured function parameters simple — one level, unquoted shorthand properties. Default values go on the left-hand side.

```ts
// ✅ Good
function f({num, str = 'default'}: Options = {}) {}

// ❌ Bad — too deeply nested
function f({x: {num, str}}: {x: Options}) {}
```

---

## 7. Language Features — Classes

### Class Declarations & Methods

- Class declarations **must not** end with a semicolon.
- Class method declarations **must not** be separated by semicolons.
- Separate methods from surrounding code with a single blank line.

```ts
// ✅ Good
class Foo {
  doThing() {
    console.log('A');
  }

  getOtherThing(): number {
    return 4;
  }
}
```

### Constructors

- Constructor calls **must** use parentheses, even with no arguments: `new Foo()` not `new Foo`.
- Omit empty constructors — ES2015 provides a default. But keep constructors with parameter properties, visibility modifiers, or decorators.
- Separate the constructor from surrounding code with a single blank line above and below.

### Class Members

| Rule | Detail |
|---|---|
| **No `#private` fields** | Use TypeScript's `private` keyword instead |
| **Use `readonly`** | Mark properties never reassigned outside the constructor |
| **Use parameter properties** | `constructor(private readonly bar: Bar) {}` instead of plumbing in constructor body |
| **Initialize fields at declaration** | Avoids needing a constructor at all |
| **No `public` modifier** | Symbols are public by default; omit unless needed for non-readonly parameter properties |
| **No `this` in static methods** | Surprising and encourages anti-patterns |

```ts
// ✅ Good
class Foo {
  private readonly userList: string[] = [];
  constructor(private readonly barService: BarService) {}
}

// ❌ Bad
class Clazz {
  #ident = 1;             // Private identifier — use `private` keyword
}
class Foo {
  public bar = new Bar(); // `public` is redundant
}
```

### Visibility

- Limit symbol visibility as much as possible.
- Never use `obj['foo']` to bypass TypeScript's visibility.
- Properties used from outside the class lexical scope (e.g. Angular templates) must be `protected` or `public`, not `private`.

### Getters and Setters

- Getter methods **must** be pure functions — no side effects, no observable state change.
- Do not define accessors using `Object.defineProperty`.
- Do not create "pass-through" accessors — make the property `public` or `readonly` instead.

```ts
// ✅ Good
class Foo {
  private wrappedBar = '';
  get bar() { return this.wrappedBar || 'bar'; }
  set bar(wrapped: string) { this.wrappedBar = wrapped.trim(); }
}

// ❌ Bad
class Foo {
  nextId = 0;
  get next() { return this.nextId++; } // Getter changes state!
}
```

---

## 8. Language Features — Functions

### Declarations vs. Expressions

- **Prefer function declarations** over arrow functions or expressions for named functions.
- **Do not** use `function` expressions — use arrow functions instead.
- **Exception:** Use function expressions only when code must dynamically rebind `this`, or for generators.

```ts
// ✅ Good — named function
function foo() { return 42; }

// ✅ Good — arrow for callbacks
const numbers = ['11', '5'].map((n) => parseInt(n));

// ❌ Bad — function expression
bar(function() { ... });

// ❌ Bad — passing named function directly as callback (unexpected args)
const numbers = ['11', '5', '10'].map(parseInt); // > [11, NaN, 2]
```

### Arrow Functions

- Use **block bodies** `{ }` when the return value is not used (prevents accidental return value leaks).
- Use **concise bodies** (expression) when the return value is actually used.
- The `void` operator can ensure an arrow function returns `undefined` when result is unused.

```ts
// ✅ Good
myPromise.then(v => { console.log(v); });           // Block body — return unused
const doubled = arr.map(v => v * 2);                // Concise — return used
myPromise.then(v => void console.log(v));           // void for explicit undefined

// ❌ Bad
myPromise.then(v => console.log(v)); // Leaks return value
```

### `this` and Binding

- **Do not** use `bind()` when installing event handlers — it creates a temporary reference that can't be uninstalled.
- **Prefer arrow functions** over `f.bind(this)` for capturing `this`.
- Classes **should not** contain properties initialized to arrow functions (except for event handlers needing stable uninstallable references).

```ts
// ✅ Good
class DelayHandler {
  constructor() {
    setTimeout(() => { this.patienceTracker(); }, 5000);
  }
  private patienceTracker() { this.waitedPatiently = true; }
}

// ❌ Bad
document.body.onclick = clickHandler; // `this` is unbound
window.addEventListener('unload', this.listener.bind(this)); // Can't uninstall
```

### Parameters

- Use a **rest parameter** instead of `arguments`. Never name a variable `arguments`.
- Use **spread syntax** instead of `Function.prototype.apply`.
- Give default initializers to optional parameters; initializers must have no side effects.

```ts
function variadic(array: string[], ...numbers: number[]) {}
myFunction(...array, ...iterable);

// ✅ Good
function process(name: string, ctx: string[] = []) {}

// ❌ Bad
let counter = 0;
function newId(index = counter++) {} // Side-effecting initializer
```

---

## 9. Control Structures

### Blocks

Control flow statements (`if`, `else`, `for`, `do`, `while`) **always** use braced blocks, even for single statements.

```ts
// ✅ Good
for (let i = 0; i < x; i++) {
  doSomethingWith(i);
}

// ❌ Bad
for (let i = 0; i < x; i++) doSomethingWith(i);

// Exception: single-line if is allowed
if (x) x.doFoo();
```

### Equality

**Always** use `===` and `!==`. The double-equality operators cause error-prone type coercion.

```ts
// ✅ Good
if (foo === 'bar') { ... }

// ❌ Bad
if (foo == 'bar') { ... } // Type coercion

// Exception: comparing to null (covers both null and undefined)
if (foo == null) { ... }
```

### Switch Statements

- All `switch` statements **must** have a `default` case (placed last).
- Non-empty `case` blocks **must not** fall through — use `break`, `return`, or `throw`.

```ts
// ✅ Good
switch (x) {
  case Y:
    doSomething();
    break;
  default:
    // nothing to do
}
```

### Iteration

Prefer `for...of` for arrays. Use `Object.keys()` / `Object.values()` / `Object.entries()` for objects.

```ts
// ✅ Good
for (const x of someArr) { ... }
for (const [key, value] of Object.entries(someObj)) { ... }

// ❌ Bad
for (const x in someArray) { ... } // x is the INDEX (as string), not the value!
```

### Exception Handling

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

### Type Inference

Rely on TypeScript's type inference for trivially inferred types. Add annotations for complex expressions.

```ts
// ✅ Good — inferred
const x = 15;
const flag = true;

// ✅ Good — annotation adds clarity for complex return
const value: string[] = await rpc.getSomeValue().transform();

// ✅ Good — explicit generic needed for empty collection
const x = new Set<string>();

// ❌ Bad — redundant annotations
const x: boolean = true;
const x: Set<string> = new Set();
```

### Interfaces vs. Type Aliases

**Prefer interfaces** over type aliases for object types.

```ts
// ✅ Good
interface User {
  firstName: string;
  lastName: string;
}

// ❌ Avoid
type User = {
  firstName: string;
  lastName: string;
};
```

### Null & Undefined

- TypeScript supports both `undefined` and `null` — use whichever matches the surrounding API context.
- **Do not** embed `|null` or `|undefined` in type aliases — add them at the point of use.
- **Prefer optional `?` fields** over explicit `| undefined` in type signatures.
- For classes, initialize fields as much as possible; explicitly set optional fields to `undefined`.

```ts
// ✅ Good
type CoffeeResponse = Latte | Americano;
class CoffeeService {
  getLatte(): CoffeeResponse | undefined { ... }
}

interface CoffeeOrder {
  sugarCubes: number;
  milk?: Whole | LowFat;  // optional preferred
}

// ❌ Bad
type CoffeeResponse = Latte | Americano | undefined; // null/undefined in alias
```

### Avoiding `any`

`any` defeats TypeScript's type safety. Prefer alternatives:

| Instead of `any` | Use |
|---|---|
| Unknown external value | `unknown` — forces narrowing before use |
| Known shape | An interface or inline object type |
| Generic behavior | A generic type parameter `<T>` |
| Suppressing errors | `// tslint:disable-next-line:no-any` + a comment explaining why |

```ts
// ✅ Good — unknown forces safe narrowing
const val: unknown = getValue();
if (typeof val === 'string') { console.log(val.toUpperCase()); }

// ❌ Bad — any skips all checks
const danger: any = getValue();
danger.whoops(); // Completely unchecked!
```

### Array Types

Use shorthand syntax for simple types; `Array<T>` for complex types.

```ts
// ✅ Good
let a: string[];
let b: readonly string[];
let e: Array<{n: number, s: string}>;   // Complex — use Array<T>
let f: Array<string | number>;           // Union — use Array<T>

// ❌ Bad
let a: Array<string>;    // Use string[] shorthand
```

### Wrapper Types

**Never** use the uppercase wrapper types as type annotations or constructors.

```ts
// ✅ Good
const s: string = 'hello';
const b: boolean = false;

// ❌ Bad
const s = new String('hello'); // Surprising behavior
const b = new Boolean(false);  // new Boolean(false) === true !
```

### Structural Types

Use interfaces to define structural types. Declare the type explicitly at the symbol's declaration site.

```ts
// ✅ Good
const foo: Foo = { a: 123, b: 'abc' };

// ❌ Bad — errors appear at call site, not declaration
const badFoo = { a: 123, b: 'abc' };
```

---

## 11. Naming Conventions

### Casing Rules by Identifier Type

| Style | Used for |
|---|---|
| `UpperCamelCase` | class, interface, type, enum, decorator, type parameters |
| `lowerCamelCase` | variable, parameter, function, method, property, module alias |
| `CONSTANT_CASE` | global constants, enum values |
| `snake_case` | file names |

### Descriptive Names

Names **must** be descriptive and clear to a new reader.

```ts
// ✅ Good
errorCount          // No abbreviation
dnsConnectionIndex  // Well-known acronym
customerId          // Ubiquitous abbreviation

// ❌ Bad
n                   // Meaningless
nErr                // Ambiguous
cstmrId             // Deletes internal letters
kSecondsPerDay      // Hungarian notation
customerID          // Wrong camelcase of "ID"
```

### Specific Rules

- **Do not** use trailing or leading underscores for private properties or methods.
- **Do not** prefix interfaces with `I` (e.g. `IMyInterface`) — name them for what they represent.
- **Do not** use the `opt_` prefix for optional parameters.
- Treat acronyms as whole words in camelCase: `loadHttpUrl` not `loadHTTPURL`.
- Identifiers **must** only use ASCII letters, digits, underscores (for constants), and rarely `$`.

### Constants

`CONSTANT_CASE` indicates a value is intended not to be changed. It applies only to module-level symbols, static fields of module-level classes, and enum values.

```ts
const UNIT_SUFFIXES = { 'milliseconds': 'ms', 'seconds': 's' };

class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;
}
```

---

## 12. Comments & Documentation

### JSDoc vs. Line Comments

| Use | For |
|---|---|
| `/** JSDoc */` | Documentation a *user* of the code should read |
| `// line comment` | Implementation details only relevant to maintainers |

Multi-line comments **must** use multiple `//` lines — **not** `/* */` block style.

```ts
// ✅ Good
// This is
// a multi-line comment.

// ❌ Bad
/*
 * This should use
 * multiple single-line comments
 */
```

### JSDoc Rules

- Document **all top-level exports** with JSDoc.
- Do **not** redundantly restate the parameter name/type — add information the name doesn't convey.
- Do **not** declare types in `@param`/`@return` blocks — TypeScript handles that.
- Do **not** write `@implements`, `@enum`, `@private`, `@override` — use the TypeScript keywords.
- Write JSDoc **before** decorators, not between the decorator and the class.

```ts
// ✅ Good
/**
 * POSTs the request to start coffee brewing.
 * @param amountLitres The amount to brew. Must fit the pot size!
 */
brew(amountLitres: number, logger: Logger) { ... }

// ✅ Good — JSDoc before decorator
/** Component that prints "bar". */
@Component({ selector: 'foo', template: 'bar' })
export class FooComponent {}

// ❌ Bad — JSDoc between decorator and class
@Component({ selector: 'foo' })
/** Component that prints "bar". */
export class FooComponent {}
```

### Parameter Name Comments

When the method name and argument value don't convey the meaning of the parameter, add an inline `/* paramName= */` comment before the argument.

```ts
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

---

## 13. Disallowed Features

The following are explicitly banned:

| Feature | Reason |
|---|---|
| `var` | Function-scoped; causes subtle bugs. Use `const`/`let`. |
| `eval()` / `Function(...string)` | Dangerous; blocked by Content Security Policies. |
| `with` keyword | Makes code hard to understand; banned in strict mode. |
| `debugger` in production | Must not appear in production code. |
| `const enum` | Use plain `enum` — `const enum` is invisible to JS consumers. |
| Modifying builtin prototypes | Breaks global assumptions; forbidden. |
| `@ts-ignore` / `@ts-expect-error` / `@ts-nocheck` | Suppresses errors rather than fixing them. |
| `namespace Foo { }` | Use ES modules instead. |
| `require()` | Use ES6 `import` syntax. |
| Omitting semicolons | Do not rely on Automatic Semicolon Insertion. |
| `#private` fields | Use TypeScript's `private` keyword instead. |
| `new String()` / `new Boolean()` / `new Number()` | Wrapper objects have surprising behavior. |
| `Object.defineProperty` for accessors | Interferes with property renaming. |
| `for...in` on arrays | Yields indices as strings, not values. |
| Angle-bracket type assertions `<Foo>x` | Use `x as Foo` syntax. |
| Throwing non-`Error` values | No stack trace. Only throw `Error` subclasses. |

---

## Quick Reference Cheatsheet

```ts
// ✅ Variables
const x = 5;
let y = 'mutable';

// ✅ Imports / Exports
import {Foo} from './foo';
import * as bar from './bar';
export class MyClass { }
export const MY_CONST = 42;

// ✅ Classes
class Service {
  private readonly items: string[] = [];
  constructor(private readonly dep: Dep) {}
  get count() { return this.items.length; } // pure getter
}

// ✅ Functions
function compute(a: number, b: number): number { return a + b; }
const doubled = arr.map(n => n * 2);

// ✅ Types
interface User { name: string; age?: number; }
const user: User = { name: 'Alice' };
const val: unknown = getVal(); // unknown over any

// ✅ Control flow
for (const item of list) { ... }
for (const [k, v] of Object.entries(obj)) { ... }
if (foo === 'bar') { ... }
throw new Error('message');

// ✅ Naming
class UserService { }          // UpperCamelCase
const userName = 'alice';      // lowerCamelCase
const MAX_SIZE = 100;          // CONSTANT_CASE
```

---

*For the full specification, see the [[Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)](https://google.github.io/styleguide/tsguide.html).*<html><head></head><body><h1>TypeScript Coding Standards</h1>
<blockquote>
<p>Based on the <a href="https://google.github.io/styleguide/tsguide.html">Google TypeScript Style Guide</a>.<br>
Uses <a href="https://tools.ietf.org/html/rfc2119">RFC 2119</a> terminology: <strong>must</strong> = required, <strong>should/prefer</strong> = recommended, <strong>may</strong> = optional, <strong>avoid</strong> = not recommended.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#1-source-file-basics">Source File Basics</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#2-source-file-structure">Source File Structure</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#3-imports">Imports</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#4-exports">Exports</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#5-language-features--variables">Language Features — Variables</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#6-language-features--arrays--objects">Language Features — Arrays &amp; Objects</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#7-language-features--classes">Language Features — Classes</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#8-language-features--functions">Language Features — Functions</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#9-control-structures">Control Structures</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#10-type-system">Type System</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#11-naming-conventions">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#12-comments--documentation">Comments &amp; Documentation</a></li>
<li><a href="https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#13-disallowed-features">Disallowed Features</a></li>
</ol>
<hr>
<h2>1. Source File Basics</h2>
<h3>Encoding</h3>
<ul>
<li>Source files <strong>must</strong> be encoded in <strong>UTF-8</strong>.</li>
</ul>
<h3>Characters &amp; Escapes</h3>
<ul>
<li>Use the actual Unicode character (e.g. <code>∞</code>) for non-ASCII printable characters — not hex escapes like <code>\u221e</code>.</li>
<li>For non-printable characters, use hex or Unicode escapes with an explanatory comment.</li>
<li>Use named escape sequences (<code>\n</code>, <code>\t</code>, <code>\\</code>, etc.) rather than numeric escapes (<code>\x0a</code>, <code>\u000a</code>).</li>
<li>Never use legacy octal escapes.</li>
</ul>
<pre><code class="language-ts">// ✅ Good
const units = 'μs';
const output = '\ufeff' + content; // byte order mark

// ❌ Bad
const units = '\u03bcs'; // Hard to read, error-prone
</code></pre>
<hr>
<h2>2. Source File Structure</h2>
<p>Files <strong>must</strong> follow this order, with <strong>exactly one blank line</strong> between each present section:</p>
<ol>
<li>Copyright / license (if present)</li>
<li><code>@fileoverview</code> JSDoc (if present)</li>
<li>Imports</li>
<li>The file's implementation</li>
</ol>
<pre><code class="language-ts">/**
 * @fileoverview Description of file and its purpose.
 */

import {Foo} from './foo';

export class MyClass { ... }
</code></pre>
<hr>
<h2>3. Imports</h2>
<h3>Import Types</h3>

Import type | Example | Use for
-- | -- | --
module (namespace) | import * as foo from '...'; | Large APIs with many symbols
named (destructuring) | import {SomeThing} from '...'; | Preferred for most TypeScript imports
default | import SomeThing from '...'; | Only when required by external libraries
side-effect | import '...'; | Loading libraries for side-effects only


<hr>
<h2>Quick Reference Cheatsheet</h2>
<pre><code class="language-ts">// ✅ Variables
const x = 5;
let y = 'mutable';

// ✅ Imports / Exports
import {Foo} from './foo';
import * as bar from './bar';
export class MyClass { }
export const MY_CONST = 42;

// ✅ Classes
class Service {
  private readonly items: string[] = [];
  constructor(private readonly dep: Dep) {}
  get count() { return this.items.length; } // pure getter
}

// ✅ Functions
function compute(a: number, b: number): number { return a + b; }
const doubled = arr.map(n =&gt; n * 2);

// ✅ Types
interface User { name: string; age?: number; }
const user: User = { name: 'Alice' };
const val: unknown = getVal(); // unknown over any

// ✅ Control flow
for (const item of list) { ... }
for (const [k, v] of Object.entries(obj)) { ... }
if (foo === 'bar') { ... }
throw new Error('message');

// ✅ Naming
class UserService { }          // UpperCamelCase
const userName = 'alice';      // lowerCamelCase
const MAX_SIZE = 100;          // CONSTANT_CASE
</code></pre>
<hr>
<p><em>For the full specification, see the <a href="https://google.github.io/styleguide/tsguide.html">Google TypeScript Style Guide</a>.</em></p></body></html># TypeScript Coding Standards

> Based on the [[Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)](https://google.github.io/styleguide/tsguide.html).  
> Uses [[RFC 2119](https://tools.ietf.org/html/rfc2119)](https://tools.ietf.org/html/rfc2119) terminology: **must** = required, **should/prefer** = recommended, **may** = optional, **avoid** = not recommended.

---

## Table of Contents

1. [[Source File Basics](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#1-source-file-basics)](#1-source-file-basics)
2. [[Source File Structure](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#2-source-file-structure)](#2-source-file-structure)
3. [[Imports](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#3-imports)](#3-imports)
4. [[Exports](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#4-exports)](#4-exports)
5. [[Language Features — Variables](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#5-language-features--variables)](#5-language-features--variables)
6. [[Language Features — Arrays & Objects](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#6-language-features--arrays--objects)](#6-language-features--arrays--objects)
7. [[Language Features — Classes](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#7-language-features--classes)](#7-language-features--classes)
8. [[Language Features — Functions](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#8-language-features--functions)](#8-language-features--functions)
9. [[Control Structures](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#9-control-structures)](#9-control-structures)
10. [[Type System](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#10-type-system)](#10-type-system)
11. [[Naming Conventions](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#11-naming-conventions)](#11-naming-conventions)
12. [[Comments & Documentation](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#12-comments--documentation)](#12-comments--documentation)
13. [[Disallowed Features](https://claude.ai/chat/98830e4a-7f66-4b0b-89db-95a14cee28cc#13-disallowed-features)](#13-disallowed-features)

---

## 1. Source File Basics

### Encoding
- Source files **must** be encoded in **UTF-8**.

### Characters & Escapes
- Use the actual Unicode character (e.g. `∞`) for non-ASCII printable characters — not hex escapes like `\u221e`.
- For non-printable characters, use hex or Unicode escapes with an explanatory comment.
- Use named escape sequences (`\n`, `\t`, `\\`, etc.) rather than numeric escapes (`\x0a`, `\u000a`).
- Never use legacy octal escapes.

```ts
// ✅ Good
const units = 'μs';
const output = '\ufeff' + content; // byte order mark

// ❌ Bad
const units = '\u03bcs'; // Hard to read, error-prone
```

---

## 2. Source File Structure

Files **must** follow this order, with **exactly one blank line** between each present section:

1. Copyright / license (if present)
2. `@fileoverview` JSDoc (if present)
3. Imports
4. The file's implementation

```ts
/**
 * @fileoverview Description of file and its purpose.
 */

import {Foo} from './foo';

export class MyClass { ... }
```

---

## 3. Imports

### Import Types

| Import type | Example | Use for |
|---|---|---|
| **module** (namespace) | `import * as foo from '...';` | Large APIs with many symbols |
| **named** (destructuring) | `import {SomeThing} from '...';` | Preferred for most TypeScript imports |
| **default** | `import SomeThing from '...';` | Only when required by external libraries |
| **side-effect** | `import '...';` | Loading libraries for side-effects only |

### Import Paths
- **Must** use paths (relative or rooted) to import other TypeScript files.
- **Should** use relative imports (`./foo`) for files within the same project — makes the project portable.
- Avoid deep parent traversal (`../../../`) as it obscures structure.

```ts
// ✅ Good
import {Symbol1} from 'path/from/root';
import {Symbol2} from '../parent/file';
import {Symbol3} from './sibling';
```

### Namespace vs. Named Imports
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

### Import/Export Type
- Use `import type {...}` when the imported symbol is only used as a type.
- Use `export type` when re-exporting a type.

```ts
import type {Foo} from './foo';   // type-only
import {Bar} from './foo';         // value

export type {AnInterface} from './foo';
```

### Modules vs. Namespaces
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

## 4. Exports

### Always Use Named Exports

```ts
// ✅ Good
export class Foo { ... }
export const FOO = 1;
export function bar() { return 1; }

// ❌ Bad — default exports have no canonical name
export default class Foo { ... }
```

**Why no defaults?** Default exports allow any import name (`import Foo from './bar'` and `import Bar from './bar'` are both legal), making central maintenance harder and errors less visible.

### Export Rules

- **Do not** use `export let` — mutable exports are hard to reason about and behave inconsistently with re-exports.
- **Do not** create container classes with static methods/properties just for namespacing — export individual constants and functions instead.
- Only export symbols that are used outside the module. Minimize exported API surface.

```ts
// ❌ Bad — mutable export
export let foo = 3;

// ✅ Good — use an explicit getter for mutable state
let foo = 3;
export function getFoo() { return foo; }

// ❌ Bad — container class as namespace
export class Container {
  static FOO = 1;
  static bar() { return 1; }
}

// ✅ Good — individual exports
export const FOO = 1;
export function bar() { return 1; }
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

## 6. Language Features — Arrays & Objects

### Arrays

- **Do not** use the `Array()` constructor — its behavior is inconsistent (`new Array(2)` vs `new Array(2, 3)`).
- Use bracket notation `[]` to initialize arrays.
- **Do not** define non-numeric properties on arrays — use a `Map` or `Object` instead.
- When using spread (`[...foo]`), only spread iterables. Never spread `null`, `undefined`, or primitives.

```ts
// ✅ Good
const a = [2];
const b = [2, 3];
const c = [...foo, 6, 7];

// ❌ Bad
const a = new Array(2);    // [undefined, undefined]
const b = new Array(2, 3); // [2, 3] — confusing inconsistency
```

### Array Destructuring

```ts
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray; // Omit unused elements

// ✅ Good — default values on left-hand side
function destructured([a = 4, b = 2] = []) { ... }

// ❌ Bad
function badDestructuring([a, b] = [4, 2]) { ... }
```

### Objects

- **Do not** use the `Object()` constructor — use object literals `{}` instead.
- **Do not** use unfiltered `for (... in ...)` — it includes prototype chain properties.
- When using spread (`{...bar}`), only spread objects. Never spread arrays, `null`, `undefined`, or primitives.

```ts
// ✅ Good — safe object iteration
for (const x of Object.keys(someObj)) { ... }
for (const [key, value] of Object.entries(someObj)) { ... }

// ❌ Bad — iterates prototype chain
for (const x in someObj) { ... }
```

### Object Destructuring

Keep destructured function parameters simple — one level, unquoted shorthand properties. Default values go on the left-hand side.

```ts
// ✅ Good
function f({num, str = 'default'}: Options = {}) {}

// ❌ Bad — too deeply nested
function f({x: {num, str}}: {x: Options}) {}
```

---

## 7. Language Features — Classes

### Class Declarations & Methods

- Class declarations **must not** end with a semicolon.
- Class method declarations **must not** be separated by semicolons.
- Separate methods from surrounding code with a single blank line.

```ts
// ✅ Good
class Foo {
  doThing() {
    console.log('A');
  }

  getOtherThing(): number {
    return 4;
  }
}
```

### Constructors

- Constructor calls **must** use parentheses, even with no arguments: `new Foo()` not `new Foo`.
- Omit empty constructors — ES2015 provides a default. But keep constructors with parameter properties, visibility modifiers, or decorators.
- Separate the constructor from surrounding code with a single blank line above and below.

### Class Members

| Rule | Detail |
|---|---|
| **No `#private` fields** | Use TypeScript's `private` keyword instead |
| **Use `readonly`** | Mark properties never reassigned outside the constructor |
| **Use parameter properties** | `constructor(private readonly bar: Bar) {}` instead of plumbing in constructor body |
| **Initialize fields at declaration** | Avoids needing a constructor at all |
| **No `public` modifier** | Symbols are public by default; omit unless needed for non-readonly parameter properties |
| **No `this` in static methods** | Surprising and encourages anti-patterns |

```ts
// ✅ Good
class Foo {
  private readonly userList: string[] = [];
  constructor(private readonly barService: BarService) {}
}

// ❌ Bad
class Clazz {
  #ident = 1;             // Private identifier — use `private` keyword
}
class Foo {
  public bar = new Bar(); // `public` is redundant
}
```

### Visibility

- Limit symbol visibility as much as possible.
- Never use `obj['foo']` to bypass TypeScript's visibility.
- Properties used from outside the class lexical scope (e.g. Angular templates) must be `protected` or `public`, not `private`.

### Getters and Setters

- Getter methods **must** be pure functions — no side effects, no observable state change.
- Do not define accessors using `Object.defineProperty`.
- Do not create "pass-through" accessors — make the property `public` or `readonly` instead.

```ts
// ✅ Good
class Foo {
  private wrappedBar = '';
  get bar() { return this.wrappedBar || 'bar'; }
  set bar(wrapped: string) { this.wrappedBar = wrapped.trim(); }
}

// ❌ Bad
class Foo {
  nextId = 0;
  get next() { return this.nextId++; } // Getter changes state!
}
```

---

## 8. Language Features — Functions

### Declarations vs. Expressions

- **Prefer function declarations** over arrow functions or expressions for named functions.
- **Do not** use `function` expressions — use arrow functions instead.
- **Exception:** Use function expressions only when code must dynamically rebind `this`, or for generators.

```ts
// ✅ Good — named function
function foo() { return 42; }

// ✅ Good — arrow for callbacks
const numbers = ['11', '5'].map((n) => parseInt(n));

// ❌ Bad — function expression
bar(function() { ... });

// ❌ Bad — passing named function directly as callback (unexpected args)
const numbers = ['11', '5', '10'].map(parseInt); // > [11, NaN, 2]
```

### Arrow Functions

- Use **block bodies** `{ }` when the return value is not used (prevents accidental return value leaks).
- Use **concise bodies** (expression) when the return value is actually used.
- The `void` operator can ensure an arrow function returns `undefined` when result is unused.

```ts
// ✅ Good
myPromise.then(v => { console.log(v); });           // Block body — return unused
const doubled = arr.map(v => v * 2);                // Concise — return used
myPromise.then(v => void console.log(v));           // void for explicit undefined

// ❌ Bad
myPromise.then(v => console.log(v)); // Leaks return value
```

### `this` and Binding

- **Do not** use `bind()` when installing event handlers — it creates a temporary reference that can't be uninstalled.
- **Prefer arrow functions** over `f.bind(this)` for capturing `this`.
- Classes **should not** contain properties initialized to arrow functions (except for event handlers needing stable uninstallable references).

```ts
// ✅ Good
class DelayHandler {
  constructor() {
    setTimeout(() => { this.patienceTracker(); }, 5000);
  }
  private patienceTracker() { this.waitedPatiently = true; }
}

// ❌ Bad
document.body.onclick = clickHandler; // `this` is unbound
window.addEventListener('unload', this.listener.bind(this)); // Can't uninstall
```

### Parameters

- Use a **rest parameter** instead of `arguments`. Never name a variable `arguments`.
- Use **spread syntax** instead of `Function.prototype.apply`.
- Give default initializers to optional parameters; initializers must have no side effects.

```ts
function variadic(array: string[], ...numbers: number[]) {}
myFunction(...array, ...iterable);

// ✅ Good
function process(name: string, ctx: string[] = []) {}

// ❌ Bad
let counter = 0;
function newId(index = counter++) {} // Side-effecting initializer
```

---

## 9. Control Structures

### Blocks

Control flow statements (`if`, `else`, `for`, `do`, `while`) **always** use braced blocks, even for single statements.

```ts
// ✅ Good
for (let i = 0; i < x; i++) {
  doSomethingWith(i);
}

// ❌ Bad
for (let i = 0; i < x; i++) doSomethingWith(i);

// Exception: single-line if is allowed
if (x) x.doFoo();
```

### Equality

**Always** use `===` and `!==`. The double-equality operators cause error-prone type coercion.

```ts
// ✅ Good
if (foo === 'bar') { ... }

// ❌ Bad
if (foo == 'bar') { ... } // Type coercion

// Exception: comparing to null (covers both null and undefined)
if (foo == null) { ... }
```

### Switch Statements

- All `switch` statements **must** have a `default` case (placed last).
- Non-empty `case` blocks **must not** fall through — use `break`, `return`, or `throw`.

```ts
// ✅ Good
switch (x) {
  case Y:
    doSomething();
    break;
  default:
    // nothing to do
}
```

### Iteration

Prefer `for...of` for arrays. Use `Object.keys()` / `Object.values()` / `Object.entries()` for objects.

```ts
// ✅ Good
for (const x of someArr) { ... }
for (const [key, value] of Object.entries(someObj)) { ... }

// ❌ Bad
for (const x in someArray) { ... } // x is the INDEX (as string), not the value!
```

### Exception Handling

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

### Type Inference

Rely on TypeScript's type inference for trivially inferred types. Add annotations for complex expressions.

```ts
// ✅ Good — inferred
const x = 15;
const flag = true;

// ✅ Good — annotation adds clarity for complex return
const value: string[] = await rpc.getSomeValue().transform();

// ✅ Good — explicit generic needed for empty collection
const x = new Set<string>();

// ❌ Bad — redundant annotations
const x: boolean = true;
const x: Set<string> = new Set();
```

### Interfaces vs. Type Aliases

**Prefer interfaces** over type aliases for object types.

```ts
// ✅ Good
interface User {
  firstName: string;
  lastName: string;
}

// ❌ Avoid
type User = {
  firstName: string;
  lastName: string;
};
```

### Null & Undefined

- TypeScript supports both `undefined` and `null` — use whichever matches the surrounding API context.
- **Do not** embed `|null` or `|undefined` in type aliases — add them at the point of use.
- **Prefer optional `?` fields** over explicit `| undefined` in type signatures.
- For classes, initialize fields as much as possible; explicitly set optional fields to `undefined`.

```ts
// ✅ Good
type CoffeeResponse = Latte | Americano;
class CoffeeService {
  getLatte(): CoffeeResponse | undefined { ... }
}

interface CoffeeOrder {
  sugarCubes: number;
  milk?: Whole | LowFat;  // optional preferred
}

// ❌ Bad
type CoffeeResponse = Latte | Americano | undefined; // null/undefined in alias
```

### Avoiding `any`

`any` defeats TypeScript's type safety. Prefer alternatives:

| Instead of `any` | Use |
|---|---|
| Unknown external value | `unknown` — forces narrowing before use |
| Known shape | An interface or inline object type |
| Generic behavior | A generic type parameter `<T>` |
| Suppressing errors | `// tslint:disable-next-line:no-any` + a comment explaining why |

```ts
// ✅ Good — unknown forces safe narrowing
const val: unknown = getValue();
if (typeof val === 'string') { console.log(val.toUpperCase()); }

// ❌ Bad — any skips all checks
const danger: any = getValue();
danger.whoops(); // Completely unchecked!
```

### Array Types

Use shorthand syntax for simple types; `Array<T>` for complex types.

```ts
// ✅ Good
let a: string[];
let b: readonly string[];
let e: Array<{n: number, s: string}>;   // Complex — use Array<T>
let f: Array<string | number>;           // Union — use Array<T>

// ❌ Bad
let a: Array<string>;    // Use string[] shorthand
```

### Wrapper Types

**Never** use the uppercase wrapper types as type annotations or constructors.

```ts
// ✅ Good
const s: string = 'hello';
const b: boolean = false;

// ❌ Bad
const s = new String('hello'); // Surprising behavior
const b = new Boolean(false);  // new Boolean(false) === true !
```

### Structural Types

Use interfaces to define structural types. Declare the type explicitly at the symbol's declaration site.

```ts
// ✅ Good
const foo: Foo = { a: 123, b: 'abc' };

// ❌ Bad — errors appear at call site, not declaration
const badFoo = { a: 123, b: 'abc' };
```

---

## 11. Naming Conventions

### Casing Rules by Identifier Type

| Style | Used for |
|---|---|
| `UpperCamelCase` | class, interface, type, enum, decorator, type parameters |
| `lowerCamelCase` | variable, parameter, function, method, property, module alias |
| `CONSTANT_CASE` | global constants, enum values |
| `snake_case` | file names |

### Descriptive Names

Names **must** be descriptive and clear to a new reader.

```ts
// ✅ Good
errorCount          // No abbreviation
dnsConnectionIndex  // Well-known acronym
customerId          // Ubiquitous abbreviation

// ❌ Bad
n                   // Meaningless
nErr                // Ambiguous
cstmrId             // Deletes internal letters
kSecondsPerDay      // Hungarian notation
customerID          // Wrong camelcase of "ID"
```

### Specific Rules

- **Do not** use trailing or leading underscores for private properties or methods.
- **Do not** prefix interfaces with `I` (e.g. `IMyInterface`) — name them for what they represent.
- **Do not** use the `opt_` prefix for optional parameters.
- Treat acronyms as whole words in camelCase: `loadHttpUrl` not `loadHTTPURL`.
- Identifiers **must** only use ASCII letters, digits, underscores (for constants), and rarely `$`.

### Constants

`CONSTANT_CASE` indicates a value is intended not to be changed. It applies only to module-level symbols, static fields of module-level classes, and enum values.

```ts
const UNIT_SUFFIXES = { 'milliseconds': 'ms', 'seconds': 's' };

class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;
}
```

---

## 12. Comments & Documentation

### JSDoc vs. Line Comments

| Use | For |
|---|---|
| `/** JSDoc */` | Documentation a *user* of the code should read |
| `// line comment` | Implementation details only relevant to maintainers |

Multi-line comments **must** use multiple `//` lines — **not** `/* */` block style.

```ts
// ✅ Good
// This is
// a multi-line comment.

// ❌ Bad
/*
 * This should use
 * multiple single-line comments
 */
```

### JSDoc Rules

- Document **all top-level exports** with JSDoc.
- Do **not** redundantly restate the parameter name/type — add information the name doesn't convey.
- Do **not** declare types in `@param`/`@return` blocks — TypeScript handles that.
- Do **not** write `@implements`, `@enum`, `@private`, `@override` — use the TypeScript keywords.
- Write JSDoc **before** decorators, not between the decorator and the class.

```ts
// ✅ Good
/**
 * POSTs the request to start coffee brewing.
 * @param amountLitres The amount to brew. Must fit the pot size!
 */
brew(amountLitres: number, logger: Logger) { ... }

// ✅ Good — JSDoc before decorator
/** Component that prints "bar". */
@Component({ selector: 'foo', template: 'bar' })
export class FooComponent {}

// ❌ Bad — JSDoc between decorator and class
@Component({ selector: 'foo' })
/** Component that prints "bar". */
export class FooComponent {}
```

### Parameter Name Comments

When the method name and argument value don't convey the meaning of the parameter, add an inline `/* paramName= */` comment before the argument.

```ts
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

---

## 13. Disallowed Features

The following are explicitly banned:

| Feature | Reason |
|---|---|
| `var` | Function-scoped; causes subtle bugs. Use `const`/`let`. |
| `eval()` / `Function(...string)` | Dangerous; blocked by Content Security Policies. |
| `with` keyword | Makes code hard to understand; banned in strict mode. |
| `debugger` in production | Must not appear in production code. |
| `const enum` | Use plain `enum` — `const enum` is invisible to JS consumers. |
| Modifying builtin prototypes | Breaks global assumptions; forbidden. |
| `@ts-ignore` / `@ts-expect-error` / `@ts-nocheck` | Suppresses errors rather than fixing them. |
| `namespace Foo { }` | Use ES modules instead. |
| `require()` | Use ES6 `import` syntax. |
| Omitting semicolons | Do not rely on Automatic Semicolon Insertion. |
| `#private` fields | Use TypeScript's `private` keyword instead. |
| `new String()` / `new Boolean()` / `new Number()` | Wrapper objects have surprising behavior. |
| `Object.defineProperty` for accessors | Interferes with property renaming. |
| `for...in` on arrays | Yields indices as strings, not values. |
| Angle-bracket type assertions `<Foo>x` | Use `x as Foo` syntax. |
| Throwing non-`Error` values | No stack trace. Only throw `Error` subclasses. |

---

## Quick Reference Cheatsheet

```ts
// ✅ Variables
const x = 5;
let y = 'mutable';

// ✅ Imports / Exports
import {Foo} from './foo';
import * as bar from './bar';
export class MyClass { }
export const MY_CONST = 42;

// ✅ Classes
class Service {
  private readonly items: string[] = [];
  constructor(private readonly dep: Dep) {}
  get count() { return this.items.length; } // pure getter
}

// ✅ Functions
function compute(a: number, b: number): number { return a + b; }
const doubled = arr.map(n => n * 2);

// ✅ Types
interface User { name: string; age?: number; }
const user: User = { name: 'Alice' };
const val: unknown = getVal(); // unknown over any

// ✅ Control flow
for (const item of list) { ... }
for (const [k, v] of Object.entries(obj)) { ... }
if (foo === 'bar') { ... }
throw new Error('message');

// ✅ Naming
class UserService { }          // UpperCamelCase
const userName = 'alice';      // lowerCamelCase
const MAX_SIZE = 100;          // CONSTANT_CASE
```

---

*For the full specification, see the [[Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)](https://google.github.io/styleguide/tsguide.html).*