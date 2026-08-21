This page documents which testing tools we use and why, for both the Express.js backend and the React frontend.
 
## Unit Testing
 
**Tool: Vitest**
 
| Option | Why / why not |
|---|---|
| **Vitest** ✅ | Native TypeScript support, no extra config. Fast (Vite-powered). Jest-compatible API, so it's easy to learn and easy to find examples for. |
| Jest | Mature and widely used, but slower and needs extra setup to play nicely with TypeScript/ESM in our stack. |
| Mocha + Chai | Flexible, but no built-in mocking/assertions — we'd have to wire up more pieces ourselves. |
 
**Decision:** Vitest, for both backend and frontend unit tests. One runner for the whole codebase keeps config and CI simple.
 
## Integration Testing
 
We want integration tests to check that real pieces work together (API route → controller → Prisma → PostgreSQL, or a React component → user interaction → UI update) — without pulling in a heavy, separate test framework.
 
| Option | Why / why not |
|---|---|
| **Vitest + Supertest** (backend) ✅ | Reuses the same Vitest runner. Supertest just sends real HTTP requests to our Express app and checks the response — no browser, no extra infrastructure. |
| **Vitest + React Testing Library** (frontend) ✅ | Also reuses Vitest. RTL renders components and simulates real user interaction (clicks, typing), which is enough to catch integration bugs between components. |
| Postman | Fine for manual API poking, but lives outside the codebase — harder to version and run automatically in CI. |
 
**Decision:** Keep it simple — no separate integration framework.
- **Backend:** Vitest + Supertest, run against a dedicated test PostgreSQL database (reset between test runs).
- **Frontend:** Vitest + React Testing Library, same test files/runner as unit tests, just testing components together instead of in isolation.
## Summary
 
| Layer | Unit Testing | Integration Testing |
|---|---|---|
| Backend (Express + Prisma) | Vitest | Vitest + Supertest (test DB) |
| Frontend (React) | Vitest | Vitest + React Testing Library |
