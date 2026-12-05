# Codebase Map

Where major features, screens, hooks, services, and types live.

> Part of the docs index: see `docs/README.md`. The backend lives in `../backend` (see `docs/BACKEND.md`).

---

## Screens (`app/`)

### Root
| File | Purpose |
|---|---|
| `_layout.tsx` | Providers (`QueryClientProvider`), splash, `<Toast>` |
| `index.tsx` | Entry redirect based on auth status |

### Auth Group — `app/(auth)/`
| File | Purpose |
|---|---|
| `login.tsx` | Phone number entry, sends OTP |
| `register.tsx` | New user registration form |
| `verify-otp.tsx` | OTP verification, completes login |

### Home Group — `app/(home)/`
| File | Purpose |
|---|---|
| `dashboard.tsx` | Home tab: active sites, financial summary, workforce |
| `payments.tsx` | Payments tab: payment list and management |
| `profile.tsx` | User profile + work-availability toggle (`useUpdateWorkAvailability`) |
| `clients/index.tsx` | Client list |
| `clients/[id].tsx` | Client detail (stub) |
| `sites/index.tsx` | Sites list with infinite scroll & search |
| `sites/[id].tsx` | Site detail view |
| `sites/add.tsx` | Create new site form |
| `workers/index.tsx` | Worker list with search |
| `workers/[id].tsx` | Worker detail |
| `workers/requests.tsx` | Workforce Requests screen (with Incoming & Outgoing tabs) |

---

## Components (`src/components/`)

### Reusable UI Primitives — `src/components/ui/`
See `docs/COMPONENTS.md` for full details.

### Feature Components

**Auth** — `src/components/auth/`
- `AuthWrapper` — Shared layout shell for all auth screens.

**Clients** — `src/components/clients/`
- `AddClientModal` — Modal form to create a client.
- `ClientTile` — List item card for a client.

**Sites** — `src/components/sites/`
- `AddSiteModal` — Modal form to create a site.
- `SiteTile` — List item card for a site.

**Dashboard** — `src/components/dashboard/`
- `ActiveSitesList` — List of currently active sites.
- `DashboardHeader` — Top header with greeting.
- `FinancialSummary` — Total earnings/expenses summary.
- `PayoutDayModal` — Modal for setting payout day.
- `SiteCard` — Site card for dashboard view.
- `StatCard` — Single stat number card.
- `TodayWorkforce` — Today's worker count.
- `WeeklyPayoutAlert` — Alert banner for upcoming payouts.
- `WorkforceRequestsTile` — Dashboard tile showing incoming/outgoing request counts.

**Workers** — `src/components/workers/`
- `CreateWorkforceModal` — Modal form to create workforce.
- `WorkerSearchBottomSheet` — Full-screen sheet to search and invite workers.
- `WorkerSearchResultTile` — Search result item.
- `WorkforceWorkerTile` — Confirmed worker card.
- `OutgoingRequestsList` — Component rendering sent workforce requests list.
- `IncomingRequestsList` — Component rendering received workforce requests list.
- `OutgoingRequestTile` — Outgoing request item card with cancel action.
- `IncomingRequestTile` — Incoming request item card with accept/reject actions.
- `RequestTabsHeader` — Segmented switcher between incoming and outgoing tabs.
- `WorkforceRequestsSheet` — Sheet listing workforce requests.

**Inputs** — `src/components/input/` (barrel: `index.ts`)
- `TextInput` — Form text input.
- `PhoneInput` — Phone number input (Indian `+91`).

**Root-level / Expo template leftovers** — `src/components/`
- `SplashScreenLoader` — Animated splash while auth initializes (in use).
- `haptic-tab`, `themed-text`, `themed-view`, `external-link`, `parallax-scroll-view`, `hello-wave` — Expo starter-template components. Check whether one is used before you rely on it.

---

## Hooks (`src/hooks/`)

| Hook file | Exports | Domain |
|---|---|---|
| `useAuth.ts` | `useInitializeAuth` | Bootstrap auth on app start |
| `useAuthMutations.ts` | `useSendOtp`, `useLogin`, `useRegister`, `useLogout` | Auth mutations |
| `useClient.ts` | `useClient` (getAllClients, createClient, updateClient, deleteClient) | Client CRUD |
| `useSite.ts` | `useSites`, `useSiteDetails`, `useCreateSite`, `useUpdateSite`, `useDeleteSite` | Site CRUD |
| `useWorker.ts` | `useSearchWorkers`, `useGetWorkerById` | Worker search / detail |
| `useUser.ts` | `useUpdateUserProfile`, `useUpdateWorkAvailability` (optimistic) | Profile updates → writes `userAtom` |
| `useWorkforce.ts` | `useCreateWorkforce`, `useMyWorkforce`, `useWorkforceWorkers` | Workforce management |
| `useWorkforceRequest.ts` | `useSentWorkforceRequests`, `useIncomingWorkforceRequests`, `useSendWorkforceRequest`, `useUpdateWorkforceRequestStatus`, `useCancelWorkforceRequest` | Workforce requests |
| `useImagePicker.ts` | `useImagePicker` | Camera/gallery picker |
| `use-color-scheme.ts` | `useColorScheme` | Theme detection |
| `use-theme-color.ts` | `useThemeColor` | Themed color values |

> **Note:** `useClient` uses Jotai + manual state (older pattern). `useSite`, `useWorker`, `useWorkforce*` use TanStack Query (preferred pattern for new hooks).
> `src/hooks/index.ts` is a partial barrel (auth, worker, workforce). Other hooks are imported from their own files.

---

## Services (`src/services/`)

| File | Object | Methods |
|---|---|---|
| `auth.service.ts` | `authService` | `sendOtp`, `register`, `login`, `getUserProfile` |
| `client.service.ts` | `clientService` | `createClient`, `getAllClients`, `getClientById`, `updateClient`, `deleteClient` |
| `site.service.ts` | `siteService` | `createSite`, `getAllSites`, `getSiteById`, `updateSite`, `deleteSite` |
| `worker.service.ts` | `workerService` | `searchWorker` |
| `user.service.ts` | `userService` | `updateProfile`, `updateWorkAvailability` (both `PATCH /users/me`) |
| `workforce.service.ts` | `workforceService` (default export) | `createWorkforce`, `getMyWorkforce`, `getWorkforceWorkers` |
| `workforce-request.service.ts` | `workforceRequestService` (default export) | `sendRequest`, `getSentRequests`, `getIncomingRequests`, `updateRequestStatus`, `cancelRequest` |

> Some service methods call endpoints the backend doesn't implement (client/site update & delete). Check `docs/API_CONTRACT.md`.

---

## API Layer (`src/api/`)

| File | Purpose |
|---|---|
| `axios.instance.ts` | Singleton Axios instance: Bearer auth header injection, 401 → session expiry |
| `endpoints.ts` | `ENDPOINTS` object with all route strings; `API_BASE_URL` |

---

## State (`src/atoms/` + `src/store/`)

| File | Type | Contents |
|---|---|---|
| `src/atoms/auth.atoms.ts` | Jotai | `authLoadingAtom`, `tokenAtom`, `userAtom`, `authStatusAtom` |
| `src/atoms/client.atoms.ts` | Jotai | `clientAtom` (client list) |
| `src/atoms/workforce.atom.ts` | Jotai (`atomWithStorage`, secure-store backed) | `workforceAtom` (persisted current workforce) |
| `src/store/auth.store.ts` | Zustand | `useAuthFlowStore` (phone number for auth multi-step flow) |

---

## Types (`src/types/`)

| File | Key Types |
|---|---|
| `shared/api.types.ts` | `ApiResponse<T>`, `CursorPaginatedResponse<T>`, `PaginatedResponse<T>` |
| `user.type.ts` | `User`, `UserProfile`, `Address` |
| `auth.types.ts` | `LoginResponse`, `RegisterResponse`, `VerifyResponse` |
| `site.types.ts` | `Site`, `SiteDetails`, `SiteAddressDetail`, `CursorPaginatedSitesResponse`, `SiteDetailsResponse` |
| `client.types.ts` | `Client` |
| `worker.types.ts` | `WorkerSearchQuery`, `WorkerSearchResult`, `WorkerRole`, `Workforce`, `WorkforceWorker`, `WorkforceRequest`, `WorkforceRequestStatus`, `UpdateWorkforceRequestStatusData` |
| `error.types.ts` | `ApiError` |
| `index.ts` | Barrel export for all types |

---

## Schemas (`src/schema/`)

| File | Schemas |
|---|---|
| `auth.schema.ts` | `registerSchema`, `loginSchema`, `verifyOtpSchema`, `phoneValidation` |
| `client.schema.ts` | `createClientSchema`, `updateClientSchema` |
| `sites.schema.ts` | `createSiteSchema` |
| `user.schema.ts` | `UpdateUserProfileFormData` type (schema itself not exported) |

---

## Enums (`src/enums/`)

| File | Enum |
|---|---|
| `auth.enum.ts` | `AuthStatus` (IDLE, LOADING, AUTHENTICATED, UNAUTHENTICATED, ERROR) |

---

## Constants (`constants/`)

| File | Purpose |
|---|---|
| `Colors.ts` | Design token color palette (primary, accent, background, tiles per entity) |
| `theme.ts` | Extended theme values |
| `images.ts` | Image asset references |

---

## Routing (`src/routes/`)

`app.routes.ts` exports `AppRoutes` — typed route constants for all screens.
Always import from here instead of writing route strings inline.

---

## Storage (`src/storage/`)

`secure-storage.ts` — wraps `expo-secure-store` with typed keys via `StorageKeys` constant.
Keys: `AUTH_TOKEN`, `REFRESH_TOKEN`, `USER_ID`, `PAYOUT_DAY`, `WORKFORCE`.
Functions: `setSecureValue`, `getSecureValue`, `deleteSecureValue`, `clearAuthStorage` (auth keys only), `clearSecureStorage` (all keys; use on logout so data doesn't leak to the next user on the device).

---

## Other root-level files

| Path | Purpose |
|---|---|
| `store/mockStore.ts` | Legacy mock data. Not the Zustand store (that's `src/store/`) |
| `types.ts` | Legacy root types. Prefer `src/types/` |
| `global.css`, `tailwind.config.js` | NativeWind setup |
| `.env` → `EXPO_PUBLIC_API_URL` | Backend origin (app appends `/api/v1`) |

---

## Toast (`src/toast/`)

| File | Purpose |
|---|---|
| `toastConfig.ts` | `getToastConfig(isDark)` — registers custom toast components |
| `toastStyles.ts` | Shared toast style constants |
| `ErrorToast.tsx` | Custom error toast UI |
| `SuccessToast.tsx` | Custom success toast UI |
| `InfoToast.tsx` | Custom info toast UI |
