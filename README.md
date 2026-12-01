# SaaS Portal

Multi-tenant invoicing and quoting portal for freelancers and small businesses, built with .NET 10, React and TypeScript.
Portfolio project that shows a modern way of working: trunk-based development, PRs with CI gates, ADRs, tests and infrastructure as code.

> Status: sprint 0 (foundation) done. Live demo, screenshots and architecture diagram are added as the project grows.

## Tech stack

| Area | Choice |
| --- | --- |
| Backend | ASP.NET Core (.NET 10 LTS), EF Core 10 |
| Frontend | React + TypeScript, MUI (planned) |
| Auth | ASP.NET Core Identity + JWT/OIDC (planned) |
| Tests | xUnit v3, WebApplicationFactory, Testcontainers and Playwright (planned) |
| CI | GitHub Actions: format check, build, test, Docker build, CodeQL |
| Hosting | Azure Container Apps, Azure SQL, Netlify (planned) |

## Run locally

Requirements: [.NET SDK 10.0.404 or later 10.0.4xx](https://dotnet.microsoft.com/download/dotnet/10.0) (pinned in `global.json`) and Docker (optional).

```bash
dotnet restore
dotnet test
dotnet run --project src/SaasPortal.Api
# http://localhost:5080/health
```

With Docker:

```bash
docker build -f src/SaasPortal.Api/Dockerfile -t saas-portal-api .
docker run --rm -p 8080:8080 saas-portal-api
# http://localhost:8080/health
```

Check formatting before you push (CI runs the same check):

```bash
dotnet format --verify-no-changes
```

## Repository structure

```text
src/SaasPortal.Api/         ASP.NET Core API
tests/SaasPortal.Api.Tests/ xUnit tests
docs/adr/                   Architecture Decision Records
docs/sprints/  docs/retros/ Sprint log and retrospectives
docs/design/                Theme, wireframes, accessibility
docs/status.md              Status log
.github/                    CI, CodeQL, Dependabot, PR and issue templates
```

## Way of working

- Trunk-based development: short-lived branches (`feat/`, `fix/`, `docs/`, `chore/`, `ci/`), squash-merge into a protected `main`.
- Every change goes through a PR with the template, and CI must be green before merge.
- Commits and PR titles follow [Conventional Commits](https://www.conventionalcommits.org/).
- Decisions are recorded as ADRs in [`docs/adr`](docs/adr).

## License

[MIT](LICENSE)
