# TypeDoc Documentation Guide

**Author:** Nirob Mondal

---

## TypeDoc Overview

**TypeDoc** is the industry-standard documentation generator for TypeScript. Unlike traditional JSDoc generators that merely read comments and guess type interfaces, TypeDoc integrates directly with the official TypeScript compiler (`tsc`). 

By analyzing the actual AST (Abstract Syntax Tree), TypeDoc extracts exact types, function signatures, interfaces, and inheritance hierarchies, merging them with your JSDoc comments to generate a professional, interactive API documentation website.

### Key Capabilities
*   **Direct Compiler Integration**: Uses TypeScript's compiler to ensure types in docs are always perfectly synchronized with the source code.
*   **Built-in Client-Side Search**: Generates a fast, search-indexed site out of the box.
*   **Zero Type Duplication**: No need to write type annotations inside JSDoc comments (e.g. `@param {string} name`). TypeDoc extracts them from TypeScript itself.
*   **Flexible Outputs**: Exports to clean HTML pages or raw JSON data.

---

## Installation

### Prerequisites
Before installing TypeDoc, make sure you have:
*   [Node.js](https://nodejs.org/) (v16 or higher recommended)
*   [TypeScript](https://www.typescriptlang.org/) installed in your project

### Installation Command
Install TypeDoc as a development dependency in your project:

```bash
npm install typedoc --save-dev
```

You can verify the installation by checking the version:
```bash
npx typedoc --version
```

---

## Set up & Run

TypeDoc is highly flexible and can be customized via the command line or configuration files.

### 1. Defining Entry Points

TypeDoc requires one or more entry points to parse your TypeScript files.

#### Single Entry Point
If your library has a single export entry point (like `src/index.ts`):
```bash
npx typedoc --entryPoints src/index.ts
```

#### Multiple Entry Points
If you want to document multiple distinct modules or entry files:
```bash
npx typedoc --entryPoints src/index.ts --entryPoints src/utils.ts
```

#### Glob Pattern (Multiple files under a directory)
```bash
npx typedoc --entryPoints "src/**/*.ts"
```

### 2. Configuration (`typedoc.json`)

To avoid long command-line commands, create a `typedoc.json` file in the root of your project:

```json
{
  "entryPoints": ["src/index.ts"],
  "out": "docs",
  "tsconfig": "tsconfig.json",
  "excludePrivate": false,
  "excludeProtected": false,
  "cleanOutputDir": true
}
```

### 3. How to Build/Generate Documentation

You can generate the documentation by running:
```bash
npx typedoc
```

For convenience, add a documentation script to your `package.json`:
```json
{
  "scripts": {
    "build:docs": "typedoc"
  }
}
```
Now, you can build the documentation anytime with:
```bash
npm run build:docs
```

### 4. Watch Mode (Live Rebuild)

For a fast development feedback loop, you can run TypeDoc in watch mode. This will automatically rebuild the documentation website every time you save changes to your TypeScript source files or JSDoc comments.

Run the watch command:
```bash
npx typedoc --watch
```

Or add it to your `package.json` scripts:
```json
{
  "scripts": {
    "build:docs": "typedoc",
    "watch:docs": "typedoc --watch"
  }
}
```
Run it via:
```bash
npm run watch:docs
```

### 5. Viewing the Output
Once the documentation builds successfully, it will create a directory (default: `docs/`). 
*   Simply open the `docs/index.html` file in any web browser to view the generated site.
*   Alternatively, run a local development server to view it:
    ```bash
    npx serve docs
    ```

---

## How to use TypeDoc

TypeDoc reads JSDoc-style comments (which start with `/**` and end with `*/`). 

> [!NOTE]
> Standard comments starting with `//` or `/*` are ignored by TypeDoc.

Below are structured TypeScript examples showing how to document the specific language constructs and JSDoc tags we use in our project.

### 1. Functions & Parameters (`@param`, `@returns`, `@throws`, `@example`)
Use `@param` for inputs, `@returns` (or `@return`) for the output, `@throws` (or `@exception`) for expected errors, and `@example` to demonstrate usage.

```typescript
/**
 * Divides one number by another.
 * 
 * @param dividend - The number to be divided.
 * @param divisor - The number to divide by (cannot be zero).
 * @returns The quotient of the division.
 * @throws {Error} Thrown if the divisor is zero.
 * 
 * @example
 * ```ts
 * const result = divide(10, 2);
 * console.log(result); // Output: 5
 * ```
 */
export function divide(dividend: number, divisor: number): number {
    if (divisor === 0) {
        throw new Error("Divisor cannot be zero.");
    }
    return dividend / divisor;
}
```

### 2. Async Functions
Documenting async functions is identical to normal functions, but TypeDoc automatically detects that the return type is a `Promise`.

```typescript
/**
 * Asynchronously fetches a list of user accounts from the server.
 * 
 * @param role - Filter users by their system access role.
 * @returns A promise resolving to an array of matching user objects.
 */
export async function fetchUsersByRole(role: string): Promise<User[]> {
    const response = await fetch(`/api/users?role=${role}`);
    return response.json();
}
```

### 3. Callback Functions
You can document callback parameters by detailing their parameters inline inside the callback description.

```typescript
/**
 * Processes list items and executes a handler for each element.
 * 
 * @param items - The list of items to process.
 * @param callback - Callback executed for each item.
 *   @param item - The current string item.
 *   @param index - The item's array index.
 *   @returns True to continue, false to break early.
 */
export function processList(
    items: string[],
    callback: (item: string, index: number) => boolean
): void {
    for (let i = 0; i < items.length; i++) {
        if (!callback(items[i], i)) break;
    }
}
```

### 4. Interfaces
Interfaces define the shape of an object. You document the interface itself and each of its properties.

```typescript
/**
 * Configuration options for establishing a database connection.
 */
export interface DatabaseConfig {
    /** The hostname or IP address of the database server. */
    host: string;
    
    /** The connection port number. */
    port: number;
    
    /** Optional database schema name. */
    databaseName?: string;
}
```

### 5. Classes & Visibility (`public`, `private`, `protected`, `abstract`)
TypeDoc natively understands TypeScript's visibility modifiers (`public`, `private`, `protected`) and `abstract` classes.

```typescript
/**
 * Base abstract class representing an API service.
 * 
 * @abstract
 */
export abstract class BaseService {
    /**
     * Unique identifier for the service instance.
     * @protected
     */
    protected serviceId: string;

    constructor(serviceId: string) {
        this.serviceId = serviceId;
    }

    /**
     * Abstract method to perform connection logic.
     * @abstract
     */
    abstract connect(): Promise<void>;
}
```

### 6. Overloads & Overrides (`@override`)
*   **Overloads**: Write JSDoc comments above each overload signature. TypeDoc will group them into a single page and present them clearly.
*   **Overrides**: Use the `@override` tag to explicitly document that a subclass method is overriding a base method.

```typescript
/**
 * Service implementation for database operations.
 */
export class DatabaseService extends BaseService {
    /**
     * Private cache storage for fast lookup.
     * @private
     */
    private cache: Map<string, any> = new Map();

    /**
     * Public flag indicating active service.
     */
    public isActive: boolean = false;

    /**
     * Connects to the database server.
     * @override
     */
    public async connect(): Promise<void> {
        console.log(`Connected: ${this.serviceId}`);
    }

    /**
     * Retrieves a configuration setting by name.
     * @overload
     */
    public getConfig(name: string): string;
    /**
     * Retrieves a configuration setting with a default value.
     * @overload
     */
    public getConfig(name: string, defaultValue: string): string;
    /**
     * Main implementation of getConfig.
     */
    public getConfig(name: string, defaultValue?: string): string {
        return this.cache.get(name) || defaultValue || "";
    }
}
```

### 7. Objects (Type Aliases)
Document object types or type aliases to explain the properties of key-value structures.

```typescript
/**
 * Represents geographical coordinates of a location.
 */
export type LocationCoordinate = {
    /** Latitude coordinate value. */
    latitude: number;
    /** Longitude coordinate value. */
    longitude: number;
};
```

### 8. Enums
Document enums and each of their individual members.

```typescript
/**
 * System access permission levels.
 */
export enum UserPermission {
    /** Full system administration rights. */
    Admin = "ADMIN",
    /** Read and write permissions. */
    Write = "WRITE",
    /** Read-only permissions. */
    Read = "READ"
}
```

### 9. Imports and Modules
Use the `@module` tag to categorize code files, and document how other types or variables are imported or exported.

```typescript
/**
 * @module UserManagement
 * 
 * Provides utility functions for managing user workflows.
 */

import { User } from "./models";

/**
 * Validates a user record configuration.
 * 
 * @param user - The imported User object.
 * @returns True if valid.
 */
export function validateUser(user: User): boolean {
    return user && typeof user.id === "string";
}
```

### 10. Additional Important Tags

To enrich your documentation and improve readability, TypeDoc supports several other standard block and inline tags:

#### A. `@example`
Use `@example` to provide functional code snippets. You can add multiple example blocks under a single symbol.
```typescript
/**
 * Greets a user by name.
 * 
 * @example
 * **Basic Usage:**
 * ```ts
 * greet("Nirob"); // returns "Hello, Nirob!"
 * ```
 */
export function greet(name: string): string {
    return `Hello, ${name}!`;
}
```

#### B. `@deprecated`
Marks a symbol as deprecated, highlighting it visually with a warning banner. It is best practice to suggest an alternative.
```typescript
/**
 * Old connection method.
 * 
 * @deprecated Use {@link DatabaseService.connect} instead. Will be removed in v2.0.0.
 */
export function oldConnect(): void {
    // legacy code
}
```

#### C. `{@link}` (Inline Link)
Creates inline hyperlinks referencing other classes, methods, or external URLs:
*   Link to a class/symbol: `{@link DatabaseService}`
*   Link to a method: `{@link DatabaseService.connect}`
*   Link with custom display text: `{@link DatabaseService | DB Service}`
*   Link to a URL: `{@link https://typedoc.org TypeDoc Official Website}`

#### D. `@remarks`
Splits descriptions. Text before `@remarks` acts as a short summary (shown in summaries/lists), while detailed text goes after it.
```typescript
/**
 * Authenticates a user session.
 * 
 * @remarks
 * This function validates HTTP session cookies, verifies active tokens in Redis, 
 * and refreshes the session expiration timestamp in the background.
 */
export function authenticate(): boolean {
    return true;
}
```

#### E. `@defaultValue`
Documents the default values of parameters or interface options.
```typescript
export interface AppSettings {
    /**
     * Application visual theme mode.
     * @defaultValue `"dark"`
     */
    theme?: "light" | "dark";
}
```

---

## Output

When you compile TypeDoc, the generated output in your `docs/` folder contains a complete website structure:

```text
docs/
├── index.html          # Documentation home page (displays your project README.md)
├── modules.html        # Lists all modules/namespaces and entry points
├── classes/            # Subfolder containing individual documentation for each Class
├── interfaces/         # Subfolder containing documentation for Interfaces
├── types/              # Subfolder containing documented Type Aliases
├── enums/              # Subfolder containing documented Enums
└── assets/             # CSS, JavaScript, and search index files
```

### Generated Site Features
1.  **Fully Searchable**: TypeDoc compiles a client-side search index, allowing visitors to search functions, classes, and parameters immediately.
2.  **Navigation Panel**: Left-hand sidebar containing quick links to modules and namespaces.
3.  **Type Relationships**: Automatically shows class inheritance trees and interface implementation graphs.
4.  **Source Code Linking**: Can link directly to lines in your GitHub repository.

---

## Advantages

*   **Source of Truth (Single Definition)**: Types are read directly from TypeScript code. If a type updates in the code, it automatically updates in the docs.
*   **Reduced Documentation Overhead**: Eliminates JSDoc type annotations. Write clean, readable comments describing *what* code does, not *how* it is typed.
*   **High Performance Search**: The generated site features zero-latency search capability.
*   **Rich Ecosystem**: Supports themes and plugins. For instance, `typedoc-plugin-markdown` allows outputting markdown files instead of HTML, which is perfect for Wikis and GitBook integrations.
*   **Cross-Reference Generation**: TypeDoc automatically hyperlinks custom type names used in parameter lists back to their declaration pages.

---

## Disadvantages

*   **Compilation Build Step Required**: Documentation must be regenerated on source code changes to keep it in sync.
*   **Parsing Overhead**: On huge codebases, generating docs can take time since TypeDoc compiles the code using the TypeScript Compiler.
*   **Strict Compiler Dependencies**: Code must be compiling cleanly. Any TypeScript compilation error in your code can halt or break the TypeDoc documentation build.
*   **Private/Internal Visibility Limitation**: By default, it requires configuration tweaks (`"excludePrivate": false`) to document internal/private elements if your team needs to generate documentation for private internal helper functions.

---

## Official Reference

For the complete configuration manual, advanced guides, and custom themes:
 **[Official TypeDoc Documentation Website](https://typedoc.org/index.html)**