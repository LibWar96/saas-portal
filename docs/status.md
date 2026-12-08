# Status log

Updated at the end of every work session. Paste the latest entry into a new chat to continue.

## 2026-12-08: Sprint 1, foundation and sign-in

### Current sprint and goal
Sprint 1: a user can register, sign in and call a protected API with a token, and the app has an MUI theme with light and dark mode.

### Done since last time
- ADR 0002: ASP.NET Core Identity + own JWT access tokens (15 min) and rotating refresh tokens (7 days) (#10)
- Issue #4 (Register an account) is Ready
- Design: `docs/design/theme.md` with a WCAG AA checked palette for light and dark mode, Inter, 8 px spacing and radius, MUI v9 (#11)
- Design: low-fidelity wireframes for sign in, register and the dashboard shell (#12)
- Dependabot: xunit.v3 4.0.3 to 4.0.4 (#9)

### In progress and next steps
- Create the remaining sprint 1 stories: sign in (JWT), refresh and sign out, `GET /me`, React app shell with theme, sign-in and register pages, frontend CI job
- Implement #4 Register an account
- Still open from sprint 0: secret scanning and push protection, GitHub Projects board

### Decisions (and why)
- Identity + own JWT instead of `MapIdentityApi` (its tokens are not JWTs, and cookies are awkward across Netlify and Azure domains) or an OIDC server (too much for sprint 1)
- `warning.main` `#A15C00` and `info.main` `#0270B0` instead of MUI defaults, which fail 4.5:1 contrast on the light background
- Squash-merge in the GitHub web UI so commits on `main` are signed and verified

### Open questions and risks
- Learning mini-exercises are paused until the owner resumes them
- Azure costs: budget alerts before the first deploy

### Links
- Repo: https://github.com/LibWar96/saas-portal
- Board: not created yet
- Live environments: none yet

## 2026-12-01: Week 1, shared foundation

### Current sprint and goal
Sprint 0 (week 1, 1–7 Dec): shared foundation. Goal: a repo where every change goes through a PR with green CI, ready for the first feature code.

### Done since last time
- Public repo with MIT license and `.gitignore`
- Ruleset `protect-main`: PR required, squash only, no force push or deletion, CI `Backend (build, format, test)` must pass
- Docs structure with templates (`docs/adr`, `sprints`, `retros`, `design`, `status.md`)
- ADR 0001: trunk-based development and protected main
- PR template and issue forms (story with acceptance criteria and size, bug, chore)
- `.editorconfig` and `.gitattributes`
- .NET 10 skeleton: `SaasPortal.Api` (`/health`) and xUnit v3 test project, SDK pinned to 10.0.404
- CI: format check, build, test, Docker build and smoke test
- Dependabot (NuGet and GitHub Actions, weekly) and Dependabot security updates
- CodeQL (C# and GitHub Actions)
- First user story: #4 Register an account

### In progress and next steps
- Turn on secret scanning and push protection (Settings)
- Create the GitHub Projects board (Backlog, Ready, In progress, In review, Done)
- Sprint 1 planning: foundation and sign-in (Identity + JWT). Write ADR 0002 for authentication so #4 becomes Ready.
- Design sprint before frontend work: wireframes, MUI theme, `docs/design/theme.md`

### Decisions (and why)
- Repo is public: branch protection, secret scanning and CodeQL are free only for public repos on the free plan
- Everything in the repo is in English; chat in Swedish
- Squash-merge only: one commit per PR keeps `main` readable
- xUnit v3 on Microsoft Testing Platform (`global.json` test runner), no FluentAssertions
- No Claude attribution in commits or PRs; commits use the owner's GitHub noreply address

### Open questions and risks
- Frontend CI job is added when the React app exists
- Azure costs: everything must fit free tiers; budget alerts before the first deploy

### Links
- Repo: https://github.com/LibWar96/saas-portal
- Board: not created yet
- Live environments: none yet
