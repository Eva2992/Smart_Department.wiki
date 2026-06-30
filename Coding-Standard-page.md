<html><head></head><body><h1>💙 TypeScript Coding Standards</h1>
<p><img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&amp;logo=typescript" alt="TypeScript">
<img src="https://img.shields.io/badge/Inspired%20by-Google%20TypeScript%20Style%20Guide-blue?style=for-the-badge" alt="Google Style Guide"></p>
<blockquote>
<p>A concise GitHub Wiki guide inspired by the Google TypeScript Style Guide using <strong>RFC 2119</strong> terminology.</p>
<p><strong>Must</strong> = Required • <strong>Should</strong> = Recommended • <strong>Avoid</strong> = Discouraged • <strong>May</strong> = Optional</p>
</blockquote>
<hr>
<h1>📑 Table of Contents</h1>
<ol>
<li>🎯 Core Principles</li>
<li>📦 Imports &amp; Exports</li>
<li>🔤 Variables</li>
<li>⚙️ Functions</li>
<li>🏛 Classes &amp; Types</li>
<li>🧩 Arrays &amp; Objects</li>
<li>📐 Type System</li>
<li>📝 Naming</li>
<li>💬 Comments &amp; JSDoc</li>
<li>⚠️ Exception Handling &amp; Type Assertions</li>
<li>📦 Namespace vs. Named Imports</li>
<li>🚫 Disallowed Features</li>
<li>✅ Quick Checklist</li>
</ol>
<pre><code class="language-mermaid">flowchart LR
Readable--&gt;Consistent--&gt;Maintainable--&gt;Reliable
</code></pre>
<hr>
<h1>🎯 Core Principles</h1>
<blockquote>
<p>💡 <strong>Must</strong> write code that is easy to read before trying to make it clever.</p>
</blockquote>

✅ Prefer | ❌ Avoid
-- | --
Readability | Clever tricks
Strong typing | Excessive any
Small modules | Large files
Explicit APIs | Hidden behavior


<hr>
<h1>✅ Quick Checklist</h1>
<ul>
<li>[x] Use <code>const</code> by default</li>
<li>[x] Prefer named imports/exports</li>
<li>[x] Keep functions small</li>
<li>[x] Prefer interfaces over <code>type</code> for object shapes</li>
<li>[x] Avoid <code>any</code></li>
<li>[x] Write JSDoc for exported APIs</li>
<li>[x] Use <code>===</code></li>
<li>[x] Use <code>readonly</code> where possible</li>
<li>[x] Only throw instances of <code>Error</code></li>
<li>[x] Avoid unstated <code>as</code> / <code>!</code> assertions</li>
<li>[x] Run formatter and linter</li>
</ul>
<blockquote>
<p><strong>Reference:</strong> https://google.github.io/styleguide/tsguide.html</p>
</blockquote></body></html>