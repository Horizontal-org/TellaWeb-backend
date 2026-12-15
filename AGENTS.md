# AGENTS.md

Context for AI tools (code review, coding assistants) working on TellaWeb-backend.

## Stack
- NestJS 11 on Express, TypeScript 5.9, TypeORM 1.x with MySQL, Bull/Redis queues.
- `@nestjs/throttler` v6: `ttl` is in **milliseconds** (`ttl: 60_000` = 60 seconds).
- Auth: Passport JWT (`@nestjs/jwt`), TOTP 2FA via `otplib`, recovery keys.
- Permissions: role guards plus CASL (`src/casl`) for user-profile rules.

## Layout
- Feature modules in `src/modules/<module>/`: `controllers/` → `applications/` → `services/` → `handlers/`, with `domain/` (entities, enums), `dto/`, `interfaces/` and `exceptions/`.
- Dependencies are injected through interface tokens (`@Inject(TYPES.services.IXxx)`), wired in each module's `*.providers.ts`.
- Global middleware, pipes and filters live in `src/app.setup.ts`, shared by `main.ts` and the e2e tests.
- Migrations: `src/migrations`, run with `npm run typeorm:run`.

## Security model
- Roles (`RolesUser`): `admin`, `editor`, `viewer`, `reporter`. Admins bypass project/report access checks.
- Reporters are mobile users: web, OTP and recovery-key logins reject them.
- JWT types (`JwtTypes`): `web`, `mobile`, `all`, and `mfa`. An `mfa` token only proves the password step of a 2FA login; it is never a session. `/otp/login` and the recovery-key login verify it with `verifyMfaTokenService` before checking the code.
- `MfaThrottlerGuard` counts 2FA attempts per user (from a verified `mfa` token, checking its `type`). Anything else falls back to per-IP tracking.
- `ReportAccessGuard` / `ProjectAccessGuard`: non-admins only reach reports/projects of projects they are members of. A missing report also fails, so a 403 doesn't reveal that it exists.
- File downloads (`getFilePathFromBucket`) only serve file names listed in that report's own storage folder, so a `fileId` can't point outside it. `test/path-traversal.e2e-spec.ts` covers this.

## Deliberate decisions (don't flag these)
- `trust proxy` is set to `1` because the app runs behind exactly one nginx hop. Express then takes the rightmost `X-Forwarded-For` entry (the one nginx adds), so client-supplied values are ignored.
- `streamToBuffer` doesn't destroy the stream when the size limit is exceeded: destroying it would prevent the 413 response from being sent.
- `/tools` (dev upload page) is only served when `NODE_ENV !== 'production'`.
- `console.log` in error handlers is the current logging approach.

## Tests
- Unit tests next to the code: `src/**/*.spec.ts`, run with `npm test`.
- E2E tests in `test/`, against real MySQL and Redis (see `test/README.md`). They cover auth flows, per-role permissions, uploads/downloads, backups and path traversal.
- New endpoints or permission changes should come with an e2e test.

## Review focus
A review of an open PR answers two questions, and only these:

1. **Does it break anything?** Bugs and regressions: wrong logic, crashes or unhandled errors on a request path, changed behaviour or response shapes the web and mobile apps rely on, migrations that lose or corrupt data, broken permissions for an existing role.
2. **Does it add a security problem?** New or changed routes without the right role/project/report checks, auth and token handling (JWT types, 2FA, refresh tokens), file paths and uploads, injection, secrets in code, data leaked in responses, errors or logs.

For each finding, say what breaks or what an attacker could do, and when. Don't comment on style, naming, formatting, refactoring or performance unless it breaks something. An empty review is a good answer when nothing is broken or insecure.
