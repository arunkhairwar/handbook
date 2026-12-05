# SiteKhata Docs: Start Here

Read this index **before changing anything** in the app. It tells you which docs to read for which task.

The rules (what you must or must not do) are in `../AGENTS.md`. These docs describe how the code works.

---

## Mandatory Reading Order

| # | Doc | Read it when | What it gives you |
|---|---|---|---|
| 1 | `../AGENTS.md` | **Always** | Non-negotiable rules: reuse first, where new code goes, styling, state, errors |
| 2 | `ARCHITECTURE.md` | **Always** (first task in a session) | Stack, directory layout, data flow, auth flow, navigation |
| 3 | `DECISIONS.md` | **Always** before writing code | Conventions you must follow, and why |
| 4 | `CODEBASE_MAP.md` | Before creating any file | Where every screen, component, hook, service, type, and schema lives |
| 5 | `COMPONENTS.md` | Before building any UI | Reusable UI primitives in `src/components/ui/` |
| 6 | `UTILITIES.md` | Before writing hooks, services, or helpers | Existing hooks, services, storage, `cn`, `queryClient` |
| 7 | `API_CONTRACT.md` | Before calling or adding **any** API endpoint | Endpoint table (app ↔ backend), envelopes, **known mismatches** |
| 8 | `BACKEND.md` | When a change touches the API, data model, or auth | Summary of the `../backend` repo. Full docs: `../backend/docs/README.md` |
| 9 | `../backend/docs/BUSINESS_LOGIC.md` | Before any feature or behaviour change | Business rules as implemented + confirmed by the product owner, and open questions |

## Task → Docs Cheat Sheet

| Task | Read |
|---|---|
| New screen | ARCHITECTURE (Navigation), CODEBASE_MAP, COMPONENTS, `src/routes/app.routes.ts` |
| New UI component | COMPONENTS (reuse/extend first), DECISIONS #10 (styling) |
| New data feature (list/detail/create) | UTILITIES (copy the `useSite.ts` pattern), DECISIONS #2, #5, #6, #7, API_CONTRACT |
| New / changed API endpoint | API_CONTRACT, then BACKEND. Both repos may need changes |
| Auth / session / logout | ARCHITECTURE (Authentication Flow), UTILITIES (Storage), BACKEND (Authentication, OTP) |
| Form + validation | UTILITIES (Schema Validation), DECISIONS #7, #12, API_CONTRACT (field names must match the backend Zod schema) |
| Workforce / workers / requests | CODEBASE_MAP (Workers), API_CONTRACT (workforce rows), BACKEND (Modules, Data Model) |
| Bug where data "doesn't save" | API_CONTRACT → Known Mismatches first |

---

## Keeping Docs Current

Update the docs **in the same change** as the code:

| You changed… | Update |
|---|---|
| A screen, component, hook, service, type, or schema was added or removed | `CODEBASE_MAP.md` |
| A reusable component in `src/components/ui/` was added | `COMPONENTS.md` |
| A hook, service, or util was added or its signature changed | `UTILITIES.md` |
| Data flow or a layer's responsibility changed | `ARCHITECTURE.md` |
| A new convention was established or an old one changed | `DECISIONS.md` (append a numbered entry) |
| An endpoint was added or changed, or a mismatch fixed | `API_CONTRACT.md` (and `src/api/endpoints.ts`) |
| Something learned about the backend | `BACKEND.md` |

Docs must describe the code as it actually is. If you find a doc that's wrong, fix it, and don't write down plans as if they were facts.
