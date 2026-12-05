# CLAUDE.md

Guidance for Claude Code (and any AI agent) working in this repository.

**SiteKhata**: a React Native app (Expo SDK 56, Expo Router, NativeWind, TanStack Query, Jotai, Zustand, Zod) that construction contractors use to manage clients, sites, workers, workforce requests, and payments. The REST API is a separate repo at `../backend` (Express 5, Prisma 7, PostgreSQL).

## Before you change anything

1. Follow the rules in **AGENTS.md** (imported below). They are mandatory.
2. Open **docs/README.md** (imported below) and read the docs it lists for your task **before** you write code.
3. Before you call or add an API endpoint, check **docs/API_CONTRACT.md**. Some endpoints in `src/api/endpoints.ts` don't exist on the backend, and there are known field-name mismatches.
4. For anything that touches the API, data model, or auth, read **docs/BACKEND.md**.

@AGENTS.md
@docs/README.md

## Commands

| App (this folder) | |
|---|---|
| `npm start` | Expo dev server |
| `npm run android` / `npm run ios` | Native build + run |
| `npm run typecheck` | `tsc --noEmit`. Run before finishing |
| `npm run lint` | `expo lint`. Run before finishing |

| Backend (`../backend`) | |
|---|---|
| `npm run dev` | API on `PORT` (default 3000) with tsx watch |
| `npm run db:migrate` | Prisma migrate dev |

The app reads the API origin from `EXPO_PUBLIC_API_URL` in `.env` and appends `/api/v1`. There are no automated tests in either repo.

## Things that bite

- `app/` is the **Expo Router screens folder**, inside the repo root, which is also called `app`. Screens go in `app/(home)/` or `app/(auth)/`. Logic goes in `src/`.
- Import alias `@/` maps to the repo root (e.g. `@/src/hooks/useSite`, `@/constants/Colors`).
- New data hooks follow `src/hooks/useSite.ts` (TanStack Query). Don't copy `useClient.ts` (legacy Jotai + manual state).
- Mutation errors toast globally. Don't call `Toast.show` for errors inside hooks.
- Phones are `+91` only in the app. Services strip the prefix and send `{ countryCode: "+91", mobile }`.
- Backend ids are ULIDs. Backend Zod strips unknown body keys silently.
- The backend is its own git repo. Don't commit to it, or edit it, unless the task asks for backend work.
- Keep docs in sync with code. The update table is in docs/README.md → "Keeping Docs Current".
