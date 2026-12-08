# 2. Authentication with ASP.NET Core Identity and JWT

## Status
Accepted (2026-12-08)

## Context
SaaS Portal has a React SPA hosted on Netlify and a .NET 10 API hosted on Azure Container Apps. They run on different domains. Users sign up with email and password. Sprint 2 adds multi-tenancy, so the API must know which user (and later which tenant) is calling on every request.

Options considered:
1. **ASP.NET Core Identity + our own JWT access tokens and refresh tokens.**
2. **`MapIdentityApi` with cookies or its built-in bearer tokens.** Least code, but the bearer tokens are not standard JWTs, and cookies across different domains need extra CORS and SameSite setup.
3. **A full OIDC server (for example OpenIddict).** Standards-based, but much more to build and operate than this project needs in sprint 1.

Azure AD B2C is not an option because it is no longer sold to new customers.

## Decision
- Use ASP.NET Core Identity (with EF Core) for users, password hashing, password rules and lockout.
- The API issues its own short-lived JWT access tokens (15 minutes), signed with HMAC-SHA256. The signing key comes from configuration (user secrets locally, Azure Key Vault in Azure) and is never committed.
- The API issues long-lived refresh tokens (7 days). Only a hash of each refresh token is stored in the database. A refresh token is rotated on every use and can be revoked.
- The SPA sends the access token in the `Authorization: Bearer` header. The refresh token is kept out of `localStorage`.
- Endpoints: `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, plus a protected `GET /me`.
- Token claims: `sub` (user id) and `email`. A `tenant_id` claim is added in sprint 2.

## Consequences
- Standard JWTs work across domains and are easy to test and inspect.
- We write and test the token and refresh logic ourselves, so it must be covered by unit and integration tests.
- Signing key rotation and token revocation are our responsibility.
- If we later need single sign-on or third-party clients, we can move to an OIDC server in a new ADR without changing how users are stored.
