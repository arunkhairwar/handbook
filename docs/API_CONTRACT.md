# API Contract (App ↔ Backend)

Endpoint-by-endpoint map between `src/api/endpoints.ts` (app) and `../backend/src/modules/*/*.route.ts` (backend).
The backend's own reference is authoritative: `../backend/docs/API_REFERENCE.md`. Known backend bugs are listed in `../backend/docs/KNOWN_ISSUES.md`.
Base URL: `${EXPO_PUBLIC_API_URL}/api/v1`. Every route except auth needs `Authorization: Bearer <jwt>`.

**Before calling an endpoint from the app, confirm that it exists in the backend route file.** The app's `ENDPOINTS` object lists some routes the backend does not implement.

Last verified against both repos: 2026-12-05.

---

## Endpoints

| Method & Path | Backend | App service method | Request body / query | Response `data` |
|---|---|---|---|---|
| `POST /auth/register` | ✅ public | `authService.register` | `{ firstName, middleName?, lastName, countryCode, mobile }` | created user |
| `POST /auth/send-otp` | ✅ public | `authService.sendOtp` | `{ countryCode, mobile }` | masked message string |
| `POST /auth/verify-otp` | ✅ public | — (in `ENDPOINTS`, unused) | `{ countryCode, mobile, otp }` | `true` |
| `POST /auth/login` | ✅ public | `authService.login` | `{ countryCode, mobile, otp }` | `{ tokens: "<jwt>" }` |
| `GET /users/me` | ✅ | `authService.getUserProfile` | — | user + `profile { availableForWork, address }` |
| `PATCH /users/me` | ✅ | `userService.updateProfile`, `updateWorkAvailability` | `{ firstName?, middleName?, lastName?, availableForWork?, address? }` | updated user |
| `POST /clients` | ✅ | `clientService.createClient` | `{ name, mobile }` | client |
| `GET /clients` | ✅ cursor | `clientService.getAllClients` | `?limit&cursor&q` | `Client[]` + `meta.pagination` |
| `GET /clients/:id` | ❌ **missing** | `clientService.getClientById` | — | — |
| `PUT /clients/:id` | ❌ **missing** | `clientService.updateClient` | — | — |
| `DELETE /clients/:id` | ❌ **missing** | `clientService.deleteClient` | — | — |
| `POST /sites` | ✅ | `siteService.createSite` | `{ name, clientId(ulid), estimatedBudget?, startDate?, expectedEndDate?, address? }` | site |
| `GET /sites` | ✅ cursor | `siteService.getAllSites` | `?limit&cursor&q` | `Site[]` (with `client.name`) + `meta.pagination` |
| `GET /sites/:id` | ✅ | `siteService.getSiteById` | — | site + `profile.address` |
| `PATCH/PUT /sites/:id` | ❌ **missing** | `siteService.updateSite` | — | — |
| `DELETE /sites/:id` | ❌ **missing** | `siteService.deleteSite` | — | — |
| `GET /workers/search` | ✅ cursor | `workerService.searchWorker` | `?q&mobile&name&address&limit&cursor` | users with `availableForWork=true`, excluding the caller; each includes `workforceStatus` (the status of the caller's latest request to them, or `null`). The app doesn't read it yet |
| `GET /workers/:id` | ✅ | `useGetWorkerById` | — | user full profile |
| `POST /workforces` | ✅ | `workforceService.createWorkforce` | `{ name?, maxMemberCount? }` | workforce (403 if one already exists) |
| `GET /workforces` | ✅ | `workforceService.getMyWorkforce` | — | **single** workforce object, or `undefined` |
| `GET /workforces/:workforceId/workers` | ✅ | `workforceService.getWorkforceWorkers` | — | `WorkforceWorker[]` |
| `POST /workforce-workers` | ✅ (no Zod / no ownership check) | — | `{ role, wage, workforceId, userId }` | workforce worker |
| `POST /workforce-requests` | ✅ | `workforceRequestService.sendRequest` | `{ receiverId(ulid), workforceId(ulid) }` | request |
| `PATCH /workforce-requests` | ✅ | `workforceRequestService.updateRequestStatus` | `{ requestId, status: ACCEPTED\|REJECTED, reason? }` | request. Receiver only, and only while PENDING |
| `DELETE /workforce-requests/:requestId` | ✅ | `workforceRequestService.cancelRequest` | — | deleted request. Sender only, and only while PENDING |
| `GET /workforce-requests/outgoing` | ✅ (not paginated) | `getSentRequests` | — | `WorkforceRequest[]` with `receiver` |
| `GET /workforce-requests/incoming` | ✅ (not paginated) | `getIncomingRequests` | — | `WorkforceRequest[]` with `receiver` only (same select as outgoing, so **no `sender`/`workforce`**) |
| `GET /api/health` | ✅ (outside `/api/v1`) | — | — | `{ status, db, timestamp }` |

---

## Envelopes

**Success** (three shapes exist; read `response.data.data` for the payload in every case):
```ts
{ statusCode, success, message, data }                       // ApiResponse class: auth, sites, client create
{ success, message, data: T[], meta: { pagination } }        // cursor lists → CursorPaginatedResponse<T>
{ status, message, data }                                    // workforce, workforce-request, workforce-worker (no `success`)
```

**Error:**
```ts
{ success: false, statusCode, message, error: { code: ErrorCode, details: any[] } }
```
The app's axios interceptor turns this into `ApiError { message, statusCode, ... }`, and `message` drives the global error toast.

---

## Known Mismatches (check these before touching related code)

1. **Address field names.** The app sends `addressLine1, addressLine2, city, state, pincode, country`. The backend `addressSchema` declares `street, city, state, country, pincode`, so Zod strips `addressLine1`/`addressLine2`.
   - Users: the repository maps `street → addressLine1`, so line 1 and line 2 sent by the app are lost.
   - Sites: the repository spreads `...formData.address` into `SiteAddress`. If the app sent `street`, Prisma would reject it.
   - Fix it in both places together: backend schema and app schema.
2. **Client/site update & delete** are defined in app services/hooks (`useUpdateSite`, `useDeleteSite`, `clientService.updateClient` using `PUT`) but have **no backend route**. Calls return 404.
3. **Phone format.** The app hardcodes `countryCode: "+91"` and validates `[6-9]\d{9}`. The backend accepts any country through libphonenumber. `mobile` is always sent without the prefix.
4. **Error details location.** The backend puts field errors in `error.details`. The app's interceptor reads `response.data.details` (top level), so field-level details are currently dropped.
5. **`workforce.atom.ts` comment** says it avoids a missing `GET /workforces/mine`. `GET /workforces` exists and is used by `useMyWorkforce`.
6. **Payments / financial summary / attendance** UI has no backend models or endpoints yet.
7. **Incoming requests lack sender.** `findManyByReceiver` uses `WF_REQ_SELECT`, which selects `receiver` (the caller) and not `sender` or `workforce`. The app type marks `sender?` as optional for this reason.
8. **Login response.** The token is in `data.tokens` (a string, despite the plural name). `authService.login` normalizes it.

When you fix a mismatch, update this file.
