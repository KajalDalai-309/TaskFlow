# TaskFlow(https://task-flow-mrfnc7br8-kajal-7e99.vercel.app/)

A full-stack Agile Project Management & Issue Tracking platform built with **React**, **TypeScript**, **NestJS**, **GraphQL (Apollo)**, **TypeORM**, and **PostgreSQL**.

TaskFlow enables teams to organize projects, manage backlogs and sprints, customize workflows, collaborate via comments and file attachments, and track work across an interactive drag-and-drop Kanban board.

---

## Tech Stack

### Frontend (`Project-Management-Frontend/frontend`)
- **Framework:** React 19, TypeScript, Vite
- **Styling & UI:** Tailwind CSS v4, Headless UI, Lucide React, React Hot Toast
- **State & Data:** Redux Toolkit, React Router v7, Apollo Client (`apollo-upload-client` for file uploads)
- **Drag & Drop:** `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/modifiers`

### Backend (`Project-Management-Backend`)
- **Framework:** NestJS 11, TypeScript
- **API Layer:** GraphQL (Apollo Server, code-first schema generation to `schema.gql`, `graphql-upload`)
- **Database & ORM:** PostgreSQL, TypeORM
- **Authentication & Security:** JWT (short-lived access token + `HttpOnly` refresh token cookie), Passport, `bcrypt`
- **Scheduling & Email:** `@nestjs/schedule` (cron jobs for overdue issues), Nodemailer (SMTP invite & OTP emails)

---

## Key Features

- **Invite-Based Onboarding & Auth:**
  - Single & bulk member invitations via email with role assignment and token-based account activation (`/register` / `/activate`).
  - JWT access tokens paired with `HttpOnly` refresh cookies and automatic Apollo `ErrorLink` token refresh & request queueing.
  - Password reset flow using email OTP verification.
- **Role-Based Access Control (RBAC):**
  - Organization-scoped roles (`Roles`, `UserRoles`) and project membership validation.
- **Project & Custom Workflow Management:**
  - Create, update, archive, and delete projects with custom keys, colors, and icons.
  - Configurable workflow stages (`orderIndex`, `isFinal`) and transitions supporting `SEQUENTIAL` and `FLEXIBLE` modes with role-based transition validation.
- **Backlog & Sprint Lifecycle:**
  - Create, update, start, and complete sprints (`PLANNED`, `ACTIVE`, `COMPLETED`).
  - Enforces one active sprint per project and transactional sprint completion (unfinished issues return cleanly to the backlog).
- **Interactive Kanban Board & Issues:**
  - Drag-and-drop issues across workflow stages on the board and sprint backlog.
  - Support for issue types (`TASK`, `STORY`, `BUG`), priorities, story points, due dates, blocked reasons, subtasks, comments, and file attachments.
  - Automated hourly cron job (`IssueScheduler`) to check overdue non-final issues.

---

## Repository Structure

```text
TaskFlow/
├── Project-Management-Backend/       # NestJS + GraphQL + TypeORM API
│   ├── src/
│   │   ├── modules/
│   │   │   ├── auth/                 # Login, JWT refresh, OTP password reset
│   │   │   ├── invites/              # Email invitations & activation tokens
│   │   │   ├── users/                # User profiles & team queries
│   │   │   ├── roles/                # Role definitions
│   │   │   ├── organization/         # Organization management
│   │   │   ├── projects/             # Project CRUD, archiving, member assignment
│   │   │   ├── workflows/            # Custom stages & transition validation engine
│   │   │   ├── sprints/              # Sprint lifecycle & transactional completion
│   │   │   ├── issues/               # Issues, subtasks, overdue scheduler
│   │   │   ├── board/                # Board queries & stage movement
│   │   │   ├── comments/             # Issue comments
│   │   │   └── attachments/          # File upload & download
│   │   ├── mail/                     # Nodemailer SMTP service
│   │   └── main.ts                   # App bootstrap, CORS, cookie-parser, uploads
│   └── schema.gql                    # Auto-generated GraphQL schema
└── Project-Management-Frontend/
    └── frontend/                     # React + Vite + Tailwind + Apollo Client
        ├── src/
        │   ├── apollo/               # Apollo Client & auth refresh ErrorLink
        │   ├── components/           # Shared UI, ProtectedRoute, Auth hook
        │   ├── features/sprints/     # Backlog & Board pages, drag-and-drop components
        │   ├── graphql/              # GraphQL queries & mutations
        │   ├── pages/                # Dashboard, Projects, Kanban, Teams, Login, Register
        │   └── redux/                # Auth slice & store
        └── vercel.json               # Vercel SPA rewrite configuration
```

---

## Getting Started (Local Development)

### Prerequisites
- Node.js (v18+ recommended)
- PostgreSQL database

### 1. Backend Setup
```bash
cd Project-Management-Backend
npm install
```

Create a `.env` file inside `Project-Management-Backend/` with your configuration:
```env
PORT=3000
DATABASE_URL=postgresql://postgres:password@localhost:5432/taskflow
JWT_SECRET=your-jwt-secret
JWT_REFRESH_SECRET=your-refresh-secret
JWT_EXPIRES_IN=1d
FRONTEND_URL=http://localhost:5173
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
```

Start the backend in watch mode:
```bash
npm run start:dev
```
The GraphQL server starts on `http://localhost:3000/graphql`.

### 2. Frontend Setup
```bash
cd Project-Management-Frontend/frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and proxies `/graphql` and `/attachments` requests to `http://127.0.0.1:3000` (configured in `vite.config.ts`). For production builds against a deployed backend, set `VITE_GRAPHQL_URL` in the frontend environment.
