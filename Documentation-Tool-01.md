# 📘 TypeDoc Documentation

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript)
![TypeDoc](https://img.shields.io/badge/TypeDoc-Documentation-blue?style=for-the-badge)

> **TypeDoc** is the de facto documentation generator for TypeScript. It reads your TypeScript source code and JSDoc comments to generate API documentation.

---

# 📑 Table of Contents

- Overview
- Installation
- How TypeDoc Works
- Project Structure
- JSDoc
- Supported Tags
- Configuration
- CLI
- Examples
- Output
- Themes
- Plugins
- Best Practices
- Troubleshooting

---

# 🚀 Overview

```mermaid
flowchart LR
A[TypeScript Source] --> B[JSDoc Comments]
B --> C[TypeDoc]
C --> D[HTML Docs]
C --> E[JSON Docs]
```

## Features

| Feature | Description |
|---|---|
| API Extraction | Documents exported APIs |
| JSDoc Support | Reads comments |
| HTML Output | Beautiful website |
| JSON Output | Machine-readable docs |
| Markdown Plugin | Wiki generation |

---

# ⚙ Installation

```bash
npm install --save-dev typedoc
```

Verify:

```bash
npx typedoc --version
```

---

# 🧠 How It Works

1. Reads `.ts` files.
2. Parses exported declarations.
3. Reads JSDoc comments.
4. Builds an internal reflection model.
5. Generates HTML or JSON.

---

# 📁 Typical Structure

```text
project/
├── src/
│   ├── index.ts
│   ├── utils.ts
│   └── models.ts
├── package.json
├── tsconfig.json
└── typedoc.json
```

---

# 📝 JSDoc Basics

```ts
/**
 * Adds two numbers.
 * @param a First number.
 * @param b Second number.
 * @returns Sum.
 * @example
 * add(2,3)
 */
export function add(a:number,b:number){
    return a+b;
}
```

## Common Tags

| Tag | Purpose |
|---|---|
| @param | Parameter description |
| @returns | Return value |
| @example | Example usage |
| @remarks | Extra notes |
| @deprecated | Marks deprecated API |
| @throws | Exceptions |
| @see | Related APIs |

---

# ⚙ typedoc.json

```json
{
  "entryPoints":["src/index.ts"],
  "out":"docs",
  "excludePrivate":true,
  "excludeProtected":false,
  "includeVersion":true,
  "readme":"README.md"
}
```

---

# 💻 CLI

```bash
npx typedoc src/index.ts
npx typedoc src --out docs
npx typedoc --json docs.json
```

Useful options:

| Option | Description |
|---|---|
| --out | Output folder |
| --json | JSON output |
| --entryPoints | Entry files |
| --theme | Theme |
| --plugin | Load plugin |
| --excludePrivate | Hide private APIs |

---

# 📦 Output

```
docs/
├── index.html
├── modules.html
├── classes/
├── interfaces/
└── assets/
```

---

# 🎨 Themes

Default theme is included.

Custom themes can override templates and styling.

---

# 🔌 Plugins

Popular plugins:

- typedoc-plugin-markdown
- typedoc-plugin-missing-exports
- typedoc-plugin-coverage

---

# 💡 Best Practices

- ✅ Document every exported API.
- ✅ Include examples.
- ✅ Keep comments concise.
- ✅ Prefer `@remarks` for long explanations.
- ✅ Update docs with code changes.

---

# ❌ Troubleshooting

<details>
<summary>Nothing is generated</summary>

Check the entry point and ensure the project compiles.

</details>

<details>
<summary>Comments missing</summary>

Ensure symbols are exported and JSDoc is attached to them.

</details>

---

# 📊 Workflow

```mermaid
flowchart TD
Write[Write TypeScript] --> Comment[Add JSDoc]
Comment --> Run[Run TypeDoc]
Run --> HTML[Generate HTML]
Run --> JSON[Generate JSON]
```

---

# 🎯 Summary

TypeDoc automatically transforms TypeScript source code and JSDoc comments into professional API documentation. By documenting exported APIs, using meaningful JSDoc tags, and maintaining a `typedoc.json` configuration, teams can generate consistent, searchable documentation with minimal effort.