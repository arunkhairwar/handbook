# Backend

The SiteKhata REST API lives in a **separate git repository** at `../backend` (sibling of this `app/` folder):

```
sitekhata/
  app/        ← this repo (Expo / React Native)
  backend/    ← REST API (Express 5 + Prisma 7 + PostgreSQL)
```

> **Authoritative backend docs live in the backend repo:** `../backend/CLAUDE.md` → `../backend/docs/README.md` (ARCHITECTURE, API_REFERENCE, DATA_MODEL, BUSINESS_LOGIC, CONVENTIONS, DECISIONS, KNOWN_ISSUES). This file is a summary for app developers. If the two disagree, the backend docs (and code) win.

Changes to the API contract usually need edits in **both** repos. See `docs/API_CONTRACT.md` for the endpoint-by-endpoint contract and the known mismatches.

---

## Tech Stack

| Concern | Technology |
|---|---|
| Runtime | Node.js, ESM (`"type": "module"`), TypeScript (`module: NodeNext`) |
| HTTP | Express 5 (async handler errors reach the error middleware without `try/catch`) |
| Database | PostgreSQL via Prisma 7 + `@prisma/adapter-pg` (`pg` pool) |
| Validation | Zod 4 (`validate` / `validateQuery` middleware) |
| Auth | JWT (`jsonwebtoken`), 7-day access token, OTP login (no passwords) |
| Phone validation | `libphonenumber-js` (any country code) |
| Logging | `pino` + `pino-pretty`; daily error files in `backend/logs/` |
| Security | `helmet`, `cors()` (open) |

## Commands (run inside `../backend`)

| Command | Purpose |
|---|---|
| `npm run dev` | Start with `tsx watch src/server.ts` |
| `npm run build` / `npm start` | Compile to `dist/` / run compiled |
| `npm run db:migrate` | `prisma migrate dev` (create + apply migration) |
| `npm run db:push` / `db:pull` | Push schema without migration / introspect |
| `npx prisma generate` | Regenerate the client into `src/prisma-generated-output/` |

There are no tests in either repo.

## Environment (`backend/.env`, validated by `src/config/env.ts`)

| Var | Required | Notes |
|---|---|---|
| `DATABASE_URL` | yes | PostgreSQL connection string |
| `ACCESS_TOKEN_SECRET` | yes | JWT signing secret |
| `FRONTEND_URL` | yes | Must be a URL. **Missing from `.env.example`**; the server exits at startup if it's unset |
| `PORT` | no | Default `3000` |
| `NODE_ENV` | no | `development` \| `production` \| `test` |
| `LOG_LEVEL` | no | Default `info` |

The app reaches it through `EXPO_PUBLIC_API_URL` (e.g. `http://<LAN-IP>:3000`); the app appends `/api/v1`.

---

## Directory Layout

```
backend/
  prisma/
    base.prisma               ← generator + datasource
    models/<domain>/*.prisma  ← multi-file schema, one model per file
    migrations/
  prisma.config.ts            ← schema folder = prisma/
  src/
    server.ts                 ← boot: env log, DB connect, listen, graceful shutdown
    app.ts                    ← middleware chain + /api/health
    index.routes.ts           ← mounts every module under /api/v1
    container.ts              ← manual DI: builds repositories → services → controllers
    config/                   ← env.ts (Zod-validated env), database.config.ts (PrismaClient)
    middleware/               ← authenticate, validate/validateQuery, error handler, logger, 404
    common/
      enums/                  ← HttpStatus, ErrorCode
      schemas/                ← shared Zod: mobile, name, address, text, password
      utils/                  ← ApiError, ApiResponse, generateJwt, generateOtp, messages
    lib/logger.ts
    modules/<domain>/         ← one folder per feature (see below)
    prisma-generated-output/  ← GENERATED Prisma client. Never edit by hand.
```

## Module Anatomy (layered, class-based)

Each `src/modules/<domain>/` follows the same layers. `sites/` is the cleanest reference:

| File | Responsibility |
|---|---|
| `<domain>.route.ts` | `create<Domain>Routes(controller)` → Express `Router`, attaches `validate(schema)` / `validateQuery(schema)` |
| `<domain>.controller.ts` | Reads `req.user`, `req.body`, `req.params`; calls service; shapes the HTTP response |
| `services/<domain>.service.ts` | Business logic; calls the validation service first, then the repository |
| `services/<domain>-validation.service.ts` | Existence/ownership/state checks; throws `ApiError` |
| `<domain>.repository.ts` | The only layer that touches Prisma |
| `<domain>.select.ts` | Reusable Prisma `select` objects (`satisfies Prisma.XSelect`) that define the response shape |
| `schemas/*.schema.ts` | Zod request schemas + inferred `FormData` types |
| `index.ts` | Barrel exports |

Wiring a new module = add classes to `container.ts`, then mount the router in `index.routes.ts`.

### Modules

| Module | Mount | Notes |
|---|---|---|
| `auth` | `/auth` | Register, send-otp, verify-otp, login (all public) |
| `users` | `/users` | `GET/PATCH /me`; profile has `availableForWork` + address |
| `clients` | `/clients` | Owned by `createdById`; `(mobile, createdById)` unique |
| `sites` | `/sites` | Owned by `createdById`; must reference a client the user owns |
| `workers` | `/workers` | A "worker" is any `User` with `profile.availableForWork = true` |
| `workforce` | `/workforces` | One workforce per user (403 on second create) |
| `workforce-request` | `/workforce-requests` | Invite flow: PENDING → ACCEPTED / REJECTED, or cancelled (deleted) |
| `workforce-worker` | `/workforce-workers`, `/workforces/:id/workers` | Membership rows (role, wage) |

---

## Request Pipeline (`src/app.ts`)

```
requestLogger → helmet → cors → express.json/urlencoded
  → GET /api/health (public; checks DB)
  → authenticate (global; skips PUBLIC_ROUTES)
  → /api/v1 router (validate → controller → service → validation service → repository → Prisma)
  → notFoundHandler → globalErrorHandler
```

### Authentication
- `authenticate` runs on **every** route. Public routes are listed in `PUBLIC_ROUTES` in `src/middleware/authenticate-middleware.ts`. Add new public endpoints there.
- Token comes from the `Authorization: Bearer <jwt>` header (or an `accessToken` cookie, which nothing currently sets).
- JWT payload is `{ userId }`. The middleware loads the user and sets `req.user`. Controllers read `(req.user as UserBase).id`.
- No refresh tokens. Tokens expire after 7 days, then the app gets a 401 and logs the user out.

### OTP flow
- `register` creates the user + `UserSecurity` with a 6-digit OTP (10-min expiry). The OTP is **only logged** (no SMS provider yet).
- `send-otp` regenerates the OTP for an existing user.
- `login` = verify OTP + issue JWT. Response: `data.tokens` (string) and an `Authorization` header.
- ⚠️ A **bypass OTP** is accepted for any user: `DDYYYY` (today's day-of-month, zero-padded, plus the 4-digit year), from `getByPassOTP()` in `src/common/utils/generateOtp.ts`. It's handy for local testing, but it is a security hole that must be removed or gated before production.

### Validation
- `validate(schema)` parses `req.body`; `validateQuery(schema)` parses `req.query`. Failure → **422** `VALIDATION_ERROR` with `error.details: [{ field, message }]`.
- Zod objects **strip unknown keys** by default. A field the app sends that the schema doesn't declare is silently dropped.

### Errors
Throw `new ApiError(HttpStatus.X, "message", ErrorCode.X, details?)` from any layer. `globalErrorHandler` also maps:
- `ZodError` → 400, `SyntaxError` (bad JSON) → 400
- Prisma `P2002` (unique) → 409 `CONFLICT`; other known Prisma errors → 400

Error body:
```json
{ "success": false, "statusCode": 404, "message": "Site not found",
  "error": { "code": "NOT_FOUND", "details": [] } }
```

### Success responses (not uniform; see API_CONTRACT.md)
- `new ApiResponse(status, message, data)` → `{ statusCode, success, message, data }` (auth, sites, clients create)
- Cursor lists → `{ success, message, data: [], meta: { pagination: { nextCursor, hasNextPage } } }` (sites, clients, workers search)
- Workforce* controllers → `{ status, message, data }`, with **no `success` field**

### Cursor pagination (repositories)
Query `limit` (default 10), `cursor` (an id), `q` (search). Repos fetch `limit + 1`, order by `id asc` (ULIDs, so roughly creation order), and return `{ results, nextCursor, hasNextPage }`.

---

## Data Model (`prisma/models/`)

All ids are **ULID** strings (`@default(ulid())`). Request schemas validate ids with `z.ulid()`.

```
User ─┬─ UserSecurity (otp, otpExpiry, isVerified)          1:1
      ├─ UserProfile (availableForWork) ── Address           1:1:1
      ├─ Client[]        (createdBy)
      ├─ Site[]          (createdBy)
      ├─ WorkForce[]     (createdBy; business rule: max 1)
      ├─ WorkforceWorker[]  (membership as worker)
      └─ WorkforceRequest[] as sender / as receiver

Client ── Site[]
Site ── SiteProfile ── SiteAddress                            1:1:1
WorkForce ─┬─ WorkforceWorker[] (role: WorkerRoleEnum, wage: Int)
           └─ WorkforceRequest[] (status: PENDING | ACCEPTED | REJECTED, rejectionReason)
```

- `User` unique on `(mobile, countryCode)`. `mobile` is stored **without** the country code.
- `WorkerRoleEnum`: HELPER, MISTRI, ELECTRICIAN, PLUMBER, PAINTER, CARPENTER, COOLY.
- Address columns (both `Address` and `SiteAddress`): `addressLine1, addressLine2, city, state, pincode, country`.
- Accepting a request runs a transaction: request → ACCEPTED and a `WorkforceWorker` row created (default role HELPER, wage 0).
- There are **no payment / attendance models yet**. The app's Payments tab and financial widgets have no backend.

---

## Backend Conventions (`backend/doc/naming-convenstion.sh`)

| Item | Convention |
|---|---|
| Folders / files | kebab-case |
| Variables / functions | camelCase |
| Classes | PascalCase |
| Constants | UPPER_SNAKE_CASE |
| DB tables | snake_case (`@@map`) |
| Prisma models | PascalCase |
| API routes | kebab-case |

Other rules seen in the code:
- Imports use the `@/` alias (→ `src/`) and **must end in `.js`** (NodeNext ESM).
- Controller methods are arrow-function class properties (so `this` survives being passed to the router).
- Ownership is enforced by filtering on `createdById: req.user.id` in repositories/validation services.
- Some existing file and class names contain typos (`workfroce.prisma`, `WorkFroceRepository`, `workforce-reqeust.select.ts`, `globaError-handler`). Leave them as they are unless asked to rename.

## Known Backend Gaps
- No update/delete routes for clients or sites, and no `GET /clients/:id`.
- `POST /workforce-workers` has no `validate()` and no ownership check (the service does check that the workforce exists and the worker isn't a duplicate).
- `GET /sites/:id` does not check that the site belongs to the caller.
- The site/user address schema (`common/schemas/text-schema.ts → addressSchema`) uses `street` instead of `addressLine1/2`. See API_CONTRACT.md.
- No SMS provider (OTP only logged), no refresh tokens, no tests.
