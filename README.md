# Multi-Branch Gym Management System

A full-stack gym management system built for multi-branch operations — membership plans, member profiles, payments, and desk/kiosk check-ins, all scoped per branch and role. The backend is a REST API consumed by the React frontend.

This repository is the **parent project**. The backend and frontend live in their own repositories and are wired in here as **git submodules**:

| Folder      | Repo                                                                      | Description            |
| ----------- | ------------------------------------------------------------------------- | ---------------------- |
| `backend/`  | [TymFitness-backend](https://github.com/Viadsss/TymFitness-backend.git)   | ASP.NET Core Web API   |
| `frontend/` | [TymFitness-frontend](https://github.com/Viadsss/TymFitness-frontend.git) | React + TypeScript SPA |

## Features

**Auth & access**

- JWT login with access + refresh token flow, silent refresh on the frontend.
- 5 roles — Super Admin, Admin, Branch Manager, Staff, Member — enforced via API `[Authorize]` + service-layer branch scoping, mirrored by frontend route guards.

**Branches**

- Multi-branch scoping: members, plans, payments, and check-ins all belong to a branch.
- Branch Manager/Staff see only their branch; Admin/Super Admin see all branches.
- Create/update branches (Admin & above).

**Membership plans**

- Create/update plans with billing period and price.
- Activate/deactivate plans.

**Members**

- Enroll, view, edit member profiles.
- Renew membership, suspend member.
- QR code membership card per member (downloadable, reissuable).

**Payments**

- Record a payment (defaults to plan price).
- View payment history (per member and system-wide).
- Cancel a pending payment (Branch Manager & above).

**Check-ins**

- Desk check-in (staff-assisted) and kiosk check-in (self-service QR scan).
- Walk-in / day-pass check-in for non-members.
- Full check-in history log.

**Member self-service portal** (`/me`)

- View own membership status, check-in history, and payment history.
- Download own QR code.

**User management**

- Manage Admin, Branch Manager, and Staff accounts, scoped by role permission.

**Settings**

- Configurable global settings (e.g. day-pass fee).

**Dashboard**

- Role-filtered quick actions.
- "Today's check-ins" view for Staff/Branch Manager/Admin/Super Admin.

**API docs**

- Scalar OpenAPI UI at `/scalar` (development).

## Screenshots

<table>
  <tr>
    <td><img src="images/1.png" width="400"/></td>
    <td><img src="images/2.png" width="400"/></td>
  </tr>
  <tr>
    <td><img src="images/3.png" width="400"/></td>
    <td><img src="images/4.png" width="400"/></td>
  </tr>
  <tr>
    <td><img src="images/5.png" width="400"/></td>
    <td><img src="images/6.png" width="400"/></td>
  </tr>
  <tr>
    <td><img src="images/7.png" width="400"/></td>
    <td><img src="images/8.png" width="400"/></td>
  </tr>
</table>

## Cloning this repo

Since `backend/` and `frontend/` are submodules, a plain `git clone` will leave those folders empty. Clone with `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/Viadsss/Multi-Branch-Gym-Management-System.git
```

Already cloned without that flag? Pull the submodules in after the fact:

```bash
git submodule update --init --recursive
```

## Updating submodules

Each submodule is pinned to a specific commit of `backend`/`frontend`. To pull in the latest changes from their remotes:

```bash
git submodule update --remote --merge
git add backend frontend
git commit -m "Update submodules to latest"
```

If you make changes _inside_ `backend/` or `frontend/`, commit and push from within that folder first, then come back to the root and commit the updated submodule pointer:

```bash
cd backend
git add .
git commit -m "..."
git push

cd ..
git add backend
git commit -m "Bump backend submodule"
git push
```

---

## Stack overview

**Backend** (`backend/`)

- C# + ASP.NET Core (`net10.0`) — REST API
- EF Core 10 + SQL Server
- JWT bearer auth (access + refresh token flow)
- FluentValidation
- Scalar OpenAPI UI at `/scalar` (dev)

**Frontend** (`frontend/`)

- React 19 + Vite 8 + TypeScript
- Tailwind CSS v4 + shadcn/ui (Base UI)
- TanStack Router, Query, Table
- react-hook-form + Zod · Zustand · Axios
- qrcode.react / @yudiel/react-qr-scanner (QR + kiosk scanning)

---

## Getting started

### 1. Backend

Requirements: .NET SDK 10 and a reachable SQL Server (local `SQLExpress` in the default connection string).

```bash
cd backend
dotnet user-secrets set "Jwt:SigningKey" "<64+ char random string>"
dotnet restore
dotnet ef database update
dotnet run
```

On first start the database is seeded, including the default admin account:

```
Email:    superadmin@example.com
Password: password
```

API listens on `http://localhost:5111`. API explorer at `http://localhost:5111/scalar`.

### 2. Frontend

Requirements: Node.js 20+, with the backend running.

```bash
cd frontend
npm install
```

Configure `.env` (see `.env.example`):

```
VITE_API_URL=http://localhost:5111
```

```bash
npm run dev
```

CORS on the backend allows `http://localhost:5173` / `http://127.0.0.1:5173` (the Vite dev server) out of the box.

---

## Roles & access

Roles: **Super Admin**, **Admin**, **Branch Manager**, **Staff**, **Member**.

Every backend endpoint is double-gated: role-based `[Authorize]` for authentication, then service-layer **branch scoping** decides which rows come back and whether a mutation is allowed (e.g. Staff can flag walk-in day passes, members only see their own records). The frontend mirrors this with route guards (`canAccess`, `ROLE_HOME`) but performs no authorization logic of its own — it is a pure consumer of the backend.

| Area                                            | Access                                                                |
| ----------------------------------------------- | --------------------------------------------------------------------- |
| `/app`                                          | Staff & above — dashboard, plans, members, payments, check-ins, kiosk |
| Branches, staff management                      | Branch Manager & above                                                |
| User accounts, branch managers, global settings | Admin & Super Admin                                                   |
| `/me`                                           | Member — own membership, check-in history, payments, QR download      |

## Main API endpoints

### Auth — `/api/auth`

| Method | Endpoint            | Access                        |
| ------ | ------------------- | ----------------------------- |
| POST   | `/api/auth/login`   | Public                        |
| GET    | `/api/auth/me`      | Authenticated                 |
| POST   | `/api/auth/refresh` | Public (refresh-token cookie) |
| POST   | `/api/auth/logout`  | Public (refresh-token cookie) |

### Branches — `/api/branches`

| Method | Endpoint             | Access             |
| ------ | -------------------- | ------------------ |
| GET    | `/api/branches`      | Authenticated      |
| GET    | `/api/branches/{id}` | Authenticated      |
| POST   | `/api/branches`      | Super Admin, Admin |
| PUT    | `/api/branches/{id}` | Super Admin, Admin |

### Membership plans — `/api/membership-plans`

| Method | Endpoint                     | Access             |
| ------ | ---------------------------- | ------------------ |
| GET    | `/api/membership-plans`      | Authenticated      |
| GET    | `/api/membership-plans/{id}` | Authenticated      |
| POST   | `/api/membership-plans`      | Super Admin, Admin |
| PUT    | `/api/membership-plans/{id}` | Super Admin, Admin |

### Members — `/api/members`

| Method | Endpoint                               | Access                                    |
| ------ | -------------------------------------- | ----------------------------------------- |
| POST   | `/api/members`                         | Super Admin, Admin, Branch Manager        |
| GET    | `/api/members?q=`                      | Super Admin, Admin, Branch Manager, Staff |
| GET    | `/api/members/{id}`                    | Super Admin, Admin, Branch Manager, Staff |
| POST   | `/api/members/{id}/renew`              | Super Admin, Admin, Branch Manager        |
| POST   | `/api/members/{id}/membership/suspend` | Super Admin, Admin, Branch Manager        |
| POST   | `/api/members/{id}/qr/reissue`         | Super Admin, Admin, Branch Manager        |

### Payments — `/api`

| Method | Endpoint                           | Access                                    |
| ------ | ---------------------------------- | ----------------------------------------- |
| POST   | `/api/members/{memberId}/payments` | Super Admin, Admin, Branch Manager, Staff |
| GET    | `/api/members/{memberId}/payments` | Super Admin, Admin, Branch Manager, Staff |
| GET    | `/api/payments`                    | Super Admin, Admin, Branch Manager, Staff |
| POST   | `/api/payments/{id}/cancel`        | Super Admin, Admin, Branch Manager        |

### Check-ins — `/api/gym`, `/api/checkins`

| Method | Endpoint                  | Access                                            |
| ------ | ------------------------- | ------------------------------------------------- |
| POST   | `/api/gym/checkin`        | Super Admin, Admin, Branch Manager, Staff         |
| GET    | `/api/gym/checkins/today` | Super Admin, Branch Manager, Staff                |
| GET    | `/api/checkins`           | Super Admin, Admin, Branch Manager (full history) |

### Me (member self-service) — `/api/me`

| Method | Endpoint             | Access |
| ------ | -------------------- | ------ |
| GET    | `/api/me/membership` | Member |
| GET    | `/api/me/checkins`   | Member |
| GET    | `/api/me/payments`   | Member |
| GET    | `/api/me/qr`         | Member |

### Settings — `/api/settings/day-pass-fee`

| Method | Endpoint                     | Access             |
| ------ | ---------------------------- | ------------------ |
| GET    | `/api/settings/day-pass-fee` | Authenticated      |
| PUT    | `/api/settings/day-pass-fee` | Super Admin, Admin |

### User management — `/api/admins`, `/api/branch-managers`, `/api/staff`

Each follows the same CRUD shape (`POST`, `GET`, `GET /{id}`, `PUT /{id}`), scoped to a different managed role:

| Endpoint               | Manages                 | Access                             |
| ---------------------- | ----------------------- | ---------------------------------- |
| `/api/admins`          | Admin accounts          | Super Admin                        |
| `/api/branch-managers` | Branch Manager accounts | Super Admin, Admin                 |
| `/api/staff`           | Staff accounts          | Super Admin, Admin, Branch Manager |

---

## Project structure

```
Multi-Branch-Gym-Management-System/
├── backend/                     # submodule → TymFitness-backend
│   ├── .vscode/
│   ├── Common/                   # shared constants + strongly-typed config options
│   │   ├── Constants/
│   │   └── Options/
│   ├── Controllers/              # API endpoints (one per resource)
│   │   └── Bases/
│   ├── Data/                     # EF Core DbContext + seed data
│   │   └── Seeders/
│   ├── Entity/                   # EF Core entity models (DB tables)
│   ├── Extensions/                # service wiring, OpenAPI/auth setup
│   ├── Migrations/                # EF Core database migrations
│   ├── Properties/
│   ├── Requests/                 # incoming request DTOs, grouped per domain
│   │   ├── Auth/
│   │   ├── Branches/
│   │   ├── CheckIns/
│   │   ├── Members/
│   │   ├── MembershipPlans/
│   │   ├── Payments/
│   │   ├── Settings/
│   │   └── Users/
│   ├── Resources/                # outgoing response DTOs
│   ├── Services/                 # business logic, grouped per domain
│   │   ├── Auth/
│   │   ├── Branches/
│   │   ├── CheckIns/
│   │   ├── Gym/
│   │   ├── Members/
│   │   ├── MembershipPlans/
│   │   ├── Payments/
│   │   ├── Settings/
│   │   ├── Token/
│   │   └── Users/
│   └── Validations/              # FluentValidation rules, grouped per domain
│       ├── Auth/
│       ├── Branches/
│       ├── CheckIns/
│       ├── Members/
│       ├── MembershipPlans/
│       ├── Payments/
│       ├── Settings/
│       └── Users/
│
├── frontend/                    # submodule → TymFitness-frontend
│   ├── public/                   # static assets served as-is
│   └── src/
│       ├── assets/               # images, fonts, static files bundled by Vite
│       ├── components/           # reusable UI building blocks
│       │   ├── layout/
│       │   ├── shared/
│       │   └── ui/
│       ├── hooks/                # custom React hooks
│       ├── lib/                  # API client, query options, schemas, utilities
│       │   ├── api/
│       │   ├── query-options/
│       │   └── schemas/
│       ├── routes/                # TanStack file-based routes
│       │   ├── _app/               # staff/admin area (protected layout)
│       │   │   ├── admin/
│       │   │   └── members/
│       │   │       └── $memberId/
│       │   └── _member/            # member self-service portal
│       │       └── me/
│       ├── stores/               # Zustand global state
│       └── types/                # shared TypeScript types
│
└── .gitmodules
```

---

## Development notes

- The backend dev server (PID lock) holds the built exe open — stop it before rebuilding, or the build will fail.
- Kiosk camera scanning on the frontend requires HTTPS or `localhost`.
- Route tree (`src/routeTree.gen.ts`) is auto-generated by the TanStack Router Vite plugin during `dev`/`build` — no need to edit it by hand.
