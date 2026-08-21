This page documents which CI tool we use to automatically check code on every push/PR, and why.
 
## Options Considered
 
| Option | Why / why not |
|---|---|
| **GitHub Actions** ✅ | Lives right in the GitHub repo — workflow files are just YAML in `.github/workflows/`, nothing extra to sign up for. Free minutes are generous for student/public repos. Marketplace has ready-made actions for Node.js setup and spinning up a PostgreSQL container, which fits our stack directly. |
| GitLab CI | Solid tool, but only makes sense if the repo is hosted on GitLab — we'd be adding a second platform for no real benefit. |
| Jenkins | Extremely configurable, but self-hosted — someone has to set up and maintain a server. Way more overhead than a student project needs. |
 
**Decision:** GitHub Actions — it's free, requires no separate infrastructure, and keeps CI config versioned alongside the code it's testing.
 
## What CI Checks
 
On every push and pull request, the pipeline runs:
 
1. **Install dependencies** (`npm ci`)
2. **Format check** — Prettier, to catch un-formatted code
3. **Type check** — `tsc --noEmit`, since the codebase is TypeScript strict mode
4. **Tests** — Vitest (unit tests, plus backend integration tests via Supertest against a PostgreSQL service container spun up in the workflow)
If any step fails, the PR is blocked from merging until it's fixed.
 